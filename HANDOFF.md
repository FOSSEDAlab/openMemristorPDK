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
- Everything above, and everything from the previous update, is committed. Not yet pushed.

## Open items

- A stray `main.py gui` process may still be running in the shared container against the
  *default* IHP SG13G2 PDK, left over from earlier ad-hoc testing in this project's container —
  check with `podman exec iic-osic-tools_openpdkcreator_uid_$(id -u) pgrep -af main.py` and kill
  if unwanted; it's unrelated to this project's own GUI.
- Whether `docs/presentation/`'s `.tex`/`.odp` decks are still wanted now that
  `docs/for_dummies/` is the real, maintained, published guide — see `CLAUDE.md`'s "two
  parallel tracks" note. Ask before assuming either way.
- No local LaTeX compiler/LibreOffice on this host; any `.tex` → PDF goes through Overleaf, not
  here.
- A2's two optional items (reference cells under `libs.ref/openmemristorpdk_pr/{gds,cdl,spice}`,
  a crossbar KLayout PCell) are not started — the requirements doc marks them optional.
- Running `tests/test_crossbar2x2.py`/`test_crossbar4x4.py` for real regenerates
  `libraries/openmemristorpdk_pr/crossbar{2x2,4x4}_tio2_au.gds` in place (harmless — same byte
  size, just Magic's own export timestamp) and leaves a couple of build-artifact files
  (`*_gds_export.tcl`, `u.lvsdb`) next to the real ones, matching the already-tracked `*_lvs*.tcl`
  pattern. Currently uncommitted; ask the user before committing or discarding them.
