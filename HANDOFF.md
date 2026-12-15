# openMemristorPDK: handoff (updated 2026-12-15)

Read this first in a new conversation. `CLAUDE.md` has setup background and the docs-layout
summary; the parent repo's `../CLAUDE.md` and `../.claude/skills/openpdkcreator-dev/SKILL.md`
have the GUI/container commands.

## What the project is

A teaching memristor PDK built with openPDKcreator's GUI. Project data only — no copy of the
tool itself (see `CLAUDE.md`).

- Code: `/home/rodrigo/Desktop/gent/codex/openPDKcreator/openMemristorPDK`, branch `master`,
  must live inside an `openpdkcreator-toolkit` checkout.
- Repo: `github.com/FOSSEDAlab/openMemristorPDK` (an org repo; in sync with origin as of this
  update).

## Current state

- `docs/presentation/` has two built ODP decks (`memristor_walkthrough.odp` from
  `digital_aspects.tex`'s 13-step GUI walkthrough; `walkthrough.odp` from `walkthrough.tex`'s
  from-scratch build), each with a build script (`build_odp.py` / `build_walkthrough_odp.py`)
  and `install_odp_deps.sh` for their odfpy/Pillow deps. `tool_options.tex` and
  `walkthrough_full.tex` don't have ODP versions yet.
- `start_gui.sh` (now a thin `--gui-memristor` wrapper — rewritten directly in commit `d5ab05d`
  after this project dropped its own copy of the tool) already auto-installs its one host-side
  dependency (`podman`) via apt/dnf if missing. No action needed; verified working.
- Commit `0d80fe9` ("Add corner-parameter mapping for the three memristor devices (A2 for
  A1.4)"): `user_models/model_params.yaml`, so the parent toolkit's `export_corner_model_library`
  writes real `.model memristor_tio2_au/_ti/memristor_hfo2_al` lines per TT/FF/SS corner into
  the exported `libs.tech/ngspice/models/openmemristorpdk.lib`. Verified for real via
  `export-full` in the container, including a byte-clean chained round-trip. The other two A2
  items from `/home/rodrigo/Universitat/docencia/microelectronica/claude/fosslab/docs/
  memristor-pdk-needs.md` were already done before this: the three `device subcircuit` lines in
  `openmemristorpdk.tech` (for the generated LVS deck — confirmed working, 4/16 devices found on
  the 2x2/4x4 crossbars) and the Verilog-A models' own `dx` state-node fix.
- `libs.ref/openmemristorpdk_pr/{gds,cdl}` reference cells now exist (merged `memristor_tio2_au`
  + `crossbar2x2_tio2_au` + `crossbar4x4_tio2_au`, IHP-style per-cell header comments in the
  `.cdl`), with real `BE`/`TE`/`BE1..`/`TE1..` pin labels on GDS layers 10/0 and 20/0. Needed a
  tech-file fix first: Magic's `cifoutput` only emits text shapes from a dedicated `labels <type>
  port` CIF-layer block, mapped via its own `calma` line to the *same* layer/datatype as the
  drawing layer — added to `data/openmemristorpdk/libs.tech/magic/openmemristorpdk.tech`.
  Verified via netgen LVS: "Circuits match uniquely" on both crossbar cells. Also fixed in the
  same pass: `custom_rules.drc`'s batch-mode convention (now loads the layout explicitly via
  `source($input[, $topcell])` instead of relying on KLayout's implicit bare-GDS-arg loading,
  matching the LVS deck and IHP's own real deck) and `memristor_tio2_au.sym` (was a bare
  `type=subcircuit` stub with no pins/graphics; now a real ngspice-element symbol).
- A bad `pytest` run in the parent toolkit once deleted this project's `libraries/`, `export/`
  and `library_index.yaml` for real (a test-suite bug, not anything in this project — see the
  parent repo's own `HANDOFF.md`). Recovered losslessly via `git checkout` from commit `0d80fe9`
  and redid the pin-label regen above on top; nothing here was permanently lost.
- Everything above, and everything from the previous update, is committed **and pushed**
  (`master` at `79cfa9a`).
- The FOSSEDAlab-side peer confirmed their crossbar tutorial kit now builds and passes
  end-to-end against this export: memristor-under-sine corner sweep, crossbar2x2/4x4
  schematics/symbols using the new `libs.ref` cells as the reference layout, and a write/read
  testbench on the 4x4 — DRC and LVS clean, extracted-layout simulation matching the schematic
  (TT: written cell 500 µA, half-selected 6.42 µA, unselected 3.50 µA, margin 142.7).

## Open items

- Whether `docs/presentation/`'s `.tex`/`.odp` decks are still wanted now that
  `docs/for_dummies/` is the real, maintained, published guide — see `CLAUDE.md`'s "two
  parallel tracks" note. Ask before assuming either way.
- No local LaTeX compiler/LibreOffice on this host; any `.tex` → PDF goes through Overleaf, not
  here.
- The optional crossbar KLayout PCell (the other A2 item alongside the now-done `libs.ref`
  cells) is not started — the requirements doc marks it optional.
