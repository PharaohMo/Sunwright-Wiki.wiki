# Lattice Storage

The Lattice is a digital storage network. Everything you store goes into one searchable pool, reachable from any terminal, and it can craft for you. It's unlocked in chapter 2, and its formulas are under [Lattice on the Formulas page](Formulas#lattice).

## The parts

| Block | Role |
|---|---|
| **Lattice Core** | Required, and needs Flux. It uses 4 Flux per tick and holds 20,000. With no Flux, the whole network is offline |
| **Lattice Drive** | Holds 6 Memory Cells |
| **Memory Cell** | The storage itself. See below |
| **Lattice Terminal** | Browse, search, take out, put in and autocraft |
| **Lattice Thread** | Connects the parts. Parts that touch also connect directly |
| **Lattice Intake** | Pulls items from the block on top of it into the network |
| **Lattice Outlet** | Pushes one chosen item from the network into the block on top of it |
| **Lattice Fabricator** | Carries out autocrafting. Needs Flux |

Flux and the Lattice are separate networks. The Core needs a [Flux Conduit](Machines-and-Power#flux-networks) connection of its own, and so does a Fabricator.

## Memory Cells

| Cell | Capacity |
|---|---|
| Mk I | 1,024 items |
| Mk II | 4,096 items |
| Mk III | 16,384 items |
| Mk IV | 65,536 items |
| Mk V | 262,144 items |

Capacity counts individual items, with no limit on how many kinds. A cell keeps its contents when you pull it out of a drive.

## What can be stored

Only plain stackable items go in. Crafted tools and armor, spellbooks, and anything else with quality, an affix or stored data can't be stored.

## Using a terminal

- Type to search by name.
- Left-click an item to take a full stack, or right-click to take one.
- Hold items on your cursor and click the grid to put them in.
- The top of the screen shows how much of your total capacity is used, and whether the network is online.

## Intake and Outlet

Both act every half second and move up to 16 items at a time.

- An **Intake** takes from a crate on top of it, or from a machine's output slot, so a smelter can feed the network directly.
- An **Outlet** needs a filter. Select an item on your hotbar, open the Outlet, and press **Set Filter From Hotbar**. It then pushes that item into the block on top of it. If the block is full, the items go back into the network.

## Autocrafting

With a Fabricator on the network, the terminal shows a row of things you can autocraft: stackable results of formulas you've discovered. It shows up to 13 at a time, so type to narrow them down. Click to make one batch, or Shift-click for 16.

- A request plans through every step, up to 10 levels deep, using the network's stock, your discovered formulas and Hand Assembly recipes.
- If something's missing, the terminal tells you what, and nothing is used.
- If the plan works, the materials are taken immediately and the job goes in a queue. A job takes `20 + 16 * steps` ticks at base speed, and uses 30 Flux per tick from the first Fabricator.
- Extra Fabricators on the network speed it up.
- Finished items go straight into the network, along with any spare output from intermediate steps. If the network is full, whatever doesn't fit waits in the job until there's room, and jobs behind it wait too. The terminal says so when this happens. Waiting uses no Flux, and the items still arrive if the Fabricator has been removed.
- Jobs are saved on the Lattice Core, so they survive a restart. **Breaking the Core loses any jobs still running,** along with the materials they took.
