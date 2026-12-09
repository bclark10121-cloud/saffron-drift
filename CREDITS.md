# Credits

Saffron Drift (named Glasswind until 0.7.1) is an original game. The basin, the carpet and the start screen are built in code. The landmarks are low-poly models built in Blender from code (0.11.0), from reference drafts made with Nano Banana (Gemini) and approved by BC. No personal names here (G1.11).

## Music (found through the Patch.gg asset library)

- "Ancient Winds" by Kevin MacLeod (incompetech.com, https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1900043), licensed Creative Commons Attribution 4.0 International (https://creativecommons.org/licenses/by/4.0/). Changed by Patch: converted from MP3 to Ogg Vorbis, credit added to the Ogg comments. Changed for Glasswind: trimmed to a 150 second loop and level-matched. The title track and the play music (BC picked it, 2026-11-18).

## Sounds

- The click, blip and pick sounds are made by the studio starter tool.
- The wind, bike hum, footsteps and glide bubble are made for Saffron Drift by `tools/make_desert_sfx.py`.
- The coin chime, scrap clink, charm bell, landing thump, climb grab, weave shimmer and fire whoomp (coin.wav, scrap.wav, charm.wav, land.wav, grab.wav, weave.wav, fire.wav): made for the game by `tools/make_desert_sfx.py` (0.10.0).

## Made for this game

- The rider: made for Saffron Drift through Gemini and Meshy from original reference art (G8.3, G8.4). Motions from the Meshy animation library.
- The Buried Ship (hull, mast, lookout and sail): made for Saffron Drift in Blender 5.3 from code (`tools/models/ship.py`), from the approved reference `art_src/reference/ship_b.jpg` (G8.4).
- The Dry Falls and the Oasis (spillway, stairs, pool stones, palms): `models/falls.glb`, made for the game in Blender by `tools/models/falls.py` from the approved reference `art_src/reference/falls_b.jpg` (0.11.0).
- The ruins kit (broken wall, seated statue, wind vanes, carved pillar, empty camp): models made for Saffron Drift in Blender from code (`tools/models/ruins.py`), from the approved reference `art_src/reference/ruins_c.jpg` (G8.4, 0.11.0).
- The Leaning Tower (`models/leaning_tower.glb`): made for the game in Blender from the approved reference `art_src/reference/tower_b.jpg`, built from code by `tools/models/leaning_tower.py` (0.11.0).
- The terrain, bike, start screen and icon: drawn in code. The landmarks were gray boxes until 0.11.0.

## Tools

- Godot Engine 4.7.2. https://godotengine.org (MIT licence)
- Blender 5.3, https://www.blender.org (GPL; the models made with it are the game's own). Used from code to build the landmark models (0.11.0).
- Title font: Aref Ruqaa, SIL Open Font License 1.1. Start screen, game page and Game Shelf card name (G5.21 Title, 2026-11-18). License text in `FONT-LICENSE-ArefRuqaa.txt`.
