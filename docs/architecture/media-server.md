# Media server (Kennel Tube)

Kennel Tube is the household's media service: a Jellyfin server with request and download automation around it. It's the one lab service that ordinary household users depend on every day, and the only one published to the internet on its own port. Why it's built this way: [ADR 0013](../adr/0013-media-server-published-through-dmz-edge.md). How to run it: [runbook](../runbooks/media-server.md).

Family members remember one address, **`https://kenneltube.demarzo.dev`**. It opens a landing page with two tiles: *Watch & Listen* (Jellyfin) and *Request* (Seerr).

## Layout

```mermaid
flowchart LR
    phone((Family device<br/>home or away)) -->|"https :443"| edge
    subgraph DMZ["VLAN 50 · DMZ"]
        edge["dmz-edge<br/>Caddy: landing page,<br/>Jellyfin and Seerr proxies"]
    end
    subgraph SVC["VLAN 30 · Servers"]
        victra["victra (bare metal)<br/>Docker: Jellyfin, Seerr,<br/>Sonarr, Radarr, Lidarr, Bazarr,<br/>Prowlarr, SABnzbd, qBittorrent"]
    end
    subgraph MGMT["VLAN 5 · Management"]
        sefi["sefi<br/>pax/media (ZFS)"]
        dns["dns1 / dns2<br/>split-horizon zone"]
    end
    edge -->|":8096 Jellyfin · :5055 Seerr"| victra
    victra -->|"NFS 4.2 /data"| sefi
    victra -.->|"qBittorrent only via<br/>WireGuard VPN"| vpn((VPN provider))
    victra -.->|"SABnzbd · SSL :563"| usenet((Usenet provider))
    gw["ER605: WAN TCP 443<br/>port forward"] --> edge
```

| Host | What | Where |
|---|---|---|
| `victra` | Intel N100 mini PC, 16 GB RAM, NVMe. Ubuntu Server 26.04, Docker. Runs every media app | VLAN 30, 10.12.30.50 (static + DHCP reservation) |
| `dmz-edge` | Caddy reverse proxy and TLS for `kenneltube.demarzo.dev` and `requests.kenneltube.demarzo.dev`. Also the public DNS updater | VLAN 50, 10.12.50.10 (LXC 401 on sefi) |
| `sefi` | `pax/media` dataset (ZFS mirror, recordsize 1M, atime off), NFS-exported to victra only | VLAN 5, 10.12.5.14 |
| `dns1` / `dns2` | Internal zone `kenneltube.demarzo.dev` so home devices reach dmz-edge directly ([DNS](dns.md#split-horizon-zone-kenneltubedemarzodev)) | VLAN 5 |

victra is the lab's **first bare-metal host**: everything else is a Proxmox guest. Its own GPU (Intel Quick Sync) does Jellyfin's hardware transcoding, which a small VM couldn't do without passthrough.

## Apps

All in one Compose project, `/opt/media-stack/compose.yaml`. Every container runs as the `media` user (UID/GID 1010), which owns the share.

| App | Port (host) | Job | Reachable from |
|---|---|---|---|
| Jellyfin | 8096 | Streams video and music. Hardware transcoding via `/dev/dri` | all internal networks; internet through dmz-edge |
| Seerr | 5055 | Request portal. Family requests wait for approval | all internal networks; internet through dmz-edge |
| Sonarr / Radarr / Lidarr | 8989 / 7878 / 8686 | TV and anime / movies / music: search, grab, import with hardlinks | admin only |
| Bazarr | 6767 | Subtitles | admin only |
| Prowlarr | 9696 | Manages indexers and pushes them to Sonarr, Radarr and Lidarr | admin only |
| SABnzbd | 8085 (container 8080) | Usenet downloads, SSL to the provider. Added 2026-11-28 | admin only |
| qBittorrent | 8080 | Torrent downloads. **No network of its own**: it shares Gluetun's network namespace | admin only |
| Gluetun | – | WireGuard VPN tunnel with provider port forwarding, used only by qBittorrent | – |
| FlareSolverr | – | Helper for Prowlarr; Compose network only | – |

"Admin only" means ops (10.12.5.10, which includes the laptop and desktop over Tailscale) and the Internal VLAN (10.12.10.0/24).

## How a request becomes something to watch

1. A family member asks for a title in Seerr. The owner approves it.
2. Seerr hands it to Sonarr (TV, anime) or Radarr (movies). Music is added in Lidarr directly.
3. The app asks Prowlarr's indexers for releases and sends the best one to SABnzbd (Usenet) or qBittorrent (torrents, through the VPN).
4. The download lands in `/data/downloads/…/complete/<category>`. The app **hardlinks** it into the library with a clean name. Torrents keep seeding from the same blocks, so no extra space is used.
5. The app tells Jellyfin to rescan, Bazarr fetches subtitles, and the title shows up in Jellyfin.

*Evidence (2026-11-28):* an end-to-end test with *Big Buck Bunny* (2008, Creative Commons) went Radarr → indexer → SABnzbd → import → Jellyfin. The first release failed in SABnzbd ("cannot be completed": articles missing at the provider). Radarr blocklisted it and the second release imported. Jellyfin showed the film only after a manual library scan. The next import that day (a family request through Seerr) appeared in Jellyfin by itself, so Radarr's rescan notification works.

## Storage

- `/data` on victra is `pax/media` over **NFS 4.2** (`hard`, `_netdev`, `nofail`). The export is `rw,root_squash` to 10.12.30.50 only, so root on victra can't write to it: directories there are created as the `media` user.
- Libraries `/data/{movies,tv,anime,music,books}` and downloads `/data/downloads/{incomplete,complete,usenet}` are on the **same dataset**. That's what makes hardlinked imports possible.
- App configs and SQLite databases stay on victra's local NVMe under `/opt/media-stack/config`, because SQLite isn't safe on NFS.
- A systemd drop-in (`docker.service.d/10-require-data.conf`, `RequiresMountsFor=/data`) keeps Docker from starting until the share is mounted, so if sefi is down the apps don't write into an empty local `/data`.

## Public access

| Piece | Setting |
|---|---|
| Gateway | The ER605 forwards **WAN TCP 443 → dmz-edge:443**. Nothing else is forwarded |
| Public DNS | Cloudflare, **DNS only (grey cloud)**. `kenneltube` is an A record kept current by a 5-minute timer on dmz-edge (`kenneltube-ddns`). `requests.kenneltube` is a CNAME to it, so it follows automatically |
| Why not the Cloudflare proxy or tunnel | Cloudflare's terms restrict serving video through its proxy, and enforcement would hit the whole account, including demarzo.dev. demarzo.dev keeps using its tunnel |
| Caddy, `kenneltube.demarzo.dev` | Exact path `/` serves the landing page from `/srv/kenneltube`. Every other path, including `/web/` and the API the Jellyfin apps use, goes to `victra:8096` |
| Caddy, `requests.kenneltube.demarzo.dev` | Everything to `victra:5055`. Seerr has *trust proxy* on and its application URL set to this name |
| TLS | Let's Encrypt via TLS-ALPN on 443, obtained and renewed by Caddy |
| Source of truth | The whole Caddyfile and the landing page live in the site repo (`infra/Caddyfile`, `kenneltube/`) and are deployed with `./deploy.sh --kenneltube`. Editing the live file is how [INC-2026-002](../incidents/2026-10-16-kenneltube-caddyfile-overwrite.md) happened |
| Home devices | The ER605 doesn't do NAT loopback, so inside the house both names resolve to dmz-edge through the internal split-horizon zone. A device with hard-coded public DNS (8.8.8.8) can't reach them from home |

## Controls

| Layer | Control |
|---|---|
| Gateway | Port forward to dmz-edge only. Omada ACLs let dmz-edge reach victra, and let Internal and IoT reach dmz-edge on 443 ([firewall rules](firewall-rules.md#media-server-rules)) |
| victra host firewall | UFW allows SSH from ops and Internal only. Docker-published ports bypass UFW's INPUT chain, so they're filtered in **`DOCKER-USER`** (from `/etc/ufw/after.rules`): 8096 and 5055 from 10.12.0.0/16; 6767–9696 from ops and Internal; everything else new is dropped. Only traffic arriving on the NIC is filtered; container-to-container traffic isn't |
| dmz-edge host firewall | UFW: 443 from anywhere, SSH from ops and Internal |
| Jellyfin | Users hidden from the login screen. Administration uses a dedicated admin account that can't sign in from outside the house (tested 2026-11-28: 403 with an internet `X-Forwarded-For` through dmz-edge, 200 from a home address). The owner's everyday account is a regular user with remote access, like the family's. A shared account for the home TVs works on the home network only. A child account is limited by content rating, and unrated items are blocked |
| Seerr | Sign-in with Jellyfin accounts. Requests from family accounts need the owner's approval |
| VPN kill switch | qBittorrent uses Gluetun's network namespace (`network_mode: service:gluetun`). If the tunnel drops, qBittorrent has no internet at all; tested on purpose at build. Gluetun allows LAN traffic outside the tunnel (`FIREWALL_OUTBOUND_SUBNETS=10.12.0.0/16`) so the *arr apps can reach it |
| Secrets | Admin and family passwords, the Jellyfin API key and the VPN key are root-only files on victra (`/opt/media-stack/secrets/`, `vpn.env`). The Cloudflare token is root-only on dmz-edge. None of them are in any repo |

From the internet only 443 is open, and only Jellyfin and Seerr sit behind it. SSH, the admin apps and qBittorrent were tested closed from outside at build.

## Maintenance automation

| What | When | Log |
|---|---|---|
| `media-stack-update`: pull images; if any changed, stop the stack, back up configs (last 3 kept in `/opt/media-stack/backups`), start on the new images, health-check every app, prune old images | First Sunday of the month, ~04:00 | `journalctl -t media-stack-update` |
| `qbit-watchdog`: restart qBittorrent if it lost the VPN network or its DHT stalled after a reconnect | every 5 min | `journalctl -t qbit-watchdog` |
| Gluetun port-forward hook: writes the provider's new forwarded port into qBittorrent | on each tunnel connect | `docker logs gluetun` |
| Ubuntu security updates (unattended-upgrades). **No automatic reboot** | daily | `/var/log/unattended-upgrades/` |
| `kenneltube-ddns` on dmz-edge: keep the public A record on the home IP | every 5 min | `journalctl -t kenneltube-ddns` |

After a reboot everything starts by itself in the right order (tested 2026-11-28: back in about 40 s on the new kernel, `/data` mounted before the containers).

## Known gaps

- **No Splunk forwarder on victra.** Its journal, SSH logins and `DOCKER-USER` drops aren't in the SIEM. dmz-edge's Caddy logs for both Kennel Tube names *are* indexed (`index=web`), because the forwarder there watches all of `/var/log/caddy/`. Those logs hold household members' IPs, so they need the same treatment as other household data ([ADR 0007](../adr/0007-splunk-topology-and-household-data.md)).
- **Config backups are on the same disk** as the configs. Media on `pax` isn't backed up either (same gap as the rest of the lab: [storage](storage.md#known-gap-backups)).
- **The gateway rule for dmz-edge → victra is broader than intended** (T42, [firewall rules](firewall-rules.md#media-server-rules)). victra's host firewall is the only thing limiting dmz-edge to 8096 and 5055.
- **The monthly update's health check** gives each app one try, so a slow starter (Bazarr on 2026-11-01) is reported as a failure, and it doesn't check SABnzbd yet.
