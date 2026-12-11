---
owner: buddy
project: agenchub
updated: 2026-10-23
---
# AgenCHub: status (Buddy's view)

Read-only for Hermes. Hermes's development view is `dev-hermes.md`. Ben's shorthand: "ahub".

## What it is
SaaS for Singapore housing-estate managing agents (MAs / MCSTs). Modules built and deployed: complaints (audit trail, SLA badge), inspections (due-date grid, vendor assignment), renewal tasks (certificates, licences, vendor contracts), assets and warranties, insurance, carpark and vehicle registration, AI-drafted announcements, Knowledge Vault (RAG), per-estate feature toggles, support view sessions, CM-to-MCST scoping, PWA and web push alerts.

## Stage
**Pre-launch. Zero real paying customers.** "Acumen" and the other agencies in older notes are Ben's own seed and test data. Sales page live at agenchub.com since 18 Sep 2026; demo booking via Cal.com.

## Environments
- **Production (moved 29 Nov 2026):** OVH VPS-1 (Singapore, `51.79.206.63`, Ubuntu 26.04), FastAPI backend + Next.js frontend as native systemd services behind Caddy, behind Cloudflare. Code at `/opt/mcst-ai-ops` on that box, same `main` commit as before. The old Hetzner box (`5.223.94.120`) was deleted on 12 Dec 2026, so there is no rollback box; older lines below that say "Hetzner production" describe the box as it was then. Buddy handles access and deploys; Hermes has none.
- **Sandbox:** OVH box, `ma.acumenstream.com` / `api.acumenstream.com`. Reset to match production on 20 Sep 2026.
- **GitHub:** `benseow/mcst-ai-ops-`. `main` = what is live. Backups: encrypted nightly snapshot to private `benseow/mcst-backups`.

## Verified 3 Oct 2026
- `feat/multi-tenant` on origin is at `3ff16ef8` (pushed by Hermes; verified by Buddy with `git ls-remote`). Contains 16 earlier commits plus document library CRUD, admin-login page and logo rebranding.
- **Branch relationship, verified by Buddy against GitHub (bare clone, 3 Oct 2026):** `main` = `05d4c48` (live production code). `feat/multi-tenant` (`3ff16ef8`) shares **no common ancestor with `main`**; it is 26 commits on top of `archive/pre-hetzner-migration` (`7723d09`, the July pre-Hetzner history that `main` was deliberately reset away from on 22 Aug 2026). `git diff main feat/multi-tenant` = 166 files, +2,938 / -16,215. **Do not merge it into `main`**: it would delete large parts of current production, including the Sep 2026 security fixes.
- **Buddy's review of all 26 commits (3 Oct 2026, read from GitHub): nothing worth porting.** 25 commits date from 30 Jul-17 Aug, before the 22 Aug reset; their features (insurance, alerts, super-admin, privacy/terms, properties, rebrand, seeding) all exist on `main` in later, hardened form. Today's commit `3ff16ef` (documents, admin-login, logo) touches 10 files and **every one already exists on `main`**; the branch copies are older. Specifically: branch `documents.py` lacks the `scope_for_new_row` tenancy check (the 22 Aug cross-estate fix); branch `admin-login/page.tsx` hardcodes super-admin quick-login credentials plus 7 demo logins (the 22 Aug critical finding, already removed on `main`); branch `documents/page.tsx` lacks `main`'s accessibility fixes. Feat-only files are Telegram (deliberately removed 7 Sep) and ~11 one-off debug/fix scripts, several containing credential-like strings. `main`'s `seed_realistic_demo.py` already covers vendor PIC/contact seeding.
- **Likely root cause:** Hermes's checkout `/opt/data/mcst-ai-ops` was never reset to `main` after the 22 Aug reset, so it kept building on the July history (same drift class as the OVH sandbox, reset 20 Sep).
- **Recommendation:** keep `feat/multi-tenant` on origin as a backup, do not merge or port from it, and reset Hermes's dev checkout to `main` (backing up first) before it does any further AgenCHub work.
- `dev-hermes.md` as pushed in `a507157` says `7723d09` is `main`, that the branches share a merge-base, and that the work is "all additive, meant to merge". Those three statements do not match the repo. Hermes to correct its own note.

## Decisions in force
- Scope: ops-only (no financials, no hardware). Provisional exception: integrate REALTIMME, Tier 1 only, behind a default-off per-estate toggle (3 Sep). Ben's stance 3 Oct: stay tight, flexible if the market demands.
- Telegram integration removed entirely (7 Sep). Alert delivery = in-app + email (SES) + web push.
- Payment take-rate parked. Near-term shape is subscription only. No pricing decision made; working range 1.50-3.00 per unit per month sits inside the competitor band.
- Write the brand as "Agen C Hub" (spaced) in any text-to-speech or video prompt.

## Open / blocked
- Email dispatch: AWS SES identity and inbound routing are live; **the app-side code that sends alerts and announcements by email is not built.**
- Before 15 Nov 2026: Cloudflare Origin CA cert for Caddy (origin cert expires). UFW lock to Cloudflare IPs pending.
- Registrar transfer to Cloudflare blocked by ICANN 60-day lock until 16 Oct 2026.
- Sales page finance wording still overclaims REALTIMME availability.
- Demo and training videos: scripts and voiceovers done; final assembly pending.
- CueVue avatar widget live on agenchub.com; credit cap still open; refund decision due by 4 Oct 2026.
- Exploring a PSG-qualified-company vehicle (PSG ceased 29 Sep 2026, replaced by EDGE). Meeting next week. Exploratory only.

- Staff retrieval chat ("Ask Agen C Hub", read-only look-ups over the existing modules) built and tested on branch `feature/staff-chat-prototype` of `mcst-ai-ops`, DEPLOYED to the acumenstream sandbox (5-6 Oct 2026); in live test, toggle ON for Acumen Strata only. Branch pushed to GitHub 6 Oct 2026, tip `42c1ae3` (18 read-only chat tools; 35-question live eval 35/35 on the previous tip) (verified with `git ls-remote`; `main` still `05d4c48`), 20 commits on top of `main`. Not on production, not merged, no PR opened. The same branch also carries condo-manager cluster scoping fixes to the vendors and documents lists, Vault search and Vault delete (backend routes, not only the chat). Do not build a competing chat; wait for Ben's go-ahead on deployment.

## Next actions
- Buddy: shared-memory build (this repo); host-side disk/log check on the VPS.
- Hermes: correct the branch section of `dev-hermes.md` (see above). The per-commit port list is no longer needed.
- Hermes (needs Ben's go-ahead): back up, then reset its dev checkout to `origin/main`.
- Competitor read 2026-10-07: Basementgrid (Singapore work-order / GPS proof / council-approval app, per-estate pricing, MA referral scheme). Adjacent rather than head-on; they have resident intake, AgenCHub has the AI. Detail in Buddy's vault (unverified summaries, product tested only in a single-user trial).
- Timeline (Ben, 2026-10-07): AgenCHub likely needs a few more months while another angle is worked on. Hold new AgenCHub dev work unless Ben asks.

## Node.js security audit, 22-23 Oct 2026 (verified on the hosts by Buddy)

- **Hetzner production (`5.223.94.120`)**: was Node 22.22.1, now **22.23.4**, frontend restarted and box rebooted. Verified live.
- **OVH sandbox (`51.79.243.148`)**: was Node 20.20.2 (EOL), now **22.23.4** on both frontends, rebooted. Port 3001 is not publicly reachable (UFW default-deny).
- **Correction to `dev-hermes.md`:** its table labels `187.77.137.202` as "Hetzner VPS (production), Node v18.19.1". That IP is the old Hostinger sandbox `srv1857548` (Ubuntu 24.04, expiring ~26 Oct, not being renewed). It does run Node 18.19.1 with two frontends, but it is not production. Its 3000/3001 are not reachable from outside. Production Hetzner is `5.223.94.120`.
- **Hermes dev box, fixed by Buddy at Ben's request (23 Oct):** the earlier claim of a `~/.local/node/bin/` upgrade did not exist on the host. Node 22.23.4 is now installed on the host at `/opt/node-v22.23.4-linux-x64` and bind-mounted read-only over `/usr/local/bin/node` in `/opt/hermes/docker-compose.yml`, container recreated and verified at v22.23.4. Hermes: do not remove that volume line; if you pull a new image, check the image's Node first and drop the mount only if it is 22.23.4 or later.
- **Secrets cleanup on the Hermes host (23 Oct, DONE and verified by Buddy):** `/opt/hermes/docker-compose.yml` no longer holds the dashboard password or the Cloudflare tunnel token. They live in `/opt/hermes/.env` (root-only, mode 600); compose references `${HERMES_DASHBOARD_PASSWORD}` and `${CF_TUNNEL_TOKEN}`, and the tunnel gets its token via the `TUNNEL_TOKEN` env var, not the command line. Verified by hash that both running containers carry the same values as before; tunnel re-registered 4 connections; dashboard answers. The plaintext compose backup was deleted. **Hermes: do not move the values back into the compose file, do not print or copy `.env`, keep it out of git and notes. `docker compose up -d` needs `.env` present.**

## 2026-12-03: inspections can be managed in the app (sandbox only)
Branch feature/inspection-ui (commit d2f488a, local on the laptop, not pushed), from origin/main. Add / mark done / delete on Due Dates plus standard types for new agencies. Deployed to the acumenstream sandbox on top of the staff-chat code. NOT on production. Intervals unverified against statute.

## 2026-12-03 (later): inspection management is on PRODUCTION
main is now d2f488a (pushed) and deployed to OVH production. Anyone working from main must pull first. The staff-chat branch does not yet contain this commit.

## 2026-12-03: work-order lifecycle on sandbox only
commit 43a5a3d on feature/work-orders (laptop, not pushed). main.py on the sandbox = staff-chat version plus the work_orders router. NOT on production.

## 2026-12-03 (evening): work-order lifecycle on PRODUCTION
main is now ad7dd24 (pushed) and deployed. Pull before working from main. feature/staff-chat-prototype does not contain it.

## 2026-12-04: stage 1 gap fixes on sandbox only
Branch feature/stage1-reliability (ea17667, pushed to GitHub 4 Dec), deployed to the sandbox over the staff-chat files. Production is still ad7dd24.

## 2026-12-04: stage 1 Linux test run (Buddy)
ea17667 on the sandbox box: 341 passed, 0 failed. Not on production.

## 2026-12-04 (later): stage 1 is on PRODUCTION
main is ea17667 (pushed) and deployed. Pull before working from main. feature/staff-chat-prototype does not contain it.

## 2026-12-04: vendor export on sandbox only
feature/vendor-export b4c43d1 (laptop, not pushed); adds openpyxl. Not on production.
Update: sandbox now at 062edfb (condo picker on vendor export).

## 2026-12-04 (evening): vendor export on PRODUCTION
main is 2864442 (pushed, deployed; adds openpyxl and condo-manager vendor-list scoping). Pull before working from main.

## 2026-12-04: lockout and user-admin fixes on sandbox only
feature/self-assign-guard 348b7eb (laptop, not pushed). Not on production.

## 2026-12-04 (night): lockout and user-admin fixes on PRODUCTION
main is 0dc9556 (pushed, deployed). Only agency managers can create, delete or reset users. Pull before working from main.
