# Manually
PAM can be started using the built in [rtv functionality](https://github.com/Reispfannenfresser/partly-adequate-mapvote/wiki/Main-Features#rtv).

PAM can also be started (and cancelled) using [ULX](https://steamcommunity.com/sharedfiles/filedetails/?id=557962280).

# Automatically
Call [PAM.Start()](https://github.com/Partly-Adequate/partly-adequate-mapvote/blob/master/partly_adequate_mapvote/lua/pam/server/sv_pam.lua#L1) to start pam once the round limit is reached. You don't need to provide any parameters.

Call [PAM.EndRound()](https://github.com/Partly-Adequate/partly-adequate-mapvote/blob/master/partly_adequate_mapvote/lua/pam/server/sv_pam.lua#L120) whenever a round ends.

Check [this file](https://github.com/Partly-Adequate/partly-adequate-mapvote/blob/master/partly_adequate_mapvote/lua/pam/server/extensions/terrortown_support.lua) for an example implementation.