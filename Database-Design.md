# Database Design

## 1. Overview

Qaryati uses **PostgreSQL** as its relational database management system.

The database stores and organizes information about Palestinian villages and their related geographic, demographic, historical, economic, and heritage data.

Entity Framework Core is used for database access and schema management.

## 2. Main Data Areas

The database is organized around several main areas of information.

| Data Area | Description |
|---|---|
| Village Management | Core information about villages. |
| Geographic Information | Village locations and geographic data. |
| Village Names | Official and alternative village names. |
| Village Relationships | Relationships between villages. |
| Population | Population records and demographic information. |
| Economic Activities | Economic activities associated with villages. |
| Public Facilities | Facilities and services available in villages. |
| Historical Events | Historical events associated with villages. |
| Heritage | Heritage sites and related information. |
| Information Sources | Sources used to document village information. |
| Village Images | Images associated with villages. |

## 3. Entity Relationships

The village is the central concept in the database.

Several types of information are associated with individual villages, allowing the system to retrieve and analyze data from different perspectives.

The following diagram illustrates the conceptual organization of the data. It is not intended to represent every database column or exact foreign-key constraint.

```mermaid
erDiagram
    VILLAGE ||--o{ VILLAGE_NAME : has
    VILLAGE ||--o{ VILLAGE_LOCATION : has
    VILLAGE ||--o{ POPULATION_RECORD : has
    VILLAGE ||--o{ ECONOMIC_ACTIVITY : has
    VILLAGE ||--o{ PUBLIC_FACILITY : has
    VILLAGE ||--o{ HISTORICAL_EVENT : has
    VILLAGE ||--o{ VILLAGE_IMAGE : has
    VILLAGE ||--o{ VILLAGE_RELATIONSHIP : participates
    VILLAGE ||--o{ HERITAGE_SITE : contains
```

## 4. Data Organization

### 4.1 Village Information

The village is the central record around which most of the system's information is organized.

The system supports additional information associated with villages, including names, locations, images, and relationships.

### 4.2 Geographic Data

Geographic information supports location-based features and geographic analysis.

It is used by functionality such as:

- Village geographic search.
- Geographic clustering.
- Geographic anomaly detection.
- Route and relationship analysis.

### 4.3 Population Data

Population records provide demographic information associated with villages.

This data supports population-related functionality, including:

- Population analytics.
- Population density.
- Population forecasting.

### 4.4 Historical and Heritage Data

Historical events and heritage information help document the historical and cultural background of villages.

### 4.5 Economic and Public Service Data

Economic activities and public facilities provide additional information about the economic and service-related characteristics of villages.

## 5. Database Technology

| Component | Technology |
|---|---|
| Database Management System | PostgreSQL |
| Object-Relational Mapping | Entity Framework Core |
| Schema Management | EF Core Migrations |
| Database Access | Infrastructure Layer |

## 6. Database Migrations

Qaryati uses Entity Framework Core migrations to manage database schema changes.

Migrations provide a versioned history of database structure updates.

When the database model changes, a migration can be created and applied to update the database schema.

Developers should apply migrations to their intended development database and avoid applying experimental migrations to shared or production databases without coordination.

## 7. Data Integrity

The relational database model helps maintain consistency between related records.

Entity relationships and database constraints are used where defined by the implementation to protect data integrity.

## 8. Related Documentation

- [[Home](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Home)](Home)
- [[Project Overview](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Project-Overview)](Project-Overview)
- [[System Architecture](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/System-Architecture)](System-Architecture)
- [[API Reference](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/API-Reference)](API-Reference)
- [[Installation & Setup](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Installation-and-Setup)](Installation-and-Setup)