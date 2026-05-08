# 2. System Architecture Overview

## High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                              TRAFFIC LAYER                                      │
│                                                                                 │
│   Google Search ──► Cloudflare CDN ──► Vercel Edge ──► Next.js App              │
│   Direct Traffic─┘       │                  │                                   │
│                     Bot Protection     Geo-Detection                            │
│                     DDoS Shield        A/B Middleware                           │
└─────────────────────────────────┬───────────────────────────────────────────────┘
                                  │
                    ┌─────────────┼─────────────┐
                    │             │             │
                    ▼             ▼             ▼
         ┌──────────────┐ ┌────────────┐ ┌──────────────┐
         │  Public Site  │ │ Partner    │ │ Admin        │
         │  (SSG/ISR)    │ │ Dashboard  │ │ Dashboard    │
         │               │ │ (SSR+CSR)  │ │ (SSR+CSR)    │
         │ - Landing pgs │ │ - Leads    │ │ - Users      │
         │ - Blog        │ │ - Billing  │ │ - Content    │
         │ - Lead forms  │ │ - Profile  │ │ - Analytics  │
         │ - Provider    │ │ - Territ.  │ │ - Routing    │
         │   listings    │ │ - Reports  │ │ - SEO tools  │
         └──────┬───────┘ └─────┬──────┘ └──────┬───────┘
                │               │               │
                └───────────────┼───────────────┘
                                │
                    ┌───────────▼───────────┐
                    │     API Layer          │
                    │   (Next.js Route       │
                    │    Handlers + tRPC)    │
                    │                        │
                    │ /api/leads/*           │
                    │ /api/providers/*       │
                    │ /api/admin/*           │
                    │ /api/geo/*             │
                    │ /api/content/*         │
                    │ /api/analytics/*       │
                    └───────────┬───────────┘
                                │
              ┌─────────────────┼─────────────────┐
              │                 │                 │
              ▼                 ▼                 ▼
    ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
    │  PostgreSQL   │  │    Redis     │  │   BullMQ     │
    │  (Neon)       │  │  (Upstash)   │  │  Workers     │
    │               │  │              │  │              │
    │ - Geo data    │  │ - Page cache │  │ - Lead       │
    │ - Providers   │  │ - Sessions   │  │   routing    │
    │ - Leads       │  │ - Rate limit │  │ - Email      │
    │ - Content     │  │ - Job queues │  │   delivery   │
    │ - Analytics   │  │              │  │ - Sitemap    │
    │ - Users       │  │              │  │   generation │
    │ - Billing     │  │              │  │ - Analytics  │
    └──────────────┘  └──────────────┘  │   rollup     │
                                         └──────────────┘
```

## Service Boundaries

The system is a **modular monolith** at launch, designed to extract into microservices only when scale demands it. This avoids premature distributed systems complexity while keeping clean boundaries.

### Module 1: Public Site Engine
**Responsibility:** Render all public-facing pages — landing pages, blog, provider listings, educational content.

```
Inputs:  URL request, geo data from middleware
Outputs: Fully rendered HTML page (SSG or ISR)
Data:    Reads from Postgres (geo tables, providers, content) + Redis cache
```

**Key behaviors:**
- Pre-renders ~200K pages at build time via `generateStaticParams`
- ISR revalidates pages on configurable intervals (e.g., 24h for location pages, 1h for provider listings)
- Server Components minimize client-side JavaScript (better Core Web Vitals)
- Structured data (JSON-LD) injected at render time

### Module 2: Lead Capture Service
**Responsibility:** Receive, validate, enrich, score, and persist lead submissions.

```
Inputs:  Form submission (name, phone, email, ZIP, service, urgency, property type)
Outputs: Persisted lead record, job enqueued for routing
Data:    Writes to Postgres (leads table), enqueues to BullMQ
```

**Key behaviors:**
- Server-side validation + honeypot + rate limiting
- ZIP → city/county/state enrichment from geo tables
- Lead scoring based on completeness, urgency, service type
- Idempotency key prevents duplicate submissions
- Returns confirmation to user in < 500ms (routing is async)

### Module 3: Lead Routing Engine
**Responsibility:** Match leads with pest professionals based on geography, service type, availability, and business rules.

```
Inputs:  Lead record from BullMQ job
Outputs: Matched provider(s), delivery notifications (email, SMS, webhook)
Data:    Reads providers, territories, routing rules; writes routing outcomes
```

**Key behaviors:**
- Runs as BullMQ worker (separate from request/response cycle)
- Waterfall matching: exact ZIP → city → county → state fallback
- Exclusive vs. shared routing based on provider subscription tier
- Failover: if no match, lead enters manual review queue
- Delivery via email (immediate), SMS (Twilio, Phase 2), webhook (Phase 3)
- Full audit trail of routing decisions

### Module 4: Provider Management
**Responsibility:** Manage pest professional profiles, territories, subscription status, and lead preferences.

```
Inputs:  Provider registration, profile updates, territory claims
Outputs: Provider records, territory mappings, billing events
Data:    Reads/writes providers, territories, subscriptions
```

### Module 5: Admin Control Plane
**Responsibility:** Platform administration — user management, content control, routing overrides, analytics.

```
Inputs:  Admin actions via dashboard
Outputs: Configuration changes, content updates, reports
Data:    Full read/write access to all tables
```

### Module 6: SEO & Content Engine
**Responsibility:** Generate, manage, and optimize all content for programmatic pages.

```
Inputs:  Geo data, service data, content templates, AI generation triggers
Outputs: Page content, meta tags, structured data, internal links
Data:    Reads geo tables, content templates; writes generated content
```

### Module 7: Analytics & Reporting
**Responsibility:** Track, aggregate, and surface platform metrics.

```
Inputs:  Page views, lead events, routing outcomes, revenue data
Outputs: Dashboards, reports, alerts
Data:    Writes to analytics tables (partitioned by date), reads for aggregation
```

---

## Data Flow: Lead Lifecycle

```
1. DISCOVERY
   User searches "ant control in Denver" on Google
        │
        ▼
2. LANDING
   User arrives on /colorado/denver/ant-control
   Page rendered via ISR, cached at CDN edge
   Structured data, trust signals, CTA loaded
        │
        ▼
3. ENGAGEMENT
   User interacts with multi-step lead form:
   Step 1: Service type + pest description
   Step 2: Property type + urgency
   Step 3: Contact info (name, phone, email, ZIP)
        │
        ▼
4. CAPTURE
   POST /api/leads
   - Server validates all fields
   - Honeypot and rate limit checks
   - ZIP enriched to city/county/state
   - Lead scored (0-100)
   - Lead persisted to Postgres
   - Routing job enqueued to BullMQ
   - 200 response + confirmation UI
        │
        ▼
5. ROUTING (async, < 5 seconds)
   BullMQ worker picks up job:
   - Find providers covering ZIP 80202
   - Filter by service type (ant control)
   - Filter by availability (accepting leads)
   - Filter by subscription status (active)
   - Rank by: territory exclusivity > bid amount > rating > proximity
   - Select winner(s): 1 exclusive OR up to 3 shared
        │
        ▼
6. DELIVERY
   - Send lead details via email (React Email template)
   - Log delivery event
   - [Phase 2] SMS via Twilio
   - [Phase 2] Webhook to provider's CRM
   - [Phase 2] Push notification in dashboard
        │
        ▼
7. TRACKING
   Provider logs outcome in dashboard:
   - Contacted / Not Contacted
   - Quoted / Not Quoted
   - Won / Lost
   - Revenue amount
   Provider can dispute lead quality
        │
        ▼
8. BILLING
   [Phase 2]
   - Exclusive lead: flat fee ($30-80 depending on service)
   - Shared lead: reduced fee ($15-40)
   - Subscription: monthly territory fee
   - Invoice generated, charged via Stripe
        │
        ▼
9. OPTIMIZATION
   Analytics pipeline:
   - Track conversion rate by page, service, location
   - Track routing success rate
   - Track provider satisfaction and close rates
   - Feed back into content optimization and routing weights
```

---

## Authentication & Authorization Architecture

```
┌─────────────────────────────────────────────┐
│              NextAuth.js v5                  │
│                                              │
│  Strategies:                                 │
│  - Credentials (email + password)            │
│  - Google OAuth (admin only)                 │
│  - Magic Link (provider onboarding)          │
│                                              │
│  Session: JWT (stateless, edge-compatible)   │
│                                              │
│  Roles:                                      │
│  ┌─────────┐ ┌─────────┐ ┌───────────────┐  │
│  │  ADMIN  │ │ PARTNER │ │ HOMEOWNER     │  │
│  │         │ │         │ │ (future)      │  │
│  │ Full    │ │ Own     │ │ Lead history  │  │
│  │ access  │ │ leads   │ │ Saved quotes  │  │
│  │         │ │ Own     │ │               │  │
│  │         │ │ profile │ │               │  │
│  │         │ │ Own     │ │               │  │
│  │         │ │ billing │ │               │  │
│  └─────────┘ └─────────┘ └───────────────┘  │
└─────────────────────────────────────────────┘
```

**Authorization model:**
- API routes check JWT role claim
- Middleware redirects unauthorized access
- Row-level security: providers can only see their own leads/territories
- Admin routes require `role: 'admin'` claim
- Rate limiting per role: public (strict) → partner (moderate) → admin (relaxed)

---

## Caching Strategy

### Layer 1: CDN (Cloudflare)
- All landing pages cached at edge
- Cache key: URL path (no query params for SEO pages)
- TTL: 24 hours, with on-demand purge via API
- Bypass: dashboard routes, API routes, POST requests

### Layer 2: ISR (Vercel)
- `revalidate: 86400` (24 hours) for location pages
- `revalidate: 3600` (1 hour) for provider listing pages
- On-demand revalidation when provider data changes
- `revalidatePath('/colorado/denver')` when Denver providers update

### Layer 3: Redis (Upstash)
- Frequently accessed geo lookups (ZIP → city mapping)
- Provider availability status
- Lead routing rule cache
- Session data
- TTL: varies by data type (5 min to 24 hours)

### Layer 4: Application (In-Memory)
- Service type definitions (static, loaded at startup)
- State/county lists (static reference data)
- Template configurations
- LRU cache with 5-minute TTL

---

## Error Handling Philosophy

1. **Lead capture never fails silently.** If routing fails, lead is persisted and enters manual queue.
2. **Pages degrade gracefully.** If dynamic data fails to load, cached version is served.
3. **Dashboards show clear error states.** No blank screens — always a message and retry action.
4. **All errors are tracked.** Sentry captures with context (user role, page, action).
5. **Background jobs retry with exponential backoff.** 3 attempts, then dead-letter queue with admin alert.

---

## Multi-Vertical Extensibility

The architecture is designed so that "pest control" is a **vertical configuration**, not a hardcoded assumption:

```typescript
// verticals/pest-control/config.ts
export const pestControlVertical = {
  slug: 'pest-control',
  name: 'Pest Control',
  serviceTypes: [
    { slug: 'ant-control', name: 'Ant Control', icon: 'ant' },
    { slug: 'termite-treatment', name: 'Termite Treatment', icon: 'termite' },
    // ...
  ],
  leadFields: [
    { name: 'propertyType', type: 'select', options: ['house', 'apartment', 'commercial'] },
    { name: 'infestationLevel', type: 'select', options: ['minor', 'moderate', 'severe'] },
    { name: 'urgency', type: 'select', options: ['routine', 'soon', 'emergency'] },
  ],
  pricingTiers: { exclusive: { min: 30, max: 80 }, shared: { min: 15, max: 40 } },
  contentTemplates: { /* ... */ },
}
```

Future verticals (HVAC, plumbing, roofing) would add a new config file and seed data, reusing the same routing engine, dashboard, and SEO infrastructure.
