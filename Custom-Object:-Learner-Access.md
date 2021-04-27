# Learner Access

## API NAME: Learner_Access__c
## Child List Name: 

### Required Fields
| Name             | API Name        | Data Type       |
|------------------|-----------------|-----------------|
| Access Since     | Access_Since__c | Date            |
| Course           | Course__c       | MasterDetail(Course__c) |
| Account          | Account__c      | MasterDetail(Account) |

### Optional Fields
| Name             | API Name        | Data Type       |
|------------------|-----------------|-----------------|
| Order            | Order__c        | Lookup(Order)   |
