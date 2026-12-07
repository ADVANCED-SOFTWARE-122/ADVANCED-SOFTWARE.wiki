# API Reference

## 1. Overview

Qaryati exposes a RESTful API built with ASP.NET Core Web API. The API provides access to village information, authentication, geographical data, analytics, historical records, heritage information, and background processing.

### Base URLs

| Environment | Base URL |
|---|---|
| Production | `http://besho122.runasp.net` |
| Local Development (.NET) | `http://localhost:5107` |
| Local Docker | `http://localhost:8080` |

All API routes use the `/api/v1` prefix unless otherwise specified.

> **Production Note:** The production deployment currently responds to HTTP requests. HTTPS availability and production Swagger access have not been confirmed. Do not send passwords, JWTs, or other sensitive information over an unencrypted HTTP connection.

## 2. API Documentation

Swagger is integrated into the application through Swashbuckle.

| Environment | Swagger URL |
|---|---|
| Local Development (.NET) | `http://localhost:5107/swagger` |
| Local Docker | `http://localhost:8080/swagger` |
| Production | Not currently available |

The production Swagger endpoint was checked and returned `404 Not Found` during the latest verification.

Swagger can be enabled in production through the `Swagger:Enabled` configuration setting, when appropriate.

## 3. Authentication Endpoints

Base route: `/api/v1/auth`

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/api/v1/auth/register` | Public | Register a new account |
| POST | `/api/v1/auth/login` | Public | Authenticate a user and obtain a JWT |
| POST | `/api/v1/auth/users/{userId}/roles` | Admin | Assign a role to a user |
| GET | `/api/v1/auth/users/{userId}/roles` | Admin | Retrieve a user's assigned roles |
| GET | `/api/v1/auth/users/{userId}/roles/{role}` | Admin | Check whether a user has a specific role |
| PUT | `/api/v1/auth/users/{userId}/roles` | Admin | Replace a user's role assignments |
| DELETE | `/api/v1/auth/users/{userId}/roles/{role}` | Admin | Remove a role from a user |

Authentication uses JSON Web Tokens (JWT). Protected endpoints require a valid access token.

## 4. Village Endpoints

Base route: `/api/v1/villages`

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/api/v1/villages` | Public | Retrieve a paginated and searchable list of villages |
| GET | `/api/v1/villages/{id}` | Public | Retrieve village details by ID |
| POST | `/api/v1/villages` | Admin or Editor | Create a new village |
| DELETE | `/api/v1/villages/{id}` | Admin | Delete a village |

### Village Listing Response

The village listing endpoint returns a paginated response containing:

- `items`: The returned village records.
- `page`: The current page number.
- `pageSize`: The number of records per page.
- `totalCount`: The total number of matching records.
- `totalPages`: The total number of available pages.

Example response structure:

```json
{
  "items": [],
  "page": 1,
  "pageSize": 10,
  "totalCount": 0,
  "totalPages": 0
}
```

The actual response fields and values depend on the request and database contents.

## 5. Background Jobs

Base route: `/api/v1/jobs`

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/api/v1/jobs/{jobId}` | Authenticated | Retrieve the status and progress of an owned background job |

The background job system supports persistent job records, progress tracking, retries, and lease-based processing.

The job status endpoint allows an authenticated user to monitor a background operation associated with their account.

## 6. Additional API Modules

The application contains additional API modules for the following capabilities:

| Module | Main Responsibilities |
|---|---|
| Village Names | Managing alternative and historical village names |
| Village Locations | Managing geographical coordinates and location information |
| Village Images | Managing village images |
| Village Relationships | Representing relationships between villages |
| Historical Events | Managing historical records and timelines |
| Heritage | Heritage records and preservation prioritization |
| Population | Population records, growth analysis, and forecasting |
| Facilities | Public facility information and distribution |
| Economy | Economic activities and related information |
| Information Sources | Managing references and information sources |
| Analytics | Statistical and geographical analysis |
| Graph | Village graph traversal and relationship analysis |
| Routes | Route calculation and optimization |
| Clustering | Geographical clustering algorithms |
| Anomaly Detection | Detecting geographical and statistical anomalies |
| Recommendations | Generating data-driven recommendations |
| Imports | Bulk data import and validation |

For the exact HTTP methods, route templates, request DTOs, and response DTOs of these modules, refer to the corresponding API controllers and application contracts in the source code.

## 7. Authorization

Endpoints may be public or require authentication and specific roles.

The main roles used by the application include:

- `Admin`
- `Editor`
- `User`

Protected requests must include the JWT in the HTTP Authorization header:

```http
Authorization: Bearer YOUR_ACCESS_TOKEN
```

Access is determined by the authorization attributes and policies configured for each endpoint.

## 8. Common HTTP Status Codes

| Status Code | Meaning |
|---|---|
| 200 OK | Request completed successfully |
| 201 Created | Resource created successfully |
| 204 No Content | Request completed without a response body |
| 400 Bad Request | Invalid request or validation failure |
| 401 Unauthorized | Missing or invalid authentication |
| 403 Forbidden | Authenticated user does not have sufficient permissions |
| 404 Not Found | Requested resource does not exist |
| 409 Conflict | Request conflicts with the current resource state |
| 500 Internal Server Error | Unexpected server-side error |

The exact status code depends on the endpoint implementation and request outcome.

## 9. Testing the API

The API can be tested using:

- Swagger UI in supported local environments.
- Postman.
- Apidog.
- cURL.
- Automated API integration tests.

For local testing, start the application and open:

```text
http://localhost:5107/swagger
```

For the Docker environment, use:

```text
http://localhost:8080/swagger
```

## 10. Source Code Reference

The API implementation is primarily located in:

```text
src/
└── Qaryati.Api/
    ├── Controllers/
    ├── Auth/
    ├── Exceptions/
    └── Program.cs
```

Related request and response contracts are defined in:

```text
src/
└── Qaryati.Contracts/
    └── DTO/
        ├── Requests/
        └── Responses/
```

Business logic is implemented in the Application layer:

```text
src/
└── Qaryati.Application/
    └── Services/
```

For implementation-level details, refer to the corresponding controller, request/response DTO, service, and validation classes.