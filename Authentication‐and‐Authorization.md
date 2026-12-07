# Authentication & Authorization

## 1. Overview

Qaryati implements an authentication and authorization system using:

- **ASP.NET Core Identity** for user and account management.
- **JSON Web Tokens (JWT)** for token-based authentication.
- **Role-Based Authorization** to control access to protected API operations.

This system helps ensure that users can access only the operations permitted by the application's authorization rules.

## 2. Authentication

Authentication is the process of verifying a user's identity.

Qaryati uses JWT bearer authentication to allow authenticated clients to access protected API endpoints.

After obtaining a valid access token, the client includes it in the Authorization header of subsequent requests.

Example:

```http
Authorization: Bearer <access_token>
```

The API validates the token before processing requests that require authentication.

## 3. JSON Web Tokens (JWT)

JWT provides a mechanism for securely transmitting authentication claims between the client and the API.

A JWT typically contains claims that identify the authenticated user and may include role information.

The API uses the configured JWT authentication scheme to validate incoming bearer tokens.

Token configuration, including signing credentials and expiration settings, is managed through the application's configuration.

Sensitive values such as signing keys must not be committed to the public repository.

## 4. Role-Based Authorization

Qaryati uses roles to organize access permissions.

The project includes role-based authorization for protected operations.

The main role categories include:

| Role | General Responsibility |
|---|---|
| Admin | Administrative operations and privileged management tasks. |
| Editor | Authorized data-management operations. |
| User | Regular authenticated user access, subject to endpoint policies. |

The actual permissions are enforced by the authorization attributes and policies configured in the API.

Not every endpoint is available to every role. Some operations may also allow anonymous access.

## 5. Authorization Rules

Authorization is applied at the API endpoint level.

Examples of authorization behavior include:

- Some data-management operations are restricted to Admin and Editor roles.
- Certain delete operations are restricted to Admin.
- Some GET endpoints allow anonymous access.
- Administrative role-management operations require Admin authorization.

These restrictions help protect sensitive operations while allowing public access to endpoints intended for general information retrieval.

## 6. Authentication vs. Authorization

These two concepts serve different purposes:

| Concept | Purpose |
|---|---|
| Authentication | Determines who the user is. |
| Authorization | Determines what the authenticated user is allowed to do. |

A valid JWT establishes an authenticated identity, but it does not automatically grant access to every API operation.

The endpoint's authorization requirements must also be satisfied.

## 7. Accessing Protected Endpoints

To test an endpoint that requires authentication:

1. Obtain a valid JWT through the application's authentication functionality.
2. Open the Swagger interface.
3. Select the **Authorize** option, if available.
4. Enter the token using the expected bearer-token format.
5. Execute the protected endpoint.
6. Inspect the returned HTTP status and response.

Example authorization header:

```http
Authorization: Bearer <access_token>
```

## 8. Security Considerations

The following practices are important when maintaining the authentication system:

- Keep JWT signing keys and database credentials private.
- Do not commit production secrets to GitHub.
- Use HTTPS in production to protect data in transit.
- Apply authorization requirements to sensitive operations.
- Validate incoming authentication tokens.
- Grant administrative permissions only to authorized accounts.

## 9. Related Documentation

- [[Home](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Home)](Home)
- [[Project Overview](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Project-Overview)](Project-Overview)
- [[System Architecture](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/System-Architecture)](System-Architecture)
- [[API Reference](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/API-Reference)](API-Reference)
- [[Database Design](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Database-Design)](Database-Design)
- [[Installation & Setup](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Installation-and-Setup)](Installation-and-Setup)