The main TODOs at the moment are:

* Session management
* User management
* Discussions and Comments
* List Presenter

Session management
------------------

SessionInformationObject (SIO) stores all session data on the client.
* Logs browsing behaviour in standard format
* Persistent storage in Browser (HTML5 / Cookies)
* Send to the Server in regular intervals / special events.
* Stored in flat files on server

User Management
---------------

### Decisions
* Userdata is stored in the Neo4J db.
* We try to treat paper authors and users very similar

### Implementation
Serverside UserInformationObject  
* Handles new user registration (sends emails/waits for response)
* Carries a list of SessionIds associated to the ssername

Discussions and Comments
------------------------

### Decisions
* Discussion data is stored in the Neo4J db.
* Design is oriented at Math/StackOverflow
* * One comment stream (as opposed to comment tree)
* * Voting features

### ideas
* tab browsing for dicussions
* * questions
* * review
* * summaries
* * general discussions / comments / 

### Implementation
* Discussion presenter is injected on Author/Paper pages (debatable cf. Rene)
* Heinrich has not made up his mind, how to implement that.

List Presenters
---------------

Aim:
* Robust, pretty, and feature-rich set of list presenters
* Look and feel as in twitter.com - inlcuding hover properties

Implementation:
* Nested presenters for Lists and ListElements
* Get the usability just right by talking to Günther :)
* Various Classes/Abstraction layers for different List(Element)Presenters

### Wiki / Usergenerated Content / 
* let users add a website for an author
* let users be able to upload a paper with PDF
* let users add slides to a paper