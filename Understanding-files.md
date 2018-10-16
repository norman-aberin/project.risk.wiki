# Risk - Understanding what I just did and what I'm about to do

Norman
---
___Starter class ->__ Queries player for which object to use and passes them to Loader to download that object and calls JSON Handler methods to return with the actual game data, _Starter calls GameManager methods to initialize the game after.

__Loader class ->__ gets S3 object-name, downloads Object and uses JSONHandler to get actual game data from JSON and returns them to _Starter class for initialization of game.

__GameManager class ->__ gets data, and initializes the right game variables. GameManager also initializes TurnManager to contain all turns (if new_game, is empty. if load_game, previous turns of that game)

__TurnManager class ->__ handles all client-turns from here on out. Also calls Loader to handle out-going data or saving turns. Loader will consult with JSONHandler again to set new data


-- <TeamMember>