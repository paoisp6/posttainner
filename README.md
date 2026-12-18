# Lab 18.2 - Docker Swarm (2 Nodes) + Portainer

This repository contains a reusable Docker Swarm lab setup (2 nodes) with Portainer, plus redacted evidence from a successful re-run.

## What this deploys

- **Swarm cluster**: 1 manager + 1 worker
- **Stack `shop`** (`stack.yaml`)
  - `whoami` (`traefik/whoami:v1.10.2`) - 4 replicas, exposed on port `8088`
  - `web` (`nginx:1.27-alpine`) - 2 replicas, exposed on port `8089`, constrained to worker nodes
  - `vault` (`alpine:3.20`) - 1 replica on manager, mounts Swarm secret `db_password`
- **Stack `portainer`** (`portainer.yaml`)
  - `portainer/agent` - global (runs on every node)
  - `portainer/portainer-ce` - 1 replica on manager, exposed on port `9443` (HTTPS)

## Repository contents

- `stack.yaml` - Swarm stack for `shop` (whoami/web/vault)
- `portainer.yaml` - Swarm stack for Portainer Agent + Portainer CE
- `25-rerun-live-status.txt` - live verification output from the re-run
- `00-REPORT.md` and `01`-`24` / screenshots - lab evidence (redacted)

## Prerequisites

- 2 Linux machines/VMs with Docker Engine installed (1 manager, 1 worker)
- Network connectivity between nodes (Swarm ports: TCP `2377`, TCP/UDP `7946`, UDP `4789`)
- Open app ports as needed: `8088`, `8089`, `9443`

> Note: Swarm does not support `live-restore=true`. If enabled, set `"live-restore": false` in `/etc/docker/daemon.json` and restart Docker before `docker swarm init/join`.

## Quick start (for others)

Run these commands on your own machines (replace IPs/hostnames with yours).

### 1) Initialize Swarm on the manager

```bash
# On manager node
docker swarm init --advertise-addr <MANAGER_IP>

# Show worker join command/token
docker swarm join-token worker
```

### 2) Join the worker

```bash
# On worker node (use the command printed by the manager)
docker swarm join --token <WORKER_TOKEN> <MANAGER_IP>:2377 --advertise-addr <WORKER_IP>
```

### 3) Verify nodes (manager)

```bash
docker node ls
```

### 4) Create the required secret (manager)

`stack.yaml` expects an external secret named `db_password`:

```bash
printf '%s' 'change-me' | docker secret create db_password -
```

### 5) Deploy stacks (manager)

```bash
docker stack deploy -c stack.yaml shop
docker stack deploy -c portainer.yaml portainer
```

### 6) Verify deployment (manager)

```bash
docker node ls
docker stack services shop
docker stack services portainer

curl -I http://<MANAGER_IP>:8088/
curl -I http://<MANAGER_IP>:8089/
curl -k -I https://<MANAGER_IP>:9443/
```

Expected (example): `whoami` 4/4, `web` 2/2, `vault` 1/1, `portainer_agent` global on all nodes, `portainer_portainer` 1/1.

## Access

- Whoami (routing mesh): `http://<MANAGER_IP>:8088/`
- Nginx web (routing mesh): `http://<MANAGER_IP>:8089/`
- Portainer UI (HTTPS): `https://<MANAGER_IP>:9443/`

On first Portainer setup, create the admin user in the web UI.

## Cleanup

```bash
docker stack rm portainer shop
docker secret rm db_password
# wait until stack resources are removed, then:
docker swarm leave --force    # on worker (and manager if you want to fully reset)
```

## Re-run evidence (this lab environment)

The included evidence was captured in a local VMware lab re-run:

- Manager: `lab-server` (`192.168.52.129`)
- Worker: `swarm-node1` (`192.168.52.21`)
- Result: all services healthy (`shop` 7/7 tasks, `portainer` 2/2 agent + 1/1 server)

## Security notes

- Swarm join tokens in evidence files were redacted (`SWMTKN-1-REDACTED`).
- Passwords/secrets were redacted from evidence files.
- Replace sample values (IPs, secret value, credentials) with your own when deploying.
