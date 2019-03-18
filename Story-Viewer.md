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
* Apply icon swapping for mouse hover [done via helper function](https://github.com/secondavenuelearning/world-around-you/wiki/Helper-Functions#imagehoverswaphoverid-imageid-img-imghover)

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

## setOverlayItems
* word: glossary term
* definition: definition of glossary term
* start: start time of video clip
* end: end time of video clip
* video: filepath of video for the term is used in
* image: filepath of the example image for the term

Takes input fields and assigns them to the appropriate html objects so the glossary pop up displays accurate information. ### Bug Fix
 Setting start and end times for the looping video clip is done inside a 'loadmetadata' event listener for the video object because on browsers like Internet Explorer, if it attempts to set a start time before the video is loaded errors are thrown. 

## GenerateLanguageSelects()
Gets all sign and written language options from the story data json, and fills the respective select dropdowns with these options. It also adds onclick and onchange vents to these dropdowns.

The onclick event toggles hiding the select dropdown or not. 

The onchange event updates the global variables for either written language `writtenLang` or sign language `signLang`, to be ste to the newly selected language. Then, it re-parses the page to update its information to use the newly selected language. 

## BuildSelectOptions(select, options)
* select: the <select> tag html object (object itself not the id/class!) that is to have options added
* options: list of strings that defines the options to go inside the select

This function is used by GenerateLanguageSelects() to actually update the html of the `<select>` tags to have the passed in options. IN the case of GenerateLanguageSelects() that would be the language options like English and Tagalog, or different sign languages. 

## changePage(pageNum)
* pageNum: index of the page the user wants to go to- this will update pageIndex if a user is actually parsing a different page. If they are just changing screens within that page pageIndex will stay the same. 
Calls proper screen changing function dependent on which direction the user is going (next/previous), greys out navigation buttons at the ends of the story, and parses data for the page the user is changing to. 

## LastScreen(pageNum) and NextScreen(pageNum)
* pageNum: index of the page the user wants to go to- this will update pageIndex if a user is actually parsing a different page. If they are just changing screens within that page pageIndex will stay the same.

Both LastScreen and NextScreen work almost the same, but in opposite directions. Both switch modes for the viewer between screens (ie cover to story or vice versa) The difference lies in on what screen the user must be on to update pageIndex. LastScreen it must be the cover (so going from cover screen back to the last page story screen), and the opposite for Next Screen (on a story screen going tot he next pages cover screen)
> Note: Original implimentation called for more differences between these two functions, but not anymore. Could easily be redesigned to be just the changePage() function instead of making the calls to these functions. 

## ToggleStoryText()
Toggles the text area to be visible or not, accessible via the toggle button above the text area on a story screen.

This is done by checking if the text area has the class "hideAnim", and if so removing it and removing inline styling on some elements, and if it doesnt then adding the "hideAnim" class and adding inline styling to some elements so everything fits nicely. 
> ### Bug Fix:
> Animations for showing/hiding the text area are done by putting a transition on width/height but doing the calculations > for what the end result should be onto a max-height/max-width. This is because on Internet Explorer, transitions do not work on css fields that utilize `calc()`. Thus the calc is one the max, and the transition normal version. 

## ToggleOptions(tag)
* tag: The id or class (using css notation) for the parent div of one of the language options buttons. 

Edits inline css of the `<select>` and the `<button>` itself to show the hidden select and do minor styling. 

## ToggleFullScreen()
Gets the state of the `fullscreen` global variable, and depending on that either adds inline css to all portions of the page to only show the viewer and the viewerbar, or remove all the added inline css to revert back to normal. 

> ### Bug Fix
> When going fullscreen the page is scrolled to the top resolve issues with portions being cut off when trying to fullscreen from below the viewer as the focus of the webpage. 

## greyOutNav()
At the first screen of the first page, and the last screen of the last page in the viewer, lowers opacity and removes the page number of the respective nav button so users dont think they can interact with it. This is done by adding inline css, and removing it when necessary. 

## ShowingCover()
* Returns boolean value of if the cover is showing or not
Helper function used to check if the current screen is a cover screen or not. While used for this, it actually only check if the img tag of the div with the visuals id has `display: none` or not.