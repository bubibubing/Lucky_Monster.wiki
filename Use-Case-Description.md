# Use Case Description

## Crisis Display System

### UC-1.1
-|-
----|----
Use Case ID: | UC-1.1
Use Case Name: | View Event Summary
Created By: | 
Last Updated By: | 
Date Created: | 14/09/2018
Date Last Updated: | 14/09/2018

-|-
----|----
Actors: | Website visitor
Description: | View event summary from a device
Preconditions: | The visitor has network access
Postconditions: | The visitor sees the emergency events
Priority: | High
Frequency of Use: | High
Normal Flow: | <br>1. The visitor enters the website<br>2. The web application displays the visitor’s location (if available), reported events <br>3. together with relevant information (e.g. weather, road information)<br>4. The visitor moves the mouse onto the icon representing an event<br>5. The application gives the type of event, a brief summary of it and the agency responsible for it
Alternative Flows: | -
Exceptions: | -
Includes: | -
Special Requirements: | -
Assumptions: | -
Notes and Issues: | -

### UC-1.2
-|-
----|----
Use Case ID: | UC-1.2
Use Case Name: | Filter Element on the map
Created By: | 
Last Updated By: | 
Date Created: | 14/09/2018
Date Last Updated: | 14/09/2018

-|-
----|----
Actors: | Website visitor
Description: | Filter out the elements displayed on the map
Preconditions: | The visitor enters the website
Postconditions: | The visitor filters out the information he is interested in on the map
Priority: | High
Frequency of Use: | Medium
Normal Flow: | <br>1. The visitor moves the mouse over the dropdown button on top of map<br>2. The application displays a list of types of information<br>3. The visitor ticks the types of information he is interested in<br>4. The application only displays the information the visitor selects
Alternative Flows: | 
Exceptions: | -
Includes: | -
Special Requirements: | -
Assumptions: | -
Notes and Issues: | -

### UC-1.3
-|-
----|----
Use Case ID: | UC-1.3
Use Case Name: | View Event Details
Created By: | 
Last Updated By: | 
Date Created: | 14/09/2018
Date Last Updated: | 14/09/2018

-|-
----|----
Actors: | Website visitor
Description: | View the details of an event
Preconditions: | The visitor enters the website
Postconditions: | The visitor sees the details of an event
Priority: High
Frequency of Use: | Medium
Normal Flow: | 1. The visitor moves the mouse over an event to see the summary<br>2. The visitor clicks on the event on the map<br>3. The application opens a new window and displays the details of the event and the map which shows the visitor’s location, location of the event and related facilities
Alternative Flows: | 
Exceptions: | -
Includes: | -
Special Requirements: | -
Assumptions: | -
Notes and Issues: | -

### UC-1.4
-|-
----|----
Use Case ID: | UC-1.4
Use Case Name: | Get Direction 
Created By: | 
Last Updated By: | 
Date Created: | 14/09/2018
Date Last Updated: | 14/09/2018

-|-
----|----
Actors: | Website visitor
Description: | Get direction to a location
Preconditions: | The visitor enters the detail page of an event
Postconditions: | The visitor gets direction to a location (e.g. an emergency shelter, hospital)
Priority: Medium
Frequency of Use: | Low
Normal Flow: | <br>1. On the detail page, the map displays related facility locations<br>2. The visitor moves the mouse over these locations<br>3. The map displays the location, contact, availability of the facility together with a “Get Direction” button<br>4. The visitor clicks on the button<br>5. The application opens a new window and redirects to Google Maps and gives the direction
Alternative Flows: | 
Exceptions: | -
Includes: | -
Special Requirements: | -
Assumptions: | -
Notes and Issues: | -


## Call Center

### UC-2.1
-|-
----|----
Use Case ID: | UC-2.1
Use Case Name: | Create new crisis records
Created By: | CAO LIU
Last Updated By: | LIU FANGBING
Date Created: | 12/09/2018
Date Last Updated: | 12/09/2018

-|-
----|----
Actors: | Call center operator
Description: | Call center operator shall record crisis reports from the public
Preconditions: | The call center operator created a new crisis record in the database. 
Postconditions: | The call center operator created a new crisis record in the database.
Priority: | High
Frequency of Use: | High
Normal Flow: | 1. The call center operator click on ‘Create New Record’ button on Main page<br>2. The call center operator enters the witness’s name and the witness’s phone number<br>3. The call center operator fill in the crisis report form<br>4. The call center operator selects the type of assistance requested<br>5. The call center operator clicks the “Submit” button<br>6. The system records the submission time and the operator’s account<br>7. The system creates a new record in the database<br>8. The system prompts an information “Successfully submitted”
Alternative Flows: | -
Exceptions: | **EX1**<br>  1. The call center operator clicks submit button before completing all the required fields of the form<br>  2. The system prompts an alert “Please enter all the fields in the form”<br>  3. The system redirects the operator to the form editing page<br>  4. Go to step 2
Includes: | -
Special Requirements: | -
Assumptions: | -
Notes and Issues: | -

### UC-2.2
-|-
----|----
Use Case ID: | UC-2.2
Use Case Name: | View all crisis records
Created By: | CAO LIU
Last Updated By: | LIU FANGBING
Date Created: | 12/09/2018
Date Last Updated: | 12/09/2018

-|-
----|----
Actors: | Call center operator
Description: | The system lists all crisis records in the order of the filter chosen by operator
the public
Preconditions: | The call center operator has logged in as a operator
Postconditions: | All the crisis records are displayed
Priority: | Low
Frequency of Use: | High
Normal Flow: | 1. The call center operator clicks the button “List Crisis Record” on the page<br>2. The system fetches all the records<br>3. The system arranges the records based on the status (‘Handled’ or ‘Unhandled’) by default<br>4. The page displays the record list<br>5. The call center operator closes the page
Alternative Flows: | **AF-S3**<br>1. The call center operator select the time filters on the page<br>2. The system displays only the records within in the selected time span<br>3. Return to step 4<br>**AF-S3**<br>1. The call center operator search phone number on the page<br>2. The system displays the records submitted by this witness<br>3. Return to step 4<br>**AF-S3**<br>1. The call center operator select the status filter from the drop down list (“handled” “unhandled”)<br>2. The system displays only the records belonging to the status categories<br>3. Return to step 4
Exceptions: | **EX1** No records are found<br>1. The system prompts an information “No records are found”<br>2. The system clear all the filters<br>3. Return to step 3 
Includes: | -
Special Requirements: | The system must display all the records within 0.3 second
Assumptions: | The system displays only three months data with less than 1000 crisis records
Notes and Issues: | -

### UC-2.3
-|- 
----|----
Use Case ID: | UC-2.3
Use Case Name: | Edit crisis records
Created By: | CAO LIU
Last Updated By: | LIU FANGBING
Date Created: | 12/09/2018
Date Last Updated: | 12/09/2018

-|-
----|----
Actors: | Call center operator
Description: | Call center operator shall edit the crisis records
Preconditions: | 1. The call center operator has logged into the system and go to view record page<br>2. The record has been created and stored in the system
Postconditions: | The system save the new edited records and update database
Priority: | Medium
Frequency of Use: | High
Normal Flow: | 1. The call center click on ‘edit’ button of on the view record page<br>2. The system prompt a page for editing the records<br>3. The call center operator edits the records<br>4. The call center operator clicks the save button<br>5. The system saves the changes, closes the prompt window and displays the records
Alternative Flows: | **AF-S4**<br>1. The call center operator clicks the bottom “Discard”<br>2. The call center operator closes the prompt window without saving the changes<br>3. Exit
Exceptions: | -
Includes: | -
Special Requirements: | -
Assumptions: | -
Notes and Issues: | -

### UC-2.4
-|-
----|----
Use Case ID: | UC-2.4 
Use Case Name: | View crisis records
Created By: | CAO LIU
Last Updated By: | Liu Fangbing
Date Created: | 12/09/2018
Date Last Updated: | 12/09/2018

-|-
----|----
Actors: | Call center operator
Description: | Call center operator shall view all the information of a crisis record in one page
Preconditions: | 1. The call center operator has logged into the system and go to view record page<br>2. The record has been created and stored in the system
Postconditions: | The system show all the information of this record in one page
Priority: | Medium
Frequency of Use: | High
Normal Flow: | 1. The call center operator go to record list page<br>2. The call center operator click on ‘view’ button of a record<br>The system prompt a page and display all  relevant information of the record
Exceptions: | -
Includes: | -
Special Requirements: | -
Assumptions: | -
Notes and Issues: | -

### UC-2.5
-|-
----|----
Use Case ID: | UC-2.5
Use Case Name: | Manage call center operator accounts
Created By: | CAO LIU
Last Updated By: | Liu Fangbing
Date Created: | 12/09/2018
Date Last Updated: | 12/09/2018

-|-
----|----
Actors: | Admin user
Description: | The admin user can manage the call center operator accounts (create new accounts, delete accounts, change password)
Preconditions: | Admin users have logged in using admin accounts
Postconditions: | Admin users have either add new user accounts or delete user accounts
Priority: | Low
Frequency of Use: | Low
Normal Flow: | 1. Admin user enters the account setting pages<br>2. Admin user clicks edit accounts<br>3. Admin user clicks “Add a new user” button<br>4. Admin user sets the username and the password<br>5. Admin user click “Save the changes” button<br>6. System creates a new user in the system<br>7. Admin user closes the window and logs out
Alternative Flows: | **AF-S3**<br>1. Admin user clicks “Delete users” button<br>2. System prompts the window “Sure to delete the user?”<br>3. Admin user clicks “Yes”<br>4. System delete the user account
Exceptions: | -
Includes: | -
Special Requirements: | -
Assumptions: | -
Notes and Issues: | -

### UC-2.6
-|-
----|----
Use Case ID: | UC-2.6 
Use Case Name: | Dispatch Information via SMS
Created By: | CAO LIU
Last Updated By: | Liu Fangbing
Date Created: | 12/09/2018
Date Last Updated: | 12/09/2018

-|-
----|----
Actors: | Call center operators
Description: | Emergency agencies shall receive SMS when call center operators create new crisis record
Preconditions: | Admin users have logged in using admin accounts
Postconditions: | Emergency agencies receive SMS and take actions to help with crisis
Priority: | High
Frequency of Use: | High
Normal Flow: | 1. Call center operators creates a crisis report<br>2. The system fetches the contact number based on the types of assistance required listed in the crisis record<br>3. The call center operator confirms the emergency agencies to contact<br>4. The system send the SMS to the selected emergency agencies
Alternative Flows: | **AF-S2**<br>The call center operator add more emergency agencies to the contact list<br>Return Step 3
Exceptions: | -
Includes: | -
Special Requirements: | -
Assumptions: | -
Notes and Issues: | -

## Information Dispatch System

### UC-3.1

-|-
----|----
Use Case ID: | UC-3.1 
Use Case Name: | Receive Status Report
Created By: | 
Last Updated By: | 
Date Created: | 13/09/2018
Date Last Updated: | 13/09/2018

-|-
----|----
Actors: | Prime Minister Office
Description: | Prime Minister’s Office will receive crisis status summary report every 30 minutes
Preconditions: | 
Postconditions: | PM office receives a status summary report
Priority: | High
Frequency of Use: | High
Normal Flow: | 1. CMS generate crisis status report based on last 30 minutes’ crisis report which summarizing key indicators such as the number of crisis happened in last 30 minutes, types of the crisis, the current situation of the crisis, the location of the crisis.<br>2. Prime Minister Office will get the status report every 30 minutes through email.
Exceptions: | -
Includes: | -
Special Requirements: | -
Assumptions: | -
Notes and Issues: | -

### UC-3.2
-|-
----|----
Use Case ID: | UC-3.2
Use Case Name: | Information post on 
Created By: | 
Last Updated By: | 
Date Created: | 13/09/2018
Date Last Updated: | 13/09/2018

-|-
----|----
Actors: | Facebook User, Twitter User
Description: | Allow Facebook and Twitter Users to view useful information posted by Crisis Management System(CMS)
Preconditions: | Facebook User and Twitter User subscribed to the public account of CMS
Postconditions: | -
Priority: | High
Frequency of Use: | Medium
Normal Flow: | 1. The system post useful information on Facebook and Twitter once per day, involves Civil Defence shelters, neighborhood police station, dengue outbreak areas and location of clinics and hospitals.<br> 2. Facebook and Twitter users open the app and view CMS posts.
Exceptions: | -
Includes: | -
Special Requirements: | -
Assumptions: | -
Notes and Issues: | -

### UC-3.3

-|-
----|----
Use Case ID: | UC-3.3
Use Case Name: |Emergency Agencies shall receive CMS information
Created By: | 
Last Updated By: | 
Date Created: | 13/09/2018
Date Last Updated: | 13/09/2018

-|-
----|----
Actors: | Emergency Agencies
Description: | Sends SMS to Relevant Agencies
Preconditions: | 1. Call Centre operator has submitted the crisis report.<br>2. The mobile numbers of agencies have been stored in the system
Postconditions: | 1. The responsible agencies receive the information and send staff to handle the crisis.
Priority: | High
Frequency of Use: | Medium
Normal Flow: | 1. CMS retrieve the type of the crisis, which includes Emergency Ambulance, Rescue and Evacuation, Fire-Fighting and Gas Leak Control.<br>2. CMS matches the type of crisis to responsible agencies<br>3. CMS sends SMS to relevant agencies, which includes the name and mobile number of the crisis witness, the street name and postal code of location as well as the type of the crisis. 
Exceptions: | -
Includes: | -
Special Requirements: | -
Assumptions: | -
Notes and Issues: | -