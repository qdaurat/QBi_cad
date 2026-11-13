# src — Parametric CAD source

Python CAD source (build123d / CadQuery). This is the source of truth for every QBi_3DP part and QBi_ASM assembly; the STEP/STL files in those folders are generated from here.

- One script per part or assembly, named after its part number (e.g. `QBi_3DP-001-A-leg_thigh.py`).
- Shared dimensions (leg lengths, servo geometry, clearances, tolerances) live in one parameters module so every part stays consistent.
- Part origins follow the CAD convention in `docs/requirements.md` §6 (origin at a meaningful location, e.g. a servo rotation axis).
