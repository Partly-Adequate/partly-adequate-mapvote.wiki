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
