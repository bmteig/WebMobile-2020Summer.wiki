# Web ICP 3
## Responsive Web Design
### General Layout
In creating this project profile page, I first updated my name and designation (as a student) and added my profile picture in the opposite corner. I used the sample "main" image but then updated each of the project images to reflect my project topics. I also updated the project titles to describe the projects more easily. The links also go directly to the proper GitHub project.


**Top of RWD Page**
![RWD1](https://user-images.githubusercontent.com/39749061/84844008-039f7000-b00f-11ea-8833-0bd719f43d1b.PNG)

**Bottom of RWD Page**

![RWD2](https://user-images.githubusercontent.com/39749061/84844012-04380680-b00f-11ea-82f0-6263249d4e37.PNG)

### Responsiveness
I was also sure to make the web page responsive by using Bootstrap. Below are some images of the "middle/tablet" size response as well the "small/phone view." The middle size is about the same as the normal page, but the heading looks a little different. The phone size was quite different and much more "slim" with items stacked on each other.

**Middle Size Response**

![RWD_M](https://user-images.githubusercontent.com/39749061/84844013-04d09d00-b00f-11ea-82d2-39dd1449109f.PNG)

**Top of Phone Size Response**

![RWD_P](https://user-images.githubusercontent.com/39749061/84844015-04d09d00-b00f-11ea-8417-d63dfa20c159.PNG)

**Bottom of Phone Size Response**

![RWD_P2](https://user-images.githubusercontent.com/39749061/84844016-05693380-b00f-11ea-9993-0635d75b3be5.PNG)

### Code
#### HTML
For the general setup, I used Bootstrap classes such as row and column. I used the "md" type classes. I also included special ID's and classes for items that I needed to have some more control over (such as the main image in the middle of the page). I also used a Google Font link for the Lato font that looked similar to the TODO one. I linked my own custom CSS file beneath the Bootstrap one to accomplish this. 

**HTML Beginning - used special links and classes for later CSS use**
![RWSHTML1](https://user-images.githubusercontent.com/39749061/84845092-77427c80-b011-11ea-8b64-245c456918d7.PNG)

**HTML End - some more special classes and ID's**
![RWSHTML2](https://user-images.githubusercontent.com/39749061/84845093-77427c80-b011-11ea-88cc-66e88fa00a36.PNG)

#### CSS
The custom styling allowed to better adjust the web page. I added the Google Lato font, the proper colors and font sizing, and adjusted different image and text sizes using special classes as needed. 

**CSS - Google Font, intro (top bar) styling**
![RWSCSS1](https://user-images.githubusercontent.com/39749061/84845095-77db1300-b011-11ea-8da1-8e6cc78987e8.PNG)

**CSS - designation, project image, and project title/description classes**
![RWSCSS2](https://user-images.githubusercontent.com/39749061/84845088-76a9e600-b011-11ea-982f-642a15ee0173.PNG)

**CSS - adjusting other images, links, and the main image separately**
![RWSCSS3](https://user-images.githubusercontent.com/39749061/84845091-77427c80-b011-11ea-883e-18ac90a310bf.PNG)

## Rock-Paper-Scissors Game
### User View
For the JavaScript portion of the ICP, I created a simple web page to interact with the JS script/function that plays the Rock-Paper-Scissors game with the user. The main page is just a prompt and the game image. Then, after clicking the section of the image that contains the user's choice, a message pops up to let them know if they won, lost, or tied. Some examples are below.

**Game Interface**

![JS1](https://user-images.githubusercontent.com/39749061/84845551-7cec9200-b012-11ea-81fb-5a88aeb72d77.PNG)

**Win the Game**

![JSWin](https://user-images.githubusercontent.com/39749061/84845558-7d852880-b012-11ea-9d5d-8d368872329c.PNG)

**Lose the Game**

![JS Lost](https://user-images.githubusercontent.com/39749061/84845550-7cec9200-b012-11ea-83d4-8f107652039f.PNG)

**Tie the Game**

![JSTie](https://user-images.githubusercontent.com/39749061/84845557-7d852880-b012-11ea-907f-37b664f3c5f4.PNG)

### Code
#### HTML
The basic HTML code contains headings and paragraph elements for the prompt and titles. It then uses an image map to separate the image into its distinct parts (each sub-image of rock, paper, and scissors). When a section is clicked, it calls the game function with the respective parameter (i.e. "Rock"). 

**HTML Interface and Image Map**

![JSMap](https://user-images.githubusercontent.com/39749061/84845555-7d852880-b012-11ea-8fc9-d9c06524631a.PNG)

#### JavaScript
The JS code is just a function that takes in the user input. It then generates a pseudo-random number between one and zero that is then assigned to the computer's "choice" based on where it falls in the distribution. The code then processes if the choice matches the computer choice (a tie), if it beats the computer choice (win), or if it is beaten by the computer choice (lose). An appropriate message is then output to the user.

**Control flow of JS**
![JSControl](https://user-images.githubusercontent.com/39749061/84845552-7cec9200-b012-11ea-852a-3f2fb952299b.PNG)

