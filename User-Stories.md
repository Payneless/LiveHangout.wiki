### Replace default README File  
**User Story**  
As a Project Manager, I want to see a completed Readme file so that I can understand more about your project.   
**Acceptance Criteria**
- [ ] Readme located at the root of your project has been updated with info from the wiki.  

### Replace default favicon File    
**User Story**  
As a Project Manager, I want to see an updated favicon so that I can easily identify your application in a list of tabs.   
**Acceptance Criteria**  
- [ ] Favicon has been updated from the default icon provided by the project starter.

### Deploy for the first time  
**User Story**  
As a Developer, I want to deploy my starter app to Heroku so that I can make sure I can deploy changes consistently.   
**Acceptance Criteria**  
- [ ] The cloned starter app has been deployed to Heroku.

### Create About Links on the Home Page  
**User Story**  
As a Developer, I want to display links to my GitHub and LinkedIn profiles so that prospective hiring managers can learn more about me after looking at my project.   
**Acceptance Criteria**  
- [ ] Links to your LinkedIn and GitHub profiles should appear on the homepage of your application

## User Auth

### Sign Up Functionality  
**User Story**  
As a User, I want to create an account so I can use the website.   
**Acceptance Criteria**  
- [ ] A link/button appears in the navigation for Sign Up (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a sign up form.
- [ ] After filling out the form and clicking a Submit button an account is created. 
- [ ] A message is displayed to the user indicating that the account has been created. (optional)
- [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user has some indication that the user is now logged in.

### Login Functionality  
**User Story**  
As a User, I want to login with my previously created account so I can use the website.   
**Acceptance Criteria**  
- [ ] A link/button appears in the navigation for Log In (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a login form. 
- [ ] After filling out the form with username and password and clicking a Login button the user is logged in.  
- [ ] A message is displayed to the user indicating that the user has successfully logged in (optional) 
- [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user can visually identify they’ve been logged in by having their username displayed in the navigation bar. 

### Error handling Complete  
**User Story**  
As a Developer, I want to validate the LogIn/Signup forms being submitted so my users have a good experience when using my application.   
**Acceptance Criteria**  
- [ ] (Log In) If the username/password combination is wrong, or the user does not exist the login fails. 
- [ ] (Log In) A message is displayed to the end user indicating which fields are invalid. 
- [ ] (Sign Up) If the username/email already exists, the signup form fails
- [ ] (Sign Up) A message is displayed to the end user indicating which fields are invalid.

### Logout Functionality Complete  
**User Story**  
As a Logged In User, I can log out of my account so I can ensure it isn’t used without my permission.   
**Acceptance Criteria**  
- [ ] A link/button appears in the navigation for Log Out (only when logged in)
- [ ] When clicking this button/link the session ends and the user is logged out. 
- [ ] When refreshing the page or traveling to other pages the user does not appear to be logged in 
- [ ] The logged out user can log in with a separate account without issue. 

### Demo Login Functionality Complete  
**User Story**  
As a Project Manager, I can use a Demo Account so that I can use the application without having to use the signup form.   
**Acceptance Criteria**  
- [ ] A link/button appears in the navigation form and/or Login Form titled “Demo Login”  (only when logged out)
- [ ] When clicking this button/link the user is automatically logged in as a Demo User (a previously created account for testing) without the need to fill out the signup/login form. 
- [ ] The user is redirected as if they successfully completed the Log In form.


### Auth Styling Complete  
**User Story**  
As a User, I would like to see at least basic styling on the signup and login forms so that the application doesn’t appear too similarly to the default application provided.    
**Acceptance Criteria**
- [ ] Sign up and Login forms have been styled appropriately.

## Hangouts
### Creating a Hangout  
**User Story**  
As a User, I would like to be able create a new Hangout and advertise it so others can RSVP on the site.  
**Acceptance Criteria**
- [ ] A logged in User can click a button to setup a Hangout.
- [ ] When the button is clicked, a form loads to fill out the details for the new Hangout.
- [ ] If a field is improperly filled out or left blank, an error handler will alert the User to correct the mistake.
- [ ] If all fields are valid, the form will submit and a new Hangout will be created.
- [ ] The User will be redirected to their new Hangout's detail page.

### Viewing Other Hangouts  
**User Story**  
As a User, I would like to be able to view upcoming Hangouts so I can RSVP for ones that interest me.  
**Acceptance Criteria**  
- [ ] Any User can view upcoming Hangouts and filter them by category on the main page.
- [ ] Any User can search for a Hangout by name or by category in a search bar at the top of the site.
- [ ] A logged in User can click on a Hangout in order to view all the details about the Hangout.

### Updating A Hangout
**User Story**  
As a User, I would like to be able to edit my created Hangouts so I can update the information about them.  
**Acceptance Criteria**  
- [ ] A logged in User can click on a Hangout they created in order to edit the picture, description, start date, start time, end date, and/or end time.
- [ ] A logged in User editing their Hangouts' details will know if the new information they submit is valid by providing error handlers on submission.
- [ ] A logged in User will be redirected back to the Hangout they were editing after successfully submitting the edit.

### Deleting a Hangout  
**User Story**
As a User, I would like to be able to delete a Hangout so I can remove them off the site if I no longer plan on hosting them.  
**Acceptance Criteria**  
- [ ] A logged in User can click on a Hangout and press a delete button in order to delete the Hangout from the application.
- [ ] A confirm delete modal will pop up upon first press, confirming the User really wants to delete the Hangout.
- [ ] The User will be redirected back to the home page after deleting a Hangout.

## RSVP

### Creating an RSVP
**User Story**  
As a User, I would like to be able to RSVP for a Hangout so I can attend the Hangout when it happens.  
**Acceptance Criteria**  
- [ ] A logged in User can click a button on a Hangout's detail page to RSVP them for the Hangout.

### Reading RSVP's  
**User Story**  
As a User, I want to be able to see the number of RSVPs a Hangout has so I can know the number of people who will be there.  
**Acceptance Criteria**  
- [ ]  A logged in User can see a count of RSVPs an event has above the RSVP button.

### Host Reading RSVP's  
**User Story**  
### Replace default README File  
**User Story**  
As a Project Manager, I want to see a completed Readme file so that I can understand more about your project.   
**Acceptance Criteria**
- [ ] Readme located at the root of your project has been updated with info from the wiki.  

### Replace default favicon File    
**User Story**  
As a Project Manager, I want to see an updated favicon so that I can easily identify your application in a list of tabs.   
**Acceptance Criteria**  
- [ ] Favicon has been updated from the default icon provided by the project starter.

### Deploy for the first time  
**User Story**  
As a Developer, I want to deploy my starter app to Heroku so that I can make sure I can deploy changes consistently.   
**Acceptance Criteria**  
- [ ] The cloned starter app has been deployed to Heroku.

### Create About Links on the Home Page  
**User Story**  
As a Developer, I want to display links to my GitHub and LinkedIn profiles so that prospective hiring managers can learn more about me after looking at my project.   
**Acceptance Criteria**  
- [ ] Links to your LinkedIn and GitHub profiles should appear on the homepage of your application

## User Auth

### Sign Up Functionality  
**User Story**  
As a User, I want to create an account so I can use the website.   
**Acceptance Criteria**  
- [ ] A link/button appears in the navigation for Sign Up (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a sign up form.
- [ ] After filling out the form and clicking a Submit button an account is created. 
- [ ] A message is displayed to the user indicating that the account has been created. (optional)
- [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user has some indication that the user is now logged in.

### Login Functionality  
**User Story**  
As a User, I want to login with my previously created account so I can use the website.   
**Acceptance Criteria**  
- [ ] A link/button appears in the navigation for Log In (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a login form. 
- [ ] After filling out the form with username and password and clicking a Login button the user is logged in.  
- [ ] A message is displayed to the user indicating that the user has successfully logged in (optional) 
- [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user can visually identify they’ve been logged in by having their username displayed in the navigation bar. 

### Error handling Complete  
**User Story**  
As a Developer, I want to validate the LogIn/Signup forms being submitted so my users have a good experience when using my application.   
**Acceptance Criteria**  
- [ ] (Log In) If the username/password combination is wrong, or the user does not exist the login fails. 
- [ ] (Log In) A message is displayed to the end user indicating which fields are invalid. 
- [ ] (Sign Up) If the username/email already exists, the signup form fails
- [ ] (Sign Up) A message is displayed to the end user indicating which fields are invalid.

### Logout Functionality Complete  
**User Story**  
As a Logged In User, I can log out of my account so I can ensure it isn’t used without my permission.   
**Acceptance Criteria**  
- [ ] A link/button appears in the navigation for Log Out (only when logged in)
- [ ] When clicking this button/link the session ends and the user is logged out. 
- [ ] When refreshing the page or traveling to other pages the user does not appear to be logged in 
- [ ] The logged out user can log in with a separate account without issue. 

### Demo Login Functionality Complete  
**User Story**  
As a Project Manager, I can use a Demo Account so that I can use the application without having to use the signup form.   
**Acceptance Criteria**  
- [ ] A link/button appears in the navigation form and/or Login Form titled “Demo Login”  (only when logged out)
- [ ] When clicking this button/link the user is automatically logged in as a Demo User (a previously created account for testing) without the need to fill out the signup/login form. 
- [ ] The user is redirected as if they successfully completed the Log In form.


### Auth Styling Complete  
**User Story**  
As a User, I would like to see at least basic styling on the signup and login forms so that the application doesn’t appear too similarly to the default application provided.    
**Acceptance Criteria**
- [ ] Sign up and Login forms have been styled appropriately.

## Hangouts
### Creating a Hangout  
**User Story**  
As a User, I would like to be able create a new Hangout and advertise it so others can RSVP on the site.  
**Acceptance Criteria**
- [ ] A logged in User can click a button to setup a Hangout.
- [ ] When the button is clicked, a form loads to fill out the details for the new Hangout.
- [ ] If a field is improperly filled out or left blank, an error handler will alert the User to correct the mistake.
- [ ] If all fields are valid, the form will submit and a new Hangout will be created.
- [ ] The User will be redirected to their new Hangout's detail page.

### Viewing Other Hangouts  
**User Story**  
As a User, I would like to be able to view upcoming Hangouts so I can RSVP for ones that interest me.  
**Acceptance Criteria**  
- [ ] Any User can view upcoming Hangouts and filter them by category on the main page.
- [ ] Any User can search for a Hangout by name or by category in a search bar at the top of the site.
- [ ] A logged in User can click on a Hangout in order to view all the details about the Hangout.

### Updating A Hangout
**User Story**  
As a User, I would like to be able to edit my created Hangouts so I can update the information about them.  
**Acceptance Criteria**  
- [ ] A logged in User can click on a Hangout they created in order to edit the picture, description, start date, start time, end date, and/or end time.
- [ ] A logged in User editing their Hangouts' details will know if the new information they submit is valid by providing error handlers on submission.
- [ ] A logged in User will be redirected back to the Hangout they were editing after successfully submitting the edit.

### Deleting a Hangout  
**User Story**
As a User, I would like to be able to delete a Hangout so I can remove them off the site if I no longer plan on hosting them.  
**Acceptance Criteria**  
- [ ] A logged in User can click on a Hangout and press a delete button in order to delete the Hangout from the application.
- [ ] A confirm delete modal will pop up upon first press, confirming the User really wants to delete the Hangout.
- [ ] The User will be redirected back to the home page after deleting a Hangout.

## RSVP

### Creating an RSVP
**User Story**  
As a User, I would like to be able to RSVP for a Hangout so I can attend the Hangout when it happens.  
**Acceptance Criteria**  
- [ ] A logged in User can click a button on a Hangout's detail page to RSVP them for the Hangout.

### Reading RSVP's  
**User Story**  
As a User hosting a Hangout, I want to be able to see the other users who RSVp'd for my Hangout so I can be aware of the attendees.  
**Acceptance Criteria**    
-[ ]  A host User will be able to see a list of the users who RSVP'd on their Hangout details page below the RSVP section.

### Deleting RSVP's  
**User Story**  
As a User, I want to be able to delete my RSVP before a Hangout has started so I can express I am no longer interested in attending.  
**Acceptance Criteria**    
- [ ] A logged in User who is currently RSVP'd for a Hangout will see a "Remove RSVP" button in place of the normal RSVP button.
- [ ] If the User clicks the button, the user's RSVP for the Hangout will be deleted and they will be removed from the RSVP list.

## Bookmarks  

### Creating a Bookmark  
**User Story**  
As a User, if a Hangout is not yet open for RSVPs, I would like to be able to Bookmark the hangout so I can keep track of Hangouts I want to RSVP for once they are open.  
**Acceptance Criteria**    
- [ ] A logged in User will see a Bookmark button on the Hangout detail page if the Hangout is not yet accepting RSVPs.
- [ ] The User can press the button to add it to their Bookmarked Hangouts.
- [ ] After pressing the button, the button will change to be greyed out displaying "Bookmarked".

### Reading Bookmarks  
**User Story**  
As a User, I want to be able to see what Hangouts I have Bookmarked so I can know how many upcoming Hangouts I plan to RSVP for.  
**Acceptance Criteria**    
- [ ] A logged in user can see their Bookmarked Hangouts on their profile page in a section called "Bookmarked".
- [ ] Clicking the Hangout will pull up the Hangout's detail page, showing the greyed out "Bookmarked" button.

### Deleting a Bookmark  
**User Story**  
As a User, I want to be able to delete a Bookmark so I no longer express interest to RSVP for the Hangout when it opens for RSVP's.  
**Acceptance Criteria**   
- [ ] A logged in User can see a delete button on each Hangout they have bookmarked on their profile page.  
- [ ] The User can click the delete button and remove the Hangout from their bookmarked Hangouts.

## Categories  

### Filtering by Categories  
**User Story**  
As a User, I want to be able to filter the listed Hangouts on the main page by a certain Category of Hangout so I can view Hangouts that align closer to my interests.  
**Acceptance Criteria**  
- [ ] A User can see a horizontal list of Categories on the main page below the banner.  
- [ ] A User can press on one of the Categories and it will reload the displayed Hangouts that are only of that Category. 

## Search

### Filtering by Name - Search  
**User Story**  
As a User, I want to be able to search for a specific Hangout by Name so I can specifically view the details of the Hangout.  
**Acceptance Criteria**  
- [ ] At the top of each page, a search bar will be displayed.
- [ ] A User can start typing in the search bar and it will dynamically query for Hangouts that meet the entered criteria and display them in a drop down list.
- [ ] A Hangout can be pressed from the drop down to load the Hangout's Detail Page.

### Filtering by Category - Search  
**User Story**  
As a User, I want to be able to search for Hangouts by a specific Category so I can look for other Hangouts that align with my interests.  
**Acceptance Criteria**  
-[ ] If a User types into the search bar a Category of Hangout, it will query for 5 random Hangouts that are of the inputted Category and display them in a drop down list.
-[ ] A User can click on one of the displayed Hangouts in the drop down list and load the Hangout's Detail Page.







   

