# Abstract of Limit Mob Spawn

This mod can "limit" the mob spawning. The rule is represented as a combination of preset rules with some parameter changes.

Peaceful is an effective way to remove hostile mobs, but it affects not only mob spawning but also the game balance such as regeneration. This mod can change only mob spawning, and it can affect non-hostile mobs such as bat, fish, and so on.

# Rules

Preset rules are shown here.

* Position
  * (minX, minY, minZ) -> (maxX, maxY, maxZ)
* Dimension
  * `minecraft:overworld`
  * `minecraft:the_nether`
  * `minecraft:the_end`
  * Other dimensions added by mods.
* Entity Type
  * `minecraft:zombie`
  * `minecraft:skeleton`
  * `minecraft:bat`
  * `minecraft:cow`
  * And so on. You can set mobs added by their mods.
* Biome
  * Plain(`minecraft:plains`)
  * Jungle(`minecraft:jungle`)
  * and others.
* Light Level
  * Layer and Level
  * Layer is one of SKY, BLOCK.
    * SKY means the light level from sunlight.
    * BLOCK means the light level from sunlight and Blocks such as Torch and Glowstone.
  * If the specified level is the light level or over, the spawn is denied.
    * The rule has 10 and actual level is 10, then mobs won't spawn.
    * The rule has 10 and actual level is 12, then mobs won't spawn.
    * The rule has 10 and actual level is 9, then mobs **will** spawn.
* Entity Classification
  * monster
  * creature
  * ambient
  * water_creature
  * water_ambient
  * misc
* Spawn Reason
  * natural
  * chunk\_generation
  * spawner
  * structure
  * breeding
  * mob\_summoned
  * jockey
  * event
  * conversion
  * reinforcement
  * triggered
  * bucket
  * spawn\_egg
  * command
  * dispenser
  * patrol
* Biome
  * Biome ID(See [official wiki](https://minecraft.fandom.com/wiki/Biome#Biome_IDs) for detail)
* Biome Category

You can combine these rules with And, Or, Not. 

Some examples are available in [this page](https://github.com/Kotori316/LimitMobSpawn/tree/master/src/test/resources/data/limitmobspawn/limitmobspawn).

# How to change setting

## Data Pack

Place Json in data pack.

In 1.16, `<date pack name>/data/<namespace>/limit-mob-spawn/*.json`

In 1.17, `<date pack name>/data/<namespace>/limitmobspawn/*.json`

An example of data pack is available.
* [1.16.5](https://drive.google.com/file/d/1dKllWKcMzzbntWeRdm5vqLF0EbD-vGNg/view?usp=sharing)
* [1.17](https://drive.google.com/file/d/10_pWMPAv-ViA1Luz7esKiaAlLvDiwaii/view?usp=sharing)

## Command

You can use `/limitmobspawn`(in 1.16, `/limit-mob-spawn`) commands. See the suggestion for command execution.

In default, executing commands requires permission(cheating). It can be changed in config generated in each save data directory.

## Limitation of number of mobs by entity category

`/limitmobspawn category_limit set <category> <limit>`

Try this in flat world at night. The default limit of Monsters is 80. If you change it to 200, the number of Monsters will suddenly increase.
