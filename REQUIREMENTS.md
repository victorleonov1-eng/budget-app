# Budget App — Requirements

## 1. Pages

Four fully functional pages:

1. **Dashboard** — overview with charts and balance summary
2. **Transactions** — list, add, edit, delete transactions
3. **Categories** — manage custom categories
4. **Export** — download transaction data as CSV

All pages must load correctly on the live Vercel deployment. Navigation between every page must work without errors.

## 2. Transactions

- Users must be able to log both **income** and **expense** transactions
- Each transaction must include:
  - Amount
  - Type (income or expense)
  - Category
  - Date
- Adding a transaction must **instantly update the total balance**
- Users must be able to **edit** and **delete** existing transactions
- Transactions must support **filtering by month**

## 3. Charts

The Dashboard must include:

- A **pie chart**
- A **bar chart**

Charts must reflect live transaction data and update dynamically when transactions change.

## 4. Categories

- Users must be able to **create custom categories**
- Transactions must support assigning any category, including custom ones
- Categories must appear correctly inside charts and analytics

## 5. Export

- Users must be able to **export transaction data as a CSV file**
- The downloaded CSV must contain accurate transaction records
