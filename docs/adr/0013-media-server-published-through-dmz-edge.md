# 0013. The media server is bare metal in Servers and published only through dmz-edge

- **Status:** Accepted
- **Date:** 2026-10-03 (written 2026-11-28)

## Context
The household wanted a Netflix-style service for its own library: watch at home and away, ask for new titles without asking an admin, and have downloads happen automatically. That means a server ordinary users depend on every day, reached from the internet, running download software that talks to untrusted peers. Everything else in this lab is either internal or reaches the internet through a Cloudflare Tunnel (demarzo.dev).

Forces:
- **Transcoding** wants a GPU. The Proxmox nodes have no spare one to pass through, and software transcoding on a small VM stutters.
- **Video can't go through Cloudflare.** Its terms restrict serving video through the proxy and the tunnel, and enforcement would affect the whole account, including demarzo.dev.
- **Downloads must not leave from the home IP** for torrents, and a VPN failure must not silently fall back to it.
- **Media is bulky** and belongs on `pax`, but app databases are SQLite, which isn't safe on NFS.

## Decision
1. **A dedicated bare-metal host, `victra`** (Intel N100 mini PC, Quick Sync), in the Servers VLAN with a static address. The apps run as one Docker Compose project. It's the lab's first host outside Proxmox and gets the same admin model: `demarzo` with passwordless sudo, ops key, no root SSH.
2. **Media on `pax` over NFS, configs on local NVMe.** Downloads and libraries share one dataset so imports are hardlinks. Docker can't start before `/data` is mounted.
3. **Published only through `dmz-edge`.** The gateway forwards WAN TCP 443 to dmz-edge, and Caddy there terminates TLS and proxies two names: `kenneltube.demarzo.dev` (landing page plus Jellyfin) and `requests.kenneltube.demarzo.dev` (Seerr). victra itself is never forwarded to. Public DNS is grey-cloud (DNS only).
4. **Split-horizon DNS** for those names inside the house, because the gateway doesn't do NAT loopback.
5. **Torrent traffic only through a VPN** by giving qBittorrent no network of its own (`network_mode: service:gluetun`). Usenet uses SSL straight to the provider, no VPN.
6. **Admin UIs stay internal.** Only Jellyfin and Seerr are reachable from outside, both with their own logins, and the Jellyfin admin account can't sign in remotely.

## Consequences
- ✅ One address for the family, working at home and away, with hardware transcoding.
- ✅ The internet-facing process is Caddy in the DMZ, not the apps' own web servers, and a compromise of dmz-edge reaches victra only on the two app ports (enforced on victra; see below).
- ✅ The VPN failure mode is "no torrent traffic", not "torrent traffic from the home IP". Tested at build.
- ❌ A second internet-facing path besides the Cloudflare Tunnel, with the home IP in public DNS. Accepted: it's one port to one proxy.
- ❌ victra isn't a Proxmox guest: no snapshots, no migration, not in the generated [inventory](../inventory.md). Rebuilding it means reinstalling Ubuntu and restoring `/opt/media-stack`.
- ❌ The Caddyfile on dmz-edge now serves two unrelated sites from one file in the site repo. A deploy from a copy without the Kennel Tube block takes Kennel Tube down ([INC-2026-002](../incidents/2026-10-16-kenneltube-caddyfile-overwrite.md)).
- ⚠️ Decision 3 relies on the gateway rule for dmz-edge → victra being narrow. T42 (2026-11-28) found it isn't: only victra's host firewall limits dmz-edge to 8096 and 5055 ([firewall rules](../architecture/firewall-rules.md#media-server-rules)).
