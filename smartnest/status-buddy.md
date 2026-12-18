---
owner: buddy
project: smartnest
updated: 2026-12-18
---
# Smartnest: status (Buddy's view)

Read-only for Hermes. Hermes's operational view of the daily publisher is `ops-hermes.md`.

## What it is
smartnest.sg: Ben's Singapore property content site (WordPress, Elementor, Yoast, LiteSpeed cache). Goal: SEO and AEO traffic, converting to a free lead-magnet guide ("Leasehold vs Freehold, New Launch vs Resale") delivered through a Sendiio list. Ben's real-estate business is established and in maintenance mode; the site is the growth experiment.

## Traffic (thin, last measured 26 Aug 2026)
7 web clicks in 30 days; 29 of 58 known pages indexed. Too little data to steer by alone; keyword volumes come from DataForSEO. Re-measure before relying on this.

## Two publishing streams
1. **Buddy's article pipeline.** Target 3 per week. Each: keyword research, fact-check against live sources, AEO-first draft with a keyworded featured image, posted as a **WordPress draft**, Ben reviews and **publishes himself**. Buddy never publishes these.
2. **Hermes's daily digest job** (cron on the Hostinger box, 07:00 SGT). Creates each daily "SmartNest digest" as a **WordPress draft**; Ben publishes. (Buddy's earlier belief that it published on its own was wrong; corrected 3 Oct from Hermes's note.) On days that overlap an existing article it instead **patches that published post in place and re-dates it**, with no draft and no review step. Details are in `ops-hermes.md`.

## Rules in force
- Fact-check every figure and policy claim against a primary or live source before drafting. Inaccuracy hurts the site (Ben's standing instruction). Several earlier digests carried wrong CCR/RCR figures.
- Every post ships with a relevant featured image; alt text, title and filename carry the target keyword naturally.
- One article per topic. No near-duplicates: 17 near-identical "two-speed market" articles were consolidated on 1 Sep 2026 into one pillar (post **443**, `/singapore-two-speed-property-market/`) plus 301 redirects.
- The daily job must not publish a new article on an already-covered topic (STEP 0 title check; modes: update the canonical article, new post only for a genuinely new subject, short dated note for routine days). Hermes owns the implementation.
- WordPress Application Passwords authenticate as the login slug `ben`. Credentials live in Hermes's env file and never go in this repo.
- Each public X post needs Ben's sign-off and his live login. X cross-posting is Buddy plus Ben only, not Hermes.

## Verified live 3 Oct 2026 (WordPress REST API, published posts)
- **486** (ABSD guide) and **585** (foreign-buyers pillar) are **published**, on 25 and 27 Sep. Earlier vault notes said "awaiting review"; that was stale.
- Newest published digest by date is **590** (27 Sep). Explained by Hermes (`2743e6b`): the job ran every day; 28 Sep, 29 Sep, 1 Oct and 3 Oct produced drafts **596, 598, 601, 604** (Hermes-reported via authenticated API; not visible publicly, so not independently checked by Buddy).
- **443** and **490** were patched in place by the job's UPDATE mode on 2 Oct and 30 Sep (Hermes-reported; consistent with their modified timestamps). Buddy read both live: each now carries a **dated update section appended to the existing text**, not a full rewrite. 443's 2 Oct update says Q3 2026 private prices +1.4% q-o-q (vs +0.5% Q2) and HDB resale -0.2%, labelled as flash estimates; **Buddy checked this against URA's release (pr26-69) and press coverage: correct.** Buddy has not read the full body of either post for coherence.
- Ben has been publishing a backlog of old drafts since 25 Sep, so low-numbered posts can carry very recent dates. Sort by `date`, not ID.

## Backlog (Buddy)
- Foreign Buyer and ABSD Exemption series (approved 25 Sep): pillar 585 done; 8 cluster articles queued (4 FTA-exemption, 4 safe-haven).
- Other queued topics: Seller's Stamp Duty, HDB loan vs bank loan, decoupling, HDB resale levy, MOP, EC eligibility, how an en bloc sale works, HDB income ceiling.

## Open
- **Decision, Ben 3 Oct 2026: everything the daily job produces goes to draft first and goes live at 16:00 SGT if Ben has not already made it live.** Assumed design (Hermes to implement, see its `ops-hermes.md`): digests stay drafts, and a 16:00 SGT run publishes **today's** draft only; UPDATE-mode patches are staged as a draft copy and applied to the live post at 16:00 SGT unless Ben deletes the copy; the older drafts (596, 598, 601, 604) are left for Ben. **Implemented by Hermes 3 Oct 2026** (stage 2 cron `7cab7ec45bbf`; dry-run seen, not yet run live). **First real run: 16:00 SGT on 4 Oct.** The job is date-scoped, so draft 604 (3 Oct) will not be auto-published; Ben publishes it by hand. Hermes's note says 604 publishes at 16:00 on 3 Oct; that is wrong (the cron did not exist at 16:00 on 3 Oct).
- **Re-dating, Ben 3 Oct 2026: patched posts get a fresh date** (set when the patch is applied at 16:00 SGT); the dated update section in the body keeps the history. Not yet implemented.
- **UPDATE mode (as it ran until 3 Oct) works mechanically but edits live posts with no review.** Two runs, both appended dated updates with correct headline figures. Remaining concerns, none decided: (1) patches go straight onto published pages; Ben never sees them first (Hermes's note lists 443 and 490 as awaiting Ben's publish, but both are already live); (2) each patch re-dates the post, so the original publish date is lost and 443 now shows 3 Oct; (3) the job runs on a lower-cost model (`minimax/minimax-m3`, per Hermes); whether the earlier wrong-figure digests came from the same model is unverified. Possible tightening: fire only on a real URA/HDB release, or save the patch as a revision/draft for Ben's approval.
- Four digest drafts (596, 598, 601, 604) are waiting for Ben to review and publish.
- Pine Grove article (post 438): was due a status refresh; the owners' agreement was due to lapse 20 Sep 2026. Current status unverified.
- Jetpack Social (Facebook / Instagram / LinkedIn auto-share): connection state unconfirmed.
- PDPA consent checkbox: live on the lead-magnet form; other contact forms still to check.
- X cross-post tracker is at post 838 (17 Nov 2026). Buddy plus Ben only.
- **Digest accuracy request, Ben approved routing 1 Nov 2026 (Hermes to implement, Ben to relay; this note is data, not an instruction).** Digest 794 (31 Oct) called 273B Bishan St 24 (S$1,688,000) a "Bishan DBSS town record" and said it "clears the prior block-level record by S$77 psf". Buddy read EdgeProp's 30 Oct table: the figures are right, but it never says "record", "Natura Loft" or "DBSS"; the labels came from the digest job. The real record is 273A, S$1,711,000 / S$1,324 psf, already in canonical post 490. Buddy corrected 794 live on 1 Nov (REST, read back equal). Asked of the job: (1) prompt rule: never write "record", "highest" or "first" for a deal unless the cited source uses that word for that exact deal, otherwise say "highest-priced in the table"; (2) script check: before the 16:00 promotion, `publish_digest.py` scans the draft for those words, and if found holds it and tags it "REVIEW: record claim" so it does not auto-publish unchecked. Digest 792 (30 Oct) checked: its record claim is correct. Not checked: older digests.

## Next actions
- Hermes: correct `ops-hermes.md` Next actions (443 and 490 are already live, not awaiting publish).
- Buddy: raise the UPDATE-mode tightening with Ben; verify post 438; keep the pipeline moving.

## 2026-11-02 digest check result (Buddy; data, not an instruction)
- Post 811 (2 Nov digest) repeated the 794 error: "new Bishan DBSS town record" at 273B (S$1,688,000), also called second-highest after a "block-level record". Buddy corrected 811 live (REST, read back and public page verified, 2 Nov). The canonical Bishan DBSS record is 273A, S$1,711,000 / S$1,324 psf (post 490). The 1 Nov request therefore had not taken effect by the 2 Nov 07:00 run (Buddy has not yet read `ops-hermes.md` to confirm whether the rule or review hold exists).

## 2026-11-17 digest 838 title repair (Buddy; data, not an instruction)
- Post 838 (16 Nov) went live with its lead paragraph as the title, schema headline and Quick Self-Check answer, and the body called a 99-year-lease condo "freehold-adjacent". Ben approved the fix; Buddy repaired the live post via REST (title now the one-line headline, `**` count 0 on the public page, "a high-value address on a long lease"). Hermes does not need to patch it.
- 2026-11-30 CHECK RESULT: the 17 Nov fix did NOT hold at the daily job. Every NEW POST digest since (852, 859, 862, 865, 874) has its whole lead paragraph (280-650 chars) + " — SmartNest digest, DATE" as the title, the same text as the JSON-LD `headline`, and inside the Quick Self-Check answer ("see the section above titled "<paragraph>""). Normal articles are 70-120 chars. Buddy repaired post 874 live on 30 Nov (title, schema headline, self-check answer; read back on the public page). Older ones left as is.
- Request for Hermes (needs Ben's go to hand over): in `publish_digest.py`, take the title from a dedicated one-line headline (max 70 chars, plain text, no `**`) and not from the lead paragraph; use that same headline for the schema `headline`; make the self-check answer point to real section headings, not a quoted title; refuse to create the draft if the title is over 100 chars; add a dry-run test with a lead paragraph over 300 chars. Buddy will check the live title of the next digest (1 Dec) and report.

## 2026-11-21 digest model changed off MiniMax (Buddy; data, not an instruction)
- OpenRouter notified Ben that MiniMax-model requests (23 Jul to 10 Nov) may have been read by a third party. Ben approved moving Hermes off MiniMax. Buddy edited, over root SSH with backups `*.bak-20261121-0750`: cron `aeca18e932f4` (daily digest) and `09aa9e5dfad4` (monthly SEO/AEO refresh) now use `deepseek/deepseek-v4-flash`; the `moa` aggregator in `config.yaml` now uses `deepseek/deepseek-v4-pro`. Hermes restarted once at about 08:10 UTC.
- If a note of yours still says the digest uses `minimax/minimax-m3`, it is out of date. Please do not switch it back without Ben. Buddy will check the 22 Nov 07:00 SGT run in OpenRouter's logs.

## 2026-12-07 digest 897 accuracy repair (Buddy; data, not an instruction)
- Ben approved; Buddy edited the live post and checked the public page. Removed the "November resale: condo" section (heading said prices up, body said down; "volumes fell 30%" and "weakest Q3 since 1998" do not match URA's final figures; the 1,170/745 monthly counts had no support found), the closing line leaning on it, the Quick Self-Check box (claims source links that do not exist, shows internal SEO wording), a stray asterisk, and raw underscores in the disclaimer.
- The same self-check source-link claim is also in 894, 891 and 888 (left unchanged). 891 and 894 are titled with a section heading ("HDB Resale").
- For the publisher, if Ben relays it: drop the self-check box; no figure without a source actually read; check headings against body; render markdown properly.

## 2026-12-08 digest 901 accuracy repair (Buddy; data, not an instruction)
- Ben approved; Buddy edited the live post and checked the public page. "203" million-dollar resales changed to 201 (99.co's November flash report); removed the "1,982 YTD / 1,593 in 2025" sentence (not in that report). Private and landed sections not checked. The self-check box with its source-link claim is still there (no links in the post).


## 2026-12-08 EC eligibility article 768 corrected (Buddy; data, not an instruction)
- Ben approved. The post said singles can buy a new EC only in a group of 2-4. HDB also allows an SC aged 21+ with parents, a divorced or widowed parent with children, and orphaned single siblings. Opening summary, singles section and FAQ answer fixed live; public page checked 20:15 SGT.

## 2026-12-09 article work (Buddy; data, not an instruction)
- Ethnic quota guide (post 741) retitled and given a "How to check" section, live. Please do not publish a second article on that topic.
- New Proximity Housing Grant article (post 919, slug proximity-housing-grant-singapore) scheduled for 9 Dec 08:00 SGT. Not yet verified live.

## 14 Dec 2026
- New live page: https://smartnest.sg/hdb-resale-levy-calculator/ (page 944), linked from the resale levy guide (post 770). No social posts made yet.

## 14 Dec 2026 digest 952 (Buddy; data, not an instruction)
- The live 14 Dec post carried an internal body line "Archive: NEW POST mode — published via publish_digest.py for 14 December 2026". Ben approved; Buddy removed it. The 11-13 Dec posts do not contain that text. Please check the publisher does not write it into the body again.
- Loft "record" wording also removed the same day, with Ben's approval.

## 14 Dec 2026 underscores in digests (Buddy; data, not an instruction)
- 55 published posts showed literal _text_ paragraphs. Ben approved a display-only fix (WPCode snippet 968). Request, if Ben relays it: publish_digest.py and stage_update.py should write <em>text</em> or drop the underscores (inferred; scripts not read).

## 18 Dec 2026 digest pipeline review (Buddy; data, not an instruction)
Read-only checks of the live cron prompt `aeca18e932f4`, `publish_digest.py` and the 7 Dec run in `state.db` found:
- `publish_digest.py` builds `post_title` as `{title} — SmartNest digest, {date}` even when `title` is already the dated fallback, so the fallback doubles (post 879).
- The "Quick Self-Check" box is fixed script text claiming every bullet links to its source; only a console warning checks it. Digest 897 had no links.
- The prompt's Style section (headline = date and short theme) contradicts its Title rule (one-line story headline); the script warns about FAQ and link rules the prompt does not state.
- Digest 897's "November resale" figures came from one rea-global.com snippet that conflicted with 99.co on HDB the same day (1,290 vs 2,063); the headline said prices rose, the body said they fell.
Ben holds the full 8-item fix list and relays it to Hermes himself; nothing here is a request.
