# Configuration

Every client and server setting with its default and effect.

## Files

Both files live in `config/vortex/` and are written with their defaults on the first start. They are JSON5 (comments allowed) and are picked up without a restart: the server file is watched and pushed to the players on every change, the client file is checked once a second.

- `vortex_compasses-client.json5`: the player's own settings;
- `vortex_compasses-server.json5`: the settings of the server, or of every singleplayer world on that game.

A number out of range is clamped. A file that cannot be parsed is reported in the log and the current settings stay. In the server file a value of the wrong type falls back to its default; in the client file it is ignored and the current setting stays.

When the server file does not exist yet and an old `vortex_compasses-server.toml` from version 1.1.x lies in `config/vortex/` or in `config/`, its values are imported once. The toml file is left as it was.

## Server

`config/vortex/vortex_compasses-server.json5`.

| Key | Default | Effect |
| --- | --- | --- |
| `structureReplacements` | `[]` | Structures to search instead of the selected one, as `"original replacement"` pairs, see [Data Packs](Data-Packs) |
| `searchTimeoutSeconds` | `10` | Seconds a search may run, 0 to 300; 0 searches until the whole area is checked |
| `survivalTeleport` | `true` | Let players outside creative mode teleport, see [Teleport](Teleport) |
| `teleportCooldownSeconds` | `300` | Seconds before a player can teleport again with the same compass type, 0 to 86400; 0 turns the cooldown off |
| `sharedTeleportCooldown` | `false` | One cooldown for both compass types; off gives each type its own |

On Minecraft 1.20.1 the server file also holds the teleport costs, see [Teleport](Teleport):

| Key | Default | Effect |
| --- | --- | --- |
| `botaniaMana` | `true` | With Botania installed, teleports cost mana |
| `teleportManaCost` | `100000` | Mana per teleport; 0 makes teleports free of mana |
| `maxMana` | `500000` | Mana a compass holds; never less than the cost |
| `embersEmber` | `true` | With Embers Rekindled installed, teleports cost ember |
| `teleportEmberCost` | `10000.0` | Ember per teleport; 0 makes teleports free of ember |
| `maxEmber` | `50000.0` | Ember a compass holds; never less than the cost |

## Client

`config/vortex/vortex_compasses-client.json5`.

| Key | Default | Effect |
| --- | --- | --- |
| `overlayAnchorX` | `0.020876827` | Horizontal position of the overlay as a fraction of the screen width, 0 to 1; the overlay editor writes it |
| `overlayAnchorY` | `0.039215688` | Vertical position of the overlay as a fraction of the screen height, 0 to 1 |
| `chlorideOffset` | `true` | Move the overlay below the Chloride FPS counter while it is shown (Forge and NeoForge) |
| `chaosLibOffset` | `true` | Move the overlay below the ChaosLib debug lines while they are shown |
| `darkModeEverywhere` | `true` | Keep Dark Mode Everywhere from darkening the compass screens; Minecraft 1.20.1, Forge |

The overlay editor is described in [Structure Compass](Structure-Compass).

See also: [Compatibility](Compatibility), [FAQ](FAQ)
