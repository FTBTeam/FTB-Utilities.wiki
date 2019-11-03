## My mod isn't working, help!

First make sure Sponge or Spigot or other non-Forge mod/plugin loaders are installed. FTB Utilities doesn't work well with those. If not, make an issue or ask question on discord.

## How to use ranks/permissions?

Read the [Ranks page](https://github.com/FTBTeam/FTB-Ranks/wiki)

## How to allow player to use an OP command?

Set `command.name` permission to `true`. If command is from mod, then it will have modid in it. For example, `/tp` will be `command.tp` but `/spawn` will be `command.ftbutilities.spawn`.

## Where can I see list of all command nodes?

Add [Aurora mod](https://www.curseforge.com/minecraft/mc-mods/aurora) and open [http://localhost:48574/ftb-utilities/ranks/commands](http://localhost:48574/ftb-utilities/ranks/commands) in browser.

## Where can I see list of all custom permission nodes?

Add [Aurora mod](https://www.curseforge.com/minecraft/mc-mods/aurora) and open [http://localhost:48574/ftb-utilities/ranks/permissions](http://localhost:48574/ftb-utilities/ranks/permissions) in browser.

## How to change max homes for players?

Set `ftbutilities.homes.max` permission to `30` or any other number you want.

## How to change max claimable chunks for players?

Set `ftbutilities.claims.max_chunks` permission to `30` or any other number you want.

## How to change max loadable chunks for players?

Set `ftbutilities.chunkloader.max_chunks` permission to `30` or any other number you want.

## How to claim spawn chunks / different area?

1. `/team create_server_team spawn` - Create spawn team
2. `/team settings_for spawn` - Edit spawn team settings
3. `/chunks claim_as spawn 5` - Claim 5 chunk radius from your position as spawn team

## How to change cooldown & warmup timers for /home to 0 seconds?

Change `ftbutilities.homes.cooldown` permission to `0s` to change the timer that prevent you from using command after teleport.

Change `ftbutilities.homes.warmup` permission to `0s` to change the timer that prevents you from teleporting if you move