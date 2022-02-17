Welcome to our EE461L Project Wiki!
Project Members:  
* Erick Cortez (eic366)
* Jaxon Coward (jsc3536)
* Anthony Lam (akl2388)
* Afnan Mir (amm23523)
* Oskar Stromberg (os5534)
*** 
We are designing a Hardware-as-a-Service (HaaS) system that allows logged in users to create projects and check in an out hardware sets they need for their project as needed. Our system will also allow users to download datasets that users could potentially need for their project as .zip files.  
***

Stakeholder Needs:
- SN0: Accepted quality and reliability metrics
- SN1: Create and maintain secure user accounts and projects on the system  
- SN2: View the status of all hardware resources in the system 
- SN3: Request available hardware resources and datasets from published sources 
- SN4: Once approved, checkout and manage these resources 
- SN5: Check-in the resources and get status of all hardware resources in the system 
- SN6: Deliver PoC within schedule constraints, with support for scalability
***  
Given these stakeholder needs, we have come up with system requirements:
* All requests should be processed within 3 seconds in real time, and requests should be processed with <1% drop rate. (SN0)
* PoC should be delivered within budget and schedule constraint, with periodic updates (SN6)
* PoC should allow users to create an account with a username and password (SN1)
* PoC should encrypt user-id and password (SN1)
* PoC should have a mechanism to allow users to check in and out hardware resources. (SN3,4,5)
* PoC should have a database to store all information about hardware resources, projects, and user information that should be updatable and static (should not lose all data after app is closed) (SN2, SN1, SN5)
* PoC should have a front end GUI that allows users to see status of hardware sets, and projects (SN2, SN5)
* PoC should have a page to provide links to datasets for users to download (SN3)
* PoC should have a front end GUI to allow users to log in/sign up (SN1)
* PoC should allow users to create new projects, or manage existing projects (i.e checking in and out resources, request access to a project, invite members to projects) (SN1)
* PoC should have a mechanism to check whether a check in/out request is valid (SN4)
***
**Collaboration tools**: As far as collaboration tools, we will be using Discord to hold meetings and communicate with one another. We will use GitHub to collaborate on our codebase and keep track of the progress from each person.  
**Tools to use**: We will be using React.js (Frontend), Python Flask (Backend), MongoDB (Database), Heroku (Cloud Deployment), and Pytest (Testing)  
**Sprint Timing**: Our sprints will be 1 week long, with weekly meetings every Monday to talk about progress we were able to make the past week, and plan out the work that we need to make the next coming weeks.   
**Implementation Approach**: We will be using the agile and scrum approach for our implementation. We will have 2 group members working on features dealing with the frontend of the product, and two to three members working on the features dealing with the backend of the product. One member will be in charge of features dealing with the database and cloud deployment. A member should also be in charge of the integration of frontend work items and backend work items to put together a feature.