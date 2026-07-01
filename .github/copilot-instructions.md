# Shared Context Repository

This repository contains cross-cutting product, business, and architecture context
shared between **satryawiguna-rest-api** (backend) and **satryawiguna-website** (frontend).

## Purpose

Agents working in either sibling repo should reference this repo for:

- **Product vision, PRD, goals & metrics** (`product/`) — what we're building and why
- **User stories** (`product/user-stories.md`) — what each role needs
- **Business rules & glossary** (`business/`) — domain invariants and shared terminology
- **Architecture, API contracts, SEO, NFRs** (`architecture/`) — bounded contexts, integration points, endpoint contracts, SEO conventions, quality attributes
- **Reusable task prompts** (`prompts/`) — templates for common agent tasks

## How to Use

When asked about domain terms, business rules, product decisions, or cross-cutting
architecture, first check the files in this repository before making assumptions.

Use the prompts in `prompts/` as templates when starting a new backend endpoint,
frontend page, or domain model.

## File Index

| Path                                          | Content                                                |
| --------------------------------------------- | ------------------------------------------------------ |
| `product/vision.md`                           | Elevator pitch, audience, core purpose, key principles |
| `product/prd.md`                              | Full Product Requirements Document                     |
| `product/goals-and-metrics.md`                | Product goals and success metrics                      |
| `product/user-stories.md`                     | User stories by role (admin, staff, end-user)          |
| `business/glossary.md`                        | Shared domain terminology                              |
| `business/business-rules.md`                  | Domain invariants (BA-_, BP-_, etc.)                   |
| `architecture/bounded-contexts.md`            | Module boundaries across the system                    |
| `architecture/api-contracts.md`               | REST API endpoint contracts                            |
| `architecture/seo-strategy.md`                | SEO conventions (metadata, OG, Twitter, JSON-LD)       |
| `architecture/non-functional-requirements.md` | Performance, scalability, security, etc. (NFR-\*)      |
| `prompts/backend-api-task.md`                 | Reusable prompt for building/editing API endpoints     |
| `prompts/frontend-page-task.md`               | Reusable prompt for building/editing frontend pages    |
| `prompts/domain-modeling-task.md`             | Reusable prompt for adding new domain entities         |

## Sibling Repositories

- **`../satryawiguna-rest-api/`** — FastAPI backend (Python, SQLAlchemy, MySQL)
- **`../satryawiguna-website/`** — Next.js frontend (Turborepo, MUI v5, React Query)
