# Giant Phantoms

With PhantomSpawnControl you are able to not only control when a phantom will spawn, but also what attributes like health or damage it will have. Those customized phantoms are called **giant phantoms**. 

If you not already have an idea in which this is heading, you might want to watch [xisumavoid's video](https://www.youtube.com/watch?v=k90RveOYiE0&feature=emb_logo) which has the same basic idea. The following will explain how to configure them properly.

All loaded and saved data is stored in _giantPhantomsConfiguration.yml_. It is possible to change data by manually editing the file while the server is not running but please be aware that as long as you are not sure about what you are doing I would recommend sticking to the provided commands.

## Configuration
A giant phantom has the following attributes:

| Name | Type | Special Properties* | Description |
| --- | --- | --- | --- |
| score | Integer | final, unique | the no rest ticks (relative) |
| name | String | -/- | the displayed name |
| size | Integer | must be >= 0 | the size |
| health | Double | must be > 0 | the health |
| speed | Double | -/- | the speed |
| follow_distance | Double | must be > 0 | the follow distance |
| attack_damage | Double | must be >= 0 | the attack damage |
| lootTable | List of Strings | lootTables must be registered | the (weighted) loot tables |

 *_**final** = cannot be changed; **unique** = is unique among all other._

For information about changing those attributes via commands (recommended), please see the [commands section](https://github.com/Alex39099/PhantomSpawnControl/wiki/Giant-Phantoms#commands).

### Score Attribute
Each player on your server has a specific amount of no rest ticks. This value is increasing in the background until it gets reset, for example by entering a bed. In the _config.yml_ you already configured a minimum amount of no rest ticks (phantom_spawn.spawning_conditions.player.score.min_score) a player must have in order to get haunted by phantoms. 

The **score** attribute of a giant phantoms is relative to this value. The specific giant phantom will be able to spawn after score + the value you set in the _config.yml_. 

**A quick example:** Let the value in the _config.yml_ be 72000 and you configured a giant phantom with a score of 500. Then this giant phantom is able to spawn after 72500 ticks.

But the score attribute not only configures if a giant phantom can spawn but also **how likely it will spawn**. The spawn chance of a giant phantom is determined by the following rules:
- The no rest ticks of a player have to be above [...]min_score + **score** (see second paragraph)
- For each additional tick above this value the giant phantom will get one additional chance to spawn until the next higher giant phantom is reached.
- In the end a giant phantom will be chosen randomly in consideration of all chances.

### Name Attribute
With the **name** attribute of a giant phantom you are able to customize the displayed name above the phantom's head and also the death message. If you want to reset the name, just set (you guessed it) "reset" as name.

The attribute also supports all known [Bukkit color codes](https://serverfinder.weebly.com/bukkit-colour-codes.html). For example "&CPhantom" will display the name Phantom with a red color.

### Size Attribute
The **size** of a giant phantom is limited to 64 by vanilla Minecraft.

### Speed Attribute
Just to give you a fair warning: While testing the movement speed of a phantom did not change noticeably by changing its corresponding attribute. Although this attribute is set correctly by the plugin, it seems like vanilla Minecraft does not consider this value as intended. However I decided to keep it because this behavior is a bug in my eyes and may change in the future.

### Follow_Distance Attribute
You guessed it: The follow distance of a giant phantom is not only limited by vanilla Minecraft but also by Spigot. The tracking limits can be found in the _spigot.yml_ under _entity-tracking-range_.

### Attack_Damage Attribute
The attack_damage of a giant phantom is the generic damage it deals with one single attack. While testing it also seemed like the formula generic damage + size is not applied.

### LootTable Attribute
The **lootTable** attribute is a bit different to all other. It is a list of weighted loot tables. The weight determines how likely this specific loot table will drop on death. The default weight is 1. 

**A quick example**: A giant phantom has two loot tables added, one with weight 5 and one with 2. If the giant phantom dies it will drop in 5/7 cases the 5-weighted loot table and in 2/7 cases the 2-weighted loot table.

**Please be aware of the following:**
- if no loot table is specified a giant phantom will drop the default vanilla loot.
- all loot tables must be registered in order to drop. Not registered loot tables can cause the phantom to drop the default vanilla loot instead of your custom loot. Please see [[Loot Tables]] for more information.
- loot tables are not persistent with server restarts. So if a giant phantom spawns and you restart your server, it will drop the vanilla loot again.

## Commands
All commands support tab completion and have their own help command. Just type "help" as first parameter of the command. Parameter surrounded by [] are optional.

The following is a list of all sub commands of the command ``/phantomspawncontrol giantPhantoms <subCmd>``
| Sub-Command | Description | Note |
| --- | --- | --- |
| ``list`` | lists all giant phantoms | -/- |
| ``add <score> [<list of attributes>]`` | adds a giant phantom | LootTables must be set separately |
| ``remove <score>`` | removes a giant phantom | -/- |
| ``set <score> stats <option> <value>`` | sets a giant phantom's stat | LootTables must be set separately |
| ``set <score> lootTable add <lootTable> [<weight>]`` | adds a lootTable to a giant phantom | default weight is 1 |
| ``set <score> lootTable remove <lootTable>`` | removes a lootTable from a giant phantom | -/- |
| ``summon <score>`` | summons a giant phantom | lootTable will always be random |
