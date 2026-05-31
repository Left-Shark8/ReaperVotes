# ReaperVotes

RocketMod plugin for Unturned.

## What It Does

- Adds configurable player votes.
- Players start a vote with `/cv <alias>`.
- Other players vote yes by running the same `/cv <alias>` while that vote is active.
- If the vote reaches the configured yes percentage before the timer ends, the configured server command runs as console.
- Vote cooldowns are tracked in memory until the plugin/server restarts.

## Commands

- `/cv list` shows enabled vote aliases.
- `/cv <alias>` starts a vote or casts a yes vote for the active matching vote.
- `/customvote <alias>` is an alias for `/cv`.

## Permissions

- `reapervotes.cv` is required to use the command.
- Individual vote permissions only apply when a vote has `RequirePermission="true"`.
- Individual vote permission format: `reapervotes.vote.<lowercase vote name>`.

## Install

Drag the included `Plugins` folder into the server's `Rocket` folder.

```text
Rocket/
  Plugins/
    ReaperVotes.dll
    ReaperVotes/
      ReaperVotes.configuration.xml
      ReaperVotes.en.translation.xml
```

No extra `Libraries` DLLs are required beyond normal Rocket/Unturned server libraries.

## Current Server Votes

- `d`: runs `/day`
- `n`: runs `/night`
- `w`: runs `/weather none`
- `bm`: runs `/bloodmoon`
- `airdrop`: runs `/airdrop`
- `money`: runs `/hb`
- `envoy`: runs `/callenvoy`

All current votes require 50% yes votes and have a 60 second vote timer.

