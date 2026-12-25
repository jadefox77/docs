# Where our assets come from

Every asset that was not made from scratch for this game is listed here (ADR-009), along with the tools that made ours (ADR-017).

## From other people

| What | Used for | Made by | Licence | Source | Added |
|---|---|---|---|---|---|
| Human Base Meshes v1.4.1, "Body Male - Realistic" | Starting shape of the student (`CH_Student`) | Blender Studio and the Blender community | CC0 | https://www.blender.org/download/demo | 2026-12-24 |
| 100STYLE motion capture: SwingShoulders, Proud, Neutral and HandsInPockets (walks, runs and standing) | Walking and quiet standing, fitted to our skeleton by `tools/blender/mocap.py` | Ian Mason, Sebastian Starke and Taku Komura | CC BY 4.0: credit is required in the game, as "The 100STYLE Dataset - Ian Mason", saying we changed it | https://www.ianxmason.com/100style/ | 2026-12-24 |
| Map data for Ekosodin (roads and building outlines) | Layout of the street | OpenStreetMap contributors | ODbL: credit is required in the game | https://www.openstreetmap.org/copyright | 2026-12-23 |
| Fira Sans, Medium and Italic | Subtitles and words on the screen | Mozilla, Carrois and Edenspiekermann | SIL Open Font License 1.1 (kept beside the font as `FiraSans-OFL.txt`) | https://github.com/mozilla/Fira | 2026-12-25 |
| Ink, version of 16 November 2026 (commit 4011b8c), runtime and compiler | Reads the conversations in `Assets/Game/Story` (ADR-014) | inkle Ltd | MIT (kept as `Assets/Plugins/Ink/LICENSE.txt`; the notice must come with the game) | https://github.com/inkle/ink | 2026-12-25 |

## Made by our own scripts

Buildings, shops, kekes, trees, bush, textures, clothes, skin, movements, and the rain, thunder and footstep sounds are made by the scripts in `game/tools/blender` and `game/tools/audio`. Claude wrote those scripts and Kingsley reviewed the results. No text-to-3D or AI image tool was used. The walks, the jog and the upper body of the run come from the motion capture listed above; the legs of the run, the jump and driving are still made by our scripts.

## Still to check before release

- Search every invented shop, lodge and product name, to be sure no real business uses it.
- Add the OpenStreetMap and 100STYLE credits to the game's credits screen.
