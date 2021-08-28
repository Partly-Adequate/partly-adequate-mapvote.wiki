(A lot of this will change soon to allow for server sided extensions and better configurability)

# Important Clientsided Variables

Name | Type/value | LifeCycle| Description
-|-|-|-
PAM | table | - | stores all important vote related variables
PAM.STATE_DISABLED | - | Constant | unique identifier for the state where no vote has started yet
PAM.STATE_STARTED | - | Constant  | unique identifier for the state where a vote has started, but the winner yet has to be decided
PAM.STATE_FINISHED | - | Constant  | unique identifier for the state where a vote has finished and the winner is decided
PAM.state | - | gets updated on state changes | stores the current state of the vote.
PAM.maps | table(MapInfo) | only valid while a vote is happening | stores all currently votable maps once a vote has started
PAM.votes | table(SteamID->mapID) | only valid while a vote is happening | stores all current votes
PAM.players_wanting_rtv | table(player) | empty when noone voted for rtv | stores all players who want to rock the vote.
PAM.winning_map_id | int | only valid when the winner was announced | stores the id of the map that has won the vote
PAM.ends_at | int | only valid when a voting | stores the point in time at which the winning map will be selected

## Structures
### MapInfo
  - id
    - number used for unique identification
  - name
    - the mapname as a string
  - playcount
    - the number of times this map has been played

# Global Variables
Identifier | Type/value | Description
-|-|-
"pam_vote_length" | int | synced to the "pam_vote_length" convar
"pam_rtv_enabled" | bool | synced to the "pam_rtv_enabled" convar
"pam_rtv_percentage" | float | synced to the "pam_rtv_percentage" convar 

# Important Clientsided Functions
Name | Parameters | Returns | Description
-|-|-|-
PAM.RegisterExtension | extension | | Adds the extension. Should be called in the "PAM_Register_Client_Extensions" hook.
PAM.AddToFavorites | string (mapname) |  | Adds the given map to favorites.
PAM.RemoveFromFavorites | string (mapname) | Removes the given map from favorites.
PAM.IsFavorite | string (mapname) | bool | Checks if the given map is favorited.
PAM.Vote | int (map_id) | | Makes the local player vote for the map with the given id.
PAM.UnVote | | | Makes the local player revoke their vote.
PAM.VoteRTV | | | Makes the local player vote for RTV.
PAM.UnVoteRTV | | | Makes the loval player revoke their vote for RTV.
PAM.WantsRTV | player (ply) | checks if the given player wants to rock the vote.
PAM.GetMapIconMat | string (mapname) | Material (map icon) or nil | Searches for an icon for the given map and returns it as material. When no icon is found it returns nil.

# Important Hooks
Name | Parameters | Description
-|-|-
"PAM_Register_Client_Extensions" | | This hook should be used for registering extensions.

# Extensions
Extensions are tables which contain values and functions.

Name | Type | Description
-|-|-
name | string | The name the extension manager displays. This should be unique as it is used for identification.
is_enabled | bool | Set to true to automatically enable this extension when loaded.
id | integer | will be set automatically.

There are several functions an extension can contain which will be called automatically.

Name | Parameters | Returns | Description
-|-|-|-
OnEnable | | | Called when the extension gets enabled.
OnDisable | | | Called when the extension gets disabled.
OnVoteStarted | | | Called when a vote starts.
OnVoteCanceled | | | Called when the current vote is canceled.
OnVoterAdded | player (ply), int (map_id) | | Called whenever someone votes for a map. ply is the voting player and map_id the id of the map the player voted on.
OnVoterRemoved | player (ply) | | Called whenever someone revokes their vote for a map. ply is the revoking player.
OnRTVVoterAdded | player (ply) | | Called whenever someone votes for RTV. ply is the voting player.
OnRTVVoterRemoved | player (ply) | | Called whenever someone revokes their vote for RTV. ply is the revoking player.
OnWinnerAnnounced | | | Called whenever the winning map was announced.
ToggleVisibility | | | Called whenever the player uses the "pam_toggle_menu" command. 
GetMapIconMat | string (mapname) | material (map icon) | Called whenever a map icon is searched for. Can be used to load map icons from a different location.

# Examples
This is the basis for any extension
```lua
local extension = {}
-- this extension will be named Example
extension.name = "Example"
-- this extension will be enabled when loaded
extension.is_enabled = true

-- Use the "PAM_Register_Client_Extensions" hook to register your extensions
hook.Add("PAM_Register_Client_Extensions", "PAM_Register_Example", function()
	PAM.RegisterExtension(extension)
end)
```

- [Custom GUI Example Extension](https://github.com/Reispfannenfresser/partly-adequate-mapvote/tree/master/wiki/pam_gui_example)
- [All Default Extensions](https://github.com/Reispfannenfresser/partly-adequate-mapvote/tree/master/partly_adequate_mapvote/lua/pam/client/extensions)