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

* A1) - Both Librarians and Administrators would likely want to use the system and therefore will need the same functionality as members, if not, two accounts would be needed which is unneeded clutter - This will be reflected in my class structures later on. 
* A2) - Account creation will proceed with a member and an administrator present, allowing account creation unsupervised could pose risks in the future for the system, i.e. mass account creation, profanity, etc.   
* A3) - The system will be housed on suitable hardware to be usable, this means that: 
> > * * There is a suitably sized and functional screen to display the program.
> > * * There is a suitable amount of storage to store both the users and the books of the library with space to expand. 
> > * * The hardware used can run the C++ program itself.
> > * * The hardware can perform operations to a usable rate, i.e. nothing that interferes with any of the non-functional requirements. 
* A4) - The system will currently not email a user based on notifications, however they will be shown to the user in the terminal, the added set-up of an API may prove to be more work and constant emails if the system goes awry will only warrant issues. It is expected that if the user is not in the library itself and a book is past due, the librarian will handle this. 
* A5) - No information is given on the timeline of borrowing, as this is the case, I will assume for this application that every book can be borrowed for a week. In a real case study, this would be likely much more complicated based on demand and librarian insights however I am lacking that information. Later on, if this was adapted, changes would be made to better reflect the borrowing timeline. 

