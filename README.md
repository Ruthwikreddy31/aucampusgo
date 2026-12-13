# Zepcart 
#au campusgo

A full-stack campus ride-sharing and transit coordination platform built with a **Spring Boot (Java 21)** backend and a **MySQL** relational database.

Live Link: https://aucampusgo.vercel.app/home

---

## Database & SQL Architecture

The backend (`campusgo-backend`) uses **MySQL** (`mysql-connector-j`) in production and **H2** for integration testing, managed through **Spring Data JPA / Hibernate**.

### Key Relational Design & SQL Highlights
* **Normalized Schema:** Relational tables modeling campus users, rides/trips, booking requests, and real-time status tracking with primary/foreign key constraints (`@OneToMany`, `@ManyToOne`, `@JoinColumn`).
* **Data Integrity & Validation:** Enforced database-level constraints, unique indexes, and bean validation (`spring-boot-starter-validation`) to prevent duplicate bookings and invalid state transitions.
* **Querying & Persistence:** Derived JPA queries and custom JPQL/SQL repository methods for filtering active rides, matching routes, managing seat availability, and retrieving user trip histories.
* **Transactional Consistency:** Uses `@Transactional` boundaries to safely handle concurrent ride bookings and seat count updates.

---

## Tech Stack

* **Backend:** Java 21, Spring Boot, Spring Security (JWT), Spring WebSocket
* **Database & ORM:** MySQL, Spring Data JPA, Hibernate, H2 (Testing)
* **Frontend:** Deployed on Vercel (`campusgo-frontend`)

---

## Project Structure

```text
aucampusgo/
├── campusgo-backend/     # Spring Boot REST API, WebSockets, JPA Entities & Repositories
└── campusgo-frontend/    # Client web application
```

---

## Where to Find Database & Query Code

* **Maven Dependencies (`MySQL` & `JPA`):** `campusgo-backend/pom.xml`
* **Database Models / Entities:** `campusgo-backend/src/main/java/.../model` (or `entity`)
* **SQL / JPA Repositories:** `campusgo-backend/src/main/java/.../repository`

