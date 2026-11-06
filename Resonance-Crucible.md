# Resonance Crucible

The Crucible replaces a fixed crafting grid. Instead of copying a pattern, you balance the traits of whatever materials you put in. Different mixes can make the same item, and how you made it decides how good it is.

## The six traits

Every material carries some of **Heat, Flux, Growth, Void, Aether** and **Mass**. Hover over an item to read them, or see [Materials and Traits](Materials-and-Traits).

## How a brew works

1. Right-click a Crucible and put materials in its 9 slots.
2. The bars show your trait totals, updating as you add things.
3. When the mix matches a formula, the game says so and shows your **purity**.
4. Press **IGNITE**. The ingredients are used up and you get the item.

A formula has two parts:

- **Core ingredients** decide what's being made. These must be present in exactly the right count.
- **Trait zones** are ranges the whole mix must land in. You can reach them with any materials you like.

Any trait without a zone may go up to 8. Above that, it spoils the formula.

## What can happen

| Result | Cause | What happens |
|---|---|---|
| **It resonates** | The core is right and every trait is in range | IGNITE makes the item. The first time, you discover the formula and earn 4x the XP |
| **A hint** | No match | IGNITE stays unavailable and nothing is lost. The hint names the trait that's furthest off |
| **Something answers** | A valid mix, but the formula's quest isn't finished | Nothing happens. Keep following the Vault Log |
| **Unstable** | No match, and opposing traits are too strong | IGNITE bursts the Crucible: you lose the ingredients, take damage, and get 1 Resonant Slag |

The hints get warmer as you get closer: "A distant echo", then "It hums faintly", then "Very close!"

## Opposing traits

Three pairs of traits fight each other:

- **Heat and Void**
- **Flux and Mass**
- **Growth and Aether**

Instability is the sum, across those pairs, of the smaller trait in each pair. At 14 or more, a mix that matches no formula is unstable. A mix that does match a formula is always safe, however high its instability. The burst does `6 + instability * 0.25` damage.

## Quality and affixes

Only tools, armor and spellbooks have quality and affixes. Other items just come out as they are.

### Quality

`quality = 22 + purity * 62 + Crucible perk bonus, plus or minus 6`, kept between 1 and 100. Purity is how close each zoned trait is to the center of its zone, averaged across them.

| Quality | Name |
|---|---|
| 95 and up | Perfect |
| 80 to 94 | Masterwork |
| 60 to 79 | Fine |
| 35 to 59 | Sound |
| 1 to 34 | Crude |

Each point of quality adds 0.5% tool damage, 0.35% tool speed, 1% durability, 0.5% armor and 0.25% spell power on a spellbook. The Steady Hand and Master Formula perks raise the bonus.

### Affixes

Traits left over become affixes, up to 15 per trait. For a zoned trait, that means whatever you went over the center. For an unzoned trait, it's the whole amount.

| Leftover trait | Tooltip name | Effect per point | Works on |
|---|---|---|---|
| Heat | Fierce | +3% damage | Tools |
| Flux | Quickened | +3% speed, for attacking and mining | Tools |
| Growth | Self-repairing | 4% chance per use to recover durability | Tools and armor |
| Void | Life-drinking | 1% of melee damage returned as health | Tools |
| Mass | Sturdy | +8% maximum durability | Tools and armor |
| Aether | Spell-woven | +4% spell power | Spellbooks |

An affix that does nothing on that kind of item is greyed out in its tooltip. Inscribing a spell keeps a spellbook's quality and affixes.

## A worked example

The Stone Pickaxe's textbook mix is 3 Broken Slatestone and 2 Sticks.

| | Mass | Growth |
|---|---|---|
| 3 Broken Slatestone | 6 | |
| 2 Sticks | | 2 |
| **Total** | **6** | **2** |
| Formula's zone | 3 to 9 | 1 to 3 |

That's dead center, so purity is 100%. Now add 1 Coalstone, which has Heat 3 and Mass 1:

- Mass rises to 7, still inside its zone, and 1 over the center gives **+8% durability**.
- Heat rises to 3, under the limit of 8, and with no zone all of it counts, giving **+9% damage**.
- Purity falls a little because Mass moved off center, so quality will probably be slightly lower.

That trade between purity and affixes is the heart of the system.

## After discovery

- Your formula book lists everything you've discovered. Click a formula to fill the Crucible from your pack automatically.
- An [Autocrucible](Machines-and-Power#autocrucible) repeats any discovered formula forever, using its textbook mix.
- A [Lattice Fabricator](Lattice-Storage#autocrafting) can plan whole chains of discovered formulas.

Tools, armor and spellbooks from an Autocrucible always come out at quality 55 with no affixes, so a careful hand still beats a machine.

Every formula is listed on [Formulas](Formulas), which contains spoilers.
