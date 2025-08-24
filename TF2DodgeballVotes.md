# TF2DodgeballVotes

Allows players to vote on various gameplay modifiers.

## Functionality

This plugin provides a suite of voting commands that allow players to collectively decide on certain game rules for the current map, such as the number of rockets, the primary rocket type, and whether rockets should bounce off walls.

## Commands

- `sm_vrb` / `sm_votebounce` / `sm_voterocketbounce`
  - Starts a vote to enable or disable rocket bouncing.
- `sm_vrc` / `sm_voteclass` / `sm_voterocketclass`
  - Starts a vote to change the primary rocket class that spawns.
- `sm_vrcount` / `sm_votecount` / `sm_voterocketcount`
  - Starts a vote to change the maximum number of rockets that can be active at once.

## Cvars

- `tf_dodgeball_votes_bounce_duration` (Default: `20`)
  - Duration of a rocket bounce vote.
- `tf_dodgeball_votes_class_duration` (Default: `20`)
  - Duration of a rocket class vote.
- `tf_dodgeball_votes_count_duration` (Default: `20`)
  - Duration of a rocket count vote.
- `tf_dodgeball_votes_bounce_timeout` (Default: `150`)
  - Cooldown between rocket bounce votes.
- `tf_dodgeball_votes_class_timeout` (Default: `150`)
  - Cooldown between rocket class votes.
- `tf_dodgeball_votes_count_timeout` (Default: `150`)
  - Cooldown between rocket count votes.