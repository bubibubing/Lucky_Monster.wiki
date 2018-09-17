## Functional Requirements

# MAP STATUS UPDATES

System Requirements Specifications

# Functional Requirements

* 1\. Call centre must be able to provide data to the map system.
  * 1.1\. When a report on an incident is in, call centre must be able to enter caller&#39;s name, mobile number, incident&#39;s location (in full address with postal code and building unit number when the caller has knowledge of such information) and type of assistance requested (Emergency Ambulance, Rescue and Evacuation, Fire-FIghting, of Gas Leak Control) into the form provided by system.
  * 1.2\. After the incident report form is submitted by call centre, the system must save the information into the database and display an incident icon on the map UI.
* 2\. The map must display the appropriate information.
  * 2.1\. The map must be able to display incident&#39;s icon(s) on the map UI.
      * 2.1.1\. The incident icon must correspond to incident type.
      * 2.1.2\. Red cross sign for incident requiring Emergency Ambulance.
      * 2.1.3\. Emergency exit sign for incident requiring Rescue and Evacuation.
      * 2.1.4\. Fire sign for incident requiring Fire-fighting.
      * 2.1.5\. Biohazard sign for incident requiring Gas Leak Control
  * 2.2\. The map must be able to display current weather with temperature and humidity information.
  * 2.3\.The map must be able to display air PSI information classified by location.
  * 2.4.The map must be able to display road status information classified by location.
  * 2.5.The map must be able to display Dengue Cases information classified by Area
  * 2.6.The map must be able to display location of Emergency Shelters throughout Singapore.
    * 2.6.1\.The system must be able to display the direction from user&#39;s current location to the nearest Emergency Shelter location when required by user.
  * 2.7\. The map must be able to display location of Hospitals and Polyclinics throughout Singapore.
    * 2.7.1\. The system must be able to display the direction from user&#39;s current location to the nearest Hospitals and Polyclinics location when required by user.
  * 2.8\. The map must be able to display location of Government Agencies in charge of handling incidents.
3. Users must be able to filter what information they want to see on the map.
  1. 1.System must provide a list of information types (Every incidents in general, Emergency Ambulance incidents, Rescue and Evacuation incidents, Fire-fighting incidents, Gas Leak incidents, weather, PSI, road status, dengue cases, emergency shelters, hospitals and polyclinics, or government agencies).
  2. 2.User can choose up to 5 types of information that the user wish to be displayed by the system.
4. Users must be able to hover over an incident event and read a summary from a popup.
  1. 1.If user is using PC, user must be able to view an incident summary by hovering the mouse pointer on the incident icon on the map UI.
    1. 1.1.The incident summary must contain incident type, incident&#39;s exact location, and incident status.
  2. 2.If user is using mobile device, user must be able to view an incident summary by clicking once on the incident icon on the map UI.
    1. 2.1.The incident summary must contain incident type, incident&#39;s exact location, and incident status.
5. Users must be able to click on an event to see the full details of the event in a new window.
  1. 1.If user is using PC, user must be able to view an incident&#39;s full detail  by clicking to the incident icon on the map UI.
    1. 1.1.The incident&#39;s full detail must contain incident type, incident&#39;s exact location, incident status, agencies dispatched, and nearest hospitals and polyclinics. (or Emergency Shelters in case of nationwide disaster).
  2. 2.If user is using mobile device, user must be able to view an incident&#39;s full detail by clicking twice on the incident icon on the map UI.
    1. 2.1.The incident summary must contain incident type, incident&#39;s exact location, incident status, agencies dispatched, and nearest hospitals and polyclinics. (or Emergency Shelters in case of nationwide disaster).
6. PM must be able to login to the system and see related information that is not made public.
  1. 1.PM must be able to login to system.
  2. 2.PM must be able to see information not made public.
    1. 2.1.Non-public information are resources (police, army, firefighter) that can be deployed, including their location and resource quantities.
7. PM must be able to locate the agencies responding to a crisis
  1. 1.Locations of government and non-government agencies that handle a crisis should be displayed in the system
    1. 1.1.Government agencies are Ministry of Defence, Ministry of Finance, Ministry of Health, Ministry of Manpower, Ministry of the Environment and Water Resources, and Ministry of Transport
    2. 1.2.Non-government agencies are Crisis Relief Society, Mercy Relief, and Red Cross

# Non-Functional Requirements

**Reliability** :

1. The system must be available at all times.
2. Data and information displayed by the system should be up to date in real time with data and information from the database

**Performance:**

1. Full information on a particular incident must be displayed within 1 second when clicked by user.
2. User must receive an alert notification within 1 second after an incident nearby to user is recorded by user. (call-center&#39;s part?)

# Use Cases (Description &amp; Diagram)

TEXT HERE



# Analysis Models

TEXT HERE


***
