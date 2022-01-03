# Manually
PAM can be started using the built in [rtv functionality](https://github.com/Reispfannenfresser/partly-adequate-mapvote/wiki/Main-Features#rtv).

PAM can also be started (and cancelled) using [ULX](https://steamcommunity.com/sharedfiles/filedetails/?id=557962280).

# Automatically
Call PAM.Start() to start pam once the round limit is reached.
Call PAM.EndRound() whenever a round ends.

Check [this file](https://github.com/Partly-Adequate/partly-adequate-mapvote/blob/master/partly_adequate_mapvote/lua/pam/server/extensions/terrortown_support.lua) for an example implementation.