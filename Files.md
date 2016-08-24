##src/

###GameController.vb
The main controller for the game itself. Manages user input and the state of the game.

###DeploymentController.vb
Controls and manages the user's actions during the deployment phase.

###DiscoveryController.vb
Handles the battle phase ("discovering" the enemy ships).

###EndingGameController.vb
Manages the end game screen, shows win/loss state.

###GameLogic.vb
Opens window, loads resources, plays the background music, draws and refreshes the screen, then stops the music and frees up the resources on exit.

###GameResources.vb
Holds processes to load and free individual file types. Also contains code for handling loading messages.

###GameState.vb
Controls what the player is viewing.

###HighScoreController.vb
Handles the storage and presentation of the high scores.

###MenuController.vb
Draws and handles the menu interfaces in the game.

###UtilityFunctions.vb
holds several utility functions and game interactivity with the mouse.