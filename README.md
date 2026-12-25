# GTA VI Save Transfer (PS5)

A one-shot PS5 payload that copies your GTA VI save data between **PPSA38500** and **PPSA01547**, in either direction, on the same console.

| File | Copies from | Into (gets overwritten) |
|---|---|---|
| `gta6-save-transfer.elf` | `PPSA38500` | `PPSA01547` |
| `gta6-save-transfer-reverse.elf` | `PPSA01547` | `PPSA38500` |

Download them from the [latest release](https://github.com/gustavoab2/gta6-save-transfer/releases/latest). Send the one you need to your ELF loader. It runs once, shows its progress as PS5 notifications and exits. There is no menu and nothing to set up.

> This is a fork of [kerrdec97/gta6-save-transfer](https://github.com/kerrdec97/gta6-save-transfer), which made the original PPSA38500 → PPSA01547 transfer. This fork adds the reverse direction and support for firmware 14.23, 14.40 and 14.42.

## Firmware

The payloads are built with a PS5 Payload SDK that knows firmware versions up to **14.42**. The newest SDK release (v0.50) stops at 14.22, so this fork builds the SDK from a later commit.

| Firmware | Tested |
|---|---|
| 14.23 | Reverse transfer, with a local build of the same code and SDK commit |
| 9.60 | Original transfer, by kerrdec97 with the v1.0.0 release |
| 14.40, 14.42 | Not tested. The SDK has the kernel offsets for them |

## Before you start

This section and the next describe `gta6-save-transfer.elf`. For the other direction, swap the two title IDs and read [Reverse direction](#reverse-direction-ppsa01547--ppsa38500) too.

- Your console must be jailbroken and running an ELF loader (elfldr or similar).
- **Both versions must already have save data on the console** for the same user:
  - old version: `PPSA38500`, holding the progress you want to keep
  - new version: `PPSA01547`: start it once and save, so a save exists
- **Close GTA VI** (both versions) before you send the payload.
- About 3 × the size of one save must be free on the console's internal storage (`/data`).
- For every save slot used in `PPSA38500`, save once into the same slot in `PPSA01547`. Saving the same early progress into each slot is fine: the transfer replaces it. Slots that only exist in `PPSA38500` are skipped.

## What it does

For every user on the console that has both saves, and for each save pair:

1. Mounts a copy of the `PPSA38500` save and copies out every file outside `sce_sys/`, keeping each file's owner and mode.
2. Backs up the installed `PPSA01547` save to `/data/gta6-save-transfer/backup/<user>/PPSA01547/`.
3. Mounts a copy of the `PPSA01547` save, replaces its files outside `sce_sys/` with those files, and checks every file's size.
4. Only when all of that succeeded, writes the finished save back over the installed `PPSA01547` save.

After all saves of a user are done, it backs up the console's save list (`/system_data/savedata_prospero/<user>/db/user/savedata.db`) and gives each `PPSA01547` entry the mission name, list value and date of its `PPSA38500` save. GTA VI builds its Load menu from that list, so without this the manual saves would keep their old names. If the menu still shows the old names, restart the console once.

`sce_sys/` of the `PPSA01547` save (its region keystone, title ID and account) is kept, so the save stays a valid save for the new version and your account. Only the save's description in `param.sfo` (main title, subtitle, detail and list value) is copied from the `PPSA38500` save, so the game's load menu shows the transferred mission names. The `PPSA38500` save is only read and stays as it was.

Saves are paired by name. If one save on each side is left over after that, those two are paired.

The log is written to `/data/gta6-save-transfer/log.txt`. On the 14.23 test console that file was not created, for a reason not found yet, although the transfer itself worked.

## Reverse direction (PPSA01547 → PPSA38500)

`gta6-save-transfer-reverse.elf` does the same transfer the other way round: it copies your **PPSA01547** progress into your **PPSA38500** save. Everything above applies with the two title IDs swapped:

- `PPSA38500` is the save that gets **overwritten**, so it must already exist: save once into every slot you want to transfer.
- **Fill every slot that `PPSA01547` uses, not all but one.** `PPSA38500` can have an extra save called `sdimg_SAVEDATA00` that `PPSA01547` does not have. If exactly one `PPSA01547` slot has no match, it is paired with that extra save and overwrites it.
- **Do not run it again after you play on.** Every run replaces the `PPSA38500` saves with the `PPSA01547` ones, including your newer progress.
- `PPSA01547` is only read and stays as it was.
- Backups go to `/data/gta6-save-transfer/backup/<user>/PPSA38500/`, and are restored to `/user/home/<user>/savedata_prospero/PPSA38500/`.

The save data itself is copied unchanged, not converted. In testing, saves written by game version 1.003.001 (`PPSA01547`) loaded in version 1.002.001 (`PPSA38500`). Other version pairs are untested, and an older game may refuse a newer save.

The first notification shows the direction. Check that you sent the right ELF.

## Restoring a backup

Each backup is the untouched encrypted save image as it was before the transfer. To undo the transfer, copy the backup over FTP back to `/user/home/<user>/savedata_prospero/PPSA01547/` (`PPSA38500/` for the reverse direction) under its original name (the part after the timestamp and `_`), with GTA VI closed.

## Building

Requires LLVM/Clang 18 and the [PS5 Payload SDK](https://github.com/ps5-payload-dev/sdk). Release builds use SDK commit `dfcd88c5b30c6afd60a8ee771e46fef23e6a6aa0`, built from source. SDK release v0.50 also compiles this project, but the result does not support firmware above 14.22.

```sh
git clone https://github.com/ps5-payload-dev/sdk.git ps5-sdk-src
git -C ps5-sdk-src checkout --detach dfcd88c5b30c6afd60a8ee771e46fef23e6a6aa0
make -C ps5-sdk-src DESTDIR="$PWD/ps5-payload-sdk" install

make transfer transfer-reverse PS5_PAYLOAD_SDK="$PWD/ps5-payload-sdk"
```

This produces `gta6-save-transfer.elf` and `gta6-save-transfer-reverse.elf`. Every release ELF is built by GitHub Actions from the tagged source in this repository; the release notes name the commit, and a `.sha256` file is attached.

The transfer code is in [`src/transfer/transfer_main.c`](src/transfer/transfer_main.c). Everything else under `src/` is the unchanged garlic-worker save engine.

## Credits

- **[kerrdec97](https://github.com/kerrdec97)** for the original [GTA VI Save Transfer](https://github.com/kerrdec97/gta6-save-transfer), which this fork is based on.
- **[earthonion](https://github.com/earthonion)** for [garlic-worker](https://github.com/earthonion/garlic-worker), the PS5 save engine this payload is built on (mounting, key handling and PFS code), and for [GarlicTransfer](https://github.com/earthonion/GarlicTransfer) and [Garlic SaveMgr](https://github.com/earthonion/garlic-savemgr), whose work on PS5 save handling made a tool like this possible.
- Credited by garlic-worker, and so credited here too:
  - [@c0w-ar](https://github.com/c0w-ar) for reverse engineering the PS5 save process
  - [@hzhreal](https://github.com/hzhreal) for making HTOS
  - [@Team-Alua](https://github.com/Team-Alua) for cecie.nim
- [ps5-payload-dev](https://github.com/ps5-payload-dev/sdk) for the PS5 payload SDK.
- [SQLite](https://sqlite.org) (public domain), bundled in `third_party/sqlite/`.

The original garlic-worker README is kept as [README.upstream.md](README.upstream.md).

## Licence

GPL-3.0, the same as garlic-worker. See [LICENSE](LICENSE) for the full text and [NOTICE.md](NOTICE.md) for what was changed from garlic-worker.

This project has no connection with Rockstar Games, Take-Two Interactive or Sony Interactive Entertainment. It contains no game files, keys or save data. Use it at your own risk and keep your backups.
