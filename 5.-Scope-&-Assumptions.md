### Scope of Project

The new city library library system does the following: 
* Handles the borrowing and retrieving process for members.
* Allows librarians to manage the library through their admin controls. 
* Sends notifications to the members when needed. 
* Automatically deals with book inventory and tracking. 
* Gives administrators to ability to manipulate, delete and create member profiles.

The following members will be using the system: 
* Members.
* Administrators. 
* Librarians. 

The following features are features outside of the current project scope: 
* Email notifications.
* GUI integration. 
* A mobile application instead of an on-location terminal. 
* Payment and banking integration if anything can be purchased at the library. 
* An online database instead of in-terminal approach. 
* Integration with external libraries or systems of any kind i.e. administrators could change details remotely.

### Assumptions Made and Justifications

* A1) - Both Librarians and Administrators would likely want to use the system and therefore will need the same functionality as members, if not, two accounts would be needed in order for a librarian to borrow a book, that is unneeded clutter - This will be reflected in my class structures later on. 
* A2) - Account creation will be done with a member and an administrator present, allowing account creation unsupervised could pose risks in the future for the system, i.e. mass account creation, profanity, etc.   
* A3) - No information is given on the timeline of borrowing, as this is the case, I will assume for this application that every book can be borrowed for a week. In a real case study, this would be likely much more complicated based on demand and librarian insights however I am lacking that information. Later on, if this was adapted, changes would be made to better reflect the borrowing timeline.
* A4) - The system will not directly email library members with notifications, while this would be a good approach in a real-world scenario. For a console-line application within a time-frame, sticking to the scope of the project is ideal, the inclusion of either an API approach or a library without proper planning will add extra strain to the system and will lose focus of the core functionality. That being said, in the future with the proper planning, an emailing system would be a good addition, I will take proper note of that in the future developments section of the Wiki. 
* A5) - The system will be housed on suitable, usable and functional hardware, this means that: 
* * There is a suitably sized and functional screen to display the program.
* * There is a suitable amount of storage to store both the users and the books of the library with space to expand. 
* * The hardware used can run the C++ program itself.
* * The hardware can perform operations to a usable rate, i.e. nothing that interferes with any of the non-functional requirements. 