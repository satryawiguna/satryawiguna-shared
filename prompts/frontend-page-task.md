# Frontend Page Task Prompt

Use this template when asking an AI agent to create or modify
a page or component in **satryawiguna-website** (Next.js + Turborepo).

---

## Context to Provide

1. **App** — `apps/web/` (public) or `apps/admin/` (dashboard)?
2. **Route / Page** — What page is this? (e.g., Home, Projects, Blog, Resume, About)
3. **Data source** — Static data, API fetch (React Query), or hardcoded?
   - API endpoints from `satryawiguna-rest-api`
   - Shared API services: `shared/api/src/services/{entity}Service.ts`
   - Web data repositories: `apps/web/src/data/repositories/{entity}Repository.ts`
   - Existing hooks: `apps/web/src/presentation/hooks/` (useProjects, useSkills, useBlog)
4. **Entity** — Which domain entity? (Project, BlogPost, Experience, etc.)
5. **Business rules** — Any display rules from `business/business-rules.md`?
6. **SEO requirements** — Refer to `architecture/seo-strategy.md` for metadata, OG, JSON-LD

## Convention Reminders

### Folder Structure

**Public web app (`apps/web/`)**

```
src/
├── app/                     # Next.js App Router pages
│   ├── page.tsx              # Route component + metadata export
│   ├── layout.tsx            # Root layout + global metadata
│   ├── globals.css
│   └── {slug}/
│       └── page.tsx          # Dynamic routes
├── presentation/
│   ├── components/
│   │   ├── common/           # Shared UI components (PageShell, ClientBox, etc.)
│   │   └── {domain}/         # Domain-specific (home/, projects/, blog/, about/, resume/)
│   ├── hooks/                # React Query hooks (useProjects, useSkills, useBlog)
│   └── theme/                # MUI theme
├── domain/
│   ├── entities/             # Domain logic / types
│   └── usecases/             # Use case classes
├── infrastructure/
│   ├── config/               # App constants, env config
│   └── utils/                # Logger, other utilities
└── data/
    ├── repositories/         # Data access layer (blogRepository, projectRepository, skillRepository)
    ├── {entity}.ts           # Static/mock data files
    └── ...
```

**Admin dashboard (`apps/admin/`)**

```
src/
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   ├── login/
│   │   └── page.tsx
│   ├── register/
│   │   └── page.tsx
│   └── dashboard/
│       └── .../{entity}/     # CRUD pages per entity
├── presentation/
│   ├── components/
│   │   ├── common/
│   │   ├── dashboard/{entity}/
│   │   ├── auth/
│   │   └── forms/
│   ├── hooks/
│   └── theme/
├── domain/
├── infrastructure/
├── data/
└── middleware.ts              # Auth guard for protected routes
```

**Shared packages (`shared/`)**

| Package             | Content                                       |
| ------------------- | --------------------------------------------- |
| `shared/types/`     | TypeScript entity types (User, Project, etc.) |
| `shared/api/`       | Axios client + API service classes            |
| `shared/constants/` | Shared constants                              |
| `shared/store/`     | Shared state management                       |

### Data Fetching Pattern

The data flow is: **Hook → Repository → Shared API Service → Axios Client**

```typescript
// 1. Shared type (shared/types/src/entities/project.ts)
interface Project { id: number; title: string; slug: string; ... }

// 2. Shared API service (shared/api/src/services/projectService.ts)
//    Uses apiClient from shared/api

// 3. Web repository (apps/web/src/data/repositories/projectRepository.ts)
//    Wraps shared-api service for the web app context

// 4. Hook (apps/web/src/presentation/hooks/useProjects.ts)
export const useProjects = () => useQuery({
  queryKey: ['projects'],
  queryFn: () => projectRepository.getProjects(),
});
```

### Page Metadata

Every `page.tsx` must export a `Metadata` object per `architecture/seo-strategy.md`:

- `title` — `"{Page Name} | Satrya Wiguna"` (home omits suffix)
- `description` — max 160 chars
- `openGraph` — title, description, image, url, siteName
- `twitter` — card, title, description, image
- `alternates.canonical` — canonical URL

### Dynamic Pages

Use `generateMetadata()` for project detail, blog post detail pages.

### Styling

- MUI v5 `sx` prop for component-level styles
- Dark theme with colors from the existing theme (`apps/web/src/presentation/theme/`)
- Fonts: Space Grotesk (headings), Inter (body) — via `layout.tsx` `next/font`
- Responsive design using MUI breakpoints (`xs`, `sm`, `md`, `lg`, `xl`)

## Checklist

- [ ] Added `page.tsx` with route component + metadata export
- [ ] If public, added `layout.tsx` segment layout if needed
- [ ] SEO metadata complete (title, description, OG, Twitter, canonical)
- [ ] Added TypeScript types to `shared/types/entities/` (if new entity)
- [ ] Added shared API service to `shared/api/src/services/` (if new entity)
- [ ] Added repository to `src/data/repositories/` (if new entity)
- [ ] Added React Query hook to `src/presentation/hooks/` (if new entity)
- [ ] Components follow existing patterns (sx prop, dark theme, fonts)
- [ ] Loading state handled (Skeleton components)
- [ ] Empty state handled
- [ ] Error state handled
- [ ] Responsive at mobile + desktop breakpoints
- [ ] Added page to `app/sitemap.ts` if public
- [ ] JSON-LD structured data included (if applicable)
- [ ] Tested with actual API data (not just mock data)
