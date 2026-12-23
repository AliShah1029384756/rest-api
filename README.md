# REST API — Task Manager

A small CRUD REST API built with Node.js and Express 4. It provides endpoints to create, list, retrieve, update and delete task resources, with basic request validation and JSON responses.

**Project type:** Backend REST API  
**Domain:** Backend development / API engineering  
**Repository:** [AliShah1029384756/rest-api](https://github.com/AliShah1029384756/rest-api)  
**Default local address:** `http://localhost:3000`

---

## 1. Overview

This project is a focused backend learning exercise. It demonstrates Express routing, HTTP methods, JSON request parsing, in-memory resource management, basic validation, status codes and consistent JSON response envelopes.

The API stores tasks in a JavaScript array in server memory. It is not a database-backed or production-ready task service.

## 2. Implemented API Endpoints

Base path: `/api/tasks`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/tasks` | List all tasks; optional `?completed=true` or `?completed=false` filter |
| GET | `/api/tasks/:id` | Retrieve one task by numeric ID |
| POST | `/api/tasks` | Create a task |
| PUT | `/api/tasks/:id` | Update task title and/or completion state |
| DELETE | `/api/tasks/:id` | Delete a task |

### Task data model

Each task has the following shape:

```json
{
  "id": 1,
  "title": "Buy groceries",
  "completed": false,
  "createdAt": "ISO-8601 timestamp"
}
```

The server starts with three sample tasks and assigns new IDs using an incrementing in-memory counter.

## 3. Request and Response Examples

### List tasks

```http
GET /api/tasks
```

Example response:

```json
{
  "success": true,
  "count": 3,
  "data": [
    {
      "id": 1,
      "title": "Buy groceries",
      "completed": false,
      "createdAt": "2026-01-01T00:00:00.000Z"
    }
  ]
}
```

The timestamp above is illustrative; actual values are generated when the server starts.

### Filter by completion

```http
GET /api/tasks?completed=true
GET /api/tasks?completed=false
```

### Retrieve one task

```http
GET /api/tasks/1
```

### Create a task

```http
POST /api/tasks
Content-Type: application/json

{
  "title": "Prepare project documentation"
}
```

A successful creation returns HTTP `201` and a task with `completed: false` and a generated `createdAt` timestamp.

The title must be a non-empty string. The server trims surrounding whitespace.

### Update a task

```http
PUT /api/tasks/1
Content-Type: application/json

{
  "title": "Buy groceries and supplies",
  "completed": true
}
```

Both fields are optional; when supplied, title must be a non-empty string and completed must be a boolean.

### Delete a task

```http
DELETE /api/tasks/1
```

A successful deletion returns a confirmation message and the deleted task.

## 4. Response and Status Behavior

- Successful list and retrieval requests return JSON with `success: true`.
- Task creation returns HTTP `201`.
- Invalid create/update fields return HTTP `400`.
- Missing task IDs return HTTP `404`.
- Unknown routes return HTTP `404` with the method and requested URL.
- Successful update and delete operations return JSON task data.

The response format is consistent for the implemented routes, although there is no centralized error-handling middleware.

## 5. Technology and Tools

| Area | Technology | Evidence / role |
|---|---|---|
| Runtime | Node.js | Runs `server.js`. |
| Backend framework | Express `^4.18.2` | Routing and JSON middleware. |
| Development utility | Nodemon `^3.0.2` | Restarts the server during development via `npm run dev`. |
| Request parsing | Express `express.json()` | Parses JSON request bodies. |
| Data storage | In-memory JavaScript array | Holds task records while the process is running. |
| Configuration | `process.env.PORT` with fallback `3000` | Allows a configurable listening port. |

No database, ORM, authentication, authorization, external API, frontend UI, automated test framework or CI/CD configuration is present in the inspected repository. No IDE/editor is identified.

## 6. Architecture and Request Flow

```text
HTTP client
    ↓
Express application
    ↓
express.json() middleware
    ↓
Route matching (/api/tasks...)
    ↓
Basic input validation + in-memory task operations
    ↓
JSON response + HTTP status
```

All routes and data operations are implemented in one file, `server.js`. A helper function finds a task by ID. The application listens on the environment-provided port or port 3000.

## 7. Repository Structure

```text
rest-api/
├── server.js     # Express app, in-memory data and CRUD routes
├── package.json  # Dependencies and start/dev scripts
├── .gitignore    # Excludes node_modules/
└── README.md     # Project documentation
```

## 8. Run Locally

### Requirements

- Node.js and npm installed.

### Install dependencies

```bash
npm install
```

### Start in development mode

```bash
npm run dev
```

This runs `nodemon server.js`.

### Start normally

```bash
npm start
```

The server listens at `http://localhost:3000` unless `PORT` is set in the environment.

Use an API client such as curl, Postman or an equivalent HTTP client to send requests. These are suggested client options, not dependencies included in the repository.

## 9. Quality Observations and Limitations

Static source-review findings; no live server test is claimed:

1. **Volatile storage:** Tasks exist only in memory. All changes are lost when the server restarts.
2. **No database or persistence layer:** There is no database connection, schema, migration or backup strategy.
3. **ID parsing:** Route IDs use `parseInt` without strict validation. Inputs such as non-numeric strings or numeric prefixes can be handled ambiguously; strict positive-integer validation is recommended.
4. **Filter validation:** The completion filter treats any supplied value other than the exact string `true` as false. Invalid values are not rejected.
5. **Payload validation scope:** Title and completed types are checked, but there is no title length limit or broader schema validation.
6. **Malformed JSON handling:** There is no custom error middleware for JSON parsing errors or unexpected exceptions.
7. **No authentication/authorization:** All routes are publicly accessible to any client that can reach the server.
8. **No rate limiting or security middleware:** The repository does not configure rate limiting, security headers, CORS policy or request-size policy beyond Express defaults.
9. **Single-file structure:** Routes, data and server startup are combined in `server.js`; suitable for a small exercise but not larger services.
10. **No automated tests:** Endpoint behavior, validation, filtering and error cases are not covered by a test suite.
11. **No deployment configuration:** The repository documents local execution; no hosted API deployment is established by the inspected files.

This is an educational REST API exercise, not a production-ready task management backend.

## 10. Verification Status

**Review performed:** Static inspection of `server.js`, `package.json`, `.gitignore` and the existing README.

No dependency installation, live endpoint, automated test, security or deployment test is claimed.

Recommended checks:

- Install dependencies and start the server.
- Test all five routes with valid and invalid IDs.
- Verify create/update validation and HTTP status codes.
- Test both completion filters and invalid filter values.
- Test malformed JSON and unexpected request bodies.
- Restart the server and confirm the documented in-memory reset behavior.
- Test a custom `PORT` value.
- Add automated tests before extending the API.

## 11. Learning Outcomes

This project demonstrates practice with:

- Node.js server execution and npm scripts.
- Express application setup and middleware.
- REST resource routing and HTTP methods.
- JSON request and response handling.
- Basic request validation.
- HTTP status codes and error responses.
- CRUD operations over an in-memory collection.
- Environment-based port configuration.

## 12. Potential Improvements

Recommendations, not current features:

1. Add strict route parameter and query validation.
2. Add centralized error-handling middleware and a consistent error response format.
3. Add automated integration tests for every route and edge case.
4. Introduce persistent database storage with a clear data model and migration approach.
5. Add authentication and authorization if the API becomes multi-user.
6. Add security headers, rate limiting, CORS policy and request-size limits appropriate to deployment.
7. Split routes, controllers, services and data access into separate modules as the project grows.
8. Add API documentation (for example, an OpenAPI specification) and deployment instructions.

## 13. Ownership and Credits

The repository is maintained under the GitHub account `AliShah1029384756`. The inspected repository does not identify third-party code credits or include a license file. Do not assume unrestricted reuse permissions without a confirmed license.

---

*Documentation reflects the source files inspected at the time of update. Re-check implementation details when the API changes.*
