## Architecture Diagram
* **MVC architecture**
![](https://github.com/bubibubing/Lucky_Monster/blob/master/AnalysisModel/SubSystemMVC.png)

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

