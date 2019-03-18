# Overview
The Helper functions script is a file that holds useful functions that are used in multiple places, it can be imported and used as needed. It creates an easy to access min library of functions that can be used across multiple scripts and pages.

## How to Use
By importing this script with the help of underscore, we have access to its functions. 

`import ImageHoverSwap from 'js/Client/HelperFunctions.js';`


# Functions
## ImageHoverSwap(hoverID, imageID, img, imgHover)
* hoverID: id/class (in css format) of object that should trigger the hover swapping
* imageID: id/class (in css format) of image that should have its source swapped
* img: filepath to be the not hovering (basic) image to be used by the referenced imageID
* imgHover: filepath to the image that is to be used in hover states on the imageID

base HTML/CSS doesnt allow for swapping the src of an image from the css, unless done as a background image. This function creates a workaround functionality for swapping the src of an img tag by using jQuery and its hover() function. This hover function takes two anonymous functions, the first being the on mouse enter state, and the second being the on mouse exit state. This allows us to swap images when entering an html object to the "hover" version, and changing back when leaving. 
