# Docker Security Labs

**A Cyber Spiral project**

Practical notes from learning Docker on Kali Linux, with a focus on container lifecycle, networking, persistent storage, and security testing in a local lab.

## Contents

| Section | What it covers |
|---|---|
| [Docker basics](01-docker-basics/README.md) | Images, containers, lifecycle commands, interactive shells, and troubleshooting |
| [Docker networking](03-docker-networking/README.md) | Bridge networks, network inspection, container connectivity, and Docker DNS |
| [Metasploitable 2 lab](02-vulnerable-applications/metasploitable2/README.md) | Lab architecture, setup, and testing workflow |
| [VSFTPD 2.3.4 write-up](02-vulnerable-applications/metasploitable2/vsftpd-2.3.4.md) | Service discovery, Metasploit troubleshooting, and confirmed lab results |
| [DVWA lab](02-vulnerable-applications/dvwa/README.md) | DVWA setup, port mapping, Docker file transfers, and troubleshooting |
| [Kali GUI and VNC](06-kali-gui-vnc/README.md) | XFCE desktop in Docker, TightVNC server, and TigerVNC client |
| [Custom Docker Images](07-custom-docker-images/README.md) | Building Kali, Ubuntu, and Debian images using Dockerfiles; RUN, CMD, and ENTRYPOINT |
| [Docker Volumes & Persistent Storage](08-docker-volumes/README.md) | Named volumes, bind mounts, Nmap scan results, and troubleshooting incorrect mount paths |
| [Docker Compose & Multi-Container Applications](09-docker-compose/README.md) | WordPress, MySQL, Docker networking, volumes, and troubleshooting database initialization |

## Lab Environment

- **Host OS:** Kali Linux
- **Container engine:** Docker Engine 28.5.2+dfsg4 (observed during the exercises)
- **Container images:** Kali Linux, Ubuntu, Debian, Metasploitable 2, DVWA
- **Custom images:** Kali security toolkit, Ubuntu with Apache, Debian with Nmap
- **Tools:** Docker CLI, Nmap, Metasploit Framework, XFCE, TightVNC, TigerVNC Viewer
- **Documentation:** Markdown, Obsidian, GitHub

## Learning Approach

I document not only successful commands but also the errors I encounter, how I investigate them, and what I learn about security boundaries and tooling behavior.

My goal is to understand **why something works**, not just memorize commands.

These exercises are based on my own hands-on practice while working through Krzysztof Godzisz's Docker learning materials.

This repository is an independent record of my learning, **not a reproduction of the book**.

## Safety and Scope

Security testing is performed in my own controlled lab, using intentionally vulnerable targets where appropriate.

Metasploitable and DVWA are used for educational purposes only.

A normal user-defined Docker bridge network is **not automatically an internet-isolated sandbox**. Network access and exposure should be reviewed before running vulnerable targets.

No unauthorized testing of third-party systems is performed.

## Current Status

- [x] Image and container basics
- [x] User-defined Docker bridge networking
- [x] Local Metasploitable 2 / VSFTPD exploitation exercise
- [x] DVWA setup, Docker file transfers, and container lifecycle
- [x] Kali Linux GUI using XFCE and VNC
- [x] Building custom Docker images
- [x] Understanding CMD and ENTRYPOINT
- [x] Named volumes and persistent storage
- [x] Bind mounts and mount-path troubleshooting
- [x] Saving Nmap scan results outside temporary containers
- [x] Docker Compose and multi-container applications
- [ ] Further container-security and hardening experiments

## Next Steps

Explore Docker Compose by deploying a multi-container application, managing its networking and persistent storage, and documenting practical troubleshooting.

Continue building a reproducible security testing environment and improving my understanding of Docker security boundaries.
