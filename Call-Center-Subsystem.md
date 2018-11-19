## Architecture Diagram

* **Client and Server Architecture**
![](https://github.com/bubibubing/Lucky_Monster/blob/master/AnalysisModel/Picture1.png)

* **Reasons**
In client&server architecture, many clients request and receives services from a centralized server. Client computers provide an interface which allows a computer user to request services of the server and to display the results that the server returns. Servers wait for requests from clients and then respond to them. In our subsystem, the other two subsystems and call center frontend act as clients, call center backend act as the server, which does the critical calculation and centralization of control. The following is the reasons that we choose this architecture.

* Quality Attributes
1. Centralization of control:
The dedicated server control access, resources, and integrity of the data. Hence a program or unauthorized client cannot damage the system. This centralization also facilitates the task of updating data or other resources

1. Scalability:
The architecture allows the developer to increase the capacity of clients and servers separately. Any element can be increased (or enhanced) at any time, or you can add new nodes to the network (clients or servers).

1. Maintainability:
Client and server act as different roles and have their own responsibility. Because of the independence between client and server, when the server is replaced, repaired upgraded or even moved, the customer(client) will be minimally affected by that change.

* **MVC architecture**
![](https://github.com/bubibubing/Lucky_Monster/blob/master/AnalysisModel/SubSystemMVC.png)

* **Reasons**


The MVC architecture design pattern separates the application into three components: Model (M), View (V) and Controller (C). The Model is a model or representation of the data. The model allows the system to pull data from the database and it also represents the data being transferred between the View and the Controller. The View components are used for all the UI logic of the application, including all the widgets that users interact with. The Controller controls the flow of information between the Model and the View. It acts as an interface between the Controller and View components to process all the business logic. 

The MVC architecture design pattern decouples the three major components which allow efficient code reuse and parallel development. Following are the reasons:

* Quality Attributes:
1. Faster development process: MVC supports rapid and parallel development. If an MVC model is used to develop any particular web application, then it is possible that one programmer can work on the view while the another can work on the controller to create business logic of the web application.
In call center subsystem, we use Django Framework and Rest API as backend and React as frontend. Hence, in our subsystem, backend and frontend are developed separately at the same time.


1. Reusability: Django Framework is used in backend development. Each Django app contains its own models, views ,and templates which are in high-cohesion. Changes inside one Django app has fewer effects on other Django apps, thus, Django apps are in loose-coupling. Django app can, therefore, be reused in other projects without much modification.

## Subsystem Interface Design
### Database Access Object
Database access object will interact with the database and exchange the crisis report information. 

**Public Methods**
```
List<CrisisReport> getCrisisReports(crisis_type, status) {}
```
This method will fetch the crisis reports from the database. The parameters *crisis_type* and *status* act like filters and by default are 'all'. 


```
List<Agent> getAgents(type) {}
```
This method will fetch a list of Agent class from the database. The Agent class contains the contact number of the agent. The parameter type acts as a filter. This method will be called by Information dispatch subsystem to fetch the agents to SMS to.

### CallCenterController
**Public Methods**
This interface will receive the information entered by the call center operators(users). The controller will pass the newly created crisis report to database and to CrisisReportNotification to inform the Map and Information dispatch subsystems.

```
void createCrisisReport(
    witness_first_name,
    witness_last_name,
    mobile_number,
    street_name,
    crisis_type,
    description,
    injured_people_num,
    status,
) {}
```
This method will be called when the call center operator wants to create a new crisis report. The method will store the crisis report to the database

### CrisisReportNotification
**Public Methods**
This interface will be the *Subject* object implementing the **Observer design Pattern**. When the new crisis report created, this interface will notify the subscribed class (connected to both Map and Information dispatch subsystems). The system will call the *getCrisisReport* method to fetch the newly created crisis report. 

```
void register_observer() {}
void notify_observer() {}

# Implement by observers
void notify() {}
```
The *notify* method will be implemented by the subscribers (Map and Information Dispatch subsystems). The method *register_observer()* will add an observer to the list. When a new crisis report is created, the *notify_observer()* method will notify all the subscribers.

