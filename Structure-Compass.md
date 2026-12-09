# Structure Compass

The Compass of Structures: the target list, the search, the needle and the overlay. The list and the overlay work the same way for the [Biome Compass](Biome-Compass).

![The Compass of Structures tooltip with its controls](https://raw.githubusercontent.com/elifian/vortex-compasses/main/docs/wiki/images/tooltip.png)

## The target list

A right-click with the compass in either hand opens the list of every structure the server knows, vanilla and modded. Each entry shows the translated name and, below it, the id.

- The search field matches part of the name or the id, ignoring case.
- Entries the player's current dimension can generate come first, sorted by name. The rest are greyed out and cannot be picked; hovering one shows the dimensions where it generates.
- A click on an entry starts the search. The arrow keys move the selection, Enter picks the selected entry or the first one, the mouse wheel and the scrollbar scroll the list.
- The Overlay button above the search field opens the overlay editor, see below.

A name comes from the language files. A structure that no language file names shows its id, see [Data Packs](Data-Packs).

## The search

The search runs on the server, a few structure placements every tick, starting from where the player stands. It goes on while the compass stays in the player's inventory.

- If the server lists a replacement for the chosen structure and the dimension can generate it, the replacement is searched instead, see [Configuration](Configuration).
- The structure the player stands in is skipped, and so is the previous target when it lies within 100 blocks. A second search for the same type finds the next nearest one.
- The compass points at the middle of the area the structure covers.
- On success a sound plays, "Found!" appears and the compass stores the position. On failure the vanilla "could not find" message appears.
- The search stops after `searchTimeoutSeconds` (10 by default); 0 lets it run until the whole area is checked.

A player has one search at a time: a new request replaces the running one. A change of dimension, a respawn or a logout cancels it, and the compass forgets the unfinished target.

## The needle

The needle points at the stored target. It spins while the compass is searching, has no target, or the target is in another dimension.

## The overlay

While the player holds a compass with a target in either hand, a panel on the HUD shows:

- the target name, in the colour of the compass;
- the status: "Searching target", "Target in another dimension", "Teleport cooldown", or "Not enough charge" on Minecraft 1.20.1 when teleports cost mana or ember;
- the target coordinates and the distance in blocks, once the target is found.

The panel hides while any screen except chat is open.

## The overlay editor

The Overlay button opens a preview of the panel. The player drags it to any place; it snaps to a grid. With Shift held, it moves freely and snaps to the screen edges. Reset returns it to the default place, Done closes the editor. The position is saved to `overlayAnchorX` and `overlayAnchorY` in the client file, see [Configuration](Configuration).

See also: [Teleport](Teleport), [Data Packs](Data-Packs)
