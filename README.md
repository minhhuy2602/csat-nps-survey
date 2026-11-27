# CSAT/NPS Customer Satisfaction Survey System

**Course Project – Track SE**

## 1. Project Overview

The CSAT/NPS Customer Satisfaction Survey System is a web-based application developed to create and manage customer satisfaction surveys.

The system supports two survey types:

- **CSAT (Customer Satisfaction Score):** Measures customer satisfaction using a score from 1 to 5. Scores of 4–5 are considered satisfied.
- **NPS (Net Promoter Score):** Measures customer loyalty using a score from 0 to 10. Scores of 9–10 are Promoters, while scores of 0–6 are Detractors.

The application helps users manage surveys, collect customer feedback, and view survey results.

## 2. Main Features

### Survey Management
- Create new surveys.
- View the survey list and survey details.
- Update survey information.
- Delete surveys.
- Validate survey information and dates.

### Customer Response Management
- Submit customer responses to surveys.
- View responses associated with a survey.
- Update customer responses.
- Delete customer responses.
- Validate CSAT and NPS scores.

### Survey Results
- Calculate the CSAT satisfaction rate.
- Calculate the NPS score.
- Display survey results.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Java | Main programming language |
| Spring Boot | Backend application framework |
| Spring MVC | Web request handling |
| Spring Data JPA | Database access |
| Hibernate | ORM |
| Thymeleaf | Server-side HTML rendering |
| PostgreSQL | Relational database |
| Maven | Project and dependency management |
| JUnit 5 | Unit testing |
| Mockito | Mocking dependencies in unit tests |

## 4. Project Architecture

The application follows a layered architecture:

```text
src/main/java/com/example/demoo/
│
├── controller/
│   └── HomeController.java
│
├── model/
│   ├── Survey.java
│   └── SurveyResponse.java
│
├── repository/
│   ├── SurveyRepository.java
│   └── SurveyResponseRepository.java
│
├── service/
│   ├── SurveyService.java
│   └── SurveyResponseService.java
│
└── DemooApplication.java
```

### Layer Responsibilities

- **Controller Layer:** Handles HTTP requests and communicates with the Service Layer.
- **Service Layer:** Implements business logic and validates survey and response data.
- **Repository Layer:** Communicates with the database through Spring Data JPA.
- **Model Layer:** Defines the application's data entities.

### Database Entities

The system contains two main entities:

- `Survey`: Stores survey information such as name, type, description, start date, and end date.
- `SurveyResponse`: Stores customer feedback, including customer name, score, comment, and submission time.

Relationship: One Survey can have multiple SurveyResponses.

## 5. Prerequisites

Install the following software before running the application:

- Java JDK compatible with the project configuration.
- PostgreSQL.
- Git (optional, for cloning the repository).

## 6. Database Configuration

Create a PostgreSQL database:

```sql
CREATE DATABASE csat_nps;
```

The application uses the following default database configuration:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/csat_nps
spring.datasource.username=${DB_USERNAME:postgres}
spring.datasource.password=${DB_PASSWORD:}
spring.jpa.hibernate.ddl-auto=update
```

Set your PostgreSQL credentials before running the application.

For example, in PowerShell:

```powershell
$env:DB_USERNAME="postgres"
$env:DB_PASSWORD="your_password"
```

Replace `your_password` with your actual PostgreSQL password.

## 7. How to Run the Application

### Step 1: Clone the repository

```bash
git clone https://github.com/minhhuy2602/csat-nps-survey.git
```

### Step 2: Open the project directory

```bash
cd csat-nps-survey
```

### Step 3: Run the application

On Windows PowerShell:

```powershell
.\mvnw.cmd spring-boot:run
```

### Step 4: Open the application

Open your browser and visit:

```text
http://localhost:8080
```

## 8. Running Unit Tests

Run all tests using Maven:

```powershell
.\mvnw.cmd clean test
```

The project currently has 27 successful tests:

| Test Class | Test Cases |
|---|---:|
| DemooApplicationTests | 1 |
| SurveyServiceTest | 10 |
| SurveyResponseServiceTest | 16 |
| **Total** | **27** |

Latest test result: 27 tests passed, 0 failures, 0 errors.

## 9. Project Structure

```text
csat-nps-survey/
│
├── src/
│   ├── main/
│   │   ├── java/com/example/demoo/
│   │   │   ├── controller/
│   │   │   ├── model/
│   │   │   ├── repository/
│   │   │   ├── service/
│   │   │   └── DemooApplication.java
│   │   │
│   │   └── resources/
│   │       ├── templates/
│   │       └── application.properties
│   │
│   └── test/java/com/example/demoo/
│       ├── DemooApplicationTests.java
│       └── service/
│           ├── SurveyServiceTest.java
│           └── SurveyResponseServiceTest.java
│
├── .mvn/
├── mvnw
├── mvnw.cmd
├── pom.xml
├── README.md
├── erd.drawio.drawio
├── usecase.drawio.drawio
└── architecture.drawio.drawio
```

## 10. Project Diagrams

The repository includes the following design diagrams:

- ERD Diagram: Describes the database entities and relationships.
- Use Case Diagram: Describes the main system functions.
- Architecture Diagram: Illustrates the layered application architecture.

## 11. Author

**Project:** CSAT/NPS Customer Satisfaction Survey System  
**Course:** Track SE  
**Repository:** https://github.com/minhhuy2602/csat-nps-survey
