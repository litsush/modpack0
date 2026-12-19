# Mind Palace modpack

Minecraft 26.3 + Fabric, with Mind Palace (Locus blocks that open Obsidian notes), Flight Brake (creative flight stops when you let go of the movement keys), Fine Blocks (carve and build blocks out of tiny cells), Fabric API, Sodium, and Iris (shaders).
Mods auto-update every time you hit Play.

## Install (Prism Launcher)

1. In Prism: **Add Instance → Import**, and paste:
   ```
   https://github.com/litsush/modpack0/releases/latest/download/MindPalace-prism.zip
   ```
2. Hit **Play**. A small window downloads/updates the mods, then the game starts.
3. Set your Obsidian vault name in `config/mindpalace.properties` (created on first launch; defaults to `Main`).
   A Locus opens the note with its name *in your vault* — so you need the same notes for them to open.

## Shaders

Iris is included. Drop a shader pack zip (e.g. [Complementary Reimagined](https://modrinth.com/shader/complementary-reimagined)) into the instance's `shaderpacks` folder, then pick it under **Options → Video Settings → Shader Packs**.

## Tape Measure

Find the **Tape Measure** in Tools & Utilities or craft one with an iron ingot, string, and yellow dye in any arrangement.

Hold it in your main hand and left-click the first block. Aim at the second block to preview the distance between block centers and the X × Y × Z dimensions including both blocks. Left-click again to lock the result. A third click or switching items clears it. **M** also works while holding the tape.

## Fine Blocks

Craft a **Chisel** (iron ingot + stick, diagonal) or grab it from the Tools tab in creative.

- **Left-click** a block: carve away cells. Plain full blocks (stone, planks, logs, glass…) turn into fine blocks automatically.
- **Right-click** with a block in your **offhand**: add cells of that block against the face you click.
- **V**: switch between the 8×8×8 (default) and 16×16×16 grid.
- **B**: cycle brush size 1 → 2 → 4 cells.

Both keys can be rebound under **Options → Controls → Key Binds → Fine Blocks**.

**Saving designs (creative only):** middle-click a fine block, type a name, press Enter. You get it as a named item (when placed, the side that faced you turns to face you), and it's saved to your Fine Blocks creative tab and creative search in every world. Saving again under the same name replaces it.

Fine blocks render as normal terrain, so they work with Sodium and Iris shaders.

## Updating

Nothing to do — the pre-launch step syncs the mods from this repo each launch.
