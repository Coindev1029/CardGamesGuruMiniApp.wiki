# Contracts for creating new Games.
Here will be examples of contracts, in order to create games and cards for them.

## Games

`/api/game/create` - Creates a game. Makes a record of the game in MongoDB.

Contract:


```
{
    "nameIndex": "tot",
    "name": "This Or That",
    "description": "This or That is an easy-to-play word game in which you must choose between two things. These two options could be funny, mundane, or totally outrageous. Even if neither option appeals to you, you have to choose one or the other.",
    "gameType": "NoPlayersJustCards",
    "endpoint": "api/tot/",
    "colors": [
        "rgb(45, 89, 134)",
        "rgb(203, 0, 34)"
    ]
}
```

nameIndex - MongoDB searches by this field.

name - The name of the game to be displayed in the game selection start menu.

description - The description of the game to be displayed in the game selection menu.

gameType - The type of game. Can be: None = 0 (default), NoPlayersJustCards = 1, MultiPlayerGame = 2

endpoint - 
colors - 