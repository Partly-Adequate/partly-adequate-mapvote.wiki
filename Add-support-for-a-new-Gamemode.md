# Round based Gamemodes
0. Make sure it's possible to add support for the gamemode:
    - There is some way to run code when a round ends.
    - Any gamemode dependent map selection logic can be overridden.
1. [Create your own basic server sided extension](https://github.com/Partly-Adequate/partly-adequate-mapvote/wiki/Extensions#create-your-own) and make sure it works on it's own.
2. From inside `PAM_EXTENSION:OnInitialize` make sure that:
    - `PAM.EndRound` is called whenever a round is over.
    - `PAM.Start` is called whenever the round limit is reached.
You can find some examples [here](https://github.com/Partly-Adequate/pam-compatibility-pack).

# Other Gamemodes
- You can of course call `PAM.Start` at any point in time and it will always start a vote.
- I recommend using [PAM RTV](https://github.com/Partly-Adequate/pam-rtv) for other gamemodes since it allows players to vote for a mapvote.