# Product Vision

## Elevator Pitch

A personal portfolio and professional presence platform that showcases
Satrya Wiguna's software engineering work, skills, and experience —
with a public-facing website and a private admin dashboard for content management.

## Target Audience

- **Recruiters & hiring managers** — evaluating technical fit and project quality
- **Fellow engineers** — reviewing code, architecture, and technical blog posts
- **Cliients & collaborators** — assessing capabilities for potential partnerships

## Core Purpose

Provide a single, well-crafted digital presence that demonstrates technical
excellence across full-stack development, from clean API design to polished UI.

## Key Principles

1. **Content-first** — The portfolio is driven by structured data managed through
   the admin dashboard. The public site is a read-only presentation layer.
2. **Separation of concerns** — Backend (REST API) and frontend (Next.js apps)
   are independent deployments communicating via well-defined API contracts.
3. **Progressive enhancement** — Public pages should work without JavaScript
   where possible; admin dashboard is JS-dependent by nature.
4. **Security by design** — Admin dashboard is gated by JWT authentication;
   public endpoints are read-only and rate-limited.
5. **Maintainability** — Clean Architecture on both sides, with explicit
   dependency rules and comprehensive test coverage.
