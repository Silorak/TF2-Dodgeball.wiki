# TF2DodgeballTrails

Adds support for custom particle effects and sprite trails on rockets.

## Functionality

This plugin reads the dodgeball configuration files to apply custom particle effects (`trail particle`) and sprite trails (`trail sprite`) to rockets. It also provides commands for players to toggle the visibility of these effects for performance or preference reasons.

## Commands

- `sm_rockettrails` / `sm_hidetrails` / `sm_toggletrails`
  - Toggles the visibility of custom particle trails for the player.
- `sm_rocketsprites` / `sm_hidesprites` / `sm_togglesprites`
  - Toggles the visibility of custom sprite trails for the player.

## Natives

This plugin provides a set of natives for other plugins to interact with its trail system. For a full list, please refer to the `tfdbtrails.inc` include file.