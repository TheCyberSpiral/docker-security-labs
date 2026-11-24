# Docker Networking Lab

## Objective

Understand Docker network drivers and test communication between containers on a user-defined bridge network.

## Network drivers studied

| Driver | Main idea |
| --- | --- |
| `bridge` | Network for containers, typically on one host |
| `host` | Shares the host's network namespace on supported Linux setups |
| `none` | No regular external network connection |
| `overlay` | Connects services/containers across Docker hosts, commonly with Swarm |
| `macvlan` | Allows containers to appear as distinct devices on a LAN |

The hands-on exercises focused on **bridge networking**. The other drivers were studied conceptually.

## Commands and observations

### View and create networks

```bash
docker network ls
docker network create mojasiec
docker network inspect mojasiec
```

I verified that `mojasiec` was created with the `bridge` driver.

### Create containers for network testing

```bash
docker run -itd --name kali1 kalilinux/kali-rolling /bin/bash
docker run -itd --name kali2 kalilinux/kali-rolling /bin/bash
docker network inspect bridge
```

### Connect and disconnect an existing container

```bash
docker network connect mojasiec kali1
docker network connect mojasiec kali2
docker network disconnect bridge kali2
```

A container can belong to multiple Docker networks at the same time. Disconnecting one does not automatically remove its other connections.

### Inspect network assignments

```bash
docker container inspect kali1
docker network inspect mojasiec
```

### Test connectivity

From inside a running container:

```bash
docker exec -it kali1 /bin/bash
# Inside the container (install fping if needed):
fping kali2
```

On a user-defined bridge network, Docker provides embedded DNS resolution for container names. Addresses such as `172.18.0.3` are **lab-specific**, not values to hard-code in reusable procedures.

## Common mistakes I encountered

- Typed `kalil` (letter `l`) instead of `kali1` (number `1`) and received `No such container`.
- Initially confused `docker network create` (create a network) with `docker network connect` (attach a container to an existing network).
- Learned that creating a new network **and** attaching an existing container requires two separate Docker commands.

## Security takeaway

User-defined networks help organize and separate workloads, but network attachment is not the same as a complete security boundary. Review published ports, outbound connectivity, and container privileges when setting up vulnerable labs.

## To expand in future

- [ ] Record an anonymized `docker network inspect` output
- [ ] Add evidence of name resolution and connectivity tests
- [ ] Compare behavior before and after disconnection
