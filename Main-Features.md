# Extensions
Extensions are objects that add more features to PAM.

Client sided default extensions:
- Default Map Icons (searches in the maps and the maps/thumb folder for map icons)
- Special Map Icons (searches in the vgui/pam/special_options folder for option icons)

Server sided default extensions:
- Map Provider (configurable map filter)
- Lottery Vote (Default voting system)
- Terrortown Support (support for the terrortown gamemode)

# Gamemode Independence
PAM supports terrortown natively.
Other addons can add support for more gamemodes with pam extensions.

# UI Independence
PAM doesn't come with any ui.
Other addons can add support for more ui systems with pam extensions.

# Voting System Independence
Pam comes with Lottery voting.
Other addons can add more voting systems with pam extensions.

# Vote Power
By default everyone has a vote power of 1.
Other addons can modify the vote power with pam extensions.

# Pickcounts
PAM saves how often each option was picked. This is saved server sided.

# Favorites
Options can be added to favorites which allows for easier navigation.

# QOL
- The command ```pam_toggle_menu``` closes / opens any votescreen once a vote has started
- Adds ULX commands for starting/canceling a vote.