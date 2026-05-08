# 15. Folder Structure

## Monorepo Layout

```
pest-control/
├── .github/
│   ├── workflows/
│   │   ├── ci.yml                    # Lint, type-check, test, build
│   │   ├── e2e.yml                   # Playwright E2E tests
│   │   ├── security.yml              # Dependency audit
│   │   └── preview-db.yml            # Neon branch management for PRs
│   ├── CODEOWNERS
│   └── pull_request_template.md
│
├── apps/
│   └── web/                          # Next.js application
│       ├── app/
│       │   ├── (public)/             # Public-facing pages (no auth)
│       │   │   ├── layout.tsx        # Public layout (header, footer, tracking)
│       │   │   ├── page.tsx          # National hub (/)
│       │   │   ├── [stateSlug]/
│       │   │   │   ├── page.tsx      # State page
│       │   │   │   ├── [citySlug]/
│       │   │   │   │   ├── page.tsx  # City page
│       │   │   │   │   ├── [serviceSlug]/
│       │   │   │   │   │   └── page.tsx  # Service+City page
│       │   │   │   │   └── opengraph-image.tsx
│       │   │   │   ├── county/
│       │   │   │   │   └── [countySlug]/
│       │   │   │   │       └── page.tsx  # County page
│       │   │   │   └── zip/
│       │   │   │       └── [zipCode]/
│       │   │   │           ├── page.tsx  # ZIP page
│       │   │   │           └── [serviceSlug]/
│       │   │   │               └── page.tsx  # Service+ZIP page
│       │   │   ├── services/
│       │   │   │   ├── page.tsx      # Services hub
│       │   │   │   └── [serviceSlug]/
│       │   │   │       └── page.tsx  # Service detail
│       │   │   ├── blog/
│       │   │   │   ├── page.tsx      # Blog index
│       │   │   │   └── [slug]/
│       │   │   │       └── page.tsx  # Blog post
│       │   │   ├── cost/
│       │   │   │   └── [serviceSlug]/
│       │   │   │       ├── page.tsx  # National cost guide
│       │   │   │       └── [stateSlug]/
│       │   │   │           └── page.tsx  # State cost guide
│       │   │   └── pros/
│       │   │       ├── page.tsx      # Provider directory
│       │   │       └── [providerSlug]/
│       │   │           └── page.tsx  # Provider profile
│       │   │
│       │   ├── (dashboard)/          # Authenticated dashboard pages
│       │   │   ├── layout.tsx        # Dashboard layout (sidebar, auth guard)
│       │   │   ├── admin/
│       │   │   │   ├── page.tsx      # Admin overview
│       │   │   │   ├── leads/
│       │   │   │   │   ├── page.tsx  # All leads
│       │   │   │   │   ├── queue/
│       │   │   │   │   │   └── page.tsx  # Manual review queue
│       │   │   │   │   ├── disputes/
│       │   │   │   │   │   └── page.tsx  # Lead disputes
│       │   │   │   │   └── [leadId]/
│       │   │   │   │       └── page.tsx  # Lead detail
│       │   │   │   ├── providers/
│       │   │   │   │   ├── page.tsx  # All providers
│       │   │   │   │   ├── pending/
│       │   │   │   │   │   └── page.tsx  # Pending approvals
│       │   │   │   │   └── [providerId]/
│       │   │   │   │       └── page.tsx  # Provider detail
│       │   │   │   ├── content/
│       │   │   │   │   ├── page.tsx  # Page manager
│       │   │   │   │   ├── blog/
│       │   │   │   │   │   └── page.tsx  # Blog post manager
│       │   │   │   │   ├── templates/
│       │   │   │   │   │   └── page.tsx  # Content templates
│       │   │   │   │   └── ai-queue/
│       │   │   │   │       └── page.tsx  # AI content review
│       │   │   │   ├── seo/
│       │   │   │   │   ├── page.tsx  # SEO overview
│       │   │   │   │   └── sitemaps/
│       │   │   │   │       └── page.tsx  # Sitemap status
│       │   │   │   ├── routing/
│       │   │   │   │   ├── page.tsx  # Routing rules
│       │   │   │   │   ├── logs/
│       │   │   │   │   │   └── page.tsx  # Routing logs
│       │   │   │   │   └── queue/
│       │   │   │   │       └── page.tsx  # Queue monitor
│       │   │   │   ├── analytics/
│       │   │   │   │   └── page.tsx  # Analytics dashboard
│       │   │   │   ├── revenue/
│       │   │   │   │   ├── page.tsx  # Revenue dashboard
│       │   │   │   │   └── invoices/
│       │   │   │   │       └── page.tsx  # Invoice management
│       │   │   │   └── settings/
│       │   │   │       ├── page.tsx  # General settings
│       │   │   │       └── users/
│       │   │   │           └── page.tsx  # User management
│       │   │   └── partner/
│       │   │       ├── page.tsx      # Partner home (lead feed)
│       │   │       ├── leads/
│       │   │       │   ├── page.tsx  # All leads
│       │   │       │   └── [leadId]/
│       │   │       │       └── page.tsx  # Lead detail
│       │   │       ├── profile/
│       │   │       │   └── page.tsx  # Profile management
│       │   │       ├── territories/
│       │   │       │   └── page.tsx  # Territory management
│       │   │       ├── performance/
│       │   │       │   └── page.tsx  # Performance dashboard
│       │   │       ├── billing/
│       │   │       │   └── page.tsx  # Billing dashboard
│       │   │       └── settings/
│       │   │           └── page.tsx  # Partner settings
│       │   │
│       │   ├── api/
│       │   │   ├── auth/
│       │   │   │   └── [...nextauth]/
│       │   │   │       └── route.ts  # NextAuth handler
│       │   │   ├── leads/
│       │   │   │   ├── route.ts      # POST: submit lead
│       │   │   │   └── [leadId]/
│       │   │   │       └── route.ts  # GET, PATCH lead
│       │   │   ├── providers/
│       │   │   │   ├── route.ts      # GET list, POST create
│       │   │   │   └── [providerId]/
│       │   │   │       └── route.ts  # GET, PATCH, DELETE
│       │   │   ├── admin/
│       │   │   │   ├── dashboard/
│       │   │   │   │   └── route.ts
│       │   │   │   ├── routing-rules/
│       │   │   │   │   └── route.ts
│       │   │   │   └── post-deploy/
│       │   │   │       └── route.ts
│       │   │   ├── geo/
│       │   │   │   ├── states/
│       │   │   │   │   └── route.ts
│       │   │   │   ├── cities/
│       │   │   │   │   └── route.ts
│       │   │   │   └── zip-lookup/
│       │   │   │       └── route.ts
│       │   │   ├── revalidate/
│       │   │   │   └── route.ts      # On-demand ISR
│       │   │   ├── health/
│       │   │   │   └── route.ts
│       │   │   └── privacy/
│       │   │       └── route.ts      # CCPA requests
│       │   │
│       │   ├── sitemap.xml/
│       │   │   └── route.ts          # Sitemap index
│       │   ├── sitemaps/
│       │   │   └── [filename]/
│       │   │       └── route.ts      # Individual sitemaps
│       │   ├── robots.txt/
│       │   │   └── route.ts
│       │   │
│       │   ├── layout.tsx            # Root layout
│       │   ├── not-found.tsx         # 404 page
│       │   ├── error.tsx             # Error boundary
│       │   └── globals.css           # Global styles + Tailwind imports
│       │
│       ├── components/
│       │   ├── ui/                   # shadcn/ui components (auto-generated)
│       │   │   ├── button.tsx
│       │   │   ├── card.tsx
│       │   │   ├── input.tsx
│       │   │   ├── dialog.tsx
│       │   │   ├── table.tsx
│       │   │   └── ...
│       │   ├── public/               # Public page components
│       │   │   ├── hero-section.tsx
│       │   │   ├── lead-capture-form.tsx
│       │   │   ├── common-pests-grid.tsx
│       │   │   ├── cost-table.tsx
│       │   │   ├── provider-card.tsx
│       │   │   ├── faq-section.tsx
│       │   │   ├── service-grid.tsx
│       │   │   ├── nearby-cities.tsx
│       │   │   ├── breadcrumbs.tsx
│       │   │   ├── header.tsx
│       │   │   ├── footer.tsx
│       │   │   └── location-search.tsx
│       │   ├── dashboard/            # Dashboard-specific components
│       │   │   ├── sidebar.tsx
│       │   │   ├── data-table.tsx
│       │   │   ├── metric-card.tsx
│       │   │   ├── chart-container.tsx
│       │   │   ├── lead-detail.tsx
│       │   │   ├── provider-form.tsx
│       │   │   ├── territory-map.tsx
│       │   │   └── routing-rule-builder.tsx
│       │   └── shared/               # Cross-cutting components
│       │       ├── json-ld.tsx
│       │       ├── seo-head.tsx
│       │       └── loading-spinner.tsx
│       │
│       ├── lib/
│       │   ├── auth.ts               # NextAuth configuration
│       │   ├── db.ts                 # Drizzle client instance
│       │   ├── redis.ts              # Redis client instance
│       │   ├── email.ts              # Resend client
│       │   ├── queue.ts              # BullMQ queue definitions
│       │   ├── encryption.ts         # PII encryption utilities
│       │   ├── validation.ts         # Zod schemas
│       │   └── constants.ts          # App-wide constants
│       │
│       ├── services/                 # Business logic layer
│       │   ├── leads/
│       │   │   ├── capture.ts        # Lead capture + enrichment
│       │   │   ├── scoring.ts        # Lead scoring algorithm
│       │   │   ├── routing.ts        # Provider matching + routing
│       │   │   └── delivery.ts       # Lead delivery (email, SMS, webhook)
│       │   ├── providers/
│       │   │   ├── management.ts     # CRUD operations
│       │   │   ├── territories.ts    # Territory management
│       │   │   └── onboarding.ts     # Registration + verification
│       │   ├── content/
│       │   │   ├── generator.ts      # Template-based content generation
│       │   │   ├── ai-generator.ts   # AI content generation
│       │   │   └── links.ts          # Internal linking engine
│       │   ├── geo/
│       │   │   ├── lookup.ts         # ZIP → city/county/state lookups
│       │   │   ├── proximity.ts      # Nearby city calculations
│       │   │   └── import.ts         # Geo data import utilities
│       │   ├── analytics/
│       │   │   ├── tracking.ts       # Event tracking
│       │   │   └── aggregation.ts    # Report generation
│       │   └── billing/              # Phase 2
│       │       ├── invoicing.ts
│       │       ├── stripe.ts
│       │       └── subscriptions.ts
│       │
│       ├── workers/                  # BullMQ worker processes
│       │   ├── lead-routing.worker.ts
│       │   ├── lead-delivery.worker.ts
│       │   ├── sitemap-generation.worker.ts
│       │   ├── analytics-rollup.worker.ts
│       │   └── content-generation.worker.ts
│       │
│       ├── emails/                   # React Email templates
│       │   ├── lead-notification.tsx
│       │   ├── welcome-provider.tsx
│       │   ├── lead-summary.tsx
│       │   ├── invoice.tsx
│       │   └── password-reset.tsx
│       │
│       ├── middleware.ts             # Edge middleware (geo, auth, redirects)
│       ├── next.config.ts
│       ├── tailwind.config.ts
│       ├── tsconfig.json
│       └── package.json
│
├── packages/
│   ├── database/                     # Drizzle schema + migrations (shared)
│   │   ├── schema/
│   │   │   ├── geo.ts
│   │   │   ├── services.ts
│   │   │   ├── providers.ts
│   │   │   ├── leads.ts
│   │   │   ├── content.ts
│   │   │   ├── users.ts
│   │   │   ├── analytics.ts
│   │   │   ├── billing.ts
│   │   │   └── index.ts
│   │   ├── migrations/
│   │   ├── seed/
│   │   │   ├── geo-data/            # Census CSV/JSON files
│   │   │   ├── seed-geo.ts
│   │   │   ├── seed-services.ts
│   │   │   └── seed-admin.ts
│   │   ├── drizzle.config.ts
│   │   ├── index.ts                 # Exports client + schema
│   │   ├── tsconfig.json
│   │   └── package.json
│   │
│   ├── config/                       # Shared configuration
│   │   ├── verticals/
│   │   │   └── pest-control.ts       # Service types, pricing, form fields
│   │   ├── seo.ts                    # Meta tag templates, structured data helpers
│   │   ├── geo.ts                    # Climate zones, regional pest data
│   │   └── package.json
│   │
│   ├── types/                        # Shared TypeScript types
│   │   ├── lead.ts
│   │   ├── provider.ts
│   │   ├── geo.ts
│   │   ├── content.ts
│   │   ├── api.ts
│   │   └── package.json
│   │
│   └── ui/                           # Shared UI utilities (if needed)
│       ├── cn.ts                     # className utility
│       └── package.json
│
├── scripts/                          # One-off and maintenance scripts
│   ├── seed-database.ts              # Full database seed
│   ├── generate-content.ts           # Bulk content generation
│   ├── generate-sitemaps.ts          # Sitemap regeneration
│   ├── refresh-materialized-views.ts
│   ├── import-census-data.ts         # Census data parser
│   └── audit-content-quality.ts      # Content quality checker
│
├── tests/
│   ├── unit/
│   │   ├── scoring.test.ts
│   │   ├── routing.test.ts
│   │   ├── content-generator.test.ts
│   │   └── geo-lookup.test.ts
│   ├── integration/
│   │   ├── lead-capture.test.ts
│   │   ├── lead-routing.test.ts
│   │   └── provider-api.test.ts
│   └── e2e/
│       ├── lead-submission.spec.ts
│       ├── provider-onboarding.spec.ts
│       ├── admin-dashboard.spec.ts
│       └── seo-pages.spec.ts
│
├── docker-compose.yml                # Local dev (Postgres + Redis)
├── turbo.json                        # Turborepo configuration
├── pnpm-workspace.yaml               # pnpm workspace config
├── .env.example                      # Environment variable template
├── .eslintrc.js
├── .prettierrc
├── .gitignore
└── package.json                      # Root package.json
```

---

## Key Architectural Decisions in Structure

### Why `apps/web` not just root-level Next.js?
Monorepo structure allows adding future apps (e.g., `apps/worker` for dedicated BullMQ workers, `apps/mobile` for React Native) without restructuring.

### Why `packages/database` is separate?
The database schema and client are shared between the web app and worker processes. Extracting it into a package ensures a single source of truth.

### Why `services/` inside the app?
Business logic lives in the `services/` directory, not scattered across API routes and components. API routes are thin wrappers that validate input and call service functions. This keeps logic testable and reusable.

### Why `workers/` inside the app initially?
Workers start as modules within the web app (run via `node workers/lead-routing.worker.ts`). When scale requires it, they move to a dedicated `apps/worker` package with its own deployment.

### Why no `src/` directory?
Next.js App Router works fine without `src/`. One less level of nesting. The `app/` directory is already the entry point.
