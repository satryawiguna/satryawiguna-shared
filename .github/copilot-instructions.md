# Shared Context Repository

This repository contains cross-cutting product, business, and architecture context
shared between **satryawiguna-rest-api** (backend) and **satryawiguna-website** (frontend).

## Purpose

Agents working in either sibling repo should reference this repo for:

- **Product vision & requirements** (`product/`) — what we're building and why
- **Business rules & glossary** (`business/`) — domain invariants and shared terminology
- **Architecture & API contracts** (`architecture/`) — bounded contexts, integration points, endpoint contracts

## How to Use

When asked about domain terms, business rules, product decisions, or cross-cutting
architecture, first check the files in this repository before making assumptions.

## Sibling Repositories

- **`../satryawiguna-rest-api/`** — FastAPI backend (Python, SQLAlchemy, MySQL)
- **`../satryawiguna-website/`** — Next.js frontend (Turborepo, MUI v5, React Query)
