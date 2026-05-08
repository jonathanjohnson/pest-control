# 6. Page Generation Strategy

## Rendering Approach

The platform uses a **hybrid rendering strategy** optimized for SEO crawlability and performance at scale:

| Page Type | Rendering Method | Why |
|-----------|-----------------|-----|
| State pages | SSG (Static Site Generation) | 51 pages, rarely change, must be fast |
| County pages | SSG | ~3,100 pages, rarely change |
| City pages (top 5K) | SSG | Pre-built at deploy for fastest TTFB |
| City pages (remaining) | ISR (Incremental Static Regeneration) | Built on first request, cached |
| ZIP pages | ISR | Too many to pre-build; cache on first visit |
| Service+City | ISR | 100K+ pages; pre-build top 1K, ISR the rest |
| Service+ZIP | ISR | Only build when visited |
| Blog posts | SSG | Small count, rarely change |
| Provider profiles | ISR (revalidate: 3600) | Update when provider edits profile |
| Dashboards | SSR + CSR | Dynamic, authenticated, no SEO need |

---

## Next.js App Router Implementation

### Directory Structure

```
app/
├── (public)/                              # Public pages layout group
│   ├── layout.tsx                         # Public layout (nav, footer, tracking)
│   ├── page.tsx                           # National hub (/)
│   ├── [stateSlug]/
│   │   ├── page.tsx                       # State page
│   │   ├── [citySlug]/
│   │   │   ├── page.tsx                   # City page
│   │   │   └── [serviceSlug]/
│   │   │       └── page.tsx               # Service+City page
│   │   ├── [countySlug]/
│   │   │   └── page.tsx                   # County page (disambiguation via middleware)
│   │   └── zip/
│   │       └── [zipCode]/
│   │           ├── page.tsx               # ZIP page
│   │           └── [serviceSlug]/
│   │               └── page.tsx           # Service+ZIP page
│   ├── services/
│   │   ├── page.tsx                       # Services hub
│   │   └── [serviceSlug]/
│   │       └── page.tsx                   # Service detail page
│   ├── blog/
│   │   ├── page.tsx                       # Blog index
│   │   └── [slug]/
│   │       └── page.tsx                   # Blog post
│   ├── cost/
│   │   └── [serviceSlug]/
│   │       ├── page.tsx                   # National cost guide
│   │       └── [stateSlug]/
│   │           └── page.tsx               # State cost guide
│   └── pros/
│       ├── page.tsx                       # Provider directory
│       └── [providerSlug]/
│           └── page.tsx                   # Provider profile
├── (dashboard)/                           # Authenticated dashboard group
│   ├── layout.tsx                         # Dashboard layout (sidebar, auth guard)
│   ├── admin/                             # Admin pages
│   └── partner/                           # Partner pages
└── api/                                   # API routes
```

### Static Generation with `generateStaticParams`

```typescript
// app/(public)/[stateSlug]/page.tsx

export async function generateStaticParams() {
  const states = await db.select({ slug: statesTable.slug }).from(statesTable);
  return states.map(s => ({ stateSlug: s.slug }));
}

export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const { stateSlug } = await params;
  const state = await getStateBySlug(stateSlug);
  if (!state) return {};

  return {
    title: `Pest Control in ${state.name} | Find Local Exterminators`,
    description: `Compare top-rated pest control companies across ${state.name}. Get free quotes for ant, termite, rodent control & more.`,
    alternates: { canonical: `https://pestcontrol.com/${state.slug}` },
    openGraph: {
      title: `Best Pest Control Companies in ${state.name}`,
      description: `Find rated & reviewed pest control services in ${state.name}.`,
    },
  };
}

export default async function StatePage({ params }: Props) {
  const { stateSlug } = await params;
  const state = await getStateBySlug(stateSlug);
  if (!state) notFound();

  const [cities, counties, providers, pageContent] = await Promise.all([
    getTopCitiesByState(state.id, 20),
    getCountiesByState(state.id),
    getProviderCountByState(state.id),
    getPageContent('state', { stateId: state.id }),
  ]);

  return (
    <>
      <JsonLd data={buildStateSchema(state, providers)} />
      <BreadcrumbJsonLd items={[
        { name: 'Home', url: '/' },
        { name: state.name },
      ]} />
      <HeroSection state={state} providerCount={providers} />
      <CommonPestsGrid state={state} />
      <CostTable state={state} />
      <LeadCaptureForm preselect={{ state: state.abbreviation }} />
      <TopCitiesSection cities={cities} state={state} />
      <CountiesGrid counties={counties} state={state} />
      <FAQSection faqs={pageContent?.content_sections?.faq} state={state} />
    </>
  );
}

export const revalidate = 86400; // Revalidate every 24 hours
```

### ISR for High-Volume Pages

```typescript
// app/(public)/[stateSlug]/[citySlug]/[serviceSlug]/page.tsx

// Only pre-build the top 1,000 service+city combos
export async function generateStaticParams() {
  const topCombos = await db
    .select({
      stateSlug: statesTable.slug,
      citySlug: citiesTable.slug,
      serviceSlug: serviceTypesTable.slug,
    })
    .from(citiesTable)
    .innerJoin(statesTable, eq(citiesTable.state_id, statesTable.id))
    .crossJoin(serviceTypesTable)
    .where(
      and(
        gt(citiesTable.population, 100000),    // Major cities only
        eq(serviceTypesTable.is_active, true),
      )
    )
    .orderBy(desc(citiesTable.population))
    .limit(1000);

  return topCombos.map(c => ({
    stateSlug: c.stateSlug,
    citySlug: c.citySlug,
    serviceSlug: c.serviceSlug,
  }));
}

export default async function ServiceCityPage({ params }: Props) {
  const { stateSlug, citySlug, serviceSlug } = await params;

  const [state, city, service] = await Promise.all([
    getStateBySlug(stateSlug),
    getCityBySlug(stateSlug, citySlug),
    getServiceBySlug(serviceSlug),
  ]);

  if (!state || !city || !service) notFound();

  // ... render page
}

export const revalidate = 86400;

// ISR: pages not in generateStaticParams are built on first request
// and cached for 24 hours
export const dynamicParams = true;
```

---

## Build Pipeline

### Full Build Process

```
1. DATABASE SEED (one-time or on geo data update)
   └── Import states, counties, cities, ZIP codes from Census data
   └── Import service types and categories
   └── Generate page_contents records for all page types

2. CONTENT GENERATION (scheduled or on-demand)
   └── For each page_contents record:
       ├── Render template with geographic + service data
       ├── Validate content quality (word count, uniqueness)
       ├── Generate structured data (JSON-LD)
       ├── Generate internal links
       └── Set status = 'published'

3. STATIC BUILD (on deploy via CI/CD)
   └── Next.js build runs generateStaticParams
   └── Pre-renders ~40K priority pages (states, counties, top cities, top service combos)
   └── Remaining pages use ISR

4. SITEMAP GENERATION (post-build)
   └── Generate sitemap index + per-state sitemaps
   └── Include all published page URLs
   └── Submit to Google Search Console via API

5. DEPLOYMENT
   └── Deploy to Vercel
   └── CDN cache warm for top 1,000 pages
   └── Verify index coverage
```

### Build Optimization

At 40K+ pre-rendered pages, build time is a concern:

```typescript
// next.config.ts
const nextConfig = {
  // Generate pages in parallel
  experimental: {
    cpus: 4,
  },

  // Skip type checking during build (run in CI separately)
  typescript: {
    ignoreBuildErrors: false,
  },

  // Image optimization
  images: {
    formats: ['image/avif', 'image/webp'],
    minimumCacheTTL: 86400,
  },

  // Reduce build output
  output: 'standalone',
};
```

**Expected build times:**
- 40K pages with data fetching: ~15-25 minutes
- With Redis caching of data queries: ~8-12 minutes
- Incremental builds (only changed pages): ~1-3 minutes

---

## URL Strategy

### Slug Rules

```typescript
function generateSlug(name: string): string {
  return name
    .toLowerCase()
    .replace(/[^a-z0-9\s-]/g, '')    // Remove special chars
    .replace(/\s+/g, '-')             // Spaces to hyphens
    .replace(/-+/g, '-')              // Collapse multiple hyphens
    .replace(/^-|-$/g, '');           // Trim leading/trailing hyphens
}

// Examples:
// "New York" → "new-york"
// "St. Louis" → "st-louis"
// "Ant Control" → "ant-control"
// "O'Fallon" → "ofallon"
```

### URL Collision Handling

Cities and counties within the same state may have the same slug. Resolution:

```typescript
// Middleware checks the slug against both cities and counties
// Cities take priority (higher search volume)
// Counties get a /county/ prefix if there's a collision

// /colorado/denver → City page (Denver, CO)
// /colorado/denver-county → County page (if slug collides)
// /colorado/county/denver → Alternative county URL pattern
```

### Canonical URLs

```typescript
function getCanonicalUrl(page: PageData): string {
  const base = 'https://pestcontrol.com';

  switch (page.type) {
    case 'state':
      return `${base}/${page.stateSlug}`;
    case 'city':
      return `${base}/${page.stateSlug}/${page.citySlug}`;
    case 'service_city':
      return `${base}/${page.stateSlug}/${page.citySlug}/${page.serviceSlug}`;
    case 'zip':
      return `${base}/${page.stateSlug}/zip/${page.zipCode}`;
    default:
      return `${base}${page.urlPath}`;
  }
}
```

---

## Performance Optimization

### Core Web Vitals Targets

| Metric | Target | Strategy |
|--------|--------|----------|
| LCP (Largest Contentful Paint) | < 1.5s | SSG/ISR, CDN caching, no client-side data fetching on landing pages |
| FID (First Input Delay) | < 100ms | Server Components (minimal JS), code splitting |
| CLS (Cumulative Layout Shift) | < 0.1 | Fixed image dimensions, font display swap, no dynamic injection |
| TTFB (Time to First Byte) | < 200ms | CDN edge caching, pre-rendered pages |

### Server Components for Landing Pages

```typescript
// All landing page components are Server Components by default (no "use client")
// This means zero JavaScript shipped for the page shell

// Only interactive elements are Client Components:
// - Lead capture form
// - Mobile menu toggle
// - Image carousels (if any)
// - Analytics event tracking

// This results in landing pages with < 50KB of JavaScript
```

### Image Optimization

```typescript
// next.config.ts
const nextConfig = {
  images: {
    formats: ['image/avif', 'image/webp'],
    deviceSizes: [640, 768, 1024, 1280, 1536],
    imageSizes: [16, 32, 48, 64, 96],
    minimumCacheTTL: 2592000, // 30 days
    remotePatterns: [
      { protocol: 'https', hostname: 'cdn.pestcontrol.com' },
    ],
  },
};
```

### Font Strategy

```typescript
// Use next/font for zero-CLS font loading
import { Inter } from 'next/font/google';

const inter = Inter({
  subsets: ['latin'],
  display: 'swap',
  variable: '--font-inter',
});
```

---

## On-Demand Revalidation

When provider data or content changes, revalidate affected pages instantly:

```typescript
// API route for revalidation
// POST /api/revalidate

import { revalidatePath, revalidateTag } from 'next/cache';

export async function POST(request: Request) {
  const { type, stateSlug, citySlug, serviceSlug, secret } = await request.json();

  if (secret !== process.env.REVALIDATION_SECRET) {
    return Response.json({ error: 'Unauthorized' }, { status: 401 });
  }

  switch (type) {
    case 'provider_update':
      // Revalidate all pages that show this provider
      revalidatePath(`/${stateSlug}/${citySlug}`);
      if (serviceSlug) {
        revalidatePath(`/${stateSlug}/${citySlug}/${serviceSlug}`);
      }
      break;

    case 'state_content':
      revalidatePath(`/${stateSlug}`);
      break;

    case 'all_pages':
      revalidatePath('/', 'layout');
      break;
  }

  return Response.json({ revalidated: true, now: Date.now() });
}
```

---

## Dynamic OG Images

Generate unique Open Graph images for social sharing:

```typescript
// app/(public)/[stateSlug]/[citySlug]/opengraph-image.tsx
import { ImageResponse } from 'next/og';

export const runtime = 'edge';
export const alt = 'Pest Control';
export const size = { width: 1200, height: 630 };
export const contentType = 'image/png';

export default async function Image({ params }: Props) {
  const { stateSlug, citySlug } = await params;

  return new ImageResponse(
    (
      <div style={{
        display: 'flex',
        flexDirection: 'column',
        alignItems: 'center',
        justifyContent: 'center',
        width: '100%',
        height: '100%',
        backgroundColor: '#1a5632',
        color: 'white',
        fontFamily: 'Inter',
      }}>
        <div style={{ fontSize: 64, fontWeight: 700 }}>
          Pest Control in {cityName}
        </div>
        <div style={{ fontSize: 32, marginTop: 20, opacity: 0.8 }}>
          Compare Local Exterminators · Free Quotes
        </div>
      </div>
    ),
    { ...size }
  );
}
```

---

## 404 and Edge Cases

```typescript
// Handle invalid slugs gracefully
export default async function CityPage({ params }: Props) {
  const city = await getCityBySlug(params.stateSlug, params.citySlug);

  if (!city) {
    // Check if it's a county slug instead
    const county = await getCountyBySlug(params.stateSlug, params.citySlug);
    if (county) {
      redirect(`/${params.stateSlug}/county/${county.slug}`, 301);
    }

    // Check for common misspellings or old slugs
    const suggestion = await findClosestSlug(params.stateSlug, params.citySlug);
    if (suggestion && suggestion.similarity > 0.8) {
      redirect(`/${params.stateSlug}/${suggestion.slug}`, 301);
    }

    notFound();
  }

  // ... render page
}

// Custom 404 page with search and popular cities
// app/not-found.tsx
export default function NotFound() {
  return (
    <div>
      <h1>Page Not Found</h1>
      <p>We couldn't find that location. Try searching below:</p>
      <LocationSearch />
      <PopularCities />
    </div>
  );
}
```
