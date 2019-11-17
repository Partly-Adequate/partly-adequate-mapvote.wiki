The Configuration file for this addon is located in the "GarrysMod/garrysmod/data/pam/" folder and looks like this:
```json
{
	"MapPrefixes":["ttt_"],
	"MaxMapAmount":15.0,
	"VoteLength":30.0,
	"MapsBeforeRevote":3.0
}

```

| Variable | Description | Default Value | Constraints | Examples |
| --- | --- | --- | --- | --- |
| MapPrefixes | When at least one of the listed prefixes appears in the map name it will be able to be selectable. | ["ttt_"] | must be a string array | when empty no maps will be selectable |
| MaxMapAmount | The amount of selectable maps | 15.0 | must be an integer | when set to 0 no maps will be selectable / when set to 5 there will be 5 maps selectable when at least 5 maps fit at least one prefix |
| VoteLength | The length of the voting time | 30.0 | must be a number / mustn't be negative | when set to 30 players will have 30 seconds to vote on maps |
| MapsBeforeRevote | The amount of rounds needed before a map can be played again | 3.0 | must be an integer / mustn't be negative | when set to 0 no maps will be blacklisted / when set to 1 only the current map will be blacklisted / when set to 5 the last played maps will be blacklisted |

Every time it seems no map will be playable (e.g no map has a fitting prefix) it will add the current map to the selection. This way it is assured the game will not end in a "softlock"