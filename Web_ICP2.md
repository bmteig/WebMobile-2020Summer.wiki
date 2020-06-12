# Web ICP 2

## HTML Task
I created my HTML site about worship music (since I am a worship musician). As required, I used headers for the title information and paragraphs for the body text. I included an unordered list that lists some different worship bands and an ordered list that gives some key points to remember as a musician. I split the content into two divs, and used span classes on two of the paragraph elements (they did not change the style, but they were used). As a whole, the page also used at least four block elements (paragraphs and table rows) as well as at least four inline elements (anchor, span, em, strong). 

![index main](https://user-images.githubusercontent.com/39749061/84450743-b9854b80-ac16-11ea-9342-bfdb4cf46118.PNG)
**Main Information on Index Page**

The images of worship groups in the table towards the bottom of the page are clickable. Each one opens the actual image location in a new tab. I used iframes for the embedded music videos at the bottom of the page. These players have play, pause, fullscreen, and volume control. 

![Index Images](https://user-images.githubusercontent.com/39749061/84450817-eb96ad80-ac16-11ea-8573-3398a2cb9488.PNG)
**Images and Videos on Index page**

## CSS Task - Google
For the Google site task, I added images of the notification bell and my profile picture into the nav bar of the source code. I also added div beneath the search bar to hold images of my most recent sites. Each site image links to the correct page in a new tab when clicked on. 

![Nav bar](https://user-images.githubusercontent.com/39749061/84450981-5942d980-ac17-11ea-8751-2dc12231c334.PNG)

**Notification and Profile added to Nav Bar**


![Recent Sites](https://user-images.githubusercontent.com/39749061/84451099-a45cec80-ac17-11ea-982f-c6f2988dfc34.PNG)
**Images linked to sites**

I adjusted the CSS on the notification and profile images to set the image size, and then also adjusted their individual list elements to properly line them up in the top right with even spacing. For the recent sites, I wrapped them in a div  and used the Flexbox properties to align them. Though they are in generally the right location, I had some trouble adjusting the space between the sites themselves, so it is unfortunately not quite perfect.

![Flex](https://user-images.githubusercontent.com/39749061/84451193-f00f9600-ac17-11ea-9dae-4121a8dd39b3.PNG)
**Used flexbox to style recent sites. Had some trouble with the spacing between items.**

## CSS Task - Color Grid
For the color grid task, I used a basic nested div approach. The overall "grid" div was set to 250px x 250px and centered on the page. Each child div is assigned the same color class that defines the same size for each color block. I then used a span to give each color div is its own id. That way, each block is assigned its own color.

![ColorGrid](https://user-images.githubusercontent.com/39749061/84451250-29e09c80-ac18-11ea-8062-501c2b2b3428.PNG)

**Color Grid Page**

![Span](https://user-images.githubusercontent.com/39749061/84451298-4d0b4c00-ac18-11ea-909e-5c307cda5357.PNG)
**Used nested divs with same class but spanned id's**
