# 4. System Requirements (SIGMUI ADSOGROUP004 - 2026)

This section defines the functional capabilities and technical constraints of the SIGMUI platform, ensuring a robust and professional parking management solution.

---

## 4.1 Functional Requirements (FR)

These requirements define the specific behaviors and services the system provides to its users.

| ID | Requirement | Description | Related Design |
| :--- | :--- | :--- | :--- |
| **FR-01** | **User Registration** | Allows system operators and administrators to create accounts with hashed passwords via bcrypt. | Sequence: Registration Flow |
| **FR-02** | **JWT Authentication** | Secure session management using JSON Web Tokens (JWT) stored in HTTP-only cookies. | Architecture: Logic Layer |
| **FR-03** | **Zone & Spot Management** | Admin capability to manage parking zones, vehicle types (cars/motorcycles), and total capacities. | ERD: Zone Entity |
| **FR-04** | **Vehicle Entry & Exit** | Real-time registration of incoming/outgoing vehicles, license plate tracking, and spot allocation. | Sequence: Entry/Exit Flow |
| **FR-05** | **Rate Calculation & Billing** | Automatic calculation of parking fees based on vehicle type and total elapsed time upon exit. | Sequence: Checkout Flow |
| **FR-06** | **Admin Dashboard** | Centralized interface for monitoring real-time occupancy metrics, income reports, and user logs. | Components: Admin Panel |

---

## 4.2 Non-Functional Requirements (NFR)

These technical metrics define the quality, security, and performance standards of the project.

### 🔐 Security & Access Control
* **Data Protection:** All passwords must be encrypted using the `bcrypt` algorithm before storage.
* **Session Integrity:** Implementation of JWT with strict expiration policies and secure cookie storage.
* **Authorization:** Role-Based Access Control (RBAC) to separate Admin privileges from Operator actions.

### 🚀 Performance & Scalability
* **Response Time:** The system must maintain a server response time of less than 3 seconds for all HTTP requests.
* **Concurrency:** Performance metrics must hold steady under a load of up to 50 concurrent internal users.
* **Architecture:** Monolithic MVC structure built with Node.js, Express, Pug, Tailwind CSS v4, and MySQL (Sequelize ORM) to ensure maintainability.

### 🌐 Availability & Usability
* **Uptime:** Guaranteed high availability within the local development and demonstration environment.
* **Error Management:** Structured use of standard HTTP status codes (200, 400, 401, 404, 500) and user-friendly error views.
* **Interface:** Fully responsive UI rendered via Pug and Tailwind CSS v4 with clear visual indicators for vehicle entry, exit, and occupied spots.