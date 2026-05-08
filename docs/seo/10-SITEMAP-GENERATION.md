# 10. Sitemap Generation

## Strategy

With 200K+ pages, a single sitemap file is not viable (Google limits sitemaps to 50,000 URLs or 50MB). We use a **sitemap index** that references multiple categorized sitemap files.

---

## Sitemap Architecture

```
/sitemap.xml                    → Sitemap Index (master file)
├── /sitemaps/states.xml        → 51 state pages
├── /sitemaps/counties.xml      → ~3,100 county pages
├── /sitemaps/cities-al.xml     → Cities in Alabama
├── /sitemaps/cities-ak.xml     → Cities in Alaska
├── /sitemaps/cities-az.xml     → Cities in Arizona
│   ... (one per state)
├── /sitemaps/cities-wy.xml     → Cities in Wyoming
├── /sitemaps/zips-al.xml       → ZIP pages for Alabama
│   ... (one per state)
├── /sitemaps/zips-wy.xml       → ZIP pages for Wyoming
├── /sitemaps/services.xml      → Service hub pages
├── /sitemaps/service-cities-al.xml → Service+City for Alabama
│   ... (one per state)
├── /sitemaps/service-cities-wy.xml
├── /sitemaps/blog.xml          → Blog posts
├── /sitemaps/providers.xml     → Provider profiles
├── /sitemaps/guides.xml        → Educational guides
└── /sitemaps/cost.xml          → Cost guide pages
```

### Why per-state splits:

- Keeps each sitemap file under 10K URLs (well under 50K limit)
- Makes it easy to monitor index coverage per state in Search Console
- Allows targeted resubmission when a state's data changes
- Better debugging: if Denver pages aren't indexing, check `cities-co.xml`

---

## Sitemap Index (Master)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<sitemapindex xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <sitemap>
    <loc>https://pestcontrol.com/sitemaps/states.xml</loc>
    <lastmod>2026-05-08</lastmod>
  </sitemap>
  <sitemap>
    <loc>https://pestcontrol.com/sitemaps/counties.xml</loc>
    <lastmod>2026-05-08</lastmod>
  </sitemap>
  <sitemap>
    <loc>https://pestcontrol.com/sitemaps/cities-co.xml</loc>
    <lastmod>2026-05-08</lastmod>
  </sitemap>
  <!-- ... one entry per sitemap file -->
  <sitemap>
    <loc>https://pestcontrol.com/sitemaps/blog.xml</loc>
    <lastmod>2026-05-07</lastmod>
  </sitemap>
</sitemapindex>
```

---

## Individual Sitemap Format

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://pestcontrol.com/colorado/denver</loc>
    <lastmod>2026-05-08</lastmod>
    <changefreq>weekly</changefreq>
    <priority>0.8</priority>
  </url>
  <url>
    <loc>https://pestcontrol.com/colorado/colorado-springs</loc>
    <lastmod>2026-05-07</lastmod>
    <changefreq>weekly</changefreq>
    <priority>0.7</priority>
  </url>
  <!-- ... -->
</urlset>
```

### Priority Strategy

| Page Type | Priority | Change Frequency | Rationale |
|-----------|----------|-----------------|-----------|
| National hub | 1.0 | daily | Highest authority page |
| State pages | 0.9 | weekly | High-value hub pages |
| Top 100 city pages | 0.8 | weekly | High-traffic targets |
| Other city pages | 0.7 | weekly | Important but lower traffic |
| Service+City (top) | 0.8 | weekly | Highest conversion intent |
| Service+City (other) | 0.6 | monthly | Long-tail targets |
| County pages | 0.5 | monthly | Supporting pages |
| ZIP pages | 0.4 | monthly | Long-tail |
| Blog posts | 0.6 | monthly | Content marketing |
| Service hubs | 0.7 | monthly | Category pages |
| Provider profiles | 0.5 | weekly | Updated when provider edits |
| Cost guides | 0.6 | monthly | Informational |

---

## Generation Implementation

### Next.js App Router Sitemaps

```typescript
// app/sitemap.xml/route.ts — Sitemap Index
import { db } from '@/lib/db';

export async function GET() {
  const states = await db.select({ abbreviation: statesTable.abbreviation }).from(statesTable);
  const baseUrl = 'https://pestcontrol.com';

  const sitemaps = [
    { url: `${baseUrl}/sitemaps/states.xml`, lastmod: new Date().toISOString() },
    { url: `${baseUrl}/sitemaps/counties.xml`, lastmod: new Date().toISOString() },
    { url: `${baseUrl}/sitemaps/services.xml`, lastmod: new Date().toISOString() },
    { url: `${baseUrl}/sitemaps/blog.xml`, lastmod: new Date().toISOString() },
    { url: `${baseUrl}/sitemaps/providers.xml`, lastmod: new Date().toISOString() },
    { url: `${baseUrl}/sitemaps/cost.xml`, lastmod: new Date().toISOString() },
    ...states.map(s => ({
      url: `${baseUrl}/sitemaps/cities-${s.abbreviation.toLowerCase()}.xml`,
      lastmod: new Date().toISOString(),
    })),
    ...states.map(s => ({
      url: `${baseUrl}/sitemaps/service-cities-${s.abbreviation.toLowerCase()}.xml`,
      lastmod: new Date().toISOString(),
    })),
    ...states.map(s => ({
      url: `${baseUrl}/sitemaps/zips-${s.abbreviation.toLowerCase()}.xml`,
      lastmod: new Date().toISOString(),
    })),
  ];

  const xml = generateSitemapIndex(sitemaps);

  return new Response(xml, {
    headers: {
      'Content-Type': 'application/xml',
      'Cache-Control': 'public, max-age=3600, s-maxage=3600',
    },
  });
}

function generateSitemapIndex(sitemaps: { url: string; lastmod: string }[]): string {
  return `<?xml version="1.0" encoding="UTF-8"?>
<sitemapindex xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
${sitemaps.map(s => `  <sitemap>
    <loc>${s.url}</loc>
    <lastmod>${s.lastmod.split('T')[0]}</lastmod>
  </sitemap>`).join('\n')}
</sitemapindex>`;
}
```

### Per-State City Sitemap

```typescript
// app/sitemaps/cities-[state].xml/route.ts
export async function GET(
  request: Request,
  { params }: { params: { state: string } }
) {
  const stateAbbr = params.state.toUpperCase();
  const state = await db.query.states.findFirst({
    where: eq(statesTable.abbreviation, stateAbbr),
  });
  if (!state) return new Response('Not found', { status: 404 });

  const cities = await db
    .select({
      slug: citiesTable.slug,
      updatedAt: citiesTable.updated_at,
      population: citiesTable.population,
    })
    .from(citiesTable)
    .where(eq(citiesTable.state_id, state.id))
    .orderBy(desc(citiesTable.population));

  const baseUrl = 'https://pestcontrol.com';

  const urls = cities.map(city => ({
    loc: `${baseUrl}/${state.slug}/${city.slug}`,
    lastmod: city.updatedAt.toISOString().split('T')[0],
    changefreq: 'weekly',
    priority: city.population > 100000 ? 0.8 : city.population > 10000 ? 0.7 : 0.6,
  }));

  const xml = generateUrlset(urls);

  return new Response(xml, {
    headers: {
      'Content-Type': 'application/xml',
      'Cache-Control': 'public, max-age=86400, s-maxage=86400',
    },
  });
}

function generateUrlset(urls: SitemapUrl[]): string {
  return `<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
${urls.map(u => `  <url>
    <loc>${u.loc}</loc>
    <lastmod>${u.lastmod}</lastmod>
    <changefreq>${u.changefreq}</changefreq>
    <priority>${u.priority}</priority>
  </url>`).join('\n')}
</urlset>`;
}
```

---

## Robots.txt

```typescript
// app/robots.txt/route.ts
export function GET() {
  const content = `User-agent: *
Allow: /

# Disallow dashboard and API routes
Disallow: /admin
Disallow: /partner
Disallow: /api/
Disallow: /login
Disallow: /signup

# Sitemap
Sitemap: https://pestcontrol.com/sitemap.xml

# Crawl rate
Crawl-delay: 1
`;

  return new Response(content, {
    headers: { 'Content-Type': 'text/plain' },
  });
}
```

---

## Sitemap Submission & Monitoring

### Automated Submission

```typescript
// After deploy or content update, ping search engines
async function submitSitemaps() {
  const sitemapUrl = 'https://pestcontrol.com/sitemap.xml';

  // Google (via Search Console API — preferred)
  await searchConsole.sitemaps.submit({
    siteUrl: 'https://pestcontrol.com',
    feedpath: sitemapUrl,
  });

  // Bing
  await fetch(`https://www.bing.com/indexnow?url=${sitemapUrl}&key=${process.env.INDEXNOW_KEY}`);
}
```

### IndexNow Integration

For faster indexing of new and updated pages:

```typescript
// Notify search engines immediately when pages change
async function notifyIndexNow(urls: string[]) {
  await fetch('https://api.indexnow.org/indexnow', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      host: 'pestcontrol.com',
      key: process.env.INDEXNOW_KEY,
      urlList: urls,
    }),
  });
}

// Usage: when a new provider activates, notify about their city pages
async function onProviderActivated(provider: Provider) {
  const territories = await getProviderTerritories(provider.id);
  const urls = territories.map(t => `https://pestcontrol.com/${t.stateSlug}/${t.citySlug}`);
  await notifyIndexNow(urls);
}
```

---

## Sitemap Regeneration Schedule

| Sitemap | Regeneration Frequency | Trigger |
|---------|----------------------|---------|
| States | Weekly | Cron |
| Counties | Weekly | Cron |
| Cities (per state) | Daily | Cron + provider activation events |
| Service+City | Daily | Cron |
| ZIPs | Weekly | Cron |
| Blog | On publish | Blog post publish event |
| Providers | On profile update | Provider edit event |
| Cost guides | Weekly | Cron |

All sitemaps are cached at the CDN layer with appropriate TTLs and can be purged on demand.

---

## Monitoring Dashboard (Admin)

The SEO section of the admin dashboard shows:

- Total URLs in sitemaps vs. Google-indexed URLs (from Search Console)
- Index coverage by page type
- Crawl errors by category
- Sitemap submission history and status
- Pages with `noindex` accidentally applied
- New pages awaiting first crawl
