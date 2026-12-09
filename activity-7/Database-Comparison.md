
# Activity 7: Database Technology Comparison

## 1. Introduction

This document compares PostgreSQL, Redis, and MongoDB and explains why each technology is suitable for the Task Management API storage architecture.

## 2. Technology Comparison

| Feature | PostgreSQL | Redis | MongoDB |
|---|---|---|---|
| Database Type | Relational SQL | In-Memory Data Store | NoSQL Document |
| Data Structure | Tables and Rows | Key-Value | Documents |
| Data Relationships | Strong | Limited | Flexible |
| Transaction Support | ACID | Limited Transactions | ACID Transactions |
| Main Purpose | Primary Storage | Caching | Flexible Storage |
| Data Querying | SQL | Redis Commands | MongoDB Query Language |

## 3. PostgreSQL

PostgreSQL is selected as the primary database.

### Reasons for Selection

- Supports relational data structures.
- Provides ACID transactions.
- Maintains data integrity.
- Supports complex queries and relationships.
- Suitable for structured application data.

### Example Data

- Users
- Tasks
- Projects
- Task Status

## 4. Redis

Redis is selected as the caching solution.

### Reasons for Selection

- Provides very fast data access.
- Stores data primarily in memory.
- Reduces repeated database queries.
- Supports expiration using TTL.
- Improves API response performance.

### Example Data

```text
Key: task:101
Value: {"title":"Complete Project","status":"Pending"}
TTL: 300 seconds
```

## 5. MongoDB

MongoDB is selected for flexible and variable data storage.

### Reasons for Selection

- Uses flexible document-based storage.
- Supports JSON-like documents.
- Handles data with changing structures.
- Suitable for activity logs and metadata.
- Supports flexible application data models.

### Example Document

```json
{
  "userId": 15,
  "action": "task_updated",
  "taskId": 101,
  "details": {
    "oldStatus": "Pending",
    "newStatus": "Completed"
  }
}
```

## 6. Why These Technologies Were Selected

Each technology has a different responsibility:

- PostgreSQL manages the primary application data.
- Redis improves performance through caching.
- MongoDB stores flexible and variable information.

Using these technologies allows the application to manage different data types efficiently.

## 7. Conclusion

PostgreSQL, Redis, and MongoDB provide different storage capabilities.

PostgreSQL is suitable for reliable relational data, Redis is suitable for high-speed caching, and MongoDB is suitable for flexible document-based information.

Combining these technologies creates a flexible and scalable storage architecture for the Task Management API.
