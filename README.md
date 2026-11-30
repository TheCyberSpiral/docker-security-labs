# Docker Security Labs

**A Cyber Spiral project**

Practical notes from learning Docker on Kali Linux, with a focus on container lifecycle, networking, and security testing in a local lab.

## Contents

| Section | What it covers |
| --- | --- |
| [Docker basics](01-docker-basics/README.md) | Images, containers, lifecycle commands, interactive shells, and troubleshooting |
| [Docker networking](03-docker-networking/README.md) | Bridge networks, network inspection, container connectivity, and Docker DNS |
| [Metasploitable 2 lab](02-vulnerable-applications/metasploitable2/README.md) | Lab architecture, setup, and testing workflow |
| [VSFTPD 2.3.4 write-up](02-vulnerable-applications/metasploitable2/vsftpd-2.3.4.md) | Service discovery, Metasploit configuration issue, and confirmed lab result |
| [DVWA lab](02-vulnerable-applications/dvwa/README.md) | DVWA setup, port mapping, docker cp, Debian Stretch troubleshooting, and container lifecycle |
| [Kali GUI and VNC](06-kali-gui-vnc/README.md) | XFCE desktop in Docker, TightVNC server, TigerVNC client, and remote desktop connectivity |

## Lab environment

- Host OS: Kali Linux
- Container engine: Docker Engine 28.5.2+dfsg4 (observed during the exercises)
- Container images: `kalilinux/kali-rolling`, `ubuntu`, `hello-world`, and `tleemcjr/metasploitable2:latest`
- Tools: Docker CLI, Nmap, Metasploit Framework
- Notes: Obsidian / Markdown
- Container images: `kalilinux/kali-rolling`, `ubuntu`, `hello-world`, `tleemcjr/metasploitable2:latest`, and `vulnerables/web-dvwa`
- Tools: Docker CLI, Nmap, Metasploit Framework, XFCE, TightVNC, TigerVNC Viewer

## Learning approach

I document not only successful commands but also the errors I encounter, how I investigate them, and what I learn about security boundaries and tooling behavior.

These exercises are based on my own hands-on practice while working through Krzysztof Godzisz's Docker learning materials. This repository is an independent record, **not a reproduction of the book**.

## Safety and scope

All security testing described here was carried out against a deliberately vulnerable container in my own lab. Never expose Metasploitable services to an untrusted network. A normal user-defined Docker bridge network is **not automatically an internet-isolated sandbox**; network access and exposure should be reviewed before running vulnerable targets. No third-party systems are in scope.

## Current status

- [x] Image and container basics
- [x] User-defined Docker bridge networking
- [x] Local Metasploitable 2 / VSFTPD exploitation exercise
- [x] DVWA setup, Docker file transfers, and container lifecycle
- [x] Kali Linux GUI in Docker using XFCE and VNC
- [ ] More labs and defensive analysis

## Next steps

Document additional labs, explore container-hardening concepts, and improve the reproducibility of the testing environment.
