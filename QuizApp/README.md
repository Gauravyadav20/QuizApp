# QuizApp

## Overview

QuizApp is a backend REST API built with **Spring Boot** for creating and managing quizzes. It allows questions to be stored in a database, grouped into randomized quizzes by category, served to a client, and scored based on submitted answers. The project is currently a **backend-only** service — it exposes JSON REST endpoints and does not include a frontend client.

## Key Features

- CRUD operations for quiz questions (add, update, delete, fetch all, fetch by category)
- Random quiz generation: pick a given number of random questions from a category and bundle them into a quiz
- Fetch quiz questions in a "safe" format for the client (`QuestionWrapper`) that excludes the correct answer
- Submit user responses and get back the number of correct answers
- Data persistence via Spring Data JPA / MySQL, with a native SQL query for random question selection

## Technologies / Tech Stack

- **Java 17**
- **Spring Boot 4.1.0**
    - `spring-boot-starter-data-jpa`
    - `spring-boot-starter-webmvc`
    - `spring-boot-starter-data-jpa-test` (test scope)
    - `spring-boot-starter-webmvc-test` (test scope)
- **MySQL** (`mysql-connector-j` driver)
- **Hibernate** (`MySQLDialect`) as the JPA provider
- **Lombok** (`@Data`, `@RequiredArgsConstructor`) to reduce boilerplate
- **Maven** (with the Maven Wrapper, `mvnw` / `mvnw.cmd`) as the build tool
- **JUnit 5** (`spring-boot-starter-test` style context-load test)

## Architecture and Project Structure

The project follows a standard layered Spring Boot architecture: **Controller → Service → DAO (Repository) → Database**.

```
QuizApp/
├── mvnw, mvnw.cmd              # Maven wrapper scripts
├── pom.xml                     # Maven project/dependency configuration
├── src/
│   ├── main/
│   │   ├── java/com/example/QuizApp/
│   │   │   ├── QuizAppApplication.java      # Spring Boot entry point
│   │   │   ├── controller/
│   │   │   │   ├── QuestionController.java  # REST endpoints under /question
│   │   │   │   └── QuizController.java      # REST endpoints under /quiz
│   │   │   ├── service/
│   │   │   │   ├── QuestionService.java     # Business logic for questions
│   │   │   │   └── QuizService.java         # Business logic for quiz creation/scoring
│   │   │   ├── dao/
│   │   │   │   ├── QuestionDao.java         # JPA repository for Question
│   │   │   │   └── QuizDao.java             # JPA repository for Quiz
│   │   │   └── model/
│   │   │       ├── Question.java            # Question entity
│   │   │       ├── Quiz.java                # Quiz entity (ManyToMany with Question)
│   │   │       ├── QuestionWrapper.java     # DTO sent to client (no answer field)
│   │   │       └── Response.java            # DTO for a user's submitted answer
│   │   └── resources/
│   │       └── application.properties       # Spring/DB configuration
│   └── test/
│       └── java/com/example/QuizApp/
│           └── QuizAppApplicationTests.java  # Spring context load test
```

## Prerequisites

- **Java Development Kit (JDK) 17** or later
- **Maven** (or use the included Maven Wrapper, so a local Maven install is not strictly required)
- **MySQL Server** (8.0+ recommended, since the driver config targets MySQL 8)

## Installation and Setup

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd QuizApp
   ```
2. Ensure a MySQL server is running and accessible.
3. Configure the database connection (see [Database Configuration](#database-configuration) below).
4. Build the project:
   ```bash
   ./mvnw clean install
   ```

## Database Configuration

The application uses **MySQL** with **Spring Data JPA/Hibernate**. Configuration lives in `src/main/resources/application.properties`:

```properties
spring.application.name=QuizApp

spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.datasource.url=jdbc:mysql://localhost:3306/quizdb
spring.datasource.username=root
spring.datasource.password=<your-mysql-password>

spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect
```

- The database name expected is **`quizdb`**. Create it in MySQL before starting the app:
  ```sql
  CREATE DATABASE quizdb;
  ```
- `spring.jpa.hibernate.ddl-auto=update` means Hibernate will automatically create/update the `question` and `quiz` tables (and the join table for the `Quiz`–`Question` many-to-many relationship) based on the entity classes — no manual schema/migration scripts are needed.

> ⚠️ **Security note:** The database username and password are currently hardcoded in `application.properties` (including a plaintext MySQL password committed to the file). It is strongly recommended to remove real credentials from this file and instead load them via environment variables or a `.env`/external config, especially before pushing to a public repository.

## Environment Variables

The project does not currently use externalized environment variables — all configuration (including DB credentials) is set directly in `application.properties`. If desired, this can be refactored to reference environment variables, e.g.:

```properties
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
```

## How to Run the Backend

Using the Maven Wrapper:

```bash
./mvnw spring-boot:run
```

Or build a JAR and run it directly:

```bash
./mvnw clean package
java -jar target/QuizApp-0.0.1-SNAPSHOT.jar
```

By default, the application starts on **`http://localhost:8080`** (default Spring Boot port; no custom `server.port` is set).

## How to Run the Frontend

This repository does not contain a frontend application — it is a Spring Boot REST API only. The endpoints below can be consumed by any client of your choice (Postman, curl, a custom web/mobile frontend, etc.).

## API Endpoints

### Question Controller — base path `/question`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/question/allQuestions` | Get all questions |
| GET | `/question/category/{category}` | Get questions by category |
| POST | `/question/add` | Add a new question (JSON body) |
| PUT | `/question/update/{id}` | Update an existing question by ID |
| DELETE | `/question/delete/{id}` | Delete a question by ID |

### Quiz Controller — base path `/quiz`

| Method | Endpoint | Description |
|---|---|---|
| POST | `/quiz/create?category={category}&numQ={numQ}&title={title}` | Create a quiz with `numQ` random questions from `category` |
| GET | `/quiz/get/{id}` | Get the questions for a quiz (without correct answers) |
| POST | `/quiz/submit/{id}` | Submit a list of responses and get the score |

### Example Request Bodies

**Add a question** — `POST /question/add`
```json
{
  "questionTitle": "What is the capital of France?",
  "option1": "Berlin",
  "option2": "Madrid",
  "option3": "Paris",
  "option4": "Rome",
  "rightAnswer": "Paris",
  "difficultylevel": "Easy",
  "category": "Geography"
}
```

**Submit a quiz** — `POST /quiz/submit/{id}`
```json
[
  { "id": 1, "response": "Paris" },
  { "id": 2, "response": "Option B" }
]
```

## Authentication / Security

The project does **not** currently implement authentication or authorization (no Spring Security dependency is present in `pom.xml`). All endpoints are open/unauthenticated. This should be considered before deploying the application publicly, and is listed as a suggested future improvement below.

## Docker Setup

No Docker configuration (`Dockerfile` / `docker-compose.yml`) is currently included in this project.

## Example Usage

Using `curl` to create a quiz and fetch its questions:

```bash
# 1. Create a quiz with 5 random "Geography" questions
curl -X POST "http://localhost:8080/quiz/create?category=Geography&numQ=5&title=World Capitals"

# 2. Fetch the questions for quiz with id=1
curl http://localhost:8080/quiz/get/1

# 3. Submit answers for quiz id=1
curl -X POST http://localhost:8080/quiz/submit/1 \
  -H "Content-Type: application/json" \
  -d '[{"id":1,"response":"Paris"},{"id":2,"response":"Rome"}]'
```

## Screenshots

_Add screenshots or API response examples here (e.g., Postman collection screenshots)._

<!-- 
![Screenshot 1](path/to/screenshot1.png)
![Screenshot 2](path/to/screenshot2.png)
-->

## Future Improvements

- Add authentication/authorization (e.g., Spring Security + JWT)
- Externalize database credentials via environment variables instead of hardcoding them in `application.properties`
- Add a frontend client to consume the API
- Add input validation and more robust error handling/response codes
- Add Docker support for containerized deployment
- Add pagination/filtering for question and quiz listing endpoints
- Expand automated test coverage (currently only a basic context-load test exists)

## Author

_Add your name and contact/portfolio links here._