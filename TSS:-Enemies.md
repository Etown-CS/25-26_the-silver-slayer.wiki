# Enemies
People or creatures that are normally hostile towards the player.

enemy ::== "-" name "(" (Location {", " Location}) ")" "[" HAD "]"

HAD ::== Health ", " Attack ", " Defense

### Normal Enemies

- Bug (Village, Lake, Mountain, Cave, Mine, Desert, Swamp) [3, 1, 0]
- Air|Liquid Cooler (Mountain) [4, 1, 4]
- Dweller (Mine, Lair) [10, 4, 3]
- Eel (Lake, Swamp) [5, 3, 1]
- Red|Green|Blue Flower (Lake, Mountain, Desert, Swamp) [4, 2, 0]
- Skeleton (Cave, Mine) [6, 2, 3]
- Tumbler (Desert, Swamp) [8, 2, 2]

### Special Enemies

- Bot Swarm (Lair) [30, 1, 20]
- Cleanser (Lair) [1, 999, 0]
- Mimic (Lair) [50, 0, 0]
- RAT (Cave, Mine, Lair) [6, 10, 0]
- Worm (Lair) [4, 1, 5]

### Bosses

- Skeletony (Cave) [50, 5, 5]
- The Silver Slayer (Lair) [?, ?, ?]