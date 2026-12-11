---
tags:
  - Project-Zomboid
---
[[Project Zomboid]]
[[PZS Server Save Data]]

---
# How To Use
Admin commands are executed either through the *server console window* or *in-game chat*. All commands **MUST** be preceded by a forward-slash `/` provided the user attempting the command has admin status.

>[!warning] Some things are **case-sensitive** (e.g. Base.Axe works, but not base.axe)
## Commands
`/help` - for a list of available commands. 
`/help <COMMAND>` - can also be used to get specific help for a single command.
## Admin Commands
`/additem` - Give an item to a player. If no username is given then you will receive the item yourself. Count is optional. 
Use: `/additem "username" "module.item" count`.

> [!example]  
> `/additem "rj" Base.Axe 5`

`/addkey` - Give a key to a player. If no username is given then you will receive the item yourself. Key name is optional. 
Use: `/addkey "username" "keyId" "name"`.

> [!example]  
> `/addkey "rj" "7295" "Gift Key"`

`/addsteamid` - Use this command to add a SteamID to a list of allowed SteamIDs on server. Use: `/addSteamID "steamid"`.

`/addtosafehouse` - WIP: UI_ServerOptionDesc_AddToSafehouse.

`/adduser` - Use this command to add a new user to a whitelisted server. 
Use: `/adduser "username" "password"`.

`/addvehicle` - Spawn a vehicle. 
Use: `/addvehicle "script" "user or x,y,z"`.

> [!example]  
> `/addvehicle "Base.VanAmbulance" "rj"`

`/addxp` - Give XP to a player. 
Use `/addxp "playername" perkname=xp`.

> [!example]  
> `/addxp "rj" Woodwork=2`

`/alarm` - Sound a building alarm at the Admin's position. (Must be in a room).

`/banid` - Ban a SteamID. 
Use: `/banid SteamID`.

`/banip` - Ban IP. 
Use: `/banip IP`.

`/banuser` - Ban a user. Add a -ip to also ban the IP. Add a -r "reason" to specify a reason for the ban. 
Use: `/banuser "username" -ip -r "reason"`.

> [!example]  
> `/banuser "rj" -ip -r "spawn kill"`

`/changeoption` - Change a server option. 
Use: `/changeoption optionName "newValue"`.

`/checkModsNeedUpdate` - Indicates whether a mod has been updated. Writes answer to log file.

`/chopper` - Place a helicopter event on a random player.

`/createhorde` - Spawn a horde near a player. Use: `/createhorde count "username"`. Username is optional except from the server console. With no username the horde will be created around you.

> [!example]  
> `/createhorde 150 "rj"`

`/createhorde2` - UI_ServerOptionDesc_CreateHorde2.

`/godmod` - Make a player invincible. If no username is set, then you will become invincible yourself. 
Use: `/godmode "username" -value`.

> [!example]  
> `/godmode "rj" -true`
> 
> Could also use `-false`.

`/godmodplayer` - Make a player invincible. 
Use: `/godmodeplayer "username" -value`.

> [!example]  
> `/godmodeplayer "rj" -true`
> 
> Could also use `-false`.

`/gunshot` - Place a gunshot sound on a random player.

`/help` - List all commands. `/help "command"` Command is optional and will show help for that specific command.

`/invisible` - Make a player invisible to zombies. If no username is set then you will become invisible yourself. 
Use: `/invisible "username" -value`.

> [!example]  
> `/invisible "rj" -true`
> 
> Could also use `-false`.

`/invisibleplayer` - Make a player invisible to zombies. 
Use: `/invisibleplayer "username" -value`.

> [!example]  
> `/invisibleplayer "rj" -true`
> 
> Could also use `-false`.

`/kick` - Kick a user. Add a -r "reason" to specify a reason for the kick. 
Use: `/kickuser "username" -r "reason"`.

`/kickfromsafehouse` - **WIP**: UI_ServerOptionDesc_KickFromSafehouse.

`/lightning` - Use `/lightning "username"`, username is optional except from the server console.

`/list` - **WIP**: UI_ServerOptionDesc_List.

`/log` - Set log level. 
Use `/log "Type" "Level"`.

"Type" can be: "General", "Network", "Multiplayer", "Voice", "Packet", "NetworkFileDebug", "Lua", "Mod", "Sound", "Zombie", "Combat", "Objects", "Fireplace", "Radio", "MapLoading", "Clothing", "Animation", "Asset", "Script", "Shader", "Input", "Recipe", "ActionSystem", "IsoRegion", "UniTests", "FileIO", "Ownership", "Death", "Damage", "Statistic", "Vehicle" or "Checksum".

"Level" can be "Trace", "Debug", "General", "Warning", "Error".

`/noclip` - Makes a player pass through walls and structures. Toggles with no value. 
Use: `/noclip "username" -value`.

> [!example]  
> `/noclip "rj" -true`
> 
> Could also use `-false`.

`/players` - List all connected players.

`/quit` - Save and quit the server.

`/releasesafehouse` - Release a safehouse you own. 
Use `/releasesafehouse`.

`/reloadalllua` - Reload all Lua scripts on the server. 
Use `/reloadalllua`.

`/reloadlua` - Reload a Lua script on the server. 
Use `/reloadlua "filename"`.

`/reloadoptions` - Reload server options (ServerOptions.ini) and send to clients.

`/remove` - **WIP**: UI_ServerOptionDesc_Remove.

`/removeitem` - Remove items from yourself. Removes all items of type if count set to 0. 
Use: `/removeitem "module.item" count`.

> [!example]  
> `/removeitem Base.Axe 5`

`/removemapsymbolsforuser` - Removes all shared in-game map symbols for a specific user. 
Use `/removemapsymbolsforuser "username"`.

`/removesteamid` - Use this command to remove a SteamID from a list of allowed SteamIDs on server. 
Use `/removeSteamID "steamid"`.

`/removeuserfromwhitelist` - Remove a user from the whitelist. 
Use `/removeuserfromwhitelist "username"`.

`/removezombies` - UI_ServerOptionDesc_RemoveZombies.

`/save` - Save the current world.

`/servermsg` - Broadcast a message to all connected players. 
Use `/servermsg "My Message"`.

`/setaccesslevel` - Set access level of a player. Current levels: user, priority, observer, gm, moderator, admin. 
Use `/setaccesslevel "username" "accesslevel"`.

> [!example]  
> `/setaccesslevel "rj" "moderator"`

`/setpassword` - Use this command to change password for a user. 
Use `/setpassword "username" "newpassword"`.

`/showoptions` - Show the list of current server options and values.

`/startrain` - Starts raining on the server. 
Use `/startrain "intensity"`, optional intensity is from 1 to 100.

`/startstorm` - Starts a storm on the server. 
Use `/startstorm "duration"`, optional duration is in game hours.

`/stats` - Set and clear server statistics. 
Use `/stats none/file/console/all period`.

> [!example]  
> `/stats file 10`

`/stoprain` - Stop raining on the server.

`/stopweather` - Stop weather on the server.

`/teleport` - Teleport to a player. Once teleported, wait for the map to appear. 
Use `/teleport "playername"` or `/teleport "player1" "player2"`.

> [!example]  
> `/teleport "rj"`
> 
> `/teleport "rj" "toUser"`

`/teleportplayer` - Teleport a player to another player. 
Use `/teleportplayer "player1" "player2"`.

> [!example]  
> `/teleportplayer "rj" "toUser"`

`/teleportto` - Teleport to coordinates. 
Use `/teleportto x,y,z`.

> [!example]  
> `/teleportto 10000,11000,0`

`/thunder` - Use `/thunder "username"`, username is optional except from the server console.

`/unbanid` - Unban a SteamID. 
Use `/unbanid SteamID`.

`/unbanip` - Unban IP. 
Use `/unbanip IP`.

`/unbanuser` - Unban a player. 
Use `/unbanuser "username"`.

`/voiceban` - Block voice from user "username". 
Use `/voiceban "username" -value`.

> [!example]  
> `/voiceban "rj" -true`
> 
> Could also use `-false`.

`/worldgen` - **WIP**: Control full world generator. 
Use commands `/worldgen start`, `/worldgen recheck`, `/worldgen stop`, and `/worldgen status`.

---
[[PZS RCON (Remote Console)]]