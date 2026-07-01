# satryawiguna-shared

Shared product, business, and architecture context for the Satrya Wiguna
portfolio platform — consumed by both the backend API and frontend website.

## Repos Using This Context

| Repo                                                 | Tech Stack                   |
| ---------------------------------------------------- | ---------------------------- |
| [`satryawiguna-rest-api`](../satryawiguna-rest-api/) | FastAPI + SQLAlchemy + MySQL |
| [`satryawiguna-website`](../satryawiguna-website/)   | Next.js + Turborepo + MUI v5 |

## Structure

```
├── .github/
│   └── copilot-instructions.md   ← Auto-loaded instructions for Copilot agents
├── product/
│   ├── vision.md                 ← Product vision, audience, principles
│   ├── prd.md                    ← Full Product Requirements Document
│   ├── goals-and-metrics.md      ← Product goals and success metrics
│   └── user-stories.md           ← User stories by role
├── business/
│   ├── glossary.md               ← Shared domain terminology
│   └── business-rules.md         ← Domain invariants (BA-*, BP-*, etc.)
├── architecture/
│   ├── bounded-contexts.md       ← Module boundaries across the system
│   ├── api-contracts.md          ← REST API endpoint contracts
│   ├── seo-strategy.md           ← SEO conventions (metadata, OG, JSON-LD)
│   └── non-functional-requirements.md  ← Quality attributes (NFR-*)
├── diagrams/                     ← Architecture and ER diagrams (future)
└── prompts/                      ← Reusable agent prompts
    ├── backend-api-task.md       ← Template for API endpoint tasks
    ├── frontend-page-task.md     ← Template for frontend page tasks
    └── domain-modeling-task.md   ← Template for domain modeling tasks
```

## How Agents Use This

When working in either sibling repo, Copilot agents reference this repo
for shared knowledge. The `.github/copilot-instructions.md` in each sibling
repo contains a pointer to this context.
