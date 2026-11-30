# Kali Linux GUI in a Docker Container — XFCE and VNC (Chapter 8)

## Objective

Install a graphical **XFCE desktop** in a Kali Linux Docker container and access it remotely through VNC from my main Kali host.

I completed this lab while working through Krzysztof Godzisz's Docker learning materials. I used **TigerVNC Viewer** instead of the **Vinagre** client in the book because `vinagre` was not available via APT on my host.

## Architecture

```text
Main Kali Linux host (CyberSpiral)
  └── TigerVNC Viewer → 127.0.0.1:5800
                              │
                              ▼ Docker port mapping
      Docker container: kali-gui / TCP 5900
        └── TightVNC server, display :0
              └── XFCE graphical desktop
```

The container shares the Docker host's Linux kernel but has its own container processes, filesystem layer, and default hostname.

## 1. Pull the image and create the container

Commands run on the **Kali host**:

```bash
docker pull kalilinux/kali-rolling

docker run -itd --name kali-gui \
  -p 127.0.0.1:5800:5900 \
  kalilinux/kali-rolling

docker exec -it kali-gui /bin/bash
```

The book maps `5800:5900`; I bound the published port to `127.0.0.1` to avoid exposing a VNC service to other machines by default.

| Component | Port or display |
| --- | --- |
| Viewer connection on host | `127.0.0.1:5800` |
| VNC port inside container | `5900` |
| VNC display number | `:0` |

**Security note:** Traditional VNC connections do not encrypt all session traffic. This setup is intended for local laboratory use only.

## 2. Install the graphical environment and VNC server

Commands run **inside the container** as root:

```bash
apt update && apt upgrade
apt install kali-desktop-xfce tightvncserver
```

I then configured the session:

```bash
export USER=root
vncpasswd
tightvncserver :0 -geometry 1366x768 -depth 24
```

`vncpasswd` sets a password for **VNC access**, not a new Linux system-user password. The actual password is intentionally not documented.

Key flags:

- `:0` — VNC desktop display zero (normally TCP port 5900).
- `-geometry 1366x768` — virtual desktop resolution.
- `-depth 24` — color depth.

The server reported:

```text
xauth: file /root/.Xauthority does not exist
New 'X' desktop is 1aecf7f7e2d7:0
Creating default startup script /root/.vnc/xstartup
Starting applications specified in /root/.vnc/xstartup
```

The initial `.Xauthority` message did **not** prevent the VNC server from starting. Most importantly, I later confirmed that the GUI actually displayed successfully.

## 3. Connect from the host

The book uses **Vinagre** as the VNC client. On my Kali host, APT returned:

```text
Error: Unable to locate package vinagre
```

I used TigerVNC Viewer instead. Commands run on the **host**:

```bash
sudo apt update
sudo apt install tigervnc-viewer
vncviewer 127.0.0.1::5800
```

In the TigerVNC command, `::5800` specifies the **TCP port** explicitly rather than a VNC display number.

**Observed result:** The connection succeeded and the graphical desktop inside `kali-gui` appeared in the viewer.

## 4. Verify the environment boundary

I opened a terminal inside the VNC desktop and compared it with a shell obtained via:

```bash
docker exec -it kali-gui /bin/bash
```

Both terminals accessed **the same container** and returned consistent identity information. By contrast, the main Kali user `CyberSpiral` belongs to the **host** environment.

A VNC viewer is just a client: closing its window does **not** automatically stop Docker or the TightVNC server. Docker remains responsible for the container's lifecycle.

To check the container from the host:

```bash
docker ps
```

## Lessons learned

- A container can provide a complete graphical desktop, not just a command-line process.
- `docker exec` and VNC are different interfaces to the **same container**.
- A VNC server runs inside the container; a viewer runs on the host.
- Docker port mapping bridges a host-local port to a service in a container.
- Replacing an unavailable client does not require changing the server protocol.
- GUI applications inside containers are not automatically full virtual machines.

## Evidence to add

- [ ] Screenshot of the VNC desktop (avoid displaying private information)
- [ ] `docker ps` showing `kali-gui`
- [ ] A short log excerpt confirming the TightVNC display

