# 📦 StockFlow — Inventory & Order Intelligence

**StockFlow** is a sleek, single-file full-stack web application designed for local shops, boutiques, and small warehouses to manage product catalogs, process customer orders safely, prevent stockouts, and maintain an immutable audit trail of every inventory movement.

Built with a calm, organic aesthetic and a zero-dependency client-side relational engine (`localStorage`), StockFlow runs straight out of the box in any browser or via **VS Code Live Server**—requiring no Node.js installation, build steps, or external database configuration.

---

## ✨ Key Features

### 1. Executive Dashboard & Live Analytics
* **Role-Aware KPI Cards:** Displays *Inventory Retail Value* (with Cost Basis for Admins), *Orders This Month*, *Low-Stock Alerts*, and *Estimated Gross Margin* (Admin) or *Units Dispatched* (Staff).
* **7-Day Revenue & Order Volume Chart:** Interactive dual-axis bar and line chart powered by Chart.js.
* **Low-Stock Action Widget:** Automatically surfaces SKUs at or below their reorder threshold with visual stock bars and a one-click **Quick Restock** button.
* **Live Activity Stream:** Shows the latest 6 stock deductions, restocks, and cancellations in real time.

### 2. Product & SKU Catalog (`/inventory`)
* **Instant Search & Filtering:** Filter by SKU code or product name, switch across 4 product categories, or toggle **Low Stock Only**.
* **Slide-Over Product Editor:** Add new SKUs, edit pricing/reorder points, or archive discontinued items without losing table context.
* **Bulk CSV Import & Export:** Export filtered inventory lists to `.csv` in one click, or bulk-import new products via CSV upload.

### 3. Order Log & Atomic Fulfillment (`/orders`)
* **Slide-Over Multi-Item Order Builder:** Add multiple products dynamically, view real-time available stock per SKU, and auto-calculate order totals.
* **Atomic Stock Validation:** All-or-nothing validation aggregates quantities across duplicate rows to guarantee stock never drops below zero.
* **Order Lifecycle & Cancellation Rollback:** Transition `PENDING` orders to `FULFILLED`, or cancel a `PENDING` order to atomically restore all reserved units back into product stock.

### 4. Immutable Stock Movements Ledger (`/movements`)
* Every stock change (`ORDER_OUTBOUND`, `ORDER_CANCELLED_RESTORE`, `SUPPLIER_RESTOCK`, `DAMAGED_ADJUSTMENT`, `INITIAL_STOCK`) is permanently recorded with signed quantities (`+25` / `-4`), reference codes, notes, timestamps, and the staff member who executed it.

### 5. Role-Based Access Control (RBAC)
Switch seamlessly between **Admin / Owner** and **Staff / Operator** roles from the login screen or the top header pill:

| Capability | Admin / Owner (`Elena Vance`) | Staff / Operator (`Marcus Cole`) |
| :--- | :---: | :---: |
| Create, Fulfill & Cancel Orders | ✅ Allowed | ✅ Allowed |
| Log Supplier Restocks & Damage Write-Offs | ✅ Allowed | ✅ Allowed |
| Export Inventory CSV | ✅ Allowed | ✅ Allowed |
| View Unit Costs & Gross Profit Margins | ✅ Allowed | 🔒 Masked |
| Add/Edit SKUs, Pricing & Bulk CSV Import | ✅ Allowed | 🔒 Restricted |

---

## 🛠️ Tech Stack

* **Markup & Styling:** Semantic HTML5 + Tailwind CSS (via CDN)
* **Typography & Icons:** Google Fonts (`Plus Jakarta Sans` & `Inter`) + Lucide Icons
* **Data Visualization:** Chart.js v4
* **Persistence Layer:** Relational `localStorage` engine (`stockflow_db_v1`) modeling 5 normalized tables (`users`, `products`, `orders`, `order_items`, `stock_movements`)

---

## 🚀 Quick Start (VS Code Live Server)

1. **Download or Clone** the repository containing `index.html`.
2. Open the project folder in **Visual Studio Code**.
3. Right-click `index.html` and select **"Open with Live Server"** (or open `index.html` directly in Chrome, Edge, Firefox, or Safari).
4. Choose **Elena Vance (Admin / Owner)** or **Marcus Cole (Staff / Operator)** on the welcome screen to explore the pre-seeded workspace (16 SKUs, 12 orders, and 28 audit records).
5. To restore the original demo dataset at any time, go to **Settings & Team → Reset Demo Data**.

---

## 📄 Bulk CSV Import Format

When importing products on the **Inventory** page (Admin role), format your `.csv` file with the following 7 columns:

```csv
SKU,Name,Category,UnitCost,SellingPrice,StockQty,ReorderLevel
SF-117,Hand-Thrown Matcha Bowl,Ceramics & Home,14.00,36.00,20,6
SF-118,Roasted Hojicha Loose Leaf,Organic Pantry,9.50,24.00,30,10
```

---

## 📁 Project Structure

```text
stockflow/
├── index.html      # Complete single-file application (UI, styles, seed data & relational logic)
└── README.md       # Project documentation & setup guide
```

---

## 🎓 College Project Highlights

* **Zero-Config Portability:** Runs offline/locally without environment variables or server setup during live lab evaluations.
* **Data Integrity Patterns:** Demonstrates atomic transaction checks, cancellation rollback logic, unique SKU enforcement, and append-only audit logging.
* **Human-Centered UI:** Uses a warm alabaster canvas (`#FAF9F6`), deep botanical sage accents (`#0F766E`), tabular numerals (`tabular-nums`), and non-blocking slide-over drawers.