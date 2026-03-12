## Functional Requirements of the SLMS [Split by Area] 

This section covers the capabilities and systems that must be delivered by my system. 
These requirements have been split into what system actor it refers to (Member, Librarian and Administrator) for readability and clarity. 
I have also amended all assumptions made in this project that the brief doesn't cover and will provide more context for my existing requirements, as well as this, I have justified each of my assumptions to explain the rationale behind each one. 

### Members

* FR.01) - The system will allow members to search for books based on title or author.
* FR.02) - The system will allow members to borrow books and will accordingly adjust availability. 
* FR.03) - The system will allow members to return books and will accordingly adjust availability. 
* FR.04) - The system will allow members to reserve books if they are currently unavailable. 

### Librarians

* FR.05) - The system will allow librarians to add a new copy of an existing book to the system, increasing availability. 
* FR.06) - The system will allow librarians to add new books to the system. 
* FR.07) - The system will allow librarians to remove books from the system. 
* FR.08) - The system will allow librarians to view and facilitate both borrowing and reservation requests on the system. 
* FR.09) - The system will also allow librarians to generate simple reports based on user and library data. 

### Administrators

* FR.10) - The system will allow administrators to change user details on accounts on the system.
* FR.11) - The system will allow administrators to delete both member and librarian accounts.
* FR.12) - The system will allow administrators to set library rules such as borrowing limits as well as the penalties for late returns on books. 

### System

* FR.13) - The system will allow all members of the system to log-in using a valid username and password.
* FR.14) - The system will give relevant permissions to each user once they have successfully logged in. 
* FR.15) - The system will deliver notifications to members if a due-date of their borrowed book is upcoming. 
* FR.16) - The system will deliver notifications to members if a book has become overdue for a return. 
* FR.17) - The system will deliver notifications to members if a reserved book becomes available. 

### Assumptions Made and Justifications

* A1) - Both Librarians and Administrators would likely want to use the system and therefore will need the same functionality as members, if not, two accounts would be needed in order for a librarian to borrow a book, that is unneeded clutter - This will be reflected in my class structures later on. 
* A2) - Account creation will be done with a member and an administrator present, allowing account creation unsupervised could pose risks in the future for the system, i.e. mass account creation, profanity, etc.   
* A3) - No information is given on the timeline of borrowing, as this is the case, I will assume for this application that every book can be borrowed for a week. In a real case study, this would be likely much more complicated based on demand and librarian insights however I am lacking that information. Later on, if this was adapted, changes would be made to better reflect the borrowing timeline.
* A4) - The system will not directly email library members with notifications, while this would be a good approach in a real-world scenario. For a console-line application within a time-frame, sticking to the scope of the project is ideal, the inclusion of either an API approach or a library without proper planning will add extra strain to the system and will lose focus of the core functionality. That being said, in the future with the proper planning, an emailing system would be a good addition, I will take proper note of that in the future developments section of the Wiki. 
* A5) - The system will be housed on suitable, usable and functional hardware, this means that: 
1. There is a suitably sized and functional screen to display the program.
1. There is a suitable amount of storage to store both the users and the books of the library with space to expand. 
1. The hardware used can run the C++ program itself.
1. The hardware can perform operations to a usable rate, i.e. nothing that interferes with any of the non-functional requirements. 
