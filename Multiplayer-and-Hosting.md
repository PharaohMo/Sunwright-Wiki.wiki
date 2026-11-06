# Multiplayer and Hosting

**There's no central server, and you don't need to run one for players.** Solo play runs on the player's own PC. For co-op, the host's PC is the server. Players can also run the free dedicated server program.

> **Each player needs their own name,** because characters are saved by name. Set yours in **Options**. New installs get a name of their own, but a save from an older version may still say "Traveller". If someone with your name is already in the world, you're told so and can't join until one of you changes it.

Both ways of hosting currently use direct connections over UDP, so **the host must forward UDP port 27516** on their router. Steam invites, which won't need that, aren't integrated yet.

> Multiplayer has only been tested on one PC so far, over localhost. It hasn't been tried between two PCs or across the internet.

## Open your world to friends

1. Start or continue your world.
2. Press Esc, then choose **Open World to Friends**.
3. Friends choose **Join a Server** and enter your public IP address, or `address:port` if you use another port.

Up to 8 players can join. If it doesn't connect within 15 seconds, the game suggests checking the address and the port forwarding.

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
