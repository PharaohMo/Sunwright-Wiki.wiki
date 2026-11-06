# Controls and Commands

## Keyboard and mouse

| Input | Action |
|---|---|
| W, A, S, D | Move |
| Space | Jump, or swim up. Hold to keep jumping |
| Shift + W | Sprint, 1.5x speed |
| Left mouse | Mine (hold) or attack |
| Right mouse | Use a block, talk to someone, place a block, cast a spell, or eat |
| 1 to 9, or scroll wheel | Choose a hotbar slot |
| E | Pack and Hand Assembly |
| J | Vault Log (quests) |
| K | Mastery (perks) |
| B | Wright Codex (bosses you've slain) |
| T | Chat and commands |
| Esc | Close a screen, or open the pause menu |
| Enter | Continue a conversation, or send chat |
| F2 | Save a screenshot to `screenshots/` |
| F3 | Debug information |
| F5 | Third-person view |

Walking into a one-block step climbs it automatically.

## Moving items

| Action | Result |
|---|---|
| Left-click | Pick up, put down, merge or swap a stack |
| Right-click | Pick up half a stack, or put down one item |
| Shift-click | Send the stack to the open machine or crate. With nothing open, armor and relics go straight onto you |

Machine output slots only let you take items out. A slot won't accept something that doesn't belong there, such as non-fuel in a Kiln's fuel slot.

## Screens you can open

| Screen | How | Contents |
|---|---|---|
| Pack | E | 36 inventory slots, 4 armor slots, 2 relic slots and Hand Assembly |
| Vault Log | J | Quests, progress and which one you're tracking |
| Mastery | K | The six perk tracks |
| Wright Codex | B | Wardens and lair bosses you've slain |
| Star Chart | Right-click a Waygate | Worlds you can travel to |
| Crucible, machines, crates | Right-click the block | See [Resonance Crucible](Resonance-Crucible) and [Machines and Power](Machines-and-Power) |
| Lattice Terminal | Right-click | Browse, search and autocraft. See [Lattice Storage](Lattice-Storage) |
| Inscription Table | Right-click | Compose spells. See [Magic and Spells](Magic-and-Spells) |

The pause menu has Resume, Open World to Friends, Cosmetics, Show Debug Info, and Save and Quit.

## Options

| Setting | Range | Default |
|---|---|---|
| Player name | Up to 24 characters | `Traveller-` and 4 digits on a new install |
| View distance | 5 to 24 columns | 11 |
| Field of view | 50 to 120 | 78 |
| Mouse sensitivity | 0.5 to 10 | 2.6 |

Characters are saved by name, so a new name starts a new character in each world, and going back to the old name brings the old character back.

## Chat commands

Press T and type. Anything that doesn't start with `/` goes to everyone in the world.

### Anyone

| Command | Effect |
|---|---|
| `/players` | Lists who's online |
| `/seed` | Shows the world seed |

### Host only

These testing commands only work for the player whose game is running the world. On a dedicated server every player is remote, so nobody can use them.

| Command | Effect |
|---|---|
| `/god` | Toggles invulnerability |
| `/give <item key> [count]` | Gives you an item. Keys are on [Items](Items), [Blocks](Blocks) and [Tools and Armor](Tools-and-Armor) |
| `/tp <world id>` | Travels to a world and adds it to your Star Chart. Ids are on [Worlds](Worlds) |
| `/boss <id>` | Spawns a boss nearby. Ids are on [Bosses](Bosses) |
| `/mob <id>` | Spawns a mob nearby. Ids are on the [mob pages](Bestiary) |
| `/level <n>` | Sets your level, from 1 to 200 |
| `/quest <id>` | Completes a quest. Ids are on [Quests](Quests) |
| `/time <0 to 1>` | Sets the time of day as a fraction of the day |

## Launch options

| Option | Effect |
|---|---|
| `--portable` | Keeps saves and settings in the current folder |

For the dedicated server's options, see [Multiplayer and Hosting](Multiplayer-and-Hosting#dedicated-server).
