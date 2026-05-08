# 16. API Routes

## Design Principles

1. **RESTful** — Standard HTTP methods, predictable URL patterns, proper status codes.
2. **Typed** — Request and response types defined via Zod schemas, shared with frontend.
3. **Authenticated** — JWT-based auth via NextAuth. Routes check `role` claim.
4. **Rate limited** — Per-role rate limits enforced at middleware level.
5. **Consistent** — Uniform response envelope, error format, pagination pattern.

---

## Response Envelope

```typescript
// Successful response
interface ApiResponse<T> {
  data: T;
  meta?: {
    page?: number;
    pageSize?: number;
    total?: number;
    totalPages?: number;
  };
}

// Error response
interface ApiError {
  error: {
    code: string;           // Machine-readable: 'VALIDATION_ERROR', 'NOT_FOUND'
    message: string;        // Human-readable message
    details?: unknown;      // Validation errors, field-level errors
  };
}

// Status codes used:
// 200 OK — Successful GET, PATCH
// 201 Created — Successful POST (resource created)
// 204 No Content — Successful DELETE
// 400 Bad Request — Validation error
// 401 Unauthorized — Missing or invalid auth
// 403 Forbidden — Authenticated but insufficient permissions
// 404 Not Found — Resource doesn't exist
// 409 Conflict — Duplicate resource
// 429 Too Many Requests — Rate limited
// 500 Internal Server Error — Unexpected server error
```

---

## Public API Routes (No Auth Required)

### Lead Submission

```
POST /api/leads
```

Submit a new lead from the public website. The most critical API endpoint.

**Request:**
```typescript
{
  firstName: string;          // required, 1-100 chars
  lastName?: string;          // optional, max 100 chars
  email: string;              // required, valid email
  phone: string;              // required, valid US phone
  zipCode: string;            // required, 5-digit ZIP
  serviceTypeId: number;      // required, valid service type
  propertyType?: 'house' | 'apartment' | 'condo' | 'townhouse' | 'commercial' | 'other';
  urgency: 'routine' | 'soon' | 'urgent' | 'emergency';
  description?: string;       // optional, max 2000 chars
  consent: boolean;           // required, must be true (TCPA)
  honeypot?: string;          // hidden field, must be empty
  sourceUrl?: string;         // page URL where form was submitted
  utmSource?: string;
  utmMedium?: string;
  utmCampaign?: string;
}
```

**Response (201):**
```typescript
{
  data: {
    id: string;               // lead UUID
    status: 'new';
    message: 'Thank you! We are connecting you with pest control professionals in your area.';
  }
}
```

**Error responses:**
- 400: Validation errors (bad phone, missing fields)
- 409: Duplicate submission (same idempotency key)
- 429: Rate limited (too many submissions from IP)

### Geographic Lookups

```
GET /api/geo/states
```
Returns all states with basic info. Cached aggressively.

```
GET /api/geo/states/:stateSlug/cities?page=1&pageSize=50&search=den
```
Returns cities in a state with pagination and search.

```
GET /api/geo/zip-lookup/:zipCode
```
Returns city, county, state for a ZIP code. Used by lead form autocomplete.

**Response:**
```typescript
{
  data: {
    zipCode: '80202',
    city: { id: 1234, name: 'Denver', slug: 'denver' },
    county: { id: 56, name: 'Denver County', slug: 'denver-county' },
    state: { id: 6, name: 'Colorado', abbreviation: 'CO', slug: 'colorado' },
  }
}
```

### Service Types

```
GET /api/services
```
Returns all active service types. Cached.

```
GET /api/services/:serviceSlug
```
Returns single service type with details.

### Provider Directory (Public)

```
GET /api/providers/public?city=denver&state=CO&service=ant-control&page=1
```
Returns public provider listings for directory pages. Strips sensitive data.

**Response:**
```typescript
{
  data: [
    {
      slug: 'abc-pest-control',
      companyName: 'ABC Pest Control',
      description: '...',
      rating: 4.8,
      reviewCount: 47,
      yearsInBusiness: 12,
      services: ['Ant Control', 'Termite Treatment'],
      logoUrl: '...',
    }
  ],
  meta: { page: 1, pageSize: 10, total: 23 }
}
```

---

## Provider API Routes (Auth: `role: 'partner'`)

### Lead Management

```
GET /api/providers/me/leads?status=new&page=1&pageSize=20
```
Returns leads routed to the authenticated provider.

```
GET /api/providers/me/leads/:leadId
```
Returns full lead detail including contact info (PII decrypted for authorized provider).

```
PATCH /api/providers/me/leads/:leadId/outcome
```
Update lead outcome (contacted, quoted, won, lost).

**Request:**
```typescript
{
  status: 'contacted' | 'quoted' | 'won' | 'lost' | 'no_answer';
  quotedAmount?: number;
  wonAmount?: number;
  feedback?: string;
}
```

```
POST /api/providers/me/leads/:leadId/dispute
```
Dispute a lead.

**Request:**
```typescript
{
  reason: 'wrong_number' | 'spam' | 'out_of_area' | 'duplicate' | 'other';
  details: string;
}
```

### Profile Management

```
GET /api/providers/me
```
Returns the authenticated provider's profile.

```
PATCH /api/providers/me
```
Update provider profile fields.

**Request:**
```typescript
{
  companyName?: string;
  description?: string;
  phone?: string;
  website?: string;
  licenseNumber?: string;
  operatingHours?: Record<string, { open: string; close: string }>;
  maxLeadsPerDay?: number;
  maxLeadsPerMonth?: number;
  leadsPaused?: boolean;
  notificationPrefs?: { email: boolean; sms: boolean; webhook: boolean };
}
```

```
POST /api/providers/me/logo
```
Upload provider logo. Multipart form data.

### Services

```
GET /api/providers/me/services
```
Returns services the provider offers.

```
PUT /api/providers/me/services
```
Update active services.

**Request:**
```typescript
{
  serviceTypeIds: number[];  // list of active service type IDs
}
```

### Territories

```
GET /api/providers/me/territories
```
Returns provider's claimed territories.

```
POST /api/providers/me/territories
```
Claim a new territory.

**Request:**
```typescript
{
  level: 'zip' | 'city' | 'county' | 'state';
  zipCode?: string;
  cityId?: number;
  countyId?: number;
  stateId?: number;
  isExclusive?: boolean;
}
```

```
DELETE /api/providers/me/territories/:territoryId
```
Release a territory.

### Performance

```
GET /api/providers/me/performance?period=30d
```
Returns performance metrics for the provider.

**Response:**
```typescript
{
  data: {
    period: { start: '2026-04-08', end: '2026-05-08' },
    leads: { received: 47, accepted: 42, contacted: 38, quoted: 25, won: 18 },
    revenue: { totalQuoted: 12500, totalWon: 8400, avgTicketSize: 466 },
    rates: { acceptanceRate: 89.4, closeRate: 72, avgResponseTime: 12 },
    costPerLead: 35,
    roi: 5.6,
  }
}
```

### Billing (Phase 2)

```
GET /api/providers/me/billing/balance
GET /api/providers/me/billing/invoices
GET /api/providers/me/billing/invoices/:invoiceId
POST /api/providers/me/billing/payment-methods
DELETE /api/providers/me/billing/payment-methods/:methodId
```

---

## Admin API Routes (Auth: `role: 'admin'`)

### Dashboard

```
GET /api/admin/dashboard/overview
```
Returns aggregated platform metrics.

```
GET /api/admin/dashboard/charts?metric=leads&period=30d&groupBy=day
```
Returns time-series data for dashboard charts.

### Lead Management

```
GET /api/admin/leads?status=new&state=CO&service=1&dateFrom=2026-05-01&page=1&pageSize=50&sort=created_at:desc
```
Full lead listing with all filters.

```
GET /api/admin/leads/:leadId
```
Full lead detail with routing history, outcomes, audit trail.

```
PATCH /api/admin/leads/:leadId
```
Update lead status, reassign, mark as spam.

```
POST /api/admin/leads/:leadId/route
```
Manually route a lead to specific provider(s).

**Request:**
```typescript
{
  providerIds: string[];
  isExclusive: boolean;
  reason: string;
}
```

```
POST /api/admin/leads/export
```
Export leads as CSV with filters.

### Provider Management

```
GET /api/admin/providers?status=pending&page=1
GET /api/admin/providers/:providerId
PATCH /api/admin/providers/:providerId
```
Update status (approve, suspend), subscription tier, etc.

```
POST /api/admin/providers/:providerId/verify
```
Mark provider as verified (license checked, insurance confirmed).

### Content Management

```
GET /api/admin/content/pages?type=city&status=published&page=1
GET /api/admin/content/pages/:pageId
PATCH /api/admin/content/pages/:pageId
```
Update page content, meta tags, status.

```
POST /api/admin/content/pages/:pageId/regenerate
```
Trigger content regeneration for a page.

```
POST /api/admin/content/bulk-generate
```
Bulk generate content for a set of pages.

**Request:**
```typescript
{
  pageType: 'city' | 'service_city' | 'zip';
  stateId?: number;
  useAi?: boolean;
  limit?: number;
}
```

```
GET /api/admin/content/ai-queue?status=pending&page=1
PATCH /api/admin/content/ai-queue/:pageId
```
Review and approve/reject AI-generated content.

### Blog Management

```
GET /api/admin/blog?status=published&page=1
POST /api/admin/blog
GET /api/admin/blog/:postId
PATCH /api/admin/blog/:postId
DELETE /api/admin/blog/:postId
```

### Routing Management

```
GET /api/admin/routing/rules
POST /api/admin/routing/rules
PATCH /api/admin/routing/rules/:ruleId
DELETE /api/admin/routing/rules/:ruleId
```

```
GET /api/admin/routing/logs?page=1&dateFrom=2026-05-01
```
Routing decision log with full audit trail.

```
GET /api/admin/routing/queue
```
Current BullMQ queue status (active, waiting, failed jobs).

### Geography Management

```
POST /api/admin/geo/import
```
Import/update geographic data from CSV/JSON.

```
POST /api/admin/geo/refresh-views
```
Refresh materialized views.

### SEO Tools

```
GET /api/admin/seo/coverage
```
Index coverage report (requires Google Search Console API integration).

```
GET /api/admin/seo/internal-links/orphans
GET /api/admin/seo/internal-links/broken
```
Link health reports.

### Analytics

```
GET /api/admin/analytics/traffic?period=30d&groupBy=page_type
GET /api/admin/analytics/conversions?period=30d&groupBy=state
GET /api/admin/analytics/revenue?period=30d&groupBy=service
```

### User Management

```
GET /api/admin/users
POST /api/admin/users
PATCH /api/admin/users/:userId
DELETE /api/admin/users/:userId
```

### Settings

```
GET /api/admin/settings
PATCH /api/admin/settings
```
Platform-wide settings (lead pricing defaults, routing parameters, feature flags).

---

## System API Routes (Auth: API Key)

### Revalidation

```
POST /api/revalidate
```
Trigger on-demand ISR for specific pages. Called by admin actions or webhooks.

**Request:**
```typescript
{
  type: 'provider_update' | 'state_content' | 'city_content' | 'all_pages';
  stateSlug?: string;
  citySlug?: string;
  secret: string;
}
```

### Health Check

```
GET /api/health
```
Returns system health status (database, Redis, queues). No auth required.

### Post-Deploy

```
POST /api/admin/post-deploy
```
Runs post-deployment tasks (migrations, cache warming, sitemap submission). Auth via deploy secret.

### Privacy

```
POST /api/privacy/request
```
CCPA privacy request (access, delete, opt-out). Public but rate-limited and requires email verification.

---

## Webhook Endpoints (Phase 3)

```
POST /api/webhooks/stripe
```
Stripe webhook handler for payment events.

```
POST /api/webhooks/twilio
```
Twilio webhook handler for SMS delivery status and inbound messages.

---

## Pagination Convention

All list endpoints support consistent pagination:

```
?page=1&pageSize=20&sort=created_at:desc
```

Response includes:
```typescript
{
  meta: {
    page: 1,
    pageSize: 20,
    total: 1234,
    totalPages: 62,
  }
}
```

Default `pageSize`: 20. Maximum: 100.

---

## Filtering Convention

Filters are passed as query parameters:

```
GET /api/admin/leads?status=new,routing&state=CO,TX&serviceTypeId=1&dateFrom=2026-05-01&dateTo=2026-05-08&scoreMin=50&search=john
```

- Multiple values: comma-separated (`status=new,routing`)
- Date ranges: `dateFrom`, `dateTo` (ISO 8601 dates)
- Numeric ranges: `scoreMin`, `scoreMax`
- Text search: `search` (searches across name, email, phone, ZIP)

---

## Rate Limits Summary

| Endpoint Group | Limit | Window |
|---------------|-------|--------|
| `POST /api/leads` | 5 per IP | 1 hour |
| Public GET routes | 60 requests | 1 minute |
| Provider authenticated | 120 requests | 1 minute |
| Admin authenticated | 300 requests | 1 minute |
| Revalidation | 10 requests | 1 minute |
| Privacy requests | 3 per email | 1 hour |
| Health check | Unlimited | — |
