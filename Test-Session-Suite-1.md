

**Product Name**: `The Librarian Sessions`.

**Team Members**: Anthony Donaldson, Ken Kobayashi, Justin Ohta

# Set Up Information #

1. Visit the github repository for the project: [Github](https://github.com/DinocoCo/DinoGraph).

2. Click on the button marked "Download zip" located in the bottom right corner of the repository page.

3. Unzip the file, 'DinoGraph-master.zip' downloaded int he previous step at a location of your choice.  In the remainder of this test suite, the chosen location shall be referred to as ~.

# Tests #

**Test Case Number**: DNC-1-00.

**Authors**: Anthony Donaldson, Ken Kobayashi, Justin Ohta

**Name**: "Is the data there?"

**Purpose**: When successful, this test demonstrates that the user can reach the public data repository necessary for the visualization.

**Precondition**: The computer is turned on and has an active connection to a network. The Google Chrome Browser is installed on the computer.

**Steps**:

1. Open the Google Chrome Browser.
2. From the browser, visit: https://www.google.com/fusiontables/DataSource?docid=1XaesDw8HBPe2Uvx27FOlmzIzK94Fs6Ot6porY1u1#rows:id=1. The browser should display:


**Postcondition**: The browser displays the Google Fusion Table which stores the data that is being used for the product. There are 264 rows of data. 

****

**Test Case Number**: DNC-1-01.

**Authors**: Anthony Donaldson, Ken Kobayashi, Justin Ohta

**Name**: "Data Visualization"

**Purpose**: When successful, this test demonstrates that the user can view all of the data and will be able to hover over a column to receive additional data.

**Precondition**: The computer is turned on and has an active connection to a network. The Google Chrome Browser is installed on the computer.

**Steps**:

1. Open the file ~/public/index.html int the Google Chrome Browser. The following column chart should be displayed, summarizing all of the information presented in the Fusion Table.




2. Hovering over any of the columns allows the user to view a box which gives more details for what data is being presented in the column.

**Postcondition**: The browser displays basic general data from the Google Fusion Table. Affirm that hovering over a column will give advanced details about it. 