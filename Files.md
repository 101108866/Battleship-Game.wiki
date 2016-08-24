##bin/
Contains debug version of program.*

##lib/
Contains SwinGame files.*

##Resources/

###Images/
Contains image files used by battleship game:
* deploy.jpg
* deploy_button_hl.png
* deploy_dir_button_horiz.png
* deploy_dir_button_vert.png
* deploy_play_button.png
* deploy_randomize_button.png
* discover.jpg
* explosion.png
* fdFile.png (!)
* fdFolder.png (!)
* FileDialoug_Active.png (!)
* FileDialoug_Background.png (!)
* FileDialoug_Inactive.png (!)
* FileDialoug_Scroll.png (!)
* FileDialoug_ScrollSmall.png (!)
* loader_empty.png
* loader_full.png
* main_page.jpg
* ship_deploy_horiz_1.png
* ship_deploy_horiz_2.png
* ship_deploy_horiz_3.png
* ship_deploy_horiz_4.png
* ship_deploy_horiz_5.png
* ship_deploy_vert_1.png
* ship_deploy_vert_2.png
* ship_deploy_vert_3.png
* ship_deploy_vert_4.png
* ship_deploy_vert_5.png
* splash.png
* SplashBack.png
* Swinburne.jpg (!)
* SwinGameAni.jpg
* SwinGameAni.png (!)

(!) = Possibly not nessesary
###Sounds/

###highscores.txt
Contains the record of high scores.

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