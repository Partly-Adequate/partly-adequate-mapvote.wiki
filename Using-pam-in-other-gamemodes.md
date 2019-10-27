# Starting pam
The function PAM.Start(voteLength, allowAllMaps) starts the mapvote logic.
This function just has to be called with the wanted parameters and then a vote starts.
The gamemode should be paused before starting a vote. How gamemodes are paused is gamemode dependent and if it's not possible to pause it everything should still work in most cases.

# Canceling pam
The function PAM.Cancel cancels the current vote.
If the gamemode was paused before starting the vote it has to be unpaused to continue playing. (obviously)

# RTV
RTV should work gamemode independent as long as it's enabled.