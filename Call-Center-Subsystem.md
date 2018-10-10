## Architecture Diagram
![](https://github.com/bubibubing/Lucky_Monster/blob/master/AnalysisModel/Picture1.png)

## Subsystem Interface Design
### Database Access Object
Database access object will interact with the database and exchange the crisis report information. 

### CrisisReportNotification
This interface will be the *Subject* object implementing the **Observer design Pattern**. When the new crisis report created, this interface will notify the subscribed class (connected to both Map and Information dispatch subsystems). The system will call the *getCrisisReport* method to fetch the newly created crisis report. 

### 
