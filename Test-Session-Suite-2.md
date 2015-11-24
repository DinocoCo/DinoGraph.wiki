**Product Name**: The Librarian Sessions

**Team Members**: Anthony Donaldson, Ken Kobayashi, Justin Ohta

# Set Up Information #

1. Visit the github repository for the project: [Github](https://github.com/DinocoCo/DinoGraph).

2. Click on the button marked "Download zip" located in the bottom right corner of the repository page.

3. Unzip the file, 'DinoGraph-master.zip' downloaded int he previous step at a location of your choice. In the remainder of this test suite, the chosen location shall be referred to as ~.

# Tests #

**Test Case Number**: DNC-2-00

**Authors**: Anthony Donaldson, Ken Kobayashi, Justin Ohta

**Name**: "Initial Load-up"

**Purpose**: When successful, this test demonstrates that the user can view all of the data concerning the University of Portland and will be able to hover over a column to receive additional data. Basically this test will show the user what the initial start up of the webpage will look like.

**Precondition**: The computer is turned on and has an active connection to a network. The Google Chrome Browser is installed on the computer.

**Steps**: 

1. Open the file ~/public/index.html int the Google Chrome Browser. Or you may access our application by selecting the following link: [DinoCo Heroku link](http://dinoco.herokuapp.com/)

2. There should be five purple bars with five different majors labelled beneath them.

3. Take the time to hover over every bar and see if information concerning school name (in this case the University of Portland) and confidence levels appear, and see if if confidence levels seem consistent with the size of the bars. 

4. Take a look at the link:

[Photo for Test One](https://drive.google.com/a/up.edu/file/d/1YmGWel7-_996g2myvt6qsaQIFI6cQybIv2Is68ziV9eOVnnltssuDXz654GHfmbMDB64TYW-5ud4NL1g/view?usp=sharing)


**Postcondition**: The browser displays what is shown in the link. Hovering over the bars will present to user with additional data concerning the overall average confidence levels of the students in each grouping of majors.

________________________________________

**Test Case Number**: DNC-2-01

**Authors**: Anthony Donaldson, Ken Kobayashi, Justin Ohta

**Name**: "University Selection"

**Purpose**: When successful, this test will demonstrate that the user can choose different universities in order to view their confidence levels which are an average of all the grade levels and majors.

**Precondition**: The computer is turned on and has an active connection to a network. The Google Chrome Browser is installed on the computer.

**Steps**: 

1. Open the file ~/public/index.html int the Google Chrome Browser. Or you may access our application by selecting the following link: [DinoCo Heroku link](http://dinoco.herokuapp.com/)

2. Once the page loads up, select **All** for the **Year** and **Major** categories.

3. Once these categories are chosen, choose any of the selections from the **University** category (for this test the **All** selection will not be applicable). Only one bar should be presented, showing the average confidence level of all majors and grade levels.

4. If wanted to by the user, the user can select multiple schools by holding down the **Ctrl** key while selecting. This will allow the user to compare the overall confidence of different Universities at the same time. The number of bars shown will correspond to how many universities the user selects. Each bar will show the average confidence of all majors and grade levels.

**Postcondition**: The browser displays a number of bars, corresponding to the user's selection of Universities. Hovering over any of the bars will allow the user to see the average confidence of all majors and grade levels for the University that the bar corresponds with.

![](http://i.imgur.com/e9chZUI.jpg)