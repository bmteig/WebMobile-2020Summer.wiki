# Web ICP 5
## ToDo List
I first started this task by setting up the basic HTML layout. This essentially included going through the provided CSS file and determining what classes were used for what types of elements. I then began work on connecting the appropriate elements to the .ts file functions. I created the list items by looping the _items_ array created in the .ts file. The Add to List button sends the text field's data to the _submitNewItem_ function; the li elements send their item information to the _completeItem_ function; and the trash icon sends the item data to the _deleteItem_ function. 

![HTMLStructure](https://user-images.githubusercontent.com/39749061/85494482-601a0680-b59e-11ea-900c-794e6a69b556.PNG)
**HTML Structure**

In the .ts file, I created a short of list of predefined tasks for the todo list to initially hold. I then edited the _submitNewItem_ function to push a new item to the list with the title given by the user's text input. The _CompleteItem_ function was edited to take the particular item of the clicked-on list element and change its class. I used a "status" variable to toggle between the completed and uncompleted statuses/classes. Lastly, I passed the index of a given list item to the _deleteItem_ function when that li's trashcan icon was clicked on. The index was used to locate the item in the _items_ array and and remove it (via _splice_) from the list. 

![TSFunctions](https://user-images.githubusercontent.com/39749061/85494487-60b29d00-b59e-11ea-9672-a0841cef8108.PNG)

**TS Functions Setup**

Now, the user can add items to the list via the text box/add to listbutton, mark items as complete by clicking on them, and remove items by selecting their trashcan icon. 

![NewItem](https://user-images.githubusercontent.com/39749061/85494679-c1da7080-b59e-11ea-9416-fcd660d6d238.PNG)

**Adding an Item to List**

![NewItemAdded](https://user-images.githubusercontent.com/39749061/85494485-60b29d00-b59e-11ea-88dc-9eb4c90174ce.PNG)

**New Item Added**

![CompleteItem](https://user-images.githubusercontent.com/39749061/85494480-5f817000-b59e-11ea-983a-bbbe2a1248b7.PNG)

**Completing an Item**

![RemovedItem](https://user-images.githubusercontent.com/39749061/85494486-60b29d00-b59e-11ea-92ba-39d280f94610.PNG)

**Removing an Item**

## Countdown
Unfortunately, it took me a while to get a reasonable understanding of Angular, so I was unable to complete this task. I had trouble incorporating more than one component and did not have enough time to create a new app and make it function as needed. I apologize for the inferior results.