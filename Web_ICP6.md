# Web ICP6
## User Interface
I began by adjusting the given user interface. I changed the font style, size, and primary color scheme of the page. I then adjusted the search boxes and results areas for more visual appeal. I also edited the title and added a description so the user knows what to do. Lastly, I added a prompt in the results boxes themselves that appears/disappears as needed (via property binding) to prompt the user for input above.

![UserInterfaceHome](https://user-images.githubusercontent.com/39749061/85906302-7e1c7c80-b7d3-11ea-891b-2998c80f5373.PNG)
**Initial View of Search Recipe Page**

Once a search is made, the results for recipes and available venues are returned. I edited the recipe panel to show each recipe's title, image, URL link, author/source, and calorie count (rounded). The venues panel shows the venue name, address, and Google Maps link.

![UIFull](https://user-images.githubusercontent.com/39749061/85906300-7d83e600-b7d3-11ea-9e14-1beebfd66258.PNG)
**Search Result**

![UIOneField](https://user-images.githubusercontent.com/39749061/85906301-7d83e600-b7d3-11ea-92f9-cc0b29654e68.PNG)
**Partial Submission** - if a user does not fill out the necessary fields, the prompt of the appropriate result panel is not remove

## API Calls
I used Angular's built-in `http .get` and `.subscribe` methods to retrieve the JSON data from the FourSquare and EDAMAM API's. These calls are made (if the proper search elements are given) when the Go button is clicked. If successful, the prompt is replaced by the list of returned recipes/venues.

![TSRecipe](https://user-images.githubusercontent.com/39749061/85906297-7d83e600-b7d3-11ea-9389-72c67672f971.PNG)
**Recipe API Call**

![TSVenue](https://user-images.githubusercontent.com/39749061/85906299-7d83e600-b7d3-11ea-91c2-ef9623f46a14.PNG)
**Venue API Call**

![HTMLSample](https://user-images.githubusercontent.com/39749061/85906295-7ceb4f80-b7d3-11ea-94b2-ff4d74498354.PNG)

**HTML Properties Reference**