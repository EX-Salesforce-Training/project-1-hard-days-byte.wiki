[Back To Custom Objects](https://github.com/EX-Salesforce-Training/project-1-hard-days-byte/wiki/Custom-Objects)
## API Name: Session__c
## Child List Name: Sessions

| Required Fields  |                 |                 |
|------------------|-----------------|-----------------|
|Label             |API Name         |Data Type        |
|Duration          |Duration__c      |Number           |
|Language          |Language__c      |Picklist         |
|Learner           |Learner __c      |MasterDetail     |
|Tutor Comments (?)|Tutor_Comments__c|LongTextArea     |
|Tutor             |Tutor__c         |MasterDetail     |
                                      

| Optional Fields        |                           |                     |
|------------------------|---------------------------|---------------------|
| Label                  | API Name                  | Data Type           |
| Date                   | Date__c                   | Date                |
| Time                   | Time__c                   | Time                |


| List Views       |                 |                 |
|------------------|-----------------|-----------------|
| Label            | API Name        | Filter Scope    |
| -------          | -----           | ------------    |

| Trigger Name     |                 |
|------------------|-----------------|
| --------------   |-----------      |
