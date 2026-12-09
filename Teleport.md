# Teleport

How a sneak and right-click moves the player to the compass target, what can refuse it, and what it costs.

## The checks

A teleport runs on the server. The checks go in this order, and the first one that fails shows its reason above the hotbar:

1. Teleports outside creative mode are allowed (`survivalTeleport`).
2. The compass type is not on cooldown.
3. The compass has a target.
4. The search is finished.
5. The target is in the player's dimension.
6. The target is at least 50 blocks away horizontally.
7. The target is inside the world border.
8. The compass holds enough mana and ember, on Minecraft 1.20.1 when a cost is set.
9. There is a safe spot to land.

Creative players skip checks 1, 2 and 8. Nothing is spent when a check fails.

## The safe landing

The landing spot is searched in rings around the target, up to 6 blocks away horizontally. A spot needs two free blocks for the feet and the head and a floor with a solid top. The feet and head blocks hold no fluid, fire, powder snow, sweet berry bush or wither rose; the floor is dry and is not bedrock, a magma block or a campfire.

- For a structure, the target height is tried first, then heights up to 48 blocks above and below it, then the ground of the column.
- For a biome, the ground of the column is used, see [Biome Compass](Biome-Compass).
- In a dimension with a roof, such as the Nether, the column is scanned down from under the roof, so the player never lands on top of it.
- A spot beyond the world border does not count.

Without a spot, the message "No safe place to land near the target" appears. Reading the columns loads and, if needed, generates their chunks, as `/tp` to an unvisited place does.

## After the checks

The cost is taken, a riding player is taken off the mount, "Teleportation..." appears and the player moves to the spot. Then the cooldown starts.

## Cooldown

The cooldown lasts `teleportCooldownSeconds` (300 by default) and belongs to the player and the compass type, not to the item. It is stored with the world, so another compass, logging out or a server restart does not reset it. Each type has its own cooldown; with `sharedTeleportCooldown` on, a teleport with either compass starts both. A value of 0 turns the cooldown off, and creative players never get one. The overlay shows "Teleport cooldown" and the refusal message counts the seconds left.

## Mana and ember (Minecraft 1.20.1)

On Minecraft 1.20.1 a teleport outside creative mode can cost charge that the compass holds:

| Mod | Loaders | Cost | Capacity | Charging |
| --- | --- | --- | --- | --- |
| Botania | Forge, Fabric | `teleportManaCost`, 100,000 mana | `maxMana`, 500,000 | Mana pools and other items that give mana |
| Embers Rekindled | Forge | `teleportEmberCost`, 10,000 ember | `maxEmber`, 50,000 | Embers devices that charge items |

With both mods installed, a teleport needs both. A cost of 0, or `botaniaMana` or `embersEmber` off, removes that resource from the cost. A compass never holds less than one teleport's worth. The tooltip and the overlay show the charge as bars, and the overlay shows "Not enough charge" when the compass cannot pay. Minecraft 1.21.1 has no costs.

See also: [Configuration](Configuration), [Compatibility](Compatibility)
