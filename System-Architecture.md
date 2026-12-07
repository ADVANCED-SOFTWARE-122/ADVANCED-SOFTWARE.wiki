# System Architecture

## 1. Overview

Qaryati is built using a layered architecture with five main .NET projects.

Each project has a defined responsibility, separating HTTP communication, application logic, API contracts, domain models, and infrastructure concerns.

The solution consists of:

1. `Qaryati.Api`
2. `Qaryati.Application`
3. `Qaryati.Contracts`
4. `Qaryati.Domain`
5. `Qaryati.Infrastructure`

This structure improves maintainability, testability, and separation of concerns.

## 2. Architectural Layers

### 2.1 API Layer — `Qaryati.Api`

The API project is the entry point for external clients.

Its responsibilities include:

- Exposing RESTful HTTP endpoints.
- Handling incoming requests through controllers.
- Managing HTTP response behavior.
- Configuring authentication and authorization middleware.
- Providing Swagger/OpenAPI documentation.
- Handling application exceptions.

Important project components include:

- `Controllers/`
- `Auth/`
- `Exceptions/`
- `Program.cs`
- `appsettings.json`

### 2.2 Application Layer — `Qaryati.Application`

The Application project contains application services and coordinates the system's use cases.

Its responsibilities include:

- Implementing application-level operations.
- Coordinating services and repositories.
- Applying application validation.
- Implementing analytical algorithms and strategies.
- Handling background-job operations.
- Supporting data imports and processing.

Important functional areas include:

- `Services/`
- `Validation/`
- `Jobs/`
- `Imports/`
- `VillageGraph/`
- `Routes/`
- `Clustering/`

### 2.3 Contracts Layer — `Qaryati.Contracts`

The Contracts project defines the data structures exchanged through the API.

Its responsibilities include:

- Defining request DTOs.
- Defining response DTOs.
- Organizing API-facing data contracts.
- Providing enums used by API operations.

Important directories include:

- `DTO/Requests/`
- `DTO/Responses/`
- `Enums/`

Separating contracts from domain entities helps keep the external API representation independent of internal persistence models.

### 2.4 Domain Layer — `Qaryati.Domain`

The Domain project contains the core business concepts and domain models.

It represents the main entities and concepts managed by Qaryati.

Important domain areas include:

- Villages
- History
- Heritage
- Geography
- Population
- Background Jobs

The Domain layer provides the foundation for the application's business rules and data model.

### 2.5 Infrastructure Layer — `Qaryati.Infrastructure`

The Infrastructure project provides technical implementations and integrations required by the application.

Its responsibilities include:

- PostgreSQL database access.
- Entity Framework Core persistence.
- Repository implementations.
- ASP.NET Core Identity integration.
- Database migrations.
- Background-job processing.
- Google Maps integration.

Important components include:

- `Persistence/`
- `Repositories/`
- `Identity/`
- `Jobs/`
- `Imports/`
- `GoogleMaps/`
- `DependencyInjection.cs`

## 3. High-Level Architecture

The following diagram illustrates the logical responsibilities and request flow across the main projects.

```mermaid
flowchart TD
    Client[HTTP Client / Apidog / Swagger]
    API[Qaryati.Api]
    Contracts[Qaryati.Contracts]
    Application[Qaryati.Application]
    Domain[Qaryati.Domain]
    Infrastructure[Qaryati.Infrastructure]
    Database[(PostgreSQL)]

    Client --> API
    API --> Contracts
    API --> Application
    Application --> Domain
    Application --> Infrastructure
    Infrastructure --> Domain
    Infrastructure --> Database
```

The diagram represents the logical architecture. Actual project references and dependency injection registrations are defined by the solution implementation.

## 4. Request Processing Flow

A typical request follows this sequence:

1. A client sends an HTTP request to a versioned API endpoint.
2. The API controller receives and processes the request.
3. Request and response DTOs define the API data contracts.
4. The Application layer coordinates the requested operation.
5. Domain entities and business rules are used where required.
6. Repository abstractions provide access to persisted data.
7. Infrastructure implementations use Entity Framework Core and Npgsql to communicate with PostgreSQL.
8. The API returns the appropriate HTTP response.

## 5. Database and Persistence

Qaryati uses PostgreSQL as its relational database.

Entity Framework Core and Npgsql provide database access.

The main database context is:

`QaryatiDbContext`

Located at:

`src/Qaryati.Infrastructure/Persistence/QaryatiDbContext.cs`

Database schema changes are managed through Entity Framework Core migrations.

## 6. Background Processing

Qaryati includes a database-backed background processing system.

Its main components include:

- A hosted background worker.
- Persistent background-job records in PostgreSQL.
- Job handlers for supported operations.
- Job status and progress tracking.
- Retry and lease management.

The worker processes eligible jobs and stores their execution status and results.

Examples of background operations include bulk imports and governorate analytics processing.

## 7. External Integrations

The Infrastructure layer includes integration with the Google Maps Routes API.

This integration supports driving-route cost calculations when the required API configuration and credentials are available.

The project also uses built-in ASP.NET Core dependency injection to register and connect application services and infrastructure implementations.

## 8. Architectural Benefits

The layered structure provides several benefits:

- **Separation of Concerns:** Each project has a defined responsibility.
- **Maintainability:** Changes can be organized within the appropriate layer.
- **Testability:** Components can be tested through dedicated test projects.
- **Extensibility:** New functionality can be introduced without mixing unrelated responsibilities.
- **Contract Isolation:** API DTOs are separated from internal domain entities.
- **Infrastructure Isolation:** Database and external-service implementations are organized separately from application logic.

## 9. Related Documentation

- [[Home](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/System-Architecture/Home)](Home)
- [[Project Overview](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/System-Architecture/Project-Overview)](Project-Overview)
- [[Database Design](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/System-Architecture/Database-Design)](Database-Design)
- [[API Reference](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/System-Architecture/API-Reference)](API-Reference)
- [[Authentication & Authorization](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/System-Architecture/Authentication-and-Authorization)](Authentication-and-Authorization)
- [[Testing & CI/CD](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/System-Architecture/Testing-and-CI-CD)](Testing-and-CI-CD)
- [[Installation & Setup](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/System-Architecture/Installation-and-Setup)](Installation-and-Setup)