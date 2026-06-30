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
│   └── vision.md                 ← Product vision, audience, principles
├── business/
│   ├── glossary.md               ← Shared domain terminology
│   └── business-rules.md         ← Domain invariants (BA-*, BP-*, etc.)
├── architecture/
│   ├── bounded-contexts.md       ← Module boundaries across the system
│   └── api-contracts.md          ← REST API endpoint contracts
├── diagrams/                     ← Architecture and ER diagrams (future)
└── prompts/                      ← Reusable agent prompts (future)
```

## How Agents Use This

When working in either sibling repo, Copilot agents reference this repo
for shared knowledge. The `.github/copilot-instructions.md` in each sibling
repo contains a pointer to this context.
