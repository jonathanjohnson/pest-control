# 9. Internal Linking Engine

## Overview

Internal linking is critical for both SEO (distributing link equity, helping crawlers discover pages) and UX (helping users navigate related content). With 200K+ pages, manual linking is impossible — the linking engine must be fully automated and intelligent.

---

## Link Types

### 1. Hierarchical (Parent-Child)

These follow the geographic hierarchy and are the backbone of site navigation.

```
National Hub (/)
    ↓ child links
State Pages (/colorado)
    ↓ child links
County Pages (/colorado/denver-county)
    ↓ child links
City Pages (/colorado/denver)
    ↓ child links
Service+City Pages (/colorado/denver/ant-control)
```

**Implementation:**

```typescript
function getHierarchicalLinks(page: PageData): InternalLink[] {
  const links: InternalLink[] = [];

  // Parent link (always present except on home page)
  if (page.type === 'city') {
    links.push({
      target_url: `/${page.stateSlug}`,
      anchor_text: `Pest Control in ${page.stateName}`,
      link_type: 'parent',
      position: 'breadcrumb',
    });
  }

  if (page.type === 'service_city') {
    links.push({
      target_url: `/${page.stateSlug}/${page.citySlug}`,
      anchor_text: `Pest Control in ${page.cityName}`,
      link_type: 'parent',
      position: 'breadcrumb',
    });
    links.push({
      target_url: `/services/${page.serviceSlug}`,
      anchor_text: page.serviceName,
      link_type: 'parent',
      position: 'breadcrumb',
    });
  }

  // Child links
  if (page.type === 'state') {
    // Link to top cities in state (capped at 20)
    const topCities = await getTopCitiesByState(page.stateId, 20);
    for (const city of topCities) {
      links.push({
        target_url: `/${page.stateSlug}/${city.slug}`,
        anchor_text: `${city.name} Pest Control`,
        link_type: 'child',
        position: 'content',
      });
    }
  }

  if (page.type === 'city') {
    // Link to all service types available in this city
    const services = await getServiceTypes();
    for (const service of services) {
      links.push({
        target_url: `/${page.stateSlug}/${page.citySlug}/${service.slug}`,
        anchor_text: `${service.name} in ${page.cityName}`,
        link_type: 'child',
        position: 'content',
      });
    }
  }

  return links;
}
```

### 2. Geographic Sibling Links

Link between peer locations at the same level:

```
Denver ←→ Colorado Springs ←→ Aurora ←→ Fort Collins
(cities within the same state)
```

```typescript
function getSiblingLinks(page: PageData): InternalLink[] {
  const links: InternalLink[] = [];

  if (page.type === 'city') {
    // Nearby cities by geographic proximity
    const nearbyCities = await getNearbyCities(page.latitude, page.longitude, {
      limit: 8,
      maxDistanceMiles: 50,
      sameState: true,
    });

    for (const city of nearbyCities) {
      links.push({
        target_url: `/${page.stateSlug}/${city.slug}`,
        anchor_text: `Pest Control in ${city.name}`,
        link_type: 'sibling',
        position: 'sidebar',
      });
    }

    // Also link to same city in neighboring states if near border
    const crossStateCities = await getNearbyCities(page.latitude, page.longitude, {
      limit: 3,
      maxDistanceMiles: 30,
      sameState: false,
    });

    for (const city of crossStateCities) {
      links.push({
        target_url: `/${city.stateSlug}/${city.slug}`,
        anchor_text: `Pest Control in ${city.name}, ${city.stateAbbr}`,
        link_type: 'sibling',
        position: 'sidebar',
      });
    }
  }

  return links;
}
```

### 3. Service Cross-Links

Link between different services in the same location:

```
/colorado/denver/ant-control
    → /colorado/denver/termite-treatment
    → /colorado/denver/rodent-control
    → /colorado/denver/bed-bug-extermination
```

```typescript
function getServiceCrossLinks(page: PageData): InternalLink[] {
  if (page.type !== 'service_city' && page.type !== 'service_zip') return [];

  const allServices = await getServiceTypes();
  const otherServices = allServices.filter(s => s.slug !== page.serviceSlug);

  return otherServices.map(service => ({
    target_url: `/${page.stateSlug}/${page.citySlug}/${service.slug}`,
    anchor_text: `${service.name} in ${page.cityName}`,
    link_type: 'related',
    position: 'content',
  }));
}
```

### 4. Contextual / Content Links

Links embedded naturally within page content body text:

```typescript
function injectContextualLinks(content: string, page: PageData): string {
  const linkableTerms = [
    { pattern: /termite (treatment|control|inspection)/gi, url: `/services/termite-treatment` },
    { pattern: /ant (control|extermination)/gi, url: `/services/ant-control` },
    { pattern: /bed bug/gi, url: `/services/bed-bug-extermination` },
    // Dynamic: link city mentions to their pages
    ...page.nearbyCities.map(city => ({
      pattern: new RegExp(`\\b${escapeRegex(city.name)}\\b`, 'gi'),
      url: `/${city.stateSlug}/${city.slug}`,
    })),
  ];

  let linkedContent = content;
  const usedUrls = new Set<string>();

  for (const { pattern, url } of linkableTerms) {
    if (usedUrls.has(url)) continue; // Only link each URL once per page

    linkedContent = linkedContent.replace(pattern, (match) => {
      if (usedUrls.has(url)) return match;
      usedUrls.add(url);
      return `<a href="${url}">${match}</a>`;
    });
  }

  return linkedContent;
}
```

### 5. Hub-and-Spoke Links

Service hub pages link to all service+location variants, and vice versa:

```
/services/ant-control (hub)
    → /colorado/denver/ant-control
    → /texas/houston/ant-control
    → /florida/miami/ant-control
    (top cities by population)

/colorado/denver/ant-control (spoke)
    → /services/ant-control (back to hub)
```

### 6. Blog / Educational Cross-Links

Blog posts link to relevant landing pages and vice versa:

```
Blog: "How to Identify Termite Damage"
    → /services/termite-treatment
    → /florida (high termite state)
    → /texas/houston/termite-treatment

City page: /florida/miami
    → Blog: "Top 5 Pests in South Florida"
    → Blog: "When is Termite Season in Florida?"
```

---

## Breadcrumb Implementation

```typescript
function generateBreadcrumbs(page: PageData): BreadcrumbItem[] {
  const crumbs: BreadcrumbItem[] = [
    { name: 'Home', url: '/' },
  ];

  switch (page.type) {
    case 'state':
      crumbs.push({ name: page.stateName });
      break;

    case 'county':
      crumbs.push(
        { name: page.stateName, url: `/${page.stateSlug}` },
        { name: page.countyName },
      );
      break;

    case 'city':
      crumbs.push(
        { name: page.stateName, url: `/${page.stateSlug}` },
        { name: page.cityName },
      );
      break;

    case 'service_city':
      crumbs.push(
        { name: page.stateName, url: `/${page.stateSlug}` },
        { name: page.cityName, url: `/${page.stateSlug}/${page.citySlug}` },
        { name: page.serviceName },
      );
      break;

    case 'zip':
      crumbs.push(
        { name: page.stateName, url: `/${page.stateSlug}` },
        { name: page.cityName, url: `/${page.stateSlug}/${page.citySlug}` },
        { name: page.zipCode },
      );
      break;
  }

  return crumbs;
}
```

Rendered as both visible UI breadcrumbs and JSON-LD structured data.

---

## Link Budget Management

With 200K+ pages, we must be strategic about how many links appear on each page to avoid diluting link equity and overwhelming users.

### Link Caps Per Page Type

| Page Type | Max Internal Links | Breakdown |
|-----------|-------------------|-----------|
| National Hub | 100 | 50 states + 20 top cities + 20 services + 10 blog |
| State Page | 50 | 20 top cities + 10 counties + 15 services + 5 blog |
| City Page | 40 | 15 services + 8 nearby cities + 5 ZIPs + 5 blog + 2 parent + 5 providers |
| Service+City | 30 | 10 related services + 8 nearby same-service + 5 blog + 2 parent + 5 providers |
| ZIP Page | 25 | 10 services + 5 nearby ZIPs + 5 providers + 2 parent + 3 blog |
| Blog Post | 15 | 5 landing pages + 5 related posts + 5 service pages |

### Priority Algorithm

When a page has more potential links than its cap, prioritize:

```typescript
function prioritizeLinks(links: InternalLink[], cap: number): InternalLink[] {
  const priorities = {
    breadcrumb: 100,  // Always include
    parent: 90,       // Always include
    child: 70,        // High priority
    related: 50,      // Medium priority
    sibling: 40,      // Medium priority
    contextual: 30,   // Lower priority
    footer: 20,       // Lowest priority
  };

  return links
    .sort((a, b) => (priorities[b.link_type] || 0) - (priorities[a.link_type] || 0))
    .slice(0, cap);
}
```

---

## Link Generation Pipeline

```
1. BUILD-TIME LINK GENERATION
   └── For each page in page_contents:
       ├── Generate hierarchical links (parent/child)
       ├── Generate sibling links (nearby cities)
       ├── Generate service cross-links
       ├── Generate hub-spoke links
       └── Write to internal_links table

2. ON-DEMAND LINK UPDATES
   └── When a new provider activates in a city:
       ├── Update provider count on city page
       ├── Regenerate provider listing links
       └── Trigger ISR revalidation for affected pages

3. CONTENT LINK INJECTION
   └── When rendering page content:
       ├── Read links from internal_links table
       ├── Apply link caps
       ├── Inject contextual links into body text
       └── Render navigation components (breadcrumbs, sidebar, related)

4. PERIODIC LINK AUDIT (weekly cron)
   └── Find orphan pages (no inbound links)
   └── Find broken links (target pages deleted/unpublished)
   └── Report link distribution balance
   └── Flag pages with too few/many inbound links
```

---

## Footer Link Strategy

The global footer provides sitewide links to high-value pages:

```
Popular Cities                     Services                   Resources
├── New York Pest Control          ├── Ant Control             ├── Blog
├── Los Angeles Pest Control       ├── Termite Treatment       ├── Pest Library
├── Chicago Pest Control           ├── Rodent Control          ├── Cost Guides
├── Houston Pest Control           ├── Bed Bug Extermination   ├── Find a Pro
├── Phoenix Pest Control           ├── Cockroach Control       ├── For Professionals
├── Philadelphia Pest Control      ├── Mosquito Control        └── Contact Us
├── San Antonio Pest Control       ├── Wasp & Hornet Removal
├── San Diego Pest Control         ├── Flea & Tick Control
├── Dallas Pest Control            └── Spider Control
└── View All States →

[All 50 State Links in Compact Grid]
```

The footer is rendered as a Server Component and cached across all pages.

---

## Link Health Monitoring

```typescript
// Scheduled job: weekly link audit
async function auditInternalLinks() {
  // Find orphan pages (published but no inbound links)
  const orphans = await db.execute(sql`
    SELECT pc.url_path, pc.page_type
    FROM page_contents pc
    LEFT JOIN internal_links il ON il.target_url = pc.url_path
    WHERE pc.status = 'published'
      AND il.id IS NULL
  `);

  // Find broken links (linking to non-existent pages)
  const broken = await db.execute(sql`
    SELECT il.source_url, il.target_url, il.anchor_text
    FROM internal_links il
    LEFT JOIN page_contents pc ON pc.url_path = il.target_url
    WHERE pc.id IS NULL OR pc.status != 'published'
  `);

  // Report to admin dashboard
  await createAdminAlert({
    type: 'link_audit',
    data: {
      orphanPages: orphans.rows.length,
      brokenLinks: broken.rows.length,
      topOrphans: orphans.rows.slice(0, 20),
      topBroken: broken.rows.slice(0, 20),
    },
  });
}
```
