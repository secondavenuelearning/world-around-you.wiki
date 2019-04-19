# Flow

# Scripts

## Main.js
### initializedGameScene
Grabs the list of terms from an XMLHttpRequest, and parses it in order to generate the terms and videos for the games. The function also sets up the backButton hook up in order to go back to the Title page. It also sets up a prototype for a remove function, in the scenario it is on a browser that doesn't support remove.

### initializeTitle
Sends the html to the main of the title page, then sets up the connections for the play button, back button, and instructions buttons, which call their respective functions. It also calls the animate function for the bus on the title screen.

### initializeInstructions
Send the Instructions html to the title page, and sets up connections for back and play button.

## Game.js

### GetImagesFromFolder
Accepts a folder path, and from that returns an array that contains all images in that folder as Image() objects, used to load animations from their respective folder.

### createCountList
Takes in a list of terms, and using the length of the list, makes an array that represents how many terms should be shown on each round.

### DefineRound
Takes number of terms for that round, then uses it to grab 3 random terms from the list, and if it doesn't fill all the windows, pushes a value of none so we generate a blank window.

### MapTermsToPages
Loops through terms list and story data, and returns the array of glossary terms matched to their location (page) in the story data.

### ExtendHeader
Sets up html for header as well as sets score numbers.

### BuildWindows
Creates and fills the windows on the buses, based on a switch statement for if the media type is a video, text, or nothing.

### SetupWindowConnections
Function to setup window clicking and scoring. It adds onclick functions to each window, which checks if the other selected window matches the id of the first, minus the last three characters, as those are used to differentiate text and videos.

### NextRound
Resets the round data, as well as calls all the functions that set up the game, and overall sets up the main game loop.

### RoundEndTransition
Calls Animate() and AnimateMoving(), to move the buses out of the scene.

### RoundStartTransition
Calls Animate() and AnimateMoving(), to move the buses into the scene.

### WinScreen
Function to set the html of the 'main' to be the win screen scene, and resets the global variables in order to properly reset the game if it is replayed.

### FitText
Recursive function that for each window in the scene that is a text holding window, recursively reduce font size until it does not overflow the container.

### HoverWindows
Function for animating the movement of the windows for when they are hovered. Uses css animations to actually work but this function sets css classes that define animation states. (ie moving up or down)

### Move
This function uses the `window.requestAnimationFrame()` function to move the specified element from its start point, to the defined endpoint. This movement work only on the horizontal axis (ie affects the "Left" css attribute)

This function also handles game states, as the end of a "Move" animation should signifiy a state change. (ie, vehciles move off screen > next round is loaded > vehicles move back on screen > round is ready to be played)

> Note: timestamp attribute is passed in from window.requestanimationframe(), and "start" should be null- actual value set by function

### Animate
Generic animation function, able to run an animation once or loop indefinitely. Changes the "src" attribute of the defined img element each animation frame to that of a corresponding passed in array of Image objects. 

> Note: "frame" parameter should be null, set by function during runtime

### AnimateMoving
Same as the Animate() function, but it stops only when a Move() function is completed. Should be run before Move() is called. 

This function has a "finishRun" parameter with a default value, if set to true will finish its animation cycle even after Move() has completed- if not set then will end right when Move() completes.

### ChooseRandomArrayElement
Helper function that takes an array, and randomly returns a value from that array.

### LoopVideoClip
Takes in the id of the video being looped, the start time, and end time, then on time update checks if it is past the end time, and if so, resets its current time to the start time, and plays the video again.