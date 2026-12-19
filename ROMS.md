# ROMs for Speed Up for Wii

You need these 11 files from MAME's `speedup` set (Speed Up (version 2.20, checksum 2037)), as listed by MAME 0.289. Copy the files themselves into `sd:/wiirevs/speedup/` (or `usb1:/wiirevs/speedup/`): unzip them first, because the game doesn't read zip files. Other files from the set can stay there; they're ignored. Older MAME sets name some of the files differently (the Older name column): those names work too.

WiiRevs doesn't include or link to any ROMs. The checksums are here so you can check the files you dumped from your own board.

| File | Older name | Size | CRC32 | SHA-1 |
|---|---|---|---|---|
| `sup_2.2_10.ic10` | `sup_10_2.2.ic10` | 512 KB | `ee781e64` | `d90fa9319982fa389c2032e13d59850971078006` |
| `sup_2.2_15.ic15` | `sup_15_2.2.ic15` | 512 KB | `1b8ff9d2` | `4939b45844de962d2b93be058b44c09e366cf8db` |
| `sup_ic25.ic25` | `sup25.bin` | 4 MB | `284c7cd1` | `58fbe73195aac9808a347c543423593e17ad3a10` |
| `sup_ic32.ic32` | `sup32.bin` | 2 MB | `aed151de` | `a139d4451d3758aa70621a25289d64c98c26d5c0` |
| `sup_ic33.ic33` | `sup33.bin` | 2 MB | `9be6ab7d` | `8bb07f2a096d1f8989a5a409f87b35b7d771de88` |
| `sup_ic12.ic12` | `sup12.bin` | 4 MB | `311f3247` | `95014ea177011521a01df85fb511e5e6673dbdcb` |
| `sup_ic14.ic14` | `sup14.bin` | 4 MB | `3ad3c089` | `1bd577679ed436251995a100aece2c26c0214fd8` |
| `sup_ic11.ic11` | `sup11.bin` | 4 MB | `b993e65a` | `b95bd4c1eac7fba1d2429250446b58f741350bb3` |
| `sup_ic13.ic13` | `sup13.bin` | 4 MB | `ad00023c` | `9d7cce280fff38d7e0dac21e7a1774809d9758bd` |
| `ic35.bin` | — | 128 KB | `34737d1d` | `e9109a88e211aa49851e72a6fa3417f1cad1cb8b` |
| `ic34.bin` | — | 128 KB | `e89e829b` | `50c99bd9667d78a61252eaad5281a2e7f57be85a` |

## Notes

- It has to be the main `speedup` set (version 2.20). The other versions (`speedup10`, `speedup12`, `speedup20`, `speedup20a`, `speedup21`) have different files and won't work.
- Files from older MAME versions work too, under their old names: `sup_10_2.2.ic10` and `sup_15_2.2.ic15` (MAME 0.229 to 0.259), or `supNN.bin` before that.
- The PIC and PAL files aren't needed.
