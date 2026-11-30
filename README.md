# Student Management System

A RESTful backend application for managing student records and the courses associated with each student. The application is built with Java, Spring Boot, Spring Data JPA, and MySQL.

## Overview

The application exposes HTTP endpoints to create, retrieve, update, and delete student records. It also supports course records associated with students, student search, sorting, pagination, request validation, and HTTP Basic authentication.

## Technology Stack

- Java 21
- Spring Boot 4.1.1
- Spring Web MVC
- Spring Data JPA / Hibernate
- MySQL and MySQL Connector/J
- Spring Security (HTTP Basic)
- Jakarta Bean Validation
- Maven
- JUnit 5 and Spring MockMvc for tests

## Project Structure

```text
student-management/
├── .mvn/wrapper/                 # Maven Wrapper configuration
├── mvnw                          # Maven Wrapper (Unix-like systems)
├── mvnw.cmd                      # Maven Wrapper (Windows)
├── pom.xml                       # Maven dependencies and build configuration
└── src/
    ├── main/
    │   ├── java/com/example/ucs067/student_management/
    │   │   ├── StudentManagementApplication.java
    │   │   ├── Student.java
    │   │   ├── Course.java
    │   │   ├── config/SecurityConfig.java
    │   │   ├── controller/HelloController.java
    │   │   ├── exception/GlobalExceptionHandler.java
    │   │   └── repository/
    │   │       ├── StudentRepository.java
    │   │       └── CourseRepository.java
    │   └── resources/application.properties
    └── test/java/com/example/ucs067/student_management/
        └── StudentManagementApplicationTests.java
```

## Prerequisites

1. JDK 21 installed and available on your `PATH`.
2. MySQL Server installed and running.
3. Git (optional, for cloning and version control).

Verify Java and Git installations:

```bash
java -version
git --version
```

## Database Setup

Create the database in MySQL:

```sql
CREATE DATABASE studentdb;
```

Configure the database connection using environment variables. Do not commit database passwords or other credentials to source control.

### Windows PowerShell

```powershell
$env:DB_URL = "jdbc:mysql://localhost:3306/studentdb"
$env:DB_USERNAME = "your_mysql_username"
$env:DB_PASSWORD = "your_mysql_password"
$env:APP_USERNAME = "your_application_username"
$env:APP_PASSWORD = "use_a_strong_password"
```

### macOS / Linux shell

```bash
export DB_URL="jdbc:mysql://localhost:3306/studentdb"
export DB_USERNAME="your_mysql_username"
export DB_PASSWORD="your_mysql_password"
export APP_USERNAME="your_application_username"
export APP_PASSWORD="use_a_strong_password"
```

The application properties must refer to these variables (for example, `${DB_URL}`, `${DB_USERNAME}`, and `${DB_PASSWORD}`). Confirm that `src/main/resources/application.properties` has been updated accordingly before running the application.

## Build and Run

Open a terminal in the project root (the directory containing `pom.xml`). On Windows:

```powershell
.\mvnw.cmd clean package
.\mvnw.cmd spring-boot:run
```

On macOS / Linux:

```bash
chmod +x ./mvnw
./mvnw clean package
./mvnw spring-boot:run
```

The configured application port is `8081`. When startup completes, the application is available at `http://localhost:8081`.

## API Reference

Unless stated otherwise, the endpoints below require HTTP Basic authentication under the current security configuration. The `GET /hello` endpoint is configured as public. The exact authentication credentials should be set locally and must not be committed to the repository.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/hello` | Returns a simple greeting; public endpoint |
| GET | `/student` | Returns a sample Student object |
| GET | `/students` | Retrieves all students |
| POST | `/students` | Creates a student; validates name and email |
| GET | `/students/{id}` | Retrieves a student by ID |
| PUT | `/students/{id}` | Updates a student's name and email |
| DELETE | `/students/{id}` | Deletes a student by ID |
| GET | `/students/page?page=0&size=5` | Retrieves a page of students |
| GET | `/students/sort/name` | Retrieves students sorted by name |
| GET | `/students/search/name/{name}` | Finds students by exact name |
| GET | `/students/search/name/contains/{keyword}` | Finds students whose names contain a keyword |
| GET | `/students/search/email/{email}` | Finds students by exact email |
| GET | `/courses` | Retrieves all courses |
| POST | `/students/{studentId}/courses` | Adds a course to an existing student |

### Example requests

Create a student:

```http
POST /students
Content-Type: application/json

{
  "name": "Aarav Sharma",
  "email": "aarav@example.com"
}
```

Update a student:

```http
PUT /students/1
Content-Type: application/json

{
  "name": "Aarav Sharma",
  "email": "aarav.sharma@example.com"
}
```

Add a course to a student:

```http
POST /students/1/courses
Content-Type: application/json

{
  "courseName": "Database Management Systems",
  "credits": 4
}
```

Use Postman, Insomnia, or `curl` to send requests. Supply HTTP Basic credentials for protected endpoints. The exact response and status depend on the request and whether the referenced student exists.

## Implementation Notes

- `Student` and `Course` are JPA entities. A student can be associated with multiple courses through a one-to-many / many-to-one relationship.
- `StudentRepository` and `CourseRepository` extend `JpaRepository`, providing standard persistence operations.
- `HelloController` exposes the REST endpoints and delegates database operations to the repositories.
- Spring Data derived query methods implement exact-name, partial-name, and email searches.
- `Pageable` supports pagination, while `Sort` supports ordering student records by name.
- Jakarta Bean Validation checks that student names and emails are present and that email values have a valid format.
- `GlobalExceptionHandler` converts request-validation failures into HTTP 400 responses containing field-level messages.
- `SecurityConfig` enables HTTP Basic authentication, permits `GET /hello`, and requires authentication for other requests. CSRF is disabled in the current configuration; review this choice before deploying beyond a controlled academic/local environment.

## Testing

Run the test suite from the project root:

```powershell
.\mvnw.cmd test
```

The current test class includes an application-context test, a greeting-endpoint test, and a validation test for invalid student input. A working MySQL configuration may be required for the Spring application context test.

## Key Concepts and Learning Outcomes

After studying and extending this project, the learner should be able to:

1. Explain the structure of a Spring Boot application and its entry point.
2. Create REST endpoints using Spring Web MVC annotations.
3. Model relational data using JPA entities and entity relationships.
4. Use Spring Data JPA repositories for persistence and derived queries.
5. Implement CRUD operations and HTTP response handling.
6. Apply pagination, sorting, and filtering to collection endpoints.
7. Validate incoming request data with Jakarta Bean Validation.
8. Centralize validation error responses using controller advice.
9. Configure endpoint access using Spring Security and HTTP Basic authentication.
10. Write basic application and controller tests using JUnit and MockMvc.

## Scope and Further Improvements

Possible extensions include DTOs instead of exposing JPA entities directly, service-layer separation, stronger authentication and role-based authorization, safer CSRF configuration where applicable, integration tests using a dedicated test database, database migrations, and API documentation with OpenAPI/Swagger.

## Academic Experiment Mapping

This repository currently contains one integrated Student Management System application. It does not contain nine independently labelled experiment implementations. To satisfy a requirement for Experiments 1–9, add an `experiments/` directory or separate experiment folders only after confirming the actual experiment titles and implementing the corresponding work. Do not label features as completed experiments unless they match the prescribed lab questions.

## Maintainer

Piyush Kumar Bharati — [GitHub profile](https://github.com/PiyushKumarBharati)
