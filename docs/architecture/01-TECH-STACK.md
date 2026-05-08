# 1. Recommended Tech Stack

## Decision Framework

Every technology choice is evaluated against five criteria:
1. **SEO compatibility** — Does it support SSR/SSG, clean URLs, fast TTFB?
2. **Scale readiness** — Can it handle 200K+ pages and 10K+ concurrent users?
3. **Developer velocity** — Is it well-documented, widely adopted, easy to hire for?
4. **Operational cost** — What does it cost at $0/mo revenue vs. $100K/mo revenue?
5. **Extensibility** — Can we add verticals, integrations, and features without rewrites?

---

## Core Stack

### Frontend & Full-Stack Framework: **Next.js 15 (App Router)**

**Why Next.js over alternatives:**
- **vs. Remix**: Next.js has stronger SSG/ISR support, critical for 200K+ static pages. Remix is request-time rendered, which adds latency and server cost at our page volume.
- **vs. Astro**: Astro excels at content sites but lacks the full-stack capabilities we need (API routes, middleware, auth integration). We'd need a separate backend.
- **vs. Nuxt (Vue)**: React ecosystem is larger for hiring. Next.js ISR is more mature than Nuxt's equivalent.
- **vs. SvelteKit**: Smaller hiring pool. Less mature ISR story.

**Key features we'll use:**
- `generateStaticParams` for bulk page pre-rendering
- ISR (Incremental Static Regeneration) for on-demand page updates
- App Router with nested layouts for template inheritance
- Route groups for separating public pages, dashboards, and API
- Server Components for zero-JS landing pages (better SEO performance)
- Middleware for geo-detection and A/B testing

### Language: **TypeScript**

Full-stack type safety from database to UI. Shared types between API responses and React components eliminate an entire class of bugs.

### Database: **PostgreSQL 16**

**Why Postgres:**
- PostGIS extension for geographic queries (find providers within X miles of ZIP centroid)
- Full-text search for local content (avoids needing Elasticsearch at launch)
- JSONB columns for flexible metadata without schema migrations
- Materialized views for denormalized SEO page data
- Partitioning support for tables that will grow to tens of millions of rows (leads, analytics)
- Battle-tested at every scale from startup to Netflix

**Why not MongoDB:** Geographic lead generation is inherently relational (providers → territories → ZIPs → leads). Document stores create data consistency nightmares for routing logic.

### ORM: **Drizzle ORM**

**Why Drizzle over Prisma:**
- SQL-like syntax gives us full control over query optimization
- Better raw SQL escape hatches for complex geographic queries
- Smaller bundle size (matters for serverless cold starts)
- Type-safe schema that maps directly to Postgres features (enums, arrays, JSONB)
- No query engine binary (Prisma's binary adds cold start latency in serverless)

### Styling: **Tailwind CSS 4 + shadcn/ui**

- Tailwind for utility-first styling with zero runtime CSS overhead
- shadcn/ui provides accessible, unstyled component primitives for dashboards
- No CSS-in-JS runtime cost on landing pages (critical for LCP)

### Authentication: **NextAuth.js v5 (Auth.js)**

- Credential-based login for pest professionals
- OAuth for admin (Google workspace)
- JWT sessions for API routes
- Role-based access (admin, partner, lead buyer)

### Email: **Resend + React Email**

- Transactional emails for lead notifications, signup confirmations
- React Email for type-safe, testable email templates
- Cost-effective at volume ($0.001/email after free tier)

### Background Jobs: **BullMQ + Redis**

- Lead routing is async by nature — form submit → score → match → notify
- BullMQ provides reliable job queues with retry logic, rate limiting, dead-letter queues
- Redis also serves as cache layer for page data and session store

### File Storage: **AWS S3 / Cloudflare R2**

- Provider logos, pest images, local photography
- R2 preferred for zero egress costs

### Search (Phase 2): **Meilisearch**

- Provider search, pest library search, location autocomplete
- Self-hosted, no per-query costs
- Typo-tolerant, fast, lightweight

---

## Infrastructure

### Hosting: **Vercel (Frontend) + Railway or Render (Backend Services)**

**Phase 1 — Vercel-centric:**
- Next.js on Vercel with Edge Middleware for geo-detection
- Vercel's ISR infrastructure for page regeneration
- Serverless API routes for lead capture (low volume, no always-on cost)

**Phase 2 — Hybrid:**
- Lead routing engine moves to a dedicated Node.js service on Railway/Render (always-on, WebSocket support for real-time dashboards)
- BullMQ worker processes on Railway
- Postgres on Neon (serverless Postgres, branches for staging)

**Phase 3 — Scale:**
- Kubernetes (EKS/GKE) if traffic and lead volume justify dedicated infrastructure
- CDN edge caching for all landing pages (Cloudflare)

### Database Hosting: **Neon**

- Serverless Postgres with auto-scaling
- Branching for preview environments (each PR gets its own database)
- Connection pooling built-in (PgBouncer)
- Scale-to-zero for dev/staging (cost control)

### Caching: **Upstash Redis**

- Serverless Redis compatible with Vercel's edge runtime
- Used for: page cache, session store, rate limiting, job queues
- Auto-scales, no server management

### CDN: **Cloudflare**

- Full-site CDN for landing pages
- DDoS protection
- Bot management (protect against scraping)
- Workers for edge-side logic if needed

### DNS: **Cloudflare DNS**

- Fast propagation, built-in security

---

## Monitoring & Observability

| Concern | Tool | Why |
|---------|------|-----|
| Error tracking | Sentry | Industry standard, source maps, replay |
| Analytics | PostHog | Self-hostable, event tracking, funnels, session replay |
| Uptime | Better Uptime | Status page + alerting |
| Logging | Axiom | Serverless-native, integrates with Vercel |
| Performance | Vercel Speed Insights + Web Vitals | Real user monitoring |
| SEO monitoring | Google Search Console + custom dashboards | Index coverage, crawl stats |

---

## Third-Party Integrations (Phased)

| Integration | Purpose | Phase |
|-------------|---------|-------|
| Google Maps API | Location autocomplete, map embeds | 1 |
| Twilio | SMS lead notifications, call tracking | 2 |
| Stripe | Subscription billing, lead purchases | 2 |
| SendGrid/Resend | Transactional email | 1 |
| Google Analytics 4 | Traffic analytics | 1 |
| Google Tag Manager | Conversion tracking | 1 |
| Zapier/Make | CRM integrations for providers | 3 |
| OpenAI/Anthropic API | AI-generated local content | 2 |

---

## Development Tooling

| Tool | Purpose |
|------|---------|
| pnpm | Package management (fast, disk-efficient) |
| Turborepo | Monorepo build orchestration |
| ESLint + Prettier | Code quality and formatting |
| Vitest | Unit and integration testing |
| Playwright | E2E testing for critical flows (lead capture, routing) |
| GitHub Actions | CI/CD pipeline |
| Husky + lint-staged | Pre-commit quality gates |
| Changesets | Version management for shared packages |

---

## Cost Projections

### Phase 1 (Launch, < 10K visitors/mo)
| Service | Monthly Cost |
|---------|-------------|
| Vercel Pro | $20 |
| Neon Free Tier | $0 |
| Upstash Free Tier | $0 |
| Cloudflare Free | $0 |
| Resend Free Tier | $0 |
| Domain | ~$1 |
| **Total** | **~$21/mo** |

### Phase 2 (Growth, 100K visitors/mo)
| Service | Monthly Cost |
|---------|-------------|
| Vercel Pro | $20 |
| Neon Scale | $69 |
| Upstash Pro | $10 |
| Railway (workers) | $20 |
| Cloudflare Pro | $20 |
| Resend Pro | $20 |
| Monitoring | $30 |
| **Total** | **~$189/mo** |

### Phase 3 (Scale, 1M+ visitors/mo)
| Service | Monthly Cost |
|---------|-------------|
| Vercel Enterprise or self-hosted | $200-500 |
| Neon Business | $200+ |
| Dedicated Redis | $50 |
| Railway/Render | $100+ |
| Cloudflare Business | $200 |
| Full monitoring stack | $100+ |
| **Total** | **~$850-1,150/mo** |

Revenue at this stage should be $50K-200K+/mo from lead sales, making infrastructure costs trivial.
