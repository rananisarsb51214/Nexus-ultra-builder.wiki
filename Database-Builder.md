# Database Builder

The **Database Builder** is a core module of **Nexus Ultra Builder** that automatically designs, generates, and manages production-ready database architectures from natural language prompts. It supports SQL and NoSQL databases, schema generation, migrations, relationships, indexing, and ORM integration.

---

# Overview

Database Builder converts application requirements into optimized database schemas with best practices for scalability, security, and performance.

### Key Capabilities

- Prompt-to-Database
- Automatic Schema Design
- Entity Relationship Generation
- Database Migrations
- ORM Integration
- Seed Data Generation
- Performance Optimization

---

# Supported Databases

## SQL Databases

- PostgreSQL
- MySQL
- MariaDB
- SQLite
- Microsoft SQL Server

---

## NoSQL Databases

- MongoDB
- Firebase Firestore
- Redis
- DynamoDB

---

# ORM Support

- Prisma
- Drizzle ORM
- Sequelize
- TypeORM
- Mongoose

---

# Generated Components

- Database Schema
- Models
- Relationships
- Constraints
- Indexes
- Migrations
- Seed Files
- Database Configuration
- Connection Manager

---

# Relationship Types

- One-to-One
- One-to-Many
- Many-to-Many
- Self-Referencing
- Polymorphic (Framework Support)

---

# Automatic Features

- Primary Keys
- Foreign Keys
- UUID Support
- Soft Deletes
- Timestamps
- Unique Constraints
- Cascading Rules
- Index Optimization

---

# Database Generation Workflow

```text
User Prompt
      │
      ▼
Requirement Analysis
      │
      ▼
Entity Identification
      │
      ▼
Relationship Mapping
      │
      ▼
Schema Generation
      │
      ▼
Migration Generation
      │
      ▼
ORM Models
      │
      ▼
Seed Data
      │
      ▼
Validation
      │
      ▼
Production Database
```

---

# Example Prompt

## CRM Database

```text
Create a PostgreSQL database for a CRM with users, organizations, customers, leads, deals, activities, invoices, and role-based permissions using Prisma ORM.
```

---

## E-Commerce Database

```text
Generate a scalable e-commerce database with products, categories, inventory, customers, orders, payments, shipping, reviews, and coupons.
```

---

## AI SaaS Database

```text
Build a multi-tenant database for an AI SaaS platform with users, workspaces, projects, prompts, AI conversations, billing, subscriptions, and API keys.
```

---

# Example Project Structure

```text
database/
├── schema/
├── migrations/
├── seed/
├── models/
├── queries/
├── prisma/
├── scripts/
└── README.md
```

---

# Best Practices

- Use UUIDs for identifiers.
- Normalize data where appropriate.
- Add indexes to frequently queried fields.
- Enforce foreign key constraints.
- Keep migrations version-controlled.
- Use transactions for critical operations.
- Encrypt sensitive data.
- Perform regular backups.
- Monitor slow queries.

---

# Performance Features

- Query Optimization
- Connection Pooling
- Read Replicas
- Automatic Index Suggestions
- Pagination Support
- Caching with Redis
- Batch Operations

---

# Security Features

- Encrypted Connections (TLS)
- Role-Based Access Control (RBAC)
- Database Auditing
- Secret Management
- SQL Injection Protection
- Row-Level Security (RLS)
- Backup & Recovery

---

# Integrations

- Supabase
- Firebase
- PostgreSQL
- MySQL
- MongoDB
- Prisma
- Drizzle ORM
- Redis

---

# Related Documentation

- [[Architecture]]
- [[Project Structure]]
- [[API Builder]]
- [[Authentication]]
- [[Deployment]]
- [[Supabase]]
- [[PostgreSQL]]
- [[Firebase]]