# Deployment & Hosting

## 1. Overview

Qaryati is deployed as a publicly accessible web API.

The production application is hosted at:

**Production URL:** http://besho122.runasp.net/

The deployment makes the API accessible over the internet without requiring developers to run the application locally.

## 2. Production Environment

| Item | Details |
|---|---|
| Application | Qaryati Web API |
| Hosting Provider | MonsterASP.NET (RunASP) |
| Production URL | http://besho122.runasp.net/ |
| API Base Path | `/api/v1` |
| Backend Framework | ASP.NET Core / .NET 10 |
| Database | PostgreSQL |

## 3. Accessing the Deployed Application

The production application can be accessed through:

http://besho122.runasp.net/

API endpoints follow the versioned route structure:

```text
http://besho122.runasp.net/api/v1
```

Swagger documentation may also be available at:

http://besho122.runasp.net/swagger

Its availability depends on the application's production configuration.

## 4. Deployment Configuration

The production environment requires appropriate configuration for:

- Database connectivity.
- Application environment settings.
- Authentication and JWT configuration.
- Required application secrets.
- Hosting and runtime compatibility.

Production configuration values must be maintained securely and must not be committed to the public GitHub repository.

## 5. Database Connectivity

Qaryati uses PostgreSQL for persistent data storage.

The deployed application must be configured with valid database connection settings.

Database credentials and connection strings should be stored in secure hosting configuration rather than source code.

Database migrations should be reviewed and applied carefully when updating the production schema.

## 6. Updating the Deployment

A typical deployment update involves:

1. Implementing and reviewing the required code changes.
2. Building the application.
3. Running automated tests.
4. Verifying the configured GitHub Actions checks.
5. Preparing the production deployment.
6. Applying any required database changes safely.
7. Publishing the updated application.
8. Verifying that the deployed API is functioning correctly.

The exact deployment procedure depends on the hosting configuration and publishing method used by the project.

## 7. Production Verification

After deployment, the following checks are recommended:

- Confirm that the application URL is reachable.
- Verify that the API responds to expected requests.
- Test important public endpoints.
- Verify authentication and authorization on protected endpoints.
- Confirm database connectivity.
- Check application logs for startup or runtime errors.
- Verify that required features continue to work after deployment.

## 8. Security Considerations

Production deployment should follow these security practices:

- Never expose database passwords or JWT signing keys.
- Use HTTPS whenever supported by the hosting environment.
- Keep production secrets outside the repository.
- Restrict access to administrative operations.
- Avoid exposing sensitive application details through error responses.
- Back up production data before significant database changes.
- Apply database migrations carefully.

## 9. Deployment Limitations and Configuration

The hosting provider, runtime configuration, database location, deployment automation, and publishing procedure should be documented according to the actual production setup.

The existence of a public application URL does not necessarily mean that deployment is automated through GitHub Actions.

## 10. Related Documentation

- [[Home](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Home)](Home)
- [[Project Overview](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Project-Overview)](Project-Overview)
- [[System Architecture](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/System-Architecture)](System-Architecture)
- [[Database Design](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Database-Design)](Database-Design)
- [[API Reference](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/API-Reference)](API-Reference)
- [[Authentication & Authorization](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Authentication-and-Authorization)](Authentication-and-Authorization)
- [[Installation & Setup](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Installation-and-Setup)](Installation-and-Setup)
- [[Testing & CI/CD](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Testing-and-CI-CD)](Testing-and-CI-CD)
- [[Contributing](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Contributing)](Contributing)