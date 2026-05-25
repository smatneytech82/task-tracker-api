# Task Tracker API

## Overview

This project is a RESTful Task Tracker API designed to manage tasks through standard CRUD operations. The application was built to strengthen backend development skills, API design, database interaction, and understanding of real-world application workflows.

The API allows users to create, update, retrieve, and delete tasks while demonstrating practical experience with backend logic, data handling, and software architecture concepts.

---

## Features

- Create new tasks
- Retrieve task information
- Update existing tasks
- Delete tasks
- RESTful API architecture
- Structured request and response handling
- Database integration
- Error handling and validation
- Organized backend application structure

---

## Technologies Used

- Java
- Spring Boot *(adjust if needed)*
- REST API Development
- SQL / Database Integration
- Git & GitHub
- Object-Oriented Programming (OOP)
- JSON Data Handling

---

## Skills Demonstrated

This project demonstrates experience with:

- Backend development
- RESTful API architecture
- CRUD operations
- Database interaction and data persistence
- Request/response handling
- Debugging and troubleshooting
- Application structure and workflow design
- Version control using Git/GitHub

---

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/tasks` | Retrieve all tasks |
| GET | `/tasks/{id}` | Retrieve a specific task |
| POST | `/tasks` | Create a new task |
| PUT | `/tasks/{id}` | Update an existing task |
| DELETE | `/tasks/{id}` | Delete a task |

*(Adjust endpoints if your routes differ.)*

---

## Installation

Clone the repository:

```bash
git clone https://github.com/smatneytech82/task-tracker-api.git
```

Navigate to the project directory:

```bash
cd task-tracker-api
```

Run the application:

```bash
./mvnw spring-boot:run
```

*(Adjust command if you are not using Maven/Spring Boot.)*

---

## Usage

Example API request:

```http
POST /tasks
Content-Type: application/json
```

Example JSON body:

```json
{
  "title": "Complete cybersecurity lab",
  "status": "In Progress"
}
```

Example response:

```json
{
  "id": 1,
  "title": "Complete cybersecurity lab",
  "status": "In Progress"
}
```

---

## Project Goals

The purpose of this project was to:

- Build practical backend development experience
- Learn REST API design principles
- Improve database and CRUD operation skills
- Strengthen debugging and troubleshooting abilities
- Practice organizing scalable application logic

---

## Future Improvements

Potential future enhancements include:

- User authentication and authorization
- JWT security implementation
- Task priorities and deadlines
- Search and filtering functionality
- API documentation with Swagger/OpenAPI
- Docker containerization
- Cloud deployment
- Frontend integration

---

## Screenshots

_Add screenshots or API testing images here once available._

Example:

```markdown
![API Screenshot](images/api-test.png)
```

---

## Author

### Shannon Matney

GitHub:  
https://github.com/smatneytech82

LinkedIn:  
https://linkedin.com/in/shannon-matney-115680392
