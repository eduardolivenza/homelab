# homelab — context for Claude

This repo describes Edu's home server **`asusold`** (single-node K3s) as code. ArgoCD deploys
everything in it. This file is the entry point; the detailed knowledge lives in the project skills
under `.claude/skills/`. Read the relevant skill before acting.

| Skill | Use it when |
|---|---|
| `homelab-context` | You need the big picture: hardware, network, architecture, every decision and why, history, open items. **Start here in a new session.** |
| `homelab-gitops-workflow` | Making any change to the cluster: repo layout, how changes flow, how to verify, ArgoCD gotchas. |
| `homelab-secrets` | Creating, reading, rotating or recovering secrets (Sealed Secrets). |
| `homelab-upgrades` | Renovate PRs and upgrading HA, cloudflared, ArgoCD, charts, K3s, the kernel. |
| `homelab-troubleshooting` | Something is slow, crashlooping, not ready, unreachable. Symptom → diagnosis → fix runbook. |
| `homelab-disaster-recovery` | Backups, safe reboots, rebuilding the server from zero, kernel rollback. |
| `fest-descans-postgres` | Anything about the fest-descans PostgreSQL database (it has a non-obvious workaround). |

## Ground rules (learned the hard way)

- **Git is the source of truth.** Never fix things with `kubectl edit/patch/scale` on resources ArgoCD manages: `selfHeal` reverts them. Change the repo, push, refresh.
- **The server is weak:** 3.2 GB RAM, 5400 rpm HDD. Every new component costs RAM, and slow disk I/O is the root cause of most incidents. Probes must be generous.
- **Claude has SSH access to the server** (since 2026-12-15) from Edu's PC (WSL) with a dedicated key:
  `ssh -i ~/.ssh/id_claude_homelab -o BatchMode=yes -o IdentitiesOnly=yes edu@192.168.68.53 '<cmd>'`.
  Non-interactive shells don't read `.bashrc`: prefix with `export KUBECONFIG=~/.kube/config;`. No `sudo` (needs a password):
  Edu runs root commands himself. **Agreed scope: read-only diagnostics freely; anything that changes state only when Edu asks.**
  Fixes still go through Git. Revoke: on the server `sed -i '/claude-code@wsl-homelab/d' ~/.ssh/authorized_keys`.
  When Edu runs commands himself, give short copy-pasteable blocks (his terminal breaks long lines).
- **Claude can commit and push** this repo from Edu's PC clone (WSL, SSH to GitHub works) when Edu asks. ArgoCD deploys `main` directly, so a push is a deploy: after pushing, give Edu the refresh/verify commands for the server.
- **Pin every image/chart version.** `latest`/`stable` caused two incidents. Renovate proposes upgrades.
- **Protect data first.** Back up (HA backup, `pg_dump`) before touching stateful apps.
- Edu writes in Spanish or English; answer in the language he uses.

Last full update of this documentation: 2026-10-30 (fest-descans PostgreSQL docs: 2026-11-02; Java API + RAM notes: 2026-11-13).
