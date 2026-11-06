# Blocks

Every block in the game. Mining time is `hardness * 1.05 / tool speed / (1 + mining perk bonus)`, and "Unbreakable" blocks can't be mined. **Needs tier** is the tool tier needed to get a drop. Without it a block takes 2.5x as long and drops nothing. Blocks that want a pick take a further 3x as long without one.

## Natural and common blocks

|  | Block | Key | Hardness | Tool | Needs tier | Light | Drops | Traits (as an item) |
|---|---|---|---|---|---|---|---|---|
| <img src="images/blocks/bedrock.png" width="64" height="64" alt="Abyssal Bedrock" loading="lazy"> | Abyssal Bedrock | `bedrock` | Unbreakable | Pick | - | - | Abyssal Bedrock | None |
| <img src="images/blocks/water.png" width="64" height="64" alt="Water" loading="lazy"> | Water | `water` | Unbreakable | Any | - | - | Nothing | - |
| <img src="images/blocks/lava.png" width="64" height="64" alt="Molten Rock" loading="lazy"> | Molten Rock | `lava` | Unbreakable | Any | - | 15 | Nothing | - |
| <img src="images/blocks/plasma.png" width="64" height="64" alt="Solar Plasma" loading="lazy"> | Solar Plasma | `plasma` | Unbreakable | Any | - | 15 | Nothing | - |
| <img src="images/blocks/toxin.png" width="64" height="64" alt="Toxic Mire" loading="lazy"> | Toxic Mire | `toxin` | Unbreakable | Any | - | 3 | Nothing | - |
| <img src="images/blocks/ice.png" width="64" height="64" alt="Glacial Ice" loading="lazy"> | Glacial Ice | `ice` | 0.6 | Pick | - | - | Glacial Ice | Void 1, Mass 1 |
| <img src="images/blocks/snow.png" width="64" height="64" alt="Snowpack" loading="lazy"> | Snowpack | `snow` | 0.4 | Shovel | - | - | Snowpack | Void 1 |
| <img src="images/blocks/cloud.png" width="64" height="64" alt="Condensed Cloud" loading="lazy"> | Condensed Cloud | `cloud` | 0.3 | Shovel | - | - | Condensed Cloud | Aether 1 |
| <img src="images/blocks/glass.png" width="64" height="64" alt="Vitrine" loading="lazy"> | Vitrine | `glass` | 0.3 | Pick | - | - | Vitrine | Heat 1, Mass 1 |
| <img src="images/blocks/torch.png" width="64" height="64" alt="Emberstick" loading="lazy"> | Emberstick | `torch` | 0.05 | Any | - | 14 | Emberstick | Heat 2 |
| <img src="images/blocks/wright_panel.png" width="64" height="64" alt="Wright Panel" loading="lazy"> | Wright Panel | `wright_panel` | Unbreakable | Pick | - | - | Wright Panel | None |
| <img src="images/blocks/wright_lamp.png" width="64" height="64" alt="Wright Lumen" loading="lazy"> | Wright Lumen | `wright_lamp` | 0.8 | Pick | - | 15 | Wright Lumen | Flux 2, Aether 2 |
| <img src="images/blocks/stasis_pod.png" width="64" height="64" alt="Stasis Pod" loading="lazy"> | Stasis Pod | `stasis_pod` | Unbreakable | Any | - | 13 | Nothing | - |

## Machines and network blocks

Fuller descriptions are in [Machines and Power](Machines-and-Power), [Lattice Storage](Lattice-Storage) and [Magic and Spells](Magic-and-Spells).

|  | Block | Key | Hardness | Tool | Needs tier | Light | Drops | Traits (as an item) |
|---|---|---|---|---|---|---|---|---|
| <img src="images/blocks/crate.png" width="64" height="64" alt="Stowage Crate" loading="lazy"> | Stowage Crate | `crate` | 1.2 | Axe | - | - | Stowage Crate | Growth 3, Mass 2 |
| <img src="images/blocks/bedroll.png" width="64" height="64" alt="Bedroll" loading="lazy"> | Bedroll | `bedroll` | 0.5 | Any | - | - | Bedroll | Growth 3 |
| <img src="images/blocks/crucible.png" width="64" height="64" alt="Resonance Crucible" loading="lazy"> | Resonance Crucible | `crucible` | 2 | Pick | - | 6 | Resonance Crucible | Heat 3, Mass 3 |
| <img src="images/blocks/kiln.png" width="64" height="64" alt="Clay Kiln" loading="lazy"> | Clay Kiln | `kiln` | 1.5 | Pick | - | 4 | Clay Kiln | Heat 2, Mass 3 |
| <img src="images/blocks/generator.png" width="64" height="64" alt="Combustion Dynamo" loading="lazy"> | Combustion Dynamo | `generator` | 2.5 | Pick | 1 | 5 | Combustion Dynamo | Heat 2, Flux 3, Mass 3 |
| <img src="images/blocks/solar.png" width="64" height="64" alt="Helio Panel" loading="lazy"> | Helio Panel | `solar` | 2 | Pick | 1 | - | Helio Panel | Heat 1, Flux 3, Mass 1 |
| <img src="images/blocks/battery.png" width="64" height="64" alt="Flux Cell Bank" loading="lazy"> | Flux Cell Bank | `battery` | 2.5 | Pick | 1 | 3 | Flux Cell Bank | Flux 5, Mass 2 |
| <img src="images/blocks/flux_cable.png" width="64" height="64" alt="Flux Conduit" loading="lazy"> | Flux Conduit | `flux_cable` | 0.5 | Pick | - | - | Flux Conduit | Flux 2 |
| <img src="images/blocks/smelter.png" width="64" height="64" alt="Arc Smelter" loading="lazy"> | Arc Smelter | `smelter` | 2.5 | Pick | 1 | 4 | Arc Smelter | Heat 4, Flux 3, Mass 3 |
| <img src="images/blocks/pulverizer.png" width="64" height="64" alt="Grindstone Array" loading="lazy"> | Grindstone Array | `pulverizer` | 2.5 | Pick | 1 | - | Grindstone Array | Flux 3, Mass 5 |
| <img src="images/blocks/alloy_press.png" width="64" height="64" alt="Alloy Press" loading="lazy"> | Alloy Press | `alloy_press` | 2.5 | Pick | 1 | - | Alloy Press | Heat 3, Flux 3, Mass 4 |
| <img src="images/blocks/auto_crucible.png" width="64" height="64" alt="Autocrucible" loading="lazy"> | Autocrucible | `auto_crucible` | 3 | Pick | 2 | 6 | Autocrucible | Heat 3, Flux 5, Mass 4 |
| <img src="images/blocks/fabricator.png" width="64" height="64" alt="Lattice Fabricator" loading="lazy"> | Lattice Fabricator | `fabricator` | 3 | Pick | 2 | 4 | Lattice Fabricator | Flux 6, Aether 2, Mass 3 |
| <img src="images/blocks/reactor.png" width="64" height="64" alt="Tidal Reactor" loading="lazy"> | Tidal Reactor | `reactor` | 5 | Pick | 4 | 10 | Tidal Reactor | Heat 8, Flux 12, Mass 6 |
| <img src="images/blocks/lattice_cable.png" width="64" height="64" alt="Lattice Thread" loading="lazy"> | Lattice Thread | `lattice_cable` | 0.5 | Pick | - | - | Lattice Thread | Flux 2, Aether 2 |
| <img src="images/blocks/lattice_core.png" width="64" height="64" alt="Lattice Core" loading="lazy"> | Lattice Core | `lattice_core` | 3 | Pick | 2 | 9 | Lattice Core | Flux 6, Aether 6, Mass 2 |
| <img src="images/blocks/lattice_drive.png" width="64" height="64" alt="Lattice Drive" loading="lazy"> | Lattice Drive | `lattice_drive` | 2.5 | Pick | 2 | 4 | Lattice Drive | Flux 3, Aether 3, Mass 2 |
| <img src="images/blocks/lattice_terminal.png" width="64" height="64" alt="Lattice Terminal" loading="lazy"> | Lattice Terminal | `lattice_terminal` | 2 | Pick | 2 | 6 | Lattice Terminal | Flux 3, Aether 3 |
| <img src="images/blocks/lattice_import.png" width="64" height="64" alt="Lattice Intake" loading="lazy"> | Lattice Intake | `lattice_import` | 2 | Pick | 2 | 3 | Lattice Intake | Flux 2, Aether 2 |
| <img src="images/blocks/lattice_export.png" width="64" height="64" alt="Lattice Outlet" loading="lazy"> | Lattice Outlet | `lattice_export` | 2 | Pick | 2 | 3 | Lattice Outlet | Flux 2, Aether 2 |
| <img src="images/blocks/aether_well.png" width="64" height="64" alt="Aether Well" loading="lazy"> | Aether Well | `aether_well` | 2.5 | Pick | 1 | 10 | Aether Well | Aether 6, Mass 2 |
| <img src="images/blocks/aether_pylon.png" width="64" height="64" alt="Aether Pylon" loading="lazy"> | Aether Pylon | `aether_pylon` | 2 | Pick | 1 | 12 | Aether Pylon | Aether 4, Mass 1 |
| <img src="images/blocks/inscriber.png" width="64" height="64" alt="Inscription Table" loading="lazy"> | Inscription Table | `inscriber` | 2 | Axe | - | 4 | Inscription Table | Growth 2, Aether 4 |
| <img src="images/blocks/waygate.png" width="64" height="64" alt="Waygate" loading="lazy"> | Waygate | `waygate` | 4 | Pick | 2 | 12 | Waygate | Flux 8, Aether 8, Mass 4 |
| <img src="images/blocks/boss_altar.png" width="64" height="64" alt="Challenge Altar" loading="lazy"> | Challenge Altar | `boss_altar` | Unbreakable | Pick | - | 11 | Challenge Altar | - |

## Ores

|  | Block | Key | Hardness | Tool | Needs tier | Light | Drops | Traits (as an item) |
|---|---|---|---|---|---|---|---|---|
| <img src="images/blocks/ore_copper.png" width="64" height="64" alt="Copper Vein" loading="lazy"> | Copper Vein | `ore_copper` | 2.2 | Pick | 1 | - | Raw Copper | Flux 3, Mass 3 |
| <img src="images/blocks/ore_tin.png" width="64" height="64" alt="Tin Vein" loading="lazy"> | Tin Vein | `ore_tin` | 2.2 | Pick | 1 | - | Raw Tin | Aether 1, Mass 3 |
| <img src="images/blocks/ore_iron.png" width="64" height="64" alt="Iron Vein" loading="lazy"> | Iron Vein | `ore_iron` | 2.9 | Pick | 2 | - | Raw Iron | Heat 1, Mass 5 |
| <img src="images/blocks/ore_lumenite.png" width="64" height="64" alt="Lumenite Vein" loading="lazy"> | Lumenite Vein | `ore_lumenite` | 3.6 | Pick | 3 | 5 | Raw Lumenite | Flux 3, Aether 3, Mass 3 |
| <img src="images/blocks/ore_emberite.png" width="64" height="64" alt="Emberite Vein" loading="lazy"> | Emberite Vein | `ore_emberite` | 3.6 | Pick | 3 | 5 | Raw Emberite | Heat 6, Mass 4 |
| <img src="images/blocks/ore_rimesilver.png" width="64" height="64" alt="Rimesilver Vein" loading="lazy"> | Rimesilver Vein | `ore_rimesilver` | 4.3 | Pick | 4 | 5 | Raw Rimesilver | Flux 3, Void 2, Mass 4 |
| <img src="images/blocks/ore_verdantine.png" width="64" height="64" alt="Verdantine Vein" loading="lazy"> | Verdantine Vein | `ore_verdantine` | 4.3 | Pick | 4 | 5 | Raw Verdantine | Growth 6, Mass 4 |
| <img src="images/blocks/ore_moonsilver.png" width="64" height="64" alt="Moonsilver Vein" loading="lazy"> | Moonsilver Vein | `ore_moonsilver` | 5 | Pick | 5 | 5 | Raw Moonsilver | Aether 6, Mass 4 |
| <img src="images/blocks/ore_zephyrite.png" width="64" height="64" alt="Zephyrite Vein" loading="lazy"> | Zephyrite Vein | `ore_zephyrite` | 5 | Pick | 5 | 5 | Raw Zephyrite | Flux 5, Aether 3, Mass 2 |
| <img src="images/blocks/ore_nullite.png" width="64" height="64" alt="Nullite Vein" loading="lazy"> | Nullite Vein | `ore_nullite` | 5.7 | Pick | 6 | 5 | Raw Nullite | Void 8, Mass 5 |
| <img src="images/blocks/ore_starcore.png" width="64" height="64" alt="Starcore Vein" loading="lazy"> | Starcore Vein | `ore_starcore` | 6.4 | Pick | 7 | 5 | Raw Starcore | Heat 6, Flux 4, Aether 4, Mass 5 |
| <img src="images/blocks/ore_coalstone.png" width="64" height="64" alt="Coalstone Vein" loading="lazy"> | Coalstone Vein | `ore_coalstone` | 1.5 | Pick | - | - | 1 to 2 Coalstone | Heat 3, Mass 1 |
| <img src="images/blocks/ore_quartzine.png" width="64" height="64" alt="Quartzine Vein" loading="lazy"> | Quartzine Vein | `ore_quartzine` | 2.2 | Pick | 1 | - | 1 to 2 Quartzine | Flux 1, Aether 2, Mass 1 |
| <img src="images/blocks/ore_aethercite.png" width="64" height="64" alt="Aethercite Vein" loading="lazy"> | Aethercite Vein | `ore_aethercite` | 2.9 | Pick | 2 | 5 | 1 to 2 Aethercite | Aether 5 |
| <img src="images/blocks/ore_sunstone.png" width="64" height="64" alt="Sunstone Vein" loading="lazy"> | Sunstone Vein | `ore_sunstone` | 3.6 | Pick | 3 | 5 | 1 to 2 Sunstone | Heat 5, Aether 2 |
| <img src="images/blocks/ore_frostgem.png" width="64" height="64" alt="Frostgem Vein" loading="lazy"> | Frostgem Vein | `ore_frostgem` | 3.6 | Pick | 3 | 5 | 1 to 2 Frostgem | Void 3, Aether 2 |
| <img src="images/blocks/ore_sporepearl.png" width="64" height="64" alt="Sporepearl Vein" loading="lazy"> | Sporepearl Vein | `ore_sporepearl` | 3.6 | Pick | 3 | 5 | 1 to 2 Sporepearl | Growth 6 |
| <img src="images/blocks/ore_lunarite.png" width="64" height="64" alt="Lunarite Vein" loading="lazy"> | Lunarite Vein | `ore_lunarite` | 4.3 | Pick | 4 | 5 | 1 to 2 Lunarite | Void 1, Aether 7 |
| <img src="images/blocks/ore_skycore.png" width="64" height="64" alt="Skycore Vein" loading="lazy"> | Skycore Vein | `ore_skycore` | 5 | Pick | 5 | 5 | 1 to 2 Skycore | Flux 7, Aether 2 |
| <img src="images/blocks/ore_riftshard.png" width="64" height="64" alt="Riftshard Vein" loading="lazy"> | Riftshard Vein | `ore_riftshard` | 5.7 | Pick | 6 | 5 | 1 to 2 Riftshard | Void 10 |

## Metal blocks

Assembled by hand from nine ingots.

|  | Block | Key | Hardness | Tool | Needs tier | Light | Drops | Traits (as an item) |
|---|---|---|---|---|---|---|---|---|
| <img src="images/blocks/block_copper.png" width="64" height="64" alt="Copper Block" loading="lazy"> | Copper Block | `block_copper` | 4 | Pick | 1 | - | Copper Block | Flux 12, Mass 8 |
| <img src="images/blocks/block_tin.png" width="64" height="64" alt="Tin Block" loading="lazy"> | Tin Block | `block_tin` | 4 | Pick | 1 | - | Tin Block | Aether 4, Mass 8 |
| <img src="images/blocks/block_iron.png" width="64" height="64" alt="Iron Block" loading="lazy"> | Iron Block | `block_iron` | 5 | Pick | 2 | - | Iron Block | Heat 4, Mass 16 |
| <img src="images/blocks/block_lumenite.png" width="64" height="64" alt="Lumenite Block" loading="lazy"> | Lumenite Block | `block_lumenite` | 6 | Pick | 3 | - | Lumenite Block | Flux 12, Aether 12, Mass 8 |
| <img src="images/blocks/block_emberite.png" width="64" height="64" alt="Emberite Block" loading="lazy"> | Emberite Block | `block_emberite` | 6 | Pick | 3 | - | Emberite Block | Heat 24, Mass 12 |
| <img src="images/blocks/block_rimesilver.png" width="64" height="64" alt="Rimesilver Block" loading="lazy"> | Rimesilver Block | `block_rimesilver` | 7 | Pick | 4 | - | Rimesilver Block | Flux 12, Void 8, Mass 12 |
| <img src="images/blocks/block_verdantine.png" width="64" height="64" alt="Verdantine Block" loading="lazy"> | Verdantine Block | `block_verdantine` | 7 | Pick | 4 | - | Verdantine Block | Growth 24, Mass 12 |
| <img src="images/blocks/block_moonsilver.png" width="64" height="64" alt="Moonsilver Block" loading="lazy"> | Moonsilver Block | `block_moonsilver` | 8 | Pick | 5 | - | Moonsilver Block | Aether 24, Mass 12 |
| <img src="images/blocks/block_zephyrite.png" width="64" height="64" alt="Zephyrite Block" loading="lazy"> | Zephyrite Block | `block_zephyrite` | 8 | Pick | 5 | - | Zephyrite Block | Flux 20, Aether 12, Mass 4 |
| <img src="images/blocks/block_nullite.png" width="64" height="64" alt="Nullite Block" loading="lazy"> | Nullite Block | `block_nullite` | 9 | Pick | 6 | - | Nullite Block | Void 32, Mass 16 |
| <img src="images/blocks/block_starcore.png" width="64" height="64" alt="Starcore Block" loading="lazy"> | Starcore Block | `block_starcore` | 10 | Pick | 7 | - | Starcore Block | Heat 24, Flux 16, Aether 16, Mass 16 |
| <img src="images/blocks/block_bronze.png" width="64" height="64" alt="Bronze Block" loading="lazy"> | Bronze Block | `block_bronze` | 5 | Pick | 2 | - | Bronze Block | Flux 8, Mass 12 |
| <img src="images/blocks/block_fluxsteel.png" width="64" height="64" alt="Fluxsteel Block" loading="lazy"> | Fluxsteel Block | `block_fluxsteel` | 6 | Pick | 3 | - | Fluxsteel Block | Flux 24, Mass 20 |
| <img src="images/blocks/block_aethersteel.png" width="64" height="64" alt="Aethersteel Block" loading="lazy"> | Aethersteel Block | `block_aethersteel` | 8 | Pick | 5 | - | Aethersteel Block | Aether 24, Mass 20 |

## World palettes

Each story world has its own set of 17 building and terrain blocks.

### Aurelle

|  | Block | Key | Hardness | Tool | Needs tier | Light | Drops | Traits (as an item) |
|---|---|---|---|---|---|---|---|---|
| <img src="images/blocks/aurelle_stone.png" width="64" height="64" alt="Slatestone" loading="lazy"> | Slatestone | `aurelle_stone` | 1.5 | Pick | - | - | Broken Slatestone | Mass 2 |
| <img src="images/blocks/aurelle_cobble.png" width="64" height="64" alt="Broken Slatestone" loading="lazy"> | Broken Slatestone | `aurelle_cobble` | 1.5 | Pick | - | - | Broken Slatestone | Mass 2 |
| <img src="images/blocks/aurelle_bricks.png" width="64" height="64" alt="Slatestone Bricks" loading="lazy"> | Slatestone Bricks | `aurelle_bricks` | 2 | Pick | - | - | Slatestone Bricks | Mass 2 |
| <img src="images/blocks/aurelle_polished.png" width="64" height="64" alt="Polished Slatestone" loading="lazy"> | Polished Slatestone | `aurelle_polished` | 2 | Pick | - | - | Polished Slatestone | Mass 2 |
| <img src="images/blocks/aurelle_lamp.png" width="64" height="64" alt="Slatestone Lumen" loading="lazy"> | Slatestone Lumen | `aurelle_lamp` | 1 | Pick | - | 15 | Slatestone Lumen | Flux 1, Aether 1, Mass 1 |
| <img src="images/blocks/aurelle_soil.png" width="64" height="64" alt="Loam" loading="lazy"> | Loam | `aurelle_soil` | 0.6 | Shovel | - | - | Loam | Growth 1, Mass 1 |
| <img src="images/blocks/aurelle_surface.png" width="64" height="64" alt="Verdant Turf" loading="lazy"> | Verdant Turf | `aurelle_surface` | 0.7 | Shovel | - | - | Loam | Growth 2, Mass 1 |
| <img src="images/blocks/aurelle_sand.png" width="64" height="64" alt="Goldsand" loading="lazy"> | Goldsand | `aurelle_sand` | 0.5 | Shovel | - | - | Goldsand | Heat 1, Mass 1 |
| <img src="images/blocks/aurelle_log.png" width="64" height="64" alt="Amberwood Log" loading="lazy"> | Amberwood Log | `aurelle_log` | 1.2 | Axe | - | - | Amberwood Log | Growth 2, Mass 1 |
| <img src="images/blocks/aurelle_planks.png" width="64" height="64" alt="Amberwood Planks" loading="lazy"> | Amberwood Planks | `aurelle_planks` | 1 | Axe | - | - | Amberwood Planks | Growth 1, Mass 1 |
| <img src="images/blocks/aurelle_leaves.png" width="64" height="64" alt="Amberwood Leaves" loading="lazy"> | Amberwood Leaves | `aurelle_leaves` | 0.2 | Any | - | - | Amberwood Leaves | Growth 1 |
| <img src="images/blocks/aurelle_log2.png" width="64" height="64" alt="Teal Pine Log" loading="lazy"> | Teal Pine Log | `aurelle_log2` | 1.2 | Axe | - | - | Teal Pine Log | Growth 2, Mass 1 |
| <img src="images/blocks/aurelle_leaves2.png" width="64" height="64" alt="Teal Pine Leaves" loading="lazy"> | Teal Pine Leaves | `aurelle_leaves2` | 0.2 | Any | - | - | Teal Pine Leaves | Growth 1 |
| <img src="images/blocks/aurelle_plant1.png" width="64" height="64" alt="Meadow Sprig" loading="lazy"> | Meadow Sprig | `aurelle_plant1` | 0.05 | Any | - | - | Meadow Sprig | Growth 1 |
| <img src="images/blocks/aurelle_plant2.png" width="64" height="64" alt="Sunpetal" loading="lazy"> | Sunpetal | `aurelle_plant2` | 0.05 | Any | - | - | Sunpetal | Growth 1, Aether 1 |
| <img src="images/blocks/aurelle_plant3.png" width="64" height="64" alt="Bellglow" loading="lazy"> | Bellglow | `aurelle_plant3` | 0.05 | Any | - | 6 | Bellglow | Growth 1, Aether 2 |
| <img src="images/blocks/aurelle_crystal.png" width="64" height="64" alt="Verdant Crystal" loading="lazy"> | Verdant Crystal | `aurelle_crystal` | 0.5 | Pick | - | 13 | Verdant Crystal | Flux 1, Aether 2 |

### The Underlight

|  | Block | Key | Hardness | Tool | Needs tier | Light | Drops | Traits (as an item) |
|---|---|---|---|---|---|---|---|---|
| <img src="images/blocks/underlight_stone.png" width="64" height="64" alt="Gloomstone" loading="lazy"> | Gloomstone | `underlight_stone` | 1.5 | Pick | - | - | Broken Gloomstone | Mass 2 |
| <img src="images/blocks/underlight_cobble.png" width="64" height="64" alt="Broken Gloomstone" loading="lazy"> | Broken Gloomstone | `underlight_cobble` | 1.5 | Pick | - | - | Broken Gloomstone | Mass 2 |
| <img src="images/blocks/underlight_bricks.png" width="64" height="64" alt="Gloomstone Bricks" loading="lazy"> | Gloomstone Bricks | `underlight_bricks` | 2 | Pick | - | - | Gloomstone Bricks | Mass 2 |
| <img src="images/blocks/underlight_polished.png" width="64" height="64" alt="Polished Gloomstone" loading="lazy"> | Polished Gloomstone | `underlight_polished` | 2 | Pick | - | - | Polished Gloomstone | Mass 2 |
| <img src="images/blocks/underlight_lamp.png" width="64" height="64" alt="Gloomstone Lumen" loading="lazy"> | Gloomstone Lumen | `underlight_lamp` | 1 | Pick | - | 15 | Gloomstone Lumen | Flux 1, Aether 1, Mass 1 |
| <img src="images/blocks/underlight_soil.png" width="64" height="64" alt="Duskloam" loading="lazy"> | Duskloam | `underlight_soil` | 0.6 | Shovel | - | - | Duskloam | Growth 1, Mass 1 |
| <img src="images/blocks/underlight_surface.png" width="64" height="64" alt="Glowmoss" loading="lazy"> | Glowmoss | `underlight_surface` | 0.7 | Shovel | - | 6 | Duskloam | Growth 2, Mass 1 |
| <img src="images/blocks/underlight_sand.png" width="64" height="64" alt="Paleshard Sand" loading="lazy"> | Paleshard Sand | `underlight_sand` | 0.5 | Shovel | - | - | Paleshard Sand | Heat 1, Mass 1 |
| <img src="images/blocks/underlight_log.png" width="64" height="64" alt="Capwood Log" loading="lazy"> | Capwood Log | `underlight_log` | 1.2 | Axe | - | - | Capwood Log | Growth 2, Mass 1 |
| <img src="images/blocks/underlight_planks.png" width="64" height="64" alt="Capwood Planks" loading="lazy"> | Capwood Planks | `underlight_planks` | 1 | Axe | - | - | Capwood Planks | Growth 1, Mass 1 |
| <img src="images/blocks/underlight_leaves.png" width="64" height="64" alt="Capwood Leaves" loading="lazy"> | Capwood Leaves | `underlight_leaves` | 0.2 | Any | - | - | Capwood Leaves | Growth 1 |
| <img src="images/blocks/underlight_log2.png" width="64" height="64" alt="Lanternstalk Log" loading="lazy"> | Lanternstalk Log | `underlight_log2` | 1.2 | Axe | - | - | Lanternstalk Log | Growth 2, Mass 1 |
| <img src="images/blocks/underlight_leaves2.png" width="64" height="64" alt="Lanternstalk Leaves" loading="lazy"> | Lanternstalk Leaves | `underlight_leaves2` | 0.2 | Any | - | - | Lanternstalk Leaves | Growth 1 |
| <img src="images/blocks/underlight_plant1.png" width="64" height="64" alt="Dimfern" loading="lazy"> | Dimfern | `underlight_plant1` | 0.05 | Any | - | - | Dimfern | Growth 1 |
| <img src="images/blocks/underlight_plant2.png" width="64" height="64" alt="Lumecap" loading="lazy"> | Lumecap | `underlight_plant2` | 0.05 | Any | - | - | Lumecap | Growth 1, Aether 1 |
| <img src="images/blocks/underlight_plant3.png" width="64" height="64" alt="Starbud" loading="lazy"> | Starbud | `underlight_plant3` | 0.05 | Any | - | 11 | Starbud | Growth 1, Aether 2 |
| <img src="images/blocks/underlight_crystal.png" width="64" height="64" alt="Glowmoss Crystal" loading="lazy"> | Glowmoss Crystal | `underlight_crystal` | 0.5 | Pick | - | 13 | Glowmoss Crystal | Flux 1, Aether 2 |

### Cindral

|  | Block | Key | Hardness | Tool | Needs tier | Light | Drops | Traits (as an item) |
|---|---|---|---|---|---|---|---|---|
| <img src="images/blocks/cindral_stone.png" width="64" height="64" alt="Basaltine" loading="lazy"> | Basaltine | `cindral_stone` | 1.5 | Pick | - | - | Broken Basaltine | Mass 2 |
| <img src="images/blocks/cindral_cobble.png" width="64" height="64" alt="Broken Basaltine" loading="lazy"> | Broken Basaltine | `cindral_cobble` | 1.5 | Pick | - | - | Broken Basaltine | Mass 2 |
| <img src="images/blocks/cindral_bricks.png" width="64" height="64" alt="Basaltine Bricks" loading="lazy"> | Basaltine Bricks | `cindral_bricks` | 2 | Pick | - | - | Basaltine Bricks | Mass 2 |
| <img src="images/blocks/cindral_polished.png" width="64" height="64" alt="Polished Basaltine" loading="lazy"> | Polished Basaltine | `cindral_polished` | 2 | Pick | - | - | Polished Basaltine | Mass 2 |
| <img src="images/blocks/cindral_lamp.png" width="64" height="64" alt="Basaltine Lumen" loading="lazy"> | Basaltine Lumen | `cindral_lamp` | 1 | Pick | - | 15 | Basaltine Lumen | Flux 1, Aether 1, Mass 1 |
| <img src="images/blocks/cindral_soil.png" width="64" height="64" alt="Scorchsoil" loading="lazy"> | Scorchsoil | `cindral_soil` | 0.6 | Shovel | - | - | Scorchsoil | Growth 1, Mass 1 |
| <img src="images/blocks/cindral_surface.png" width="64" height="64" alt="Cinderash" loading="lazy"> | Cinderash | `cindral_surface` | 0.7 | Shovel | - | 6 | Scorchsoil | Growth 2, Mass 1 |
| <img src="images/blocks/cindral_sand.png" width="64" height="64" alt="Ashsand" loading="lazy"> | Ashsand | `cindral_sand` | 0.5 | Shovel | - | - | Ashsand | Heat 1, Mass 1 |
| <img src="images/blocks/cindral_log.png" width="64" height="64" alt="Charwood Log" loading="lazy"> | Charwood Log | `cindral_log` | 1.2 | Axe | - | - | Charwood Log | Growth 2, Mass 1 |
| <img src="images/blocks/cindral_planks.png" width="64" height="64" alt="Charwood Planks" loading="lazy"> | Charwood Planks | `cindral_planks` | 1 | Axe | - | - | Charwood Planks | Growth 1, Mass 1 |
| <img src="images/blocks/cindral_leaves.png" width="64" height="64" alt="Charwood Leaves" loading="lazy"> | Charwood Leaves | `cindral_leaves` | 0.2 | Any | - | - | Charwood Leaves | Growth 1 |
| <img src="images/blocks/cindral_log2.png" width="64" height="64" alt="Blackthorn Log" loading="lazy"> | Blackthorn Log | `cindral_log2` | 1.2 | Axe | - | - | Blackthorn Log | Growth 2, Mass 1 |
| <img src="images/blocks/cindral_leaves2.png" width="64" height="64" alt="Blackthorn Leaves" loading="lazy"> | Blackthorn Leaves | `cindral_leaves2` | 0.2 | Any | - | - | Blackthorn Leaves | Growth 1 |
| <img src="images/blocks/cindral_plant1.png" width="64" height="64" alt="Emberthorn" loading="lazy"> | Emberthorn | `cindral_plant1` | 0.05 | Any | - | - | Emberthorn | Growth 1 |
| <img src="images/blocks/cindral_plant2.png" width="64" height="64" alt="Pyrebloom" loading="lazy"> | Pyrebloom | `cindral_plant2` | 0.05 | Any | - | - | Pyrebloom | Growth 1, Aether 1 |
| <img src="images/blocks/cindral_plant3.png" width="64" height="64" alt="Flarecap" loading="lazy"> | Flarecap | `cindral_plant3` | 0.05 | Any | - | 12 | Flarecap | Growth 1, Aether 2 |
| <img src="images/blocks/cindral_crystal.png" width="64" height="64" alt="Cinderash Crystal" loading="lazy"> | Cinderash Crystal | `cindral_crystal` | 0.5 | Pick | - | 13 | Cinderash Crystal | Flux 1, Aether 2 |

### Glacis

|  | Block | Key | Hardness | Tool | Needs tier | Light | Drops | Traits (as an item) |
|---|---|---|---|---|---|---|---|---|
| <img src="images/blocks/glacis_stone.png" width="64" height="64" alt="Rimestone" loading="lazy"> | Rimestone | `glacis_stone` | 1.5 | Pick | - | - | Broken Rimestone | Mass 2 |
| <img src="images/blocks/glacis_cobble.png" width="64" height="64" alt="Broken Rimestone" loading="lazy"> | Broken Rimestone | `glacis_cobble` | 1.5 | Pick | - | - | Broken Rimestone | Mass 2 |
| <img src="images/blocks/glacis_bricks.png" width="64" height="64" alt="Rimestone Bricks" loading="lazy"> | Rimestone Bricks | `glacis_bricks` | 2 | Pick | - | - | Rimestone Bricks | Mass 2 |
| <img src="images/blocks/glacis_polished.png" width="64" height="64" alt="Polished Rimestone" loading="lazy"> | Polished Rimestone | `glacis_polished` | 2 | Pick | - | - | Polished Rimestone | Mass 2 |
| <img src="images/blocks/glacis_lamp.png" width="64" height="64" alt="Rimestone Lumen" loading="lazy"> | Rimestone Lumen | `glacis_lamp` | 1 | Pick | - | 15 | Rimestone Lumen | Flux 1, Aether 1, Mass 1 |
| <img src="images/blocks/glacis_soil.png" width="64" height="64" alt="Permafrost" loading="lazy"> | Permafrost | `glacis_soil` | 0.6 | Shovel | - | - | Permafrost | Growth 1, Mass 1 |
| <img src="images/blocks/glacis_surface.png" width="64" height="64" alt="Frostcrust" loading="lazy"> | Frostcrust | `glacis_surface` | 0.7 | Shovel | - | 6 | Permafrost | Growth 2, Mass 1 |
| <img src="images/blocks/glacis_sand.png" width="64" height="64" alt="Snowsand" loading="lazy"> | Snowsand | `glacis_sand` | 0.5 | Shovel | - | - | Snowsand | Heat 1, Mass 1 |
| <img src="images/blocks/glacis_log.png" width="64" height="64" alt="Frostpine Log" loading="lazy"> | Frostpine Log | `glacis_log` | 1.2 | Axe | - | - | Frostpine Log | Growth 2, Mass 1 |
| <img src="images/blocks/glacis_planks.png" width="64" height="64" alt="Frostpine Planks" loading="lazy"> | Frostpine Planks | `glacis_planks` | 1 | Axe | - | - | Frostpine Planks | Growth 1, Mass 1 |
| <img src="images/blocks/glacis_leaves.png" width="64" height="64" alt="Frostpine Leaves" loading="lazy"> | Frostpine Leaves | `glacis_leaves` | 0.2 | Any | - | - | Frostpine Leaves | Growth 1 |
| <img src="images/blocks/glacis_log2.png" width="64" height="64" alt="Silverbark Log" loading="lazy"> | Silverbark Log | `glacis_log2` | 1.2 | Axe | - | - | Silverbark Log | Growth 2, Mass 1 |
| <img src="images/blocks/glacis_leaves2.png" width="64" height="64" alt="Silverbark Leaves" loading="lazy"> | Silverbark Leaves | `glacis_leaves2` | 0.2 | Any | - | - | Silverbark Leaves | Growth 1 |
| <img src="images/blocks/glacis_plant1.png" width="64" height="64" alt="Rimegrass" loading="lazy"> | Rimegrass | `glacis_plant1` | 0.05 | Any | - | - | Rimegrass | Growth 1 |
| <img src="images/blocks/glacis_plant2.png" width="64" height="64" alt="Icebloom" loading="lazy"> | Icebloom | `glacis_plant2` | 0.05 | Any | - | - | Icebloom | Growth 1, Aether 1 |
| <img src="images/blocks/glacis_plant3.png" width="64" height="64" alt="Auroracap" loading="lazy"> | Auroracap | `glacis_plant3` | 0.05 | Any | - | 10 | Auroracap | Growth 1, Aether 2 |
| <img src="images/blocks/glacis_crystal.png" width="64" height="64" alt="Frostcrust Crystal" loading="lazy"> | Frostcrust Crystal | `glacis_crystal` | 0.5 | Pick | - | 13 | Frostcrust Crystal | Flux 1, Aether 2 |

### Thornmere

|  | Block | Key | Hardness | Tool | Needs tier | Light | Drops | Traits (as an item) |
|---|---|---|---|---|---|---|---|---|
| <img src="images/blocks/thornmere_stone.png" width="64" height="64" alt="Mirestone" loading="lazy"> | Mirestone | `thornmere_stone` | 1.5 | Pick | - | - | Broken Mirestone | Mass 2 |
| <img src="images/blocks/thornmere_cobble.png" width="64" height="64" alt="Broken Mirestone" loading="lazy"> | Broken Mirestone | `thornmere_cobble` | 1.5 | Pick | - | - | Broken Mirestone | Mass 2 |
| <img src="images/blocks/thornmere_bricks.png" width="64" height="64" alt="Mirestone Bricks" loading="lazy"> | Mirestone Bricks | `thornmere_bricks` | 2 | Pick | - | - | Mirestone Bricks | Mass 2 |
| <img src="images/blocks/thornmere_polished.png" width="64" height="64" alt="Polished Mirestone" loading="lazy"> | Polished Mirestone | `thornmere_polished` | 2 | Pick | - | - | Polished Mirestone | Mass 2 |
| <img src="images/blocks/thornmere_lamp.png" width="64" height="64" alt="Mirestone Lumen" loading="lazy"> | Mirestone Lumen | `thornmere_lamp` | 1 | Pick | - | 15 | Mirestone Lumen | Flux 1, Aether 1, Mass 1 |
| <img src="images/blocks/thornmere_soil.png" width="64" height="64" alt="Bogmuck" loading="lazy"> | Bogmuck | `thornmere_soil` | 0.6 | Shovel | - | - | Bogmuck | Growth 1, Mass 1 |
| <img src="images/blocks/thornmere_surface.png" width="64" height="64" alt="Bogturf" loading="lazy"> | Bogturf | `thornmere_surface` | 0.7 | Shovel | - | 6 | Bogmuck | Growth 2, Mass 1 |
| <img src="images/blocks/thornmere_sand.png" width="64" height="64" alt="Silt" loading="lazy"> | Silt | `thornmere_sand` | 0.5 | Shovel | - | - | Silt | Heat 1, Mass 1 |
| <img src="images/blocks/thornmere_log.png" width="64" height="64" alt="Thornwood Log" loading="lazy"> | Thornwood Log | `thornmere_log` | 1.2 | Axe | - | - | Thornwood Log | Growth 2, Mass 1 |
| <img src="images/blocks/thornmere_planks.png" width="64" height="64" alt="Thornwood Planks" loading="lazy"> | Thornwood Planks | `thornmere_planks` | 1 | Axe | - | - | Thornwood Planks | Growth 1, Mass 1 |
| <img src="images/blocks/thornmere_leaves.png" width="64" height="64" alt="Thornwood Leaves" loading="lazy"> | Thornwood Leaves | `thornmere_leaves` | 0.2 | Any | - | - | Thornwood Leaves | Growth 1 |
| <img src="images/blocks/thornmere_log2.png" width="64" height="64" alt="Sporetrunk Log" loading="lazy"> | Sporetrunk Log | `thornmere_log2` | 1.2 | Axe | - | - | Sporetrunk Log | Growth 2, Mass 1 |
| <img src="images/blocks/thornmere_leaves2.png" width="64" height="64" alt="Sporetrunk Leaves" loading="lazy"> | Sporetrunk Leaves | `thornmere_leaves2` | 0.2 | Any | - | - | Sporetrunk Leaves | Growth 1 |
| <img src="images/blocks/thornmere_plant1.png" width="64" height="64" alt="Venomreed" loading="lazy"> | Venomreed | `thornmere_plant1` | 0.05 | Any | - | - | Venomreed | Growth 1 |
| <img src="images/blocks/thornmere_plant2.png" width="64" height="64" alt="Plaguelily" loading="lazy"> | Plaguelily | `thornmere_plant2` | 0.05 | Any | - | - | Plaguelily | Growth 1, Aether 1 |
| <img src="images/blocks/thornmere_plant3.png" width="64" height="64" alt="Sporeglow" loading="lazy"> | Sporeglow | `thornmere_plant3` | 0.05 | Any | - | 9 | Sporeglow | Growth 1, Aether 2 |
| <img src="images/blocks/thornmere_crystal.png" width="64" height="64" alt="Bogturf Crystal" loading="lazy"> | Bogturf Crystal | `thornmere_crystal` | 0.5 | Pick | - | 13 | Bogturf Crystal | Flux 1, Aether 2 |

### Vael

|  | Block | Key | Hardness | Tool | Needs tier | Light | Drops | Traits (as an item) |
|---|---|---|---|---|---|---|---|---|
| <img src="images/blocks/vael_stone.png" width="64" height="64" alt="Moonrock" loading="lazy"> | Moonrock | `vael_stone` | 1.5 | Pick | - | - | Broken Moonrock | Mass 2 |
| <img src="images/blocks/vael_cobble.png" width="64" height="64" alt="Broken Moonrock" loading="lazy"> | Broken Moonrock | `vael_cobble` | 1.5 | Pick | - | - | Broken Moonrock | Mass 2 |
| <img src="images/blocks/vael_bricks.png" width="64" height="64" alt="Moonrock Bricks" loading="lazy"> | Moonrock Bricks | `vael_bricks` | 2 | Pick | - | - | Moonrock Bricks | Mass 2 |
| <img src="images/blocks/vael_polished.png" width="64" height="64" alt="Polished Moonrock" loading="lazy"> | Polished Moonrock | `vael_polished` | 2 | Pick | - | - | Polished Moonrock | Mass 2 |
| <img src="images/blocks/vael_lamp.png" width="64" height="64" alt="Moonrock Lumen" loading="lazy"> | Moonrock Lumen | `vael_lamp` | 1 | Pick | - | 15 | Moonrock Lumen | Flux 1, Aether 1, Mass 1 |
| <img src="images/blocks/vael_soil.png" width="64" height="64" alt="Dustbed" loading="lazy"> | Dustbed | `vael_soil` | 0.6 | Shovel | - | - | Dustbed | Growth 1, Mass 1 |
| <img src="images/blocks/vael_surface.png" width="64" height="64" alt="Regolith" loading="lazy"> | Regolith | `vael_surface` | 0.7 | Shovel | - | 6 | Dustbed | Growth 2, Mass 1 |
| <img src="images/blocks/vael_sand.png" width="64" height="64" alt="Silvermeal" loading="lazy"> | Silvermeal | `vael_sand` | 0.5 | Shovel | - | - | Silvermeal | Heat 1, Mass 1 |
| <img src="images/blocks/vael_log.png" width="64" height="64" alt="Lunewood Log" loading="lazy"> | Lunewood Log | `vael_log` | 1.2 | Axe | - | - | Lunewood Log | Growth 2, Mass 1 |
| <img src="images/blocks/vael_planks.png" width="64" height="64" alt="Lunewood Planks" loading="lazy"> | Lunewood Planks | `vael_planks` | 1 | Axe | - | - | Lunewood Planks | Growth 1, Mass 1 |
| <img src="images/blocks/vael_leaves.png" width="64" height="64" alt="Lunewood Leaves" loading="lazy"> | Lunewood Leaves | `vael_leaves` | 0.2 | Any | - | - | Lunewood Leaves | Growth 1 |
| <img src="images/blocks/vael_log2.png" width="64" height="64" alt="Shardbark Log" loading="lazy"> | Shardbark Log | `vael_log2` | 1.2 | Axe | - | - | Shardbark Log | Growth 2, Mass 1 |
| <img src="images/blocks/vael_leaves2.png" width="64" height="64" alt="Shardbark Leaves" loading="lazy"> | Shardbark Leaves | `vael_leaves2` | 0.2 | Any | - | - | Shardbark Leaves | Growth 1 |
| <img src="images/blocks/vael_plant1.png" width="64" height="64" alt="Moonmoss" loading="lazy"> | Moonmoss | `vael_plant1` | 0.05 | Any | - | - | Moonmoss | Growth 1 |
| <img src="images/blocks/vael_plant2.png" width="64" height="64" alt="Tidelily" loading="lazy"> | Tidelily | `vael_plant2` | 0.05 | Any | - | - | Tidelily | Growth 1, Aether 1 |
| <img src="images/blocks/vael_plant3.png" width="64" height="64" alt="Starglass Bud" loading="lazy"> | Starglass Bud | `vael_plant3` | 0.05 | Any | - | 13 | Starglass Bud | Growth 1, Aether 2 |
| <img src="images/blocks/vael_crystal.png" width="64" height="64" alt="Regolith Crystal" loading="lazy"> | Regolith Crystal | `vael_crystal` | 0.5 | Pick | - | 13 | Regolith Crystal | Flux 1, Aether 2 |

### Aetherreach

|  | Block | Key | Hardness | Tool | Needs tier | Light | Drops | Traits (as an item) |
|---|---|---|---|---|---|---|---|---|
| <img src="images/blocks/aetherreach_stone.png" width="64" height="64" alt="Cloudstone" loading="lazy"> | Cloudstone | `aetherreach_stone` | 1.5 | Pick | - | - | Broken Cloudstone | Mass 2 |
| <img src="images/blocks/aetherreach_cobble.png" width="64" height="64" alt="Broken Cloudstone" loading="lazy"> | Broken Cloudstone | `aetherreach_cobble` | 1.5 | Pick | - | - | Broken Cloudstone | Mass 2 |
| <img src="images/blocks/aetherreach_bricks.png" width="64" height="64" alt="Cloudstone Bricks" loading="lazy"> | Cloudstone Bricks | `aetherreach_bricks` | 2 | Pick | - | - | Cloudstone Bricks | Mass 2 |
| <img src="images/blocks/aetherreach_polished.png" width="64" height="64" alt="Polished Cloudstone" loading="lazy"> | Polished Cloudstone | `aetherreach_polished` | 2 | Pick | - | - | Polished Cloudstone | Mass 2 |
| <img src="images/blocks/aetherreach_lamp.png" width="64" height="64" alt="Cloudstone Lumen" loading="lazy"> | Cloudstone Lumen | `aetherreach_lamp` | 1 | Pick | - | 15 | Cloudstone Lumen | Flux 1, Aether 1, Mass 1 |
| <img src="images/blocks/aetherreach_soil.png" width="64" height="64" alt="Skyloam" loading="lazy"> | Skyloam | `aetherreach_soil` | 0.6 | Shovel | - | - | Skyloam | Growth 1, Mass 1 |
| <img src="images/blocks/aetherreach_surface.png" width="64" height="64" alt="Skyturf" loading="lazy"> | Skyturf | `aetherreach_surface` | 0.7 | Shovel | - | 6 | Skyloam | Growth 2, Mass 1 |
| <img src="images/blocks/aetherreach_sand.png" width="64" height="64" alt="Starmeal" loading="lazy"> | Starmeal | `aetherreach_sand` | 0.5 | Shovel | - | - | Starmeal | Heat 1, Mass 1 |
| <img src="images/blocks/aetherreach_log.png" width="64" height="64" alt="Aerwood Log" loading="lazy"> | Aerwood Log | `aetherreach_log` | 1.2 | Axe | - | - | Aerwood Log | Growth 2, Mass 1 |
| <img src="images/blocks/aetherreach_planks.png" width="64" height="64" alt="Aerwood Planks" loading="lazy"> | Aerwood Planks | `aetherreach_planks` | 1 | Axe | - | - | Aerwood Planks | Growth 1, Mass 1 |
| <img src="images/blocks/aetherreach_leaves.png" width="64" height="64" alt="Aerwood Leaves" loading="lazy"> | Aerwood Leaves | `aetherreach_leaves` | 0.2 | Any | - | - | Aerwood Leaves | Growth 1 |
| <img src="images/blocks/aetherreach_log2.png" width="64" height="64" alt="Galebark Log" loading="lazy"> | Galebark Log | `aetherreach_log2` | 1.2 | Axe | - | - | Galebark Log | Growth 2, Mass 1 |
| <img src="images/blocks/aetherreach_leaves2.png" width="64" height="64" alt="Galebark Leaves" loading="lazy"> | Galebark Leaves | `aetherreach_leaves2` | 0.2 | Any | - | - | Galebark Leaves | Growth 1 |
| <img src="images/blocks/aetherreach_plant1.png" width="64" height="64" alt="Zephyr Moss" loading="lazy"> | Zephyr Moss | `aetherreach_plant1` | 0.05 | Any | - | - | Zephyr Moss | Growth 1 |
| <img src="images/blocks/aetherreach_plant2.png" width="64" height="64" alt="Skybloom" loading="lazy"> | Skybloom | `aetherreach_plant2` | 0.05 | Any | - | - | Skybloom | Growth 1, Aether 1 |
| <img src="images/blocks/aetherreach_plant3.png" width="64" height="64" alt="Halo Bud" loading="lazy"> | Halo Bud | `aetherreach_plant3` | 0.05 | Any | - | 11 | Halo Bud | Growth 1, Aether 2 |
| <img src="images/blocks/aetherreach_crystal.png" width="64" height="64" alt="Skyturf Crystal" loading="lazy"> | Skyturf Crystal | `aetherreach_crystal` | 0.5 | Pick | - | 13 | Skyturf Crystal | Flux 1, Aether 2 |

### The Hollow

|  | Block | Key | Hardness | Tool | Needs tier | Light | Drops | Traits (as an item) |
|---|---|---|---|---|---|---|---|---|
| <img src="images/blocks/hollow_stone.png" width="64" height="64" alt="Nullrock" loading="lazy"> | Nullrock | `hollow_stone` | 1.5 | Pick | - | - | Broken Nullrock | Mass 2 |
| <img src="images/blocks/hollow_cobble.png" width="64" height="64" alt="Broken Nullrock" loading="lazy"> | Broken Nullrock | `hollow_cobble` | 1.5 | Pick | - | - | Broken Nullrock | Mass 2 |
| <img src="images/blocks/hollow_bricks.png" width="64" height="64" alt="Nullrock Bricks" loading="lazy"> | Nullrock Bricks | `hollow_bricks` | 2 | Pick | - | - | Nullrock Bricks | Mass 2 |
| <img src="images/blocks/hollow_polished.png" width="64" height="64" alt="Polished Nullrock" loading="lazy"> | Polished Nullrock | `hollow_polished` | 2 | Pick | - | - | Polished Nullrock | Mass 2 |
| <img src="images/blocks/hollow_lamp.png" width="64" height="64" alt="Nullrock Lumen" loading="lazy"> | Nullrock Lumen | `hollow_lamp` | 1 | Pick | - | 15 | Nullrock Lumen | Flux 1, Aether 1, Mass 1 |
| <img src="images/blocks/hollow_soil.png" width="64" height="64" alt="Voidsilt" loading="lazy"> | Voidsilt | `hollow_soil` | 0.6 | Shovel | - | - | Voidsilt | Growth 1, Mass 1 |
| <img src="images/blocks/hollow_surface.png" width="64" height="64" alt="Riftcrust" loading="lazy"> | Riftcrust | `hollow_surface` | 0.7 | Shovel | - | 6 | Voidsilt | Growth 2, Mass 1 |
| <img src="images/blocks/hollow_sand.png" width="64" height="64" alt="Ashglass" loading="lazy"> | Ashglass | `hollow_sand` | 0.5 | Shovel | - | - | Ashglass | Heat 1, Mass 1 |
| <img src="images/blocks/hollow_log.png" width="64" height="64" alt="Hollowbark Log" loading="lazy"> | Hollowbark Log | `hollow_log` | 1.2 | Axe | - | - | Hollowbark Log | Growth 2, Mass 1 |
| <img src="images/blocks/hollow_planks.png" width="64" height="64" alt="Hollowbark Planks" loading="lazy"> | Hollowbark Planks | `hollow_planks` | 1 | Axe | - | - | Hollowbark Planks | Growth 1, Mass 1 |
| <img src="images/blocks/hollow_leaves.png" width="64" height="64" alt="Hollowbark Leaves" loading="lazy"> | Hollowbark Leaves | `hollow_leaves` | 0.2 | Any | - | - | Hollowbark Leaves | Growth 1 |
| <img src="images/blocks/hollow_log2.png" width="64" height="64" alt="Riftspire Log" loading="lazy"> | Riftspire Log | `hollow_log2` | 1.2 | Axe | - | - | Riftspire Log | Growth 2, Mass 1 |
| <img src="images/blocks/hollow_leaves2.png" width="64" height="64" alt="Riftspire Leaves" loading="lazy"> | Riftspire Leaves | `hollow_leaves2` | 0.2 | Any | - | - | Riftspire Leaves | Growth 1 |
| <img src="images/blocks/hollow_plant1.png" width="64" height="64" alt="Rift Sedge" loading="lazy"> | Rift Sedge | `hollow_plant1` | 0.05 | Any | - | - | Rift Sedge | Growth 1 |
| <img src="images/blocks/hollow_plant2.png" width="64" height="64" alt="Riftbloom" loading="lazy"> | Riftbloom | `hollow_plant2` | 0.05 | Any | - | - | Riftbloom | Growth 1, Aether 1 |
| <img src="images/blocks/hollow_plant3.png" width="64" height="64" alt="Nullbud" loading="lazy"> | Nullbud | `hollow_plant3` | 0.05 | Any | - | 12 | Nullbud | Growth 1, Aether 2 |
| <img src="images/blocks/hollow_crystal.png" width="64" height="64" alt="Riftcrust Crystal" loading="lazy"> | Riftcrust Crystal | `hollow_crystal` | 0.5 | Pick | - | 13 | Riftcrust Crystal | Flux 1, Aether 2 |

### Solace Heart

|  | Block | Key | Hardness | Tool | Needs tier | Light | Drops | Traits (as an item) |
|---|---|---|---|---|---|---|---|---|
| <img src="images/blocks/heart_stone.png" width="64" height="64" alt="Coronal Rock" loading="lazy"> | Coronal Rock | `heart_stone` | 1.5 | Pick | - | - | Broken Coronal Rock | Mass 2 |
| <img src="images/blocks/heart_cobble.png" width="64" height="64" alt="Broken Coronal Rock" loading="lazy"> | Broken Coronal Rock | `heart_cobble` | 1.5 | Pick | - | - | Broken Coronal Rock | Mass 2 |
| <img src="images/blocks/heart_bricks.png" width="64" height="64" alt="Coronal Rock Bricks" loading="lazy"> | Coronal Rock Bricks | `heart_bricks` | 2 | Pick | - | - | Coronal Rock Bricks | Mass 2 |
| <img src="images/blocks/heart_polished.png" width="64" height="64" alt="Polished Coronal Rock" loading="lazy"> | Polished Coronal Rock | `heart_polished` | 2 | Pick | - | - | Polished Coronal Rock | Mass 2 |
| <img src="images/blocks/heart_lamp.png" width="64" height="64" alt="Coronal Rock Lumen" loading="lazy"> | Coronal Rock Lumen | `heart_lamp` | 1 | Pick | - | 15 | Coronal Rock Lumen | Flux 1, Aether 1, Mass 1 |
| <img src="images/blocks/heart_soil.png" width="64" height="64" alt="Slagbed" loading="lazy"> | Slagbed | `heart_soil` | 0.6 | Shovel | - | - | Slagbed | Growth 1, Mass 1 |
| <img src="images/blocks/heart_surface.png" width="64" height="64" alt="Sunscale" loading="lazy"> | Sunscale | `heart_surface` | 0.7 | Shovel | - | 6 | Slagbed | Growth 2, Mass 1 |
| <img src="images/blocks/heart_sand.png" width="64" height="64" alt="Stardust" loading="lazy"> | Stardust | `heart_sand` | 0.5 | Shovel | - | - | Stardust | Heat 1, Mass 1 |
| <img src="images/blocks/heart_log.png" width="64" height="64" alt="Goldbark Log" loading="lazy"> | Goldbark Log | `heart_log` | 1.2 | Axe | - | - | Goldbark Log | Growth 2, Mass 1 |
| <img src="images/blocks/heart_planks.png" width="64" height="64" alt="Goldbark Planks" loading="lazy"> | Goldbark Planks | `heart_planks` | 1 | Axe | - | - | Goldbark Planks | Growth 1, Mass 1 |
| <img src="images/blocks/heart_leaves.png" width="64" height="64" alt="Goldbark Leaves" loading="lazy"> | Goldbark Leaves | `heart_leaves` | 0.2 | Any | - | - | Goldbark Leaves | Growth 1 |
| <img src="images/blocks/heart_log2.png" width="64" height="64" alt="Flarebark Log" loading="lazy"> | Flarebark Log | `heart_log2` | 1.2 | Axe | - | - | Flarebark Log | Growth 2, Mass 1 |
| <img src="images/blocks/heart_leaves2.png" width="64" height="64" alt="Flarebark Leaves" loading="lazy"> | Flarebark Leaves | `heart_leaves2` | 0.2 | Any | - | - | Flarebark Leaves | Growth 1 |
| <img src="images/blocks/heart_plant1.png" width="64" height="64" alt="Corona Sprig" loading="lazy"> | Corona Sprig | `heart_plant1` | 0.05 | Any | - | - | Corona Sprig | Growth 1 |
| <img src="images/blocks/heart_plant2.png" width="64" height="64" alt="Sunflare" loading="lazy"> | Sunflare | `heart_plant2` | 0.05 | Any | - | - | Sunflare | Growth 1, Aether 1 |
| <img src="images/blocks/heart_plant3.png" width="64" height="64" alt="Dawnbud" loading="lazy"> | Dawnbud | `heart_plant3` | 0.05 | Any | - | 15 | Dawnbud | Growth 1, Aether 2 |
| <img src="images/blocks/heart_crystal.png" width="64" height="64" alt="Sunscale Crystal" loading="lazy"> | Sunscale Crystal | `heart_crystal` | 0.5 | Pick | - | 13 | Sunscale Crystal | Flux 1, Aether 2 |
