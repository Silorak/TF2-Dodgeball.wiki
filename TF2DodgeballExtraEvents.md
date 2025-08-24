# TF2DodgeballExtraEvents

Adds a custom `on destroyed` event that can be defined in rocket class configurations to execute server commands.

## Functionality

This plugin extends the dodgeball core by allowing map makers and server admins to specify console commands that run whenever a rocket of a certain class is destroyed (e.g., hits a player or a wall). It hooks the `OnTouch` event for rockets and executes the commands defined in the `on destroyed` block of the rocket's configuration. This can be used for custom sounds, effects, or other scripted events.

This plugin has no commands or cvars of its own; its behavior is controlled entirely through the dodgeball configuration files.