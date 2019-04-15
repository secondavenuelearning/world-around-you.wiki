# Flow

# Scripts

## BusGame.js
### initializedGameScene
Grabs the list of terms from an XMLHttpRequest, and parses it in order to generate the terms and videos for the games. The function also sets up the backButton hook up in order to go back to the Title page. It also sets up a prototype for a remove function, in the scenario it is on a browser that doesn't support remove.

### initializeTitle
Sends the html to the main of the title page, then sets up the connections for the play button, back button, and instructions buttons, which call their respective functions. It also calls the animate function for the bus on the title screen.

### initializeInstructions
Send the Instructions html to the title page, and sets up connections for back and play button.

## BusGame_Game.js

### GetImagesFromFolder
Accepts a folder path, and from that returns an array that contains all images in that folder, used to load animations from their respective folder.

### createCountList
Takes in a list of terms, and using the length of the list, makes an array that represents how many terms should be shown on each round.

### DefineRound
Takes number of terms for that round, then uses it to grab 3 random terms from the list, and if it doesn't fill all the windows, pushes a value of none so we generate a blank window.

### MapTermsToPages
Loops through terms list and story data, and returns the array of data and terms matched to a specific round.

### ExtendHeader
Sets up html for header as well as sets score numbers.

### BuildWindows
Creates and fills the windows on the buses, with a switch statement for if the media type is a video, text, or nothing.

### SetupWindowConnections
