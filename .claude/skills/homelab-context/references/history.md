# History

## Before 2026-10-28 (starting point)
- K3s single node on the laptop, ArgoCD installed with `kubectl apply` of upstream manifests.
- fest-page repo held the ApplicationSet (web/admin/api/**cloudflared**), and the tunnel route for HA.
- Home Assistant deployed through an ArgoCD Application **created by hand** (values inline, image `stable`).
- Secrets created by hand (`ghcr-credentials`, `fest-descans-api`, `cloudflared-credentials`, an ArgoCD repo token).
- Leftovers: orphan ConfigMap `home-assistant-config` (thermostat template sensor, not mounted).

## 2026-10-28 — GitOps migration
1. Inventory taken with `kubectl get ... -o yaml` dumps.
2. Created public repo `homelab` (app-of-apps).
3. Installed Sealed Secrets **first** (chart repo URL must be `https://bitnami.github.io/sealed-secrets`; `bitnami-labs.github.io` 404s).
4. Sealed the existing secrets by reading them from the cluster (no need to know values). Existing unmanaged secrets had to be annotated `sealedsecrets.bitnami.com/managed=true` so the controller would take them over.
5. Applied `bootstrap/root-app.yaml`. Same-named apps (`fest-descans`, `home-assistant`) were adopted without redeploy. The old `fest-descans-cloudflared` app disappeared and the new `cloudflared` (own namespace) took over the tunnel with no downtime.
6. Deleted the stale ArgoCD repo credential for fest-page (caused `Sync: Unknown`).
7. Cleaned fest-page (removed `helm/cloudflared/` and `argocd/`).
- **Lesson:** applying the root app before the secrets exist would have pruned the old cloudflared before the new one had credentials → outage. Order: sealed-secrets → seal → root app.

## 2026-10-28 evening — HA crashloop
- Laptop rebooted ~20:17 UTC (first boot on kernel 7.0.0-42). HA crash-looped (83 restarts): liveness killed it after ~60 s while it was still loading custom integrations from the HDD.
- Fix: startupProbe; then had to delete the pod because a crash-looping StatefulSet pod is not replaced automatically.
- HA image pinned to the version actually running (2026.6.4, read from `/config/.HA_VERSION`).

## 2026-10-29 — performance incident
- Load average ~26 with idle CPU, I/O wait 33–51 %, constant swapping, node flapping `NotReady`, HA killed by liveness (exit 137).
- Root cause: 3.2 GB RAM + swap on a 5400 rpm HDD. DB size was tiny (18 MB), not the issue.
- Fixes: tolerant HA liveness, removed Traefik / Dex / notifications, reboot. Load dropped to ~1, I/O wait 6–12 %.
- Recommended SSD (+RAM).

## 2026-10-29 — Renovate, cloudflared security update, HA upgrades
- Renovate set up (Silent → Interactive). Merged: cloudflared 2024.12.2 → 2026.10.5 (Cloudflare security notice: emSign certificates, needed ≥ 2026.10.2/10.3), ArgoCD 3.4.4 → 3.5.6, HA chart 0.3.67 → 0.3.89, HA 2026.6.4 → 7.4 → 8.3 → 9.4 → 10.4 one month at a time.
- Note for HA ≥ 2026.8: the `http:` YAML block is deprecated (moved to `.storage/http`, removal in 2027.2). External access through the tunnel kept working.
- ArgoCD UI exposed on NodePort 30443 (LAN only).

## 2026-10-29/30 — fest-descans PostgreSQL outage
- PostgreSQL (Bitnami image `latest` = PG 18.4) stuck in a restart loop after unclean shutdowns.
- Iterations: pinned image digest; startupProbe/liveness tolerance; terminationGracePeriod 120 s; `syncfs`. Still hung.
- Key evidence: after logging `ready to accept connections`, PG answered nothing (not even via unix socket); ~100 backends stuck in `authentication` state in `ep_poll`; 3 `io worker` processes asleep; recovery always waited **exactly 5 min** (= checkpoint_timeout) between `redo done` and the end-of-recovery checkpoint; authentication_timeout (60 s) never fired. Signal masks were normal (SIGURG blocked for signalfd, not ignored).
- Conclusion: inter-process latch wake-ups (signalfd/epoll) not working → PG 18's default `io_method = worker` blocks forever. **Fix: `io_method = sync`** (+ `checkpoint_timeout = 60s`). DB came up in ~2 min, all apps healthy.
- Suspected underlying cause: kernel 7.0.0-42 (everything started after first booting it). Not yet verified.

## 2026-10-30 — documentation, time zone, secrets move
- Added `CLAUDE.md` + `.claude/skills/` (this documentation) and rewrote the README.
- Server time zone changed from `Etc/UTC` to `Europe/Madrid` (`timedatectl`); NTP was already synced. Containers and Kubernetes still log in UTC (PostgreSQL logs say `GMT`).
- Moved fest-descans SealedSecrets to fest-page (decision D15) with zero downtime: removed the `fest-descans-secrets` Application (no finalizer → secrets stayed), then the `fest-descans-api` app adopted both SealedSecrets; Secrets kept their original age.
- Repo layout: `platform/` and `apps/` merged into `components/` (decision D16); Applications labelled `homelab/tier`. Paths changed only, no resources redeployed.
- Parent app `fest-descans` now groups `fest-descans-{web,admin,api}` (decision D17); ApplicationSet hardened with `preserveResourcesOnDeletion`.

## 2026-10-31
- Added `ha-config-backup` CronJob: nightly HA YAML mirror to private repo `eduardolivenza/home-assistant` (decision D18).
- Fixed doc paths broken by the D16 rename (`argocd-components/` → `argocd-apps/`).
- First runs of `ha-config-backup` hung: SSH/GitHub access was fine, but `rsync` (3 forked processes) copied everything and then waited forever (`hrtimer_nanosleep`/`poll`) with the server idle. Replaced by `rm` + `cp -a` in one process. Another case of processes never being woken up → strengthens the kernel 7.0.0-42 suspicion.
- 2026-11-01: first scheduled `ha-config-backup` run failed at 03:17: `apk add` could not reach dl-cdn.alpinelinux.org ("temporary error"), so git/openssh were "no such package". Switched to the pinned `alpine/git` image (no runtime installs) and added retries around the GitHub access check.

## 2026-11-02 — fest-descans PostgreSQL: official image, root cause of the hangs
- fest-page: Bitnami subchart (13.4.4) replaced by the official `postgres:18.6` image (decision D19). Migration: `pg_dump --clean --if-exists` → merge → ArgoCD pruned Bitnami and started an empty DB → restore → row counts matched (`1|0|1|1`). Old PVC kept for rollback.
- The new pod restarted twice ("in recovery mode" for minutes, liveness kills) and the node went NotReady for a while. `dmesg` showed `apparmor="DENIED" operation="signal" comm="postgres" signal=urg/usr1 peer="cri-containerd.apparmor.d//&unconfined"`: with `kernel.apparmor_restrict_unprivileged_unconfined = 1` container processes run under a stacked label and the runtime profile denies signals between them. **This is the root cause of the 2026-10-29/30 outage** (not io workers, not the disk). Fix: `appArmorProfile: Unconfined` for the postgres container → 0 denials, recovery in ~1 s.
- fest-page also: Tailwind 4, dotenv 18, jsdom 30, `revisionHistoryLimit: 3` on all Deployments.

## 2026-11-12 — HA internet exposure hardened
- HA is public through the tunnel and had `ip_ban_enabled: false` and `trusted_proxies` = all private ranges (incl. the LAN → any LAN device could spoof `X-Forwarded-For`).
- Edited `/config/.storage/http` (HA owns it since 2026.8; `yaml_migration_done: true`): `trusted_proxies: ["10.42.0.0/16"]` (verified with `ss`: cloudflared connects from its pod IPs 10.42.0.64/.66), `ip_ban_enabled: true`, `login_attempts_threshold: 5`. Removed the dead `http:` block from `configuration.yaml` (2027.2 blocker gone). Backups: `/config/http.bak-20261112`, `/config/configuration.yaml.bak-20261112`. Restarted, LAN and external access OK. Verified: a failed login over mobile data was logged with the phone's public IPv6, not a 10.42.x address.
- Pending: TOTP for all HA users; Cloudflare Access still on the roadmap.
- Section 4 of the HA review: `ha-config-backup` now also mirrors dashboards/helpers and `custom_components.txt` (first run OK, no secrets in the new files). New CronJob `ha-recordings-cleanup` (14 days); its first manual run deleted **all** existing recordings because they were all older than 14 days (expected, Edu confirmed they were not needed). Lesson: before adding a retention job, list what the first run will delete (`find ... -mtime +N` without `-delete`).
- HA 2026.11 absorbed HACS as the built-in **Marketplace** (Settings → Marketplace); there is no `hacs` custom integration any more.
- HA full backups set up: Google Drive integration (own OAuth client; `my.home-assistant.io` redirect sent the browser to a stale `localhost` URL saved in that browser → fixed on my.home-assistant.io). Daily 04:30, settings + history (DB only 19.6 MB), Drive + local, keep 7, encrypted. Test backup landed in Drive.
- Found: root LV is 98 GB (68 % used) on a 596 GB disk; docs said ~33 % of the disk.

## 2026-12-10 — www.festdescans.com redirects to the apex
- `www.festdescans.com` did not resolve (NXDOMAIN): no DNS record. Added in the Cloudflare dashboard a proxied CNAME `www` → `festdescans.com` and a Redirect Rule (301 to `https://festdescans.com` + same path, query string preserved). Verified: `https://www.festdescans.com/products?category=x` → 301 → `https://festdescans.com/products?category=x` → 200, in one hop (also from `http://`).
- Gotcha: a Redirect Rule does nothing until the hostname has a **proxied** DNS record; the first attempt had the rule but the record was missing.

## 2026-12-15 — HA restore from the UI wiped the install; Hisense AC replaced by ConnectLife
- Edu restored the Dec 10 backup from the HA UI to fix the Hisense AC. The restore deleted `/config`, then failed with `OSError: [Errno 16] Resource busy: '/config/recordings'` (hostPath mount) and HA booted as a fresh install (onboarding, 404). It also emptied `/home/edu/ha-recordings` (old mp4s recovered from the backup and moved back).
- Fix: dropped the mount temporarily, restored the Dec 14 backup from onboarding (key found in a Claude transcript), then re-mounted recordings at `/media/recordings` (values.yaml + `configuration.yaml` allowlist/media_dirs + recording automation path). Temporary `.bak` files and the copied backup `.tar` were deleted afterwards.
- Hisense: `hisense_ac_plugin` (Connectlife-LLC) broke after the HA restart on Dec 12; Hisense now rejects its refresh token (`600906 Illegal app`, upstream issue #51). Replaced by `connectlife` (oyvindwe) with username/password (Edu reset a password; the account was Google-only; website sign-in broken since Dec 12). Entity: `climate.sala_de_estar_aire_acondicionado_split`.
- Claude got SSH access to the server (dedicated key, see CLAUDE.md).

## 2026-12-15 — Reliability: watchdog, panic reboot, SMART, cleanups
- `journalctl --list-boots` showed 3 freezes (Dec 13 20:43, Dec 13 22:35, Dec 14 08:07, the last one down 8 h until someone power-cycled). No power loss (battery 100 %, AC online).
- Added the iTCO hardware watchdog via systemd (`RuntimeWatchdogSec=2min`) and `kernel.panic=10`, `panic_on_oops=1`, `softlockup_panic=1` (`host/`). `/etc/hosts` fixed (`asus_old` → `asusold`).
- SMART: PASSED, short self-test OK, no bad sectors (baseline in `homelab-context`).
- Deleted the old Bitnami PVC `data-fest-descans-api-postgresql-0`.
