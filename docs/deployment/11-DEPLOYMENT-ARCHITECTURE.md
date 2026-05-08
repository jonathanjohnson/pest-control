# 11. Deployment Architecture

## Infrastructure Overview

```
                    ┌──────────────────────────────────┐
                    │         Cloudflare CDN            │
                    │                                    │
                    │  DNS · DDoS Protection · SSL       │
                    │  Edge Caching · Bot Management     │
                    │  WAF · Rate Limiting               │
                    └───────────────┬──────────────────┘
                                    │
                    ┌───────────────▼──────────────────┐
                    │           Vercel                   │
                    │                                    │
                    │  Next.js App (SSG + ISR + SSR)     │
                    │  Edge Middleware (geo, auth)        │
                    │  Serverless API Routes              │
                    │  Image Optimization                 │
                    │  Edge Functions                     │
                    └───────┬──────────┬───────────────┘
                            │          │
              ┌─────────────┘          └──────────────┐
              │                                        │
    ┌─────────▼──────────┐              ┌──────────────▼─────┐
    │   Neon (Postgres)  │              │  Upstash (Redis)   │
    │                    │              │                    │
    │  Primary DB        │              │  Cache             │
    │  Read replicas     │              │  Session store     │
    │  Branching         │              │  Rate limiting     │
    │  Connection pool   │              │  Job queues        │
    └────────────────────┘              └────────────────────┘

              ┌──────────────────────────────────────┐
              │         Railway / Render              │
              │                                      │
              │  BullMQ Workers (lead routing)        │
              │  Cron Jobs (sitemap, analytics)       │
              │  Background Services                  │
              └──────────────────────────────────────┘

              ┌──────────────────────────────────────┐
              │         Cloudflare R2                  │
              │                                      │
              │  Static Assets (images, logos)         │
              │  Provider uploads                     │
              │  Generated OG images                  │
              └──────────────────────────────────────┘
```

---

## Environment Strategy

| Environment | Purpose | Infrastructure |
|-------------|---------|---------------|
| **Development** | Local development | Docker Compose (Postgres + Redis), Next.js dev server |
| **Preview** | PR preview deployments | Vercel preview + Neon branch DB |
| **Staging** | Pre-production testing | Vercel preview + Neon staging branch |
| **Production** | Live site | Vercel production + Neon main + Upstash + Railway |

### Local Development

```yaml
# docker-compose.yml
services:
  postgres:
    image: postgres:16-alpine
    ports: ["5432:5432"]
    environment:
      POSTGRES_DB: pestcontrol
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]

volumes:
  pgdata:
```

### Preview Environments (per PR)

Neon database branching creates an isolated database copy for each PR:

```typescript
// .github/workflows/preview.yml
// On PR open: create Neon branch from main
// On PR close: delete Neon branch
// Vercel automatically deploys preview for each push
```

---

## CI/CD Pipeline

### GitHub Actions Workflow

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: 'pnpm' }
      - run: pnpm install --frozen-lockfile
      - run: pnpm lint
      - run: pnpm type-check

  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_DB: pestcontrol_test
          POSTGRES_USER: postgres
          POSTGRES_PASSWORD: postgres
        ports: ["5432:5432"]
      redis:
        image: redis:7-alpine
        ports: ["6379:6379"]
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: 'pnpm' }
      - run: pnpm install --frozen-lockfile
      - run: pnpm db:migrate
        env:
          DATABASE_URL: postgresql://postgres:postgres@localhost:5432/pestcontrol_test
      - run: pnpm test
        env:
          DATABASE_URL: postgresql://postgres:postgres@localhost:5432/pestcontrol_test
          REDIS_URL: redis://localhost:6379

  e2e:
    runs-on: ubuntu-latest
    needs: [lint, test]
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: 'pnpm' }
      - run: pnpm install --frozen-lockfile
      - run: npx playwright install --with-deps
      - run: pnpm e2e
        env:
          BASE_URL: http://localhost:3000

  deploy:
    runs-on: ubuntu-latest
    needs: [e2e]
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      - name: Deploy to Vercel
        uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          vercel-args: '--prod'
      - name: Run post-deploy tasks
        run: |
          curl -X POST ${{ secrets.APP_URL }}/api/admin/post-deploy \
            -H "Authorization: Bearer ${{ secrets.DEPLOY_SECRET }}"
```

### Post-Deploy Tasks

```typescript
// POST /api/admin/post-deploy
export async function POST(request: Request) {
  // 1. Run pending database migrations
  await runMigrations();

  // 2. Refresh materialized views
  await db.execute(sql`REFRESH MATERIALIZED VIEW CONCURRENTLY mv_location_page_data`);
  await db.execute(sql`REFRESH MATERIALIZED VIEW CONCURRENTLY mv_provider_coverage`);

  // 3. Warm critical page caches
  await warmCriticalPages();

  // 4. Submit updated sitemaps
  await submitSitemaps();

  // 5. Verify health
  await verifyDeployHealth();

  return Response.json({ status: 'ok' });
}
```

---

## Scaling Strategy

### Phase 1: Vercel-Only (0-50K visitors/mo)

Everything runs on Vercel. Simple, low-cost, minimal ops.

- Next.js on Vercel (SSG + ISR + API routes)
- Neon free tier (0.5 GB storage)
- Upstash free tier (10K commands/day)
- Total: ~$20/mo

### Phase 2: Hybrid (50K-500K visitors/mo)

Lead routing moves to dedicated compute for reliability.

- Next.js on Vercel (unchanged)
- BullMQ workers on Railway ($20-50/mo)
- Neon Scale ($69/mo)
- Upstash Pro ($10/mo)
- Total: ~$200/mo

### Phase 3: Full Scale (500K+ visitors/mo)

- Consider self-hosted Next.js on Kubernetes if Vercel costs become prohibitive
- Dedicated Postgres (RDS or self-managed)
- Dedicated Redis cluster
- Multiple worker replicas
- Full monitoring stack

### Database Scaling Path

```
Phase 1: Neon Free (0.5 GB, auto-suspend)
    ↓ Growth triggers
Phase 2: Neon Scale (10 GB, read replicas, connection pooling)
    ↓ Scale triggers
Phase 3: Neon Business or self-managed RDS
    ↓ Enterprise triggers
Phase 4: Citus (distributed Postgres) or read replica fleet
```

### Caching Scaling Path

```
Phase 1: Upstash Free (10K commands/day)
    ↓ Traffic increase
Phase 2: Upstash Pro (unlimited, regional)
    ↓ Latency requirements
Phase 3: Upstash Global (multi-region replication)
    ↓ Enterprise
Phase 4: Self-managed Redis cluster
```

---

## Monitoring & Alerting

### Health Checks

```typescript
// GET /api/health
export async function GET() {
  const checks = await Promise.allSettled([
    checkDatabase(),
    checkRedis(),
    checkBullMQ(),
  ]);

  const results = {
    database: checks[0].status === 'fulfilled' ? 'ok' : 'error',
    redis: checks[1].status === 'fulfilled' ? 'ok' : 'error',
    bullmq: checks[2].status === 'fulfilled' ? 'ok' : 'error',
    timestamp: new Date().toISOString(),
  };

  const isHealthy = Object.values(results).every(v => v === 'ok' || v === results.timestamp);
  return Response.json(results, { status: isHealthy ? 200 : 503 });
}
```

### Alert Rules

| Alert | Condition | Channel |
|-------|-----------|---------|
| Site down | Health check fails 3x in 5 min | PagerDuty + Slack |
| High error rate | > 1% 5xx responses in 5 min | Slack |
| Slow response | P95 latency > 3s for 10 min | Slack |
| DB connection pool exhausted | Active connections > 80% | Slack |
| Queue backlog | > 50 pending jobs for 5 min | Slack |
| Lead delivery failure | > 3 failures in 1 hour | Email + Slack |
| Zero leads captured | 0 leads for 4+ hours during business hours | Email |
| SSL certificate expiry | < 14 days | Email |

---

## Backup Strategy

| Data | Backup Method | Frequency | Retention |
|------|--------------|-----------|-----------|
| PostgreSQL | Neon automatic PITR | Continuous | 7 days (free), 30 days (Scale) |
| Redis | Upstash automatic | Continuous | Point-in-time |
| File uploads (R2) | Cloudflare built-in redundancy | Automatic | Indefinite |
| Code | Git (GitHub) | Every commit | Indefinite |
| Environment variables | Encrypted in CI/CD secrets | On change | Version controlled |

### Disaster Recovery

- **RTO (Recovery Time Objective):** < 1 hour
- **RPO (Recovery Point Objective):** < 5 minutes (Neon PITR)
- **Process:** Neon instant restore → Redeploy from main branch → Verify health

---

## Domain & SSL

```
pestcontrol.com          → Vercel (production)
www.pestcontrol.com      → 301 redirect to pestcontrol.com
app.pestcontrol.com      → Vercel (dashboards, future subdomain split)
api.pestcontrol.com      → Vercel/Railway (API, future split)
cdn.pestcontrol.com      → Cloudflare R2 (static assets)
status.pestcontrol.com   → Better Uptime status page
```

SSL: Automatic via Cloudflare (full strict mode) + Vercel auto-provisioned certs.
