# TF2DodgeballPrint

Provides utility commands for printing formatted messages to game chat.

## Functionality

This plugin is a utility for server administrators and scripters. It allows for printing messages to all players or a single player, with support for special placeholders (e.g., `##1##` would be replaced with the name of player 1). It also supports printing translated phrases from the translation files.

## Commands

- `tf_dodgeball_print <text>` (Admin only: `ADMFLAG_CHAT`)
  - Prints a message to all players.
- `tf_dodgeball_print_c <client> <text>` (Admin only: `ADMFLAG_CHAT`)
  - Prints a message to a specific client.
- `tf_dodgeball_phrase [phrase] [args]` (Admin only: `ADMFLAG_CHAT`)
  - Prints a formatted translation phrase to all players.
- `tf_dodgeball_phrase_c [client] [phrase] [args]` (Admin only: `ADMFLAG_CHAT`)
  - Prints a formatted translation phrase to a specific client.