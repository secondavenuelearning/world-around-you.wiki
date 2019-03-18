# Overview
The story page displays a story, and allows a user to go through each page watching the sign language video and reading along the written text. The written text portion has keywords that users can click, which will give them a pop up that displays the term, its definition, an image of it, and a video clip of the sign from the video for that term. 

The story page also has some details under the viewer, like title, who published the story, a description, and some metrics and links. Finally, at the bottom there are carousels for more similar stories and more stories form that author. 
> Script: viewer.js

> Entry Point: WorldAroundYou.com/story

# Details
## Story Viewer
The Story Viewer has a lot of moving pieces, described in detail on the [Story Viewer Documentation](https://github.com/secondavenuelearning/world-around-you/wiki/Story-Viewer) page. So we will skip that here, and just go surface level user functionality not inner workings here. 

### Importing story Data
** All data for the viewer is grabbed from that stories .json file. **

viewer.js uses an xmlhttp request to parse the json file into an actual javascript object, and then that is passed into the StoryViewer itself. Later, the page url will probably have an extension to represent what story the user is in, and that will be passed into the http request. For now, the path to the json is defined by the `dataURL` variable, which is then passed into the xmlhttp.open() get request. 

Passing data from the parsed json file into the StoryViewer script is done inside the get xmlhttp request objects anonymous function as the data seems to be unable to be passed outside (correct me if I am wrong). This anonymouse function is called on the http requests onreadystatechange event. `xmlhttp.onreadystatechange = function() { request code here };`

### Story primer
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

### Fullscreen 
This button will make just the story viewer and its bar visible, as well as take up all the screen space. 

### Language Select (Sign and Written)
These buttons show/hide dropdowns that allow users to change what languages they are using out of the available ones for that particular story. 

### Curent Page Indicator
In the middle of the bar below the Story viewer, a number is displayed out of another, this is the current page being viewed by the user, out of the total number of pages in the story. `( current / total )`

## Story Details Section
### SetVideoTitle
#### Variables
##### titleName
Name of the current video being viewed.
#### Summary
Gets a reference to the title element on the page and sets its inner html using the passed in titleName.

### SetAuthorInfo
#### Variables
##### authorName
Name of the author of the currently viewed video.
##### authorImage
String of path to the profile image of the author.
#### Summary
Gets a reference to the uploader DOM element, then sets the inner html to be the image and name of the author.

### UpdateLikes
#### Summary
First checks if the user has already liked the current story, if not, allows the user to up the like count by one, and sets the like count to be one higher. This function is hooked up to an onclick function in the SetViewLikeCounts function.

### SetViewLikeCounts
#### Variables
##### viewCount
Gets a variable that is equal to the current amount of views the video has.
##### likeCount
Gets a reference to the current amount of likes the video has.
#### Summary
Gets a reference to the likes DOM element, and sets its value to the amount of likes. Then sets up an onClick function for the like button, so that when you click it, the number of likes updates. Then it gets a reference to the views DOM element, and sets it to the current amount of views on the story from the database.

### SetDescriptionText
#### Variables
##### description
Description of the story pulled from the database.
#### Summary
Gets a reference to the description DOM element and then sets its innerHTML to the passed in description.

### GenerateGenres
#### Variables
##### Genres
List of Genres passed into the function.
#### Summary
Loops through the passed in list of Genres, and creates div's and adds them to the inner html of the genres container.

### GenerateTags
#### Variables
##### Tags
List of Tags passed into the function.
#### Summary
Loops through the passed in list of Tags, and creates div's and adds them to the inner html of the tags container.

## More Stories Carousels