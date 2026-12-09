# Biome Compass

The Compass of Biomes finds the nearest biome of a chosen type. The target list, the needle and the overlay work as for the [Structure Compass](Structure-Compass); this page covers what differs.

![The Compass of Structures and the Compass of Biomes](https://raw.githubusercontent.com/elifian/vortex-compasses/main/docs/wiki/images/compasses.png)

## The target list

The list holds every biome the server knows, vanilla and modded. Biomes the player's current dimension can generate come first; the rest are greyed out with the line "Not available in this dimension". Unlike structures, a greyed biome does not list the dimensions where it generates.

Vanilla biome names come from the game's own language files. A modded biome is named by its mod; one without a name shows its id, see [Data Packs](Data-Packs).

## The search

The search runs on the server and spends about 2 milliseconds of every tick, so it does not hold up the server.

- It walks a square spiral outward from the player, checking a column every 32 blocks, up to 6400 blocks away.
- In each column it checks heights 64 blocks apart, starting at the player's height, so underground biomes such as caves are found too.
- It stops after `searchTimeoutSeconds` (10 by default); 0 lets it run through the whole area. When the time runs out or the area ends without the biome, the vanilla "could not find" message appears and the compass loses its target.
- The compass stores the point where the biome was found, with its height.

Unlike the Structure Compass, the biome search does not skip the previous target: a second search from the same place finds the same point.

## Teleporting to a biome

The stored height is where the biome was sampled, not where the ground is, so a teleport to a biome lands on the surface near the stored point, even for an underground biome. In the Nether the landing spot is searched below the bedrock roof. See [Teleport](Teleport).

See also: [Structure Compass](Structure-Compass), [Configuration](Configuration)
