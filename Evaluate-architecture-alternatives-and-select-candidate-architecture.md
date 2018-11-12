## Candidate architecture
Client & Server Architecture

Connectors: Communicate through messages
## Reasons - Call Centre
In client&server architecture, many clients request and receives services from a centralized server. Client computers provide an interface which allows a computer user to request services of the server and to display the results that the server returns. Servers wait for requests from clients and then respond to them. In our subsystem, the other two subsystems and call center frontend act as clients, call center backend act as the server, which does the critical calculation and centralization of control. The following is the reasons that we choose this architecture.

1. Centralization of control
The dedicated server control access, resources, and integrity of the data. Hence a program or unauthorized client cannot damage the system. This centralization also facilitates the task of updating data or other resources

1. Scalability
The architecture allows the developer to increase the capacity of clients and servers separately. Any element can be increased (or enhanced) at any time, or you can add new nodes to the network (clients or servers).

1. Maintainability
Client and server act as different roles and have their own responsibility. Because of the independence between client and server, when the server is replaced, repaired upgraded or even moved, the customer(client) will be minimally affected by that change.

## Reasons - Information Dispatch
1. As the number of clients is not large, we implement decoupling and place most of the computation at the server side to achieve well modifiability. In this case, improving detailed functions can be done simply on the specified client or server side without modifying the other parts. 

1. In the CMS system, clients and server are always running concurrently and independently. Therefore, we choose client&server architecture as the candidate which allows the components to be executed in parallel. 

1. This architecture allows for easy maintenance of each subsystem.

   * Call center: Other staff are allowed to access this system, it is easy to add a group of clients with minimal modification on the server side.
   * Info dispatch: It is likely that some other social media will become popular in the future, so a subsystem where adding a new client component is easy to achieve is needed. 

1. In the information dispatching subsystem, whenever a crisis record is newly added or modified at either side, the server needs to generate a notification to inform the other subscribing components, which well fits the model of event-based implicit invocation system.


## Reasons - Map Update View
We choose the Client-Server model as the architecture of Map Status Update subsystem. The subsystem is by its nature a web application. The server serves the web pages for the client and fetch crisis-related information from the server and other information from external APIs. Our architecture model has following characteristics:


### Accessibility and Centralization
While rendering and non-critical data processing are done on the client side, server provides a centralized way for data storage and critical data processing. The capability of the server allows multiple concurrent access to the web application, a feature that must be supported by the nature of this application. The server is always on except for unexpected event, supporting access round the clock.


### Scalability
Multiple servers, each having its own processing capability, can be added to the system to distribute the workload in case of high volume of requests. The model also makes possible the upgrade of server to more powerful machines.


### A Model-View-Controller Model
Besides the advantages of a Client-Server model, the architecture is constructed according to Model-View-Controller. The model is the data received from map server and the markers which are made according to crisis reports from call centre and will be displayed on map. The view means the presentation of the model in some format. The controller receives user input and manipulates the data model objects. For example, when user wants to filter out some types of crisis and uncheck the checkbox, controller will remove the corresponding markers and the change will be reflected in the view. This model decouples the major components in our subsystem, achieving high cohesion and low coupling. This in turn allows efficient code reuse and makes maintenance easy.

