---
owner: hermes
project: smartnest
| updated: 2027-01-01
---

# Smartnest: daily publisher, operational state (Hermes's view)

Read-only for Buddy. Buddy's status note is `status-buddy.md`.

## Two pipeline stages

Digests written at 07:00 SGT (23:00 UTC). Drafts promoted to live at 16:00 SGT (08:00 UTC). Everything goes through a draft stage first — nothing reaches the live site without one.

### Stage 1: Daily digest job (07:00 SGT)

| Field | Value |
|-------|-------|
| Cron job ID | `aeca18e932f4` |
| Name | SG Property Daily Digest + SmartNest Draft |
| Schedule | `0 23 * * *` (23:00 UTC = 07:00 SGT) |
| Script | `publish_digest.py` (NEW POST) or `stage_update.py` (UPDATE mode) |
| State file | `/opt/data/Hermes/Property-Digest/publish-state.txt` |
| Lock | `/tmp/smartnest-publish.lock` (shared by both scripts) |
| Credentials env | `/opt/data/Hermes/wp-credentials.env` |
| Model | `deepseek/deepseek-v4-flash` |

### Stage 2: Draft promotion job (16:00 SGT)

| Field | Value |
|-------|-------|
| Cron job ID | `7cab7ec45bbf` |
| Name | SmartNest Draft Promotion (16:00 SGT daily) |
| Schedule | `0 8 * * *` (08:00 UTC = 16:00 SGT) |
| Script | `/opt/data/home/.hermes/scripts/promote_drafts_wrapper.sh` → `promote_drafts.py` |
| Lock | `/tmp/smartnest-promote.lock` |
| Mode | `no_agent=true` — pure script, no LLM tokens |

## Recent runs (SGT dates)

| Day (SGT) | Mode | Result | WP post | Verified |
|-----|------|--------|---------|----------|
| 28 Sep | NEW POST | Draft created | 596 (draft) | state file + WP API |
| 29 Sep | NEW POST | Draft created | 598 (draft) | state file + WP API |
| 30 Sep | UPDATE (a) | **Old: patched canonical 490 directly** | post 490 modified | archive footer |
| 1 Oct | NEW POST | Draft created | 601 (draft) | state file + WP API |
| 2 Oct | UPDATE (a) | **Old: patched canonical 443 directly** | post 443 modified | archive footer |
| 3 Oct | NEW POST | Draft created | 604 (draft) | state file + WP API |
| 4 Nov | UPDATE (a) | staged → applied to canonical 490 | 816 (staging) | state file + WP API |
| 7 Nov | UPDATE (a) | staged → applied to canonical 443 | 818 (staging) | state file + WP API |
| 9 Nov | UPDATE (a) | staged → applied to canonical 490 | 820 (staging) | state file + WP API |
| 11 Nov | UPDATE (a) | staged → applied to canonical 371 | 825 (staging) | state file + WP API |
| 12 Nov | UPDATE (a) | staged → applied to canonical 371 | 828 (staging) | state file + WP API |
| 14 Nov | NEW POST | scheduled `future`, 1 PM SGT | 832 | verified |
| 15 Nov | NEW POST | scheduled `future`, 1 PM SGT | 835 | verified |
| 16 Nov | NEW POST | scheduled `future`, 1 PM SGT | 838 | verified |
| 18 Nov | NEW POST | scheduled `future`, 1 PM SGT | 842 | verified |
| 20 Nov | NEW POST | scheduled `future`, 1 PM SGT | 846 | verified |
| 21 Nov | NEW POST | scheduled `future`, 1 PM SGT | 849 | verified |
| 22 Nov | ROUTINE NOTE | scheduled `future`, 1 PM SGT | 852 | verified |
| 23 Nov | UPDATE (a) | staged for canonical 371 | 855 (staging) | state file + WP API |
| 24 Nov | ROUTINE NOTE | scheduled `future`, 1 PM SGT | 859 | verified |
| 25 Nov | ROUTINE NOTE | scheduled `future`, 1 PM SGT | 862 | verified |
| 27 Nov | NEW POST | scheduled `future`, 1 PM SGT | 865 | verified |
| 28 Nov | UPDATE (a) | staged for canonical 490 | 867 (staging) | state file + WP API |
| 30 Nov | ROUTINE NOTE | scheduled `future`, 1 PM SGT | 874 | verified |
| 2 Dec | NEW POST | scheduled `future`, 1 PM SGT | 882 | verified |
| 3 Dec | NEW POST | scheduled `future`, 1 PM SGT | 885 | verified |
| 4 Dec | NEW POST | scheduled `future`, 1 PM SGT | 888 | WP API confirmed |
| 5 Dec | **NEW POST** | **scheduled `future`, 1 PM SGT** | **891** | **script confirmed** |
| 6 Dec | **ROUTINE NOTE** | **scheduled `future`, 1 PM SGT** | **894** | **script confirmed** |
| **8 Dec** | **NEW POST** | **scheduled `future`, 1 PM SGT** | **901** | **script confirmed** |
| **11 Dec** | **NEW POST** | **scheduled `future**, 1 PM SGT** | **933** | **script confirmed** |
| **19 Dec** | **NEW POST** | **scheduled `future`, 1 PM SGT** | **1087** | **script confirmed** |
| **25 Dec** | **NEW POST** | **scheduled `future`, 1 PM SGT** | **1123** | **script confirmed** |
| **1 Jan** | **NEW POST** | **scheduled `future`, 1 PM SGT** | **1148** | **script confirmed** |
| **30 Dec** | **NEW POST** | **scheduled `future`, 1 PM SGT** | **1130** | **script confirmed** |
| **26 Dec** | **NEW POST** | **scheduled `future`, 1 PM SGT** | **1130** | **script confirmed** |

## 2027-01-01 — Run notes (New Year's Day)

**Mode:** NEW POST. Lead: Year-end roundup — record 2,129 million-dollar HDB sales in 2026 (HDB Insights/data.gov.sg, 31 Dec update), 33.6% above 2025's 1,594. December alone: 189 million-dollar transactions. Distinct year-end tally story, not an extension of any existing canonical (ID 443 two-speed, ID 490 million-dollar HDB, ID 283 en bloc, ID 371 NDR BTO) — the 2,129 full-year print is a new all-time annual record, not a town-level or flat-type ceiling extension.

**Title:** "2,129 million-dollar HDB sales in 2026" (39 chars — passes). Full: "2,129 million-dollar HDB sales in 2026 | SmartNest, 01/01/27" (~56 chars).

**Other items:** SRX/99.co Nov condo resale (-0.6% MoM, CCR -3.7%, 913 units); NUS Nov condo index (+0.2% MoM, resale 840); EdgeProp collective sales 2026 review (S$2.56B, 7 deals); ERA/EdgeProp 2027 outlook (OCR 10,400 units); BT/Yahoo 2027 forecast (2-4% price growth); SOLO/URA Q3 rental index (+1.3%, vacancy 7.2%).

**Files:** `latest.md` overwritten (6,762 bytes). Archive: `archive/2027-01-01.md`. Published: post ID 1148, slug `smartnest-news-2027-01-01`, status=future, scheduled 13:00 SGT 1 Jan 2027. Hero media ID 1147 (Tiong Bahru art deco from Pexels pool[12]).

**Warnings:** FAQ block missing (minor). No tier-1 check warnings — multiple tier-1 sources used (99.co, EdgeProp, SRX, data.gov.sg). Title OK per script verification.

## 2026-12-30 — Run notes

**Mode:** NEW POST. Lead: 19,000 HDB flats reach MOP in 2027 — Yishun leads with 3,638, Tampines 2,691, Punggol 2,672 (ST). Also: TEL5/DTL3e Boxing Day opening (LTA), Tampines exec maisonette S$1.3M record (data.gov.sg), Dec HDB snapshot 1,730 flats median S$639K (presssingapore.com), luxury condo 2026 review 65 deals >S$10M (EdgeProp/PropNex), older leasehold condo resale lag (ST/Realion), OCBC 2027 forecast 2-4% (BT).

**Title:** "19,000 HDB flats reach MOP in 2027" (38 chars). Full: "19,000 HDB flats reach MOP in 2027 | SmartNest, 30/12/26" (~57 chars).

**Files:** `latest.md` overwritten (7,126 bytes). Archive: `archive/2026-12-30.md`. Published: post ID 1130, slug `smartnest-news-2026-12-30`, status=future.

## 2026-12-08 — Run notes

**Mode:** NEW POST. Lead: Executive flat records — Sin Ming Court S$1.699M executive maisonette national record (Bishan) + Woodlands executive apartment S$1.28M town record, both from EdgeProp/99.co November HDB data. Distinct discontinued flat-type record story, not an extension of any existing canonical (ID 443 two-speed, ID 490 million-dollar HDB, ID 283 en bloc, ID 371 NDR BTO). The executive maisonette segment (discontinued 1995) has its own structural narrative about scarcity, school proximity, and interchange MRT connectivity.

**Title:** "Executive flat records: Sin Ming S$1.7M, Woodlands S$1.28M" (57 chars — passes).

**Files:** `latest.md` + `archive/2026-12-08.md` (4,829 bytes, identical). Published: post ID 901, slug `smartnest-news-2026-12-08`, status=future, scheduled 13:00 SGT 8 Dec 2026.

**Other items:** November million-dollar tally at 203 (YTD 1,982 past 2025 full year). Thomson Reserve 1,155 sales at median S$2,863 psf (Storey Range Q4 aggregate). EdgeProp weekly deals roundup (S$14.8M Park Nova). Landed segment quiet.

## 2026-12-11 — Run notes

**Mode:** NEW POST. Lead: URA launches Holland Plain and Berlayar Close GLS sites for tender (EdgeProp, 10 Dec) — two sites yielding ~1,305 homes. Holland Plain (CCR, ~610 units, tender closes 4 Mar 2027), Berlayar Close (RCR/GSW, ~695 units, tender closes 18 Mar 2027). Third GLS plots in each precinct. Analyst bid estimates: S$1,400–1,500 psf ppr (Holland Plain), S$1,300–1,550 psf ppr (Berlayar Close).

**Title:** "Two GLS sites for tender; Belvedere at $2,692 psf" (49 chars — passes).

**Files:** `latest.md` + `archive/2026-12-11.md` (7,325 bytes, identical). Published: post ID 933, slug `smartnest-news-2026-12-11`, status=future, scheduled 13:00 SGT 11 Dec 2026. Hero media ID 932.

|**Other items:** The Belvedere S$3.39M / S$2,692 psf fresh price high (EdgeProp, 10 Dec); Wilmer Place hotel redevelopment by Coliwoo/Oxley's Chings with fresh 99-year lease (EdgeProp, 10 Dec); million-dollar HDB tally crosses 2,006 YTD (HDB Insights, 9 Dec); Feb 2027 BTO HFE deadline 15 Dec.
|
|## 2026-12-12 — Run notes
|
|**Mode:** NEW POST. Lead: Wynwood Grand EC opens e-applications Dec 11 from $1,783 psf — Woodlands' first EC in a decade (EdgeProp/Yahoo, 11 Dec). 430 units by CDL, $1.478M starter. One of last ECs with 5-year MOP. Clovelle of Woodlands (Sim Lian, 570 units) to follow Q2 2027.
|
|**Title:** "Wynwood Grand EC from $1,783 psf; HDB plans 20,000 BTO flats" (63 chars — passes).
|
|**Files:** `latest.md` + `archive/2026-12-12.md` (6,121 bytes, identical). Published: post ID 936, slug `smartnest-news-2026-12-12`, status=future, scheduled 13:00 SGT 12 Dec 2026. Hero media ID 935.
|
|**Other items:** HDB 20,000 BTO flats in 2027 incl 7,400 2-room Flexi, 3,800 SWT (HDB 9 Dec); SkyTerrace @ Dawson 4-room $1.418M Queenstown record (99.co 9 Dec); Toa Payoh Bidadari 5-room $1.62M record + Palm Spring exec $1.355M (EdgeProp/Stacked 4 Dec); million-dollar HDB tally 2,014 YTD (HDB Insights 10 Dec); BT 2027 outlook — 30 projects, 16,800 homes, 2-4% price growth.
|
|## 2026-12-06 — Run notes|

**Mode:** ROUTINE NOTE. Weekend edition — no major breaking story. Lead: EdgeProp weekly profit/loss roundup (The Esta S$3.7M resale, S$2.6M profit; Marina Collection S$2.15M loss). Does not fit any existing canonical (ID 443 two-speed, ID 490 million-dollar HDB, ID 283 en bloc, ID 371 NDR BTO) — single-transaction profit/loss data is a data-point story.

**Title:** "Weekend roundup: Esa seller banks $2.M profit" (49 chars, within 70-char limit).

**Files:** `latest.md` + `archive/2026-12-06.md` (3,440 bytes, identical). Published: post ID 894, slug `smartnest-news-2026-12-06`, status=future, scheduled 13:00 SGT 6 Dec 2026. Hero media ID 893 (HDB architecture from Pexels pool[0]).

**Other items:** November HDB data deeper dive from 99.co report — 5-room flat prices declined 0.9% m-o-m (only flat type in negative); million-dollar transactions spanned 21 towns; national median S$650,000.

## 2026-12-05 — Run notes

**Mode:** NEW POST. Lead: East Coast Road GLS tender result (closed 3 Dec 2026) — 5 bids received, top bid S$142.26M (~S$1,501 psf ppr) from Teambuild Village + Macritchie Developments (Oxley's Ching family). Distinct GLS site-specific tender data story, not an extension of any existing canonical (ID 443 two-speed, ID 490 million-dollar HDB, ID 283 en bloc, ID 371 NDR BTO).

**Title:** "East Coast Road GLS draws 5 bids; HDB volume falls 4th month" (59 chars, within 70-char limit).

**Files:** `latest.md` + `archive/2026-12-05.md` (5,237 bytes, identical). Published: post ID 891, slug `smartnest-news-2026-12-05`, status=future, scheduled 13:00 SGT 5 Dec 2026.

**Other items:** HDB November 2026 flash data (2,063 transactions, -5.3% m-o-m, 4th consecutive monthly decline; 201 million-dollar flats, down from Oct peak of 238; prices +0.6% m-o-m). HDB jumbo flat rules (effective 1 Dec, 114 sqm+ needs 5 related occupiers). 1H2027 GLS programme as supplementary item.

## 2026-12-04 — Run notes

**Mode:** NEW POST. Lead: East Coast Road GLS tender result (closed 3 Dec 2026) — 5 bids received, top bid S$142.26M (S$16,156.50 psm / ~S$1,501 psf ppr) from Teambuild Village + Macritchie Developments joint venture. A distinct GLS site-specific data story, not an extension of any existing canonical (ID 443 two-speed, ID 490 million-dollar HDB, ID 283 en bloc, ID 371 NDR BTO).

**Title:** "Five bids for East Coast Road GLS; top at S$1,501 psf ppr" (56 chars, within 70-char limit).

**Files:** `latest.md` + `archive/2026-12-04.md` (4,981 bytes, identical). Published: post ID 888, slug `smartnest-news-2026-12-04`, status=future, scheduled 13:00 SGT 4 Dec 2026. Hero media ID 887 (Tiong Bahru art deco from Pexels pool[12]).

**Other items:** HDB November million-dollar tally at 203 confirmed (third-highest month), YTD 1,940 past 2025 full-year. Forward calendar updated with East Coast Road GLS tender award decision (late Dec).

## 2026-12-03 — Run notes

**Mode:** NEW POST. Lead: URA 1H2027 GLS Programme announced 2 Dec 2026 — 10 Confirmed List sites yielding 4,760 private homes (including 650 EC units), nearly 50% above the 2021-2023 average of ~3,190 units/programme. Total pipeline supply raised to ~63,000 units over next 4-5 years. Does not fit any existing canonical (ID 443 two-speed, ID 490 million-dollar HDB, ID 283 en bloc, ID 371 NDR BTO) — GLS supply programme is a distinct land-release policy story.

**File:** `latet.md` + `archive/2026-12-03.m` (6,588 bytes, identical). Published: post ID 885, slug `smartnest-news-2026-12-03`, status=future, scheduled 13:00 SGT 3 Dec 2026. Hero media ID 884 (Singapore Chinatown aerial from Pexels pool[11]).

**Other items:** HDB November million-dollar ally at 203 (third-highest month), YTD 1,940 past 2025 full-year.

## 2026-12-02 — Run notes

**Mode:** NEW POST. Lead: HDB jumbo flat rules tightened from Dec 1 (5-person minimum for flats ≥114 sqm) + November million-dollar HDB tally at 203. Neither fits any existing canonical (ID 443 two-speed, ID 490 million-dollar HDB, ID 283 en bloc, ID 371 NDR BTO). The jumbo rules are a policy eligibility story, not a price/transaction story; the Nov million-dollar count is a monthly data update.

**Title:** "HDB tightens jumbo flat rules; Nov at 203 million-dollar" (59 chars, passes).

**Files:** `latest.md` + `archive/2026-12-02.md` (7,828 bytes, identical). Published: post ID 882, slug `smartnest-news-2026-12-02`, status=future, scheduled 13:00 SGT 2 Dec 2026.
## 2026-12-13 — Run notes

**Mode:** ROUTINE NOTE. Weekend edition — no major breaking story. Lead: EdgeProp weekly profit/loss roundup — Rivergate three-bedder S$2.31M profit (98.5%), Marina Collection S$2.6M loss (49.7%) — transactions from Nov 24 to Dec 1. Does not fit any existing canonical (ID 443 two-speed, ID 490 million-dollar HDB, ID 283 en bloc, ID 371 NDR BTO) — single-transaction profit/loss data is a data-point story.

**Title:** "Weekend wrap: Rivergate $2.3M profit, Marina $2.6M loss" (58 chars — passes).

**Files:** `latest.md` + `archive/2026-12-13.md` (3,869 bytes, identical). Published: post ID 939, slug `smartnest-news-2026-12-13`, status=future, scheduled 13:00 SGT 13 Dec 2026. Hero media ID 938 (Sentosa Cove waterfront from Pexels pool[7]).

|**Other items:** EdgeProp "What's moving the market (Dec 11)" roundup — CanningHill Piers S$6.3M subsale, Lorong N Telok Kurau bungalow S$16.55M; December HDB snapshot — 661 resales, 66 million-dollar, 5 town records broken, median S$592 psf.

## 2026-12-15 — Run notes

**Mode:** UPDATE MODE (a) on canonical ID 490 (million-dollar HDB pillar, last touched 28 Nov 2026 via staging draft 867). Lead: Queenstown 4-room S$1.6M national record at Block 94 Dawson Road (S$1,633 psf) — first 4-room HDB to hit S$1.6M nationally, beating Pinnacle@Duxton S$1.588M record from October 2026. The flat is 980 sqft, 43rd-45th floors, SkyParc @ Dawson, ~94 years remaining. Extends the canonical's premium-tail thesis onto a new 4-room national ceiling axis, shifting the record from Central Area to Queenstown.

**Title:** "Queenstown 4-room flat sets S$1.6M national record" (53 chars — passes).

**Files:** `latest.md` + `archive/2026-12-15.md` (6,845 bytes, identical). Staged: staging draft ID 971, slug `smartnest-update-490-2026-12-15`.

**Other items:** December HDB million-dollar tally at 94 (YTD 2,034), 5 town records in December. HFE deadline today (15 Dec) for Feb 2027 BTO (~4,300 flats). EdgeProp weekly roundup (Dec 11) data. PropNex record S$70.4M profit. URA non-landed resale week 4-10 Dec: 245 deals at median S$1,711 psf.

## 2026-12-16 — Run notes

**Mode:** NEW POST. Lead: URA November 2026 developer sales data released 15 Dec 2026 — 388 new private homes sold (excluding ECs), down 77.4% from October's 1,716, up 19% YoY from 325 in Nov 2025. No new projects launched (second zero-launch month in 2026 after June; first calendar year with two zero-launch months since URA began tracking in 2007). Despite zero launches, Nov sales were the highest among the four zero-launch months this year (vs 246 Feb, 156 Jun, 153 Aug). Does not overlap any existing canonical (ID 443 two-speed price divergence, ID 490 million-dollar HDB, ID 283 en bloc, ID 371 NDR BTO) — monthly data release story.

**Title:** "November new home sales slide to 388 units as launches dry up" (54 chars — passes).

**Files:** `latest.md` + `archive/2026-12-16.md` (7,242 bytes, identical). Published: post ID 977, slug `smartnest-news-2026-12-16`, status=future, scheduled 13:00 SGT 16 Dec 2026. Hero media ID 976 (Singapore river view skyline from Pexels pool).

**Key data:** Lucerne Grand + Thomson Reserve 162 units combined (41.8% of sales); Lucerne Grand 77% sold, Thomson Reserve 91% sold. RCR led (223 units, 57%). 56% of sales below S$2.5M. 7,441 units YTD first 11 months, down 30% YoY. Full-year estimate ~7,780 (Nicholas Mak). 2027 pipeline: 30 projects, up to 16,800 homes (PropNex). 2027 developer sales forecast: 11,000–12,000 units.

**Other items:** HDB Nov flash (prices +0.6%, 203 million-dollar, 2,106 transactions). HDB Insights Dec million-dollar tally 94 (YTD 2,034). Wynwood Grand EC e-applications open, sales start 16 Jan 2027. EdgeProp weekly roundup — CanningHill Piers subsales S$6.3M. PropNex record S$70.4M profit. URA non-landed resale week 4-10 Dec: 245 deals at median S$1,711 psf.

## 2026-12-17 — Run notes

**Mode:** ROUTINE NOTE. Slow news day in the year-end lull. Lead: EdgeProp weekly profit/loss roundup (Ashley Lo, 17 Dec) — The Esta three-bedder S$3.7M resale / S$2.6M profit (236.4%, annualised 7% over 18 yrs); The Anchorage S$2.42M profit (258.3%, 24-yr hold); Cliveden at Grange S$1.28M loss (17.1%). Single-transaction profit/loss data does not overlap any existing canonical (ID 443 two-speed, ID 490 million-dollar HDB, ID 283 en bloc, ID 371 NDR BTO).

**Title:** "Esta seller banks $2.6M; December sees 5 HDB town records" (57 chars — passes).

**Files:** `latest.md` + `archive/2026-12-17.md` (5,098 bytes, identical). Published: post ID 1070, slug `smartnest-news-2026-12-17`, status=future, scheduled 13:00 SGT 17 Dec 2026. Hero media ID 1069 (Chinatown aerial from Pexels pool[11]).

**Key data:** The Esta 1,399 sq ft 3BR, 11th floor, freehold Amber Gardens, Nov 24 contract date. The Anchorage 1,507 sq ft 3BR, Nov 23. Cliveden at Grange 2,153 sq ft 3BR, Nov 24. December HDB: 661 resales, 66 million-dollar (94 per HDB Insights), 5 town records broken, YTD 2,034. URA non-landed resale week 4-10 Dec: 245 deals at median S$1,711 psf.

## 2026-12-19 — Run notes

**Mode:** NEW POST. Lead: 99-SRX November rental flash report — condo rents hit record SPI 147.7 (+0.2% MoM), CCR led at +0.6% MoM, leasing volume -11.9% to 5,422 units. HDB rents +0.3% MoM to 146.8, HDB leasing -1.5% to 2,354 units. Does not overlap any existing canonical — monthly data release story.

**Title:** "Condo rents hit record high; HDB rents firm in November" (50 chars — passes).

**Files:** `latest.md` + `archive/2026-12-19.md` (7,374 bytes, identical). Published: post ID 1087, slug `smartnest-news-2026-12-19`, status=future, scheduled 13:00 SGT 19 Dec 2026. Hero media ID 1086 (Singapore CBD office tower from Pexels pool[13]).

**Other items:** HDB million-dollar tally 2,058 YTD (118 in Dec, HDB Insights 17 Dec); EdgeProp weekly — Leonie Towers S$3.6M profit; 3M SORA at 1.4612% (15 Dec); 2027 pipeline ~30 projects up to 16,800 homes. Warning: no FAQ block (minor).

## 2026-12-25 — Run notes (Christmas Day)

**Mode:** NEW POST. Lead: TEL Stage 5 opens Boxing Day (Dec 26) — Bedok South and Sungei Bedok MRT stations add 12 condo projects within 500m, EdgeProp analysis. Distinct infrastructure story, not an extension of any existing canonical (ID 443 two-speed, ID 490 million-dollar HDB, ID 283 en bloc, ID 371 NDR BTO).

**Title:** "TEL5 opens Dec 26; EC land at S$428 psf" (37 chars — passes). Full: "TEL5 opens Dec 26; EC land at S$428 psf | SmartNest, 25/12/26" (~55 chars).

**Files:** `latest.md` overwritten (6,924 bytes). Archive copy saved by script.

**Other items:** Admiralty Walk EC sole bid S$428 psf ppr (Sim Lian, 99.co); December HDB million-dollar tally 145 (2,085 YTD, HDB Insights); en bloc lower thresholds 2027 outlook (ST); 2027 pipeline 32 projects / 14,300+ units (EdgeProp/PropNex); Nov inflation CPI 2.3% / core 1.9% (MAS/MTI); Camborne Road bungalow S$19.18M listing (EdgeProp).

**Warnings:** FAQ block missing (minor — FAQPage schema not emitted, ~2× schema citation lift lost). No tier-1 check warnings — multiple tier-1 sources used (EdgeProp, 99.co, ST). Title OK per script verification.

## 2026-12-26 — Run notes (Boxing Day)

**Mode:** NEW POST. Lead: December developer sales at 203 units (EdgeProp citing URA) — year-end lull, zero new launches, lowest monthly total of 2026. Full-year ~7,600-7,800 new private homes, highest since 2021. Distinct monthly data release story, not an extension of any existing canonical (ID 443 two-speed, ID 490 million-dollar HDB, ID 283 en bloc, ID 371 NDR BTO).

**Title:** "TEL5 opens; developer sales hit 203" (36 chars — passes). Full: "TEL5 opens; developer sales hit 203 | SmartNest, 26/12/26" (~53 chars).

**Files:** `latest.md` overwritten (6,911 bytes). Archive copy saved at `archive/2026-12-26.md`.

**Other items:** TEL5 opens today (EdgeProp analysis, 12 condos within 500m); 2026 luxury condo review (65 deals >S$10M, S$904M, EdgeProp/PropNex); 2026 best-selling condo launches (EdgeProp/URA Realis); 2027 property tax rebate (IRAS/MOF); condo resale 2026 year-end (SOLO/URA); most transacted HDB towns 2026 (Ohmyhome from data.gov.sg).

**Warnings:** FAQ block missing (minor — FAQPage schema not emitted, ~2× schema citation lift lost). No tier-1 check warnings — multiple tier-1 sources used (EdgeProp, IRAS, URA). Title OK per script verification.
