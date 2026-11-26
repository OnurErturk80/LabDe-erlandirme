# ESHRE Embriyoloji Değerlendirme Skill'i Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking. Content tasks also follow `superpowers:writing-skills` for SKILL.md conventions (frontmatter, description/trigger wording, file layout).

**Goal:** Build a Claude Code skill, `eshre-embriyoloji-degerlendirme`, that gives reliable,
correctly-cited access to ESHRE's 2011, 2012, 2017 and 2025 consensus reports plus the ESHRE
Atlas, for embryo/oocyte grading and lab KPI comparison tasks.

**Architecture:** One skill directory with a `SKILL.md` (trigger description + usage rules) and
three `references/*.md` files: a bibliography, an embryo/oocyte grading criteria summary
(2011+2025), and a lab KPI summary (2012+2017). Each table cell traces to a citation; the Atlas
is linked, never reproduced.

**Tech Stack:** Markdown only. Research via WebFetch/WebSearch against primary sources (OUP Human
Reproduction, RBMO/ScienceDirect, HROpen, eshre.eu, PMC) found during brainstorming.

**Spec:** `docs/superpowers/specs/2026-11-26-eshre-embriyoloji-degerlendirme-skill-design.md`

## Global Constraints

- Atlas (atlas.eshre.eu) content: link/cite only, never reproduce text or images (copyright).
- 2025 İstanbul Konsensusu Güncellemesi **supersedes** 2011 for grading criteria — every table
  covering grading must state this precedence explicitly.
- Every criterion/table row carries its citation (document + year); no uncited claims.
- Where primary full text could not be fetched (paywall), mark the row "teyit gerekir" instead
  of guessing values.
- All content in Turkish (user's working language), citations may keep original English titles.

## Review Focus

- A grading task pulls 2011 criteria instead of the 2025 update because the supersession note is
  missing or buried — every grading-criteria section must open with the precedence note.
- A KPI value is presented as a committed figure when the primary source was never actually
  fetched (only inferred from search snippets) — unverified rows must be visibly flagged.
- Someone copies Atlas table/image content into the skill files as a convenience — reference
  file for the Atlas must contain no reproduced tables/images, only description + link.
- `SKILL.md` description is too generic (e.g. just "ESHRE") and never triggers, or triggers on
  unrelated embryology questions outside grading/KPI scope — description must name the specific
  trigger tasks (embryo/oocyte/blastocyst grading, lab KPI comparison, citing these 4 reports).
- Grading vs. ranking terminology (introduced by the 2025 update) gets conflated — the grading
  reference file must keep these as distinct labeled sections, not merged into one table.

---

## Task 1: Bibliography reference file

**Files:**
- Create: `skills/eshre-embriyoloji-degerlendirme/references/kaynaklar.md`

**Interfaces:**
- Produces: one Markdown table, columns `Yıl | Belge | Dergi/Yayın | DOI | Erişim durumu | Not`,
  one row per of the 5 sources, used by Tasks 2–4 for citation text.

- [ ] **Step 1: Fetch/confirm each primary source**

  Use WebFetch/WebSearch on: OUP page for 2011 (`10.1093/humrep/der037`), ScienceDirect/RBMO page
  for 2012 (`10.1016/j.rbmo.2012.05.006`), HROpen page for 2017 (`hox011`) and the eshre.eu PDF
  mirror, OUP page for 2025 (`humrep/article/40/6/989/8118863`), and `atlas.eshre.eu/copyright`.
  For each, record: exact title, authors (group name is enough), journal + volume/issue/pages,
  DOI, whether the fetch returned full text or only an abstract/paywall notice.

- [ ] **Step 2: Write `kaynaklar.md`**

  One table row per source with the fields from Step 1. Add a one-line note under the table:
  "2025 güncellemesi 2011 İstanbul Konsensusu'nun yerini alır — grading kriterlerinde 2025
  esas alınmalıdır." Add a second note for the Atlas: "İçerik telifli; bu skill yalnızca
  atlas.eshre.eu bağlantısı verir, içerik çoğaltmaz."

- [ ] **Step 3: Verify**

  Run: `grep -c "10\.\(1093\|1016\)" skills/eshre-embriyoloji-degerlendirme/references/kaynaklar.md`
  Expected: `4` (one DOI per journal article; Atlas row has no DOI).
  Run: `grep -c "teyit gerekir\|paywall\|açık erişim" skills/eshre-embriyoloji-degerlendirme/references/kaynaklar.md`
  Expected: at least `5` (every row's access status is stated, not left blank).

- [ ] **Step 4: Commit**

  ```bash
  git add skills/eshre-embriyoloji-degerlendirme/references/kaynaklar.md
  git commit -m "docs: add ESHRE bibliography reference"
  ```

---

## Task 2: Embryo/oocyte grading reference file (2011 + 2025)

**Files:**
- Create: `skills/eshre-embriyoloji-degerlendirme/references/embriyo-oosit-derecelendirme.md`

**Interfaces:**
- Consumes: `kaynaklar.md` (Task 1) for exact citation strings.
- Produces: sections `## Oosit`, `## Zigot`, `## Bölünme evresi (Day 2-3)`, `## Blastosist`, each
  with a 2025-based criteria table and a "2011'den farklar" subnote where the update changed
  something; a final `## Grading vs. Ranking` section explaining the 2025 distinction.

- [ ] **Step 1: Research 2011 criteria**

  WebFetch the 2011 paper (or best available secondary summary/PMC mirror if the primary is
  paywalled) for: oocyte maturity/morphology categories, zygote pronuclear scoring, Day-3
  cleavage-stage grading (cell number, fragmentation %, multinucleation), early blastocyst
  Gardner-style grading. Record exact category labels and thresholds found; mark anything not
  confirmed from a primary/near-primary source as "teyit gerekir".

- [ ] **Step 2: Research 2025 update**

  WebFetch the OUP page (and PMC/open mirrors if the OUP page is paywalled) for the 2025 update's
  20 recommendations: what changed vs. 2011, the explicit grading/ranking definitions, and the
  blastocyst grading basis (Gardner system: expansion stage, ICM, TE). Record which 2011 criteria
  were dropped, downgraded to "ranking only", or confirmed unchanged.

- [ ] **Step 3: Write `embriyo-oosit-derecelendirme.md`**

  Open the file with the supersession note (verbatim from Task 1 Step 2). Then one section per
  developmental stage, each table citing `[2025, Hum Reprod 40(6):989-1035]` as primary and
  `[2011, Hum Reprod 26(6):1270-83]` only in a "2011'den farklar" line, never as the leading
  criterion. Close with the `## Grading vs. Ranking` section.

- [ ] **Step 4: Verify**

  Run: `grep -c "2025" skills/eshre-embriyoloji-degerlendirme/references/embriyo-oosit-derecelendirme.md`
  Expected: 2025 citation appears in every stage section (count ≥ number of `##` stage headers).
  Run: `grep -n "^## " skills/eshre-embriyoloji-degerlendirme/references/embriyo-oosit-derecelendirme.md`
  Expected: includes `Oosit`, `Zigot`, a cleavage-stage section, `Blastosist`, and
  `Grading vs. Ranking`.

- [ ] **Step 5: Commit**

  ```bash
  git add skills/eshre-embriyoloji-degerlendirme/references/embriyo-oosit-derecelendirme.md
  git commit -m "docs: add embryo/oocyte grading reference (2011+2025)"
  ```

---

## Task 3: Lab KPI reference file (2012 + 2017)

**Files:**
- Create: `skills/eshre-embriyoloji-degerlendirme/references/lab-kpi.md`

**Interfaces:**
- Consumes: `kaynaklar.md` (Task 1) for citation strings.
- Produces: `## Kriyoprezervasyon KPI (2012)` and `## Laboratuvar KPI (Viyana, 2017)` sections,
  each a table of indicator name, competency (minimum) value, benchmark (aspirational) value,
  citation.

- [ ] **Step 1: Research 2012 cryopreservation KPIs**

  WebFetch/search the 2012 Alpha consensus (RBMO 25(2):146-67) or its accessible mirrors (e.g.
  the UCL discovery PDF found during brainstorming) for the 14 KPIs and their competency/
  benchmark values. Mark unconfirmed values "teyit gerekir".

- [ ] **Step 2: Research 2017 Vienna lab KPIs**

  WebFetch the eshre.eu PDF (`The-Vienna-consenus_Lab-KPI.pdf`, open access) for the 19
  indicators (12 KPI + 5 PI + 2 RI), their competency/benchmark values, and the note that each
  lab should choose its own relevant subset.

- [ ] **Step 3: Write `lab-kpi.md`**

  Two sections as above. Add a closing note: "Bu değerler laboratuvar bazlı KPI seçimi ve
  kıyaslama içindir; klinik karar kriteri değildir" (per the Vienna consensus's own framing).

- [ ] **Step 4: Verify**

  Run: `grep -c "benchmark\|competency" skills/eshre-embriyoloji-degerlendirme/references/lab-kpi.md`
  Expected: > 0 in both sections (each indicator row names both values or flags "teyit gerekir").
  Run: `grep -c "^## " skills/eshre-embriyoloji-degerlendirme/references/lab-kpi.md`
  Expected: `2`.

- [ ] **Step 5: Commit**

  ```bash
  git add skills/eshre-embriyoloji-degerlendirme/references/lab-kpi.md
  git commit -m "docs: add lab KPI reference (2012+2017)"
  ```

---

## Task 4: SKILL.md

**Files:**
- Create: `skills/eshre-embriyoloji-degerlendirme/SKILL.md`

**Interfaces:**
- Consumes: the three reference files (Tasks 1–3) by relative path.
- Produces: the skill's frontmatter (`name`, `description`) per `superpowers:writing-skills`
  conventions, so other sessions can discover and trigger it.

- [ ] **Step 1: Write frontmatter**

  `name: eshre-embriyoloji-degerlendirme`. `description` must name the concrete triggers:
  embryo/oocyte/blastocyst grading questions, ESHRE lab KPI comparison, and requests to cite
  these specific ESHRE reports — not a generic "embryology" description.

- [ ] **Step 2: Write body**

  Sections: what the 5 sources are (one line each, link to `kaynaklar.md`), which reference
  file to read for which task (grading → `embriyo-oosit-derecelendirme.md`, KPI →
  `lab-kpi.md`), the 2025-over-2011 precedence rule restated, the Atlas copyright rule restated
  (link only, in `kaynaklar.md`), and a one-line instruction to re-fetch the primary source via
  WebFetch when exact original wording is needed or a row is flagged "teyit gerekir".

- [ ] **Step 3: Verify**

  Run a frontmatter/format check appropriate to whatever `superpowers:writing-skills` specifies
  for this harness (e.g. its lint/validation step, if one exists); otherwise confirm manually:
  `head -5 skills/eshre-embriyoloji-degerlendirme/SKILL.md` shows valid YAML frontmatter with
  non-empty `name` and `description`.

- [ ] **Step 4: Commit**

  ```bash
  git add skills/eshre-embriyoloji-degerlendirme/SKILL.md
  git commit -m "feat: add eshre-embriyoloji-degerlendirme SKILL.md"
  ```

---

## Task 5: Whole-skill verification and push

**Files:**
- Test: none new — this task verifies Tasks 1–4's outputs together.

- [ ] **Step 1: Cross-check citations**

  Run: `grep -rn "teyit gerekir" skills/eshre-embriyoloji-degerlendirme/` and read every match;
  confirm each is a genuine fetch failure (paywall/no access), not a skipped research step.

- [ ] **Step 2: Confirm no Atlas content reproduced**

  Run: `grep -rn "atlas.eshre.eu" skills/eshre-embriyoloji-degerlendirme/` and confirm every
  file touching the Atlas only links/cites it, with no pasted table or image description from
  the site itself.

- [ ] **Step 3: Confirm precedence note present everywhere grading is discussed**

  Run: `grep -L "2025" skills/eshre-embriyoloji-degerlendirme/references/embriyo-oosit-derecelendirme.md`
  Expected: no output (the file must contain "2025").

- [ ] **Step 4: Push**

  ```bash
  git push -u origin claude/peaceful-turing-agdwad
  ```
