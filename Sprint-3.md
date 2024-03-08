# Sprint Planning
## Attendees
- [x] Akila
- [x] Aivan
- [x] Anwen
- [x] Samuel
- [x] Snehal
- [x] Syjer
## Time Frame
March 4, 2024 - March 8, 2024
## Discussion
- Try to implement as much of the required stuff as possible before Friday 4pm.
- Use voice call in discord server if you need assistance. 
# Sprint Plan and Assignment
- Plan: Group certain US into events and profile and allocate members to them
- assign a member to research qrcode, database, etc. The rest will try to get the logic stuff working so that research stuff can be implemented properly
# Daily Standups
## March 4, 2024 (Monday)
- akila: work on signing up users without login for now. 
- Snehal: Merged the event into development while resolving issues, finished 01.04.01, started working on test cases and writing javadocs for the event classes which were implemented much earlier
- Samuel: Midterm.
- Aivan: Created a database template and some implementation on how to add/remove. Will look into separating activities vs fragments
- Anwen: Researched more on QR codes (scanning and getting location).
- Syjer: Updated the event xml files based on some changes that are made.

## March 5, 2024 (Tuesday)
-akila : implemented anonymous sign in using firestore. started on working on auto generating images based on username
- Aivan: Created the 3 fragments for when the user isnt in the database as well as the navgraph for it. Will finish up the logic for it
- Anwen: Pair programmed with Akila. Helped out with Github issues with others.
- Samuel: Midterm. Worked on edit profile and removal of image in the image
-Snehal: Fixing some more bugs and looking into sharing implementation of QR Code
- Syjer: Fixed some constraints issues in event XML.
- Snehal: discussed among the groups and fixed more of the events section
## March 6, 2024 (Wednesday)
-akila: implementing autogenerating image plus trying to transfer objects between fragments
- Aivan: Created the AccountCreationActivity.java that will host the 3 fragments. Will work on implementing some testcase with intent as well as fragment-fragment interactions.
- Samuel: Worked on bugs, fixed edit profile and pushed to development.
- Anwen: Paired programmed with Akila on login (mostly debugging).
- Snehal: Implemented the display part of the event. Organizers can click on their event and can have a whole overview of it. Assisted in uploading images functionalities and discussed future plans. Also implemented a temporary class to bring hashmaps such that we can use it to navigate to the event ID and display screen
- Syjer: Made Qr pages xml
## March 7, 2024 (Thursday) - 
- akila: debugging login activity and trying to fix errors like overloaded main threads and stuff
- Snehal: Modified the UI. Implemented a system of accessing QR Codes. Created a system where users can upload QR codes as well as share it. Sharing can be done through email where there is an automated subject and message. Started contributing towards UML diagrams. Modified CRC Cards. Wrote UI test cases. Helped in developing more test cases for the users. Added Anwen's feature of generating QR code into the activity I created earlier. 
- Samuel: Worked on bugs. Adjusted CRC cards, and worked on users UML.
- Anwen: Finished implementation of QR generation for check in. Event QR generation requires intent from adding events.
- Syjer: Worked on event testing and uml diagram.
## March 8, 2024 (Friday)
- akila: modified upload to work however no success in passing it to eventhome because it is taking too much resources
- Syjer: Finished the UML diagram, updated figma and updated the button in the event details.
- Anwen: Implemented JavaDocs for generateQR function. Event QR generation requires intent from adding events.
- Snehal: Fixed issues related to unit testing, implementing generated profile pics into the home page, fixed edit profiles problems. Completed CRC cards and helped in UML
- Aivan: Created testcases. Although FragmentTest does not work well. Modded gradle to allow javadocs generation. Will see if I can add more javadocs for the missing one.
- Samuel: Did UML and some Test. Will clear up bugs for the profile and implement more US
# Sprint Review & Retrospective
## Attendees
- [x] Akila
- [x] Aivan
- [x] Anwen
- [x] Samuel
- [x] Snehal
- [x] Syjer
## Completed Work
- Logic behind most of the activities and fragment logic.
- Activity-fragment, fragment-fragment, fragment-activity logic
## Takeaways 
- There were some cases where we made it "harder" to ourself by overcomplicating it. 
- Start ASAP; grind/cram less. STAY CONSISTENT.
- Communicate more often