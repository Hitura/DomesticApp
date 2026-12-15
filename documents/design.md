Author: Hitura
Date: 12/15/2026

Background: The purpose of this application is to track and manage a household's chores, appointments, and resources in a way that is visible to the entire household.
Current Functionality: None
In Scope: Login, manage users, calendar view, Manage tasks, Manage Appointments, Manage House, Manage Finances, Error Reporting
Out of Scope: Shopping lists, Mobile App

Assumptions and Dependencies:
Assuming we are launching this to the public, there will be need for web app capabilities.
Dependencies include a server, database, and security layers.

Terminology:
Zone - An area of management, such as a room.

Concerns: 
The app should not allow anything like account numbers. Stick strictly to information that if hacked and leaked would not 
cause the users issue.

Operational Readiness Considerations: MVP should include login, security, access and user management, Calendar view, and appointment management.
Further functionality can be added as we go. Application should be launched as a web app with consideration for mobile view.
Health monitoring should be focused on response times of APIs. There should not be needs for blacklisting or throttling but that may
be an avenue to further research. Data backups should be taken regularly. Proper logging and error management should be implemented
to enable ease of debugging. We should also have a way for users to submit error reports and videos or reproduction steps to us.

Open Questions:

Cross Region Considerations:
If the app is launched to the public, since time and currency is involved, systems may need to be put in place to ensure proper
date/time formats, especially if QA is automated.

Solution:
Home page should be a login page with registration/reset links. Login should direct to today's agenda, tasks, and upcoming payments. 
There should be links to manage user settings, user access if the owner is logged in, management of tasks/appointments/zones/finances
each with their own view.

System Architecture:
Login -> Home page

Home page -> Calendar View -> Select Date -> Populate the view of the date selected in Home page.
Home page -> To Do List -> Populated by selected date -> Manage Tasks -> Manage task page
Home page -> Manage Task Page
Home Page -> Mange Zone Page
Home Page -> Manage Users Page
Home Page -> Manage Finances Page

Data Model: Data should be stored in database or JSON format

Interface: API model

Business Logic:

Migration Strategy:

Work Required: XL T-Shirt size,

Work Sequence: Page Design -> Database design -> Functionality
Login functionality should be done first, followed by the home page, then individual management pages
Dummy data should be inserted into the database for a user, some tasks, zones, finances, etc to confirm 
GET code before we move on to POSTs

High Level Test Plan:
QA at each step, followed by performance testing after each major chunk.

