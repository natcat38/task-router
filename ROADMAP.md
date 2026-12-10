# Roadmap — task-router

**Current stage: DONE — Define→Ship complete**
**Next up:** nothing required. Optional, owner's call:

- [ ] Re-score on the hand-corrected labels (about 400 real model calls): `uv run python battery.py --db-path data/battery3.sqlite --progress-path data/battery3_progress.json`
- [ ] `v0.1.0` tag and CHANGELOG
- [ ] UI web-design-guidelines audit
- [ ] `/repo-review`

Lifecycle: Define → Plan → Build → Verify → Review → Ship.
Agents: read this file at session start, state the current stage and next unchecked item before any other work, and update this file (checkboxes + Current stage + Next up) before ending. Product and design decisions belong to the user — elicit them with questions, never decide for them.

## Stages

- [x] 1 · Define — `docs/Product_Scope.md`
- [x] 2 · Plan — `docs/Tech_Scope.md`, `docs/Design_Direction.md`, `docs/adr/`
- [x] 3 · Build — vertical slices S0–S8
- [x] 4 · Verify — run end to end against real models
- [x] 5 · Review — `docs/review/`
- [x] 6 · Ship — `README.md`; no hosted deploy by design

## House rules

- Docs before code; scope doc changes are cheaper than code changes.
- Enforcement lives in the backend; the UI mirrors it.
- One well-finished project beats three tutorial follow-alongs.
- If a stage feels like ceremony for a tiny project, shrink the doc to a few sentences — but never skip the stage.
