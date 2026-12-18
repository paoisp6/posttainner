# ລາຍງານ Lab 18.2 — Docker Swarm 2 Node + Portainer

ວັນທີ: 2026-12-08
ຜູ້ເຮັດ: sysadmin (root)
ສະພາບ: **ສຳເລັດທຸກຂັ້ນຕອນ 1–11**

---

## 1. ສະພາບແວດລ້ອມ

| ລາຍການ | Manager | Worker |
|---|---|---|
| Hostname | `lab-server` | `swarm-node1` |
| IP (VMnet8) | `192.168.52.129/24` | `192.168.52.21/24` |
| Docker | 29.10.1 | 29.10.1 |
| Swarm role | Leader / Manager | Worker |
| Node ID | `kibzkj64c6jcgds8v5qx4x3wn` | `qyfg5kd0wu8q55lmpm1y25vp5` |
| vCPU / RAM | 2 / 1.5 GB | 2 / 1.5 GB |

- ເຄືອຂ່າຍ: VMware NAT `VMnet8 = 192.168.52.0/24`, gateway `.2`
- ປັບ IP ຈາກປຶ້ມ (`192.168.200.x`) ມາເປັນ subnet ຕົວຈິງ `192.168.52.x`
- Worker ສ້າງຈາກ clone ຂອງ manager (current state) ເພາະບໍ່ມີ snapshot `clean-install`
- ຕັ້ງ MAC ໃໝ່ / machine-id ໃໝ່ / SSH host keys ໃໝ່ / hostname ໃໝ່ ໃຫ້ clone
- ufw ເປີດທັງສອງເຄື່ອງ ພ້ອມກົດ `2377/tcp 7946/tcp 7946/udp 4789/udp` ຈາກ `192.168.52.0/24`
- `live-restore=false` ທັງສອງເຄື່ອງກ່ອນ `swarm init` (Swarm ບໍ່ຍອມໃຫ້ live-restore ເປີດ)

## 2. ຂັ້ນຕອນທີ່ເຮັດ

### 2.1 ສ້າງ Cluster
```bash
docker swarm init --advertise-addr 192.168.52.129 --default-addr-pool 10.20.0.0/16
# ເທິງ worker (join token ຖືກປິດໃນລາຍງານນີ້)
docker swarm join --token SWMTKN-1-**** 192.168.52.129:2377 --advertise-addr 192.168.52.21
```
ຜົນ: `docker node ls` ສະແດງ 2 node **Ready / Active**, manager ເປັນ **Leader**

### 2.2 Deploy Stack (`/root/swarm/stack.yaml`)
- `shop_whoami` — `traefik/whoami:v1.10.1` 4 replicas, port `8088:80`, limits 0.25 CPU / 64M
- `shop_web` — `nginx:1.27-alpine` 2 replicas, port `8089:80`, constraint `node.role == worker`
- ຜົນ: `shop_whoami 4/4` (2 ຕໍ່ node), `shop_web 2/2` (worker ເທົ່ານັ້ນ)

### 2.3 ທົດສອບ Routing Mesh ຈາກ Windows
- ຖາມ `http://192.168.52.21:8088` 8 ຄັ້ງ → ໄດ້ 4 hostnames ຕ່າງກັນ (container ຢູ່ທັງສອງ node)
- ຖາມ `http://192.168.52.129:8088` 4 ຄັ້ງ → ໄດ້ 4 hostnames ຄົບ
- `http://192.168.52.21:8089` → **200**
- ສະຫຼຸບ: ຖາມ worker ແຕ່ໄດ້ຄຳຕອບຈາກ container ເທິງ manager = ingress routing mesh ເຮັດວຽກ

### 2.4 Scale
- `docker service scale shop_whoami=6` → 6/6 (3 ຕໍ່ node)
- ກັບເປັນ 4 → 4/4 (2 ຕໍ່ node)

### 2.5 Rolling Update + Rollback
- ປ່ຽນ `v1.10.1 → v1.10.2` ຜ່ານ `docker stack deploy`
  - `update_config: parallelism 1, delay 10s, order start-first, failure_action rollback, monitor 20s`
  - Probe ຈາກ guest 384 ຄັ້ງ: **200 ທັງ 384** (ບໍ່ມີ downtime), `UpdateStatus.State=completed` ໃນ ~88 ວິນາທີ
- ທົດສອງ image ເສຍ `traefik/whoami:v9.99`
  - probe 135 ຄັ້ງ: **200 ທັງ 135**
  - `UpdateStatus.State = rollback_completed`, image ກັບມາ `v1.10.2`
  - task ທີ່ pull ບໍ່ໄດ້ຖືກ `Rejected` ແຕ່ service ບໍ່ຂາດ

### 2.6 Drain / Active
- `docker node update --availability drain swarm-node1`
  - `shop_whoami` ຍ້າຍ 4/4 ໄປ manager
  - `shop_web` ເປັນ **Pending** ພ້ອມເຫດຜົນ `no suitable node (1 node not available)` ເພາະ constraint `node.role == worker`
- `--availability active` → `shop_web 2/2` ກັບມາ worker
- `docker service update --force shop_whoami` → ກະຈາຍ 2/2 ຄືນ

### 2.7 ຈຳລອງ Node ດັບ (hard power off worker)
- ກວດພົບ node **Down ພາຍໃນ 4 ວິນາທີ**
- task ຍ້າຍມາ manager ຄົບ 4 ພາຍໃນ ~11 ວິນາທີ
- Probe ຈາກ Windows 263 ຄັ້ງ: **261 × 200**, ມີພຽງ **2 × 000** ຕອນ transition ແລ້ວກັບ 200
- ເປີດ worker ຄືນ → Ready, force update → 2/2 ກະຈາຍຄືນ

### 2.8 Secret + Service `vault`
```bash
printf '%s' 'REDACTED_SECRET' | docker secret create db_password -
```
- `docker secret inspect` ບໍ່ສະແດງຄ່າ (ມີແຕ່ Name/ID `1sbqbp6tcj21rxqgg98tj3cyi`)
- ໃນ container: `/run/secrets/db_password` ເປັນ tmpfs, ອ່ານໄດ້ `REDACTED_SECRET`
- service `shop_vault` (alpine 3.20, sleep infinity) ຢູ່ manager 1/1

### 2.9 Portainer
- `portainer_agent` global **2/2**, `portainer_portainer` replicated **1/1**, HTTPS 9443 → **200**
- Portainer 2.45 ຮຽກຮ້ອງ **setup token** ຈາກ log (`X-Setup-Token`) ຈຶ່ງສ້າງ admin ໄດ້
- Admin: `admin` / `REDACTED_PASSWORD` (ຢ່າງໜ້ອຍ 12 ຕົວ)
- ສ້າງ environment `primary` ປະເພດ **Swarm** (`tcp://tasks.agent:9001`)
- Scale `shop_whoami` ຜ່ານໜ້າເວັບ 4 → **6/6** ແລ້ວຢືນຢັນດ້ວຍ CLI: `REPLICAS 6/6` ກະຈາຍ 3/3
- Screenshot: Dashboard, Cluster visualizer, Services 6/6

## 3. ການກວດຜົນສຸດທ້າຍ (ກ່ອນ cleanup)

| # | ການກວດ | ຜົນ |
|---|---|---|
| 0 | Scale ຜ່ານ Portainer | `shop_whoami 6/6`, 3 lab-server + 3 swarm-node1 |
| 1 | Cluster | `lab-server Ready Active Leader`, `swarm-node1 Ready Active` |
| 2 | Services | `shop_vault 1/1`, `shop_web 2/2`, `shop_whoami 6/6` |
| 3 | Tasks ທັງສອງ node | 3 + 3 |
| 4 | Update ຫຼ້າສຸດ | `rollback_completed` (ຫຼັກຖານໃນ `11-auto-rollback.txt`; ຫຼັງ deploy/scale ຄືນ Swarm ລຶບ field ນີ້) |
| 5 | Secret ໃນ container | `REDACTED_SECRET` |
| 6 | Portainer | agent global 2/2, server 1/1, HTTPS **200** |

## 4. ການຍ້ອນຄືນ / Cleanup (ຂັ້ນຕອນທີ 11)

```bash
docker stack rm portainer shop
docker secret rm db_password
docker volume rm portainer_portainer_data
docker node rm --force swarm-node1
docker swarm leave --force
# restore live-restore=true ແລ້ວ restart docker
```
ຜົນສຸດທ້າຍ:
- Manager: **`swarm=inactive live-restore=true`**
- Worker: `swarm=inactive live-restore=true` ແລ້ວ **poweroff** (ເກັບ VM ໄວ້)
- Registry ຂອງ Lab 18.1 ບໍ່ຖືກແຕະຕ້ອງ (container ຢູ່ສະຖານະ Exited ຄືເກົ່າ)

## 5. ບັນຫາທີ່ພົບ ແລະ ການແກ້ໄຂ

1. **ບໍ່ມີ snapshot `clean-install`** → ໃຊ້ທາງເລືອກໃນປຶ້ມ: clone ຈາກ current state, ແລ້ວ reset identity (machine-id, SSH keys, hostname, IP)
2. **`vmrun clone` ສ້າງ vmx ຜິດ** (duplicate `ethernet0.addressType`) → ລຶບແຖວຊ້ຳ ແລະ ຕັ້ງ MAC ໃໝ່
3. **`hostnamectl` ຜ່ານ vmrun ລົ້ມ** (`Failed to connect to bus`) → ແກ້ດ້ວຍ `/etc/hostname` + `hostname`
4. **Portainer 2.45 ຕ້ອງການ setup token** → ດຶງ `setup_token=...` ຈາກ `docker service logs` ແລ້ວສົ່ງ header `X-Setup-Token`
5. **Browser ໃນ app ບໍ່ຮັບ cert ຕົນເອງ** → ເປີດ HTTP 9000 ຊົ່ວຄາວເພື່ອຖ່າຍຮູບ (ລຶບອອກພ້ອມ stack ແລ້ວ; ໃນລະບົບຈິງຄວນໃຊ້ HTTPS + cert ທີ່ເຊື່ອຖື)
6. **ບໍ່ມີ `/etc/docker/daemon.json.bak-lab18b`** → ແກ້ `live-restore` ກັບເປັນ `true` ໂດຍກົງ, validate OK, restart, ຢືນຢັນ `live-restore=true`
7. **RAM ເຄື່ອງແມ່ຕຶງ** → ຫຼຸດ worker ເປັນ 1536 MB ແລະ ບໍ່ເປີດ VM ອື່ນລະຫວ່າງ Lab

## 6. ຄຳຕອບຄຳຖາມທ້າຍ Lab

### 1) Windows ຖາມ `192.168.52.21:8088` ແຕ່ໄດ້ຄຳຕອບຈາກ container ເທິງ lab-server — ເສັ້ນທາງ ແລະ port ໃດ?
Swarm ໃຊ້ **ingress routing mesh**: ເມື່ອ publish `8088:80` ທຸກ node ຈະເປີດ port 8088 ແລະ ຮັບ traffic ແທນ task ໃດກໍໄດ້.
ເສັ້ນທາງ: Windows → `192.168.52.21:8088` → docker-proxy/ingress ຂອງ worker → **overlay ingress network (VXLAN, UDP 4789)** → task ຂອງ `shop_whoami` ທີ່ຢູ່ manager → ຕອບກັບຜ່ານເສັ້ນທາງເດີມ.
Port ສຳຄັນ: **8088/tcp** (published), **4789/udp** (VXLAN data plane), **7946/tcp+udp** (gossip/control), **2377/tcp** (management, ບໍ່ໃຊ້ໃນ data path).

### 2) ເປັນຫຍັງ `shop_web` ເປັນ Pending ຕອນ drain ແຕ່ `shop_whoami` ບໍ່ເປັນ? ຂຽນ placement ແນວໃດໃຫ້ຍືດຫຍຸ່ນກວ່າ?
`shop_web` ມີ constraint ແຂງ `node.role == worker`; ເມື່ອ worker ດຽວຖືກ drain ຈຶ່ງບໍ່ມີ node ໃດຜ່ານເງື່ອນໄຂ → Pending. `shop_whoami` ບໍ່ມີ constraint ຈຶ່ງຖືກຍ້າຍໄປ manager ໄດ້.
ວິທີທີ່ຍືດຫຍຸ່ນກວ່າ:
```yaml
deploy:
  placement:
    constraints:
      - node.labels.tier == frontend   # ໃຊ້ label ແທນ role
    preferences:
      - spread: node.labels.zone       # ກະຈາຍຕາມ zone
```
ຫຼືຖ້າຕ້ອງການຢູ່ worker ແທ້ໆ ໃຫ້ມີ worker ຢ່າງໜ້ອຍ 2 ເຄື່ອງ ແລະ drain ທີລະໜ່ວຍ; ຫຼືໃຊ້ `preferences` ເພື່ອບໍ່ໃຫ້ເປັນ hard failure.

### 3) Cluster ມີ manager 1 ເຄື່ອງ — ຖ້າ lab-server ດັບ ຈະເກີດຫຍັງ? ຄວນມີ manager ຈັກເຄື່ອງ ແລະ ເປັນຫຍັງຕ້ອງເປັນເລກຄີກ?
- Task ທີ່ກຳລັງແລ່ນຢູ່ worker **ສືບຕໍ່ແລ່ນ** ແລະ ຮັບ traffic ຜ່ານ routing mesh ໄດ້ຊົ່ວຄາວ.
- ແຕ່ **ບໍ່ສາມາດ deploy/scale/update ໃໝ່**, ບໍ່ມີການ reschedule task ທີ່ຕາຍ, ແລະ ຖ້າ task ຢູ່ manager ເອງກໍຫາຍ.
- Manager ດຽວ = ບໍ່ມີ high availability; ຕ້ອງ **restore snapshot** ຫຼືສ້າງ cluster ໃໝ່.
- ໃນລະບົບຈິງຄວນມີ **3 ຫຼື 5 manager** (ຄີກ) ເພາະ Raft quorum ຕ້ອງການສຽງສ່ວນຫຼາຍ: 3 ທົນໄດ້ 1 ເຄື່ອງ, 5 ທົນໄດ້ 2 ເຄື່ອງ; ເລກຄູ່ຈະເຮັດໃຫ້ split-brain ແລະ ສູນເສຍ quorum ງ່າຍ.

### 4) `order: start-first` ແລະ `failure_action: rollback` ເຮັດວຽກຮ່ວມກັນແນວໃດ ຈຶ່ງເຮັດໃຫ້ loop ຈາກ Windows ບໍ່ເຫັນ error?
- `start-first`: ເລີ່ມ task ໃໝ່ **ກ່ອນ** ຢຸດ task ເກົ່າ → task ເກົ່າຍັງຮັບ traffic ຢູ່, ຈຶ່ງບໍ່ມີ downtime.
- ຖ້າ task ໃໝ່ pull image ບໍ່ໄດ້/ລົ້ມ, ຫຼັງ `monitor: 20s` Swarm ຕັດສິນວ່າ update ລົ້ມແລ້ວ → `failure_action: rollback` ກູ້ spec ເກົ່າກັບມາ (rollback parallelism 2) ໂດຍທີ່ task ເກົ່າຍັງຢູ່.
- ຜົນ: ລູກຄ້າເຫັນແຕ່ 200 ຕະຫຼອດ; ຫຼັກຖານ: 384/384 ແລະ 135/135 ເປັນ 200.

### 5) ເປັນຫຍັງ scale ຜ່ານ Portainer ຈຶ່ງຫາຍໄປເມື່ອ `docker stack deploy` ຄືນ? ທີມຄວນມີກົດແນວໃດ?
`docker stack deploy` ເປັນ **declarative**: ມັນ apply spec ຈາກ `stack.yaml` (replicas 4) ທັບສະຖານະ runtime ທີ່ແກ້ຜ່ານ UI/API (6). Portainer ເຕືອນວ່າ stack ຖືກສ້າງນອກ Portainer ຈຶ່ງຄວບຄຸມໄດ້ຈຳກັດ.
ກົດຂອງທີມ:
- **Git + `stack.yaml` ເປັນ source of truth**; ການປ່ຽນຖາວອນຕ້ອງແກ້ໄຟລ໌ + commit + review + deploy.
- ໃຊ້ UI/CLI ສຳລັບ **ເບິ່ງ ແລະ ແກ້ຊົ່ວຄາວ (debug)** ເທົ່ານັ້ນ ແລ້ວບັນທຶກກັບໃນໄຟລ໌ທັນທີ.
- ຖ້າຈຳເປັນຕ້ອງແກ້ດ່ວນ: ແກ້ UI → ຢືນຢັນ → ອັບເດດ `stack.yaml` ໃຫ້ກົງກັນໃນຮອບດຽວກັນ.

## 7. ບັນຊີຫຼັກຖານ (Lab18_2_evidence)

| ໄຟລ໌ | ເນື້ອໃນ |
|---|---|
| `01-manager-prep.txt` | ກຽມ manager (live-restore, ufw, RAM) |
| `02-net-manager.txt`, `03-net-worker.txt` | ກວດເຄືອຂ່າຍ/DNS ສອງຝັ່ງ |
| `04-worker-identity.txt` | hostname/IP/machine-id ຂອງ clone |
| `05-swarm-init.txt`, `06-swarm-join.txt` | ສ້າງ cluster |
| `07-stack-deploy.txt`, `08-stack-ready-routingmesh.txt` | deploy + routing mesh |
| `09-scale-tasks.txt` | scale 6 → 4 |
| `10-rolling-update.txt` | rolling v1.10.1 → v1.10.2 (384/384 = 200) |
| `11-auto-rollback.txt` | v9.99 → `rollback_completed` (135/135 = 200) |
| `12-drain-active.txt` | drain/active + web Pending |
| `13-node-down.txt`, `14-node-back.txt`, `15-probe-node-down.txt` | node ດັບ + probe (261/263 = 200) |
| `16-secret-vault.txt` | secret + `/run/secrets` |
| `17-portainer-deploy.txt`, `18-portainer-env-scale-api.txt` | Portainer deploy + scale ຜ່ານ API |
| `19-final-verification.txt` | Final Verification 6 ຂໍ້ |
| `20-scale-4-before-ui.txt` | ກັບ replicas ເປັນ 4 ກ່ອນ scale ຜ່ານ UI |
| `21-cleanup-stacks.txt` | stack/secret/volume/node/swarm cleanup |
| `22-restore-live-restore.txt` | restore `live-restore=true` |
| `23-worker-leave.txt`, `24-worker-restore.txt` | worker ອອກ swarm + restore |
| `Screenshot1-dashboard.jpeg` | Portainer Dashboard (2 nodes, 5 services) |
| `Screenshot2-visualizer.jpeg` | Cluster visualizer (task ຢູ່ node ໃດ) |
| `Screenshot3-scale-6.jpeg` | Services ສະແດງ `shop_whoami 6/6` |
| `stack.yaml`, `portainer.yaml` | ໄຟລ໌ deploy ຕົ້ນສະບັບ |

> ໝາຍເຫດ: Join token ຖືກປິດ (****) ໃນລາຍງານນີ້ຕາມກົດຂອງ Lab.
