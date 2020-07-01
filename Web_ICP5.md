# Web ICP 5
_Updated 6/20/20_
## ToDo List
I first started this task by setting up the basic HTML layout. This essentially included going through the provided CSS file and determining what classes were used for what types of elements. I also added a Google font (Muli) for appeal and a description of how to use the app. I then began work on connecting the appropriate elements to the .ts file functions. I created the list items by looping the _items_ array created in the .ts file. The Add to List button sends the text field's data to the _submitNewItem_ function; the li elements send their item information to the _completeItem_ function; and the trash icon sends the item data to the _deleteItem_ function. 

![HTMLStructure](https://user-images.githubusercontent.com/39749061/85494482-601a0680-b59e-11ea-900c-794e6a69b556.PNG)
**HTML Structure**

In the .ts file, I created a short of list of predefined tasks for the todo list to initially hold. I then edited the _submitNewItem_ function to push a new item to the list with the title given by the user's text input. Here, the text bar is then also "reset" to blank. The _CompleteItem_ function was edited to take the particular item of the clicked-on list element and change its class. I used a "status" variable to toggle between the completed and uncompleted statuses/classes. Lastly, I passed the index of a given list item to the _deleteItem_ function when that li's trashcan icon was clicked on. The index was used to locate the item in the _items_ array and and remove it (via _splice_) from the list. 

![TSFunctions](https://user-images.githubusercontent.com/39749061/86191835-ae368900-bb0d-11ea-9aa8-29306897eb2a.PNG)

**ToDo List Functions Setup**

Now, the user can add items to the list via the text box/add to listbutton, mark items as complete by clicking on them, and remove items by selecting their trashcan icon. 

![NewItem](https://user-images.githubusercontent.com/39749061/86191832-ad9df280-bb0d-11ea-8d01-95811e33c824.PNG)

**Adding an Item to List**

![NewItemAdded](https://user-images.githubusercontent.com/39749061/86191831-ad9df280-bb0d-11ea-9389-320bc1306066.PNG)

**New Item Added**

![CompleteItem](https://user-images.githubusercontent.com/39749061/86191830-ad055c00-bb0d-11ea-9aab-0f2a10368aba.PNG)

**Completing an Item**

![RemovedItem](https://user-images.githubusercontent.com/39749061/86191829-ad055c00-bb0d-11ea-8a42-f629f8dd74e3.PNG)

**Removing an Item**

## Countdown

I first added a simple title and description so the user knew what this section of the app was for. I then used a text box and submit button to accept user input. This is used by the .ts file for creating the countdown by calling the function _countdown_. Below that, the countdown timer itself is initialized to all zeros. Once the user gives an input to the timer, a note below the timer appears that shows the goal date.

![Countdown HTML](https://user-images.githubusercontent.com/39749061/86192062-459bdc00-bb0e-11ea-8998-35e0f6676a98.PNG)

**HTML Structure**


In the class file, there is one main _countdown_ function. This function converts the user's input to a Date. Then, every second, the difference between that date and the current date is calculated. Subscribed to this are the day, hour, minute, and second variables used to display the remaining time on the HTML page. Their differences are independently calculated by their own separate functions (for instance, getDayDiff). If the remaining time is less than or equal to zero, all zeroes are displayed. 

![countdownFunction](https://user-images.githubusercontent.com/39749061/86191833-ad9df280-bb0d-11ea-8531-177a217209a3.PNG)
**Countdown Function**

This allows for a simple UI that the user can use to create a custom countdown.

![NewTime](https://user-images.githubusercontent.com/39749061/86191827-ac6cc580-bb0d-11ea-95c9-421202632ea6.PNG)
**Adding a New Goal Date**

![CountingDown](https://user-images.githubusercontent.com/39749061/86191836-ae368900-bb0d-11ea-88b1-a0ab2868be66.PNG)
**Countdown in Action**