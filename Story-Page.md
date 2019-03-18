# Overview
The story page displays a story, and allows a user to go through each page watching the sign language video and reading along the written text. The written text portion has keywords that users can click, which will give them a pop up that displays the term, its definition, an image of it, and a video clip of the sign from the video for that term. 

The story page also has some details under the viewer, like title, who published the story, a description, and some metrics and links. Finally, at the bottom there are carousels for more similar stories and more stories form that author. 

# Details
## Story Viewer
The Story Viewer has a lot of moving pieces, described in detail on the [Story Viewer Documentation](..) page. So we will skip that here, and just go surface level user functionality not inner workings here. 

The flow of viwing a story is simple:
`Page 1 Cover > Page 1 video and text > Page 2 Cover > Page 2 video and text > ect`

The story viewer has a few pieces of functionality:
* Story Navigation Buttons
* Content (Cover image, or a video)
* Text (hide-able)
* FullScreen
* Language Select (Sign and Written)
* Current Page indicator

The Story Navigation buttons are on either side of the actual viewer, they each have an arrow for which direction they move, and icon for what kind of screen it will goto when clicked, and the page number in the story the next screen will be. 

## Story Details Section

## More Stories Carousels