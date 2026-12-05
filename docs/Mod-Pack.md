# Weapons, mods and the Mod Pack

**A Really Cool Mod Pack** extends Paint the Town Red with new weapons, combat toys, visual styles, water and weather. Download the compiled Windows ZIP from [Releases](https://github.com/PDGGeezer/PTTR-Forge/releases); Forge Editor and Python are not required.

**[Full features and controls](Features.md)** · **[Put objects in a map](Map-Maker-Substitutions.md)** · **[Release changes](Release-Notes.md)**

## The new weapons

| Weapon | What to try |
| --- | --- |
| Chainsaw | Hold Attack for powered physical cutting; Left Alt changes orientation. Shared jerrycan fuel, retained tank and condition. Submerging the engine breaks it. |
| Flamethrower | Hold Attack to emit travelling flame. Cover and water stop it. It can ignite supported combustible props, carried wooden weapons and trees. |
| Pulse Rifle | Travelling blue bolts, AUTO/SEMI modes, readable digital display and shared plasma cells. R reloads. Enemy hit behavior follows the native M4's practical range. |
| Ray Gun | CUT or STUN within three game units, stopping at the first obstruction. R reloads plasma cells. It does nothing beyond its short range. |
| Sniper Rifle | The explicit map-maker placement uses a dedicated bolt-action model. Global Sniper Elite retains its M4 scope; both use the applicable shared services. |
| Candy Cane | A seasonal melee weapon with a quarter-shaft grip. |
| Hero Bat / baseballs | A larger, stronger bat and throwable stitched cube balls; time a swing to redirect a ball. |
| Severed heads | With Heads as Weapons, sufficiently intact detached heads can be picked up, thrown, kicked or used in melee. Appropriate close-range cutting weapons make detachment easier. |

Sniper Elite includes long-range killing-headshot and supported Mega TNT bullet-flight cinematics. The activation distance is at least 25 units. A TNT shot produces one explosion at impact, including when skipped. Explicit Sniper Rifle/TNT placements initialise their own support without global distribution.

## Other big additions

- **Doom Barrels, Powder Kegs and Mega Bomb:** carry/place explosive scenery. E places Mega unlit; F places and lights its 10-second fuse. Moving a lit Mega never resets its time. The large Mega blast can cause severe stalls—hence FPS Killer.
- **Mines and Arena Traps:** mines have their own remappable M placement; traps use directly visible deployable slots. Invalid placement/cancellation does not spend stock.
- **Power Legs:** powered kicks, faster sprint, higher jumps and an airborne C ground pound with a cooldown.
- **Combustible Props:** supported wooden/fabric items burn, spread fire through suitable contact and char; burning wooden weapons hurt their holder slowly and eventually break.
- **Targeted water:** map makers can place connected ocean/pool surfaces with swimming, underwater sound, splashes and floating objects.

## Make a map use the weapons

The [substitution tutorial](Map-Maker-Substitutions.md) explains transparent non-colliding 0.2-unit cubes and Texture Scale X/Y pairs. The catalogue includes weapons, supplies, explosives, ships/boats, Willow Tree, Disco Floor and separate water contracts. It uses the latest shared object factory, not a copied weapon script.

Open **Misc → Map-maker object IDs** in the manager or use the release's **MapMaker** folder. Only Available entries spawn. Explicit placements do not silently enable global distribution or change saved choices. The separate [Pirate Harbour example](Pirate-Harbour.md) is intended for browsing and editing alongside the guide.

## Visuals and performance

Texturize includes **Bump Mapping and Grass while active**. Their independently saved in-game selections return when Texturize is Off; they can also be selected on their own. The restored flat textured grass base is ground-surface detail, distinct from upright grass tufts. Both use outdoor exposure qualification; indoor, sheltered or uncertain ground retains its native appearance. Enhanced Lighting and Enhanced Shadows remain separate High-quality choices. Texturize and Bump use High internally, with no Realism presets. Supported KFC, wall, wood and cobblestone treatments do not mean complete map recognition: broader coverage remains conservative and unfinished. Texturize can choose an unsuitable finish and can substantially lower frame rate on complex maps. Original collision and saved map geometry remain unchanged. Extra material, shadow and reflection work can add GPU cost. Pirate Cove water uses the shared Public reflection treatment. Reflection rendering adds work; precise GPU cost has not been measured.

Balanced Optimisation targets verified idle primitive work and suitable flat artwork. **Misc → Replace Artwork** controls artwork conversion independently. Gains are map-dependent; preparation can take time. Unproven distant-mesh/culling experiments remain Dev options. Mega blasts and complex lighting can still stall.

Pirate Cove water exits smoothly fade the underwater loop and continue shared wet footsteps/drips, matching the existing pool-water exit lifecycle. Supported shoreline/dock transitions are handled without changing dry boat interiors or saved choices.

## Install, update and choose effects

1. Extract the complete release ZIP into a fresh permanent folder. Keep the manager beside `_internal`, `payload` and the included files.
2. Open the manager, check the PTTR folder, choose availability and apply changes. Use **Apply all and Launch PTTR** or launch through Steam afterward.
3. In PTTR, select the effects you want in its modifier tabs. Manager availability does not activate all effects.

The header has optional Auto update and a manual Check for updates, disabled while automatic mode is on. **Production GitHub auto updating remains unproven until its first real rollout.** Internal signature/update/restart/rollback and recovery checks have passed. Install the first updater-enabled version manually; players do not handle signing keys.

The pack is single-player with feature-specific mode support. Multiplayer stays vanilla; VR and Arena are not supported. Preserve the complete release and read its included README for compatibility and removal instructions.
