# 7. Admin Dashboard

## Overview

The admin dashboard is the command center for platform operations. It provides full visibility into leads, providers, content, routing, revenue, and SEO performance. Only users with `role: 'admin'` or `role: 'editor'` can access it.

**URL:** `https://app.pestcontrol.com/admin`

---

## Navigation Structure

```
Admin Dashboard
├── Overview (home)
├── Leads
│   ├── All Leads
│   ├── Lead Queue (unrouted / manual review)
│   ├── Disputes
│   └── Lead Analytics
├── Providers
│   ├── All Providers
│   ├── Pending Approvals
│   ├── Territories Map
│   └── Provider Analytics
├── Content
│   ├── Page Manager
│   ├── Blog Posts
│   ├── Content Templates
│   ├── AI Content Queue (review AI-generated content)
│   └── FAQ Manager
├── SEO
│   ├── Index Coverage
│   ├── Sitemap Status
│   ├── Page Performance
│   ├── Internal Links
│   └── Crawl Health
├── Routing
│   ├── Routing Rules
│   ├── Routing Logs
│   ├── Queue Monitor
│   └── Delivery Status
├── Revenue (Phase 2)
│   ├── Revenue Dashboard
│   ├── Invoices
│   ├── Pricing Rules
│   └── Subscription Management
├── Analytics
│   ├── Traffic Overview
│   ├── Conversion Funnels
│   ├── Geographic Heatmap
│   └── Reports
├── Geography
│   ├── States
│   ├── Counties
│   ├── Cities
│   ├── ZIP Codes
│   └── Data Import
└── Settings
    ├── Users & Roles
    ├── Email Templates
    ├── Integrations
    ├── API Keys
    └── System Config
```

---

## Module Details

### 1. Overview Dashboard

The landing page after login. At-a-glance metrics with drill-down capability.

**Key metrics cards:**
- Leads today / this week / this month (with trend arrows)
- Revenue today / this week / this month
- Active providers
- Routing success rate
- Average lead score
- Top converting pages

**Charts:**
- Lead volume over time (line chart, 30/90/365 day views)
- Revenue over time (bar chart)
- Leads by service type (pie chart)
- Leads by state (choropleth map)
- Provider coverage gaps (states/cities with leads but no providers)

```typescript
// API: GET /api/admin/dashboard/overview
interface DashboardOverview {
  leads: {
    today: number;
    thisWeek: number;
    thisMonth: number;
    trend: number; // percentage change vs prior period
  };
  revenue: {
    today: number;
    thisWeek: number;
    thisMonth: number;
    trend: number;
  };
  activeProviders: number;
  routingSuccessRate: number;
  avgLeadScore: number;
  topPages: Array<{ url: string; leads: number; conversionRate: number }>;
  coverageGaps: Array<{ state: string; city: string; leadCount: number; providerCount: number }>;
}
```

### 2. Lead Management

**All Leads table:**
- Filterable by: status, date range, state, city, ZIP, service type, score tier, source
- Sortable by: date, score, status, service type
- Bulk actions: reassign, mark as spam, export CSV
- Inline lead detail expansion (contact info, routing history, outcomes)

**Lead Queue:**
- Leads with `status: 'new'` and score < 25 (manual review required)
- Leads with `status: 'expired'` (no provider match)
- One-click actions: approve and route, reject as spam, manually assign to provider

**Disputes:**
- Leads disputed by providers (wrong number, spam, out of area)
- Admin resolution workflow: investigate → approve refund / deny dispute
- Dispute rate tracking per provider

**Lead Detail View:**
```
┌─────────────────────────────────────────────────┐
│ Lead #abc-123                    Score: 78/100   │
│ Status: Delivered                                │
├─────────────────────────────────────────────────┤
│ Contact                                         │
│ Name: John Smith                                │
│ Phone: (303) 555-0100                           │
│ Email: john@example.com                         │
│                                                 │
│ Service                                         │
│ Type: Ant Control                               │
│ Property: Single Family Home                    │
│ Urgency: Soon                                   │
│ Description: "Seeing ants in kitchen and        │
│ bathroom. Small black ants, been going on       │
│ for about 2 weeks."                             │
│                                                 │
│ Location                                        │
│ ZIP: 80202 · Denver, Denver County, CO          │
│                                                 │
│ Attribution                                     │
│ Source: organic                                  │
│ Landing page: /colorado/denver/ant-control      │
│ Submitted: May 8, 2026 at 2:34 PM              │
├─────────────────────────────────────────────────┤
│ Routing History                                 │
│ ┌───────────────────────────────────────────┐   │
│ │ → ABC Pest Control (exclusive, ZIP match) │   │
│ │   Delivered via email at 2:34:03 PM       │   │
│ │   Accepted at 2:41 PM                     │   │
│ │   Outcome: Quoted $250, Won               │   │
│ │   Charged: $45.00                         │   │
│ └───────────────────────────────────────────┘   │
└─────────────────────────────────────────────────┘
```

### 3. Provider Management

**All Providers table:**
- Status filter (pending, active, suspended, churned)
- Subscription tier filter
- Territory coverage summary per provider
- Lead volume and performance metrics
- Quick actions: approve, suspend, edit, view leads

**Pending Approvals:**
- New provider signups requiring verification
- Checklist: license verified, insurance verified, contact confirmed
- Approve → sends welcome email and activates territories

**Territories Map:**
- Interactive US map showing territory coverage
- Color-coded by: exclusive vs shared, coverage density
- Click a region to see assigned providers
- Identify coverage gaps (areas with lead volume but no providers)

### 4. Content Management

**Page Manager:**
- Table of all page_contents records
- Filter by: page type, status, state, AI-generated
- Inline editing of title, meta description, content sections
- Preview button → opens page in new tab
- Bulk actions: publish, unpublish, regenerate content

**Content Templates:**
- Edit Handlebars templates for each page type section
- Template variables reference
- Preview with sample data
- Version history

**AI Content Queue:**
- AI-generated content waiting for human review
- Side-by-side: AI draft vs current content
- Approve / edit / reject workflow
- Quality score and flagged issues

### 5. SEO Management

**Index Coverage:**
- Pull data from Google Search Console API
- Pages indexed vs submitted vs excluded
- Index coverage issues and trends
- Crawl errors

**Page Performance:**
- Core Web Vitals per page type
- Top/bottom performing pages by traffic
- Conversion rate by page type and geography
- Keyword rankings (via Search Console)

**Internal Links:**
- Link graph visualization
- Orphan page detection
- Broken link detection
- Link equity distribution

### 6. Routing Management

**Routing Rules:**
- CRUD interface for routing rules
- Rule condition builder (visual, no-code)
- Rule priority ordering (drag-and-drop)
- Rule simulation: "test this lead against rules"

**Queue Monitor:**
- Real-time BullMQ dashboard
- Active / waiting / delayed / failed jobs
- Dead-letter queue with retry/discard actions
- Processing latency metrics

### 7. Geography Management

**Data Import:**
- Upload CSV/JSON of geo data (Census updates)
- Preview changes before applying
- Incremental update (add new cities, update populations)
- Trigger page regeneration for affected locations

---

## Admin UI Components

Built with shadcn/ui for consistency:

```typescript
// Reusable data table with filtering, sorting, pagination
<DataTable
  columns={leadColumns}
  data={leads}
  filters={[
    { key: 'status', label: 'Status', options: leadStatuses },
    { key: 'state', label: 'State', options: states },
    { key: 'service', label: 'Service', options: serviceTypes },
    { key: 'dateRange', label: 'Date', type: 'daterange' },
  ]}
  searchable
  exportable
  bulkActions={[
    { label: 'Mark as Spam', action: bulkMarkSpam },
    { label: 'Export CSV', action: bulkExport },
  ]}
/>

// Metric card
<MetricCard
  title="Leads Today"
  value={142}
  trend={+12.5}
  trendLabel="vs yesterday"
  icon={<Users />}
/>

// Chart wrapper
<ChartContainer title="Lead Volume" period="30d">
  <LineChart data={leadVolumeData} />
</ChartContainer>
```

---

## Access Control

```typescript
// Middleware for admin routes
export function adminMiddleware(request: NextRequest) {
  const session = await getSession(request);

  if (!session) {
    return redirect('/login');
  }

  if (!['admin', 'editor'].includes(session.user.role)) {
    return redirect('/unauthorized');
  }

  // Editors can't access: settings, user management, routing rules, billing
  if (session.user.role === 'editor') {
    const restrictedPaths = ['/admin/settings', '/admin/routing/rules', '/admin/revenue'];
    if (restrictedPaths.some(p => request.nextUrl.pathname.startsWith(p))) {
      return redirect('/admin?error=insufficient_permissions');
    }
  }
}
```

---

## Audit Trail

All admin actions are logged:

```typescript
interface AuditEntry {
  id: string;
  userId: string;
  action: string;           // 'lead.reassign', 'provider.approve', 'content.publish'
  entityType: string;        // 'lead', 'provider', 'page_content'
  entityId: string;
  changes: Record<string, { from: unknown; to: unknown }>;
  ipAddress: string;
  timestamp: Date;
}
```
