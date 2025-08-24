# TF2DodgeballAntiSwitch

Locks the target of a rocket after it has been deflected by a player.

## Functionality

This plugin prevents players from quickly switching a rocket's target between deflects. When a player deflects a rocket, the plugin "locks in" that rocket's target. If the same player deflects another rocket shortly after, it will be forced to acquire the same, original target. This promotes more deliberate gameplay and can be configured to apply only to bots.

## Cvars

- `tf_dodgeball_switch_bot` (Default: `1`)
  - If `1`, the target-locking logic is only applied to bots (fake clients).
  - If `0`, the logic applies to all players.