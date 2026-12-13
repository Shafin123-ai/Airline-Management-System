# Airline Management System
Java 17 Swing desktop app with JDBC/MySQL for flight management, passenger registration, seat booking and reservation listing.

## Run
1. Install JDK 17, Maven and MySQL 8.
2. Import `database/schema.sql` in MySQL.
3. Set `AIRLINE_DB_URL`, `AIRLINE_DB_USER`, `AIRLINE_DB_PASSWORD` (defaults are in `Database.java`).
4. Run `mvn clean package exec:java`.
