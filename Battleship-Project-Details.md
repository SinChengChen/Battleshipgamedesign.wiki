# Project Details
## File Description

### On battleships/src
**DeploymentController.vb**  
  Used to controls the players actions during the deployment phase.  
**DiscoveryController.vb**  
  Used to handle the battle phase.  
**EndingGameController.vb**  
  Used to responsible for managing the interactions at the end of a game.  
**GameController.vb**  
  Used to responsible for controlling the game, managing user input, and displaying the current state of the game.  
**GameLogic.vb**  
  Used to open graphic window and load the resources.  
**GameResources.vb**  
  Used to import all the resources into game.  
**GameState.vb**  
  Used to control the actions and view displayed to the player.  
**HighScoreController.vb**  
  Used to control displaying and collecting high score data.  
**MenuController.vb**  
  Used to handles the drawing and user interactions from the menus in the game.  
**UtilityFunctions.vb**  
  Includes a number of utility methods for drawing and interacting with the Mouse.  

### On battleships/src/Model
**AIHardPlayer.vb**  
  It is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, and then the AI knows it has hit multiple ships. Then will try to destroy all around tiles that have been hit.  
**AIMediumPlayer.vb**  
  It is a type of AIPlayer where it will try and destroy a ship if it has found a ship.  
**AIOption.vb**  
  Used to let user select the different AI levels.  
**AIPlayer.vb**  
  It is a type of player. It can readonly deploy ships, it also has the functionality to generate coordinates and shoot at tiles.  
**AttackResult.vb**  
  Used to gives the result after a shot has been made.  
**BattleShipsGame.vb**  
  Used to controls a big part of the game. It will add the two players to the game and make sure that both players’ ships are all deployed before starting the game. It also allows players to shoot and swap turns between players. It will also check if players are destroyed.  
**Direction.vb**  
  Used to orient the direction the ship.  
**ISeaGrid.vb**  
  Defines the read only interface of a Grid. This allows each player to see and attack their opponents’ grid.  
**Player.vb**  
  Allows player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are destroyed. A player can also attach.  
**ResultOfAttack.vb**  
  Shows the result of an attack by a message.  
**SeaGrid.vb**  
  Shows the grid upon which the ships are deployed.  
**SeaGridAdapter.vb**  
  Used to allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.  
**Ship.vb**  
  Will shows all the details about itself. For example the shipname, size, number of hits taken and the location. It’s able to add tiles, remove, and hits taken and if it’s deployed and destroyed.  
**ShipName.vb**  
  Used to shows the names of all of the ships in the game.  
**Tile.vb**  
  Shows tile knows its location on the grid, if it is a ship and if it has been shot before.  
**TileView.vb**  
  Used to shows the values that are viable for a given tile.  

### Extra files
![](wiki/extra_file.jpg)