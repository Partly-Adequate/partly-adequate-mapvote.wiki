# Manually
PAM can be started using the built in [rtv functionality](https://github.com/Reispfannenfresser/partly-adequate-mapvote/wiki/Main-Features#rtv).

PAM can also be started (and cancelled) using [ULX](https://steamcommunity.com/sharedfiles/filedetails/?id=557962280).

# Automatically
These are the functions to start/cancel PAM with.

Name | Parameters | Returns | Description
-|-|-|-
PAM.Start | number (length of the vote), bool (disable map restrictions) | | Starts PAM with the given parameters.
PAM.Cancel | | | Cancels PAM

(map restrictions are the map amount and the cooldown system. More information [here](https://github.com/Reispfannenfresser/partly-adequate-mapvote/wiki/Configuring-PAM#main-configuration))