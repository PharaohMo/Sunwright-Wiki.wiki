# Magic and Spells

Aether powers spells, and spells are composed from three parts at an Inscription Table: a **Form**, an **Effect** and an **Augment**. That makes 180 possible spells.

## Aether

- Aether refills on its own at 1.1 per second, faster with the Attunement perk.
- Right-click an **Aether Well** to draw from it. A well holds `400 + 200 * bonus` and gains `1 + bonus` every half second.
- A well's bonus comes from blocks within 6 blocks sideways and 3 up or down: each **Aether Pylon** adds 3 and each natural crystal adds 1, up to 24.

## Making a spellbook

- Put a Blank Spellbook in the Inscription Table's first slot.
- Choose a Form, an Effect and an Augment, then inscribe.
- It costs Aether Dust from your pack: `1 + effect index / 2`, plus 1 if you chose an Augment.
- Each Effect also needs a number of points spent in the Arcana track, shown below.
- Hold the book and right-click to cast. The Cinder Wand from the vault casts a plain Ember Bolt with no inscribing.
- A spellbook made in the Crucible has quality and affixes like a tool, and inscribing keeps them. See [Resonance Crucible](Resonance-Crucible#quality-and-affixes).

## Forms

| Form | Cost multiplier | What it does |
|---|---|---|
| Bolt | x1 | A projectile at 22 blocks per second that lasts 1.6 seconds, then applies the effect where it hits |
| Burst | x1.8 | Applies the effect in a radius of 6 around you |
| Touch | x1 | Applies the effect in a radius of 2.5 at a block and at a creature up to 6 blocks ahead, at 1.4x power |
| Ward | x1.4 | Heals you for 0.4x power, then applies the effect in a radius of 3 around you at 0.6x power |

## Effects

| Effect | Arcana points needed | Base cost | Dust to inscribe | What it does |
|---|---|---|---|---|
| Ember | 0 | 8 | 1 | Damage at 1.1x power, with knockback |
| Frost | 2 | 9.5 | 1 | Damage at 0.9x power, and briefly stops the target |
| Shock | 4 | 11 | 2 | Damage, and arcs to one more creature within 6 blocks at half power |
| Mend | 3 | 12.5 | 2 | Heals players near the effect |
| Blink | 8 | 14 | 3 | Teleports you up to 16 blocks where you're looking |
| Gale | 5 | 15.5 | 3 | Damage at 0.3x power, with a large knockback |
| Bloom | 1 | 17 | 4 | Grows the world's plants on empty ground nearby |
| Quarry | 6 | 18.5 | 4 | Breaks a 3x3x3 of ordinary blocks where it hits a block, up to ore tier 4. It does nothing with a Burst or Ward |
| Drain | 10 | 20 | 5 | Damage, and heals you for 0.35x power |

## Augments

| Augment | Cost multiplier | What it does |
|---|---|---|
| None | x1 | Nothing |
| Amplify | x1.5 | 1.7x power |
| Extend | x1.5 | Bolts last 3.2 seconds, and Bursts reach a radius of 9 |
| Split | x1.9 | Bolts fire three shots in a spread |
| Haste | x1.5 | Cooldown drops from 0.55 to 0.25 seconds |

Extend only changes Bolts and Bursts, and Split only changes Bolts. On any other Form they still cost extra but add nothing, so check the combination before spending Aether Dust.

When a Bolt strikes a creature directly, Mend, Blink, Bloom and Quarry deal plain damage at full power instead of their usual effect. Their usual effect happens when the Bolt hits a block.

## Spell power

`power = (4 + level * 0.45) * (1 + spell power from perks and the book)`, multiplied by 1.7 if Amplified. Spellforce and Archmage are the perks that raise it. A book adds 0.25% per point of quality and 4% per point of leftover Aether. See [Leveling and Perks](Leveling-and-Perks).
