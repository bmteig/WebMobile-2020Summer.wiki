# Web ICP4
## Hover Image
### Code
For this section of the ICP, I first linked the CSS and JS files to my HTML one so that they could all interact with each other. I also linked the Google font I used (Raleway) and the Bootstrap framework. I then updated the Update and Undo functions in the JS file to use the element ID's for the replacement of the preview image and text. It used the image src and alt text from the given preview image (passed by the "this" element) to pass to the JS function on mouseover/mouseout.

![HTMLMouseEvent](https://user-images.githubusercontent.com/39749061/85083204-aafadf00-b196-11ea-997f-d331b2e16837.PNG)
**Preview of HTML Function Calls on Mouse Events**

![JSUpdate](https://user-images.githubusercontent.com/39749061/85083833-9ae3ff00-b198-11ea-8926-3444f0c400de.PNG)
**JavaScript Functions  - replaces images and text appropriately**

### User View
Now, when the images at the bottom are hovered over, the images and text of the main image area are replaced. On mouse out, the normal image and text is replaced. I also shrank the text size down some so it would it all fit in the container. 

![PhotoGallery Preview](https://user-images.githubusercontent.com/39749061/85083531-a4b93280-b197-11ea-9823-aacb13593b49.PNG)
**Default Image**

![PhotoGalleryChange](https://user-images.githubusercontent.com/39749061/85083532-a551c900-b197-11ea-83d4-be82db28a674.PNG)
**Preview in Action**

## GitHub User Finder

## Code
For this part, I first created a basic web page with headings, descriptions, a search form, and an empty _#response_ div (where the user information will later be added to the document by JavaScript). To also linked the JS file, the JQuery framework, the Bootstrap framework, my CSS file, and the font I used from Google Fonts (Raleway). 

![HTML Links](https://user-images.githubusercontent.com/39749061/85083202-aa624880-b196-11ea-8bd0-2430612f4786.PNG)
**HTML Links**

![EmptyDiv](https://user-images.githubusercontent.com/39749061/85084034-383f3300-b199-11ea-8b23-5e476c91dc92.PNG)

**Empty Div to be filled later (by JS Script)**

My CSS is used to give a simple, modern styling to the page. The JS file is where I included a simple JS/JQuery script to update the page. Using the user input from the search bar, an AJAX request is made to the GitHub API. This is called by clicking the search button. The JSON response is then parsed to assign variables (user name, ID, profile picture URL, and site link) needed to display on the page. If the username does not exist, the message is related to the user.

![JSON Vars](https://user-images.githubusercontent.com/39749061/85084656-1646b000-b19b-11ea-9fe7-1e479e56f53a.PNG)
**AJAX Request and JSON Variable Assignment**

For existing usernames, each variable is then combined into an HTML script that is assigned to an "HTML" variable. This variable is then appended to the empty _#response_ div. Some elements are adjusted after the HTML code is appended to the document in order to easily update the src and href attributes created by the HTML script. Periodically, messages are logged to the console for informative use. 

![JSON_HTMLAppend](https://user-images.githubusercontent.com/39749061/85084771-66be0d80-b19b-11ea-92b5-e3b874068486.PNG)
**Using JSON variables to create HTML script to append to page**

## User Interface

The page is first loaded with just the title, description, and search bar/button. The user can then enter a username in the search bar to search.


![initialGitHubPage](https://user-images.githubusercontent.com/39749061/85086765-2792bb00-b1a1-11ea-8fa5-1024cd42d313.PNG)
**Initial GitHub Lookup Page**

After the button is clicked or Enter is pressed in the text box, the search information is processed by the JS function. If there is no result for that username, a "try again" message is displayed. If the username is found, the relevant information is displayed. The script ensures that the response div is cleared at each function call, so the only the proper results are returned each time. 

![invalidLookup](https://user-images.githubusercontent.com/39749061/85086766-2792bb00-b1a1-11ea-9f2a-97766dca84b4.PNG)
**Invalid Username Response**

![angularLookup](https://user-images.githubusercontent.com/39749061/85086764-26fa2480-b1a1-11ea-9c5b-cb2b7f82b256.PNG)
**Valid Username Response**
