# Backend API Task Prompt

Use this template when asking an AI agent to create or modify
a backend API endpoint in **satryawiguna-rest-api**.

---

## Context to Provide

1. **Entity / Domain** — Which entity does this endpoint operate on?
   (e.g., Project, BlogPost, Experience, Skill, Media, Setting, User)
2. **Operation** — CRUD or custom action?
3. **Auth requirements** — Public read-only, authenticated, admin-only?
4. **Business rules** — Reference relevant rules from `business/business-rules.md`
   (e.g., BA-2, BP-1, BC-4, BE-1)
5. **Existing code** — Is there an existing service/repository/model to extend?

## Convention Reminders

### Architecture Layers

```
API (route handler) → Service (business logic) → Repository (data access) → Model (SQLAlchemy)
```

- **Public routes:** `app/api/v1/{entity}.py` (read-only, no auth)
- **Admin routes:** `app/api/v1/admin/{entity}.py` (authenticated, full CRUD)

### Response Envelope

All endpoints return the `APIResponse` format (`app/utils/response.py`):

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

- Use `APIResponse.success(data=..., pagination=...)` for success responses
- Use `APIResponse.error(message=..., status=...)` for error responses
- Build pagination meta with `create_pagination_meta(total, page, limit)` from `app/utils/pagination.py`

### Naming Conventions

| Layer       | Convention                                       | Example                                   |
| ----------- | ------------------------------------------------ | ----------------------------------------- |
| API route   | `app/api/v1/{entity}.py`                         | `app/api/v1/projects.py`                  |
| Admin route | `app/api/v1/admin/{entity}.py`                   | `app/api/v1/admin/projects.py`            |
| Service     | `app/services/{entity}_service.py`               | `app/services/project_service.py`         |
| Repository  | `app/repositories/{entity}_repository.py`        | `app/repositories/project_repository.py`  |
| Base repo   | `app/repositories/base.py` → `BaseRepository[T]` | Generic async CRUD base class             |
| Model       | `app/models/{entity}.py` → PascalCase class      | `app/models/project.py` → `class Project` |
| Schema      | `app/schemas/{entity}.py`                        | `app/schemas/project.py`                  |

### Database & Session

- Session provided via `Depends(get_db)` from `app/core/database.py`
- Use `AsyncSession` with SQLAlchemy 2.0 `select()` style
- Paginate queries using `paginate_async(db, stmt, page, limit)` from `app/utils/pagination.py`
- Service always receives `db: AsyncSession` in constructor

### Validation

- Use Pydantic v2 schemas for request/response validation
- Separate schemas: `{Entity}Base`, `{Entity}Create`, `{Entity}Update`, `{Entity}Response`
- Input schemas live in `app/schemas/{entity}.py`
- Config: `model_config = {"from_attributes": True}` (or `class Config: from_attributes = True`)

### Exceptions

Use custom exceptions from `app/core/exceptions.py`:

| Exception        | When to raise               |
| ---------------- | --------------------------- |
| `NotFoundError`  | Entity not found            |
| `DuplicateError` | Unique constraint violation |

### Admin Route Pattern

Admin routes require authentication and mirror public routes with full CRUD:

```python
from fastapi import APIRouter, Depends
from sqlalchemy.ext.asyncio import AsyncSession
from app.core.database import get_db
from app.core.security import get_current_user
from app.models.user import User

router = APIRouter()

@router.post("")
async def create_entity(
    data: EntityCreate,
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),
):
    ...
```

## Checklist

- [ ] Created/updated Pydantic schema (`app/schemas/{entity}.py`)
- [ ] Created/updated SQLAlchemy model (`app/models/{entity}.py`)
- [ ] Created Alembic migration (`alembic/versions/`)
- [ ] Created/updated repository class extending `BaseRepository` (`app/repositories/{entity}_repository.py`)
- [ ] Created/updated service class (`app/services/{entity}_service.py`)
- [ ] Registered route in public router (`app/api/v1/{entity}.py`)
- [ ] Registered route in admin router (`app/api/v1/admin/{entity}.py`) if needed
- [ ] Added authentication / permission checks
- [ ] Applied relevant business rules from `business/business-rules.md`
- [ ] Used `APIResponse` + `create_pagination_meta` for consistent responses
- [ ] Added tests (`tests/test_{entity}.py`)
- [ ] Updated API contract docs in `satryawiguna-shared/architecture/api-contracts.md`
