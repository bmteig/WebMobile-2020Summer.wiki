# Mobile ICP 12
## SQLite
### Delete Method
I first implemented the delete method in both the Employee and Employer activities. This began by adding the Delete button to both of the activities when they read from the appropriate table in the database. After tapping the delete button, the database "view" is refreshed to show that the item has in fact been deleted. 

In the code, I first implemented an AdapterListener interface. This is what I used to pass the data from the adapter item view back to the respective activity. When the button in each view is clicked, it passes the name value of the employee or company (I was unable to get the function to work with the ID value for some reason) to the delete listener in the activity. The deleteFromDB method is then called. This matches the name value in the database and then deletes that row. 