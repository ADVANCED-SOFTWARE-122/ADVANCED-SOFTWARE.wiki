# Contributing

## 1. Overview

Contributions to Qaryati are welcome. The project follows a collaborative development workflow designed to maintain code quality, consistency, and architectural integrity.

Contributors are encouraged to participate in:

- Implementing new features.
- Fixing bugs and resolving issues.
- Improving existing services and API endpoints.
- Enhancing geographical and analytical functionality.
- Writing and improving automated tests.
- Updating technical documentation.

## 2. Repository

The source code is maintained in the following GitHub repository:

[[ADVANCED-SOFTWARE](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE)](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE)

The main application is located in the `Qaryati/` directory.

## 3. Development Prerequisites

Before contributing, make sure you have:

- Git.
- .NET 10 SDK.
- An IDE or code editor.
- PostgreSQL for local database development.
- Docker Desktop and Docker Compose if using the containerized setup.

Refer to [[Installation & Setup](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Contributing/Installation-&-Setup)](Installation-&-Setup) for environment configuration instructions.

## 4. Getting Started

Clone the repository:

```bash
git clone https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE.git
```

Navigate to the project directory:

```bash
cd ADVANCED-SOFTWARE/Qaryati
```

Restore dependencies:

```bash
dotnet restore Qaryati.slnx
```

Build the solution:

```bash
dotnet build Qaryati.slnx
```

Configure the required local settings before running the application.

## 5. Branching Strategy

The project uses Git branches to organize development and protect important code.

The main branches are:

| Branch | Purpose |
|---|---|
| `main` | Main stable integration branch |
| `develop` | Development and feature integration branch |

For new work, create a dedicated branch instead of committing directly to a protected branch.

Recommended branch naming conventions:

| Branch Type | Example |
|---|---|
| Feature | `feature/village-search` |
| Bug Fix | `fix/population-calculation` |
| Documentation | `docs/update-api-reference` |
| Refactoring | `refactor/village-service` |

## 6. Development Workflow

Follow this workflow when contributing:

### Step 1: Update Your Local Repository

```bash
git checkout develop
git pull origin develop
```

### Step 2: Create a Branch

```bash
git checkout -b feature/your-feature-name
```

Use a descriptive branch name that reflects the intended change.

### Step 3: Implement Your Changes

Make changes within the appropriate project layer.

The solution follows a layered architecture:

- `Qaryati.Api`: HTTP endpoints and API configuration.
- `Qaryati.Application`: Application services and use cases.
- `Qaryati.Contracts`: Request and response DTOs.
- `Qaryati.Domain`: Domain entities and business rules.
- `Qaryati.Infrastructure`: Database access and external integrations.

Avoid placing business logic directly inside API controllers when it belongs in the Application or Domain layers.

### Step 4: Validate Your Changes

Restore dependencies:

```bash
dotnet restore Qaryati.slnx
```

Check code formatting:

```bash
dotnet format Qaryati.slnx --verify-no-changes
```

Build the solution:

```bash
dotnet build Qaryati.slnx --configuration Release
```

Run automated tests:

```bash
dotnet test Qaryati.slnx --configuration Release
```

Resolve any relevant failures before submitting your changes.

### Step 5: Commit Your Changes

Use clear and descriptive commit messages.

Examples:

```text
feat: add village search functionality
fix: correct population growth calculation
docs: update installation guide
test: add village service unit tests
refactor: improve repository implementation
```

### Step 6: Push Your Branch

```bash
git push -u origin feature/your-feature-name
```

### Step 7: Open a Pull Request

Open a Pull Request on GitHub targeting the appropriate integration branch.

Include:

- A clear title.
- A description of the changes.
- The reason for the changes.
- Relevant screenshots or API examples when applicable.
- Testing performed.
- Any important configuration or migration notes.

## 7. Code Quality Guidelines

Contributors should follow these general guidelines:

- Maintain the existing layered architecture.
- Use meaningful names for classes, methods, variables, and properties.
- Keep methods focused on a clear responsibility.
- Avoid unnecessary duplication.
- Use dependency injection for application dependencies.
- Keep API request and response contracts organized in the Contracts project.
- Apply validation to incoming requests where appropriate.
- Handle errors consistently.
- Avoid committing generated build files and local environment secrets.

## 8. Database Changes and Migrations

Database schema changes should be implemented through Entity Framework Core migrations.

When introducing a database change:

1. Update the relevant domain or persistence configuration.
2. Create an appropriate migration.
3. Review the generated migration.
4. Verify that the migration works in a local development environment.
5. Include relevant migration information in the Pull Request.

Never modify production database schemas manually as a substitute for the project's migration workflow.

For more information, see [[Database Design](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Contributing/Database-Design)](Database-Design).

## 9. Testing Requirements

Changes should be accompanied by appropriate automated tests whenever applicable.

The solution contains five test projects:

- `Qaryati.Api.IntegrationTests`
- `Qaryati.Application.UnitTests`
- `Qaryati.ArchitectureTests`
- `Qaryati.Domain.UnitTests`
- `Qaryati.Infrastructure.IntegrationTests`

Run the complete test suite before submitting a Pull Request:

```bash
dotnet test Qaryati.slnx --configuration Release
```

GitHub Actions also performs automated validation through the project's CI workflow.

## 10. Pull Request Review

Pull Requests are part of the project's collaborative development process.

Before merging, contributors should ensure that:

- The changes are relevant to the project.
- The code follows the existing architecture.
- Required automated checks pass.
- Database changes are documented.
- Documentation is updated when necessary.
- No passwords, tokens, or private configuration values are included.

The protected `main` branch helps maintain controlled integration of changes.

## 11. Documentation Contributions

Documentation improvements are also valuable contributions.

Contributors can help maintain:

- Project overview and architecture documentation.
- Database design documentation.
- API reference documentation.
- Installation and configuration guides.
- Testing and CI/CD documentation.
- Deployment documentation.

Documentation should reflect the actual implementation and current project configuration.

## 12. Related Documentation

- [[Project Overview](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Contributing/Project-Overview)](Project-Overview)
- [[System Architecture](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Contributing/System-Architecture)](System-Architecture)
- [[Installation & Setup](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Contributing/Installation-&-Setup)](Installation-&-Setup)
- [[Database Design](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Contributing/Database-Design)](Database-Design)
- [[Testing & CI/CD](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Contributing/Testing-&-CI-CD)](Testing-&-CI-CD)
- [[Deployment & Hosting](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Contributing/Deployment-&-Hosting)](Deployment-&-Hosting)