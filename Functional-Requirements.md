## Functional Requirements

### MAP STATUS UPDATES

* 1\. Call centre must be able to provide data to the map system.
  * 1.1. When a report on an incident is in, call centre must be able to enter caller's name, mobile number, incident's location (in full address with postal code and building unit number when the caller has knowledge of such information) and type of assistance requested (Emergency Ambulance, Rescue and Evacuation, Fire-FIghting, of Gas Leak Control) into the form provided by system.
  * 1.2. After the incident report form is submitted by call centre, the system must save the information into the database and display an incident icon on the map UI.
* 2\. The map must display the appropriate information.
  * 2.1. The map must be able to display incident's icon(s) on the map UI.
    * 2.1.1.The incident icon must correspond to incident type.
    * 2.1.2.Red cross sign for incident requiring Emergency Ambulance.
    * 2.1.3.Emergency exit sign for incident requiring Rescue and Evacuation.
    * 2.1.4.Fire sign for incident requiring Fire-fighting.
    * 2.1.5.Biohazard sign for incident requiring Gas Leak Control
  * 2.2. The map must be able to display current weather with temperature and humidity information.
  * 2.3. The map must be able to display air PSI information classified by location.
  * 2.4. The map must be able to display road status information classified by location.
  * 2.5. The map must be able to display Dengue Cases information classified by Area
  * 2.6. The map must be able to display location of Emergency Shelters throughout Singapore.
    2.6.1. The system must be able to display the direction from user's current location to the nearest Emergency Shelter location when required by user.
  * 2.7. The map must be able to display location of Hospitals and Polyclinics throughout Singapore.
    2.7.1. The system must be able to display the direction from user's current location to the nearest Hospitals and Polyclinics location when required by user.
  * 2.8. The map must be able to display location of Government Agencies in charge of handling incidents.
* 3\. Users must be able to filter what information they want to see on the map.
  * 3.1. System must provide a list of information types (Every incidents in general, Emergency Ambulance incidents, Rescue and Evacuation incidents, Fire-fighting incidents, Gas Leak incidents, weather, PSI, road status, dengue cases, emergency shelters, hospitals and polyclinics, or government agencies).
  * 3.2. User can choose up to 5 types of information that the user wish to be displayed by the system.
* 4\. Users must be able to hover over an incident event and read a summary from a popup.
  * 4.1. If user is using PC, user must be able to view an incident summary by hovering the mouse pointer on the incident icon on the map UI.
    * 4.1.1. The incident summary must contain incident type, incident's exact location, and incident status.
  * 4.2. If user is using mobile device, user must be able to view an incident summary by clicking once on the incident icon on the map UI.
    * 4.2.1\. The incident summary must contain incident type, incident's exact location, and incident status.
* 5\. Users must be able to click on an event to see the full details of the event in a new window.
  * 5.1. If user is using PC, user must be able to view an incident's full detail  by clicking to the incident icon on the map UI.
    * 5.1.1. The incident's full detail must contain incident type, incident's exact location, incident status, agencies dispatched, and nearest hospitals and polyclinics. (or Emergency Shelters in case of nationwide disaster).
  * 5.2. If user is using mobile device, user must be able to view an incident's full detail by clicking twice on the incident icon on the map UI.
    * 5.2.1. The incident summary must contain incident type, incident's exact location, incident status, agencies dispatched, and nearest hospitals and polyclinics. (or Emergency Shelters in case of nationwide disaster).
* 6\. PM must be able to login to the system and see related information that is not made public.
  * 6.1. PM must be able to login to system.
  * 6.2. PM must be able to see information not made public.
    * 6.2.1. Non-public information are resources (police, army, firefighter) that can be deployed, including their location and resource quantities.
* 7\. PM must be able to locate the agencies responding to a crisis
  * 7.1. Locations of government and non-government agencies that handle a crisis should be displayed in the system
    * 7.1.1. Government agencies are Ministry of Defence, Ministry of Finance, Ministry of Health, Ministry of Manpower, Ministry of the Environment and Water Resources, and Ministry of Transport
    * 7.1.2. Non-government agencies are Crisis Relief Society, Mercy Relief, and Red Cross
### Call Center
* 8\. Call center operators must log in to the system
  * 8.1. Call center operators must use their real names as their usernames
  * 8.2. Call center operators must log in to the system using their user ID and password
  * 8.3. The length of password must be at least 8
  *8.4. The password can only consist of numbers and alphabets.
* 9\. Call center operators must enter the crisis information using the call center interface
  * 9.1.  Call center operators must enter the first name and the last name of the witness.
  * 9.2. Call center operators must enter the street name of the crisis. 
  * 9.3. Call center operators must enter the witness’s name and phone number
  * 9.4. Call center operators must select the crisis type from the drop down list. The drop-down list shall include the options of “Emergency”, “Rescue”, “Fire-Fighting”, "Gas leak"
  * 9.5. Call center operators must enter the crisis description including the number of people injured.
  * 9.6. Call center operators must select the type of assistance requested from the drop-down list. The drop-down list must include the options of "emergency ambulance", "rescue and evacuation", "fire-fighting" and "gas leak control"
  * 9.7. The system must match the crisis to responsible agencies according to the assistance required and send SMS to the corresponding agencies within 2 seconds.
    * 9.7.1. ‘Emergency ambulance’ is matched to ‘Emergency Ambulance’ department of Singapore Civil Defence Force (SCDF)
    * 9.7.2. ‘Rescue and evacuation’ is matched to ‘Rescue and Evacuation’ department of SCDF 
    * 9.7.3. ‘Fire-fighting’ is matched to ‘Fire-Fighting’ department of SCDF
    * 9.7.4. 'Gas leak control' is matched to ‘Gas Leak Control’ department of Singapore Power 
  * 9.8. After the incident report form is submitted by call center, the system must save the information into the database and display an incident icon on the map UI.
* 10\. Call center operators must be able to create new records and submit crisis records to the system
  * 10.1. The system must record the submission time of the record
  * 10.2. The system must assign a unique index to each record. The index must include 10 digits. The first 6 digits must be the postal code and the last 4 digits must start from 0001 and auto increase
  * 10.3. The crisis record must include the user id of operators 
  * 10.4. The system must generate a success message when adding task is complete.
* 11\. Call center operators must be able to view the crisis reports over the past three months
  * 11.1. The system must display 40 records on each page.
  * 11.2. The system must display one record per line. The system must display the type of the crisis, the recorded time, the name of witnesses, the street name and the postal code for each record.
  * 11.3. The system must be able to sort the crisis records based on the time the crisis was recorded. The most recent crisis records must be put at the front. 
  * 11.4. The call center operators must be able to add filters at the display page
    * 11.4.1. The call center operators must be able to add a filter based on the time when the crisis happens. The filter options must include “before two weeks”, “within two weeks”
    * 11.4.2. The call center operators must be able to add filters according to the location of crisis. The filter options must include “Central region”, “East Region”, “North Region”, “North-East Region” and “West Region”
    * 11.4.3. The call center operators must be able to add a filter on the status of the crisis reports. The filter options must include “handled” and “unhandled”
* 12\. The call center operators must be able to edit the crisis records
  * 12.1. The call center operators must be able to edit the name of witnesses, the street name, the postal code and the type of the crisis for each record
  * 12.2. The system must send crisis report SMS again to the emergency agencies after the edition is saved to database. 
    * 12.2.1. The SMS must point out what information is changed.
  * 12.3. The call center operators must be able to save the changes after the edition by clicking “Save” button
  * 12.4. The call center operators must be able to discard the changes after the edition by clicking “Discard” button
*13\. After emergency center deal with crisis, the emergency center must send a notification to call center via SMS
  * 13.1. The call center operators must edit status of crisis record, once they receive the SMS
* 14\. The admin users must be able to manage the call center operator accounts
  * 14.1. The admin user must login using admin accounts
  * 14.2. The admin users must be able to add a new user account
  * 14.3. The admin users must be able to delete a user account
  * 14.4. The admin users must be able to change the password of the user account
###Information Dispatching System
* 15\. Information dispatching system shall generate crisis status summary report and send it to Prime Minister’s office every 30 minutes through email.
  * 15.1. Information dispatching system shall be able to generate the status summary report according to the crisis records in the database automatically.
  * 15.2. The status summary report shall include all crisis records whose submission time or last-edited time is within 30 minutes.
  * 15.3. The status summary report shall include the type, exact location, number of injured people and status of each crisis.
  * 15.4. The status summary report shall also include the trend of a crisis if its record is updated more than once within 30 minutes.
  * 15.5. Trends of crisis must include the area which are experiencing more numbers of crisis than usual and which types of crisis are more prevalent 
* 16\. Information dispatching system shall publish crisis information on Facebook and Twitter with a frequency of 24 hours.
  * 16.1. The published information shall include latest locations of civil defense shelters and contact information of civil departments.
  * 16.2. Information dispatching system shall send SMS to relevant agencies whenever there is a crisis.
  * 16.3. The SMS message shall include the type, exact location, status of the crisis and type of assistance requested.