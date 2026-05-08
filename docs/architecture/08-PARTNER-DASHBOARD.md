# 8. Pest Partner Dashboard

## Overview

The partner dashboard is the pest professional's portal for receiving leads, managing their profile, defining service territories, tracking performance, and managing billing. Designed for simplicity — many providers are small businesses with limited technical sophistication.

**URL:** `https://app.pestcontrol.com/partner`

---

## Navigation Structure

```
Partner Dashboard
├── Home (lead feed)
├── Leads
│   ├── New Leads
│   ├── All Leads
│   └── Lead History
├── Profile
│   ├── Company Info
│   ├── Services Offered
│   └── Public Profile Preview
├── Territories
│   ├── My Territories
│   ├── Available Territories
│   └── Coverage Map
├── Performance
│   ├── Lead Metrics
│   ├── Conversion Tracking
│   └── Monthly Reports
├── Billing (Phase 2)
│   ├── Current Balance
│   ├── Invoices
│   ├── Payment Methods
│   └── Subscription Plan
├── Reviews
│   ├── My Reviews
│   └── Request Reviews
└── Settings
    ├── Notification Preferences
    ├── Lead Preferences
    ├── Team Members (Phase 2)
    └── API & Webhooks (Phase 3)
```

---

## Module Details

### 1. Home / Lead Feed

The primary screen. Shows a real-time feed of incoming leads with quick-action buttons.

```
┌─────────────────────────────────────────────────────────┐
│  🏠 Welcome back, ABC Pest Control                      │
│                                                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────┐ │
│  │ New       │  │ Won      │  │ Revenue  │  │ Rating │ │
│  │ 3 leads   │  │ 12 / mo  │  │ $4,200   │  │ 4.8    │ │
│  │ ↑ 2 today │  │ 67% rate │  │ this mo  │  │ 47 rev │ │
│  └──────────┘  └──────────┘  └──────────┘  └────────┘ │
│                                                         │
│  New Leads                                    View All → │
│  ┌─────────────────────────────────────────────────────┐│
│  │ ● ANT CONTROL · Denver, CO 80202 · 2 min ago       ││
│  │   John S. · "Ants in kitchen, moderate severity"    ││
│  │   Urgency: Soon · Score: 78                         ││
│  │   [View Details]  [Accept]  [Pass]                  ││
│  ├─────────────────────────────────────────────────────┤│
│  │ ● TERMITE TREATMENT · Aurora, CO 80012 · 1 hr ago  ││
│  │   Sarah M. · "Found mud tubes in basement"          ││
│  │   Urgency: Urgent · Score: 92                       ││
│  │   [View Details]  [Accept]  [Pass]                  ││
│  ├─────────────────────────────────────────────────────┤│
│  │ ● RODENT CONTROL · Lakewood, CO 80226 · 3 hrs ago  ││
│  │   Mike T. · "Hearing scratching in walls at night"  ││
│  │   Urgency: Soon · Score: 65                         ││
│  │   [View Details]  [Accept]  [Pass]                  ││
│  └─────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────┘
```

**Lead card actions:**
- **View Details** → Expands with full contact info, description, property details
- **Accept** → Marks lead as accepted, starts billing clock
- **Pass** → Declines lead (with reason), not charged
- **Dispute** → Flags lead as low quality (wrong number, spam, out of area)

### 2. Lead Management

**Lead Detail View:**
```
┌─────────────────────────────────────────────────┐
│ Lead: Ant Control                               │
│ Received: May 8, 2026 at 2:34 PM               │
│ Type: Exclusive                                 │
├─────────────────────────────────────────────────┤
│                                                 │
│ Contact Information                             │
│ ──────────────────                              │
│ Name:    John Smith                             │
│ Phone:   (303) 555-0100  [Call] [Copy]          │
│ Email:   john@example.com [Email] [Copy]        │
│ Address: Denver, CO 80202                       │
│                                                 │
│ Service Details                                 │
│ ──────────────────                              │
│ Service:     Ant Control                        │
│ Property:    Single Family Home                 │
│ Urgency:     Soon                               │
│ Description: "Seeing small black ants in        │
│              kitchen and bathroom. Started       │
│              about 2 weeks ago. Getting worse."  │
│                                                 │
│ Update Status                                   │
│ ──────────────────                              │
│ [○ Contacted] [○ Quoted] [○ Won] [○ Lost]       │
│                                                 │
│ Quote Amount: $________                         │
│ Notes: ________________________________         │
│                                                 │
│ [Save Update]     [Dispute Lead]                │
└─────────────────────────────────────────────────┘
```

**Outcome tracking workflow:**
1. Lead received → Provider sees in feed
2. Provider clicks "Accept" (or auto-accepted based on settings)
3. Provider contacts homeowner
4. Provider updates status: Contacted → Quoted ($amount) → Won/Lost
5. If Won: revenue tracked, included in performance metrics
6. If issue: Provider can dispute within 72 hours

### 3. Profile Management

**Company Info:**
- Company name, description, logo upload
- Contact info (phone, email, website)
- License number and state
- Insurance verification upload
- Years in business, employee count
- Operating hours

**Services Offered:**
- Checkboxes for all available service types
- Toggle active/inactive per service
- Custom pricing notes per service (not shown publicly in Phase 1)

**Public Profile Preview:**
- How the provider appears on listing pages
- Preview URL: `https://pestcontrol.com/pros/abc-pest-control`

### 4. Territory Management

**My Territories:**
- Table of claimed territories with status
- Map visualization of coverage area
- Territory type (ZIP, city, county, state) and exclusivity status
- Monthly cost per territory (Phase 2)
- Actions: expand, reduce, cancel

**Available Territories:**
- Browse available areas by state → county → city → ZIP
- See competition density (other providers in area)
- See lead volume (leads generated in area, past 30 days)
- Claim territory: select area + exclusive/shared + confirm

**Coverage Map:**
```typescript
// Interactive map using react-simple-maps or Mapbox
<CoverageMap
  territories={providerTerritories}
  highlights={{
    exclusive: '#22c55e',
    shared: '#3b82f6',
    available: '#e5e7eb',
  }}
  onRegionClick={(region) => showTerritoryDetails(region)}
/>
```

### 5. Performance Dashboard

**Lead Metrics:**
- Leads received (by period: week, month, quarter)
- Acceptance rate
- Response time (time from delivery to first status update)
- Conversion funnel: Received → Contacted → Quoted → Won

**Conversion Tracking:**
- Close rate (won / total leads)
- Average quote amount
- Average won amount
- Revenue by service type
- Revenue by territory

**Monthly Reports:**
- Downloadable PDF report
- Summary: leads received, won, revenue, ROI
- Comparison vs prior month
- Territory performance breakdown

```typescript
interface PartnerPerformanceMetrics {
  period: { start: Date; end: Date };
  leads: {
    received: number;
    accepted: number;
    contacted: number;
    quoted: number;
    won: number;
    lost: number;
    disputed: number;
  };
  revenue: {
    totalQuoted: number;
    totalWon: number;
    avgTicketSize: number;
  };
  rates: {
    acceptanceRate: number;     // accepted / received
    contactRate: number;        // contacted / accepted
    closeRate: number;          // won / quoted
    avgResponseTime: number;    // minutes from delivery to contact
  };
  costPerLead: number;
  roi: number;                  // (wonRevenue - leadCost) / leadCost
  byService: Array<{
    service: string;
    leads: number;
    won: number;
    revenue: number;
  }>;
  byTerritory: Array<{
    territory: string;
    leads: number;
    won: number;
    revenue: number;
  }>;
}
```

### 6. Billing (Phase 2)

**Current Balance:**
- Outstanding balance for delivered leads
- Payment due date
- Auto-pay status

**Invoices:**
- Monthly invoice list with download
- Line items: each lead with service, location, charge amount
- Disputed leads shown as pending credits

**Payment Methods:**
- Add/remove credit cards via Stripe Elements
- Set default payment method
- Auto-pay toggle

**Subscription Plan:**
- Current tier (Free, Basic, Professional, Enterprise)
- Feature comparison table
- Upgrade/downgrade flow

### 7. Settings

**Notification Preferences:**
```
Email Notifications
  ☑ New lead received
  ☑ Daily lead summary
  ☐ Weekly performance report
  ☐ Marketing updates

SMS Notifications (Phase 2)
  ☑ New lead received (urgent only)
  ☐ New lead received (all)

Lead Delivery
  ● Email only
  ○ Email + SMS
  ○ Email + Webhook (Phase 3)
```

**Lead Preferences:**
```
Max leads per day:     [10 ▾]
Max leads per month:   [200 ▾]
Pause leads:           [OFF]

Preferred urgency levels:
  ☑ Emergency
  ☑ Urgent
  ☑ Soon
  ☐ Routine

Auto-accept leads:     [OFF]
  (When ON, leads are immediately accepted without manual review)
```

---

## Onboarding Flow

New provider sign-up follows a guided wizard:

```
Step 1: Company Information
  • Company name, phone, email
  • License number + state
  • Website (optional)

Step 2: Services
  • Select services you offer (checkbox grid)
  • "Select All" option

Step 3: Service Area
  • Start typing city/ZIP to define territory
  • Map visualization of selected area
  • Recommended: start with your core ZIP codes

Step 4: Profile
  • Company description (textarea)
  • Logo upload
  • Operating hours

Step 5: Confirmation
  • Review summary
  • Terms of service acceptance
  • Account creation (email + password)
  • "Your account is pending approval" confirmation
```

---

## Mobile Responsiveness

The partner dashboard must work well on mobile — providers are often in the field:

- **Lead feed:** Single-column card layout, large tap targets
- **Lead actions:** Full-width buttons, one-tap to call/email
- **Notifications:** Push notifications (Phase 2, via PWA or native app)
- **Quick status updates:** Swipe or one-tap status changes
- **Territory map:** Pinch-to-zoom, tap to select regions

---

## Real-Time Updates (Phase 2)

```typescript
// WebSocket connection for live lead notifications
const socket = useWebSocket('wss://api.pestcontrol.com/ws/leads', {
  onMessage: (event) => {
    const data = JSON.parse(event.data);
    if (data.type === 'new_lead') {
      addToLeadFeed(data.lead);
      showNotification(`New ${data.lead.service} lead in ${data.lead.city}`);
      playSound('notification');
    }
  },
});
```
