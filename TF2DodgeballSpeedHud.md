# TF2DodgeballSpeedHud

Displays the speed of active rockets to all players via a HUD element.

## Functionality

This plugin creates a heads-up display (HUD) that shows real-time information about active rockets.

-   **Single Rocket:** If only one rocket is active, its speed in MPH is displayed in the center of the screen.
-   **Multiple Rockets:** If multiple rockets are active, a list of the top 5 fastest rockets is displayed on the left side of the screen. This list includes each rocket's speed (MPH and Hammer Units), its deflection count, and its class name.
-   **Player Preference:** Each player can toggle the HUD on or off for themselves using a chat command. This preference is saved in a client cookie, so it will be remembered across sessions.

## Commands

-   `sm_speedhud` (Alias: `sm_shud`)
    -   Toggles the rocket speed HUD display for the player who uses the command.

## Cvars

-   `tfdb_speedhud_enabled` (Default: `1`)
    -   Globally enables or disables the speed HUD for everyone on the server.