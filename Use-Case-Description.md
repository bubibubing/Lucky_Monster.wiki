# Use Case Description
-|-
----|----
Use Case ID: | 
Use Case Name: | Create new crisis records
Created By: | CAO LIU
Last Updated By: | 
Date Created: | 
Date Last Updated: | 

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
Exceptions: | EX1 The call center operator clicks submit button before completing all the required fields of the form<br>The system prompts an alert “Please enter all the fields in the form”<br>The system redirects the operator to the form editing page<br>Go to step 2
Includes: | -
Special Requirements: | -
Assumptions: | -
Notes and Issues: | -

### 2
-|-
----|----
Use Case ID: | 
Use Case Name: | List all crisis records
Created By: | CAO LIU
Last Updated By: | 
Date Created: | 
Date Last Updated: | 

-|-
----|----
Actors: | Call center operator
Description: | The system list all the crisis records in the order of the filter chosen by operator
the public
Preconditions: | The call center operator has logged in as a operator
Postconditions: | All the crisis records are displayed
Priority: | Low
Frequency of Use: | High
Normal Flow: | The call center operator clicks the button “List Crisis Record” on the page<br>The system fetches all the records<br>The system arranges the records based on the status (‘Handled’ or ‘Unhandled’) by default<br>The page displays the record list<br>The call center operator closes the page
Alternative Flows: | AF-S3<br>The call center operator select the time filters on the page<br>The system displays only the records within in the selected time span<br>Return to step 4<br>AF-S3<br>The call center operator search phone number on the page<br>The system displays the records submitted by this witness<br>Return to step 4<br>AF-S3<br>The call center operator select the status filter from the drop down list (“handled” “unhandled”)<br>The system displays only the records belonging to the status categories<br>Return to step 4
Exceptions: | EX1 No records are found<br>The system prompts an information “No records are found”<br>The system clear all the filters<br>Return to step 3 
Includes: | -
Special Requirements: | The system must display all the records within 0.3 second
Assumptions: | The system displays only three months data with less than 1000 crisis records
Notes and Issues: | -

## 3
-|-
----|----
Use Case ID: | 
Use Case Name: | Edit the crisis records
Created By: | CAO LIU
Last Updated By: | 
Date Created: | 
Date Last Updated: | 

-|-
----|----
Actors: | Call center operator
Description: | Call center operator shall edit the crisis records
Preconditions: | 1. The call center operator has logged into the system and go to view record page<br>2. The record has been created and stored in the system
Postconditions: | The system save the new edited records and update database
Priority: | Medium
Frequency of Use: | High
Normal Flow: | 1. The call center click on ‘edit’ button of on the view record page<br>2. The system prompt a page for editing the records<br>3. The call center operator edits the records<br>4. The call center operator clicks the save button<br>5. The system saves the changes, closes the prompt window and displays the records
Alternative Flows: | AF-S4<br>1. The call center operator clicks the bottom “Discard”<br>2. The call center operator closes the prompt window without saving the changes<br>3. Exit
Exceptions: | -
Includes: | -
Special Requirements: | -
Assumptions: | -
Notes and Issues: | -
