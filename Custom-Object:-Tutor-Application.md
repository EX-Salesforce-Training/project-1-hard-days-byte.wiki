## API NAME: Tutor_Application__c
## Child List Name: Tutor Application

| Required Fields  |                 |                 |
|------------------|-----------------|-----------------|
| **Label**        | **API Name**    | **Data Type**   |
| Date Opened      | Date_Opened__c  | Date            |
| Learner Since    | Learner_Since__c| Date            |
| Qualifications   | Qualifications__c| TextArea       |
| Status           | Status__c       | Picklist        |
| Learner Account  | Learner_Account__c| MasterDetail  |

| Optional Fields  |                 |                 |
|------------------|-----------------|-----------------|
| **Label**        | **API Name**    | **Data Type**   |
| Date Closed      | Date_Closed__c  | Date            |
| Language(s)      | Language_s__c   | Multi-Select Picklist|


| List Views       |                 |                 |
|------------------|-----------------|-----------------|
| Name             | API Name        | Type of List    |
| All              | All             | Everything      |

| Trigger Name     |                 |
|------------------|-----------------|
| Tutor Application Handler   | FlagAppReview      |

