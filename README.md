# Employee Management System

A simple employee management system built with Spring Boot backend and HTML/JavaScript frontend.

## Features

- Add new employees
- View all employees
- Edit existing employees
- Delete employees
- In-memory H2 database

## How to Run

1. Make sure you have Java 17+ and Maven installed
2. Navigate to the project directory
3. Run the application:
   ```
   mvn spring-boot:run
   ```
4. Open your browser and go to: http://localhost:8080
5. Access H2 database console at: http://localhost:8080/h2-console
   - JDBC URL: jdbc:h2:mem:testdb
   - Username: sa
   - Password: (leave empty)

## API Endpoints

- GET /api/employees - Get all employees
- GET /api/employees/{id} - Get employee by ID
- POST /api/employees - Create new employee
- PUT /api/employees/{id} - Update employee
- DELETE /api/employees/{id} - Delete employee

## Technologies Used

- Spring Boot 3.2.0
- Spring Data JPA
- H2 Database
- HTML/CSS/JavaScript
- Maven