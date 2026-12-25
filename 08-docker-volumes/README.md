# Docker Volumes & Persistent Storage

## Overview

In this lab, I explored how Docker handles persistent storage and how data can be shared between containers and the host system.

I practiced two storage mechanisms:

- **Named volumes** — managed by Docker.
- **Bind mounts** — connecting a specific directory on the host to a directory inside a container.

I also built a custom Docker image with Nmap and used a bind mount to save scan results outside a temporary container.

## 1. Named Volumes

I created a named volume called `shared`:

```bash
docker volume create shared
docker volume ls
```

Then I connected two Kali Linux containers to the same volume:

```bash
docker run -id --name kali-wolumin -v shared:/root kalilinux/kali-rolling

docker run -id --name kali-wolumin2 -v shared:/root kalilinux/kali-rolling
```

Both containers had access to the same files through `/root`.

### What I observed

The files `text` and `host` were visible in both containers, even after stopping and restarting them several days later.

**Key takeaway:** Named volumes persist independently of the containers using them.

## 2. Bind Mounts

Next, I worked with a directory on my Kali Linux host:

```text
Host:      /home/CyberSpiral/storage
Container: /root
```

A bind mount lets the container access files from an explicitly selected host directory.

For example:

```bash
docker run -id \
  --name kali-wolumin3-test \
  -v /home/CyberSpiral/storage:/root \
  kalilinux/kali-rolling
```

Files stored in the host's `storage` directory became accessible inside the container under `/root`.

## 3. Troubleshooting — Incorrect Mount Path

This was the most interesting part of the exercise.

I had created a file on the host:

```text
/home/CyberSpiral/storage/plik
```

But the container couldn't find it:

```bash
docker exec kali-wolumin3 cat /root/plik
```

Result:

```text
cat: /root/plik: No such file or directory
```

I inspected the container:

```bash
docker inspect kali-wolumin3 \
  --format '{{range .Mounts}}{{println .Type .Source "->" .Destination}}{{end}}'
```

The output revealed the problem:

```text
bind /root/storage -> /root
```

**Root cause:** I had mounted the wrong host directory.

The container was looking at `/root/storage` on the host, while my file was actually in `/home/CyberSpiral/storage`.

### Solution

I created a new container with the correct bind mount and tested file access:

```bash
docker exec kali-wolumin3-test cat /root/plik
```

This time, the file was displayed successfully.

### Lessons learned

- Always verify the source path when configuring bind mounts.
- `docker inspect` is useful for diagnosing incorrect mounts.
- The `-v` syntax can automatically create a missing source directory, hiding a path mistake.
- Changing the current directory on the host does not change an existing container's mount configuration.

## 4. Saving Nmap Scan Results

I built a custom Debian-based Docker image with Nmap installed.

Then I used a temporary container to scan its own localhost and save the result to the host:

```bash
docker run --rm \
  -v /home/CyberSpiral/storage:/root \
  nmap nmap localhost -oN scan-result
```

The scan reported that all 1,000 scanned TCP ports were closed.

The important part wasn't the scan result itself, but the file persistence.

After the container was automatically removed by `--rm`, I could still read the report:

```bash
cat ~/storage/scan-result
```

**Key takeaway:** A temporary container can perform a task, save its output to persistent storage, and then be removed without losing the results.

## 5. Named Volumes vs. Bind Mounts

| Named Volume | Bind Mount |
|---|---|
| Docker manages the storage location | I choose the host directory |
| Can be shared between containers | Can be shared between containers |
| Persists after container removal | Files remain on the host |
| Removed using Docker volume commands | Not removed by Docker volume commands |

## 6. Security Considerations

Bind mounts deserve special attention in security testing environments.

- A writable bind mount lets a container modify files in the mounted host directory.
- Files created by root inside a container may appear as root-owned on the host.
- Read-only mounts (`:ro`) can help when containers only need to read files.
- Sensitive host directories should not be mounted unnecessarily.

## Key Takeaways

1. Container storage is not the same as persistent storage.
2. Named volumes and bind mounts solve different storage problems.
3. Container removal does not automatically delete data in named volumes.
4. Incorrect mount paths can produce confusing results.
5. Docker inspection commands are essential for troubleshooting.
6. Bind mounts are especially useful for saving security testing results outside temporary containers.

**Personal takeaway:** The most valuable lesson was troubleshooting an incorrectly configured bind mount. Understanding why something didn't work helped me remember how Docker storage actually works.
