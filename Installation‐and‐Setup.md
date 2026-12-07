# Installation & Setup

## 1. Overview

This guide explains how to set up and run the Qaryati project in a local development environment.

Qaryati is built using ASP.NET Core Web API and .NET 10, with PostgreSQL as its database.

There are two supported ways to run the application:

1. **Local .NET Setup:** Run the API directly using the .NET SDK and a PostgreSQL database.
2. **Docker Setup:** Run the application and PostgreSQL using Docker Compose.

## 2. Prerequisites

Before starting, make sure the following tools are installed.

| Tool | Purpose |
|---|---|
| Git | Clone and manage the repository |
| .NET 10 SDK | Build and run the application |
| PostgreSQL | Database for local development |
| Docker Desktop | Required for the Docker setup |
| Docker Compose | Manage application and database containers |
| IDE or Code Editor | Visual Studio, Visual Studio Code, or JetBrains Rider |

For the Docker setup, a local PostgreSQL installation is not required because Docker Compose provides a PostgreSQL container.

## 3. Clone the Repository

Clone the project repository:

```bash
git clone https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE.git
```

Navigate to the Qaryati project directory:

```bash
cd ADVANCED-SOFTWARE/Qaryati
```

## 4. Restore Dependencies

Restore the NuGet packages:

```bash
dotnet restore Qaryati.slnx
```

Build the solution:

```bash
dotnet build Qaryati.slnx
```

These commands restore the project dependencies and compile the solution.

# 5. Local .NET Setup

This approach runs the API directly on the development machine.

## 5.1. Configure PostgreSQL

Make sure a PostgreSQL server is running and that a local database is available.

The application uses the following connection string configuration key:

```text
ConnectionStrings:QaryatiDatabase
```

Configure it using .NET User Secrets:

```bash
dotnet user-secrets set "ConnectionStrings:QaryatiDatabase" "Host=localhost;Port=5432;Database=qaryati;Username=qaryati;Password=YOUR_LOCAL_PASSWORD" --project src/Qaryati.Api
```

Replace the example database credentials with the credentials configured in your local PostgreSQL installation.

## 5.2. Configure JWT

Configure a local JWT signing key:

```bash
dotnet user-secrets set "Jwt:Key" "REPLACE_WITH_A_SECURE_RANDOM_SIGNING_KEY_AT_LEAST_32_CHARACTERS" --project src/Qaryati.Api
```

Do not use this example value as a production signing key.

## 5.3. Run the Application

Start the API using the HTTP launch profile:

```bash
dotnet run --project src/Qaryati.Api --launch-profile http
```

The local development endpoints are:

| Resource | URL |
|---|---|
| API Base URL | `http://localhost:5107` |
| Swagger UI | `http://localhost:5107/swagger` |
| OpenAPI JSON | `http://localhost:5107/swagger/v1/swagger.json` |

The HTTPS launch profile is configured separately and uses port `7111` when the development HTTPS certificate is available.

# 6. Docker Setup

Docker Compose provides an alternative environment that runs the API and PostgreSQL in containers.

The project includes Docker Compose configuration for:

- PostgreSQL 17 database service.
- ASP.NET Core API service.
- Persistent database storage through a Docker volume.

## 6.1. Configure Environment Variables

Create a local `.env` file from the provided example:

```bash
cp .env.example .env
```

Configure the required local values in `.env`:

```env
POSTGRES_PASSWORD=YOUR_LOCAL_DATABASE_PASSWORD
Jwt__Key=YOUR_LOCAL_SECURE_SIGNING_KEY
Jwt__Issuer=Qaryati
Jwt__Audience=QaryatiClients
```

Use local development values only. Do not commit `.env` or production secrets to the repository.

## 6.2. Start PostgreSQL

Start the database service:

```bash
docker compose up -d db
```

This starts the PostgreSQL container and creates the persistent database volume.

## 6.3. Apply Database Migrations

The Docker setup uses an idempotent SQL migration script.

Generate the script:

```bash
dotnet ef migrations script --idempotent \
  --project src/Qaryati.Infrastructure \
  --startup-project src/Qaryati.Api \
  --output migrations-local.sql
```

Apply the generated script to the Docker database:

```bash
docker exec -i qaryati-db \
  psql -v ON_ERROR_STOP=1 -U qaryati -d qaryati < migrations-local.sql
```

After successful execution, remove the temporary script:

```bash
rm migrations-local.sql
```

The migration script is generated from the project's EF Core migrations.

## 6.4. Start the API

Build and start the API container:

```bash
docker compose up -d --build api
```

The Docker environment exposes the API at:

| Resource | URL |
|---|---|
| API Base URL | `http://localhost:8080` |
| Swagger UI | `http://localhost:8080/swagger` |

## 6.5. Stop the Docker Environment

Stop the containers:

```bash
docker compose down
```

This stops and removes the containers while preserving the database volume.

**Important:** The following command also removes Docker volumes and permanently deletes the local database data stored in those volumes:

```bash
docker compose down -v
```

Use it only when you intentionally want to remove the local Docker database data.

# 7. Configuration Reference

The application supports configuration through application settings, environment variables, and .NET User Secrets.

| Configuration | Description |
|---|---|
| `ConnectionStrings__QaryatiDatabase` | PostgreSQL connection string |
| `Jwt__Key` | JWT signing key |
| `Jwt__Issuer` | JWT issuer |
| `Jwt__Audience` | JWT audience |
| `Jwt__ExpirationMinutes` | JWT expiration period |
| `SeedAdmin__Email` | Initial administrator email configuration |
| `SeedAdmin__Password` | Initial administrator password configuration |
| `GoogleMaps__ApiKey` | Google Maps API key |
| `GoogleMaps__RoutesApiUrl` | Google Maps Routes API URL |
| `Swagger__Enabled` | Controls Swagger availability outside Development |
| `ASPNETCORE_ENVIRONMENT` | ASP.NET Core execution environment |

The documented default JWT expiration period is 60 minutes.

Environment variables use double underscores (`__`) to represent configuration hierarchy.

For example:

```text
Jwt:Key
```

becomes:

```text
Jwt__Key
```

# 8. Database Information

Qaryati uses:

- PostgreSQL as the relational database.
- Entity Framework Core as the ORM.
- Npgsql as the PostgreSQL provider.
- EF Core migrations for schema management.

The main database context is:

```text
src/Qaryati.Infrastructure/Persistence/QaryatiDbContext.cs
```

Database migrations are maintained in the Infrastructure project.

For further details, see the [[Database Design](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Installation%E2%80%90and%E2%80%90Setup/Database-Design)](Database-Design) page.

# 9. Running Tests

The solution includes automated test projects.

Run the complete test suite using:

```bash
dotnet test Qaryati.slnx
```

To run tests using the Release configuration:

```bash
dotnet test Qaryati.slnx --configuration Release
```

For more information about the testing strategy and continuous integration, see [[Testing & CI/CD](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Installation%E2%80%90and%E2%80%90Setup/Testing-&-CI-CD)](Testing-&-CI-CD).

# 10. Troubleshooting

### Database Connection Errors

- Verify that PostgreSQL is running.
- Check the configured database name, username, password, host, and port.
- Confirm that the application is using the intended connection string.

### Docker Database Not Ready

Check the database container:

```bash
docker ps
```

Inspect its logs:

```bash
docker logs qaryati-db
```

### Port Already in Use

If the application cannot start because a port is already occupied, check whether another application or container is using the configured port.

### Swagger Is Not Available

- Verify that the application started successfully.
- Confirm that you are using the correct URL for the selected execution method.
- Check the Swagger configuration and the ASP.NET Core environment.

# 11. Important Notes

- Use .NET 10 SDK for the development environment.
- Keep local and production configuration separate.
- Never commit passwords, JWT signing keys, or API keys.
- Use HTTPS when transmitting credentials or authentication tokens.
- Do not run destructive database or Docker volume commands unless you understand their effect.
- Apply database migrations carefully, especially when working with a shared or production database.

## 12. Related Documentation

- [[Project Overview](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Installation%E2%80%90and%E2%80%90Setup/Project-Overview)](Project-Overview)
- [[System Architecture](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Installation%E2%80%90and%E2%80%90Setup/System-Architecture)](System-Architecture)
- [[Database Design](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Installation%E2%80%90and%E2%80%90Setup/Database-Design)](Database-Design)
- [[API Reference](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Installation%E2%80%90and%E2%80%90Setup/API-Reference)](API-Reference)
- [[Authentication & Authorization](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Installation%E2%80%90and%E2%80%90Setup/Authentication-&-Authorization)](Authentication-&-Authorization)
- [[Testing & CI/CD](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Installation%E2%80%90and%E2%80%90Setup/Testing-&-CI-CD)](Testing-&-CI-CD)