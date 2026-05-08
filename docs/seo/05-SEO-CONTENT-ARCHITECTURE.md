# 5. Programmatic SEO Content Architecture

## Core Strategy

Generate hundreds of thousands of unique, indexable pages by combining geographic entities (states, counties, cities, ZIPs) with service types — each page targeting high-intent local search queries. The challenge is making each page substantively unique while maintaining consistent quality at scale.

---

## Page Taxonomy

```
/                                          → National hub
├── /[state]                               → State page (50 pages)
│   ├── /[state]/[county]                  → County page (~3,100 pages)
│   │   └── /[state]/[county]/[city]       → City page (~30,000 pages)
│   ├── /[state]/[city]                    → City shortcut (canonical → county/city)
│   └── /[state]/zip/[zip]                 → ZIP page (~41,000 pages)
├── /services                              → Service hub
│   └── /services/[service-slug]           → Service page (~15-25 pages)
├── /[state]/[city]/[service-slug]         → Service+City page (~300,000+ pages)
├── /[state]/zip/[zip]/[service-slug]      → Service+ZIP page (~500,000+ pages)
├── /blog                                  → Blog index
│   └── /blog/[slug]                       → Blog post
├── /guides                                → Guide hub
│   └── /guides/[slug]                     → Educational guide
├── /cost                                  → Cost hub
│   └── /cost/[service-slug]               → Cost guide per service
│   └── /cost/[service-slug]/[state]       → Cost guide per service per state
└── /pros                                  → Provider directory
    └── /pros/[slug]                       → Provider profile
```

### Page Volume Estimate

| Page Type | Formula | Approximate Count |
|-----------|---------|-------------------|
| National hub | 1 | 1 |
| State pages | 50 states + DC | 51 |
| County pages | ~3,143 counties | 3,143 |
| City pages | ~30,000 cities | 30,000 |
| ZIP pages | ~41,700 ZIPs | 41,700 |
| Service pages | ~20 services | 20 |
| Service+City | 20 services × top 5,000 cities | 100,000 |
| Service+ZIP | 20 services × top 10,000 ZIPs | 200,000 |
| Cost guides | 20 × 50 states | 1,000 |
| Blog posts | Manual | 50-200 |
| Provider profiles | Variable | 100-10,000 |
| **Total** | | **~376,000+** |

**Phase 1 priority:** State + County + top 5,000 cities + Service+City for top cities = ~40,000 pages
**Phase 2 expansion:** All cities + ZIPs + Service+ZIP = full 376K

---

## Content Uniqueness Strategy

The #1 risk with programmatic SEO is thin/duplicate content. Every page must earn its existence with unique, useful information. Here's how each page type achieves uniqueness:

### 1. State Pages (`/colorado`)

**Unique data per page:**
- State-specific pest prevalence data (which pests are common in Colorado's climate)
- State licensing requirements for pest control operators
- State regulatory body and link
- Seasonal pest calendar for the state's climate zone
- Number of active providers in state
- Average cost range from state-specific data
- Top cities within state (population-sorted with provider counts)
- County breakdown
- State-specific FAQ (e.g., "Do I need a license for pest control in Colorado?")

**Template sections:**
```
Hero (state name, provider count, CTA)
├── Intro paragraph (state-specific climate + pest context)
├── Common Pests in [State] (grid with local prevalence data)
├── Cost of Pest Control in [State] (data table)
├── Licensing & Regulations (state-specific)
├── Seasonal Pest Calendar (climate-zone-based)
├── Top Cities (linked list with provider counts)
├── Counties Served (linked grid)
├── Lead Capture Form (multi-step)
├── FAQ (state-specific schema markup)
└── Footer (internal links, breadcrumbs)
```

### 2. City Pages (`/colorado/denver`)

**Unique data per page:**
- City population, climate zone
- Number of active providers in city
- Local pest prevalence (varies by region — fire ants in Dallas, termites in Houston)
- Average cost pulled from lead outcome data
- Nearby cities (geographic proximity links)
- ZIP codes within city (table with links)
- Provider listings (if any claimed the area)
- Local regulations or municipal pest control programs
- City-specific testimonials/reviews

**Template sections:**
```
Hero (city + state, "X providers available", CTA)
├── Why [City] Homeowners Need Pest Control
│   (generated paragraph referencing climate, housing stock, local pests)
├── Common Pests in [City], [State]
│   (filtered by climate zone and regional data)
├── Average Cost of Pest Control in [City]
│   (table with service-by-service pricing)
├── Top-Rated Pest Control Companies in [City]
│   (provider cards, or "No providers yet — claim this area" CTA)
├── Services Available
│   (grid linking to /colorado/denver/ant-control etc.)
├── ZIP Codes We Serve in [City]
│   (table with links)
├── Lead Capture Form
├── FAQ (city-specific: "How much does pest control cost in Denver?")
├── Nearby Cities
│   (geo-proximity links)
└── Breadcrumbs (Home > Colorado > Denver)
```

### 3. Service+City Pages (`/colorado/denver/ant-control`)

**These are the highest-intent pages** — a user searching "ant control in Denver" is ready to buy.

**Unique data per page:**
- Service-specific information (ant biology, treatment methods, prevention tips)
- City-specific modifiers (local ant species, seasonal patterns in Denver's climate)
- Cost data specific to this service in this location
- Providers who offer this specific service in this city
- Before/after descriptions, treatment process
- Urgency indicators ("Denver sees peak ant activity May-September")

**Template sections:**
```
Hero ("[Service] in [City], [State]", urgency CTA)
├── About [Pest] Problems in [City]
│   (combines pest info with local climate/geographic context)
├── Treatment Options
│   (service-specific: bait stations, fumigation, etc.)
├── Cost of [Service] in [City]
│   (table with low/avg/high)
├── Signs You Need [Service]
│   (pest-specific symptom list)
├── Lead Capture Form (pre-filled with service type)
├── Prevention Tips for [City] Homeowners
│   (climate-aware: "Denver's dry climate means...")
├── Providers Offering [Service] in [City]
├── Related Services in [City]
│   (cross-links to other service+city pages)
├── FAQ (service+city specific)
└── Breadcrumbs (Home > Colorado > Denver > Ant Control)
```

### 4. ZIP Code Pages (`/colorado/zip/80202`)

**Unique data:**
- ZIP-specific demographics (population, housing units, median income)
- Hyperlocal provider matching
- Neighborhood-level context

### 5. Cost/Comparison Pages (`/cost/termite-treatment/colorado`)

**Unique data:**
- Service cost breakdowns by treatment type
- State-specific pricing averages
- Factors affecting cost in that state
- Comparison tables

---

## Content Generation Pipeline

### Phase 1: Template + Data (Launch)

Each page assembles content from structured data and pre-written template blocks:

```typescript
interface PageTemplate {
  pageType: PageType;
  sections: TemplateSection[];
}

interface TemplateSection {
  id: string;
  type: 'hero' | 'text' | 'data_table' | 'grid' | 'form' | 'faq' | 'links';
  template: string;       // Handlebars/Mustache template with variables
  dataQuery: string;       // Function name to fetch section data
  priority: number;        // Render order
}

// Example: generating intro text for a city page
function generateCityIntro(city: City, state: State, pests: Pest[]): string {
  const pestNames = pests.slice(0, 3).map(p => p.name).join(', ');
  const climate = getClimateZone(city.latitude, city.longitude);

  return `${city.name}, ${state.name} homeowners commonly deal with ${pestNames} ` +
    `and other pests due to the area's ${climate.description}. ` +
    `With a population of ${city.population.toLocaleString()}, ` +
    `${city.name} has ${providerCount} licensed pest control companies ` +
    `ready to help protect your home. ` +
    `Whether you're dealing with a seasonal infestation or need year-round protection, ` +
    `getting multiple quotes from local exterminators is the best way to find ` +
    `reliable service at a fair price.`;
}
```

### Phase 2: AI-Enhanced Content

Use Claude API or OpenAI to generate richer, more natural content for high-value pages:

```typescript
async function generateAIContent(page: PageData): Promise<ContentSections> {
  const prompt = buildContentPrompt(page);

  const response = await anthropic.messages.create({
    model: 'claude-sonnet-4-6',
    max_tokens: 1500,
    messages: [{ role: 'user', content: prompt }],
    system: `You are a pest control content writer. Generate unique, helpful, 
             locally-relevant content for a pest control landing page. 
             Be specific about the location and service. Avoid generic filler.
             Format as JSON with sections: intro, localContext, prevention, faq.`,
  });

  const content = JSON.parse(response.content[0].text);

  // Store with AI attribution
  await db.update(pageContents)
    .set({
      content_sections: content,
      is_ai_generated: true,
      ai_model: 'claude-sonnet-4-6',
      status: 'draft',  // requires review before publish
    })
    .where(eq(pageContents.id, page.id));

  return content;
}
```

**AI content rules:**
- All AI-generated content starts as `draft` and requires human review
- Flagged in admin dashboard for quality review
- Never generate fake reviews, testimonials, or provider information
- Focus AI on local context, seasonal tips, prevention advice — factual, helpful content
- Track which model generated each piece for auditing

---

## Content Differentiation Matrix

| Signal | How It Varies Per Page |
|--------|----------------------|
| Climate zone | Affects which pests are common, seasonal timing |
| Population density | Affects provider availability messaging |
| Median income | Affects pricing expectations and language |
| Housing stock | Affects pest risk (older homes = more entry points) |
| Regional pests | Fire ants (South), termites (Southeast), wildlife (rural) |
| State regulations | Licensing requirements vary by state |
| Seasonal patterns | Peak pest seasons vary by climate |
| Provider density | More providers = comparison angle; fewer = urgency angle |
| Local geography | Coastal, desert, mountain, plains affect pest types |
| Urban vs. rural | Different pest profiles and treatment approaches |

---

## Structured Data (JSON-LD)

Every page type gets appropriate schema markup:

### Local Business Listing (Provider Pages)
```json
{
  "@context": "https://schema.org",
  "@type": "PestControlService",
  "name": "ABC Pest Control",
  "address": { "@type": "PostalAddress", "addressLocality": "Denver", "addressRegion": "CO" },
  "telephone": "+1-303-555-0100",
  "areaServed": { "@type": "City", "name": "Denver" },
  "aggregateRating": { "@type": "AggregateRating", "ratingValue": 4.8, "reviewCount": 47 }
}
```

### Service Page
```json
{
  "@context": "https://schema.org",
  "@type": "Service",
  "name": "Ant Control in Denver, CO",
  "serviceType": "Pest Control",
  "areaServed": { "@type": "City", "name": "Denver", "containedInPlace": { "@type": "State", "name": "Colorado" } },
  "offers": {
    "@type": "AggregateOffer",
    "lowPrice": "150",
    "highPrice": "500",
    "priceCurrency": "USD"
  },
  "provider": { "@type": "Organization", "name": "PestControl.com" }
}
```

### FAQ Page
```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "How much does ant control cost in Denver?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Ant control in Denver typically costs between $150-$500..."
      }
    }
  ]
}
```

### Breadcrumbs
```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    { "@type": "ListItem", "position": 1, "name": "Home", "item": "https://pestcontrol.com" },
    { "@type": "ListItem", "position": 2, "name": "Colorado", "item": "https://pestcontrol.com/colorado" },
    { "@type": "ListItem", "position": 3, "name": "Denver", "item": "https://pestcontrol.com/colorado/denver" },
    { "@type": "ListItem", "position": 4, "name": "Ant Control" }
  ]
}
```

---

## Meta Tag Strategy

```typescript
function generateMetaTags(page: PageData): MetaTags {
  // City page example
  if (page.type === 'city') {
    return {
      title: `Pest Control in ${page.city}, ${page.stateAbbr} | Top Local Exterminators`,
      description: `Compare ${page.providerCount}+ pest control companies in ${page.city}, ${page.stateAbbr}. Get free quotes for ant, termite, rodent control & more. Fast, local service.`,
      canonical: `https://pestcontrol.com/${page.stateSlug}/${page.citySlug}`,
      og: {
        title: `Best Pest Control in ${page.city}, ${page.stateAbbr}`,
        description: `Find rated & reviewed pest control companies in ${page.city}. Free quotes, fast response.`,
        image: `/og/${page.stateSlug}/${page.citySlug}.png`,  // dynamic OG image
      },
    };
  }

  // Service+City page example
  if (page.type === 'service_city') {
    return {
      title: `${page.serviceName} in ${page.city}, ${page.stateAbbr} | Costs & Top Companies`,
      description: `Need ${page.serviceName.toLowerCase()} in ${page.city}? Compare local pros, see average costs ($${page.costLow}-$${page.costHigh}), and get free quotes today.`,
      canonical: `https://pestcontrol.com/${page.stateSlug}/${page.citySlug}/${page.serviceSlug}`,
    };
  }
}
```

---

## Thin Content Prevention

### Minimum Content Thresholds

| Page Type | Minimum Word Count | Minimum Unique Data Points | Minimum Sections |
|-----------|-------------------|---------------------------|-----------------|
| State | 800 | 5 (pests, costs, regulations, cities, calendar) | 7 |
| City | 600 | 4 (pests, costs, providers, ZIPs) | 6 |
| Service+City | 500 | 4 (pest info, local context, costs, providers) | 5 |
| ZIP | 400 | 3 (demographics, providers, city context) | 4 |

### Content Quality Checks (Automated)

```typescript
function validatePageContent(page: PageContent): ContentValidation {
  const issues: string[] = [];

  if (page.word_count < MINIMUM_WORD_COUNTS[page.page_type]) {
    issues.push(`Word count ${page.word_count} below minimum ${MINIMUM_WORD_COUNTS[page.page_type]}`);
  }

  if (!page.content_sections.faq || page.content_sections.faq.length < 3) {
    issues.push('Fewer than 3 FAQ items');
  }

  if (!page.meta_description || page.meta_description.length < 120) {
    issues.push('Meta description too short');
  }

  if (page.meta_description && page.meta_description.length > 160) {
    issues.push('Meta description too long');
  }

  // Check for placeholder text
  const placeholderPatterns = /\[INSERT\]|\{TODO\}|Lorem ipsum|placeholder/i;
  if (placeholderPatterns.test(JSON.stringify(page.content_sections))) {
    issues.push('Contains placeholder text');
  }

  return { isValid: issues.length === 0, issues };
}
```

### Pages That Should NOT Be Generated

- Cities with population < 500 (unless they have active providers)
- ZIP codes with no population data
- Service+Location combos where the service is irrelevant (e.g., "mosquito control" in a desert climate where mosquitoes aren't an issue — handle via config)
- Any page that can't meet minimum content thresholds
