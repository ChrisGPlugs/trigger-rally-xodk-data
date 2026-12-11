# Trigger Rally 0.6.7: data for the original Xbox port

The data of Trigger Rally 0.6.7, converted for the original Xbox port built with XODK. This repository holds only the converted
data. The game's code, the port, and the script that makes this data are in the port's own repository; this one is used there as a
submodule at `xbox-data/`.

## Where it comes from

- Source: `data.zip` of the Trigger Rally 0.6.7 release (md5 `58021cc9820e13f56fd290486d93712f`).
- Made with `tools/build_xbox_data.py data/data.zip.orig xbox-data` in the port's repository. Every commit here names the port
  commit whose script made it. Nothing in this repository is edited by hand except this README.

## Layout

- `common/`: what every console uses: levels, events, sounds, models, terrain maps, and the textures that are the same in both sets.
- `adpcm/`: the sounds (same paths as in `common/sounds/`) as Xbox ADPCM, 3.5 times smaller, which the Xbox's audio processor plays
  as they are. The Xbox mounts it in front of `common/`; a PC build uses `common/`'s 16-bit PCM.
- `xbox64/`, `xbox128/`: one texture set per console memory size (64 MB, 128 MB): DXT textures (DDS files) and colour maps
  within that set's size limits. The game mounts one of them in front of `common/`.
- `report.txt`: what the build changed (resized pictures, halved height maps and the level settings changed with them), what it
  left out, and what the levels ask for that is missing.
- `licenses/`: `DATA_LICENSES.md` (the port's licence audit of every asset, with the attributions that must accompany the data),
  upstream's `DATA_AUTHORS.txt` (credits), `COPYING.txt` (GPL-2, the licence of most of the data) and `OFL.txt` (the font
  textures' licence).

## Licences

The data keeps the licences of the original files; most are GPL-2, some CC0, CC-BY 3.0, CC-BY-SA 3.0 or OFL 1.1, as listed in
`licenses/DATA_LICENSES.md` and `licenses/DATA_AUTHORS.txt`. The conversions (resizing, greyscale, DXT and ADPCM compression) are
modifications under those licences. The unmodified originals are in the Trigger Rally 0.6.7 release.
