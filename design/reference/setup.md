# First-time setup checklist

Moved out of CLAUDE.md so it doesn't load every session. Tick items off as they're done.

- [x] Fork exists: https://github.com/Dastair/pokeemerald-expansion
- [ ] Local clone made with `git clone` (never "Download ZIP"; full history is needed for upstream merges)
- [ ] Upstream remote added, named exactly `RHH`:
      `git remote add RHH https://github.com/rh-hideout/pokeemerald-expansion`
- [ ] Based on the latest **stable release** (`master` or the newest `expansion/X.Y.Z` tag), not `upcoming`
- [ ] Build dependencies installed per **`INSTALL.md`** (source of truth; varies by OS).
      On WSL, keep the project in the Linux filesystem unless the user's tools need it on Windows.
- [ ] **Unmodified** ROM builds: `make -j$(nproc)` produces `pokeemerald.gba`.
      If it fails, fix the toolchain; don't edit source.
- [ ] Working branch `dev` created for our changes (keep `master` matching upstream)
- [ ] Poryscript: check whether the repo already integrates it (`tools/poryscript`, `.pory` rules
      in the Makefile). If not, follow https://github.com/huderlem/poryscript: put the binary,
      `command_config.json` and `font_config.json` in `tools/poryscript/`, add the Makefile rule,
      and gitignore the binary. (As of expansion 1.17.3 it is not integrated.)
- [ ] README credit line added (see CLAUDE.md)
