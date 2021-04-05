### Overview

A round is a game cycle, it manages what gamemode we are in, the players that are in and the round time and it's duration.

### How it works

**RoundManager**

The *RoundManager* is a singleton, this means it is unique, we have properties like the round duration.
We have helper classes that handle the UI for it like the ServerLobbyUIHelper that helps out the UI communication with the RoundManager, for example: subscribing to events like OnRoundEnd.
We also have other classes that are related to this, for example:
* GamemodeManager: Sets up the gamemode, handles round end conditions, jobs, possible antagonist roles, possible round objectives.
* GamemodeObjectiveHandler: Sets up the possible round objectives to each player.
* Objective: Handles a specific task the person should complete, I haven't thought on how we going to do this for stuff like killing people, but we'll see.

### Structure

![](https://media.discordapp.net/attachments/668735592581955604/828668137888677888/Round.png)

