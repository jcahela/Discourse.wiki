## User Story 1
***Replace default README File***

**User Story:**
As a Project Manager, I want to see a completed Readme file so that I can understand more about your project. 

**Acceptance Criteria**
- [ ] Readme located at the root of your project has been updated with info from the wiki.  
See https://github.com/adamLovettApps/JamOut/blob/main/README.md for an example. 


## User Story 2
***Replace default favicon File***

**User Story:**
As a Project Manager, I want to see an updated favicon so that I can easily identify your application in a list of tabs. 

**Acceptance Criteria**
- [ ] Favicon has been updated from the default icon provided by the project starter. See https://www.favicon-generator.org/ for a simple favicon generator 


## User Story 3
***Deploy for the first time***

**User Story:**
As a Developer, I want to deploy my starter app to Heroku so that I can make sure I can deploy changes consistently. 

**Acceptance Criteria**
- [ ] The cloned starter app has been deployed to Heroku.


## User Story 4
***Create About Links on the Home Page***

**User Story:**
As a Developer, I want to display links to my GitHub and LinkedIn profiles so that prospective hiring managers can learn more about me after looking at my project. 

**Acceptance Criteria**
- [ ] Links to your LinkedIn and GitHub profiles should appear on the homepage of your application 


## User Story 5
***Sign Up Functionality***

**User Story:**
As a User, I want to create an account so I can use the website. 

**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Sign Up (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a sign up form.
- [ ] After filling out the form and clicking a Submit button an account is created.
- [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user has some indication that the user is now logged in. 


## User Story 6
***Login Functionality***

**User Story:**
As a User, I want to login with my previously created account so I can use the website. 

**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log In (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a login form. 
- [ ] After filling out the form with username and password and clicking a Login button the user is logged in.
- [ ] The user is redirected to the Home server, which shows a list of friends. This will all be within a single page chat application that resembles Discord
- [ ] The user can visually identify they’ve been logged in by having their username displayed on the bottom-left of the chat app.


## User Story 7
***Error handling Complete***

**User Story:**
As a Developer, I want to validate the LogIn/Signup forms being submitted so my users have a good experience when using my application. 

**Acceptance Criteria**
- [ ] (Log In) If the username/password combination is wrong, or the user does not exist the login fails. 
- [ ] (Log In) A message is displayed to the end user indicating which fields are invalid. 
- [ ] (Sign Up) If the username/email already exists, the signup form fails
- [ ] (Sign Up) A message is displayed to the end user indicating which fields are invalid.


## User Story 8
***Logout Functionality Complete***

**User Story:**
As a Logged In User, I can log out of my account so I can ensure it isn’t used without my permission. 

**Acceptance Criteria**
- [ ] A link/button appears in the bottom-left of the chat app, where the user information is. 
- [ ] Clicking this will open a modal that lays over the chat app, and a Log Out button is visible on the bottom left for Log Out
- [ ] When clicking this button/link the session ends and the user is logged out. 
- [ ] When refreshing the page or traveling to other pages the user will be redirected to the landing page. The user must be logged in to view the chat app, as that environment is specific to the logged in user
- [ ] The logged out user can log in with a separate account without issue. 


## User Story 9
***Demo Login Functionality Complete***

**User Story:**
As a Project Manager, I can use a Demo Account so that I can use the application without having to use the signup form.  

**Acceptance Criteria**
- [ ] A link/button appears in the navigation form and/or Login Form titled “Demo Login”  (only when logged out)
- [ ] When clicking this button/link the user is automatically logged in as a Demo User (a previously created account for testing) without the need to fill out the signup/login form. 
- [ ] The user is redirected as if they successfully completed the Log In form.


## User Story 10
***Auth Styling Complete***

**User Story:**
As a User, I would like to see at least basic styling on the signup and login forms so that the application doesn’t appear too similarly to the default application provided. 
**NOTE**: Specific style choices are up to you. But use common sense given your time, ability and wireframes. 

**Acceptance Criteria**
- [ ] Sign up and Login forms have been styled appropriately.


# MVP 1 - Creating/Editing/Deleting Public Servers


## User Story 11
***Creating a New Server***

**User Story:**
As a Logged In User, I can create a new Public Discourse Server which can be used to chat with any user

**Acceptance Criteria**
- [ ] A circular plus button will appear at the bottom of the servers list on the left of the application
- [ ] When clicking the plus button, a modal will appear to enter a Server Name, and upload an optional picture to represent the Server in your Server List
- [ ] Without adding a picture, the default representation of a Server will be the Server's Name's first initials on a grey background
- [ ] Once created, the new Server will appear at the top of the Server List


## User Story 12
***Editing/Deleting a Server - Overview and Delete Server***

**User Story:**
As a Logged In User, I can edit a Discourse Server which I own

**Acceptance Criteria**
- [ ] A down arrow will appear to the right of the Server Name on the top-left of the chat app, if I own this server
- [ ] Upon clicking this down arrow, a dropdown will appear that contains a Server Settings button
- [ ] Upon clicking Server Settings, an overlay will appear that shows the Server Information to the left, including Overview and Delete Server
- [ ] Overview will show the Server's information, including its Discourse Server picture, and the Server Name, both of which are editable
- [ ] On making any changes to the Discourse Server picture or Server Name, a popup will appear at the bottom to either Reset or Save the changes
- [ ] Clicking the Delete Server button will open a modal to confirm deletion
- [ ] This modal will require the user to enter the Discourse Server Name in an input field before the Delete Server button becomes active


# MVP 2 - Creating/Editing/Deleting Text Channels on a Public Server


## User Story 13
***Viewing a New Server's Channels and Creating New Channels***

**User Story:**
As a Logged In User, I can create new channels on a server

**Acceptance Criteria**
- [ ] A plus button will appear to the right of the Text Channels header on the left side of a server
- [ ] When clicking this plus button, a modal will appear to fill out the Channel Name
- [ ] After saving, a new Text Channel will appear at the bottom of the Text Channels list


## User Story 14
***Editing/Deleting Channels***

**User Story:**
As a Logged In User, I can edit channels that belong to Servers that I own

**Acceptance Criteria**
- [ ] A settings cog wheel will appear to the right of the channel name I want to edit
- [ ] Clicking the settings cog wheel will open an overlay that shows an Overview of the Channel, including Overview and Delete Channel.
- [ ] Within Overview, there include editable fields for the Channel's name, and an optional topic
- [ ] Editing either of these fields will open a popup at the bottom to either Reset or Save the changes
- [ ] If a topic exists, it will show to the right of the channel name at the top of the chat app, and within the Welcome Message inside the chat app
- [ ] Within the overlay, clicking the Delete Channel button will open a modal confirmation box, with Cancel and Delete Channel buttons
- [ ] Clicking Delete Channel in this modal will remove the channel from the Server


# MVP 3 - Adding/Editing/Deleting Messages to Channels


## User Story 15
***Adding Messages***

**User Story:**
As a logged in user, I can add messages on channels

**Acceptance Criteria**
- [ ] At the bottom of a channel page on a server, an input box will be visible to enter a message
- [ ] Adding text to the input box then clicking enter will cause it to be displayed in the channel feed


## User Story 16
***Editing/Deleting Messages on a Channel***

**User Story:**
As a logged in user, I can edit and delete messages I've made on channels

**Acceptance Criteria**
- [ ] Hovering over a message made by the current user will show edit and delete icons
- [ ] Clicking the edit button will open an input box where that message once was, with the message in the input box prefilled. 
- [ ] Below this input box will be 'cancel' and 'save' buttons
- [ ] I can edit the input box with any other text, then click 'save' to save
- [ ] I can click 'cancel' to cancel the edit and revert the message back to its original view
- [ ] If I attempt to delete all input then save, it will say I cannot submit an empty message
- [ ] Clicking the delete icon while hovering over a message I've made will open a delete message modal asking if I want to delete that message
- [ ] Clicking confirm will delete the message, and clicking cancel will remove the delete modal.


# Stretch - MVP 4 - Direct Message with Any User


## User Story 17
***Home Server/Direct Messages***

**User Story:**
As a Logged In User, I can see a default Home Server that sits above the list of Public Servers. The Home Server holds a list of Direct Messages with any user the current user has previously messaged

**Acceptance Criteria**
- [ ] A white banner and purple-colored logo will be visible on the top-left, indicating I am currently on the Home Server. (Other servers will be listed vertically below the Home Server icon, if they exist)
- [ ] A list of Direct Messages appears on the left (to the right of the Server list) which includes any Direct Messages I've had with any user, represented by that user's profile picture and username
- [ ] Clicking any of these rows in the Direct Message column will open the Direct Message chat between the current user and that user
- [ ] The DM chat will show the user's username I'm chatting with at the top, and any historical messages in descending order from least recent to most recent
- [ ] Hovering over any of your own messages will show an Edit Icon and Delete icon
- [ ] Clicking the Edit Icon will open an input box with the message prefilled, which can be changed to any other content
- [ ] Clicking the Delete Icon will open a confirmation box, which confirms whether the user wants to delete that message
- [ ] Confirming the delete will remove that message from the chat


# Stretch - MVP 5 - Friendships


## User Story 18
***Friendships***

**User Story:**
As a logged In User, I can see a list of Friends within the Home Server

**Acceptance Criteria**
- [ ] A list of friends appears on the middle (to the right of the Direct Messages) which displays all friends
- [ ] On each friend row, icons will be visible to the right for a chat box and vertical ellipses (settings)
- [ ] When clicking the chat box icon, I can start a new Direct Message with that friend
- [ ] When clicking the ellipses, I can remove that friend from my friend's list
- [ ] When clicking the friend row itself, it automatically opens a chat screen between me and that user, with any historical chats showing in descending order from least recent to most recent.
- [ ] On the Home Server friend's list, a green Add Friend button will appear at the top
- [ ] When clicking the Add Friend button, the Friends List converts to a search field, which can be used to search all Users. Clicking Add Friend will automatically add that user as a friend of the current user, and the current user as a friend of that user (two way relationship)


# Stretch - MVP 6 - Private Servers with User Lists and Invites


## User Story 19
***Inviting/Removing Users From A Server***

**User Story:**
As a Logged In User, I can create a private Server, and invite specific friends to that server so they can chat in any channel in that Server

**Acceptance Criteria**
- [ ] An add friend icon will appear to the left of each Text Channel's settings icon
- [ ] Clicking the add friend icon will open a modal with a list of all the user's friends, and invite buttons to the right
- [ ] Clicking the invite buttons on the right will add that friend to the server's list of users, and that user can now chat in that server
- [ ] On the right side of a server will list all users in that server, and hovering over a user will show ellipses options
- [ ] On clicking the ellipses, it will show a dropdown with the options to Message or Kick that user
- [ ] Clicking the Message button will open a chat with that user and direct the current user back to the Home Server Direct Messages list, with that user's chat open
- [ ] Clicking the Kick User button will remove that user from the Server