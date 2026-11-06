# Combat

## Fighting

| Attack | Damage | Cooldown |
|---|---|---|
| Bare hands | 1.5 | 0.55 s |
| Blade | The blade's damage, with quality and affixes | 0.5 s, divided by its speed bonus |
| Other tools | The tool's damage, with quality and affixes | 0.7 s, divided by its speed bonus |

Perks then multiply the damage. Hits have a 5% chance to be critical, plus any from Keen Eye, and a critical does 1.75x damage.

Spells are on [Magic and Spells](Magic-and-Spells). Tool and armor stats are on [Tools and Armor](Tools-and-Armor).

## Taking damage

`damage taken = damage * 20 / (20 + armor * 1.5)`

So 10 armor removes about 43% of a hit, and 40 armor removes 75%. Hazards and falling out of the world ignore armor.

**Armor wears down.** Each hit from a creature takes one point of durability from one piece you're wearing, chosen at random, and a piece at zero shatters. Hazards, lava, falling and Crucible bursts don't wear it. Sturdy and Self-repairing affixes make it last longer.

- Health returns on its own 6 seconds after you were last hurt.
- Food heals immediately.
- Leveling up fully restores health and Aether.

## Dying

You lose 15% of your progress toward the next level. You keep your level and all your items. You come back at your Bedroll for that world if you've set one, in the vault on Aurelle, or at the arrival platform on other worlds.

## Mob behavior

**Passive** mobs run from whoever hits them. **Neutral** mobs ignore you until hit. **Hostile** mobs attack on sight, from 14 to 26 blocks away depending on the species.

| Attack style | What it does |
|---|---|
| Melee | Hits and knocks you back at close range |
| Charge | Dashes at you from up to 11 blocks away, or hits for 0.7x damage at close range |
| Ranged | Fires a single shot for 0.8x damage, and backs away if you get close |
| Spread | Fires three shots in a fan for 0.6x damage each |
| Lob | Throws an arcing explosive for 1.3x damage, in a radius of 3.2 |
| Explode | Stays close for 0.9 seconds, then detonates for up to 2.2x damage in a radius of 4.5 and dies |
| Leap | Jumps at you from up to 8 blocks away |
| Summon | Calls copies of itself at half health, up to 5 at a time |
| Aura | Hurts anyone within 3 blocks for 0.3x damage, twice a second. About a third of Wisps use this |

Mob pathfinding is simple steering. They walk at you, jump over one-block walls, and can be stopped by larger obstacles.

## Boss fights

Any boss with an altar waits there until woken. See [Bosses](Bosses) for the full list.

- **Wardens** wake with a right-click on their altar.
- **Lair bosses** need a Sigil of Challenge, which is used up.
- If everyone goes more than 70 blocks away for 45 seconds, the boss leaves and the altar resets.

### Phases

A boss has 2 to 4 phases, split evenly across its health. Each new phase makes it say a line, immediately fires a Nova, and makes it act 22% faster. Its projectile counts also grow by 30% per phase.

### Moves

A boss uses its moves in a fixed order, repeating. **Watch for rings on the ground**, because they mark where a strike will land.

| Move | What it does | Warning | Damage | Time until next move |
|---|---|---|---|---|
| Charge | Dashes at 4x speed with knockback | A beam shows the line | 1x | 2.6 s |
| Slam | Leaps at you, then strikes a radius of 7 | A ring, 1.1 s | 1.3x | 3 s |
| Fan | A spread of 7 fast shots | None | 0.6x each | 2.4 s |
| Nova | 20 shots in all directions | None | 0.55x each | 3 s |
| Barrage | A burst of 6 aimed shots | None | 0.55x each | 2.2 s |
| Summon | Calls 2 or more allies, up to 7 alive | None | - | 3.4 s |
| Meteor | 4 strikes, the first right where you stand, radius 4 | Rings, 1.3 s or more | 1.1x | 3 s |
| Blink | Teleports behind you and strikes a radius of 5 | A ring, 0.7 s | 1x | 2.4 s |
| Vortex | Pulls players within 40 blocks toward it, then strikes around itself | A ring, 1.1 s | 1.1x | 3.2 s |
| Rage | Acts 30% faster for 7 seconds | An explosion | - | 1.2 s |
| Lance | 5 very fast shots in a line | A beam shows the line | 0.65x each | 2.4 s |
| Roots | Strikes a small radius where you stand | A ring, 0.9 s | 0.9x | 2 s |

Standing next to a boss also earns you a melee hit at 0.8x damage, with knockback, every 1.2 seconds.

### Rewards

Everyone who hit the boss or was within 60 blocks at its death gets the XP and the quest credit. This suits co-op, because nobody has to land the last hit.
