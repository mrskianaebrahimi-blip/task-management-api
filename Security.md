# API Security

## Overview

Security protects the API and its users from unauthorized access.

## Security Measures

- Use HTTPS for secure communication.
- Validate all user inputs.
- Protect sensitive information.
- Use authentication tokens.
- Prevent unauthorized access.
- Never store passwords as plain text.

## Data Protection

User information must be stored securely.

## Access Control

Only authorized users can access protected resources.


## Role-Based Access Control (RBAC)

The API uses Role-Based Access Control (RBAC) to manage user permissions.

### Admin
- Full access to all API resources.
- Create, read, update, and delete users.
- Create, read, update, and delete all tasks.
- Manage roles and permissions.

### Manager
- View team members and their tasks.
- Create and assign tasks to team members.
- Update and delete tasks within their team.
- Monitor task progress.

### Member
- View their own tasks.
- Create new tasks.
- Update their own tasks.
- Delete their own tasks.
- Cannot manage users or change roles.

### Permission Summary

| Action | Admin | Manager | Member |
|---|---|---|---|
| Manage Users | Yes | No | No |
| View All Tasks | Yes | Team Only | No |
| Create Tasks | Yes | Yes | Yes |
| Update Tasks | Yes | Team Tasks | Own Tasks |
| Delete Tasks | Yes | Team Tasks | Own Tasks |
| Manage Roles | Yes | No | No |

## Sensitive API Endpoints

The following endpoints are currently implemented in the backend.

| Endpoint | Method | Security Level | Security Requirement |
|---|---|---|---|
| / | GET | Low | No authentication required |
| /api/tasks | GET | Medium-High | Authentication and authorization should be required |

### Security Analysis

**1. GET /**
- Returns the API server status.
- Does not expose sensitive information.
- No authentication is required.

**2. GET /api/tasks**
- Returns the list of tasks.
- May expose private task information.
- Should be protected against unauthorized access.
- Authentication and role-based authorization should be implemented.

### Implementation Status

The current backend only implements two GET endpoints.

Login, registration, user management, and task modification endpoints are not currently implemented.

The security requirements described above are recommendations for improving the API.
