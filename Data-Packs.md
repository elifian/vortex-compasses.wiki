# Data Packs

What a pack maker can change: which structure is searched, the recipes, and the names in the target lists.

## Structure replacements

A pack that swaps a vanilla structure for a modded one can point the Compass of Structures at the new one. The server setting `structureReplacements` takes `"original replacement"` pairs of structure ids:

```json5
structureReplacements: [
    "minecraft:stronghold betterstrongholds:stronghold",
    "minecraft:fortress betterfortresses:fortress"
],
```

- When the player picks the original, the replacement is searched, and the overlay names the replacement.
- The replacement is used only when the player's dimension can generate it; otherwise the original is searched.
- The first pair with a matching original wins.
- An entry that is not two ids separated by spaces is skipped with a warning in the log.

The list is empty by default. The setting lives in the server file, see [Configuration](Configuration), and applies without a restart.

## Recipes

The recipes are ordinary shaped crafting recipes; a data pack replaces them by shipping a file with the same path. Two recipe advancements unlock them in the recipe book once the player holds a vanilla compass.

| Minecraft | Recipes | Recipe book advancements |
| --- | --- | --- |
| 1.20.1 | `data/vortex_compasses/recipes/compass_structures.json`, `compass_biomes.json` | `data/vortex_compasses/advancements/recipes/tools/compass_structures.json`, `compass_biomes.json` |
| 1.21.1 | `data/vortex_compasses/recipe/compass_structures.json`, `compass_biomes.json` | `data/vortex_compasses/advancement/recipes/tools/compass_structures.json`, `compass_biomes.json` |

The item ids are `vortex_compasses:compass_structures` and `vortex_compasses:compass_biomes`. The default recipes are in [Getting Started](Getting-Started).

## Names of structures and biomes

The target lists and the overlay look a name up by a language key built from the id: the kind, the namespace, and the path with `/` replaced by `.`.

| Target | Id | Key |
| --- | --- | --- |
| Structure | `ae2:meteorite` | `structure.ae2.meteorite` |
| Biome | `create_abyss:abyss` | `biome.create_abyss.abyss` |

Biome keys follow the vanilla scheme, so most mods already name their biomes. The game does not name structures; the mod ships English and Russian names for 442 of them, see [Compatibility](Compatibility). A target without a name shows its id.

A resource pack adds or changes names with a language file in any namespace, for example `assets/mypack/lang/en_us.json`:

```json
{
  "structure.betterstrongholds.stronghold": "Better Stronghold",
  "biome.create_abyss.abyss": "Abyss"
}
```

See also: [Configuration](Configuration), [FAQ](FAQ)
