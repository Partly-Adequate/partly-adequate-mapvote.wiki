Everything listed here will change in the next update!!!
===

# Important Clientsided Global Variables

Name | Type/value | LifeCycle| Description
-|-|-|-
PAM | table | - | stores all important vote related variables
PAM.STATE_DISABLED | - | Constant | unique identifier for the state where no vote has started yet
PAM.STATE_STARTED | - | Constant  | unique identifier for the state where a vote has started, but the winner yet has to be decided
PAM.STATE_FINISHED | - | Constant  | unique identifier for the state where a vote has finished and the winner is decided
PAM.State | - | gets updated on state changes | stores the current state of the vote.
PAM.Maps | table of mapinfos | only valid while a vote is happening | stores all currently votable maps once a vote has started
PAM.Votes | table(SteamID->mapID) | only valid while a vote is happening | stores all current votes


## Structures
### MapInfo
  - id
    - number used for unique identification
  - name
    - the mapname as a string
  - playcount
    - the number of times this map has been played

# NetMessages

Name | Parameters | used by...
-|-|-
PAM_Vote | UInt32(mapID) | ...clients to vote on maps
PAM_UnVote | | ...clients to reset their vote on maps
PAM_RTV | | ...clients to participate in RTV

# Hooks
These are for creating custom guis. Returning true in any of these disables the default gui actions

Name | Parameters(Description) | Called whenever...
-|-|-
PAM_OnVoteStarted | | ... a vote starts after the global variables have been initialized
PAM_OnPlayerVoted | player(the player that voted), number(the id of the map the player voted for) | ...a player votes on a map
PAM_OnPlayerUnVoted | player(the player that revokes their vote) | ...a player revokes their vote
PAM_OnWinnerAnnounced | number(the id of the winning map) | ...the winner gets announced

# Examples
- [Custom GUI Example Addon](https://github.com/Reispfannenfresser/ttt-partly-adequate-mapvote/tree/Wiki/ttt_pam_gui_example/)