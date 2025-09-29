# Enemies
People or creatures that are normally hostile towards the player.

enemy ::== "-" name "(" (Location {", " Location}) ")" "[" HAD "]"

HAD ::== Health ", " Attack ", " Defense

### Normal Enemies

- Air|Liquid Cooler (Mountain) [4, 1, 4]
- Bug (Village, Lake, Mountain, Cave, Mine, Desert, Swamp) [3, 1, 0]
- Dweller (Mine, Lair) [10, 4, 3]
- Eel (Lake, Swamp) [5, 3, 1]
- Phantom (Mountain, Mine) [3, 5, 0]
- Red|Green|Blue Flower (Lake, Mountain, Desert, Swamp) [4, 2, 0]
- Skeleton (Cave, Mine) [6, 2, 3]
- Tumbler (Desert, Swamp) [8, 2, 2]
- Waterlogged (Lake, Desert, Swamp) [7, 3, 4]

### Special Enemies

- Bot Swarm (Swamp, Lair) [30, 1, 20]: Attack increases as battle continues.
- Cleanser (Lair) [1, 999, 0]: Wipes you from the world.
- Mimic (Lair) [50, 0, 0]: Records and eventually replays your moves.
- RAT (Cave, Mine, Lair) [6, 10, 0]: Tampers with the player or their items.
- Scrambler (Desert, Lair) [10, 1, 0]: Temporarily randomizes or swaps stat values.
- Worm (Cave, Swamp, Lair) [4, 1, 5]: Replicates over time.

### Bosses

- SkeleTON (Cave) [50, 5, 5]
- The Silver Slayer (Lair) [?, ?, ?]