# 12. Security & Compliance

## Overview

The platform handles PII (names, phone numbers, email addresses, physical addresses) and processes financial transactions. Security is not optional — a breach destroys trust with both homeowners and providers.

---

## Data Classification

| Classification | Examples | Storage | Access |
|---------------|----------|---------|--------|
| **Public** | Page content, service types, city names | Postgres, CDN cache | Anyone |
| **Internal** | Analytics aggregates, provider counts | Postgres | Admin, system |
| **Confidential** | Lead contact info, provider emails | Postgres (encrypted columns) | Admin, assigned provider |
| **Restricted** | Passwords, API keys, payment tokens | Hashed/encrypted vault | System only |

---

## Authentication Security

### Password Policy
- Minimum 10 characters
- No maximum length (up to 128)
- Checked against Have I Been Pwned API (compromised password check)
- Hashed with bcrypt (cost factor 12) or Argon2id
- Never stored in plaintext, logs, or error messages

### Session Security
- JWT tokens with 24-hour expiry
- Refresh tokens with 30-day expiry (rotated on use)
- HttpOnly, Secure, SameSite=Strict cookies
- Session invalidation on password change

### Rate Limiting

```typescript
// Authentication rate limits
const authRateLimits = {
  login: { window: '15m', max: 5, blockDuration: '30m' },
  passwordReset: { window: '1h', max: 3 },
  signup: { window: '1h', max: 3, perIp: true },
  magicLink: { window: '15m', max: 3 },
};

// API rate limits
const apiRateLimits = {
  public: { window: '1m', max: 60 },
  authenticated: { window: '1m', max: 120 },
  admin: { window: '1m', max: 300 },
  leadSubmission: { window: '1h', max: 5, perIp: true },
};
```

---

## Data Protection

### Encryption at Rest
- Neon Postgres: AES-256 encryption at rest (managed by Neon)
- Upstash Redis: Encrypted at rest (managed by Upstash)
- Cloudflare R2: Encrypted at rest
- Sensitive columns (phone, email on leads) additionally encrypted at application level using AES-256-GCM

### Encryption in Transit
- TLS 1.3 enforced on all connections
- Cloudflare Full (Strict) SSL mode
- HSTS header with 1-year max-age, includeSubDomains, preload
- Database connections via TLS (Neon enforces this)

### Application-Level Encryption for PII

```typescript
import { createCipheriv, createDecipheriv, randomBytes } from 'crypto';

const ENCRYPTION_KEY = process.env.PII_ENCRYPTION_KEY; // 32 bytes, stored in env

function encryptPII(plaintext: string): string {
  const iv = randomBytes(16);
  const cipher = createCipheriv('aes-256-gcm', Buffer.from(ENCRYPTION_KEY, 'hex'), iv);
  let encrypted = cipher.update(plaintext, 'utf8', 'hex');
  encrypted += cipher.final('hex');
  const authTag = cipher.getAuthTag().toString('hex');
  return `${iv.toString('hex')}:${authTag}:${encrypted}`;
}

function decryptPII(ciphertext: string): string {
  const [ivHex, authTagHex, encrypted] = ciphertext.split(':');
  const decipher = createDecipheriv(
    'aes-256-gcm',
    Buffer.from(ENCRYPTION_KEY, 'hex'),
    Buffer.from(ivHex, 'hex')
  );
  decipher.setAuthTag(Buffer.from(authTagHex, 'hex'));
  let decrypted = decipher.update(encrypted, 'hex', 'utf8');
  decrypted += decipher.final('utf8');
  return decrypted;
}
```

---

## TCPA Compliance (Telephone Consumer Protection Act)

Lead generation involving phone numbers is heavily regulated in the US. Non-compliance carries penalties of $500-$1,500 per violation.

### Requirements

1. **Prior Express Written Consent** — Before calling or texting a lead, the provider must have consent
2. **Clear Disclosure** — The lead form must clearly state that submitting = consent to be contacted
3. **Opt-Out Mechanism** — Easy way to revoke consent
4. **Record Keeping** — Store consent proof for at least 5 years

### Implementation

```typescript
// Lead form must include TCPA consent language
const tcpaDisclosure = `By submitting this form, you consent to be contacted by 
up to 3 pest control professionals at the phone number provided, including by 
automated means (autodialer, pre-recorded messages, text messages). 
Consent is not a condition of purchase. Message and data rates may apply. 
You can opt out at any time by replying STOP.`;

// Store consent with every lead
interface LeadConsent {
  leadId: string;
  consentText: string;        // exact text shown to user
  consentTimestamp: Date;
  ipAddress: string;
  userAgent: string;
  pageUrl: string;            // which page they submitted from
  formVersion: string;        // version of the form/consent language
}
```

### Lead form compliance checklist:
- [ ] TCPA disclosure visible near submit button (not hidden in Terms)
- [ ] Checkbox for consent (not pre-checked)
- [ ] Link to full Terms of Service and Privacy Policy
- [ ] Consent record stored with lead
- [ ] SMS opt-out handling (STOP keyword)
- [ ] Do Not Call list checking (Phase 2)

---

## CAN-SPAM Compliance

For email communications to leads and providers:

- **From address** must be legitimate and monitored
- **Subject line** must not be deceptive
- **Unsubscribe** link in every marketing email
- **Physical address** of the business in every email
- **Honor opt-outs** within 10 business days
- **Transactional emails** (lead notifications) are exempt but should still include unsubscribe

---

## Privacy Policy Requirements

The privacy policy must disclose:

1. What PII is collected (name, phone, email, address, IP)
2. How PII is used (connecting with service providers)
3. Who PII is shared with (matched pest control providers)
4. How PII is stored and protected
5. User rights (access, correction, deletion)
6. Cookie usage and tracking
7. Third-party services used (analytics, email, payment processing)
8. Contact information for privacy inquiries
9. State-specific disclosures (CCPA for California residents)

---

## CCPA Compliance (California Consumer Privacy Act)

If serving California residents (we are — it's the most populous state):

1. **Right to Know** — Users can request what PII we have
2. **Right to Delete** — Users can request deletion of their PII
3. **Right to Opt-Out** — "Do Not Sell My Personal Information" link
4. **Non-Discrimination** — Cannot penalize users for exercising rights

### Implementation

```typescript
// Privacy request endpoint
// POST /api/privacy/request
interface PrivacyRequest {
  type: 'access' | 'delete' | 'opt-out';
  email: string;
  verification: string;  // verification code sent to email
}

// Automated handling:
// - 'access': Export all data associated with email → send as encrypted download
// - 'delete': Soft-delete all PII, anonymize lead records, retain analytics
// - 'opt-out': Set do_not_sell flag on all records

// Footer link required: "Do Not Sell My Personal Information"
```

---

## Application Security

### Input Validation

```typescript
// All user inputs validated with Zod schemas
import { z } from 'zod';

const leadFormSchema = z.object({
  firstName: z.string().min(1).max(100).trim(),
  lastName: z.string().max(100).trim().optional(),
  email: z.string().email().max(320).toLowerCase(),
  phone: z.string().regex(/^\+?1?\d{10,11}$/, 'Invalid phone number'),
  zipCode: z.string().regex(/^\d{5}$/, 'Invalid ZIP code'),
  serviceTypeId: z.number().int().positive(),
  propertyType: z.enum(['house', 'apartment', 'condo', 'townhouse', 'commercial', 'other']),
  urgency: z.enum(['routine', 'soon', 'urgent', 'emergency']),
  description: z.string().max(2000).trim().optional(),
});
```

### XSS Prevention
- Server Components render on the server — no `dangerouslySetInnerHTML`
- User-generated content (descriptions, reviews) sanitized with DOMPurify before storage
- Content-Security-Policy header restricting script sources
- Strict output encoding in templates

### SQL Injection Prevention
- Drizzle ORM uses parameterized queries exclusively
- No raw string concatenation in SQL
- Raw SQL escape hatch uses `sql` tagged template (parameterized)

### CSRF Protection
- SameSite=Strict cookies
- CSRF tokens on state-changing forms
- Origin header validation on API routes

### Security Headers

```typescript
// next.config.ts
const securityHeaders = [
  { key: 'X-DNS-Prefetch-Control', value: 'on' },
  { key: 'Strict-Transport-Security', value: 'max-age=63072000; includeSubDomains; preload' },
  { key: 'X-Content-Type-Options', value: 'nosniff' },
  { key: 'X-Frame-Options', value: 'DENY' },
  { key: 'X-XSS-Protection', value: '0' },
  { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
  { key: 'Permissions-Policy', value: 'camera=(), microphone=(), geolocation=(self)' },
  {
    key: 'Content-Security-Policy',
    value: [
      "default-src 'self'",
      "script-src 'self' 'unsafe-inline' https://www.googletagmanager.com",
      "style-src 'self' 'unsafe-inline'",
      "img-src 'self' https://cdn.pestcontrol.com data:",
      "font-src 'self'",
      "connect-src 'self' https://api.pestcontrol.com",
      "frame-ancestors 'none'",
    ].join('; '),
  },
];
```

---

## Infrastructure Security

| Layer | Measure |
|-------|---------|
| DNS | Cloudflare DNSSEC enabled |
| CDN | Cloudflare WAF rules, DDoS protection, bot management |
| Network | Vercel isolated functions, Neon private networking |
| Secrets | Environment variables in Vercel/Railway, never in code |
| Dependencies | Dependabot automated PRs, npm audit in CI |
| Access | GitHub branch protection, required reviews |
| Monitoring | Sentry error tracking with PII scrubbing |
| Logging | Structured logging with PII redaction |

### Secret Management

```
Production secrets stored in:
├── Vercel Environment Variables (encrypted, per-environment)
├── Railway Environment Variables (encrypted)
└── Never in code, .env files committed to git, or logs

Required secrets:
├── DATABASE_URL
├── REDIS_URL
├── NEXTAUTH_SECRET
├── PII_ENCRYPTION_KEY
├── RESEND_API_KEY
├── STRIPE_SECRET_KEY (Phase 2)
├── TWILIO_AUTH_TOKEN (Phase 2)
├── GOOGLE_MAPS_API_KEY
├── SENTRY_DSN
├── INDEXNOW_KEY
├── REVALIDATION_SECRET
└── DEPLOY_SECRET
```

---

## Dependency Security

```yaml
# .github/workflows/security.yml
name: Security Audit

on:
  schedule:
    - cron: '0 6 * * 1'  # Every Monday at 6 AM
  push:
    branches: [main]

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pnpm audit --audit-level=high
      - uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'fs'
          scan-ref: '.'
          severity: 'HIGH,CRITICAL'
```

---

## Incident Response

### Severity Levels

| Level | Definition | Response Time | Example |
|-------|-----------|--------------|---------|
| P0 (Critical) | Data breach or full outage | 15 min | PII exposed, site completely down |
| P1 (High) | Major feature broken | 1 hour | Lead capture not working, routing failing |
| P2 (Medium) | Degraded performance | 4 hours | Slow page loads, intermittent errors |
| P3 (Low) | Minor issue | 24 hours | Cosmetic bug, non-critical feature broken |

### Data Breach Response Plan

1. **Detect** — Monitoring alerts or user report
2. **Contain** — Isolate affected systems, revoke compromised credentials
3. **Assess** — Determine scope (what data, how many records, how long)
4. **Notify** — Affected users within 72 hours, regulatory bodies as required
5. **Remediate** — Fix root cause, patch vulnerabilities
6. **Review** — Post-mortem, update security measures
