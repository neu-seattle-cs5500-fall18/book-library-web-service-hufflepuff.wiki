### Background
A person has an enormous collection of books and is kind enough to lend then to people for a period of time. He wants the books to be organized and discoverable. The book library needs to be searchable by Author, Subject, Genre and Time Period. We aim to design an API to ease the process of searching, lending and returning the books.

### What are the big tasks that you need to accomplish

#### Database Design
Design a schema for data models. 
There should be at least 2 data models for the purpose of this project, the User Model and the Book Model.
We need to figure out what fields each of these models need to store aiming for zero data redundancy.
#### Database Operation
Design basic model services, including create, get, update, delete, etc.
Figure out specific model services that needs to be present to get the required data for the APIs efficiently.
#### Logic
Design methods to interpret the requests passed from API, process the request through database operations, and then send results back to users in JSON format.
#### API implementation
Design and implement the APIs as required by the various use cases and follow Restful API design principles.
#### Authentication
Add in authentication to restrict user access to the database.

### What types of technologies are you are going to need to use / learn about
* This is the first time we are using the Flask platform. So the development of API services in Flask is definitely something that we need to learn about.
* The design of database in postgreSQL is also something that we need to learn about.
* It is required in this project to include a use case where a complex search query is allowed. So we will need to learn about how to dissect the complex query and extract correct information from it for further processing.
* We also need to learn about the conventions for API documentation, so that we could document APIs appropriately.
* We need to learn about Restful API design principles and implement those for our API. We also need to figure out the error codes to return when an API is throwing out an error.

### A high-level architecture of your application (data models and how they will likely interact)
1. The User submits a request through calling an API endpoint.
2. Information is extracted from the request according to the design rule of the API.
3. The information is processed by the logic and necessary calls to database operations are sent. The database should contain at least 3 tables: 
    a. users/borrowers table, 
    b. books table, and 
    c. a borrowers-books relationship table. 
Basically, database operations includes create, read, update and delete operations on the tables in the database.
4. After database operation is completed, a response is generated and returned to the API which in-turn creates a response and returns to the user.

### What areas are ambiguous - what might be open to interpretation?
Users: Is the book owner the only user of the service? will there be different types of users?
Books: Are there different versions/Revisions of a book in the catalog?
       Are there multiple copies of a single book?

### Any open questions your team has about the project that may be answered later