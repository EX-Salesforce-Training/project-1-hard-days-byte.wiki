# Lesson

## API NAME: Lesson__c
## Child List Name: Lessons

### Required Fields
| Name             | API Name        | Data Type       |
|------------------|-----------------|-----------------|
| Course           | Course__c       | MasterDetail(Course__c) |
| Group Tutoring   | Group_Tutoring__c | Checkbox      |

### Optional Fields
| Name             | API Name        | Data Type       |
|------------------|-----------------|-----------------|
| Capacity         | Capacity__c     | Number          |
| Completion Status | Completion_Status__c | Picklist  |
| Course Developer | Course_Developer__c | Lookup(Course_Developer__c) |
| Duration         | Duration__c     | Number          |
| Language(s)      | Language_s__c   | Picklist(Global) |
| Lesson Number    | Lesson_Number__c | Number          |
| Tutor            | Tutor__c        | Lookup(Tutor__c) |

### List Views
| Name             | API Name        | Filter Scope    |
|------------------|-----------------|-----------------|
| All              | All             | Everything      |