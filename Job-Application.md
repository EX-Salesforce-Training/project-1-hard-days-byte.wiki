## API Name: Job_Application__c
## Child List Name: Job Applications

| Required Fields  |                 |                 |
|------------------|-----------------|-----------------|
| Name             | API Name        | Data Type       |
| Status           | Status__c       | Picklist        |

| Optional Fields        |                           |                     |
|------------------------|---------------------------|---------------------|
| Label                  | API Name                  | Data Type           |
| Candidate              | Candidate__c              | Lookup              |
| Name                   | Name__c                   | Formula             |
| Position               | Position__c               | MasterDetail        |


| List Views       |                 |                 |
|------------------|-----------------|-----------------|
| Label            | API Name        | Filter Scope    |
| All              | All             | Everything      |

| Trigger Name     |                 |
|------------------|-----------------|
| Handler Method   | Short desc      |
