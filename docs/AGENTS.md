# Codex operating rules for this repo

1) **Do not change schemas silently.**
If you add/remove/rename columns in any `/data/*.csv` file, update `docs/data-dictionary.md` and note the change in your PR summary.

2) **Detail Pages is the source-of-truth for XREF.**
- Maintain `data/detail-pages-master.csv` so every detail row has a valid path placeholder at minimum.
- Keep Z-number ordering stable. Do not reorder categories unless explicitly instructed.

3) **Milestone logic must be deterministic.**
- `data/sheet-rules.csv` must support 40/90/100% plus “view all”.
- Any rule ambiguities should be captured in `data/rules/rule-spec.md`.

4) **All user-facing checklists live in `/data/page-checklists/`.**
- One file per sheet (Z001, Z101, Z102, Z103, Z104, Z301…)
- Keep content short, action-oriented, and consistent.

5) **Traceability:**
When you add a rule, cite its source document in the rule notes field (e.g., “D-00166”, “Project page requirements and notes”).
