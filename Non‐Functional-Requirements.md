## Non-Functional Requirements of the SLMS 

The following non-functional requirements are split into the conventional sections of: 
* Performance.
* Security.
* Usability.
* Reliability. 
* Maintainability.

These conventional sections have been used as they are the standard for viewing non-functional requirements and ensure coverage of the project is optimal.

***

### Performance

* NFR.01) - The system will deliver a list of books based on the user's search term in under 2 seconds. 
* NFR.02) - The system will achieve the book borrowing, book reservation and book returning functions in under 2 seconds. 

### Security

* NFR.03) - The system will allow users to log in with a valid username and password. 
* NFR.04) - The system will provide the relevant system functionality based on user role. 

### Usability

* NFR.05) - The system will provide context for all commands and pathways, members should be able to understand the flow of the system without training. 

### Scalability

* NFR.06) - The system will include a database for both users and books that grows with the library's books and users without needing a system overhaul or specific code changes.

### Reliability

* NFR.07) - The system will accurately display the availability of each book along with providing the functionality associated with that availability, i.e. available books can be borrowed and loaned books can be reserved.  
* NFR.08) - The system will prevent invalid operations, such as borrowing an already loaned book. 

### Maintainability

* NFR.09) - The system will follow clear object oriented programming principles to allow for easier future maintenance. 
* NFR.10) - The system will allow for administrators to change the rules of the program through configuration rather than code amendments. 
