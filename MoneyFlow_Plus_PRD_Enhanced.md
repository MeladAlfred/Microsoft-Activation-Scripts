# PRODUCT REQUIREMENTS DOCUMENT (PRD)

## MoneyFlow+ — Personal Cashflow Management App

**Platform:** iOS (iPhone-first, offline-first)  
**Version:** 1.0 MVP  
**Document Owner:** Melad Alfred (Corporate Services Director / Product Owner)  
**Audience:** Mobile Engineering, Backend Engineering, UI/UX Team, QA  
**Last Updated:** November 2025

---

## 1. EXECUTIVE SUMMARY

**What we're building:** A simple, powerful cashflow tracker that shows users exactly how much money they can safely spend today.

**Why it matters:** Most people struggle with the gap between their bank balance and what they can actually spend. MoneyFlow+ solves this by accounting for upcoming bills and giving real-time clarity.

**MVP Timeline:** 12-16 weeks from kickoff to App Store submission

**Core Innovation:** The "Available to Spend" engine that factors in upcoming commitments, not just current balance.

---

## 2. PRODUCT VISION

### 2.1 The Problem

Users today face:
- Money scattered across cash, cards, and banks with no unified view
- Uncertainty about what's truly safe to spend
- Surprise bills that derail their month
- Anxiety from not knowing if they're on track financially

### 2.2 The Solution

MoneyFlow+ gives users:
- **One number that matters:** "Available to Spend Today"
- All money pockets unified in one place
- Automatic bill tracking and forecasting
- Clear budget progress without complexity
- Complete privacy (no mandatory bank linking)

### 2.3 Success Metrics

**We'll know MVP succeeded when:**
- 60%+ of users return daily in first week
- 40%+ of users still active after 30 days
- Average 3+ transactions logged per active day
- 70%+ of users set up at least one recurring bill
- Net Promoter Score above 40

**Key behaviors to track:**
- Time to first transaction (target: under 2 minutes)
- Accounts created per user (target: 3+)
- Dashboard views per session (should be high)

### 2.4 Target Users

**Primary (MVP focus):**
- Adults aged 25–45
- Monthly salary earners
- Manage 2-5 money sources (cash + bank + cards)
- Want clarity without complexity
- Not accountants, just want control

**We're NOT targeting (in MVP):**
- Business expense tracking
- Investment portfolio management
- Complex tax reporting needs
- Enterprise/team finance

### 2.5 Competitive Context

**Direct competitors:**
- YNAB (too complex, expensive)
- Mint (ads, privacy concerns, requires linking)
- Goodbudget (outdated UI)
- Spendee (feature bloat)

**Our advantages:**
- Simpler than YNAB, smarter than simple trackers
- Offline-first (no forced bank connection)
- "Available to Spend" clarity (unique angle)
- Modern iOS-native experience
- Privacy-focused

**Key insight:** Most apps either oversimplify (just expense tracking) or overcomplicate (full accounting). We occupy the sweet spot: intelligent but approachable.

---

## 3. MVP SCOPE

### What's IN (v1.0)
✅ Accounts (money pockets)  
✅ Transactions (income/expense/transfers)  
✅ Recurring income & bills  
✅ Categories & budgets  
✅ Dashboard with "Available to Spend"  
✅ FaceID security  
✅ Offline-first local storage  
✅ CSV export  

### What's OUT (future phases)
❌ Cloud sync (Phase 2)  
❌ Bank account linking (Phase 3)  
❌ Shared accounts (Phase 3)  
❌ AI insights (Phase 3)  
❌ Investment tracking (never)  
❌ Bill payment (never)  

**Principle:** Ship something useful fast, iterate based on real usage.

---

## 4. FEATURE SPECIFICATIONS

---

### 4.1 ACCOUNTS ("Money Pockets")

**Purpose:** Track all sources of money in one place.

#### Fields
- **Name** (required): "Main Wallet", "Savings Account", "Credit Card"
- **Type** (required): Cash / Bank Account / Credit Card / Digital Wallet
- **Starting Balance** (required): Initial amount
- **Currency** (required): USD, EUR, EGP, etc.
- **Icon/Color** (optional): For visual distinction

#### Requirements
- Users can create unlimited accounts
- Each account shows current balance (calculated from transactions)
- Archived accounts hidden from dashboard but data preserved
- Cannot delete account with transactions (archive only)

#### User Flows

**Creating first account (onboarding):**
1. Welcome screen → "Let's add your first money pocket"
2. Select type (show icons: wallet, bank, card)
3. Enter name and starting balance
4. Done → Show dashboard with that one account

**Adding subsequent accounts:**
1. Dashboard → "+" button → "New Account"
2. Same flow as above
3. New account appears immediately in list

#### Edge Cases
- **Negative balances allowed:** For credit cards or overdrafts
- **Zero balance allowed:** For new accounts
- **Duplicate names allowed:** User might have "Wallet 1" and "Wallet 2"

---

### 4.2 TRANSACTIONS

**Purpose:** Record all money movements (spending, earning, moving between accounts).

#### Transaction Types

**1. Expense**
- Decreases account balance
- Requires category
- Most common transaction type

**2. Income**
- Increases account balance
- Optional category (defaults to "Income")

**3. Transfer**
- Moves money between two accounts
- Decreases source, increases destination
- Same currency: 1:1
- Different currency: user enters exchange rate manually

#### Fields
- **Amount** (required): Positive number
- **Type** (required): Income / Expense / Transfer
- **Account** (required): Which pocket the money comes from/to
- **Category** (required for expenses): Where the money went
- **Date & Time** (required): Defaults to now, can be edited
- **Notes** (optional): Free text, max 200 characters
- **Photo** (optional - Phase 2): Receipt attachment

#### Quick-Add Design

**Critical UX requirement:** Adding a transaction must be fast (target: under 10 seconds).

**Suggested flow:**
1. Large "+" FAB on dashboard
2. Tap → Bottom sheet appears
3. Big number pad for amount
4. Three buttons: Expense (red) | Income (green) | Transfer (blue)
5. Select category (show last 5 used + "More")
6. Select account (defaults to primary)
7. Tap "Save"

**Smart defaults:**
- Amount field focused immediately
- Account defaults to user's most-used
- Date defaults to now
- Category remembers last selection per transaction type

#### Transaction History

**Display:**
- Grouped by date (Today, Yesterday, This Week, etc.)
- Show: amount, category icon, account name, time
- Color coding: green for income, red for expenses, blue for transfers
- Swipe actions: Edit | Delete

**Filters:**
- Date range picker
- Account selector
- Category selector
- Type selector
- Can combine filters

#### Editing/Deleting
- **Edit:** Opens same form, pre-filled
- **Delete:** Confirmation dialog, "This will affect your balance. Delete anyway?"
- **Soft delete:** Keep in database with `deleted_at` flag for 30 days, then purge

---

### 4.3 CATEGORIES & BUDGETS

#### Default Categories (Pre-loaded)

**Expense Categories:**
- 🏠 Housing (rent, utilities)
- 🍔 Food & Dining
- 🚗 Transportation
- 🛒 Groceries
- 👕 Shopping
- 🏥 Healthcare
- 🎬 Entertainment
- 💰 Bills & Utilities
- 📚 Education
- 🎁 Gifts
- ✈️ Travel
- 💼 Other

**Income Categories:**
- 💵 Salary
- 🎯 Bonus
- 📈 Investment
- 🎁 Gift
- 💼 Other Income

#### Custom Categories
- Users can add new categories
- Cannot delete default categories (can hide them)
- Each category has name + icon (from preset list)

#### Budgets

**Monthly Budget Setting:**
- Set budget per category (e.g., "Food: $400/month")
- Set overall monthly spending limit (optional)

**Budget Display:**
- Progress bar: Used / Total
- Percentage and dollar amount
- Color coding:
  - Green: Under 75%
  - Yellow: 75-100%
  - Red: Over 100%

**Alerts:**
- Show warning when category hits 80%
- Show alert when exceeds 100%
- Optional push notification (user can disable)

---

### 4.4 RECURRING INCOME

**Purpose:** Automatically account for expected regular income (salary, interest, etc.).

#### Fields
- **Name** (required): "Monthly Salary", "Freelance Gig", etc.
- **Amount** (required): Fixed amount per occurrence
- **Account** (required): Where money goes
- **Category** (optional): Defaults to "Salary"
- **Frequency** (required): 
  - Weekly (every 7 days)
  - Bi-weekly (every 14 days)
  - Monthly (same date each month)
  - Custom interval in days
- **Start Date** (required): When this begins
- **End Date** (optional): When this stops

#### Behavior

**Auto-generation:**
- System calculates next occurrence date
- On that date, shows notification: "Salary due today - Mark as received?"
- User can:
  - ✅ Confirm → Creates actual transaction
  - ⏭️ Skip this one → Moves to next occurrence
  - ✏️ Adjust amount → Creates transaction with edited amount

**Forecast Integration:**
- Future occurrences appear in "Expected Income" on dashboard
- Used in "Available to Spend" calculation (if enabled by user)

#### Edge Cases
- **Monthly on 31st:** If month has 30 days, use last day of month
- **Paused recurring:** User can pause/resume without deleting
- **Deleted recurring:** Stops generating future occurrences, past transactions remain

---

### 4.5 RECURRING BILLS

**Purpose:** Track expected regular expenses (rent, subscriptions, utilities).

**Structure:** Identical to Recurring Income, but:
- Decreases balance instead of increasing
- Counts toward "Committed Money"
- Higher notification priority

#### Additional Features
- **Reminder timing:** 3 days before, 1 day before, day of (user configurable)
- **Mark as paid:** User confirms bill was paid → creates transaction
- **Over/Under payment:** User can adjust amount when confirming

**Critical:** This is key to "Available to Spend" calculation.

---

### 4.6 DASHBOARD

**Purpose:** Single screen showing complete financial picture.

#### Layout (Top to Bottom)

**1. Header**
- "Good morning, [Name]" or "Hi [Name]"
- Current date

**2. Financial Overview Card**

```
┌─────────────────────────────────┐
│  Total Balance                  │
│  $4,850.00                     │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━   │
│  Committed This Month           │
│  -$1,200.00                    │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━   │
│  💰 Available to Spend          │
│  $2,350.00                     │
└─────────────────────────────────┘
```

**3. Quick Actions**
- Add Transaction (large primary button)
- Add Recurring Bill
- View All Accounts

**4. This Month's Spending**
- Total spent this month
- Category breakdown (horizontal bar chart or donut)
- Comparison vs. last month ("↑ 15% more than last month")

**5. Upcoming Bills** (next 7 days)
- List of due bills with amounts
- Tap to mark as paid

**6. Recent Transactions** (last 5)
- Quick preview with "View All" button

#### "Available to Spend" Calculation

**The Formula:**
```
Available to Spend = 
  Total Balance 
  - Uncommitted Bills (remaining this month)
  - Budget Reservations (optional, user toggles)
```

**Detailed Example:**

**Scenario:**
- Today: November 16
- Total Balance: $4,850
- Recurring Bills Remaining This Month:
  - Rent: $800 (due Nov 25)
  - Phone: $50 (due Nov 20)
  - Utilities: $100 (due Nov 28)
  - Netflix: $15 (due Nov 18)
- Budget Reservation Mode: OFF

**Calculation:**
```
Total Balance:           $4,850
Uncommitted Bills:      -$  965  (800+50+100+15)
─────────────────────────────────
Available to Spend:     $3,885
```

**If user already paid rent:**
```
Total Balance:           $4,050  (reduced by $800)
Uncommitted Bills:      -$  165  (50+100+15 only)
─────────────────────────────────
Available to Spend:     $3,885  (same result!)
```

**With Budget Reservation ON:**
```
Total Balance:           $4,850
Uncommitted Bills:      -$  965
Budget Reserved:        -$1,200  (user's monthly budget - already spent)
─────────────────────────────────
Available to Spend:     $2,685
```

**Edge Cases:**
- Negative "Available to Spend" → Show in red with warning
- No bills set up → Available = Total Balance
- Mid-month start → Only count bills from today forward

---

### 4.7 INSIGHTS (Basic MVP)

**Purpose:** Help users understand spending patterns.

#### MVP Insights (Keep Simple)

**1. Spending by Category (This Month)**
- Donut chart or horizontal bars
- Top 3 categories highlighted
- Tap category → See transactions

**2. Monthly Comparison**
- This month vs. last month total
- Simple percentage change
- Green if spending less, red if more

**3. Biggest Expense This Month**
- Single transaction highlight
- "Your biggest expense: $450 at Furniture Store"

**4. Budget Status**
- Categories on track vs. over budget
- Simple list with progress bars

**That's it for MVP.** No AI, no predictions, no trends. Just clear, useful facts.

---

### 4.8 SECURITY

#### App Lock
- **On First Launch:** "Want to protect your data with FaceID?"
- **Options:**
  - FaceID / TouchID (if available)
  - 4-digit PIN (if biometrics unavailable)
  - Skip (not recommended, show warning)

#### Lock Behavior
- **When triggered:** Every time app comes to foreground after 1+ minute in background
- **Failed attempts:** After 3 failed PIN attempts, show "Forgot PIN?" → Requires re-setup
- **Emergency access:** Cannot bypass (data security priority)

#### Data Security
- **Sensitive data encrypted:** All amounts, account balances, transaction details
- **Use iOS Keychain:** For PIN and encryption keys
- **No cloud backup by default:** User data stays on device (Phase 2: optional iCloud sync)

---

### 4.9 DATA STORAGE

#### Technology
- **Primary:** SwiftData (iOS 17+)
- **Fallback:** Core Data (if SwiftData issues arise)
- **Local-first:** Everything works offline

#### Backup & Export
- **CSV Export:**
  - Transactions: Date, Type, Amount, Category, Account, Notes
  - Accounts: Name, Type, Current Balance
  - Format: Standard CSV, UTF-8, compatible with Excel/Sheets

- **Future:** iCloud sync (Phase 2), full backup/restore

---

## 5. USER STORIES & ACCEPTANCE CRITERIA

### EPIC 1: Account Management

**US 1.1 — Create Account**
> As a user, I want to create accounts for my cash, bank, and cards so I can track all my money in one place.

**Acceptance Criteria:**
- [ ] User can select account type from predefined list
- [ ] User must enter account name and starting balance
- [ ] User can select currency (defaults to device locale)
- [ ] Created account appears immediately on dashboard
- [ ] Account balance equals starting balance until transactions added

---

**US 1.2 — Edit Account**
> As a user, I want to edit my account details so I can correct mistakes or update information.

**Acceptance Criteria:**
- [ ] User can edit name, type, and currency
- [ ] Starting balance cannot be edited (to preserve transaction integrity)
- [ ] Changes reflect immediately across app
- [ ] Edit history not tracked in MVP

---

**US 1.3 — Archive Account**
> As a user, I want to archive old accounts so they don't clutter my view.

**Acceptance Criteria:**
- [ ] Archived accounts hidden from dashboard and dropdowns
- [ ] Cannot archive account if it has uncommitted recurring items
- [ ] All historical transactions preserved
- [ ] Can view archived accounts in settings
- [ ] Can unarchive if needed

---

### EPIC 2: Transactions

**US 2.1 — Add Expense**
> As a user, I want to quickly log expenses so I know where my money goes.

**Acceptance Criteria:**
- [ ] Amount, account, and category required
- [ ] Date defaults to current time
- [ ] Transaction saves in under 1 second
- [ ] Account balance updates immediately
- [ ] Transaction appears in history list instantly

---

**US 2.2 — Add Income**
> As a user, I want to record income so I know when money comes in.

**Acceptance Criteria:**
- [ ] Amount and account required
- [ ] Category optional (defaults to "Income")
- [ ] Increases selected account balance
- [ ] Appears in transaction history with green indicator

---

**US 2.3 — Transfer Between Accounts**
> As a user, I want to move money between my accounts so I can manage my cash flow.

**Acceptance Criteria:**
- [ ] Select source and destination accounts
- [ ] Enter amount
- [ ] If same currency: 1:1 transfer
- [ ] If different currency: user enters exchange rate
- [ ] Source decreases, destination increases by exact amounts
- [ ] Creates linked transaction record (both sides reference each other)

---

**US 2.4 — View Transaction History**
> As a user, I want to see all my past transactions so I can review my activity.

**Acceptance Criteria:**
- [ ] Transactions grouped by date (Today, Yesterday, Earlier)
- [ ] Shows amount, category, account, time
- [ ] Color-coded by type (red/green/blue)
- [ ] Loads fast even with 1000+ transactions
- [ ] Infinite scroll or pagination

---

**US 2.5 — Filter Transactions**
> As a user, I want to filter my transaction history so I can find specific items.

**Acceptance Criteria:**
- [ ] Filter by date range (picker UI)
- [ ] Filter by account (multi-select)
- [ ] Filter by category (multi-select)
- [ ] Filter by type (income/expense/transfer)
- [ ] Filters can be combined
- [ ] Clear all filters with one tap

---

**US 2.6 — Edit Transaction**
> As a user, I want to edit transactions so I can fix mistakes.

**Acceptance Criteria:**
- [ ] Can edit amount, category, account, date, notes
- [ ] Cannot change transaction type (delete and recreate instead)
- [ ] Balance recalculates correctly
- [ ] Changes reflected across all views immediately

---

**US 2.7 — Delete Transaction**
> As a user, I want to delete transactions so I can remove errors.

**Acceptance Criteria:**
- [ ] Confirmation dialog shown
- [ ] Warns that balance will change
- [ ] Soft delete (keeps in DB for 30 days with deleted_at flag)
- [ ] Balance updates immediately
- [ ] Cannot be undone (in MVP)

---

### EPIC 3: Recurring Items

**US 3.1 — Add Recurring Income**
> As a user, I want to set up recurring income so I don't have to manually add my salary every month.

**Acceptance Criteria:**
- [ ] Can set frequency: Weekly, Bi-weekly, Monthly, Custom days
- [ ] Set start date and optional end date
- [ ] Specify amount, account, category
- [ ] System calculates next occurrence automatically
- [ ] Shows in "Expected Income" section

---

**US 3.2 — Confirm Recurring Income**
> As a user, I want to mark recurring income as received so it becomes a real transaction.

**Acceptance Criteria:**
- [ ] Notification sent on due date
- [ ] User can confirm → creates transaction with exact details
- [ ] User can skip → moves to next occurrence without creating transaction
- [ ] User can adjust amount → creates transaction with edited amount
- [ ] Next occurrence calculated automatically

---

**US 3.3 — Add Recurring Bill**
> As a user, I want to set up recurring bills so I know what's coming due.

**Acceptance Criteria:**
- [ ] Same fields as recurring income
- [ ] Shows in "Upcoming Bills" section
- [ ] Counts toward "Committed Money" calculation
- [ ] Notification sent 3 days before, 1 day before, and day of

---

**US 3.4 — Mark Bill as Paid**
> As a user, I want to mark bills as paid so my "Available to Spend" updates correctly.

**Acceptance Criteria:**
- [ ] Tap bill → "Mark as Paid" button
- [ ] Creates expense transaction
- [ ] Removes from "Uncommitted Bills"
- [ ] "Available to Spend" recalculates
- [ ] Next occurrence generated

---

**US 3.5 — Pause/Resume Recurring Item**
> As a user, I want to pause recurring items temporarily without deleting them.

**Acceptance Criteria:**
- [ ] Toggle in recurring item details
- [ ] When paused: no notifications, no forecast impact
- [ ] When resumed: recalculates next occurrence from today
- [ ] Past transactions unaffected

---

### EPIC 4: Categories & Budgets

**US 4.1 — Set Category Budget**
> As a user, I want to set monthly budgets for categories so I stay on track.

**Acceptance Criteria:**
- [ ] Enter budget amount per category
- [ ] Budget applies to current month
- [ ] Shows progress: spent / budgeted
- [ ] Visual indicator (progress bar)
- [ ] Color changes: green → yellow → red

---

**US 4.2 — View Budget Status**
> As a user, I want to see how I'm doing against my budgets.

**Acceptance Criteria:**
- [ ] Dashboard shows budget overview
- [ ] Lists categories: on track, at risk, over budget
- [ ] Tap category → see all transactions in that category
- [ ] Shows: Used $X of $Y (Z%)

---

**US 4.3 — Budget Alerts**
> As a user, I want alerts when approaching or exceeding budgets.

**Acceptance Criteria:**
- [ ] In-app notification when category hits 80%
- [ ] Warning banner when exceeds 100%
- [ ] Optional push notifications (user setting)
- [ ] Can disable per category

---

**US 4.4 — Create Custom Category**
> As a user, I want to add my own categories for specific needs.

**Acceptance Criteria:**
- [ ] Enter category name
- [ ] Select icon from preset list
- [ ] Choose type: income or expense
- [ ] Category available immediately in transaction entry

---

### EPIC 5: Dashboard & Insights

**US 5.1 — View Financial Summary**
> As a user, I want to see my total balance and available spending money at a glance.

**Acceptance Criteria:**
- [ ] Shows Total Balance (sum of all accounts)
- [ ] Shows Committed Money (remaining bills this month)
- [ ] Shows Available to Spend (calculated correctly)
- [ ] Updates in real-time as transactions added
- [ ] Tapping each section drills into details

---

**US 5.2 — View Spending Breakdown**
> As a user, I want to see where my money went this month.

**Acceptance Criteria:**
- [ ] Donut or bar chart by category
- [ ] Shows top 5 categories
- [ ] Displays amount and percentage per category
- [ ] "Other" category for remaining
- [ ] Tap category → filtered transaction list

---

**US 5.3 — Compare to Last Month**
> As a user, I want to see if I'm spending more or less than last month.

**Acceptance Criteria:**
- [ ] Shows total spending: this month vs last month
- [ ] Percentage change displayed
- [ ] Visual indicator (arrow up/down, color)
- [ ] Simple message: "You spent 12% more than last month"

---

### EPIC 6: Security & Settings

**US 6.1 — Set Up App Lock**
> As a user, I want to protect my financial data with biometrics.

**Acceptance Criteria:**
- [ ] Prompt on first launch (after onboarding)
- [ ] Options: FaceID, TouchID, or PIN
- [ ] Can skip but see warning
- [ ] Can enable/disable later in settings

---

**US 6.2 — Lock App on Background**
> As a user, I want the app to lock when I leave it.

**Acceptance Criteria:**
- [ ] App locks after 1+ minute in background
- [ ] Returns to lock screen when foregrounded
- [ ] Successful auth → returns to exact screen user was on
- [ ] Failed auth → stays on lock screen

---

**US 6.3 — Export Data**
> As a user, I want to export my data so I can back it up or analyze it elsewhere.

**Acceptance Criteria:**
- [ ] Settings → Export Data → CSV
- [ ] Generates CSV file with all transactions
- [ ] Includes accounts summary
- [ ] User can share via standard iOS share sheet
- [ ] Compatible with Excel/Google Sheets

---

## 6. TECHNICAL SPECIFICATIONS

### 6.1 Tech Stack

**iOS Application**
- **Language:** Swift 5.9+
- **UI Framework:** SwiftUI
- **Minimum iOS:** 17.0
- **Architecture:** MVVM with Repository pattern
- **Data Layer:** SwiftData (primary) or Core Data (fallback)
- **Security:** 
  - Keychain for sensitive data
  - LocalAuthentication framework for biometrics
  - CryptoKit for encryption
- **Charts:** Swift Charts framework
- **Notifications:** UserNotifications framework

**Development Tools**
- Xcode 15+
- Swift Package Manager for dependencies
- Git for version control
- TestFlight for beta distribution

**Testing**
- XCTest for unit tests
- XCUITest for UI tests
- Target: 70%+ code coverage on business logic

### 6.2 Data Models

#### Core Entities

**Account**
```swift
@Model
class Account {
    @Attribute(.unique) var id: UUID
    var name: String
    var type: AccountType // enum: cash, bank, card, wallet
    var currency: String // ISO 4217 code
    var startingBalance: Decimal
    var currentBalance: Decimal // computed from transactions
    var colorHex: String?
    var iconName: String?
    var isArchived: Bool = false
    var displayOrder: Int
    var createdAt: Date
    var updatedAt: Date
    
    @Relationship(deleteRule: .cascade)
    var transactions: [Transaction]
}
```

**Transaction**
```swift
@Model
class Transaction {
    @Attribute(.unique) var id: UUID
    var amount: Decimal
    var type: TransactionType // enum: income, expense, transfer
    var date: Date
    var notes: String?
    var isDeleted: Bool = false
    var deletedAt: Date?
    var createdAt: Date
    var updatedAt: Date
    
    @Relationship var account: Account
    @Relationship var category: Category?
    @Relationship var toAccount: Account? // for transfers
    @Relationship var linkedTransaction: Transaction? // other side of transfer
    @Relationship var recurringItem: RecurringItem? // if auto-generated
}
```

**Category**
```swift
@Model
class Category {
    @Attribute(.unique) var id: UUID
    var name: String
    var type: CategoryType // enum: income, expense
    var iconName: String
    var colorHex: String
    var isDefault: Bool // cannot delete
    var isHidden: Bool = false
    var displayOrder: Int
    
    @Relationship var budget: Budget?
}
```

**Budget**
```swift
@Model
class Budget {
    @Attribute(.unique) var id: UUID
    var amount: Decimal
    var month: Int // 1-12
    var year: Int
    
    @Relationship var category: Category
}
```

**RecurringItem**
```swift
@Model
class RecurringItem {
    @Attribute(.unique) var id: UUID
    var name: String
    var amount: Decimal
    var type: TransactionType // income or expense
    var frequency: RecurringFrequency // enum: weekly, biweekly, monthly, custom
    var customDays: Int? // if frequency is custom
    var startDate: Date
    var endDate: Date?
    var nextOccurrence: Date // calculated
    var lastGenerated: Date?
    var isPaused: Bool = false
    var reminderDaysBefore: [Int] = [3, 1, 0] // for bills
    
    @Relationship var account: Account
    @Relationship var category: Category?
}
```

### 6.3 Key Calculations

**Current Balance (per account):**
```
starting_balance 
+ sum(income transactions) 
- sum(expense transactions)
+ sum(transfers in)
- sum(transfers out)
```

**Total Balance:**
```
sum(all non-archived accounts.currentBalance)
```

**Committed Money (this month):**
```
sum(recurring_bills.amount where nextOccurrence between today and end_of_month AND not yet paid)
```

**Available to Spend:**
```
total_balance - committed_money
// Note: Budget reservation is optional toggle for future phase
```

**Budget Progress:**
```
spent_this_month = sum(expense transactions this month for category)
progress_percent = (spent_this_month / budget_amount) * 100
```

### 6.4 Performance Requirements

**App Launch:**
- Cold start: < 2 seconds
- Warm start: < 0.5 seconds

**Transaction Operations:**
- Add transaction: < 1 second
- Load transaction list (100 items): < 0.5 seconds
- Balance recalculation: < 0.1 seconds

**Dashboard Load:**
- Full dashboard render: < 1 second
- Chart generation: < 0.5 seconds

**Data Limits:**
- Support up to 50,000 transactions per user
- Support up to 50 accounts
- Support up to 100 recurring items

### 6.5 Storage & Data Management

**Local Storage:**
- SwiftData persistent container
- All data stored encrypted at rest
- Database file backed up via iOS backup (encrypted)

**Data Retention:**
- Active transactions: Forever
- Deleted transactions: 30 days, then purge
- Archived accounts: Forever (user can manually delete)

**Export Format (CSV):**
```csv
Date,Type,Amount,Category,Account,Notes
2025-11-16 14:30,Expense,45.00,Food & Dining,Main Wallet,Lunch at cafe
2025-11-15 09:00,Income,3000.00,Salary,Bank Account,Monthly salary
```

---

## 7. USER EXPERIENCE & DESIGN

### 7.1 Design Principles

1. **Clarity over cleverness** — Show exact numbers, not vague indicators
2. **Speed over features** — Fast input beats fancy animations
3. **Privacy over connectivity** — Offline-first, sync is optional
4. **Guidance over freedom** — Smart defaults, fewer decisions
5. **Native over custom** — Use iOS patterns, feel familiar

### 7.2 Key Screens & Flows

**Onboarding (First Launch)**
1. Welcome screen with value prop
2. "Let's add your first account" → Quick account setup
3. "Add a transaction to get started" → Demo quick-add
4. "Set up FaceID?" → Security prompt
5. → Dashboard

**Primary Navigation**
- Tab Bar (bottom):
  - 📊 Dashboard (default)
  - 💳 Accounts
  - 📝 Transactions
  - 📈 Insights
  - ⚙️ Settings

**Critical Flows:**

**Adding Expense (optimized):**
1. Tap "+" FAB anywhere
2. Amount keypad appears (focused)
3. Tap "Expense" (pre-selected)
4. Select category (shows last 5 used)
5. Account pre-selected to primary
6. Tap "Save" → Done (4 taps total)

**Viewing "Available to Spend" explanation:**
1. Dashboard → Tap "Available to Spend" card
2. Modal shows:
   - Total Balance: $X
   - Minus Uncommitted Bills: -$Y (list)
   - Equals Available: $Z
3. "Got it" button dismisses

### 7.3 Empty States

**No Accounts:**
- Friendly illustration
- "Let's add your first money pocket"
- Large "Add Account" button

**No Transactions:**
- "No transactions yet"
- "Tap + to add your first expense or income"
- Show example transaction for reference

**No Recurring Bills:**
- "Set up bills to see what's coming"
- "This helps calculate what's safe to spend"
- "Add Recurring Bill" button

**No Budget Set:**
- "Set budgets to track your spending goals"
- Simple explanation of how budgets work
- "Set Your First Budget" button

### 7.4 Error Handling

**Network Errors (Phase 2):**
- "You're offline — no problem! Changes will sync when connected."

**Storage Full:**
- "Device storage full — please free up space"
- Offer to export and delete old data

**Invalid Input:**
- Inline validation with helpful messages
- "Amount must be greater than 0"
- "Please select a category"

**Calculation Errors:**
- Graceful degradation
- "We couldn't calculate that — try refreshing"

---

## 8. NON-FUNCTIONAL REQUIREMENTS

### 8.1 Performance
- App opens in under 2 seconds
- All interactions feel instant (< 100ms perceived lag)
- Smooth 60fps scrolling even with large transaction lists
- Efficient battery usage (no background processing in MVP)

### 8.2 Security
- All financial data encrypted at rest
- PIN/Biometric required if user enables
- No data leaves device without explicit consent
- Secure coding practices (no hardcoded secrets, input validation)

### 8.3 Privacy
- No analytics or tracking in MVP
- No cloud sync in MVP (coming Phase 2)
- No bank account linking in MVP
- No mandatory data sharing

### 8.4 Accessibility
- Full VoiceOver support
- Dynamic Type support (text resizing)
- High contrast mode compatibility
- Minimum touch target: 44x44pt
- Color-blind friendly (don't rely on color alone)

### 8.5 Localization (Phase 2)
- MVP: English only
- Phase 2: Add Spanish, Arabic, French
- Right-to-left language support
- Currency formatting per locale
- Date formatting per locale

### 8.6 Device Support
- iPhone only (MVP)
- iOS 17.0+
- Optimized for iPhone 12 and newer
- Supports all screen sizes (SE to Pro Max)

### 8.7 Quality Standards
- Zero crashes (target: 99.9% crash-free sessions)
- No data loss scenarios
- Comprehensive unit test coverage (70%+)
- Beta testing with 50+ users before launch

---

## 9. TESTING & QA STRATEGY

### 9.1 Testing Scope

**Unit Tests (70%+ coverage)**
- All calculation logic (balances, budgets, available to spend)
- Data model validations
- Date/time handling for recurring items
- Currency conversions

**Integration Tests**
- Transaction creation flow
- Account balance updates
- Recurring item generation
- Data persistence and retrieval

**UI Tests (Key Flows)**
- Onboarding complete flow
- Add account → add transaction → view dashboard
- Create recurring bill → mark as paid
- Set budget → exceed budget → see alert
- Export data

**Manual Testing Checklist**
- [ ] All empty states display correctly
- [ ] Error messages are helpful and clear
- [ ] Biometric authentication works
- [ ] App lock triggers correctly
- [ ] Notifications fire on time
- [ ] Charts render with various data sizes
- [ ] App handles interruptions (calls, notifications)
- [ ] Data persists after force quit
- [ ] Export produces valid CSV

### 9.2 Edge Cases to Test

**Financial Calculations:**
- Negative account balances
- Very large numbers (millions)
- Very small decimals (0.001)
- Zero-value transactions
- Same-day multiple transactions
- Cross-month recurring items

**User Scenarios:**
- New user with zero data
- Power user with 10,000+ transactions
- User with 20+ accounts
- User with 50+ categories
- Mid-month app adoption
- Year-end boundary (Dec 31 → Jan 1)

**Data Integrity:**
- Delete transaction that was used in budget calculation
- Archive account with pending recurring items
- Edit transaction date to different month
- Transfer between accounts of different currencies
- Recurring item overlapping with manual transaction

---

## 10. RELEASE PLAN

### 10.1 Development Phases

**Phase 1: Foundation (Weeks 1-4)**
- Set up project architecture
- Implement data models
- Build core calculation engine
- Create reusable UI components

**Phase 2: Core Features (Weeks 5-8)**
- Account management
- Transaction CRUD
- Categories & budgets
- Dashboard with calculations

**Phase 3: Recurring & Insights (Weeks 9-10)**
- Recurring income/bills
- Notification system
- Basic insights
- Charts

**Phase 4: Polish & Security (Weeks 11-12)**
- Biometric authentication
- Onboarding flow
- Empty states
- Error handling
- CSV export

**Phase 5: Testing & Beta (Weeks 13-15)**
- Internal testing
- Bug fixes
- Beta launch (TestFlight)
- User feedback incorporation

**Phase 6: Launch Prep (Week 16)**
- App Store assets
- Final QA
- Performance optimization
- Submission

### 10.2 Success Criteria for Launch

**Before submitting to App Store:**
- [ ] Zero critical bugs
- [ ] All core user stories pass acceptance tests
- [ ] 50+ beta testers complete onboarding successfully
- [ ] Average app rating 4.0+ from beta users
- [ ] Performance metrics met (launch time, transaction speed)
- [ ] Crash-free rate > 99.5%
- [ ] Privacy policy and terms ready
- [ ] App Store listing optimized (screenshots, description, keywords)

### 10.3 Post-Launch Priorities

**Week 1-2:**
- Monitor crash reports
- Track user retention (D1, D7)
- Gather user feedback
- Fix critical issues fast

**Week 3-4:**
- Analyze user behavior (which features used most?)
- Plan Phase 2 based on real usage
- Address top user requests
- Optimize pain points

---

## 11. RISKS & MITIGATION

### 11.1 Technical Risks

**Risk: SwiftData stability issues**
- Mitigation: Keep Core Data as fallback, test extensively early
- Severity: Medium
- Likelihood: Low

**Risk: Performance degradation with large datasets**
- Mitigation: Optimize queries, add pagination, test with 10K+ transactions
- Severity: Medium
- Likelihood: Medium

**Risk: Data corruption or loss**
- Mitigation: Comprehensive data validation, regular backups, export feature
- Severity: High
- Likelihood: Low

### 11.2 Product Risks

**Risk: Users don't understand "Available to Spend" concept**
- Mitigation: Clear onboarding explanation, in-app tooltips, beta user testing
- Severity: High
- Likelihood: Medium

**Risk: Low user retention (users abandon after 1 week)**
- Mitigation: Fast onboarding, push notifications for bills, habit-building prompts
- Severity: High
- Likelihood: Medium

**Risk: Insufficient differentiation from competitors**
- Mitigation: Focus on simplicity + smart insights, emphasize privacy
- Severity: Medium
- Likelihood: Low

### 11.3 Business Risks

**Risk: Can't acquire users in crowded market**
- Mitigation: App Store optimization, word-of-mouth, target underserved niches
- Severity: Medium
- Likelihood: Medium

**Risk: No clear monetization path**
- Mitigation: Plan premium features for Phase 2 (cloud sync, insights)
- Severity: Low (not critical for MVP)
- Likelihood: Low

---

## 12. FUTURE ROADMAP (POST-MVP)

### Phase 2: Intelligence & Sync (3-4 months post-launch)
- ☁️ iCloud sync across devices
- 🎯 Savings goals with progress tracking
- 💱 Multi-currency with live exchange rates
- 🔔 Smart spending alerts ("You're spending 30% more on food this week")
- 📊 Advanced insights (trends, forecasts)
- 🎨 Custom themes and app icons

### Phase 3: AI & Collaboration (6-9 months post-launch)
- 🤝 Shared accounts (couples, families)
- 🤖 AI-powered subscription detection
- 📈 Income pattern recognition
- 💡 Personalized money-saving tips
- 🏦 Optional bank account linking (read-only)
- 📊 Financial health score

### Phase 4: Platform Expansion (12+ months)
- 📱 iPad app with enhanced charts
- ⌚ Apple Watch quick-add complication
- 💻 Mac app (Mac Catalyst)
- 🌍 International expansion

**Not Planned (Stay Focused):**
- ❌ Bill payment integration
- ❌ Investment tracking
- ❌ Credit score monitoring
- ❌ Loan calculators
- ❌ Tax preparation
- ❌ Business expense tracking

---

## 13. APPENDICES

### A. Glossary

**Account:** A money pocket (cash, bank, card, wallet)  
**Transaction:** Any movement of money (income, expense, transfer)  
**Recurring Item:** Automated regular income or bill  
**Category:** Classification for transactions (food, housing, etc.)  
**Budget:** Spending limit per category per month  
**Available to Spend:** Money safe to use after accounting for bills  
**Committed Money:** Upcoming bills due this month  
**Archive:** Hide from view without deleting  

### B. Design Assets Needed

- App icon (1024x1024)
- Launch screen
- Empty state illustrations (5)
- Category icons (15+)
- Account type icons (4)
- Success/error/warning icons
- Chart placeholders

### C. App Store Listing

**App Name:** MoneyFlow+

**Subtitle:** Know Your Money, Control Your Month

**Keywords:** budget, cashflow, finance tracker, money manager, bills, spending, wallet, salary, expense tracker, personal finance

**Description:** (See Section 9 in original PRD)

**Screenshots Needed:**
1. Dashboard with "Available to Spend"
2. Quick transaction entry
3. Spending insights chart
4. Budget progress view
5. Account overview

---

## DOCUMENT SIGN-OFF

| Role | Name | Date | Signature |
|------|------|------|-----------|
| Product Owner | Melad Alfred | _________ | _________ |
| Tech Lead | _________ | _________ | _________ |
| Design Lead | _________ | _________ | _________ |
| QA Lead | _________ | _________ | _________ |

---

**Version History**

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | Nov 2025 | Initial draft | Melad Alfred |
| 1.1 | Nov 2025 | Enhanced with calculations, flows, testing | Melad Alfred |

---

**END OF DOCUMENT**
