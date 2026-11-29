# CLAUDE.md — Pokémon Emerald ROM hack (pokeemerald-expansion)

## What this project is
A Pokémon Emerald ROM hack built on **RHH's pokeemerald-expansion**, which is itself built on
pret's **pokeemerald** decompilation. We edit C, assembly-style scripts, JSON and graphics, and
compile them into `pokeemerald.gba`. No binary hacking, hex editing, or ROM patching tools.

- Upstream: https://github.com/rh-hideout/pokeemerald-expansion
- Docs: https://rh-hideout.github.io/pokeemerald-expansion/
- Project name: **Project Pocket**
- Our fork: https://github.com/Dastair/pokeemerald-expansion

## First-time setup (do this when initializing the repo)
1. **Clone with git, never "Download ZIP".** The full history is required to pull upstream updates.
   - If the user has a fork: `git clone <YOUR_GITHUB_FORK_URL> <PROJECT_NAME>`
   - Otherwise: `git clone https://github.com/rh-hideout/pokeemerald-expansion <PROJECT_NAME>`
     and tell the user to create a fork and point `origin` at it.
2. Add the upstream remote, named exactly `RHH`:
   `git remote add RHH https://github.com/rh-hideout/pokeemerald-expansion`
3. Stay on the latest **stable release** (the `master` branch or the newest `expansion/X.Y.Z` tag).
   Don't base the project on `upcoming` (the dev branch) unless the user asks for it.
4. Install build dependencies by following **`INSTALL.md` in the repo**. It's the source of truth
   and varies by OS (Linux, macOS, WSL on Windows). On WSL, keep the project inside the Linux
   filesystem unless the user's tools need it on the Windows side.
5. Build the **unmodified** ROM first: `make -j$(nproc)`. Confirm `pokeemerald.gba` is produced
   before you make any changes. If the build fails, fix the toolchain and don't edit the source.
6. Create a working branch (e.g. `main` or `dev`) for our changes, separate from upstream branches.
7. Poryscript: first check whether the repo already integrates it (look for `tools/poryscript`
   and `.pory` handling in the Makefile). If it doesn't, follow the integration steps in
   https://github.com/huderlem/poryscript (put the binary + `command_config.json` +
   `font_config.json` in `tools/poryscript/`, add the Makefile rule), and gitignore the binary.
8. Make an initial commit: "Initialize project from pokeemerald-expansion <version>".

## Commands
- Build: `make -j$(nproc)`
- Debug build (symbols, debugger-friendly): `make debug`
- Run the test suite: `make check -j$(nproc)`
- Clean: `make clean` (rarely needed; try a normal rebuild first)
- Check expansion version: `include/constants/expansion.h`
- Update from upstream: `git fetch RHH --tags` then `git merge expansion/<new-version>`.
  Always ask the user before merging an upstream update, and build plus test afterwards.

## Where things live
- Feature toggles: `include/config/*.h` (battle, pokemon, overworld, item, etc.).
  **Prefer flipping a config over writing new code.**
- Species data: `src/data/pokemon/` (species info, learnsets, evolutions)
- Trainers: `src/data/trainers.party` (expansion's readable party format)
- Wild encounters: `src/data/wild_encounters.json` (also editable in Porymap)
- Maps, events and map scripts: `data/maps/<MapName>/` (`map.json`, `scripts.inc` or `scripts.pory`)
- Shared scripts and text: `data/scripts/`, `data/text/`
- Graphics: `graphics/` (indexed PNGs; respect GBA palette limits of 16 colors per palette)
- Constants (flags, vars, species, items): `include/constants/`

## Rules for the agent
- **Build after every meaningful change** and report any errors. Don't leave the tree broken.
- Run `make check` after touching battle, species, move or ability code.
- Keep commits small and descriptive. Commit before and after large refactors.
- The user edits maps in **Porymap**, which writes JSON/scripts directly. Don't hand-edit
  `map.json` or layout files if the same change can be made in Porymap. When you must, keep
  the formatting Porymap expects, and tell the user to reload Porymap.
- Use existing constants, macros and script commands. Grep the codebase for a working
  example before you invent a pattern.
- New flags and vars: use the unused slots in `include/constants/flags.h` / `vars.h` and
  note which ones you used in the commit message.
- Don't modify `tools/` (other than adding Poryscript) or the build system without asking.
- Never commit build outputs: `*.gba`, `*.elf`, `*.map`, `build/`. Check `.gitignore`.
- Never commit or download commercial ROMs or copyrighted assets from other games.
- Ask before: force-pushing, rewriting history, merging upstream, deleting maps, or
  changing save-data layout (this breaks existing save files).

## Credit
Keep this credit in the README:
"Based off RHH's pokeemerald-expansion <version> https://github.com/rh-hideout/pokeemerald-expansion/"

## Project notes (fill in as the hack takes shape)
- Initialized 2026-11-29 from `RHH/master` at commit `f878591d` (expansion 1.17.2 + stable
  patches toward 1.17.3; `EXPANSION_TAGGED_RELEASE` is FALSE). Credit line uses 1.17.2.
- Poryscript 3.6.1 integrated via the "Basic Installation" method: binary in
  `tools/poryscript/` (gitignored, re-download `poryscript-linux.zip` from the Poryscript
  releases page on a fresh clone), configs tracked, `.pory` -> `.inc` rule in the Makefile.
- Region / story concept:
- Target features:
- Configs changed from default: none yet
