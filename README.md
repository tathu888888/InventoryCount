# Inventory Reconciliation Demo

Portfolio-ready Spring Boot sample for demonstrating an inventory count workflow on `http://localhost:8080`.

## What is included

- session list page
- session dashboard with chart and KPI cards
- editable lot-level entry table
- add / update / delete entry actions
- ready / pause / reopen controls
- grouped decrease / increase reconciliation output
- in-memory H2 database with sample data

## Run locally

```bash
mvn spring-boot:run
```

Open:

- App: `http://localhost:8080`
- H2 Console: `http://localhost:8080/h2-console`

H2 settings:

- JDBC URL: `jdbc:h2:mem:inventorydb`
- User: `sa`
- Password: *(empty)*

## Demo flow

1. Open a session from the top page.
2. Edit expected / actual quantities or add a new lot line.
3. Leave `Selected` on for lines you want to process.
4. Click **Run reconciliation**.
5. Review grouped decrease and increase results.
6. Click **Reopen demo** to run the scenario again.

## Tech stack

- Java 17
- Spring Boot 3
- Spring Data JPA
- Thymeleaf
- H2 Database
- Chart.js

## Notes

This repository is intentionally framed as a generic learning demo with fictional sample data and generic workflow terminology.
