# MoneyFlow+ — Implementation Plan (MVP v1.0)

Last updated: 2025-11-16  
Owner: Tech Lead  
Audience: Mobile, Backend (future phases), UI/UX, QA, Product

---

## Objectives
- Deliver an offline-first iOS (iPhone-only) MVP that reliably computes “Available to Spend” and supports Accounts, Transactions, Recurring Items, Budgets, Dashboard, Insights (basic), App Lock, and CSV Export within 12–16 weeks.
- Achieve performance, reliability, and UX targets defined in the PRD.

## Scope (from PRD)
- Accounts, Transactions (Income/Expense/Transfer), Recurring Income/Bills, Categories & Budgets, Dashboard with “Available to Spend,” Basic Insights, App Lock (FaceID/TouchID/PIN), Offline-first (SwiftData), CSV export.
- Out of scope for MVP: Sync, Bank linking, Shared accounts, AI, Investments, Bill payment.

---

## High-Level Timeline (16 weeks)
- Phase 1 — Foundation (Weeks 1–4)
- Phase 2 — Core Features (Weeks 5–8)
- Phase 3 — Recurring & Insights (Weeks 9–10)
- Phase 4 — Polish & Security (Weeks 11–12)
- Phase 5 — Testing & Beta (Weeks 13–15)
- Phase 6 — Launch Prep (Week 16)

Notes:
- Operate in two-week sprints.
- Maintain a continuously shippable main branch using feature flags where needed.
- Weekly demo to stakeholders.

---

## Team & Responsibilities
- Product Owner: Scope, priorities, acceptance, stakeholder comms.
- Tech Lead: Architecture, code quality, performance, CI/CD, releases.
- iOS Engineers (2–3): Feature implementation, SwiftUI, SwiftData, Notifications.
- QA Engineer: Test planning, automation (XCTest/XCUITest), manual test passes.
- UI/UX Designer: Flows, components, design system, assets.

---

## Environments & Tooling
- Xcode 15+, iOS 17+ simulators, TestFlight.
- Swift 5.9+, SwiftUI, SwiftData (primary), Core Data fallback scaffold.
- Swift Package Manager dependencies: 
  - Swift Algorithms (optional), CryptoKit (stdlib), Swift Charts (Apple), Combine (stdlib).
- CI: GitHub Actions (build, unit/UI tests, coverage, lint, fastlane).
- Release: fastlane for signing, builds, TestFlight, App Store submission.

---

## Milestones by Phase

### Phase 1 — Foundation (Weeks 1–4)
- Project bootstrapping
  - Create Xcode project (iOS 17, SwiftUI, SwiftData).
  - Define module/folder structure: App, Features (Accounts, Transactions, Recurring, Budgets, Dashboard, Insights, Settings), Core (Models, Persistence, Repositories, Services, Utils), UI Kit (Design System, Components).
  - Set up SwiftData models per PRD (Account, Transaction, Category, Budget, RecurringItem) with migrations strategy stub and Core Data fallback skeleton.
  - Seed default categories on first launch.
- Architecture
  - MVVM + Repository pattern; DI via simple container.
  - Calculation Engine module for balances, committed money, available-to-spend, budgets.
  - Date/Time service with calendar utilities (end-of-month, next occurrence, locale/timezone handling).
- CI/CD & Quality Gates
  - GitHub Actions: build + unit tests on PR; UI tests on main nightly.
  - fastlane lanes: beta, release; store metadata scaffolding.
  - Static analysis: SwiftLint, SwiftFormat (adopt repo config).
- Performance & Telemetry (local only in MVP)
  - Instrumentation hooks for cold/warm start, transaction latency, dashboard render.

Exit Criteria:
- App builds on CI; core models compile; seed runs; calculation engine has unit tests (50%+ coverage on engine).

### Phase 2 — Core Features (Weeks 5–8)
- Accounts
  - Create/Edit/Archive account flows; computed current balance; display ordering; archive rules.
  - Account list and detail views; primary account selection.
- Transactions
  - Quick-add sheet (amount keypad, type toggle, category picker, account selection, date, notes).
  - History list with grouping, color coding, infinite scroll/pagination; filter panel (date range, account, category, type).
  - Edit/Delete with soft delete (deletedAt).
  - Transfer support with linked transactions and currency rate input for cross-currency.
- Categories & Budgets
  - Default categories, add custom category (icon picker), hide defaults.
  - Monthly budget per category, overall budget (optional), progress calculations, color thresholds.

Exit Criteria:
- All EPIC 1–2–4 user stories pass AC in internal test; dashboard shows computed balances; performance baselines met for lists and transaction creation.

### Phase 3 — Recurring & Insights (Weeks 9–10)
- Recurring Items
  - Create/Update/Pause/Delete recurring income and bills.
  - Scheduler service (on app foreground or background task) generates due items; confirmation flow to post transactions; reminders (3/1/0 days for bills).
  - Integration with “Committed Money” and dashboard.
- Insights (Basic)
  - Spending by category (Swift Charts donut/bar).
  - Monthly comparison and biggest expense.

Exit Criteria:
- EPIC 3 and EPIC 5 pass AC; notification triggers validated in dev/test; charts performant on large datasets.

### Phase 4 — Polish & Security (Weeks 11–12)
- App Lock
  - Onboarding prompt; FaceID/TouchID/PIN; lock on background > 1 minute; secure key management (Keychain + CryptoKit).
- Onboarding
  - Value prop, first account wizard, quick-add tutorial, lock prompt.
- Error handling & empty states; accessibility passes; haptics.
- CSV Export with share sheet; large-data export validation.

Exit Criteria:
- EPIC 6 pass AC; full dashboard flow polished; accessibility baseline met; export validated.

### Phase 5 — Testing & Beta (Weeks 13–15)
- Test matrix: iPhone SE → Pro Max variants, iOS 17.x.
- Unit tests to 70%+ on business logic; UI tests for critical flows.
- Bug triage/fixes; performance tuning; battery impact sanity checks.
- Beta distribution to 50+ users; feedback loop.

Exit Criteria:
- Success criteria in PRD §10.2 met; crash-free >99.5%; D1/D7 metrics instrumented (local, no third-party analytics in MVP).

### Phase 6 — Launch Prep (Week 16)
- Final QA pass; release notes; App Store assets; privacy policy/terms link.
- Feature flags defaulted appropriately; versioning; build submission.

---

## Work Breakdown Structure (WBS)

1. Foundation
   - Repo setup, CI/CD, lint/format
   - SwiftData models + migrations scaffolding
   - Repository interfaces + in-memory stub
   - Calculation engine v1 (+ unit tests)
   - Design system primitives (colors, typography, spacing)
2. Accounts
   - AccountRepository (CRUD, archive), balance computation hooks
   - UI: List, Create/Edit, Archive/Unarchive
3. Transactions
   - TransactionRepository (CRUD, queries, pagination, soft delete)
   - Transfer linking and currency handling
   - Quick-add sheet (keypad, type toggle, selectors)
   - History list + Filters + Edit/Delete
4. Categories & Budgets
   - CategoryRepository; default seeding; custom CRUD; hide defaults
   - BudgetRepository; monthly budgets; progress calc; alerts
5. Dashboard
   - Overview card (Total, Committed, Available)
   - Upcoming bills (7 days)
   - Recent transactions
   - Spending summary
6. Recurring Items & Notifications
   - RecurringRepository; scheduler service; confirmation flow
   - UNUserNotificationCenter integration; background refresh
7. Insights
   - Charts for category spend; month-over-month; biggest expense
8. Security & Settings
   - App lock; PIN UI; LAContext
   - Settings screens (manage categories, budgets, export, archived accounts)
9. Export
   - CSV generation; share sheet; large file streaming
10. QA & Release
   - Test plans; automation; beta; polish; submission

---

## Risks & Mitigations (Build-Focused)
- SwiftData instability → Maintain Core Data fallback; wrap with repositories to swap; early load testing with >10k transactions.
- Timezone/recurrence edge cases → Centralize date math in service; add extensive unit tests for month boundaries and custom intervals.
- Performance of list rendering → Use SwiftData queries + @Query where possible; pagination; diffable data sources; minimal view invalidations; precompute aggregates asynchronously.
- Security nuances → Use Keychain access group; biometrics fallback flows; encrypt sensitive fields at rest via CryptoKit; secure storage migration tests.
- Scope creep → Enforce MVP boundary; capture future items in backlog; use feature flags.

---

## Milestone Acceptance checklist (per Phase)
- Functional AC met (per PRD §5)
- Performance thresholds (§6.4, §8.1) verified on target devices
- Accessibility checks (§8.4)
- Crash/ANR: none in internal test; metrics recorded
- QA sign-off + Product sign-off

---

## Backlog (Post-MVP seeds)
- iCloud sync, goals, live FX rates, advanced insights, themes, watchOS/iPad/Mac, shared accounts, AI insights, bank linking, health score.

---

## Dependencies & Approvals
- Design assets (§13.B)
- App Store assets (§13.C)
- Legal: Privacy policy, Terms
- Apple developer program access, certificates, identifiers, profiles



