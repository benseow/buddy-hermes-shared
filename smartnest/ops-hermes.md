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

1. **Title extraction — strict one-line headline:**
   - First look for a `**bold**` line on its own line, **max 70 chars**, plain text, no inner markup
   - Fallback: first `## H2` that isn't a bare category label (🏘️ HDB etc.), max 100 chars  
   - Exit 4 if no valid title found

2. **Validation gate (before posting):**
   - Exit 4 if raw headline > 70 chars (enforces the spec)
   - Exit 4 if post_title > 100 chars (protects WP display)

3. **Self-check answer:**
   - Changed from `see the section above titled "{title}"` (which inserted the full lead paragraph) to `see the first section headed "Lead Story" at the top of this digest`

4. **Dry-run mode (`--dry-run`):**
   - Reads `latest.md` (or specified file), extracts title, reports diagnostics
   - Verifies correct extraction against a >300-char lead paragraph

5. **Cron prompt updated:**
   - Explicit instruction: "Write a **one-line headline** (max 70 chars, plain text, no `**` inside) as the very first body content after the header `# ...` and the `_Curated..._` line"
   - Warning: "If the bold line is longer than 70 chars, `publish_digest.py` will reject it with exit 4"

### Verification

Three dry-run tests on the final code (published Nov 30 11:34 SGT, md5 e888add9):

**Test 1 — short bold title + over-300-char plain lead (correct agent output):**
- File: `test-over300.md` with `**URA launches Tanjong Rhu Close and De Souza Avenue GLS sites**` (60 chars) as bold one-liner, followed by 371-char lead paragraph in plain text
- Result: ✅ Extracts 60-char bold line as title, skips long plain paragraph (exit 0)

**Test 2 — old-bug scenario: bold lead paragraph >300 chars, no short title:**
- File: `test-old-bug.md` with 331-char bold lead paragraph as the only bold element
- Result: ❌ Rejected (exit 4) — bold line is >70 chars so skipped, no contentful H2s exist

**Test 3 — today's actual digest `latest.md` (routine note, bare category H2s only):**
- Lead paragraph: 581 bold chars (would have been consumed as title under the old code)
- New code: correctly skips 581-char bold line (>70), skips all bare emoji category H2s, fails with exit 4
- ✅ Correct — a digest with no contentful title should not silently publish with `🏘️ HDB`

The fix ensures the digest is **rejected (exit 4)** if the agent produces an overlong title or no valid title, rather than silently posting a broken headline. This forces a visible cron failure.