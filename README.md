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
