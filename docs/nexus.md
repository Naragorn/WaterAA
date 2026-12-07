# WaterAA - the Nexus page

Everything the upload form asks for (the layout of OBNG's `docs/nexusmods-page.md`). The description is BBCode in
`docs/nexus-description.bbcode`. Written 2026-12-06 for the first release, 1.0; nothing is published yet - the
checklist at the end says what is open.

## General

| Field | Value |
| --- | --- |
| Game | Oblivion (the 2006 game, not Remastered) |
| Name | `WaterAA` |
| Category | Visuals and Graphics |
| Language | English |
| Version | 1.0 |
| Author | Naragorn |
| Classification | not adult |

**Short description** (shown on the mod card):

> Calm reflections on distant water: the far shore no longer breaks up into flickering streaks. For a normal screen
> and VR. An xOBSE plugin, free and open source.

## Files tab

`WaterAA-1.0.zip` (`tools/package-release.sh 1.0`): `OBSE/Plugins/WaterAA.dll`, `WaterAA.ini`, `WaterAA-LICENSE.txt`,
`WaterAA-README.txt` - relative to the game's Data folder, so a mod manager places it. Main file.

## Requirements tab

- Nexus: Oblivion Script Extender (xOBSE), mods/37952.
- No DLC needed.

## Permissions tab

GPL-3.0: the source is on GitHub; others may use it under the GPL. Credit asked for.

## Media tab

Made for the release (not in Git; under `artifacts/nexus/`):

| What | File | State |
| --- | --- | --- |
| Before and after, the far shore of Lake Rumare | `docs/before-after.png` (2026-11-06) | exists |
| Film: the same look without and with WaterAA, side by side, a crop of the far water (0.30 x 0.30 of the right eye), 21 s: ten still, then a slow turn | OBNG `artifacts/release/plugins/WaterAA/video/wateraa-lake-rumare.mp4` (1920 x 1080, 60 fps, 15 MB; a 1280 x 720 preview beside it) | made 2026-12-06 |
| Film on a flat screen: the same spot, the whole 2560 x 1440 window held at 60 fps for the recording, 21 s | OBNG `artifacts/release/plugins/WaterAA/video/wateraa-lake-rumare-flat.mp4` (a preview beside it) | made 2026-12-07 (runs `wateraa-release-film-flat/20261207-095046` without, `20261206-205320` with) |
| The cost, VR and flat: charts (GPU busy, fps, frame time) | OBNG `artifacts/release/plugins/WaterAA/charts/cost.png`, `cost-flat.png` | made 2026-12-06; numbers in the description |

The flicker shows only in motion, so the film is the main proof; a still shows the streaks.

The film's runs (this repository's `tools/hand-scripts/wateraa-release-film.txt`, run with OBNG's `tools/measure-fight.sh`, Linux, the
Windows mod list, OBVR and OBNG as played, 2x antialiasing, the stand-in headset at 4036 x 3376 and 90 Hz, WaterAA's
INI swapped for `Enable=0` on the left): `wateraa-release-film/20261206-170128` (without) and `-170452` (with). The
film's own picture changes from frame to frame over the 7.5 s with the head still (OBNG `tools/release/flicker.py`,
grey levels a pixel): far water 0.47 without, 0.28 with (-40 %); near water 0.51 and 0.45; the land 0.025 and 0.022
(the encode's floor). The film keeps the difference the description's numbers describe; those (3.5 to 1.4) were taken
on full eye pictures in 2026-11 and are not the same scale.

The cost (2026-12-06, OBNG `tools/release/plugin-charts.py` over `artifacts/release/plugins/runs.txt`, the scenario's
mark film to mark end, 19 s, without and with in turn, each twice; AI off, the head turned by the clock):

| | without | with |
| --- | --- | --- |
| VR, 2x, frames a second | 89.8 | 89.9 |
| VR, the GPU busy | 38 % | 38 % |
| VR, beats missed | 0.17 % | 0.09 % |
| Flat 2560 x 1440 uncapped, frames a second | 246 | 242 |
| Flat, the slowest 1 % of frames | 143 fps | 118 fps |
| Flat, the frame time's 99th percentile | 6.1 ms | 7.1 ms |

Flat: OBVR loaded but drawing nothing, MangoHud's frame log; the GPU about 39 % busy either way, so the flat game is
held by the CPU there. The 1 % low's drop is in both rounds (143.1 / 143.8 against 111.1 / 124.7) - measured, its
cause not looked into.

## Changelog

- 1.0: first release.

## Publishing checklist

- [x] The film and the cost measured (above), 2026-12-06; the flat film is being made again.
- [ ] `tools/build-linux.sh` (or the MSVC build), then `tools/package-release.sh 1.0`; the DLL in the archive is the
      one in both games (26be620e since 2026-12-02).
- [ ] Nadi's go for publishing.
- [ ] Draft created; short description and BBCode pasted; preview checked.
- [ ] Files, requirements, permissions, media as above.
- [ ] Publish. Then add the Nexus link to README.md and to OBVR's list of companion mods (OBVR's session).
