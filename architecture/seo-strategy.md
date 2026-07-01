# SEO Strategy

Defines the SEO conventions for **satryawiguna-website**.
AI agents should follow these rules when creating or modifying pages.

---

## 1. Page Metadata (Next.js `Metadata` Export)

Every route `page.tsx` must export a `Metadata` object.

### Required Fields

- `title` — Format: `"{Page Title} | Satrya Wiguna"` (home page omits the suffix)
- `description` — 1–2 sentences, max 160 characters

### Example

```ts
export const metadata: Metadata = {
  title: "Projects | Satrya Wiguna",
  description: "A curated collection of full-stack engineering projects...",
};
```

### Dynamic Pages (blog post detail, project detail)

Use `generateMetadata()` to fetch data and build metadata dynamically.

```ts
export async function generateMetadata({ params }): Promise<Metadata> {
  const post = await getPost(params.slug);
  return {
    title: `${post.title} | Satrya Wiguna`,
    description: post.excerpt,
    openGraph: { images: [post.coverImage] },
  };
}
```

---

## 2. OpenGraph Protocol

Every page metadata must include `openGraph`.

### Base Template

```ts
openGraph: {
  title: string,        // same as metadata.title or shorter
  description: string,  // same as metadata.description
  url: string,          // canonical URL
  siteName: 'Satrya Wiguna',
  images: [{ url: string, width: 1200, height: 630 }],
  locale: 'en_US',
  type: 'website' | 'article',
}
```

### Blog Posts

Use `type: 'article'` and include:

```ts
openGraph: {
  type: 'article',
  publishedTime: ISO date string,
  authors: ['Satrya Wiguna'],
  tags: string[],
}
```

---

## 3. Twitter Cards

Every page must include Twitter card metadata.

```ts
twitter: {
  card: 'summary_large_image',
  title: string,
  description: string,
  images: [string],  // same as og:image
}
```

---

## 4. Structured Data (JSON-LD)

Inject `<script type="application/ld+json">` in the page.

### Home Page — Person + WebSite

```json
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "Satrya Wiguna",
  "jobTitle": "Full-Stack Developer & Team Lead",
  "url": "https://satryawiguna.com",
  "sameAs": [
    "https://github.com/satryawiguna",
    "https://linkedin.com/in/satryawiguna"
  ]
}
```

### Blog Post — Article

```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "...",
  "datePublished": "...",
  "author": { "@type": "Person", "name": "Satrya Wiguna" }
}
```

### Project — CreativeWork or SoftwareApplication

```json
{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "name": "...",
  "description": "...",
  "applicationCategory": "WebApplication"
}
```

---

## 5. Robots & Sitemap

- **`public/robots.txt`** — Allow all crawlers, point to sitemap
- **`app/sitemap.ts`** — Dynamic sitemap generating URLs for all pages, projects, and blog posts

---

## 6. Default OG Image

Store at `public/assets/images/og-default.jpg` (1200×630 px).
Reference it in the root layout as the fallback whenever a page doesn't supply its own.

---

## 7. Canonical URLs

Use `metadata.alternates.canonical` on every page to prevent duplicate content.

```ts
alternates: { canonical: 'https://satryawiguna.com/projects' },
```

---

## API Integration Notes

- **Social links** (GitHub, LinkedIn) → stored in Settings (Configuration Context)
- **Default OG image** → managed as a Media entity or static file
- **Blog/project slugs** → used as URL segments and canonical paths

## Backend Responsibilities

The backend serves SEO-relevant data through these endpoints:

| Endpoint                                             | SEO Use                                |
| ---------------------------------------------------- | -------------------------------------- |
| `GET /api/v1/projects?is_published=true`             | Populate project detail pages, sitemap |
| `GET /api/v1/blog-posts?is_published=true`           | Populate blog detail pages, sitemap    |
| `GET /api/v1/settings` (`site_name`, `social_links`) | Global metadata in root layout         |
| `GET /api/v1/media/{uuid}`                           | Serve OG images for content            |
