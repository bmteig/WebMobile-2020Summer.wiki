# Mobile ICP8
## User Interface
### Login Screen
The first screen that the user encounters is the login screen. There are two text fields that accept input from the user. Since the app is simple, the only login that passes validation is `username: Admin` and `password: UMKC1`. If any other information is given, or if the fields are blank, an alert lets the user know of the issue. This is handled by the _checkLogin_ function.

![LoginScreen](https://user-images.githubusercontent.com/39749061/86863685-5067eb00-c091-11ea-8c99-d87f8877597e.PNG)
![Invalid](https://user-images.githubusercontent.com/39749061/86863958-e7cd3e00-c091-11ea-8db1-5dbb1addcfbb.PNG)

**Login Screen　　　　　　　　　　　　　　　　　　　　Invalid Login Credentials**



Once the proper information is entered, the user is directed to the Home screen. 

### Home Screen
The Home screen consists of a Welcome message and two buttons. The first button directs users to the Image Generator (via the _toImage_ function) screen while the Logout button directs users (via the _goBack_ function) back to the original login screen.

![HomeScreen](https://user-images.githubusercontent.com/39749061/86863694-51008180-c091-11ea-8f95-8238431717f0.PNG)

**Home Screen**

### Image Generator
On the Image Generator screen, an Image View is initially set to a default image. Then, on each click of the random image button, a random image is selected from a list of four images in the drawable directory. This is conducted by the _generateImage_ function. 

![ImageGen1](https://user-images.githubusercontent.com/39749061/86863695-51991800-c091-11ea-871a-d0a4b4f1d737.PNG)
![ImageGen2](https://user-images.githubusercontent.com/39749061/86863697-51991800-c091-11ea-8d89-295fe1bb4044.PNG)

**Image Generator Screen - Initial　　　　　　　　　　　　　　　　　Image Generator Screen - After Button Click**

## Main Code
### Login
The _mainActivity_ of the app is the login implementation. The _checkLogin_ function retrieves the information from the user's input in the text fields and determines if it is valid or not. Valid is defined as both fields being nonempty and matching the proper admin credentials given above. If it is valid, the user is directed (via the _intent_ "signal") to the Home page. 

_Note: All redirects within the application are implemented using the _onClick_ method in the activity's XML file._

![LoginXML](https://user-images.githubusercontent.com/39749061/86863689-5067eb00-c091-11ea-99ed-274fc66aeafe.PNG)

**Login - Simple XML** - similar to most screens in app

　

![LoginValidation](https://user-images.githubusercontent.com/39749061/86863687-5067eb00-c091-11ea-92d5-3e531255f39c.PNG)

**Login Validation Function**

If the the login is not valid, an alert is shown to the user to let them of the fact. This alert is built using the _AlertBuilder_.

![AlertBuild](https://user-images.githubusercontent.com/39749061/86863692-51008180-c091-11ea-9dff-98e4194cc2cc.PNG)

**Alert Builder**

### Home
The home screen consists of two buttons. Each redirect the user to the appropriate page.

### Image Generator
The image generator function randomly selects an image from a list of images in the drawable directory. A random number is generated on each click and an image is set using that value as an index to the image array.

![imagegenerator](https://user-images.githubusercontent.com/39749061/86863682-4f36be00-c091-11ea-81af-aa32014b8cde.PNG)

**Image Generator Function**

### Button Definition
I also implemented a _roundbutton_ definition in the drawable directory to customize the look of the buttons. This was applied to the background of each button where the effect was desired.

![RoundButtin](https://user-images.githubusercontent.com/39749061/86863690-51008180-c091-11ea-850f-ba93c7e9016c.PNG)

**Round Button Definition**