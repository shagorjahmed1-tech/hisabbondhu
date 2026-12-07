# HisabBondhu — Business Suite (Native Android)

HisabBondhu v3.0 turns the bookkeeping app into a complete
**all-in-one business suite** for small shops and traders: accounts,
inventory, sales & purchases, customer/supplier dues, invoices,
reports and per-method account balances — all stored locally in
SQLite on the device. No account, no server, and no internet needed
for the business itself (the only network use is the in-app update
check). This is the owner's **private, clean build: no ads, no
premium, no limits.**

> Genuine native app: every screen is built with Android Views
> (Java); all data lives in a local SQLite database. There is **no
> WebView and no HTML/JavaScript UI anywhere** in the source.

## Modules

- **Dashboard** — cash balance hero; today's sales, today's
  expenses, today's profit; total customer dues outstanding;
  low-stock count. Every card taps through to its module. Plus the
  last-7-days cash chart, top categories of the month and recent
  transactions.
- **Sales & Purchases** — record a sale or purchase by picking
  products (stock adjusts automatically), an optional
  customer/supplier, and the amount settled now vs. left as due.
  List with kind (All/Sales/Purchases) and period (Today/7 days/
  This month/All time) filters. Edit and delete correct stock and
  the ledger automatically.
- **Products / Inventory** — name, buy price, sell price, stock
  quantity, unit (pcs, kg…), per-product low-stock warning
  threshold. Stock moves automatically with sales/purchases; manual
  adjustments (with a note) are recorded and listed per product.
- **Customers & Suppliers (বাকি খাতা)** — each person shows total
  due, settlements (partial payments supported, with payment
  method), their orders, and a full ledger: every due transaction
  and payment in date order with the running balance.
- **Invoices** — a clean A4 PDF invoice/receipt per order (shop
  name/address/phone from Settings, item lines, totals, paid, due),
  shared as a document through the system share sheet.
- **Expenses** — running costs by category (rent, salary,
  transport, bills, food, other + your own custom categories),
  kept separate from purchases.
- **Reports** — day / week / month / all-time: sales, purchases,
  cost of goods sold, expenses, other income, gross profit and net
  profit; best-selling products; the customer dues list. All
  computed from the real rows by `BizCalc`.
- **Accounts** — Cash / bKash / Nagad / Rocket / Bank / Card
  balances, derived from every settled transaction and settlement
  payment tagged with that method.
- **Backup** — the whole book exports to one JSON file and imports
  back (replace-all, validated, single transaction) through the
  system file picker.
- **Settings** — shop info for invoices, বাংলা/English language
  switch (বাংলা by default), App Lock (salted-PIN + fingerprint /
  device unlock), About with a manual update check.

## Accounting rules (identical throughout the app)

- A transaction is either **settled** (money moved now) or a
  **due** (money to move later). Only settled transactions and
  settlement payments count toward cash and method balances.
- An order writes through to the ledger: the settled part as a
  settled transaction, the unpaid part as a due transaction linked
  to the person — so the due book, dashboard and accounts all keep
  following the same rules as hand-entered entries.
- A party's **outstanding** = dues given − payments back, never
  below zero.
- **Gross profit** = sales − cost of goods sold (sale items at
  their buy-price snapshot). **Net profit** = gross + other
  income − expenses. Purchases are stock coming in, not an
  expense; their cost reaches profit through COGS when sold.
- Order-linked ledger rows cannot be edited or deleted directly —
  edit the order and everything (stock, dues, cash) corrects
  itself.

## Data model (SQLite, `hisabbondhu.db`, schema v2)

| Table | Contents |
| --- | --- |
| `transactions` | the cash ledger: income/expense, category, party, date, due flag, payment method, `order_id` when written by an order |
| `parties` | customers (receivable) and suppliers (payable) |
| `payments` | due settlements, with payment method |
| `products` | inventory: buy/sell price, stock qty, unit, low-stock level |
| `orders` | sale/purchase documents: party, date, total, paid, method |
| `order_items` | order lines with name/price/buy-price snapshots |
| `stock_moves` | manual stock adjustments (audit trail) |
| `meta` | shop name/address/phone, custom expense categories |

Upgrading from v2.0 keeps every existing row: the migration only
adds the new tables and two columns (`transactions.order_id`,
`payments.method`, defaulting to Cash).

## Tech

- Language: **Java** (framework only — zero external dependencies)
- UI: native Android Views, programmatic layouts, custom Canvas chart
- Storage: **SQLite** via `SQLiteOpenHelper`
- All aggregate math in `data/BizCalc.java` (pure Java, JVM-tested)
- minSdk 24 (Android 7.0), targetSdk 34
- Package: `com.sagar.hisaabnikaash` · Version 3.0 (versionCode 8)
- Updates: in-app check against the project's GitHub `update.json`
  feed (Refresh button + launch/foreground auto-checks; Update now
  or GitHub release page), `hosting/update.json` in this repo

## Build

```sh
export JAVA_HOME=/path/to/jdk
export ANDROID_SDK_ROOT=/path/to/android-sdk
./build-apk.sh        # -> hisabbondhu-v3.0.apk
bash tools/test_biz.sh   # JVM tests for the money/stock math
```

Signed with the project's `debug.keystore` — the same key as every
previous HisabBondhu release, so v3.0 installs as an update over
v2.0 with its data intact.

## Honest limits

- **Not device-tested.** The build, badging, signing and the JVM
  math tests (47 checks) are verified; no screen has been run on a
  physical phone yet — first-launch, the v1→v2 database migration
  on a real v2.0 install, invoice PDF rendering/sharing, the App
  Lock biometric path and the backup file-picker round-trip all
  need an on-device pass.
- Invoice PDFs are single-page; an order with more items than fit
  on one A4 page shows a "see the app for the full list" note
  instead of silently dropping lines.
- Quantities may be fractional (kg, litres); money is whole Taka —
  line totals round to the nearest Taka.
- The update feed URL points at this project's GitHub repo; the
  v3.0 release must be published there for in-app updates to see it.
