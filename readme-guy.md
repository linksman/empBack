# empBack — Employee Management Backend

A RESTful backend service for managing restaurant employee records, built as a Node.js/Express API with PostgreSQL. Designed for integration with enterprise HR systems.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js v23 |
| Framework | Express.js v4 |
| Database | PostgreSQL (via Sequelize ORM) |
| Authentication | Google OAuth 2.0 (google-auth-library, passport-google-oauth20) |
| Security | bcryptjs, jsonwebtoken, express-rate-limit |
| Validation | express-validator |
| Testing | Jest + Supertest |
| Containerization | Docker + Docker Compose |

---

## Project Structure

```
empBack/
├── app.js                    # Express app (no auth)
├── app2.js                   # Express app with Google OAuth
├── config/
│   └── db.js                 # Sequelize/PostgreSQL connection
├── models/
│   └── Employee.js           # Employee schema definition
├── controllers/
│   └── employeeController.js # Request/response handlers
├── routes/
│   └── employeeRoutes.js     # Route definitions
├── dal/
│   └── employeeDAL.js        # Data access layer
├── middlewares/
│   ├── rateLimiter.js        # 300 req / 15 min per IP
│   └── googleAuthenticator.js# Google token verification
├── validators/
│   └── employeeValidator.js  # Input validation rules
└── tests/
    └── test.js               # Jest CRUD test suite
```

---

## Employee Model

| Field | Type | Notes |
|---|---|---|
| `id` | UUID | Auto-generated primary key |
| `name` | String | Required, min 2 chars |
| `role` | String | Required, min 2 chars |
| `department` | String | Required, min 2 chars |
| `createdAt` | Timestamp | Auto-managed |
| `updatedAt` | Timestamp | Auto-managed |

---

## API Endpoints

Base path: `/employees`

| Method | Path | Description |
|---|---|---|
| `POST` | `/employees` | Create a new employee |
| `GET` | `/employees` | List all employees |
| `GET` | `/employees/:id` | Get employee by ID |
| `PUT` | `/employees/:id` | Update an employee |
| `DELETE` | `/employees/:id` | Delete an employee |

All routes include rate limiting (300 requests / 15 min per IP).

`app2.js` also exposes:

| Method | Path | Description |
|---|---|---|
| `POST` | `/auth/google` | Verify Google ID token, return user info |

### Example: Create Employee

```http
POST /employees
Content-Type: application/json
Authorization: Bearer <google-id-token>

{
  "name": "Jane Doe",
  "role": "Chef",
  "department": "Kitchen"
}
```

```json
201 Created
{
  "id": "a1b2c3d4-...",
  "name": "Jane Doe",
  "role": "Chef",
  "department": "Kitchen",
  "createdAt": "2025-01-01T00:00:00.000Z",
  "updatedAt": "2025-01-01T00:00:00.000Z"
}
```

---

## Setup & Running

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment

Create a `.env` file in the project root:

```env
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_DB=mydatabase
POSTGRES_USER=myuser
POSTGRES_PASSWORD=mypassword

# Required only for app2.js (Google OAuth)
GOOGLE_CLIENT_ID=your_google_client_id
CLIENT_URL=http://localhost:3000
```

For Railway cloud deployments, `DATABASE_URL` is also supported (see `config/db.js`).

### 3. Run the server

```bash
# Development (auto-reload via nodemon)
npm run dev

# Production — basic (no auth)
node app.js

# Production — with Google OAuth
node app2.js
```

The server listens on **port 5000** by default.

### 4. Run with Docker

```bash
docker-compose up --build
```

---

## Running Tests

```bash
npm test
```

The test suite covers full CRUD operations for employees, including bulk update and bulk delete scenarios, using Jest and Supertest.

---

## Architecture

The service follows a layered architecture with clear separation of concerns:

```
Request
  └─► Route (validation, rate limiting)
        └─► Controller (HTTP handling, error responses)
              └─► DAL (database queries via Sequelize)
                    └─► PostgreSQL
```

- **Two app entry points:** `app.js` for unauthenticated use, `app2.js` for Google OAuth-protected endpoints.
- **DAL pattern:** All database operations are encapsulated in `dal/employeeDAL.js`, keeping controllers clean.
- **Validation at the route level:** express-validator enforces field rules before any controller logic runs.
- **Rate limiting middleware:** Applied globally to all `/employees` routes.
