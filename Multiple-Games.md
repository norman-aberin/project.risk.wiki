# Multiple Games at a time

# Design
* Access bucket and get all list of objects inside
* List the available objects and parse if the game is complete

```
If game is complete, the game is considered as a replay
Otherwise, the game is a live session using Telegram chatbot
```

# Game Sessions
Game Sessions are identified by their respective object-name inside the bucket. Game Session IDs (gameID) are unique and is using UUID as part of its name.

__Game Session Requirements__
1. Game Session can be created
2. Game Session can be joined as long as the number of players is =3, therefore _Game Session object should have a key for the number of currently playing users_

### Future feature: Creating a game with your own game name and less input for which game to load
1. If user creates a new game, create a prompt for game name

2. Change gameID validator (queryGame in _Starter) to check if there's enough of the same characters in GameList produced by ArrayList games (an argument to a function somewhere)

__WHAT IS THIS?__
The function MUST take in an input from user for which game to load. The input must see if there's enough characters in the input to match a unique gameID.

__Test Cases__
List:
apple-12
apple-223
banana-3

Input: banana
Output: banana-3

Input: apple
Output: Error: There are two games that start with apple (apple-12 and apple-223)

Input: apple-1
Output: apple-12

Input: ba
Output: banana-3

# The Chatbot
The chatbot should takecare of keeping track of which userID belongs to which player, to give the current game status to
