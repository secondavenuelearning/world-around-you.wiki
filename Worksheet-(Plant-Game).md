# Overview
The worksheet, also called Plant Game, is an interactive worksheet (big surprise) themed after a garden. It helps teach literacy via allowing users to test their understanding of the written word, by needing to understand the context of a sentence and match the blank in that sentence with the correct term to fill it- in sign language form. 

Users are given a sentence, and three videos. The sentence will have a blank spot where a term can be dragged in. Above this is three videos, which loops through clips from the story of glossary term signs. If users drag the proper sing into the blank on the first try, they get a point, if not they do not get a point but can keep trying until they get it correct. A correct answer, no matter what try the user is on gets them closer to a flower. Flowers are a representation of progress, a percentage done. By the end of the game they will have all 9 flowers.
 
> Scripts: 
* Worksheet.js
* Worksheet_Game.js

> HTML: 
* PlantGame.html
* PlantGame_game.html
* PlantGame_Game_FlowerBed.html
* PlantGame_Header.html
* PlantGame_Instructions.html
* PlantGame_Win.html

> Entry Point: <LINK GOES HERE>, using Worksheet.js

# Details
## Flow Overview
### Entry Point --INCOMPLETE
The worksheet is launched from a story, after the user clicks "Games" and then "Worksheet". This will launch the game at its entry point: `Worksheet.js`. This launches the different screens, title (by default), Howto, and the game. 

From the Title screen users can go back to the story by clicking the back button in the top left. (White arrow with green background), play the game by hitting play (green circle icon with white triangle/arrow), or goto how to play by pressing the question mark button. 

### Gameplay loop
If a user hits play, they will drag sign clips that would resolve the sentence properly. This is repeated until all sentences have been resolved for this game. If a user gets a match incorrect the dragged term will disappear and video will return to its holder. If a user doesnt get it right the first try, they will not get a point. At the end oft he game, the win screen in launched, which can let users go back to the title menu. 

## Title Screen
> Script: Worksheet.js
### Overview
Once the title screen in launched it uses a `$(document).ready(function(){});` anonymous function to replace the header with that of the imported header for this game `PlantGame_Header.html`, the "main" block of the html with the title screen html: `PlantGame.html`, and adds in the garden as the footer from `PlantGame_Game_FlowerBed.html`. This anonymous function also hooks up the buttons (Play and How-To) which call their respective functions. 

### intializeTitle() function
The purpose of this function is to generate the title page again from other screens like the actual game, win, or how-to screen. 

This function does pretty much everything that the `$(document).ready(function(){});` anonymous function does, except reset the header. As this is managed by the rest of the scripts and only needs to be loaded in once. The footer is reset because it allows for clearing "bloomed" flowers that were generated while actually playing the game. 

### initializeInstructions() function
> Called by the ? icon

This function replaces the html in <main> with that of the imported `PlantGame_Instructions.html`. It also adds an onclick function to the back button to run `initializeTitle()` as well as ensure the play button runs, 'initalizeGameScene()' which runs the game. 
### intializeGameScreen() function
>
## Game

### Start
Function to set all values to their default value, including loading animations and setting up the bird animation.

### GetImagesFromFolder
Accepts a folder path, and from that returns an array that contains all images in that folder as Image() objects, used to load animations from their respective folder.

### MapTermsToPages
Loops through terms list and story data, and returns the array of glossary terms matched to their location (page) in the story data.

### PreLoadAnimChunk
Gets images from an array and number of items to load, checks if they're loaded, and if they're not, load them, if they are, do nothing.

### LoadingFlowers
Gets an array of flowers using jquery, the loops through it and loads the associated animations. If a flower is currently hidden, it loads the images of the growing animation for that flower, if its already grown, it gets replaced with the animations of the flowers being windy.

> Note: Does loading in chunks by how many flowers a player can receive on a correct answer (aka "FlowerPower")

### NextRound
Resets the round data, as well as calls all the functions that set up the game, and overall sets up the main game loop. It loads videos, the new sentence, and sets up the hint button with the new functions.

### Win
Loads whatever flowers are left, and sets up the win page template, and passes it to the main. It also hides the score in the top left corner.

### Hint
Gets an array of options, and selects a random one from the array. Then, if the video it selects has already been hidden, it calls the Hint function recursively until it clears both videos. The hintRun variable is there to ensure that it does not infinitely run.

### DragAndDrop
Sets up the mouse events for mousemove, mousedown, and mouseup. On mousemove, it moves the dom element with the drag id to the mouse position. On mousedown, it sets dragging equal to true, and removes the video from top holder. On mouseup, it checks if it is on the blank space, and if it is, check if it is the right word.

### UpdateFlowers
Gets array of flowers, and loops through them to enable any new flowers that the players have gotten- and run the "growing" animation for the newly gotten flowers. 

> Note: Only whole flowers are grown, so if a player has gotten 3.4 flowers from x number of questions then only 3 will be shown. 

### RunNotif
Given a list of possible choices (array of strings), selects one and displays it at the top notification area on the header bar.

### Animate
Generic animation function, able to run an animation once or loop indefinitely. Changes the "src" attribute of the defined img element each animation frame to that of a corresponding passed in array of Image objects.

Note: "frame" parameter should be null, set by function during runtime

This function also has a "roundLogicActive" parameter with a default value, if set to true, then at the end of the animation round transition logic will be run. If no value is given, then the function will only animate. 

### WindyAnim
This function animates the background (wall, plants, ect) with their "windy" variant, as well as get the currently shown flowers and runs their windy animation. At the end of the run, this function recursively sets another time for the function to be run again. (The next run time is a random value between 30 seconds, and 90 seconds)

### ChooseRandomArrayElement
Helper function that takes an array, and randomly returns a value from that array.

### LoopVideoClip
Takes in the id of the video being looped, the start time, and end time, then on time update checks if it is past the end time, and if so, resets its current time to the start time, and plays the video again.

### FitText
Recursive function that for each window in the scene that is a text holding window, recursively reduce font size until it does not overflow the container.


## Win Screen

