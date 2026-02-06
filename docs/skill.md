# Range Designer App — Skill

## Skill name
**Range Designer App — Project Builder + Auto-XREF Detail Manager**

## Purpose
Transform a shooting-range project scope into a consistent, standards-aligned package by:
- collecting normalized project + bay inputs,
- determining required drawing sheets and detail pages by milestone and configuration,
- generating page-by-page drafting checklists and review flags,
- managing **auto-XREF** of required details and allowing visual add/remove of optional details,
- producing exportable **Word/PDF** reports.

## Primary users
Range Design drafters, reviewers, and team leads.

---

## Confirmed decisions
- Auto-XREF required details + visual selector for optional details.
- Exports: Word or PDF (in-app visualization first, export optional).
- Milestones (40/90/100) affect required pages, with “View All Pages”.
- Intake now: copy/paste; future: SharePoint project link + Excel scope under SOP tab.
- Multi-bay support.
- Nonstandard items are **flagged only** (not blocked) and can be included in completion/confirmation email.
- Standards mode toggle: Commercial vs Military/ETL.
- Priority: remaster Detail Pages list with accurate file paths for XREF manager.
- Knowledge sources: both tables/notes + SOP PDFs.

---

## Inputs

### A) Project-level required fields
- Project name / customer / location
- Milestone: 40% / 90% / 100% (and “View All Pages” override)
- Units (imperial/metric)
- Standards mode: **Commercial** or **Military/ETL**
- SharePoint link (optional future): project folder path + Excel scope file location (SOP tab)

### B) Bay-level required fields (repeat per bay)
- Bay name/ID
- Lane count, lane width, range width
- Shooting distance, overall length
- Clear height
- Wall type
- Ceiling type
- Access constraints (forklift, scissor lift)

### C) Product/configuration selections (repeat per bay)
- Baffles: none / light / fixed / tactical / hybrid
- Baffle type: modular 4x4 / other
- Hanging method
- Trap type: (as applicable) TCT / Rubber Berm / other
- Target systems: retriever / pneumatic / etc.
- Electrical: yes/no (and system type)
- Pneumatic: yes/no (and system type)
- DCU: yes/no
- Wall acoustics / wall baffles / deflectors

---

## Outputs

### A) Sheet list (drawing set)
- Required pages by milestone and configuration
- Optional pages list (selectable)
- Multi-bay grouping and page applicability

### B) Required detail page list
- Grouped by category
- Maintains numerical order whenever possible
- Includes **required vs optional** status
- Includes **XREF path mapping** (library path + file name)

### C) Drafting guide
- Per page: purpose, minimum required content, key rules, common pitfalls

### D) Flags & validation report
- **Errors** (hard violations of known requirements) — still exportable as “must resolve.”
- **Warnings/Flags** (needs approval / coordination) — exportable into completion/confirmation email.

### E) Export packages
- Word (.docx)
- PDF

---

## Execution flow

### Phase 0 — Intake
1. Create project.
2. Add bays.
3. Paste/enter bay data (future: fetch from SharePoint Excel → SOP tab).
4. Select standards mode (Commercial vs Military/ETL).

### Phase 1 — Determine required sheets
1. Load sheet rules from the drawing index.
2. Apply milestone filter (40/90/100).
3. Apply configuration rules (baffles/trap/electrical/pneumatic/DCU).
4. Build per-bay applicability.
5. Allow **View All Pages** to show everything with required/optional badges.

### Phase 2 — Determine required detail pages
1. Load detail-page catalog.
2. Map selections → required detail pages.
3. Apply standards mode variations (Commercial vs Military/ETL) where applicable.
4. Output grouped + numerically ordered list.

### Phase 3 — Auto-XREF detail manager
1. For each required detail page, attach its **library XREF path**.
2. Auto-queue XREFs for insertion.
3. Provide a UI list:
   - Required (locked on by default)
   - Optional (toggle on/off)
   - Not applicable (hidden unless “show all”)
4. Track selections for export and for CAD action steps.

### Phase 4 — Generate guide + flags
1. For each included sheet, attach its drafting checklist.
2. Evaluate validations and create:
   - Errors
   - Warnings/Flags
3. Provide an “Include flags in completion email” checkbox and export snippet text.

---

## Rule groups (high level)

### A) Sheet inclusion rules
- Sourced from the Drawing Index.
- Deterministic inclusion by milestone + configuration tags.

### B) Detail page inclusion rules
- Sourced from Detail Pages catalog.
- Mapping from product selections → required/optional details.

### C) Standards mode rules
- Commercial default vs Military/ETL differences applied where SOP specifies.

### D) Drafting workflow rules (module-driven)
- Baffles rules from baffle placement SOP and legacy notes.
- DCU rules from DCU workflow SOP.
- Electrical/pneumatic workflow rules from schematic detail PDFs.

---

## Required reference sources (knowledge)
- **Shooting_Range_Drawing_Index** (sheet logic)
- **Project page requirements and notes** (per-page checklist content)
- **Detail Pages** (detail catalog)
- **SOPs**: workflow + baffle + DCU + wall acoustics + rubber berm + conduit updates
- **Electrical/Pneumatic schematic PDFs** (copy/insert/delete workflow and sheet families)

---

## Open items (needed to complete v1)

### 1) XREF library mapping (highest priority)
To complete Auto-XREF, we need:
- The **actual library root** (UNC network path, SharePoint-synced path, or both)
- The **file naming convention** for each Z-detail (DWG name vs sheet number)
- Whether details are inserted as:
  - XREFs into model space,
  - XREFs into paper space,
  - or block inserts.

### 2) Multi-bay sheet numbering standard
Confirm whether the app should:
- produce one shared Z101 for all bays, or
- produce Z101.1 / Z101.2 per bay.

### 3) Export templates
Confirm which export templates will be shipped first:
- “Designer Guide” (full)
- “Completion Email” (flags + summary)
- “Sheet & Detail List only” (minimal)
