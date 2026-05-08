# 3. Database Schema Design

## Design Principles

1. **Geography is the backbone.** Every lead, provider, page, and routing decision ties back to a geographic entity.
2. **Normalize reference data, denormalize read paths.** Geo hierarchies are normalized; materialized views power page rendering.
3. **Partition hot tables.** Leads and analytics are append-heavy and query by date range — partition by month.
4. **JSONB for flexibility.** Metadata fields use JSONB to avoid schema migrations for non-critical attributes.
5. **Soft deletes everywhere.** No hard deletes on business entities — `deleted_at` timestamp for audit trail.
6. **Timestamps on everything.** `created_at`, `updated_at` on every table, managed by Drizzle hooks.

---

## Entity Relationship Overview

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│    states    │────►│   counties   │────►│    cities    │
│              │     │              │     │              │
│ id           │     │ id           │     │ id           │
│ name         │     │ name         │     │ name         │
│ abbreviation │     │ fips_code    │     │ population   │
│ slug         │     │ state_id     │     │ county_id    │
│ population   │     │ slug         │     │ state_id     │
└──────────────┘     │ population   │     │ slug         │
                     └──────────────┘     │ latitude     │
                                          │ longitude    │
                                          └──────┬───────┘
                                                 │
                                          ┌──────▼───────┐
                                          │  zip_codes   │
                                          │              │
                                          │ code         │
                                          │ city_id      │
                                          │ county_id    │
                                          │ state_id     │
                                          │ latitude     │
                                          │ longitude    │
                                          │ population   │
                                          └──────────────┘

┌──────────────┐     ┌──────────────────┐     ┌──────────────┐
│   providers  │────►│ provider_terri-  │◄────│  territories │
│              │     │ tories           │     │              │
│ id           │     │                  │     │ id           │
│ company_name │     │ provider_id      │     │ zip_code     │
│ email        │     │ territory_id     │     │ city_id      │
│ phone        │     │ is_exclusive     │     │ county_id    │
│ slug         │     │ bid_amount       │     │ state_id     │
│ status       │     │ status           │     │ level        │
│ subscription │     └──────────────────┘     └──────────────┘
│ rating       │
└──────┬───────┘     ┌──────────────────┐
       │             │ provider_services│
       └────────────►│                  │
                     │ provider_id      │
                     │ service_type_id  │
                     │ is_active        │
                     └──────────────────┘

┌──────────────┐     ┌──────────────────┐     ┌──────────────┐
│    leads     │────►│  lead_routings   │────►│  lead_       │
│              │     │                  │     │  outcomes    │
│ id           │     │ id               │     │              │
│ name         │     │ lead_id          │     │ routing_id   │
│ email        │     │ provider_id      │     │ status       │
│ phone        │     │ status           │     │ quoted_amount│
│ zip_code     │     │ delivery_method  │     │ won          │
│ service_type │     │ delivered_at     │     │ revenue      │
│ urgency      │     │ routing_reason   │     │ feedback     │
│ score        │     └──────────────────┘     └──────────────┘
│ source_url   │
│ source_page  │
└──────────────┘
```

---

## Complete Table Definitions

### Geographic Tables

```sql
-- =============================================================
-- STATES
-- =============================================================
CREATE TABLE states (
    id              SERIAL PRIMARY KEY,
    name            VARCHAR(100) NOT NULL UNIQUE,
    abbreviation    CHAR(2) NOT NULL UNIQUE,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    population      INTEGER,
    area_sq_miles   NUMERIC(10, 2),
    timezone        VARCHAR(50),
    meta            JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_states_slug ON states(slug);
CREATE INDEX idx_states_abbreviation ON states(abbreviation);

-- =============================================================
-- COUNTIES
-- =============================================================
CREATE TABLE counties (
    id              SERIAL PRIMARY KEY,
    name            VARCHAR(200) NOT NULL,
    fips_code       CHAR(5) NOT NULL UNIQUE,
    state_id        INTEGER NOT NULL REFERENCES states(id),
    slug            VARCHAR(200) NOT NULL,
    population      INTEGER,
    area_sq_miles   NUMERIC(10, 2),
    meta            JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(state_id, slug)
);

CREATE INDEX idx_counties_state_id ON counties(state_id);
CREATE INDEX idx_counties_slug ON counties(slug);
CREATE INDEX idx_counties_fips ON counties(fips_code);

-- =============================================================
-- CITIES
-- =============================================================
CREATE TABLE cities (
    id              SERIAL PRIMARY KEY,
    name            VARCHAR(200) NOT NULL,
    county_id       INTEGER NOT NULL REFERENCES counties(id),
    state_id        INTEGER NOT NULL REFERENCES states(id),
    slug            VARCHAR(200) NOT NULL,
    population      INTEGER,
    latitude        NUMERIC(9, 6),
    longitude       NUMERIC(9, 6),
    timezone        VARCHAR(50),
    is_major        BOOLEAN DEFAULT FALSE,
    meta            JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(state_id, slug)
);

CREATE INDEX idx_cities_state_id ON cities(state_id);
CREATE INDEX idx_cities_county_id ON cities(county_id);
CREATE INDEX idx_cities_slug ON cities(slug);
CREATE INDEX idx_cities_population ON cities(population DESC);
CREATE INDEX idx_cities_coordinates ON cities(latitude, longitude);

-- =============================================================
-- ZIP CODES
-- =============================================================
CREATE TABLE zip_codes (
    code            CHAR(5) PRIMARY KEY,
    city_id         INTEGER REFERENCES cities(id),
    county_id       INTEGER REFERENCES counties(id),
    state_id        INTEGER NOT NULL REFERENCES states(id),
    latitude        NUMERIC(9, 6) NOT NULL,
    longitude       NUMERIC(9, 6) NOT NULL,
    population      INTEGER,
    median_income   INTEGER,
    housing_units   INTEGER,
    area_sq_miles   NUMERIC(10, 2),
    meta            JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_zip_codes_city_id ON zip_codes(city_id);
CREATE INDEX idx_zip_codes_county_id ON zip_codes(county_id);
CREATE INDEX idx_zip_codes_state_id ON zip_codes(state_id);
CREATE INDEX idx_zip_codes_coordinates ON zip_codes(latitude, longitude);
```

### Service Type Tables

```sql
-- =============================================================
-- SERVICE CATEGORIES
-- =============================================================
CREATE TABLE service_categories (
    id              SERIAL PRIMARY KEY,
    name            VARCHAR(100) NOT NULL UNIQUE,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    description     TEXT,
    icon            VARCHAR(50),
    display_order   INTEGER NOT NULL DEFAULT 0,
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    meta            JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- =============================================================
-- SERVICE TYPES
-- =============================================================
CREATE TABLE service_types (
    id              SERIAL PRIMARY KEY,
    category_id     INTEGER NOT NULL REFERENCES service_categories(id),
    name            VARCHAR(150) NOT NULL,
    slug            VARCHAR(150) NOT NULL UNIQUE,
    description     TEXT,
    icon            VARCHAR(50),
    avg_cost_low    NUMERIC(8, 2),
    avg_cost_high   NUMERIC(8, 2),
    lead_price_exclusive  NUMERIC(8, 2) NOT NULL DEFAULT 40.00,
    lead_price_shared     NUMERIC(8, 2) NOT NULL DEFAULT 20.00,
    seasonality     JSONB,               -- { "peak_months": [5,6,7,8], "low_months": [12,1,2] }
    seo_title       VARCHAR(200),
    seo_description VARCHAR(500),
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    display_order   INTEGER NOT NULL DEFAULT 0,
    meta            JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_service_types_category ON service_types(category_id);
CREATE INDEX idx_service_types_slug ON service_types(slug);
CREATE INDEX idx_service_types_active ON service_types(is_active) WHERE is_active = TRUE;
```

### Provider Tables

```sql
-- =============================================================
-- PROVIDERS (Pest Control Companies)
-- =============================================================
CREATE TYPE provider_status AS ENUM ('pending', 'active', 'suspended', 'churned');
CREATE TYPE subscription_tier AS ENUM ('free', 'basic', 'professional', 'enterprise');

CREATE TABLE providers (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_name        VARCHAR(300) NOT NULL,
    slug                VARCHAR(300) NOT NULL UNIQUE,
    contact_first_name  VARCHAR(100) NOT NULL,
    contact_last_name   VARCHAR(100) NOT NULL,
    email               VARCHAR(320) NOT NULL UNIQUE,
    phone               VARCHAR(20) NOT NULL,
    website             VARCHAR(500),
    logo_url            VARCHAR(500),
    description         TEXT,
    license_number      VARCHAR(100),
    license_state       CHAR(2),
    insurance_verified  BOOLEAN DEFAULT FALSE,
    years_in_business   INTEGER,
    employee_count      INTEGER,
    status              provider_status NOT NULL DEFAULT 'pending',
    subscription_tier   subscription_tier NOT NULL DEFAULT 'free',
    stripe_customer_id  VARCHAR(100),
    avg_rating          NUMERIC(3, 2) DEFAULT 0.00,
    review_count        INTEGER DEFAULT 0,
    max_leads_per_day   INTEGER DEFAULT 10,
    max_leads_per_month INTEGER DEFAULT 200,
    leads_paused        BOOLEAN DEFAULT FALSE,
    notification_prefs  JSONB DEFAULT '{"email": true, "sms": false, "webhook": false}',
    operating_hours     JSONB,            -- { "mon": { "open": "08:00", "close": "18:00" }, ... }
    meta                JSONB DEFAULT '{}',
    verified_at         TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at          TIMESTAMPTZ
);

CREATE INDEX idx_providers_status ON providers(status);
CREATE INDEX idx_providers_slug ON providers(slug);
CREATE INDEX idx_providers_email ON providers(email);
CREATE INDEX idx_providers_subscription ON providers(subscription_tier);
CREATE INDEX idx_providers_deleted ON providers(deleted_at) WHERE deleted_at IS NULL;

-- =============================================================
-- PROVIDER SERVICES (which services a provider offers)
-- =============================================================
CREATE TABLE provider_services (
    id              SERIAL PRIMARY KEY,
    provider_id     UUID NOT NULL REFERENCES providers(id),
    service_type_id INTEGER NOT NULL REFERENCES service_types(id),
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    custom_price    JSONB,               -- optional override of default pricing
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(provider_id, service_type_id)
);

CREATE INDEX idx_provider_services_provider ON provider_services(provider_id);
CREATE INDEX idx_provider_services_service ON provider_services(service_type_id);

-- =============================================================
-- TERRITORIES (geographic coverage for providers)
-- =============================================================
CREATE TYPE territory_level AS ENUM ('zip', 'city', 'county', 'state');
CREATE TYPE territory_status AS ENUM ('pending', 'active', 'expired', 'cancelled');

CREATE TABLE territories (
    id              SERIAL PRIMARY KEY,
    provider_id     UUID NOT NULL REFERENCES providers(id),
    level           territory_level NOT NULL,
    zip_code        CHAR(5) REFERENCES zip_codes(code),
    city_id         INTEGER REFERENCES cities(id),
    county_id       INTEGER REFERENCES counties(id),
    state_id        INTEGER REFERENCES states(id),
    is_exclusive    BOOLEAN NOT NULL DEFAULT FALSE,
    bid_amount      NUMERIC(8, 2),       -- per-lead bid for competitive routing
    status          territory_status NOT NULL DEFAULT 'pending',
    starts_at       TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ,
    meta            JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    -- Ensure the correct geo field is set for the level
    CONSTRAINT territory_geo_check CHECK (
        (level = 'zip' AND zip_code IS NOT NULL) OR
        (level = 'city' AND city_id IS NOT NULL) OR
        (level = 'county' AND county_id IS NOT NULL) OR
        (level = 'state' AND state_id IS NOT NULL)
    )
);

CREATE INDEX idx_territories_provider ON territories(provider_id);
CREATE INDEX idx_territories_zip ON territories(zip_code) WHERE zip_code IS NOT NULL;
CREATE INDEX idx_territories_city ON territories(city_id) WHERE city_id IS NOT NULL;
CREATE INDEX idx_territories_county ON territories(county_id) WHERE county_id IS NOT NULL;
CREATE INDEX idx_territories_state ON territories(state_id) WHERE state_id IS NOT NULL;
CREATE INDEX idx_territories_status ON territories(status) WHERE status = 'active';
CREATE INDEX idx_territories_exclusive ON territories(is_exclusive) WHERE is_exclusive = TRUE;

-- =============================================================
-- PROVIDER REVIEWS
-- =============================================================
CREATE TABLE provider_reviews (
    id              SERIAL PRIMARY KEY,
    provider_id     UUID NOT NULL REFERENCES providers(id),
    lead_id         UUID REFERENCES leads(id),
    author_name     VARCHAR(100),
    rating          SMALLINT NOT NULL CHECK (rating >= 1 AND rating <= 5),
    title           VARCHAR(200),
    body            TEXT,
    is_verified     BOOLEAN DEFAULT FALSE,
    is_published    BOOLEAN DEFAULT FALSE,
    meta            JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at      TIMESTAMPTZ
);

CREATE INDEX idx_provider_reviews_provider ON provider_reviews(provider_id);
CREATE INDEX idx_provider_reviews_published ON provider_reviews(is_published) WHERE is_published = TRUE;
```

### Lead Tables

```sql
-- =============================================================
-- LEADS
-- =============================================================
CREATE TYPE lead_status AS ENUM (
    'new', 'scoring', 'routing', 'delivered', 'accepted',
    'contacted', 'quoted', 'won', 'lost', 'disputed', 'refunded', 'expired'
);
CREATE TYPE urgency_level AS ENUM ('routine', 'soon', 'urgent', 'emergency');
CREATE TYPE property_type AS ENUM ('house', 'apartment', 'condo', 'townhouse', 'commercial', 'other');
CREATE TYPE lead_source AS ENUM ('organic', 'direct', 'referral', 'paid', 'social', 'email');

CREATE TABLE leads (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    idempotency_key     VARCHAR(64) UNIQUE,

    -- Contact info
    first_name          VARCHAR(100) NOT NULL,
    last_name           VARCHAR(100),
    email               VARCHAR(320) NOT NULL,
    phone               VARCHAR(20) NOT NULL,

    -- Location
    zip_code            CHAR(5) NOT NULL REFERENCES zip_codes(code),
    city_id             INTEGER REFERENCES cities(id),
    county_id           INTEGER REFERENCES counties(id),
    state_id            INTEGER REFERENCES states(id),
    address             VARCHAR(500),

    -- Service details
    service_type_id     INTEGER NOT NULL REFERENCES service_types(id),
    property_type       property_type DEFAULT 'house',
    urgency             urgency_level NOT NULL DEFAULT 'routine',
    description         TEXT,
    pest_details        JSONB,            -- { "location": "kitchen", "duration": "2 weeks", "severity": "moderate" }

    -- Scoring & routing
    score               SMALLINT DEFAULT 0 CHECK (score >= 0 AND score <= 100),
    status              lead_status NOT NULL DEFAULT 'new',
    is_exclusive        BOOLEAN DEFAULT FALSE,
    routed_count        SMALLINT DEFAULT 0,

    -- Attribution
    source              lead_source DEFAULT 'organic',
    source_url          VARCHAR(2000),
    source_page_type    VARCHAR(50),      -- 'city_page', 'zip_page', 'service_city_page', etc.
    utm_source          VARCHAR(200),
    utm_medium          VARCHAR(200),
    utm_campaign        VARCHAR(200),
    referrer            VARCHAR(2000),
    user_agent          VARCHAR(1000),
    ip_address          INET,
    session_id          VARCHAR(64),

    -- Pricing
    lead_price          NUMERIC(8, 2),
    revenue             NUMERIC(8, 2) DEFAULT 0.00,

    meta                JSONB DEFAULT '{}',
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
) PARTITION BY RANGE (created_at);

-- Create monthly partitions (automated via cron or migration)
CREATE TABLE leads_2026_01 PARTITION OF leads
    FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
CREATE TABLE leads_2026_02 PARTITION OF leads
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');
-- ... continue for each month, automated via function

CREATE INDEX idx_leads_status ON leads(status);
CREATE INDEX idx_leads_zip ON leads(zip_code);
CREATE INDEX idx_leads_service ON leads(service_type_id);
CREATE INDEX idx_leads_created ON leads(created_at DESC);
CREATE INDEX idx_leads_source_page ON leads(source_page_type);
CREATE INDEX idx_leads_score ON leads(score DESC);

-- =============================================================
-- LEAD ROUTINGS (junction: which providers received which leads)
-- =============================================================
CREATE TYPE routing_status AS ENUM ('pending', 'delivered', 'accepted', 'rejected', 'expired', 'failed');
CREATE TYPE delivery_method AS ENUM ('email', 'sms', 'webhook', 'dashboard', 'phone');

CREATE TABLE lead_routings (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    lead_id             UUID NOT NULL REFERENCES leads(id),
    provider_id         UUID NOT NULL REFERENCES providers(id),
    status              routing_status NOT NULL DEFAULT 'pending',
    delivery_method     delivery_method NOT NULL DEFAULT 'email',
    is_exclusive        BOOLEAN NOT NULL DEFAULT FALSE,
    priority_rank       SMALLINT NOT NULL DEFAULT 1,
    routing_reason      TEXT,             -- "Exact ZIP match, exclusive territory"
    bid_amount          NUMERIC(8, 2),
    charge_amount       NUMERIC(8, 2),
    delivered_at        TIMESTAMPTZ,
    accepted_at         TIMESTAMPTZ,
    responded_at        TIMESTAMPTZ,
    meta                JSONB DEFAULT '{}',
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(lead_id, provider_id)
);

CREATE INDEX idx_lead_routings_lead ON lead_routings(lead_id);
CREATE INDEX idx_lead_routings_provider ON lead_routings(provider_id);
CREATE INDEX idx_lead_routings_status ON lead_routings(status);
CREATE INDEX idx_lead_routings_delivered ON lead_routings(delivered_at DESC);

-- =============================================================
-- LEAD OUTCOMES (provider-reported results)
-- =============================================================
CREATE TYPE outcome_status AS ENUM (
    'not_contacted', 'contacted', 'no_answer', 'quoted',
    'won', 'lost', 'cancelled', 'invalid'
);

CREATE TABLE lead_outcomes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    routing_id      UUID NOT NULL UNIQUE REFERENCES lead_routings(id),
    lead_id         UUID NOT NULL REFERENCES leads(id),
    provider_id     UUID NOT NULL REFERENCES providers(id),
    status          outcome_status NOT NULL DEFAULT 'not_contacted',
    quoted_amount   NUMERIC(10, 2),
    won_amount      NUMERIC(10, 2),
    feedback        TEXT,
    is_disputed     BOOLEAN DEFAULT FALSE,
    dispute_reason  TEXT,
    dispute_resolved_at TIMESTAMPTZ,
    meta            JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_lead_outcomes_lead ON lead_outcomes(lead_id);
CREATE INDEX idx_lead_outcomes_provider ON lead_outcomes(provider_id);
CREATE INDEX idx_lead_outcomes_status ON lead_outcomes(status);
```

### Content & SEO Tables

```sql
-- =============================================================
-- PAGE CONTENT (generated/managed content for SEO pages)
-- =============================================================
CREATE TYPE page_type AS ENUM (
    'state', 'county', 'city', 'zip',
    'service', 'service_state', 'service_city', 'service_zip',
    'blog', 'guide', 'comparison', 'hub'
);
CREATE TYPE content_status AS ENUM ('draft', 'published', 'archived');

CREATE TABLE page_contents (
    id              SERIAL PRIMARY KEY,
    page_type       page_type NOT NULL,

    -- Geographic reference (nullable depending on page_type)
    state_id        INTEGER REFERENCES states(id),
    county_id       INTEGER REFERENCES counties(id),
    city_id         INTEGER REFERENCES cities(id),
    zip_code        CHAR(5) REFERENCES zip_codes(code),
    service_type_id INTEGER REFERENCES service_types(id),

    -- URL
    url_path        VARCHAR(500) NOT NULL UNIQUE,
    canonical_url   VARCHAR(500),

    -- SEO fields
    title           VARCHAR(200) NOT NULL,
    meta_description VARCHAR(500),
    h1              VARCHAR(200),
    og_title        VARCHAR(200),
    og_description  VARCHAR(500),
    og_image        VARCHAR(500),

    -- Content sections (JSONB for flexible template rendering)
    content_sections JSONB NOT NULL DEFAULT '{}',
    /*
    Example structure:
    {
        "hero": { "heading": "...", "subheading": "...", "cta_text": "..." },
        "intro": { "body": "..." },
        "services_grid": { "items": [...] },
        "local_stats": { "population": ..., "avg_cost": ..., "providers_count": ... },
        "faq": [{ "question": "...", "answer": "..." }],
        "testimonials": [{ "name": "...", "text": "...", "rating": 5 }],
        "cost_table": { "rows": [...] },
        "seasonal_tips": { "body": "..." }
    }
    */

    -- Structured data
    schema_markup   JSONB,               -- JSON-LD structured data

    -- Management
    status          content_status NOT NULL DEFAULT 'draft',
    is_ai_generated BOOLEAN DEFAULT FALSE,
    ai_model        VARCHAR(50),
    reviewed_by     UUID REFERENCES users(id),
    reviewed_at     TIMESTAMPTZ,
    published_at    TIMESTAMPTZ,
    word_count      INTEGER DEFAULT 0,

    meta            JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_page_contents_url ON page_contents(url_path);
CREATE INDEX idx_page_contents_type ON page_contents(page_type);
CREATE INDEX idx_page_contents_status ON page_contents(status) WHERE status = 'published';
CREATE INDEX idx_page_contents_state ON page_contents(state_id) WHERE state_id IS NOT NULL;
CREATE INDEX idx_page_contents_city ON page_contents(city_id) WHERE city_id IS NOT NULL;
CREATE INDEX idx_page_contents_service ON page_contents(service_type_id) WHERE service_type_id IS NOT NULL;

-- =============================================================
-- BLOG POSTS
-- =============================================================
CREATE TABLE blog_posts (
    id              SERIAL PRIMARY KEY,
    slug            VARCHAR(300) NOT NULL UNIQUE,
    title           VARCHAR(300) NOT NULL,
    excerpt         VARCHAR(500),
    body            TEXT NOT NULL,
    author_id       UUID REFERENCES users(id),
    featured_image  VARCHAR(500),
    category        VARCHAR(100),
    tags            TEXT[],
    status          content_status NOT NULL DEFAULT 'draft',
    seo_title       VARCHAR(200),
    seo_description VARCHAR(500),
    schema_markup   JSONB,
    published_at    TIMESTAMPTZ,
    meta            JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at      TIMESTAMPTZ
);

CREATE INDEX idx_blog_posts_slug ON blog_posts(slug);
CREATE INDEX idx_blog_posts_status ON blog_posts(status) WHERE status = 'published';
CREATE INDEX idx_blog_posts_category ON blog_posts(category);
CREATE INDEX idx_blog_posts_tags ON blog_posts USING GIN(tags);

-- =============================================================
-- INTERNAL LINKS (managed link graph for SEO)
-- =============================================================
CREATE TABLE internal_links (
    id              SERIAL PRIMARY KEY,
    source_url      VARCHAR(500) NOT NULL,
    target_url      VARCHAR(500) NOT NULL,
    anchor_text     VARCHAR(200) NOT NULL,
    link_type       VARCHAR(50) NOT NULL,  -- 'breadcrumb', 'related', 'parent', 'child', 'sidebar', 'footer'
    position        VARCHAR(50),           -- 'content', 'sidebar', 'footer', 'nav'
    priority        SMALLINT DEFAULT 0,
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(source_url, target_url, link_type)
);

CREATE INDEX idx_internal_links_source ON internal_links(source_url);
CREATE INDEX idx_internal_links_target ON internal_links(target_url);
CREATE INDEX idx_internal_links_type ON internal_links(link_type);
```

### User & Auth Tables

```sql
-- =============================================================
-- USERS (admin and internal users)
-- =============================================================
CREATE TYPE user_role AS ENUM ('admin', 'editor', 'viewer', 'partner');

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(320) NOT NULL UNIQUE,
    password_hash   VARCHAR(255),
    first_name      VARCHAR(100),
    last_name       VARCHAR(100),
    role            user_role NOT NULL DEFAULT 'viewer',
    provider_id     UUID REFERENCES providers(id),  -- links partner users to provider
    avatar_url      VARCHAR(500),
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    last_login_at   TIMESTAMPTZ,
    meta            JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at      TIMESTAMPTZ
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role);
CREATE INDEX idx_users_provider ON users(provider_id) WHERE provider_id IS NOT NULL;
```

### Analytics Tables

```sql
-- =============================================================
-- PAGE ANALYTICS (aggregated daily stats per page)
-- =============================================================
CREATE TABLE page_analytics (
    id              BIGSERIAL,
    url_path        VARCHAR(500) NOT NULL,
    date            DATE NOT NULL,
    page_views      INTEGER DEFAULT 0,
    unique_visitors INTEGER DEFAULT 0,
    form_starts     INTEGER DEFAULT 0,
    form_completions INTEGER DEFAULT 0,
    bounce_rate     NUMERIC(5, 2),
    avg_time_on_page INTEGER,            -- seconds
    meta            JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (id, date)
) PARTITION BY RANGE (date);

CREATE INDEX idx_page_analytics_url ON page_analytics(url_path);
CREATE INDEX idx_page_analytics_date ON page_analytics(date DESC);

-- =============================================================
-- LEAD ANALYTICS (aggregated metrics)
-- =============================================================
CREATE TABLE lead_analytics (
    id              BIGSERIAL,
    date            DATE NOT NULL,
    state_id        INTEGER REFERENCES states(id),
    city_id         INTEGER REFERENCES cities(id),
    service_type_id INTEGER REFERENCES service_types(id),
    leads_captured  INTEGER DEFAULT 0,
    leads_routed    INTEGER DEFAULT 0,
    leads_accepted  INTEGER DEFAULT 0,
    leads_won       INTEGER DEFAULT 0,
    total_revenue   NUMERIC(10, 2) DEFAULT 0.00,
    avg_lead_score  NUMERIC(5, 2),
    meta            JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (id, date)
) PARTITION BY RANGE (date);
```

### Billing Tables (Phase 2)

```sql
-- =============================================================
-- INVOICES
-- =============================================================
CREATE TYPE invoice_status AS ENUM ('draft', 'pending', 'paid', 'overdue', 'cancelled', 'refunded');

CREATE TABLE invoices (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    provider_id     UUID NOT NULL REFERENCES providers(id),
    stripe_invoice_id VARCHAR(100),
    status          invoice_status NOT NULL DEFAULT 'draft',
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    subtotal        NUMERIC(10, 2) NOT NULL DEFAULT 0.00,
    tax             NUMERIC(10, 2) NOT NULL DEFAULT 0.00,
    total           NUMERIC(10, 2) NOT NULL DEFAULT 0.00,
    paid_at         TIMESTAMPTZ,
    due_at          TIMESTAMPTZ,
    line_items      JSONB NOT NULL DEFAULT '[]',
    meta            JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_invoices_provider ON invoices(provider_id);
CREATE INDEX idx_invoices_status ON invoices(status);
CREATE INDEX idx_invoices_period ON invoices(period_start, period_end);
```

---

## Materialized Views

```sql
-- Denormalized view for rendering location pages efficiently
CREATE MATERIALIZED VIEW mv_location_page_data AS
SELECT
    c.id AS city_id,
    c.name AS city_name,
    c.slug AS city_slug,
    c.population AS city_population,
    c.latitude,
    c.longitude,
    co.id AS county_id,
    co.name AS county_name,
    co.slug AS county_slug,
    s.id AS state_id,
    s.name AS state_name,
    s.abbreviation AS state_abbr,
    s.slug AS state_slug,
    (SELECT COUNT(*) FROM providers p
     JOIN territories t ON t.provider_id = p.id
     WHERE t.city_id = c.id AND t.status = 'active' AND p.status = 'active'
    ) AS active_providers,
    (SELECT COUNT(*) FROM leads l WHERE l.city_id = c.id
     AND l.created_at > NOW() - INTERVAL '30 days'
    ) AS recent_leads,
    (SELECT AVG(l.score) FROM leads l WHERE l.city_id = c.id
     AND l.created_at > NOW() - INTERVAL '30 days'
    ) AS avg_lead_score
FROM cities c
JOIN counties co ON c.county_id = co.id
JOIN states s ON c.state_id = s.id;

CREATE UNIQUE INDEX idx_mv_location_city ON mv_location_page_data(city_id);

-- Refresh via cron job every hour
-- REFRESH MATERIALIZED VIEW CONCURRENTLY mv_location_page_data;

-- Provider coverage summary for routing lookups
CREATE MATERIALIZED VIEW mv_provider_coverage AS
SELECT
    p.id AS provider_id,
    p.company_name,
    p.status AS provider_status,
    p.subscription_tier,
    p.avg_rating,
    t.level AS territory_level,
    t.zip_code,
    t.city_id,
    t.county_id,
    t.state_id,
    t.is_exclusive,
    t.bid_amount,
    array_agg(DISTINCT ps.service_type_id) AS service_type_ids
FROM providers p
JOIN territories t ON t.provider_id = p.id AND t.status = 'active'
JOIN provider_services ps ON ps.provider_id = p.id AND ps.is_active = TRUE
WHERE p.status = 'active' AND p.deleted_at IS NULL
GROUP BY p.id, p.company_name, p.status, p.subscription_tier, p.avg_rating,
         t.level, t.zip_code, t.city_id, t.county_id, t.state_id, t.is_exclusive, t.bid_amount;

CREATE INDEX idx_mv_coverage_zip ON mv_provider_coverage(zip_code) WHERE zip_code IS NOT NULL;
CREATE INDEX idx_mv_coverage_city ON mv_provider_coverage(city_id) WHERE city_id IS NOT NULL;
CREATE INDEX idx_mv_coverage_county ON mv_provider_coverage(county_id) WHERE county_id IS NOT NULL;
CREATE INDEX idx_mv_coverage_state ON mv_provider_coverage(state_id) WHERE state_id IS NOT NULL;
```

---

## Seed Data Volumes

| Table | Approximate Row Count | Source |
|-------|--------------------- |--------|
| states | 50 + DC + territories = ~56 | US Census Bureau |
| counties | ~3,143 | US Census FIPS codes |
| cities | ~30,000 (incorporated places) | Census places/USPS |
| zip_codes | ~41,700 | USPS ZIP code database |
| service_categories | ~5 | Manual (insects, rodents, wildlife, general, specialty) |
| service_types | ~15-25 | Manual |
| page_contents | ~200,000+ | Generated (location × service combinations) |

---

## Migration Strategy

Migrations managed by Drizzle Kit:

```
drizzle/
├── migrations/
│   ├── 0000_initial_schema.sql
│   ├── 0001_seed_states.sql
│   ├── 0002_seed_counties.sql
│   ├── 0003_seed_cities.sql
│   ├── 0004_seed_zip_codes.sql
│   ├── 0005_seed_service_types.sql
│   ├── 0006_create_materialized_views.sql
│   └── 0007_partition_setup.sql
├── schema/
│   ├── geo.ts
│   ├── services.ts
│   ├── providers.ts
│   ├── leads.ts
│   ├── content.ts
│   ├── users.ts
│   ├── analytics.ts
│   └── billing.ts
└── seed/
    ├── geo-data/          -- CSV/JSON from Census Bureau
    ├── services.ts
    └── admin-user.ts
```

Geo data will be sourced from:
- **US Census Bureau** — States, counties, cities, population data
- **USPS ZIP Code Database** — ZIP codes with coordinates
- **Census TIGER/Line** — Geographic boundaries (future map features)
- **HUD USPS Crosswalk** — ZIP to county/city mappings
