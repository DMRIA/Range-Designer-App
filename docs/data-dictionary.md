# Data Dictionary

## data/detail-pages-master.csv
Columns:
- `z_number` (e.g., Z511.0)
- `title`
- `category` (e.g., General, Baffles, Trap, Electrical, Pneumatic, DCU)
- `required_tags` (pipe-separated tags used by rules; ex: `baffles|fixed|commercial`)
- `xref_path` (full path to DWG; can be placeholder)
- `xref_method` (`XREF_MODEL`, `XREF_PAPER`, `INSERT_BLOCK`)
- `applicability_notes`
- `source_doc` (e.g., “Detail Pages.docx”)
- `version`

## data/sheet-rules.csv
Columns:
- `sheet_id` (e.g., Z101)
- `sheet_title`
- `milestone_required` (pipe-separated; typically `40|90|100` and optionally `SALES`)
- `requires_tags` (pipe-separated: `stalls|baffles|deflectors|rubber_berm|steel_trap_tct|wall_baffles|wall_acoustics|pneumatic|retrievers_fttp_drm|dcu`)
- `standards_mode` (`COMMERCIAL`, `MIL_ETL`, `BOTH`)
- `notes`
