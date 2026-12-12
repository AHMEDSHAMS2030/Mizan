# Mizan (v6.0) — Personal Finance & Installments Tracker

Mizan is a self-hosted, zero-cost personal finance single-page web application (SPA) built to run on **GitHub Pages** and **Google Apps Script**, storing all user data privately inside **Google Drive**. Its user interface is designed in right-to-left (RTL) Arabic for everyday mobile use (especially as an iPhone Home Screen web app), while requiring no database server, external hosting fees, or third-party cloud storage.

## Purpose

Mizan centralizes day-to-day personal and shared money management in one place you fully own:

- Track personal funds, household expenses, running/current accounts, and person-to-person debts.
- Manage installment plans bought on behalf of others, log payments with receipt images, and share clean live status pages.
- Calculate live net worth across cash, foreign currencies, Egyptian Thndr investment funds, and cryptocurrency holdings—alongside debts owed and liabilities.
- Automate WhatsApp group/contact notifications and scheduled daily bill reminders for credit cards, loans, and recurring monthly obligations.
- Keep complete ownership and auditability of financial records via JSON backups, CSV exports, and automated daily snapshots in Google Drive.

---

## Release Package Contents

| File | Size | Lines | Role | Where It Lives |
| :--- | ---: | ---: | :--- | :--- |
| `index.html` | 381,586 bytes | 3,236 | Primary frontend SPA for **GitHub Pages** featuring the v6.0 admin dashboard (zero server template tags; reads `?s=` / `?r=` from the URL). | GitHub Pages repository (`ahmedshams2030/mizan`) |
| `home.html` | 83,318 bytes | 1,134 | Lightweight standalone **Home** quick-entry web app with dedicated iPhone Home Screen PNG icon, voice & text AI expense assistant, 1-tap confirmation review card, manual entry, and last-5 history. | GitHub Pages repository (`ahmedshams2030/mizan`) |
| `Index.HTML` | 381,495 bytes | 3,236 | HTML template build for **Google Apps Script** (contains a single `<?!= boot ?>` placeholder for legacy links). | Google Apps Script project (`ExpProMax`, file named `Index`) |
| `code.gs` | 69,894 bytes | 1,423 | Serverless Apps Script JSON API, Google Drive storage layer, Gemini multimodal + local Egyptian-Arabic expense parser (`ai.parse`), Apple Shortcut / Siri endpoint (`home.quick`), NAV fetcher, WhatsApp proxy, and scheduled reminder engine. | Google Apps Script project (`ExpProMax`, file named `Code.gs`) |
| `README.md` | — | — | Complete English documentation covering architecture, features, API actions (21 total), Gemini AI setup, Apple Shortcut setup, and deployment steps. | Local reference / optional GitHub docs |

> **Security warning:** Only publish `index.html`, `home.html` (and optionally `README.md`) to a public GitHub repository. Keep `code.gs` private inside Google Apps Script, and store secrets (`ADMIN_PASSWORD`, `GEMINI_API_KEY`) strictly in **Project Settings → Script Properties**.

---

## Architecture & Data Flow

```mermaid
flowchart LR
    Owner["Owner / Mobile Browser (GitHub Pages)"] -->|"HTTPS POST (JSON)"| GAS["Google Apps Script (code.gs)"]
    HomeApp["Standalone Home Shortcut (home.html)"] -->|"HTTPS POST (ai.parse / push)"| GAS
    Siri["iPhone Apple Shortcut / Siri"] -->|"HTTPS POST (home.quick)"| GAS
    Guest["Recipient Link (?s=code or ?r=token)"] -->|"HTTPS POST (JSON)"| GAS
    Legacy["Legacy GAS Link (script.google.com/.../exec?s=)"] -->|"HTTPS GET (Index.HTML)"| GAS
    Trigger["Daily Time-Driven Trigger (Africa/Cairo)"] -->|"runDailyReminders()"| GAS

    GAS <-->|"Read / Write (20s ScriptLock)"| State["Drive: ledger_state.json"]
    GAS -->|"Daily Copy (Keep 30)"| Backups["Drive: ledger_backups/"]
    GAS <-->|"Upload / Fetch Images"| Attach["Drive: mizan_attachments/"]

    GAS -->|"Optional Voice & Text AI"| Gemini["Gemini API (gemini-4-hydrogen)"]
    GAS -->|"Fund NAVs"| Funds["FoudaLens / StartaMarkets"]
    GAS -->|"WhatsApp API"| WA["GREEN-API / WAHA / Webhook"]
    GAS -->|"Email Digest"| Gmail["Gmail (MailApp)"]

    Owner -->|"FX Rates"| FX["open.er-api.com"]
    Owner -->|"Crypto Prices"| CG["CoinGecko API"]
```

### Runtime Environments

- **Primary Frontend (GitHub Pages):** Served from `https://ahmedshams2030.github.io/mizan/` without Google Apps Script's top warning banner. Calls the backend deployment URL via `fetch()` using `POST` (`Content-Type: text/plain;charset=utf-8` with `redirect: 'follow'`).
- **Legacy Frontend (Google Apps Script):** Served via `doGet(e)` whenever someone opens a previously shared `script.google.com/.../exec?s=...` link, communicating over `google.script.run.api(...)`. It also checks for an optional `mizan_ui.html` override file in Drive before falling back to the bundled `Index` template.
- **Backend (`code.gs`):** Serializes concurrent requests with `LockService.getScriptLock()` (20-second timeout) to prevent race conditions when updating Drive storage.

---

## Storage & Offline-First Synchronization

### Google Drive Files & Folders

- `ledger_state.json` — Main datastore structured as `{ ver, seq, snapshot, ops, recs, rc, recent, lastBackupDay }`.
- `ledger_backups/` — Automatic daily copy triggered on the owner's first `hello` request of the UTC day (retains the newest **30** files and trashes older copies).
- `mizan_attachments/` — Stores uploaded receipt images and custom installment plan logos (`image/jpeg`, `image/png`, `image/webp`; base64 payload limit: **1,400,000** characters).
- `mizan_ui.html` *(optional)* — Legacy GAS interface override managed through `ui.set` / `ui.reset`.

### Event-Sourced Sync Cycle

1. **Initial State Schema:** Each snapshot holds `{ v: 1, accounts, entries, plans, wealth: { assets, liabilities, crypto, funds, rates, side }, settings }`.
2. **Queued Operations:** Client mutations append discrete operations locally before syncing. Supported operation types (`ADMIN_OPS`, capped at **400,000 bytes** each):
   - Entries: `entry.add`, `entry.edit`, `entry.del`, `entry.restore`
   - Accounts: `acc.set`, `acc.del`, `acc.restore`
   - Installment plans: `plan.set`, `plan.del`
   - Portfolio & app config: `wealth.set`, `settings.set`, `import.all`
3. **Incremental Push & Pull:** `Sync.start()` runs immediately on load, repeats every **30 seconds**, and triggers on browser `online` events. Queued operations are pushed in batches (up to **120** per client request; server accepts up to **150**), deduplicated against a rolling window of the latest **600** operation IDs (`st.recent`).
4. **Typing Protection:** Background sync only triggers UI re-renders when remote changes arrive and defers rendering while the user is actively typing in form inputs.
5. **Compaction & Retention:** When the admin client has no pending operations and the server log exceeds **300** entries, it triggers `compact`—replacing `snapshot`, incrementing `ver`, clearing `ops`, and permanently removing soft-deleted entries and plans older than **30 days** (`PURGE_DAYS`).
6. **Cache Isolation:** Client `localStorage` keys are prefixed with `ek.` for the admin session and `ek.r.<first-12-chars-of-token>.` for shared links so multiple follow-up views never collide on the same device.

---

## Core Features

### 1. Accounts & Shared Ledgers
- Supports **fund** (default), **household (`home`)**, **current/running (`current`)**, and **person-based debt (`debts`)** accounts.
- Records both date and timestamp on new entries, supports undo on key actions, soft delete/restore, automatic repricing of USD-denominated debt entries using the active USD exchange rate, and recurring monthly items with synchronized per-month skip (`mSkip`).

### 2. Household Account Quick-Entry
- Includes a dedicated full-screen rapid entry route (`#/home-add`) and an inline quick-entry widget.
- Ships with 9 customizable quick expense categories (groceries, poultry, fish, Breadfast, Amazon, bills, maintenance, clothing, and other).
- Maintains a cumulative net balance across months (never resets to zero at month rollover) while displaying an automatic monthly carry-forward opening row in monthly views without double-counting.
- **Tailored WhatsApp notifications (`v5.8`):**
  - **Purchase entries:** Send only the entry details followed by a single current balance line.
  - **Payment / refund entries:** Send the entry details plus the monthly breakdown (conditional prior-month carry-forward shown only when non-zero and not yet covered by current-month activity, total monthly purchases, total monthly payments/refunds, and the net balance).

#### New in v6.0 — Upgraded Admin Dashboard & Standalone `home.html`
- **Clean Admin Dashboard (`index.html`):** Replaces the bulky inline household entry form on the main home view with a scannable overview designed to keep net worth private (net worth remains exclusively inside the **Wealth** tab):
  - Compact greeting card with today's entry count, a one-tap launch pill to `home.html` (or `#/home-add` inside GAS), and a jump button for due recurring items.
  - Two-column KPI row pairing the **Home** summary card (net balance, monthly purchases, monthly payments, quick record link) with the **Installment Collection** card (total remaining with people, monthly collection percentage, collected vs. scheduled progress bar, and late badge if overdue).
  - **Upcoming Monthly Obligations** card showing the nearest 3 active reminders sorted with month-end rollover clamping, days-remaining pills, total active reminder amount, and a shortcut to **Settings**.
  - **Home Monthly Category Breakdown** card displaying a stacked SVG proportion bar plus top-5 category bars (with amounts and percentage shares) for the current month.
  - Preserves the collapsible monthly due items card, compact quick-register account grid, Funds, People, and last 6 entries. Non-admin recorder links and the inside-account `Home` detail page retain the inline quick-entry widget.
- **Standalone Home Quick-Entry App (`https://ahmedshams2030.github.io/mizan/home.html`):**
  - Installable as a separate iPhone Home Screen icon (**"Home"**) with an embedded 180×180 PNG `apple-touch-icon` so iOS Safari displays a distinct emerald house badge.
  - Shares the exact same origin as `index.html`, automatically reusing `ek.cfg` (no second sign-in on an already-connected device), theme/style preferences (`ek.style`, `ek.theme`), last selected category (`ek.lastHomeCat`), and WhatsApp auto-notify preference (`ek.homeNotify`). Also supports `?s=` / `?r=` (plus optional `&d=`) for add-enabled recorder links.
  - **Dual-Mode Voice & Text AI Assistant:** Records compressed audio (`audio/mp4` on iOS Safari, `audio/webm` elsewhere) and sends it to `code.gs` (`ai.parse`) for Gemini multimodal transcription and Egyptian-Arabic multi-expense splitting when `GEMINI_API_KEY` is configured. Without an API key, it runs immediately using an instant local Egyptian-Arabic parser (Arabic-Indic numerals, quantity-vs-price disambiguation, compound clause splitting, purchase vs. payment/refund cues, and custom category alias matching) paired with browser speech recognition or native iOS keyboard dictation.
  - **Mandatory 1-Tap Confirmation Review Card:** Every parsed item renders in an editable review list (purchase/payment toggle, amount, category dropdown, note, add/remove row, and live total) before writing to `ledger_state.json` or notifying WhatsApp.
  - **Full Manual Entry & Safe Sync:** Includes segmented purchase/payment toggle, quick-add amount chips, emoji category grid, optional expandable date/time, compressed JPEG receipt attachment upload (admin), gap-checked incremental `cursor` sync, exact v5.8 WhatsApp notification formatting (balance-only for purchases; full monthly breakdown with conditional carry-forward for payments/refunds), and the last 5 entries with delete + undo.

### 3. Installment Plans
- Tracks installment sales with uniform or irregular monthly payment schedules, optional linkage to a credit card liability, Drive receipt image attachments, and custom plan logos.
- Displays live status indicators (*paid*, *due this month*, *partial*, *late*, and *upcoming*) and generates formatted WhatsApp receipts/statements with embedded tracking links.

### 4. Wealth, Thndr Funds, Crypto & Zakah
- **Net Worth (`wealthTotals`):** Aggregates cash and FX assets, Thndr investment funds, cryptocurrency holdings, remaining installment receivables, and money lent to others (from both `debts` and `current` accounts), minus liabilities and money borrowed from others.
- **Thndr Investment Funds:** Presets included for **ASO** (Azimut Opportunities Shariah), **MTF** (Misr Takaful Money Market), and **BWA** (Beltone Wafra EGX33), plus custom funds. Prices are fetched server-side from **FoudaLens** with an automatic fallback to **StartaMarkets**.
- **Cryptocurrency Wallet (`v5.5+`):** Supports live USD spot prices via **CoinGecko** (with 21 built-in symbol mappings plus search resolution for additional tickers and manual price fallback). Automatically converts the wallet total into EGP and includes it in Assets, Net Worth, the Wealth Allocation chart, the Zakah calculator, and Wealth reports—without double-counting if an explicit asset entry with unit `CRYPTO` already exists.
- **Zakah Calculator:** Indicative **2.5%** calculation using the **85 g** 24k gold Nisab threshold (editable gold price, default `4300` EGP/g), per-asset and per-liability checkboxes, copyable summary, and comparison against spending recorded in the Zakah account over the past 12 months.

### 5. Reports, Charts & Backups
- Pure-SVG analytics dashboard featuring monthly cashflow bar charts, household category donut chart, wealth allocation donut chart, and a 6-month installment forecast.
- Supports PNG snapshot export, CSV export, full JSON backup export/import, and formatted WhatsApp statements for individual accounts, overall summaries, and wealth.

### 6. Shared Follow-Up & Recorder Links
- Unified `shareLink()` helper (`v5.6+`) routes **all** invite, account follow-up, bulk account, installment tracking, and notification links to clean GitHub Pages URLs (`https://ahmedshams2030.github.io/mizan/?s=<code>` or `?r=<token>`).
- Embeds the active backend URL in `DEFAULT_SYNC_URL` (no admin password included) so recipients open links with zero setup. If the app ever runs against a different Apps Script deployment ID, `&d=<deploymentId>` is appended automatically so shared links still connect.
- Locks recipient sessions strictly into `rec` role immediately upon opening `?s=` / `?r=`, fetches data before rendering on the first visit, strips private fields (`liab`, `group`, `groupId`, wealth, and settings) server-side, and shows clear retry or revoked-link messages if offline or unauthorized.
- Legacy `script.google.com/.../exec?s=...` links remain fully functional via `doGet(e)`.

### 7. WhatsApp Notifications & Selective API Routing
- Works out of the box via manual `wa.me` links or clipboard-copy + group launch.
- Optional automated sending through **GREEN-API** (including a group-ID lookup button and a 3-destination selection indicator aligned with the free Developer plan), **WAHA** (`POST /api/sendText`), or a generic Bearer-authenticated webhook.

### 8. Scheduled Daily Bill Reminders
- Uses a daily Google Apps Script time-driven trigger targeting `runDailyReminders()` scheduled in the **`Africa/Cairo`** timezone.
- Evaluates `forceAll === true` strictly inside both `runDailyReminders()` and `buildReminderDigest_()` so the event object automatically injected by Google Apps Script triggers is never treated as a "send all" flag.
- Sends notifications **only** on an item's due day (`diff === 0`) or its configured advance-warning day (`0`, `1`, `2`, or `3` days prior, properly handling month-end rollover), with clear action-oriented Arabic text, formatted numbers, and dynamic email subjects listing the due item names. Installment plan reminders (`incPlans`) are disabled by default.
- Settings split testing into two separate controls:
  - **Check due today** (`rem.test`) — runs the exact production filter and reports the next upcoming scheduled alert without sending a message when nothing is due.
  - **Preview all** (`rem.test` with `{ all: true }`) — sends a clearly labeled test digest containing all active reminders and their alert schedules.

### 9. Security & Customization
- **Backend authentication:** Password check against `ADMIN_PASSWORD` (reads `PropertiesService.getScriptProperties()` first, falling back to the top-level constant; minimum 8 characters) with an **800 ms** delay on invalid credentials.
- **App lock (client-side):** Optional WebAuthn biometric / Face ID unlock and 4-digit PIN (hashed with SHA-256).
- **Appearance:** 3 complete themes (**Classic**, **Modern**, and **Insta**) with **Auto**, **Light**, and **Dark** modes, a compact mobile scale, and a top-bar version tag (`v5.8`).

---

## Client Hash Routes

| Route | View Handler | Description |
| :--- | :--- | :--- |
| `#/home` | `V.home` | Main overview (or scoped landing page for recipients/recorders) |
| `#/home-add` | `V.homeAdd` | Full-screen rapid entry screen for the household account |
| `#/accounts` | `V.accounts` | List of accounts, balances, and bulk follow-up link generator (admin) |
| `#/acc/<id>` | `V.acc` | Single account detail, monthly switcher, recurring items, and entries |
| `#/ledger` | `V.ledger` | Combined chronological ledger view across accounts |
| `#/plans` | `V.plans` | Active and completed installment plans overview (admin) |
| `#/plan/<id>` | `V.plan` | Individual installment schedule, receipt attachments, and payment logging |
| `#/wealth` | `V.wealth` | Net worth hero card, assets, liabilities, Thndr funds, crypto wallet, FX rates, and Zakah calculator (admin) |
| `#/reports` | `V.reports` | Interactive SVG charts, exports, and printable/WhatsApp statements (admin) |
| `#/settings` | `V.settings` | App lock, WhatsApp API, scheduled reminders, contacts, Drive sync, recorder links, backups, and themes (admin) |

---

## Backend API Reference (`code.gs`)

All requests hit `handle(req)` with `{ a: '<action>', k: '<admin-password-or-share-token>', ... }`.

| Action | Access | Purpose |
| :--- | :--- | :--- |
| `hello` | Admin / Recorder | Validates credentials, returns role/permissions, boolean `ai` flag (whether `GEMINI_API_KEY` is set—never the key itself), and service URL; triggers daily Drive backup for admin. |
| `init` | Admin | Uploads initial dataset snapshot when `ledger_state.json` is empty. |
| `pull` | Admin / Recorder | Returns full snapshot (if `ver` changed) plus incremental `ops` after `cursor`, filtered for recorder scope. |
| `push` | Admin / Recorder | Applies validated operations (`entry.add` only for permitted recorders, enforcing max amount and daily limit). |
| `reset` | Admin | Creates a backup, replaces the server snapshot, increments `ver`, and clears `ops`/`recent`. |
| `compact` | Admin | Saves the compacted snapshot, purges soft-deleted items older than 30 days, and resets `ops`. |
| `funds.fetch` | Admin | Fetches live NAV prices for Thndr mutual funds (FoudaLens with StartaMarkets fallback). |
| `wa.send` | Admin | Proxies outbound WhatsApp messages via `GREEN-API`, `WAHA`, or a custom webhook. |
| `wa.chats` | Admin | Fetches WhatsApp group IDs (`@g.us`) when using `GREEN-API`. |
| `img.upload` | Admin | Validates and saves a base64 JPEG/PNG/WebP image inside `mizan_attachments/`. |
| `img.get` | Admin / Recorder | Reads an image file (verified to reside inside `mizan_attachments/`) and returns a data URL. |
| `rem.setup` | Admin | Removes existing `runDailyReminders` triggers and optionally schedules a new daily trigger (`Africa/Cairo`). |
| `rem.test` | Admin | Runs `runDailyReminders(req.all === true)` to check due items today or send a full preview digest. |
| `ui.set` | Admin | Saves a validated GAS `Index.HTML` template into Drive as `mizan_ui.html` (must include `<?!= boot ?>`). |
| `ui.reset` | Admin | Moves `mizan_ui.html` to Trash so `doGet(e)` reverts to the bundled `Index` template. |
| `rec.list` | Admin | Lists all shared/recorder link records and ensures each has a unique 6-character short code (`short`). |
| `rec.save` | Admin | Creates a new read-only, installment-only, or add-enabled recorder link record. |
| `rec.regen` | Admin | Rotates a link's `token` and `short` code, immediately revoking the previous URL. |
| `rec.del` | Admin | Deletes a recorder link record permanently. |
| `ai.parse` | Admin / Add-enabled Recorder | Parses typed text or inline base64 audio (`audio/mp4`, `webm`, `ogg`, `wav`, `mpeg`, `aac`, `3gpp`, `flac`, max ~6 MB base64) into structured `{ side, amount, cat, note }` items plus `transcript`. Uses Gemini (`gemini-4-hydrogen` (`thinkingLevel: "LOW"`) with `gemini-3.8-flash` and `gemini-3.5-flash-lite` fallbacks via `x-goog-api-key`) when `GEMINI_API_KEY` is set, and falls back to the built-in local Egyptian-Arabic parser automatically. |
| `home.quick` | Admin / Add-enabled Recorder | Siri / Apple Shortcut endpoint. Accepts `text`, `audioBase64`, or pre-parsed `items`. Set `dryRun: true` to return a confirmation preview without writing; set `dryRun: false` to append `entry.add` op(s) (enforcing recorder `max` and `perDay` limits), send optional WhatsApp API notification(s) using the v5.8 Home rule, and return the updated balance plus a ready-to-read Arabic message. |

---

## Deployment & Update Guide

### 1. Frontend Update (GitHub Pages)
1. Upload both lowercase **`index.html`** and **`home.html`** from this release to the root of the **`ahmedshams2030/mizan`** repository on GitHub (replacing `index.html` and adding `home.html`).
2. Wait ~1 minute for GitHub Pages to redeploy, reload the app, and confirm the badge beside the title reads **`v6.0`** (and verify `https://ahmedshams2030.github.io/mizan/home.html` opens cleanly).
3. You do **not** need to update `code.gs` for frontend-only changes.

*(The in-app "Update App" upload card is intentionally hidden on GitHub Pages because Apps Script cannot modify GitHub files; it remains visible only when opening the app from Google Apps Script.)*

### 2. Backend Update (Google Apps Script — `ExpProMax`)
1. Open the **`ExpProMax`** project in Google Apps Script.
2. Replace the contents of **`Code.gs`** with **`code.gs`** from this release.
3. *(Optional, only if updating the legacy Google URL directly)* Replace the contents of **`Index`** with **`Index.HTML`**.
4. Click **Save**.
5. Click **Deploy → Manage deployments → Edit (pencil icon) → Version: New version → Deploy**.
   - **Always edit the existing deployment** rather than creating a new deployment so the active `/exec` URL stays unchanged:
     `https://script.google.com/macros/s/AKfycbyCCquMlZnPfrJjcnVi4Zn61w_38O2shoXPLAh_lucq9ZhiGFTm_TpPaHG3wns6yKYT/exec`
6. **Important trigger rule:** Time-driven triggers created from inside the deployed web app stay pinned to the exact deployment **Version** that created them. After publishing any backend change that affects reminders, open Mizan **Settings → Scheduled Monthly Reminders** and tap **Save & Enable Daily Reminder** once so Google recreates the trigger on the latest published version.

### 3. Moving `ADMIN_PASSWORD` to Script Properties (Recommended)
1. In Google Apps Script, open **Project Settings → Script Properties → Add script property**.
2. Set Property name to `ADMIN_PASSWORD` and Value to your password (minimum 8 characters).
3. Save, then replace the hardcoded fallback string at line 9 of `Code.gs` with a placeholder and deploy a **New version**.

---


### 4. Enabling Gemini AI Voice & Text Parsing (Optional)
Mizan `v6.0` works immediately out of the box with its built-in local Egyptian-Arabic parser. To unlock direct iPhone voice-clip transcription and full LLM parsing for spoken phrasing and compound sentences:
1. Create a free API key in **Google AI Studio** (`https://aistudio.google.com/apikey`).
2. Open the **`ExpProMax`** project in Google Apps Script → **Project Settings → Script Properties → Add script property**.
3. Set Property name to **`GEMINI_API_KEY`** and paste your key as the value, then click **Save script properties**. *(Optional: add `GEMINI_MODEL` to override the default `gemini-4-hydrogen`.)*
4. Reload `home.html` — the assistant badge updates automatically to **Gemini AI** (no redeployment or GitHub change is required, and the key never leaves Google's server).

### 5. Adding `Home` as a Separate iPhone Home Screen Icon
1. Open **`https://ahmedshams2030.github.io/mizan/home.html`** in **Safari** on iPhone.
2. Tap the **Share** icon → **Add to Home Screen** → keep the name **`Home`** → tap **Add**.
3. Because it shares the same GitHub Pages origin as `index.html`, it automatically picks up your saved login session, theme, and WhatsApp toggle. *(If adding on a new device, enter your Mizan password once.)*

### 6. Setting Up an Apple Shortcut / Siri Command (`home.quick`)
To log household expenses hands-free with Siri using a safe confirmation prompt before saving:
1. Open the Apple **Shortcuts** app on iPhone and create a new shortcut named **`Log Home Expense`** (or a short phrase you prefer speaking to Siri).
2. Add **Dictate Text** (set Language to Arabic — Egypt, or your preferred language).
3. Add **Get Contents of URL**:
   - **URL:** `https://script.google.com/macros/s/AKfycbyCCquMlZnPfrJjcnVi4Zn61w_38O2shoXPLAh_lucq9ZhiGFTm_TpPaHG3wns6yKYT/exec`
   - **Method:** `POST`
   - **Headers:** `Content-Type` = `text/plain;charset=utf-8`
   - **Request Body:** JSON with keys `a` = `home.quick`, `k` = your password (or an add-enabled recorder short code), `text` = *Dictated Text*, and `dryRun` = `true` (Boolean).
4. Add **Get Dictionary Value** for key **`message`** from the response, followed by **Show Alert** displaying that message (with **Show Cancel Button** enabled so Siri stops safely if a number was misheard).
5. Below **Show Alert**, add a second **Get Contents of URL** with the same URL, `a` = `home.quick`, `k` = the same credential, `text` = *Dictated Text* (or pass the parsed `items` value from step 3), `dryRun` = `false`, and `notify` = `true`.
6. Add **Get Dictionary Value** for key **`message`** from the second response and display or speak it with **Show Notification** / **Speak Text**.

---

## Recent Release Highlights

- **v6.0:** Launched standalone `home.html` mobile quick-entry app (dedicated 180×180 PNG iPhone Home Screen icon, shared origin `ek.cfg` & theme sync, voice & text AI expense entry with mandatory 1-tap editable confirmation review card, manual entry, and last-5 history); replaced the bulky inline household widget on the admin home screen with a clean dashboard (Home & Installment Collection KPIs, top-3 upcoming monthly reminders with month-end rollover, and a stacked SVG monthly Home category breakdown, keeping Net Worth private inside Wealth); added backend `ai.parse` (Gemini multimodal (`gemini-4-hydrogen` with `gemini-3.8-flash` / `gemini-3.5-flash-lite` and local Egyptian-Arabic fallbacks)) and `home.quick` (Apple Shortcut / Siri endpoint with `dryRun` preview and v5.8 WhatsApp formatting) actions plus a boolean `ai` flag in `hello`.
- **v5.8:** Simplified household (`Home`) WhatsApp purchase notifications to show only entry details plus the current balance, reserving the full monthly carry-forward/totals breakdown for payment and refund notifications.
- **v5.7:** Embedded the active `AKfycbyCCqu...` Apps Script deployment URL as `DEFAULT_SYNC_URL` for clean, short `?s=` links without `&d=`, and hid the legacy GAS in-app upload card when running on GitHub Pages.
- **v5.6:** Unified all invite, account, bulk, installment, and WhatsApp notification links onto GitHub Pages (`shareLink()`), hardened recipient `boot()` initialization and error states, and preserved legacy `script.google.com` links.
- **v5.5:** Automatically included the cryptocurrency wallet in Wealth totals, allocation charts, Zakah calculator, and reports (without double-counting existing `CRYPTO` asset rows); tightened reminder filtering with strict `forceAll === true`, `Africa/Cairo` trigger scheduling, clearer payment wording, dynamic email subjects, and split *Check due today* / *Preview all* buttons.
