# Multiple Games at a time

# Design
* Access bucket and get all list of objects inside
* List the available objects and parse if the game is complete

```
If game is complete, the game is considered as a replay
Otherwise, the game is a live session using Telegram chatbot
```

# Game Sessions
Game Sessions are identified by their respective object-name inside the bucket. Game Session IDs (gameID) are unique.

__Game Session Requirements__
1. Game Session can be created
2. Game Session can be joined as long as the number of players is =3, therefore _Game Session object should have a key for the number of currently playing users_


# The Chatbot
The chatbot should takecare of keeping track of which userID belongs to which player, to give the current game status to
