# Angel's Burger | IT101 JSON Edition

Self-Service Kiosk & Single-Employee Order Management System  
IT101 Human-Computer Interaction · MSME Final Project · Academic demonstration

This is a separate, static version of the original Angel's Burger project. It keeps the customer, employee and owner interfaces without needing Node.js, PHP, MySQL, a backend host or a server connection once published. Node.js is only needed if you edit and rebuild the source.

## Publish to GitHub Pages

1. Create a GitHub repository (for example `IT101_Project`).
2. Extract the ZIP. Upload the **contents** of the extracted folder, not the ZIP itself or an extra parent folder. The repository root should contain `client/`, `docs/`, `.gitignore` and `README.md`.
3. Commit the files to the `main` branch. If using the GitHub website, upload in batches if necessary; GitHub Desktop or Git can upload the project folder as a single commit.
4. Open **Settings → Pages** in your repository.
5. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/docs`, then click **Save**.
6. When deployment completes, open the URL shown under Pages. It usually has the form `https://YOUR-USERNAME.github.io/IT101_Project/`.

The `docs/` folder is already built. Do not upload `node_modules/`. Do not upload your actual JSON backup files or Excel reports.

## Demo accounts

| Role | Username | Password |
| --- | --- | --- |
| Owner / administrator | `owner` | `Owner@1234` |
| Employee | `employee1` | `Employee@1234` |
| Employee | `employee2` | `Employee@1234` |

These are public fictional testing accounts. Never use a personal password, actual business records, or a real GCash QR code in this version. The two roles demonstrate the interface and do **not** provide production security. You can create sample accounts or change sample passwords in the application.

## How to demonstrate the system

Open the published URL in **three tabs of the same browser profile** (not private browsing or different browsers):
- Home → Order: customer selects food, payment method, and places an order.
- Home → Queue board: shows orders waiting for payment, preparing and ready.
- Home → Staff: sign in using a demo account and open Active Orders / POS.

After a customer places an order, the employee opens the order, records payment, starts cooking, marks it ready, and marks it given to the customer. The queue board and customer confirmation update from browser storage. Buy 1 Take 1 uses two pieces for stock calculations. Hold the logo on the kiosk or board for three seconds to return to Home.

This version does not automatically pay orders on a timer. The staff controls the actual demo status, and the unpaid timeout cancels stale unpaid orders while a project tab is running or next opened.

## Features

- Customer self-service ordering, cart, queue numbers and status board.
- Staff walk-in orders, payment recording (cash, GCash and card), change calculation, preparing, ready, completion and cancellation.
- Sample stock, recipe-based automatic deductions, stock movements, availability updates and low-stock warnings.
- Owner menu/category management, prices, pictures, recipes, availability and ordering.
- Employee shifts, schedule, opening cash and end-of-shift cash count.
- Daily, weekly, monthly and yearly sales analytics, ingredient cost, expenses and net profit.
- Excel workbook downloads with summary formulas, orders, order items, expenses and stock snapshot.
- Demo employee accounts, owner/employee navigation gates, local password changes and an activity consistency check.
- Branding and rules, local image uploads, JSON database download and restore.

## JSON database and storage

```text
client/src/demo/database.json      Initial sample JSON database (version 1)
client/src/demo/database.js        Storage, validation, seed/image resolution
client/src/demo/mockServer.js      Browser-based API and order workflow
client/src/demo/reports.js         Reports, formulas and XLSX generation
client/src/demo/images/            Bundled sample pictures
client/src/                        React frontend
docs/                              Built static website for GitHub Pages
```

On first use, the app copies the seed JSON into a repository-scoped `localStorage` record. All subsequent changes are saved as JSON in that browser. Same-origin tabs update using storage events; browsers supporting Web Locks serialize updates. The included seed file is never modified by the site. Staff session state is per browser tab.

**Owner → Staff, Security & Backups → Backups**:
- Download JSON backup: a snapshot of all browser data, including sample accounts, images, sales and activity.
- Restore backup: select a previously downloaded JSON file, confirm replacement, and restore. The app validates the file and signs the owner out. Sign in using the accounts in the restored backup.

Downloads are saved by the browser to the device's configured download location. A static site cannot write to a server backup folder or generate unattended nightly reports. Export manually. Clearing browser site data removes the current database; keep backups. Browser storage has a limited quota; use small photos and avoid large record volumes.

## Edit the source

Install Node.js 22 LTS or newer. From the repository root:

```bash
cd client
npm ci
npm run dev
```

Open the printed localhost address. When finished:

```bash
npm run build
```

Commit both your changes under `client/` and the rebuilt `docs/` directory. GitHub Pages deploys the static files from `docs/`. Hash-based routing and relative asset paths allow direct navigation and refresh within repository URLs.

## Important limitations

This is an academic browser-only demonstration, not a production POS. Different devices, browsers, profiles, repository URLs and private browsing sessions do not share records. Login and roles can be bypassed by modifying browser storage, so do not enter real passwords or sensitive data. The local activity log uses a SHA-256 consistency chain; it is not tamper-proof. Payment is **recorded/simulated**, never processed. The original Node.js/MySQL project is kept separately for real backend-based development. Use only branding and images you have permission to publish.

## Technology

React, Vite, Tailwind CSS, React Router, Recharts, ExcelJS, JavaScript, JSON, browser LocalStorage, Web Crypto and Web Locks (when available).
