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

Correctness. During the requirement elicitation, we have confirmed that the main task this sub-system needs to complete is to display the crisis information. The design of architecture fulfills this objective by implementing the Model-View-Controller model. The data will be correctly displayed in the view component.  

Flexibility. The sub-system can be changed easily without rewriting the whole program. In the MVC model, view and model are decoupled, so if required, we can attach new views and change existing views without touching other parts of the system. Similarly, as view and controller are decoupled, we can change the way the view responds to user input without changing the presentation code.  

Maintainability. Thanks to the low coupling and high cohesion introduced by the Client-Server and Model-View-Controller model, the software can be easily maintained. For example, we fetch the data from APIs. Whenever there is a change in the API format, we only need to change the specific service where the GET request is sent out. The whole system will then function normally.  

Portability. The software is packaged by Angular CLI before deployment. The items inside the package folder can be hosted on any server with minimal tweaks, thus achieving high portability.  

Scalability. Multiple servers, each having its own processing capability, can be added to the system to distribute the workload in case of high volume of requests. The model also makes possible the upgrade of server to more powerful machines.
