[Back To Custom Objects](https://github.com/EX-Salesforce-Training/project-1-hard-days-byte/wiki/Custom-Objects)
## API Name: Job_Application__c
## Child List Name: Job Applications

| Required Fields  |                 |                 |
|------------------|-----------------|-----------------|
| **Label**        | **API Name**    | **Data Type**   |
| Position         | Position__c     | MasterDetail    |
| Status           | Status__c       | Picklist        |



| Optional Fields        |                           |                     |
|------------------------|---------------------------|---------------------|
| **Label**              | **API Name**              | **Data Type**           |
| Candidate              | Candidate__c              | Lookup              |
| Name                   | Name__c                   | Formula             |

| List Views       |                 |                 |
|------------------|-----------------|-----------------|
| **Label**        | **API Name**    | **Filter Scope**    |
| All              | All             | Everything      |

| Trigger Name         |                       |
|----------------------|-----------------------|
| **Handler Method**   | **Short Description** |
