# online-banking-system

Online banking backend and platform built with Java, Spring Boot, Spring Security, JWT, and MySQL, supporting token-based authentication, account transfers, real-time balance queries, email transaction alerts, and cloud container deployment.

## Tech Stack

* **Backend & Framework:** Java, Spring Boot, Spring MVC, Spring Data JPA, Hibernate, Maven, Lombok
* **Security & Auth:** Spring Security, JWT, Role-Based Access Control (RBAC)
* **Database:** MySQL
* **Notifications & Deployment:** Spring Mail (real-time email transaction alerts), container orchestration platform (24/7 cloud deployment), Linux, Nginx, Postman

## Key Capabilities

* **Authentication:** Token-based (JWT) session handling for account endpoints
* **Account Operations:** Fund transfers and real-time balance queries backed by MySQL
* **Auditability & Alerts:** Real-time email transaction alerts for transparency and tracking
* **Availability:** Deployed on a cloud-based container orchestration platform for continuous 24/7 uptime

## Project Structure

```text
src/
└── main/
    ├── java/
    │   └── com/banking/
    │       ├── auth/
    │       ├── account/
    │       ├── transfer/
    │       ├── notification/
    │       └── config/
    └── resources/
        ├── application.yml
        ├── application-dev.yml
        └── application-prod.yml
