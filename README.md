# Canyon Track Generator

A random track generator for the Maniaplanet Canyon map editor. It builds a complete track with start, checkpoints, finish and scenery, using only standard blocks.

Based on Map Constructor by domino54 (2015-07-12).
New version by Bergen3 using Claude (2026-12-28).

----- WORK IN PROGRESS ---

----- WEEKLY UPDATES -----

## Install

1. Download `MapConstructor Canyon.Script.txt`.
2. Put it in this folder:

   ```
   ManiaPlanet/Scripts/EditorPlugins/
   ```

3. Restart Maniaplanet if it is already running.

## Make a track

> **Warning:** making a track removes everything on the map you have open. Use a new map.

1. Open the Canyon map editor and create a new map.
2. Go to Plugins mode (**P**).
3. Click the MapConstructor Canyon script. An icon (**+!?**) appears at the top left.
4. Click the icon to open the generator. Drag the green title to move the window.
5. Choose a preset, for example **Standard**.
6. Click **Generate only** to make a track, or **Generate and play** to also drive it.

## Options

- **Presets:** Standard, Fast race, Mountain, Arena, Twisty, Caves and Surprise me.
- **New scenery:** keeps the road and makes new scenery around it.
- **Advanced mode:** track length (10 to 100 blocks), turns, hills, checkpoints, block types and scenery themes.

All options are described in [MapConstructor Canyon Notes.md](MapConstructor%20Canyon%20Notes.md).

## Problems

- **An old version starts:** restart Maniaplanet after you replace the file. The log shows the version, for example `MapConstructor Canyon v68 starts`.
- **Something else is wrong:** open an issue, with the version, the preset you used and a screenshot of the track or the log.

Comments, issues and ideas for changes are welcome.

Bergen3 / Suzuki (in-game)
