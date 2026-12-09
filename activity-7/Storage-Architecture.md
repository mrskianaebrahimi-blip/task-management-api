
# Activity 7: Storage Architecture

## 1. Introduction

This activity presents the storage architecture for the Task Management API project.

The proposed architecture uses three different storage technologies:
- PostgreSQL for primary data storage.
- Redis for caching and temporary data.
- MongoDB for flexible and variable data storage.

## 2. Storage Architecture Overview

The system uses three storage layers to manage different types of information efficiently.

### 2.1 PostgreSQL - Primary Storage

PostgreSQL is used as the main relational database.

Responsibilities:
- Storing user information.
- Storing tasks and projects.
- Managing relationships between database tables.
- Maintaining data consistency and integrity.

### 2.2 Redis - Cache Storage

Redis is used as an in-memory data store to improve application performance.

Responsibilities:
- Caching frequently accessed data.
- Storing temporary information.
- Managing session data.
- Reducing repeated database queries.

### 2.3 MongoDB - Flexible Storage

MongoDB is used for data that requires a flexible document-based structure.

Responsibilities:
- Storing user activity logs.
- Managing variable application metadata.
- Storing flexible JSON-like documents.
- Supporting data with changing structures.

## 3. Storage Architecture Diagram

```mermaid
flowchart TD
    A[Client] --> B[Task Management API]
    B --> C[Storage Layer]

    C --> D[(PostgreSQL)]
    C --> E[(Redis)]
    C --> F[(MongoDB)]

    D --> G[Primary Data]
    E --> H[Cache Data]
    F --> I[Variable Data]
```

## 4. Data Classification

| Data Type | Storage Technology | Description |
|---|---|---|
| Users | PostgreSQL | User account information |
| Tasks | PostgreSQL | Task details and status |
| Projects | PostgreSQL | Project information |
| Cache | Redis | Frequently accessed data |
| Sessions | Redis | Temporary session information |
| Activity Logs | MongoDB | User activity records |
| Metadata | MongoDB | Flexible application data |

## 5. Data Flow

When a client sends a request, the API checks the Redis cache first.

- If the requested data exists in Redis, the API returns the cached result.
- If the data is not available in Redis, the API retrieves it from PostgreSQL.
- The retrieved data can then be stored in Redis for future requests.
- Activity logs can be stored separately in MongoDB.

### Data Flow Diagram

```mermaid
flowchart TD
    A[Client Request] --> B[Task Management API]
    B --> C{Check Redis Cache}

    C -->|Cache Hit| D[Return Cached Data]
    C -->|Cache Miss| E[Query PostgreSQL]

    E --> F[Update Redis Cache]
    F --> G[Return Response]

    B --> H[Activity Logging]
    H --> I[(MongoDB)]
```

## 6. Architecture Benefits

The proposed architecture provides several benefits:

1. Improved application performance through Redis caching.
2. Reliable storage of structured data using PostgreSQL.
3. Flexible storage of variable data using MongoDB.
4. Better separation of different data types.
5. Improved scalability and maintainability.

## 7. Conclusion

The proposed Storage Architecture combines PostgreSQL, Redis, and MongoDB to manage different types of application data.

PostgreSQL handles the primary relational data, Redis improves performance through caching, and MongoDB supports flexible data storage.

This architecture provides a structured and scalable storage solution for the Task Management API.
