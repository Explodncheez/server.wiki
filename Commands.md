`[]` = required field <br> `<>` = optional field

## General Commands
| Command | What it Does |
| :---: | --- |
`/help` | Displays this section in-game.
`/nick [text]` | Sets your nickname. Use & for color codes.
`/nick off` | Clears your nickname.
`/whois [nick/user]` | Tells you the username and nickname of the person.
`/filter` | Toggles chat filter.
`/owo` | Toggles OwO filter.
`/shrug` | Sends the shrug text emoji in chat.
`/safedeposit` | Opens your Safe Deposit box.
`/coords` | Says your current coordinates in chat.
`/rename [text]` | Renames currently held item at the cost of 1 level. Free if holding a [Magic Chisel](https://github.com/Explodncheez/server/wiki/Loot-Chests). No color codes allowed.
`/nametab [text]` | Renames currently held Teleport Tablet for free. Color codes allowed.
`/namesong [text]` | Renames currently held Music Score for free. Color codes allowed.
`/find [name]` | Searches your current world for all of your pets with that name.
`/brag [statistic] <data>` | Officially shouts out your statistic to the world. Use [TAB] to view field possibilities.
`/rank [char] <stat>` | Lists Mob Arena rankings. Use [TAB] to view field possibilities.

## Messaging
| Command | What it Does |
| :---: | --- |
`/me [msg]` | Sends a message emote style.
`/msg [player] [msg]` | Sends a private message to a player.
`/r [msg]` | Replies to your most recent received private message.
`/ignore [player]` | Blocks chat and PMs from a player.
`/unignore [player]` | Undoes the command above.

## Teleportation
| Command | What it Does |
| :---: | --- |
`/home` | Teleport to your home bed. 5 second delay; you must stand still.
`/spawn` | Teleport to the overworld spawn. 5 second delay; you must stand still.
`/tpto [player]` | Request to teleport to a player. Requires 1 Token of Teleportation.
`/tphere [player]` | Ask someone to teleport to you. Requires 1 Token of Teleportation.
`/tpaccept` | Accepts your current pending teleport request.
`/tpdeny` | Rejects your current pending teleport request.

## Lock Signs
| Command | What it Does |
| :---: | --- |
`/lock [line#] [text]` | Change lock sign text on the specified line. Line number starts at 1.

## Land Claiming
| Command | What it Does |
| :---: | --- |
`/claim view` | Lists all your claims, their IDs, and their sizes.
`/claim info <id>` | Views info for the given claim, or your current claim if no region ID is specified. Can be used even `if you don’t own the claim.
`/claim settings <id>` | Opens the settings menu for a given claim, or your current claim if no region ID is specified.
`/claim confirm` | Confirms a claim after selecting a region.
`/claim cancel` | Cancel a region selection.
`/claim unclaim <id>` | Deletes a given claim 
`/claim add [player] <id>` | Add a player to the region specified, or your current region if no region ID is provided.
`/claim remove [player] <id>` | Remove a player from the region specified, or your current region if no region ID is provided.

## Mob Arena
**Available arenas:** 1, 2, 3, 4, 5, 6, 7, 8, 9 j, v, b

| Command | What it Does |
| :---: | --- |
`/ma join [char]` | Joins the specified Mob Arena.
`/ma leave` | Leaves your current Mob Arena.
`/ma spec [char]` | Spectates the specified Mob Arena.

## Hide and Seek
**Available arenas:** 1, 2, 3

| Command | What it Does |
| :---: | --- |
`/hns join` | Teleports you to the Hide and Seek lobby.
`/hns join [char]` | Joins the specified Hide and Seek arena.
`/hns leave` | Leaves your current Hide and Seek arena.

## Super Punch Bows
**Available arenas:** 1, 2, 3

| Command | What it Does |
| :---: | --- |
`/spb join [char]` | Joins the specified SPB arena.
`/spb spec [char]` | Spectates the specified SPB arena.
`/spb leave` | Leaves your current SPB arena.