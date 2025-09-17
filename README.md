# swiss-gc Wii Homebrew Channel Assets

This repository contains **`icon.png`** and **`meta.xml`** for launching [Swiss](https://github.com/emukidid/swiss-gc) from the **Wii Homebrew Channel**. It’s a tiny convenience repo so you can drop the official Swiss loader alongside a proper icon and metadata.

## What’s included
- `icon.png` — 128×48 HBC icon for Swiss
- `meta.xml` — name/author/version/description for HBC

> These files are intended to live **in the same directory as the Swiss loader** (`boot.dol`), e.g. the folder extracted from a Swiss release such as `swiss_r1913/Wii/` (exact version may differ).

## Quick start
1. **Download Swiss** from the official project: <https://github.com/emukidid/swiss-gc>.
2. Extract the release. Locate the **Wii** loader directory (e.g. `swiss_rXXXX/Wii/`).
3. Copy **`icon.png`** and **`meta.xml`** from this repo **into that same directory** (next to `boot.dol`).
4. Put the folder onto your SD card/USB so that the Homebrew Channel can detect it (commonly under `apps/Swiss/`, but any folder is fine as long as `boot.dol`, `meta.xml`, and `icon.png` are together).
5. Launch **Swiss** from the Homebrew Channel; it should now show the Swiss icon and metadata.

## Verify it’s working
- In the Homebrew Channel, you should see the **Swiss** tile with this icon.
- Opening it should display the description and metadata from `meta.xml`.

## Notes
- This repo **does not** distribute Swiss binaries—get them from the official source: <https://github.com/emukidid/swiss-gc>.
- Folder names and release versions change over time; the key requirement is that `icon.png` and `meta.xml` live next to the **Swiss** `boot.dol` you’re using.

## Credits
- **Swiss** is developed and maintained at <https://github.com/emukidid/swiss-gc>.
- These HBC assets were prepared for convenience for Wii users of Swiss.

