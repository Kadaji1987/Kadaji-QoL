# Kadaji's QoL – code mod for Ambermoon.net

Quality-of-life and visual additions for [Ambermoon.net](https://github.com/Pyrdacor/Ambermoon.net) **1.16.0 or newer** (original game data). Every feature can be switched on or off; most changes apply in-game with **F9**.

## Installation

1. Download **Kadaji-QoL-1.0.zip**.
2. Extract it into your Ambermoon.net folder (the one with `Ambermoon.net.exe`). You get:
   - `Mods\kadaji-qol\` – the mod
   - `Ambermoon_Mod_Settings.exe` – the settings tool
3. Start Ambermoon.net and pick **"Kadaji's QoL"** in the version list. The game asks once whether you trust the mod's code.

Change options with `Ambermoon_Mod_Settings.exe` (Windows) or by editing `Mods\kadaji-qol\settings.json`, then press **F9** in the game.

## Features

### Combat
- **Auto-heal after battle** – the party recovers a set % of LP/SP after a won fight, with floating numbers over the portraits
- **Monster HP bars** – a thin bar under each monster in the battle grid (green → yellow → red)
- **Difficulty** – Easy / Normal / Hard at game start (monster HP and physical damage)
- **Auto battle: back row stays** – back-row characters defend instead of walking forward – ⚠️*needs more testing, may still need fixing*
- **Level-up gains** – the level-up window shows "+X" behind LP, SP, SLP, TP and attacks per round
- Optional: infinite ammo, lower SP cost (shown in the spell list), more random encounters on chosen maps

### Weapon enchanting (key Insert)
- Enchant the active member's weapon up to **+4**: +1 / +2 / +3 damage, +4 = +5 damage and +10 attack; +1 M-B-W from +3
- Gold per step: 1000 / 2000 / 3000 / 5000 (adjustable)
- Glowing auras on the item picture: white, blue, red, gold, with 1 to 4 stars

![Enchanted Langschwert, Kampfaxt, Kampfhammer and Langbogen: normal, +1, +2, +3, +4](images/enchant_auras.png)

*Normal, +1, +2, +3, +4 (last column: an alternative +4 style that was not used).*

<details><summary>All weapons</summary>

![All weapons: normal, +1, +2, +3](images/enchant_all_weapons.png)

</details>

### New game
- **Hero creation** – choose one of the 9 classes, roll attributes and skills (R = reroll) and spend 25 bonus points on attribute maximums (keys 1–8)

### Travel & exploration
- **Coach travel** (key H, or offered after a night at an inn) – a list of every town and dungeon you have visited
- **Minimap in immersive mode** – exits in red, ladder arrows up/down, walk-through fake walls in cyan
- **Attribute gain text** – "+5 STÄ" over the portraits (wish wells, potions)

### Items
- **Quick belt** (immersive mode) – 5 item slots per character; left click uses the item, right click chooses it
- **Spell scroll checkmark** – a check on scrolls someone in the party can still learn
- **Lockpick refunds** – lockpicks wasted on key-only locks come back
- **Item changes** (`assets\items`): all items weigh nothing, many items cannot break, and some item flags are changed
- Optional: auto-identify all items, light food, missing-text fixes

![Spell scrolls: normal and with checkmark](images/scroll_checkmarks.png)

*Spell scrolls without and with the checkmark (the mod uses the last column).*

### Atmosphere
- **Weather by season** on outdoor 2D maps – animated rain, snow and fog – ⚠️ *the weather still changes too often, will be fixed later*
- **Blue nights** – outdoors the black circle is replaced by a dark blue tint; dungeons keep the light circle with a soft edge
- **Silver interface** – frame, windows and buttons in silver instead of stone

| Rain (preview) | Snow (preview) |
|---|---|
| ![Rain](images/weather_rain.gif) | ![Snow](images/weather_snow.png) |

![Blue night (preview)](images/blue_night.png)

*Previews drawn on in-game screenshots while designing the effects; in the game they look very close to this.*

## Notes
- The mod adds its own items (enchanted weapon copies). Saves that contain them need the mod to load.
- The item changes in `assets\items` apply to every game started with the mod. Delete that folder if you do not want them.

Thanks to Pyrdacor for Ambermoon.net and its mod support.
