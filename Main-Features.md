# RTV
When enabled, players can use a the command ```pam_rtv``` to start a vote without needing admin permissions. Once enough players ran this commands a vote starts.

# Powerful map filtering
It's possible to specify prefixes which maps must have at least one of.
There is a whitelist and a blacklist to allow/remove specific maps.

# Gamemode Independence
PAM supports [these](https://github.com/Reispfannenfresser/partly-adequate-mapvote/wiki/List-of-supported-gamemodes) gamemodes natively.
Both the RTV functionality and the ULX commands should work across all gamemodes.
There also is an [easy to use API](https://github.com/Reispfannenfresser/partly-adequate-mapvote/wiki/Using-PAM-in-other-gamemodes) to add support manually.

# Extensions
Extensions are additional addons that can change the ux of pam entirely.
PAM has it's own extension manager (accessible via the ```pam_extension_manager``` command).
The extension manager can be used to enable/disable extensions.

There currently are 4 extensions integrated into PAM by default:
- Dark Votescreen (the gui of pam)
- RTV Chat Notifications (sends chat messages for indicating rtv progress)
- RTV Chat Commands (allows players to type "!rtv" or "rtv" in chat to participate in rtv)
- Default Map Icons (searches in the maps and the maps/thumb folder for map icons)

# Playcounts
PAM saves how often each map was played. This is saved server sided.

# QOL
- The command ```pam_toggle_menu``` closes / opens the votescreen once a vote has started
- Adds ULX commands for starting/canceling a vote.
- Supports the TTT2 bind system for all its console commands.

# Default UI Features
- Maps can be marked as favorite for easier access.
- There is a search bar.
- Maps can be sorted
- There is an option to only show maps that are being voted on currently