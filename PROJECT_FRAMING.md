CyberAlert - Project Framing
Project: CyberAlert
Type: Cloud-based web application
Version: 1.0 - Initial Plan
Status: Planning stage

1. Problem Statement
There are many public reports about cybersecurity threats, but finding useful information and keeping track of reports can take a lot of time.

CyberAlert will be a web application that helps users find, view, and organize public threat intelligence reports in one place.

Users will also be able to save their own notes and keep track of which reports they have reviewed.

CyberAlert is an information management tool. It will not scan computers, monitor networks, or detect attacks on users’ devices.

2. Target Users
The application is mainly for:

Cybersecurity students.
Beginners learning about threat intelligence.
Junior security analysts who want to review and organize public threat reports.
3. Main Features
User Accounts
Users will be able to register, log in, and log out securely.

Dashboard
The dashboard will show real public threat intelligence reports from the AlienVault OTX API.

Search and Filters
Users will be able to search for reports and filter them by available information, such as keywords, tags, and dates.

Report Details
Users will be able to open a report and see its title, description, author, dates, and other available information.

Personal Notes
Logged-in users will be able to write and save private notes about reports.

Review Status
Users will be able to mark reports as:

New
In Review
Reviewed
Review History
The application will keep track of changes to a user’s notes and review statuses.

Automatic Updates
The goal is to retrieve updated reports from OTX every 30 minutes, depending on the API limits and hosting service.

4. Definition of Done
The application will be considered ready when we have tested and confirmed that:

Users can register, log in, and log out successfully.
The application can retrieve and display real reports from OTX.
Users can search for reports, use the available filters, and open report details.
Logged-in users can add and edit notes and change review statuses.
Notes and statuses are saved in the database and remain available after refreshing the page or logging in again.
Users cannot access or change another user’s private notes.
The application handles API errors and empty results without crashing.
API keys and other secrets are not exposed in the browser or public GitHub repository.
The application works through a public website link.
The main features have tests that cover both successful actions and possible failures.
The automatic update process has been tested, and its actual schedule and limitations are documented.
These requirements may be improved during development if testing shows that changes are needed.

5. Out of Scope
CyberAlert will not:

Scan computers or networks.
Monitor live network traffic.
Detect active attacks on a user’s computer.
Download or run malware.
Automatically block suspicious IP addresses.
Treat every public report as confirmed evidence of an attack.
The project will focus on displaying and organizing public information.

6. Planned Technology
We plan to use:

AlienVault OTX API: To retrieve real public threat reports.
Frontend: A web interface for users.
Backend: To connect securely to OTX and handle application requests.
Database: To save user notes, statuses, and review history.
Authentication: To manage user accounts and protect private information.
GitHub: To store the code, project documents, and development history.
Cloud-based coding agents: To help build and test the application.
Cloud hosting: To make the finished website available online.
We may use services such as Supabase and Netlify. The final tools will be chosen during development.

7. Security
Security will be part of the project from the beginning.

API keys and passwords will not be stored in public code.
Users will only be able to access their own private notes.
User input and external API data will be checked before being used.
The connection to OTX will use read-only requests.
The application will not run or download suspicious content from reports.
Information from external reports will be treated as untrusted data, not as instructions for AI agents.
AI coding agents will work in the cloud without access to files on my personal computer.
API usage rules and limits will be checked before deploying the application.
8. Development Process
I will build CyberAlert with AI coding agents while managing the requirements, checking their work, and deciding which changes to accept.

The project will not be developed as one large task. It will be divided into smaller tasks that can be reviewed and tested.

GitHub and Version Control
The project will be stored in a public GitHub repository.
I will make meaningful commits as the project develops.
Before each agent run, I will create a commit so I can return to the previous version if needed.
Each commit will describe the actual changes made.
I will use Git branches when needed to work on and review changes separately.
Working with AI Agents
I will give the agents clear tasks, requirements, and limits.

I plan to use different agent roles where useful, such as writing code, testing features, and reviewing changes.

I will keep project context files updated so the agents have the information they need.

Important agent tasks, results, and decisions will be documented.

Testing and Verification
I will check the code before accepting changes.

This will include:

Testing the main features.
Testing what happens when something fails.
Checking database access and user permissions.
Reviewing possible security problems.
Reviewing code changes before merging them.
Changes should only be accepted after passing the relevant checks.

Specification Improvement Cycles
The project will include at least three complete rounds of development and improvement.

Each round will include:

Defining or updating the requirements.
Giving an agent a clear task.
Reviewing the code or other results.
Running tests and recording the results.
Updating the specification based on real findings.
The purpose is to show how the project and its requirements improve during development.

All changes and findings will be documented as they happen, not recreated later.

9. Project Documentation
The GitHub repository will include the relevant project files and development evidence, such as:

The project framing document.
Updated specifications and context files.
Source code.
Agent tasks and important decisions.
Test results and discovered problems.
Changes made after testing.
Code reviews and security checks.
Deployment instructions and the live website link.
The goal is to make the development process clear enough for someone else to understand how the application was built.

10. Current Status
Already Completed
Chose CyberAlert as the individual project.
Found AlienVault OTX as a source of real public threat intelligence reports.
Successfully tested an authenticated OTX API request and received real JSON data.
Discussed the project direction with the lecturer.
Still To Do
Create the GitHub repository and project context files.
Build the application.
Add the database and user authentication.
Connect OTX to the application.
Implement and test automatic updates.
Complete and document the development and improvement cycles.
Review the code and security.
Deploy the application and complete the final checks.
This is the first version of the project plan. It will be updated as the project develops.

