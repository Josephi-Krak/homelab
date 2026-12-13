# Homelab: Proxmox home server

A small home server I run on an old office PC. It provides network-wide DNS ad blocking, secure remote access, a media server, and a dashboard. Nothing is exposed to the internet.

> Built with Claude Code as my assistant. I planned the layout, directed each step, and ran and verified everything on the real hardware. Running since April 2026.

All IP addresses, hostnames, account names and keys are left out of this repo on purpose.

## Hardware

| Part | Detail |
|---|---|
| Machine | Fujitsu ESPRIMO P420 (used office PC) |
| CPU | Intel i5-4590S, 4 cores, Quick Sync for video transcoding |
| RAM | 16 GB |
| SSD | 250 GB: Proxmox OS + container/VM disks |
| HDD | 1 TB: media storage, passed through to the media VM |
| Network | Onboard 100 Mb/s Ethernet (known bottleneck, see below) |

## Layout

```mermaid
flowchart TB
    internet((Internet)) -.->|no open ports| router[Home router]
    remote[My phone / laptop away from home] -->|Tailscale VPN| ts

    subgraph host[Proxmox VE host]
        ts[LXC: Tailscale<br/>subnet router]
        dns[LXC: AdGuard Home<br/>DNS + ad blocking]
        npm[LXC: Nginx Proxy Manager<br/>local domain names]
        dash[LXC: Homarr<br/>dashboard]
        media[VM: Media<br/>Jellyfin in Docker]
    end

    router --- host
    lan[Home devices] -->|DNS queries| dns
    lan -->|service.home| npm
    npm --> dash
    npm --> media
```

| Guest | Type | RAM | Purpose |
|---|---|---|---|
| Tailscale | LXC | 256 MB | VPN subnet router: reach the home network from anywhere without opening ports |
| AdGuard Home | LXC | 256 MB | DNS for the whole LAN, blocks ads/trackers. Details: [docs/adguard-dns.md](docs/adguard-dns.md) |
| Nginx Proxy Manager | LXC | 512 MB | Reverse proxy, so services get names like `dashboard.home` instead of IP:port |
| Homarr | LXC | 512 MB | Dashboard with links/status for every service (Docker) |
| Media | VM | 4 GB | Jellyfin media server in Docker, hardware transcoding via Intel Quick Sync (VAAPI) |

Small services run as **LXC containers** (low overhead). The media server runs in a full **VM** because it needs the HDD passed through and its own Docker setup.

## Security

- **No open WAN ports.** All remote access goes through Tailscale.
- **SSH key-only.** Password login is disabled.
- **fail2ban** on SSH: 5 failed attempts = 1 hour ban.
- **Proxmox firewall** on. The web UI (8006) and SSH (22) only accept connections from the LAN and the Tailscale range.
- **Unused services off.** rpcbind disabled (port 111 closed).

## Backups

| Layer | What | How often | Kept |
|---|---|---|---|
| 1. On the server | Proxmox `vzdump` of all containers + the media VM (snapshot mode, zstd) | Quarterly, scheduled job | Last 2 sets |
| 2. My PC | `rsync` pull of the backup files over SSH, cron job | Quarterly, after the server job | Last 4 sets |
| 3. External SSD | Manual copy from the PC | When I remember to | n/a |

- The 1 TB media disk is excluded from backups on purpose (replaceable content, too big).
- A full set is about 18 GB.
- I also saved the host config (`/etc`) and the installed package list, so the host itself could be rebuilt.

## Problems found and fixed

| Problem | Cause | Fix |
|---|---|---|
| Media VM and dashboard found stopped during a check-up | They had no "start at boot" set, so they stayed off after the host rebooted | Set `onboot=1` and started them |
| Old dashboard container deprecated | Upstream project moved to a new image | Replaced it with the maintained image, removed the old container |
| Home devices skipping the ad blocker | Router hands out a second, unfiltered DNS server | Diagnosed from AdGuard query logs (see [docs/adguard-dns.md](docs/adguard-dns.md)); router change pending |
| Guests hitting the DNS rate limit | Limit was 20 req/s for the whole LAN | Changed to 100 req/s per device |

## Maintenance

- **Health check-ups:** all guests running, disk usage per pool, pending updates, SMART status of both drives.
- **HDD:** about 7 years of power-on hours. SMART still passes with 0 bad sectors, but I'm watching it and plan to replace it.
- **Updates:** host and containers are updated with `apt`; Docker images are pulled and recreated.

## What I'd improve next

- [ ] Swap the 100 Mb/s onboard NIC for a gigabit PCIe card. It limits streaming and backup speed.
- [ ] Fix the router DHCP so AdGuard is the only DNS server it hands out.
- [ ] Make backups to the external drive automatic instead of manual.
- [ ] Replace the aging HDD.

## Tools used

Proxmox VE · LXC · KVM · Debian · Docker · Tailscale · AdGuard Home · Nginx Proxy Manager · Homarr · Jellyfin · fail2ban · rsync · cron · Bash
