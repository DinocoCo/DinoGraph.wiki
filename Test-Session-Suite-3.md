**Product Name**: The Librarian Sessions

**Team Members**: Anthony Donaldson, Ken Kobayashi, Justin Ohta

# Set Up Information #

1. Visit the github repository for the project: [Github](https://github.com/DinocoCo/DinoGraph). Alternatively, you can skip the next three steps and instead go directly to the application through Heroku at this link: [DinoCo Heroku Link](http://dinoco.herokuapp.com/)

2. Click on the button marked "Download zip" located in the bottom right corner of the repository page.

3. Unzip the file, 'DinoGraph-master.zip' downloaded int he previous step at a location of your choice. In the remainder of this test suite, the chosen location shall be referred to as ~.

4. Drag the index.html file located in public to you favorite browser window.

# Tests #

**Test Case Number**: DNC-3-00

**Authors**: Anthony Donaldson, Ken Kobayashi, Justin Ohta

**Name**: "Basic Search"

**Purpose**: When successful, the user should be able see the confidence level of Junior Engineering and Math students at Pacific Lutheran University.

**Precondition**: The computer is turned on and has an active connection to a network. The Google Chrome Browser is installed on the computer. The user should also have the application open on his or her favorite browser.

**Steps**: 

1. Under Year, select Junior. Under Major Under Major, select Engineering and Math. Under University, select Pacific Lutheran University. 

2. Press the Submit button below.

3. Once the Submit button is pressed, the image below should be presented. One black bar that has an orange outline. When you hover over the bar, an average confidence of 2.8 should be presented.

![](http://i.imgur.com/XxlqJTQ.png?1)


**Postcondition**: The browser displays what is shown in the image above. Hovering over the bar will present to user with additional data concerning the overall average confidence level of the students in the grouping.

________________________________________

**Test Case Number**: DNC-3-01

**Authors**: Anthony Donaldson, Ken Kobayashi, Justin Ohta

**Name**: "Multiple Majors"

**Purpose**: When successful, the user should be able to see three different major selected, looking at the individual confidence levels at Angelo State University.

**Steps**: 

1. Under Year select "All." Selecting this option will allow the user to see the overall grade confidence rather than individual grade levels. 
 
2. Under Major, select Life Sciences, Business and Engineering and Math. This can be done in two ways. The user can either first select Life Sciences, then, while holding shift press Engineering and Math. This should have selected all three option (using this technique, the user should be able to highlight everything in between). The other option for the user is to press on different majors while holding down the "Ctrl" button. By doing this, the user may select more than one option without highlighting majors in between.

3. Under University, select Angelo State University.

4. Hit Submit. 

5. Once the Submit button is pressed, the image below should be presented. Three blue bars that have a green, light blue, and orange outline. When you hover over the bar, the following averages should be 2.95, 2.5, and 3.25 respectively.

![](http://i.imgur.com/ayVCW9U.png)

**Postcondition**: The browser displays what is shown in the image above. Hovering over the bar will present to user with additional data concerning the overall average confidence level of the students in the grouping. Three different majors from Angelo State University should be present.