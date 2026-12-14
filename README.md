# Mizan (v6.1)

**Mizan** is a zero-cost, self-hosted RTL Arabic personal finance, shared expenses, and installments web application built with vanilla HTML/CSS/JavaScript and backed by **Google Apps Script** + **Google Drive**.

## Release Contents (`mizan-v6.1`)

| File | Where to Deploy | Purpose |
| :--- | :--- | :--- |
| `index.html` | GitHub Pages (`ahmedshams2030/mizan`) | Main Mizan web app (upgraded admin dashboard, accounts, installments, wealth, reminders, settings) |
| `home.html` | GitHub Pages (`ahmedshams2030/mizan`) | Standalone mobile **Home** quick-entry app designed as a separate iPhone Home Screen shortcut |
| `code.gs` | Google Apps Script (`Code.gs`, private) | Server-side JSON API, Drive storage (`ledger_state.json`), daily backups, attachments, WhatsApp API, and daily reminders |
| `Index.HTML` | Google Apps Script (`Index.html`, optional) | Legacy GAS HTML template containing a single `<?!= boot ?>` tag |
| `README.md` | Documentation | Architecture and deployment guide |

> **Security:** Never upload `code.gs` to a public GitHub repository. Keep it strictly inside Google Apps Script.

## Key Features in v6.1

- **Clean Admin Dashboard (`index.html`):** Compact greeting card linking directly to `home.html` (Net Worth stays inside the Wealth tab), 2-column Home & Installments KPI cards, top-3 upcoming monthly reminders with month-end rollover, monthly Home category breakdown chart, collapsible monthly dues, quick-register pills, funds, people, and recent entries.
- **Standalone Home Shortcut (`home.html`):** Dedicated mobile page with embedded `180x180` PNG `apple-touch-icon`, instant KPIs (Net Balance, Today, Monthly Purchases), fast manual entry with `+20/+50/+100/+200/+500` chips, category grid, optional date/time picker, compressed JPEG receipt uploads, automatic WhatsApp group notifications, last 5 entries with undo/delete, and a one-tap **Copy Icon Link** button for passwordless iPhone Home Screen launch via `#k=` URL fragment (never stored in public code).
- **Reliable Backend (`code.gs`):** 100% backward-compatible with `ledger_state.json`, daily automatic Drive backups (`ledger_backups/`), receipt attachments (`mizan_attachments/`), Thndr/EGX fund NAV fetching, selective WhatsApp API routing, scoped recorder links (`?s=<code>`), and scheduled Cairo-timezone daily reminders (`runDailyReminders`).

## Fresh Deployment Guide

1. **Google Apps Script (`Code.gs`):**
   - Open your Apps Script project, replace `Code.gs` with `code.gs`, and click **Save**.
   - Recommended: set your admin password (8+ characters) under **Project Settings -> Script Properties -> `ADMIN_PASSWORD`** (takes effect immediately across deployments).
   - Click **Deploy -> New deployment -> Web app**:
     - **Execute as:** `Me`
     - **Who has access:** `Anyone`
   - Click **Deploy**, authorize permissions if prompted, and copy the new Web App URL (ending in `/exec`).
2. **GitHub Pages (`index.html` & `home.html`):**
   - Upload `index.html` and `home.html` to your GitHub Pages repository (`ahmedshams2030/mizan`).
3. **Connect & Activate:**
   - Open Mizan -> **Settings -> Google Drive Sync**, paste your new `/exec` URL and password, and click **Connect & Sync**.
   - In **Settings -> Reminders**, click **Save & Activate Daily Reminder** once so the daily trigger binds to the new deployment.
   - Open **Home** from inside Mizan, tap **Copy Icon Link (no password)** at the bottom, paste in Safari, and tap **Share -> Add to Home Screen**.
