# CSW REST Project

## What is included
- Spring Boot RESTful backend (Java) using Spring Data JPA
- MySQL configuration (database: `csw_db`, user: `root`, empty password)
- Frontend `index.html` to test APIs (uses Fetch)

## How to run
1. Start MySQL in XAMPP.
2. Create database `csw_db` (optional - JPA `ddl-auto=update` will create table automatically):
   - You can run this SQL in phpMyAdmin or MySQL shell:
     ```sql
     CREATE DATABASE csw_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
     ```
3. Open a terminal in the project folder and run:
   ```bash
   mvn spring-boot:run
   ```
   Or build and run jar:
   ```bash
   mvn clean package
   java -jar target/csw-rest-0.0.1-SNAPSHOT.jar
   ```
4. Open `index.html` in your browser (double-click the file). The UI will call the API at `http://localhost:8080/api/employees`.

## Notes
- `application.properties` already set to use `csw_db` and `root` with empty password.
- If your MySQL has a password, edit `src/main/resources/application.properties` and set spring.datasource.password.
