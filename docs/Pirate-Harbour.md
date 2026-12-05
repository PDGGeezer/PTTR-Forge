# Pirate Harbour example

**Level:** `ForgePirateHarbour`  
**Separate example ZIP:** `Pirate_Harbour_Mod_Pack_Showcase_0.67.3.zip`  
**Matching Mod Pack:** 0.67.3

A compact harbour for playing, editor browsing and learning the substitution catalogue. The setting combines a pirate ship, small boat, water, native harbour scenery and labelled mod-pack exhibits. This example was made with AI assistance and is not a competition submission.

The example ZIP is separate from the mod installation. **It is a local candidate until the named ZIP appears in the [published release assets](https://github.com/PDGGeezer/PTTR-Forge/releases).** A local copy may be supplied for review before publication; no separate public download is implied yet.

## Install and open

1. Install the matching Mod Pack, then close PTTR before copying the level.
2. Copy the complete `ForgePirateHarbour` folder into PTTR's `CreatedLevels` folder, normally under `%USERPROFILE%\AppData\LocalLow\South East Games\Paint The Town Red`.
3. Keep the structure `ForgePirateHarbour/ForgePirateHarbour.lev` and load the level through PTTR's custom-level/editor loading menu.
4. Make a separate working copy before changing the example.

## Browse the exhibits

Small wooden signs identify the weapons, supplies and scenery placements. Inspect their Texture Scale X/Y values in the official editor and compare them with the [illustrated substitution tutorial](Map-Maker-Substitutions.md). A ship uses its normal model bounds, so its tiny marker is not a reliable clearance guide.

Available explicit placements initialise their required support without turning on global item distribution or changing saved modifier preferences. The harbour includes native scenery as well as catalogue items; ordinary scenery does not become a new catalogue entry.

For atmosphere, try Texturize (which includes Bump Mapping and Grass), the separate Enhanced Lighting and Enhanced Shadows choices, Cubist Clouds and Combustible Props. They are optional and can reduce frame rate. See [Features and controls](Features.md) for compatibility and mode limits.

Pirate Cove water uses the shared reflection treatment in Public, including supported authored placements. Reflection rendering adds work; precise GPU cost has not been measured.

## Experiment safely

Supplies use **Interact (default E)**; mines use remappable **M**. Mega TNT uses **E** for unlit placement and **F** to place and light its fuse. Moving a lit bomb does not reset it. Its large blast can stall and damage exhibits, so restart after destructive experiments.

Water has a separate blue-surface contract; it does not use the general transparent 0.2-unit cube recipe. Follow the tutorial and workbook for the exact sea/pool assignments, shape support and placement notes.

This example targets supported single-player custom-level play and official-editor browsing. It does not add VR or multiplayer support. Check clearances, water boundaries and performance when adapting it to another map.
