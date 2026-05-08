# 13. Phased Build Roadmap

## Philosophy

Ship a working lead-generation machine as fast as possible. Revenue validates the business model; premature optimization and feature bloat delay validation. Each phase must deliver measurable business value.

---

## Phase 0: Foundation (Weeks 1-2)

**Goal:** Repository setup, infrastructure, database seeded, deployable skeleton.

### Tasks

| # | Task | Days | Priority |
|---|------|------|----------|
| 0.1 | Initialize monorepo (Turborepo + pnpm) | 0.5 | Critical |
| 0.2 | Configure Next.js 15 with App Router, TypeScript, Tailwind, shadcn/ui | 0.5 | Critical |
| 0.3 | Set up Drizzle ORM with schema files | 1 | Critical |
| 0.4 | Provision Neon database + Upstash Redis | 0.5 | Critical |
| 0.5 | Seed geographic data (states, counties, top 5K cities, ZIP codes) | 2 | Critical |
| 0.6 | Seed service types and categories | 0.5 | Critical |
| 0.7 | Set up CI/CD (GitHub Actions → Vercel) | 1 | Critical |
| 0.8 | Configure ESLint, Prettier, Husky, lint-staged | 0.5 | High |
| 0.9 | Set up Sentry error tracking | 0.5 | High |
| 0.10 | Domain + Cloudflare DNS + SSL setup | 0.5 | High |
| 0.11 | Environment variable management | 0.5 | Critical |
| 0.12 | Docker Compose for local development | 0.5 | High |

### Deliverables
- [ ] Deployable Next.js app at pestcontrol.com
- [ ] Database with full US geo data
- [ ] CI pipeline running lint + type check + tests
- [ ] Local dev environment documented and working

---

## Phase 1: Core SEO Pages + Lead Capture (Weeks 3-6)

**Goal:** Generate and deploy SEO landing pages. Capture leads via forms. Manual lead routing via email.

### Tasks

| # | Task | Days | Priority |
|---|------|------|----------|
| 1.1 | Build public layout (header, footer, navigation) | 2 | Critical |
| 1.2 | Build state page template + `generateStaticParams` | 2 | Critical |
| 1.3 | Build city page template with ISR | 2 | Critical |
| 1.4 | Build service+city page template | 2 | Critical |
| 1.5 | Build national hub page | 1 | Critical |
| 1.6 | Build service hub + individual service pages | 1.5 | Critical |
| 1.7 | Generate content for all page types (template + data) | 3 | Critical |
| 1.8 | Implement multi-step lead capture form | 3 | Critical |
| 1.9 | Build lead submission API (validation, enrichment, storage) | 2 | Critical |
| 1.10 | Implement honeypot + rate limiting on forms | 1 | Critical |
| 1.11 | Set up Resend for transactional email | 1 | High |
| 1.12 | Build lead notification email template | 1 | High |
| 1.13 | Implement breadcrumbs (UI + JSON-LD) | 1 | High |
| 1.14 | Add structured data (JSON-LD) to all page types | 1.5 | High |
| 1.15 | Implement meta tags + canonical URLs | 1 | Critical |
| 1.16 | Build XML sitemap generation | 2 | Critical |
| 1.17 | Configure robots.txt | 0.5 | Critical |
| 1.18 | Set up Google Analytics 4 + Search Console | 0.5 | High |
| 1.19 | Build internal linking engine (hierarchical + siblings) | 2 | High |
| 1.20 | Implement footer with state/city/service links | 1 | High |
| 1.21 | Performance optimization (Core Web Vitals) | 2 | High |
| 1.22 | County page template | 1.5 | Medium |
| 1.23 | ZIP code page template | 1.5 | Medium |

### Deliverables
- [ ] ~40,000 live, indexable pages (states + top cities + service combos)
- [ ] Lead capture form on every landing page
- [ ] Leads captured to database and emailed to admin
- [ ] XML sitemaps submitted to Google
- [ ] Structured data on all pages
- [ ] Core Web Vitals passing
- [ ] Google Search Console verified

### Key Metrics
- Pages indexed by Google
- First organic impressions
- First lead captured
- Page load time < 1.5s LCP

---

## Phase 2: Lead Routing + Provider Onboarding (Weeks 7-10)

**Goal:** Automate lead routing. Allow pest professionals to sign up and manage their accounts.

### Tasks

| # | Task | Days | Priority |
|---|------|------|----------|
| 2.1 | Set up BullMQ + Redis job queues | 1.5 | Critical |
| 2.2 | Build lead scoring algorithm | 2 | Critical |
| 2.3 | Build provider matching engine (geo waterfall) | 3 | Critical |
| 2.4 | Build lead delivery system (email) | 2 | Critical |
| 2.5 | Implement provider authentication (NextAuth) | 2 | Critical |
| 2.6 | Build provider registration/onboarding wizard | 3 | Critical |
| 2.7 | Build provider profile management | 2 | High |
| 2.8 | Build territory claiming interface | 3 | Critical |
| 2.9 | Build partner dashboard home (lead feed) | 2 | Critical |
| 2.10 | Build lead detail view with outcome tracking | 2 | High |
| 2.11 | Build provider listing on city pages | 1.5 | High |
| 2.12 | Build provider profile public page | 1.5 | Medium |
| 2.13 | Implement admin authentication | 1 | Critical |
| 2.14 | Build basic admin dashboard (leads table, providers table) | 3 | Critical |
| 2.15 | Lead routing monitoring + dead-letter queue handling | 1.5 | High |
| 2.16 | Provider email notifications (new lead, welcome) | 1.5 | High |

### Deliverables
- [ ] Automated lead routing pipeline
- [ ] Provider signup and onboarding flow
- [ ] Partner dashboard with lead feed
- [ ] Territory management
- [ ] Admin dashboard (basic)
- [ ] Provider listings on public pages

### Key Metrics
- First provider onboarded
- First automated lead delivery
- Lead routing latency < 5s
- Provider acceptance rate

---

## Phase 3: Monetization + Scale (Weeks 11-16)

**Goal:** Charge for leads. Scale page coverage. Refine routing quality.

### Tasks

| # | Task | Days | Priority |
|---|------|------|----------|
| 3.1 | Integrate Stripe for payments | 3 | Critical |
| 3.2 | Build billing dashboard (invoices, payment methods) | 3 | Critical |
| 3.3 | Implement lead pricing (exclusive vs shared) | 2 | Critical |
| 3.4 | Build subscription tier management | 2 | High |
| 3.5 | Implement territory exclusivity pricing | 2 | High |
| 3.6 | Build lead dispute workflow | 2 | High |
| 3.7 | Build performance reporting (partner dashboard) | 2 | High |
| 3.8 | Build revenue dashboard (admin) | 2 | High |
| 3.9 | Integrate Twilio for SMS lead notifications | 2 | Medium |
| 3.10 | Expand to all ~30K cities | 2 | High |
| 3.11 | Generate ZIP code pages | 1.5 | Medium |
| 3.12 | Generate service+ZIP pages (top ZIPs) | 1.5 | Medium |
| 3.13 | Build cost guide pages | 2 | Medium |
| 3.14 | Build blog CMS + first 10 posts | 3 | Medium |
| 3.15 | Implement A/B testing framework for lead forms | 2 | Medium |
| 3.16 | Build advanced routing rules engine | 3 | Medium |
| 3.17 | Implement on-demand ISR revalidation | 1 | High |
| 3.18 | Add IndexNow integration | 1 | Medium |

### Deliverables
- [ ] Paid lead delivery
- [ ] Stripe billing operational
- [ ] Subscription tiers active
- [ ] Revenue tracking dashboard
- [ ] SMS notifications
- [ ] 200K+ indexed pages
- [ ] Blog live with content
- [ ] A/B testing on forms

### Key Metrics
- First revenue
- Monthly recurring revenue (MRR)
- Lead-to-revenue conversion rate
- Average revenue per lead
- Provider churn rate

---

## Phase 4: Growth + Intelligence (Weeks 17-24)

**Goal:** AI-enhanced content. Advanced analytics. Market expansion preparation.

### Tasks

| # | Task | Days | Priority |
|---|------|------|----------|
| 4.1 | AI content generation pipeline (Claude API) | 4 | High |
| 4.2 | AI content review workflow in admin | 2 | High |
| 4.3 | Build comprehensive analytics dashboard | 3 | High |
| 4.4 | Geographic heatmap of lead/revenue density | 2 | Medium |
| 4.5 | Provider search with Meilisearch | 3 | Medium |
| 4.6 | Call tracking integration | 3 | Medium |
| 4.7 | Webhook delivery for providers | 2 | Medium |
| 4.8 | Provider review system | 2 | Medium |
| 4.9 | Dynamic OG image generation | 1.5 | Low |
| 4.10 | Real-time lead notifications (WebSocket) | 2 | Medium |
| 4.11 | Conversion funnel analytics | 2 | High |
| 4.12 | SEO rank tracking integration | 2 | Medium |
| 4.13 | Automated content quality scoring | 2 | Medium |
| 4.14 | Multi-vertical architecture preparation | 3 | Medium |

### Deliverables
- [ ] AI-generated unique content on high-value pages
- [ ] Full analytics suite
- [ ] Provider review system
- [ ] Real-time lead notifications
- [ ] Architecture ready for additional verticals

---

## Phase 5: Expansion (Months 6-12)

**Goal:** Second vertical, enterprise features, market dominance.

| Feature | Timeline | Priority |
|---------|----------|----------|
| Second vertical (e.g., HVAC) | Month 7-9 | High |
| Provider CRM integrations (Zapier) | Month 7 | Medium |
| Mobile app (React Native or PWA) | Month 8-10 | Medium |
| Enterprise provider features | Month 9-11 | Medium |
| Marketplace features (bidding, auctions) | Month 10-12 | Medium |
| International expansion research | Month 11-12 | Low |

---

## Resource Requirements

### Phase 0-2 (MVP): Solo Developer or Small Team

| Role | Time | Notes |
|------|------|-------|
| Full-stack developer | Full-time | Can be founder/CTO |
| SEO specialist | Part-time / consultant | Content strategy, technical SEO review |
| Designer | Contract | UI/UX for landing pages and dashboards |

### Phase 3-4 (Growth): Small Team

| Role | Time | Notes |
|------|------|-------|
| Full-stack developer | Full-time | Core product |
| Frontend developer | Full-time | Dashboard UX, landing page optimization |
| SEO / content lead | Part-time → Full-time | Content pipeline, AI content review |
| Sales / BD | Full-time | Provider acquisition |

### Phase 5 (Scale): Growing Team

Add: DevOps, data engineer, additional developers, content writers, sales team.

---

## Go/No-Go Criteria Per Phase

| Phase | Go Criteria | No-Go Red Flags |
|-------|------------|-----------------|
| Phase 1 → 2 | Pages indexed, first leads captured | Zero organic traffic after 4 weeks |
| Phase 2 → 3 | 5+ providers onboarded, leads routing successfully | Providers not interested, zero leads |
| Phase 3 → 4 | Revenue > $1K/mo, 20+ active providers | Lead quality too low, high dispute rate |
| Phase 4 → 5 | Revenue > $10K/mo, product-market fit confirmed | Churn > 30%, can't scale acquisition |
