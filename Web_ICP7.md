# Web ICP 7
## User Interface
I changed the user interface of this assignment some. I went with a more "rounded" theme for the cards and buttons, and used a book-like font from Google (Goudy Bookletter 1911). I also added alternating colors to the main table (and used the added colors for the cards as well). On hover, the item in the list is slightly highlighted for easier viewing. I also added page titles to the appropriate pages so the user knows what is "going on" on that particular page.

![StartPage](https://user-images.githubusercontent.com/39749061/86415079-83723f00-bc8b-11ea-8e2a-d2a762402ed2.PNG)

**Full Books List**

![CardView](https://user-images.githubusercontent.com/39749061/86415078-83723f00-bc8b-11ea-9731-f4250647a784.PNG)

**Card View**

## Edit Page
When editing a book, I first initialized the same form used in the _create-book_ component with the current book's values (via the value attribute on the template). I did this by calling the _getBook_ function with the passed ID at the component's initialization. I then designed the onFormSubmit to to call the _updateBook_ function in the from the _api_ service. 

![EditHTML](https://user-images.githubusercontent.com/39749061/86415081-840ad580-bc8b-11ea-9be1-c8c8fdd08e89.PNG)

**Initializing the Form Values**

![EditFunctions](https://user-images.githubusercontent.com/39749061/86415082-840ad580-bc8b-11ea-8fec-f6faa28e924e.PNG)

**Edit Component Functions**

## CSS
The main addition to the CSS was the _.oddRow_ class. This enabled to highlight each of the odd rows in the table. This class is conditionally added based on the current row's _even_ property defined in the HTML. Additionally, the hover pseudo-class enabled the hover feature mentioned previously.

![Hover](https://user-images.githubusercontent.com/39749061/86415077-83723f00-bc8b-11ea-8797-f6cdedf1e63f.PNG)
![CSSOdd](https://user-images.githubusercontent.com/39749061/86415080-840ad580-bc8b-11ea-8fe7-e75bd57c55ae.PNG)
**Alternating Row Colors and Hover**

![HTMLOdd](https://user-images.githubusercontent.com/39749061/86415611-38592b80-bc8d-11ea-8dde-737733185010.PNG)

**Setting the Odd Class**

## MongoDB Functions
I added the update and delete methods in the routers directory to assist the _api_ communication with the associated database. For the update function, I used the _FindByIdAndUpdate_ function. I passed the book's ID and the form results to the database. For the delete function, I used the _FindByIDAndRemove_ function and passed just the book ID to it. 

![MongoFunctions](https://user-images.githubusercontent.com/39749061/86415074-82d9a880-bc8b-11ea-8314-d3c248284fbd.PNG)

**MongoDB Functions**