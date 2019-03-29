# Battleship Files
## bin Folder
### Debug folder
•	Resources Folder

•	battleships.exe - Battleship Game application file

•	battleships.pdb – Program debug database file

•	jpeg.dll - Application extension file

•	libfreetype.dll - Application extension file

•	libogg-0.dll - Application extension file

•	libpng12-0.dll - Application extension file

•	libpng13.dll - Application extension file

•	libtiff-3.dll - Application extension file

•	libvorbis-0.dll - Application extension file

•	libvorbisfile-3.dll - Application extension file

•	mikmod.dll - Application extension file

•	ogg.dll - Application extension file

•	SDL.dll - Application extension file

•	SDL_gfx.dll - Application extension file

•	SDL_image.dll - Application extension file

•	SDL_mixer.dll - Application extension file

•	SDL_net.dll - Application extension file

•	SDL_ttf.dll - Application extension file

•	SGSDK.dll - Application extension file

•	smpeg.dll - Application extension file

•	SwinGame.dll - Application extension file

•	zlib.dll - Application extension file

## lib Folder
### godly folder
•	libSGSDK.dylib - A dynamic library file that allows the project to run on Mac

### mac folder
•	libSGSDK.dylib - A dynamic library file that allows the project to run on Mac

### sdl13 folder
•	libSGSDK.dylib - A dynamic library file that allows the project to run on Mac

### win folder
•	jpeg.dll - Application extension file

•	libfreetype.dll - Application extension file

•	libogg-0.dll - Application extension file

•	libpng12-0.dll - Application extension file

•	libpng13.dll - Application extension file

•	libtiff-3.dll - Application extension file

•	libvorbis-0.dll - Application extension file

•	libvorbisfile-3.dll - Application extension file

•	mikmod.dll - Application extension file

•	ogg.dll - Application extension file

•	SDL.dll - Application extension file

•	SDL_gfx.dll - Application extension file

•	SDL_image.dll - Application extension file

•	SDL_mixer.dll - Application extension file

•	SDL_net.dll - Application extension file

•	SDL_ttf.dll - Application extension file

•	SGSDK.dll - Application extension file

•	smpeg.dll - Application extension file

•	swingame.rc - SwinGame resource script file

•	zlib1.dll - Application extension file

### cygpath file – Used to convert Windows native filenames to Cygwin POSIX-style pathnames and back
### SwinGame.dll - SwinGame application extension file
### SwinGame.mdb - SwinGame database file

## Resources Folder
### animations folder
•	splash.txt – Contains information about splash and explosion animation

•	startup.txt – Contains information about the splash screen animation.

### bundles folder
•	FileDialog.txt - Contains information on images, font, effect error sound and panel.

•	splash.txt - Contains information on loading all resources used by the splash screen.

### fonts folder
•	arial.ttf - Arial font

•	cour.ttf - Cour font

•	ffaccess.ttf - ffaccess font

•	maven_pro_regular - Maven Pro Regular font

### images folder
•	deploy.jpg - Ship deploy image

•	deploy_button_hl.jpg - Deploy button image

•	deploy_dir_button_horiz.jpg - Deploy button horizontal highlighted image

•	deploy_dir_button_vert.jpg - Deploy button vertical highlighted image

•	deploy_play_button.jpg - Play button image

•	deploy_randomize_button.jpg – Deploy randomize button image

•	discover.jpg – Game background

•	explosion.png - Explosion image

•	fdFile.png - File image

•	fdFolder.png - Folder image

•	FileDialog_Active.png - Active dialog image

•	FileDialog_Background.png - Background dialog image

•	FileDialog_Inactive.png - Inactive dialog image

•	FileDialog_Scroll.png - Scroll dialog image

•	FileDialog_ScrollSmall.png - Small scroll dialog image

•	loader_empty.png - Empty loader image

•	loader_full.png - Full loader image

•	main_page.jpg - Main page image

•	ship_deploy_horiz_1.png - Ship image

•	ship_deploy_horiz_2.png - Ship image

•	ship_deploy_horiz_3.png - Ship image

•	ship_deploy_horiz_4.png - Ship image

•	ship_deploy_horiz_5.png - Ship image

•	ship_deploy_vert_1.png - Ship image

•	ship_deploy_vert_2.png - Ship image

•	ship_deploy_vert_3.png - Ship image

•	ship_deploy_vert_4.png – Ship image

•	ship_deploy_vert_5.png - Ship image

•	splash.png - Splash image

•	Splashback.png - Splashback image

•	Swinburne.jpg - Swinburne logo image

•	SwinGameAni.jpg - SwinGame animation image

•	SwinGameAni.png - SwinGame animation image

### panels folder
•	FileDialog.txt - Contains information about the panel 

### sounds folder
•	error.wav - Error warning sound

•	hit.wav - Explosion sound when ship is hit

•	horrordrone.mp3 - Drone sound

•	lose.wav - Lose sound effect

•	sink.wav - Ship sink sound

•	SwinGameStart.vlc - Starting game sound

•	SwinGameStart.wav - SwinGame intro sound

•	watershot.wav - Water shots sound

•	winner.wav - Winner sound effect

### highscores.txt - List of high scores from the game.
### SwinGame.icns - SwinGame icon for macOS.
### SwinGame.ico - SwinGame icon

## src folder

### Model Folder
•	AIHardPlayer.vb - Source code for hard difficulty AI.

•	AIMediumPlayer.vb - Source code for medium difficulty AI.

•	AIOption.vb – Codes for AI difficulty options enum.

•	AIPlayer.vb – Source code for parent class AI player with its attributes and methods.

•	AttackResult.vb - Source code to give result after a shot has been made.

•	BattleShipsGame.vb - Source code for the game where it adds two players to the game and make sure that all the player’s ships are deployed before starting the game. It allows players to shoot and swap turns. It also checks if players are destroyed.

•	Direction.vb - Source code for orienting ship direction.

•	ISeaGrid.vb - Source code which defines read only interface of gird. Allows player to see and attack opponents grid.

•	Player.vb - Source code for player to have own grid and see enemy grid. It can check if ships are deployed or destroyed.

•	ResultofAttack.vb - Source code to initialize result of attack.

•	SeaGrid.vb - Source code to define the grid upon which the ships are deployed.

•	SeaGridAdapter.vb - Source code to allow change of sea grid view. When a ship is presented, it changes the view into a sea tile instead of ship tile.

•	Ship.vb - Source code for a ship.

•	ShipName.vb - Source code of ship names enum.

•	Tile.vb - Source code for tile to know its location on the grid, if it is a ship or if it has been shot before.

•	TileView.vb - Source code of the values visible for a given tile enum.

### DeploymentController.vb – Source code that controls the players actions during deployment phase.
### DiscoveryController.vb - Source code which handles the battle phase.
### EndingGameContrller.vb - Source code responsible for managing the interactions at the end of a game.
### GameController.vb - Source code responsible for controlling the game, managing user input and displaying the current state of the game.
### GameLogic.vb - Source code which defines the game logic.
### GameResources.vb - Source code to load all the resources used in the game.
### GameState.vb - Source code which represents the state of the Battleships game play.
### HighScoreController.vb - Source code which controls displaying and collecting high score data and save it to a file.
### MenuController.vb - Source code which handles the drawing and user interactions from the menus in the game.
### UtilityFunctions.vb - Source code which includes utility methods for drawing and interacting with the Mouse.

## tmp folder – Empty

## build.sh – Used to build the files 
## clean.sh – Removes all build products and restore it to its original state.
## contributors.txt - List of contributors of the project.
## out.log - Output log
## README.md - Instructions to run program.
## run.sh - Runs the built files.




