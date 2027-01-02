# sf30-talentbridge
Salesforce 30-Day Challenge – TalentBridge Recruitment Management System
# Salesforce 30-Day Challenge – TalentBridge

## Day 1 – Meet Your Client

### Tasks Completed
- Created a Salesforce Developer Org.
- Explored the Sales application.
- Checked Organization Edition.
- Explored Account Object in Object Manager.
- Created two client Accounts:
  - Nimbus Software
  - Orbit Fintech
- Configured India Standard Time.

### What I Learned
I learned that an Account in Salesforce represents a company or organization. In the TalentBridge project, Accounts represent client companies.

### Next Day
Day 2 – Continue building the TalentBridge Recruitment Management Application.


## Day 2/30 — Job Openings

**Salesforce 30-Day Challenge | PermiesIntelli**

## Day 3/30 — Candidates and Applications

### Objective
Built a Candidate object and an Application junction object to manage the many-to-many relationship between candidates and job openings in Salesforce.

### What I Built
- Created a custom **Candidate** object with Email, Phone, and Total Experience fields.
- Created a custom **Application** object with Auto Number (APP-{0000}) as its record name.
- Established two Master-Detail relationships between Application, Job Opening, and Candidate.
- Added a Stage picklist with Applied, Screening, Interview, Offered, Hired, and Rejected.
- Created an **Applicant Count** Roll-Up Summary field on Job Opening to count related applications.

### Sample Records Created
- Priya Sharma — 3 years — Salesforce Developer.
- Arjun Reddy — 1.5 years — QA Engineer.
- Sneha Rao — 0 years — QA Engineer.

### Key Learning
- A junction object connects two objects through two Master-Detail relationships.
- Roll-Up Summary fields calculate values from related child records.
- A standard Roll-Up Summary field requires a Master-Detail relationship, not a Lookup relationship.

### Bonus Challenge
Could not create a native Roll-Up Summary field on Account to count Job Openings because Job Opening has a Lookup relationship with Account.

### Expected Result
- Salesforce Developer — 1 Applicant.
- QA Engineer — 2 Applicants.

**Status:** Day 3 learning and implementation.

### Today's Work
- Created a custom object: Job Opening (`Job_Opening__c`).
- Added Client, Status, and Min Experience fields.
- Created a Lookup Relationship between Job Opening and Account.
- Added three sample job records.
- Created an Open Jobs list view to display only open positions.

### Key Concepts Learned
Custom Objects, Custom Fields, Lookup Relationships, Picklists, Number Fields, and List Views.

### Key Learning
Learned how Salesforce helps businesses organize job openings, connect client accounts, and track job statuses in one centralized place.

### Next Step
Day 3 — Continuing my Salesforce development journey.

**Challenge:** PermiesIntelli  
**Hashtag:** #PermiesIntelliSF30
## Day 3/30 — Candidates and Applications

### Objective
Built a Candidate object and an Application junction object to manage the many-to-many relationship between candidates and job openings in Salesforce.

### What I Built
- Created a custom **Candidate** object with Email, Phone, and Total Experience fields.
- Created a custom **Application** object with Auto Number (APP-{0000}) as its record name.
- Established two Master-Detail relationships between Application, Job Opening, and Candidate.
- Added a Stage picklist with Applied, Screening, Interview, Offered, Hired, and Rejected.
- Created an **Applicant Count** Roll-Up Summary field on Job Opening to count related applications.

### Sample Records Created
- Priya Sharma — 3 years — Salesforce Developer.
- Arjun Reddy — 1.5 years — QA Engineer.
- Sneha Rao — 0 years — QA Engineer.

### Key Learning
- A junction object connects two objects through two Master-Detail relationships.
- Roll-Up Summary fields calculate values from related child records.
- A standard Roll-Up Summary field requires a Master-Detail relationship, not a Lookup relationship.

### Bonus Challenge
Could not create a native Roll-Up Summary field on Account to count Job Openings because Job Opening has a Lookup relationship with Account.

### Expected Result
- Salesforce Developer — 1 Applicant.
- QA Engineer — 2 Applicants.

**Status:** Day 3 learning and implementation.
### Next Step
Day 4 — Continuing my Salesforce development journey.

## Day 4/30 – Rules That Protect the Data

### What I learned and built

Today I worked on Salesforce Validation Rules and Formula Fields.

**1. Experience_Not_Negative**
- Created a validation rule on the Candidate object.
- Prevented users from entering negative total experience.
- Error message: "Experience cannot be negative."

**2. Job_Must_Be_Open**
- Created a validation rule on the Application object.
- Prevented new applications for closed job openings.
- Used `AND()`, `ISNEW()` and `ISPICKVAL()` functions.

**3. Meets Experience**
- Created a Formula Field with Checkbox return type.
- Compared the candidate's total experience with the job's minimum experience.
- Automatically displays TRUE or FALSE.

### Key Learning
- Validation Rules help maintain data quality.
- Formula Fields calculate values automatically.
- Salesforce formulas can reference related records using relationship fields.

### Next
Day 5 – Continuing the TalentBridge Salesforce project.


### Day 5/30 — Hiring Manager Permissions

Objective: Control what Hiring Managers and Recruiters can access in Salesforce.

What I implemented:
- Created a Hiring Manager user with the Standard User profile.
- Created the `TB Hiring Manager` permission set with Read access to Job Opening, Candidate, and Application.
- Configured Application Stage as Read-Only for Hiring Managers.
- Created the `TB Recruiter` permission set with Read, Create, and Edit access to all three objects.
- Granted Edit Access to the Application Stage field for Recruiters.
- Assigned both permission sets to the same user and tested the access differences.

Key Learning:
Permission Sets allow administrators to extend user permissions without creating multiple profiles. Field-Level Security helps control access to individual fields.

Testing: Verified Hiring Manager and Recruiter access by logging in as the test user.

Status: Day 5 Completed.

### Day 6 — Interview Reminder Flow

PermiesIntelli Salesforce 30-Day Challenge

What I worked on:
- Created a Record-Triggered Flow on the Application object.
- Configured the flow to trigger when an Application moves to the Interview stage.
- Used Create Records to create an interview reminder Task.
- Configured Task Subject, Priority, Assigned To, Related To, and Due Date.
- Created a Date Formula Resource using `TODAY() + 2`.

Key Learning:
Learned how Salesforce Record-Triggered Flows automate follow-up tasks based on changes in record values.

Next: Day 7 


## Day 7 — Apex Developer Console & Partial Save

### Today's Learning

Today, I explored Salesforce Apex using the Developer Console and learned how to insert multiple records, handle errors, and create related records programmatically.

### What I Implemented

- Enabled and accessed Salesforce Developer Console.
- Executed Anonymous Apex code to insert multiple Candidate records.
- Tested bulk insertion using the `insert` DML statement.
- Identified a validation error caused by negative experience for Kiran Kumar.
- Understood the all-or-none behavior of standard DML operations.
- Used `Database.insert(people, false)` to implement partial success.
- Used `Database.SaveResult` to identify successful and failed records.
- Displayed error messages using `System.debug()`.
- Automatically created Application records for successfully inserted candidates.
- Manually added Kiran Kumar with the corrected experience of 1 year.
- Linked Kiran's Application to the Salesforce Developer Job Opening.

### Key Apex Concepts Learned

| Concept | Purpose |
|---|---|
| List | Stores multiple records |
| DML Insert | Inserts records into Salesforce |
| Database.insert() | Supports partial record insertion |
| SaveResult | Checks insertion success or failure |
| System.debug() | Displays messages in Debug Logs |
| SOQL | Retrieves records from Salesforce |
| For Loop | Iterates through records |
| Validation Rules | Prevents invalid data |

### Challenge / Error Faced

The initial insert operation failed because Kiran Kumar's experience was entered as -1, violating the Experience_Not_Negative validation rule.

### Solution

Replaced the standard `insert` operation with `Database.insert(people, false)` to allow valid records to be saved while reporting errors for invalid records. Then created Applications for successfully inserted candidates.

### Final Result

- Rahul Verma — Candidate inserted successfully.
- Anita Das — Candidate inserted successfully.
- Kiran Kumar — Added manually with 1 year of experience.
- 2 Applications created through Apex.
- 1 Application created manually for Kiran Kumar.
- Salesforce Developer Applicant Count verified as 3.

### Key Learning

Learned how to perform bulk DML operations, handle partial failures, debug Apex code, and create related Salesforce records programmatically.

**Next:** Day 8 — Continuing the Salesforce Developer Journey.

#PermiesIntelli #PermiesIntelliSF30 #Salesforce #Apex #DeveloperConsole


### Day 8 – Apex Duplicate Detection

**Today's Learning:**
- Created a duplicate Candidate record (Priya S) using Priya Sharma's email in uppercase.
- Created an Apex class named `CandidateDuplicates`.
- Implemented the `byEmail()` method to group Candidate records by email address.
- Implemented the `duplicateEmails()` method to identify duplicate email addresses.
- Used `toLowerCase()` and `trim()` to normalize email addresses before comparison.
- Used `Map<String, List<Candidate__c>>` to group records and `Set<String>` to store unique duplicate emails.
- Executed Anonymous Apex to test the duplicate detection logic.
- Deleted the temporary duplicate Candidate record after successful testing.

**Key Takeaways:**
Learned how to use Apex Collections (Map, List, and Set) and implement case-insensitive duplicate email detection.

**Challenge:** PermiesIntelli Salesforce 30-Day Challenge  
**Project:** TalentBridge


## Day 9 – SOQL Relationship Queries & Aggregate Functions

### Topics Covered
- Practiced child-to-parent SOQL relationship queries using `__r`.
- Retrieved related Account details using `Account__r.Name`.
- Queried Applications with related Candidate, Job Opening, and Account information.
- Practiced parent-to-child relationship queries using subqueries.
- Used `AggregateResult`, `COUNT()` and `GROUP BY` to count Applications by Stage.
- Implemented Apex bind variables to filter Candidates based on experience.
- Learned how bind variables help prevent SOQL injection.

### Hands-on Tasks
1. Retrieved open Job Openings with zero Applications.
2. Retrieved Applications at the Interview stage.
3. Retrieved Job Openings along with their related Applications.
4. Counted Applications grouped by Stage using Apex.
5. Filtered Candidates with at least 2 years of experience using a bind variable.

### Key Learning
Learned how to navigate Salesforce object relationships using SOQL, retrieve parent and child records, perform aggregate calculations, and write safer Apex queries using bind variables.

### Screenshots
Added screenshots of SOQL queries, query results, Apex execution, and Debug Logs.

**Challenge:** PermiesIntelli Salesforce 30-Day Challenge  
**Day:** 9/30
