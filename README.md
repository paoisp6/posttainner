# Lab 18.2 - Docker Swarm (2 Nodes) + Portainer (Re-run)

This folder contains redacted evidence from a fresh re-run of Lab 18.2 on the local VMware lab.

## Live status (re-run)
- Manager: `lab-server` (192.168.52.129) - Swarm Leader
- Worker: `swarm-node1` (192.168.52.21) - Swarm Worker
- Stack `shop`: `shop_whoami` 4/4, `shop_web` 2/2 (worker constraint), `shop_vault` 1/1
- Stack `portainer`: `portainer_agent` 2/2 (global), `portainer_portainer` 1/1
- Checks: `https://192.168.52.129:9443` = 200, `http://192.168.52.129:8088` = 200, `http://192.168.52.129:8089` = 200

See `25-rerun-live-status.txt` for the captured live command output.

## Files
- `00-REPORT.md` - lab report/summary
- `stack.yaml`, `portainer.yaml` - stack definitions used
- `01`-`24` / screenshots - evidence artifacts
- `25-rerun-live-status.txt` - live verification from this re-run

## Notes
- Swarm join tokens were redacted (`SWMTKN-1-REDACTED`).
- Passwords/secrets were redacted from evidence files.
