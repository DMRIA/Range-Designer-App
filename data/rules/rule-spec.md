# Rule Spec

## Tags (common)
- baffles: `baffles`, `fixed`, `tactical`, `hybrid`, `light`
- trap: `trap`, `tct`, `rubber_berm`
- systems: `electrical`, `pneumatic`, `dcu`
- standards: `commercial`, `mil_etl`

## Inclusion logic (starter)
- If `baffles` → include Z102 + Z103.
- If `trap` → include Z104.
- Always include Z001.
- Milestone filter: only show required sheets for 40/90/100 unless “view all”.
- Output should never be blocked: create warnings/flags instead.

## Flag rules (starter)
- Never block output. Create warnings/flags instead.
- Flags should be exportable to completion/confirmation email.
