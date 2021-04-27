# Course

## API NAME: Course__c
## Child List Name: Courses

### Required Fields
| Name             | API Name        | Data Type       |
|------------------|-----------------|-----------------|
| Name             | API Name        | Data Type       |

### Optional Fields
| Name             | API Name        | Data Type       |
|------------------|-----------------|-----------------|
| Approval Status  | Approval_Status__c | Picklist     |
| Approved for Deletion  | Approved_for_Deletion__c | Checkbox |
| Course ID        | Course_ID__c    | AutoNumber      |
| Current Developer | Current_Developer__c | Lookup    |
| Dev Team Lead    | Dev_Team_Lead__c | Lookup         |
| Dev Team Member 1 | Dev_Team_Member_1__c | Lookup    |
| Dev Team Member 2 | Dev_Team_Member_2__c | Lookup    |
| Dev Team Member 3 | Dev_Team_Member_3__c | Lookup    |
| Development Team | Development_Team__c | Picklist    |
| End Date         | End_Date__c     | Date            |
| Language         | Language__c     | MultiselectPicklist |
| # of Lessons     | of_Lessons__c   | Summary         |
| Start Date       | Start_Date__c   | Date            |
| Status           | Status__c       | Picklist        |
| Synced to Frontend? | Synced_to_Frontend__c | Checkbox |
| Tutor            | Tutor__c        | Lookup          |

### List Views
| Name             | API Name        | Data Type       |
|------------------|-----------------|-----------------|
| All              | All             | Everything      |

### Triggers
| Name             | Short Description        |
|------------------|--------------------------|
| FlagQAReview     | Creates QA Review Task and assigns to QA Tester Queue upon course creation. |
| CreateProducts   | Creates a product record for each new Course created. [TODO: also delete] |
| CheckApproval    | Before delete, check that Approved_for_Deletion__c is checked. If not, prevent delete |
| SendMail         | Sends email to the head of Content Development to alert them to the new course. |

