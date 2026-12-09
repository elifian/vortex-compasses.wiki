# Compatibility

Which other mods Vortex Compasses works with, on which versions and loaders, and what each integration does. Every one of them is optional.

## Overview

| Mod | Minecraft 1.20.1 | Minecraft 1.21.1 | What it does |
| --- | --- | --- | --- |
| Botania | Forge, Fabric | | Teleports cost mana stored in the compass |
| Embers Rekindled | Forge | | Teleports cost ember stored in the compass |
| Chloride | Forge | NeoForge | The overlay moves below the Chloride FPS counter |
| ChaosLib | Forge, Fabric | NeoForge, Fabric | The overlay moves below the ChaosLib debug lines |
| Dark Mode Everywhere | Forge | | The compass screens are not darkened |
| Applied Energistics 2 | all | all | The compass points at the middle of a meteorite crater |
| Malum | all | all | The compass points at the real position of the weeping well |

## Botania and Embers Rekindled

On Minecraft 1.20.1 the compass is a mana item for Botania and an ember item for Embers Rekindled. Mana pools and other mana sources fill it; Embers devices that charge items fill it with ember. The compass never gives its charge back. The cost, the capacity and the switches are in [Configuration](Configuration), the rules in [Teleport](Teleport).

## Chloride and ChaosLib

Both mods can draw text in the top left corner of the screen, where the overlay sits by default. While their lines are shown, the overlay moves below them. `chlorideOffset` and `chaosLibOffset` in the client file turn this off. A ChaosLib version without the debug line hook is ignored.

## Dark Mode Everywhere

Dark Mode Everywhere darkens mod screens. On Minecraft 1.20.1 with Forge, the compass screens are excluded so their colours stay as drawn. `darkModeEverywhere` in the client file turns the exclusion off.

## Modded structures and biomes

Every structure and biome in the game's registries appears in the target lists, with no integration needed. The game itself does not name structures, so the mod ships English and Russian names for the 33 vanilla structures and 409 structures of other mods. Others show their ids, see [Data Packs](Data-Packs).

See also: [Configuration](Configuration), [FAQ](FAQ)
