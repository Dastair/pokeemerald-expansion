# CLAUDE.md — Pokémon Emerald ROM hack (pokeemerald-expansion)

A ROM hack built on RHH's **pokeemerald-expansion** (on top of pret's pokeemerald decomp).
We edit C, scripts, JSON and graphics and compile `pokeemerald.gba`. No binary hacking,
hex editing or ROM patching tools.

- Our fork: https://github.com/Dastair/pokeemerald-expansion (remote `origin`)
- Upstream: https://github.com/rh-hideout/pokeemerald-expansion (remote `RHH`)
- Expansion docs: `docs/` in this repo (upstream's, don't edit) and https://rh-hideout.github.io/pokeemerald-expansion/
- First-time setup checklist: `design/reference/setup.md` (read it only if the setup isn't done)

## Design docs map (open only what the task needs)
- `design/gdd/` — the game design doc. **Settled design; the source of truth.**
  - `overview.md` pitch, tone, target features, configs changed from default
  - `world-story.md` region, towns, routes, plot beats
  - `pokemon.md` regional dex, starters, gyms, key trainers, balance targets
  - `systems.md` new or changed mechanics, UI, QoL
  - `decisions.md` dated log of design decisions and why
- `design/notes/` — **unsettled**: `inbox.md` (quick jots) and `brainstorms/`.
  Never build from notes unless the user asks; settled ideas go to the GDD via `/promote`.
- On-the-go jots also land in the Google Doc **"Hack Inbox"**; `/triage-inbox` sorts them.

## Commands
- Build: `make -j$(nproc)` · Debug build: `make debug` · Tests: `make check -j$(nproc)`
- Clean: `make clean` (rarely needed; try a normal rebuild first)
- Expansion version: `include/constants/expansion.h`
- Update from upstream: `git fetch RHH --tags`, then `git merge expansion/<new-version>`.
  Always ask before merging an upstream update; build and test afterwards.

## Where things live
- Feature toggles: `include/config/*.h`. **Prefer flipping a config over writing new code.**
- Species: `src/data/pokemon/` (species info, learnsets, evolutions)
- Trainers: `src/data/trainers.party` · Wild encounters: `src/data/wild_encounters.json`
- Maps, events, map scripts: `data/maps/<MapName>/` (`map.json`, `scripts.inc` / `scripts.pory`)
- Shared scripts and text: `data/scripts/`, `data/text/`
- Graphics: `graphics/` (indexed PNGs, 16 colors per palette)
- Constants (flags, vars, species, items): `include/constants/`

## Rules
- Build after every meaningful change and report errors. Don't leave the tree broken.
- Run `make check` after touching battle, species, move or ability code.
- Small, descriptive commits. Commit before and after large refactors.
- Work on `dev`; keep `master` matching upstream.
- The user edits maps in **Porymap**. Don't hand-edit `map.json`/layouts if Porymap can do it;
  if you must, keep Porymap's formatting and tell the user to reload Porymap.
- Grep for a working example before inventing a pattern; use existing constants, macros, script commands.
- New flags/vars: use unused slots in `include/constants/flags.h` / `vars.h`; list them in the commit message.
- Don't modify `tools/` (except adding Poryscript) or the build system without asking.
- Never commit build outputs (`*.gba`, `*.elf`, `*.map`, `build/`), commercial ROMs, or other games' assets.
- Keep our own non-code files in `design/`, `.claude/` and this file, so upstream merges stay clean.
- When code changes a settled design, update the matching GDD file in the same commit.
- Ask before: force-pushing, rewriting history, merging upstream, deleting maps, or changing
  save-data layout (breaks existing saves).

## Agents and skills
- Agents (`.claude/agents/`): `gdd-keeper` (edits the GDD), `expansion-researcher`
  (read-only lookups in configs/docs/source), `rom-reviewer` (reviews changes against rules + GDD).
- Skills: `/jot`, `/wrap` (save a brainstorm), `/promote` (note → GDD), `/triage-inbox` (Google Doc → notes).

## Credit
Keep in the README: "Based off RHH's pokeemerald-expansion <version> https://github.com/rh-hideout/pokeemerald-expansion/"
