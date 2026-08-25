# Domain Glossary

Shared terminology used across all projects. These definitions take precedence
over any local interpretation in individual repos.

---

## Core Entities

### User

A registered account with access to the admin dashboard.

- Has email, password (bcrypt-hashed), name, phone, and OTP fields
- Can have multiple roles assigned via the `user_roles` pivot table
- Has `is_active` (soft disable) and `is_verified` (email/phone confirmed) flags
- **API:** `app/models/user.py` → SQLAlchemy model
- **Frontend:** `shared/types/entities/index.ts`

### Role

A named permission group (e.g., "admin", "editor").

- Assigned to users through the `user_roles` many-to-many relationship
- Not yet granular — currently user-level feature gating

### Project

A portfolio project showcasing work.

- Has title, slug (URL-friendly), description, excerpt, and rich-text content
- Supports multiple images via `project_images` (one can be primary)
- Linked to skills (which technologies were used) and categories
- Can be published (`is_published`) or kept as draft
- Has optional date range (`started_at`, `ended_at`) and sort order
- **API:** `app/models/project.py` → `Project`, `ProjectImage`
- **Frontend (web):** `apps/web/src/data/projects.ts`, `apps/web/src/app/projects/`
- **Frontend (admin):** `apps/admin/src/presentation/components/dashboard/project/`

### Blog Post

A published article or technical write-up.

- Has title, slug, excerpt, and rich-text content (Markdown via `@uiw/react-md-editor` on admin)
- Can be published (`is_published`, `published_at`) or kept as draft
- Categorized via `blog_post_categories` (one post can have many categories)
- Tagged via `blog_post_tags` (one post can have many tags)
- **API:** `app/models/blog.py`
- **Frontend (web):** `apps/web/src/app/blog/`
- **Frontend (admin):** `apps/admin/src/presentation/components/dashboard/blog/`

### Category

A grouping label for blog posts or projects.

- Has name, slug, and optional description
- Reused across both blog posts (`blog_post_categories`) and projects (`project_categories`)
- Also applies to skills (`skills.category_id`)
- **API:** `app/models/blog.py` → `Category`

### Tag

A lightweight label for blog posts only.

- Has name and slug
- Many-to-many with blog posts via `blog_post_tags`
- **API:** `app/models/blog.py` → `Tag`

### Skill

A technical competency, programming language, tool, or framework.

- Has name, slug, proficiency level, and optional sort order
- Can optionally belong to a category (e.g., "Language", "Framework", "Tool")
- Linked to projects via `project_skills` to show which skills were used
- **API:** `app/models/other.py` → `Skill`
- **Frontend (web):** `apps/web/src/data/skillRepository.ts`
- **Frontend (admin):** `apps/admin/src/presentation/components/dashboard/skill/`

### Experience

A professional work experience entry.

- Has company name, position/title, description, location
- Supports date range (`started_at`, `ended_at`) with `is_current` for ongoing roles
- Has sort order for display sequencing
- **API:** `app/models/experience.py`

### Education

An academic qualification entry.

- Has institution name, degree, field of study, description
- Supports date range (`started_at`, `ended_at`) and optional GPA
- Has sort order for display sequencing
- **API:** `app/models/education.py`

### Media

An uploaded file (image, document, etc.) stored in DigitalOcean Spaces.

- Has URL (S3-compatible), MIME type, and alt text
- Referenced by other entities via URL strings (media URLs are stored as strings on entities)
- **API:** `app/models/other.py` → `Media`

### Setting

A key-value configuration entry for the admin dashboard.

- Has key, value, type hint, and group name for organization
- Used for site-wide configuration (site name, social links, etc.)
- **API:** `app/models/other.py` → `Setting`

---

## Engagement & Scheduling

### Chat Session

An anonymous, client-tracked conversation with the site assistant.

- Identified by a client-generated `session_id` (UUID string)
- Stores `created_at` / `updated_at`; messages cascade on delete
- Lives on the Supabase Postgres RAG database (`RagBase`) — no FK to the core MySQL users table
- **API:** `app/models/chat.py` → `ChatSession`

### Chat Message

A single turn (user or assistant) within a chat session.

- Has a role (`USER` / `ASSISTANT`) and text content
- **API:** `app/models/chat.py` → `ChatMessage`

### Assistant (Persona)

The named AI assistant that answers questions about Satrya.

- Persona name configured via `CHAT_ASSISTANT_NAME` (default: "Erna Widhiastuti")
- Backed by RAG (semantic search over the knowledge base) + OpenAI chat completion
- **API:** `app/services/chat_service.py`

### Meeting Booking

An offer, surfaced by the assistant, for a visitor to schedule a call/meeting with Satrya.

- Returned as optional `booking` metadata on a chat response (not a separate resource)
- Delegates entirely to Calendly — the backend only supplies the link
- **API:** `BookingOffer` schema in `app/schemas/chat.py`

### Calendly

External scheduling service (https://calendly.com) that handles slot selection,
availability, and booking confirmations for the meeting offer.

- The booking link is a single configured URL (`CALENDLY_URL`)
- Not owned by this system; no backend integration in the MVP

---

## Cross-Cutting Concepts

### Public (Web)

The public-facing Next.js app at `apps/web/` (port 3000).

- Read-only views of projects, blog posts, skills, resume (experience + education)
- Uses `shared-api` Axios client for data fetching from the REST API
- Styled with MUI + Tailwind, dark theme, Space Grotesk + Inter fonts

### Admin (Dashboard)

The private admin dashboard at `apps/admin/` (port 3001).

- Full CRUD for all entities: users, projects, blog posts, skills, categories,
  tags, experiences, educations, media, settings
- JWT-based auth with login/register flows
- Protected by `middleware.ts` redirecting unauthenticated users to `/login`

### API (Backend)

The FastAPI REST API at `satryawiguna-rest-api/`.

- Layered architecture: API → Services → Repositories → Models
- JWT access + refresh token authentication
- Paginated list endpoints with consistent envelope responses
