# Leveling and Perks

Your character level goes up to 200, and each level earns points to spend across six mastery tracks. Press K to open the Mastery screen.

## Levels

- **XP to the next level:** `40 * level ^ 1.45`.
- **Perk points earned in total:** `level - 1 + level / 10`, so one per level plus a bonus point every ten levels.
- **Base health:** `30 + 1.6` per level after the first.
- **Base Aether:** `40 + 1` per level after the first.
- Leveling up fully restores health and Aether.
- Dying costs 15% of the XP you've earned toward your next level. You keep your level and your items.

| Level | XP for next level | Total XP from level 1 | Perk points so far | Base health | Base Aether |
|---|---|---|---|---|---|
| 1 | 40 | 0 | 0 | 30 | 40 |
| 2 | 109 | 40 | 1 | 31.6 | 41 |
| 3 | 196 | 149 | 2 | 33.2 | 42 |
| 5 | 412 | 643 | 4 | 36.4 | 44 |
| 10 | 1,127 | 4,046 | 10 | 44.4 | 49 |
| 12 | 1,468 | 6,467 | 12 | 47.6 | 51 |
| 20 | 3,080 | 23,612 | 21 | 60.4 | 59 |
| 24 | 4,012 | 37,304 | 25 | 66.8 | 63 |
| 30 | 5,544 | 65,130 | 32 | 76.4 | 69 |
| 40 | 8,414 | 133,182 | 43 | 92.4 | 79 |
| 50 | 11,629 | 231,526 | 54 | 108.4 | 89 |
| 60 | 15,148 | 363,417 | 65 | 124.4 | 99 |
| 75 | 20,936 | 630,432 | 81 | 148.4 | 114 |
| 100 | 31,773 | 1,280,963 | 109 | 188.4 | 139 |
| 150 | 57,199 | 3,473,381 | 164 | 268.4 | 189 |
| 199 | 86,178 | 6,956,634 | 217 | 346.8 | 238 |
| 200 | Maximum | 7,042,812 | 219 | 348.4 | 239 |

## Perks

**Needs** is the number of points you must already have spent in that track. **After** is a perk you must own at least one rank of.

### Might

| Perk | Id | Per rank | Max rank | Needs | After |
|---|---|---|---|---|---|
| Sharp Edge | `sharp_edge` | +6% melee damage | 5 | 0 | - |
| Thick Skin | `thick_skin` | +1 armor | 5 | 0 | - |
| Keen Eye | `keen_eye` | +3% critical chance | 5 | 2 | Sharp Edge |
| Giant Slayer | `giant_slayer` | +10% melee damage | 5 | 5 | Keen Eye |
| Iron Hide | `iron_hide` | +2 armor | 5 | 5 | Thick Skin |

### Delving

| Perk | Id | Per rank | Max rank | Needs | After |
|---|---|---|---|---|---|
| Swift Pick | `swift_pick` | +8% mining speed | 5 | 0 | - |
| Long Arm | `long_arm` | +0.5 block reach | 3 | 0 | - |
| Prospector | `prospector` | +5% extra ore chance | 5 | 2 | Swift Pick |
| Lodestone Sense | `lodestone` | +1.5 block pickup range | 4 | 3 | - |
| Deep Core | `deep_core` | +15% mining speed | 5 | 5 | Prospector |

### Artifice

| Perk | Id | Per rank | Max rank | Needs | After |
|---|---|---|---|---|---|
| Steady Hand | `steady_hand` | +3 Crucible quality | 5 | 0 | - |
| Overclock | `overclock` | +6% machine speed | 5 | 0 | - |
| Master Formula | `master_formula` | +5 Crucible quality | 5 | 3 | Steady Hand |
| Hyperthread | `hyperthread` | +12% machine speed | 5 | 5 | Overclock |

### Arcana

| Perk | Id | Per rank | Max rank | Needs | After |
|---|---|---|---|---|---|
| Deep Well | `deep_well` | +15 max Aether | 5 | 0 | - |
| Attunement | `attunement` | +25% Aether regeneration | 5 | 0 | - |
| Spellforce | `spellforce` | +8% spell power | 5 | 2 | Deep Well |
| Archmage | `archmage` | +15% spell power | 5 | 5 | Spellforce |

### Voyaging

| Perk | Id | Per rank | Max rank | Needs | After |
|---|---|---|---|---|---|
| Quick Step | `quick_step` | +4% move speed | 5 | 0 | - |
| Spring Heel | `spring_heel` | +6% jump height | 3 | 0 | - |
| Hardy Traveller | `hardy_traveller` | +10% hazard resistance | 5 | 2 | Quick Step |

### Vitality

| Perk | Id | Per rank | Max rank | Needs | After |
|---|---|---|---|---|---|
| Big Heart | `big_heart` | +4 max health | 10 | 0 | - |
| Second Wind | `second_wind` | +30% health regeneration | 5 | 0 | - |
| Unkillable | `unkillable` | +12 max health | 5 | 5 | Big Heart |

Fully ranking every perk takes 120 points, which a character reaches at level 110. Before then, your choices matter.
