# 4. Lead Routing Engine

## Overview

The lead routing engine is the revenue core of the platform. It takes a validated, scored lead and matches it with the best available pest control provider(s) based on geography, service type, subscription tier, availability, and bid amount — then delivers the lead via the provider's preferred channel.

Routing is **asynchronous** — the homeowner gets instant confirmation while the engine processes in the background via BullMQ. Target routing latency: under 5 seconds from submission to provider notification.

---

## Routing Pipeline

```
Form Submit
    │
    ▼
┌─────────────────────────────────────┐
│ 1. VALIDATION & ENRICHMENT          │
│                                     │
│ • Validate all required fields      │
│ • Honeypot check (bot filter)       │
│ • Rate limit check (IP + fingerprint)│
│ • Deduplicate (idempotency key)     │
│ • Enrich ZIP → city, county, state  │
│ • Normalize phone (E.164 format)    │
│ • Persist lead with status='new'    │
│ • Enqueue routing job               │
│ • Return 200 + confirmation         │
└──────────────┬──────────────────────┘
               │ (async via BullMQ)
               ▼
┌─────────────────────────────────────┐
│ 2. LEAD SCORING                     │
│                                     │
│ • Score 0-100 based on signals      │
│ • Update lead.score                 │
│ • Update lead.status = 'scoring'    │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│ 3. PROVIDER MATCHING                │
│                                     │
│ • Find providers by territory       │
│ • Filter by service type            │
│ • Filter by status + availability   │
│ • Apply daily/monthly lead caps     │
│ • Rank candidates                   │
│ • Select winner(s)                  │
│ • Update lead.status = 'routing'    │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│ 4. DELIVERY                         │
│                                     │
│ • Create lead_routing records       │
│ • Send via email (Phase 1)          │
│ • Send via SMS (Phase 2)            │
│ • Send via webhook (Phase 3)        │
│ • Update lead.status = 'delivered'  │
│ • Log delivery events               │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│ 5. FALLBACK                         │
│                                     │
│ • If no providers matched:          │
│   - Expand geography (ZIP→city→     │
│     county→state)                   │
│   - If still none: manual queue     │
│   - Admin alert                     │
│ • If delivery failed:              │
│   - Retry with backoff (3 attempts) │
│   - Try alternative channel         │
│   - Dead-letter queue               │
└─────────────────────────────────────┘
```

---

## Lead Scoring Algorithm

Scoring determines lead quality and affects routing priority and pricing.

```typescript
interface LeadScoreInput {
  hasEmail: boolean;
  hasPhone: boolean;
  hasAddress: boolean;
  urgency: 'routine' | 'soon' | 'urgent' | 'emergency';
  propertyType: 'house' | 'apartment' | 'condo' | 'townhouse' | 'commercial' | 'other';
  descriptionLength: number;
  zipPopulation: number;
  zipMedianIncome: number;
  serviceType: string;
  isBusinessHours: boolean;
  source: string;
}

function scoreLead(input: LeadScoreInput): number {
  let score = 0;

  // Contact completeness (max 25 points)
  if (input.hasEmail) score += 8;
  if (input.hasPhone) score += 12;
  if (input.hasAddress) score += 5;

  // Urgency (max 25 points)
  const urgencyScores = { routine: 5, soon: 12, urgent: 20, emergency: 25 };
  score += urgencyScores[input.urgency];

  // Property type (max 15 points)
  const propertyScores = { house: 15, townhouse: 13, condo: 10, apartment: 8, commercial: 12, other: 5 };
  score += propertyScores[input.propertyType];

  // Description quality (max 10 points)
  if (input.descriptionLength > 200) score += 10;
  else if (input.descriptionLength > 50) score += 6;
  else if (input.descriptionLength > 0) score += 3;

  // Market value signals (max 15 points)
  if (input.zipMedianIncome > 80000) score += 8;
  else if (input.zipMedianIncome > 50000) score += 5;
  if (input.zipPopulation > 50000) score += 4;
  else if (input.zipPopulation > 10000) score += 3;

  // Timing (max 5 points)
  if (input.isBusinessHours) score += 5;

  // Service type premium (max 5 points)
  const premiumServices = ['termite-treatment', 'bed-bug-extermination', 'wildlife-removal'];
  if (premiumServices.includes(input.serviceType)) score += 5;

  return Math.min(100, score);
}
```

### Score Tiers

| Tier | Score | Meaning | Routing Behavior |
|------|-------|---------|-----------------|
| Premium | 80-100 | High-value, complete, urgent | Route to exclusive territories first, premium pricing |
| Standard | 50-79 | Good quality, typical lead | Normal routing |
| Basic | 25-49 | Lower quality but valid | Shared routing, discounted pricing |
| Review | 0-24 | Possible low quality or spam | Manual review queue |

---

## Provider Matching Algorithm

### Step 1: Geographic Matching (Waterfall)

```typescript
async function findMatchingProviders(lead: Lead): Promise<ProviderMatch[]> {
  // Try exact ZIP match first
  let providers = await findProvidersByZip(lead.zip_code, lead.service_type_id);

  // Fall back to city-level
  if (providers.length === 0 && lead.city_id) {
    providers = await findProvidersByCity(lead.city_id, lead.service_type_id);
  }

  // Fall back to county-level
  if (providers.length === 0 && lead.county_id) {
    providers = await findProvidersByCounty(lead.county_id, lead.service_type_id);
  }

  // Fall back to state-level
  if (providers.length === 0 && lead.state_id) {
    providers = await findProvidersByState(lead.state_id, lead.service_type_id);
  }

  return providers;
}
```

### Step 2: Eligibility Filtering

```typescript
function filterEligible(providers: ProviderMatch[], lead: Lead): ProviderMatch[] {
  return providers.filter(p => {
    // Must be active
    if (p.status !== 'active') return false;

    // Must not be paused
    if (p.leads_paused) return false;

    // Must not exceed daily cap
    if (p.leads_today >= p.max_leads_per_day) return false;

    // Must not exceed monthly cap
    if (p.leads_this_month >= p.max_leads_per_month) return false;

    // Must offer the requested service
    if (!p.service_type_ids.includes(lead.service_type_id)) return false;

    // Must have active subscription (Phase 2)
    // if (p.subscription_tier === 'free') return false;

    return true;
  });
}
```

### Step 3: Ranking

```typescript
function rankProviders(providers: ProviderMatch[]): ProviderMatch[] {
  return providers.sort((a, b) => {
    // 1. Exclusive territory holders rank first
    if (a.is_exclusive && !b.is_exclusive) return -1;
    if (!a.is_exclusive && b.is_exclusive) return 1;

    // 2. Higher territory specificity ranks higher (ZIP > city > county > state)
    const levelWeight = { zip: 4, city: 3, county: 2, state: 1 };
    const aLevel = levelWeight[a.territory_level] || 0;
    const bLevel = levelWeight[b.territory_level] || 0;
    if (aLevel !== bLevel) return bLevel - aLevel;

    // 3. Higher bid amount ranks higher
    if ((a.bid_amount || 0) !== (b.bid_amount || 0)) {
      return (b.bid_amount || 0) - (a.bid_amount || 0);
    }

    // 4. Higher rating ranks higher
    if (a.avg_rating !== b.avg_rating) return b.avg_rating - a.avg_rating;

    // 5. Lower recent lead volume ranks higher (load balancing)
    return a.leads_today - b.leads_today;
  });
}
```

### Step 4: Selection

```typescript
function selectProviders(ranked: ProviderMatch[], lead: Lead): SelectedProvider[] {
  // If top-ranked provider has exclusive territory for this exact geography
  if (ranked[0]?.is_exclusive && ranked[0]?.territory_level === 'zip') {
    return [{
      ...ranked[0],
      routing_type: 'exclusive',
      charge: lead.lead_price || ranked[0].bid_amount,
    }];
  }

  // Otherwise, select up to 3 shared providers
  const maxShared = 3;
  return ranked.slice(0, maxShared).map((p, i) => ({
    ...p,
    routing_type: 'shared',
    priority_rank: i + 1,
    charge: (lead.lead_price || p.bid_amount || 0) * 0.5, // shared = 50% of exclusive
  }));
}
```

---

## Delivery System

### Email Delivery (Phase 1)

```typescript
async function deliverLeadViaEmail(routing: LeadRouting, lead: Lead, provider: Provider) {
  const emailHtml = await renderLeadEmail({
    providerName: provider.company_name,
    leadName: `${lead.first_name} ${lead.last_name || ''}`,
    phone: lead.phone,
    email: lead.email,
    service: lead.serviceType.name,
    location: `${lead.city?.name}, ${lead.state?.abbreviation} ${lead.zip_code}`,
    urgency: lead.urgency,
    description: lead.description,
    propertyType: lead.property_type,
    dashboardUrl: `https://app.pestcontrol.com/leads/${lead.id}`,
  });

  await resend.emails.send({
    from: 'leads@pestcontrol.com',
    to: provider.email,
    subject: `New ${lead.serviceType.name} Lead - ${lead.city?.name}, ${lead.state?.abbreviation}`,
    html: emailHtml,
  });

  await db.update(leadRoutings)
    .set({ status: 'delivered', delivered_at: new Date() })
    .where(eq(leadRoutings.id, routing.id));
}
```

### SMS Delivery (Phase 2)

```typescript
async function deliverLeadViaSms(routing: LeadRouting, lead: Lead, provider: Provider) {
  const message = `New ${lead.serviceType.name} lead!\n` +
    `${lead.first_name} in ${lead.city?.name}, ${lead.state?.abbreviation}\n` +
    `Urgency: ${lead.urgency}\n` +
    `View: https://app.pestcontrol.com/leads/${lead.id}`;

  await twilioClient.messages.create({
    body: message,
    to: provider.phone,
    from: process.env.TWILIO_PHONE_NUMBER,
  });
}
```

### Webhook Delivery (Phase 3)

```typescript
async function deliverLeadViaWebhook(routing: LeadRouting, lead: Lead, provider: Provider) {
  const payload = {
    event: 'lead.new',
    lead_id: lead.id,
    timestamp: new Date().toISOString(),
    data: {
      contact: { name: lead.first_name, phone: lead.phone, email: lead.email },
      service: lead.serviceType.name,
      location: { zip: lead.zip_code, city: lead.city?.name, state: lead.state?.abbreviation },
      urgency: lead.urgency,
      description: lead.description,
      score: lead.score,
    },
    signature: generateHmacSignature(payload, provider.webhook_secret),
  };

  await fetch(provider.webhook_url, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'X-Signature': payload.signature,
    },
    body: JSON.stringify(payload),
  });
}
```

---

## BullMQ Job Configuration

```typescript
// Queue definitions
const leadRoutingQueue = new Queue('lead-routing', { connection: redis });
const leadDeliveryQueue = new Queue('lead-delivery', { connection: redis });
const leadFollowUpQueue = new Queue('lead-follow-up', { connection: redis });

// Job options
const routingJobOptions = {
  attempts: 3,
  backoff: { type: 'exponential', delay: 2000 },
  removeOnComplete: { count: 1000 },
  removeOnFail: { count: 5000 },
};

// Workers
const routingWorker = new Worker('lead-routing', async (job) => {
  const { leadId } = job.data;
  const lead = await db.query.leads.findFirst({ where: eq(leads.id, leadId) });

  // Score
  const score = scoreLead(buildScoreInput(lead));
  await db.update(leads).set({ score, status: 'scoring' }).where(eq(leads.id, leadId));

  // Match
  const matches = await findMatchingProviders(lead);
  const eligible = filterEligible(matches, lead);
  const ranked = rankProviders(eligible);
  const selected = selectProviders(ranked, lead);

  if (selected.length === 0) {
    await db.update(leads).set({ status: 'expired' }).where(eq(leads.id, leadId));
    await notifyAdminNoMatch(lead);
    return { status: 'no_match', leadId };
  }

  // Create routing records and enqueue delivery
  for (const provider of selected) {
    const routing = await db.insert(leadRoutings).values({
      lead_id: leadId,
      provider_id: provider.provider_id,
      is_exclusive: provider.routing_type === 'exclusive',
      priority_rank: provider.priority_rank,
      routing_reason: `${provider.territory_level} match, ${provider.routing_type}`,
      bid_amount: provider.bid_amount,
      charge_amount: provider.charge,
    }).returning();

    await leadDeliveryQueue.add('deliver', {
      routingId: routing[0].id,
      leadId,
      providerId: provider.provider_id,
      deliveryMethod: provider.notification_prefs?.sms ? 'sms' : 'email',
    }, routingJobOptions);
  }

  await db.update(leads).set({
    status: 'routing',
    routed_count: selected.length,
    is_exclusive: selected.length === 1 && selected[0].routing_type === 'exclusive',
  }).where(eq(leads.id, leadId));

  return { status: 'routed', leadId, providerCount: selected.length };
}, { connection: redis, concurrency: 10 });
```

---

## Routing Rules Engine (Phase 2)

For advanced routing, admins can define rules:

```typescript
interface RoutingRule {
  id: string;
  name: string;
  priority: number;        // lower = higher priority
  conditions: RoutingCondition[];
  action: RoutingAction;
  isActive: boolean;
}

interface RoutingCondition {
  field: 'state' | 'city' | 'zip' | 'service_type' | 'urgency' | 'score' | 'time_of_day';
  operator: 'eq' | 'neq' | 'in' | 'gt' | 'lt' | 'between';
  value: string | number | string[];
}

interface RoutingAction {
  type: 'assign_provider' | 'assign_pool' | 'skip' | 'manual_review' | 'modify_price';
  providerId?: string;
  poolId?: string;
  priceMultiplier?: number;
}

// Example rules:
const exampleRules: RoutingRule[] = [
  {
    id: 'rule-1',
    name: 'Emergency leads to premium providers only',
    priority: 1,
    conditions: [
      { field: 'urgency', operator: 'eq', value: 'emergency' },
    ],
    action: { type: 'assign_pool', poolId: 'premium-providers' },
    isActive: true,
  },
  {
    id: 'rule-2',
    name: 'Low-score leads to manual review',
    priority: 2,
    conditions: [
      { field: 'score', operator: 'lt', value: 25 },
    ],
    action: { type: 'manual_review' },
    isActive: true,
  },
  {
    id: 'rule-3',
    name: 'Peak season termite premium',
    priority: 3,
    conditions: [
      { field: 'service_type', operator: 'eq', value: 'termite-treatment' },
      { field: 'time_of_day', operator: 'between', value: [3, 9] }, // March-September
    ],
    action: { type: 'modify_price', priceMultiplier: 1.5 },
    isActive: true,
  },
];
```

---

## Monitoring & Alerting

| Metric | Alert Threshold | Action |
|--------|----------------|--------|
| Routing latency | > 30 seconds | Page engineering team |
| No-match rate | > 20% of leads in 1 hour | Notify admin, review coverage |
| Delivery failure rate | > 5% | Check email/SMS service status |
| Queue depth | > 100 pending jobs | Scale workers |
| Dead-letter queue size | > 10 | Admin review required |
| Provider daily cap hit | Provider hitting cap by noon | Suggest cap increase |

---

## Anti-Spam & Quality Controls

1. **Honeypot field** — Hidden form field that bots fill, humans don't
2. **Rate limiting** — Max 3 leads per IP per hour, max 5 per phone per day
3. **Phone validation** — Verify format, optionally verify via Twilio Lookup API
4. **Email validation** — Format check + MX record lookup
5. **Duplicate detection** — Same phone + ZIP + service within 24 hours = duplicate
6. **Bot scoring** — Time-to-fill (< 3 seconds = likely bot), mouse movement tracking
7. **reCAPTCHA v3** — Invisible challenge on suspicious submissions
