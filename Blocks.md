# Blocks

Every block in the game. Mining time is `hardness * 1.05 / tool speed / (1 + mining perk bonus)`, and "Unbreakable" blocks can't be mined. **Needs tier** is the tool tier needed to get a drop. Without it a block takes 2.5x as long and drops nothing. Blocks that want a pick take a further 3x as long without one.

[Building and Blocks](Building-and-Blocks) explains what they do in play. Blocks that can face different ways or switch on and off count once here.

## Block families

Most of the game's blocks are in these families, each with its own page.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Family | Blocks | What's in it |
|---|---|---|---|
| <a href="images/blocks/thornmere_panel.png"><img src="images/blocks/thornmere_panel.png" width="64" height="64" alt="Masonry"></a> | [Masonry](Blocks-Masonry) | 144 | Cut and carved stone, built differently on each world. |
| <a href="images/blocks/thornmere_cut4_stairs.png"><img src="images/blocks/thornmere_cut4_stairs.png" width="64" height="64" alt="Shaped Stone"></a> | [Shaped Stone](Blocks-Shaped-Stone) | 270 | Stairs, slabs and walls with real half-height collision. |
| <a href="images/blocks/thornmere2_planks.png"><img src="images/blocks/thornmere2_planks.png" width="64" height="64" alt="Woodwork"></a> | [Woodwork](Blocks-Woodwork) | 225 | Planks, doors, hatches, ladders, fences, gates, furniture and storage, in each world's two woods. |
| <a href="images/blocks/moonsilver_plating.png"><img src="images/blocks/moonsilver_plating.png" width="64" height="64" alt="Metalwork"></a> | [Metalwork](Blocks-Metalwork) | 168 | Plating, bars, catwalks, lanterns, chains, doors, strongboxes, Flux banks and anvils, in all 14 metals. |
| <a href="images/blocks/aetherreach_geode.png"><img src="images/blocks/aetherreach_geode.png" width="64" height="64" alt="Terrain"></a> | [Terrain](Blocks-Terrain) | 108 | Natural rock, gravel, clay, mud, fossils, geodes and mineral seams. |
| <a href="images/blocks/wild_37.png"><img src="images/blocks/wild_37.png" width="64" height="64" alt="Flora"></a> | [Flora](Blocks-Flora) | 75 | Wild plants, climbing vines and saplings. |
| <a href="images/blocks/crop_13.png"><img src="images/blocks/crop_13.png" width="64" height="64" alt="Farming"></a> | [Farming](Blocks-Farming) | 45 | Tilled soil and crops, which grow in stages and are harvested by clicking. |
| <a href="images/blocks/thornmere_sconce.png"><img src="images/blocks/thornmere_sconce.png" width="64" height="64" alt="Lights"></a> | [Lights](Blocks-Lights) | 45 | Braziers, hanging lamps, sconces, light panels and lamp posts. |
| <a href="images/blocks/thornmere_statue0.png"><img src="images/blocks/thornmere_statue0.png" width="64" height="64" alt="Home"></a> | [Home](Blocks-Home) | 126 | Beds, rugs, banners, tapestries, statues, urns, planters and pedestals, which all add comfort. |
| <a href="images/blocks/launch_pad.png"><img src="images/blocks/launch_pad.png" width="64" height="64" alt="Surfaces"></a> | [Surfaces](Blocks-Surfaces) | 49 | Roads, ice, belts, spring pads, fans, wards, spikes, telepads, lifts and other things that act on you. |
| <a href="images/blocks/aether_dynamo.png"><img src="images/blocks/aether_dynamo.png" width="64" height="64" alt="Machines"></a> | [Machines](Blocks-Machines) | 32 | Process machines, generators, conduits, wards, fonts and beacons. |
| <a href="images/blocks/dispenser.png"><img src="images/blocks/dispenser.png" width="64" height="64" alt="Logistics"></a> | [Logistics](Blocks-Logistics) | 10 | Chutes, sorters, collectors, drills and farm automation. |
| <a href="images/blocks/sensor_motion.png"><img src="images/blocks/sensor_motion.png" width="64" height="64" alt="Logic"></a> | [Logic](Blocks-Logic) | 21 | Signal Thread, switches, sensors, clocks and gates. |

## Natural and common blocks

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Block | Key | Hardness | Tool | Needs tier | Light | Drops | Traits (as an item) |
|---|---|---|---|---|---|---|---|---|
| <a href="images/blocks/bedrock.png"><img src="images/blocks/bedrock.png" width="64" height="64" alt="Abyssal Bedrock"></a> | Abyssal Bedrock | `bedrock` | Unbreakable | Pick | - | - | Abyssal Bedrock | None |
| <a href="images/blocks/water.png"><img src="images/blocks/water.png" width="64" height="64" alt="Water"></a> | Water | `water` | Unbreakable | Any | - | - | Nothing | - |
| <a href="images/blocks/lava.png"><img src="images/blocks/lava.png" width="64" height="64" alt="Molten Rock"></a> | Molten Rock | `lava` | Unbreakable | Any | - | 15 | Nothing | - |
| <a href="images/blocks/plasma.png"><img src="images/blocks/plasma.png" width="64" height="64" alt="Solar Plasma"></a> | Solar Plasma | `plasma` | Unbreakable | Any | - | 15 | Nothing | - |
| <a href="images/blocks/toxin.png"><img src="images/blocks/toxin.png" width="64" height="64" alt="Toxic Mire"></a> | Toxic Mire | `toxin` | Unbreakable | Any | - | 3 | Nothing | - |
| <a href="images/blocks/ice.png"><img src="images/blocks/ice.png" width="64" height="64" alt="Glacial Ice"></a> | Glacial Ice | `ice` | 0.6 | Pick | - | - | Glacial Ice | Void 1, Mass 1 |
| <a href="images/blocks/snow.png"><img src="images/blocks/snow.png" width="64" height="64" alt="Snowpack"></a> | Snowpack | `snow` | 0.4 | Shovel | - | - | Snowpack | Void 1 |
| <a href="images/blocks/cloud.png"><img src="images/blocks/cloud.png" width="64" height="64" alt="Condensed Cloud"></a> | Condensed Cloud | `cloud` | 0.3 | Shovel | - | - | Condensed Cloud | Aether 1 |
| <a href="images/blocks/glass.png"><img src="images/blocks/glass.png" width="64" height="64" alt="Vitrine"></a> | Vitrine | `glass` | 0.3 | Pick | - | - | Vitrine | Heat 1, Mass 1 |
| <a href="images/blocks/torch.png"><img src="images/blocks/torch.png" width="64" height="64" alt="Emberstick"></a> | Emberstick | `torch` | 0.05 | Any | - | 14 | Emberstick | Heat 2 |
| <a href="images/blocks/wright_panel.png"><img src="images/blocks/wright_panel.png" width="64" height="64" alt="Wright Panel"></a> | Wright Panel | `wright_panel` | Unbreakable | Pick | - | - | Wright Panel | None |
| <a href="images/blocks/wright_lamp.png"><img src="images/blocks/wright_lamp.png" width="64" height="64" alt="Wright Lumen"></a> | Wright Lumen | `wright_lamp` | 0.8 | Pick | - | 15 | Wright Lumen | Flux 2, Aether 2 |
| <a href="images/blocks/stasis_pod.png"><img src="images/blocks/stasis_pod.png" width="64" height="64" alt="Stasis Pod"></a> | Stasis Pod | `stasis_pod` | Unbreakable | Any | - | 13 | Nothing | - |

## Machines and network blocks

Fuller descriptions are in [Machines and Power](Machines-and-Power), [Lattice Storage](Lattice-Storage) and [Magic and Spells](Magic-and-Spells).

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Block | Key | Hardness | Tool | Needs tier | Light | Drops | Traits (as an item) |
|---|---|---|---|---|---|---|---|---|
| <a href="images/blocks/crate.png"><img src="images/blocks/crate.png" width="64" height="64" alt="Stowage Crate"></a> | Stowage Crate | `crate` | 1.2 | Axe | - | - | Stowage Crate | Growth 3, Mass 2 |
| <a href="images/blocks/bedroll.png"><img src="images/blocks/bedroll.png" width="64" height="64" alt="Bedroll"></a> | Bedroll | `bedroll` | 0.5 | Any | - | - | Bedroll | Growth 3 |
| <a href="images/blocks/crucible.png"><img src="images/blocks/crucible.png" width="64" height="64" alt="Resonance Crucible"></a> | Resonance Crucible | `crucible` | 2 | Pick | - | 6 | Resonance Crucible | Heat 3, Mass 3 |
| <a href="images/blocks/kiln.png"><img src="images/blocks/kiln.png" width="64" height="64" alt="Clay Kiln"></a> | Clay Kiln | `kiln` | 1.5 | Pick | - | 4 | Clay Kiln | Heat 2, Mass 3 |
| <a href="images/blocks/generator.png"><img src="images/blocks/generator.png" width="64" height="64" alt="Combustion Dynamo"></a> | Combustion Dynamo | `generator` | 2.5 | Pick | 1 | 5 | Combustion Dynamo | Heat 2, Flux 3, Mass 3 |
| <a href="images/blocks/solar.png"><img src="images/blocks/solar.png" width="64" height="64" alt="Helio Panel"></a> | Helio Panel | `solar` | 2 | Pick | 1 | - | Helio Panel | Heat 1, Flux 3, Mass 1 |
| <a href="images/blocks/battery.png"><img src="images/blocks/battery.png" width="64" height="64" alt="Flux Cell Bank"></a> | Flux Cell Bank | `battery` | 2.5 | Pick | 1 | 3 | Flux Cell Bank | Flux 5, Mass 2 |
| <a href="images/blocks/flux_cable.png"><img src="images/blocks/flux_cable.png" width="64" height="64" alt="Flux Conduit"></a> | Flux Conduit | `flux_cable` | 0.5 | Pick | - | - | Flux Conduit | Flux 2 |
| <a href="images/blocks/smelter.png"><img src="images/blocks/smelter.png" width="64" height="64" alt="Arc Smelter"></a> | Arc Smelter | `smelter` | 2.5 | Pick | 1 | 4 | Arc Smelter | Heat 4, Flux 3, Mass 3 |
| <a href="images/blocks/pulverizer.png"><img src="images/blocks/pulverizer.png" width="64" height="64" alt="Grindstone Array"></a> | Grindstone Array | `pulverizer` | 2.5 | Pick | 1 | - | Grindstone Array | Flux 3, Mass 5 |
| <a href="images/blocks/alloy_press.png"><img src="images/blocks/alloy_press.png" width="64" height="64" alt="Alloy Press"></a> | Alloy Press | `alloy_press` | 2.5 | Pick | 1 | - | Alloy Press | Heat 3, Flux 3, Mass 4 |
| <a href="images/blocks/auto_crucible.png"><img src="images/blocks/auto_crucible.png" width="64" height="64" alt="Autocrucible"></a> | Autocrucible | `auto_crucible` | 3 | Pick | 2 | 6 | Autocrucible | Heat 3, Flux 5, Mass 4 |
| <a href="images/blocks/fabricator.png"><img src="images/blocks/fabricator.png" width="64" height="64" alt="Lattice Fabricator"></a> | Lattice Fabricator | `fabricator` | 3 | Pick | 2 | 4 | Lattice Fabricator | Flux 6, Aether 2, Mass 3 |
| <a href="images/blocks/reactor.png"><img src="images/blocks/reactor.png" width="64" height="64" alt="Tidal Reactor"></a> | Tidal Reactor | `reactor` | 5 | Pick | 4 | 10 | Tidal Reactor | Heat 8, Flux 12, Mass 6 |
| <a href="images/blocks/lattice_cable.png"><img src="images/blocks/lattice_cable.png" width="64" height="64" alt="Lattice Thread"></a> | Lattice Thread | `lattice_cable` | 0.5 | Pick | - | - | Lattice Thread | Flux 2, Aether 2 |
| <a href="images/blocks/lattice_core.png"><img src="images/blocks/lattice_core.png" width="64" height="64" alt="Lattice Core"></a> | Lattice Core | `lattice_core` | 3 | Pick | 2 | 9 | Lattice Core | Flux 6, Aether 6, Mass 2 |
| <a href="images/blocks/lattice_drive.png"><img src="images/blocks/lattice_drive.png" width="64" height="64" alt="Lattice Drive"></a> | Lattice Drive | `lattice_drive` | 2.5 | Pick | 2 | 4 | Lattice Drive | Flux 3, Aether 3, Mass 2 |
| <a href="images/blocks/lattice_terminal.png"><img src="images/blocks/lattice_terminal.png" width="64" height="64" alt="Lattice Terminal"></a> | Lattice Terminal | `lattice_terminal` | 2 | Pick | 2 | 6 | Lattice Terminal | Flux 3, Aether 3 |
| <a href="images/blocks/lattice_import.png"><img src="images/blocks/lattice_import.png" width="64" height="64" alt="Lattice Intake"></a> | Lattice Intake | `lattice_import` | 2 | Pick | 2 | 3 | Lattice Intake | Flux 2, Aether 2 |
| <a href="images/blocks/lattice_export.png"><img src="images/blocks/lattice_export.png" width="64" height="64" alt="Lattice Outlet"></a> | Lattice Outlet | `lattice_export` | 2 | Pick | 2 | 3 | Lattice Outlet | Flux 2, Aether 2 |
| <a href="images/blocks/aether_well.png"><img src="images/blocks/aether_well.png" width="64" height="64" alt="Aether Well"></a> | Aether Well | `aether_well` | 2.5 | Pick | 1 | 10 | Aether Well | Aether 6, Mass 2 |
| <a href="images/blocks/aether_pylon.png"><img src="images/blocks/aether_pylon.png" width="64" height="64" alt="Aether Pylon"></a> | Aether Pylon | `aether_pylon` | 2 | Pick | 1 | 12 | Aether Pylon | Aether 4, Mass 1 |
| <a href="images/blocks/inscriber.png"><img src="images/blocks/inscriber.png" width="64" height="64" alt="Inscription Table"></a> | Inscription Table | `inscriber` | 2 | Axe | - | 4 | Inscription Table | Growth 2, Aether 4 |
| <a href="images/blocks/waygate.png"><img src="images/blocks/waygate.png" width="64" height="64" alt="Waygate"></a> | Waygate | `waygate` | 4 | Pick | 2 | 12 | Waygate | Flux 8, Aether 8, Mass 4 |
| <a href="images/blocks/boss_altar.png"><img src="images/blocks/boss_altar.png" width="64" height="64" alt="Challenge Altar"></a> | Challenge Altar | `boss_altar` | Unbreakable | Pick | - | 11 | Challenge Altar | - |

## Ores

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Block | Key | Hardness | Tool | Needs tier | Light | Drops | Traits (as an item) |
|---|---|---|---|---|---|---|---|---|
| <a href="images/blocks/ore_copper.png"><img src="images/blocks/ore_copper.png" width="64" height="64" alt="Copper Vein"></a> | Copper Vein | `ore_copper` | 2.2 | Pick | 1 | - | Raw Copper | Flux 3, Mass 3 |
| <a href="images/blocks/ore_tin.png"><img src="images/blocks/ore_tin.png" width="64" height="64" alt="Tin Vein"></a> | Tin Vein | `ore_tin` | 2.2 | Pick | 1 | - | Raw Tin | Aether 1, Mass 3 |
| <a href="images/blocks/ore_iron.png"><img src="images/blocks/ore_iron.png" width="64" height="64" alt="Iron Vein"></a> | Iron Vein | `ore_iron` | 2.9 | Pick | 2 | - | Raw Iron | Heat 1, Mass 5 |
| <a href="images/blocks/ore_lumenite.png"><img src="images/blocks/ore_lumenite.png" width="64" height="64" alt="Lumenite Vein"></a> | Lumenite Vein | `ore_lumenite` | 3.6 | Pick | 3 | 5 | Raw Lumenite | Flux 3, Aether 3, Mass 3 |
| <a href="images/blocks/ore_emberite.png"><img src="images/blocks/ore_emberite.png" width="64" height="64" alt="Emberite Vein"></a> | Emberite Vein | `ore_emberite` | 3.6 | Pick | 3 | 5 | Raw Emberite | Heat 6, Mass 4 |
| <a href="images/blocks/ore_rimesilver.png"><img src="images/blocks/ore_rimesilver.png" width="64" height="64" alt="Rimesilver Vein"></a> | Rimesilver Vein | `ore_rimesilver` | 4.3 | Pick | 4 | 5 | Raw Rimesilver | Flux 3, Void 2, Mass 4 |
| <a href="images/blocks/ore_verdantine.png"><img src="images/blocks/ore_verdantine.png" width="64" height="64" alt="Verdantine Vein"></a> | Verdantine Vein | `ore_verdantine` | 4.3 | Pick | 4 | 5 | Raw Verdantine | Growth 6, Mass 4 |
| <a href="images/blocks/ore_moonsilver.png"><img src="images/blocks/ore_moonsilver.png" width="64" height="64" alt="Moonsilver Vein"></a> | Moonsilver Vein | `ore_moonsilver` | 5 | Pick | 5 | 5 | Raw Moonsilver | Aether 6, Mass 4 |
| <a href="images/blocks/ore_zephyrite.png"><img src="images/blocks/ore_zephyrite.png" width="64" height="64" alt="Zephyrite Vein"></a> | Zephyrite Vein | `ore_zephyrite` | 5 | Pick | 5 | 5 | Raw Zephyrite | Flux 5, Aether 3, Mass 2 |
| <a href="images/blocks/ore_nullite.png"><img src="images/blocks/ore_nullite.png" width="64" height="64" alt="Nullite Vein"></a> | Nullite Vein | `ore_nullite` | 5.7 | Pick | 6 | 5 | Raw Nullite | Void 8, Mass 5 |
| <a href="images/blocks/ore_starcore.png"><img src="images/blocks/ore_starcore.png" width="64" height="64" alt="Starcore Vein"></a> | Starcore Vein | `ore_starcore` | 6.4 | Pick | 7 | 5 | Raw Starcore | Heat 6, Flux 4, Aether 4, Mass 5 |
| <a href="images/blocks/ore_coalstone.png"><img src="images/blocks/ore_coalstone.png" width="64" height="64" alt="Coalstone Vein"></a> | Coalstone Vein | `ore_coalstone` | 1.5 | Pick | - | - | 1 to 2 Coalstone | Heat 3, Mass 1 |
| <a href="images/blocks/ore_quartzine.png"><img src="images/blocks/ore_quartzine.png" width="64" height="64" alt="Quartzine Vein"></a> | Quartzine Vein | `ore_quartzine` | 2.2 | Pick | 1 | - | 1 to 2 Quartzine | Flux 1, Aether 2, Mass 1 |
| <a href="images/blocks/ore_aethercite.png"><img src="images/blocks/ore_aethercite.png" width="64" height="64" alt="Aethercite Vein"></a> | Aethercite Vein | `ore_aethercite` | 2.9 | Pick | 2 | 5 | 1 to 2 Aethercite | Aether 5 |
| <a href="images/blocks/ore_sunstone.png"><img src="images/blocks/ore_sunstone.png" width="64" height="64" alt="Sunstone Vein"></a> | Sunstone Vein | `ore_sunstone` | 3.6 | Pick | 3 | 5 | 1 to 2 Sunstone | Heat 5, Aether 2 |
| <a href="images/blocks/ore_frostgem.png"><img src="images/blocks/ore_frostgem.png" width="64" height="64" alt="Frostgem Vein"></a> | Frostgem Vein | `ore_frostgem` | 3.6 | Pick | 3 | 5 | 1 to 2 Frostgem | Void 3, Aether 2 |
| <a href="images/blocks/ore_sporepearl.png"><img src="images/blocks/ore_sporepearl.png" width="64" height="64" alt="Sporepearl Vein"></a> | Sporepearl Vein | `ore_sporepearl` | 3.6 | Pick | 3 | 5 | 1 to 2 Sporepearl | Growth 6 |
| <a href="images/blocks/ore_lunarite.png"><img src="images/blocks/ore_lunarite.png" width="64" height="64" alt="Lunarite Vein"></a> | Lunarite Vein | `ore_lunarite` | 4.3 | Pick | 4 | 5 | 1 to 2 Lunarite | Void 1, Aether 7 |
| <a href="images/blocks/ore_skycore.png"><img src="images/blocks/ore_skycore.png" width="64" height="64" alt="Skycore Vein"></a> | Skycore Vein | `ore_skycore` | 5 | Pick | 5 | 5 | 1 to 2 Skycore | Flux 7, Aether 2 |
| <a href="images/blocks/ore_riftshard.png"><img src="images/blocks/ore_riftshard.png" width="64" height="64" alt="Riftshard Vein"></a> | Riftshard Vein | `ore_riftshard` | 5.7 | Pick | 6 | 5 | 1 to 2 Riftshard | Void 10 |

## Metal blocks

Assembled by hand from nine ingots.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Block | Key | Hardness | Tool | Needs tier | Light | Drops | Traits (as an item) |
|---|---|---|---|---|---|---|---|---|
| <a href="images/blocks/block_copper.png"><img src="images/blocks/block_copper.png" width="64" height="64" alt="Copper Block"></a> | Copper Block | `block_copper` | 4 | Pick | 1 | - | Copper Block | Flux 12, Mass 8 |
| <a href="images/blocks/block_tin.png"><img src="images/blocks/block_tin.png" width="64" height="64" alt="Tin Block"></a> | Tin Block | `block_tin` | 4 | Pick | 1 | - | Tin Block | Aether 4, Mass 8 |
| <a href="images/blocks/block_iron.png"><img src="images/blocks/block_iron.png" width="64" height="64" alt="Iron Block"></a> | Iron Block | `block_iron` | 5 | Pick | 2 | - | Iron Block | Heat 4, Mass 16 |
| <a href="images/blocks/block_lumenite.png"><img src="images/blocks/block_lumenite.png" width="64" height="64" alt="Lumenite Block"></a> | Lumenite Block | `block_lumenite` | 6 | Pick | 3 | - | Lumenite Block | Flux 12, Aether 12, Mass 8 |
| <a href="images/blocks/block_emberite.png"><img src="images/blocks/block_emberite.png" width="64" height="64" alt="Emberite Block"></a> | Emberite Block | `block_emberite` | 6 | Pick | 3 | - | Emberite Block | Heat 24, Mass 12 |
| <a href="images/blocks/block_rimesilver.png"><img src="images/blocks/block_rimesilver.png" width="64" height="64" alt="Rimesilver Block"></a> | Rimesilver Block | `block_rimesilver` | 7 | Pick | 4 | - | Rimesilver Block | Flux 12, Void 8, Mass 12 |
| <a href="images/blocks/block_verdantine.png"><img src="images/blocks/block_verdantine.png" width="64" height="64" alt="Verdantine Block"></a> | Verdantine Block | `block_verdantine` | 7 | Pick | 4 | - | Verdantine Block | Growth 24, Mass 12 |
| <a href="images/blocks/block_moonsilver.png"><img src="images/blocks/block_moonsilver.png" width="64" height="64" alt="Moonsilver Block"></a> | Moonsilver Block | `block_moonsilver` | 8 | Pick | 5 | - | Moonsilver Block | Aether 24, Mass 12 |
| <a href="images/blocks/block_zephyrite.png"><img src="images/blocks/block_zephyrite.png" width="64" height="64" alt="Zephyrite Block"></a> | Zephyrite Block | `block_zephyrite` | 8 | Pick | 5 | - | Zephyrite Block | Flux 20, Aether 12, Mass 4 |
| <a href="images/blocks/block_nullite.png"><img src="images/blocks/block_nullite.png" width="64" height="64" alt="Nullite Block"></a> | Nullite Block | `block_nullite` | 9 | Pick | 6 | - | Nullite Block | Void 32, Mass 16 |
| <a href="images/blocks/block_starcore.png"><img src="images/blocks/block_starcore.png" width="64" height="64" alt="Starcore Block"></a> | Starcore Block | `block_starcore` | 10 | Pick | 7 | - | Starcore Block | Heat 24, Flux 16, Aether 16, Mass 16 |
| <a href="images/blocks/block_bronze.png"><img src="images/blocks/block_bronze.png" width="64" height="64" alt="Bronze Block"></a> | Bronze Block | `block_bronze` | 5 | Pick | 2 | - | Bronze Block | Flux 8, Mass 12 |
| <a href="images/blocks/block_fluxsteel.png"><img src="images/blocks/block_fluxsteel.png" width="64" height="64" alt="Fluxsteel Block"></a> | Fluxsteel Block | `block_fluxsteel` | 6 | Pick | 3 | - | Fluxsteel Block | Flux 24, Mass 20 |
| <a href="images/blocks/block_aethersteel.png"><img src="images/blocks/block_aethersteel.png" width="64" height="64" alt="Aethersteel Block"></a> | Aethersteel Block | `block_aethersteel` | 8 | Pick | 5 | - | Aethersteel Block | Aether 24, Mass 20 |

## World palettes

Each story world has its own set of 17 building and terrain blocks.

### Aurelle

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Block | Key | Hardness | Tool | Needs tier | Light | Drops | Traits (as an item) |
|---|---|---|---|---|---|---|---|---|
| <a href="images/blocks/aurelle_stone.png"><img src="images/blocks/aurelle_stone.png" width="64" height="64" alt="Slatestone"></a> | Slatestone | `aurelle_stone` | 1.5 | Pick | - | - | Broken Slatestone | Mass 2 |
| <a href="images/blocks/aurelle_cobble.png"><img src="images/blocks/aurelle_cobble.png" width="64" height="64" alt="Broken Slatestone"></a> | Broken Slatestone | `aurelle_cobble` | 1.5 | Pick | - | - | Broken Slatestone | Mass 2 |
| <a href="images/blocks/aurelle_bricks.png"><img src="images/blocks/aurelle_bricks.png" width="64" height="64" alt="Slatestone Bricks"></a> | Slatestone Bricks | `aurelle_bricks` | 2 | Pick | - | - | Slatestone Bricks | Mass 2 |
| <a href="images/blocks/aurelle_polished.png"><img src="images/blocks/aurelle_polished.png" width="64" height="64" alt="Polished Slatestone"></a> | Polished Slatestone | `aurelle_polished` | 2 | Pick | - | - | Polished Slatestone | Mass 2 |
| <a href="images/blocks/aurelle_lamp.png"><img src="images/blocks/aurelle_lamp.png" width="64" height="64" alt="Slatestone Lumen"></a> | Slatestone Lumen | `aurelle_lamp` | 1 | Pick | - | 15 | Slatestone Lumen | Flux 1, Aether 1, Mass 1 |
| <a href="images/blocks/aurelle_soil.png"><img src="images/blocks/aurelle_soil.png" width="64" height="64" alt="Loam"></a> | Loam | `aurelle_soil` | 0.6 | Shovel | - | - | Loam | Growth 1, Mass 1 |
| <a href="images/blocks/aurelle_surface.png"><img src="images/blocks/aurelle_surface.png" width="64" height="64" alt="Verdant Turf"></a> | Verdant Turf | `aurelle_surface` | 0.7 | Shovel | - | - | Loam | Growth 2, Mass 1 |
| <a href="images/blocks/aurelle_sand.png"><img src="images/blocks/aurelle_sand.png" width="64" height="64" alt="Goldsand"></a> | Goldsand | `aurelle_sand` | 0.5 | Shovel | - | - | Goldsand | Heat 1, Mass 1 |
| <a href="images/blocks/aurelle_log.png"><img src="images/blocks/aurelle_log.png" width="64" height="64" alt="Amberwood Log"></a> | Amberwood Log | `aurelle_log` | 1.2 | Axe | - | - | Amberwood Log | Growth 2, Mass 1 |
| <a href="images/blocks/aurelle_planks.png"><img src="images/blocks/aurelle_planks.png" width="64" height="64" alt="Amberwood Planks"></a> | Amberwood Planks | `aurelle_planks` | 1 | Axe | - | - | Amberwood Planks | Growth 1, Mass 1 |
| <a href="images/blocks/aurelle_leaves.png"><img src="images/blocks/aurelle_leaves.png" width="64" height="64" alt="Amberwood Leaves"></a> | Amberwood Leaves | `aurelle_leaves` | 0.2 | Any | - | - | Amberwood Leaves | Growth 1 |
| <a href="images/blocks/aurelle_log2.png"><img src="images/blocks/aurelle_log2.png" width="64" height="64" alt="Teal Pine Log"></a> | Teal Pine Log | `aurelle_log2` | 1.2 | Axe | - | - | Teal Pine Log | Growth 2, Mass 1 |
| <a href="images/blocks/aurelle_leaves2.png"><img src="images/blocks/aurelle_leaves2.png" width="64" height="64" alt="Teal Pine Leaves"></a> | Teal Pine Leaves | `aurelle_leaves2` | 0.2 | Any | - | - | Teal Pine Leaves | Growth 1 |
| <a href="images/blocks/aurelle_plant1.png"><img src="images/blocks/aurelle_plant1.png" width="64" height="64" alt="Meadow Sprig"></a> | Meadow Sprig | `aurelle_plant1` | 0.05 | Any | - | - | Meadow Sprig | Growth 1 |
| <a href="images/blocks/aurelle_plant2.png"><img src="images/blocks/aurelle_plant2.png" width="64" height="64" alt="Sunpetal"></a> | Sunpetal | `aurelle_plant2` | 0.05 | Any | - | - | Sunpetal | Growth 1, Aether 1 |
| <a href="images/blocks/aurelle_plant3.png"><img src="images/blocks/aurelle_plant3.png" width="64" height="64" alt="Bellglow"></a> | Bellglow | `aurelle_plant3` | 0.05 | Any | - | 6 | Bellglow | Growth 1, Aether 2 |
| <a href="images/blocks/aurelle_crystal.png"><img src="images/blocks/aurelle_crystal.png" width="64" height="64" alt="Verdant Crystal"></a> | Verdant Crystal | `aurelle_crystal` | 0.5 | Pick | - | 13 | Verdant Crystal | Flux 1, Aether 2 |

### The Underlight

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Block | Key | Hardness | Tool | Needs tier | Light | Drops | Traits (as an item) |
|---|---|---|---|---|---|---|---|---|
| <a href="images/blocks/underlight_stone.png"><img src="images/blocks/underlight_stone.png" width="64" height="64" alt="Gloomstone"></a> | Gloomstone | `underlight_stone` | 1.5 | Pick | - | - | Broken Gloomstone | Mass 2 |
| <a href="images/blocks/underlight_cobble.png"><img src="images/blocks/underlight_cobble.png" width="64" height="64" alt="Broken Gloomstone"></a> | Broken Gloomstone | `underlight_cobble` | 1.5 | Pick | - | - | Broken Gloomstone | Mass 2 |
| <a href="images/blocks/underlight_bricks.png"><img src="images/blocks/underlight_bricks.png" width="64" height="64" alt="Gloomstone Bricks"></a> | Gloomstone Bricks | `underlight_bricks` | 2 | Pick | - | - | Gloomstone Bricks | Mass 2 |
| <a href="images/blocks/underlight_polished.png"><img src="images/blocks/underlight_polished.png" width="64" height="64" alt="Polished Gloomstone"></a> | Polished Gloomstone | `underlight_polished` | 2 | Pick | - | - | Polished Gloomstone | Mass 2 |
| <a href="images/blocks/underlight_lamp.png"><img src="images/blocks/underlight_lamp.png" width="64" height="64" alt="Gloomstone Lumen"></a> | Gloomstone Lumen | `underlight_lamp` | 1 | Pick | - | 15 | Gloomstone Lumen | Flux 1, Aether 1, Mass 1 |
| <a href="images/blocks/underlight_soil.png"><img src="images/blocks/underlight_soil.png" width="64" height="64" alt="Duskloam"></a> | Duskloam | `underlight_soil` | 0.6 | Shovel | - | - | Duskloam | Growth 1, Mass 1 |
| <a href="images/blocks/underlight_surface.png"><img src="images/blocks/underlight_surface.png" width="64" height="64" alt="Glowmoss"></a> | Glowmoss | `underlight_surface` | 0.7 | Shovel | - | 6 | Duskloam | Growth 2, Mass 1 |
| <a href="images/blocks/underlight_sand.png"><img src="images/blocks/underlight_sand.png" width="64" height="64" alt="Paleshard Sand"></a> | Paleshard Sand | `underlight_sand` | 0.5 | Shovel | - | - | Paleshard Sand | Heat 1, Mass 1 |
| <a href="images/blocks/underlight_log.png"><img src="images/blocks/underlight_log.png" width="64" height="64" alt="Capwood Log"></a> | Capwood Log | `underlight_log` | 1.2 | Axe | - | - | Capwood Log | Growth 2, Mass 1 |
| <a href="images/blocks/underlight_planks.png"><img src="images/blocks/underlight_planks.png" width="64" height="64" alt="Capwood Planks"></a> | Capwood Planks | `underlight_planks` | 1 | Axe | - | - | Capwood Planks | Growth 1, Mass 1 |
| <a href="images/blocks/underlight_leaves.png"><img src="images/blocks/underlight_leaves.png" width="64" height="64" alt="Capwood Leaves"></a> | Capwood Leaves | `underlight_leaves` | 0.2 | Any | - | - | Capwood Leaves | Growth 1 |
| <a href="images/blocks/underlight_log2.png"><img src="images/blocks/underlight_log2.png" width="64" height="64" alt="Lanternstalk Log"></a> | Lanternstalk Log | `underlight_log2` | 1.2 | Axe | - | - | Lanternstalk Log | Growth 2, Mass 1 |
| <a href="images/blocks/underlight_leaves2.png"><img src="images/blocks/underlight_leaves2.png" width="64" height="64" alt="Lanternstalk Leaves"></a> | Lanternstalk Leaves | `underlight_leaves2` | 0.2 | Any | - | - | Lanternstalk Leaves | Growth 1 |
| <a href="images/blocks/underlight_plant1.png"><img src="images/blocks/underlight_plant1.png" width="64" height="64" alt="Dimfern"></a> | Dimfern | `underlight_plant1` | 0.05 | Any | - | - | Dimfern | Growth 1 |
| <a href="images/blocks/underlight_plant2.png"><img src="images/blocks/underlight_plant2.png" width="64" height="64" alt="Lumecap"></a> | Lumecap | `underlight_plant2` | 0.05 | Any | - | - | Lumecap | Growth 1, Aether 1 |
| <a href="images/blocks/underlight_plant3.png"><img src="images/blocks/underlight_plant3.png" width="64" height="64" alt="Starbud"></a> | Starbud | `underlight_plant3` | 0.05 | Any | - | 11 | Starbud | Growth 1, Aether 2 |
| <a href="images/blocks/underlight_crystal.png"><img src="images/blocks/underlight_crystal.png" width="64" height="64" alt="Glowmoss Crystal"></a> | Glowmoss Crystal | `underlight_crystal` | 0.5 | Pick | - | 13 | Glowmoss Crystal | Flux 1, Aether 2 |

### Cindral

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Block | Key | Hardness | Tool | Needs tier | Light | Drops | Traits (as an item) |
|---|---|---|---|---|---|---|---|---|
| <a href="images/blocks/cindral_stone.png"><img src="images/blocks/cindral_stone.png" width="64" height="64" alt="Basaltine"></a> | Basaltine | `cindral_stone` | 1.5 | Pick | - | - | Broken Basaltine | Mass 2 |
| <a href="images/blocks/cindral_cobble.png"><img src="images/blocks/cindral_cobble.png" width="64" height="64" alt="Broken Basaltine"></a> | Broken Basaltine | `cindral_cobble` | 1.5 | Pick | - | - | Broken Basaltine | Mass 2 |
| <a href="images/blocks/cindral_bricks.png"><img src="images/blocks/cindral_bricks.png" width="64" height="64" alt="Basaltine Bricks"></a> | Basaltine Bricks | `cindral_bricks` | 2 | Pick | - | - | Basaltine Bricks | Mass 2 |
| <a href="images/blocks/cindral_polished.png"><img src="images/blocks/cindral_polished.png" width="64" height="64" alt="Polished Basaltine"></a> | Polished Basaltine | `cindral_polished` | 2 | Pick | - | - | Polished Basaltine | Mass 2 |
| <a href="images/blocks/cindral_lamp.png"><img src="images/blocks/cindral_lamp.png" width="64" height="64" alt="Basaltine Lumen"></a> | Basaltine Lumen | `cindral_lamp` | 1 | Pick | - | 15 | Basaltine Lumen | Flux 1, Aether 1, Mass 1 |
| <a href="images/blocks/cindral_soil.png"><img src="images/blocks/cindral_soil.png" width="64" height="64" alt="Scorchsoil"></a> | Scorchsoil | `cindral_soil` | 0.6 | Shovel | - | - | Scorchsoil | Growth 1, Mass 1 |
| <a href="images/blocks/cindral_surface.png"><img src="images/blocks/cindral_surface.png" width="64" height="64" alt="Cinderash"></a> | Cinderash | `cindral_surface` | 0.7 | Shovel | - | 6 | Scorchsoil | Growth 2, Mass 1 |
| <a href="images/blocks/cindral_sand.png"><img src="images/blocks/cindral_sand.png" width="64" height="64" alt="Ashsand"></a> | Ashsand | `cindral_sand` | 0.5 | Shovel | - | - | Ashsand | Heat 1, Mass 1 |
| <a href="images/blocks/cindral_log.png"><img src="images/blocks/cindral_log.png" width="64" height="64" alt="Charwood Log"></a> | Charwood Log | `cindral_log` | 1.2 | Axe | - | - | Charwood Log | Growth 2, Mass 1 |
| <a href="images/blocks/cindral_planks.png"><img src="images/blocks/cindral_planks.png" width="64" height="64" alt="Charwood Planks"></a> | Charwood Planks | `cindral_planks` | 1 | Axe | - | - | Charwood Planks | Growth 1, Mass 1 |
| <a href="images/blocks/cindral_leaves.png"><img src="images/blocks/cindral_leaves.png" width="64" height="64" alt="Charwood Leaves"></a> | Charwood Leaves | `cindral_leaves` | 0.2 | Any | - | - | Charwood Leaves | Growth 1 |
| <a href="images/blocks/cindral_log2.png"><img src="images/blocks/cindral_log2.png" width="64" height="64" alt="Blackthorn Log"></a> | Blackthorn Log | `cindral_log2` | 1.2 | Axe | - | - | Blackthorn Log | Growth 2, Mass 1 |
| <a href="images/blocks/cindral_leaves2.png"><img src="images/blocks/cindral_leaves2.png" width="64" height="64" alt="Blackthorn Leaves"></a> | Blackthorn Leaves | `cindral_leaves2` | 0.2 | Any | - | - | Blackthorn Leaves | Growth 1 |
| <a href="images/blocks/cindral_plant1.png"><img src="images/blocks/cindral_plant1.png" width="64" height="64" alt="Emberthorn"></a> | Emberthorn | `cindral_plant1` | 0.05 | Any | - | - | Emberthorn | Growth 1 |
| <a href="images/blocks/cindral_plant2.png"><img src="images/blocks/cindral_plant2.png" width="64" height="64" alt="Pyrebloom"></a> | Pyrebloom | `cindral_plant2` | 0.05 | Any | - | - | Pyrebloom | Growth 1, Aether 1 |
| <a href="images/blocks/cindral_plant3.png"><img src="images/blocks/cindral_plant3.png" width="64" height="64" alt="Flarecap"></a> | Flarecap | `cindral_plant3` | 0.05 | Any | - | 12 | Flarecap | Growth 1, Aether 2 |
| <a href="images/blocks/cindral_crystal.png"><img src="images/blocks/cindral_crystal.png" width="64" height="64" alt="Cinderash Crystal"></a> | Cinderash Crystal | `cindral_crystal` | 0.5 | Pick | - | 13 | Cinderash Crystal | Flux 1, Aether 2 |

### Glacis

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Block | Key | Hardness | Tool | Needs tier | Light | Drops | Traits (as an item) |
|---|---|---|---|---|---|---|---|---|
| <a href="images/blocks/glacis_stone.png"><img src="images/blocks/glacis_stone.png" width="64" height="64" alt="Rimestone"></a> | Rimestone | `glacis_stone` | 1.5 | Pick | - | - | Broken Rimestone | Mass 2 |
| <a href="images/blocks/glacis_cobble.png"><img src="images/blocks/glacis_cobble.png" width="64" height="64" alt="Broken Rimestone"></a> | Broken Rimestone | `glacis_cobble` | 1.5 | Pick | - | - | Broken Rimestone | Mass 2 |
| <a href="images/blocks/glacis_bricks.png"><img src="images/blocks/glacis_bricks.png" width="64" height="64" alt="Rimestone Bricks"></a> | Rimestone Bricks | `glacis_bricks` | 2 | Pick | - | - | Rimestone Bricks | Mass 2 |
| <a href="images/blocks/glacis_polished.png"><img src="images/blocks/glacis_polished.png" width="64" height="64" alt="Polished Rimestone"></a> | Polished Rimestone | `glacis_polished` | 2 | Pick | - | - | Polished Rimestone | Mass 2 |
| <a href="images/blocks/glacis_lamp.png"><img src="images/blocks/glacis_lamp.png" width="64" height="64" alt="Rimestone Lumen"></a> | Rimestone Lumen | `glacis_lamp` | 1 | Pick | - | 15 | Rimestone Lumen | Flux 1, Aether 1, Mass 1 |
| <a href="images/blocks/glacis_soil.png"><img src="images/blocks/glacis_soil.png" width="64" height="64" alt="Permafrost"></a> | Permafrost | `glacis_soil` | 0.6 | Shovel | - | - | Permafrost | Growth 1, Mass 1 |
| <a href="images/blocks/glacis_surface.png"><img src="images/blocks/glacis_surface.png" width="64" height="64" alt="Frostcrust"></a> | Frostcrust | `glacis_surface` | 0.7 | Shovel | - | 6 | Permafrost | Growth 2, Mass 1 |
| <a href="images/blocks/glacis_sand.png"><img src="images/blocks/glacis_sand.png" width="64" height="64" alt="Snowsand"></a> | Snowsand | `glacis_sand` | 0.5 | Shovel | - | - | Snowsand | Heat 1, Mass 1 |
| <a href="images/blocks/glacis_log.png"><img src="images/blocks/glacis_log.png" width="64" height="64" alt="Frostpine Log"></a> | Frostpine Log | `glacis_log` | 1.2 | Axe | - | - | Frostpine Log | Growth 2, Mass 1 |
| <a href="images/blocks/glacis_planks.png"><img src="images/blocks/glacis_planks.png" width="64" height="64" alt="Frostpine Planks"></a> | Frostpine Planks | `glacis_planks` | 1 | Axe | - | - | Frostpine Planks | Growth 1, Mass 1 |
| <a href="images/blocks/glacis_leaves.png"><img src="images/blocks/glacis_leaves.png" width="64" height="64" alt="Frostpine Leaves"></a> | Frostpine Leaves | `glacis_leaves` | 0.2 | Any | - | - | Frostpine Leaves | Growth 1 |
| <a href="images/blocks/glacis_log2.png"><img src="images/blocks/glacis_log2.png" width="64" height="64" alt="Silverbark Log"></a> | Silverbark Log | `glacis_log2` | 1.2 | Axe | - | - | Silverbark Log | Growth 2, Mass 1 |
| <a href="images/blocks/glacis_leaves2.png"><img src="images/blocks/glacis_leaves2.png" width="64" height="64" alt="Silverbark Leaves"></a> | Silverbark Leaves | `glacis_leaves2` | 0.2 | Any | - | - | Silverbark Leaves | Growth 1 |
| <a href="images/blocks/glacis_plant1.png"><img src="images/blocks/glacis_plant1.png" width="64" height="64" alt="Rimegrass"></a> | Rimegrass | `glacis_plant1` | 0.05 | Any | - | - | Rimegrass | Growth 1 |
| <a href="images/blocks/glacis_plant2.png"><img src="images/blocks/glacis_plant2.png" width="64" height="64" alt="Icebloom"></a> | Icebloom | `glacis_plant2` | 0.05 | Any | - | - | Icebloom | Growth 1, Aether 1 |
| <a href="images/blocks/glacis_plant3.png"><img src="images/blocks/glacis_plant3.png" width="64" height="64" alt="Auroracap"></a> | Auroracap | `glacis_plant3` | 0.05 | Any | - | 10 | Auroracap | Growth 1, Aether 2 |
| <a href="images/blocks/glacis_crystal.png"><img src="images/blocks/glacis_crystal.png" width="64" height="64" alt="Frostcrust Crystal"></a> | Frostcrust Crystal | `glacis_crystal` | 0.5 | Pick | - | 13 | Frostcrust Crystal | Flux 1, Aether 2 |

### Thornmere

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Block | Key | Hardness | Tool | Needs tier | Light | Drops | Traits (as an item) |
|---|---|---|---|---|---|---|---|---|
| <a href="images/blocks/thornmere_stone.png"><img src="images/blocks/thornmere_stone.png" width="64" height="64" alt="Mirestone"></a> | Mirestone | `thornmere_stone` | 1.5 | Pick | - | - | Broken Mirestone | Mass 2 |
| <a href="images/blocks/thornmere_cobble.png"><img src="images/blocks/thornmere_cobble.png" width="64" height="64" alt="Broken Mirestone"></a> | Broken Mirestone | `thornmere_cobble` | 1.5 | Pick | - | - | Broken Mirestone | Mass 2 |
| <a href="images/blocks/thornmere_bricks.png"><img src="images/blocks/thornmere_bricks.png" width="64" height="64" alt="Mirestone Bricks"></a> | Mirestone Bricks | `thornmere_bricks` | 2 | Pick | - | - | Mirestone Bricks | Mass 2 |
| <a href="images/blocks/thornmere_polished.png"><img src="images/blocks/thornmere_polished.png" width="64" height="64" alt="Polished Mirestone"></a> | Polished Mirestone | `thornmere_polished` | 2 | Pick | - | - | Polished Mirestone | Mass 2 |
| <a href="images/blocks/thornmere_lamp.png"><img src="images/blocks/thornmere_lamp.png" width="64" height="64" alt="Mirestone Lumen"></a> | Mirestone Lumen | `thornmere_lamp` | 1 | Pick | - | 15 | Mirestone Lumen | Flux 1, Aether 1, Mass 1 |
| <a href="images/blocks/thornmere_soil.png"><img src="images/blocks/thornmere_soil.png" width="64" height="64" alt="Bogmuck"></a> | Bogmuck | `thornmere_soil` | 0.6 | Shovel | - | - | Bogmuck | Growth 1, Mass 1 |
| <a href="images/blocks/thornmere_surface.png"><img src="images/blocks/thornmere_surface.png" width="64" height="64" alt="Bogturf"></a> | Bogturf | `thornmere_surface` | 0.7 | Shovel | - | 6 | Bogmuck | Growth 2, Mass 1 |
| <a href="images/blocks/thornmere_sand.png"><img src="images/blocks/thornmere_sand.png" width="64" height="64" alt="Silt"></a> | Silt | `thornmere_sand` | 0.5 | Shovel | - | - | Silt | Heat 1, Mass 1 |
| <a href="images/blocks/thornmere_log.png"><img src="images/blocks/thornmere_log.png" width="64" height="64" alt="Thornwood Log"></a> | Thornwood Log | `thornmere_log` | 1.2 | Axe | - | - | Thornwood Log | Growth 2, Mass 1 |
| <a href="images/blocks/thornmere_planks.png"><img src="images/blocks/thornmere_planks.png" width="64" height="64" alt="Thornwood Planks"></a> | Thornwood Planks | `thornmere_planks` | 1 | Axe | - | - | Thornwood Planks | Growth 1, Mass 1 |
| <a href="images/blocks/thornmere_leaves.png"><img src="images/blocks/thornmere_leaves.png" width="64" height="64" alt="Thornwood Leaves"></a> | Thornwood Leaves | `thornmere_leaves` | 0.2 | Any | - | - | Thornwood Leaves | Growth 1 |
| <a href="images/blocks/thornmere_log2.png"><img src="images/blocks/thornmere_log2.png" width="64" height="64" alt="Sporetrunk Log"></a> | Sporetrunk Log | `thornmere_log2` | 1.2 | Axe | - | - | Sporetrunk Log | Growth 2, Mass 1 |
| <a href="images/blocks/thornmere_leaves2.png"><img src="images/blocks/thornmere_leaves2.png" width="64" height="64" alt="Sporetrunk Leaves"></a> | Sporetrunk Leaves | `thornmere_leaves2` | 0.2 | Any | - | - | Sporetrunk Leaves | Growth 1 |
| <a href="images/blocks/thornmere_plant1.png"><img src="images/blocks/thornmere_plant1.png" width="64" height="64" alt="Venomreed"></a> | Venomreed | `thornmere_plant1` | 0.05 | Any | - | - | Venomreed | Growth 1 |
| <a href="images/blocks/thornmere_plant2.png"><img src="images/blocks/thornmere_plant2.png" width="64" height="64" alt="Plaguelily"></a> | Plaguelily | `thornmere_plant2` | 0.05 | Any | - | - | Plaguelily | Growth 1, Aether 1 |
| <a href="images/blocks/thornmere_plant3.png"><img src="images/blocks/thornmere_plant3.png" width="64" height="64" alt="Sporeglow"></a> | Sporeglow | `thornmere_plant3` | 0.05 | Any | - | 9 | Sporeglow | Growth 1, Aether 2 |
| <a href="images/blocks/thornmere_crystal.png"><img src="images/blocks/thornmere_crystal.png" width="64" height="64" alt="Bogturf Crystal"></a> | Bogturf Crystal | `thornmere_crystal` | 0.5 | Pick | - | 13 | Bogturf Crystal | Flux 1, Aether 2 |

### Vael

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Block | Key | Hardness | Tool | Needs tier | Light | Drops | Traits (as an item) |
|---|---|---|---|---|---|---|---|---|
| <a href="images/blocks/vael_stone.png"><img src="images/blocks/vael_stone.png" width="64" height="64" alt="Moonrock"></a> | Moonrock | `vael_stone` | 1.5 | Pick | - | - | Broken Moonrock | Mass 2 |
| <a href="images/blocks/vael_cobble.png"><img src="images/blocks/vael_cobble.png" width="64" height="64" alt="Broken Moonrock"></a> | Broken Moonrock | `vael_cobble` | 1.5 | Pick | - | - | Broken Moonrock | Mass 2 |
| <a href="images/blocks/vael_bricks.png"><img src="images/blocks/vael_bricks.png" width="64" height="64" alt="Moonrock Bricks"></a> | Moonrock Bricks | `vael_bricks` | 2 | Pick | - | - | Moonrock Bricks | Mass 2 |
| <a href="images/blocks/vael_polished.png"><img src="images/blocks/vael_polished.png" width="64" height="64" alt="Polished Moonrock"></a> | Polished Moonrock | `vael_polished` | 2 | Pick | - | - | Polished Moonrock | Mass 2 |
| <a href="images/blocks/vael_lamp.png"><img src="images/blocks/vael_lamp.png" width="64" height="64" alt="Moonrock Lumen"></a> | Moonrock Lumen | `vael_lamp` | 1 | Pick | - | 15 | Moonrock Lumen | Flux 1, Aether 1, Mass 1 |
| <a href="images/blocks/vael_soil.png"><img src="images/blocks/vael_soil.png" width="64" height="64" alt="Dustbed"></a> | Dustbed | `vael_soil` | 0.6 | Shovel | - | - | Dustbed | Growth 1, Mass 1 |
| <a href="images/blocks/vael_surface.png"><img src="images/blocks/vael_surface.png" width="64" height="64" alt="Regolith"></a> | Regolith | `vael_surface` | 0.7 | Shovel | - | 6 | Dustbed | Growth 2, Mass 1 |
| <a href="images/blocks/vael_sand.png"><img src="images/blocks/vael_sand.png" width="64" height="64" alt="Silvermeal"></a> | Silvermeal | `vael_sand` | 0.5 | Shovel | - | - | Silvermeal | Heat 1, Mass 1 |
| <a href="images/blocks/vael_log.png"><img src="images/blocks/vael_log.png" width="64" height="64" alt="Lunewood Log"></a> | Lunewood Log | `vael_log` | 1.2 | Axe | - | - | Lunewood Log | Growth 2, Mass 1 |
| <a href="images/blocks/vael_planks.png"><img src="images/blocks/vael_planks.png" width="64" height="64" alt="Lunewood Planks"></a> | Lunewood Planks | `vael_planks` | 1 | Axe | - | - | Lunewood Planks | Growth 1, Mass 1 |
| <a href="images/blocks/vael_leaves.png"><img src="images/blocks/vael_leaves.png" width="64" height="64" alt="Lunewood Leaves"></a> | Lunewood Leaves | `vael_leaves` | 0.2 | Any | - | - | Lunewood Leaves | Growth 1 |
| <a href="images/blocks/vael_log2.png"><img src="images/blocks/vael_log2.png" width="64" height="64" alt="Shardbark Log"></a> | Shardbark Log | `vael_log2` | 1.2 | Axe | - | - | Shardbark Log | Growth 2, Mass 1 |
| <a href="images/blocks/vael_leaves2.png"><img src="images/blocks/vael_leaves2.png" width="64" height="64" alt="Shardbark Leaves"></a> | Shardbark Leaves | `vael_leaves2` | 0.2 | Any | - | - | Shardbark Leaves | Growth 1 |
| <a href="images/blocks/vael_plant1.png"><img src="images/blocks/vael_plant1.png" width="64" height="64" alt="Moonmoss"></a> | Moonmoss | `vael_plant1` | 0.05 | Any | - | - | Moonmoss | Growth 1 |
| <a href="images/blocks/vael_plant2.png"><img src="images/blocks/vael_plant2.png" width="64" height="64" alt="Tidelily"></a> | Tidelily | `vael_plant2` | 0.05 | Any | - | - | Tidelily | Growth 1, Aether 1 |
| <a href="images/blocks/vael_plant3.png"><img src="images/blocks/vael_plant3.png" width="64" height="64" alt="Starglass Bud"></a> | Starglass Bud | `vael_plant3` | 0.05 | Any | - | 13 | Starglass Bud | Growth 1, Aether 2 |
| <a href="images/blocks/vael_crystal.png"><img src="images/blocks/vael_crystal.png" width="64" height="64" alt="Regolith Crystal"></a> | Regolith Crystal | `vael_crystal` | 0.5 | Pick | - | 13 | Regolith Crystal | Flux 1, Aether 2 |

### Aetherreach

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Block | Key | Hardness | Tool | Needs tier | Light | Drops | Traits (as an item) |
|---|---|---|---|---|---|---|---|---|
| <a href="images/blocks/aetherreach_stone.png"><img src="images/blocks/aetherreach_stone.png" width="64" height="64" alt="Cloudstone"></a> | Cloudstone | `aetherreach_stone` | 1.5 | Pick | - | - | Broken Cloudstone | Mass 2 |
| <a href="images/blocks/aetherreach_cobble.png"><img src="images/blocks/aetherreach_cobble.png" width="64" height="64" alt="Broken Cloudstone"></a> | Broken Cloudstone | `aetherreach_cobble` | 1.5 | Pick | - | - | Broken Cloudstone | Mass 2 |
| <a href="images/blocks/aetherreach_bricks.png"><img src="images/blocks/aetherreach_bricks.png" width="64" height="64" alt="Cloudstone Bricks"></a> | Cloudstone Bricks | `aetherreach_bricks` | 2 | Pick | - | - | Cloudstone Bricks | Mass 2 |
| <a href="images/blocks/aetherreach_polished.png"><img src="images/blocks/aetherreach_polished.png" width="64" height="64" alt="Polished Cloudstone"></a> | Polished Cloudstone | `aetherreach_polished` | 2 | Pick | - | - | Polished Cloudstone | Mass 2 |
| <a href="images/blocks/aetherreach_lamp.png"><img src="images/blocks/aetherreach_lamp.png" width="64" height="64" alt="Cloudstone Lumen"></a> | Cloudstone Lumen | `aetherreach_lamp` | 1 | Pick | - | 15 | Cloudstone Lumen | Flux 1, Aether 1, Mass 1 |
| <a href="images/blocks/aetherreach_soil.png"><img src="images/blocks/aetherreach_soil.png" width="64" height="64" alt="Skyloam"></a> | Skyloam | `aetherreach_soil` | 0.6 | Shovel | - | - | Skyloam | Growth 1, Mass 1 |
| <a href="images/blocks/aetherreach_surface.png"><img src="images/blocks/aetherreach_surface.png" width="64" height="64" alt="Skyturf"></a> | Skyturf | `aetherreach_surface` | 0.7 | Shovel | - | 6 | Skyloam | Growth 2, Mass 1 |
| <a href="images/blocks/aetherreach_sand.png"><img src="images/blocks/aetherreach_sand.png" width="64" height="64" alt="Starmeal"></a> | Starmeal | `aetherreach_sand` | 0.5 | Shovel | - | - | Starmeal | Heat 1, Mass 1 |
| <a href="images/blocks/aetherreach_log.png"><img src="images/blocks/aetherreach_log.png" width="64" height="64" alt="Aerwood Log"></a> | Aerwood Log | `aetherreach_log` | 1.2 | Axe | - | - | Aerwood Log | Growth 2, Mass 1 |
| <a href="images/blocks/aetherreach_planks.png"><img src="images/blocks/aetherreach_planks.png" width="64" height="64" alt="Aerwood Planks"></a> | Aerwood Planks | `aetherreach_planks` | 1 | Axe | - | - | Aerwood Planks | Growth 1, Mass 1 |
| <a href="images/blocks/aetherreach_leaves.png"><img src="images/blocks/aetherreach_leaves.png" width="64" height="64" alt="Aerwood Leaves"></a> | Aerwood Leaves | `aetherreach_leaves` | 0.2 | Any | - | - | Aerwood Leaves | Growth 1 |
| <a href="images/blocks/aetherreach_log2.png"><img src="images/blocks/aetherreach_log2.png" width="64" height="64" alt="Galebark Log"></a> | Galebark Log | `aetherreach_log2` | 1.2 | Axe | - | - | Galebark Log | Growth 2, Mass 1 |
| <a href="images/blocks/aetherreach_leaves2.png"><img src="images/blocks/aetherreach_leaves2.png" width="64" height="64" alt="Galebark Leaves"></a> | Galebark Leaves | `aetherreach_leaves2` | 0.2 | Any | - | - | Galebark Leaves | Growth 1 |
| <a href="images/blocks/aetherreach_plant1.png"><img src="images/blocks/aetherreach_plant1.png" width="64" height="64" alt="Zephyr Moss"></a> | Zephyr Moss | `aetherreach_plant1` | 0.05 | Any | - | - | Zephyr Moss | Growth 1 |
| <a href="images/blocks/aetherreach_plant2.png"><img src="images/blocks/aetherreach_plant2.png" width="64" height="64" alt="Skybloom"></a> | Skybloom | `aetherreach_plant2` | 0.05 | Any | - | - | Skybloom | Growth 1, Aether 1 |
| <a href="images/blocks/aetherreach_plant3.png"><img src="images/blocks/aetherreach_plant3.png" width="64" height="64" alt="Halo Bud"></a> | Halo Bud | `aetherreach_plant3` | 0.05 | Any | - | 11 | Halo Bud | Growth 1, Aether 2 |
| <a href="images/blocks/aetherreach_crystal.png"><img src="images/blocks/aetherreach_crystal.png" width="64" height="64" alt="Skyturf Crystal"></a> | Skyturf Crystal | `aetherreach_crystal` | 0.5 | Pick | - | 13 | Skyturf Crystal | Flux 1, Aether 2 |

### The Hollow

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Block | Key | Hardness | Tool | Needs tier | Light | Drops | Traits (as an item) |
|---|---|---|---|---|---|---|---|---|
| <a href="images/blocks/hollow_stone.png"><img src="images/blocks/hollow_stone.png" width="64" height="64" alt="Nullrock"></a> | Nullrock | `hollow_stone` | 1.5 | Pick | - | - | Broken Nullrock | Mass 2 |
| <a href="images/blocks/hollow_cobble.png"><img src="images/blocks/hollow_cobble.png" width="64" height="64" alt="Broken Nullrock"></a> | Broken Nullrock | `hollow_cobble` | 1.5 | Pick | - | - | Broken Nullrock | Mass 2 |
| <a href="images/blocks/hollow_bricks.png"><img src="images/blocks/hollow_bricks.png" width="64" height="64" alt="Nullrock Bricks"></a> | Nullrock Bricks | `hollow_bricks` | 2 | Pick | - | - | Nullrock Bricks | Mass 2 |
| <a href="images/blocks/hollow_polished.png"><img src="images/blocks/hollow_polished.png" width="64" height="64" alt="Polished Nullrock"></a> | Polished Nullrock | `hollow_polished` | 2 | Pick | - | - | Polished Nullrock | Mass 2 |
| <a href="images/blocks/hollow_lamp.png"><img src="images/blocks/hollow_lamp.png" width="64" height="64" alt="Nullrock Lumen"></a> | Nullrock Lumen | `hollow_lamp` | 1 | Pick | - | 15 | Nullrock Lumen | Flux 1, Aether 1, Mass 1 |
| <a href="images/blocks/hollow_soil.png"><img src="images/blocks/hollow_soil.png" width="64" height="64" alt="Voidsilt"></a> | Voidsilt | `hollow_soil` | 0.6 | Shovel | - | - | Voidsilt | Growth 1, Mass 1 |
| <a href="images/blocks/hollow_surface.png"><img src="images/blocks/hollow_surface.png" width="64" height="64" alt="Riftcrust"></a> | Riftcrust | `hollow_surface` | 0.7 | Shovel | - | 6 | Voidsilt | Growth 2, Mass 1 |
| <a href="images/blocks/hollow_sand.png"><img src="images/blocks/hollow_sand.png" width="64" height="64" alt="Ashglass"></a> | Ashglass | `hollow_sand` | 0.5 | Shovel | - | - | Ashglass | Heat 1, Mass 1 |
| <a href="images/blocks/hollow_log.png"><img src="images/blocks/hollow_log.png" width="64" height="64" alt="Hollowbark Log"></a> | Hollowbark Log | `hollow_log` | 1.2 | Axe | - | - | Hollowbark Log | Growth 2, Mass 1 |
| <a href="images/blocks/hollow_planks.png"><img src="images/blocks/hollow_planks.png" width="64" height="64" alt="Hollowbark Planks"></a> | Hollowbark Planks | `hollow_planks` | 1 | Axe | - | - | Hollowbark Planks | Growth 1, Mass 1 |
| <a href="images/blocks/hollow_leaves.png"><img src="images/blocks/hollow_leaves.png" width="64" height="64" alt="Hollowbark Leaves"></a> | Hollowbark Leaves | `hollow_leaves` | 0.2 | Any | - | - | Hollowbark Leaves | Growth 1 |
| <a href="images/blocks/hollow_log2.png"><img src="images/blocks/hollow_log2.png" width="64" height="64" alt="Riftspire Log"></a> | Riftspire Log | `hollow_log2` | 1.2 | Axe | - | - | Riftspire Log | Growth 2, Mass 1 |
| <a href="images/blocks/hollow_leaves2.png"><img src="images/blocks/hollow_leaves2.png" width="64" height="64" alt="Riftspire Leaves"></a> | Riftspire Leaves | `hollow_leaves2` | 0.2 | Any | - | - | Riftspire Leaves | Growth 1 |
| <a href="images/blocks/hollow_plant1.png"><img src="images/blocks/hollow_plant1.png" width="64" height="64" alt="Rift Sedge"></a> | Rift Sedge | `hollow_plant1` | 0.05 | Any | - | - | Rift Sedge | Growth 1 |
| <a href="images/blocks/hollow_plant2.png"><img src="images/blocks/hollow_plant2.png" width="64" height="64" alt="Riftbloom"></a> | Riftbloom | `hollow_plant2` | 0.05 | Any | - | - | Riftbloom | Growth 1, Aether 1 |
| <a href="images/blocks/hollow_plant3.png"><img src="images/blocks/hollow_plant3.png" width="64" height="64" alt="Nullbud"></a> | Nullbud | `hollow_plant3` | 0.05 | Any | - | 12 | Nullbud | Growth 1, Aether 2 |
| <a href="images/blocks/hollow_crystal.png"><img src="images/blocks/hollow_crystal.png" width="64" height="64" alt="Riftcrust Crystal"></a> | Riftcrust Crystal | `hollow_crystal` | 0.5 | Pick | - | 13 | Riftcrust Crystal | Flux 1, Aether 2 |

### Solace Heart

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Block | Key | Hardness | Tool | Needs tier | Light | Drops | Traits (as an item) |
|---|---|---|---|---|---|---|---|---|
| <a href="images/blocks/heart_stone.png"><img src="images/blocks/heart_stone.png" width="64" height="64" alt="Coronal Rock"></a> | Coronal Rock | `heart_stone` | 1.5 | Pick | - | - | Broken Coronal Rock | Mass 2 |
| <a href="images/blocks/heart_cobble.png"><img src="images/blocks/heart_cobble.png" width="64" height="64" alt="Broken Coronal Rock"></a> | Broken Coronal Rock | `heart_cobble` | 1.5 | Pick | - | - | Broken Coronal Rock | Mass 2 |
| <a href="images/blocks/heart_bricks.png"><img src="images/blocks/heart_bricks.png" width="64" height="64" alt="Coronal Rock Bricks"></a> | Coronal Rock Bricks | `heart_bricks` | 2 | Pick | - | - | Coronal Rock Bricks | Mass 2 |
| <a href="images/blocks/heart_polished.png"><img src="images/blocks/heart_polished.png" width="64" height="64" alt="Polished Coronal Rock"></a> | Polished Coronal Rock | `heart_polished` | 2 | Pick | - | - | Polished Coronal Rock | Mass 2 |
| <a href="images/blocks/heart_lamp.png"><img src="images/blocks/heart_lamp.png" width="64" height="64" alt="Coronal Rock Lumen"></a> | Coronal Rock Lumen | `heart_lamp` | 1 | Pick | - | 15 | Coronal Rock Lumen | Flux 1, Aether 1, Mass 1 |
| <a href="images/blocks/heart_soil.png"><img src="images/blocks/heart_soil.png" width="64" height="64" alt="Slagbed"></a> | Slagbed | `heart_soil` | 0.6 | Shovel | - | - | Slagbed | Growth 1, Mass 1 |
| <a href="images/blocks/heart_surface.png"><img src="images/blocks/heart_surface.png" width="64" height="64" alt="Sunscale"></a> | Sunscale | `heart_surface` | 0.7 | Shovel | - | 6 | Slagbed | Growth 2, Mass 1 |
| <a href="images/blocks/heart_sand.png"><img src="images/blocks/heart_sand.png" width="64" height="64" alt="Stardust"></a> | Stardust | `heart_sand` | 0.5 | Shovel | - | - | Stardust | Heat 1, Mass 1 |
| <a href="images/blocks/heart_log.png"><img src="images/blocks/heart_log.png" width="64" height="64" alt="Goldbark Log"></a> | Goldbark Log | `heart_log` | 1.2 | Axe | - | - | Goldbark Log | Growth 2, Mass 1 |
| <a href="images/blocks/heart_planks.png"><img src="images/blocks/heart_planks.png" width="64" height="64" alt="Goldbark Planks"></a> | Goldbark Planks | `heart_planks` | 1 | Axe | - | - | Goldbark Planks | Growth 1, Mass 1 |
| <a href="images/blocks/heart_leaves.png"><img src="images/blocks/heart_leaves.png" width="64" height="64" alt="Goldbark Leaves"></a> | Goldbark Leaves | `heart_leaves` | 0.2 | Any | - | - | Goldbark Leaves | Growth 1 |
| <a href="images/blocks/heart_log2.png"><img src="images/blocks/heart_log2.png" width="64" height="64" alt="Flarebark Log"></a> | Flarebark Log | `heart_log2` | 1.2 | Axe | - | - | Flarebark Log | Growth 2, Mass 1 |
| <a href="images/blocks/heart_leaves2.png"><img src="images/blocks/heart_leaves2.png" width="64" height="64" alt="Flarebark Leaves"></a> | Flarebark Leaves | `heart_leaves2` | 0.2 | Any | - | - | Flarebark Leaves | Growth 1 |
| <a href="images/blocks/heart_plant1.png"><img src="images/blocks/heart_plant1.png" width="64" height="64" alt="Corona Sprig"></a> | Corona Sprig | `heart_plant1` | 0.05 | Any | - | - | Corona Sprig | Growth 1 |
| <a href="images/blocks/heart_plant2.png"><img src="images/blocks/heart_plant2.png" width="64" height="64" alt="Sunflare"></a> | Sunflare | `heart_plant2` | 0.05 | Any | - | - | Sunflare | Growth 1, Aether 1 |
| <a href="images/blocks/heart_plant3.png"><img src="images/blocks/heart_plant3.png" width="64" height="64" alt="Dawnbud"></a> | Dawnbud | `heart_plant3` | 0.05 | Any | - | 15 | Dawnbud | Growth 1, Aether 2 |
| <a href="images/blocks/heart_crystal.png"><img src="images/blocks/heart_crystal.png" width="64" height="64" alt="Sunscale Crystal"></a> | Sunscale Crystal | `heart_crystal` | 0.5 | Pick | - | 13 | Sunscale Crystal | Flux 1, Aether 2 |
