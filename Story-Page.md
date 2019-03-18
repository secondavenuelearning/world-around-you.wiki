# Overview
The story page displays a story, and allows a user to go through each page watching the sign language video and reading along the written text. The written text portion has keywords that users can click, which will give them a pop up that displays the term, its definition, an image of it, and a video clip of the sign from the video for that term. 

The story page also has some details under the viewer, like title, who published the story, a description, and some metrics and links. Finally, at the bottom there are carousels for more similar stories and more stories form that author. 

# Details
## Story Viewer
The Story Viewer has a lot of moving pieces, described in detail on the [Story Viewer Documentation](..) page. So we will skip that here, and just go surface level user functionality not inner workings here. 

**All data for the viewer is grabbed from that stories .json file. **

The flow of viewing a story is simple:

`Page 1 Cover > Page 1 video and text > Page 2 Cover > Page 2 video and text > ect`

Each page has two screen, one for the cover image and one for the actual story content. 

The story viewer has a few pieces of functionality:
* Story Navigation Buttons
* Content (Cover image, or a video)
* Glossary Term pop ups
* Text (toggleable)
* FullScreen
* Language Select (Sign and Written)
* Current Page indicator

### Story Navigation Buttons
The Story Navigation buttons are on either side of the actual viewer, they each have an arrow for which direction they move, and icon for what kind of screen it will goto when clicked, and the page number in the story the next screen will be. 

### Viewer content and text toggle
The content section will display the cover image, with an overlay of what page the user is on, and on the next page the actual story information will be shown. IN the top half oft he viewer the sing language video will play for that page of the story and the bottom displays the text of that story page in the desired written language. This text portion is hide able, clicking the icon between the video and text will toggle the story text from being visible. When hidden the video will take up the entire content area. 

### Glossary Terms
Certain terms inside the text area will show up with a highlight- these terms are clickable and will bring up a pop up. The Glossary term pop up shows 4 things: The video clip of the sign for that term, and image of the term, the term itself, and a definition. This allows users to see exactly what sign the text corresponds with, and what it means. by clicking anywhere outside the pop up the pop up is closed. 

## Story Details Section

## More Stories Carousels