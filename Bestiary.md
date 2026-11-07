# Bestiary

1,440 mob species: 160 on each story world. A species is computed from its id on demand, so the list costs no memory until a creature is actually met. See [Combat](Combat) for how each attack style behaves.

## By world

| World | Species | Levels | Health | Damage | Passive | Neutral | Hostile | Night-only |
|---|---|---|---|---|---|---|---|---|
| [Aurelle](Mobs-Aurelle) | 160 | 1 to 14 | 7 to 69 | 2 to 8.5 | 22 | 26 | 112 | 52 |
| [The Underlight](Mobs-The-Underlight) | 160 | 13 to 26 | 28 to 172 | 8 to 14.5 | 22 | 26 | 112 | 0 |
| [Cindral](Mobs-Cindral) | 160 | 25 to 38 | 46 to 273 | 14 to 20.5 | 22 | 26 | 112 | 0 |
| [Glacis](Mobs-Glacis) | 160 | 37 to 50 | 63 to 390 | 20 to 26.5 | 22 | 26 | 112 | 0 |
| [Thornmere](Mobs-Thornmere) | 160 | 37 to 50 | 65 to 415 | 20 to 26.5 | 22 | 26 | 112 | 0 |
| [Vael](Mobs-Vael) | 160 | 49 to 62 | 78 to 475 | 26 to 32.5 | 22 | 26 | 112 | 0 |
| [Aetherreach](Mobs-Aetherreach) | 160 | 61 to 74 | 94 to 584 | 32 to 38.5 | 22 | 26 | 112 | 60 |
| [The Hollow](Mobs-The-Hollow) | 160 | 73 to 86 | 108 to 687 | 38 to 44.5 | 22 | 26 | 112 | 0 |
| [Solace Heart](Mobs-Solace-Heart) | 160 | 85 to 98 | 129 to 862 | 44 to 50.5 | 22 | 26 | 112 | 0 |

## Body plans

A body plan decides how a creature moves and fights. Each plan has six families, which decide what it looks like.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Body plan | Families | Species | Movement | Attack styles it can roll |
|---|---|---|---|---|---|
| <a href="images/mobs/10000.png"><img src="images/mobs/10000.png" width="64" height="64" alt="Amber Stalker"></a> | Biped | Husk, Raider, Shambler, Skirmisher, Stalker, Warden | 144 | Walk | Melee, Ranged |
| <a href="images/mobs/10008.png"><img src="images/mobs/10008.png" width="64" height="64" alt="Amber Hound"></a> | Quadruped | Boar, Grazer, Hound, Lynx, Prowler, Ram | 144 | Walk | Melee |
| <a href="images/mobs/10016.png"><img src="images/mobs/10016.png" width="64" height="64" alt="Amber Crawler"></a> | Spider | Crawler, Lurker, Scrabbler, Skitter, Tickling, Weaver | 144 | Walk | Melee |
| <a href="images/mobs/10024.png"><img src="images/mobs/10024.png" width="64" height="64" alt="Amber Serpent"></a> | Serpent | Coil, Eel, Lasher, Serpent, Sidewinder, Wyrmling | 144 | Walk | Melee, Ranged |
| <a href="images/mobs/10032.png"><img src="images/mobs/10032.png" width="64" height="64" alt="Amber Jelly"></a> | Floater | Bladder, Drifter, Gasbag, Jelly, Lantern, Medusa | 144 | Float | Ranged, Spread |
| <a href="images/mobs/10040.png"><img src="images/mobs/10040.png" width="64" height="64" alt="Amber Kestrel"></a> | Flyer | Bat, Glider, Kestrel, Moth, Shrike, Vulture | 144 | Fly | Charge, Ranged |
| <a href="images/mobs/10048.png"><img src="images/mobs/10048.png" width="64" height="64" alt="Amber Ooze"></a> | Slime | Blob, Gel, Glob, Mass, Ooze, Slick | 72 | Hop | Melee, Explode |
| <a href="images/mobs/10056.png"><img src="images/mobs/10056.png" width="64" height="64" alt="Amber Golem"></a> | Golem | Bulwark, Construct, Golem, Monolith, Sentinel, Titan-Spawn | 72 | Walk | Melee, Lob |
| <a href="images/mobs/10064.png"><img src="images/mobs/10064.png" width="64" height="64" alt="Amber Beetle"></a> | Beetle | Beetle, Borer, Carapace, Mite, Scarab, Weevil | 72 | Walk | Melee, Charge |
| <a href="images/mobs/10072.png"><img src="images/mobs/10072.png" width="64" height="64" alt="Amber Hopper"></a> | Hopper | Bounder, Hopper, Kit, Leaper, Springer, Toad | 72 | Hop | Leap |
| <a href="images/mobs/10080.png"><img src="images/mobs/10080.png" width="64" height="64" alt="Amber Treant"></a> | Treant | Bramble, Rootling, Sapling, Stump, Thicket, Treant | 72 | Walk | Melee, Summon |
| <a href="images/mobs/10088.png"><img src="images/mobs/10088.png" width="64" height="64" alt="Amber Wisp"></a> | Wisp | Flicker, Mote, Shade, Spark, Sprite, Wisp | 72 | Float | Ranged, Spread, Aura |
| <a href="images/mobs/10096.png"><img src="images/mobs/10096.png" width="64" height="64" alt="Amber Crab"></a> | Crab | Clawling, Crab, Pincer, Reefer, Scuttler, Shellback | 72 | Walk | Melee, Charge |
| <a href="images/mobs/10104.png"><img src="images/mobs/10104.png" width="64" height="64" alt="Amber Drake"></a> | Drake | Basilisk, Drake, Hatchling, Raptor, Saurian, Wyvern | 72 | Walk | Charge, Spread |

## How a species is built

- **Id:** `(world + 1) * 10000 + index`, with an index from 0 to 159. These are the numbers the `/mob` command takes.
- **Name:** a world word and the species' family. Names are unique within a world.
- **Level:** starts at `(tier - 1) * 12 + 1` for the world and rises by up to 13 with the index.
- **Health:** `(6 + level * 3.4) * size`, then x1.6 for Golems and x0.7 for Wisps.
- **Damage:** `1.5 + level * 0.5`.
- **XP:** `4 + level * 2.2`.
- **Mood:** by the last digit of the index, 0 and 1 are Passive, 2 is Neutral and the rest are Hostile. Slimes, Spiders, Golems and Wisps are never Passive.
- **Night-only:** half of the hostile species on worlds with a normal day and no hazard.
- **Body:** each of the 84 families has its own design and several body forms. On top of that, a species gets its own build (long or squat, front-heavy or hunched), one or two large features such as extra heads, a sail or a shell, and whatever its world grows: ice on Glacis, magma plates on Cindral, floating shards in the Hollow.
- **Skin:** every species has its own painted texture, including its face and any wing, shell or fin markings, using colors chosen for its world.
- **Face:** peaceful species have gentle eyes and no fangs. Hostile species are more likely to have glowing eyes and bared teeth.
- **Looks and stats:** a species' family, build and skin don't affect its stats. The size in the health formula is rolled separately, though it also scales the body.

## Drops

| Drop | Chance | Depends on |
|---|---|---|
| Body part (1 to 2) | 70% | Body plan: Hide for Quadrupeds, Hoppers and Flyers; Fang for Spiders, Beetles and Crabs; Ichor for Slimes, Floaters and Serpents; Spark for Wisps; Bone otherwise |
| World part (1) | 25% + 2% per world tier | World: Spark on Aurelle and the Underlight, Ember on Cindral, Frostcore on Glacis, Sporesac on Thornmere, Starscale on Vael and Aetherreach, Voidscale on the Hollow and Solace Heart |
| Star Mote (1) | 3% + 0.4% per world tier | Every species |
| Beast Jerky or Plant Fiber (1 to 2) | 25% | Jerky from Quadrupeds and Hoppers, Fiber from the rest |

## Spawning

- Each player can have up to 18 mobs within 120 blocks. New ones appear 22 to 56 blocks away.
- Hostile mobs are far more likely at night, in caves, and on worlds that are always dark or hazardous.
- Aurelle keeps a safe zone around the vault until you reach level 3.
- Mobs despawn when no player is within 130 blocks for 20 seconds, or if they've existed for 400 seconds with nobody near.
