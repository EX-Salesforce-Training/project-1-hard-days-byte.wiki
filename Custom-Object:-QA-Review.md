[Back To Custom Objects](https://github.com/EX-Salesforce-Training/project-1-hard-days-byte/wiki/Custom-Objects)
## API Name: QA_Review__c
## Child List Name: QA Reviews 

| Required Fields  |                 |                 |
|------------------|-----------------|-----------------|
|Label             | API Name        |Data Type        |
|Status            | Status__c       | Picklist        |
                                       ('New', 'Acknowledged', 'Closed')
                                        

| Optional Fields        |                           |                     |
|------------------------|---------------------------|---------------------|
| Label                  | API Name                  | Data Type           |
| Course Developer       | Course_Developer__c       | Lookup              |
| Course                 | Course__c                 | Lookup              |
| Language(s)            | Language_s__c             | Multi-SelectPicklist|
| Lesson                 | Lesson__c                 | Lookup              |
| Review Type            | Review_Type__c            | Picklist            |
| Reviewer               | Reviewer__c               | Lookup              |
|Review (?)              | Review__c                 | HTML            |


| List Views       |                 |                 |
|------------------|-----------------|-----------------|
| Label            | API Name        | Filter Scope    |
| All              | All             | Everything      |

| Trigger Name     |                 |
|------------------|-----------------|
| --------------   |-----------      |
