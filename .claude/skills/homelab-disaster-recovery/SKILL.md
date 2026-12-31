---
name: homelab-disaster-recovery
description: Backups, safe reboot, kernel rollback and full rebuild of the homelab server from zero using this repo. Use before risky maintenance, when the laptop/disk dies, or when moving to new hardware (e.g. the planned SSD).
---

# Backups and disaster recovery

## What must be backed up (Git does not have it)

| Item | Where | How | Status (2026-11-12) |
|---|---|---|---|
| Sealed Secrets key | `kube-system` secrets labelled `sealedsecrets.bitnami.com/sealed-secrets-key` | `kubectl get secret -n kube-system -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml > ~/sealed-secrets-key.backup.yaml` → copy to password manager | Taken 2026-10-28 on server; off-server copy not confirmed |
| fest-descans DB | PVC `data-fest-descans-api-db-0` | Automatic: nightly CronJob `fest-descans-db-backup` → `pg_dump` → encrypted (rclone crypt) → Google Drive, keep 30 days (see `fest-descans-postgres`). Crypt passphrase in Edu's password manager | CronJob added 2026-12-17 (active once its SealedSecret is committed); last manual dump 2026-11-02 |
| HA YAML config | PVC `home-assistant-home-assistant-0` | Automatic: nightly CronJob `ha-config-backup` → private repo `eduardolivenza/home-assistant` (see below) | Since 2026-10-31 |
| HA full (`.storage`, history, integrations) | same PVC | HA automatic backups: daily 04:30, settings + history (no media), to **Google Drive** (folder `Home Assistant` in My Drive root, official integration with Edu's own OAuth client in Google Cloud project `home-assistant`, app published "In production") + local `/config/backups`, keep 7. Encrypted: key in Edu's password manager + printed emergency kit (never in Git) | Since 2026-11-12 |
| HA recordings | host `/home/edu/ha-recordings` (~500 MB) | not backed up; CronJob `ha-recordings-cleanup` (04:05) deletes `*.mp4` older than 14 days | Retention since 2026-11-12 |
| Cloudflare tunnel creds | sealed in Git | covered by the key backup | — |
| Server's GitHub SSH key | `~/.ssh` | regenerate if lost, add to GitHub account | — |

Copy from the server to Edu's Windows PC (PowerShell):
`scp edu@192.168.68.53:~/<file> C:\Users\EduardOlivenzaSole\Claude\Projects\LocalServer\`

Raw volume copy (only while the app is stopped): PVCs live under `/var/lib/rancher/k3s/storage/pvc-<uid>_<ns>_<pvc>`:
`sudo tar czf ~/pg-backup-$(date +%F).tar.gz -C /var/lib/rancher/k3s/storage $(sudo ls /var/lib/rancher/k3s/storage | grep data-fest-descans-api-db-0)`

## Safe reboot

PostgreSQL does not get a clean shutdown when the node reboots → 1–5 min crash recovery on start. Do:
```bash
kubectl exec -n fest-descans fest-descans-api-db-0 -- pg_ctl stop -m fast -t 120
sudo reboot
```
Then wait 5–10 min and run the health check from `homelab-troubleshooting`.

## Home Assistant config mirror (HA → Git)

- CronJob `ha-config-backup` (ns `home-assistant`, 03:17 Europe/Madrid) mounts HA's PVC **read-only**, copies a **whitelist** and pushes to `git@github.com:eduardolivenza/home-assistant.git` (private) when something changed. Commit message: `HA config <date> (HA <version>)`.
- Whitelist (in `components/ha-config-backup/backup.sh`): `configuration.yaml`, `automations.yaml`, `scripts.yaml`, `scenes.yaml`, `customize.yaml`, `groups.yaml`, `.HA_VERSION`, `packages/`, `themes/`, `blueprints/`, `custom_templates/`, and from `.storage/` **only** token-free files: Broadlink learnt codes (`broadlink_remote_*_codes`, `broadlink_remote_*_flags`), dashboards (`lovelace`, `lovelace.*`, `lovelace_dashboards`, `lovelace_resources`) and UI helpers (`input_*`, `counter`, `timer`, `schedule`) — added 2026-11-12. It also writes `custom_components.txt` (name + version of each custom integration and Marketplace/HACS card) so a rebuild knows what to reinstall. Never: `secrets.yaml`, the rest of `.storage/`, databases, logs, recordings, the `custom_components/` code (reinstall from Settings → Marketplace). A `.gitignore` in the repo repeats the exclusions.
- Auth: deploy key with write access on that repo only, in SealedSecret `ha-config-backup-ssh` (`components/ha-config-backup/sealed-ssh-key.yaml`). GitHub's ed25519 host key is pinned in the script.
- Image `alpine/git` (pinned), git/ssh preinstalled: no `apk add` at runtime (the first scheduled run, 2026-11-01, failed because the Alpine mirror was unreachable at night). GitHub access is retried 4 times, 45 s apart. Sync is `rm` + `cp -a` per whitelisted item (rsync hung on this host: same never-woken-up symptom as PostgreSQL; root cause is very likely the AppArmor signal denial, see `fest-descans-postgres`).
- Run now / debug:
  ```bash
  kubectl create job --from=cronjob/ha-config-backup ha-config-backup-manual -n home-assistant
  kubectl logs -n home-assistant job/ha-config-backup-manual -f     # timestamped steps; Ctrl+C only stops following
  kubectl delete job ha-config-backup-manual -n home-assistant       # only after reading the logs
  ```
  The script fails fast with a clear message if GitHub is unreachable or the deploy key is wrong
  (`ERROR: cannot reach or authenticate`): check the key is on the repo with **Allow write access**.
  Lesson (2026-10-31): never re-run a block that contains `kubeseal` + `shred` — the second run seals
  nothing and overwrites the SealedSecret file with an empty one (fixed with `git revert`).
- Restore a file: take it from the repo and copy it in: `kubectl cp configuration.yaml home-assistant/home-assistant-0:/config/configuration.yaml -c home-assistant`, then restart HA or reload YAML from the UI.
- Restore Broadlink codes, dashboards or helpers: copy the `.storage/<file>` back into `/config/.storage/` **with HA stopped** (HA rewrites `.storage` on shutdown), then start HA.
- Guard (since 2026-12-17, after the 2026-12-15 restore incident committed a wiped install): the script refuses to commit (Job fails, nothing pushed) when `automations.yaml` goes from content to empty, or when the snapshot deletes more than half of the repo's lines (net). For a deliberate big cleanup add `env: [{name: ALLOW_MASS_DELETE, value: "true"}]` to the container in `cronjob.yaml` for one run, then remove it.
- This is history for YAML, **not** a full backup.

## Kernel rollback (one boot only, to test)

Kernel 7.0.0-42 (first booted 2026-10-28) was suspected for the PostgreSQL hang; 7.0.0-38 is installed.
**Update 2026-11-02:** the hang is AppArmor denying signals inside containers (`fest-descans-postgres`). Booting 7.0.0-38 is now only useful to check whether that kernel applies the AppArmor restriction differently (`dmesg` signal denials, `sysctl kernel.apparmor_restrict_unprivileged_unconfined`).
```bash
journalctl --list-boots --no-pager | tail -6
for b in -3 -2 -1 0; do echo "boot $b: $(journalctl -b $b -k --no-pager 2>/dev/null | grep -m1 -o 'Linux version [^ ]*')"; done
sudo grep -E "menuentry '|submenu '" /boot/grub/grub.cfg | cut -d"'" -f2 | head -10
sudo sed -i 's/^GRUB_DEFAULT=.*/GRUB_DEFAULT=saved/' /etc/default/grub && sudo update-grub
sudo grub-reboot "Advanced options for Ubuntu>Ubuntu, with Linux 7.0.0-38-generic"   # adjust to the listed name
sudo reboot
uname -r
```
Test: does HA start fast? Are there `operation="signal"` AppArmor denials in `dmesg`? If 38 is good, make it default (`sudo grub-set-default "<entry>"`) and `sudo apt-mark hold` the 42 kernel packages until a newer kernel is out; retest then. A normal reboot returns to the default kernel.

## Full rebuild from zero (new disk / new machine)

1. **OS:** Ubuntu Server, hostname `asusold`, user `edu`, OpenSSH, `sudo timedatectl set-timezone Europe/Madrid`. Same LAN IP via the Deco DHCP reservation (192.168.68.53) or update references (HA LAN URL, ArgoCD URL). Laptop: `HandleLidSwitch=ignore` in `/etc/systemd/logind.conf`. Create `/home/edu/ha-recordings`.
2. **K3s with the versioned config:**
   ```bash
   git clone https://github.com/eduardolivenza/homelab.git ~/repositories/homelab && cd ~/repositories/homelab
   sudo mkdir -p /etc/rancher/k3s && sudo cp host/k3s/config.yaml /etc/rancher/k3s/config.yaml
   # memory/IO tuning (needs zram set up, e.g. zram-tools; see host/sysctl/99-zram.conf)
   sudo mkdir -p /etc/systemd/journald.conf.d && sudo cp host/journald/size.conf /etc/systemd/journald.conf.d/
   sudo cp host/sysctl/99-zram.conf /etc/sysctl.d/ && sudo sysctl --system
   curl -sfL https://get.k3s.io | sh -
   mkdir -p ~/.kube && sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config && sudo chown $USER: ~/.kube/config
   kubectl get nodes
   ```
3. **ArgoCD** (same manifests ArgoCD will later manage):
   ```bash
   kubectl create namespace argocd
   kubectl apply -k components/argocd --server-side --force-conflicts
   kubectl wait --for=condition=available --timeout=600s deployment/argocd-server -n argocd
   ```
4. **Sealed Secrets key first, then the controller:**
   ```bash
   kubectl apply -f ~/sealed-secrets-key.backup.yaml          # into kube-system
   kubectl apply -f argocd-apps/sealed-secrets.yaml
   kubectl get pods -n kube-system | grep sealed               # wait Running
   ```
   No key backup? → follow "If the key is lost" in `homelab-secrets` and re-seal before step 5.
5. **Root app:** `kubectl apply -f bootstrap/root-app.yaml`; watch `kubectl get applications -n argocd`.
6. **Data:** fest-descans starts with an empty DB → restore the `pg_dump` (`fest-descans-postgres`). HA starts fresh → restore the HA backup from its onboarding screen ("Restore from backup"): download the newest `.tar` from Google Drive (`Home Assistant` folder) to the PC, upload it there, and enter the encryption key from the password manager. **Never restore with a mount point inside `/config`**: the restore wipes `/config` first, dies with `Resource busy` on the mount and leaves a fresh, empty install (2026-12-15). Recordings are mounted at `/media/recordings` for this reason.
7. **Tools:** kubeseal, yq, k9s; SSH key for GitHub (`~/.ssh/config` alias `github-homelab`), clone fest-page into `~/repositories`.
8. **Cloudflare:** tunnel and DNS records already exist in the account; nothing to do unless a new tunnel was created.
9. Check every hostname and the ArgoCD UI (https://<ip>:30443, password from `argocd-initial-admin-secret`, then change it and delete that secret).
