# Nexus Bank — Multi-Role Digital Banking Portal

This project is a **pure front-end (HTML + CSS + JavaScript)** banking portal with **Admin, Teller, and Customer** roles. All data is stored in the browser (**localStorage/sessionStorage**). There is **no backend server**.

---

## How the Project Works (High Level Flow)

### 1) Login (index.html)
- Select a role: **Admin / Teller / Customer**
- Credential checks:
  - Admin & Teller: `nx_staff` (pre-seeded)
  - Customer: `nx_accounts` (pre-seeded demo accounts created by Admin)
- Theme toggle: `nx_theme` (localStorage)
- On successful login, the current user is saved to `sessionStorage` as `nx_session`
- Redirect:
  - Admin → `admin.html`
  - Teller → `teller.html`
  - Customer → `customer.html`

### 2) Admin (admin.html)
Admin’s main features:
- Create new customer accounts (with an initial deposit)
- Generate and display **account number + password**
- View and search all customer accounts
- **Freeze / unfreeze accounts** based on account status
- **Global Emergency Stop** toggle:
  - Sets `nx_global_halt = "true"`
  - Blocks Teller/Customer operations (enforced in their pages)
- Stats:
  - Total accounts
  - Total deposited (sum of balances)
  - Opened today count
  - Transactions count (`nx_txns.length`)

### 3) Teller (teller.html)
Teller’s main features:
- Search by account number
- **Cash Deposit**:
  - Increases balance
  - Logs `type: "deposit"` into `nx_txns`
- **Cash Withdrawal**:
  - Decreases balance (with insufficient balance checks)
  - Logs `type: "withdrawal"` into `nx_txns`
- Teller operations are blocked when:
  - `nx_global_halt === "true"`
- Deposits/withdrawals are disabled for frozen accounts

Teller receipt modal:
- Shows completion details (time, amount, new balance, teller name)

### 4) Customer (customer.html)
Customer’s main features:
- Balance and profile UI (sidebar)
- **Send Money**:
  - Lookup recipient account number
  - Transfers update:
    - Sender balance decreases
    - Recipient balance increases
    - `nx_txns` gets two entries:
      - `transfer_out` (from sender)
      - `transfer_in` (to recipient)
  - Transfer is denied if:
    - Recipient is frozen
    - Sender is frozen
  - Receipt modal displays result (plus optional confetti)
- **Saved Payees**:
  - Stores `beneficiaries` inside the customer account object
  - Clicking a payee auto-fills the send form
- **Transaction history list**
- **Statement download (PDF)** using jsPDF

Analytics charts:
- Chart.js bar chart (Income vs Expense grouped by date)
- Doughnut chart (Transfers vs Withdrawals)

Virtual Debit Card:
- Hover to view CVV
- Block/unblock toggle:
  - Updates `cardBlocked` in the account object
  - UI switches grayscale/opacity

---

## Data Store (Browser Local Storage Keys)

This project runs without a backend. Data keys:

### Seed + Storage
- `nx_staff`
  - Admin/Teller credentials (seeded on index.html load)
  - Example roles: `admin`, `teller`
- `nx_accounts`
  - Customer accounts + balances + statuses
  - Example fields:
    - `accountNo`, `name`, `email`, `password`, `balance`, `openedAt`, `role`
    - `status` (e.g., `"frozen"`)
    - `beneficiaries` (array for saved payees)
    - `cardBlocked` (virtual card state)
- `nx_txns`
  - Transaction log array (deposits, withdrawals, transfers, opening deposits, etc.)

### Session + UI State
- `nx_session` (sessionStorage)
  - Current logged-in user object (includes role)
- `nx_theme` (localStorage)
  - `"dark"` / `"light"`
- `nx_global_halt` (localStorage)
  - `"true"` / `"false"` emergency stop switch

---

## Tech Stack / Libraries Used

### Core
- HTML5
- CSS (inline inside each file)
- Vanilla JavaScript

### External CDNs
- **Google Fonts**
  - Urbanist, JetBrains Mono
- **vanilla-tilt**
  - Card hover tilt effect
- **Chart.js**
  - Analytics charts on the customer page
- **jsPDF + jspdf-autotable**
  - “Download Statement” PDF generation
- **canvas-confetti**
  - Transfer success animation

---

## Pages Summary
- `index.html`
  - Role-based login + demo credentials
  - Seeds localStorage data if missing
- `admin.html`
  - Create accounts, view & search customers
  - Freeze/unfreeze accounts
  - Global emergency stop toggle
- `teller.html`
  - Deposit & withdrawal operations
  - Today’s operations log + receipt modal
- `customer.html`
  - Balance + analytics + saved payees
  - Send money transfers
  - Transaction history + PDF statement download

---

## How to Run

1. Open `index.html` in your browser.
2. Use demo credentials:
   - Admin: `admin@nexus.com` / `admin@123`
   - Teller: `teller@nexus.com` / `teller@123`
   - Customer: `demo@nexus.com` / `demo@123`

> Note: This project depends on browser storage. After refresh, data usually remains the same unless localStorage is cleared.

---

## Important Notes (Security / Realism)
- This is a demo project. **Real banking security** (server-side authentication, encryption, audit logs, server-side RBAC) is not implemented.
- Passwords are stored in localStorage (demo purposes only).
- Emergency stop is implemented purely as a front-end flag (`nx_global_halt`).

---

## Files
- `index.html`
- `admin.html`
- `teller.html`
- `customer.html`
