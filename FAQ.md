# FAQ

**What is needed?**
Vortex Compasses alone. On Fabric, Fabric API too. Botania, Embers Rekindled, Chloride, ChaosLib and Dark Mode Everywhere are optional, see [Compatibility](Compatibility).

**Which versions?**
Minecraft 1.20.1 with Forge or Fabric, and Minecraft 1.21.1 with NeoForge or Fabric.

**Client or server?**
Both. The server runs the searches and the teleports; the client draws the target list, the overlay and the needle.

**Does it find modded structures and biomes?**
Yes, everything in the game's registries that the player's dimension can generate. A target without a name shows its id; names can be added with a resource pack, see [Data Packs](Data-Packs).

**Why is an entry greyed out?**
The player's current dimension cannot generate it. Hovering a greyed structure shows the dimensions where it generates.

**The search said it could not find the target. Why?**
The target is not within reach, or the search ran out of time. Biomes are searched up to 6400 blocks away. `searchTimeoutSeconds` sets the time limit, see [Configuration](Configuration).

**How to find the next structure of the same type?**
Search for it again. The structure the player stands in is skipped, and so is the previous target within 100 blocks, see [Structure Compass](Structure-Compass).

**Can teleporting be turned off?**
Yes: `survivalTeleport` set to `false`. Creative players can still teleport.

**Why did the teleport refuse?**
The message above the hotbar names the reason: cooldown, no target, search still running, another dimension, closer than 50 blocks, beyond the world border, not enough charge, or no safe spot near the target. See [Teleport](Teleport).

**Does a second compass skip the cooldown?**
No. The cooldown belongs to the player and the compass type and is stored with the world.

**Why does a teleport to a biome land on the surface?**
A biome target has no meaningful height, so the landing spot is searched on the ground of the column, or below the roof in the Nether. See [Biome Compass](Biome-Compass).

**Where does the overlay go, and how to move it?**
It shows in the top left corner while a compass with a target is in hand. The Overlay button in the target list opens the editor, see [Structure Compass](Structure-Compass).

**Do the settings of version 1.1.x carry over?**
The server settings do: an old `vortex_compasses-server.toml` is imported once when the new server file does not exist yet. See [Configuration](Configuration).

**Why do teleports cost mana or ember?**
On Minecraft 1.20.1 with Botania or Embers Rekindled installed, teleports cost charge by default. `botaniaMana` and `embersEmber` turn that off, see [Teleport](Teleport).
