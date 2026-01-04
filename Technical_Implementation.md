# MoneyFlow+ — Technical Implementation & Design (MVP v1.0)

Last updated: 2025-11-16  
Owner: Tech Lead  
Audience: iOS Engineers, QA, Product, Design

---

## 1) Architecture Overview
- App: iOS 17+, Swift 5.9+, SwiftUI, MVVM + Repository pattern.
- Data: SwiftData (@Model) primary, Core Data fallback scaffold under a Repository abstraction.
- Services:
  - CalculationEngine: balances, committed money, available-to-spend, budgets.
  - RecurrenceEngine: compute next occurrences, generate due items, handle skips/adjustments.
  - NotificationService: schedule/cancel reminders via UserNotifications.
  - SecurityService: Keychain + LocalAuthentication + CryptoKit for encryption keys, PIN, biometrics.
  - ExportService: CSV generation and file sharing.
  - DateService: calendar/timezone helpers; month boundaries; locale formatting.
- DI: Lightweight container (protocol-first, concrete implementations injected in App bootstrap).
- Navigation: SwiftUI NavigationStack per tab + Router helpers.
- State: ViewModels using Observable + @StateObject/@ObservedObject; @Query for SwiftData where suitable.
- Feature Flags: Simple in-app toggles (UserDefaults/SwiftData) for optional reservations, etc.

---

## 2) Module & Folder Structure
```
MoneyFlowPlus/
  App/
    MoneyFlowPlusApp.swift
    AppRouter.swift
    DIContainer.swift
  Core/
    Models/ (SwiftData @Model & enums)
    Persistence/ (SwiftDataContainer, CoreDataFallback)
    Repositories/
      Protocols/
      Impl/
    Services/
      CalculationEngine/
      RecurrenceEngine/
      NotificationService/
      SecurityService/
      ExportService/
      DateService/
    Utils/
      Logging, Result, Errors, Extensions, Formatters
  Features/
    Onboarding/
    Accounts/
    Transactions/
    Recurring/
    Budgets/
    Dashboard/
    Insights/
    Settings/
  UI/
    Components/ (Buttons, Inputs, Keypad, Cards, Charts wrappers)
    DesignSystem/ (Colors, Typography, Spacing, Icons)
  Tests/
    Unit/
    UI/
  Resources/
    Assets.xcassets/
    Localizations/ (Phase 2)
```

---

## 3) Data Model (SwiftData) + Fallback Strategy

### 3.1 Entities (from PRD §6.2)
- Account, Transaction, Category, Budget, RecurringItem (as specified).
- Enums:
  - AccountType: cash | bank | card | wallet
  - TransactionType: income | expense | transfer
  - CategoryType: income | expense
  - RecurringFrequency: weekly | biweekly | monthly | custom(days:Int)

Key constraints:
- `Account.currentBalance` is derived; persist cached value for performance but recompute on writes to related transactions.
- `Transaction.linkedTransaction` used for transfer pairs; enforce bidirectional integrity.
- `Transaction.isDeleted` + `deletedAt` for soft delete; purge job after 30 days.
- `Category.isDefault` non-deletable; allow `isHidden`.
- `RecurringItem.nextOccurrence` maintained by RecurrenceEngine; `isPaused` gating.

### 3.2 Persistence
- SwiftData:
  - Define `ModelContainer` with all @Model types; enable encryption at rest (iOS 17+).
  - Migrations: start with v1 schema; add `SchemaV2` scaffolding pattern for Phase 2.
  - Seeding: On first launch, transaction in `AppBootstrap` to insert default categories and any starter data.
- Core Data Fallback (scaffold)
  - Mirror entities and relationships in `.xcdatamodeld`.
  - Repository implementations behind protocols allow swapping if SwiftData regressions occur.
  - Feature flag to force fallback build if needed.

---

## 4) Repositories (Protocols)

```swift
protocol AccountRepository {
    func create(_ input: NewAccount) async throws -> Account
    func update(_ account: Account, with changes: AccountChanges) async throws
    func archive(_ account: Account) async throws
    func unarchive(_ account: Account) async throws
    func fetchAll(includeArchived: Bool) -> [Account]
    func primaryAccount() -> Account?
    func setPrimary(_ account: Account) async throws
}

protocol TransactionRepository {
    func create(_ input: NewTransaction) async throws -> Transaction
    func update(_ tx: Transaction, with changes: TransactionChanges) async throws
    func softDelete(_ tx: Transaction) async throws
    func purgeDeleted(olderThan days: Int) async throws
    func fetch(query: TransactionQuery, page: Page) -> [Transaction]
}

protocol CategoryRepository {
    func seedDefaultsIfNeeded() async throws
    func create(_ input: NewCategory) async throws -> Category
    func update(_ category: Category, with changes: CategoryChanges) async throws
    func hide(_ category: Category) async throws
    func fetchAll(type: CategoryType?) -> [Category]
}

protocol BudgetRepository {
    func setBudget(for category: Category, amount: Decimal, month: Int, year: Int) async throws -> Budget
    func fetchBudget(for category: Category, month: Int, year: Int) -> Budget?
    func fetchBudgets(month: Int, year: Int) -> [Budget]
}

protocol RecurringRepository {
    func create(_ input: NewRecurringItem) async throws -> RecurringItem
    func update(_ item: RecurringItem, with changes: RecurringChanges) async throws
    func pause(_ item: RecurringItem) async throws
    func resume(_ item: RecurringItem) async throws
    func delete(_ item: RecurringItem) async throws
    func dueBetween(_ start: Date, _ end: Date) -> [RecurringItem]
}
```

Data Transfer Objects (examples):
```swift
struct NewAccount { let name: String; let type: AccountType; let currency: String; let startingBalance: Decimal; let colorHex: String?; let iconName: String? }
struct AccountChanges { var name: String?; var type: AccountType?; var currency: String?; var colorHex: String?; var iconName: String?; var displayOrder: Int? }

struct NewTransaction { let amount: Decimal; let type: TransactionType; let account: Account; let category: Category?; let date: Date; let notes: String?; let toAccount: Account?; let exchangeRate: Decimal? }
struct TransactionChanges { var amount: Decimal?; var account: Account?; var category: Category?; var date: Date?; var notes: String? }
struct TransactionQuery { var range: DateInterval?; var accounts: [Account]?; var categories: [Category]?; var types: [TransactionType]?; var includeDeleted: Bool = false }
struct Page { let limit: Int; let offset: Int }

struct NewCategory { let name: String; let type: CategoryType; let iconName: String; let colorHex: String }
struct CategoryChanges { var name: String?; var iconName: String?; var colorHex: String?; var isHidden: Bool? }

struct NewRecurringItem { let name: String; let amount: Decimal; let type: TransactionType; let frequency: RecurringFrequency; let customDays: Int?; let startDate: Date; let endDate: Date?; let account: Account; let category: Category?; let reminderDaysBefore: [Int] }
struct RecurringChanges { var name: String?; var amount: Decimal?; var frequency: RecurringFrequency?; var customDays: Int?; var endDate: Date?; var isPaused: Bool?; var reminderDaysBefore: [Int]?; var account: Account?; var category: Category? }
```

---

## 5) Core Business Logic

### 5.1 Calculation Engine
Inputs:
- Accounts, Transactions (filtered by month), Recurring bills (next occurrence in [today, endOfMonth)), Budgets.

Outputs:
- currentBalance(account), totalBalance, committedMoney, availableToSpend, budgetProgress.

Pseudocode:
```swift
func currentBalance(for account: Account, transactions: [Transaction]) -> Decimal {
    let inc = transactions.filter { $0.account == account && $0.type == .income }.sum(\.amount)
    let exp = transactions.filter { $0.account == account && $0.type == .expense }.sum(\.amount)
    let inT = transactions.filter { $0.toAccount == account && $0.type == .transfer }.sum(\.amount)
    let outT = transactions.filter { $0.account == account && $0.type == .transfer }.sum(\.amount)
    return account.startingBalance + inc - exp + inT - outT
}

func committedMoney(bills: [RecurringItem], today: Date, endOfMonth: Date) -> Decimal {
    bills
      .filter { !$0.isPaused && $0.type == .expense && $0.nextOccurrence >= today && $0.nextOccurrence <= endOfMonth }
      .sum(\.amount)
}

func availableToSpend(totalBalance: Decimal, committed: Decimal, reservedBudget: Decimal?) -> Decimal {
    totalBalance - committed - (reservedBudget ?? 0)
}
```

Performance:
- Maintain incremental aggregates per account/month (e.g., cached totals) and update on transaction mutations to meet <0.1s recalculation.
- Use SwiftData `@Transient` or dedicated Aggregate entity for month/category totals.

### 5.2 Recurrence Engine
- On app start/foreground and via BGTask (background fetch), compute due items:
  - For each active item, if `nextOccurrence <= now && not generated`, enqueue notification: “Due today. Mark as paid/received?”
  - On confirm: create Transaction, update `lastGenerated`, recompute `nextOccurrence`.
  - On skip: only advance `nextOccurrence`.
  - On adjust: create Transaction with edited amount, advance `nextOccurrence`.
- Next occurrence rules:
  - Weekly: +7 days from last schedule point.
  - Biweekly: +14 days.
  - Monthly: same day-of-month; if missing (e.g., 31st), clamp to last day of month.
  - Custom: +customDays.
- Store `nextOccurrence` in entity; DateService provides month boundaries and locale-safe ops.

### 5.3 Soft Delete & Purge
- `Transaction.isDeleted = true; deletedAt = now`.
- Purge job (on app start/foreground weekly): delete any soft-deleted tx with `deletedAt < now - 30d`.

### 5.4 Transfers with FX
- If same currency: one debit + one credit, equal amounts, link each other.
- If cross-currency: require `exchangeRate`; compute `toAmount = amount * rate`; store rate on both legs; ensure linked integrity.

---

## 6) UI/UX Implementation

### 6.1 Design System
- Color palette + semantic tokens (background, surface, text, positive/negative/info).
- Typography: Title, Headline, Body, Caption with Dynamic Type.
- Spacing, corner radius, shadows; accessible contrast.
- Components: PrimaryButton, SecondaryButton, KeypadView, CardView, ProgressBar, ChartView (Swift Charts wrapper), ListRow, Tag, EmptyStateView.

### 6.2 Navigation
- Tab bar with 5 tabs: Dashboard, Accounts, Transactions, Insights, Settings.
- Global FAB for quick-add transaction (overlay using ZStack).
- Deep-links for notifications (open bill/income confirm sheet).

### 6.3 Key Screens (MVP)
- Onboarding: value prop → add first account → quick-add demo → app lock prompt → dashboard.
- Dashboard: header, overview card (Total/Committed/Available), quick actions, spending summary, upcoming bills (7 days), recent tx.
- Accounts: list, create/edit, archive/unarchive.
- Transactions: quick-add sheet; history with filters; edit/delete.
- Recurring: list, create/edit, pause/resume; confirm due; reminders.
- Budgets: set per category; status list; alerts.
- Insights: category spend chart, month-over-month, biggest expense.
- Settings: security, categories, export CSV, archived accounts, about.

---

## 7) Security & Privacy
- Keychain:
  - Store encryption key reference (CryptoKit-generated), PIN hash/salt.
  - Access control with biometrics when enabled (kSecAccessControlBiometryCurrentSet).
- Encryption at rest:
  - Sensitive fields (notes, transaction amounts if required by policy) encrypted before persistence; otherwise rely on iOS-provided NSFileProtectionComplete for database file.
- App Lock:
  - Timer: app moves to background → start timer; on >60s, require auth on foreground.
  - LAContext evaluatePolicy; fall back to PIN; 3 failed attempts → require reset (clear PIN, keep data).
- Privacy:
  - No network sync in MVP; no analytics SDKs; local telemetry only (for QA).

---

## 8) Notifications
- Request authorization on first recurring item setup or via onboarding prompt for bills.
- Schedule notifications for bills: 3 days, 1 day, day-of; cancel on paid/paused/delete.
- Handle notification response to present confirmation sheet and create transaction.
- Use UNUserNotificationCenter with category actions (Confirm, Skip, Adjust).

---

## 9) Export (CSV)
- Generate CSV for Transactions and Accounts per PRD.
- Streaming writer for large datasets; write to temp file; present UIActivityViewController via UIViewControllerRepresentable.
- Validate UTF-8; escape commas/quotes/newlines.

---

## 10) Performance Targets & Strategies
- Cold start < 2s: minimize work in App init; lazy-load heavy services; defer seeding after first frame.
- List performance: use @Query paging; use Identifiable models; limit view recomputes; precompute aggregates.
- Calculation latency < 100ms: maintain incremental aggregates and memoize by month/account.
- Charts < 0.5s: downsample for >5k points; reuse chart state.

---

## 11) Testing Strategy
- Unit (70%+ logic): CalculationEngine, RecurrenceEngine, Repositories (in-memory + SwiftData).
- UI tests: onboarding, add account → add tx → dashboard update; create bill → mark paid; set budget → exceed → alert; export flow.
- Property-based tests for date/recurrence; boundary tests (month ends, leap years).
- Fixtures: factories for models; seed large datasets (10k+ tx) for perf tests.

---

## 12) Project Setup & Conventions
- SwiftLint + SwiftFormat; CI enforces.
- Naming per Clean Code guidelines; no 1–2 char identifiers; explicit types on public APIs.
- Folder-by-feature inside `Features/`; shared in `Core/` and `UI/`.
- Error handling: define `AppError` enum; avoid silent catches; surface user-friendly messages.
- Logging: OSLog categories (perf, persistence, security).
- Git: trunk-based dev; feature branches + PR reviews; semantic commits; conventional releases.

---

## 13) Migrations & Data Integrity
- Schema versioning: `ModelContainer` with explicit schema versions; migration tests.
- Soft delete purge job weekly.
- Archive rules enforced at repo layer (no archive if uncommitted recurring).
- Default categories seeding idempotent.
- FX transfers store explicit rate and computed destination amount; avoid retroactive recalculation.

---

## 14) Open Questions & Decisions
- Multi-currency in MVP: Only manual exchange rate entry for transfers; balances reported per account currency; Total Balance aggregated in primary currency? MVP: sum only same-currency accounts; cross-currency total postponed to Phase 2.
- Budget Reservation toggle in MVP dashboard: PRD marks as optional; implement UI toggle with zero default; reservation logic present in engine behind flag.
- Overall monthly budget (in addition to per-category): MVP includes basic overall budget; reservation computation = overallBudget - spentThisMonth (min 0).

---

## 15) Definition of Done (per feature)
- Meets PRD acceptance criteria.
- Unit/UI tests added and passing; coverage contributes toward 70% target.
- No new lint violations; accessibility checks pass.
- Performance within targets on reference devices.
- Feature flags set appropriately; no crashers in smoke test.
- Docs updated (this file + user-facing Help where relevant).

---

## 16) Appendix
- PRD reference: `MoneyFlow_Plus_PRD_Enhanced.md`
- Example CSV schema (PRD §6.5)
- Design assets list (PRD §13.B)
- Release criteria (PRD §10.2)



