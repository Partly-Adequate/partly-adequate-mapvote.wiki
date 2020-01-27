# Main Configuration
The Configuration file for this addon is located in the "GarrysMod/garrysmod/data/pam/" folder and looks like this:
```json
{
	"map_prefixes":["ttt_"],
	"max_map_amount":15.0,
	"vote_length":30.0,
	"maps_before_revote":3.0
}
```

| Variable | Description | Default Value | Constraints | Examples |
| --- | --- | --- | --- | --- |
| map_prefixes | When at least one of the listed prefixes appears in the map name it will be able to be selectable. | ["ttt_"] | must be a string array | when empty no maps will be selectable |
| max_map_amount | The amount of selectable maps | 15.0 | must be an integer | when set to 0 no maps will be selectable / when set to 5 there will be 5 maps selectable when at least 5 maps fit at least one prefix |
| vote_length | The length of the voting time | 30.0 | must be a number / mustn't be negative | when set to 30 players will have 30 seconds to vote on maps |
| maps_before_revote | The amount of rounds needed before a map can be played again | 3.0 | must be an integer / mustn't be negative | when set to 0 no maps will be blacklisted / when set to 1 only the current map will be blacklisted / when set to 5 the last played maps will be blacklisted |

Every time it seems no map will be playable (e.g no map has a fitting prefix) it will add the current map to the selection. This way it is assured the game will not end in a "softlock"

# RTV Configuration
The RTV configuration file is located in the "GarrysMod/garrysmod/data/pam/" folder and looks like this:
```json
{
	"is_enabled":false,
	"needed_player_percentage":0.6,
	"vote_length":30.0,
	"allow_all_maps":false
}
```

| Variable | Description | Default Value | Constraints | Examples |
| --- | --- | --- | --- | --- |
| is_enabled | enables/disables the RTV feature | false | must be true or false | - |
| needed_player_percentage | the percentage of players needed to start a vote using rtv | 0.6 | must be a floating point value between 0 and 1 | X -> when the amount of players wanting rtv is bigger than X * the amount of players in the game a vote starts |
| vote_length | the length of the voting time | 30.0 | must be a non negative number | X -> the players have X seconds to vote |
| allow_all_maps | allows ignoring the map restrictions from max_map_amount and maps_before_revote | false | must be true or false | - |
