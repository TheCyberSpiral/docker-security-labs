# Kali Linux VM Disk Space Troubleshooting

## Context

While working through Docker-based security labs, I ran into a storage issue on my Kali Linux virtual machine in VMware Workstation. The VM's virtual disk was originally **40 GiB**, and Docker images, containers, and build cache had started to consume most of the available space.

I increased the virtual disk capacity to **80 GiB**, expecting to have more room for my labs. However, the extra capacity did not automatically become available to Kali's root filesystem.

This note documents what I investigated, what failed, what I learned about Linux swap, and why I eventually chose a fresh installation instead of continuing to modify the original partition layout.

> **Scope:** This is a troubleshooting case study, not a step-by-step guide for modifying someone else's partitions. Partition operations can result in data loss. Back up important VM files before attempting them.

## 1. The original problem

After expanding the VMware disk, I checked the available space:

```bash
df -h /
```

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1        38G   30G  5.8G  84% /
```

I also checked the block devices:

```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
```

The virtual disk was **80 GiB**, but the partition layout was approximately:

```text
/dev/sda   80 GiB
├─/dev/sda1   37.9 GiB   ext4   /
├─/dev/sda2   extended partition
│ └─/dev/sda5  2.1 GiB   swap
└─unallocated  40 GiB
```

The important distinction: **expanding a virtual disk does not automatically expand its partitions or filesystems.**

The free space was located *after* an extended partition containing swap, not directly after `/dev/sda1`. This made simply enlarging the root partition more complicated.

## 2. Attempting to resize the partitions with GParted

I booted **GParted Live** from an ISO connected to the VMware virtual CD/DVD drive and planned three changes:

1. Move the extended partition (`/dev/sda2`) toward the end of the disk.
2. Move the logical swap partition (`/dev/sda5`) with it.
3. Grow the ext4 root partition (`/dev/sda1`) into the freed space.

The planned layout looked correct in GParted's preview, but applying the changes failed on the **first operation**:

```text
Unable to satisfy all constraints on the partition.
Can't have the end before the start!
```

GParted reported **0 of 3 operations completed**. After clearing the pending operations and refreshing the devices, the original partition layout was still displayed.

I booted Kali normally and verified that the root filesystem and existing swap were still accessible. Rather than repeatedly retrying potentially risky partition moves, I investigated another option.

## 3. Learning to use a swap file

The existing swap partition was active:

```bash
swapon --show
```

```text
NAME      TYPE      SIZE USED PRIO
/dev/sda5 partition 2.1G   0B   -1
```

I learned that Linux can use a **swap file** instead of a dedicated swap partition. I created and activated a 2 GiB swap file:

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

Afterwards, both swap areas were active:

```text
NAME      TYPE      SIZE USED PRIO
/dev/sda5 partition 2.1G   0B   -1
/swapfile file        2G   0B   -1
```

To make the change persistent, I backed up and edited `/etc/fstab`:

```bash
sudo cp /etc/fstab /etc/fstab.bak
sudo nano /etc/fstab
```

I commented out the old swap UUID entry and added:

```fstab
/swapfile none swap sw 0 0
```

Then I checked the configuration and reloaded systemd:

```bash
sudo findmnt --verify
sudo systemctl daemon-reload
```

`findmnt --verify` reported **0 parse errors and 0 errors**, along with warnings related to the swap file, the virtual CD/DVD drive, and the need to reload systemd.

After rebooting Kali, I confirmed that only the swap file was active:

```bash
swapon --show
```

```text
NAME      TYPE SIZE USED PRIO
/swapfile file   2G   0B   -1
```

**Result:** The swap-file configuration worked. I did **not** go on to delete the old swap partition or successfully expand the original root partition.

## 4. Final decision: rebuild the lab VM

At this point, I asked myself whether further partition troubleshooting was the best use of time. This was a disposable learning environment, not a production system, and my lab notes were stored separately in GitHub repositories.

Instead of continuing to modify the existing partition table, I created a **new Kali Linux VM** using the installer ISO and configured a **100 GiB, dynamically allocated virtual disk** from the beginning.

During installation, I chose guided partitioning with all system files on one root partition. The installer created a separate swap partition automatically.

After installation, I checked the layout:

```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
```

```text
NAME    SIZE FSTYPE MOUNTPOINTS
sda     100G
├─sda1   97G ext4   /
├─sda2    1K
└─sda5    3G swap   [SWAP]
sr0    1024M
```

And the available space:

```bash
df -h /
```

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1        95G   15G   76G  17% /
```

**Final outcome:** A fresh Kali installation with **76 GiB available** for tools, Docker images, containers, and security labs. The new VM uses a swap **partition**; the swap-file experiment belonged to the old VM.

## 5. Lessons learned

- **Virtual disk size is not filesystem size.** Increasing a `.vmdk` capacity in VMware does not automatically grow `/dev/sda1` or its ext4 filesystem.
- **Partition order matters.** Free space may be unavailable for an immediate root-partition expansion if another partition sits between them.
- **GParted's preview is not a guarantee of success.** Read the operation log, verify what completed, and avoid blindly reapplying failed changes.
- **Swap can live in a file or a partition.** I tested a persistent swap-file configuration and verified it after a reboot.
- **Backups matter.** I accepted the risk because this was a replaceable lab VM; that would not be an appropriate approach for important data.
- **Troubleshooting includes deciding when to change strategies.** Rebuilding a disposable VM can be more practical than continuing a risky repair.

## Useful commands

| Command | Purpose |
|---|---|
| `df -h /` | Check root filesystem capacity and free space |
| `lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS` | Inspect disks, partitions, filesystem types and mounts |
| `swapon --show` | List active swap areas |
| `sudo mkswap /swapfile` | Initialize a file as swap space |
| `sudo swapon /swapfile` | Activate a swap file |
| `sudo findmnt --verify` | Check `/etc/fstab` for configuration issues |
| `sudo systemctl daemon-reload` | Reload systemd configuration after changing `fstab` |

---

*Environment: VMware Workstation, Kali Linux, GParted Live, Docker. This note records my own lab experience; no production systems were involved.*
