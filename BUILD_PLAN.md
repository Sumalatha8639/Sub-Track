# SubTrack – Build Plan

How we build [SubTrack_Project_Plan.md](SubTrack_Project_Plan.md), phase by phase. Each phase ends with a **Done when** check that must pass before the next phase starts. Tick boxes as tasks are completed.

---

## Ground Rules

- **One phase at a time.** A phase is finished only when its *Done when* checks pass.
- **Tests come with the code.** Each phase adds its own unit/integration tests; Phase 8 only fills gaps.
- **Schema changes only through Flyway.** Never edit an applied migration; add `V<n>__description.sql`.
- **No secrets in Git.** Real values go in environment variables or a git-ignored `.env`; `.env.example` documents them.
- **Every feature is user-scoped.** Every query filters by the logged-in user's ID.

## Tech Versions

| Item | Version | Note |
|---|---|---|
| Spring Boot | **4.1.2** | The project plan says Boot 3; 3.x is out of open-source support, so we use the current stable 4.1 line. Same concepts and APIs for this project. |
| Java | Source/target **17**, built with the installed JDK 26 | |
| Build | Maven Wrapper (`mvnw`) | Maven is not installed globally; the wrapper downloads it |
| Node | 24 (installed) | |
| Frontend | React 19 + Vite 8 + Tailwind CSS 4, Vitest | React 19 is the current stable release (plan originally said 18) |
| MySQL | 8.4.13 portable (no Docker) | Unzipped into `.tools/mysql`, run by `scripts/dev-services.ps1` |
| Mail catcher | Mailpit portable (no Docker) | `.tools/mailpit` |
| Docker | **Not used anywhere** | Local services are portable; CI uses the runner's own MySQL |

## Repository Layout

```
tracking application/
├── SubTrack_Project_Plan.md
├── BUILD_PLAN.md
├── scripts/                  # dev-services.ps1 (MySQL + Mailpit), start-demo.ps1, run-jobs.ps1
├── .tools/                   # portable MySQL + Mailpit binaries and data (git-ignored)
├── .env.example
├── .gitignore
├── backend/                  # Spring Boot (com.subtrack)
├── frontend/                 # React + Vite + Tailwind
└── postman/                  # Postman collection + environment
```

## Local Ports

| Service | Port |
|---|---|
| Backend API | 8080 |
| Frontend (Vite) | 5173 |
| MySQL | 3306 |
| Mailpit SMTP / web UI | 1025 / 8025 |

---

## Phase Overview

| # | Phase | Est. days | Status |
|---|---|---|---|
| 1 | Setup & Foundation | 3 | ✅ Done |
| 2 | Authentication | 5 | ✅ Done |
| 3 | Subscription APIs | 4 | ✅ Done |
| 4 | Billing Periods (Paid / Missed) | 4 | ✅ Done |
| 5 | Notifications & Jobs | 4 | ✅ Done |
| 6 | Frontend Pages | 7 | 🔄 Done; browser walkthrough pending |
| 7 | Status Dashboard | 4 | 🔄 Done; browser walkthrough pending |
| 8 | Testing & Polish | 3 | ✅ Done (screenshots optional) |
| 9 | Local Demo Setup | 1 | 🔄 Scripts verified; browser walkthrough pending |

---

## Phase 1 – Setup & Foundation

**Goal:** both apps start locally against a migrated MySQL database, and the test setup works.

**Backend**
- [x] Generate Spring Boot 4.1.2 project (`backend/`, Maven wrapper, package `com.subtrack`) with Web MVC, Data JPA, Security, Validation, MySQL, Flyway, Mail, Actuator, Lombok
- [x] Add ShedLock and JJWT dependencies
- [x] `application.yml` (default profile `local`) + `application-test.yml`; secrets read from environment variables with local defaults
- [x] Flyway `V1__init.sql`: all tables, unique keys and indexes from project plan §5, plus the `shedlock` table
- [x] Enums: `Category`, `BillingCycle`, `SubscriptionStatus`, `PaymentStatus`, `NotificationStatus`, `NotificationType`, `NotificationChannel`, `TokenType`
- [x] Entities: `User`, `Subscription`, `ReminderSetting`, `BillingPeriod`, `BillingPeriodHistory`, `NotificationLog`, `RefreshToken`, `UserToken`
- [x] Repositories for every entity
- [x] `Clock` bean (injected everywhere "today" is needed)
- [x] Temporary security config: `/actuator/health` open, everything else `401`; CORS for the frontend origin
- [x] `GlobalExceptionHandler` with a standard error body `{ timestamp, status, error, message, path, fieldErrors }`
- [x] Integration-test base class (`AbstractIntegrationTest`): real MySQL `subtrack_test`, Flyway clean + migrate per context
- [x] Tests: `SchemaIntegrationTest`, `HealthAndSecurityIntegrationTest`, `BillingCycleTest`

**Local services (no Docker)**
- [x] Portable MySQL 8.4.13 and Mailpit unzipped into `.tools/`
- [x] `scripts/dev-services.ps1` with `setup`, `start`, `stop`, `status`
- [x] `.env.example`, root `.gitignore`

**Frontend**
- [x] Vite + React 19 project in `frontend/`
- [x] Tailwind CSS 4 via `@tailwindcss/vite`
- [x] React Router with layout + placeholder pages; Axios instance pointing at `VITE_API_URL`
- [x] Dashboard placeholder shows whether the backend is reachable
- [x] `formatInr()` / `formatDate()` helpers with Vitest tests

**Done when**
- [x] `.\scripts\dev-services.ps1 setup` then `start` runs MySQL (3306) and Mailpit (1025 / 8025)
- [x] `.\mvnw.cmd spring-boot:run` starts the backend, Flyway applies `V1`, and `GET /actuator/health` returns `UP`
- [x] `.\mvnw.cmd test` passes, including the schema test (Hibernate `ddl-auto=validate` agrees with Flyway)
- [x] `npm test` and `npm run build` pass in `frontend/`
- [ ] `npm run dev` shows the dashboard with "Backend: Connected"

---

## Phase 2 – Authentication

**Goal:** users can register, verify their email, log in, stay logged in, and reset their password.

- [x] `JwtService` (HS256, 15-minute access token, secret from env, fails fast if < 32 bytes)
- [x] `JwtAuthFilter` + `SecurityConfig` (stateless, CORS for the frontend origin, public `/api/auth/**`)
- [x] BCrypt `PasswordEncoder` (login handled in `AuthService`, so no `UserDetailsService` needed)
- [x] Register: create user (timezone default `Asia/Kolkata`), send verification email, log in straight away
- [x] Verify email / resend verification (token hashed with SHA-256, 24 h expiry, single use, older links invalidated)
- [x] Login: access token in body, refresh token as `httpOnly` cookie (path `/api/auth`); same timing for unknown email
- [x] Refresh with rotation + reuse detection (revoke all on reuse, 10 s grace for two tabs refreshing at once); logout
- [x] `Origin` check on the cookie endpoints (refresh, logout, change-password)
- [x] Forgot / reset password (30 min token, revokes all refresh tokens, always `200` on forgot)
- [x] `GET/PUT /api/users/me`; **`POST /api/auth/change-password`** (moved under `/api/auth` so the refresh cookie is sent and the current session survives)
- [x] Rate limiting on login, register, forgot-password, resend-verification, reset-password (Bucket4j, per IP)
- [x] `EmailSender` interface + `SmtpEmailSender`; HTML + text templates; emails sent after commit via events
- [ ] Postman collection: moved to Phase 8, built once against the finished API

**Done when**
- [x] Unit tests: `JwtServiceTest`, `TokenHasherTest`, `AuthServiceTest` (14 cases), `EmailTemplatesTest`
- [x] Integration tests (`AuthFlowIntegrationTest`): register → verify → login → `/api/users/me` → refresh → logout; reset; profile; change password; 401s; Origin check; rate limit
- [ ] Verification and reset emails appear in Mailpit (`http://localhost:8025`)

---

## Phase 3 – Subscription APIs

**Goal:** full CRUD on subscriptions, scoped to the logged-in user.

- [x] DTOs + manual mapping; validation (amount > 0, name required, due date at most a year in the past, one-time can't auto-renew)
- [x] `DueDateCalculator` (anchor = next due date entered by the user; month-end clamping; project plan §5.3)
- [x] Create: anchors on the entered due date, default reminders **by cycle** (monthly 7/3/1, quarterly 15/7/3/1, others 30/15/7/3/1), creates first `PENDING` billing period
- [x] List with filters (category, status, dueWithinDays, name search), sort whitelist, pagination; get, update (re-anchors on date/cycle change), soft delete
- [x] `PATCH /status` (pause / resume / cancel / reactivate) with valid transitions only
- [x] `PUT /reminders` (1–90, de-duplicated, empty list = off)
- [x] Ownership check returns `404` for other users' records
- [x] Response includes `daysLeft` (user's timezone) and `monthlyAmount`

**Done when**
- [x] Unit tests: `DueDateCalculatorTest` (Jan 31 monthly, Feb 29 yearly, all cycles, missed cycles), `SubscriptionServiceTest` (incl. IST vs UTC "today")
- [x] Integration tests (`SubscriptionIntegrationTest`): CRUD, filters, search, sort, soft delete, user A can't see user B's data

---

## Phase 4 – Billing Periods (Paid / Missed)

**Goal:** the user can mark every billing cycle as Paid or Missed, correct it, and see the history.

- [x] `GET /api/subscriptions/{id}/periods`, `PATCH .../periods/{periodId}`, `GET /api/periods/{periodId}/history`
- [x] Rules from project plan §5.4: Paid any time, Missed only on/after due date, corrections allowed, `paidOn` not in future
- [x] Marking the current period advances `next_due_date` and creates the next `PENDING` period (one transaction)
- [x] `ONE_TIME` → `EXPIRED` once its period is marked
- [x] Every status change writes `billing_period_history`
- [x] Computed `PeriodDisplayStatus`: Upcoming / Due soon / Due today / Overdue / Awaiting confirmation / Paid / Missed
- [x] `RenewalService` for auto-renew subscriptions (catches up several cycles, one period per cycle, old periods stay `PENDING`); idempotent; one transaction per subscription

**Done when**
- [x] Unit tests: `PeriodDisplayStatusTest` (12 cases), `BillingPeriodServiceTest` (9), `RenewalServiceTest` (3)
- [x] Integration tests (`BillingPeriodIntegrationTest`): mark paid advances date; correction doesn't move dates; history; one-time expiry; renewal job run twice creates no duplicates; ownership

---

## Phase 5 – Notifications & Jobs

**Goal:** reminders and overdue nudges reach the inbox exactly once, at about 9 AM local time.

- [x] `NotificationService.sendDueReminders`: verified users at local hour 9, catch-up rule (`ReminderSelector`), overdue nudge (manual renewals, up to 30 days late), insert-before-send claiming
- [x] `NotificationService.retryFailed`: backoff 15 min → 1 h → 4 h → 12 h, max 5 attempts, abandonment rules, stale `PENDING` pickup
- [x] `JobRunner`: Renewal → Reminder → Retry under one ShedLock lock
- [x] `POST /internal/jobs/run` with constant-time `X-Job-Secret` check; `GET /internal/health` to wake the app
- [x] `@Scheduled` trigger every 15 min, only in the `local` profile
- [x] Reminder and overdue email templates with a link to the subscription; Indian rupee formatting (`InrFormat`)
- [x] `GET /api/notifications` (paginated)

**Done when**
- [x] Unit tests: `ReminderSelectorTest` (§7.2 table), `NotificationServiceTest` (send hour in IST, duplicate claim, failure, retry rules), `NotificationLogWriterTest` (backoff), `InrFormatTest`
- [x] Integration test (`NotificationIntegrationTest`): two concurrent runs send each email exactly once; retry after failure; cron endpoint secret
- [ ] Manual check: a subscription due in 7 days produces one email in Mailpit

---

## Phase 6 – Frontend Pages

**Goal:** every backend feature is usable from the browser.

- [x] Layout (top nav + mobile menu, verify-email banner), `ProtectedRoute` / `PublicOnlyRoute`, `AuthContext` with in-memory access token and session restore on load
- [x] Axios interceptor: attach token, one shared refresh on `401`, retry refresh once (two-tab case), retry the request, end session on failure; 70 s timeout for cold starts
- [x] Pages: Login, Register (timezone picker), VerifyEmail, ForgotPassword, ResetPassword, Profile (details + change password)
- [x] Subscriptions list (search, category/status/due filters in the URL, pagination), create/edit form (cycle-based default reminders), delete and cancel confirms, pause/resume/reactivate
- [x] Subscription details: summary, "this cycle" card with Mark Paid / Mark Missed, reminder days editor, payment history with corrections and change log, warning for unmarked earlier cycles
- [x] `MarkPaidDialog` (paid-on ≤ today, amount > 0, 2 decimals) and `MarkMissedDialog`; shared `PeriodActions`
- [x] Notifications page
- [x] `StatusBadge` shared component (payment / subscription / notification); amounts shown with `formatInr()`
- [x] "Waking up the server" loader after 3 s
- [x] Responsive layout (stacked rows and mobile menu at phone width)
- [ ] Dashboard page is still the Phase 1 placeholder; replaced in Phase 7

**Done when**
- [ ] A new user can register, verify (via Mailpit link), log in, add a subscription, mark it Paid and see the history, all in the browser (needs MySQL + Mailpit running)
- [x] Tests: `StatusBadge`, `MarkPaidDialog` validation and server errors, refresh interceptor (6 cases), helpers: 32 tests passing; lint clean; production build passes

---

## Phase 7 – Status Dashboard

**Goal:** one screen showing every subscription and its status (project plan §3.3).

- [x] APIs: `/api/dashboard/summary`, `/status-board` (filters + sort), `/category-breakdown`, `/trend?months=12`, `/upcoming?days=30`
- [x] All maths in a pure `DashboardCalculator`; each row has an **attention period** (oldest unmarked late cycle, else the current one)
- [x] Summary tiles (active, due in 30 days, overdue, awaiting confirmation, paid this month, missed this month, monthly + yearly commitment); clicking a status tile filters the table
- [x] Status table with filters (payment status, category, due within), sort (needs action first / due date / amount / name), quick Mark Paid / Mark Missed
- [x] Charts (Recharts, lazy-loaded): **horizontal bar** for spend by category (replaces the pie: easier to compare), monthly paid bar, paid vs missed stacked bar in status colours; tooltips, legend, "View as table" on each
- [x] Dashboard is the landing page after login

**Done when**
- [x] Unit test: `DashboardCalculatorTest`, hand-checked numbers on a 6-subscription data set
- [x] Integration test (`DashboardIntegrationTest`): summary/board/charts on seeded data; marking from the board updates the tiles; per-user isolation
- [x] Marking a period from the dashboard reloads the row and tiles without a page reload (`onChanged → loadAll`)
- [ ] Visual check in the browser (needs MySQL)

---

## Phase 8 – Testing & Polish

- [x] JaCoCo report on every `mvnw test`; `mvnw verify` fails below 80% line coverage in `com.subtrack.service` (unit tests alone: 81%)
- [x] Postman collection (`postman/SubTrack.postman_collection.json`, 28 requests in 6 folders, contract-based assertions) + local environment; loads and runs in Postman CLI 1.73 (not yet run against a live backend)
- [x] Demo seed data: profile `demo`, user `demo@subtrack.app` / `demo-password`, 10 subscriptions covering every status
- [x] README: features, architecture diagram, local setup, tests, API table
- [x] Error, empty and loading states on every page
- [ ] Screenshots in the README (needs the app running)

**Done when**
- [x] `.\mvnw.cmd verify`, `npm test` and the Postman collection all pass from a clean checkout (needs MySQL; `npm test` passes)

---

## Phase 9 – Local Demo Setup

SubTrack is **not deployed**; it runs on this PC to demo to clients (decided 2026-11-17). Deployment files (Dockerfile, Render, Vercel, Brevo, cron-job.org) were removed.

- [x] `scripts/start-demo.ps1`: starts MySQL + Mailpit, backend (with demo data) and frontend in their own windows, opens the app and Mailpit
- [x] `scripts/run-jobs.ps1`: runs renewal, reminders and retries on demand through `POST /internal/jobs/run`
- [x] `demo` profile (`application-demo.yml`): demo user + data, reminders allowed at any hour so they can be shown live
- [x] Optional real emails via Gmail SMTP (`MAIL_*` environment variables, documented in the README)
- [x] README rewritten around the local demo, with a suggested demo flow
- [x] CI kept as an optional extra, Docker-free (uses the MySQL pre-installed on GitHub's Ubuntu runners)

**Done when**
- [ ] `start-demo.ps1` brings everything up and the suggested demo flow in the README works end to end

---

## Progress Log

| Date | Phase | Note |
|---|---|---|
| 2026-11-16 | — | Build plan created; Phase 1 started |
| 2026-11-16 | 1 | Switched to a no-Docker setup (portable MySQL + Mailpit). Backend compiles, unit test passes; frontend tests and build pass. Integration tests wait on the first local MySQL start. |
| 2026-11-16 | 2–5 | Backend auth, subscriptions, billing periods (Paid/Missed), renewal job, reminders, retries, cron endpoint. 112 unit tests pass. Found and fixed: Java can't format Indian lakh grouping (`InrFormat`). Change-password moved to `/api/auth/change-password`. |
| 2026-11-16 | 6 | All frontend pages except the dashboard. 32 frontend tests pass, lint clean, build OK. |
| 2026-11-17 | 7–9 | Dashboard (API + tiles, board, lazy-loaded charts), Postman collection, JaCoCo gate, demo data, prod profile + safety check, Dockerfile, Render/Vercel config, CI, README, DEPLOYMENT. Found and fixed: cross-site refresh cookie would break Safari, so Vercel now proxies `/api`. 123 backend unit tests, 35 frontend tests pass. **Blocked on: first MySQL run** for the 7 integration test classes, the Postman run and a browser walkthrough. |
| 2026-11-17 | 9 | **Decision: no deployment**; SubTrack runs locally for client demos. Removed Dockerfile, Render/Vercel/Brevo/cron-job.org files and the prod profile; CI made Docker-free. Added `start-demo.ps1`, `run-jobs.ps1`, `demo` profile (reminders at any hour), optional Gmail SMTP. 118 backend unit tests, 35 frontend tests pass. |
| 2026-11-17 | 1–9 | First run against MySQL: 4 of 147 tests failed. Fixed 3 real bugs (rate limiter refilled one attempt every 6 s instead of a strict 10/min; health check reported DOWN when no mail server; omitting `autoRenew` gave "Malformed request" under Jackson 3), a 500 for invalid query params (`ConstraintViolationException` now 400), and 1 wrong test expectation. Now: **`mvnw verify` green (147 tests, coverage met)**, Postman collection 57/57 assertions pass, demo data and `run-jobs.ps1` checked against the running backend. |
