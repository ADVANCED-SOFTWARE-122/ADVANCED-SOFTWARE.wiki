# Testing & CI/CD

## 1. Overview

Qaryati uses automated testing and Continuous Integration (CI) to maintain code quality, verify application behavior, and detect regressions during development.

The project uses:

- xUnit for automated testing.
- .NET 10 SDK for building and testing.
- GitHub Actions for Continuous Integration.
- Pull Requests to review changes before merging them into protected branches.

The testing strategy covers multiple architectural layers, including the API, Application, Domain, Infrastructure, and overall architecture.

## 2. Testing Architecture

The solution contains five dedicated test projects.

| Test Project | Testing Scope |
|---|---|
| `Qaryati.Api.IntegrationTests` | API-level integration testing |
| `Qaryati.Application.UnitTests` | Application services and business use cases |
| `Qaryati.ArchitectureTests` | Architectural rules and dependency constraints |
| `Qaryati.Domain.UnitTests` | Domain logic and business rules |
| `Qaryati.Infrastructure.IntegrationTests` | Infrastructure and persistence integration |

### 2.1. API Integration Tests

Project:

```text
tests/Qaryati.Api.IntegrationTests
```

This project is responsible for testing API behavior and integration between the HTTP layer and the application.

### 2.2. Application Unit Tests

Project:

```text
tests/Qaryati.Application.UnitTests
```

This project focuses on testing application-layer services and use cases independently.

### 2.3. Architecture Tests

Project:

```text
tests/Qaryati.ArchitectureTests
```

Architecture tests help verify that the project maintains its intended architectural boundaries and dependency structure.

### 2.4. Domain Unit Tests

Project:

```text
tests/Qaryati.Domain.UnitTests
```

This project focuses on domain-level behavior, entities, and business rules.

### 2.5. Infrastructure Integration Tests

Project:

```text
tests/Qaryati.Infrastructure.IntegrationTests
```

This project verifies integration behavior in the Infrastructure layer, including database-related functionality.

## 3. Running Tests Locally

Run all tests in the solution using:

```bash
dotnet test Qaryati.slnx
```

To execute the tests using the Release configuration:

```bash
dotnet test Qaryati.slnx --configuration Release
```

The command discovers and executes the test projects included in the solution.

### Running a Specific Test Project

A single test project can be executed independently:

```bash
dotnet test tests/Qaryati.Domain.UnitTests
```

For example, to run the Application unit tests:

```bash
dotnet test tests/Qaryati.Application.UnitTests
```

## 4. Continuous Integration with GitHub Actions

Qaryati uses GitHub Actions to automate code-quality checks, compilation, and automated testing.

Workflow definitions are stored in:

```text
.github/workflows/
```

The main workflow is named:

```text
CI
```

### 4.1. Workflow Triggers

The CI workflow is configured to run on the following events:

| Event | Branches / Configuration |
|---|---|
| Push | `main`, `develop` |
| Pull Request | `main`, `develop` |
| Manual Execution | `workflow_dispatch` |

This allows the project to validate changes both when code is pushed and when a Pull Request is opened or updated.

### 4.2. CI Pipeline Responsibilities

The workflow automates the following quality checks:

1. **Code Formatting:** Checks code formatting according to the configured formatting rules.
2. **Dependency Restoration:** Restores the NuGet dependencies required by the solution.
3. **Build Validation:** Builds the solution to detect compilation errors.
4. **Automated Testing:** Executes the automated test suite.

The workflow uses the same solution file used during local development:

```text
Qaryati.slnx
```

### 4.3. CI Execution Flow

```text
Code Push / Pull Request
          |
          v
    GitHub Actions
          |
          v
   Code Formatting Check
          |
          v
   Restore Dependencies
          |
          v
      Build Solution
          |
          v
    Run Automated Tests
          |
          v
    Report CI Result
```

A successful workflow indicates that the configured checks have passed for that workflow run.

## 5. Pull Request Workflow

The project uses a collaborative Git workflow with protected branches and Pull Requests.

The general development process is:

1. Create or switch to a development branch.
2. Implement the required changes.
3. Run the relevant tests locally.
4. Commit and push the changes.
5. Open a Pull Request targeting `develop` or `main`, as appropriate.
6. Allow GitHub Actions to execute the CI checks.
7. Review the changes and CI results.
8. Merge the Pull Request when the required conditions are satisfied.

The protected main branch helps prevent unreviewed changes from being merged directly.

## 6. CI Results and Failure Handling

GitHub Actions provides execution results for each workflow run.

| Result | Meaning |
|---|---|
| Success | All configured workflow checks passed |
| Failure | At least one configured check failed |
| Cancelled | Workflow execution was cancelled |
| In Progress | Workflow is still executing |

When a workflow fails:

1. Open the failed workflow run in GitHub Actions.
2. Identify the failed job or step.
3. Inspect the execution logs.
4. Fix the underlying issue.
5. Push the correction or update the Pull Request.
6. Review the new workflow execution.

A failed CI run should be investigated before merging the associated changes.

## 7. Running the CI Checks Locally

Developers can perform the main validation steps before pushing changes.

Restore dependencies:

```bash
dotnet restore Qaryati.slnx
```

Validate formatting using the project's configured formatting rules:

```bash
dotnet format Qaryati.slnx --verify-no-changes
```

Build the solution:

```bash
dotnet build Qaryati.slnx --configuration Release
```

Run all automated tests:

```bash
dotnet test Qaryati.slnx --configuration Release
```

Running these checks locally helps identify issues before submitting a Pull Request.

## 8. Continuous Delivery and Deployment

The CI workflow described in this page focuses on code validation, compilation, and testing.

Production hosting and deployment are documented separately in:

[[Deployment & Hosting](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Testing%E2%80%90and%E2%80%90CI%E2%80%90CD/Deployment-&-Hosting)](Deployment-&-Hosting)

The presence of a successful CI run does not by itself mean that a production deployment has occurred.

## 9. Repository Structure

The testing-related structure is organized as follows:

```text
Qaryati/
├── .github/
│   └── workflows/
│
├── src/
│   ├── Qaryati.Api/
│   ├── Qaryati.Application/
│   ├── Qaryati.Contracts/
│   ├── Qaryati.Domain/
│   └── Qaryati.Infrastructure/
│
└── tests/
    ├── Qaryati.Api.IntegrationTests/
    ├── Qaryati.Application.UnitTests/
    ├── Qaryati.ArchitectureTests/
    ├── Qaryati.Domain.UnitTests/
    └── Qaryati.Infrastructure.IntegrationTests/
```

## 10. Related Documentation

- [[Project Overview](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Testing%E2%80%90and%E2%80%90CI%E2%80%90CD/Project-Overview)](Project-Overview)
- [[System Architecture](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Testing%E2%80%90and%E2%80%90CI%E2%80%90CD/System-Architecture)](System-Architecture)
- [[Installation & Setup](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Testing%E2%80%90and%E2%80%90CI%E2%80%90CD/Installation-&-Setup)](Installation-&-Setup)
- [[API Reference](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Testing%E2%80%90and%E2%80%90CI%E2%80%90CD/API-Reference)](API-Reference)
- [[Contributing](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Testing%E2%80%90and%E2%80%90CI%E2%80%90CD/Contributing)](Contributing)
- [[Deployment & Hosting](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Testing%E2%80%90and%E2%80%90CI%E2%80%90CD/Deployment-&-Hosting)](Deployment-&-Hosting)