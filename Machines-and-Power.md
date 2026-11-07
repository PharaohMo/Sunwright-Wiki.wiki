# Machines and Power

**Flux** is the power that runs most machines. Build a generator, connect it with Flux Conduit, and everything on that network shares the power. How to build each machine is on [Formulas](Formulas), and what each one makes is on [Recipes](Recipes).

More machines are listed on [Machines](Blocks-Machines) and [Logistics](Blocks-Logistics), and every recipe is on [Recipes](Recipes).

## Flux networks

- A network is everything joined by **Flux Conduit** or by machines touching each other. Machines pass power along directly, so they don't need a conduit between them.
- Power moves instantly, with no limit on how much.
- Generators fill machines first, then batteries. Batteries cover any shortfall.
- Networks only exist within one world.

20 ticks is one second, so 40 Flux per tick is 800 Flux per second.

## Generators

| Block | Output | Needs | Internal buffer |
|---|---|---|---|
| Combustion Dynamo | 40 Flux per tick | Fuel | 8,000 |
| Helio Panel | 10 Flux per tick | Daylight. Nothing at night or on always-dark worlds | 2,000 |
| Tidal Reactor | 1,200 Flux per tick | Fuel | 200,000 |

**Fuel** is Coalstone, which burns for 1,600 ticks (80 seconds), or Sunstone, which burns for 6,400 ticks (320 seconds). No other item burns.

## Storage

The **Flux Cell Bank** holds 200,000 Flux.

## Processing machines

These machines have two input slots and an output slot. Their progress bar only moves while they have what they need.

| Block | Power | Buffer | What it's for |
|---|---|---|---|
| Clay Kiln | Fuel, no Flux | - | Smelts raw metal up to tier 3, makes glass, and turns logs into Coalstone. Slow |
| Arc Smelter | Flux | 12,000 | Smelts any raw metal or dust, and is faster than a Kiln |
| Grindstone Array | Flux | 12,000 | Grinds 1 raw metal into 2 dusts, which doubles your yield. Also turns cobble into sand and Aethercite into Aether Dust |
| Alloy Press | Flux | 12,000 | Makes plates and alloys |

Grinding raw metal into dust and then smelting the dust gets you two ingots per ore instead of one. That's the first big upgrade in the game.

The Overclock and Hyperthread perks make machines faster, up to +90% with every rank. Machines use the best bonus among players online on the server, wherever they are. They draw the same Flux per tick when faster, so each craft costs less power.

## Autocrucible

The Autocrucible repeats a [Crucible](Resonance-Crucible) formula with no player present.

1. Right-click it, and choose a formula from the list of ones you've discovered.
2. Put that formula's textbook ingredients in its 9 input slots.
3. Give it Flux. It uses 40 per tick, and each craft takes 120 ticks at base speed.

It needs the textbook mix exactly. Tools, armor and spellbooks come out at quality 55 with no affixes.

## Moving items automatically

There are no item pipes. Items move between machines through the [Lattice](Lattice-Storage): an Intake pulls output from the block on top of it, and an Outlet pushes an item into the block on top of it.
