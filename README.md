# Insurance Records Tracker

A Spring Boot web app for a life insurance team. I built it while working at **Hollard Life Assurance** in Accra, Ghana (2019–2023).

Staff sign in and manage the records behind life policies and claims:

- **Assured** and **Clients**: policy holders and their details
- **Beneficiaries**, **Benefits**, **Trustees**, **Employers**
- **Claims**, **Cancellations**, **Refunds**, **Momo** payouts
- **Banks** and **Addresses**

## Built with

- Java 8, Spring Boot 2.2
- Spring Data JPA and MySQL
- Thymeleaf pages with Spring Security (login and accounts)
- Static admin theme, Chart.js charts, FullCalendar, CKEditor

## Layout

The app source sits in `hollard life/tracking/`. It was a work project, so the repo keeps its original folder layout.

## Run it

1. Create a MySQL database named `tracking`.
2. Set the database user and password in `hollard life/tracking/src/main/resources/application.properties`.
3. Start the app:

   ```bash
   cd "hollard life/tracking"
   ./mvnw spring-boot:run
   ```

4. Open http://localhost:8080/login.
