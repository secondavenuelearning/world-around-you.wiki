# Overview
Login page covers both login and account creation. By default users see account creation, there is a button that brings up the login pop up. 

This page uses base [Page Navigation](https://github.com/secondavenuelearning/world-around-you/wiki/Page-Navigation) to load in a html of the login page as well as its css. For all intents and purposes it is a re-styled w3 schools page for login/sign up because why re-invent the wheel. [Found Here.](https://www.w3schools.com/howto/howto_css_login_form.asp)

# Details
**Login Pop-Up**

This page uses a modal pop-up for the login input. This pop up is done via an inline onclick event for the "Sing In" button. This inline click event changes the display attribute of the modal to be block, instead of none. at the bottom fo the html there is a script tag that gets the modal, and uses a `window.onlick = function() {}` to set the modals display attribute back to "none" in the event of clicking outside the modal. 