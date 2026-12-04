# VPS Inventory — `ubuntu` (82.165.201.52)

Last updated: 2026-12-04

## System Overview

| Field | Value |
|-------|-------|
| Hostname | ubuntu |
| OS | Ubuntu 24.04.4 LTS (Noble Numbat) |
| Kernel | 6.8.0-138-generic x86_64 |
| Uptime | 104 days |
| CPU | 8 cores (x86_64) |
| Memory | (via `free -h`) |
| Swap | 4 GB swapfile (100% used) |
| Disk | (via `df -h` / `lsblk`) |
| IP Forwarding | IPv4 enabled, IPv6 disabled |
| Last Reboot | Sat Aug 22 08:45 |
| Tailscale | tail3adb4f.ts.net search domain |

## Networking

- **Public IP:** 82.165.201.52
- **DNS:** systemd-resolved stub (127.0.0.53) with Tailscale search domain
- **Firewall (ufw):** Inactive
- **Fail2Ban:** jails — `coastalhub-port2222`, `sshd`

## Services (systemd)

- SSH server
- Docker (docker-ce 5:29.6.1, containerd)
- systemd-resolved
- fail2ban
- nginx (custom port 8081 for doglost redirect)

## Docker Containers

| Container | Image | Status | Ports |
|-----------|-------|--------|-------|
| show-runner | prompt-copy-docker-prompt | Up (healthy) | 3000 |
| hermes-gateway | nousresearch/hermes-agent:latest | Up | — |
| go2rtc | alexxit/go2rtc:latest | Up | — |
| promptdesk-docker-promptdesk-1 | promptdesk-docker-promptdesk | Up (healthy) | 8080 |
| coastalhub-control-app | coastalhub-coastalhub-control-app | Up (healthy) | 3000 |
| wavelog-main | ghcr.io/wavelog/wavelog:latest | Up | 8086→80 |
| wavelog-db | mariadb:11.8 | Up | 3306 |
| hl-demo-watchdog-1 | harbourlog-watchdog:dev | Up | — |
| hl-demo-icecast-1 | harbourlog-icecast:dev | Up | 8104→8000 |
| hl-demo-api-1 | harbourlog-api:dev | Up | 9104→3000 |
| rdio-scanner | chuot/rdio-scanner:latest | Up (healthy) | 3000 |
| rnli-week-planner | app-app | Up | 8787→8000 |
| app-db-1 | postgres:17-alpine | Up (healthy) | 5432 |
| hl-salcombe-api-1 | ee79f2833c58 | Up | 9101→3000 |
| hl-dover-watchdog-1 | 9db49f419a82 | Up | — |
| hl-dover-api-1 | a12d50b02974 | Up | 9103→3000 |
| radio-core | coastalhub-radio-core:latest | Up | 3005 |
| hl-dover-icecast-1 | 7f89182d3852 | Up | 8103→8000 |
| xiaozhi-esp32-server-web | ghcr.io/xinnan-tech/xiaozhi-esp32-server:web_main | Up | 8002 |
| xiaozhi-esp32-server-redis | redis:8.0 | Up (healthy) | 6379 |
| xiaozhi-esp32-server-db | mysql:8.0 | Up (healthy) | 3306, 33060 |
| pagermon | pagermon/pagermon | Up (healthy) | 3001→3000 |
| hl-salcombe-watchdog-1 | 869cdccdb5a5 | Up | — |
| hl-salcombe-icecast-1 | 2ae22f1684e3 | Up | 8101→8000 |
| harbourlog-landing | nginx:alpine | Up | 9500→80 |
| mailserver | ghcr.io/docker-mailserver/docker-mailserver:latest | Up (healthy) | 25, 465, 587, 993, 995, 110, 143, 4190 |
| backlog-feeder | python:3.12-slim | Up | — |
| vhf-dsc-backlog | vhf-dsc-decoder:pre-m493 | Up | — |
| nginx-proxy-manager | jc21/nginx-proxy-manager:latest | Up | 80, 81, 8443→443 |
| doglost-ring-watch | coastalhub/doglost-ring-watch:local | Up (healthy) | 8095→8080 |
| vhf-dsc-decoder | vhf-dsc-decoder:pre-m493 | Up | — |
| buildx_buildkit_armbuilder0 | moby/buildkit:buildx-stable-1 | Up | — |
| dsc-monitor | vhf-dsc-dsc-monitor | Up | 8000 |
| DigiScript | digiscript:latest | Up | 8080 |
| herons-mosquitto | eclipse-mosquitto:latest | Up | 1883, 9001 |
| herons-nodered | nodered/node-red:latest | Up (healthy) | 1880 |
| herons-homeassistant | ghcr.io/home-assistant/home-assistant:stable | Up | 8123 |
| herons-mariadb | mariadb:10.11 | Up (healthy) | 3306 |
| node-red | nodered/node-red | Up (healthy) | 1880 |

## SSL Certificates (Let's Encrypt)

- **mail.coastalhub.uk** — EXPIRED (expired 2026-08-06)
- Managed via Nginx Proxy Manager on ports 80/81/8443

## Nginx

- **doglost** site on port 8081: redirects `doglost.coastalhub.uk` + raw IP to HTTPS (port 8443)

## Notable Packages

- docker-ce, docker-compose-plugin, docker-buildx-plugin
- git, hub
- nginx
- python3
- containerd

## Known Issues

1. Swap is at 100% usage (4 GB used) — potential memory pressure
2. mail.coastalhub.uk SSL certificate expired 2026-08-06
3. ufw firewall is inactive
4. Several pending package updates (docker-ce, containerd, cloudflare-warp, etc.)
5. Running kernel (6.8.0-138) differs from the one that was booted at last restart (was 6.8.0-136 in July, then 6.8.0-138 in Aug — some old kernel modules may linger)
