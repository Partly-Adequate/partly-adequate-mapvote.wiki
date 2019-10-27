The RTV configuration file is located in the "pam" folder in the data folder and looks like this:
```json
{
	"IsEnabled":false,
	"NeededPlayerPercentage":0.6,
	"VoteLength":60.0,
	"AllowAllMaps":false
}

```

| Variable | Description | Default Value | Constraints | Examples |
| --- | --- | --- | --- | --- |
| IsEnabled | Enables / Disables the RTV feature | false | must be true or false | when true RTV is enabled / when false RTV is disabled |
| NeededPlayerPercentage | The percantage of players needed to start a vote using RTV-Commands | 0.6 | must be a floating point value between 0 and 1 | when set to 0.5, half of the players have to run an RTV-Command / when set to 0, one player has to run an RTV-Command / when set to 1, all players have to run an RTV-Command |
| VoteLength | The length of the voting time | 60.0 | must be a number / mustn't be negative | when set to 60 players will have 60 seconds to vote on maps |
| AllowAllMaps | Allow all maps to be voted on. This ignores the restrictions from the recently played maps and the MaxMapAmount | false | must be true or false | when set to true all maps with fitting prefixes will be selectable / when set to false the constraints from the recent maps and the maxMapAmount will apply |
