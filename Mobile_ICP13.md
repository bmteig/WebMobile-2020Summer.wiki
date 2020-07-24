# Mobile ICP 13
## User Interface
When the user opens the app, they are first greeted with a "Hello!" by both the on-screen display (visually) as well as the TTS system (audibly).

![UIHello](https://user-images.githubusercontent.com/39749061/88356479-9083ca80-cd2d-11ea-95fc-d9eeb9a1f7ce.PNG)

**Home Screen**


After tapping on the microphone icon, they can ask a question to the assistant and it will attempt to answer. 

![UInameSpeak](https://user-images.githubusercontent.com/39749061/88356483-911c6100-cd2d-11ea-8c70-9756d6d6bfd6.PNG)
![UINameResult](https://user-images.githubusercontent.com/39749061/88356480-911c6100-cd2d-11ea-9ce9-4f01dfd30e5b.PNG)

**Telling the App a Name 　　　　　　　　　　　　　　　　　 Responding to the User**


If an answer cannot be determined, it displays an appropriate message. 

![UINoAnswer](https://user-images.githubusercontent.com/39749061/88356649-2881b400-cd2e-11ea-9e73-365fc3662cf7.PNG)

**Response to Unknown Query**


## Code
### Display
I first added a text view to display the responses of the app to the user. I also added some string values to be used for response generation. 

![ResponseTV](https://user-images.githubusercontent.com/39749061/88356474-8feb3400-cd2d-11ea-983e-e85cc1ac3938.PNG)


**Response Text View**


![StringsXML](https://user-images.githubusercontent.com/39749061/88356478-9083ca80-cd2d-11ea-894a-c766ca0a419d.PNG)


**String Values**


### Setup
In the MainActivity, I declare some SharedPreferences variables to be used to save the user's name for this app. That way, if the app has been used before, the previous can be used. If not, a default blank string is provided.

![PreferencesDeclare](https://user-images.githubusercontent.com/39749061/88356473-8feb3400-cd2d-11ea-8b66-259ce4bf40b2.PNG)

**Shared Preferences Declaration**

This blank value is assigned in the initial "setup" during OnCreate. Other string values (such as "response" for filling the response TextView and "time" for displaying the time to the user) are also declared here. Finally, the checkTTS() method is called to enable the speaker. 

![initialActions](https://user-images.githubusercontent.com/39749061/88356472-8f529d80-cd2d-11ea-9844-6375014f9498.PNG)

**Initial Setup**

After the checkTTS() passes, it declares a new Speaker object. I edited the OnInit method of the provided class to output the "Hello!" greeting to the user once the TTS engine is connected. If TTS is not available, it is downloaded before initializing the Speaker.

![SpeakResult](https://user-images.githubusercontent.com/39749061/88356476-8feb3400-cd2d-11ea-9d19-dd336c0d6d5d.PNG)

**Initializing the Speaker**


![SpeakerInit](https://user-images.githubusercontent.com/39749061/88356475-8feb3400-cd2d-11ea-9049-e6e7ec6e20bd.PNG)

**Speaker Greeting After Connecting**


### Parsing the Speech
Then, after a speech input from the user, the input is parsed to text using the speech recognizer intent. The highest confidence string is then used. If the first section of the string matches "my name", the app assumes that the user is giving a new name value and assigns it to the name variable. The preferences are also updated. Lastly, the getResponse method is called with a special key value. This is the same method that is called for all other queries and is explained further below. The response is then assigned to a string value ("response") that updates the response TextView.

![SpeechResult](https://user-images.githubusercontent.com/39749061/88356477-9083ca80-cd2d-11ea-8ed4-21094867e37e.PNG)

**Processing the Speech Input**

The getResponse method implements a switch statement to match the given string to several different hard-coded queries. After forming the response, it assigns it to a string to return (see above) and speaks the response to the user.

![getResponseEx](https://user-images.githubusercontent.com/39749061/88356468-8eba0700-cd2d-11ea-98e0-e484256aedda.PNG)

**Response - Example Query** (matching "hello")


As stated above, a special key value ("nameRetrieved") is passed to the function to handle the greeting of the user.

![getResponseGreet](https://user-images.githubusercontent.com/39749061/88356469-8f529d80-cd2d-11ea-8d32-7d3d26995887.PNG)

**Response - Greeting the User**

### Other

I also included a method to retrieve the current time to display/tell the user when prompted.

![getTime](https://user-images.githubusercontent.com/39749061/88356470-8f529d80-cd2d-11ea-96f8-b940df854c83.PNG)

**Method to Retrieve Current Time**


