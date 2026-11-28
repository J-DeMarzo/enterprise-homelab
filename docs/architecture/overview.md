# Architecture overview

## Design goals

1. **Look like an enterprise, run like a home.** Use the same patterns a small company would (segmentation, redundancy, backups, config management, monitoring) at a scale that doesn't need a full-time admin.
2. **No single box takes down core services.** DNS runs on both Proxmox environments. The cluster keeps quorum with one node down.
3. **Rebuildable.** Every guest comes from a template or a script, and every decision is written down.
4. **Safe to break things.** Offensive-security work happens on its own VLAN with snapshot-based resets.

## Components

| Layer | Component | Doc |
|---|---|---|
| Network | TP-Link Omada gateway, VLANs 5 / 30 / 40 | [network.md](network.md) |
| Compute | Proxmox cluster `TheRising` (darrow, ragnar, sevro) + standalone `Sefi` | [compute.md](compute.md) |
| Storage | Per-node ZFS for guest disks, `pax` ZFS pool on Sefi shared over NFS | [storage.md](storage.md) |
| Name resolution | Technitium DNS pair, zone `demarzo.lab` | [dns.md](dns.md) |
| Household service | Media server (Kennel Tube) on bare-metal `victra`, published through `dmz-edge` | [media-server.md](media-server.md) |

## Why two Proxmox environments?

`TheRising` is a 3-node cluster: three votes, so quorum survives one node going down. `Sefi` is kept out of the cluster on purpose. It holds bulk storage and the second DNS server, so a cluster-wide problem (lost quorum, a bad upgrade) doesn't take out storage or name resolution too. See [ADR 0001](../adr/0001-cluster-plus-standalone-storage-node.md).

## Current guests

See the generated [inventory](../inventory.md). In short:

| Guest | Role | Where |
|---|---|---|
| dns1 / dns2 | Internal DNS (Technitium) | sevro / sefi |
| ops | Headless admin jump box and agent workstation: herdr running Claude Code, Codex, Copilot, Grok and OpenCode ([runbook](../runbooks/agent-clis.md)), the Proxmox MCP (Ubuntu 24.04, rebuilt 2026-09-30). Ansible/Terraform control node when that resumes ([ADR 0006](../adr/0006-soc-focus-with-splunk.md)). Pushes the Claude plan-usage feed to homepage ([runbook](../runbooks/claude-usage-feed.md)) | sefi |
| ubuntu-2404-ci | Golden Ubuntu template (9001) for Splunk and future VMs | sevro (disk on pax) |
| dmz-edge | Internet-facing edge in the DMZ: Caddy + cloudflared (Cloudflare Tunnel) for demarzo.dev, and Caddy with a port forward for the [media server](media-server.md)'s public names | sefi |
| splunk | SIEM: Splunk Enterprise (VMID 151, built from template 9001) | darrow |
| llm | Local LLM: Ollama CPU-only with `qwen3.5:4b` (LXC 100), API reachable from ops only ([ADR 0010](../adr/0010-local-llm-host.md), [runbook](../runbooks/deploy-llm.md)) | darrow |
| homepage | Lab dashboard | ragnar |
| bots | Discord Proxmox bot, unprivileged user and scoped `discord-bot@pve` token ([runbook](../runbooks/discord-bot.md), [ADR 0012](../adr/0012-discord-bot-unprivileged.md)). Formerly `claude`, the agent workstation | ragnar |
| fantasy | Dev/runtime host for the fantasy-app project (LXC 201) | sevro |
| godseye | [God's Eye View](https://github.com/bilawalsidhu/gods-eye-view) live 3D globe (LXC 202), internal only: Management and Internal ([runbook](../runbooks/deploy-godseye.md)) | sevro |
| kali / Kali-Master | Offensive-security VM and its golden template | sevro / sevro |
| Omarchy | Linux desktop VM (stopped) | darrow |

Not a guest: **victra** (10.12.30.50), a bare-metal mini PC running the [media server](media-server.md) ([compute](compute.md#bare-metal-hosts)).
