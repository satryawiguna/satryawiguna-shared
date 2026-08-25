# API Contracts

This document describes the REST API contracts between the backend
(`satryawiguna-rest-api`) and frontend (`satryawiguna-website`).

---

## Response Envelope

Every API response follows this structure (via `app/utils/response.py` → `APIResponse`):

**Success (list):**

```json
{
  "success": true,
  "status": 200,
  "message": "Projects retrieved successfully",
  "data": [...],
  "pagination": {
    "total": 42,
    "page": 1,
    "limit": 10,
    "totalPages": 5,
    "hasNextPage": true,
    "hasPreviousPage": false
  },
  "timestamp": "2026-07-01T12:00:00.000Z"
}
```

**Success (single item — no pagination key):**

```json
{
  "success": true,
  "status": 200,
  "message": "Project retrieved successfully",
  "data": { ... },
  "timestamp": "2026-07-01T12:00:00.000Z"
}
```

**Error responses:**

```json
{
  "success": false,
  "status": 404,
  "message": "Project not found",
  "timestamp": "2026-07-01T12:00:00.000Z"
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

All auth endpoints are prefixed with `/api/v1/auth`.

### POST /api/v1/auth/login

Authenticate with email + password. Returns tokens + user profile.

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
  "success": true,
  "status": 200,
  "message": "Login successful",
  "data": {
    "accessToken": "eyJ...",
    "refreshToken": "eyJ...",
    "tokenType": "Bearer",
    "expiresIn": "15m",
    "refreshExpiresIn": "7d",
    "user": {
      "id": 1,
      "name": "Admin User",
      "email": "admin@satryawiguna.me",
      "isActive": true,
      "roles": [{ "id": 1, "name": "Admin" }]
    }
  },
  "timestamp": "2026-07-01T12:00:00.000Z"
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
  "success": true,
  "status": 201,
  "message": "User registered successfully",
  "data": { ... user object ... },
  "timestamp": "2026-07-01T12:00:00.000Z"
}
```

### POST /api/v1/auth/refresh

Exchange a refresh token for a new access token.

**Request:**

```json
{
  "refreshToken": "eyJ..."
}
```

**Response (200):** token data (same shape as login response)

### POST /api/v1/auth/forgot-password

Request a password reset email.

**Request:**

```json
{
  "email": "user@example.com"
}
```

**Response (200):**

```json
{
  "success": true,
  "status": 200,
  "message": "Password reset email sent",
  "timestamp": "2026-07-01T12:00:00.000Z"
}
```

### POST /api/v1/auth/reset-password

Reset password using token from email.

**Request:**

```json
{
  "token": "reset-token",
  "password": "newSecurePassword123"
}
```

### POST /api/v1/auth/change-password

Change password (authenticated).

**Requires:** `Authorization: Bearer <token>`

**Request:**

```json
{
  "currentPassword": "oldPassword",
  "newPassword": "newPassword123"
}
```

### POST /api/v1/auth/logout

Invalidate refresh token (authenticated).

**Requires:** `Authorization: Bearer <token>`

### POST /api/v1/auth/2fa/login

Initiate two-factor authentication login.

### POST /api/v1/auth/2fa/verify

Verify two-factor authentication code.

---

## Public Endpoints (Read-only)

All public endpoints support optional pagination via `?page=1&limit=10`.
When `limit` is omitted, all items are returned without a `pagination` key.
When `limit` is provided, the response includes a `pagination` object.

### GET /api/v1/projects

List published projects.

| Parameter   | Type | Default      | Description                    |
| ----------- | ---- | ------------ | ------------------------------ |
| `page`      | int  | 1            | Page number                    |
| `limit`     | int  | 10 (max 100) | Items per page; `null` for all |
| `sortBy`    | str  | created_at   | Field to sort by               |
| `sortOrder` | str  | DESC         | ASC or DESC                    |
| `keyword`   | str  | —            | Search in title/description    |

### GET /api/v1/projects/{project_id}

Get a single published project by ID.

**Includes:** skills (array), categories (array), images (array)

### GET /api/v1/blog-posts

List published blog posts.

| Parameter   | Type | Default      | Description                    |
| ----------- | ---- | ------------ | ------------------------------ |
| `page`      | int  | 1            | Page number                    |
| `limit`     | int  | 10 (max 100) | Items per page; `null` for all |
| `sortBy`    | str  | created_at   | Field to sort by               |
| `sortOrder` | str  | DESC         | ASC or DESC                    |
| `keyword`   | str  | —            | Search in title/excerpt        |
| `status`    | str  | —            | Filter by status               |

### GET /api/v1/blog-posts/{post_id}

Get a single published blog post by ID.

**Includes:** categories (array), tags (array)

### GET /api/v1/skills

List all skills.

| Parameter   | Type | Default      | Description                    |
| ----------- | ---- | ------------ | ------------------------------ |
| `page`      | int  | 1            | Page number                    |
| `limit`     | int  | 10 (max 100) | Items per page; `null` for all |
| `sortBy`    | str  | sort_order   | Field to sort by               |
| `sortOrder` | str  | ASC          | ASC or DESC                    |
| `keyword`   | str  | —            | Search in name                 |
| `category`  | int  | —            | Filter by category ID          |

### GET /api/v1/categories

List all categories (shared across blog and project contexts).

Supports optional pagination (`page`, `limit`) and filters (`sortBy`, `sortOrder`, `keyword`, `type`).

### GET /api/v1/tags

List all tags.

Supports optional pagination (`page`, `limit`) and filters (`sortBy`, `sortOrder`, `keyword`).

### GET /api/v1/experiences

List all experiences (sorted by sort_order → started_at desc).

Supports optional pagination and filters.

### GET /api/v1/educations

List all educations (sorted by sort_order → started_at desc).

Supports optional pagination and filters.

### GET /api/v1/users

List all users (authenticated).

**Requires:** `Authorization: Bearer <token>`

Supports optional pagination.

---

## Chat & Assistant (Public)

No authentication required. Rate-limited per `session_id`
(`CHAT_RATE_LIMIT_PER_MINUTE`, default 10/min).

### POST /api/v1/chat

Send a message and receive a RAG-generated reply. Omit `session_id` to start a new conversation.

**Request:**

```json
{
  "session_id": "optional-existing-session-id",
  "message": "I'd like to work with Satrya"
}
```

**Response (200):**

```json
{
  "success": true,
  "status": 200,
  "message": "Chat response generated successfully",
  "data": {
    "session_id": "550e8400-e29b-41d4-a716-446655440000",
    "reply": "Satrya is open to new projects — I can help you set up a quick call!",
    "sources": [{ "document_id": 12, "title": "Contact.md" }],
    "booking": {
      "url": "https://calendly.com/satryawiguna/30min",
      "message": "Book a meeting with Satrya"
    }
  },
  "timestamp": "2026-08-25T12:00:00.000Z"
}
```

Contract notes:

- `booking` is **optional** — present only when the assistant detects booking
  intent (the "right moment"); omitted otherwise, and the frontend renders nothing.
- `booking.url` opens Calendly in a **new tab** (frontend contract).
- `booking.message` is the CTA label text.

### POST /api/v1/chat/voice

Same flow via audio (Whisper STT + TTS). Adds `transcript` and `reply_audio_url`;
`booking` is included when detected so the frontend can show a visual CTA card.

### GET /api/v1/chat/{session_id}/history

Returns prior messages for a session. History items carry no `booking` field —
the offer is a one-time response attribute.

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
| Media       | `/api/v1/admin/media`       | File upload (multipart)      |
| Settings    | `/api/v1/admin/settings`    | Key-value config             |

---

## Pagination

All list endpoints use cursor-less offset pagination.

**Request:**

```
GET /api/v1/projects?page=2&limit=10
```

**Response pagination object:**

```json
{
  "total": 42,
  "page": 2,
  "limit": 10,
  "totalPages": 5,
  "hasNextPage": true,
  "hasPreviousPage": false
}
```

- `page` starts at 1
- `limit` defaults to 10, max 100
- `limit=null` returns all items without pagination metadata
- `total` is the total number of items across all pages
- `totalPages` is `ceil(total / limit)`
- `hasNextPage` / `hasPreviousPage` are convenience booleans

---

## Error Contract

Errors follow a standard pattern across all endpoints. The backend raises
custom exception classes defined in `app/core/exceptions.py`:

| HTTP Status | Exception            | When                          |
| ----------- | -------------------- | ----------------------------- |
| 400         | `BusinessLogicError` | Domain rule violation         |
| 401         | (JWT/invalid token)  | Missing/invalid/expired token |
| 403         | (permissions)        | Insufficient permissions      |
| 404         | `NotFoundError`      | Resource not found            |
| 409         | `DuplicateError`     | Unique constraint violation   |
| 422         | (Pydantic)           | Schema validation failure     |
