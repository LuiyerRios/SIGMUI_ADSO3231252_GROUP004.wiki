SIGMUI is a web/mobile platform developed as the final project of the ADSO – SENA (2026) program. The system aims to optimize regulated parking management in urban areas through digital reservations, quota control, payment simulation, and centralized administration.

The project is designed under a three-layer client-server architecture model, applying principles of separation of responsibilities, scalability, and good software engineering practices.

SIGMUI integrates modern frontend and backend development technologies, as well as external services such as maps and payment gateway simulators, allowing for an intuitive experience for both end users and system administrators.

***

🎯 Project Objective
To develop a technological solution that allows for:

Secure user registration and authentication using JWT

Vehicle registration and management

Parking space availability checks

Reservation creation and management

Payment simulation

Zone management and monitoring via dashboard

Integration with external services (maps and payments)

***

🏗 Architecture
1. The architecture of this system is presented as an integrated monolith: 

* The entire application (the presentation layer with Pug views, the business logic in Express, and the backend controllers) resides within a single code and deployment unit in Node.js.  

* Advantage: It eliminates the need to manage multiple separate APIs for the frontend and backend, simplifying maintenance and deployment

***

2. Presentation Pattern: Server-Side Rendering (SSR)

* What this means: Instead of sending a client-side bundle (as in React or Angular) for the browser to process everything, the server processes the Pug template, injects data from MySQL, and generates a dynamic HTML document ready for display.  

* Advantage: Lower resource consumption and processing load on users’ devices, fast initial load times, and better search engine optimization.  

***

3. Software Design Pattern: Model-View-Controller (MVC)
Within the Node.js/Express code, the structure is organized using MVC:

* Model: Represents the MySQL relational database (managed via direct SQL queries or an ORM such as Sequelize).  

* View: Templates written in Pug that structure the user interface.  

* Controller: The logic in Node.js/Express that receives HTTP requests from the client, interacts with the Model to retrieve/save data, and renders the corresponding View.  

***


4. Deployment Architecture: Containerized (Docker / Docker Compose)

* What this means: The application and the MySQL database run in an isolated container environment using Docker. 
 
* Advantage: Ensures full portability of the infrastructure in both development and production.


***

📖 Base Document
This repository follows the guidelines established in the official document SRS ADSO – 2026, which defines:

* Functional and non-functional requirements
* System architecture
* UML diagrams
* Deployment diagrams