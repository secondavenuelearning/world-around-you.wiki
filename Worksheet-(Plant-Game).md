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
## Win Screen
