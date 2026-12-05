# A Really Cool Mod Pack - changelog

## 0.67.3 — new weapons, map-maker substitutions and Pirate Harbour

This is the cumulative release summary since **0.31.1 / Hotfix 1**. Unpublished development candidates are collected here by feature. Version 0.67.3 is prepared for final testing before publication. Pirate Cove water includes shared reflections in Public. Reflections add rendering work; precise GPU cost has not been measured.

### New weapons and combat toys

- **Chainsaw:** a two-handed yellow saw with a moving chain, powered cutting, loaded engine sounds, separate idle and revved contact, retained tank/condition and shared fuel supplies. Alternate Weapon Mode turns the saw sideways. Actual blade contact matters; held chairs can shield their owner briefly before being cut apart.
- **Flamethrower:** travelling, cover-aware flames from the final nozzle position, dedicated fire/release audio, finite fuel and water extinguishing. Supported furniture, carried wooden weapons and trees can ignite through the shared combustion system.
- **Pulse Rifle:** a blue travelling-bolt weapon with AUTO/SEMI modes, a readable banked digital display, shared plasma cells and native-rifle-style enemy reactions. Bolts start at the current muzzle and end at their first contact. Practical enemy-hit range follows the native M4; distant native enemy activation still limits hits.
- **Ray Gun:** short-range continuous CUT and STUN modes, shared plasma cells, a banked digital display and charging percentage. Both modes stop at the first obstruction or **three game units**; there is no effect beyond that range. STUN emits individual rising, fading Zs.
- **Map-maker Sniper Rifle:** a dedicated bolt-action rifle with scope, ammunition support and the current shared Sniper Elite behavior. The ordinary global Sniper Elite modifier retains its M4-based presentation; the authored rifle uses the dedicated model.
- **Sniper Elite TNT cinematics are now Public:** supported sniper shots into Mega TNT from at least **25 units** use the same distance threshold as killing headshots. TNT detonates once at cinematic impact; skipping delivers that same explosion once. An authored rifle/TNT setup supplies its own required support without enabling global weapon distribution. No separate cinematic modifier is needed.
- **Candy Cane:** a seasonal melee weapon, held one quarter up its straight shaft. Refined grip, hand clearance and held highlighting keep it usable alongside the normal weapon controls.
- **Baseball Hero:** an enlarged bat with longer reach, stronger hits and fourfold durability, plus collectible stitched cube baseballs. Time a swing to redirect a moving ball. The bat can float in supported water.

### Put mod-pack objects directly into your maps

- Added a maintained **editor-to-runtime substitution catalogue**. Place a tiny invisible, non-colliding cube in the official PTTR editor and give it the catalogue's Texture Scale X/Y pair. The mod pack replaces it with the assigned object when the level loads.
- The shared list covers handheld weapons, ammunition/fuel/plasma, grenade and mine supplies, perk/explosive objects, native Magic Staff, Pirate Ship and Boat, a procedural Willow Tree, animated Disco Floor and dedicated water surfaces. Only entries marked Available spawn; reserved IDs are not promises of implemented content.
- Available placements initialise their own required support with the relevant global modifier Off. They use the current shared weapon/object factory, so updates improve placed items without map makers copying weapon implementations. Saved global choices are preserved.
- Added the searchable **Map-maker object IDs** viewer, illustrated HTML instructions, a matching Excel workbook, permanent ID reservations and per-object placement notes. Corrected duplicate trailing workbook rows and kept all views synchronized with the central catalogue.
- Dedicated **Pirate Cove and Pool Water** contracts use blue Plane/Quad or supported native-platform surfaces instead of tiny cubes. Coplanar same-style patches may touch or overlap to form irregular joined bodies, including supported L shapes. Uncertain geometry stays unchanged.
- Supported authored assets are prepared behind the loading screen, including the large pirate ship. This reduces visible late spawning; it does not promise shorter loading time.
- The separate **Pirate_Harbour_Mod_Pack_Showcase_0.67.3.zip** example is intended for browsing, playing and editing alongside the substitution guide. Its level folder is **ForgePirateHarbour**. Check the release assets for the supplied map; the example is separate from the mod-pack installation.

### Explosives, movement and improvised weapons

- **Doom Barrels** (formerly Explosive Barrels) and **Powder Kegs:** carry/place previews, rotation, qualified-floor checks, gunfire/fire/blast triggers and chain reactions. Existing selections migrate with the renamed barrel modifier. Fuel barrels leave burning fuel; powder kegs leave blast scorch.
- **Mega Bomb — aka FPS Killer:** a nine-stick TNT bundle with a large blast, smoke, travelling shockwave, ear ringing and water-blast effects. **E** places it unlit; **F** places it and lights its ten-second fuse. Moving a lit bomb preserves its remaining time. Gunfire can detonate it before or during the countdown. Large blasts can still cause severe stalls in crowded scenes.
- **Mines:** compact pressure-plate mines with resupply crates. Use remappable **M** to preview/place, **R** to rotate and normal Drop/Store to cancel. Mines no longer require the weapon bar. Invalid placement does not consume stock; placed mines arm after the owner moves away.
- **Arena Traps:** deploy the five native trap types with direct slot icons, green/red previews, rotation and cancellation. Traps activate during combat, can be damaged, compact their empty slots and do not grant player power for trap kills.
- **Power Legs:** faster sprint, stronger kicks, higher jumps, blue foot energy, rush sounds and peripheral blur. Remappable airborne **C** performs a height-scaled ground pound with its own cooldown and shockwave; ordinary landings do not damage nearby enemies. A deliberate slam briefly slows game time and audio after landing. Powered kicks can launch loose furniture, weapons, barrels and kegs.
- **Heads as Weapons:** appropriate close-range cutting weapons can detach usable heads. Kicks, guns and spears do not receive this easy-decapitation rule. Heads with enough of their structure remaining can be picked up, thrown, kicked and used in melee; all three attacks target twice normal punch damage. Reduced bounce, sensible weight, gradual voxel wear and a generic head inventory icon replace the earlier placeholder behavior.
- **Combustible Props:** supported predominantly wooden/fabric props, weapons and trees burn for roughly 30 gameplay seconds. Fire spreads through appropriate contacts, slowly hurts a burning weapon's holder, then chars the object; burnt wooden weapons break. Char has brown/black variation rather than a flat black wash. Rain extinguishes supported exposed fires.

### Water and environmental interactions

- **Pirate Cove water exits:** the underwater depth loop now fades smoothly on exit, and the shared wet-footstep/drip effects continue afterward as they do for swimming-pool water. Corrected shoreline/dock overlap handling without changing dry boat interiors or saved choices.
- Explicit sea/pool placements use the shared swimming, diving, underwater sound and splash systems. Supplies and weapons entering water use their appropriate entry sounds. Qualified swimming-pool lightning can affect eligible submerged NPCs within ten units in the same pool; other water styles retain their existing rules.
- Connected water patches share their surface behavior without overlapping internal seams. Sea and pool styles remain separate. Original source geometry and collider state return when the level or substitution support clears.
- Restored ocean sand/stone detail above shallow authored basin floors. Pool water keeps a clean bottom. Water detection remains conservative on unusual or ambiguous maps.
- Improved dry boat interiors, small-boat waterline placement and gentle rocking. Footballs, beach balls and the Hero bat float; floating balls follow the rendered wave surface with subtle drift and rotation.
- Gunfire, Pulse bolts, Ray CUT and an actively cutting chainsaw can puncture beach balls. Actual STUN and idle-saw contacts do not; ordinary kicks/blunt contacts keep their usual behavior. Football handling is unchanged.
- Corrected Public water depth/draw-order handling around posts. Pirate Cove water now uses the shared Public reflection treatment, including supported authored water placements. Reflection rendering adds work; precise GPU cost has not been measured.
- Corrected standalone daytime Cubist Clouds and its combination with Dynamic Weather. Weather variants retain their intended block-shaped skies, outdoor shelter and atmosphere transitions.
- Retired the obvious patterned heat-shimmer effect. Fixed orphan glowing/white effect blocks and refined flame/contact cleanup rather than leaving persistent effect artifacts behind.

### Surface detail, light and presentation

- Expanded **Texturize** with native face/context recognition and stronger supported wall, floor, ceiling, masonry, concrete, wood and metal finishes. Qualified furniture fabrics retain their original colors with surface texture; grain and fabric detail were refined to reduce striping and moving noise.
- Added contextual KFC exterior paving and interior treatments while preserving its established orange tiles. Saloon and official-prop wood use appropriate material handling. Ambiguous surfaces retain their original finish; Texturize cannot classify every map correctly.
- Texturize is now the normal **Visual** choice, replacing the older surface-detail entry. It includes Bump Mapping and Grass while active; their saved manual selections return when Texturize is Off. Bump can also be used on its own. Enhanced Lighting and Enhanced Shadows remain separate High-quality choices. The old Realism presets were removed.
- Restored full **High-quality Texturize** surfaces, supported assets and scene-exit restoration in Public. Approved exterior finishes, KFC concrete/interiors and qualified wood use the existing modern treatment. Character edge outlines remain disabled; wider face/room recognition and material coverage remain conservative and unfinished.
- Consolidated the older contact-shadow choice into **Enhanced Shadows**. It combines nearby contact grounding with stronger handling of existing authored shadows, without creating new lights or enabling shadows that a map maker disabled. Adaptive Ambient Shadows replaces the contact portion when combined with it.
- Restored the flat textured grass base, distinct from upright grass tufts, and refined supported City4 floor/ceiling coverage, cobblestone depth, wood-grain orientation and joint relief. Broader recognition stays conservative and incomplete.
- Corrected grass exposure qualification so supported outdoor ground receives its textured base and tufts while indoor, sheltered or uncertain ground keeps its native appearance. Texturize does not force grass onto indoor green surfaces.
- Visual effects, especially Texturize and shadows together, can be demanding. They add GPU work and are not performance optimisations. Character edge-outline reinforcement was removed.
- Improved held weapon proportions/grips, chainsaw sideways tilt and finger clearance, supply-crate wood grain, generic head thumbnails and readable energy displays. Fuel pickups share the supply presentation.

### Performance and preparation behind the scenes

- **Balanced Optimisation** is the main performance option. It retains verified idle/pathless primitive callback optimisation and adds suitable flat-artwork replacement, using matching runtime textures while preserving live scene lighting.
- Artwork replacement handles eligible thin, slightly separated layers, including suitable text/image constructions. Full detail returns where required. Use **Misc → Replace Artwork** to change it independently; existing explicit choices are preserved.
- Reduced repeated validation/read work in the flat-artwork path. Matched tests measured about 16-18% lower CPU cost for that processing path (roughly 0.22-0.27 ms/frame), with allocations unchanged. This is a scoped CPU saving, not a universal whole-game FPS boost; broader frame-time and tail results varied.
- Qualified caching and shared asset preparation reduce repeated lookups and duplicated loading work. Preparation is bounded and original map/collision data remains intact. Detailed artwork can still take time to prepare.
- Distant-detail culling, generated distant meshes, mesh consolidation and broader shadow/light experiments remain Dev work where benefits are not established. They are not silently enabled in Public Balanced.
- Large battles, complex lighting and mass-death/Mega Bomb stalls remain real limits. Balanced does not guarantee smooth frame rates on every Workshop map.

### Manager, desktop integration and updates

- Added distinct Windows application icons and improved branded manager presentation. Installer-managed desktop shortcuts keep stable targets; portable users can create a normal shortcut to the manager in its permanent extracted folder.
- Improved window resizing, wrapped bottom actions, full-tab scrolling, readable category controls and status text. Fixed corrupted separator characters and removed the redundant **Manage installed components** button; ordinary availability checkboxes and PTTR removal controls remain.
- Added remapping for new mod actions, including Throw Grenade, Time Control, Alternate Weapon Mode and Place Mine. Supply collection consistently uses **Interact (default E)**, prompts follow assigned controls and stacked counters disappear when stock is zero.
- Added optional **Auto update** and manual **Check for updates** controls. Automatic mode disables the manual check and checks while the manager is open. Downloaded releases require the publisher signature and exact package contents; choices are preserved, new choices start off, and verified helper/recovery paths support replacement and rollback.
- **Automatic updates remain unproven in production:** internal update/restart/rollback and recovery checks have passed, but real GitHub release-to-release delivery still needs a live rollout. Install the first updater-enabled release manually. Players do not create or supply signing keys.
- Updated the illustrated map-maker guide, searchable assignments, workbook, features reference and GitHub documentation. The pack remains independent of the unreleased Forge Editor.

### Fixes and compatibility refinements

- Restored the Public Input Remapping rows for **Alternative Weapon Mode** and **energy reload** on supported weapons. Default controls remain unchanged; the actions can be reassigned.
- Preserved the saved **Sharks** selection on startup instead of clearing it. This does not enable Sharks automatically; supported-water and game-mode requirements still apply.
- Fixed weapon-slot state after supported Beneath transitions, including the Trickster-death handoff that could leave Tab/wheel selection disabled. Native save reloads still do not restore the full added slot inventory.
- Improved queued VHS contacts, grenade fuses, separate rocket detonations and paused effect cleanup. Queued native injury responses resume correctly; VHS playback does not begin a Sniper cinematic.
- Weak Weapons can leave suitable glass, blade and candlestick fragments attached to the struck body part; embedded pieces fade after death. Blunt breakage and misses retain their usual behavior.
- Scope surroundings keep their opacity independently of the HUD setting. GIF recordings omit the added weapon bar; finish cameras suppress gameplay counters and held powered-weapon presentation.
- Fixed close-range Pulse contact, overly wide spread and extreme/reversed ragdoll responses. Retained the accepted native-rifle-style reaction while extending practical hit handling to match the native M4.
- Improved held chair shielding against chainsaw contact, burning-chair qualification, contact fire spread and rain extinguishing. Removed severed-head spike surfaces and placeholder basketball inventory behavior.
- Added conservative automatic correction for qualified exactly coplanar static faces and out-of-bounds protection for players and identified logic-linked enemies. Intended offsets and uncertain geometry are preserved.
- Existing choices, remapped controls and unrelated mods/user content remain protected during manager operations. Multiplayer stays vanilla; this release does not add VR or Arena support.

## 0.31.1 — Hotfix 1 (15 November 2026)

- Tagged enemies show a quick red fade in and out on tagging and every two seconds during VHS freeze. Their original appearance returns before queued hits play.
- Water modifier explanations now cover stacked layers, transparent overlays and tides animated with map logic, which can prevent correct detection or replacement.
- Added a permanent Features and Controls overview covering the full pack, including capabilities introduced in earlier releases.

- Water detection checks the complete platform thickness and dry player/enemy starts before replacing a blue surface. This prevents elevated blue building surfaces from flooding dry rooms on affected Workshop maps. Ambiguous surfaces retain their original geometry.
- Improved combat performance with **Enemies Can Kill Enemies**, including when fighting resumes after VHS freeze. Scripted-character protection is retained.
- VHS preserves sleeping physics objects through resume, avoiding an unnecessary wake-up of resting props.
- Frozen effect snapshots now contain only particles and their renderer, retaining their visible state without copying gameplay components.
- Quitting a modded custom level now allows PTTR's native level unload to finish before closing the game.
- Corrected the optional CPU wrapper's dependency range for the current custom-modifier runtime. Native multiplayer remains unchanged.

## 0.31.0

A public update since **0.29.6**, adding Football, RPG, Oil Lamps and VHS alongside expanded water gameplay, weather and weapon handling.

### New gameplay

- **Football:** kick, run into, pick up and throw a physical black-and-white cube football. Supports aimed lifts, curved shots, spin, rebounds and airborne contacts. NPC impacts deal at most 5% health damage per contact. Removed the prototype label. Teams, goals and scoring are not included.
- **RPG:** a two-handed launcher with a faceted body, brown rocket and shoulder section, larger grips and iron sights seated against the casing. Starts with three rockets; supplies provide more ammunition. Includes native orange pickup highlighting, firing, recoil, launch and flight sound, explosions, fire patches and empty-launcher melee. Native kicking remains available.
- **Oil Lamps:** Saloon Lanterns spill burning oil when thrown or broken, and melee hits can ignite enemies. Surface flames follow the burn patch and use the game's fire presentation. Cooling leaves a surface scar.
- **VHS:** camcorder sound and restrained handheld picture, VCR play/pause/stop symbols and elapsed tape time. Z freezes the world for ten seconds, with gradual release and a one-minute cooldown. Native hit responses queued during freeze resume with their weapon, injury and dismemberment behaviour. Tape use increases interference and vignetting; ten activations break freeze until repaired. One repair supply can appear on a suitably large level; small levels receive none.
- **Cubic Grenades:** cooked three-second fuse, separate stock display, scattered refill crates, dry blasts and underwater blast effects. Nearby explosions can damage and launch the player; RPG blasts have a stronger launch.
- **Swimming and water:** pool, lake and Pirate Cove styles with swimming, diving, air, underwater movement, safe shoreline exits and ambient water interactions on supported custom maps.
- **Beach Ball and Sharks:** a striped cubic beach ball with carry, throws, kicks, soft NPC reactions, puncture and deflation; sharks roam and pursue prey in sufficiently deep, clear water.
- **Beneath Weapon Pockets:** native equipped/pocketed weapon storage in supported single-player Scenarios and User Levels, as an alternative to the Weapon Slots bar.

### Weapons and controls

- **Mouse-wheel weapon switching:** wheel down or Tab selects the next collected weapon; wheel up selects the previous one. Sniper Elite scope zoom keeps wheel priority while aiming.
- Weapon Slots closes inventory gaps after dropping, throwing or breaking weapons. Breaking the held weapon selects the nearest remaining weapon to its left, wrapping when needed.
- Improved ammunition, durability and retained-weapon state across Beneath area transitions during a running session. Native save reloads still do not restore the full added inventory; broader location coverage remains limited.
- Fixed RPG ammunition collection while the launcher is dropped, re-pickup, held pickup outlines, post-fire look movement and kicking after launcher breakage.
- Improved held-item grips, sights, fire presentation, impact sounds and weapon contacts with the beach ball.
- Added distance-based splash sounds for weapons and grenades entering nearby water, underwater blast audio and a denser rising water plume with outward fading ripples bounded by the supported water area and static geometry.

### More atmosphere

- **Autumn Leaves:** improved falling leaves and earthy ground coverage, including terrain slopes, attached sides and ground treatment when Grass is disabled. Improved preparation before play starts.
- **Grass and Texturize:** shared irregular turf detail, matte ground relief and more consistent ground treatment. Grass blends with distance fog and remains compatible with Moss/Ivy.
- **Dynamic Weather:** smoother sky, fog, lighting, rain and storm transitions, with matching clouds and weather audio. Conditions change over active play; puddles appear and dry with the weather.
- **Lightning:** stronger forks, local strike effects, delayed thunder and varied near/distant audio. Recognized map-logic characters are protected from added lightning targeting.
- **Snow:** coverage on supported broadleaf, pine and palm foliage, preserving bark and undersides. Improved transitions and preparation before the player sees the scene.
- **Seabeds:** shore-following sand or mud beds, irregular patches, ripples and scattered stones beneath supported ocean/lake water. Corrected beds appearing near the surface or as above-water colour bands. Lake-bed appearance remains untested.
- Improved underwater tint, depth shading, sediment, bubbles, splashes and resurfacing effects, including composition with VHS.
- Improved swimming-pool tile relief and surface detail.

### Manager and usability

- **Apply all and Launch PTTR:** save selections across manager tabs, verify the installed state and launch the selected game in one action. Apply changes remains available separately.
- Promoted Football, Oil Lamps, RPG and VHS into the public Gameplay category. Developer-only freeze controls and the alternate smooth pool preview remain outside the Public UI.
- Sorted custom modifiers alphabetically and improved category organisation. Swimming Pool Water and Sharks appear under Visual & Environment.
- Retained full-width selection/hover highlights and hidden unavailable modifiers and empty tabs.
- Added separate **Mod HUD Opacity** control. Damage Bars remain independent of native HUD opacity; grenade ammunition is clearer above the powers display.
- Improved settings-preserving updates, installation verification and recoverable removal of changed pack-owned files, including removal after a game update.

### Fixes and refinements

- Fixed repeated VHS activation stability; scoped frozen world timing so engine/input timers continue normally. The tape counter starts after gameplay is ready.
- Freeze holds water animation, rain, snow, falling leaves and supported particle effects. Held explosion effects remain visible until release; native queued axe strikes retain their normal injury responses.
- Improved swimming against underwater walls, surfacing, dive momentum, shallow-water movement and collision-checked exits. Native solid walls and floors remain.
- Improved NPC water recovery, shore navigation and natural injury reactions. Drowning survivors can recover where supported routes exist.
- Improved shark clearance, shallow-water avoidance and recovery around floors, slopes and ocean waves.
- Corrected underwater footsteps, wet-footstep transitions and rain/snow reaching below the water surface.
- Fixed the sunset being obscured by ocean-bed presentation. Refined large-water detail with distance.
- Improved ball contacts, rebounds, puncture effects and the resting shape of a deflated beach ball.
- Reduced oversized indoor dust particles and improved preparation of terrain and tree treatments.
- Multiplayer stays vanilla. VR, Arena and compatibility with every map or third-party gameplay mod are not supported; see the README and full guide for mode limits.
