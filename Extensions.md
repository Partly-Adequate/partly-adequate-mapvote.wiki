Extensions are a way to extend PAM's functionality

# Default Extensions
- The default client extensions are located [here](https://github.com/Partly-Adequate/partly-adequate-mapvote/tree/master/partly_adequate_mapvote/lua/pam/client/extensions).
  - **map icons**
    - Provides map-icons from the `maps` and `maps/thumb` folder.
  - **special icons**
    - Provides icons for special options from the `materials/vgui/pam/special_options` folder.
- The default server extensions are located [here](https://github.com/Partly-Adequate/partly-adequate-mapvote/tree/master/partly_adequate_mapvote/lua/pam/server/extensions)
  - **custom round counter**
    - Can be used to start pam after a set number of rounds. (useful when you intend to provide more than one gamemode on the server)
  - **lottery vote**
    - PAM's default vote results evaluation system. One vote is picked (chances depend on vote power) and the option it votes for is the winner.
  - **plurality vote**
    - Alternative voting system where the option with the most cumulative vote power wins.
  - **map provider**
    - Gives PAM some maps to vote on and allows filtering for certain criteria.
  - **terrortown support**
    - Adds support for the terrortown gamemode.

# Create your own
  1. Create a gmod addon that has a lua file in `lua/pam/client/extensions` or `lua/pam/server/extensions` depending on what kind of extension you want to create.
  2. Add functionality by adding fields to the `PAM_EXTENSION` table from within the script. (The `name` field needs to be set for it to register as an extension.)
  3. fields with names of events will automatically be called as functions. (see event lists below)
  4. Add custom events if you want:
      - Call [PAM.extension_handler.RunEvent](https://github.com/Partly-Adequate/partly-adequate-mapvote/blob/master/partly_adequate_mapvote/lua/pam/sh_extension_handler.lua#L50) to create and run a new regular event. This will also call a hook with the id `PAM_[event_id]` and the parameters.
      - Call [PAM.extension_handler.RunReturningEvent](https://github.com/Partly-Adequate/partly-adequate-mapvote/blob/master/partly_adequate_mapvote/lua/pam/sh_extension_handler.lua#L62) to create and run a new returning event. This will first call a hook with the id `PAM_[event_id]` and the parameters. When the hook returns nothing it will run this event on all Extensions until it finds something to return. This will return nil when nothing is found (e.g.: Map icons)
      - Call [PAM.extension_handler.RunAvalanchingEvent](https://github.com/Partly-Adequate/partly-adequate-mapvote/blob/master/partly_adequate_mapvote/lua/pam/sh_extension_handler.lua#L79)` to create and run a new avalanching event. This will first call a hook with the id `PAM_[event_id]` and the parameters. The value the hook returns will be combined with all values all extensions return using the provided combine function. Returns nil when nothing is found. (e.g.: Vote power multipliers)

## Basic example extension
```lua
-- the name of the extension
PAM_EXTENSION.name = "example"
-- this extension will be enabled by default
PAM_EXTENSION.enabled = true

-- It will print "extension initialized" when OnInitialize is called on this extension
function PAM_EXTENSION:OnInitialize()
  print("extension initialized")
end
```

## Client Extensions
- The server will mark all files in `lua/pam/client/extensions` to be sent to clients when they join the server.
- Clients will automatically include all files in `lua/pam/client/extensions`.

### Structures
- OptionInfo
  - id
    - number used for unique identification
  - name
    - the option name as a string
  - playcount
    - the number of times this option has been picked

### Important Variables
Name | Type/value | LifeCycle| Description
-|-|-|-
PAM | table | - | stores all important vote related variables
PAM.STATE_DISABLED | - | Constant | unique identifier for the state when no vote has started yet
PAM.STATE_STARTED | - | Constant  | unique identifier for the state when a vote has started, but the winner yet has to be decided
PAM.STATE_FINISHED | - | Constant  | unique identifier for the state when a vote has finished and the winner is decided
PAM.state | - | gets updated on state changes | stores the current state of the vote.
PAM.options | table(OptionInfo) | only valid while a vote is happening | stores all currently votable options once a vote has started
PAM.option_count | int | only valid while a vote is happening | stores the total number of options
PAM.special_option_count | int | only valid while a vote is happening | stores the total number of special options
PAM.votes | table(SteamID->OptionID) | only valid while a vote is happening | stores all current votes
PAM.vote_type | string | only valid while a vote is happening | stores the id of the current vote type
PAM.winning_option_id | int | only valid when the winner was announced | stores the id of the option that has won the vote
PAM.ends_at | int | only valid while a vote is happening | stores the point in time at which the winning option will be selected

### Important Functions
Name | Parameters | Returns | Description
-|-|-|-
PAM.AddToFavorites | string (option_name) |  | Adds the given option to favorites.
PAM.RemoveFromFavorites | string (option_name) | | Removes the given option from favorites.
PAM.IsFavorite | string (option_name) | bool | Checks if the given option is favorited.
PAM.Vote | int (option_id) | | Makes the local player vote for the option with the given id.
PAM.UnVote | | | Makes the local player revoke their vote.
PAM.GetIconMaterial | string (option_name) | Material (option icon) or nil | Searches for an icon for the given option and returns it as a material. When no icon is found it returns nil.

### Regular Events

Name|Description|parameters
-|-|-
Initialize | Called when the extension is registered. This is the only event that's also called when the extension is disabled |
OnInitialize | Called during the Initialize hook |
ToggleVisibility | Called when a client uses the "pam_toggle_menu" command. Use this to hide/show custom PAM votescreens. |
OnVoteStarted | Called when a vote starts. The PAM table is full of all information about the current vote at this point. |
OnVoteCanceled | Called when the current vote is canceled. |
OnWinnerAnnounced | Called when the winner of the vote is announced. The PAM table contains information on the winner at this point. |
OnVoterAdded | Called when a client has voted for an option | `ply` the voter, `number` the id of the option
OnVoterRemoved | Called when a client removed their vote for an option | `ply` the voter
OnOptionFavorited | Called when the client adds an option to their favorites | `string` the name of the option
OnOptionUnFavorited | Called when the client removes an option from their favorites | `string` the name of the option
OnGamemodeChanged | Called when the current gamemode changes | `string` the name of the gamemode

### Returning Events
Name|Description|parameters
-|-|-
GetIconMaterial | Gets the material for a votable option | `string` name of the option

### Avalanching Events
Name|Description|combine_function|parameters
-|-|-|-


## Server Extensions
- The server will automatically include all files in `lua/pam/server/extensions`.

### Structures
- OptionInfo
  - id
    - number used for unique identification
  - name
    - the option name as a string
  - playcount
    - the number of times this option has been picked

### Important Variables
Name | Type/value | LifeCycle| Description
-|-|-|-
PAM | table | - | stores all important vote related variables
PAM.STATE_DISABLED | - | Constant | unique identifier for the state when no vote has started yet
PAM.STATE_STARTED | - | Constant  | unique identifier for the state when a vote has started, but the winner yet has to be decided
PAM.STATE_FINISHED | - | Constant  | unique identifier for the state when a vote has finished and the winner is decided
PAM.state | - | gets updated on state changes | stores the current state of the vote.
PAM.options | table(OptionInfo) | only valid while a vote is happening | stores all currently votable options once a vote has started
PAM.option_count | int | only valid while a vote is happening | stores the total number of options
PAM.special_option_count | int | only valid while a vote is happening | stores the total number of special options
PAM.votes | table(SteamID->OptionID) | only valid while a vote is happening | stores all current votes
PAM.vote_type | string | stores the id of the current vote type
PAM.winning_option_id | int | only valid when the winner was announced | stores the id of the option that has won the vote
PAM.ends_at | int | only valid when a voting | stores the point in time at which the winning option will be selected

### Important Functions

Name | Parameters | Returns | Description
-|-|-|-
PAM.Start | string (vote type), function (winner callback override), number (vote length override) |  | Starts a vote. Defaults to a mapvote
PAM.RegisterOption | string (option_name), function option_win_callback | | Registers an option for the current vote. leave option_win_callback blank to use the default callback for the vote.
PAM.ChangeGamemode | table (option) | | Change the gamemode to the one provided in option.name
PAM.ChangeMap | table (option) | | Change the map to the one provided in option.name
PAM.EndRound | | | Notify PAM that the round has ended by calling this function.
PAM.Cancel | | | Cancel the current vote
PAM.GetPickCount | option_name | number | Returns the amount of times the option was picked.

### Regular Events

Name|Description|parameters
-|-|-
Initialize | Called when the extension is registered. This is the only event that's also called when the extension is disabled |
OnInitialize | Called during the Initialize hook |
StateRequest | Called when a client requests a state update. | `ply` the client that requested the update
RegisterSpecialOptions | Called to register special voting options with [PAM.RegisterOption](https://github.com/Partly-Adequate/partly-adequate-mapvote/blob/master/partly_adequate_mapvote/lua/pam/server/sv_pam.lua#L69) |
RegisterOptions | Called to register special voting options with [PAM.RegisterOption](https://github.com/Partly-Adequate/partly-adequate-mapvote/blob/master/partly_adequate_mapvote/lua/pam/server/sv_pam.lua#L69) |
OnVoteStarted | Called when a vote is started |
OnOptionWon | Called when the winner is clear | `option` the winning option
OnGamemodeChanged | Called when the gamemode is changed using [PAM.ChangeGamemode](https://github.com/Partly-Adequate/partly-adequate-mapvote/blob/master/partly_adequate_mapvote/lua/pam/server/sv_pam.lua#L108) | `string` the name of the new gamemode
OnRoundEnded | Called when the current round ends |
PreMapChanged | Called before the map is changed using [PAM.ChangeMap](https://github.com/Partly-Adequate/partly-adequate-mapvote/blob/master/partly_adequate_mapvote/lua/pam/server/sv_pam.lua#L124) | `string` map_name
OnVoteCanceled | Called when the vote is canceled |
OnVoterAdded | Called when a voter is added | `ply` voter, `number` option_id
OnVoterRemoved | Called when a voter is removed | `ply` voter
SetRoundCounter | Changes the current round counter of the custom round counter extension | `number` new value |

### Returning Events
Name|Description|parameters|return type
-|-|-|-
GetWinningKey | Find and return the winning option_id out of a table of vote results | | `table` A table that translates from option ids to the total vote power. | `string`
GetRoundCounter | Returns the current round counter of the custom round counter extension | | `number`

### Avalanching Events
Name|Description|Combine Function|parameters
-|-|-|-
GetVotePower | Find and return the vote power for any given player | The vote power will be multiplied with all other vote powers other addons provide. | `steamid` the steam id of the player to determine the vote power for
