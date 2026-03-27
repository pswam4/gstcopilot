# GSTCopilot — Full Application Specification

> **Instructions for Claude Code**
> This is the single source of truth for building GSTCopilot. Read this
> entire file before writing any code. Build the application exactly as
> specified. When in doubt, refer back to this file — do not invent
> behaviour that is not described here. Work through the build sequence
> in Section 11. After completing each phase, verify against the
> Definition of Done before moving on.

---

## 1. Project Overview

**Product:** GSTCopilot — a GST Invoice Management System (IMS)
reconciliation SaaS for Indian Chartered Accountants (CAs).

**Problem:** India's GSTN IMS (launched Oct 2024) requires every buyer
to explicitly Accept, Reject, or mark Pending each supplier invoice
before filing GSTR-3B. A CA managing 50–200 SME clients spends 3–4
hours per client per month doing this manually via Excel VLOOKUPs.
₹8–12 lakh ITC is blocked monthly per client due to missed actions.

**Solution:** Auto-reconcile IMS data (GSTN JSON export) against the
client's Tally Purchase Register (Excel/CSV), surface only exceptions
needing human judgment, and guide the client to act — reducing review
from hours to minutes.

**Two user types:**
- **CA (primary):** Manages up to 200 SME clients. Needs a consolidated
  multi-client view, ability to notify clients, and to upload on their
  behalf.
- **Client (secondary):** CFO/accountant at an SME. Needs to know what
  to do on the GSTN portal, with minimal effort.

**Domain:** `app.gstcopilot.com` (app). Landing page at `gstcopilot.com`
is out of scope for this build.

---

## 2. Tech Stack

| Layer | Technology | Notes |
|---|---|---|
| Framework | Next.js 14+ (App Router, TypeScript) | Single codebase for CA + client portals |
| Auth | NextAuth.js v4 | Credentials provider (email + password) |
| Database | PostgreSQL + Prisma ORM | Type-safe queries |
| Background Jobs | pg-boss | PostgreSQL-native job queue for async reconciliation |
| Email | Resend SDK | Transactional emails |
| File Parsing | papaparse (CSV), xlsx/SheetJS (Excel) | Upload parsing |
| Precision Math | Decimal.js | All monetary/percentage calculations |
| Validation | Zod | API input validation |
| Styling | Tailwind CSS + shadcn/ui | Desktop-first |
| Hosting | Vercel (frontend) + any PostgreSQL host | |

**Mobile:** Desktop-first. Mobile responsive is out of scope for MVP.

---

## 3. Repository & Development Environment

```bash
# One-time setup
git clone https://github.com/YOUR_USERNAME/gst-copilot.git
cd gst-copilot
npm install
cp .env.example .env.local   # then fill in values
npx prisma migrate dev
npm run dev
```

**Editor:** Visual Studio Code
**SCM:** GitHub
**Branch strategy:** Work on `main` for MVP. Commit after each
working feature.

---

## 4. Environment Variables

Create `.env.local` with these exact variable names:

```env
# Database
DATABASE_URL="postgresql://USER:PASSWORD@localhost:5432/gst_engine"

# NextAuth
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="<generate with: openssl rand -base64 32>"

# App
NODE_ENV=development

# Email (Resend)
EMAIL_FROM="noreply@yourdomain.com"
RESEND_API_KEY="re_xxxxxxxxxxxxxxxxxxxx"

# File Storage (only needed if using S3-compatible storage)
# S3_BUCKET=
# S3_REGION=
# S3_ACCESS_KEY_ID=
# S3_SECRET_ACCESS_KEY=
# S3_ENDPOINT=

# pg-boss uses DATABASE_URL above — no separate variable needed
```

Also create `.env.example` with the same keys but empty values,
committed to the repo.

---

## 5. Database Schema (Prisma)

File: `prisma/schema.prisma`

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// ─── Enums ───────────────────────────────────────────────────────────────────

enum UserRole {
  ca
  client
}

enum TeamRole {
  admin
  staff
}

enum TokenType {
  invite
  password_reset
  email_verify
}

enum ReconciliationStatus {
  pending
  processing
  complete
  failed
}

enum ReconciliationResult {
  AUTO_ACCEPTED
  AUTO_REJECTED
  PENDING_REVIEW
  NOT_IN_BOOKS
}

// ─── Tables ──────────────────────────────────────────────────────────────────

model Organization {
  org_id     String   @id @default(cuid())
  name       String
  logo_url   String?
  created_at DateTime @default(now())

  users   User[]
  clients Client[]

  @@map("organizations")
}

model User {
  user_id        String    @id @default(cuid())
  email          String    @unique
  password_hash  String
  name           String
  role           UserRole
  team_role      TeamRole?           // null for client users
  login_attempts Int       @default(0)
  locked_until   DateTime?
  verified_at    DateTime?
  created_at     DateTime  @default(now())

  org_id    String?
  org       Organization? @relation(fields: [org_id], references: [org_id])

  client_id String?
  client    Client?       @relation(fields: [client_id], references: [client_id])

  auth_tokens            AuthToken[]
  sent_notifications     Notification[] @relation("SentNotifications")
  received_notifications Notification[] @relation("ReceivedNotifications")
  completed_results      ReconciliationResultRecord[] @relation("CompletedBy")

  @@map("users")
}

model AuthToken {
  token_id   String    @id @default(cuid())
  token_hash String    @unique
  token_type TokenType
  email      String
  expires_at DateTime
  used_at    DateTime?
  created_at DateTime  @default(now())

  user_id String?
  user    User?   @relation(fields: [user_id], references: [user_id])

  @@map("auth_tokens")
}

model Client {
  client_id     String   @id @default(cuid())
  business_name String
  primary_email String
  created_at    DateTime @default(now())

  org_id String
  org    Organization @relation(fields: [org_id], references: [org_id])

  users   User[]
  gstins  ClientGSTIN[]

  @@map("clients")
}

model ClientGSTIN {
  gstin_id   String  @id @default(cuid())
  gstin      String
  trade_name String?
  state_code String?

  client_id String
  client    Client @relation(fields: [client_id], references: [client_id])

  upload_sessions UploadSession[]

  @@unique([client_id, gstin])
  @@map("client_gstins")
}

model UploadSession {
  session_id             String               @id @default(cuid())
  period                 String               // YYYY-MM e.g. "2026-01"
  ims_upload_at          DateTime?
  tally_upload_at        DateTime?
  reconciliation_status  ReconciliationStatus @default(pending)
  reconciliation_at      DateTime?

  gstin_id String
  gstin    ClientGSTIN @relation(fields: [gstin_id], references: [gstin_id])

  ims_invoices            IMSInvoice[]
  tally_entries           TallyEntry[]
  reconciliation_results  ReconciliationResultRecord[]
  notifications           Notification[]

  @@unique([gstin_id, period])
  @@map("upload_sessions")
}

model IMSInvoice {
  invoice_id               String   @id @default(cuid())
  supplier_gstin           String
  invoice_number           String
  invoice_number_normalized String
  invoice_date             DateTime
  total_value              Decimal  @db.Decimal(15, 2)
  taxable_value            Decimal  @db.Decimal(15, 2)
  igst_amount              Decimal  @db.Decimal(15, 2)
  cgst_amount              Decimal  @db.Decimal(15, 2)
  sgst_amount              Decimal  @db.Decimal(15, 2)
  cess_amount              Decimal  @db.Decimal(15, 2) @default(0)
  place_of_supply          String?
  gst_rate                 Decimal? @db.Decimal(5, 2)
  cflag                    String?  // ACCEPTED | REJECTED | PENDING | null
  uploaded_at              DateTime @default(now())

  session_id String
  session    UploadSession @relation(fields: [session_id], references: [session_id])

  reconciliation_result ReconciliationResultRecord?

  @@map("ims_invoices")
}

model TallyEntry {
  entry_id                 String   @id @default(cuid())
  supplier_gstin           String
  supplier_name            String?
  invoice_number           String
  invoice_number_normalized String
  invoice_date             DateTime
  total_value              Decimal  @db.Decimal(15, 2)
  taxable_value            Decimal? @db.Decimal(15, 2)
  igst_amount              Decimal? @db.Decimal(15, 2)
  cgst_amount              Decimal? @db.Decimal(15, 2)
  sgst_amount              Decimal? @db.Decimal(15, 2)
  hsn_code                 String?
  uploaded_at              DateTime @default(now())

  session_id String
  session    UploadSession @relation(fields: [session_id], references: [session_id])

  matched_results ReconciliationResultRecord[]

  @@map("tally_entries")
}

model ReconciliationResultRecord {
  result_id   String               @id @default(cuid())
  result      ReconciliationResult
  reason_code String
  reason_text String
  itc_at_risk Decimal              @db.Decimal(15, 2)
  done_at     DateTime?
  done_note   String?

  session_id String
  session    UploadSession @relation(fields: [session_id], references: [session_id])

  invoice_id String     @unique
  invoice    IMSInvoice @relation(fields: [invoice_id], references: [invoice_id])

  matched_entry_id String?
  matched_entry    TallyEntry? @relation(fields: [matched_entry_id], references: [entry_id])

  done_by_id String?
  done_by    User?   @relation("CompletedBy", fields: [done_by_id], references: [user_id])

  @@map("reconciliation_results")
}

model Notification {
  notification_id String    @id @default(cuid())
  message         String
  read_at         DateTime?
  created_at      DateTime  @default(now())

  sender_id    String
  sender       User   @relation("SentNotifications", fields: [sender_id], references: [user_id])

  recipient_id String
  recipient    User   @relation("ReceivedNotifications", fields: [recipient_id], references: [user_id])

  session_id String?
  session    UploadSession? @relation(fields: [session_id], references: [session_id])

  @@map("notifications")
}
```

Run initial migration:
```bash
npx prisma migrate dev --name init
```

---

## 6. Project File Structure

```
gst-copilot/
├── app/
│   ├── (auth)/
│   │   ├── login/page.tsx
│   │   ├── signup/page.tsx
│   │   ├── verify-email/page.tsx
│   │   ├── forgot-password/page.tsx
│   │   ├── reset-password/page.tsx
│   │   └── invite/setup/page.tsx
│   ├── (ca)/
│   │   ├── layout.tsx                  ← CA portal layout (with nav)
│   │   ├── dashboard/page.tsx          ← CA multi-client dashboard
│   │   ├── clients/
│   │   │   ├── page.tsx
│   │   │   ├── new/page.tsx
│   │   │   └── [client_id]/
│   │   │       ├── dashboard/page.tsx  ← CA view of client dashboard
│   │   │       ├── upload/page.tsx
│   │   │       └── gstins/page.tsx
│   │   └── team/page.tsx
│   ├── (client)/
│   │   ├── layout.tsx                  ← Client portal layout (with nav)
│   │   ├── dashboard/page.tsx          ← IMS dashboard (hero screen)
│   │   └── upload/page.tsx
│   ├── api/
│   │   ├── auth/
│   │   │   ├── [...nextauth]/route.ts
│   │   │   ├── signup/route.ts
│   │   │   ├── verify-email/route.ts
│   │   │   ├── forgot-password/route.ts
│   │   │   └── reset-password/route.ts
│   │   ├── ca/
│   │   │   ├── clients/route.ts
│   │   │   ├── clients/[client_id]/route.ts
│   │   │   ├── clients/[client_id]/gstins/route.ts
│   │   │   ├── notify/[client_id]/route.ts
│   │   │   ├── dashboard/route.ts
│   │   │   └── team/
│   │   │       ├── route.ts
│   │   │       ├── invite/route.ts
│   │   │       └── [user_id]/route.ts
│   │   ├── client/
│   │   │   ├── dashboard/route.ts
│   │   │   ├── invoices/route.ts
│   │   │   ├── invoices/[result_id]/done/route.ts
│   │   │   └── export/auto-matched/route.ts
│   │   ├── upload/
│   │   │   ├── ims/route.ts
│   │   │   └── tally/route.ts
│   │   ├── reconcile/
│   │   │   └── status/route.ts
│   │   └── notifications/
│   │       ├── route.ts
│   │       ├── [id]/read/route.ts
│   │       └── read-all/route.ts
│   ├── layout.tsx
│   └── page.tsx                        ← Root: redirect to /login
├── lib/
│   ├── db.ts                           ← Prisma singleton
│   ├── auth.ts                         ← NextAuth config
│   ├── tokens.ts                       ← Token generate/hash/validate
│   ├── email.ts                        ← Resend email helpers
│   ├── gstin.ts                        ← GSTIN format validation
│   ├── permissions.ts                  ← Role/ownership guards
│   ├── notifications.ts                ← createNotification helper
│   ├── upload-session.ts               ← Session get-or-create
│   ├── parsers/
│   │   ├── ims-parser.ts
│   │   └── tally-parser.ts
│   ├── reconciliation/
│   │   ├── normalize.ts
│   │   ├── matcher.ts
│   │   ├── auto-action.ts
│   │   ├── reason-text.ts
│   │   └── itc.ts
│   └── jobs/
│       ├── boss.ts                     ← pg-boss singleton
│       ├── worker.ts                   ← Job handler registration
│       └── reconcile-job.ts            ← Main reconciliation job
├── components/
│   ├── ui/                             ← shadcn/ui components
│   ├── shared/
│   │   ├── Navbar.tsx
│   │   └── NotificationBell.tsx
│   ├── ca/
│   │   ├── ClientsTable.tsx
│   │   ├── ClientStatusBadge.tsx
│   │   └── TeamMembersTable.tsx
│   └── client/
│       ├── SummaryPanel.tsx
│       ├── ActionQueue.tsx
│       ├── InvoiceTable.tsx
│       ├── MarkDoneModal.tsx
│       └── UploadZone.tsx
├── instrumentation.ts                  ← pg-boss worker startup
├── middleware.ts                       ← Route protection
├── prisma/
│   └── schema.prisma
├── .env.local                          ← Not committed
├── .env.example                        ← Committed, empty values
└── SPEC.md                             ← This file
```

---

## 7. Authentication Specification (F1)

### 7.1 GSTIN Validation

File: `lib/gstin.ts`

```typescript
// Format-only validation. No checksum (out of scope for MVP).
const GSTIN_REGEX = /^[0-9]{2}[A-Z]{5}[0-9]{4}[A-Z]{1}[1-9A-Z]{1}Z[0-9A-Z]{1}$/

export function isValidGSTIN(gstin: string): boolean {
  return GSTIN_REGEX.test(gstin.trim().toUpperCase())
}

// Error message to show user on invalid input:
// "Please enter a valid 15-character GSTIN (e.g., 27ABCDE1234F1Z5)."
```

### 7.2 Token Utilities

File: `lib/tokens.ts`

- `generateToken()` — 32-byte cryptographically random hex string
- `hashToken(raw)` — SHA-256 hex of raw token (stored in DB, never raw)
- `createAuthToken({ type, email, userId?, expiresInHours })` — inserts
  `auth_tokens` record, returns raw token
- `validateAuthToken(rawToken, expectedType)` — looks up by hash, checks
  not expired and not used; returns record or null
- `consumeAuthToken(tokenId)` — sets `used_at = now()`

### 7.3 NextAuth Configuration

File: `lib/auth.ts`

- Provider: `CredentialsProvider` (email + password)
- Sign-in flow:
  1. Find user by email
  2. Check `locked_until` — if in future, reject with "Account locked"
  3. Check `verified_at` — if null, reject with "Please verify your email"
  4. Verify bcrypt password hash
  5. On failure: increment `login_attempts`; if >= 5 set
     `locked_until = now() + 15 minutes`, reset to 0
  6. On success: reset `login_attempts = 0`
  7. Return `{ id, email, name, role, team_role, org_id, client_id }`
- Session strategy: JWT
- JWT + Session callbacks: include `role, team_role, org_id, client_id`
- `pages.signIn: '/login'`

### 7.4 Permission Helpers

File: `lib/permissions.ts`

```typescript
export function requireCA(session)           // throws if role !== 'ca'
export function requireCAAdmin(session)      // throws if role !== 'ca' OR team_role !== 'admin'
export function requireClient(session)       // throws if role !== 'client'
export function getOrgId(session): string    // throws if missing
export function getClientId(session): string // throws if missing
```

### 7.5 Email Helpers

File: `lib/email.ts` — uses Resend SDK. Plain HTML, no templates.

- `sendVerificationEmail(to, rawToken)` — link: `/verify-email?token=TOKEN`
- `sendPasswordResetEmail(to, rawToken)` — link: `/reset-password?token=TOKEN`
  Token expiry: 1 hour
- `sendInviteEmail(to, rawToken, inviterName, firmName)` — link:
  `/invite/setup?token=TOKEN`. Token expiry: 7 days

### 7.6 Auth API Routes

**POST `/api/auth/signup`**
```
Body:    { firm_name: string, email: string, password: string }
Success: 201 { message: "Check your email to verify your account" }
Errors:
  400 if email invalid format
  400 if password < 8 chars
  409 if email already registered
Side effects:
  - Create Organization { name: firm_name }
  - Create User { role: ca, team_role: admin, org_id }
  - Hash password with bcrypt rounds=12
  - createAuthToken({ type: email_verify, email, userId, expiresInHours: 24 })
  - sendVerificationEmail
```

**POST `/api/auth/verify-email`**
```
Body:    { token: string }
Success: 200 { message: "Email verified. You can now log in." }
Errors:  400 if token invalid/expired/used
Side effects: set verified_at = now(), consumeAuthToken
```

**POST `/api/auth/forgot-password`**
```
Body:    { email: string }
Success: 200 { message: "If an account with that email exists, you'll
               receive a reset link shortly" }
— ALWAYS return 200 regardless of whether email exists (prevents enumeration)
Side effects (only if email found):
  - createAuthToken({ type: password_reset, email, userId, expiresInHours: 1 })
  - sendPasswordResetEmail
```

**POST `/api/auth/reset-password`**
```
Body:    { token: string, password: string }
Success: 200 { message: "Password updated. Please log in." }
Errors:  400 if token invalid/expired/used, 400 if password < 8 chars
Side effects:
  - Hash new password, update user.password_hash
  - consumeAuthToken
  - Invalidate all existing NextAuth sessions for user (update password
    forces re-login automatically via NextAuth JWT)
```

### 7.7 Auth Pages

All pages use shadcn/ui `Card`, `Input`, `Button`, `Label`.
Tailwind for layout. No custom CSS files.

| Route | Description |
|---|---|
| `/login` | Email + password. "Forgot password?" link. Shows lockout message. |
| `/signup` | Firm name, email, password. Shows "Check your email" on success. |
| `/verify-email?token=` | Auto-submits on load. Shows success/error. |
| `/forgot-password` | Email field. Always shows same message after submit. |
| `/reset-password?token=` | New password + confirm. Error if expired/used. |
| `/invite/setup?token=` | Name + password. Email pre-filled and locked. Auto-login on success. |

### 7.8 Route Protection (Middleware)

File: `middleware.ts`

```
/ca/*     → redirect to /login if not authenticated OR role !== 'ca'
/client/* → redirect to /login if not authenticated OR role !== 'client'
/login    → redirect to /ca/dashboard if authenticated AND role = ca
/login    → redirect to /client/dashboard if authenticated AND role = client
/signup   → same redirect as /login
```

---

## 8. Data Upload Specification (F2)

### 8.1 Upload Constraints (F2c)

Apply to all uploads:
- Max file size: **10 MB** (validate client-side AND server-side)
- IMS upload: `.json` only
- Tally upload: `.xlsx` or `.csv` only
- Validate client-side (size + extension) before upload begins

**Error messages (exact strings):**

| Condition | Message |
|---|---|
| File > 10MB | "This file is too large (X MB). Maximum allowed size is 10 MB. Please export a smaller date range or contact support." |
| Wrong type for IMS | "IMS data must be a .json file exported from the GSTN portal. Please check your file and try again." |
| Wrong type for Tally | "Tally data must be an Excel (.xlsx) or CSV (.csv) file. Please export from Tally and try again." |
| IMS JSON missing `docdata.b2b` | "This file doesn't look like a GSTN IMS export. Please download the IMS data from the GSTN portal and upload that file." |
| Tally missing required columns | "Your Tally export is missing required columns: [list]. Please check the file or re-export from Tally." |
| Network error | "Upload failed due to a connection issue. Your file was not saved. Please try again." |
| Reconciliation engine fails | "Your file was uploaded successfully but reconciliation could not be completed. Our team has been notified. Please try again in a few minutes." |

In all error cases: preserve previous data, do not change reconciliation
status.

### 8.2 IMS JSON Parser

File: `lib/parsers/ims-parser.ts`

**Input:** GSTN IMS JSON export file buffer

**Structure:** `docdata.b2b[]` → each has `ctin` (supplier GSTIN) and
`inv[]` (invoices)

**Invoice fields to extract:**
```
ctin          → supplier_gstin
inv[].inum    → invoice_number (original)
inv[].idt     → invoice_date (parse "DD-MM-YYYY" → Date)
inv[].val     → total_value
inv[].pos     → place_of_supply
inv[].cflag   → cflag (ACCEPTED | REJECTED | PENDING | null)
inv[].itms[].itm_det.rt    → gst_rate
inv[].itms[].itm_det.txval → taxable_value (sum across items)
inv[].itms[].itm_det.iamt  → igst_amount (sum across items)
inv[].itms[].itm_det.camt  → cgst_amount (sum across items)
inv[].itms[].itm_det.samt  → sgst_amount (sum across items)
```

**Credit/debit notes:** If `cdnr` section is non-empty, return a warning:
`"Note: Your IMS export contains credit/debit notes. These are not yet
supported and have been excluded from this reconciliation."`
Do not parse `cdnr` — skip it entirely.

**Re-upload logic:**
```
For each invoice in new upload:
  key = normalize(supplier_gstin) + normalize(invoice_number)
  if key exists in session:
    if done_at is set → preserve Done status, still overwrite invoice data
    if not done → overwrite
  else → insert new
```

**Returns:**
```typescript
{
  invoices: ParsedIMSInvoice[]
  warnings: string[]          // e.g. cdnr notice
  newCount: number
  updatedCount: number
}
```

### 8.3 Tally Parser

File: `lib/parsers/tally-parser.ts`

**Input:** `.xlsx` or `.csv` file buffer

**Column mapping (case-insensitive fuzzy match):**

| Canonical field | Accepted header names |
|---|---|
| supplier_gstin | "Supplier GSTIN", "Party GSTIN", "GSTIN" |
| invoice_number | "Invoice Number", "Voucher Number", "Invoice No" |
| invoice_date | "Invoice Date", "Voucher Date", "Date" |
| total_value | "Invoice Value", "Total Amount", "Amount" |
| taxable_value | "Taxable Value", "Assessable Value", "Taxable Amount" |
| igst_amount | "IGST Amount", "IGST" |
| cgst_amount | "CGST Amount", "CGST" |
| sgst_amount | "SGST Amount", "SGST" |
| supplier_name | "Supplier Name", "Party Name", "Vendor Name" |
| hsn_code | "HSN Code", "HSN/SAC" |

**Required columns:** supplier_gstin, invoice_number, invoice_date,
total_value. Return error if any missing.

**Re-upload:** Delete ALL existing `tally_entries` for the session
before inserting (last upload wins — Tally is always a full register).

**Returns:**
```typescript
{
  entries: ParsedTallyEntry[]
  errors: string[]
  rowCount: number
}
```

### 8.4 Upload API Routes

**POST `/api/upload/ims`**
```
Auth:    CA or client (CA can upload on behalf — log "uploaded by CA")
Body:    multipart/form-data { file, period: "YYYY-MM", gstin_id }
Validate:
  - File ≤ 10MB
  - MIME type: application/json
  - gstin_id belongs to authenticated user's client (ownership check)
Steps:
  1. Parse with ims-parser
  2. Upsert ims_invoices to DB
  3. getOrCreateSession(gstin_id, period)
  4. Set session.ims_upload_at = now(), status = pending
  5. Enqueue 'reconcile' job with { session_id } via pg-boss
     (only if tally_upload_at is also set — else wait)
Returns: { success: true, newCount, updatedCount, warnings }
```

**POST `/api/upload/tally`**
```
Auth:    CA or client
Body:    multipart/form-data { file, period: "YYYY-MM", gstin_id }
Validate:
  - File ≤ 10MB
  - MIME type: xlsx or csv
  - Ownership check
Steps:
  1. Parse with tally-parser
  2. Delete existing tally_entries for session
  3. Insert new tally_entries
  4. Set session.tally_upload_at = now(), status = pending
  5. Enqueue 'reconcile' job (always — re-run even if IMS not yet uploaded,
     job will handle gracefully)
Returns: { success: true, rowCount, errors }
```

---

## 9. Reconciliation Engine Specification (F3 / Section 8)

### 9.1 Invoice Number Normalization

```typescript
function normalizeInvoiceNumber(raw: string): string {
  let s = raw.toLowerCase()
  s = s.replace(/[\s\/\-\_\\#]/g, '')    // remove spaces, /, -, _, \, #
  // trim leading zeros from numeric segments
  s = s.replace(/0+(\d)/g, '$1')
  return s
}
// Examples:
// "INV/2026/001" → "inv202601"
// "INV-2026-001" → "inv202601"
// "26-01"        → "2601"
```

```typescript
function normalizeGSTIN(raw: string): string {
  return raw.toUpperCase().replace(/\s/g, '')
}
```

```typescript
// Use Decimal.js for all monetary values
// Values within ±₹1 are treated as equal (floating point tolerance)
function normalizeValue(raw: number | string): Decimal {
  return new Decimal(raw).toDecimalPlaces(2)
}
```

### 9.2 Matching Algorithm

For each IMS invoice, attempt matches against ALL Tally entries for
the same session in priority order. Stop at first match found.

```
Level 1 — Exact Match
  MATCH if:
    normalizeGSTIN(ims.supplier_gstin) === normalizeGSTIN(tally.supplier_gstin)
    AND normalizeInvoiceNumber(ims.invoice_number) === normalizeInvoiceNumber(tally.invoice_number)
    AND |ims.total_value - tally.total_value| / tally.total_value ≤ 0.02
  → Candidate for AUTO_ACCEPTED (subject to Step 3 rules)

Level 2 — Tolerance Match
  MATCH if:
    normalizeGSTIN matches
    AND normalizeInvoiceNumber matches
    AND 0.02 < |ims.total_value - tally.total_value| / tally.total_value ≤ 0.10
  → Result: PENDING_REVIEW, reason_code: VALUE_MISMATCH_2_10

Level 3 — GSTIN + Value Match (invoice# differs)
  MATCH if:
    normalizeGSTIN matches
    AND |ims.total_value - tally.total_value| / tally.total_value ≤ 0.02
    AND normalizeInvoiceNumber does NOT match
  → Result: PENDING_REVIEW, reason_code: INVOICE_NUMBER_SOFT_MATCH

No Match → Result: NOT_IN_BOOKS, reason_code: NOT_IN_BOOKS
```

### 9.3 Auto-Action Rules

Applied after matching:

```
AUTO_ACCEPTED if Level 1 match AND ALL of:
  ✓ GSTIN exact match (guaranteed by Level 1)
  ✓ total_value within ±2%
  ✓ tax_type correct:
      if ims.place_of_supply[0..1] === ims.supplier_gstin[0..1] → expect CGST+SGST
      else → expect IGST
      Mismatch → PENDING_REVIEW with reason_code: TAX_TYPE_MISMATCH
  ✓ No duplicate: (normalizeGSTIN + normalizeInvoiceNumber) unique in session
      Duplicate → AUTO_REJECTED, reason_code: DUPLICATE_INVOICE

AUTO_REJECTED if any of:
  ✗ Level 1 match but supplier_gstin in IMS ≠ supplier_gstin in Tally
      → reason_code: WRONG_GSTIN
  ✗ ims.total_value > tally.total_value by more than 10%
      → reason_code: VALUE_MISMATCH_OVER_10
  ✗ Duplicate invoice in IMS session
      → reason_code: DUPLICATE_INVOICE

PENDING_REVIEW if Level 2 or Level 3, or Level 1 with:
  ~ value mismatch 2–10%       → VALUE_MISMATCH_2_10
  ~ invoice# soft match only   → INVOICE_NUMBER_SOFT_MATCH
  ~ tax_type mismatch           → TAX_TYPE_MISMATCH
  ~ invoice_date gap > 7 days  → DATE_GAP (add to reason text)

NOT_IN_BOOKS if no match at any level → NOT_IN_BOOKS

INVALID_GSTIN (set at parse time, skip matching):
  → AUTO_REJECTED, reason_code: INVALID_GSTIN
```

**Pre-actioned invoices (cflag IS NOT NULL):**
Skip the entire reconciliation pipeline. Do not create a
`reconciliation_result` row. Display in Tab 5 only.

### 9.4 Reason Text Templates

```typescript
const REASON_TEXT: Record<string, (vars: any) => string> = {
  VALUE_MISMATCH_2_10: ({ ims, tally, pct }) =>
    `Invoice value in IMS (₹${ims}) is ${pct}% higher than your books (₹${tally}). This may be due to freight or packing charges added by the supplier. Review and Accept if agreed, or mark Pending if disputed.`,

  VALUE_MISMATCH_OVER_10: ({ ims, tally }) =>
    `Invoice value in IMS (₹${ims}) is more than 10% higher than your books (₹${tally}). Do not accept — contact the supplier to verify and correct the invoice.`,

  WRONG_GSTIN: ({ ims_gstin, tally_gstin }) =>
    `The supplier GSTIN on this invoice (${ims_gstin}) does not match your records (${tally_gstin}). This is likely a wrong state registration. Reject and ask the supplier to re-file with the correct GSTIN.`,

  INVOICE_NUMBER_SOFT_MATCH: ({ ims_num, tally_num }) =>
    `Invoice number in IMS (${ims_num}) appears to be the same invoice as ${tally_num} in your books, but the format differs. Verify these are the same invoice before accepting.`,

  DUPLICATE_INVOICE: ({ num, gstin }) =>
    `This invoice number (${num}) from supplier ${gstin} appears twice in IMS. One is likely a duplicate or amendment. Accept only the correct one and reject the other.`,

  TAX_TYPE_MISMATCH: ({ filed_type, expected_type }) =>
    `This invoice was filed as ${filed_type} but based on the place of supply, it should be ${expected_type}. Check with the supplier — incorrect tax type could affect your ITC claim.`,

  NOT_IN_BOOKS: () =>
    `This invoice does not exist in your Tally purchase register. Check with your purchase team. If you received this supply, record it in Tally and Accept. If not, Reject.`,

  INVALID_GSTIN: ({ value }) =>
    `The supplier GSTIN on this invoice (${value}) is not a valid GSTIN format. Reject this invoice and ask your supplier to re-file with their correct GSTIN.`,
}
```

### 9.5 ITC Calculations

```typescript
// Per invoice:
itc_at_risk = igst_amount + cgst_amount + sgst_amount

// Dashboard totals (exclude done items from "at risk"):
total_itc_at_risk  = SUM(itc_at_risk) WHERE result IN (PENDING_REVIEW, NOT_IN_BOOKS) AND done_at IS NULL
total_itc_blocked  = SUM(itc_at_risk) WHERE result = AUTO_REJECTED AND done_at IS NULL
total_itc_safe     = SUM(itc_at_risk) WHERE result = AUTO_ACCEPTED
total_itc_actioned = SUM(itc_at_risk) WHERE cflag IS NOT NULL  // pre-actioned on GSTN
```

### 9.6 Background Job (pg-boss)

File: `lib/jobs/reconcile-job.ts`
Job name: `'reconcile'`
Payload: `{ session_id: string }`

```
Steps:
1. Set session.reconciliation_status = 'processing'
2. Load ims_invoices for session WHERE cflag IS NULL (skip pre-actioned)
3. Load tally_entries for session
4. Normalize all values
5. Detect duplicates across IMS invoices in the session
6. For each IMS invoice:
   a. Run matcher (Level 1 → 2 → 3 → no match)
   b. Apply auto-action rules
   c. Generate reason_text
   d. Calculate itc_at_risk
   e. Upsert reconciliation_results:
      - If done_at already set → preserve it (don't overwrite)
      - Otherwise upsert fully
7. Set session.reconciliation_status = 'complete'
   Set session.reconciliation_at = now()
8. Fire notification: "Client uploaded data" (Trigger 3)
9. On any uncaught error:
   Set session.reconciliation_status = 'failed'
   Log error
```

**Status polling:**

```
GET /api/reconcile/status?session_id=xxx
Returns: {
  status: 'pending' | 'processing' | 'complete' | 'failed',
  counts: {
    auto_accepted: number,
    auto_rejected: number,
    pending_review: number,
    not_in_books: number,
    pre_actioned: number
  }
}
```

Frontend polls every 3 seconds while status is `processing` or `pending`.

---

## 10. Feature Specifications

### 10.1 Client IMS Dashboard (F4) — `/client/dashboard`

#### Summary Panel

```
[Period Selector ▼]  [GSTIN Selector ▼]             Last synced: DD Mon YYYY H:MM PM

⚠️  ₹X ITC requires your attention

✅  Safe (auto-matched)          N invoices    ₹X ITC
🔴  Action Required              N invoices    ₹X ITC at risk
❌  Flagged for Rejection         N invoices    ₹X blocked
❓  Not in your books             N invoices    ₹X unverified
⬜  Already actioned on GSTN      N invoices    ₹X          ← greyed out, read-only

[Upload IMS Data]  [Upload Tally Export]
```

While `reconciliation_status = processing`: show skeleton loading state.
Poll `GET /api/reconcile/status` every 3 seconds. Update when complete.

**"⚠️ ₹X ITC requires your attention"** = `total_itc_at_risk + total_itc_blocked`

#### Action Queue — 5 Tabs

All tabs: max **50 rows per page**, pagination controls (Previous / Page N
of M / Next). Default sort: ITC amount descending. Re-sortable by: Vendor
name, Invoice Value. Pagination resets on tab switch.

**Tab 1: Action Required** — `result = PENDING_REVIEW AND done_at IS NULL`
| Vendor | Invoice # | Value | ITC Amount | Issue | Action |
|---|---|---|---|---|---|
| (supplier_name from tally, else supplier_gstin) | invoice_number | total_value | itc_at_risk | reason_text | [Mark Done] |

**Tab 2: Flagged for Rejection** — `result = AUTO_REJECTED AND done_at IS NULL`
Same columns as Tab 1.

**Tab 3: Not in Books** — `result = NOT_IN_BOOKS AND done_at IS NULL`
| Vendor | Invoice # | Value | ITC | What to do |
Same columns, "What to do" = reason_text.

**Tab 4: Auto-Matched** — `result = AUTO_ACCEPTED`
Collapsed by default. "Export to Excel (.xlsx)" button top-right.
| Vendor | Invoice # | Value | ITC Amount | Match Level | Result |

**Tab 5: Already Actioned on GSTN** — `ims_invoices.cflag IS NOT NULL`
Read-only. No Mark Done button. Collapsed by default.
| Vendor | Invoice # | Value | ITC Amount | Actioned As | Date Actioned |
Actioned As badges: ✅ Accepted (green) | ❌ Rejected (red) | ⏳ Pending (amber)

Tab label shows live count, e.g. **Action Required (7)**. Count decrements
when items are marked done.

#### Mark Done Flow

1. Client clicks **[Mark Done]**
2. Modal: "Confirm you've completed this action on the GSTN IMS portal"
3. Optional note text field
4. On confirm → `PATCH /api/client/invoices/[result_id]/done`
   Body: `{ note?: string }`
5. Sets `done_at = now()`, `done_note`, `done_by = current user`
6. Optimistic update: row leaves tab, count decrements, summary panel ITC
   recalculates
7. If ALL action-queue items now done → fire notification to CA (Trigger 2)

#### Export to Excel (Tab 4 only)

Button: "Export to Excel (.xlsx)" — top-right of Tab 4.
Library: SheetJS (`xlsx`). No styling — plain data rows + header row.

Columns (in order):
Supplier GSTIN | Supplier Name | Invoice Number | Invoice Date |
Total Value (₹) | Taxable Value (₹) | IGST (₹) | CGST (₹) | SGST (₹) |
GST Rate (%) | Match Level | Reconciliation Result

Filename: `AutoMatched_[GSTIN]_[Period].xlsx`
e.g. `AutoMatched_27ABCDE1234F1Z5_2026-01.xlsx`

Exports ALL rows regardless of current pagination page.
Route: `GET /api/client/export/auto-matched?period=YYYY-MM&gstin_id=xxx`

### 10.2 CA Multi-Client Dashboard (F5) — `/ca/dashboard`

```
January 2026 — Client IMS Status
[Search clients...] [Filter: All ▼] [Sort: ITC at Risk ▼]

Client          | GSTIN Count | ITC at Risk | Pending Actions | Last Upload | Status        | Actions
─────────────────────────────────────────────────────────────────────────────────────────────────────
M/s ABC Mfg     | 2 GSTINs    | ₹8.2L       | 7 invoices      | 12 Feb      | 🔴 Urgent     | [View] [Notify]
M/s XYZ Retail  | 1 GSTIN     | ₹2.1L       | 3 invoices      | 10 Feb      | 🟡 Pending    | [View] [Notify]
M/s PQR Svcs    | 1 GSTIN     | ₹0          | 0 invoices      | 11 Feb      | ✅ All done   | [View]
M/s LMN Traders | 1 GSTIN     | —           | —               | —           | ⬜ No upload  | [View] [Remind]
```

**Status definitions:**
- 🔴 **Urgent** — ITC at risk > ₹5L OR period deadline < 3 days away
- 🟡 **Pending** — Some actions remain
- ✅ **All done** — All action-queue items marked done
- ⬜ **No upload** — No data uploaded for this period

**[Notify] / [Remind]** — Creates in-platform notification to client:
*"Your CA has reviewed your {period} IMS data. {N} invoices need your
attention on the GSTN portal. ₹{X} ITC is at risk. Please log in to
see the action list."*

**[View]** → `/ca/clients/[client_id]/dashboard`
CA view mirrors the client dashboard exactly but:
- Mark Done buttons are hidden (CA cannot mark done)
- "Viewing as CA — Read Only" banner at top
- Back button → CA dashboard

**CA uploading on behalf of client:** From client row, CA can navigate to
`/ca/clients/[client_id]/upload`. All uploads logged with
`uploaded_by_ca: true` attribution (add this field to `upload_sessions`
or log it as metadata).

### 10.3 CA Client Management

**`/ca/clients/new`** — Add client form:
- Fields: Business name, Primary GSTIN, Contact email
- GSTIN validated with `isValidGSTIN()` — show error on invalid
- Submit → `POST /api/ca/clients`
- Creates `clients` record + `client_gstins` record
- Sends invite email to client contact

**`/ca/clients/[client_id]/gstins`** — Add/view GSTINs for a client.
Each GSTIN validated before saving.

### 10.4 CA Team Management (F1 — Team Member Management)

Route: `/ca/team`
Only CA Admin can access (check `team_role === 'admin'`).
Max 5 members total including the account owner.

**Display:** Table with Name, Email, Role, Last Active, Status (Active /
Invite Pending).

**[Invite member]** — Modal: Name + Email.
- `POST /api/ca/team/invite`
- Creates User record (no password yet) with `role: ca, team_role: staff`
- Creates `auth_token` (type: `invite`, 7-day expiry)
- Sends invite email

**[Resend invite]** — Re-generates token for users with no `verified_at`.

**[Remove]** — `DELETE /api/ca/team/[user_id]`
- Soft-delete or deactivate user
- Invalidate sessions (NextAuth JWT — update a `session_version` field
  on user and check it in JWT callback)
- Cannot remove account owner (original CA who signed up)

### 10.5 Notification System (F6)

#### NotificationBell Component

Shown in top nav for all authenticated pages.
- Bell icon + unread count badge (red dot)
- Click → dropdown of last 20 notifications
- Each item: message + "X hours ago"
- Unread items highlighted
- Click item → mark as read (`PATCH /api/notifications/[id]/read`)
- "Mark all read" button
- Poll `GET /api/notifications` every 60 seconds

#### Notification Triggers

| # | Event | Recipient | Message |
|---|---|---|---|
| 1 | CA clicks [Notify] or [Remind] | Client | "Your CA has reviewed your {period} IMS data. {N} invoices need your attention on the GSTN portal. ₹{X} ITC is at risk. Please log in to see the action list." |
| 2 | Client marks ALL action-queue items done | CA (org admin) | "{client_name} has completed all IMS actions for {period}." |
| 3 | Reconciliation completes after upload | CA (org admin) | "{client_name} has uploaded IMS + Tally data for {period}. Reconciliation complete." |
| 4 | Upload fails validation | Uploader (same user) | "Upload failed: {reason}. Please check your file and try again." |

### 10.6 History — Deferred (F7)

**CL-08 (history screen) is out of scope for MVP.**
The data to support it is captured in `upload_sessions` and
`reconciliation_results`. Can be built post-MVP without schema changes.
Do not build a history screen or link to one.

---

## 11. Build Sequence

Build in this exact order. Each step produces working, testable code.
Do not skip ahead.

```
Phase 1 — Scaffolding & Schema
  [ ] Create Next.js 14 project with TypeScript, Tailwind, App Router
  [ ] Install all dependencies (see Section 2)
  [ ] Create prisma/schema.prisma (Section 5)
  [ ] Run: npx prisma migrate dev --name init
  [ ] Create lib/db.ts (Prisma singleton)
  [ ] Create .env.local and .env.example
  [ ] Create folder structure (Section 6) with placeholder files
  [ ] Verify: npx prisma studio opens with all tables

Phase 2 — Authentication
  [ ] lib/gstin.ts
  [ ] lib/tokens.ts
  [ ] lib/auth.ts (NextAuth)
  [ ] lib/permissions.ts
  [ ] lib/email.ts (Resend)
  [ ] API routes: signup, verify-email, forgot-password, reset-password
  [ ] middleware.ts
  [ ] Pages: login, signup, verify-email, forgot-password, reset-password,
      invite/setup
  [ ] Verify: full signup → verify email → login flow works end to end

Phase 3 — File Upload & Parsing
  [ ] lib/upload-session.ts
  [ ] lib/parsers/ims-parser.ts
  [ ] lib/parsers/tally-parser.ts
  [ ] POST /api/upload/ims
  [ ] POST /api/upload/tally
  [ ] UploadZone component
  [ ] Upload page for client and CA
  [ ] Verify: upload a sample IMS JSON → records appear in ims_invoices table

Phase 4 — Reconciliation Engine
  [ ] lib/jobs/boss.ts (pg-boss singleton)
  [ ] instrumentation.ts (worker startup)
  [ ] lib/reconciliation/normalize.ts
  [ ] lib/reconciliation/matcher.ts
  [ ] lib/reconciliation/auto-action.ts
  [ ] lib/reconciliation/reason-text.ts
  [ ] lib/reconciliation/itc.ts
  [ ] lib/jobs/reconcile-job.ts
  [ ] GET /api/reconcile/status
  [ ] Verify: upload IMS + Tally → reconciliation_results populated correctly

Phase 5 — Dashboards
  [ ] Client IMS Dashboard (F4) with all 5 tabs
  [ ] Mark Done flow + API
  [ ] Export to Excel (Tab 4)
  [ ] CA Multi-Client Dashboard (F5)
  [ ] CA view of client dashboard (read-only)
  [ ] CA client management (add client, add GSTIN)
  [ ] CA team management
  [ ] Verify: full dashboard renders with correct ITC totals

Phase 6 — Notifications
  [ ] lib/notifications.ts
  [ ] NotificationBell component
  [ ] Notification API routes (GET, PATCH read, PATCH read-all)
  [ ] Wire all 4 notification triggers
  [ ] Verify: all 4 triggers fire and appear in bell dropdown
```

---

## 12. Definition of Done

The build is complete when ALL of these pass:

```
Auth
[ ] CA signs up → receives verification email → verifies → logs in
[ ] Unverified account cannot log in
[ ] 5 failed logins → account locked 15 min
[ ] Forgot password → reset link email → reset works → old sessions invalid
[ ] Client invite link → setup account → auto-login → client dashboard
[ ] Team member invite → setup → logs in with Staff role restrictions
[ ] Middleware redirects unauthenticated users to /login
[ ] Authenticated users redirected away from /login to correct portal

Upload & Parsing
[ ] IMS JSON upload → invoices in DB with correct normalized fields
[ ] cdnr warning banner shown when file has credit/debit notes
[ ] Tally Excel upload → entries in DB
[ ] Tally CSV upload → entries in DB
[ ] Re-upload IMS: new invoices added, done invoices preserved
[ ] Re-upload Tally: all entries replaced, reconciliation re-runs
[ ] Files > 10MB rejected with correct message (client + server)
[ ] Wrong file type rejected with correct message
[ ] Invalid JSON structure rejected with correct message
[ ] Missing required Tally columns rejected with list of missing columns

Reconciliation
[ ] Level 1 exact match → AUTO_ACCEPTED (with all sub-checks passing)
[ ] Level 2 value tolerance → PENDING_REVIEW VALUE_MISMATCH_2_10
[ ] Level 3 invoice# soft match → PENDING_REVIEW INVOICE_NUMBER_SOFT_MATCH
[ ] No match → NOT_IN_BOOKS
[ ] Wrong GSTIN → AUTO_REJECTED WRONG_GSTIN
[ ] Value > 10% over → AUTO_REJECTED VALUE_MISMATCH_OVER_10
[ ] Duplicate IMS invoice → AUTO_REJECTED DUPLICATE_INVOICE
[ ] Tax type mismatch → PENDING_REVIEW TAX_TYPE_MISMATCH
[ ] Invalid supplier GSTIN → AUTO_REJECTED INVALID_GSTIN
[ ] cflag invoices → skipped, appear only in Tab 5
[ ] ITC totals calculated correctly

Dashboard
[ ] Summary panel totals match reconciliation_results data
[ ] All 5 tabs show correct invoices
[ ] Pagination works (50 rows, Previous/Next)
[ ] Sort by ITC, Vendor, Value works
[ ] Mark Done removes row from tab, decrements count, updates ITC total
[ ] Export to Excel downloads correct file with all auto-matched rows
[ ] CA view shows read-only dashboard with "Viewing as CA" banner
[ ] Status badges (Urgent/Pending/All done/No upload) correct
[ ] Processing skeleton shown during reconciliation polling

Notifications
[ ] CA Notify → client receives notification in bell
[ ] All items marked done → CA notified
[ ] Upload + reconciliation complete → CA notified
[ ] Upload validation failure → uploader notified
[ ] Unread count badge updates
[ ] Mark single read works
[ ] Mark all read works
```

---

*End of specification — GSTCopilot MVP v1.6*
