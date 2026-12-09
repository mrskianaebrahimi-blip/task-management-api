
# Activity 7: Storage Architecture

## 1. Overview

This activity focuses on designing a suitable storage architecture for the Task Management API project.

The proposed architecture uses three database technologies:

- PostgreSQL
- Redis
- MongoDB

Each technology is selected based on its specific storage capabilities and application requirements.

## 2. Activity Objectives

- Designing a storage architecture.
- Identifying primary, cache, and variable data.
- Comparing SQL and NoSQL storage technologies.
- Explaining the reasons for selecting each database.
- Improving data management and application scalability.

## 3. Project Documents

This activity contains three main documents:

| File | Description |
|---|---|
| Storage-Architecture.md | Storage architecture design and diagrams |
| Database-Comparison.md | Technical comparison of PostgreSQL, Redis, and MongoDB |
| Data-Classification.md | Classification of primary, cache, and variable data |

## 4. Proposed Storage Architecture

| Technology | Responsibility |
|---|---|
| PostgreSQL | Primary application data |
| Redis | Cache and temporary data |
| MongoDB | Flexible documents and activity logs |

## 5. Data Classification

### Primary Data
Stored in PostgreSQL.

Examples:
- Users
- Tasks
- Projects
- Task Status

### Cache Data
Stored in Redis.

Examples:
- Frequently accessed tasks
- User sessions
- Recent query results

### Variable Data
Stored in MongoDB.

Examples:
- Activity logs
- Task metadata
- Custom fields
- Event details

## 6. Expected Benefits

- Improved application performance.
- Reliable primary data storage.
- Flexible data management.
- Reduced database workload.
- Better scalability and maintainability.

## 7. Conclusion

The proposed architecture combines PostgreSQL, Redis, and MongoDB to provide an organized storage solution for the Task Management API.

Each database has a specific responsibility, allowing the system to manage structured, temporary, and flexible data efficiently.
