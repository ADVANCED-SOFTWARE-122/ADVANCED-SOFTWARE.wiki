# Authentication & Authorization

## 1. Overview

Qaryati implements authentication and authorization using **ASP.NET Core Identity** and **JSON Web Tokens (JWT)**.

The security system is responsible for:

- Registering user accounts.
- Authenticating users through login credentials.
- Issuing JWT access tokens after successful authentication.
- Validating tokens on protected API requests.
- Controlling access to API operations based on user roles.
- Managing role assignments through administrator-only endpoints.

## 2. Authentication vs. Authorization

These are two separate security concepts:

### Authentication

Authentication verifies the identity of the user.

In Qaryati, users authenticate through the login endpoint using their credentials. After successful authentication, the API issues a JWT that the client can use in subsequent requests.

### Authorization

Authorization determines whether an authenticated user is permitted to perform a particular operation.

Qaryati uses role-based authorization to restrict selected operations to users with the required permissions.

## 3. User Management

ASP.NET Core Identity is integrated into the application to support user account management.

The authentication API provides the following operations:

| Method | Endpoint | Access |
|---|---|---|
| POST | `/api/v1/auth/register` | Public |
| POST | `/api/v1/auth/login` | Public |

### Registration

Users can create an account through the registration endpoint.

```http
POST /api/v1/auth/register
```

The request is handled by the authentication layer, which uses ASP.NET Core Identity for user management.

### Login

Registered users can authenticate through:

```http
POST /api/v1/auth/login
```

After successful authentication, the API returns a JWT access token.

The client uses this token when accessing protected endpoints.

## 4. JSON Web Token (JWT)

JWT provides a token-based mechanism for authenticating API requests.

### Authentication Flow

The general authentication flow is:

1. The user submits login credentials.
2. The API validates the credentials.
3. The application generates a JWT after successful authentication.
4. The client receives the token.
5. The client includes the token in subsequent protected API requests.
6. The API validates the token before allowing access.

### Authorization Header

Authenticated requests must include the JWT in the HTTP Authorization header:

```http
Authorization: Bearer YOUR_ACCESS_TOKEN
```

### Token Configuration

JWT settings are managed through application configuration.

| Configuration Key | Purpose |
|---|---|
| `Jwt:Key` | JWT signing key |
| `Jwt:Issuer` | Token issuer |
| `Jwt:Audience` | Intended token audience |
| `Jwt:ExpirationMinutes` | Token expiration period |

The default expiration period documented by the project is 60 minutes.

**Security Note:** The signing key must be kept secret and should be supplied through secure configuration or environment-specific secret storage. Never commit production secrets to the repository.

## 5. Role-Based Access Control (RBAC)

Qaryati uses role-based authorization to control access to protected operations.

The main application roles include:

| Role | Description |
|---|---|
| `Admin` | Administrative access to restricted operations and role management |
| `Editor` | Content-management access to permitted operations |
| `User` | Regular authenticated user |

### Verified Role Permissions

The following permissions are explicitly documented for the village API:

| Operation | Required Access |
|---|---|
| List villages | Public |
| View village details | Public |
| Create a village | Admin or Editor |
| Delete a village | Admin |

Other endpoints may have different authorization requirements depending on their controller attributes and configured policies.

## 6. Role Management

Qaryati provides administrator-only endpoints for managing user roles.

Base route:

```text
/api/v1/auth/users/{userId}/roles
```

| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | `/api/v1/auth/users/{userId}/roles` | Assign a role to a user | Admin |
| GET | `/api/v1/auth/users/{userId}/roles` | Retrieve a user's roles | Admin |
| GET | `/api/v1/auth/users/{userId}/roles/{role}` | Check a specific role assignment | Admin |
| PUT | `/api/v1/auth/users/{userId}/roles` | Replace a user's role assignments | Admin |
| DELETE | `/api/v1/auth/users/{userId}/roles/{role}` | Remove a role from a user | Admin |

These endpoints allow administrators to manage role assignments without directly modifying user records in the database.

## 7. Protected API Requests

When an endpoint requires authentication, the client must provide a valid JWT.

Example request:

```http
GET /api/v1/jobs/{jobId}
Authorization: Bearer YOUR_ACCESS_TOKEN
```

The application validates the authentication information and applies the endpoint's authorization requirements.

A valid token does not automatically grant access to every operation. The authenticated user's roles and the endpoint's authorization rules determine the final access decision.

## 8. HTTP Security Responses

The API uses standard HTTP status codes to communicate authentication and authorization outcomes.

| Status Code | Meaning |
|---|---|
| `200 OK` | Request completed successfully |
| `400 Bad Request` | Request validation or input error |
| `401 Unauthorized` | Authentication is missing or invalid |
| `403 Forbidden` | The authenticated user lacks the required permission |
| `404 Not Found` | Requested resource does not exist |

### Difference Between 401 and 403

- **401 Unauthorized:** The request does not have valid authentication credentials.
- **403 Forbidden:** The user is authenticated, but does not have permission to perform the requested operation.

## 9. Configuration and Security Practices

The following practices should be followed when configuring and operating the authentication system:

- Keep JWT signing keys outside source control.
- Use secure configuration for production credentials.
- Do not expose access tokens in public logs or screenshots.
- Use HTTPS for requests containing credentials or authentication tokens.
- Apply the least-privilege principle when assigning roles.
- Do not grant administrative permissions to ordinary accounts.
- Keep production secrets separate from local development settings.

## 10. Related Source Code

The main authentication and authorization implementation is located in the following project areas:

```text
src/
├── Qaryati.Api/
│   ├── Auth/
│   ├── Controllers/
│   └── Program.cs
│
├── Qaryati.Infrastructure/
│   ├── Identity/
│   └── Persistence/
│
└── Qaryati.Contracts/
    └── DTO/
```

For implementation details, refer to the authentication controller, Identity integration, JWT configuration, authorization attributes, and related request and response contracts.

## 11. Related Documentation

- [[API Reference](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Authentication%E2%80%90and%E2%80%90Authorization/API-Reference)](API-Reference)
- [[Database Design](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Authentication%E2%80%90and%E2%80%90Authorization/Database-Design)](Database-Design)
- [[System Architecture](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Authentication%E2%80%90and%E2%80%90Authorization/System-Architecture)](System-Architecture)
- [[Installation & Setup](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Authentication%E2%80%90and%E2%80%90Authorization/Installation-&-Setup)](Installation-&-Setup)