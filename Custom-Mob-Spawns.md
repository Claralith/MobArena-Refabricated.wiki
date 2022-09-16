
To change which mobs can spawn in an arena you will need to edit the _arenaconfigs.json_ file.

The mod does not generate entries for the mob configs automatically, so you'll need to add them manually.
It is recommended to copy the contents below and add them to the file and change the Arena1 and Arena2 names to what your arenas are called. This configuration is **NOT** limited to only two arenas, you can add new arena entries as long as the format is correct.
```json
{
  "Arenas": {
    "Arena1": {
      "Use custom spawns": true,
      "Monsters": [
        "minecraft:blaze",
        "minecraft:creeper",
	"minecraft:zombie",
	"minecraft:husk"
      ]
    },
    "Arena2": {
      "Use custom spawns": true,
      "Monsters": [
        "minecraft:zombie",
        "minecraft:skeleton"
      ]
    }
  }
}
```
**NOTE: Most modded mobs work as long as you add the correct identifier in the configuration.**

Example: If you want imps from the _MCDoom_ mod, you can add _"doom:imp"_ to the monsters list.
```json
"FireArena": {
      "Use custom spawns": true,
      "Monsters": [
        "minecraft:blaze",
        "minecraft:skeleton",
        "doom:imp"
      ]
    }
