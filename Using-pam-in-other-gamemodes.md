# Manually
PAM can be started using the built in [rtv functionality](https://github.com/Reispfannenfresser/partly-adequate-mapvote/wiki/Main-Features#rtv).

PAM can also be started (and cancelled) using [ULX](https://steamcommunity.com/sharedfiles/filedetails/?id=557962280).

# Automatically
These are the functions to start/cancel PAM with.

Name | Description
-|-
PAM.Start | Starts PAM
PAM.Cancel | Cancels PAM

To make delayed rtv pop up you can use these lines:
```lua
if GetConVar("pam_rtv_delayed"):GetBool() then
    PAM.CheckForRTV();
end
```

Check [this file](https://github.com/Reispfannenfresser/partly-adequate-mapvote/blob/master/partly_adequate_mapvote/lua/pam/server/sv_autovote.lua) for an example implementation for the terrortown gamemode.