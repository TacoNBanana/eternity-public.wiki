Requires [gmsv_mysqloo](https://github.com/FredyH/MySQLOO).

## Shared config

Simply edit `gamemode/config/sh_config.lua` to your liking.

## Server config

Copy `gamemode/config/sv_config.lua.example` and `gamemode/config/sv_sql.lua.example` to `gamemode/config/sv_config.lua` and `gamemode/config/sv_sql.lua` and replace the info with that of your own database. The gamemode will automatically generate the necessary tables for you.

The global SQL database was designed to act as a central ban database, easily accessible from multiple different servers running the same gamemode.

For actually getting in the server, run `rpa_setprivatemode player` to temporarily unlock the server, connect, run `rpa_setusergroup <you> dev` to set your own usergroup and then `rpa_setprivatemode admin` to turn private mode back on.