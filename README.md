Entity randomizer for Half-Life 1 (GoldSrc) map files.

GoldSrc BSP v30 files store all map entities (monsters, weapons, items, triggers) inside Lump 0 as plain ASCII key-value pairs.

1. Reads the 124-byte BSP header to locate Lump 0.
2. Parses entity definitions into key-value blocks.
3. Swaps target classnames (for example monster_headcrab to monster_alien_grunt) while preserving coordinates, angles, and scripted trigger links.
4. Appends the modified entity text to the end of the file and updates Lump 0's offset and length in the BSP header.

Because map geometry, vis data, textures, and collision hulls are untouched, the engine loads the modified maps without needing any decompilation or recompilation.

Usage:
python main.py
python main.py c1a0.bsp
python main.py "C:\Program Files (x86)\Steam\steamapps\common\Half-Life\valve\maps"
python main.py "C:\Program Files (x86)\Steam\steamapps\common\Half-Life\valve\maps" --restore

Options:
-mode [tiered|chaos|boss_rush]
-seed <val>
-allow-bosses
-no-monsters
-no-weapons
-no-ammo
-no-items
-unsafe-npcs
-no-backup

Tests:
python -m unittest discover tests
