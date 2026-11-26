# ESHRE Foto + Kod Protokolü Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Extend the existing `eshre-embriyoloji-degerlendirme` skill so that a photo (or photo
pair) accompanied by a short code triggers the right kind of ESHRE-criteria-based visual
evaluation and decision-support recommendation, per the 7 approved scenarios.

**Architecture:** One new reference file holds the detailed per-scenario behavior; `SKILL.md`
gets a short routing section pointing to it. No new tooling — evaluation uses Claude's own
visual analysis plus the criteria already in the 3 existing reference files.

**Tech Stack:** Markdown only.

**Spec:** `docs/superpowers/specs/2026-11-26-eshre-foto-protokolu-design.md`

## Global Constraints

- Code grammar is space-separated tokens, no `+`, case-insensitive: `<gün>`, `çözme <gün>
  <skor>` (1 or 2 photos), `<gün> et`, `3-5`, bare oocyte photo (no code), `pn`.
- Every transfer/freezing/continue-to-day5/ICSI recommendation must carry one consistent,
  mandatory sentence: the final decision belongs to the embryologist/clinician — this is
  decision support, not an automated clinical decision.
- Every evaluation must cite which existing reference file/criterion it draws on (2011/2025
  grading, Gardner system, fertilization/PN criteria) — no invented criteria.
- If the code or photo content is ambiguous (no code at all with an embryo-looking photo,
  oocyte vs. embryo unclear, day number missing where required), the skill asks a short
  clarifying question instead of guessing.
- State plainly that this is not a diagnostic device — evaluation quality is bounded by
  Claude's general visual analysis, not a validated medical imaging system.
- Content in Turkish.

## Review Focus

- A user uploads a photo with no code and no clear context — does the skill have a sensible
  default (ask what it's looking at) rather than silently guessing oocyte vs. embryo?
- Two photos given with `çözme <gün> <skor>` but the model can't tell which photo is first vs.
  second (e.g. ambiguous order) — does the protocol say to ask rather than assume?
- `<gün> et` with a day number that doesn't match what the photo appears to show (e.g. says "5"
  but photo looks like a Day-3 embryo) — does the protocol say to flag the mismatch rather than
  blindly trust the user's day label?
- `pn` code with a photo that doesn't show a zygote/PN stage at all — does the protocol handle
  this gracefully (say so) instead of forcing a fertilization verdict?
- Missing mandatory disclaimer in one of the 7 scenario write-ups (easy to add it to 4 of 7 and
  forget the rest, since only 4 scenarios explicitly ask for a recommendation) — explicitly
  check all scenarios that give ANY recommendation (transfer/freeze, ICSI selection, continue-
  to-day5) carry it, not just the obviously decision-heavy ones.

---

## Task 1: Photo + code protocol reference file

**Files:**
- Create: `skills/eshre-embriyoloji-degerlendirme/references/foto-degerlendirme-protokolu.md`

**Interfaces:**
- Consumes: `references/embriyo-oosit-derecelendirme.md` (grading criteria) and
  `references/lab-kpi.md`/`references/kaynaklar.md` (citations) for criterion references.
- Produces: one `##` section per of the 7 scenarios, each with: the exact trigger code, what
  the skill should look at in the photo(s), which criteria/section to cite, the output shape
  (what the answer should contain), and — for the 4 recommendation-bearing scenarios — the
  mandatory decision-support disclaimer sentence (defined once, reused verbatim in each).

- [ ] **Step 1: Write the disclaimer sentence once**

  At the top of the file, define the exact mandatory sentence to be reused verbatim in every
  recommendation-bearing scenario (transfer/freeze, ICSI selection, continue-to-day5): e.g.
  "Bu bir karar destek önerisidir; nihai transfer/dondurma/ICSI/devam kararı embriyoloğa veya
  sorumlu klinisyene aittir." (exact wording is the implementer's call, but it must be defined
  once here and referenced/reused identically everywhere it's required — not re-worded per
  scenario).

- [ ] **Step 2: Write the 7 scenario sections**

  One `##` section each, in this order, each citing the relevant existing reference file:
  1. `## Gün numarası tek başına` — bare day number → score using that day's criteria from
     `embriyo-oosit-derecelendirme.md`.
  2. `## Çözme (tek foto)` — `çözme <gün> <skor>` with 1 photo → post-thaw evaluation vs. the
     given pre-freeze score.
  3. `## Çözme (iki foto)` — `çözme <gün> <skor>` with 2 photos → first = immediately
     post-thaw, second = 1-2 hours later (re-expansion check); if photo order/timing is
     genuinely ambiguous, ask which is which rather than assume.
  4. `## ET kararı` — `<gün> et` → score + transfer-vs-freeze recommendation with reasoning +
     the mandatory disclaimer; if the photo's apparent developmental stage conflicts with the
     stated day number, flag the mismatch rather than silently trusting the label.
  5. `## 3-5 devam kararı` — `3-5` → treat as Day-3 embryo, score, then answer whether to
     continue to Day 5 + the mandatory disclaimer.
  6. `## Oosit değerlendirmesi` — bare oocyte photo (no code) → quality assessment + ICSI
     recommendation + the mandatory disclaimer; if it's genuinely unclear whether the photo
     shows an oocyte or an embryo, ask instead of guessing.
  7. `## PN (fertilizasyon) kontrolü` — `pn` → fertilization/pronuclear status assessment; if
     the photo doesn't show a zygote/PN-stage structure at all, say so rather than forcing a
     verdict.

- [ ] **Step 3: Write the "not a diagnostic device" note**

  One paragraph near the top or bottom of the file (not per-scenario): evaluation quality is
  bounded by general visual analysis, not a validated/approved medical imaging system; always
  cross-check against direct microscopic assessment.

- [ ] **Step 4: Verify**

  Run: `grep -c "^## " skills/eshre-embriyoloji-degerlendirme/references/foto-degerlendirme-protokolu.md`
  Expected: `7`.
  Run: `grep -c "karar destek önerisidir\|embriyoloğa veya sorumlu klinisyene aittir"` (or
  whatever exact disclaimer phrase Step 1 defined) against the file.
  Expected: appears in at least the 3 scenario sections that give a recommendation (ET kararı,
  3-5 devam kararı, Oosit değerlendirmesi) — i.e. count ≥ 3.
  Run: `grep -n "teyit gerekir\|tanı cihazı değildir"` to confirm the file inherits/restates
  the existing hedging convention and the not-a-diagnostic-device note.
  Expected: at least one match for each.

- [ ] **Step 5: Commit**

  ```bash
  git add skills/eshre-embriyoloji-degerlendirme/references/foto-degerlendirme-protokolu.md
  git commit -m "docs: add photo+code evaluation protocol reference"
  ```

---

## Task 2: SKILL.md routing update

**Files:**
- Modify: `skills/eshre-embriyoloji-degerlendirme/SKILL.md`

**Interfaces:**
- Consumes: `references/foto-degerlendirme-protokolu.md` (Task 1) by relative path.

- [ ] **Step 1: Add a "Fotoğraf + kısa kod" section**

  Short section (not a duplicate of the 7 scenarios — just the routing table + one-line
  description of each code) pointing to `references/foto-degerlendirme-protokolu.md` for full
  behavior. Must also restate, in one line, that any recommendation this produces requires the
  mandatory decision-support disclaimer (defined in that file) and that this is not a
  diagnostic device.

- [ ] **Step 2: Update the trigger `description` if needed**

  If the current `description` doesn't already cover "a photo with a short code" as a trigger,
  extend it (still starting with "Use when...", third person, concrete) so this capability is
  discoverable.

- [ ] **Step 3: Verify**

  Run: `grep -c "foto-degerlendirme-protokolu.md" skills/eshre-embriyoloji-degerlendirme/SKILL.md`
  Expected: ≥ 1.
  Confirm the file is still lean: `wc -l skills/eshre-embriyoloji-degerlendirme/SKILL.md` —
  no hard number required, but the new section should be a routing pointer (a few lines), not
  a restatement of the 7 scenarios' full logic.

- [ ] **Step 4: Commit**

  ```bash
  git add skills/eshre-embriyoloji-degerlendirme/SKILL.md
  git commit -m "feat: route photo+code inputs to the evaluation protocol"
  ```
