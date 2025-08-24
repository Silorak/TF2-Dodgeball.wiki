# Configuration Guide

The Dodgeball gamemode is highly customizable through a set of KeyValue configuration files located in your server's `addons/sourcemod/configs/dodgeball/` directory. This guide covers all the parameters you can use to create your own unique rockets and gameplay experience.

## `general.cfg`

This is the main and most important configuration file. It is loaded on every map and defines the fundamental elements of the gamemode: **Rocket Classes** and **Spawners**.

---

### Section: `classes`

This section contains definitions for every type of rocket that can exist on your server. Each rocket type is defined within its own block, named with a short, unique identifier (e.g., `"common"`, `"nuke"`).

#### Rocket Class Parameters

Here is a complete list of all parameters you can use within a rocket class block.

##### **Basic Parameters**
These define the rocket's identity and appearance.

-   `"name"`: The full, user-friendly name of the rocket (e.g., `"Homing Rocket"`).
-   `"model"`: The file path to a custom `.mdl` file for the rocket. If left empty, it uses the default rocket model.
-   `"is animated"` (`0` or `1`): Set to `1` if your custom model has animations.

##### **Behavior Parameters**
These control the rocket's core logic and targeting.

-   `"behaviour"`: Sets the homing logic.
    -   `"homing"`: Modern, smooth turning behavior.
    -   `"legacy homing"`: Classic, more rigid turning behavior.
-   `"elevate on deflect"` (`0` or `1`): If `1`, the rocket will gain altitude after being deflected.
-   `"neutral rocket"` (`0` or `1`): If `1`, the rocket has no team and can be deflected by anyone. It will target players on both teams.
-   `"keep direction"` (`0` or `1`): If `1`, the rocket will maintain its forward momentum after bouncing off a surface.
-   `"teamless deflects"` (`0` or `1`): If `1`, allows anyone to deflect the rocket, but it will still only target enemies of the deflector.
-   `"reset bounces"` (`0` or `1`): If `1`, the rocket's bounce counter is reset to zero every time it's deflected.
-   `"no bounce drags"` (`0` or `1`): If `1`, prevents players from "dragging" the rocket's aim after it has bounced.
-   `"can be stolen"` (`0` or `1`): If `1`, allows players to "steal" the rocket by getting very close to its target.
-   `"steal team check"` (`0` or `1`): If `1`, when using a neutral rocket, a steal will only succeed if the stealer is on the same team as the target.

##### **Sound Parameters**
These control the audio cues for the rocket.

-   `"play spawn sound"` (`0` or `1`): If `1`, plays a sound when the rocket is created.
-   `"play beep sound"` (`0` or `1`): If `1`, plays a repeating sound as it flies.
-   `"play alert sound"` (`0` or `1`): If `1`, plays a sound for the player who becomes the new target.
-   `"spawn sound"`: Path to a custom spawn sound file.
-   `"beep sound"`: Path to a custom beep sound file.
-   `"alert sound"`: Path to a custom alert sound file.
-   `"beep interval"`: Time in seconds between beeps (e.g., `"0.5"`).

##### **Movement & Damage Parameters**
These control the rocket's speed, turning, and power.

-   `"damage"`: The base damage of the rocket.
-   `"damage increment"`: How much damage is added after each successful deflect.
-   `"speed"`: The base speed in Hammer Units.
-   `"speed increment"`: How much speed is added after each successful deflect.
-   `"speed limit"`: The maximum speed the rocket can reach. `0` disables the limit.
-   `"turn rate"`: How quickly the rocket can turn. A value between `0.0` and `1.0`.
-   `"turn rate increment"`: How much is added to the turn rate after each deflect.
-   `"turn rate limit"`: The maximum turn rate the rocket can have. `0` disables the limit.
-   `"elevation rate"`: How quickly the rocket gains altitude if `"elevate on deflect"` is enabled.
-   `"elevation limit"`: The maximum pitch angle the rocket can reach while elevating.
-   `"control delay"`: Time in seconds after a deflect before the rocket starts homing on its new target.
-   `"drag time min"` / `"drag time max"`: Defines the time window in seconds during which a player can "drag" the rocket's aim.
-   `"max bounces"`: The number of times the rocket can bounce off a surface before exploding.
-   `"bounce scale"`: A multiplier for the rocket's velocity after a bounce (e.g., `"1.0"` is full velocity, `"0.5"` is half).
-   `"critical chance"`: The percentage chance (`0`-`100`) for the rocket to be a critical hit, tripling its damage.

##### **Modifier Parameters**
These dynamically adjust rocket stats based on game conditions.

-   `"no. players modifier"`: A value added to speed/damage increments for each player on the server.
-   `"no. rockets modifier"`: A value added to speed/damage increments for each rocket fired in the round.
-   `"direction to target weight"`: A weighting factor that makes the rocket more likely to choose a target that is already in front of it.

##### **Event Parameters**
These execute console commands when specific events happen. (Requires the **Extra Events Module** for `"on destroyed"`).

-   `"on spawn"`: Command(s) to run when the rocket is created.
-   `"on deflect"`: Command(s) to run when the rocket is deflected.
-   `"on kill"`: Command(s) to run when the rocket kills a player.
-   `"on explode"`: Same as `on kill`, but only triggers once.
-   `"on no target"`: Command(s) to run when the rocket loses its target.
-   `"on destroyed"`: Command(s) to run when the rocket explodes without killing anyone.

---

### Section: `spawners`

This section defines the entities that fire the rockets. You typically have one for each team (e.g., `"red"`, `"blu"`).

-   `"max rockets"`: The maximum number of rockets this spawner can have active at one time.
-   `"interval"`: The minimum time in seconds between rocket spawns.
-   `"<classname>"`: The percentage chance to spawn a rocket from a specific class. The class name must match a name from the `classes` section and end with a `%`. All percentages for a spawner should add up to 100.

**Example Spawner:**
"red"
{
"max rockets"   "1"
"interval"      "2.0"
"common%"       "90"
"nuke%"         "10"
}


---

### Map-Specific & Other Configs

-   **Map Configs**: You can create a file named after a map (e.g., `tfdb_arena_well.cfg`) in the same directory. The settings in this file will be loaded *after* `general.cfg`, allowing you to override properties for that specific map.
-   **`dodgeball_enable.cfg` / `dodgeball_disable.cfg`**: These files are executed when the gamemode starts or stops. They are useful for setting server-wide cvars, like disabling flamethrower ammo (`sm_cvar tf_flamethrower_burstammo 0`).
-   **`dodgeball_ffa_enable.cfg` / `dodgeball_ffa_disable.cfg`**: These are used by the **FFA Module** and are executed when FFA mode starts or stops.