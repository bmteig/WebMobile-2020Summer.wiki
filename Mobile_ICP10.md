# Mobile ICP 10
## User Interface
### List View
After clicking on the app icon, the app opens to the main screen. The screen at first is blank since the earthquake data is gathered via Async (so the app does not become unresponsive). Once loaded, the correct list is created. All of the appropriate data is displayed as needed.

![initialScreen](https://user-images.githubusercontent.com/39749061/87499356-b5868800-c61f-11ea-9c3d-b8b62377b9dc.PNG)
![ListView](https://user-images.githubusercontent.com/39749061/87499358-b61f1e80-c61f-11ea-8c4c-02d7d1329c82.PNG)

**Main Screen - Initial 　　　　　　　　　　　　　　　Main Screen - List View**

### List Item
When a list item is clicked on, the USGS browser is opened with the appropriate earthquake as the focus. 

![webpage](https://user-images.githubusercontent.com/39749061/87499359-b6b7b500-c61f-11ea-8e02-01a8936be1c1.PNG)

**Web Page of Earthquake (After Click)**

## Code
### Manifest
In the Android Manifest file, I added the internet permission so that the API call could work.

![internetPermission](https://user-images.githubusercontent.com/39749061/87497985-6854e700-c61c-11ea-9af2-d6e1ee3d0efe.PNG)

**Internet Permission**

### Query Utils
In the Query Utils file, I created two functions to help create and parse a JSON response from the USGS Earthquake API. The first function is the _readStream()_ function that concatenates the JSON response into a single string for later parsing. This is completed by using the StringBuilder class. This is used to properly read in each line of the JSON response and delimit each line with a new line character. This is appended to the current value of the string builder and then is returned as a string at the end. 

![readStream](https://user-images.githubusercontent.com/39749061/87497988-68ed7d80-c61c-11ea-9457-c152bfe06c51.PNG)

**Creating the JSON string**

The second function handles the actual API request. After creating a URL from the passed-in API request string, I then create a URL connection. Once opened, I create an inputStream object that accepts the API response. This is then passed to the above mentioned _readStream()_ function to get a string form of the response. This is string is then used to create a JSON object. I then pulled the features JSON array from the response to use for variables.

![APIRequest](https://user-images.githubusercontent.com/39749061/87497983-67bc5080-c61c-11ea-8708-a1c3638f53b1.PNG)

**API Request**

For each "quake" object in the features array, I look at the properties object that is a part of it. From there, I pull the URL, magnitude, place, and time strings. I convert the magnitude and time strings to a double and long, respectively, so they can be passed to the Earthquake constructor. I create a new Earthquake object with these values for each object in the JSON Array. These objects are then passed to the earthquakes ArrayList to be returned and used by the adapter. 

![JSONResponse](https://user-images.githubusercontent.com/39749061/87497986-6854e700-c61c-11ea-8fe1-5192d424e850.PNG)

**Handling the JSON Response**

### Activity
I created an Intent that is called when a list item is pressed. I used the Action View so that the OS will open the proper application (the web browser) by using the URL given by the current (clicked) item. 

![Intent](https://user-images.githubusercontent.com/39749061/87497984-6854e700-c61c-11ea-8537-47eea0fd9e90.PNG)

**Intent to open Web browser**