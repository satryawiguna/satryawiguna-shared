# Domain Modeling Task Prompt

Use this template when asking an AI agent to add a new entity
or modify an existing domain model that spans both the backend API
and frontend website.

---

## Context to Provide

1. **Entity name** — What is the new entity? (e.g., Testimonial, Certification, Service)
2. **Attributes** — List all fields with types, constraints, defaults
3. **Relationships** — How does it relate to existing entities?
   (User, Project, BlogPost, Skill, Category, Tag, Experience, Education, Media, Setting)
4. **Business rules** — What invariants apply? (reference `business/business-rules.md`)
5. **CRUD requirements** — Full CRUD, read-only, append-only?
6. **Auth boundaries** — Public, authenticated, admin-only?
7. **Frontend display** — Where on the website should this appear? (web page, admin dashboard, or both)

## Cross-Referencing Checklist

Each new entity must be documented in ALL applicable locations:

### 1. `satryawiguna-shared/business/glossary.md`

Add a glossary entry with:

- Description of the entity
- Key attributes
- Relationships to other entities
- API model location
- Frontend file locations

### 2. `satryawiguna-shared/business/business-rules.md`

Add business rules prefixed appropriately:

- Portfolio entities: `BP-{N}`
- Content entities: `BC-{N}`
- Career entities: `BE-{N}`
- Media entities: `BM-{N}`
- Configuration entities: `BCF-{N}`
- Identity entities: `BA-{N}`

### 3. `satryawiguna-shared/architecture/bounded-contexts.md`

Add the entity to its bounded context section, including:

- API module paths (`app/api/v1/{entity}.py`, `app/api/v1/admin/{entity}.py`)
- Frontend web paths (`apps/web/src/presentation/components/{entity}/`)
- Frontend admin paths (`apps/admin/src/presentation/components/dashboard/{entity}/`)
- Key rules unique to that context

### 4. `satryawiguna-shared/architecture/api-contracts.md`

Add API endpoint contracts for the new entity (both public and admin routes).

### 5. `satryawiguna-shared/architecture/seo-strategy.md`

If the entity has a public page, add JSON-LD structured data guidance.

## Backend Checklist

### Schema & Model

- [ ] SQLAlchemy model in `app/models/{entity}.py`
- [ ] Alembic migration in `alembic/versions/`
- [ ] Pydantic schemas: `{Entity}Base`, `{Entity}Create`, `{Entity}Update`, `{Entity}Response`
- [ ] Schema uses `from_attributes = True` for ORM mode

### Repository

- [ ] Repository class in `app/repositories/{entity}_repository.py`
- [ ] Extends `BaseRepository[{Model}]` from `app/repositories/base.py`
- [ ] Implements entity-specific query methods

### Service

- [ ] Service class in `app/services/{entity}_service.py`
- [ ] Constructor takes `db: AsyncSession`, creates repository instance
- [ ] Enforces business rules from `business/business-rules.md`
- [ ] Raises `NotFoundError` / `DuplicateError` from `app/core/exceptions.py` as needed

### API Routes

- [ ] Public read-only routes in `app/api/v1/{entity}.py`
- [ ] Admin CRUD routes in `app/api/v1/admin/{entity}.py`
- [ ] Uses `APIResponse.success()` / `APIResponse.error()` for responses
- [ ] Uses `create_pagination_meta()` for list endpoint pagination
- [ ] Admin routes use `get_current_user` dependency for auth
- [ ] Test files in `tests/test_{entity}.py`

## Frontend Checklist

### Shared Packages

- [ ] TypeScript types in `shared/types/src/entities/{entity}.ts`
- [ ] Export from `shared/types/src/index.ts`
- [ ] Shared API service class in `shared/api/src/services/{entity}Service.ts`
- [ ] Export from `shared/api/src/index.ts`

### Web App (apps/web)

- [ ] Repository in `apps/web/src/data/repositories/{entity}Repository.ts`
- [ ] Export from `apps/web/src/data/repositories/index.ts`
- [ ] React Query hook in `apps/web/src/presentation/hooks/use{Entity}.ts`
- [ ] Export from `apps/web/src/presentation/hooks/index.ts`
- [ ] Public page component in `apps/web/src/app/{entity}/`
- [ ] SEO metadata + structured data (JSON-LD) if public
- [ ] Loading (Skeleton), empty, and error states

### Admin Dashboard (apps/admin)

- [ ] Admin CRUD pages in `apps/admin/src/app/dashboard/{entity}/`
- [ ] Admin components in `apps/admin/src/presentation/components/dashboard/{entity}/`
- [ ] Admin hooks in `apps/admin/src/presentation/hooks/`
