## Candidate architecture
Client & Server Architecture

Connectors: Communicate through messages
## Architecture evaluation - Call Centre
In client&server architecture, many clients request and receives services from a centralized server. Client computers provide an interface which allows a computer user to request services of the server and to display the results that the server returns. Servers wait for requests from clients and then respond to them. 
### Advantages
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
We choose the Client-Server model as the architecture of Map Status Update subsystem. The subsystem is by its nature a web application. The server serves the web pages for the client (user’s computer) and fetch crisis-related information from the server and other information from external APIs. The Client-Server model provides following benefits:


### Accessibility and Centralization
While rendering and non-critical data processing are done on the client side, server provides a centralized way for data storage and critical data processing. The capability of the server allows multiple concurrent access to the web application, a feature that must be supported by the nature of this application. The server is always on except for unexpected event, supporting access round the clock.


### Scalability
Multiple servers, each having its own processing capability, can be added to the system to distribute the workload in case of high volume of requests. The model also makes possible the upgrade of server to more powerful machines.


### Separation of Concerns
Besides the advantages of a Client-Server model, the architecture is constructed according to the principle of separation of concerns. The data service provides the data access for the whole application. The Information Layers initializes the crisis-related data and other information that we need to display. When the user wants to change the things displayed, it calls the filter to complete the task. Additionally, the selected crisis will be reflected in the Crisis Detail. The benefits of this includes simplification of development process and better maintainability. For example, if the external API changes, only the Data Service needs to be changed and other parts of the system remain the same.

