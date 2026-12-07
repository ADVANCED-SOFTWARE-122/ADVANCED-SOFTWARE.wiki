# Database Design

## 1. Overview

Qaryati uses PostgreSQL as its relational database management system.

Entity Framework Core is used as the Object-Relational Mapper (ORM), with Npgsql as the PostgreSQL database provider.

The database stores information related to Palestinian villages, including geographic, demographic, historical, economic, cultural, and administrative data.

The main database context is:

`QaryatiDbContext`

Located in:

`src/Qaryati.Infrastructure/Persistence/QaryatiDbContext.cs`

## 2. Database Environments

Qaryati uses separate database environments for development, testing, and production.

| Environment | Database | Purpose |
|---|---|---|
| Local Development | PostgreSQL | Local development and debugging. |
| Docker Development | PostgreSQL 17 | Containerized local development. |
| Production | Neon PostgreSQL | Persistent production data. |
| Automated Tests | Test-specific configuration and fixtures | Isolated testing. |

The production database is hosted on Neon and connected to the deployed application on MonsterASP.NET.

**Important:** Local development and automated tests should not modify production data.

## 3. Main Data Domains

The database supports the following functional areas.

| Data Domain | Description |
|---|---|
| Villages | Core village information, descriptions, and governorates. |
| Village Names | Official and alternative village names. |
| Geographic Locations | Geographic coordinates and location information. |
| Village Images | Images associated with villages. |
| Village Relationships | Relationships between villages. |
| Historical Events | Historical records and events. |
| Heritage | Heritage sites and preservation-related information. |
| Population | Population records and demographic information. |
| Public Facilities | Public facilities associated with villages. |
| Economic Activities | Economic activities associated with villages. |
| Information Sources | Sources used to document village information. |
| Identity | Application users, roles, and authentication-related records. |
| Background Jobs | Persistent records for asynchronous application operations. |

These domains represent the main persisted areas of the application. Exact table names and relationships are defined by the EF Core model and migrations.

## 4. Entity Framework Core

Entity Framework Core manages database persistence and schema evolution.

The Infrastructure project contains the persistence implementation.

Main components:

- `QaryatiDbContext`
- Entity configurations
- Repository implementations
- EF Core migrations
- PostgreSQL integration through Npgsql

The Application layer uses the relevant application abstractions to work with persisted data without directly managing database connections.

## 5. Database Migrations

Qaryati uses Entity Framework Core migrations to track and apply database schema changes.

The migrations are maintained in:

`src/Qaryati.Infrastructure/Persistence/Migrations/`

### Important Migrations

| Migration | Purpose |
|---|---|
| `20261026073818_InitialCreate` | Initial database schema. |
| `20261026074633_AddUniqueVillageSlug` | Adds unique village slug configuration. |
| `20261027143605_AddIdentity` | Adds Identity-related database structures. |
| `20261028121141_FixVillageNameSource` | Fixes the village name/source relationship. |
| `20261028185704_AddVillageImages` | Adds village image support. |
| `20261113161049_AddHistoricalEventSource` | Adds historical event source support. |
| `20261125072930_ConfigureVillageRelationships` | Configures village relationships. |
| `20261202065704_AddGovernorateAnalyticsViews` | Adds governorate analytics materialized views. |
| `20261204105727_AddBackgroundJobs` | Adds persistent background-job storage, constraints, and indexes. |

This list documents the migrations identified in the repository README. Always inspect the actual migration directory and target database history before applying changes.

## 6. Materialized Views

Qaryati uses PostgreSQL materialized views to support governorate-level analytics.

The analytics migration introduces:

- `governorate_analytics`
- `governorate_facility_distribution`

These views store the results of analytical queries and use unique indexes.

Materialized views require refresh operations when their underlying data changes.

The application includes a governorate analytics background-job handler to support this processing.

## 7. Background Jobs Database

Qaryati includes persistent background-job functionality.

The `BackgroundJobs` table stores information required to manage asynchronous operations.

Its stored information includes:

- Job metadata.
- Job payload.
- Execution status.
- Progress information.
- Retry counts.
- Lease tracking.
- Completion information.
- Owner and idempotency-key information.

Database constraints and indexes support job management and processing.

The background worker uses PostgreSQL to retrieve and process eligible jobs while maintaining their execution state.

## 8. Database Migration Commands

The following commands are useful when working with the database.

### List migrations

```bash
dotnet ef migrations list \
  --project src/Qaryati.Infrastructure \
  --startup-project src/Qaryati.Api
```

### Check pending model changes

```bash
dotnet ef migrations has-pending-model-changes \
  --project src/Qaryati.Infrastructure \
  --startup-project src/Qaryati.Api
```

### Generate an idempotent SQL script

```bash
dotnet ef migrations script --idempotent \
  --project src/Qaryati.Infrastructure \
  --startup-project src/Qaryati.Api \
  --output migrations.sql
```

### Apply migrations

```bash
dotnet ef database update \
  --project src/Qaryati.Infrastructure \
  --startup-project src/Qaryati.Api
```

Always verify the configured connection string before applying migrations.

## 9. Production Database Safety

The production database contains persistent application data.

Before applying production schema changes:

1. Verify the target database connection.
2. Back up or create an appropriate Neon database branch.
3. Inspect pending migrations.
4. Review the generated SQL script.
5. Confirm that the changes are compatible with existing data.
6. Apply the changes through the approved deployment procedure.
7. Verify the resulting schema and application behavior.

Never reset production migration history or delete migration records without understanding their relationship to the actual database schema.

Production credentials and connection strings must never be committed to GitHub.

## 10. Data Integrity

The database uses relational structures and constraints to help maintain data consistency.

Depending on the entity and migration configuration, these include:

- Primary keys.
- Foreign keys.
- Unique constraints.
- Indexes.
- Relationship configurations.

EF Core migrations provide a version-controlled way to evolve the database schema alongside application development.

## 11. Related Documentation

- [[Home](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Database-Design/Home)](Home)
- [[Project Overview](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Database-Design/Project-Overview)](Project-Overview)
- [[System Architecture](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Database-Design/System-Architecture)](System-Architecture)
- [[API Reference](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Database-Design/API-Reference)](API-Reference)
- [[Installation & Setup](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Database-Design/Installation-and-Setup)](Installation-and-Setup)
- [[Testing & CI/CD](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Database-Design/Testing-and-CI-CD)](Testing-and-CI-CD)
- [[Deployment & Hosting](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Database-Design/Deployment-and-Hosting)](Deployment-and-Hosting)