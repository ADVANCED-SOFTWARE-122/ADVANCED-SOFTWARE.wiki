# System Architecture

## 1. Overview

Qaryati is organized into four main .NET projects, each responsible for a specific part of the application:

- **Qaryati.Api**
- **Qaryati.Application**
- **Qaryati.Domain**
- **Qaryati.Infrastructure**

This separation helps organize the codebase, isolate responsibilities, and make the system easier to maintain and extend.

## 2. Architectural Layers

### 2.1 API Layer — `Qaryati.Api`

The API layer is the entry point for external clients.

Its responsibilities include:

- Exposing RESTful HTTP endpoints.
- Receiving and processing HTTP requests.
- Handling request and response models.
- Applying authentication and authorization requirements.
- Returning appropriate HTTP responses.

Controllers expose the project's functionality through versioned API routes, such as `/api/v1/villages` and `/api/v1/analytics`.

### 2.2 Application Layer — `Qaryati.Application`

The Application layer contains application-level operations and coordinates the execution of use cases.

Its responsibilities include:

- Organizing application workflows.
- Coordinating operations between the API and domain functionality.
- Applying application-level validation and processing.
- Supporting the implementation of the system's features.

### 2.3 Domain Layer — `Qaryati.Domain`

The Domain layer represents the core concepts of the Qaryati system.

It contains the domain models and business concepts related to Palestinian villages and their associated information.

Examples of domain concepts include:

- Villages
- Village locations
- Village relationships
- Population records
- Economic activities
- Public facilities
- Historical events
- Heritage information

### 2.4 Infrastructure Layer — `Qaryati.Infrastructure`

The Infrastructure layer handles technical implementations and external dependencies required by the application.

Its responsibilities include:

- Database connectivity and persistence.
- Entity Framework Core integration.
- PostgreSQL database operations.
- Database migrations.
- Infrastructure services required by the application.

## 3. High-Level Architecture

The following diagram illustrates the logical responsibilities and interaction between the main application components.

```mermaid
flowchart TD
    Client[External Client]
    API[Qaryati.Api]
    Application[Qaryati.Application]
    Domain[Qaryati.Domain]
    Infrastructure[Qaryati.Infrastructure]
    Database[(PostgreSQL Database)]

    Client --> API
    API --> Application
    Application --> Domain
    Application --> Infrastructure
    Infrastructure --> Database
```

The diagram represents the logical architecture of the system. The exact project references and dependency-injection configuration are defined by the implementation.

## 4. Request Processing Flow

A typical API request follows this general sequence:

1. A client sends an HTTP request to an API endpoint.
2. The API layer receives the request through the appropriate controller.
3. Authentication and authorization requirements are evaluated when applicable.
4. The application layer coordinates the requested operation.
5. Domain concepts and business rules are used where required.
6. Infrastructure components perform database operations when persistence is needed.
7. The result is returned through the API as an HTTP response.

## 5. Data Persistence

Qaryati uses PostgreSQL as its relational database.

Entity Framework Core is used to interact with the database and manage schema changes through migrations.

The Infrastructure project contains the database-related implementation, while the other layers work with the application's domain and operations.

## 6. Architectural Benefits

The separation of responsibilities provides several benefits:

- **Maintainability:** Changes can be organized within the relevant project.
- **Separation of Concerns:** Each layer has a defined responsibility.
- **Extensibility:** New features can be added without unnecessarily mixing unrelated functionality.
- **Testability:** Application components can be tested independently where their dependencies allow it.
- **Organization:** The codebase remains structured as the system grows.

## 7. Related Documentation

- [[Home](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Home)](Home)
- [[Project Overview](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Project-Overview)](Project-Overview)
- [[Database Design](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Database-Design)](Database-Design)
- [[API Reference](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/API-Reference)](API-Reference)
- [[Authentication & Authorization](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Authentication-and-Authorization)](Authentication-and-Authorization)
- [[Installation & Setup](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Installation-and-Setup)](Installation-and-Setup)
- [[Testing & CI/CD](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Testing-and-CI-CD)](Testing-and-CI-CD)