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
Function used to create the list of panels to be shown, both in the carousel and outside of it. It used the amount being shown to create a percentage of how much space each frame should take up within the carousel to make sure they all 