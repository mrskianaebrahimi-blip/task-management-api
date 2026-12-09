
# Activity 7: Data Classification

## 1. Introduction

This document classifies the data used in the Task Management API into three main categories:

1. Primary Data
2. Cache Data
3. Variable Data

Each category is assigned to an appropriate storage technology based on its structure, access requirements, and persistence needs.

## 2. Primary Data

**Storage Technology: PostgreSQL**

Primary data represents the main and essential information of the application.

### Examples

- Users
- Tasks
- Projects
- Task Status
- User Assignments

### Characteristics

- Requires persistent storage.
- Maintains data consistency and integrity.
- Supports relationships between entities.
- Acts as the main source of truth.

## 3. Cache Data

**Storage Technology: Redis**

Cache data consists of temporary information used to improve application performance.

### Examples

- Frequently accessed tasks.
- User sessions.
- Recent query results.
- Temporary application data.

### Characteristics

- Provides fast data access.
- Can have an expiration time (TTL).
- Can be regenerated from the primary database.
- Reduces repeated database queries.
- Is not the primary source of truth.

## 4. Variable Data

**Storage Technology: MongoDB**

Variable data consists of information that may have flexible or changing document structures.

### Examples

- User Activity Logs.
- Task Metadata.
- Custom Fields.
- Event Details.

### Characteristics

- Supports flexible document structures.
- Allows different fields in different documents.
- Supports JSON-like data.
- Is suitable for variable application metadata.

## 5. Data Classification Table

| Data Category | Storage | Examples | Persistence |
|---|---|---|---|
| Primary Data | PostgreSQL | Users, Tasks, Projects | Persistent |
| Cache Data | Redis | Cached Tasks, Sessions | Temporary |
| Variable Data | MongoDB | Activity Logs, Metadata | Persistent |

## 6. Data Management Process

When a user creates a new task:

1. The task information is stored in PostgreSQL.
2. Frequently accessed task information may be cached in Redis.
3. The task creation event can be recorded in MongoDB.

When a task is updated:

1. The primary record is updated in PostgreSQL.
2. Related cached data is invalidated or refreshed.
3. The update event can be recorded in MongoDB.

## 7. Data Classification Diagram

```mermaid
flowchart TD
    A[Task Management API] --> B{Data Classification}

    B --> C[Primary Data]
    B --> D[Cache Data]
    B --> E[Variable Data]

    C --> F[(PostgreSQL)]
    D --> G[(Redis)]
    E --> H[(MongoDB)]

    F --> I[Users, Tasks, Projects]
    G --> J[Sessions, Cached Tasks]
    H --> K[Activity Logs, Metadata]
```

## 8. Conclusion

Data classification helps the application manage information efficiently.

PostgreSQL stores essential application data, Redis handles temporary cached information, and MongoDB stores flexible documents and activity logs.

Separating these categories improves data management, application performance, and system maintainability.
