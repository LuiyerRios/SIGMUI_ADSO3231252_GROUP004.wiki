The following diagrams represent the structural and behavioral blueprints of the SIGMUI system.

### **Deployment Diagram**

* Description: Shows the system’s physical infrastructure and monolithic architecture. It details the integration of the templating framework (Pug), the runtime environment (Node.js with Express) for backend logic, and relational data persistence (MySQL), all encapsulated using Docker.

* Objective: To illustrate the distribution of software components across the hardware/runtime environment, including connections and secure communication via specific protocols and ports (such as HTTPS on port 443 and the local connection to MySQL on port 3306).


***

<img width="1079" height="583" alt="Diagrama_de_despliegue(monolito) drawio (3)" src="https://github.com/user-attachments/assets/c86da8d4-1ce4-4a97-aedc-dab7df0fce47" />

***

### **Sequence Diagram (Registration & Reservation)**

* Description: Depicts the step-by-step interaction between the User, the Controller, and the Database for critical workflows.
* Purpose: Validates the flow of the JWT Authentication and the business logic for real-time spot allocation.

***
<img width="751" height="401" alt="Sequence Diagram" src="https://github.com/user-attachments/assets/2a6b27f1-3ed7-4448-bbc6-c62766d4ef24" />

***

### **Sequence Diagram (Reserve and payment system)**

* Description: Illustrates the interactions between the System Actors (Admin, Operator, Citizen) and the platform's core functionalities.
* Purpose: Defines the system's boundary and ensures all Functional Requirements are addressed for each user role.

***
<img width="781" height="402" alt="Sequence-Diagram2" src="https://github.com/user-attachments/assets/ce55a284-bf7d-49e2-bc12-cdd65f536f3d" />
***

### **Entity-Relationship Diagram (ERD/MER)**

* Description: Represents the logical data structure, including core entities like User, Vehicle, Zone, Reservation, and Payment.
* Purpose: Defines the relationships and constraints (PK/FK) required to maintain data integrity and support complex queries.

***
<img width="1371" height="901" alt="MER" src="https://github.com/user-attachments/assets/46cc3a37-bd1f-408d-a377-fbbdcd603a76" />
***













