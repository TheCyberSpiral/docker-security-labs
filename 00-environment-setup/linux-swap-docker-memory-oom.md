# Linux Swap, Docker Memory Limits, and OOM Troubleshooting

> **Context:** Notes from troubleshooting low disk space on a Kali Linux VMware lab and a discussion of memory management in Docker. The swapfile steps below were tested on the **old Kali VM** (ext4). The Docker limit examples are explanations, **not tests I ran**.

## 1. What is swap?

**Swap** is disk space Linux can use to store memory pages that do not need to remain in physical RAM. It helps the kernel manage memory pressure, but **swap is not extra RAM**: accessing a disk is substantially slower than accessing RAM.

Linux can use swap even before RAM is completely full. Seeing some swap usage alone does **not** prove the system is currently out of memory.

There are two common ways to provide swap:

| Type | Example | Notes |
|---|---|---|
| Swap partition | `/dev/sda5` | A dedicated disk partition; changing its size may require repartitioning. |
| Swap file | `/swapfile` | A regular file prepared as swap; easier to add or remove without changing the partition layout. |

Both serve the same purpose from the kernel's point of view. A swapfile requires a compatible filesystem and correct setup; the steps below worked on **ext4**.

### Useful commands

```bash
free -h                        # RAM and swap totals/usage; watch 'available' RAM
swapon --show                  # Active swap areas, sizes, usage, priority
cat /proc/swaps                # Alternative view of active swap
vmstat 1 5                     # Memory/activity snapshots (si = swap in, so = swap out)
df -h /                        # Disk space on the root filesystem (NOT swap usage)
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
```

**Interpretation:**

- `free -h`: the `available` column is more useful than just `free` when estimating how much memory can be used without swapping.
- `vmstat`: persistent, substantial `si`/`so` activity alongside slow performance may indicate costly swapping; a non-zero swap usage figure alone does not.
- `swapon --show`: confirms which swap devices/files are **currently active**.
- `df -h`: measures disk capacity, not memory or swap activity.

## 2. What I actually did on my old Kali VM

The VMware virtual disk was increased from **40 GiB to 80 GiB**, but Kali's root partition remained approximately **38 GiB**. A swap partition and an extended partition sat between the root partition and the newly unallocated space. Attempts to move the partitions in GParted failed, including the message:

```text
Can't have the end before the start!
```

Rather than repeatedly trying the risky partition move, I tested a **swapfile** as an alternative to the existing swap partition.

### Create and activate a swapfile (worked on ext4)

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
swapon --show
```

What each command does:

1. `fallocate -l 2G`: allocates approximately 2 GiB of disk space for the file.
2. `chmod 600`: restricts access to the file's owner (root).
3. `mkswap`: initializes the file as a swap area.
4. `swapon`: activates it immediately, without a reboot.

Initially, both swap areas were active:

```text
NAME      TYPE      SIZE USED PRIO
/dev/sda5 partition 2.1G   0B   -1
/swapfile file        2G   0B   -1
```

### Make swapfile activation persistent

First, back up `/etc/fstab`:

```bash
sudo cp /etc/fstab /etc/fstab.bak
sudo nano /etc/fstab
```

In `/etc/fstab`, I commented out the **old swap partition** entry and added the swapfile:

```fstab
# UUID=<old-swap-partition-uuid> none swap sw 0 0
/swapfile none swap sw 0 0
```

Then I checked the configuration and informed systemd of the change:

```bash
sudo findmnt --verify
sudo systemctl daemon-reload
sudo reboot
```

**Observed result after reboot:**

```text
NAME      TYPE SIZE USED PRIO
/swapfile file   2G   0B   -1
```

This confirmed that the swapfile activated automatically and the old swap partition was no longer activated at boot. **Editing `/etc/fstab` does not immediately turn off an already active swap area.** A restart or explicit `swapoff` is required for that.

**Final decision:** I did not finish resizing the old Kali root partition. Instead, I installed a fresh Kali VMware VM with a **100 GiB virtual disk**; its root partition became approximately **97 GiB** (`df -h /` displayed **95 GiB**, about **76 GiB available** after installation). I kept the old experiment as a troubleshooting lesson.

> **Safety:** Before removing or altering swap partitions or resizing filesystems, back up important VM data. Do not copy the example `fstab` line blindly: check the real entries on your machine.

## 3. Swap, performance, and memory pressure

Consider this hypothetical scenario:

```text
              total   used   free   available
Mem:           3.0G   2.8G   0.2G       0.1G
Swap:          3.0G   2.7G   0.3G
```

This suggests substantial memory pressure, **but it is not enough on its own** to diagnose the cause of slowness. Check active swapping and workloads:

```bash
free -h
vmstat 1 5
docker stats
```

- If the system is continually swapping pages in and out, performance may suffer severely (*thrashing*).
- Increasing swap can provide more headroom before out-of-memory conditions, but **does not make the VM faster** and does not increase physical RAM.
- First identify memory-heavy processes/containers and whether they all need to run simultaneously.
- Increase VM RAM only if the physical Windows host has enough to spare; my laptop has **8 GB physical RAM**, so this is a real constraint.

## 4. Docker: `--memory` versus `--memory-swap`

On Linux, Docker supports a container memory limit and a separate **combined RAM + swap** limit.

```bash
docker run --memory=512m --memory-swap=1g nginx
```

This configures up to **512 MiB RAM** and up to an **additional 512 MiB swap**, subject to available host swap and kernel/cgroup support.

| Docker configuration | RAM limit | Additional swap allowed |
|---|---:|---:|
| `--memory=512m --memory-swap=512m` | 512 MiB | **0 MiB** |
| `--memory=512m --memory-swap=1g` | 512 MiB | Up to **512 MiB** |
| `--memory=256m --memory-swap=768m` | 256 MiB | Up to **512 MiB** |
| `--memory=512m` | 512 MiB | By default, potentially up to another **512 MiB** |
| `--memory=512m --memory-swap=-1` | 512 MiB | No Docker-configured swap ceiling beyond available host swap |

**Formula for a positive combined limit:**

```text
Allowed additional swap = --memory-swap − --memory
```

Important details:

- `--memory-swap` is a **total limit**, not “swap only.”
- Identical values for `--memory` and `--memory-swap` disable swap for that container.
- `--memory-swap=-1` does **not** mean unlimited RAM; the `--memory` limit still applies.
- These are *limits*, not allocations/reservations of that amount of memory.
- The Docker settings alone do not guarantee that swap is available. The host must provide it, and cgroup/kernel capabilities matter.
- `docker stats` shows live usage; it cannot establish why a stopped container exited.

## 5. Diagnosing an unexpectedly stopped Docker container (OOM)

An **OOM (out-of-memory)** event means the kernel could not satisfy memory demands within applicable limits and may kill a process. Do not assume every crash is OOM.

### Quick investigation checklist

**1. Locate the container and inspect its state:**

```bash
docker ps -a
docker inspect --format '{{.State.OOMKilled}}' <container>
docker inspect --format '{{.State.ExitCode}}' <container>
```

- `OOMKilled: true` means Docker recorded an OOM-related kill for the container.
- `ExitCode: 137` means the main process was killed with **SIGKILL**; this **does not prove OOM by itself** (it can have other causes).
- `OOMKilled: false` does not prove memory was never a problem; investigate further.

**2. Examine application logs:**

```bash
docker logs --tail 50 <container>
```

A process killed abruptly may not have had time to write a useful error to its own logs.

**3. Look for kernel-level evidence (Linux host / Kali VM):**

```bash
sudo journalctl -k -b | grep -Ei 'oom|out of memory|killed process'
```

**4. If the container is running, watch its live memory usage:**

```bash
docker stats
```

**5. Check limits and the whole VM:**

```bash
docker inspect --format 'Memory={{.HostConfig.Memory}} MemorySwap={{.HostConfig.MemorySwap}}' <container>
free -h
vmstat 1 5
```

The `docker inspect` limit values above are reported in **bytes**. Investigate both container-level limits and host-level memory pressure; the same symptom can have different causes.

### Example of a sensible QA conclusion

> The container exited with code 137. Docker reported `OOMKilled=true`, and kernel logs showed an OOM kill. This supports a memory-related termination. Next, I would review the configured memory/swap limits, recent workload changes, and host memory pressure before changing resource allocations.

## 6. Lessons learned

1. Expanding a **VMware virtual disk** does not automatically expand an existing Linux partition/filesystem.
2. Swap can be provided by a **partition or a file**; a swapfile avoids repartitioning in many cases.
3. To verify a swapfile after reboot, check `swapon --show` rather than trusting an edited configuration file alone.
4. **Swap is not RAM**. Heavy swap usage with active page movement can hurt responsiveness.
5. In Docker, `--memory-swap` is the **combined** RAM + swap limit, not a separate swap allocation.
6. **Exit code 137 is a clue, not proof** of OOM; corroborate with `OOMKilled`, kernel messages, logs, and memory metrics.
7. In a disposable training VM, rebuilding the environment can be a reasonable engineering decision — provided important work is backed up or version-controlled.
