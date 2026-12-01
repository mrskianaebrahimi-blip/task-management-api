# Task Management API

## Introduction

A RESTful API designed to manage tasks and support user-related operations.

This project demonstrates API documentation, backend development using Node.js and Express, Docker containerization, test case design, CI/CD concepts, and API security documentation.

## Project Features

### Implemented Features

- REST API server
- API health/status endpoint
- Task listing endpoint
- JSON responses
- Docker containerization
- Docker image creation and execution

### Documented and Planned Features

- Task creation, reading, updating, and deletion
- User management
- Authentication and authorization
- Role-Based Access Control (RBAC)
- Error handling and security improvements
- Automated testing and CI/CD

**Note:** Documented or planned features should not be considered implemented backend functionality unless they have been developed and tested.

## Activity 3 – API Documentation

This activity focuses on documenting the API structure, endpoints, authentication concepts, database design, error handling, and testing requirements.

### Documentation

- [API Contract](API-Contract.md)
- [API Examples](Examples.md)
- [Error Handling](Error-Handling.md)
- [Authentication](Authentication.md)
- [Database Design](Database.md)
- [Testing](Testing.md)
- [Security](Security.md)
- [Changelog](CHANGELOG.md)

## Activity 4 – Dockerized Backend

The backend is developed using Node.js and Express.

### Features

- REST API server
- Dockerfile configuration
- Docker image creation
- Container execution
- Port mapping

Backend files are available in the [backend-project](backend-project/) directory.

### Docker Commands

Build the Docker image:

```bash
docker build -t task-management-api ./backend-project
```

Run the container:

```bash
docker run -d -p 3000:3000 --name task-api-container task-management-api
```

Check running containers:

```bash
docker ps
```

Test the API:

```bash
curl http://localhost:3000/
```

```bash
curl http://localhost:3000/api/tasks
```

## Activity 5 – Testing and CI/CD

This activity covers test case design, CI/CD pipeline structure, test failure handling, and the relationship between Docker and CI/CD.

### Documentation

- [Test Cases](activity-5/Test-Cases.md)
- [CI/CD Pipeline](activity-5/CI-CD-Pipeline.md)
- [Docker and CI/CD Relationship](activity-5/Docker-CI-CD.md)

### Main Topics

- Software testing
- Test case design
- Continuous Integration (CI)
- Continuous Delivery and Deployment (CD)
- Automated testing
- Pipeline execution
- Test failure handling
- Docker integration

## Activity 6 – API Security

This activity focuses on identifying potential security risks, defining security requirements, reviewing access control policies, and preparing security test cases for the Task Management API.

### Security Documentation

| File | Description |
|---|---|
| [Security Policies](Security.md) | API security requirements, access control, and RBAC |
| [Security Risk Assessment](SECURITY-RISKS.md) | Identification and analysis of potential security risks |
| [Security Test Cases](SECURITY-TEST-CASES.md) | Planned security tests and expected results |
| [Security Review](SECURITY-REVIEW.md) | Overall security review and recommendations |

### Security Topics

- Authentication and Authorization
- Role-Based Access Control (RBAC)
- Data Protection
- Input Validation
- SQL Injection Prevention
- Rate Limiting
- Sensitive Data Protection
- Security Testing

**Note:** The security documents describe proposed requirements and improvements. Advanced security features have not yet been implemented in the current backend.

## Technologies

- Node.js
- Express.js
- REST API
- HTTP
- JSON
- Docker
- Git and GitHub
- CI/CD
- Markdown

## Project Structure

```text
task-management-api/
│
├── backend-project/
│   ├── Dockerfile
│   └── ...
│
├── activity-5/
│   ├── Test-Cases.md
│   ├── CI-CD-Pipeline.md
│   └── Docker-CI-CD.md
│
├── API-Contract.md
├── Examples.md
├── Error-Handling.md
├── Authentication.md
├── Database.md
├── Testing.md
├── Security.md
├── CHANGELOG.md
│
├── SECURITY-RISKS.md
├── SECURITY-TEST-CASES.md
├── SECURITY-REVIEW.md
│
└── README.md
```

## Project Status

| Activity | Description | Status |
|---|---|---|
| Activity 3 | API Documentation | Completed |
| Activity 4 | Dockerized Backend | Completed |
| Activity 5 | Testing and CI/CD Documentation | Completed |
| Activity 6 | API Security Documentation | Completed |

## Conclusion

The Task Management API project demonstrates the process of designing, documenting, developing, containerizing, testing, and evaluating the security of a RESTful API.

Each activity contributes to improving the project's documentation, development workflow, and understanding of software engineering practices.
