# Sprint Planning
## Attendees
- [x] Akila
- [x] Aivan
- [x] Anwen
- [x] Samuel
- [x] Snehal
- [x] Syjer
## Time Frame
April 1, 2024- April 5, 2024

## Discussion 
- Fix some bugs and clean up. 
- Plan a script for our 5mins presentation.
## Sprint Plan and Assignment
- Aivan will try to fix notifications and upload it to database so that it can be loaded into notification list. 
# Daily Standups
## April 1, 2024 (Monday)
- Akila: did admin event 
- Anwen: Holiday, took today off.
- Syjer: Holiday
- Samuel: Holiday.
- Snehal: Tested the scan qr code for checked in users and realized there were some bugs with getting into the firebase. I have fixed it and made them appear into the firebase as an array while working on the attendee Adapter to get the views done for checked in users. Organizers can view checked in people but it is done horribly as the same user can appear twice.
- Aivan: Using the firebase messaging website, users with notifications on can now receive notifications. Refer to the PR for video demonstration. Will implement topics. 
## April 2, 2024 (Tuesday)
- Akila: did admin image
- Anwen: Fixing bugs in QR scanning.
- Syjer: Completed maps activity.
- Samuel: Found some bugs with events, trying to fix them with team
- Snehal: Fixed more bugs because development was bugging out due to the recent implementation of admin. Was fixed by passing some more intents. Also preparing for the midterm exam. 
- Aivan: Using the firebase messaging website, users subscribe to a topic can now receive notifications. will implement Admin SDK to allow the user to send notifications rather than using the firebase messaging website. 
## April 3, 2024 (Wednesday)
- Akila: did admin activity fixes
- Anwen: Still fixing bugs in QR scanning.
- Syjer: Worked on other course stuff.
- Samuel: UML and CRC card updating
- Snehal: Worked on getting users checked in. Organizers can view users who have checked into the event and how many times they have checked into the event. Helped Anwen with getting the geo location coordinates into the database. More testing and debugging. 
- Aivan: Fixed Notifications
## April 4, 2024 (Thursday)
- Akila: admin fixes
- Anwen: Bug hunting.
- Syjer: Finished geolocation implementation.
- Samuel: UML and CRC card updating
- Snehal: Worked on Database unit testing on events. These includes creating mock objects for users as well as events and then checking if events get added into the database, if we can retrieve events based on organizers' uid, if we can retrieve events based on event id and if we can fetch all events from the database which is mainly for the othereventhome class. Testing works successfully while deleting the mock events from the firebase collections.
- Aivan: Fixed notifications such that it is actually being sent to the topics. Will implement the notification for organizer when attendee count has been reached
## April 5, 2024 (Friday)
- Akila: intergrating parts of admin to work with the project itself
- Anwen: Still bug hunting
- Syjer: Maps testing case.
- Samuel: finishing up test cases.
- Snehal: Tested the push notifications with Aivan, and got it to work faster. Went through the notifications functions and code and created the XML of a new Announcement activity while creating the array adapter for displaying Notifications. Created the list view section of all the notifications and created several functions in the database class to retrieve all the notifications, and view them through the app. Added a new attribute into the event class database called current attendees to view the current attendees of the event as that later on helped in building the milestone feature of the app. RAN THE APP MULTIPLE TIMES to check if the app worked AND suggested changes to the team. Implemented a feature to restrict users from signing up once the event had already started. Worked on some JavaDocs. Implemented more test cases which included more database testing as well as some small UI testing. Updated the backlogs and also fixed a bit of the upload QR Code. Also, if a QR Code is not created, the app will not run. I have added symbols to distinguish signed and created events. Fixed TA suggestions. Check-In QR Code can now be displayed from event details.
- Aivan: Implemented another way to send notification(s) to device such as when the organizer's event has reached its milestone
# Sprint Review & Retrospective
## Attendees
- [x] Akila
- [x] Aivan
- [x] Anwen
- [x] Samuel
- [x] Snehal: 
- [x] Syjer
## Completed Work
- Demoed most of the app. (with some bugs but its ok)
## Takeaways
- Plan a script. 
- Iron out and ensure the application is fully functional
- Finish up all the notification-related US before the deadline