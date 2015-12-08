**Product Name**: The Librarian Sessions

**Team Members**: Anthony Donaldson, Ken Kobayashi, Justin Ohta

# Set Up Information #

1. Visit the github repository for the project: [Github](https://github.com/DinocoCo/DinoGraph). Alternatively, you can skip the next three steps and instead go directly to the application through Heroku at this link: [DinoCo Heroku Link](http://dinoco.herokuapp.com/) (if using the Heroku link, disregard the following steps for the set up).

2. Click on the button marked "Download zip" located in the bottom right corner of the repository page.

3. Unzip the file, 'DinoGraph-master.zip' downloaded int he previous step at a location of your choice. In the remainder of this test suite, the chosen location shall be referred to as ~.

4. Drag the index.html file located in public to you favorite browser window, except Internet Explorer.

# Tests #

**Test Case Number**: DNC-3-00

**Authors**: Anthony Donaldson, Ken Kobayashi, Justin Ohta

**Name**: "Basic Search"

**Purpose**: When successful, the user should be able see the confidence level of Junior Engineering and Math students at Pacific Lutheran University.

**Precondition**: The computer is turned on and has an active connection to a network. The Google Chrome Browser is installed on the computer. The user should also have the application open on his or her favorite browser.

**Steps**: 

1. Under Year, select Junior. Under Major Under Major, select Engineering and Math. Under University, select Pacific Lutheran University. 

2. Press the "Submit" button below.

3. Once the "Submit" button is pressed, the image below should be presented. One black bar that has an orange outline. When you hover over the bar, an average confidence of 2.8 should be presented.

![](http://i.imgur.com/XxlqJTQ.png?1)


**Postcondition**: The browser displays what is shown in the image above. Hovering over the bar will present to user with additional data concerning the overall average confidence level of the students in the grouping.

________________________________________

**Test Case Number**: DNC-3-01

**Authors**: Anthony Donaldson, Ken Kobayashi, Justin Ohta

**Name**: "Multiple Majors"

**Purpose**: When successful, the user should be able to see three different major selected, looking at the individual confidence levels at Angelo State University.

**Steps**: 

1. Under Year select "All." Selecting this option will allow the user to see the overall grade confidence rather than individual grade levels. 
 
2. Under Major, select Life Sciences, Business and Engineering and Math. This can be done in two ways. The user can either first select Life Sciences, then, while holding "Shift" click Engineering and Math. This should have selected all three option (using this technique, the user should be able to highlight everything in between). The other option for the user is to click on different majors while holding down the "Ctrl" button. By doing this, the user may select more than one option without highlighting majors in between.

3. Under University, select Angelo State University.

4. Hit Submit. 

5. Once the Submit button is pressed, the image below should be presented. Three blue bars that have a green, light blue, and orange outline. When you hover over the bar, the following averages should be 2.95, 2.5, and 3.25 respectively.

![](http://i.imgur.com/RCASYLJ.png?1)

**Postcondition**: The browser displays what is shown in the image above. Hovering over the bar will present to user with additional data concerning the overall average confidence level of the students in the grouping. Three different majors from Angelo State University should be present.

________________________________________

**Test Case Number**: DNC-3-02

**Authors**: Anthony Donaldson, Ken Kobayashi, Justin Ohta

**Name**: "Multiple Majors and Schools"

**Purpose**: When successful, the user should be able to see four different major selected, looking at the individual confidence levels at Angelo State University, University of Portland and Trine University.

**Steps**: 

1. Under Year select "All." Selecting this option will allow the user to see the overall grade confidence rather than individual grade levels. 
 
2. Under Major, select Life Sciences, Business, Engineering and Math and Vocational. The user will click the different majors while holding down the "Ctrl" button. By doing this, the user may select more than one option without highlighting majors in between.

3. Under University, select Angelo State University, University of Portland and Trine University. The user will hold down the "Ctrl" button while selecting in order to select multiple universities that are apart from each other.

4. Hit Submit. 

5. Once the Submit button is pressed, the image below should be presented. Three blue bars, four darker blue bars and four purple bars. Each will have a different colored outline corresponding to the major (green: Life Science, blue: Business, orange: Engineering and Math, black: Vocational). When you hover over the bar, the following averages should be 2.95, 2.84, 2.81, 2.5, 2.64, 2.98, 3.25, 2.97, 2.33, 2.92 and 2.97 respectively.

![](http://i.imgur.com/RGH3pCH.png?1)

**Postcondition**: The browser displays what is shown in the image above. Hovering over the bar will present to user with additional data concerning the overall average confidence levels of the students in the groupings. Four different majors from three different schools will be displayed. You may notice that there are only three majors displayed for Angelo State, this is because they do not have any Vocational students that have participated in the survey, unlike the University of Portland and Trine University.