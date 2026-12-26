TalentBridge – Salesforce 30-Day Challenge

Project Overview :

TalentBridge is a fictional Hyderabad-based staffing agency. This project focuses on building a Recruitment Management Application using Salesforce.

Day 1 – Meet Your Client

Date: 12 December 2026

Tasks Completed :

- Logged in to Salesforce Developer Edition.
- Explored the Salesforce Sales App.
- Checked Company Information.
- Verified Organization Edition: Developer Edition.
- Explored Object Manager and Account Object.
- Set Time Zone to India Standard Time (Asia/Kolkata).
- Created the first client account: Nimbus Software.
- Created the second client account: Orbit Fintech.

What I Learned :

- Basic Salesforce navigation.
- Company Information and Organization Edition.
- Object Manager and Account Object.
- Creating client Accounts in Salesforce.
- Setting the Salesforce Time Zone.

Project Status :

Day 1 practical tasks completed.

________________________________

Day 2 - Job Openings

Date: 13 December 2026

Tasks Completed :

- Created a Custom Object: Job Opening.
- Created Client field using Lookup Relationship with Account.
- Created Status field using Picklist.
- Created Min Experience field using Number data type.
- Created three Job Opening records.
- Created Open Jobs List View with Status = Open filter.
- Added Job Title, Client, and Min Experience columns.
- Verified Job Openings under Nimbus Software Account's Related tab.

What I Learned :

- Creating Custom Objects in Salesforce.
- Lookup Relationships between objects.
- Creating Picklist and Number fields.
- Creating List Views and applying filters.
- Managing related records in Salesforce.

Project Status :

Day 2 practical tasks completed.

___________________________________________

## Day 3/30 – Candidates and Applications

**Challenge:** Build a Candidate and Job Application Management System using Salesforce.

### What I Built

- Created a custom **Candidate** object with Email, Phone, and Total Experience fields.
- Created an **Application** junction object to establish a Many-to-Many relationship between Candidates and Job Openings.
- Configured two **Master-Detail Relationships** connecting Application with Candidate and Job Opening.
- Created a **Stage Picklist** with Applied, Screening, Interview, Offered, Hired, and Rejected values.
- Created a **Roll-Up Summary Field (Applicant Count)** on Job Opening to automatically count applications.

### Candidates Created

- **Priya Sharma** – 3 Years of Experience
- **Arjun Reddy** – 1.5 Years of Experience
- **Sneha Rao** – 0 Years of Experience

### Applications Created

- Priya Sharma applied for Salesforce Developer.
- Arjun Reddy applied for QA Engineer.
- Sneha Rao applied for QA Engineer.

### Final Result

Successfully created the Candidate and Application objects and established a **Many-to-Many Relationship** using a Junction Object.

**Applicant Count Verification:**
- Salesforce Developer: 1 Applicant
- QA Engineer: 2 Applicants

### Key Learnings

- Custom Objects and Custom Fields
- Junction Objects
- Master-Detail Relationships
- Picklist Fields
- Roll-Up Summary Fields

**Status:** Day 3 Successfully Completed! ✅

_________________________________________________


## Day 4/30 – Validation Rules and Cross-Object Formula

**Challenge:** Improve the Candidate and Job Application Management System using Salesforce Validation Rules and Cross-Object Formula Fields.

### What I Built

- Created a **Validation Rule (Experience_Not_Negative)** on Candidate to prevent recruiters from entering negative years of experience.
- Created a **Validation Rule (Job_Must_Be_Open)** on Application to prevent new applications for jobs with Closed status.
- Created a **Cross-Object Formula Field (Meets Experience)** on Application to compare a candidate's total experience with the minimum experience required for a job.
- Configured the formula field with **Checkbox** return type to automatically display TRUE or FALSE.

### Validation Rules Created

- **Experience_Not_Negative:** Prevents users from entering negative experience values.
- **Job_Must_Be_Open:** Blocks new applications when the selected job's status is Closed.

### Formula Field Created

**Meets Experience**

Compared:
- Candidate's Total Experience
- Job Opening's Minimum Experience

Formula:

```sql
Candidate__r.Total_Experience__c >= Job_Opening__r.Min_Experience__c
```

### Key Learnings

- Validation Rules
- AND() Function
- ISNEW() Function
- ISPICKVAL() Function
- Cross-Object Formula Fields
- Checkbox Formula Fields

**Status:** Day 4 Successfully Completed! ✅


## Day 5 — User Management & Permission Sets

### What I Learned
Today, I learned how to manage users and control access using Profiles, Field-Level Security, and Permission Sets in Salesforce.

### Tasks Completed

**1. Created a Hiring Manager User**
- Created a new user named Hiring Manager.
- Assigned Salesforce License.
- Selected Standard User Profile.

**2. Configured Field-Level Security**
- Set the Application Stage field as Visible and Read-Only for Standard Users.

**3. Created Permission Set — TB Hiring Manager**
- Granted Read access to Job Opening, Candidate, and Application objects.
- Assigned the permission set to Hiring Manager.

**4. Created Permission Set — TB Recruiter**
- Granted Read, Create, and Edit access to all three objects.
- Granted Edit Access to the Application Stage field.
- Assigned it to Hiring Manager for testing.

**5. Tested User Permissions**
- Logged in as Hiring Manager.
- Verified that Stage was Read-Only.
- Assigned TB Recruiter and verified that Stage became Editable.
- Removed TB Recruiter after testing.

### Why Permission Sets?

Permission Sets make it easy to give extra permissions to users without creating multiple Profiles.

### Key Learning

I learned how to create users, manage permissions, and test different levels of access in Salesforce.

**Status: Day 5 Completed ✅**


## Day 6 — Interview Reminders with Flow

### What I Learned

Today, I learned how to automate interview follow-up reminders using Record-Triggered Flow in Salesforce without writing any code.

### Tasks Completed

**1. Created a Record-Triggered Flow**
- Created a new Record-Triggered Flow named Interview Reminder.
- Selected Application as the object.
- Configured the trigger to run when a record is created or updated.
- Set the entry condition: Stage Equals Interview.

**2. Configured Flow Conditions**
- Selected All Conditions Are Met (AND).
- Selected Only when a record is updated to meet the condition requirements.
- Optimized the Flow for Actions and Related Records.

**3. Created an Automatic Task**
- Added a Create Records element to create one Task.
- Set the Subject as Schedule interview.
- Linked the Task to the Application record using Record ID.
- Set the Priority to High.

**4. Assigned Task to the Job Opening Owner**
- Configured Assigned To ID using the related Job Opening's Owner ID.
- Learned how to access related record fields using $Record.

**5. Created a Due Date Formula**
- Created a Formula Resource named Interview_Due_Dates.
- Selected Date as the data type.
- Used the formula TODAY() + 2 to set the Task due date two days from today.

**6. Activated and Tested the Flow**
- Saved and activated the Interview Reminder Flow.
- Updated Priya Sharma's Application Stage to Interview.
- Verified that a Schedule interview Task was created automatically.
- Checked the Task Priority, Assigned To, and Due Date.

**7. Tested Duplicate Prevention**
- Saved the same Application again without making any changes.
- Verified that no second Task was created.

### Why Record-Triggered Flow?

Record-Triggered Flows automate actions when records are created or updated, reducing manual work and helping users avoid missing important follow-ups.

### Key Learning

I learned how to create Record-Triggered Flows, configure entry conditions, create Tasks automatically, use Formula Resources, access related record fields, and prevent duplicate task creation.

**Status: Day 6 Completed ✅**


## Day 7 — Apex Data Loading & Partial Save

### What I Learned
Today, I learned how to use Apex to insert multiple Candidate records in Salesforce, handle validation errors, and save valid records using partial DML operations.

### Tasks Completed

1. **Enabled Developer Console**
   - Enabled Developer Console from Salesforce Setup.
   - Opened Execute Anonymous Window.

2. **Executed Apex Code**
   - Created three Candidate records using Apex.
   - Tested the code with one invalid experience value.

3. **Identified the Error**
   - Kiran Kumar's negative experience value triggered the validation rule.
   - Understood why the normal insert operation failed for all records.

4. **Implemented Partial Save**
   - Used `Database.insert(people, false)`.
   - Successfully saved valid Candidate records.
   - Used `Database.SaveResult` to identify failed records.
   - Displayed error messages using `System.debug()`.

5. **Created Applications**
   - Created Applications for successfully inserted candidates.
   - Linked them to the Salesforce Developer Job Opening.

6. **Corrected Candidate Data**
   - Manually added Kiran Kumar with the correct experience value of 1 year.

### Why Partial Save?

Partial save allows Salesforce to save valid records even when some records fail validation. It helps prevent the entire data-loading operation from failing because of one bad record.

### Key Learning

Learned how to execute Apex code, handle DML errors, use Database.SaveResult, perform partial inserts, and create related Application records.

**Status: Day 7 Completed ✅**


## Day 8 — Lists, Sets and Maps: Find Duplicate Candidates

### What I Learned
Today, I learned how to use Apex Lists, Sets, and Maps to identify duplicate candidates based on their email addresses.

### Tasks Completed

1. **Created a Duplicate Candidate**
   - Created a duplicate candidate named Priya S.
   - Used Priya Sharma's email in uppercase.

2. **Created an Apex Class**
   - Created an Apex Class named `CandidateDuplicates`.
   - Used a Map to group candidates by email.

3. **Normalized Email Addresses**
   - Used `toLowerCase()` to make email comparison case-insensitive.
   - Used `trim()` to remove unnecessary spaces.

4. **Identified Duplicate Emails**
   - Created the `duplicateEmails()` method.
   - Used a Set to store unique duplicate email addresses.
   - Executed the code using Execute Anonymous.

5. **Verified and Cleaned Up Data**
   - Checked the Debug Log for duplicate email results.
   - Deleted the temporary duplicate candidate after testing.

### Why Lists, Sets and Maps?

- **List:** Stores multiple records in an ordered collection.
- **Set:** Stores unique values and prevents duplicates.
- **Map:** Stores data in key-value pairs, making it easier to group and access records.

### Key Learning

Learned how to use Apex collections, normalize email addresses, group candidate records, and identify duplicate emails using reusable Apex methods.

**Status: Day 8 Completed ✅**


# Day 9 — SOQL Queries and Relationships

## What I Learned
Today, I learned how to write SOQL queries using filters, relationship fields, subqueries, and aggregate functions in Salesforce.

## Tasks Completed

1. **SOQL Filters:** Used `WHERE` conditions to find Open Job Openings with zero applicants.
2. **Child-to-Parent Relationship:** Used `__r` to access related Candidate, Job Opening, and Client records from Application.
3. **Parent-to-Child Relationship:** Used a subquery to retrieve Applications related to each Job Opening.
4. **Aggregate Queries:** Used `COUNT()` and `GROUP BY` to count Applications based on their Stage.
5. **Bind Variables:** Used a variable in a SOQL query to find Candidates with experience greater than or equal to 2 years.

## Aggregate Query Output

My Salesforce org returned the following results:

- Applied: 4
- Interview: 1
- Hired: No records found

*The output depends on the records available in the Salesforce org.*

## Key Learning

Learned how SOQL relationships help retrieve data from related objects and how aggregate functions help summarize records efficiently.

**Day 9 Completed!**


# Day 10 — DML Operations

## What I Learned
Today, I learned how to use DML operations in Apex to insert, update, upsert, delete, and restore Salesforce records.

## Tasks Completed

- Enabled the **External ID** option on the Candidate Email field.
- Used **Upsert** to update the existing Rahul Verma record and create a new Meena Iyer record.
- Updated all Applied Applications related to QA Engineer to the Screening stage.
- Used **Delete** to remove Meena Iyer's Candidate record.
- Used **Undelete** to restore Meena's deleted record using Apex.
- Practiced using `ALL ROWS` to retrieve deleted records.
- Tested the duplicate External ID scenario by creating Priya S with the same email as Priya Sharma.

## Key Learning
Understood how DML operations help manage Salesforce records and how Upsert prevents duplicate records when matching with a unique External ID.

**Day 10 Completed!**



# Day 11 — Governor Limits & Bulkification

## What I Learned
Today, I learned about Salesforce Governor Limits and why writing bulk-safe Apex code is important.

## Tasks Completed

- Created 150 Candidate records and 150 related Application records using Apex.
- Practiced code that caused the error `Too many SOQL queries: 101`.
- Fixed the issue by using a relationship query instead of a SOQL query inside a loop.
- Checked SOQL usage using `Limits.getQueries()` and `Limits.getLimitQueries()`.
- Completed the bonus challenge using Set and Map to collect Candidate IDs and retrieve records efficiently.

## Key Learning
Learned how to avoid SOQL queries inside loops and write efficient, bulk-safe Apex code using relationship queries, Set, and Map.

**Day 11 Completed!**


# Day 12 — Apex Triggers & Handler Class


## What I Learned
Today, I learned how to use Apex Triggers and Handler Classes to automate business processes in Salesforce.

## Tasks Completed

- Created an Apex Handler Class named `ApplicationTriggerHandler`.
- Implemented logic to prevent duplicate Applications for the same Candidate and Job Opening.
- Created an Apex Trigger named `ApplicationTrigger` on Application.
- Used Before Insert to block duplicate Applications.
- Used After Update to automatically close a Job Opening when a Candidate's Application Stage changes to Hired.
- Tested duplicate Application prevention and automatic Job Opening closure successfully.

## Key Learning
Learned how to separate business logic into a Handler Class and use Apex Triggers to automate Salesforce processes.

## Bonus Challenge
- Triggers call handler methods to keep code clean, reusable, and maintainable.
- `oldMap` helps identify when an Application Stage changes to Hired.

**Day 12 Completed!**


# Day 13 — Apex Unit Testing

## What I Learned
Today, I learned how to write Apex Test Classes using test data, assertions, and bulk testing.

## Tasks Completed

- Created an Apex Test Class named `ApplicationTriggerTest`.
- Used `@TestSetup` to create test data (Account, Job Opening, Candidate, and Application).
- Tested duplicate Application prevention using `Assert.isFalse()` and `Assert.isTrue()`.
- Tested automatic Job Opening closure when an Application Stage changes to Hired.
- Created 200 Candidates and 200 Applications to test bulk processing.
- Used `Test.startTest()` and `Test.stopTest()` to test execution.
- Checked Apex Code Coverage for the Trigger and Handler Class.

## Bonus Challenge

- Changed `Hired` to `Offered` intentionally in the Handler Class.
- Verified that `hiringClosesTheJob` failed as expected.
- Restored the original code and successfully passed all three tests.

## Key Learning

Understood how Apex Unit Tests verify business logic, catch errors, and ensure triggers work correctly with bulk records.

**Day 13 Completed!**



## Day 14/30 — Bulkification: Fixing Governor Limit Errors

### What I Built
- Reproduced a Governor Limit error while updating 150 Applications to Hired.
- Identified SOQL queries and DML statements inside a loop.
- Fixed the `closeFilledJobs()` method using Set and List collections.
- Updated multiple Job Opening records with a single DML statement.
- Added a new test method `hiring150AtOnceClosesTheJob()` to test bulk updates.

### What I Learned
- Why SOQL queries and DML statements should not be placed inside loops.
- How to bulkify Apex trigger handler logic.
- How Set helps avoid duplicate Job Opening IDs.
- How to test bulk operations using 150 records.

### Problem & Solution
**Problem:** Updating 150 Applications to Hired caused the error `Too many SOQL queries: 101`.

**Solution:** Moved SOQL and DML operations outside the loop and used collections to process records in bulk.

### Test Results
- Total Tests Passed: 4
- Failures: 0
- ApplicationTrigger Coverage: 100%
- ApplicationTriggerHandler Coverage: 96%
- Bulk Test Job Status: Closed

### Bonus — Incident Note
- Incident: Bulk update of 150 Applications failed due to a Governor Limit error.
- Root Cause: SOQL and DML statements inside a loop.
- Prevention: Bulkified the trigger handler and added a 150-record unit test.

### Project Status
Day 14 practical tasks and bonus completed successfully.
















