The Dodgeball gamemode is configured primarily through KeyValue files located in `configs/dodgeball/`.

## `general.cfg`

This is the main configuration file for the gamemode. It defines the rocket classes (types of rockets) and the spawners that fire them.

### Rocket Classes

Each rocket class is a block within the `"classes"` section. It defines the rocket's name, model, sounds, speed, damage, and special behaviors. You can create as many custom rocket classes as you want.

**Example:**
"common"
{
"name"          "Homing Rocket"
"behaviour"     "homing"
"damage"        "50"
"speed"         "875"
// ... and many more parameters
}


### Spawners

Each spawner is a block within the `"spawners"` section. It defines how many rockets can be active at once, the interval between spawns, and the probability of spawning each rocket class.

**Example:**
"red"
{
"max rockets"   "1"
"interval"      "2.0"
"common%"       "90"
"nuke%"         "10"
}


### Map-Specific Configs

You can create configs for specific maps by naming them after the map file (e.g., `tfdb_example_map.cfg`). These settings will be loaded *after* `general.cfg`, allowing you to override rocket or spawner properties for that map only.

## Other Config Files

-   `dodgeball_enable.cfg` / `dodgeball_disable.cfg`: Executed by the core plugin when the gamemode is enabled or disabled. Useful for setting global server cvars like `tf_flamethrower_burstammo`.
-   `dodgeball_ffa_enable.cfg` / `dodgeball_ffa_disable.cfg`: Executed by the 