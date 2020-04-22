PAM already supports [these](https://github.com/Reispfannenfresser/partly-adequate-mapvote/wiki/List-of-supported-gamemodes) gamemodes natively. Feel free to suggest gamemodes by opening a [new issue](https://github.com/Reispfannenfresser/partly-adequate-mapvote/issues/new?assignees=Reispfannenfresser&labels=enhancement&template=gamemode_request.md&title=%5BGAMEMODE+REQUEST%5D).

# Manually
PAM can be started using the built in [rtv functionality](https://github.com/Reispfannenfresser/partly-adequate-mapvote/wiki/Main-Features#rtv).

PAM can also be started (and cancelled) using [ULX](https://steamcommunity.com/sharedfiles/filedetails/?id=557962280).

# Automatically
These are the functions to start PAM with.

Name | Description
-|-
PAM.Start | Starts PAM

Name | Description | Returns
-|-|-
PAM.CheckForDelayedRTV | This can be called to support the feature of delaying the RTV vote to a more fitting moment. | true when a vote was started, false when it failed.

Check [this file](https://github.com/Reispfannenfresser/partly-adequate-mapvote/blob/master/partly_adequate_mapvote/lua/pam/server/sv_autovote.lua) for example implementations for some gamemodes.