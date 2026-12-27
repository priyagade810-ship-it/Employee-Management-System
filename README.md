
# Employee Management System

## Project Overview
The Employee Management System is a full-stack web application developed to manage employee information efficiently. It allows users to perform basic employee management operations through a React-based frontend connected to a Spring Boot backend and MySQL database.

## Features
- Add new employee details.
- View the list of employees.
- Update existing employee information.
- Delete employee records.
- RESTful APIs for backend communication.
- Global exception handling for managing application errors.
- MySQL database integration.

## Technologies Used

**Frontend**
- React JS
- HTML
- CSS
- JavaScript

**Backend**
- Java
- Spring Boot
- Spring Data JPA
- REST APIs

**Database**
- MySQL

**Tools**
- IntelliJ IDEA
- VS Code
- Postman
- Git
- GitHub

## Project Structure

```text
Employee-Management-System/
│
├── react-frontend/
│
├── springboot-backend/
│
└── README.md
```

## Application Workflow

1. The user interacts with the React frontend.
2. The frontend sends HTTP requests to the Spring Boot backend.
3. Spring Boot processes the requests using REST APIs.
4. Spring Data JPA communicates with the MySQL database.
5. The backend returns the response to the frontend.
6. The frontend displays the updated information.

## How to Run the Project

### Prerequisites
- Java JDK 17
- Node.js and npm
- MySQL
- Maven
- VS Code or IntelliJ IDEA

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Run the Backend

Open the `springboot-backend` folder.

Configure your MySQL database connection in `application.properties`.

Then run:

```bash
mvn spring-boot:run
```

### 3. Run the Frontend

Open another terminal and navigate to:

```bash
cd react-frontend
```

Install dependencies:

```bash
npm install
```

Start the React application:

```bash
npm start
```

## API Testing
Postman is used to test REST APIs and verify HTTP responses.

## Exception Handling
Global exception handling is implemented in the Spring Boot backend to handle application errors centrally.

## Learning Outcomes
- Understanding of full-stack application development.
- Practical experience with Java and Spring Boot.
- Understanding of REST API integration.
- Database connectivity using MySQL.
- Frontend and backend communication.
- API testing using Postman.
- Version control using Git and GitHub.

## Author
**Priya Gade**

