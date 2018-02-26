### 1.
**Name:**
Create account.

**Primary actor:**
User.

**Precondition:**
a button to create an account is presented.

**Postcondition:**
the User has created an account with a username and password.

**trigger:**
the user hits create account.

**User Story:**
As a user, I want to have an account associated to my tasks and information.

**Basic flow:**
  1. the user enters the create account page by hitting create account.
  2. the user enters a username, password, and details as prompted.
  3. the app will only allow unused usernames, and will not allow too long or short usernames.
  4. the details will only allow the proper information to be entered.
  4. the user hits create account and the account is created.



### 2.
**Name:** 
Login.

**Primary actor:**
User.

**Precondition:**
The User wants to login to an already created account.

**Postcondition:**
the User is logged in.

**trigger:**
The app is started.

**User Story:**
As a user, I want to have an account with a specific username paired with a password.

**Basic flow:**
  1. the user enters the login page by starting the app
  2. the user enters their username and password as prompted.
  3. if the username or password is incorrect, the user will be prompted again
  4. the user hits login and they are logged in.


### 3.
**Name:** 
My task list.

**Primary actor:**
User.

**Precondition:**
the logged in user is presented with a button to go to their task list.

**Postcondition:**
the task list screen is displayed.

**trigger:**
the user presses the button to view the task list

**User Story:**
As a user, I want to view my current tasks.

**Basic flow:**
  1. the user hits the button to bring them to the task list.
  2. the task list is displayed.

  
### 4.
**Name:** 
Add task

**Primary actor:**
User.

**Precondition:**
the user is in the task list page and is presented with add new task.

**Postcondition:**
a new task is created and added to the list.

**trigger:**
the user hits the add task button

**User Story:**
As a user, I want to add a new task.

**Basic flow:**
  1. the user hits add task button in the list task page
  2. the user enters the details of their task
  3. the user can only enter the proper data into the correct fields
  4. the user confirms their info and adds it
  5. the task is added.

  
### 5.
**Name:** 
Edit task:

**Primary actor:**
User.

**Precondition:**
The User is presented with a clickable task list.

**Postcondition:**
the desired task is edited.

**trigger:**
the user clicks on a task in the task list.

**User Story:**
As a user, I want to edit a current task.

**Basic flow:**
  1. the user clicks on a task in the task list.
  2. the app displays the current editable info of the task.
  3. if a field is edited, only the correct information can added.
  4. the user commits any changes.
  5. the task is updated.

### 6.
**Name:** 
Delete task:

**Primary actor:**
User.

**Precondition:**
The User is presented with a clickable task list.

**Postcondition:**
the desired task is deleted.

**trigger:**
the user clicks on a task in the task list.

**User Story:**
As a user, I want to delete a current task.

**Basic flow:**
  1. the user clicks on a task in the task list.
  2. the app displays the current editable info of the task with a delete button.
  3. the user clicks the delete button.
  4. the task is deleted and removed from the task list.


### 7.
**Name:** 
view area tasks:

**Primary actor:**
User.

**Precondition:**
the logged in user is presented with a button to go to their area task list.

**Postcondition:**
the area task list is displayed.

**trigger:**
the user clicks on the button to display area task list

**User Story:**
As a user, I want to view a tasks' area.

**Basic flow:**
  1. the user hits the button to bring them to the area task list.
  2. the area task list is displayed.

  
### 8.
**Name:** 
view area task details:

**Primary actor:**
User.

**Precondition:**
the logged in user is presented with a clickable area task list.

**Postcondition:**
the clicked task info is displayed.

**trigger:**
the user clicks on the button to display the task info.

**User Story:**
As a user, I want to view details of a specific task.

**Basic flow:**
  1. the user hits the specicfic task in the task list.
  2. the details are displayed.

  
### 9.
**Name:** 
view user:

**Primary actor:**
User.

**Precondition:**
the logged in user is presented with a clickable usename in the task details screen.

**Postcondition:**
the user info is displayed.

**trigger:**
the user clicks on the button to display the user info.

**User Story:**
As a user, I want to view a specific user's information.

**Basic flow:**
  1. the user hits the button to bring them to the user info.
  2. the user info is displayed.

  
### 10.
**Name:** 
Search:

**Primary actor:**
User.

**Precondition:**
the logged in user is presented with a button to search the task list.

**Postcondition:**
the tasks relating to the search are displayed.

**trigger:**
the user selects search and searches with keywords.

**User Story:**
As a user, I want to search for certain tasks using keywords.

**Basic flow:**
  1. the user hits the button to bring them to the search page.
  2. the user searches with keywords.
  3. the tasks related to the keywords are displayed and clickable.


### 11.
**Name:** 
Bidding.

**Primary actor:**
User.

**Precondition:**
the logged in user is in a task details page that isn't their own and hits the bid button.

**Postcondition:**
a bid is placed.

**trigger:**
the user clicks the bid button in a task detail page

**User Story:**
As a user, I want to make a bid on a task.

**Basic flow:**
  1. the user hits the bid button and brings them to the bid page.
  2. the user is only allowed to enter a bid smaller than the previous.
  3. the user enters a bid.
  4. the task is updated with the new bid.

### 12.
**Name:** 
Task Bid Notification.

**Primary actor:**
User.

**Precondition:**
the user has a task that is able to be bidded on.

**Postcondition:**
A notification is given to the user.

**trigger:**
a different user bids on a task.

**User Story:**
As a user, I want to see bids on my own tasks.

**Basic flow:**
  1. a user bids on a task.
  2. the user whose task was bidded on gets a notification.

### 13.
**Name:** 
Accept bid.

**Primary actor:**
User.

**Precondition:**
there is at least 1 bid on the users task.

**Postcondition:**
the task is given to the user who bidded.

**trigger:**
the user hit the accept button

**User Story:**
As a user, I want to accept a bid on my task.

**Basic flow:**
  1. a user bids on a task.
  2. the user whose task was bidded on accepts the bid by pressing the accept bid button.
  3. the user who bidded on it gets the task.

### 14.
**Name:** 
Offline.

**Primary actor:**
User.

**Precondition:**
the user is offline and edits or adds a task.

**Postcondition:**
the tasks are edited or added

**trigger:**
the user edits or adds a task offline.

**User Story:**
As a user, I want to edit or add a task while offline.

**Basic flow:**
  1. the user edits a task offline.
  2. the user can only put the proper values in the proper fields.
  2. the changes happen when the device is back online if it hasn't been bid on yet.
  4. if the task has been bid on, the user will get a notification and the edits will not go through.

### 15.
**Name:** 
add picture.

**Primary actor:**
User.

**Precondition:**
the user is editing or adding a new task.

**Postcondition:**
the picture is uploaded and attached to the task

**trigger:**
the user hits the upload picture button.

**User Story:**
As a user, I want to add a picture to a task.
As an administrator, I want the picture to have a limited size.

**Basic flow:**
  1. the user hits the upload picture button.
  2. the user chooses a picture to upload.
  3. if the picture is too large, an error will be returned and the user will have to pick a new picture.
  4. the picture is added to the task.

### 16.
**Name:** 
view picture.

**Primary actor:**
User.

**Precondition:**
there is a picture attached to the task and the user is in the task details.

**Postcondition:**
the picture is displayed.

**trigger:**
the user clicks on the picture

**User Story:**
As a user, I want to view a tasks' picture attachment.

**Basic flow:**
  1. the user clicks on the picture
  2. the picture is displayed
  3. the bid is removed from the task

### 17.
**Name:** 
add location.

**Primary actor:**
User.

**Precondition:**
the user has opened one of their own tasks.

**Postcondition:**
a location on a map is added.

**trigger:**
the user hit the add location button

**User Story:**
As a user, I want to add a geolocation to a task.

**Basic flow:**
  1. the user hits the add location button.
  2. a map pops up and the user selects a location
  3. the location is added to the task.

### 18.
**Name:** 
view map.

**Primary actor:**
User.

**Precondition:**
the task has at least one location and the user is on the task details page.

**Postcondition:**
the map is open on the users device.

**trigger:**
the user hits the view locations button.

**User Story:**
As a user, I want to view a tasks' geolocation.

**Basic flow:**
  1. the user hits the view locations button.
  2. the map opens on the users device with the location shown. 


### 19.
**Name:** 
view specific maps. 

**Primary actor:** 
User.

**Precondition:** 
the user is on list of all tasks page.

**Postcondition:** 
the map is open on the users device with all tasks with status requested or bidded, within 5 km of the user's current location, being shown.

**trigger:** 
the user hits the "view nearby tasks on map" button.

**User Story:**
As a user, I want to view tasks within a 5 km radius of my location.

**Basic flow:** 
  1. the user hits the "view nearby tasks on map" button.
  2. the map opens on the users device, with all nearby within 5 km of the user's current location tasks being shown. 
