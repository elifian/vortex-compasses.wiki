# Getting Started

What to install, how to craft the compasses, and how the first search goes.

## Installing

The jar for the right Minecraft version and loader goes into `mods`, on the client and on the server.

| Minecraft | Loaders | Java |
| --- | --- | --- |
| 1.20.1 | Forge (47 or newer), Fabric (loader 0.16.0 or newer) | 17 |
| 1.21.1 | NeoForge (21.1 or newer), Fabric (loader 0.16.0 or newer) | 21 |

On Fabric, Fabric API is required. Botania, Embers Rekindled, Chloride, ChaosLib and Dark Mode Everywhere are optional, see [Compatibility](Compatibility).

## Recipes

Both compasses are shaped recipes on a crafting table. They unlock in the recipe book once the player holds a vanilla compass.

| Compass | Top row | Middle row | Bottom row |
| --- | --- | --- | --- |
| Compass of Structures | Mossy Stone Bricks, Eye of Ender, Mossy Stone Bricks | Cracked Stone Bricks, Compass, Cracked Stone Bricks | Mossy Stone Bricks, Bell, Mossy Stone Bricks |
| Compass of Biomes | Oak, Spruce and Birch Saplings | Jungle Sapling, Compass, Acacia Sapling | Dark Oak and Cherry Saplings, Mangrove Propagule |

A data pack can replace both recipes, see [Data Packs](Data-Packs).

## First search

1. Hold the compass in either hand and right-click. The target list opens.
2. Type part of a name or an id, then click an entry or press Enter.
3. The server searches. When the target is found, a sound plays, "Found!" appears and the needle turns toward it.
4. Follow the needle and the overlay, or sneak and right-click to teleport, see [Teleport](Teleport).

Holding Shift over a compass in the inventory shows its controls in the tooltip.

## Settings

Both files live in `config/vortex/` and are picked up without a restart. Every setting is listed in [Configuration](Configuration).

See also: [Structure Compass](Structure-Compass), [Biome Compass](Biome-Compass), [FAQ](FAQ)
