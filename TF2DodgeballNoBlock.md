# TF2DodgeballNoBlock

Removes collision between players on opposing teams.

## Functionality

To prevent body-blocking and improve player movement, this plugin sets the collision group of all players to `COLLISION_GROUP_PUSHAWAY` when they spawn. This makes it so players can pass through enemies freely.

This plugin has no commands or cvars.