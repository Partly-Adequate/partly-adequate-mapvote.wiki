## General pam features

### Playcounts
Everytime a map is played a counter will increase and be saved server sided.

### RTV
When enabled, players can use a the command "pam_rtv" to start a vote without needing admin permissions. Once enough players ran this commands a vote starts.

### QOL
You can use the command "pam_toggle_menu" to close / reopen the pam menu in case you closed it or want to change your vote.

### Extensions
Extensions are additional addons that can change the ux of pam entirely.
You can use the command "pam_extension_manager" to open the extension manager. You can enable/disable extensions there.

### Soft Dependencies
#### ULX
Adds some useful ulx commands for starting/canceling votes manually.

#### TTT2
Supports the TTT2 bind system for the commands.

## GUI dependent features
These features are supported with the default pam gui. Pam gui extensions may not support all of these.

### Favorising
Maps can be added as favorites. To add/remove them simply click on the heart icon in the lower right corner of the map button.
Favorites are stored client sided.
There is a button to only show favorised maps. Clicking it again will toggle between the favorised only and the regular state.

### Sorting
There is a combobox in the votescreen containing 4 different sort options:
1. Most Played
2. Least Played
3. Name (a-z)
4. Name (z-a)

### Searching
There is a textfield in the votescreen where searchterms can be inserted.
Only maps containing all letters from the searchterm in the correct order in their name will be shown.
With searchterm "ac" and mapname "abc" the map will be shown even though the letters are not adjacent.
