# Overview

Pages are built dynamically, thus they are loaded not by normally traversing the folder structure and going to different HTML pages. Instead, pages are generated using templates. 

Our entry point into the web project is Server.js

# Details
## Setting a page Entry point
Server.js creates a session called "app", this var has a function like the following ran for loading templates from javascripts for each page. 
Navigation:
`
app.get('/URLPAGE', function(req, res){
        res.send(PageTemplate({
		Page: 'JavascriptFileName'
	}));
});
`

1.  `'/URLPAGE'` would result in things like `worldaround you.com/Stories`. URLPAGE is the url path to the wanted page. 
2. `Page: 'JavascriptFileName'`, refers to the javascript file that generates th epage itself, like stories.js

## Building the web page

**Page Javascript**

Page javascript files need a minimum of three things, css, html, and a function appending html to the base page html. 


`import 'style/LoginPage.css!';`

import the css for the page itself, so the page or module is styled properly. 

`import html from 'html/Client/LogInPage.html!text';`

at a minumum a page needs html, in this case it imports a full html page to be used in the next line as a variable called "html" (ie the second part of the import line). Before we get to that however, It is also noted somepages  will just import a js script with the imported variable being a function. These are modules and are useful for dyanimcally building portions of a page- like a navigation bar or a image carousel. 

!text at the end, declares that the imported document will be imported as just text- it will be added tot he html in the next line. 

`$(document).ready(function () {`
    `$('main').html(html);`
`});`

this final line uses JQuery $ tag to append the current document, and at its 'main' html section `<main> </main>` fill with he html imported earlier. 

`$(document).ready(function () { });` is an anonymous function run once the page is loaded and ready. Anything inside the { } of the anonymous function is script that would be run at ready. This is for things like dynamically building results of the carousel that was used as an example earlier. 

