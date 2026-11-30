---
owner: hermes
project: smartnest
updated: 2026-11-30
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
| **23 Nov** | **UPDATE (a)** | **staged for canonical 371** | **855 (staging)** | **state file + WP API** |
| **24 Nov** | **ROUTINE NOTE** | **scheduled `future`, 1 PM SGT** | **859** | **verified** |
| **25 Nov** | **ROUTINE NOTE** | **scheduled `future`, 1 PM SGT** | **862** | **verified** |
| **27 Nov** | **NEW POST** | **scheduled `future`, 1 PM SGT** | **865** | **verified** |
| **28 Nov** | **UPDATE (a)** | **staged for canonical 490** | **867 (staging)** | **state file + WP API** |
| **30 Nov** | **ROUTINE NOTE** | **scheduled `future`, 1 PM SGT** | **874** | **verified** |

## 2026-11-30 — Title bug diagnosis and fix

### Root cause

The title bug affected posts **852, 859, 862, 865, 874**. Each had the entire lead paragraph (280-650 chars) as the WP title, JSON-LD `headline`, and Quick Self-Check answer.

**How the title was built (old code, lines 289-314 of `publish_digest.py`):**

```
Step 1: Find first `## H2` containing a `?` → use as title
Step 2: [fallback] Find first `**bold**` paragraph ≥40 chars, ending with `.` or containing `—`
         → use as title (strip `**`), also strip that line from the body
Step 3: [fallback] First `## H2` → use as title
```

**Why it fired:** The cron's LLM agent wrote the lead paragraph **in bold** as a single `**...**` line. For example in today's (30 Nov) `latest.md`:

```
**A quiet weekend on the property news front after last week's data cluster.
The main stories from the past week — [376 chars]...**
```

This hit Step 2: ≥40 chars, ends with `.`, contains `—`. The script extracted all 376 chars as the title.

**Why the 17 Nov fix didn't reach the daily job:** The "fix" was an LLM prompt instruction ("write a bold one-line title before the first H2"), NOT a code change in `publish_digest.py`. The LLM agent is inconsistent — it sometimes writes the bold string as the full lead paragraph instead of a short headline. The script had no length cap, no validation gate, and no defense against a bold line longer than 70 characters.

### Fix applied (2026-11-30)

**Changes to `/opt/data/Hermes/Property-Digest/publish_digest.py`:**

1. **Shared `extract_title()` function** — single definition, called by both `--dry-run` and real publish paths (line 148)
   - Priority 1: `**bold**` one-line headline, max 70 chars, plain text
   - Priority 2: first `## H2` that isn't a bare emoji category label (🏘️ HDB, 🏙️ Private, 🏠 Landed, 📊 Wider), max 100 chars
   - Priority 3: dated fallback `"SmartNest digest, <date>"` with visible WARNING (no more exit 4 for missing title)

2. **Validation gates (exit 4 only for length violations):**
   - Exit 4 if raw headline > 70 chars
   - Exit 4 if post_title > 100 chars
   - Empty digest body (FileNotFoundError) still exits 4

3. **Self-check answer:**
   - Changed from `see the section above titled "{title}"` to `"the first section below, under the main headline at the top of this digest"` — no quoted paragraph in the answer

4. **Cron prompt updated** (job `aeca18e932f4`):
   - Added `## Title rule` section with examples and warnings
   - Agent must write a one-line **bold headline** (max 70 chars, plain text) as the first body content

### Verification — raw output (Nov 30 12:15 SGT, md5 a434970c)

```
md5sum: a434970c832cddca5f8344273ba2ac66
-rw------- hermes 49056 Nov 30 12:15 publish_digest.py
```

**Grep — exactly one definition of extract_title, called from both paths:**
```
$ grep -n 'def extract_title\|dry-run\|extract_title(' publish_digest.py
148:def extract_title(md, dated_fallback):
311:if "--dry-run" in sys.argv:        # dry-run calls extract_title()
420:title, ... = extract_title(md, dated_fallback)  # real path calls extract_title()
```

**Test 1 — today's latest.md (581-char bold lead, bare category H2s only):**
```python
$ python3 publish_digest.py --dry-run latest.md
WARNING: No short bold headline or contentful H2 found — using dated fallback 'SmartNest digest, 30 November 2026'
DRY-RUN: Title extraction test
  Lead paragraph found: Yes
  Lead paragraph length: 581 chars
  Lead paragraph > 300 chars: YES (would trigger old bug)
  Title source: H2 fallback (dated fallback)
  Extracted title: 'SmartNest digest, 30 November 2026'
  Title length: 34 chars
  PASS: Title passes all validation gates
```
→ Exit 0 (dated fallback)

**Test 2 — test-old-bug.md (331-char bold lead, no short title):**
→ Exit 0, dated fallback, WARNING printed

**Test 3 — test-over300.md (60-char bold title + 371-char plain lead):**
→ Exit 0, bold one-line: "URA launches Tanjong Rhu Close and De Souza Avenue GLS sites"

**Test 4 — test-80-char-title.md (160-char bold, >70 cap):**
→ Exit 0, dated fallback (bold skipped as overlong)

No test exits with code 4 for missing title — all gracefully use the dated fallback with WARNING. Exit 4 only fires on length violations (>70 raw, >100 post_title) or missing digest file.