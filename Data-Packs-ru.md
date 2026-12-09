# Датапаки

Что может изменить создатель сборки: какая структура ищется, рецепты и названия в списках целей.

## Замены структур

Сборка, которая заменяет ванильную структуру модовой, может направить компас структур на новую. Серверная настройка `structureReplacements` принимает пары id структур `"исходная замена"`:

```json5
structureReplacements: [
    "minecraft:stronghold betterstrongholds:stronghold",
    "minecraft:fortress betterfortresses:fortress"
],
```

- Когда игрок выбирает исходную структуру, ищется замена, и оверлей называет замену.
- Замена используется, только если измерение игрока может её создать; иначе ищется исходная.
- Срабатывает первая пара с подходящей исходной структурой.
- Запись, в которой не два id через пробел, пропускается с предупреждением в логе.

По умолчанию список пуст. Настройка лежит в серверном файле, см. [Настройки](Configuration-ru), и применяется без перезапуска.

## Рецепты

Рецепты обычные, по форме на верстаке; датапак заменяет их файлом с тем же путём. Два достижения рецептов открывают их в книге рецептов, как только у игрока появляется обычный компас.

| Minecraft | Рецепты | Достижения книги рецептов |
| --- | --- | --- |
| 1.20.1 | `data/vortex_compasses/recipes/compass_structures.json`, `compass_biomes.json` | `data/vortex_compasses/advancements/recipes/tools/compass_structures.json`, `compass_biomes.json` |
| 1.21.1 | `data/vortex_compasses/recipe/compass_structures.json`, `compass_biomes.json` | `data/vortex_compasses/advancement/recipes/tools/compass_structures.json`, `compass_biomes.json` |

Id предметов: `vortex_compasses:compass_structures` и `vortex_compasses:compass_biomes`. Рецепты по умолчанию описаны в [Первых шагах](Getting-Started-ru).

## Названия структур и биомов

Списки целей и оверлей ищут название по ключу перевода, собранному из id: тип, пространство имён и путь, где `/` заменён на `.`.

| Цель | Id | Ключ |
| --- | --- | --- |
| Структура | `ae2:meteorite` | `structure.ae2.meteorite` |
| Биом | `create_abyss:abyss` | `biome.create_abyss.abyss` |

Ключи биомов следуют ванильной схеме, поэтому большинство модов уже называют свои биомы. Сама игра не даёт структурам названий; мод содержит английские и русские названия для 442 из них, см. [Совместимость](Compatibility-ru). Цель без названия показывается своим id.

Ресурспак добавляет или меняет названия языковым файлом в любом пространстве имён, например `assets/mypack/lang/ru_ru.json`:

```json
{
  "structure.betterstrongholds.stronghold": "Улучшенная крепость",
  "biome.create_abyss.abyss": "Бездна"
}
```

См. также: [Настройки](Configuration-ru), [FAQ](FAQ-ru)
