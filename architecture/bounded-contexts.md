# Bounded Contexts

The system is organized into the following bounded contexts, which apply to
both the backend API and frontend applications.

---

## 1. Identity & Access Context

**Owns:** Users, Roles, Authentication, Authorization

- User registration, login, token management (JWT access + refresh)
- Role assignment via `user_roles` pivot table
- OTP verification for email/phone
- Session management

**API modules:** `app/api/v1/auth.py`, `app/api/v1/admin/users.py`,
`app/services/auth_service.py`, `app/models/user.py`

**Frontend modules:**

- `apps/admin/src/presentation/components/auth/`
- `apps/admin/src/domain/usecases/` (initiate2fa, verify2fa, etc.)
- `apps/admin/src/middleware.ts`

**Key rule:** Public registration is enabled. Only authenticated admins can
manage other users.

---

## 2. Portfolio Context

**Owns:** Projects, Project Images, Skills (linked)

- Project CRUD with rich-text content, multiple images, skill associations
- Skill CRUD with category assignment
- Public project listing/detail views

**API modules:** `app/api/v1/projects.py`, `app/api/v1/admin/projects.py`,
`app/api/v1/skills.py`, `app/api/v1/admin/skills.py`,
`app/services/project_service.py`, `app/services/skill_service.py`

**Frontend modules:**

- `apps/web/src/app/projects/` (public listing + detail)
- `apps/web/src/presentation/components/projects/`
- `apps/admin/src/presentation/components/dashboard/project/`
- `apps/admin/src/presentation/components/dashboard/skill/`

**Key rule:** A project must have at least one skill associated to be published.
Projects reference skills but do not own them — skills exist independently.

---

## 3. Content Context

**Owns:** Blog Posts, Categories, Tags

- Blog post CRUD with Markdown content, category/tag associations
- Category and tag CRUD (shared across content types)
- Public blog listing/detail views with filtering

**API modules:** `app/api/v1/blog_posts.py`, `app/api/v1/admin/blog_posts.py`,
`app/api/v1/categories.py`, `app/api/v1/admin/categories.py`,
`app/api/v1/tags.py`, `app/api/v1/admin/tags.py`

**Frontend modules:**

- `apps/web/src/app/blog/` (public listing + detail)
- `apps/web/src/presentation/components/blog/`
- `apps/admin/src/presentation/components/dashboard/blog/`
- `apps/admin/src/presentation/components/dashboard/category/`
- `apps/admin/src/presentation/components/dashboard/tag/`

**Key rule:** Categories are shared between blog posts and projects.
Tags are blog-post-specific only.

---

## 4. Career Context

**Owns:** Experiences, Educations

- Professional experience entries (company, position, date range)
- Academic education entries (institution, degree, field of study)
- Public resume view combining both

**API modules:** `app/api/v1/experiences.py`, `app/api/v1/admin/experiences.py`,
`app/api/v1/educations.py`, `app/api/v1/admin/educations.py`

**Frontend modules:**

- `apps/web/src/app/resume/` (public view)
- `apps/web/src/presentation/components/resume/`
- `apps/admin/src/presentation/components/dashboard/experience/`
- `apps/admin/src/presentation/components/dashboard/education/`

**Key rule:** Both experiences and educations are displayed in chronological
order (descending by start date) on the public resume page.

---

## 5. Media Context

**Owns:** Media files, File uploads

- File upload to DigitalOcean Spaces (S3-compatible)
- Media metadata (URL, type, alt text)
- Referenced by other contexts via URL strings

**API modules:** `app/api/v1/media.py`, `app/services/media_service.py`,
`app/models/other.py` → `Media`, `app/utils/media_upload.py`

**Frontend modules:**

- `apps/admin/src/presentation/components/dashboard/media/`

**Key rule:** Media files are immutable after upload. Deletion removes the
reference but does not cascade to entities using that media URL.

---

## 6. Configuration Context

**Owns:** Settings

- Key-value configuration for the admin dashboard
- Site-wide settings (site name, social links, metadata, etc.)

**API modules:** `app/api/v1/admin/settings.py`,
`app/services/setting_service.py`, `app/models/other.py` → `Setting`

**Frontend modules:**

- `apps/admin/src/presentation/components/dashboard/setting/`

**Key rule:** Settings are admin-only. Public endpoints do not expose settings.
