# Docker Basics: Images and Containers

## Objective

Understand the difference between Docker images and containers, manage their lifecycle, and work with a shell inside a running container.

## Key concepts

- An **image** is a reusable template used to create containers.
- A **container** is an instance created from an image, with its own writable layer.
- `docker create` creates a container without starting it.
- `docker run` creates and starts a new container.
- `docker start` restarts an existing container.
- `docker exec` starts an additional process inside a running container.
- A container normally stops when its main process exits.

## Commands practiced

```bash
docker pull ubuntu
docker pull kalilinux/kali-rolling
docker images
docker run hello-world
docker ps -a

docker create --name kali-stary-sposob kalilinux/kali-rolling
docker create --tty --interactive --name kali-cli kalilinux/kali-rolling
docker start kali-cli
docker exec -it kali-cli /bin/bash
docker stop kali-cli
```

Image and container removal are distinct operations:

```bash
docker rm <container_name_or_id>
docker rmi <image_name_or_id>
```

**Caution:** `docker container prune` removes all stopped/created containers, not just the most recently created one.

## What I observed

- Docker generated container names when I did not supply `--name`.
- A Kali container created without an interactive stdin/TTY could exit shortly after starting because its default `bash` process ended.
- An interactive container (`kali-cli`) could be started and accessed with `docker exec -it`.
- Leaving an additional shell started by `docker exec` does not by itself stop the container's main process.
- `hello-world` executed successfully and exited normally.

## Troubleshooting notes

- A space inside an output path broke a `gpg --dearmor -o ...` command during repository setup.
- A line break inside an APT repository entry caused `Malformed entry ... (URI)`.
- Kali reports `kali-rolling` as its codename; the official Docker Debian repository does not use that codename.
- Existing distro Docker packages should be checked before attempting another Docker CE installation.

## Security takeaway

Access to the Docker daemon is sensitive: membership in the `docker` group typically provides root-equivalent control of the host. Containers also do not replace the need to manage images, privileges, and persistent data carefully.
