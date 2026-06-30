# API Contracts

This document describes the REST API contracts between the backend
(`satryawiguna-rest-api`) and frontend (`satryawiguna-website`).

---

## Response Envelope

Every API response follows this structure:

```json
{
  "success": true,
  "message": "Operation successful",
  "data": { ... },
  "meta": {
    "page": 1,
    "per_page": 10,
    "total": 42,
    "total_pages": 5
  }
}
```

**Error responses:**

```json
{
  "success": false,
  "message": "Human-readable error description",
  "data": null,
  "meta": null
}
```

HTTP status codes used:

- `200` — Success
- `201` — Created
- `400` — Bad Request / Validation Error
- `401` — Unauthenticated
- `403` — Forbidden
- `404` — Not Found
- `409` — Conflict (Duplicate)
- `422` — Unprocessable Entity
- `500` — Internal Server Error

---

## Authentication

### POST /api/v1/auth/login

Authenticate with email + password. Returns access + refresh tokens.

**Request:**

```json
{
  "email": "user@example.com",
  "password": "securepassword"
}
```

**Response (200):**

```json
{
  "access_token": "eyJ...",
  "refresh_token": "eyJ...",
  "token_type": "bearer"
}
```

### POST /api/v1/auth/refresh

Exchange a refresh token for a new access token.

**Request:**

```json
{
  "refresh_token": "eyJ..."
}
```

**Response (200):**

```json
{
  "access_token": "eyJ...",
  "refresh_token": "eyJ...",
  "token_type": "bearer"
}
```

### POST /api/v1/auth/register

Create a new user account.

**Request:**

```json
{
  "name": "New User",
  "email": "new@example.com",
  "password": "securepassword"
}
```

**Response (201):**

```json
{
  "id": 1,
  "name": "New User",
  "email": "new@example.com",
  "is_active": true,
  "is_verified": false
}
```

### POST /api/v1/auth/verify-otp

Verify email/phone via OTP.

**Request:**

```json
{
  "email": "user@example.com",
  "otp": "123456"
}
```

**Response (200):**

```json
{
  "message": "Account verified successfully"
}
```

---

## Public Endpoints (Read-only)

All public endpoints support pagination via `?page=1&per_page=10` and
return the standard envelope with `meta`.

### GET /api/v1/projects

List published projects.

| Parameter  | Type | Default | Description                 |
| ---------- | ---- | ------- | --------------------------- |
| `page`     | int  | 1       | Page number                 |
| `per_page` | int  | 10      | Items per page              |
| `category` | str  | —       | Filter by category slug     |
| `skill`    | str  | —       | Filter by skill slug        |
| `search`   | str  | —       | Search in title/description |

### GET /api/v1/projects/{slug}

Get a single published project by slug.

**Includes:** skills (array), categories (array), images (array)

### GET /api/v1/blog-posts

List published blog posts.

| Parameter  | Type | Default | Description             |
| ---------- | ---- | ------- | ----------------------- |
| `page`     | int  | 1       | Page number             |
| `per_page` | int  | 10      | Items per page          |
| `category` | str  | —       | Filter by category slug |
| `tag`      | str  | —       | Filter by tag slug      |
| `search`   | str  | —       | Search in title/excerpt |

### GET /api/v1/blog-posts/{slug}

Get a single published blog post by slug.

**Includes:** categories (array), tags (array)

### GET /api/v1/skills

List all skills.

| Parameter  | Type | Default | Description             |
| ---------- | ---- | ------- | ----------------------- |
| `category` | str  | —       | Filter by category slug |

### GET /api/v1/categories

List all categories (shared across blog and project contexts).

### GET /api/v1/tags

List all tags.

### GET /api/v1/experiences

List all experiences (sorted by sort_order → started_at desc).

### GET /api/v1/educations

List all educations (sorted by sort_order → started_at desc).

### GET /api/v1/users/me

Get the currently authenticated user's profile.

**Requires:** `Authorization: Bearer <token>`

---

## Admin Endpoints (Authenticated)

All admin endpoints are prefixed with `/api/v1/admin/` and require
`Authorization: Bearer <token>`.

### Standard CRUD pattern

| Method   | Endpoint                        | Description      |
| -------- | ------------------------------- | ---------------- |
| `GET`    | `/api/v1/admin/{resource}`      | List (paginated) |
| `GET`    | `/api/v1/admin/{resource}/{id}` | Get by ID        |
| `POST`   | `/api/v1/admin/{resource}`      | Create           |
| `PUT`    | `/api/v1/admin/{resource}/{id}` | Full update      |
| `PATCH`  | `/api/v1/admin/{resource}/{id}` | Partial update   |
| `DELETE` | `/api/v1/admin/{resource}/{id}` | Delete           |

### Admin Resources

| Resource    | Path                        | Notes                        |
| ----------- | --------------------------- | ---------------------------- |
| Users       | `/api/v1/admin/users`       | Cannot delete self           |
| Projects    | `/api/v1/admin/projects`    | Includes image management    |
| Blog Posts  | `/api/v1/admin/blog-posts`  | Markdown content             |
| Categories  | `/api/v1/admin/categories`  | Shared across blog + project |
| Tags        | `/api/v1/admin/tags`        | Blog-posts only              |
| Skills      | `/api/v1/admin/skills`      | Optional category            |
| Experiences | `/api/v1/admin/experiences` | `is_current` flag            |
| Educations  | `/api/v1/admin/educations`  | Optional GPA                 |
| Media       | `/api/v1/admin/media`       | File upload                  |
| Settings    | `/api/v1/admin/settings`    | Key-value config             |

---

## Pagination

All list endpoints use cursor-less offset pagination.

**Request:**

```
GET /api/v1/projects?page=2&per_page=10
```

**Response meta:**

```json
{
  "page": 2,
  "per_page": 10,
  "total": 42,
  "total_pages": 5
}
```

- `page` starts at 1
- `per_page` defaults to 10, max 100
- `total` is the total number of items across all pages
- `total_pages` is `ceil(total / per_page)`

---

## Error Contract

Errors follow a standard pattern across all endpoints:

| Error                 | HTTP Status | When                               |
| --------------------- | ----------- | ---------------------------------- |
| `NotFoundError`       | 404         | Resource not found                 |
| `DuplicateError`      | 409         | Unique constraint violation        |
| `AuthenticationError` | 401         | Missing/invalid/expired token      |
| `AuthorizationError`  | 403         | Insufficient permissions           |
| `BusinessLogicError`  | 400         | Domain rule violation              |
| `ValidationError`     | 422         | Pydantic schema validation failure |
