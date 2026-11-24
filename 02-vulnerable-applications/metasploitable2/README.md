# Metasploitable 2: Docker-Based Security Lab

## Goal

Create a controlled, local environment with an attacker container and a deliberately vulnerable target, then practice service enumeration and vulnerability validation.

## Architecture

```text
Kali Linux host (Docker Engine)
└── User-defined bridge network: nauka
    ├── kali           → Nmap and Metasploit
    └── metasploitable → deliberately vulnerable services
```

In the recorded session, Docker assigned `172.18.0.2` to the Kali attacker container and `172.18.0.3` to the Metasploitable target. These addresses are examples from **this session only**.

## Environment preparation

The following commands correspond to the lab setup:

```bash
docker network create nauka

docker run -itd --name kali --net nauka \
  kalilinux/kali-rolling /bin/bash

docker run -itd --name metasploitable --net nauka \
  tleemcjr/metasploitable2:latest \
  sh -c "/bin/services.sh && bash"

docker ps
docker container inspect kali
docker container inspect metasploitable
```

**Important:** This is a deliberately vulnerable third-party image. Check its provenance and configuration before reuse; don't publish its ports to the host or internet. A standard Docker bridge network may still allow outbound traffic. For a higher-assurance lab, apply appropriate isolation and firewall restrictions.

## Tools inside the attacker container

```bash
docker exec -it kali /bin/bash
apt update && apt install -y nmap
apt update && apt install -y metasploit-framework
```

These package commands assume the interactive shell inside the Kali container is running as root. Installing them on the Kali **host** would be a different operation.

## Workflow

1. Confirm both containers are running and in the intended network.
2. Resolve the target by container name.
3. Enumerate exposed services with Nmap.
4. Investigate a specific vulnerable service.
5. Validate findings using a suitable Metasploit target/payload combination.
6. Document the result and its privilege scope.

## Completed exercise

[VSFTPD 2.3.4 backdoor exploitation — write-up](vsftpd-2.3.4.md)

## Lessons learned

- Docker's user-defined bridge supports name resolution (`metasploitable` → target IP).
- A successful exploitation session inside a container does **not** automatically mean root access to the Docker host.
- An exploit module's selected target and payload change its required settings.

## Evidence

Add **sanitized screenshots** to `screenshots/` only after checking for sensitive information. The textual findings are already documented in the linked write-up.
