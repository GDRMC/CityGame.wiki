Starting point > "Monopoly" like game, developper by a french programmer but in english (may not be 100% accurate)
             
### Main classes:
ConsoleHandler class -> singleton for debugging messages (for development purpose)

LauncherDebug class -> default run during development

Player class -> symbolize the player

Land class -> symbolize a land card which can be purchased within the game 
* 1. player can claim a land

### Other classes:
Launcher class -> future run class (may be updated sometimes)

LandGroup class -> group of Land classes (2 or 3 cards, will depend)

GameRule class -> will define the rules of the ongoing game

LandSpecial class -> special lands, (4 train stations ? / 2 other, depends of Land and the card set)

Plate class -> the plate made of land groups made of lands