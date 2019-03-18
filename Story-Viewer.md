# Overview
## What Does it do and Handle?
The story viewer handles displaying the story content, as noted by the stories json file. As well as functionality for navigating the story pages, selecting languages, updating icons and page counters, and displaying the glossary pop up.

## Where is it?
The code for the story viewer is located in `js/Client/StoryViewer.js` which is imported into the viewer.js script(the script for the story page itself)

# Details
## StoryViewer(storyObj)
* storyObj: javascript object built from parsed .json file of this story. Contains all the pages, the filepaths for the videos of each page in available sign languages, text for the pages in available written languages, glossary information, and page cover image path. 

The "constructor" for the story viewer. It has a few jobs that relate to prepping the entire feature for use:
* save the passed in data to be globally accessible within this script
* add onclick events for buttons (story toggle, fullscreen, and page navigation)
* prep initial variables
* generate language selects based on the json data
* parse the first page,
* set the viewer to its proper format for the first page
* Apply icon swapping for mouse hover 

## parsePage(page)
* page: index of the page from the json what we want to be parsed onto the viewer. 

This script runs updatePageNumbers(), which you can guess what that does from the name. Then is sets the story text in viewer to that of the desired page in the json, for the currently selected written language, and does this for this pages sign language video of the desired sign language, it also sets this pages cover image, finally, it takes the text it set and run GenerateGlossaryButtons() which searches through the text and makes buttons out of that pages glossary terms. 

## updatePageNumbers()
Updates the numbers for what page is the current one on the overlay, as well as the bottom bar. Then sets the numbers for the navigation buttons based on the pageIndex (current page) and what screen a user is on (cover or not)

## GenerateGlossaryButtons()
Takes the story data for the current page, in the currently selected language, and searches it for glossary terms from that page. If glossary terms are found they encased in a <span> tag with the class "glossary". `<span class="glossary"> term </span>` 

These html spans have an onclick event added to them that brings up the glossary pop up modal, and calls a function that sets its data to that of the clicked glossary term. 

> The data would be:
> * term
> * definition
> * video clip start time
> * video clip end time
> * video filepath
> * term image filepath