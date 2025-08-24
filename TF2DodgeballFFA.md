# TF2DodgeballFFA

Enables a free-for-all (FFA) mode where all rockets are neutral and can be deflected by anyone.

## Functionality

This plugin manages an FFA mode where team affiliations are ignored for rocket ownership. It includes a vote system for players to enable or disable the mode. It also features logic to automatically switch players to balance teams if one team becomes empty and can be configured to automatically disable itself if a bot joins the server.

## Commands

- `sm_ffa` (Admin only: `ADMFLAG_CONFIG`)
  - Forcefully toggles FFA mode on or off.
- `sm_voteffa`
  - Starts a public vote to enable or disable FFA mode.

## Cvars

- `tf_dodgeball_ffa_bot` (Default: `1`)
  - If `1`, FFA mode will be temporarily disabled if a bot joins the server.
- `tf_dodgeball_ffa_timeout` (Default: `150`)
  - Cooldown in seconds between FFA votes.
- `tf_dodgeball_ffa_duration` (Default: `20`)
  - Duration in seconds that an FFA vote will last.
- `tf_dodgeball_ffa_mode` (Default: `1`)
  - Determines how active rockets are handled when FFA is toggled.
    - `0`: No effect.
    - `1`: Destroys all active rockets.
    - `2`: Immediately changes the team of all active rockets.
- `tf_dodgeball_ffa_stealing` (Default: `1`)
  - If `1`, allows rocket stealing in FFA mode.
- `tf_dodgeball_ffa_disablecfg` (Default: `sourcemod/dodgeball_ffa_disable.cfg`)
  - Path to a config file to execute when FFA mode is disabled.
- `tf_dodgeball_ffa_enablecfg` (Default: `sourcemod/dodgeball_ffa_enable.cfg`)
  - Path to a config file to execute when FFA mode is enabled.
- `tf_dodgeball_ffa_teams` (Default: `1`)
  - If `1`, automatically moves a player to an empty team to keep the game going.