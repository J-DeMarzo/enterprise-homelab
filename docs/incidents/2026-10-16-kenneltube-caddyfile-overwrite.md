# INC-2026-002: Kennel Tube unreachable from outside for six weeks (Caddyfile overwritten)

| | |
|---|---|
| **Date** | 2026-10-16 ~17:30 (local) until 2026-11-28 late morning, about 43 days |
| **Severity** | Medium. The household's media service was down for remote and HTTPS use. No data lost, nothing exposed |
| **Detected by** | The owner, asking about the setup on 2026-11-28. No monitoring noticed |
| **Status** | Resolved |

## Summary
A demarzo.dev deploy replaced the live Caddyfile on `dmz-edge` with the copy in the site repo. That copy had never contained the `kenneltube.demarzo.dev` site, which had been added to the live file by hand on 2026-10-03. After the reload, Caddy no longer listened on 443, so `https://kenneltube.demarzo.dev` refused connections, from the internet and (through the split-horizon zone) from home. Jellyfin itself kept running on victra and stayed reachable by IP inside the house.

## Impact
- Remote viewing and the Jellyfin apps configured with the public address stopped working.
- Home devices using the name got "connection refused".
- No data loss. The TLS certificate stayed in Caddy's storage and was reused on restore.

## Timeline
| Time (local) | Event |
|---|---|
| 2026-10-03 | Kennel Tube built. The `kenneltube.demarzo.dev` block is added to `/etc/caddy/Caddyfile` on dmz-edge directly. A backup taken just before is named `Caddyfile.bak-kenneltube` but predates the block |
| 2026-10-16 16:25 | Last request in `/var/log/caddy/kenneltube.log` |
| 2026-10-16 ~17:30 | `./deploy.sh --caddy` in the site repo installs the repo's `infra/Caddyfile` (contact-form CSP change) and reloads Caddy. The Kennel Tube site is gone. The commit (`cedabed`) follows at 18:10 |
| 2026-10-16 → 11-28 | Caddy no longer serves the name. The `kenneltube-ddns` timer keeps the public record correct and the certificate stays valid in storage, so DNS and TLS look healthy throughout |
| 2026-11-28 | The owner asks about the setup. Checks find nothing on 443 on dmz-edge or victra, no Kennel Tube block in the live Caddyfile, and Caddy journal entries for the name ending 2026-10-16. The site repo history explains the overwrite |
| 2026-11-28 late morning | Block added to the repo's `infra/Caddyfile` (`ea8756b`), validated, deployed with only the Caddy step (the repo had unrelated uncommitted site changes). HTTP 200 inside; the owner confirmed from mobile data |

## Root cause
The site repo's `infra/Caddyfile` is the declared source of truth for the whole file on dmz-edge, and `deploy.sh --caddy` installs it wholesale. The Kennel Tube block was added to the live file instead of the repo, so the next deploy from the repo deleted it.

Contributing:
- **No availability check** for Kennel Tube. The DDNS timer, the certificate, and the public record all stayed healthy, so nothing looked wrong.
- **The loss was visible in Splunk, but nothing asked.** dmz-edge forwards `/var/log/caddy/*.log` to `index=web`, and Kennel Tube access events simply stopped.
- `deploy.sh --caddy` also pushes the site content, which made "just the Caddy step" impossible without editing the command by hand.

## Resolution
- The Kennel Tube block is in the repo's `infra/Caddyfile` and deployed (`ea8756b`, pushed).
- `deploy.sh --kenneltube` (`caacce5`) deploys the Kennel Tube landing page and the Caddyfile without touching the site content. Its header says the Caddyfile is the whole live config for both sites.

## Follow-ups
- [x] Kennel Tube config lives in the site repo, deployed by script ([runbook](../runbooks/media-server.md#public-side-dmz-edge))
- [x] Rule written down: never edit `/etc/caddy/Caddyfile` on dmz-edge by hand. Before any Caddy deploy, diff the live file against the repo
- [ ] Availability check for `https://kenneltube.demarzo.dev/health` and `https://requests.kenneltube.demarzo.dev/api/v1/status` (homepage or a Splunk alert on missing `index=web` events for the site)
- [ ] Splunk: alert when a site in `index=web` goes quiet for more than a day
