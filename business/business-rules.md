# Business Rules

Domain invariants that apply across all projects. These rules must be enforced
by the backend API and respected by the frontend.

---

## Identity & Access

### Authentication

- **BA-1:** Passwords must be bcrypt-hashed before storage. Plaintext passwords
  are never logged or exposed in API responses.
- **BA-2:** JWT access tokens expire after 30 minutes. Refresh tokens expire
  after 7 days and can be revoked.
- **BA-3:** A user can have multiple valid refresh tokens (one per device/session)
  but only one active access token per refresh token.
- **BA-4:** OTP codes are 6-digit numeric, expire after 10 minutes, and are
  single-use.

### Authorization

- **BA-5:** Public endpoints are read-only. All mutations (POST, PUT, PATCH, DELETE)
  require authentication.
- **BA-6:** Admin endpoints require a valid JWT with an active user account.
  Role-based gating is not yet granular — authentication is the gate.

### User Management

- **BA-7:** A user cannot delete their own account via the API. Account deletion
  is a manual process.
- **BA-8:** Email addresses must be unique across all users.
- **BA-9:** A disabled user (`is_active = false`) cannot authenticate or access
  any protected endpoint.

---

## Portfolio

### Projects

- **BP-1:** A project slug must be unique across all projects.
- **BP-2:** A project must have at least one skill associated before it can be
  published (`is_published = true`).
- **BP-3:** Only one project image can be marked as `is_primary` at a time.
  Setting a new primary image unsets the previous one.
- **BP-4:** Published projects with `ended_at` in the past are considered
  "archived" and appear after active/in-progress projects in listings.
- **BP-5:** Soft delete is not used — project deletion is permanent after
  confirmation.

### Skills

- **BP-6:** A skill name must be unique.
- **BP-7:** Skills without a category are valid (uncategorized skills appear
  at the end of listings).
- **BP-8:** Deleting a category sets `category_id = NULL` on affected skills
  (categories are not required).

---

## Content

### Blog Posts

- **BC-1:** A blog post slug must be unique across all posts.
- **BC-2:** A blog post must have at least one category to be published.
- **BC-3:** Tags are optional. A post with no tags is valid.
- **BC-4:** The `published_at` timestamp is set automatically when `is_published`
  transitions from `false` to `true`. It is not user-editable.
- **BC-5:** Unpublished posts (`is_published = false`) are never visible on
  public endpoints, even if the slug is known.

### Categories & Tags

- **BC-6:** A category name must be unique (shared across blog and project contexts).
- **BC-7:** A tag name must be unique.
- **BC-8:** Deleting a category cascades — all `blog_post_categories` and
  `project_categories` entries for that category are removed.
- **BC-9:** Deleting a tag cascades — all `blog_post_tags` entries for that
  tag are removed.

---

## Career

### Experiences

- **BE-1:** Only one experience can be marked `is_current = true` at a time.
- **BE-2:** If `is_current = true`, `ended_at` must be `NULL`.
- **BE-3:** Experiences are sorted by `sort_order` (ascending), then by
  `started_at` (descending) as tiebreaker.

### Educations

- **BE-4:** GPA is optional and stored as a decimal. If provided, it must be
  between 0.0 and 4.0.
- **BE-5:** Educations are sorted by `sort_order` (ascending), then by
  `started_at` (descending) as tiebreaker.

---

## Media

- **BM-1:** Supported upload formats: PNG, JPG, JPEG, GIF, WebP, PDF, SVG.
  Maximum file size: 10 MB.
- **BM-2:** Uploaded files are immutable. Updates require a new upload and
  manual cleanup of the old file.
- **BM-3:** Deleting a media entry does not automatically update entities
  that reference that media URL. Those references become broken links.
- **BM-4:** Media files are stored in DigitalOcean Spaces with a key structure:
  `{entity_type}/{uuid}.{extension}`.

---

## Configuration

- **BCF-1:** Settings are key-value pairs. Keys must be unique within a group.
- **BCF-2:** The `type` field indicates the expected value type (`string`,
  `integer`, `boolean`, `json`). The API validates values against this type
  on write.
- **BCF-3:** Settings are never exposed on public endpoints.

## Engagement & Scheduling

- **BEN-1:** The assistant may offer a meeting-booking link when a visitor
  signals intent to work with Satrya — hiring, consulting, collaboration,
  project inquiry, or explicitly asking to meet/call. It must not push the
  offer in unrelated conversations.
- **BEN-2:** The booking offer always uses the configured static Calendly URL
  (`CALENDLY_URL`). The assistant never invents or modifies a booking link.
- **BEN-3:** Scheduling, availability, and confirmation are fully delegated to
  Calendly. The backend stores no booking data in the MVP.
- **BEN-4:** The booking offer is optional metadata on a chat response. A reply
  with no booking intent is unchanged from today's behavior.
