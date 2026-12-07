<html>
<body>
<!--StartFragment--><h1><span>Qaryati — Village Information and Analytics System</span></h1><p><span>Welcome to the official documentation of </span><strong><span>Qaryati</span></strong><span>.</span></p><p><span>Qaryati is a software project designed to organize, manage, and analyze information about Palestinian villages. The system provides structured access to village-related data through a versioned RESTful API.</span></p><h2><span>Project Overview</span></h2><p><span>The system brings together different categories of village information, including:</span></p><ul><li><p><span>Village information and alternative names.</span></p></li><li><p><span>Geographic locations and relationships between villages.</span></p></li><li><p><span>Population records and demographic analytics.</span></p></li><li><p><span>Historical events and heritage sites.</span></p></li><li><p><span>Public facilities and economic activities.</span></p></li><li><p><span>Information sources and village images.</span></p></li></ul><h2><span>Key Features</span></h2><ul><li><p><strong><span>Village Management:</span></strong><span> Create, retrieve, update, and manage village information.</span></p></li><li><p><strong><span>Geographic Services:</span></strong><span> Search village locations and explore geographic relationships.</span></p></li><li><p><strong><span>Historical Documentation:</span></strong><span> Manage historical events, timelines, and heritage sites.</span></p></li><li><p><strong><span>Population Analytics:</span></strong><span> Explore population records, density, comparisons, and forecasts.</span></p></li><li><p><strong><span>Graph Analysis:</span></strong><span> Analyze village relationships using graph traversal and connectivity operations.</span></p></li><li><p><strong><span>Route Optimization:</span></strong><span> Calculate optimized routes between selected locations.</span></p></li><li><p><strong><span>Authentication and Authorization:</span></strong><span> Secure API operations using JWT authentication and role-based access control.</span></p></li><li><p><strong><span>Analytics:</span></strong><span> Generate reports and geographic insights.</span></p></li></ul><h2><span>Technology Stack</span></h2>
Component | Technology
-- | --
Backend | ASP.NET Core Web API
Framework | .NET 10
Database | PostgreSQL
ORM | Entity Framework Core
Authentication | ASP.NET Core Identity & JWT
API Documentation | Swagger / OpenAPI
Containerization | Docker & Docker Compose
Automated Testing | xUnit
CI/CD | GitHub Actions

<h2><span>Documentation</span></h2><p><span>Explore the following sections to understand the system:</span></p><ol start="1"><li><p><a href="Project-Overview"><span>Project Overview</span></a></p></li><li><p><a href="System-Architecture"><span>System Architecture</span></a></p></li><li><p><a href="Database-Design"><span>Database Design</span></a></p></li><li><p><a href="API-Reference"><span>API Reference</span></a></p></li><li><p><a href="Authentication-and-Authorization"><span>Authentication and Authorization</span></a></p></li><li><p><a href="Installation-and-Setup"><span>Installation and Setup</span></a></p></li><li><p><a href="Testing-and-CI-CD"><span>Testing and CI/CD</span></a></p></li><li><p><a href="Contributing"><span>Contributing Guidelines</span></a></p></li></ol><h2><span>Repository Structure</span></h2><p><span>The main application source code is organized under the </span><code><span>Qaryati</span></code><span> directory.</span></p><pre><code><span>Qaryati/
├── src/
│   ├── Qaryati.Api/
│   ├── Qaryati.Application/
│   ├── Qaryati.Domain/
│   └── Qaryati.Infrastructure/
├── tests/
├── Qaryati.slnx
├── Dockerfile
└── compose.yaml</span></code></pre><h2><span>Project Repository</span></h2><p><a href="https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE"><span>ADVANCED-SOFTWARE Repository</span></a></p><div><hr></div><p><em><span>This Wiki serves as the technical documentation for the Qaryati project and is maintained alongside its development.</span></em></p><!--EndFragment-->
</body>
</html># Qaryati — Village Information and Analytics System

Welcome to the official documentation of **Qaryati**.

Qaryati is a software project designed to organize, manage, and analyze information about Palestinian villages. The system provides structured access to village-related data through a versioned RESTful API.

## Project Overview

The system brings together different categories of village information, including:

- Village information and alternative names.
- Geographic locations and relationships between villages.
- Population records and demographic analytics.
- Historical events and heritage sites.
- Public facilities and economic activities.
- Information sources and village images.

## Key Features

- **Village Management:** Create, retrieve, update, and manage village information.
- **Geographic Services:** Search village locations and explore geographic relationships.
- **Historical Documentation:** Manage historical events, timelines, and heritage sites.
- **Population Analytics:** Explore population records, density, comparisons, and forecasts.
- **Graph Analysis:** Analyze village relationships using graph traversal and connectivity operations.
- **Route Optimization:** Calculate optimized routes between selected locations.
- **Authentication and Authorization:** Secure API operations using JWT authentication and role-based access control.
- **Analytics:** Generate reports and geographic insights.

## Technology Stack

| Component | Technology |
|---|---|
| Backend | ASP.NET Core Web API |
| Framework | .NET 10 |
| Database | PostgreSQL |
| ORM | Entity Framework Core |
| Authentication | ASP.NET Core Identity & JWT |
| API Documentation | Swagger / OpenAPI |
| Containerization | Docker & Docker Compose |
| Automated Testing | xUnit |
| CI/CD | GitHub Actions |

## Documentation

Explore the following sections to understand the system:

1. [[Project Overview](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Project-Overview)](Project-Overview)
2. [[System Architecture](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/System-Architecture)](System-Architecture)
3. [[Database Design](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Database-Design)](Database-Design)
4. [[API Reference](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/API-Reference)](API-Reference)
5. [[Authentication and Authorization](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Authentication-and-Authorization)](Authentication-and-Authorization)
6. [[Installation and Setup](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Installation-and-Setup)](Installation-and-Setup)
7. [[Testing and CI/CD](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Testing-and-CI-CD)](Testing-and-CI-CD)
8. [[Contributing Guidelines](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Contributing)](Contributing)

## Repository Structure

The main application source code is organized under the `Qaryati` directory.

```text
Qaryati/
├── src/
│   ├── Qaryati.Api/
│   ├── Qaryati.Application/
│   ├── Qaryati.Domain/
│   └── Qaryati.Infrastructure/
├── tests/
├── Qaryati.slnx
├── Dockerfile
└── compose.yaml
```

## Project Repository

[[ADVANCED-SOFTWARE Repository](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE)](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE)

---

*This Wiki serves as the technical documentation for the Qaryati project and is maintained alongside its development.*