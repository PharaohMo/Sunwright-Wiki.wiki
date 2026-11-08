# Multiplayer and Hosting

**There's no central server, and you don't need to run one for players.** Solo play runs on the player's own PC. For co-op, the host's PC is the server. Players can also run the free dedicated server program.

> **Each player needs their own name,** because characters are saved by name. Set yours in **Options**. A new install that runs through Steam starts with your Steam name, and one without Steam gets a made-up name of its own. If someone with your name is already in the world, you're told so and can't join until one of you changes it.

There are two ways to connect:

| Way | Used when | Port forwarding |
|---|---|---|
| Through Steam | The game is running through Steam | None. Steam connects you, through Valve's relay servers when needed |
| Direct | Steam isn't running, and always for the dedicated server | The host forwards UDP port 27516 |

> Playing through Steam has been tested on one PC, including a world joined over a real Steam connection, but not yet between two PCs on different Steam accounts. Direct connections have also only been tried on one PC.

## Open your world to friends through Steam

1. Start or continue your world.
2. Press Esc, then choose **Open World to Friends**. Once the world is open, that button becomes **Invite Friends**.
3. Choose **Invite Friends** to pick friends in Steam's invite window. A friend who accepts joins straight in, and Steam starts the game for them first if it isn't running.

Friends can also join without an invite:

- In the game, **Join a Friend** on the main menu lists Steam friends who are in a world. Choose one to join.
- In Steam, **Join Game** on a friend who's hosting works too.

Only your Steam friends can find the world. Up to 8 players can join. If joining takes more than 25 seconds, the game says so.

## Direct connections

Without Steam, **Open World to Friends** opens UDP port 27516 instead. Forward that port on your router, then friends choose **Join a Friend** and enter your public IP address, or `address:port` if you use another port. If it doesn't connect within 15 seconds, the game suggests checking the address and the port forwarding.

## Dedicated server

The dedicated server is a separate program that keeps a world running without anyone playing on that PC. It takes these options:

| Option | Default | Meaning |
|---|---|---|
| `--world <name>` | `server_world` | World folder, stored under `saves/` next to where you run it |
| `--port <n>` | `27516` | UDP port |
| `--seed <n>` | Random | World seed, only used when the world is first created |
| `--max-players <n>` | `16` | Player limit |
| `--view <n>` | `10` | How many columns around each player are sent |
| `--motd <text>` | `Light keeps.` | Message of the day |

Type these in the server's console:

| Command | Effect |
|---|---|
| `stop` | Saves and exits. Ctrl+C does the same |
| `players` | Lists who's online |
| `save` | Saves right now |

The server also saves automatically every 2 minutes.

## Rules for playing together

- **Version check:** a client must have the same protocol version and the same game content as the server. Otherwise it's refused with a message.
- **Names:** two players with the same name can't be online together, and names that differ only by capitals count as the same.
- **Worlds are shared, progress isn't.** Each player has their own level, quests, formulas, Star Chart and inventory. Players can be in different worlds at once.
- **Kills:** everyone who damaged a mob gets the XP and the quest credit.
- **Bosses:** see [Combat](Combat#rewards).
- **Machine speed** uses the best perk among online players.
- **Testing commands** only work for a player whose game is running the world. See [Controls and Commands](Controls-and-Commands#host-only).

## Security

This setup suits groups of friends. It isn't ready for public servers.

- There are no passwords, accounts, admin lists, bans or whitelists.
- A player's character is chosen by the name they send, so anyone can use anyone's name.
- The server trusts each client's reported position, apart from rejecting jumps of more than 60 blocks.
