# SubTrack – Subscription Renewal Alert System

> A fullstack web application that helps users track all their subscriptions (insurance, mobile recharges, OTT, AI tools, top-ups, etc.), sends timely reminder alerts before each renewal date, and keeps a record of whether each payment was made or missed.

---

## 1. Problem Statement

People subscribe to many services: health insurance, mobile recharges, internet plans, OTT platforms, AI tools, cloud storage, gym memberships and more. Each one has a different billing cycle and renewal date, so it is easy to:

- Miss a renewal and lose coverage (e.g., an insurance policy lapses)
- Get auto-charged for a service that is no longer used
- Forget whether a bill was actually paid this cycle
- Lose track of how much is being spent on subscriptions every month

**SubTrack** solves this by keeping every subscription in one place, sending alerts **30, 15, 7, 3 and 1 day(s)** before each renewal (configurable per subscription), and letting the user mark every billing cycle as **Paid** or **Missed**. A status dashboard shows all of this at a glance.

**Scope decisions**
- Currency: **Indian Rupee (₹ INR) only**, formatted in the Indian style (₹1,23,456.00)
- Default timezone: **Asia/Kolkata** (users can change it in their profile)
- Runs **locally on one PC** for client demos; no hosting, no Docker (see §10)

---

## 2. Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite, React Router, Axios, **Tailwind CSS**, Recharts |
| Backend | Java 17, Spring Boot 3, Spring Web, Spring Data JPA, Spring Security, JWT |
| Database | MySQL 8, **Flyway** for schema migrations (`ddl-auto=validate`) |
| Scheduling | Spring `@Scheduled` every 15 minutes + an on-demand job endpoint; **ShedLock** stops overlapping runs |
| Notifications | `EmailSender` over SMTP: Mailpit catches emails locally; Gmail SMTP optional for real emails |
| Build & Tools | Maven, Git, GitHub, Postman, Lombok, MapStruct (optional) |
| Testing | JUnit 5, Mockito, Spring Boot Test against a real local MySQL test database, GreenMail, Vitest + React Testing Library |
| Local dev | **No Docker**: portable MySQL 8.4 and Mailpit run from `scripts/dev-services.ps1` |
| CI (optional) | GitHub Actions, using the MySQL pre-installed on its Ubuntu runners (no Docker) |

---

## 3. Features

### 3.1 Core Features (MVP)

**User Management**
- User registration and login
- **Email verification**: the account must be verified before any reminder emails are sent to it
- **Forgot / reset password** via a one-time emailed link (expires in 30 minutes)
- Passwords stored hashed with BCrypt
- **Short-lived access token (15 min) + rotating refresh token (7 days)**; see §8.1
- Profile page (name, email, phone, timezone)

**Subscription Management**
- Add, view, edit and delete subscriptions (delete is a **soft delete**)
- Fields: name, category, amount (₹), billing cycle, start date, next due date, auto-renew flag, notes
- Categories: `INSURANCE`, `MOBILE_RECHARGE`, `OTT`, `AI_TOOL`, `INTERNET`, `UTILITY`, `OTHER`
- Billing cycles: `MONTHLY`, `QUARTERLY`, `HALF_YEARLY`, `YEARLY`, `ONE_TIME`
- Subscription status: `ACTIVE`, `PAUSED`, `CANCELLED`, `EXPIRED` (a `ONE_TIME` subscription that has been closed)
- Search and filter by category, status, payment status and due date

**Payment Status Tracking (per billing cycle)**
- Every due date of a subscription is a **billing period** with a payment status
- The user logs in and **manually marks each period as `PAID` or `MISSED`**
  - `PAID`: optionally with the paid-on date and the amount actually paid (defaults: today, the subscription amount)
  - `MISSED`: optionally with a note (e.g., "Policy lapsed, will renew next year")
- A period is `PENDING` until the user marks it; the app shows it as:
  - **Upcoming**: due date is in the future
  - **Due today**
  - **Overdue**: due date has passed and the user hasn't marked it yet
- Paying early is allowed: a period can be marked `PAID` before its due date. A period can only be marked `MISSED` on or after its due date.
- Mistakes can be corrected: a marked period can be changed between `PAID` and `MISSED`, and the change is recorded in the period's history
- Full payment history per subscription: every period with its due date, status, paid-on date, amount and note

**Status Dashboard**
- One screen listing **all subscriptions and their current status** (details in §3.3)
- Summary tiles, a status table with quick **Mark Paid / Mark Missed** actions, and filters

**Reminder Alerts**
- Default reminders at **30, 15, 7, 3 and 1 day(s)** before the due date
- Email notification with subscription name, amount, due date and a link to mark it paid
- **One overdue nudge** the day after the due date if the period is still unmarked ("Did you pay? Mark it as Paid or Missed")
- Delivered at **about 9:00 AM in the user's timezone**
- **Catch-up safe**: if a job run is missed, the most recent missed reminder is still sent on the next run
- Reminders stop as soon as the period is marked `PAID`, or the subscription is paused, cancelled, expired or deleted

**Notification History**
- List of all alerts, with status (`PENDING` / `SENT` / `FAILED` / `ABANDONED`), attempt count, error message and timestamps

### 3.2 Advanced Features (makes the project stand out)

- **Custom reminder intervals:** users choose their own reminder days per subscription (1–90 days); the scheduler's look-ahead window adapts automatically
- **Duplicate-safe alerts:** each alert is *claimed* by inserting a row under a unique key before sending, so it can never be sent twice, even when two job runs overlap
- **Retry with backoff:** failed emails are retried at increasing intervals (15 min, 1 h, 4 h, 12 h), and are abandoned once they are no longer useful
- **Auto-renew handling:** for auto-renew subscriptions, the next due date moves forward automatically once a due date passes; the past period stays `PENDING` as **"Awaiting confirmation"** until the user marks it Paid or Missed
- **Spending analytics:** monthly and yearly committed spend, category breakdown, and a month-wise trend of **actual paid amounts**
- **Timezone support:** "days left", overdue status and send time are all calculated in each user's timezone

### 3.3 Status Dashboard (detail)

**Summary tiles** (current month unless noted)

| Tile | Meaning |
|---|---|
| Active subscriptions | Count of `ACTIVE` subscriptions |
| Due in next 30 days | Pending periods due within 30 days, with total ₹ |
| Overdue | Pending periods past their due date (non-auto-renew) |
| Awaiting confirmation | Pending periods of auto-renew subscriptions past their due date |
| Paid this month | Count and total ₹ of periods marked `PAID` with paid-on date in this month |
| Missed this month | Count of periods marked `MISSED` with due date in this month |
| Monthly commitment | Sum of all active subscriptions normalised to per-month ₹ |

**Status table:** one row per subscription

| Column | Example |
|---|---|
| Name / category | Netflix · OTT |
| Amount / cycle | ₹649 · Monthly |
| Next due date | 05 Dec 2026 |
| Days left | 19 days / Overdue by 3 days |
| Current payment status | Badge: 🟢 Paid · 🔵 Upcoming · 🟡 Due soon (≤ 7 days) · 🟠 Awaiting confirmation · 🔴 Overdue · ⚫ Missed |
| Subscription status | Active / Paused / Cancelled / Expired |
| Last cycle | Paid on 04 Nov 2026 / Missed |
| Actions | **Mark Paid**, **Mark Missed**, View history |

- Filters: payment status, subscription status, category, due within N days
- Sort: by due date (default; overdue first), amount, name
- Clicking a row opens the subscription details page with its full period history

**Charts**
- Category-wise monthly spend (horizontal bar: easier to compare than a pie)
- Month-wise paid amount for the last 12 months (bar)
- Paid vs missed periods over the last 12 months (stacked bar)

### 3.4 Future Enhancements

- SMS / WhatsApp alerts via Twilio
- Google sign-in (OAuth2)
- Calendar view of renewals
- Export subscriptions and payment history to CSV / PDF
- Attach a payment receipt to a paid period
- Multi-currency support
- Admin panel with system-wide statistics

---

## 4. System Architecture

### 4.1 High-Level Architecture

```mermaid
flowchart LR
    U[User Browser] --> FE[React + Tailwind]
    FE -->|REST API + JWT| BE[Spring Boot Backend]
    BE -->|JPA / Hibernate| DB[(MySQL)]
    SCH[Scheduler every 15 min<br/>+ on-demand endpoint] --> BE
    BE -->|SMTP| MAIL[Mail server<br/>Mailpit locally]
    MAIL --> UE[User Inbox]
```

The React app talks to the Spring Boot backend through REST APIs. The backend stores data in MySQL. A scheduler inside the backend runs the renewal, reminder and retry jobs every 15 minutes; the same jobs can be triggered on demand through a secret-protected endpoint (used during demos).

### 4.2 Backend Layered Architecture

```mermaid
flowchart TB
    C[Controller Layer<br/>REST endpoints, request validation] --> S[Service Layer<br/>Business logic]
    S --> R[Repository Layer<br/>Spring Data JPA]
    R --> DB[(MySQL)]
    SEC[Security Layer<br/>JWT Filter, Spring Security] --> C
    SCH[Job Layer<br/>Triggered by cron endpoint + ShedLock] --> S
    S --> N[Notification Layer<br/>EmailSender over SMTP]
    EX[Global Exception Handler] -.-> C
```

| Layer | Responsibility |
|---|---|
| Controller | Receives HTTP requests, validates DTOs, returns responses |
| Service | Business rules: reminder calculation, billing periods, payment status, dashboard aggregation |
| Repository | Database access using Spring Data JPA |
| Security | Access/refresh tokens, email verification, password reset, ownership checks |
| Jobs | Reminder, retry and renewal jobs; each guarded by ShedLock |
| Notification | Builds and sends emails through the `EmailSender` interface |
| Exception Handling | `@ControllerAdvice` returns consistent error responses |

All date logic receives an injected `java.time.Clock` so it can be tested with fixed dates.

### 4.3 Backend Package Structure

```
com.subtrack
├── config            # Security, CORS, mail, ShedLock, Clock bean
├── controller        # Auth, Subscription, BillingPeriod, Dashboard, Notification, User, InternalJob
├── dto               # Request / response objects
├── entity            # User, Subscription, BillingPeriod, BillingPeriodHistory, ReminderSetting,
│                     # NotificationLog, RefreshToken, UserToken
├── enums             # Category, BillingCycle, SubscriptionStatus, PaymentStatus,
│                     # NotificationStatus, NotificationType, TokenType
├── exception         # Custom exceptions + GlobalExceptionHandler
├── repository        # JPA repositories
├── jobs              # ReminderJob, RetryJob, RenewalJob
├── notification      # EmailSender, SmtpEmailSender, email templates
├── security          # JwtUtil, JwtAuthFilter, CustomUserDetailsService
├── service           # Interfaces
│   └── impl          # Service implementations
├── util              # DueDateCalculator, InrFormatter
└── SubTrackApplication.java

src/main/resources/db/migration   # Flyway scripts: V1__init.sql, V2__...
```

### 4.4 Frontend Structure

```
src
├── api               # Axios instance: attaches access token, refreshes on 401, API functions
├── components
│   ├── layout        # Navbar, Sidebar, PageHeader
│   ├── dashboard     # SummaryTile, StatusTable, StatusBadge, charts
│   ├── subscriptions # SubscriptionForm, SubscriptionCard, PeriodHistoryTable
│   ├── dialogs       # MarkPaidDialog, MarkMissedDialog, ConfirmDialog
│   └── ProtectedRoute.jsx
├── context           # AuthContext (user + in-memory access token)
├── pages
│   ├── Login.jsx
│   ├── Register.jsx
│   ├── VerifyEmail.jsx
│   ├── ForgotPassword.jsx
│   ├── ResetPassword.jsx
│   ├── Dashboard.jsx             # status dashboard (§3.3)
│   ├── Subscriptions.jsx
│   ├── SubscriptionDetails.jsx   # includes billing period history
│   ├── Notifications.jsx
│   └── Profile.jsx
├── utils             # Date helpers, formatInr() using Intl.NumberFormat('en-IN')
├── index.css         # Tailwind directives
├── App.jsx           # Routes
└── main.jsx
```

Styling uses Tailwind utility classes only (no component library). Status badge colours are defined once in `StatusBadge` so the table, cards and details page match.

---

## 5. Database Design

### 5.1 ER Diagram

```mermaid
erDiagram
    USERS ||--o{ SUBSCRIPTIONS : owns
    USERS ||--o{ REFRESH_TOKENS : has
    USERS ||--o{ USER_TOKENS : has
    SUBSCRIPTIONS ||--o{ REMINDER_SETTINGS : has
    SUBSCRIPTIONS ||--o{ BILLING_PERIODS : has
    BILLING_PERIODS ||--o{ BILLING_PERIOD_HISTORY : records
    BILLING_PERIODS ||--o{ NOTIFICATION_LOG : generates

    USERS {
        bigint id PK
        varchar name
        varchar email UK
        varchar password
        varchar phone
        varchar timezone
        boolean email_verified
        datetime created_at
        datetime updated_at
    }
    SUBSCRIPTIONS {
        bigint id PK
        bigint user_id FK
        varchar name
        varchar category
        decimal amount
        varchar billing_cycle
        date start_date
        int cycles_elapsed
        date next_due_date
        varchar status
        boolean auto_renew
        varchar notes
        datetime deleted_at
        datetime created_at
        datetime updated_at
    }
    BILLING_PERIODS {
        bigint id PK
        bigint subscription_id FK
        date due_date
        decimal amount_due
        varchar payment_status
        date paid_on
        decimal amount_paid
        varchar note
        datetime marked_at
        datetime created_at
        datetime updated_at
    }
    BILLING_PERIOD_HISTORY {
        bigint id PK
        bigint billing_period_id FK
        varchar old_status
        varchar new_status
        datetime changed_at
    }
    REMINDER_SETTINGS {
        bigint id PK
        bigint subscription_id FK
        int days_before
    }
    NOTIFICATION_LOG {
        bigint id PK
        bigint billing_period_id FK
        varchar type
        int days_before
        varchar channel
        varchar status
        int attempt_count
        datetime next_retry_at
        varchar error_message
        datetime created_at
        datetime sent_at
    }
    REFRESH_TOKENS {
        bigint id PK
        bigint user_id FK
        varchar token_hash UK
        datetime expires_at
        datetime revoked_at
        datetime created_at
    }
    USER_TOKENS {
        bigint id PK
        bigint user_id FK
        varchar type
        varchar token_hash UK
        datetime expires_at
        datetime used_at
    }
```

Notes:
- **`billing_periods`** has one row per due date of a subscription. `payment_status` is `PENDING`, `PAID` or `MISSED`. Labels such as Upcoming, Due soon, Overdue and Awaiting confirmation are **computed** from `PENDING` + due date + auto-renew, not stored.
- **`billing_period_history`** records every status change, so corrections are traceable.
- `notification_log.type` is `REMINDER` or `OVERDUE`. For overdue nudges, `days_before` is `-1`.
- `user_tokens.type` is `EMAIL_VERIFICATION` or `PASSWORD_RESET`.
- Tokens are stored **hashed** (SHA-256), never in plain text.
- All money columns are `DECIMAL(12,2)` in INR; there is no currency column.

### 5.2 Key Constraints

- `users.email` is **unique**
- `billing_periods` has a **unique key on (subscription_id, due_date)**
- `notification_log` has a **unique key on (billing_period_id, type, days_before)**; inserting this row *is* the duplicate check (see §7.2)
- `reminder_settings` has a **unique key on (subscription_id, days_before)** and `days_before` is between 1 and 90
- Indexes: `subscriptions (status, next_due_date)`, `billing_periods (payment_status, due_date)`, `notification_log (status, next_retry_at)`
- **Soft delete:** deleting a subscription sets `deleted_at`; periods and notification history are kept, and all queries filter `deleted_at IS NULL`
- Schema is created and changed only through **Flyway** migrations

### 5.3 Due-Date Calculation

When adding a subscription, the user enters its **next due date** (the date they know from their bill). That date is stored in `start_date` as the **anchor**. Due dates are always computed from the anchor, never by adding a month to the previous due date:

```
next_due_date = start_date + cycles_elapsed × cycle_length      (cycles_elapsed starts at 0)
```

`LocalDate.plusMonths` clamps to the last day of the month, so an anchor of Jan 31 gives Feb 28, Mar 31, Apr 30, ... with no drift. Changing the due date or billing cycle later re-anchors the subscription (anchor = new due date, `cycles_elapsed` = 0).

**Default reminder days** depend on the cycle, so monthly bills don't get a "30 days left" email the day after they were paid: MONTHLY → 7, 3, 1; QUARTERLY → 15, 7, 3, 1; HALF_YEARLY, YEARLY, ONE_TIME → 30, 15, 7, 3, 1. Cycle lengths: MONTHLY = 1, QUARTERLY = 3, HALF_YEARLY = 6, YEARLY = 12 months. `ONE_TIME` has a single period and no next cycle.

When a subscription is created, its first `billing_periods` row is created for its first due date, with `payment_status = PENDING`.

### 5.4 Billing Period Lifecycle

```mermaid
stateDiagram-v2
    [*] --> PENDING: period created for a due date
    PENDING --> PAID: user marks Paid (any time)
    PENDING --> MISSED: user marks Missed (on or after due date)
    PAID --> MISSED: user corrects
    MISSED --> PAID: user corrects
```

What happens to the subscription:

| Event | Non-auto-renew subscription | Auto-renew subscription |
|---|---|---|
| Due date passes, period unmarked | Period shows **Overdue**. `next_due_date` stays the same, so the user is reminded to act. One overdue nudge email is sent. | Renewal job advances `next_due_date` and creates the next `PENDING` period. The old period shows **Awaiting confirmation**. |
| User marks the current period **Paid** | `next_due_date` advances by one cycle and the next `PENDING` period is created. | Status recorded; due date has already advanced (or advances now if marked early). |
| User marks the current period **Missed** | `next_due_date` advances by one cycle; the next period is created. (To stop tracking, the user cancels the subscription.) | Status recorded. |
| `ONE_TIME` period marked Paid or Missed | Subscription becomes `EXPIRED`. | n/a |
| Correction (Paid ↔ Missed) | Status changes and a history row is added; due dates don't move again. | Same |

---

## 6. REST API Design

All endpoints except `/api/auth/**` and `/internal/**` require a valid access token. A user can only read or change their own data (ownership is checked in the service layer and returns `404` for other users' records). All amounts are in INR.

### Authentication
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user and send a verification email |
| POST | `/api/auth/verify-email` | Verify email with the token from the link |
| POST | `/api/auth/resend-verification` | Send a new verification email |
| POST | `/api/auth/login` | Login: returns access token, sets refresh-token cookie |
| POST | `/api/auth/refresh` | Rotate refresh token, return a new access token |
| POST | `/api/auth/logout` | Revoke the refresh token |
| POST | `/api/auth/forgot-password` | Email a reset link (always returns `200`, so emails can't be probed) |
| POST | `/api/auth/reset-password` | Set a new password with the reset token; revokes all refresh tokens |
| POST | `/api/auth/change-password` | Change password (logged in; needs current password). Lives under `/api/auth` so the refresh cookie is sent: other sessions are logged out, this one stays |

### Subscriptions
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/subscriptions` | List subscriptions (filters: category, status, paymentStatus, dueWithinDays; pagination) |
| GET | `/api/subscriptions/{id}` | Get one subscription with its current period |
| POST | `/api/subscriptions` | Create a subscription (default reminders and first period created) |
| PUT | `/api/subscriptions/{id}` | Update a subscription |
| DELETE | `/api/subscriptions/{id}` | Soft-delete a subscription |
| PATCH | `/api/subscriptions/{id}/status` | Pause, resume or cancel |
| PUT | `/api/subscriptions/{id}/reminders` | Replace reminder days |

### Billing Periods (payment status)
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/subscriptions/{id}/periods` | Payment history: all periods of a subscription, newest first |
| PATCH | `/api/subscriptions/{id}/periods/{periodId}` | Mark or correct a period. Body: `{ "status": "PAID", "paidOn": "2026-11-16", "amountPaid": 649.00, "note": "..." }` or `{ "status": "MISSED", "note": "..." }` |
| GET | `/api/periods/{periodId}/history` | Status change history of one period |

Validation: `MISSED` before the due date returns `400`; `paidOn` cannot be in the future; `amountPaid` must be > 0.

### Dashboard
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/dashboard/summary` | All summary tiles in §3.3 |
| GET | `/api/dashboard/status-board` | Status table rows (same filters and sort as §3.3) |
| GET | `/api/dashboard/category-breakdown` | Monthly commitment grouped by category |
| GET | `/api/dashboard/trend?months=12` | Per month: total paid ₹, paid count, missed count |

Monthly commitment normalises each active subscription to a monthly amount (`amount / cycle_length_in_months`); `ONE_TIME` subscriptions are excluded.

### Notifications & Profile
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/notifications` | Notification history (paginated) |
| GET | `/api/users/me` | Get profile |
| PUT | `/api/users/me` | Update profile |

### Internal
| Method | Endpoint | Description |
|---|---|---|
| POST | `/internal/jobs/run` | Runs the renewal, reminder and retry jobs once; protected by an `X-Job-Secret` header, not JWT. Used by `scripts/run-jobs.ps1`. |
| GET | `/internal/health` | Lightweight health check (used to wake the app) |

---

## 7. Core Workflows

### 7.1 Authentication Flow

```mermaid
sequenceDiagram
    participant U as User
    participant FE as React
    participant BE as Spring Boot
    participant DB as MySQL

    U->>FE: Enter email and password
    FE->>BE: POST /api/auth/login
    BE->>DB: Find user by email
    DB-->>BE: User record
    BE->>BE: Verify BCrypt password
    BE->>DB: Store hashed refresh token
    BE-->>FE: Access token (body) + refresh token (httpOnly cookie)
    FE->>FE: Keep access token in memory
    FE->>BE: Requests with Authorization: Bearer <access token>
    BE->>BE: JwtAuthFilter validates token
    Note over FE,BE: When the access token expires (401)
    FE->>BE: POST /api/auth/refresh (cookie sent automatically)
    BE->>DB: Revoke old refresh token, store new one
    BE-->>FE: New access token + new refresh cookie
```

If a revoked refresh token is ever presented again, all of that user's refresh tokens are revoked (token-reuse detection).

### 7.2 Reminder Job

Runs every 15 minutes and on every `/internal/jobs/run` call. It only processes users whose local time is between 9:00 and 9:59, so everyone gets their email around 9 AM local time (the `demo` profile lifts this so reminders can be shown at any hour).

**Which reminder to send (catch-up rule):** for the current `PENDING` period with `days_left` remaining and reminder settings `R`, the reminder that is due is the **smallest value in `R` that is ≥ `days_left`**. It is sent if it hasn't been sent yet. Example with R = {30, 15, 7, 3, 1}:

| days_left | Reminder due | Why |
|---|---|---|
| 30 | 30 | Normal case |
| 28 | 30 | The 30-day run was missed; send it now (if not already sent) |
| 12 | 15 | 15-day reminder |
| 5 | 7 | 7-day reminder |
| 0 | none | Due today |
| −1 or less | **overdue nudge** (once) | Non-auto-renew period still `PENDING` |

Larger thresholds that were skipped are not sent separately, so the user gets one relevant email instead of a burst.

```mermaid
flowchart TD
    A[Job starts, acquires ShedLock] --> B[Find verified users whose local hour is 9]
    B --> C[Fetch PENDING periods of their ACTIVE, non-deleted subscriptions<br/>due within max days_before, or overdue]
    C --> D{For each period}
    D --> E[days_left = due date − today<br/>in user's timezone]
    E --> F{Reminder or overdue nudge due?}
    F -- No --> D
    F -- Yes --> G[INSERT notification_log row as PENDING<br/>unique: period, type, days_before]
    G -- Duplicate key --> D
    G -- Inserted --> H[Send email]
    H --> I{Sent successfully?}
    I -- Yes --> J[Update row: SENT, sent_at]
    I -- No --> K[Update row: FAILED, error_message,<br/>next_retry_at = now + 15 min]
    J --> D
    K --> D
```

**Why insert first:** inserting the `PENDING` row before sending means the database's unique key decides who sends. If two runs overlap, the second insert fails and that run skips the alert. A "check, then send" approach has a gap where both runs could send.

### 7.3 Retry Job

Runs on every `/internal/jobs/run` call. Picks rows where:
- `status = FAILED` and `next_retry_at <= now`, or
- `status = PENDING` and `created_at` is older than 15 minutes (the app crashed or slept between insert and send)

For each row:
- If the period has been marked `PAID`/`MISSED`, the subscription is no longer `ACTIVE`, or a reminder's due date has passed, mark it `ABANDONED`.
- Otherwise resend. On failure, increase `attempt_count` and set `next_retry_at` using the backoff schedule **15 min → 1 h → 4 h → 12 h**. After the 5th failed attempt, mark it `ABANDONED`.

### 7.4 Renewal Job

Runs on every `/internal/jobs/run` call, before the reminder job. For each `ACTIVE`, non-deleted **auto-renew** subscription whose `next_due_date` is **before today in the user's timezone**:
1. Leave the old period as `PENDING` (it now shows **Awaiting confirmation**).
2. Increment `cycles_elapsed`, recompute `next_due_date` from the anchor (§5.3) and create the next `PENDING` period. Repeat if several cycles were missed.

Non-auto-renew subscriptions are **not** touched by this job; they wait for the user to mark the period (§5.4).

The job is idempotent: the unique key on `billing_periods (subscription_id, due_date)` stops a period from being created twice.

### 7.5 Marking a Period Paid or Missed

```mermaid
sequenceDiagram
    participant U as User
    participant FE as Dashboard
    participant BE as Spring Boot
    participant DB as MySQL

    U->>FE: Click "Mark Paid" on a row
    FE->>FE: MarkPaidDialog (paid-on date, amount)
    FE->>BE: PATCH /api/subscriptions/{id}/periods/{periodId}
    BE->>BE: Check ownership and rules (§5.4, §6)
    BE->>DB: Update period, insert history row
    alt This was the current period
        BE->>DB: Advance next_due_date, create next PENDING period
    end
    BE-->>FE: Updated subscription + period
    FE->>FE: Refresh row badge and summary tiles
```

All steps run in one transaction. Pending reminders for a period marked `PAID` are skipped automatically, because the reminder job only looks at `PENDING` periods.

---

## 8. Non-Functional Requirements

### 8.1 Security

| Concern | Approach |
|---|---|
| Passwords | BCrypt (strength 10+), minimum length 8 |
| Access token | JWT, 15-minute expiry, kept in memory on the frontend (not `localStorage`) |
| Refresh token | Random 256-bit value, 7-day expiry, stored hashed in DB, sent as an `httpOnly`, `Secure` cookie scoped to `/api/auth`, rotated on every use. Frontend and backend are on different domains, so the cookie uses `SameSite=None` and the refresh endpoint checks the `Origin` header. |
| Email verification | Required before any reminder email is sent; verification link expires in 24 hours |
| Password reset | One-time token, 30-minute expiry, revokes all refresh tokens on use |
| Authorization | Every query is scoped by the logged-in user's ID |
| Input | `@Valid` on all DTOs; amounts > 0; dates validated |
| Abuse | Rate-limit login, register, forgot-password (Bucket4j, in memory) |
| CORS | Restricted to the frontend origin, with credentials allowed for the refresh cookie |
| Job endpoint | `X-Job-Secret` compared in constant time; secret only in environment variables |
| Secrets | JWT key, DB credentials, mail credentials and job secret come from environment variables (local defaults for the demo PC), never committed |

### 8.2 Other Requirements

| Area | Approach |
|---|---|
| Reliability | Insert-before-send claiming, retry with backoff, catch-up reminders, ShedLock, idempotent renewal job |
| Correctness | Anchor-based due-date math; all "today" calculations in the user's timezone via an injected `Clock`; marking a period is one transaction |
| Auditability | Every payment status change is kept in `billing_period_history` |
| Performance | Indexed queries, pagination on list APIs, jobs process rows in batches |
| Maintainability | Layered architecture, DTOs separate from entities, global exception handling, Flyway migrations |
| Data safety | Soft delete keeps history; no cascading deletes of periods or logs |
| Slow start | If the backend is still starting, the frontend shows a "waking up the server" loader instead of an error |

---

## 9. Testing Strategy

- **Unit tests** (JUnit + Mockito, fixed `Clock`):
  - Due-date calculator: month-end dates (Jan 31, Feb 29 in leap years), all billing cycles, several missed cycles
  - Reminder selection: catch-up rule, custom intervals, day 0, overdue nudge, timezone edges
  - Billing period rules: mark Paid early, Missed before due date rejected, corrections, `ONE_TIME` expiry
  - Display status: Upcoming / Due soon / Overdue / Awaiting confirmation
  - Retry backoff and abandonment rules
- **Integration tests** (`@SpringBootTest` against a real MySQL database `subtrack_test`, wiped and re-migrated each run, so constraints, dates and Flyway scripts behave exactly as in production; CI starts the MySQL that comes installed on GitHub's Ubuntu runners, no Docker):
  - Duplicate-safe claiming: two concurrent reminder runs send one email
  - Renewal job idempotency for auto-renew subscriptions
  - Marking Paid advances the due date and creates the next period in one transaction
  - Dashboard summary numbers for a known data set
  - Ownership: user A gets `404` on user B's subscription and periods
  - Auth: refresh-token rotation and reuse detection
- **Email tests:** a mocked `EmailSender` in integration tests; template unit tests
- **API testing:** Postman collection for all endpoints, committed to the repo and run in CI
- **Frontend tests:** React Testing Library for StatusBadge, MarkPaidDialog validation, status table filters, and the token-refresh interceptor

---

## 10. Running SubTrack (local only, no deployment)

SubTrack is **not deployed**. It runs on one Windows PC, which is used to demo it to clients. Nothing uses Docker.

```mermaid
flowchart LR
    B[Browser<br/>localhost:5173] --> FE[React + Vite<br/>dev server]
    FE -->|REST + JWT| BE[Spring Boot<br/>localhost:8080]
    BE --> DB[(Portable MySQL 8.4<br/>localhost:3306)]
    BE -->|SMTP| MP[Mailpit<br/>inbox at localhost:8025]
    SCH[@Scheduled every 15 min<br/>or scripts/run-jobs.ps1] --> BE
```

| Piece | How it runs |
|---|---|
| Database | Portable MySQL 8.4 in `.tools/mysql`, started by `scripts/dev-services.ps1` |
| Email | Mailpit catches every email (web inbox at http://localhost:8025). Optional: real emails through Gmail SMTP (see README) |
| Jobs | Spring `@Scheduled` every 15 minutes (`local` profile); `scripts/run-jobs.ps1` runs them on demand through `POST /internal/jobs/run` |
| Demo data | `demo` profile: a verified demo user with 10 subscriptions in every status, and reminders allowed at any hour |
| Start everything | `scripts/start-demo.ps1` (MySQL, Mailpit, backend, frontend, opens the browser) |
| CI (optional) | GitHub Actions uses the MySQL pre-installed on GitHub's Ubuntu runners |

The jobs stay safe to trigger at any time: ShedLock allows one run at a time and each email has a unique claim row (§7.2).

---

## 11. Development Roadmap

Auth comes before the subscription APIs so every query is user-scoped from the start.

| Phase | Tasks | Est. Days |
|---|---|---|
| 1. Setup | Spring Boot project, portable MySQL + Mailpit scripts, Flyway `V1__init.sql`, entities, repositories, integration-test base, React + Vite + Tailwind skeleton | 3 |
| 2. Auth | Register, login, access + refresh tokens, email verification, password reset, rate limiting | 5 |
| 3. Subscription APIs | CRUD with ownership, DTOs, validation, soft delete, status changes, reminder settings, exception handling, Postman tests | 4 |
| 4. Billing Periods | Due-date calculator, period creation, mark Paid/Missed + corrections, history, renewal job for auto-renew | 4 |
| 5. Notifications | `EmailSender` (SMTP), email templates, reminder job (catch-up, overdue nudge, claim-before-send), retry job, ShedLock, internal job endpoint | 4 |
| 6. Frontend | Auth pages (incl. verify/reset), token-refresh interceptor, subscription pages, Mark Paid/Missed dialogs, period history | 7 |
| 7. Status Dashboard | Summary, status-board, category and trend APIs; tiles, status table, charts | 4 |
| 8. Testing & Polish | Remaining unit/integration tests, README, screenshots | 3 |
| 9. Local demo setup | One-command start script, on-demand job runner, demo data, optional real email | 1 |

**Total:** about **36 working days**. That is roughly 7–8 weeks full-time, or **11–13 weeks part-time** at 15–20 hours a week.

---

## 12. Resume Highlights

- Built a fullstack subscription tracker and renewal alert system using **React, Tailwind CSS, Spring Boot and MySQL**
- Designed a **per-cycle payment tracking model** (Paid / Missed / Overdue) with an audited status history and a **status dashboard** with analytics
- Implemented **JWT authentication with rotating refresh tokens**, email verification and password reset using Spring Security
- Built a **timezone-aware notification engine** sending multi-stage email reminders (30/15/7/3/1 days) with user-configurable intervals and **catch-up after downtime**
- Guaranteed **exactly-once alert delivery** using claim-before-send database constraints, ShedLock and **retry with exponential backoff**
- Managed schema with **Flyway** and ran integration tests against a real MySQL database

---

## 13. Interview Talking Points

- **How do you track whether a bill was paid?** Every due date is a billing period row with status `PENDING`, `PAID` or `MISSED`. The user marks it; labels like Overdue and Awaiting confirmation are computed from the status and the due date, so they're never out of date.
- **What happens if the user marks the wrong status?** They can correct it. Every change is saved in a history table, and corrections never move due dates a second time.
- **How do you avoid sending the same alert twice?** The job inserts a `PENDING` row under a unique key `(billing_period_id, type, days_before)` *before* sending. If another run already inserted it, the insert fails and that run skips it.
- **What if the server was down when a reminder was due?** The job sends the smallest reminder threshold that is ≥ the days left, so a missed 30-day reminder still goes out on day 28. Only one email is sent, not a burst.
- **How do the scheduled jobs avoid double work?** One ShedLock lock per run, and each email is claimed by a unique row before it is sent, so overlapping or repeated runs (timer + manual trigger) are safe.
- **What if the email service is down?** The row is marked `FAILED` and retried at 15 min, 1 h, 4 h and 12 h. Retries stop once the reminder is no longer useful.
- **How do you handle month-end dates?** Due dates are computed from the start date plus N cycles, so Jan 31 gives Feb 28 and then Mar 31, without drifting to the 28th.
- **Why refresh tokens?** Access tokens are short-lived and kept in memory, which limits XSS damage. The refresh token sits in an `httpOnly` cookie, is rotated on every use and is revoked on reuse.
- **How would you scale to millions of users?** Process rows in batches with pagination, move jobs to a paid always-on scheduler, and push notifications to a message queue handled by separate worker services.

---

## Appendix: Revision History

**Revision 4**
| Change | Section |
|---|---|
| No deployment: SubTrack runs locally on one PC for client demos; hosting, Brevo, cron-job.org and Docker removed | 1, 2, 4.1, 10, 11 |
| `demo` profile, `start-demo.ps1`, `run-jobs.ps1`; optional Gmail SMTP for real emails | 10 |

**Revision 3**
| Change | Section |
|---|---|
| Per-cycle payment status (`PAID` / `MISSED`) set manually by the user, with corrections and history | 3.1, 5.1, 5.4, 6, 7.5 |
| Status dashboard listing all subscriptions with payment status, quick actions, tiles and charts | 3.3, 6 |
| `payments` table replaced by `billing_periods` + `billing_period_history` | 5 |
| Overdue nudge email for unmarked periods | 3.1, 7.2 |
| Tailwind CSS chosen; no component library | 2, 4.4 |
| ~~Free-only hosting~~ (superseded in revision 4: no deployment) | 2, 4.1, 10 |
| INR only; currency columns removed; default timezone Asia/Kolkata | 1, 5 |
| Timeline re-estimated to ~36 days | 11 |

**Revision 2**
| Change | Section |
|---|---|
| Catch-up reminder rule replaces exact-day matching | 7.2 |
| External cron + internal job endpoint for sleeping hosts | 4.1, 10 |
| Scheduler look-ahead uses the largest `days_before` | 7.2 |
| Hourly delivery at 9 AM in each user's timezone | 7.2 |
| Retry with backoff and abandonment | 7.3 |
| Insert-before-send claiming; ShedLock in MVP | 7.2 |
| Anchor-based due-date calculation | 5.3 |
| Soft delete; extra unique keys; Flyway | 5.2 |
| Refresh tokens, email verification, password reset, rate limiting | 3.1, 6, 8.1 |
| Auth phase before subscription APIs; Testcontainers instead of H2 | 9, 11 |
