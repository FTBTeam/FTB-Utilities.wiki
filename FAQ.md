## My mod isn't working, help!

First make sure Sponge or Spigot or other non-Forge mod/plugin loaders are installed. FTB Utilities doesn't work well with those. If not, make an issue or ask question on discord.

## How to use ranks/permissions?

Read the [Ranks page](https://github.com/FTBTeam/FTB-Ranks/wiki)

## How to allow player to use an OP command?

Add command permission node, like `command.tp: true` under `player` (or any other) rank in `local/ranks.txt`.

You can also run command `/ranks setp player command.tp true`

## Where can I see list of all permission/command nodes?

Add Aurora mod and open [http://localhost:48574/ftb-utilities/ranks/permissions](http://localhost:48574/ftb-utilities/ranks/permissions) in browser.

## How to change max homes for players?

Same as allowing a command, except use `ftbutilities.homes.max: 30` node. Change 30 to any number >= 0.

## How to change max claimable/loadable chunks for players?

Same as allowing a command, except use `ftbutilities.claims.max_chunks: 30` and/or `ftbutilities.chunkloader.max_chunks: 30` nodes. Change 30 to any number >= 0.

## How to claim spawn chunks / different area?

`/team create_server_team spawn` - to create spawn team

`/team settings_for spawn` - to edit spawn team settings

`/chunks claim_as spawn 5` - to claim 5 chunk radius from your position as spawn team

## How to change cooldown & warmup timers for /home to 0 seconds?

Change `ftbutilities.homes.cooldown` permission to `0s` to change the timer that prevent you from using command after teleport.

Change `ftbutilities.homes.warmup` permission to `0s` to change the timer that prevents you from teleporting if you move