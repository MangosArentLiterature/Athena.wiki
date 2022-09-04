## General commands
`/about` - Prints Athena version information.<br>
**Permissions:** `NONE`

`/global <message>` - Sends a message to all clients across all areas.<br>
**Permissions:** `NONE`

`/motd` - Sends the server's message of the day (MoTD).<br>
**Permissions:** `NONE`

`/move [-u uid1,uid2...] <area>` - Moves user(s) to an area.<br>
**Permissions:** `NONE`, `MOVE_USERS` (If targeting users)<br>
**Arguments:**
* `-u`: Specifies user(s) to move.

`/players [-a]` - Shows players in the current area, or all areas. <br>
**Permissions:** `NONE`<br>
**Arguments:**
* `-a`: Shows players in all areas.

`/pm <uid1>,<uid2>... <message>` - Privately messages user(s).<br>
**Permissions:** `NONE`

`/roll [-p] <dice>d<sides>` - Rolls dice and returns the result(s).<br>
**Permissions:** `NONE`<br>
**Arguments:**
* `-p`: Makes the results of the roll private.

## Area commands
`/allowcms <true|false>` - Toggles allowing CMs in the area.<br>
**Permissions:** `MODIFY_AREA`

`/allowiniswap <true|false>` -  Toggles iniswapping in the area.<br>
**Permissions:** `MODIFY_AREA`

`/areainfo` - Shows information on the current area.<br>
**Permissions:** `NONE`

`/bg <bg>`-  Sets the area's background.<br>
**Permissions:** `CM`

`/charselect [uid1,uid2...]` - Moves self or user(s) back to character select.<br>
**Permissions:** `NONE`, `CM` (If targeting users)

`/cm [uid1,uid2...]` - CMs self or user(s).<br>
**Permissions:** `NONE`, `CM` (If targeting users)

`/doc [-c] [doc]` - Returns or sets the area's doc.<br>
**Permissions:** `NONE`, `CM` (If modifying a set doc)<br>
**Arguments:**
* `-c`: Clears the doc.

`/evimode <any|cms|mods>` - Sets the area's evidence mode.<br>
**Permissions:** `MODIFY_AREA`

`/forcebglist <true|false>` - Toggles enforcing the server BG list in the area.<br>
**Permissions:** `MODIFY_AREA`

`/invite <uid1>,<uid2>...` - Invites user(s) to the area.<br>
**Permissions:** `CM`

`/kickarea <uid1>,<uid2>...` - Kicks user(s) from the area, sending them to area 0.<br>
**Permissions:** `CM`

`/lock [-s]` - Locks the area or sets it to spectatable.<br>
**Permissions:** `CM`<br>
**Arguments:**
* `-s`: Sets the area to spectatable.

`/lockbg <true|false>` - Toggles locking the area's BG<br>
**Permissions:** `MODIFY_AREA`

`/lockmusic <true|false>` - Toggles making music in the area CM only.<br>
**Permissions:** `CM`

`/nointpres <true|false>` - Toggles non-interrupting preanims in the area.<br>
**Permissions:** `MODIFY_AREA`

`/play <song>` - Plays a song, either a local file or a URL.<br>
**Permissions:** `CM`

`/status <idle|looking-for-players|casing|recess|rp|gaming>` - Sets the area's status.<br>
**Permissions:** `CM`

`/swapevi <evi1> <evi2>` - Swaps the positions of two pieces of evidence.<br>
**Permissions:** `NONE`

`/testimony <record|stop|play|update|insert|delete>` - Modifies the testimony recorder, or prints current testimony.<br>
**Permissions:** `CM`

`/uncm [uid1,uid2...]` - Removes self or user(s) as a CM.<br>
**Permissions:** `CM`

`/uninvite <uid1>,<uid2>...` - Uninvites user(s) to the area.<br>
**Permissions:** `CM`

`/unlock` - Unlocks the area.<br>
**Permissions:** `CM`

## Moderator commands
`/ban -u <uid1,uid2>...|-i <ipid1>,<ipid2>... [-d duration] <reason>` - Bans user(s) from the server.<br>
**Permissions:** `BAN`<br>
**Arguments:**
* `-u`: Targets UID(s).
* `-i`: Targets IPID(s).
* `-d duration`: Sets the duration of the ban. If this is not set, default duration will be used.
This should be set in the format: `XsXmXhXdXw`, e.g. `3w` for 3 weeks, or `1h5m` for 1 hour and 5 minutes

`/editban <id1>,<id2>... <reason>` - Changes the reason of ban(s).<br>
**Permissions:** `BAN`

`/getban [-b id|-i ipid]` - Gets bans by banid, IPID, or the 5 most recent bans.<br>
**Permissions:** `BAN_INFO`<br>
**Arguments:**
* `-b`: Specifies the BanID to search for.
* `-i`: Specifies the IPID to search for.

`/kick -u <uid1>,<uid2>...|-i <ipid1>,<ipid2>... <reason>` - Kicks user(s) from the server.<br>
**Permissions:** `KICK`<br>
**Arguments:**
* `-u`: Targets UID(s).
* `-i`: Targets IPID(s).

`/log <area>` - Gets an area's log buffer.<br>
**Permissions:** `LOG`

`/login <username> <password>` - Logs in as moderator.<br>
**Permissions:** `NONE`

`/logout` - Logs out as moderator.<br>
**Permissions:** `NONE`

`/mod [-g] <message>` - Sends a message speaking officially as a moderator.<br>
**Permissions:** `MOD_SPEAK`<br>
**Arguments:**
* `-g`: Sends the message globally.

`/modchat <message>` - Sends a message to the moderator chat.<br>
**Permissions:** `MOD_CHAT`

`/mute [-ic] [-ooc] [-m] [-j] [-d duration] [-r reason] <uid1>,<uid2>...` - Mutes a client from IC/OOC/Music/Judge.<br>
**Permissions:** `MUTE`<br>
**Arguments:**
* `-ic`: Mutes IC chat.
* `-ooc`: Mutes OOC chat.
* `-m`: Mutes changing music.
* `-j`: Mutes judge controls.
* `-d duration`: Sets the duration of the mute. If this is not set, the mute will not expire.
This should be set in the format: `XsXmXh`, e.g. `3s` for 3 seconds, or `1h5m` for 1 hour and 5 minutes
* `-r reason`: Sends a reason for the mute.

`/parrot [-d duration] [-r reason] <uid1>,<uid2>...` - Turns user(s) into a parrot.<br>
**Permissions:** `MUTE`<br>
**Arguments:**
* `-d duration`: Sets the duration of the mute. If this is not set, the mute will not expire.
This should be set in the format: `XsXmXh`, e.g. `3s` for 3 seconds, or `1h5m` for 1 hour and 5 minutes
* `-r reason`: Sends a reason for the mute.

`/unban <id1>,<id2>...` - Nullifies ban(s).<br>
**Permissions:** `BAN`

`/unmute <uid1>,<uid2>...` - Unmutes (or unparrots) user(s)<br>
**Permissions:** `MUTE`

## Admin commands
`/setrole <username> <role>` - Changes a moderator user's role.<br>
**Permissions:** `ADMIN`

`/mkusr <username> <password> <role>` - Creates a new moderator user.<br>
**Permissions:** `ADMIN`

`/rmusr <username>` - Removes a moderator user.<br>
**Permissions:** `ADMIN`