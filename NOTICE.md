# Notice of modification

GTA VI Save Transfer is a modified version of **garlic-worker** by earthonion.

- Upstream: https://github.com/earthonion/garlic-worker
- Upstream commit: `c7f82e5ef5ea682d9defafdad012b208a3a9b410` (garlic-worker v1.7.10)
- Licence: GNU General Public License version 3 (see `LICENSE`). The upstream
  git history is kept in this repository.

## Changes, made by kerrdec97 on 19 December 2026

- Added `src/transfer/transfer_main.c`: a one-shot payload that copies GTA VI
  save data from PPSA38500 into the existing PPSA01547 save of the same user,
  using the garlic-worker save engine.
- `Makefile`: added the `transfer` target that builds `gta6-save-transfer.elf`
  from the new file and the garlic-worker PS5 save sources (`savedata.c`,
  `chives.c`, `chives_io.c`, `metadata_layout.c`, `pfs_rebuild.c`, `util.c`,
  `log.c`), with the log written to `/data/gta6-save-transfer/log.txt`.
- `.github/workflows/build.yml`: replaced with a build of the transfer payload
  on the pinned PS5 payload SDK v0.50, attaching the ELF to tagged releases.
- `README.md` replaced; the original is kept as `README.upstream.md`.
- Removed the prebuilt `garlic-worker-ps4.elf` and `garlic-worker-ps5.elf`
  binaries; they are not part of this project's releases.
- Added `third_party/sqlite/` (SQLite 3.55.0 amalgamation, public domain,
  unmodified) to update the console's save list database.

## Changes, made by gustavoab2 on 25 December 2026

Based on GTA VI Save Transfer v1.0.0 by kerrdec97
(https://github.com/kerrdec97/gta6-save-transfer, commit `6e17ce7`).

- `src/transfer/transfer_main.c`: added the `TRANSFER_REVERSE` build option,
  which swaps source and target (PPSA01547 -> PPSA38500), and reworded one
  notification so that it fits both directions.
- `Makefile` and `.github/workflows/build.yml`: added the `transfer-reverse`
  target that builds `gta6-save-transfer-reverse.elf`.
- `.github/workflows/build.yml`: the PS5 payload SDK is built from source at
  commit `dfcd88c5b30c6afd60a8ee771e46fef23e6a6aa0` instead of using release
  v0.50, which adds firmware 14.23, 14.40 and 14.42.
- `README.md`: documented the reverse direction and the firmware versions.

The garlic-worker sources under `src/` (other than `src/transfer/`) are unchanged.
