# Testing & CI/CD

## 1. Overview

Qaryati uses automated testing and Continuous Integration (CI) to help maintain code quality and detect problems during development.

The project uses:

- **xUnit** for automated tests.
- **.NET CLI** for building and running tests.
- **GitHub Actions** for automating validation workflows.

## 2. Testing Strategy

Automated tests help verify that application components behave as expected and that changes do not unintentionally break existing functionality.

The test suite covers different parts of the application, including domain and application behavior, API functionality, and other implemented components.

### Test Categories

| Category | Purpose |
|---|---|
| Unit Tests | Verify individual components and business logic. |
| Integration Tests | Verify interactions between multiple components and dependencies. |
| API Tests | Validate API behavior and HTTP-related functionality. |
| Migration Tests | Verify database migration definitions and ordering. |

The exact test coverage depends on the test cases implemented in the repository.

## 3. Running Tests Locally

Run the complete solution test suite using:

```bash
dotnet test Qaryati.slnx
```

To run tests using the Release configuration:

```bash
dotnet test Qaryati.slnx --configuration Release
```

To build the solution separately:

```bash
dotnet build Qaryati.slnx --configuration Release
```

Review the command output to identify passed tests, failed tests, and any build errors.

## 4. Code Formatting

Consistent formatting improves readability and makes collaboration easier.

The .NET formatting tools can be used to check formatting:

```bash
dotnet format Qaryati.slnx --verify-no-changes
```

To apply formatting corrections:

```bash
dotnet format Qaryati.slnx
```

Review the resulting changes before committing them.

## 5. Continuous Integration with GitHub Actions

Qaryati uses GitHub Actions to automate development validation.

The CI workflow is maintained in the repository under:

```text
.github/workflows/
```

The workflow is designed to run automatically for configured repository events, including pushes and pull requests.

The workflow can also be started manually when `workflow_dispatch` is configured.

### CI Workflow Responsibilities

The CI process supports automated checks such as:

- Building the .NET solution.
- Running automated tests.
- Checking code formatting.
- Performing configured quality checks.

The exact jobs and triggers are defined in the workflow YAML file.

## 6. GitHub Actions Workflow

To inspect the workflow execution:

1. Open the Qaryati GitHub repository.
2. Navigate to the **Actions** tab.
3. Select the Qaryati CI workflow.
4. Open a workflow run.
5. Inspect each job and its logs.
6. Review any failed steps to identify the cause.

A successful workflow indicates that all configured checks in that run have completed successfully.

## 7. Pull Request Validation

Pull Requests provide an opportunity to review changes before merging them into the target branch.

The CI workflow can automatically validate pull requests targeting configured branches.

A recommended development process is:

1. Create a feature branch.
2. Implement the required changes.
3. Run the build and tests locally.
4. Commit and push the changes.
5. Open a Pull Request.
6. Review the automated CI results.
7. Address any reported failures.
8. Merge after the required checks and review are complete.

## 8. Handling Failed Checks

When a CI job fails:

- Open the failed workflow run.
- Identify the failing job and step.
- Read the error output.
- Reproduce the issue locally when possible.
- Fix the underlying problem.
- Run the relevant checks again.
- Push the correction and review the new workflow run.

A failed check should be investigated rather than bypassed without understanding its cause.

## 9. Benefits of Automated Testing and CI

The testing and CI process provides several benefits:

- Detects errors earlier in development.
- Reduces the risk of regressions.
- Encourages consistent code formatting.
- Provides repeatable validation.
- Improves confidence when merging changes.
- Helps maintain the stability of the codebase.

## 10. Related Documentation

- [[Home](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Home)](Home)
- [[Project Overview](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Project-Overview)](Project-Overview)
- [[System Architecture](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/System-Architecture)](System-Architecture)
- [[Installation & Setup](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Installation-and-Setup)](Installation-and-Setup)
- [[API Reference](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/API-Reference)](API-Reference)
- [[Contributing](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Contributing)](Contributing)
- [[Deployment & Hosting](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Deployment-and-Hosting)](Deployment-and-Hosting)