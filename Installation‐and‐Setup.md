# Installation & Setup

## 1. Overview

This guide explains how to set up and run the Qaryati project in a local development environment.

Qaryati is built using ASP.NET Core and .NET 10, with PostgreSQL as its relational database.

## 2. Prerequisites

Before starting, make sure the following tools are installed:

| Tool | Purpose |
|---|---|
| Git | Cloning and managing the source code. |
| .NET 10 SDK | Building and running the application. |
| PostgreSQL | Relational database management. |
| Docker Desktop | Running containerized services. |
| IDE or Code Editor | Visual Studio, Visual Studio Code, or JetBrains Rider. |

## 3. Clone the Repository

Clone the project repository:

```bash
git clone https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE.git
```

Navigate to the project directory:

```bash
cd ADVANCED-SOFTWARE/Qaryati
```

## 4. Configure Environment Variables

The project includes an example environment configuration file.

Create your local environment configuration from the example:

```bash
cp .env.example .env
```

On Windows Command Prompt, you can use:

```cmd
copy .env.example .env
```

Update the `.env` file with the appropriate values for your local environment.

**Important:** Never commit `.env` or production credentials to the repository. Use `.env.example` to document the required configuration keys without exposing their values.

## 5. Start the Database

Qaryati uses PostgreSQL for persistent data storage.

The project includes Docker Compose configuration for running the required services.

Start the services:

```bash
docker compose up -d
```

Check the running containers:

```bash
docker compose ps
```

Make sure the database container is running before proceeding.

## 6. Apply Database Migrations

After configuring the database connection and starting PostgreSQL, apply the Entity Framework Core migrations to the intended local development database.

Use the migration configuration and startup project defined by the solution.

Do not run development migrations against the shared production database.

## 7. Run the Application

Build the solution:

```bash
dotnet build Qaryati.slnx
```

Run the API using the configured launch profile or the appropriate project:

```bash
dotnet run --project src/Qaryati.Api
```

The application will start using the configured environment and launch settings.

## 8. Access Swagger

Once the API is running, open Swagger to explore and test the available endpoints.

Local development:

```text
http://localhost:8080/swagger
```

Production deployment:

http://besho122.runasp.net/

The production Swagger interface is available only if enabled in the deployed environment.

## 9. Running Tests

To execute the solution's automated tests:

```bash
dotnet test Qaryati.slnx
```

To run tests using the Release configuration:

```bash
dotnet test Qaryati.slnx --configuration Release
```

Review the test output to identify failed tests and investigate any reported errors.

## 10. Troubleshooting

### Database Connection Issues

- Verify that PostgreSQL is running.
- Check the database connection settings in `.env`.
- Confirm that the configured database credentials are correct.
- Ensure the database is reachable from the API.

### Docker Issues

- Make sure Docker Desktop is running.
- Check container status using `docker compose ps`.
- Review container logs using:

```bash
docker compose logs
```

### Build or Test Failures

- Verify that the .NET 10 SDK is installed.
- Restore the solution dependencies:

```bash
dotnet restore Qaryati.slnx
```

- Build the solution again and review the reported errors.

## 11. Related Documentation

- [[Home](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Home)](Home)
- [[Project Overview](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Project-Overview)](Project-Overview)
- [[System Architecture](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/System-Architecture)](System-Architecture)
- [[Database Design](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Database-Design)](Database-Design)
- [[API Reference](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/API-Reference)](API-Reference)
- [[Authentication & Authorization](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Authentication-and-Authorization)](Authentication-and-Authorization)
- [[Testing & CI/CD](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Testing-and-CI-CD)](Testing-and-CI-CD)