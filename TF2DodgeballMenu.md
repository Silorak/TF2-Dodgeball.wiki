# TF2DodgeballMenu

Provides a comprehensive in-game admin menu for managing the dodgeball gamemode in real-time.

## Functionality

This plugin gives administrators with the `ADMFLAG_CONFIG` flag access to a powerful menu for tweaking almost every aspect of the game. Admins can change properties of active rockets, modify the definitions of rocket classes, adjust spawner behavior, and reload configurations without changing the map.

## Commands

- `sm_tfdb` (Admin only: `ADMFLAG_CONFIG`)
  - Opens the main dodgeball administration menu.

## Cvars

- `tf_dodgeball_sayhook_timeout` (Default: `15.0`)
  - The number of seconds the plugin will listen for chat input after an admin selects a menu option that requires a text/numeric value.