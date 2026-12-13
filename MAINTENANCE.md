# Repository Maintenance Guide

This guide explains how to maintain and expand your GitHub profile repository (`kaushalvadgama1`) cleanly without exposing proprietary Ajanta Embedded Systems files or adding unverified claims.

---

## 1. Add a New Project

1. Create a new Markdown file under `projects/<project-slug>.md` using only verified specifications.
2. Add a new `<details>` block in `README.md` under `## Projects` in the appropriate order.
3. Keep the first featured project (`<details open>`) expanded by default, and keep the remaining projects collapsed (`<details>`).
4. Remember to leave a blank line after `<summary>...</summary>` and before `</details>` so GitHub renders Markdown inside the block properly.

```markdown
<details>
<summary><strong>10. Project Name</strong> — <code>Working Prototype</code> · Short Hardware Tag</summary>

- **Engineering Objective:** Concise single-sentence objective.
- **Hardware & Interfaces:** Verified MCU, sensors, buses, and interfaces.
- **Firmware & Software:** Verified tools, frameworks, or protocols.
- **Documentation:** [projects/project-slug.md](projects/project-slug.md)

</details>
```

---

## 2. Update Project Status

Use only accurate, verified status labels across `README.md` and `projects/<project-slug>.md`:

- `Completed and Tested`
- `Working Prototype`
- `Under Development`

When a project moves from `Under Development` to `Working Prototype` or `Completed and Tested`:

1. Update the `<code>...</code>` status tag in `README.md`.
2. Update the `**Status:**` line and verified scope table in `projects/<project-slug>.md`.
3. Remove it from `## Currently Building` in `README.md` once it leaves active R&D.

---

## 3. Add Project and Workbench Photographs

1. Place verified, non-confidential photos in:
   - `assets/projects/` for hardware prototypes and enclosures
   - `assets/workbench/` for test setups and bench instruments
2. Inspect each photo before committing to ensure no readable schematic values, silkscreen part numbers you want private, serial numbers, or customer labels are visible.
3. Add a gallery block inside the relevant `projects/<slug>.md` or under `## Inside My Workbench` in `README.md`:

```markdown
### Hardware Gallery

| Prototype Board | Bench Test Setup |
| :---: | :---: |
| <img src="../assets/projects/board-front.jpg" alt="Prototype PCB" width="320" /> | <img src="../assets/workbench/bench-test.jpg" alt="Oscilloscope verification" width="320" /> |
```

*(When embedding inside `README.md`, drop the `../` prefix: `src="assets/workbench/..."`.)*

---

## 4. Add Engineering Development Log Entries

`engineering/development-log.md` is intentionally kept unlinked from `README.md` until your first real bench entry is recorded.

### Step 1: Append an Entry to `engineering/development-log.md`

Copy and fill out this template with genuine bench observations only:

```markdown
## YYYY-MM-DD — Project Name: Short Issue Title

- **Date:** YYYY-MM-DD
- **Project:** Project Name
- **Engineering Problem:** Concise statement of the hardware or firmware failure.
- **Initial Observation:** What was observed on the bench (waveform, fault code, thermal behavior).
- **Investigation:** Measurements, schematic/code checks, and root cause isolation.
- **Design Change:** Exact hardware revision or firmware fix applied.
- **Test Result:** Observed verification outcome after the change.
- **Lessons Learned:** Practical takeaway for future revisions.
```

### Step 2: Link the Log in `README.md`

Once at least one genuine entry exists, add a link in `README.md` (for example under `## Currently Building` or a dedicated `## Engineering Log` link in the navigation bar):

```markdown
- **Bench Notes:** [Engineering Development Log](engineering/development-log.md)
```

---

## 5. Update Technical Skills

1. Add new verified languages, MCUs, protocols, or tools inside the appropriate `<details>` block under `## Engineering Skills` in `README.md`.
2. Avoid adding percentage bars, skill ratings, or proficiency claims (`Expert`, `Advanced`) unless backed by verifiable evidence.
3. Keep `### Engineering Software` concise—group new software under the existing four rows or add a new row with a matching `16x16` monochrome/two-tone SVG icon in `assets/icons/`.

---

## 6. Add Your Resume

1. Export your resume as a PDF without private residential details or confidential client references.
2. Save it as `assets/Kaushal_Vadgama_Resume.pdf` (or host it externally if preferred).
3. Add a single bullet under `## Get in Touch` in `README.md`:

```markdown
- **Resume:** [Download Resume (PDF)](assets/Kaushal_Vadgama_Resume.pdf)
```

---

## 7. Modify the Banner

- **Animated Banner:** Edit `assets/banner.svg`. Signal pulses use SVG `<animateMotion>` along existing PCB trace paths—no JavaScript is used.
- **Static Fallback:** Edit `assets/banner-static.svg` to keep geometry in sync if you prefer a non-animated banner, then switch `README.md` from `assets/banner.svg` to `assets/banner-static.svg`.
- **Palette Reference:**
  - Deep Navy: `#071B36`
  - GitHub Dark: `#0D1117`
  - Industrial Blue: `#1463A5`
  - Signal Cyan: `#35BDF5`
  - Technical Grey: `#8B949E`
  - Light Grey: `#C9D1D9`
  - White: `#FFFFFF`

---

## 8. Update Contact Information & Pre-Push Checklist

Update `## Get in Touch` in `README.md` when adding a portfolio website, certifications, or demo video links (e.g., YouTube or LinkedIn demo links inside the relevant project record).

Before pushing changes to GitHub (`github.com/kaushalvadgama1/kaushalvadgama1`):

- [ ] No proprietary schematics, Gerbers, firmware binaries, BOM pricing, or customer names are staged (`git status`).
- [ ] All relative links (`projects/*.md`, `assets/*`) resolve to existing files.
- [ ] All `<details>` blocks open and close cleanly on GitHub.
- [ ] Both GitHub Light and Dark themes remain legible.
