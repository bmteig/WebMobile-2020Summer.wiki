# Mobile ICP 12
## SQLite
### User Interface

I was able to add the Delete button to each Employer item in the Employer list. 

![UIEmployerDelete](https://user-images.githubusercontent.com/39749061/88251742-6240b500-cc71-11ea-84d3-da80868aad04.PNG)

**Employer List Delete Button**


I was also able to add the Delete and Update buttons to each item in the Employee list. 

![UIEmployeeButtons](https://user-images.githubusercontent.com/39749061/88251741-61a81e80-cc71-11ea-9ffa-9f3b47fa77b0.PNG)

**Employee List Buttons**

When a delete button is clicked, the entry is removed from the list. When the update button is clicked, it opens the Update screen. The Update screen contains a form for the user to fill out (starting with the current values of that record in the database). 

![UIUpdateForm](https://user-images.githubusercontent.com/39749061/88251745-62d94b80-cc71-11ea-8baa-aa1bd4dc5608.PNG)

**Update Form**

When the Update button is clicked, the record is updated and the user is returned to the Employee screen. 

### Code
In the code, I first added the delete and update buttons to the Employee List item and Employer List item XML files.

![EmployeeButtons](https://user-images.githubusercontent.com/39749061/88250580-a6ca5180-cc6d-11ea-9ccc-fd781b1b6195.PNG)

**Employee Buttons XML**


![EmployerButton](https://user-images.githubusercontent.com/39749061/88250585-a7fb7e80-cc6d-11ea-96ec-1c6efb40b8f1.PNG)

**Employer Delete Button XML**

I also created an Update Activiy which included text fields (for employee information values) and an Update button.

![UpdateTextFields](https://user-images.githubusercontent.com/39749061/88250599-a9c54200-cc6d-11ea-9abb-7afe37cb1cc1.PNG)

**Update Activity Text Fields**

![UpdateButton](https://user-images.githubusercontent.com/39749061/88250593-a92cab80-cc6d-11ea-89c4-f4b03c342f99.PNG)

**Update Activity Button**


I then implemented an AdapterListener interface. This is what I used to pass the data from the adapter item view back to the respective activity. They are similar except for the fact the Employee one also implements an update method.

![EmployeeListenerInterface](https://user-images.githubusercontent.com/39749061/88250582-a762e800-cc6d-11ea-94e8-3ad3b44f63c6.PNG)

**Employee Listener Interface**


![EmployerInterface](https://user-images.githubusercontent.com/39749061/88250589-a8941500-cc6d-11ea-8122-f9685664f13a.PNG)

**Employer Listener Interface**


The interface is implemented when the cursor is assigned the adapter in the associated activity. The methods are then overridden in order to pass to the appropriate delete or update function within the activity. 

![employeeAdaptorInstance](https://user-images.githubusercontent.com/39749061/88250578-a631bb00-cc6d-11ea-9205-dcb13597f04d.PNG)

**Employee Adapter Implemented**

![EmployerAdaptorInstance](https://user-images.githubusercontent.com/39749061/88250584-a762e800-cc6d-11ea-9c39-f3d9275971fd.PNG)

**Employer Adapter Implemented**


When the delete button in either view is clicked, it passes the name value of the employee or company _(I was unable to get the function to work with the ID value for some reason)_ to the delete listener in the respective activity. 

![EmployeeAdaptorValues](https://user-images.githubusercontent.com/39749061/88250579-a6ca5180-cc6d-11ea-8b93-58ab69185b0e.PNG)

**Employee Listener Method Calls**

![EmployerDeleteCall](https://user-images.githubusercontent.com/39749061/88250588-a8941500-cc6d-11ea-911a-9d0e57eafdb9.PNG)

**Employer Listener Method Call**


In the activity, the deleteFromDB method is then called. This matches the name value in the database and then deletes that row. It also calls the ReadDB() function again in order to update the viewed list for the user.

![EmployeeDeleteDB](https://user-images.githubusercontent.com/39749061/88250581-a6ca5180-cc6d-11ea-9315-fb5941e4dc21.PNG)

**Employee Delete Function**

![EmployerDelete](https://user-images.githubusercontent.com/39749061/88250587-a7fb7e80-cc6d-11ea-96bb-d349b96ffad9.PNG)

**Employer Delete Function**


In the Employee adapter, the update method is also implemented. First, the proper employee personal information values are stored as strings and passed via the listener interface back to the Employee activity (see the method call above). 

![updateStrings](https://user-images.githubusercontent.com/39749061/88250598-a9c54200-cc6d-11ea-8ed4-e31aa205bdf7.PNG)

**Employee Values Stored** (Ex. first name value is assigned to "fn")


The Employee activity then creates an intent (passing those values) to start the Update activity. 

![employeeUpdateDB](https://user-images.githubusercontent.com/39749061/88250583-a762e800-cc6d-11ea-835f-c37445798327.PNG)

**Employee Update DB**


The Update activity then retrieves those values from the intent and assigns them to the proper text fields. This allows the user to see what current values the database has for that entry. 

![UpdateactivitySetup](https://user-images.githubusercontent.com/39749061/88250592-a92cab80-cc6d-11ea-8d85-1194ff7953e7.PNG)

**Update Activity Setup** (Retrieve values and assign to TextViews)

After editing, the Update button triggers another event listener. This listener then takes the now edited values and forms an update query to the database for that record.

![UpdateRecord](https://user-images.githubusercontent.com/39749061/88250596-a92cab80-cc6d-11ea-94f2-33e2dd8fe1b9.PNG)

**Update Edited Values in DB**


It then creates an intent to redirect the user back to the Employee activity.

![UpdateIntent](https://user-images.githubusercontent.com/39749061/88250595-a92cab80-cc6d-11ea-8ccc-875d15231e23.png)

**Intent to Return to Employee Activity**


## Firebase
### User Interface

I added the Logout button the main screen. 

![UILogout](https://user-images.githubusercontent.com/39749061/88251743-6240b500-cc71-11ea-8805-b6cd8562a2df.PNG)

**Logout Button**

When clicked, the user is logged out and redirected to the login page. 

![UISignin](https://user-images.githubusercontent.com/39749061/88251744-62d94b80-cc71-11ea-81b4-cfc7cf0cf2b9.PNG)

**User Redirected to Login**


### Code
For this section, I first added the Logout button to the XML file. 

![fbLogoutButton](https://user-images.githubusercontent.com/39749061/88250590-a8941500-cc6d-11ea-8192-a2f78260c726.PNG)

**Logout Button XML**

Next, I added an click listener for the logout button. When clicked, an instance of the Firebase auth is created. It is then used to sign out the user. After, an intent is created to redirect the user back to the Login screen. 

![LogoutListener](https://user-images.githubusercontent.com/39749061/88250591-a8941500-cc6d-11ea-90ef-c5e54719a3d9.PNG)

**Logout Listener Method**