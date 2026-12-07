# API Reference

## 1. Overview

Qaryati exposes a RESTful Web API that allows clients to access village information, manage related records, and perform analytical operations.

The API uses versioned endpoints under the following base path:

```text
/api/v1
```

### Production Environment

The application is deployed and publicly accessible at:

**Base URL:** http://besho122.runasp.net/

Swagger documentation (if enabled in the deployed environment):

http://besho122.runasp.net/swagger

### Local Development Environment

For local development, the API can be accessed at:

```text
http://localhost:8080
```

Local Swagger documentation:

```text
http://localhost:8080/swagger
```

The remaining sections of this page document the available API modules and endpoint routes.

## 2. API Modules

The API is divided into functional modules.

| Module | Base Route | Description |
|---|---|---|
| Villages | `/api/v1/villages` | Village-related operations. |
| Authentication | `/api/v1/auth` | Authentication and account-related operations. |
| Analytics | `/api/v1/analytics` | General and geographic analytics. |
| Population | `/api/v1/population` | Population analytics, density, and forecasting. |
| Routes | `/api/v1/routes` | Route-related operations. |
| Graph | `/api/v1/graph` | Village graph analysis. |
| Information Sources | `/api/v1/informationSources` | Information source management. |
| Heritage | `/api/v1/heritage` | Heritage-related operations. |

## 3. Village Endpoints

Base route:

```text
/api/v1/villages
```

Additional village-related routes include:

| Endpoint | Description |
|---|---|
| `/api/v1/villages/geo-search` | Search using geographic information. |
| `/api/v1/villages/{villageId}/images` | Access village images. |
| `/api/v1/villages/{villageId}/locations` | Access village locations. |
| `/api/v1/villages/{villageId}/names` | Access village names. |
| `/api/v1/villages/{villageId}/relationships` | Access village relationships. |
| `/api/v1/villages/{villageId}/economic-activities` | Access economic activities. |
| `/api/v1/villages/{villageId}/facilities` | Access public facilities. |
| `/api/v1/villages/{villageId}/historical-events` | Access historical events. |
| `/api/v1/villages/{villageId}/timeline` | Access a village timeline. |
| `/api/v1/villages/{villageId}/population-records` | Access population records. |
| `/api/v1/villages/{villageId}/recommendations` | Access village recommendations. |

Replace `{villageId}` with the numeric identifier of the target village.

## 4. Analytics Endpoints

Base route:

```text
/api/v1/analytics
```

Additional analytical functionality includes:

| Endpoint | Description |
|---|---|
| `/api/v1/analytics/geographic-clusters` | Geographic clustering analysis. |
| `/api/v1/analytics/geographic-anomalies` | Geographic anomaly detection. |

## 5. Population Endpoints

Base route:

```text
/api/v1/population
```

| Endpoint | Description |
|---|---|
| `/api/v1/population/analytics` | Population analytics. |
| `/api/v1/population/density` | Population density analysis. |
| `/api/v1/population/forecast` | Population forecasting. |

## 6. Graph and Route Functionality

### Graph API

```text
/api/v1/graph
```

The graph functionality supports operations such as:

- Breadth-First Search (BFS).
- Depth-First Search (DFS).
- Shortest path between villages.
- Connected component analysis.
- Strongly connected component analysis.
- Directed cycle detection.

### Routes API

```text
/api/v1/routes
```

The route functionality supports route-related operations, including visiting-order optimization.

Refer to the Swagger documentation for the exact request parameters and response schemas.

## 7. HTTP Methods

The API uses standard HTTP methods according to the operation being performed.

| Method | Typical Purpose |
|---|---|
| `GET` | Retrieve resources or analytical results. |
| `POST` | Create resources or execute operations. |
| `PUT` | Replace or update an existing resource. |
| `PATCH` | Partially update a resource, where supported. |
| `DELETE` | Remove a resource. |

The exact methods supported by each endpoint are defined by its controller implementation and can be inspected in Swagger.

## 8. Authentication

Some API operations require authentication using JWT bearer tokens.

For protected endpoints, clients must include the access token in the HTTP Authorization header:

```http
Authorization: Bearer <access_token>
```

Public endpoints may be accessed without authentication when explicitly configured to allow anonymous access.

For more information, see [[Authentication & Authorization](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Authentication-and-Authorization)](Authentication-and-Authorization).

## 9. Testing the API with Swagger

Swagger provides an interactive interface for exploring and testing API endpoints.

To use it:

1. Start the Qaryati API.
2. Open `http://localhost:8080/swagger`.
3. Expand the required controller.
4. Select an endpoint.
5. Inspect its parameters and request schema.
6. Use **Try it out** to submit a request.
7. Review the response status and returned data.

For protected endpoints, provide a valid JWT token using Swagger's authorization interface.

## 10. API Versioning

The API routes use the `v1` prefix:

```text
/api/v1
```

This provides a versioned route structure for the API.

## 11. Related Documentation

- [[Home](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Home)](Home)
- [[Project Overview](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Project-Overview)](Project-Overview)
- [[System Architecture](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/System-Architecture)](System-Architecture)
- [[Database Design](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Database-Design)](Database-Design)
- [[Authentication & Authorization](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Authentication-and-Authorization)](Authentication-and-Authorization)
- [[Installation & Setup](https://github.com/ADVANCED-SOFTWARE-122/ADVANCED-SOFTWARE/wiki/Installation-and-Setup)](Installation-and-Setup)