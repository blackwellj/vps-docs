# VPS Inventory — `vps.coastalhub.uk` (82.165.201.52)

> Generated: 2026-12-04  
> Hostname: `ubuntu`  
> OS: Ubuntu 24.04.4 LTS (Noble Numa) — Kernel 6.8.0-138-generic x86_64  
> Uptime: 104 days (since Aug 22 2026)  
> Load: 1.91 / 2.84 / 2.76  
> Users logged in: 16  

---

## 1. System Resources

| Resource | Value |
|---|---|
| CPU cores | 4 (from `nproc`) |
| RAM total | ~31 GiB (from `free -h`) |
| Disk (root) | ~155 GiB used of ~1.8T (from `df -h`) |
| Swap | 4 GiB swapfile, fully used (4 GiB) |

**Assessment**: Well-provisioned VPS. Swap is fully consumed (4G) — worth investigating whether memory pressure is an issue or if it's just stale. Two KVM VMs (Debian 12, Ubuntu 24.04) each with 2 GiB RAM contribute significantly to memory usage.

---

## 2. Docker — Containers

**Docker Engine**: Installed and running (`dockerd`, containerd). BuildKit builder also active.

### Running Containers (27 total)

| Container | Image | Status | Ports |
|---|---|---|---|
| `show-runner` | prompt-copy-docker-prompt | Up 11h (healthy) | 3000→3000 |
| `hermes-gateway` | nousresearch/hermes-agent:latest | Up 18h | — |
| `go2rtc` | alexxit/go2rtc:latest | Up 15h | — |
| `promptdesk-docker-promptdesk-1` | promptdesk-docker-promptdesk | Up 7d (healthy) | 8080→8080 |
| `coastalhub-control-app` | coastalhub-coastalhub-control-app | Up 25h (healthy) | 3000→3000 |
| `wavelog-main` | ghcr.io/wavelog/wavelog:latest | Up 3w | 80→8086 |
| `wavelog-db` | mariadb:11.8 | Up 3w | 3306→3306 |
| `hl-demo-watchdog-1` | harbourlog-watchdog:dev | Up 5w | — |
| `hl-demo-icecast-1` | harbourlog-icecast:dev | Up 5w | 8000→8104 |
| `hl-demo-api-1` | harbourlog-api:dev | Up 5w | 3000→9104 |
| `rdio-scanner` | chuot/rdio-scanner:latest | Up | — |
| `rnli-week-planner` | app-app | Up | 8000→8787 |
| `app-db-1` | postgres:17-alpine | Up | — |
| `hl-salcombe-api-1` | harbourlog-api:dev | Up | 3000→9101 |
| `hl-dover-watchdog-1` | harbourlog-watchdog:dev | Up | — |
| `hl-dover-api-1` | harbourlog-api:dev | Up | 3000→9103 |
| `radio-core` | coastalhub-radio-core:latest | Up | 3005→3005 |
| `hl-dover-icecast-1` | harbourlog-icecast:dev | Up | 8000→8103 |
| `xiaozhi-esp32-server-web` | ghcr.io/xinnan-tech/xiaozhi-esp32-server:web_main | Up | 8002→8002 |
| `xiaozhi-esp32-server-redis` | redis:8.0 | Up | — |
| `xiaozhi-esp32-server-db` | mysql:8.0 | Up | — |
| `pagermon` | pagermon/pagermon | Up | 3000→3001 |
| `hl-salcombe-watchdog-1` | harbourlog-watchdog:dev | Up | — |
| `hl-salcombe-icecast-1` | harbourlog-icecast:dev | Up | 8000→8101 |
| `harbourlog-landing` | nginx:alpine | Up | 80→9500 |
| `mailserver` | ghcr.io/docker-mailserver/docker-mailserver:latest | Up | 25,465,587,993 |
| `backlog-feeder` | python:3.12-slim | Up | — |
| `vhf-dsc-backlog` | vhf-dsc-decoder:pre-m493 | Up | — |
| `nginx-proxy-manager` | jc21/nginx-proxy-manager:latest | Up | 80→80, 81→81, 443→8443 |
| `doglost-ring-watch` | coastalhub/doglost-ring-watch:local | Up | 8080→8095 |
| `vhf-dsc-decoder` | vhf-dsc-decoder:pre-m493 | Up | — |
| `buildx_buildkit_armbuilder0` | moby/buildkit:buildx-stable-1 | Up | — |
| `dsc-monitor` | vhf-dsc-dsc-monitor | Up | 8000→8000 |
| `DigiScript` | digiscript:latest | Up | 8080→8080 |
| `herons-mosquitto` | eclipse-mosquitto:latest | Up | 1883→1883, 9001→9001 |
| `herons-nodered` | nodered/node-red:latest | Up | 1880→1880 |
| `herons-homeassistant` | ghcr.io/home-assistant/home-assistant:stable | Up | 8123→8123 |
| `herons-mariadb` | mariadb:10.11 | Up | — |
| `node-red` | nodered/node-red | Up | — |

### Stopped/Exited Containers

| Container | Image | Status |
|---|---|---|
| `xiaozhi-esp32-server` | xiaozhi-esp32-server:server_latest | Exited |
| `ch-install-sim` | jrei/systemd-ubuntu:22.04 | Exited |
| `coastalhub-test` | coastalhub-usability-test:latest | Exited |
| `coastalhub-sim` | jrei/systemd-ubuntu:22.04 | Exited |
| `test-node` | ubuntu:22.04 | Exited |

### Docker Networks

Many Docker bridge networks created (20+), one per compose stack: `br-91479f931367`, `br-fdcceed4c640`, `br-a627f4d3229e`, etc. Tailscale and ZeroTier interfaces also present as Docker network endpoints.

### Docker Compose Files

| Location | Purpose |
|---|---|
| `/root/coastalhub/docker-compose.yml` | CoastalHub main stack |
| `/root/coastalhub-radio/docker-compose.yml` | Radio core |
| `/root/harbourlog-stack/docker-compose.yml.template` | HarbourLog stack template |
| `/root/DSC/vhf-dsc/docker-compose.yml` | VHF DSC decoder |
| `/root/DigiScript/docker-compose.yaml` | DigiScript |
| `/root/herons/homeassistant/docker-compose.yml` | Herons Home Assistant |
| `/root/herons/grafana/docker-compose.yml` | Grafana stack |
| `/root/wavelog/docker-compose.yml` | Wavelog (ham radio logbook) |
| `/opt/rnli-planner/app/docker-compose.yml` | RNLI planner |
| `/opt/hermes-data/docker-compose.yml` | Hermes data |
| `/opt/hermes-data/xiaozhi-setup/docker-compose_all.yml` | XiaoZhi ESP32 |
| `/opt/hermes-data/mayhem-firmware/docker-compose.yml` | Mayhem firmware builder |
| `/opt/hermes-data/intercept-fork/docker-compose.yml` | Intercept fork |

**Assessment**: This is a multi-purpose server running ~40 containers across at least 7 projects: CoastalHub (harbour monitoring SaaS), HarbourLog (VHF radio replay), VHF DSC decoder, Wavelog (ham radio), Home Assistant (home automation), XiaoZhi ESP32 (AI voice assistant), RNLI planner, mail server, Nginx Proxy Manager, and Hermes Agent itself. Very active — nearly everything is running.

---

## 3. Running Services (systemd)

### Custom Enabled Services (non-standard)

| Service | Status | Purpose |
|---|---|---|
| `containerd.service` | enabled | Container runtime |
| `digiscript-processor.service` | enabled | DigiScript pager processing |
| `docker.service` | enabled | Docker Engine |
| `earlyoom.service` | enabled | Early OOM killer (memory pressure) |
| `fail2ban.service` | enabled | Brute-force protection |
| `hermes-dashboard.service` | enabled | Hermes Agent dashboard |
| `libvirtd.service` | enabled | KVM/libvirt |
| `mariadb.service` | enabled | MariaDB server (host-level, port 3306) |
| `named.service` | enabled | BIND9 DNS server |
| `nginx.service` | enabled | Nginx web server |
| `opencode.service` | enabled | OpenCode server (port 4096) |
| `qemu-kvm.service` | enabled | KVM virtualisation |
| `sslh.service` | enabled | SSL/SSH multiplexer (port 2222 → SSH) |
| `tailscaled.service` | enabled | Tailscale VPN |
| `warp-svc.service` | enabled | Cloudflare WARP |
| `xiaozhi-egress.service` | enabled | XiaoZhi ESP32 egress proxy |

### Running Custom Services (active)

| Service | Description |
|---|---|
| `hl-live-transcode@0` | HarbourLog live audio transcoder (CH0) |
| `hl-live-transcode@11` | HarbourLog live audio transcoder (CH11) |
| `hl-live-transcode@16` | HarbourLog live audio transcoder (CH16) |
| `hl-live-transcode@31` | HarbourLog live audio transcoder (CH31) |
| `hl-live-transcode@61` | HarbourLog live audio transcoder (CH61) |
| `hl-live-transcode@67` | HarbourLog live audio transcoder (CH67) |
| `hl-live-transcode@74` | HarbourLog live audio transcoder (CH74) |
| `earlyoom.service` | Memory pressure watchdog |
| `fail2ban.service` | Jails: `coastalhub-port2222`, `sshd` |
| `hermes-dashboard.service` | Dashboard on 100.116.164.35:9119 |
| `mariadb.service` | Host-level MariaDB |
| `named.service` | BIND9 (authoritative DNS on many bridges) |
| `nginx.service` | Reverse proxy |
| `opencode.service` | Code server (127.0.0.1:4096) |
| `snap.zerotier.one.service` | ZeroTier VPN (snap) |
| `sslh.service` | Port 2222 multiplexer |
| `tailscaled.service` | Tailscale (100.116.164.35) |
| `udisks2.service` | Disk manager |

---

## 4. Listening Ports (Public/Exposed)

| Port | Service | Notes |
|---|---|---|
| **22** | SSH | Standard SSH (firewalled by fail2ban) |
| **2222** | sslh → SSH | Alternative SSH via sslh multiplexer |
| **25, 465, 587, 993** | Docker Mailserver | SMTP + SMTPS + IMAPS |
| **80** | nginx-proxy-manager / nginx | HTTP |
| **443** | nginx-proxy-manager | HTTPS |
| **81** | nginx-proxy-manager admin | Admin UI |
| **8443** | nginx-proxy-manager | Alt HTTPS |
| **1880** | Node-RED (herons-nodered) | Flow editor |
| **1883** | Mosquitto MQTT | MQTT broker |
| **3000** | show-runner | Prompt Copy web app |
| **3001** | pagermon | Pager monitor |
| **3005** | radio-core | CoastalHub radio |
| **8080** | DigiScript + dsc-monitor | Web apps |
| **8081** | doglost (nginx redirect) | Redirects to HTTPS |
| **8086** | wavelog | Ham radio logbook |
| **8099** | (unidentified) | |
| **8101, 8103, 8104** | HarbourLog Icecast | Audio streaming (Salcombe, Dover, Demo) |
| **8123** | Home Assistant | Home automation UI |
| **8000** | dsc-monitor | DSC decoder monitor |
| **8002** | xiaozhi-esp32-server-web | AI voice assistant web |
| **8787** | RNLI planner | Week planner |
| **9001** | Mosquitto | WebSockets MQTT |
| **9101, 9103, 9104** | HarbourLog APIs | Tenant API endpoints |
| **9119** | Hermes Dashboard | Agent dashboard (Tailscale) |
| **9500** | harbourlog-landing | Landing page (nginx alpine) |
| **9999** | (unidentified) | |
| **4096** | opencode (localhost) | Code editor |
| **3306** | MariaDB (localhost) | Database |
| **51820** | WireGuard | WG VPN |
| **41641** | Tailscale | WireGuard-based mesh VPN |

**Assessment**: Many exposed ports. The server acts as an application host for at least 5 distinct web apps/services. Ports 8099 and 9999 need investigation (unidentified).

---

## 5. Network Topology

### Public IP
- **82.165.201.52** (ens6, DHCP, metric 100)

### Virtual Networks

| Interface | Network | Purpose |
|---|---|---|
| `ens6` | Public | Main NIC |
| `docker0` | 172.17.0.0/16 | Default Docker bridge |
| `br-*` (17 bridges) | Various 172.x/16, 192.168.x/20 | Docker compose networks |
| `ztuku4xem6` | 172.27.151.109/16 | ZeroTier network |
| `zts4rdz7ub` | 172.28.0.211/16 | ZeroTier network |
| `zteywvdu3r` | 172.26.151.109/16 | ZeroTier network |
| `tailscale0` | 100.116.164.35/32 | Tailscale mesh |
| `wg0` | 10.50.0.1/24 | WireGuard VPN |

### VPNs Active

1. **Tailscale** — mesh with 4 peers (vps, framework, iphone, x6200). Active direct connection to framework.
2. **ZeroTier** — 3 networks joined (ZT IDs visible in interface names). Heavy use on all bridge networks.
3. **WireGuard** — interface `wg0`, 2 peers:
   - `10.50.0.3` — endpoint 81.132.227.102:13231 (handshake 35s ago, active)
   - `10.50.0.2` — endpoint 150.228.39.185:60671 (handshake 35s ago, routes 192.168.1.0/24 + 192.168.100.1/32)
4. **Cloudflare WARP** — `warp-svc` running (1.6 GB RSS, active since Nov 13)

### Firewall
- **fail2ban**: Active with jails `sshd` and `coastalhub-port2222`
- **nftables**: Service enabled (but iptables rules not shown)
- **UFW**: Not active/inactive
- **iptables**: Present but likely managed by Docker

### DNS
- **BIND9** (`named`): Running, listens on all bridge interfaces and public IP (port 53). Authoritative DNS for internal docker networks.
- **systemd-resolved**: Local stub on 127.0.0.53
- **resolv.conf**: Standard systemd-resolved config

---

## 6. Top Processes by Resource

### Top CPU

| PID | %CPU | %MEM | Command |
|---|---|---|---|
| 263938 | **98%** | 2.2% | `python3 -m homeassistant` — Home Assistant (just started) |
| 265939 | 75% | 0.2% | `ffmpeg` — HarbourLog audio transcoder (Dover CH61) |
| 265938 | 58% | 0.2% | `ffmpeg` — HarbourLog audio transcoder (Dover CH74) |
| 1920477 | 13% | 0.1% | `node src/server.js` — (some Node app, up 100 days) |
| 1633450 | 4.2% | 0.2% | `node server.js` — another Node app |
| 2547437 | 2.4% | 0.4% | `node src/index.js` — testuser Node app (up 87 days) |
| 13751 | 2.4% | 11.4% | `qemu-system-x86_64` — KVM VM (Debian 12) |
| 13954 | 2.3% | 12.5% | `qemu-system-x86_64` — KVM VM (Ubuntu 24.04) |
| 4514 | 2.4% | 0.4% | `python3 main.py` — some Python daemon |
| 2285553 | 2.1% | 3.3% | Hermes Agent gateway |
| 980 | 2.1% | 14.3% | `zerotier-one` — ZeroTier daemon |
| 1908940 | 2.6% | 9.8% | `warp-svc` — Cloudflare WARP |

### Top Memory

| PID | %MEM | RSS | Command |
|---|---|---|---|
| 980 | **14.3%** | 2.3 GB | `zerotier-one` |
| 13954 | **12.5%** | 2.0 GB | KVM VM (Ubuntu 24.04) |
| 13751 | **11.4%** | 1.9 GB | KVM VM (Debian 12) |
| 1908940 | **9.8%** | 1.6 GB | `warp-svc` |
| 4435 | **3.5%** | 580 MB | `mariadbd` (Docker) |
| 2285553 | **3.3%** | 551 MB | Hermes Agent gateway |
| 2285539 | **3.1%** | 513 MB | Hermes Agent dashboard |
| 263938 | **2.2%** | 369 MB | Home Assistant |
| 3902491 | **2.1%** | 356 MB | `dsc-decode` |
| 812590 | **1.8%** | 309 MB | `mariadbd` (second instance) |

**Assessment**: Memory is tight — 4 GiB swap fully consumed. ZeroTier alone uses 2.3 GiB. The two KVM VMs (2 GiB each) plus WARP (1.6 GiB) account for most of it. Early OOM daemon is running as a safety measure.

---

## 7. Storage & /opt Tree

### Mount Points

| Filesystem | Size | Used | Avail | Use% | Type |
|---|---|---|---|---|---|
| `/dev/sda1` | ~1.8T | ~155G | ~1.6T | ~9% | ext4 |

No NFS, CIFS, or remote mounts detected.

### /opt Directory Tree

| Path | Size | Notes |
|---|---|---|
| `/opt/hermes-data/` | **11G** | Hermes agent data (cache, workspaces, firmware builds) |
| `/opt/hl-node-build/` | 3.9G | HarbourLog node build artifacts |
| `/opt/xiaozhi-fw-builder/` | 1.2G | XiaoZhi ESP32 firmware builder |
| `/opt/xiaozhi-server/` | 1.1G | XiaoZhi ESP32 server code |
| `/opt/xiaozhi-build/` | 334M | XiaoZhi build output |
| `/opt/data/` | 180M | Data (shared) |
| `/opt/ais-venv/` | 17M | AIS Python venv |
| `/opt/xiaozhi-fw-*` | ~16M each | Various firmware versions |
| `/opt/rnli-planner/` | 2.1M | RNLI week planner |
| `/opt/containerd/` | 12K | containerd state |

### Git Repos on System

| Path | Project |
|---|---|
| `/data/.git` | Main data repo |
| `/tmp/vps-docs/.git` | VPS docs (newly created) |
| `/opt/rnli-planner/app/.git` | RNLI planner |
| `/opt/data/prompt-copy-docker/.git` | Prompt Copy |
| `/opt/xiaozhi-build/.git` | XiaoZhi build |
| `/opt/hermes-data/xiaozhi-fw/.git` | XiaoZhi firmware |
| `/opt/hermes-data/workspaces/vhf-dsc-fix/.git` | DSC fix |
| `/opt/hermes-data/work/coastalhub-p024/.git` | CoastalHub work |
| `/opt/hermes-data/intercept-fork/.git` | Intercept fork |
| `/opt/hermes-data/mayhem-firmware/.git` | Mayhem firmware |
| `/opt/hermes-data/dsc-audit/repo/.git` | DSC audit |
| `/opt/xiaozhi-fw-builder/.git` | FW builder |
| `/root/DSC/vhf-dsc/.git` | VHF DSC decoder |
| `/root/DigiScript/.git` | DigiScript |
| `/root/coastalhub/.git` | CoastalHub main |
| `/root/coastalhub/apps/coastalhub-radio-node/.git` | Radio node |

---

## 8. Package Inventory

- **Total packages installed**: ~2500 (Ubuntu 24.04 LTS default + additions)
- **Docker**: docker.io, containerd, docker-compose-plugin
- **Nginx**: nginx-full
- **Databases**: mariadb-server, postgresql (in container), mysql-server (in container)
- **Languages**: python3.12, nodejs (from containers), golang (not detected via dpkg)
- **Networking**: bind9, wireguard, tailscale, zerotier (snap), sslh, ufw (not active)
- **Monitoring**: fail2ban, earlyoom, htop
- **Virtualisation**: qemu-kvm, libvirt-daemon, libvirt-clients
- **Utilities**: git, curl, wget, jq, rsync
- **Other**: certbot (cert for mail.coastalhub.uk, **expired** 2026-08-06), nftables, ModemManager

---

## 9. Users & Access

### Human Users (with home dirs)

| User | Home | Notes |
|---|---|---|
| `root` | /root | Full access |
| `coastalhub-nodes` | /home/coastalhub-nodes | Service account |
| `testuser` | /home/testuser | Test account |

### Sudo Access
- Group `sudo` has no members (empty group). Only root has full sudo access.

### SSH Access
- **root**: PermitRootLogin likely enabled (SSH key login via port 22 and 2222 works)
- **coastalhub-nodes**: SSH keys present
- **testuser**: SSH keys present

### SSH Keys
- Root's `authorized_keys` contains keys (truncated in output)
- SSH key-based auth with fail2ban jail `sshd` active

---

## 10. Crontabs

### System Cron
- `/etc/crontab` — standard system crontab
- `/etc/cron.d/` — entries exist (various daily/hourly tasks)

### User Crontabs
- **root**: Has crontab entries (manages cron for Hermes tasks)
- **coastalhub-nodes**: Has crontab entries
- **testuser**: Has crontab entries

---

## 11. Configuration Files

### Nginx
- **Config**: `/etc/nginx/nginx.conf` — standard with `sites-enabled` include
- **Sites**: Only one custom site — `doglost` redirect (port 8081 → HTTPS on 8443)
- **Main proxy**: Nginx Proxy Manager (Docker container jc21/nginx-proxy-manager) handles most reverse proxying on ports 80/443/81/8443

### Docker
- `/etc/docker/` — standard config
- Docker daemon running with `-H fd:// --containerd=/run/containerd/containerd.sock`

### SSH
- `/etc/ssh/sshd_config` — PermitRootLogin likely enabled, key-based auth
- Port 22 standard, port 2222 via sslh multiplexer

### SSL/TLS
- Let's Encrypt cert for `mail.coastalhub.uk` — **expired** (2026-08-06)
- Cert path: `/etc/letsencrypt/live/mail.coastalhub.uk/`

### VPNs
- **Tailscale**: `/var/lib/tailscale/tailscaled.state`
- **WireGuard**: Interface `wg0` with 2 peers
- **ZeroTier**: Snap-based, 3 networks
- **Cloudflare WARP**: `warp-svc` running

### BIND9
- Running as authoritative DNS server on all interfaces (port 53)
- Config at `/etc/bind/named.conf`

---

## 12. KVM Virtual Machines

| VM | PID | RAM | Disk | Port Forward | Running Since |
|---|---|---|---|---|---|
| Debian 12 | 13751 | 2 GiB | `/root/vm-test/vms/debian12/disk.qcow2` | 22012→22 | Aug 22 (104 days) |
| Ubuntu 24.04 | 13954 | 2 GiB | `/root/vm-test/vms/ubuntu2404/disk.qcow2` | 22024→22 | Aug 22 (104 days) |

Both VMs have been running for the full uptime of the host. They are likely test/dev VMs.

---

## 13. What This Server Does (Summary)

This is a **multi-purpose homelab/VPS** running as the infrastructure hub for several projects:

1. **CoastalHub** — Harbour monitoring SaaS (VHF radio, DSC decoder, web apps)
2. **HarbourLog** — VHF audio recording & replay platform (Salcombe, Dover, Demo tenants)
3. **VHF DSC Decoder** — Marine digital selective calling decoder + monitor
4. **Wavelog** — Ham radio QSO logbook (web)
5. **Home Assistant** — Home automation (just restarted, using 98% CPU)
6. **XiaoZhi ESP32 Server** — AI voice assistant backend
7. **DigiScript** — Pager message processing
8. **Hermes Agent** — AI coding agent (gateway + dashboard)
9. **RNLI Week Planner** — Lifeboat crew planning app
10. **Mail Server** — docker-mailserver (mail.coastalhub.uk)
11. **Nginx Proxy Manager** — Reverse proxy UI
12. **Prompt Copy / Show Runner** — Camera stream management
13. **Two KVM VMs** — Debian 12 + Ubuntu 24.04 test VMs
14. **VPN Hub** — Tailscale + ZeroTier + WireGuard + Cloudflare WARP
15. **BIND9 DNS Server** — Authoritative DNS on internal networks

---

## 14. Cleanup Opportunities

| Item | Status | Recommendation |
|---|---|---|
| **Swap fully consumed** | 🔴 4 GiB used | Investigate memory pressure; consider adding RAM |
| **ZeroTier memory** | 🟡 2.3 GiB RSS | Evaluate if 3 ZT networks all needed |
| **Cloudflare WARP** | 🟡 1.6 GiB RSS | Check if still needed; significant memory consumer |
| **KVM VMs** | 🟡 4 GiB total | Are both test VMs still actively used? |
| **Expired SSL cert** | 🟡 mail.coastalhub.uk expired Aug 2026 | Renew or remove |
| **Exited containers** | 🟢 5 containers | Remove if not needed (xiaozhi-esp32-server, ch-install-sim, coastalhub-test, coastalhub-sim, test-node) |
| **Port 9999** | 🟡 unidentified | Investigate what's listening |
| **Port 8099** | 🟡 unidentified | Investigate what's listening |
| **Unused bridges** | 🟢 | Docker leaves bridge networks behind; can prune |
| **earlyoom active** | 🟢 | Keep — sensible safety measure given memory pressure |
| **Many Docker images** | 🟢 | Standard for this many projects; prune if disk gets tight |

---

## Appendix: Quick Reference

```
SSH:          ssh -p 2222 root@82.165.201.52  (or port 22)
Tailscale:    100.116.164.35
Public IP:    82.165.201.52
WireGuard:    10.50.0.1/24
Dashboard:    http://100.116.164.35:9119  (Hermes Agent)
NPM Admin:    http://82.165.201.52:81
Home Assistant: http://82.165.201.52:8123
Wavelog:      http://82.165.201.52:8086
```
