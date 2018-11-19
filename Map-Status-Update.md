## Architecture Diagram of Map Status Update Subsystem
![](https://raw.githubusercontent.com/bubibubing/Lucky_Monster/master/AnalysisModel/architecture.PNG)

## System Interface Design

### Client - Call Centre Server

The client communicates with Call Centre Server through HTTP to fetch the crisis information. The client requires following interface:

Name: Fetch list of crisis  
Method: GET  
Expected response: a JSON string which contains crisis id, name, location, time and a brief summary  
Description: The server requires this information to provide user with an overview of what is happening across Singapore.

Name: Fetch crisis type  
Method: GET  
Expected response: a JSON string which contains crisis type id and the type name  
Description: To be displayed on the detail page of a crisis and enable filtering of crises  

### Client - External API

Besides the crisis-related information, the client needs also weather, PSI, road condition and other information to assist decision making. The information is fetched from external API through HTTP. Documentations of these APIs are available at:  
https://data.gov.sg/developer
https://www.mytransport.sg/content/mytransport/home/dataMall/dynamic-data.html
https://leafletjs.com/reference-1.3.4.html

The base map is provided by openStreetMap, a free map service available on the Internet. List of base map options are available at:  
https://leaflet-extras.github.io/leaflet-providers/preview/

## Software Quality Attribute Analysis  
Availability. As the web application is served by the server, it is always available as long as there is no interruption in the server.  
Correctness. 