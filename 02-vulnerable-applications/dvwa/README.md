# DVWA in Docker — Web Application Lab (Chapter 7)

## Objective

Run **Damn Vulnerable Web Application (DVWA)** in Docker, practice container lifecycle commands, and edit configuration files across the host/container boundary.

This lab documents my hands-on exercises while learning Docker from Krzysztof Godzisz's book. Commands below reflect the lab I performed; the host-only port binding is a deliberate safety adjustment to the book's example.

## Environment

| Component | Configuration |
| --- | --- |
| Docker host | Kali Linux, user `CyberSpiral` |
| Docker network | `nauka` (user-defined bridge) |
| Application image | `vulnerables/web-dvwa` |
| Container name | `dvwa` |
| Browser address on host | `http://127.0.0.1:8080` |
| Host/container port mapping | `127.0.0.1:8080:80` |

**Safety:** DVWA is deliberately insecure. Bind its HTTP port to loopback rather than exposing it on every host interface. Avoid using any real credentials or sensitive data in this lab.

## 1. Pull the application image

```bash
docker pull vulnerables/web-dvwa
docker images
```

Pulling an image downloads it; it does not create a running container.

## 2. Run an ephemeral DVWA container

The `nauka` bridge network must already exist. I initially removed it while cleaning up the previous exercise and received `network nauka not found`. I checked the available networks and recreated it when needed:

```bash
docker network ls
docker network create nauka  # Only if missing
```

I ran DVWA with a host-local port mapping:

```bash
docker run --rm -it --name dvwa --net nauka \
  -p 127.0.0.1:8080:80 vulnerables/web-dvwa
```

Key flags:

| Flag | Purpose |
| --- | --- |
| `--rm` | Remove the container automatically once it exits |
| `-it` | Attach an interactive terminal |
| `--name dvwa` | Set a predictable container name |
| `--net nauka` | Attach to the existing `nauka` network |
| `-p 127.0.0.1:8080:80` | Forward host loopback port 8080 to container port 80 |

Because this command is **not** detached (`-d` is absent), I used another host terminal for `docker exec` and `docker cp`.

## 3. Enter the container and investigate an APT issue

```bash
docker exec -it dvwa /bin/bash
apt update && apt install nano
```

The installation failed. This DVWA image uses **Debian 9 Stretch**, whose former standard APT endpoints returned `404 Not Found`.

Inspection of the sources showed:

```text
deb http://deb.debian.org/debian stretch main
deb http://deb.debian.org/debian stretch-updates main
deb http://security.debian.org stretch/updates main
```

As a troubleshooting experiment, I backed up `sources.list` and pointed it to Debian's archived packages:

```bash
cp /etc/apt/sources.list /etc/apt/sources.list.bak
printf 'deb [check-valid-until=no] http://archive.debian.org/debian stretch main\n' > /etc/apt/sources.list
apt update
```

The `404` was resolved, but APT then reported expired/missing GPG keys (`EXPKEYSIG` and `NO_PUBKEY`) and rejected the repository. I **did not disable package signature verification** to force the install.

**Lesson:** Successfully reaching an old package archive does not guarantee that its metadata can still be authenticated. `apt update && apt install nano` stopped at the first failing command because `&&` only continues on success.

## 4. Edit a configuration file using `docker cp`

Instead of installing a new editor inside the outdated container, I completed the alternative exercise from the book: copy the PHP configuration file to the Docker host, edit it there, and copy it back.

Commands run on the **host**:

```bash
docker cp dvwa:/etc/php/7.0/apache2/php.ini .
ls -l php.ini
nano -w --linenumbers php.ini
docker cp php.ini dvwa:/etc/php/7.0/apache2/php.ini
```

The specific PHP configuration setting changed is **not recorded in these notes**, so I have not claimed a particular value. After copying the file back, I continued with the DVWA setup in the browser.

The book also shows restarting Apache from within the container after changes:

```bash
service apache2 restart
```

This is the documented command, **not an independently confirmed command from my terminal output**.

## 5. Verify the DVWA application

I opened `http://127.0.0.1:8080` from the Kali host, used **Create / Reset Database**, and successfully logged in to the DVWA interface. The available modules included intentionally vulnerable web features for further study.

I also noticed the `user_token` hidden input in the page HTML — a reminder that a CSRF token being present in source code is not, by itself, a vulnerability.

This chapter focused on **Docker operations**, not executing DVWA's web exploitation exercises.

## 6. Compare ephemeral and persistent containers

With `--rm`, stopping DVWA removed the container:

```bash
docker stop dvwa
docker ps -a
```

I then created a new container without `--rm`, running in the background:

```bash
docker run -itd --name dvwa --net nauka \
  -p 127.0.0.1:8080:80 vulnerables/web-dvwa

docker ps
docker stop dvwa
docker ps -a
docker start dvwa
docker ps
```

`docker run` creates and starts a container; `docker start` starts an **existing** container. Changes made solely in an ephemeral container's writable layer are lost when that container is removed. The host-side copy of `php.ini` remains on the host unless explicitly deleted.

## Lessons learned

- Images are templates; containers are running or stopped instances.
- `--rm` affects the container lifecycle, not its image.
- Port publishing follows `HOST_IP:HOST_PORT:CONTAINER_PORT`.
- `docker cp` can avoid installing additional tools in a legacy image.
- Old software images can reveal package-management and trust-chain problems.
- Deliberately vulnerable applications must be exposed only in a controlled lab.

## Evidence to add

- [ ] Screenshot of DVWA setup/login (sanitized)
- [ ] Output showing `docker ps` and the loopback-bound port
- [ ] Redacted APT errors and `docker cp` result

