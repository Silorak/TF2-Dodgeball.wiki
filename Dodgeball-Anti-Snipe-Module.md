# Dodgeball Anti Snipe Module

Blocks rocket "sniping" (hitting a player who is not the rocket's target) and teamkilling.

## Functionality

This plugin ensures that a rocket can only damage its intended target. It hooks into the `OnTakeDamage` event to check if the victim of a rocket explosion is the rocket's actual target. If not, the damage is nullified. It can also optionally modify collision rules to prevent rockets from physically colliding with players who are not their target.

## Cvars

- `tf_dodgeball_as_damage` (Default: `1`)
  - If `1`, enables the damage-blocking functionality.
- `tf_dodgeball_as_collision` (Default: `1`)
  - If `1`, enables the collision-blocking functionality. Requires the **CollisionHook** extension.