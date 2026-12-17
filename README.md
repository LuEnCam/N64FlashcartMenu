# N64FlashcartMenu, swap-disk fix (unofficial fork)

This is an unofficial fork of [N64FlashcartMenu](https://github.com/n64brew/N64FlashcartMenu) with one fix for 64DD disk swapping on the SummerCart64.
Everything else is the upstream project's work. This fork is not affiliated with the N64FlashcartMenu project; please report problems with the fix here.

Based on upstream `main` at commit [`2c430a8`](https://github.com/n64brew/N64FlashcartMenu/commit/2c430a8e009872cab0172cc871e4b884e36528c4) (2026-12-13).

## The fix

When a 64DD disk was loaded with swap disks, the menu mapped every swap disk with the primary disk's parameters: disk type, bad system-area LBAs and defect tracks.
Those differ from one physical disk to another, even between two copies of the same game, so most blocks of a swap disk were read and written in the wrong place.
Each swap disk is now mapped with its own parameters, taken from its own disk information when the menu finds it.

In a host test with dumps of real disks (Mario Artist Paint Studio, Polygon Studio, Talent Studio, Randnet), the old code got between 816 and 4,060 entries of a swap disk's block table wrong. With the fix, every entry matches.

Changed files:

- `src/flashcart/flashcart.h`, `src/flashcart/flashcart.c`: `flashcart_load_64dd_disks()` takes a `swap_disk_parameters` array, one entry per swap disk.
- `src/flashcart/sc64/sc64.c`: builds each swap disk's block table from its own parameters.
- `src/menu/cart_load.c`: fills those parameters from each swap disk's disk information.
- `CHANGELOG.md`: one line under Bug Fixes.

## Using disk swap

- **Swap disks:** put them in the same folder as the disk you load. The menu takes up to 3 other `.ndd` files from that folder; if there are more, it uses the first 3 it finds.
- **Swapping:** with a disk running, press the SummerCart64 button to eject it, then press it again to insert the next disk.
- **Limits:** swapping is experimental and needs an NTSC console (see the [64DD documentation](./docs/17_64dd.md)).
- **Backups:** back up your `.ndd` files first. The disk's writes go straight into them.

## Building and installing

Same as upstream: build with `make all` in the dev container (`.devcontainer/ci`), then copy `output/sc64menu.n64` to the root of the SD card.

## License

AGPL-3.0, like upstream (see [LICENSE.md](./LICENSE.md)). Modifications Copyright (c) 2026 LuEnCam.

---