# Carousel Constructor
## Variables
### id
Id value of the html element that is receiving the module.
### imageList
List of story preview objects that will be displayed in the carousel.
### showing
Amount of panels to display at a time in the carousel.
### justimage
Boolean used to determine whether a story preview object is placed into the carousel, or just an image.
### isOverlay
Boolean used to dictate if the overlay around the images in the carousel is solid or transparent.
### titleText
Text for the title of the carousel.
## onClick
Added an onclick function on to the buttons at runtime that call the drawPanels function, passing in which direction to move the panels in., as well as changing the start and end index for which panels to draw.
# createPanelList
## Summary
Function used to create the list of panels to be shown, both in the carousel and outside of it. It used the amount being shown to create a percentage of how much space each frame should take up within the carousel to make sure they all fit. Then it appends the HTML to first the panel div, then attaches that to its holder for styling purposes, then adds that to the pages html dynamically using the package system.
## Variables
### panels
List of panels.
### showCount
How many panels to show at a time.
### Start and End index
Tells what panels in the list of panels to draw.
### pictures
List of images associate dwith panels.
### holder
Reference to the image holder.
### justImage
Boolean to determine whether the carousel holds StoryPreview objects, or just images.
# Draw Panels
## Summary
Handles button input, changing the translation of the panels by a percentage amount relative to how many total panels there are, and how many are showing per set.
## Variables
### panels
List of panels.
### showCount
How many panels to show at a time.
### Start and End index
Tells what panels in the list of panels to draw.
### pictures
List of images associate dwith panels.
### holder
Reference to the image holder.
### direction
Whether the right or left carousel is being pressed, only accepts "right" or "left".
### offset
How many to move over for a full swap of panels.
### isOverlay
Determines whether or not the border around the carousel is a solid blue or if it is opaque.