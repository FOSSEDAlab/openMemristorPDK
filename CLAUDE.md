# openMemristorPDK — setup notes

**New session? Read `HANDOFF.md` first (current state, open work). This repo's own
`../CLAUDE.md` and `../.claude/skills/openpdkcreator-dev/SKILL.md` (in the parent
`openpdkcreator-toolkit` checkout) have the GUI/container commands.**

A teaching PDK for memristors (Au/TiO₂/Au, Au/TiO₂/Ti, Au/HfO₂/Al, plus 2×2/4×4 crossbars),
built with openPDKcreator's own GUI — illustrative materials/parameters, not a qualified
process. By R. Picos (rpicos.uib@gmail.com / rodrigo.picos@uib.es), part of project MemFRAME
(PID2025-170062NB, MICIU/AEI).

- Repo: `github.com/FOSSEDAlab/openMemristorPDK`, branch `master` — independent from the outer
  `openpdkcreator-toolkit` repo (gitignored there, not a submodule), but this directory must
  live *inside* an `openpdkcreator-toolkit` checkout to be usable (see the clone commands in
  `README.md`).
- **No copy of the openPDKcreator tool lives in here** (removed in commit `d5ab05d`, "Use the
  parent openPDKcreator instead of a copy of the tool") — it's served by the parent checkout's
  `main.py` via `--project-root`. `./start_gui.sh` is just a thin wrapper around
  `../start_eda_container.sh --gui-memristor`; don't reintroduce a local `main.py`.
- Layout: see the `README.md` table (`data/`, `export/`, `libraries/`, `user_models/`, `saves/`,
  `docs/`). `digital/` (top-level, outside `docs/`) holds Yosys/Verilog digital-side demos
  (`memory2x2`, `memristor_bit`) — not explored in depth yet.

## Docs — two parallel tracks, not yet reconciled

- **`docs/for_dummies/`**: the real, maintained beginner guide (HTML, screenshot-per-click,
  also published at `memristors.uib.es:8081/memristorPDK/for_dummies/`). Has its own
  `_src`/`_build`/`_drafts`/`_capture` pipeline, not yet explored.
- **`docs/presentation/`**: beamer `.tex` decks (`walkthrough.tex`, `walkthrough_full.tex`,
  `digital_aspects.tex`, `tool_options.tex`) plus two of them built as real `.odp` files
  (`walkthrough.odp`, `memristor_walkthrough.odp`) via `build_walkthrough_odp.py` /
  `build_odp.py` (odfpy + Pillow; `bash install_odp_deps.sh` first, same PEP 668 `.venv/`
  fallback as the outer repo's `install_deps.sh`). Whether these should keep existing alongside
  `for_dummies/`, or are now redundant with it, hasn't been decided — ask the user rather than
  assuming either way.
- `docs/simulation/`: real, runnable `run_simulation.sh` pipelines (OpenVAF + ngspice +
  matplotlib) per device, run from inside the container.
