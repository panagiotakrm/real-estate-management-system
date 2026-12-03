# Real Estate Management System

A full-stack web application for managing property listings, real estate agents, client appointments, and property valuation requests.

## Tech Stack
- **Backend:** Java, Spring Boot (MVC Architecture), Spring Security
- **Database:** H2 Relational Database (SQL)
- **Frontend:** HTML5, CSS3, JavaScript

## Key Features
- **Role-Based Access Control:** Separate views and permissions for Administrators, Agents, and Clients (`admin`, `agents`, `portal`, `users`).
- **Property Catalog:** Dynamic browsing and filtering of properties by category, region, heating type, and status (`catalog.html`).
- **Appointments & Valuations:** Integrated scheduling for property viewings and online valuation requests.

## Project Structure
- `controller/` – REST & MVC controllers handling routing and business workflows
- `model/` – JPA entities (`Property`, `Agent`, `User`, `Appointment`, `ValuationRequest`)
- `service/` & `repository/` – Business logic and data persistence layers
- `resources/static/` – Responsive frontend interfaces

## How to Run
1. Clone the repository: `git clone https://github.com/[yourusername]/real-estate-management-system.git`
2. Run using Maven wrapper: `./mvnw spring-boot:run`
3. Open `http://localhost:8080` in your browser.
