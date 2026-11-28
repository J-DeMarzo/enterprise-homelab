# Runbook: Media server (Kennel Tube)

**What:** Jellyfin, Seerr and the *arr stack on bare-metal `victra` (10.12.30.50), published through Caddy on `dmz-edge` at `kenneltube.demarzo.dev` and `requests.kenneltube.demarzo.dev`. Design: [media-server.md](../architecture/media-server.md), [ADR 0013](../adr/0013-media-server-published-through-dmz-edge.md). Last checked end to end: 2026-11-28.

Everything runs from `ops`. `ssh victra` and `ssh dmz-edge` log in as `demarzo` with passwordless sudo.

## Where things live

| What | Where |
|---|---|
| Stack definition | victra: `/opt/media-stack/compose.yaml`, `.env` |
| App settings and databases | victra: `/opt/media-stack/config/<app>` (local NVMe, never NFS) |
| Secrets: *arr admin password, Jellyfin admin account, family passwords, Jellyfin API key | victra: `/opt/media-stack/secrets/` (root only). The Jellyfin admin account works from home or over Tailscale only; away from home, use a regular account |
| VPN settings and WireGuard key | victra: `/opt/media-stack/vpn.env` (root only) |
| Config backups | victra: `/opt/media-stack/backups/` (root only; the update job keeps the last 3) |
| One-off setup scripts (safe to re-run) | victra: `/opt/media-stack/wire-*.sh`, `qbit-status.sh` |
| Update job and watchdog | victra: `/usr/local/sbin/media-stack-update`, `/usr/local/sbin/qbit-watchdog` (+ systemd timers) |
| Docker port filter | victra: `DOCKER-USER` block in `/etc/ufw/after.rules` |
| Caddyfile and landing page | **site repo** `infra/Caddyfile` and `kenneltube/index.html`; deployed to dmz-edge `/etc/caddy/Caddyfile` and `/srv/kenneltube` |
| Caddy logs | dmz-edge: `/var/log/caddy/kenneltube.log`, `requests.kenneltube.log` |
| Cloudflare token (DNS edit, zone `demarzo.dev`) | dmz-edge: `/etc/kenneltube/cloudflare.token` (root only) |
| Public DNS updater | dmz-edge: `/usr/local/sbin/kenneltube-ddns` + `kenneltube-ddns.timer` |

## Health check

```bash
ssh -n victra 'cd /opt/media-stack && sudo docker compose --profile vpn ps --format "table {{.Name}}\t{{.Status}}"
  for p in 8096/health 8989/ping 7878/ping 8686/ping 9696/ping 6767 5055/api/v1/status 8080/ 8085/; do
    printf "%-20s %s\n" "$p" "$(curl -s -m5 -o /dev/null -w %{http_code} http://127.0.0.1:$p)"; done
  printf "qBittorrent egress: "; sudo docker exec qbittorrent wget -qO- -T 8 https://api.ipify.org; echo'
curl -s -o /dev/null -w 'landing %{http_code}\n'  https://kenneltube.demarzo.dev/
curl -s -o /dev/null -w 'jellyfin %{http_code}\n' https://kenneltube.demarzo.dev/health
curl -s -o /dev/null -w 'seerr %{http_code}\n'    https://requests.kenneltube.demarzo.dev/api/v1/status
```
Expect every app at 200 (SABnzbd answers 303 to its wizard until a server is configured), and a qBittorrent egress IP that is **not** the home IP. Also check from a phone on mobile data: the gateway doesn't do NAT loopback, so tests from inside the house use the internal zone, not the port forward.

## Start, stop, update

Always pass `--profile vpn`, or Compose silently skips Gluetun and qBittorrent:
```bash
cd /opt/media-stack && sudo docker compose --profile vpn up -d     # or: stop / ps / logs <app>
```

**Monthly update** runs by itself on the first Sunday around 04:00. Run it by hand with `sudo systemctl start media-stack-update`, and read `journalctl -t media-stack-update`. Each app gets up to 3 minutes to answer, so a `FAILED:` line means it really didn't come up. Check again without updating anything: `sudo media-stack-update --check`. When adding a service, add it to `SERVICES` at the top of the script.

**Manual update** (what was done on 2026-11-28):
1. Check nobody is watching: `pgrep ffmpeg` on victra, or Jellyfin's dashboard.
2. `sudo docker compose --profile vpn pull` (no downtime).
3. `sudo docker compose --profile vpn stop`, then back up with the stack stopped so the SQLite files are consistent:
   `sudo tar -czf backups/config-$(date +%Y%m%d)-manual.tar.gz config .env vpn.env compose.yaml secrets && sudo chmod 600 backups/*`
   (run the `chmod` through `sudo sh -c '…'` if you're not root: the backups folder is root-only, so your shell can't expand the glob).
4. `sudo docker compose --profile vpn up -d`, wait for Gluetun and Jellyfin to report healthy, run the health check.
5. OS: `sudo apt-get update && sudo apt-get -y upgrade`. A Docker package upgrade restarts every container. Reboot if `/var/run/reboot-required` exists; the stack comes back by itself in about 40 s.

**Restore** a config backup: stop the stack, `sudo tar -xzf /opt/media-stack/backups/<file> -C /opt/media-stack`, start the stack.

## Adding a service to the stack

The SABnzbd addition (2026-11-28) is the pattern:
1. `sudo cp -p compose.yaml compose.yaml.bak-<reason>`, then add the service with `<<: *arr` so it runs as UID 1010, with `./config/<app>:/config` and `/data:/data`.
2. Pick a host port. Ports **6767–9696** are already admin-only in `DOCKER-USER`; anything outside that range needs a new rule there (and a reload of UFW). Host 8080 is taken by qBittorrent.
3. Create its folders on the share **as `media`**: `sudo -u media install -d -m 2775 /data/…`. Root gets "Permission denied" because the export squashes root.
4. `sudo docker compose --profile vpn config -q`, then `sudo docker compose up -d <app>`.
5. Test writes as the app's user, not root: `sudo docker exec -u 1010:1010 <app> touch /data/…/.w`.
6. Add it to `SERVICES` at the top of `/usr/local/sbin/media-stack-update`, run `sudo media-stack-update --check`, and add it to this runbook.

## Download clients and indexers

- **Indexers** are added in **Prowlarr → Indexers → Add Indexer** (the top-level *Indexers* page; *Settings → Indexers* only holds proxies like FlareSolverr). Prowlarr pushes them to Sonarr, Radarr and Lidarr with the right categories. API keys are typed into the Prowlarr UI, never put in a repo or chat.
- **SABnzbd:** the news server is the **Usenet provider's** host (e.g. `news.<provider>`), port 563, SSL on. An indexer's API host is not a news server. Folders: `/data/downloads/usenet/incomplete` and `…/complete`; categories `tv-sonarr`, `radarr`, `lidarr` (the same names qBittorrent uses). It's a download client in all three apps (host `sabnzbd`, port 8080 on the Compose network).
- **qBittorrent:** host `gluetun`, port 8080 in the *arr apps, because it lives in Gluetun's network namespace. Check the VPN with `sudo /opt/media-stack/qbit-status.sh`.
- **Test a change end to end** with a free film that TMDB knows, such as *Big Buck Bunny* (2008, Creative Commons): add it in Radarr, let it search, and watch it reach Jellyfin. Radarr's size limit for HDTV-1080p rejects some releases of short films; grab manually from the interactive search to override.

## Public side (dmz-edge)

**Never edit `/etc/caddy/Caddyfile` on dmz-edge by hand.** The site repo's `infra/Caddyfile` is the whole live config for both demarzo.dev and Kennel Tube, and any deploy replaces the live file with it ([INC-2026-002](../incidents/2026-10-16-kenneltube-caddyfile-overwrite.md)).

```bash
# in the site repo on ops
ssh dmz-edge 'sudo cat /etc/caddy/Caddyfile' | diff - infra/Caddyfile   # live must match the last commit before you start
./deploy.sh --kenneltube     # landing page + Caddyfile, validated as the caddy user, then reloaded. Never pushes site/
```

**Adding a public name** (as done for `requests.kenneltube` on 2026-11-28):
1. Check the backend is reachable from dmz-edge: `ssh -n dmz-edge curl -s -o /dev/null -w '%{http_code}' http://10.12.30.50:<port>/`. It needs both the gateway rule and victra's `DOCKER-USER` to allow it.
2. Public DNS: a grey-cloud **CNAME to `kenneltube.demarzo.dev`** in Cloudflare, so it follows the DDNS record. The token on dmz-edge can create it through the API.
3. Internal DNS: an **A record to 10.12.50.10** in the `kenneltube.demarzo.dev` zone on dns1, in the console (the `ops` API user has no rights on that zone). dns2 picks it up through the catalog. Without it the name fails inside the house.
4. Add a site block to `infra/Caddyfile` with its own `log` file (`mode 0640`), deploy with `--kenneltube`, and watch Caddy obtain the certificate: `sudo journalctl -u caddy --since -5min | grep -i obtain`.
5. Set the app's own "public URL" and "trust proxy" settings.

**DDNS:** `journalctl -t kenneltube-ddns` on dmz-edge. It only logs when it changes something.

## Troubleshooting

| Symptom | Check |
|---|---|
| `kenneltube.demarzo.dev` refuses connections | `ss -ltn` on dmz-edge: is anything on :443? Is the Kennel Tube block in `/etc/caddy/Caddyfile`? If not, redeploy from the site repo |
| Works away from home, not at home | The device's DNS: `dig kenneltube.demarzo.dev` should give 10.12.50.10. Devices with hard-coded public DNS can't use the name at home |
| Works at home, not away | The ER605 port forward (WAN TCP 443 → 10.12.50.10) and the public record (`dig @1.1.1.1 kenneltube.demarzo.dev` = the home IP) |
| 502 from Caddy right after a restart or reboot | Jellyfin and Seerr take 20–40 s to start. Wait, then retest |
| SABnzbd "Aborted, cannot be completed" | Articles missing at the provider. Radarr/Sonarr blocklist the release and try another. Many in a row: add a backup block account on a different backbone |
| Sonarr/Radarr: "download client places downloads in … that does not appear to exist" | Harmless until the first download in that category creates the folder |
| qBittorrent has no peers | `qbit-status.sh`; compare qBittorrent's listen port with `docker exec gluetun cat /tmp/gluetun/forwarded_port`. The watchdog restarts it within 5 min |
| Root gets "Permission denied" on `/data` | Expected (`root_squash`). Use `sudo -u media` |
| Deleting in Jellyfin fails ("Access to the path … is denied"), even as admin | By design: Jellyfin mounts `/data` **read-only**, so the internet-facing app can't wipe the library. Delete in Radarr or Sonarr with *delete files* ticked; deleting a monitored title any other way makes them download it again |
| A deleted title stays in Jellyfin after a scan | If it was the **last** item in that library, the library folder is now empty and Jellyfin assumes the share is offline, so it removes nothing (a safety rule). The files are already gone: remove the leftover entries with `DELETE /Items/<id>` (API key) or wait until the library has content again |
