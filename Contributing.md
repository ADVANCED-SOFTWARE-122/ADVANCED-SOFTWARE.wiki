# Contributing to Qaryati

## 1. Overview

Contributions to Qaryati are welcome.

This guide describes the recommended workflow for developers who want to contribute to the project, fix issues, improve existing functionality, or introduce new features.

All contributions should maintain the project's architecture, coding standards, and existing functionality.

## 2. Getting Started

Before contributing, developers should:

1. Read the [[Project Overview](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Project-Overview)](Project-Overview).
2. Review the [[System Architecture](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/System-Architecture)](System-Architecture).
3. Follow the [[Installation & Setup](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Installation-and-Setup)](Installation-and-Setup) guide.
4. Understand the relevant modules before modifying them.

## 3. Development Workflow

A recommended contribution workflow is:

1. Start from the latest version of the target development branch.
2. Create a dedicated feature or fix branch.
3. Implement the required changes.
4. Run the solution build.
5. Execute the automated tests.
6. Check code formatting.
7. Commit the changes.
8. Push the branch to GitHub.
9. Open a Pull Request for review.

## 4. Branch Naming

Use descriptive branch names that communicate the purpose of the changes.

Examples:

```text
feature/add-village-search
feature/population-analytics
fix/authentication-validation
fix/database-migration
docs/update-api-reference
```

## 5. Coding Guidelines

Contributors should follow these guidelines:

- Maintain the existing project structure.
- Keep responsibilities separated between architectural layers.
- Use meaningful names for classes, methods, and variables.
- Avoid unnecessary changes to unrelated functionality.
- Follow the existing coding and formatting conventions.
- Handle errors and invalid input appropriately.
- Keep sensitive configuration values outside the source code.
- Add or update tests when changing application behavior.

## 6. Database Changes

When modifying database entities or their relationships:

- Review the existing entity configuration.
- Create the appropriate Entity Framework Core migration when required.
- Verify that the migration matches the intended schema changes.
- Test database updates in a local development environment.
- Avoid modifying or applying migrations to shared production data without coordination.

## 7. Testing Before Submission

Before opening a Pull Request, run:

```bash
dotnet build Qaryati.slnx --configuration Release
```

Run the automated test suite:

```bash
dotnet test Qaryati.slnx --configuration Release
```

Verify code formatting:

```bash
dotnet format Qaryati.slnx --verify-no-changes
```

Review the results and resolve any issues introduced by the changes.

## 8. Commit Guidelines

Write clear and descriptive commit messages.

Examples:

```text
feat: add geographic village search
fix: correct population validation
test: add migration ordering tests
docs: update API documentation
refactor: improve analytics services
```

Each commit should represent a meaningful and understandable change.

## 9. Pull Request Guidelines

When submitting a Pull Request:

- Provide a descriptive title.
- Explain the purpose of the change.
- Describe the main modifications.
- Include relevant test information.
- Mention any database migration requirements.
- Link related issues when applicable.
- Ensure the configured CI checks pass.

Pull Requests should be reviewed before merging according to the repository's collaboration process.

## 10. Documentation

Changes that introduce or modify functionality should include corresponding documentation updates when necessary.

Relevant documentation may include:

- API Reference
- Database Design
- System Architecture
- Installation & Setup

## 11. Final Notes

Contributions should prioritize correctness, maintainability, security, and consistency with the existing Qaryati architecture.

Thank you for contributing to Qaryati.

## 12. Related Documentation

- [[Home](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Home)](Home)
- [[Project Overview](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Project-Overview)](Project-Overview)
- [[System Architecture](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/System-Architecture)](System-Architecture)
- [[Installation & Setup](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Installation-and-Setup)](Installation-and-Setup)
- [[Testing & CI/CD](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Testing-and-CI-CD)](Testing-and-CI-CD)
- [[API Reference](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/API-Reference)](API-Reference)