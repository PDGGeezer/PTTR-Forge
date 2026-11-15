# A Really Cool Mod Pack — Features and Controls

Gameplay, visual, weather and loading options for **Paint the Town Red** on Windows. This page covers the full collection, including features introduced in earlier packs such as the 0.29.6 test release. Each update's changes are listed separately in the changelog.

**[Download the Mod Pack](https://github.com/PDGGeezer/PTTR-Forge/releases)** · **[Report a bug](https://github.com/PDGGeezer/PTTR-Forge/issues/new)**

The pack works independently of the unreleased Forge Editor and Launcher. Extract the complete ZIP, run **A Really Cool Mod Manager.exe**, choose which options are available, apply them and launch PTTR. Select the effects you want in PTTR's modifier tabs. Availability checkboxes do not activate every effect automatically.

## Start with the kind of play you want

| Collection | Examples |
| --- | --- |
| Weapons and combat | Nine weapon slots, Sniper Elite, cinematic headshots, weapon wear options, enemy behaviour changes, bosses and Plant a Bomb |
| Movement and navigation | Third person, Free Flight, No Clip, Mini Map, fog of war and damage bars |
| Weather and scenery | Rain, snow, dynamic weather, lightning storms, cubist skies, grass, autumn ground, moss and ivy |
| Lighting and styles | Contact shadows, tile relief, glass, reflections, enhanced lighting, Brick/Matchstick/Cardboard worlds, Cel Shader and black and white |
| New ways to play | Football, cubic grenades, RPG, burning Oil Lamps and VHS time freeze |
| Water gameplay | Pool, lake and Pirate Cove water, swimming, diving, buoyant props, underwater effects, Beach Ball and Sharks |
| Optional support | Faster loading, Balanced Optimisation and compatible official modifiers in User Levels and Beneath |

## Useful controls

| Feature | Control |
| --- | --- |
| Weapon Slots | **Tab** or the **mouse wheel** cycles collected weapons; dropping/throwing releases the active weapon |
| Sniper Elite M4 | Hold **right mouse** to scope, use the **wheel** to zoom, and **Shift** to steady briefly; zoom takes priority over weapon-slot scrolling while scoped |
| VHS time freeze | **Z** starts a ten-second hold or resumes playback; gradual release and a one-minute cooldown follow |
| Cubic Grenades | Hold **middle mouse** to cook the three-second fuse, then release to throw; cooking does not increase throw power |
| RPG | Primary attack fires a loaded rocket; an empty launcher swings as a melee weapon; the normal kick control still kicks |
| Free Flight | Tap jump twice quickly; move and look to steer, jump rises and crouch descends |
| Swimming | Move and look to swim, **Space** rises, **C** dives; watch your air underwater |

The game's normal pickup, attack, kick and throw controls apply where appropriate. Read the modifier details below for conditions and restrictions.

## Loading and modifier support

- **Faster loading** reduces repeated prop lookups during supported level loading. The first modded launch may take longer while the loader prepares its cache.
- **Balanced Optimisation** is optional idle-primitive performance work. It does not automatically enable visual enhancements.
- **Official modifiers in User Levels / Beneath** expose compatible built-in choices in those menus while retaining their native effects.
- **Custom Gameplay and Visual support** adds the modifier collections below. PTTR shows the choices supported by the current mode.

## Gameplay modifiers

### Balanced Optimisation

Reduces unnecessary updates on verified idle, pathless primitives in single-player custom maps. Preserves scenery, damage, collisions and moving logic. This is the same feature as the manager performance option. Gains depend on the map; visual effects and Reduced Head Debris remain separate choices.

### Beneath Weapon Pockets

Use PTTR Beneath weapon storage in single-player scenarios and user levels: one equipped weapon and one pocketed weapon. Use the native Drop/Store Weapon control to pocket or swap. Ammo, condition, shields and throwing retain native handling. Replaces Weapon Slots; no large slot bar.

### Beneath Weapons

Places usable Beneath weapons on clear ground near where you start. Skips blocked spaces and edges. Your saved level stays unchanged.

### Cubic Grenades

Ten cubic grenades, separate from weapon slots. Hold middle mouse to start the three-second fuse; release to throw at fixed power. Cooking never charges a throw. The fuse pauses with the game and can explode in your hand; close blasts can kill the thrower. Red flashes and Plant Bomb warning audio signal expiry. Water slows the cube; underwater blasts throw up large translucent water chunks without grenade smoke. Dry smoke spreads in a randomized cloud. Four to twenty-four extra supply crates are scattered on checked reachable dry floors, depending on the enemy count. Each scattered supply adds five once, with a rotating crate, grenade symbol, label and pickup swirls. Grenade crates placed in Forge also add exactly three when approached, once per crate; up to 256 crates are supported per map. Place and edit the visible crate in Forge, then save a normal LEV. Without this modifier its transport marker is invisible and has no collision. Single player only; no multiplayer effects.

### Damage Bar

Shows health above enemies you hit. Fades away after 3 seconds, keeping the scene clear.

### Double Enemies

Duplicates enemies where nearby non-colliding, walkable space allows. Tries one-unit neighbours, then two units. Friends are excluded. More enemies can reduce frame rate.

### Enable Logic Collisions

Solid blocks moving along paths can knock enemies over. Rotating shapes and detailed meshes keep their usual handling.

### Enemies Can Kill Enemies

Allows NPC attacks to damage other NPCs. Characters referenced by recognized map logic, progression or linked-combat scripts are protected from this added damage. Native NPC logic-zone handling remains unchanged.

### Fight or Flight

Some wounded enemies retreat for a few seconds, then return to fighting. Friends do not flee.

### Football

Spawns one indestructible black-and-white cube football on clear ground near player start. It is basketball-sized but heavier, with box collisions, sliding, bounce, physical tumbles and a blue trail. Walk or run into it for a nudge, or use the normal PTTR kick for a stronger shot and kick sound. Approach and aim affect lift and curve; airborne shots spin and drop kicks are supported. You can also pick it up and throw it. Fast hits give NPCs a blunt, punch-like reaction. No teams, goals, scoring or Power Legs modifier.

### Free Flight

Press jump twice quickly to fly. Look and move to steer, jump rises and crouch descends. Touching a surface returns you to normal movement. Automatically catches a fall when no floor is below. Works independently; No Clip automatically enables Free Flight.

### Invincible

You take no health damage. Powers, enemies and weapon wear stay normal.

### No Clip

Automatically enables Free Flight. Fly through walls and objects. Move with your normal controls; Jump/Crouch moves up/down and Run moves faster. Turning it off returns you to your last clear position if needed. Single player only.

### Official Editor Modifiers

Modifier selection for playtesting inside the official PTTR level editor. Does not alter saved map files.

### Oil Lamps

Existing Saloon Lanterns spill burning oil when thrown or broken, and landed melee hits ignite enemies. Native durability and arena fire behavior. Oil burns for10 gameplay seconds; surface scars remain after cooling. Single player only.

### Plant a Bomb

Take the perk from a clear-start podium. Your successful hits have a 15% chance to plant a timed bomb on an eligible enemy.

### RPG

Faceted two-handed shoulder launcher with three starting rockets; reachable crates each supply three. Primary fires a loaded rocket and swings the empty launcher as a melee weapon; the native kick control still kicks. Half walking speed; interrupted reloads keep ammunition. Unguided first-contact blast and localized fire. Single player only.

### Sniper Elite

M4 scope: hold right mouse, use the wheel to zoom and Shift to steady for up to 3 seconds. Damage interrupts aiming. Killing headshots from at least 25 units get a brief cinematic. Drops an M4 with 30 rounds and scatters enough extra ammunition for one shot per enemy. Beneath starts in the Caves hangar. Single player only. May stack with Free Flight.

### The End Boss

Replaces the toughest enemy with The End. Attack during its smaller-form openings. Equal-health ties choose the enemy farthest from you. Friends are left alone; needs room.

### The Trickster

Replaces an enemy in the second-highest health tier with the native Trickster. Equal-health ties choose the farthest from you. Uniform-health maps use the farthest available enemy. Keeps map links; requires two ordinary hostiles. Scenarios and custom maps only.

### Unbreakable Weapons

Stops normal weapon wear. Ammo still runs out; scripted breaks and single-use items work as usual.

### VHS

VHS tape transport. Z toggles a 10-second selective hold, followed by a gradual half-second release and 60-second cooldown. Move through frozen world-space blood, pick up weapons, line up native melee contacts and throw items to their first pinned impact. Tagged enemies show a quick, softly fading red pulse when tagged and again every two seconds while time is held. The marker clears before queued impacts resume. Deferred responses play once on release. Each activation adds 10% interference and progressive edge vignetting, reaching 50%; after ten uses the camera breaks and cannot hold again. One spinning camera repair supply is placed near the start/exit midpoint only when a reachable supported dry position qualifies. Collect it to restore the camera. Escape suspends transport. Developer-only testing controls are not shown in the Public edition. Preferences live in pttr.custom.vhs.cfg; native map bytes are untouched. Single player only.

### Weak Weapons

A weapon breaks after a landed hit or fired shot. Missed swings do not use it up. Special or already unbreakable items keep their usual handling.

### Weapon Slots

Carry up to nine collected weapons. Tab or mouse wheel down selects the next occupied slot; wheel up selects the previous one. Remaining weapons slide left when a weapon leaves the inventory, with empty slots on the right. When the held weapon breaks, the nearest remaining weapon to its left is equipped automatically, wrapping to the last weapon if necessary. The list wraps. While aiming a Sniper Elite scope the wheel still controls zoom. Ammo and condition stay with each weapon. Dropping or throwing releases the active weapon. All collected slots, including enchanted weapons, carry between Beneath floors and areas during the current session; native saves retain their usual active weapons. Tab and the mouse wheel cycle slots; slots compact after a weapon breaks and another available weapon is selected.

## Visual and environment modifiers

### 3rd Person

Camera behind your full character. Moves inward near walls; falls back to first person in tight spaces or while sniping.

### Adaptive Ambient Shadows

Adds soft shading around nearby surfaces using a smaller effect buffer with extra samples near edges. Replaces Enhanced Contact Shadows and leaves the HUD sharp. Adds GPU work; it is not hardware ray tracing.

### Autumn Leaves

Colours identified official tree foliage in autumn shades, preserving bark. Square leaves are scattered below trees, with up to six fluttering leaves per nearby tree that settle on the ground. They detach from the lower edge of the coloured canopy. Falling stops outside nearby range; leaf counts are bounded. Unavailable with Brick World, Matchstick World or Cardboard World.

### Beach Ball

A bright striped cubic beach ball with strong kicks, a clear right-hand carry and a short melee swipe. Soft NPC contacts shove, rebound and start aggression while staying below five percent health damage. Sharp attacking or thrown blades can puncture the ball: it hisses, flies briefly and deflates to a floppy flattened shape. Held and loose blunt weapons can knock the ball. Floats and splashes in recognized water; spawns near the player and is enabled by default with Swimming Pool Water.

### Black and White

A black-and-white movie look for the world, props and enemies. Menus remain readable.

### Brick World

Colourful toy bricks with raised studs, scaled down on small props. Replaces original texture patterns and other material-world styles. Keeps normal collisions. Extra detail can lower frame rate.

### Bump Mapping

Adds pronounced surface depth to supported native brick, stone, concrete and wood textures. Preserves their colours, pattern alignment and geometry. Unrecognised surfaces keep their original appearance.

### Cardboard World

A cardboard diorama with varied paper panels, randomized tape, narrow beveled joins and corrugated cut edges. Text props stay readable. Replaces other material-world styles.

### Cel Shader

Flat colours and black ink outlines around scenery, props and corners. Replaces original texture patterns and other material-world styles. Keeps the original HUD. Can lower frame rate.

### Cubist Clouds

Adds slowly drifting block-shaped clouds and a square sun. Keeps the map's lighting and fog. Some custom sky setups retain their original sky. Other sky presets follow separately.

### Cubist Dusk

Orange and purple sky with warm low square sun. Replaces the other Cubist sky selections.

### Cubist Night

Dark sky, stars, dark cubist clouds and a chunky crescent moon. Replaces the other Cubist sky selections.

### Dynamic Weather

One weather controller randomly starts in clear, overcast, rain or storm conditions and chooses a different random state every 100-190 seconds of active play, retaining the original map lighting mood for the level. Rain and storm resources prepare during loading. Conditions blend without rebuilding the puddles. Cloud banks and the sky share the same smooth weather palette. A dry start has no puddles; they gradually appear over about 45 seconds after rain begins and dry over about 90 seconds after rain ends. Starting in rain or storm begins wet. Storm stages use the same seven recorded lightning and thunder sounds as the standalone storms; clear and rain-only stages do not schedule thunder. Replaces separate Rainy Day, Snow, Lightning Storm and Cubist sky selections; unrelated modifiers remain available.

### Enhanced Contact Shadows

Adds subtle grounding around furniture, feet and nearby surfaces using the gameÃƒÆ’Ã‚Â¢ÃƒÂ¢Ã¢â‚¬Å¡Ã‚Â¬ÃƒÂ¢Ã¢â‚¬Å¾Ã‚Â¢s supported ambient-occlusion camera effect. Does not change map lighting, colours or collisions. Availability depends on the active camera.

### Enhanced Glass

Adds restrained native reflections and glints to identified official glass. Invisible utility barriers remain untouched.

### Enhanced Lighting

Adds coloured shafts to qualifying spot lights, local light haze and sparse drifting dust. Keeps authored lighting; bounded nearby effects.

### Grass

Adds bounded grass tufts on qualified reachable outdoor green ground. Grass and Texturize share an irregular turf base with overlapping short grass strokes, rather than the general crack pattern. Native floor collisions remain unchanged. The matte relief base also follows the Autumn Leaves palette.

### Lightning Storm (Day)

Daytime storm atmosphere with the same rain, lightning and seven recorded thunder/crack sounds as Lightning Storm (Night). Close and medium strikes use their matching cracks; distant forks alternate between two recordings, and cloud flashes vary three thunder rolls after a few seconds. Uses the Effects volume and pauses with the game.

### Lightning Storm (Night)

Heavy outdoor rain beneath a dark, layered storm sky with chunky cubist clouds, a violet horizon and low steady ambient fill, with wind, rolling thunder, sharp cracks, distant forks and local patches of illuminated cloud. Thunder follows distant cloud flashes after a few seconds. Some bolts strike an exposed enemy with the native electric shock; the bright white core and white glow fade together without turning purple. Nearby strikes briefly light exposed outdoor surfaces with shadowed light, and make a stronger crack following the native Effects volume setting. Seven recorded cracks and thunder rolls are selected by distance, with varied distant rolls and complete natural tails. Existing rain sound is retained. Uses the Effects volume and pauses with the game. Single-player only.

### Map Fog of War

Adds Mini Map and reveals it as you explore, with fading edges towards undiscovered paths. Keeps explored areas for the current level.

### Matchstick World

Pale handcrafted matchstick panels, with narrow wood splints and shallow grooves. Replaces other material-world styles.

### Mini Map

A rotating, zoomed-out floor outline with start, exit and shop markers. Helps navigation without another full scene camera.

### Moss & Ivy

Adds irregular moss to identified outdoor ruins, paving, stone and lower tree bark, with sparse climbing growth.

### Rainy Day

Outdoor rain, wet visible surfaces, square splashes and stepped reflective puddles. Rainy Day and Lightning Storm prepare full-size puddles during loading, without a growth animation. Puddles reflect a local capture of the current surroundings and sky. Puddle colour fades smoothly to transparent at its edges. Physical roofs shelter surfaces; invisible surfaces and fully open camera-only rooms retain their original appearance. Rainy Day preserves the map lighting time; Lightning Storm adds its own dark atmosphere.

### Reduced Head Debris

FPS option: head explosions create fewer small physical fragments. Keeps the live head damage grid, damage and native death behaviour. Separate from, and stackable with, Balanced Optimisation. Removes some tiny debris; it does not improve graphics. Burst costs can fall without improving overall FPS. Single player only. Other body fragments keep native handling.

### Sharks

An official Pirate Cove shark spawns near the player in a sufficiently large, deep, clear recognized water region. Its checked body follows the actual basin floor, including shallow sections where it fits. Punches briefly turn it away before it returns. Near-surface fins leave a wake. A shark that stops in shallow water checks nearby clear routes to resume swimming. Living swimmers and NPCs are prey; floating beach balls are secondary targets. Single-player user levels and editor playtests only.

### Snow

Cubic snow falls on exposed surfaces. Recognized readable native broadleaf, pine and palm models receive white coverage on upward-facing foliage; original bark and foliage undersides keep their colours. Coverage follows the original model and does not add collision. Soft coverage transitions retain foliage beneath the snow. Snow also freezes the same qualified blue water sheets into offwhite ice with gradual traction for players and NPCs. Unsupported models retain their original appearance.

### Sparse Reflections

Experimental reflections traced through the visible scene at reduced resolution. Shiny surfaces can reflect nearby on-screen objects. Not hardware ray tracing; objects outside the view cannot be reflected. Adds GPU work. Single player only.

### Texturize

Adds stable surface detail to qualified walls, floors and masonry, with grass ground variation shared with Grass. Preserves collision and map files.

### Water - Lake

Gentle, slow ripples and reflections for lakes and sheltered water. Uses the same surface recognition and safe shoreline handling as Water - Pirate Cove; shared swimming, diving and wet effects. User levels and official-editor playtests only. Replaces Water - Pirate Cove. Water detection depends on how a map was built. Multiple stacked layers, transparent overlays, or tides animated manually with map logic may prevent a water surface from being detected or replaced correctly. Some authored layers may remain visible. Test the chosen water modifier on each map.

### Water - Pirate Cove

Fits the installed game's native animated water to qualified large blue cube tops, flat quads and four-corner platforms, including custom colours and stacked sheets. Large bodies retain half-unit cells near the player, reduce detail with distance and stop distant wave movement. Small pools retain their existing appearance. The map lighting and fog still tint the water. Thick cube sides and separate authored basin floors are retained; the water slab underside allows surfacing from below. Qualified water supports swimming and diving: Space rises, C descends. Air runs down underwater and restores above the surface. Entry/exit splashes, wet drips and footsteps are shared across water styles. Quiet idle laps play while floating; hands slow underwater. Review shore exits in each map. Concave shapes, more complex boundaries and uncertain surfaces stay unchanged. Inspect each pool and exit before relying on it. User levels and official-editor playtests only; never Scenarios, Beneath or multiplayer. Water detection depends on how a map was built. Multiple stacked layers, transparent overlays, or tides animated manually with map logic may prevent a water surface from being detected or replaced correctly. Some authored layers may remain visible. Test the chosen water modifier on each map.

### Water - Swimming Pools

Brighter blue water with small crossing ripples and broken reflections for pools, swimming and NPC/weapon water interactions. User levels and editor playtests only. Replaces other water presets. Water detection depends on how a map was built. Multiple stacked layers, transparent overlays, or tides animated manually with map logic may prevent a water surface from being detected or replaced correctly. Some authored layers may remain visible. Test the chosen water modifier on each map.

## Combining effects and compatibility

Choose one water preset and one material world. Weak Weapons and Unbreakable Weapons cannot combine. No Clip enables Free Flight; Map Fog of War enables Mini Map. Weather and sky options have their own exclusions, shown in PTTR. Extra visual detail and larger enemy counts can reduce performance.

Windows desktop **PTTR 1.3.4, r5682 / Steam build 15837486** is the supported build checked by the manager. Custom effects are for single player; multiplayer stays vanilla. Beneath offers a restricted selection. VR, Arena and every third-party combination are not supported. Water depends on suitable map surfaces and exits. Lake-bed appearance remains untested. Development-only and retired options are excluded from this page.

Map makers: list the **tested pack version** and **required modifiers** in the Workshop description. Ordinary saved map files are not rewritten by enabling the effects. Test water, shore exits and layered scenery on each map before recommending a preset.

For bugs, include the pack version, Workshop map link, active modifiers and reproduction steps. The ZIP includes installation, verification and removal instructions plus the full plain-text **GuideToMods.txt** reference.
