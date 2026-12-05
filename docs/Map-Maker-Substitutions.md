# Put mod-pack items into a PTTR map

Place a small invisible marker in the **official PTTR level editor**. When someone plays with A Really Cool Mod Pack installed, the runtime replaces that marker with the assigned current weapon, supply or scenery object. You do not need the unreleased Forge Editor.

**[Get the pack](https://github.com/PDGGeezer/PTTR-Forge/releases)** · **[Download the assignment workbook](map-maker/PTTR_Map_Maker_Object_Registry.xlsx)** · **[Download the illustrated HTML guide](map-maker/PTTR_Map_Maker_Object_Guide.html)** · **[Weapons and controls](Features.md)**

The two numbers select an object; they are not a way to import arbitrary models. Use only an entry marked **Available** in your installed version. The manager's **Misc → Map-maker object IDs** viewer, workbook and guide use the same maintained catalogue. The numbers remain assigned to the same objects across updates.

## 1. Find the Texture Scale X/Y pair

For this example, choose **Mega Bomb: X 102, Y 103**. Read the full **Texture Scale X** and **Texture Scale Y** headings. Do not confuse them with the physical dimensions.

![Annotated assignment example showing Mega Bomb X 102 Y 103](images/01-catalogue-pair.png)

## 2. Create the invisible cube

In Edit Props, create an ordinary **Cube**. Turn **Collision Off** and select the **fully transparent** paint on the Translucent page. This cube should neither block the player nor show as ordinary scenery.

![Official editor: Collision unchecked and transparent paint selected](images/02-collision-transparent.png)

## 3. Set dimensions, then set the IDs

Set the cube's physical **Scale X, Scale Y and Scale Z to 0.2**. In the separate texture fields, enter **Texture Scale X 102** and **Texture Scale Y 103**. Use integers, not texture offsets, position values or dimensions as the IDs.

![Official editor: physical scale 0.2 on all axes and separate Texture Scale X 102 Y 103](images/03-dimensions-texture-scale.png)

## 4. Position, rotate and playtest

The marker position and rotation place the replacement. The result uses the object's **normal intended scale**, not the cube's tiny scale. The individual catalogue entry explains its pivot and any orientation correction.

Save the level and playtest with the Mod Pack loaded. Check the real object's bounds and make space around it. A ship needs much more room than its marker; boats need their hull and waterline clear of the quay. Keep explosive displays away from entrances and fragile demonstrations. Small labels on signs can show the pair without dominating the scene.

![Mega Bomb placed by the example marker](images/04-runtime-result.png)

You can pick up and move Mega with **E**. While carrying it, **E** places it unlit and remappable **F** places and lights its ten-second fuse. A running fuse never resets when moved. Shooting it can detonate it. The nickname **FPS Killer** is literal: its large blast can produce severe frame-time spikes.

## What support does the placement turn on?

Available objects initialise the services they need without selecting their global modifier or changing the player's saved choices. For example, a placed Chainsaw supplies its handling/fuel support; a placed Sniper Rifle uses the current rifle/cinematic services. You do not need to turn on global weapon distribution merely to use a few authored examples.

If the global modifier is also active, its normal distribution can coexist with explicit placements. Test your intended combination. Do not use overlapping marker cubes to ask for multiple objects at the same location.

Runtime substitution does **not** rewrite the saved level. Without the Mod Pack, a correctly invisible non-colliding marker creates nothing and remains harmless. Include the tested pack version and requirements in your Workshop description.

## Water is a different recipe

Do **not** use a 0.2 cube for water. Use a supported horizontal **Plane/Quad** or thin **native platform**, painted **Matte Dark Blue (material 2)**.

| Style | Texture Scale X | Texture Scale Y |
| --- | ---: | ---: |
| Pirate Cove sea water | 200 | 101 |
| Pool water | 200 | 102 |

For a native Plane/Quad, turn **Collision Off** and put the pair in Texture Scale X/Y. The native Quad lies in local XY, so a horizontal 10-by-10 example uses physical Scale **[10,10,1]** and Rotation **[90,0,0]** degrees. Its footprint may be any supported size; these dimensions are only an example.

For a native platform, paint its **TOP** Matte Dark Blue. Put **200 in Top texture scale** and **101 or 102 in Side texture scale**. Leave Bottom texture scale alone. A platform has no authored Collision Off switch. A supported platform is stationary and horizontal, with height 0.1-4 units and no more than 15% of its smaller footprint dimension.

The actual top polygon defines the water footprint, including supported simple L shapes. Coplanar same-style surfaces may touch or overlap—even substantially—to form one joined body. Sea and pool styles remain separate. The usual authored physical depth is four units. Unsupported, attached or ambiguous constructions keep their original surface, so check each map.

Place boats at the waterline and keep walkable dry access on the quay. Sea water can have seabed detail; pools keep their clean bottom. The catalogue does not automatically build a dock, rim or shore for you.

## Current available assignments

The water rows use their separate contract above. Other rows use the cube recipe unless the viewer says otherwise. This table reflects the catalogue supplied with this documentation; the installed viewer is authoritative for another release.

| Texture Scale X | Texture Scale Y | Object | Contract |
| ---: | ---: | --- | --- |
| 100 | 101 | Sniper Rifle | Transparent 0.2 cube |
| 100 | 102 | RPG | Transparent 0.2 cube |
| 100 | 103 | Flamethrower | Transparent 0.2 cube |
| 100 | 104 | Pulse Rifle | Transparent 0.2 cube |
| 100 | 105 | Ray Gun | Transparent 0.2 cube |
| 100 | 201 | Chainsaw | Transparent 0.2 cube |
| 100 | 203 | Hero Bat | Transparent 0.2 cube |
| 100 | 301 | Baseball | Transparent 0.2 cube |
| 100 | 302 | Football | Transparent 0.2 cube |
| 100 | 303 | Beach Ball | Transparent 0.2 cube |
| 100 | 401 | Magic Staff | Transparent 0.2 cube |
| 100 | 801 | Candy Cane | Transparent 0.2 cube |
| 101 | 101 | Plant Bomb | Transparent 0.2 cube |
| 102 | 101 | Doom Barrel | Transparent 0.2 cube |
| 102 | 102 | Powder Keg | Transparent 0.2 cube |
| 102 | 103 | Mega Bomb | Transparent 0.2 cube |
| 103 | 101 | Sniper ammunition crate | Transparent 0.2 cube |
| 103 | 102 | Fuel crate | Transparent 0.2 cube |
| 103 | 103 | Plasma ammo crate | Transparent 0.2 cube |
| 103 | 104 | RPG ammunition crate | Transparent 0.2 cube |
| 103 | 105 | Grenade crate | Transparent 0.2 cube |
| 103 | 106 | Mine supply | Transparent 0.2 cube |
| 200 | 101 | Targeted Pirate Cove Water | Blue water surface |
| 200 | 102 | Targeted Pool Water | Blue water surface |
| 300 | 101 | Procedural Willow Tree | Transparent 0.2 cube |
| 500 | 201 | Pirate Ship | Transparent 0.2 cube |
| 500 | 202 | Pirate Boat | Transparent 0.2 cube |
| 500 | 301 | Animated Disco Floor | Transparent 0.2 cube |
| 901 | 101 | The End | Transparent 0.2 cube |
| 901 | 102 | The Trickster | Transparent 0.2 cube |

The following catalogue names are reserved/unavailable and do not currently spawn: **Corkscrew, Severed Head, Beneath Hanger**. Unknown, retired, reserved or invalid pairs are not substituted. Never reuse a reserved ID for a different purpose.

## Object behavior to remember

- **Supplies:** aim and press **Interact (default E)**. Walking over them does not collect them. Grenades, mines, rifle ammunition, rockets, plasma and fuel share that control.
- **Sniper Rifle/TNT:** the dedicated placed rifle supports the Sniper Elite cinematic services. Supported shots into Mega TNT from at least 25 units can replay bullet flight; one explosion occurs at impact or skip. It is part of Sniper Elite, with no separate global cinematic toggle.
- **Ray Gun:** CUT and STUN stop at the first obstruction or three game units. It has no effect beyond that range.
- **Mines:** remappable **M** previews/places; **R** rotates and normal Drop/Store cancels. Mines do not require Weapon Slots.
- **Fire:** a placed Willow uses shared fire/char behavior. Combustible native furniture still depends on its modifier and supported material classification.
- **Texturize:** includes Bump Mapping and Grass while active; their saved manual choices return when it is Off. The flat grass base is distinct from upright tufts. Classification can be wrong and the effect can be demanding; preserve a sensible original color/material underneath it.

## Learn from the Pirate Harbour example

See the [Pirate Harbour example](Pirate-Harbour.md) for the named ZIP, local candidate status and installation instructions. It uses the ForgePirateHarbour level folder and is intended for play and editor browsing alongside this guide. The small themed signs identify examples; move a marker and playtest to understand its pivot and placement.

Do not assume every object shown in a concept image is a new catalogue entry: ordinary native editor props and geometry form the surrounding scene. The catalogue creates only its listed replacements. Read the example's own README for authorship and installation notes.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Nothing appears | Installed pack/version, Available status, exact integer pair, Cube primitive, transparent paint, Collision Off and 0.2 physical dimensions. |
| The cube is visible | Choose fully transparent paint, not a tinted translucent material; confirm the editor saved the choice. |
| Wrong scale/orientation | The marker does not scale the object. Check its catalogue pivot/rotation notes and test the actual model. |
| Water does not replace | Use its blue surface contract, horizontal stationary geometry and correct fields; do not use the general cube recipe. |
| Weapon appears but global modifier is Off | That is expected. Available explicit placements supply their own required support. |
| Feature is costly | Reduce visual combinations, lighting/shadows or scene complexity. Large explosions and preparation can remain demanding. |

The placement catalogue targets supported **single-player custom levels and official-editor playtests**. It does not qualify every map, interaction, VR or multiplayer. Your level and players' saved modifier choices are not rewritten by runtime substitution.
