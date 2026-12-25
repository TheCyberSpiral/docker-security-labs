# Docker Compose — Multi-Container Application Lab

## Overview

In this lab, I learned how to manage a multi-container application using Docker Compose.

I deployed WordPress and MySQL, configured persistent storage, explored Docker networking, and verified communication between services.

The most valuable part of this exercise was troubleshooting a MySQL initialization failure caused by insufficient disk space.

## 1. Lab Environment

| Component | Configuration |
|---|---|
| Host OS | Kali Linux |
| Docker Compose | 2.40.3-3 |
| Web application | WordPress |
| Database | MySQL 8.4 |
| WordPress access | `127.0.0.1:8080` |
| MySQL port | `3306/TCP` |
| Network driver | Bridge |
| Storage | Docker named volumes |

The application consists of two services:

- **WordPress** — the web application.
- **MySQL** — the database used by WordPress.

Both services are managed through a single `compose.yaml` file.

## 2. Docker Compose Basics

Before this lab, I created and managed individual containers using `docker run`.

Docker Compose allows me to define multiple services, networks, volumes, and configuration settings in one YAML file.

Useful commands:

```bash
docker compose version
docker compose config --quiet
docker compose up -d
docker compose ps
docker compose ps -a
docker compose logs database
```

### What I learned

- `services` defines application components.
- `depends_on` controls startup dependencies but does not automatically guarantee service readiness.
- `environment` passes configuration values to containers.
- `volumes` provides persistent storage.
- `networks` defines connectivity between services.
- `ports` controls how container ports are published on the host.

I also learned that `docker compose config --quiet` validates the configuration but does not guarantee that the application will run successfully.

## 3. Persistent Storage

The project uses two named volumes:

```text
wordpress-compose_database_data
wordpress-compose_wordpress_files
```

They store the MySQL data directory and WordPress files.

This means container recreation does not automatically delete application data.

**Important distinction:**

```bash
docker compose down
```

Removes the project's containers and Compose-managed network, while preserving named volumes by default.

```bash
docker compose down -v
```

Also removes named volumes declared in the Compose configuration, unless they are external.

I learned to check what a command will affect before deleting Docker resources.

## 4. Troubleshooting — MySQL Initialization Failure

This was the most important part of the exercise.

### Problem

After running:

```bash
docker compose up -d
```

WordPress started, but MySQL immediately stopped.

```text
wordpress-compose-database-1   Exited (1)
wordpress-compose-wordpress-1  Up
```

The WordPress container was running, but the database was unavailable.

### Investigation

I checked the MySQL logs:

```bash
docker compose logs database
```

The logs contained:

```text
Error writing file '/var/lib/mysql/auto.cnf'
OS errno 28 - No space left on device
```

The database could not complete its initialization because the host filesystem was full.

I checked disk usage:

```bash
df -h /
docker system df
docker system df -v
docker ps -a --size
```

The Kali Linux root filesystem had reached 100% usage.

### Finding the cause

The investigation revealed several large Docker resources:

- A custom Kali security image of approximately 7.5 GB.
- A Kali GUI container with approximately 3 GB of writable data.
- Additional images used by crAPI, DVWA, and other labs.

I decided to preserve my existing crAPI and DVWA environments.

Before removing the large custom Kali image, I saved its Dockerfile so I could rebuild the environment later if needed.

I removed the unused custom image and its old container.

However, this did not immediately free the expected disk space.

Further investigation showed that approximately 7.38 GB remained in Docker's build cache.

I removed unused build cache and checked disk usage again.

**Result:** Approximately 6 GB of free space became available, with filesystem usage reduced to 84%.

### Second problem — MySQL still failed

Even after freeing disk space, MySQL continued to exit.

The new error was:

```text
--initialize specified but the data directory
has files in it. Aborting.
```

The first failed initialization had left incomplete data in the database volume.

I inspected the volume and found:

```text
auto.cnf — 0 bytes
```

The file had been created but not successfully written.

### Solution

Because this was a new disposable lab database, I removed only the failed database container and its dedicated volume.

```bash
docker compose rm -f database
docker volume rm wordpress-compose_database_data
docker compose up -d database
```

**This procedure destroys the selected database volume and must not be used on a database containing valuable data.**

Docker recreated the volume, and MySQL completed initialization successfully.

The logs confirmed:

```text
MySQL init process done. Ready for start up.
ready for connections.
port: 3306
```

Both WordPress and MySQL were now running.

### Key troubleshooting lessons

1. Read application logs before changing configuration.
2. Check host resources when containers fail unexpectedly.
3. Removing an image does not necessarily release all associated build-cache storage.
4. A failed initialization may leave incomplete data behind.
5. Inspect a volume before considering its removal.
6. Resetting a disposable lab database is different from recovering production data.

## 5. Docker Networking

Initially, Docker Compose created the default project network:

```text
wordpress-compose_default
```

I then modified the Compose configuration to explicitly define a custom bridge network.

```yaml
networks:
  wordpress-network:
    driver: bridge
```

Both services were attached to this network.

Docker Compose created:

```text
wordpress-compose_wordpress-network
```

I inspected the network:

```bash
docker network inspect wordpress-compose_wordpress-network
```

The containers received these addresses during the exercise:

```text
WordPress: 172.21.0.3/16
MySQL:     172.21.0.2/16
```

These addresses are environment-specific and may change when containers or networks are recreated.

## 6. Docker DNS — Service Discovery

The WordPress application connects to MySQL using the service name:

```text
database:3306
```

Instead of hardcoding the database IP address, Docker's internal DNS resolves `database` to the appropriate container address.

I verified name resolution from inside the WordPress container:

```bash
docker compose exec wordpress getent hosts database
```

I also observed that the database address changed after the network configuration was updated:

```text
Before: 172.20.0.2
After:  172.21.0.2
```

The application could continue referring to the database by its service name.

**Key takeaway:** Container IP addresses are not reliable long-term identifiers. Service names provide a more flexible way to connect services within a Docker network.

## 7. Security Considerations

This exercise also highlighted several important security practices.

**Limit exposed ports**

WordPress was published only on the host loopback interface:

```yaml
ports:
  - "127.0.0.1:8080:80"
```

MySQL did not need a published host port because WordPress communicated with it through the internal Docker network.

**Protect credentials**

Demo database credentials should not be used in production or committed to a public repository.

For future projects, I want to practice separating configuration from secrets using environment files and appropriate secret-management mechanisms.

**Protect persistent data**

Named volumes survive container recreation, but they are not automatically protected against deletion.

Access control, backups, and careful resource management are still necessary.

**Monitor system resources**

A full host filesystem can interrupt database initialization and other container operations.

Disk capacity is part of the reliability and security of a containerized environment.

## 8. Commands Worth Remembering

| Command | Purpose |
|---|---|
| `docker compose config --quiet` | Validate Compose configuration |
| `docker compose up -d` | Start project services in the background |
| `docker compose ps -a` | Show all project containers |
| `docker compose logs database` | Investigate database logs |
| `docker network inspect` | Inspect networks and connected containers |
| `docker compose exec` | Execute commands inside a running service |
| `docker system df -v` | Inspect Docker disk usage |
| `docker builder prune -a` | Remove unused build cache |
| `docker compose down` | Remove project containers and networks while preserving named volumes |

## Personal Takeaway

This lab was much more than deploying WordPress and MySQL.

I started with a simple Docker Compose configuration and ended up troubleshooting disk exhaustion, build-cache storage, an incomplete database initialization, and Docker networking.

The most useful lesson was learning to investigate the actual cause of a failure instead of repeatedly restarting containers or changing configuration without evidence.

Understanding how services, networks, and volumes work together makes Docker much more useful for building reproducible security testing environments.
