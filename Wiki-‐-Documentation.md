# 📘 DOLE-GIP Monitoring System — Full Documentation

> **Version**: 7.4.x &nbsp;|&nbsp; **Last Updated**: September 2026 &nbsp;|&nbsp; 🟠 **Production (Archived)**  
> **Repository**: [github.com/markjordanugtongspc/dole-system](https://github.com/markjordanugtongspc/dole-system)

---

## 📑 Table of Contents

1. [System Overview](#1--system-overview)
2. [Setup Instructions](#2--setup-instructions) _(→ README)_
3. [Database Schema](#3--database-schema)
4. [API Endpoints / Modules](#4--api-endpoints--modules)
5. [Frontend / Backend Structure](#5--frontend--backend-structure)
6. [Backend JavaScript Architecture](#6--backend-javascript-architecture)
7. [Version Control & Build Pipeline](#7--version-control--build-pipeline)
8. [Deployment Guide](#8--deployment-guide)
9. [Troubleshooting & FAQ](#9--troubleshooting--faq)

---

## 1. 🏛️ System Overview

### What is GIP?

The **GIP (Government Internship Program) Monitoring System** is a web-based management portal developed for the **Department of Labor and Employment (DOLE) — Lanao del Norte Provincial Field Office (LDNPFO)**. It was originally created during an OJT (On-the-Job Training) deployment and served as the primary tool for tracking GIP beneficiaries, monitoring the submission of Accomplishment Reports (AR) and Daily Time Records (DTR), managing assigned offices, and tracking requirement compliance.

> 🟠 **Production Status (Archived)**: This system **was deployed in production** and actively used by DOLE offices for live GIP operations — managing real beneficiary data, processing CSV imports, and generating official reports. It has since been **archived** as another developer overlapped and created their own system. The codebase remains fully functional and is preserved as a reference.

### Code Architecture (OOP with Sub-Children)

> **⚡ Important for Developers**: The entire JavaScript codebase is written following an **Object-Oriented Programming (OOP) pattern with sub-child functions**. Each major module in `backend/js/modules/` is structured as a parent controller that initializes and orchestrates multiple **sub-child functions** — each handling a specific responsibility within the module.

For example, `main.js` acts as the **root parent** that bootstraps all sub-children:

```
main.js (Root Parent Controller)
  ├── initSmartLoader()            ← FOUC prevention & pre-loading state
  ├── initDarkMode()               ← Theme before first paint
  ├── initLoginHandler()           ← Auth login flow
  ├── initLogoutHandler()          ← Auth logout flow
  ├── initMobileSplash()           ← Mobile responsive splash
  ├── initCharts()                 ← ApexCharts dashboard graphs
  ├── initGIPPage()                ← GIP beneficiary table (conditional)
  │   ├── loadBeneficiaries()      ← Fetches & renders table
  │   ├── bindFilterListeners()    ← Sort/filter handlers
  │   └── syncManager()            ← IndexedDB cache sync
  ├── initModalHandler()           ← Flowbite modal management
  ├── initNotifications()          ← Notification system
  ├── initWageCalculator()         ← Wage computation tool
  ├── initExportPage()             ← Export page (conditional)
  ├── loadUserProfile()            ← User profile fetch & cache
  └── initAutoYear()               ← Auto-set copyright year
```

This pattern is consistent across **all 20 modules** — the parent function initializes the feature, and sub-children handle granular tasks. Every function is annotated with `START` and `END` comments documenting its name and purpose.

### Purpose & Scope

| Objective | Description |
| :--- | :--- |
| **Beneficiary Monitoring** | Track GIP interns — personal data, contract periods, assigned offices, ROX GIP IDs (`ROX-RD-ESIG-YYYY-NNNN`), and enrollment status. |
| **AR & DTR Tracking** | Monitor submission of Accomplishment Reports (AR) and Daily Time Records (DTR) per beneficiary per period. |
| **Requirement Compliance** | Track document submissions (requirements) per beneficiary with status indicators. |
| **CSV Bulk Import** | Mass import beneficiary lists from CSV with automatic name format conversion, age calculation, employment period splitting, and duplicate protection. |
| **Wage Calculator** | Built-in daily wage computation tool for GIP beneficiaries. |
| **Analytics Dashboard** | Real-time interactive charts (ApexCharts) for beneficiary distribution, office breakdowns, and timeline analytics. |
| **Reports & Exports** | Export beneficiary lists, activity logs, and analytics reports. |
| **User Profile & Settings** | User account management with profile editing, dark mode, and text size preferences. |
| **Notifications** | In-app notification system for system events and updates. |
| **SSO Integration** | Single Sign-On via the DOLE Portal for unified authentication. |

### High-Level Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                     DOLE-GIP System                              │
│  ┌────────────┐  ┌────────────────┐  ┌───────────────────────┐  │
│  │  Entry      │  │  SSO Login     │  │  Frontend Pages       │  │
│  │  Redirector │  │  (DOLE Portal) │  │  (Dashboard, GIP,     │  │
│  │  (index.php)│  │                │  │  Export, Calculator)  │  │
│  └─────┬──────┘  └───────┬────────┘  └──────────┬────────────┘  │
│        │                 │                       │               │
│  ┌─────┴─────────────────┴───────────────────────┴────────────┐  │
│  │            Vite (Asset Bundler) + TailwindCSS v4            │  │
│  │       PHP Pages ← vite() helper injects built assets        │  │
│  └────────────────────────┬───────────────────────────────────┘  │
│                           │                                      │
│  ┌────────────────────────┴───────────────────────────────────┐  │
│  │              PHP API Layer (/api/*)                         │  │
│  │   auth · beneficiaries · check_duplicate · logs ·          │  │
│  │   notifications · profile · sso · gip/diagnostics          │  │
│  └────────────────────────┬───────────────────────────────────┘  │
│                           │                                      │
│  ┌────────────────────────┴───────────────────────────────────┐  │
│  │  Backend JS Modules (Vite-bundled, 20 OOP modules)         │  │
│  │  auth · charts · gip · modal · drawer · bulk_tool ·        │  │
│  │  export · notifications · settings · wage-calculator ·     │  │
│  │  db-manager · sync-manager · ajax-manager · darkmode       │  │
│  └────────────────────────┬───────────────────────────────────┘  │
│                           │                                      │
│  ┌────────────────────────┴───────────────────────────────────┐  │
│  │   Database: Supabase PostgreSQL (prod) / MySQL (dev)       │  │
│  │   Hybrid db.php auto-switches via ENV_KEY & USE_SUPABASE   │  │
│  └────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

### Technology Stack

| Component | Technology | Purpose |
| :--- | :--- | :--- |
| **Backend Language** | [PHP 8.2+](https://www.php.net/) | Server-side routing, API endpoints, database queries via PDO |
| **Asset Bundler** | [Vite v7.3](https://vite.dev/) | Bundles JS/CSS with HMR; PHP pages load via `vite()` helper |
| **Styling** | [TailwindCSS v4.1](https://tailwindcss.com/) + [Flowbite v4](https://flowbite.com/) | Utility-first CSS + premium UI components |
| **Database** | [Supabase PostgreSQL](https://supabase.com/) (prod) / [MySQL](https://www.mysql.com/) (dev) | Dual-mode: `db.php` auto-switches based on `ENV_KEY` |
| **Frontend SDK** | [@supabase/supabase-js v2.101](https://supabase.com/) | Client-side Supabase queries for real-time data |
| **Charts** | [ApexCharts](https://apexcharts.com/) | Interactive dashboard visualizations |
| **Alerts & Modals** | [SweetAlert2](https://sweetalert2.github.io/) + [Flowbite](https://flowbite.com/) | Confirmation dialogs, modals, drawers, toasts |
| **Animations** | [Animate.css](https://animate.style/) | CSS animation library for UI transitions |
| **Containerization** | [Docker](https://www.docker.com/) | Multi-stage Dockerfile (Node build → PHP+Nginx runtime) |
| **Local Dev Server** | [Laragon](https://laragon.org/) | PHP + MySQL local development environment |

---

## 2. 🛠️ Setup Instructions

> **📖 Full setup and installation instructions are maintained in the project README.**  
> **→ [Read the Setup Guide on GitHub](https://github.com/markjordanugtongspc/dole-system#-for-contributor-developers)**

The README covers everything you need to get started:
- Cloning the repository
- Installing frontend dependencies (`npm install`)
- Configuring environment variables (`config/.env`)
- Running the Vite dev server (`npm run dev`)
- Running the PHP backend (`php -S localhost:8000`)
- Docker deployment

> **⚠️ Important**: To obtain the full database credentials and Supabase access keys, contact the project maintainer — **Mark Jordan Ugtong** (`markjordanugtongspc`).

---

## 3. 🗄️ Database Schema

The system supports a **dual-database architecture** — Supabase PostgreSQL for production and MySQL (via Laragon) for local development. The `db.php` configuration auto-switches based on the `ENV_KEY` and `USE_SUPABASE` environment variables.

### Core Tables

| Table | Purpose |
| :--- | :--- |
| `users` | System user accounts — credentials, profile info, roles, activity status, profile pictures |
| `beneficiaries` | GIP interns — ROX GIP IDs, personal data, contract period (start/end dates), assigned office, designation, archival status |
| `offices` | DOLE offices — office codes and names for beneficiary assignment |
| `status_types` | Lookup table for beneficiary status values |
| `genders` | Lookup table for gender values |
| `accomplishment_reports` | AR submission tracking — period, date submitted, status per beneficiary |
| `daily_time_records` | DTR entries — date, weekday, status per beneficiary |
| `beneficiary_documents` | Requirement document tracking — document name and submission status |
| `absorption_logs` | Post-internship absorption records — where the beneficiary was absorbed, position, agency |
| `notifications` | In-app notification messages — user-targeted, read/unread status |

### Key Relationships

```
users (user_id)
  └──── notifications (notifications.user_id → users.user_id)

beneficiaries (beneficiary_id)
  ├──── offices (beneficiaries.office_id → offices.office_id)
  ├──── genders (beneficiaries.gender_id → genders.gender_id)
  ├──── status_types (beneficiaries.status_id → status_types.status_id)
  ├──── accomplishment_reports (ar.beneficiary_id → beneficiaries.beneficiary_id)
  ├──── daily_time_records (dtr.beneficiary_id → beneficiaries.beneficiary_id)
  ├──── beneficiary_documents (doc.beneficiary_id → beneficiaries.beneficiary_id)
  └──── absorption_logs (log.beneficiary_id → beneficiaries.beneficiary_id)
```

### Schema File Location

The complete SQL schema is available at [`config/database_schema.sql`](config/database_schema.sql) and can be imported directly into MySQL or adapted for PostgreSQL.

---

## 4. 🔌 API Endpoints / Modules

### PHP API Layer (`/api/`)

All API endpoints are PHP files that handle AJAX requests from the frontend JavaScript modules.

| Endpoint | Method(s) | Description |
| :--- | :--- | :--- |
| `/api/auth.php` | `POST` | User authentication — login, logout, session validation |
| `/api/beneficiaries.php` | `GET`, `POST`, `PUT`, `DELETE` | Full CRUD for GIP beneficiaries — list, create, update, archive, bulk import |
| `/api/check_duplicate.php` | `POST` | Pre-scan beneficiary names for duplicates before insertion |
| `/api/logs.php` | `GET`, `POST` | Activity log management — system events, user actions, audit trail |
| `/api/notifications.php` | `GET`, `POST`, `PUT` | Notification CRUD — create, list, mark as read |
| `/api/profile.php` | `GET`, `PUT` | User profile fetch and update (name, bio, avatar, settings) |
| `/api/gip/diagnostics.php` | `GET` | System diagnostics — database connectivity, environment checks |
| `/api/sso/callback.php` | `GET` | SSO callback handler from DOLE Portal |
| `/api/sso/directory.php` | `GET` | SSO service directory for system registration |

### Authentication Flow

1. User visits the system root (`/`) → `index.php` checks PHP session and localStorage
2. If **not authenticated**: redirected to the DOLE Portal login (`https://dole-portal.vercel.app/`)
3. DOLE Portal authenticates via SSO → redirects back to `/sso/callback/`
4. `callback.php` validates the SSO token, creates a PHP session, and stores user data in `localStorage`
5. User is redirected to `/frontend/dashboard/`
6. On every page, `auth.js` validates the session and manages login state

### Database Connection (`config/db.php`)

The `db.php` file is a hybrid database connector that:
- Loads environment variables from `config/.env`
- Auto-detects whether to use **MySQL** (local Laragon) or **PostgreSQL** (Supabase) based on `ENV_KEY`
- Provides a `getDB()` function returning a configured PDO instance
- Supports `DATABASE_URL` connection strings for cloud deployments

---

## 5. 📂 Frontend / Backend Structure

### Complete File Organization

```
dole-system/
├── api/                                # PHP API endpoints
│   ├── auth.php                        # Authentication endpoint
│   ├── beneficiaries.php               # Beneficiary CRUD (52KB — extensive)
│   ├── check_duplicate.php             # Duplicate name detection
│   ├── logs.php                        # Activity log management
│   ├── notifications.php               # Notification system
│   ├── profile.php                     # User profile management
│   ├── gip/
│   │   └── diagnostics.php             # System health diagnostics
│   └── sso/
│       ├── callback.php                # SSO callback handler
│       └── directory.php               # SSO service directory
│
├── backend/
│   ├── css/
│   │   ├── main.css                    # Global custom CSS (32KB)
│   │   └── loading.css                 # Loading spinner styles
│   ├── js/
│   │   ├── main.js                     # Root entry point — bootstraps all modules
│   │   └── modules/                    # 20 OOP modules (see Section 6)
│   │       ├── ajax-manager.js         # Centralized AJAX request handler
│   │       ├── auth.js                 # Login/logout/session management
│   │       ├── bulk_tool.js            # CSV bulk import tool
│   │       ├── charts.js              # ApexCharts dashboard visualizations
│   │       ├── darkmode.js             # Dark/Light mode toggle
│   │       ├── db-manager.js           # IndexedDB local cache manager
│   │       ├── drawer.js               # Beneficiary detail drawer (106KB)
│   │       ├── edit_drawer.js          # Beneficiary edit drawer (83KB)
│   │       ├── export.js               # Data export functionality
│   │       ├── gip.js                  # GIP beneficiary table controller (109KB)
│   │       ├── logger.js               # Console logging utility
│   │       ├── logs-export.js          # Activity log export
│   │       ├── modal.js                # Flowbite modal management (215KB)
│   │       ├── notifications.js        # Notification system
│   │       ├── settings.js             # User settings management
│   │       ├── supabase-client.js      # Supabase JS client instantiation
│   │       ├── sync-manager.js         # Server/IndexedDB sync orchestrator
│   │       ├── textsize.js             # Text size preferences
│   │       └── wage-calculator.js      # GIP daily wage computation
│   ├── src/
│   │   └── assets/                     # Backend static assets
│   └── GIP/                            # GIP-specific backend resources
│
├── frontend/
│   ├── aboutme/index.php               # Developer profile page
│   ├── calculate/index.php             # Wage calculator page
│   ├── components/
│   │   ├── notification.php            # Notification bell component
│   │   ├── printTemplate.php           # Print layout template
│   │   └── sidebar/                    # Sidebar navigation component
│   ├── dashboard/index.php             # Analytics dashboard page
│   ├── export/
│   │   ├── index.php                   # Data export page
│   │   └── log.php                     # Activity log export page
│   ├── GIP/index.php                   # GIP beneficiary management page
│   ├── images/                         # Images, logos, icons
│   ├── portal/
│   │   ├── aboutme/                    # Portal about page
│   │   └── dashboard/                  # Portal dashboard variant
│   └── user/
│       └── settings/index.php          # User settings page
│
├── config/
│   ├── .env                            # Active environment config (gitignored)
│   ├── .env.example                    # Template for environment configuration
│   ├── .env.development                # Development profile flag
│   ├── .env.production                 # Production environment overrides
│   ├── db.php                          # Hybrid database connector (MySQL/PostgreSQL)
│   ├── vite.php                        # Vite asset injection helper for PHP pages
│   ├── database_schema.sql             # Complete database schema
│   └── sample_data.sql                 # Sample data for development
│
├── sso/
│   └── callback/                       # SSO callback route
│
├── scripts/                            # Utility scripts
├── dist/                               # Production build output (Vite)
│
├── index.php                           # Entry redirector (→ Dashboard or DOLE Portal)
├── router.php                          # Page router for cloud/Vercel fallback
├── .htaccess                           # Apache URL rewriting
├── Dockerfile                          # Multi-stage Docker build
├── docker-compose.yml                  # Docker Compose orchestration
├── package.json                        # npm scripts and dependencies
├── vite.config.js                      # Vite build configuration
│
├── clean_duplicates.php                # CLI: automated duplicate cleanup
├── list_beneficiaries.php              # CLI: list active beneficiaries
└── manual_clean_duplicates.php         # CLI: manual cleanup with arguments
```

### Frameworks & Conventions

| Area | Convention |
| :--- | :--- |
| **Backend** | PHP 8.2+ with PDO for database access; `.env`-based configuration |
| **Asset Loading** | PHP pages call `vite('backend/js/main.js')` to inject Vite-bundled JS/CSS (dev HMR or production hashed files) |
| **Styling** | TailwindCSS v4.1 utility classes; Flowbite components; custom CSS in `backend/css/main.css` |
| **Dark Mode** | FOUC prevention via inline `<script>` that reads `localStorage`/cookies before first paint |
| **Modals** | All pop-up modals use Flowbite Modal API via `modal.js` — centralized modal management |
| **PHP HMR** | Vite plugin `php-hmr-reload` watches `.php` files and triggers full-reload on changes |
| **Module Pattern** | ES Modules; `main.js` imports and initializes all 20 sub-modules |
| **Code Comments** | Every function includes `START` and `END` comments with the function name and its main purpose |

---

## 6. 🧩 Backend JavaScript Architecture

### Module Overview

The system's JavaScript logic lives in `backend/js/modules/` — **20 OOP modules** that are all imported and orchestrated by `main.js`.

| Module | Size | Purpose & Sub-Children |
| :--- | :--- | :--- |
| **main.js** | 7KB | Root bootstrapper — imports and initializes all modules on `DOMContentLoaded` |
| **auth.js** | 22KB | Login/logout handlers, session management, smart loader (FOUC), mobile splash screen, base path resolver |
| **gip.js** | 109KB | GIP beneficiary table controller — loads, renders, sorts, filters, paginates beneficiary records with IndexedDB caching |
| **modal.js** | 215KB | Master modal handler — add/edit/view beneficiary modals, AR/DTR submission modals, document requirement modals, profile update modal |
| **drawer.js** | 106KB | Beneficiary detail drawer — off-canvas panel showing full beneficiary information, AR/DTR timeline, document checklist |
| **edit_drawer.js** | 83KB | Beneficiary edit drawer — editable form for all beneficiary fields, inline save with validation |
| **charts.js** | 63KB | ApexCharts dashboard — beneficiary distribution, office breakdowns, timeline graphs, gender stats |
| **bulk_tool.js** | 31KB | CSV bulk import — file parsing, name format conversion, age calculation, duplicate detection, batch insert |
| **export.js** | 34KB | Data export — generate downloadable reports from beneficiary data |
| **logs-export.js** | 20KB | Activity log export — export system event logs |
| **wage-calculator.js** | 40KB | Wage computation tool — daily wage calculation for GIP beneficiaries |
| **notifications.js** | 26KB | Notification system — fetch, display, mark-as-read, real-time polling |
| **settings.js** | 17KB | User settings — profile editing, preferences, text size, dark mode |
| **db-manager.js** | 14KB | IndexedDB manager — local cache for offline-capable beneficiary data |
| **sync-manager.js** | 10KB | Sync orchestrator — coordinates IndexedDB cache with server data for instant table loads |
| **ajax-manager.js** | 7KB | Centralized AJAX handler — request queueing, retry logic, error handling |
| **darkmode.js** | 6KB | Dark/light mode toggle — persists via localStorage and cookies |
| **supabase-client.js** | 1KB | Supabase JS client instantiation with Vite env variables |
| **textsize.js** | 2KB | Text size preference — adjustable body font size |
| **logger.js** | 1KB | Console logging utility — debug/info/warn/error with environment awareness |

### Data Flow: Beneficiary Table (Example)

```
User navigates to /frontend/GIP/
    │
    ▼
main.js detects #beneficiary-table-body → calls initGIPPage()
    │
    ▼
gip.js → loadBeneficiaries()
    │
    ├── 1. Check IndexedDB cache (db-manager.js)
    │   └── If cached → Render table instantly from cache
    │
    ├── 2. Fetch fresh data from /api/beneficiaries.php (ajax-manager.js)
    │   └── Server queries Supabase/MySQL via db.php
    │
    ├── 3. Update IndexedDB cache (sync-manager.js)
    │
    └── 4. Render table rows with sort/filter/pagination
            │
            ├── Row click → drawer.js → Show detail drawer
            ├── Edit button → edit_drawer.js → Show edit form
            ├── Add button → modal.js → Show add beneficiary modal
            └── Export button → export.js → Generate download
```

---

## 7. 🔄 Version Control & Build Pipeline

### Build Command

```bash
npm run build
```

This runs `vite build` which:
1. Compiles TailwindCSS v4.1 utility classes
2. Bundles all 20 JS modules into optimized chunks with vendor splitting:
   - `vendor-charts` (ApexCharts)
   - `vendor-swal` (SweetAlert2)
   - `vendor-flowbite` (Flowbite)
   - `vendor` (all other node_modules)
3. Generates a `dist/manifest.json` for PHP to resolve hashed asset URLs
4. Strips `console.*` and `debugger` statements from production output
5. Outputs to the `dist/` directory

### How PHP Loads Vite Assets

The `config/vite.php` helper function detects the environment:
- **Development** (`npm run dev` running): Injects Vite HMR client + raw module imports
- **Production** (built assets): Reads `dist/manifest.json` and injects hashed CSS/JS files

### Version Management

The app version is tracked in both `package.json` (`"version": "7.4.7"`) and `config/.env` (`APP_VERSION=7.4.7`).

---

## 8. 🚀 Deployment Guide

### Local Development (Laragon + Vite)

```bash
# 1. Clone & install
git clone https://github.com/markjordanugtongspc/dole-system.git
cd dole-system
npm install

# 2. Configure environment
cp config/.env.example config/.env
# Set ENV_KEY=localhost and USE_SUPABASE=false for MySQL mode

# 3. Start both servers
npm run dev          # Vite dev server → http://localhost:5173
php -S localhost:8000  # PHP server → http://localhost:8000
```

### Docker Deployment

The project includes a **multi-stage Dockerfile**:

**Stage 1 (Asset Builder):** Node.js 20 Alpine → `npm ci` → `npm run build`  
**Stage 2 (Runtime):** PHP + Nginx (richarvey/nginx-php-fpm) → copies built assets from Stage 1

```bash
# Build and run
docker-compose up --build

# Container available at:
# http://localhost:80 (HTTP)
# https://localhost:443 (HTTPS)
```

**Docker environment variables** (set in `docker-compose.yml`):

| Variable | Default | Description |
| :--- | :--- | :--- |
| `APP_ENV` | `development` | Environment profile |
| `ENV_KEY` | `localhost` | Database profile selector |
| `APP_DEBUG` | `true` | Enable debug mode |
| `DEBUG_MODE` | `true` | Verbose logging |
| `PHP_MEMORY_LIMIT` | `256M` | PHP memory allocation |
| `PHP_FPM_MAX_CHILDREN` | `10` | PHP-FPM worker processes |

### Production Build (Cloud / Render)

```bash
npm run build
```

Then deploy with PHP+Nginx on any cloud provider. The `router.php` handles server-side routing for platforms without `.htaccess` support.

---

## 9. ❓ Troubleshooting & FAQ

### Common Issues

#### ❌ Blank page / white screen after login
**Cause**: Vite assets not loading — either `npm run dev` is not running, or `dist/` is missing.  
**Fix**: Run `npm run dev` for development, or `npm run build` to generate production assets.

#### ❌ Database connection refused
**Cause**: Wrong `ENV_KEY` or missing database credentials.  
**Fix**:
1. For local MySQL: Set `ENV_KEY=localhost`, `USE_SUPABASE=false` in `config/.env`
2. For Supabase: Set `ENV_KEY=production`, `USE_SUPABASE=true` with valid connection string
3. Ensure Laragon (MySQL) or Supabase is running

#### ❌ `VITE_USE_SUPABASE is not defined`
**Cause**: Missing or misconfigured `config/.env` file.  
**Fix**: Copy `config/.env.example` to `config/.env` and fill in all values.

#### ❌ PHP HMR not reloading on file changes
**Cause**: Vite watcher not detecting PHP changes.  
**Fix**: Ensure `npm run dev` is running — the `php-hmr-reload` Vite plugin watches `.php` files and triggers full-reload.

#### ❌ CSV import skips all records
**Cause**: All names already exist in the database (duplicate protection via `check_duplicate.php`).  
**Fix**: Archive existing records first, or modify CSV data.

#### ❌ SSO callback fails / redirect loop
**Cause**: SSO token validation failure or misconfigured callback URL.  
**Fix**: Verify the DOLE Portal SSO configuration and callback URL matches your deployment domain.

#### ❌ Docker container starts but pages are blank
**Cause**: Vite build failed in Stage 1 of Dockerfile.  
**Fix**: Run `npm run build` locally first to verify the build succeeds, then rebuild the Docker image.

### FAQ

**Q: Can I run this with MySQL only (no Supabase)?**  
A: Yes. Set `ENV_KEY=localhost` and `USE_SUPABASE=false` in `config/.env`. Import `config/database_schema.sql` into your MySQL database.

**Q: Why does the system redirect to DOLE Portal on first visit?**  
A: All DOLE systems use unified SSO. Unauthenticated visits are redirected to the DOLE Portal login page for authentication.

**Q: How do I add a new frontend page?**  
A: Create a folder in `frontend/<page-name>/` with an `index.php`. Include `vite('backend/js/main.js')` for assets. Add the route in `router.php` and sidebar navigation.

**Q: What is the difference between `drawer.js` and `edit_drawer.js`?**  
A: `drawer.js` opens a **read-only** detail panel; `edit_drawer.js` opens an **editable form** for the same beneficiary.

**Q: How does the IndexedDB caching work?**  
A: `db-manager.js` stores beneficiary data locally in IndexedDB. `sync-manager.js` coordinates cache freshness. On the GIP page, data loads instantly from cache while a background fetch updates it — giving an instant-loading table experience.

**Q: What are the CLI tools for?**  
A: Three PHP scripts for database maintenance:
- `list_beneficiaries.php` — List all active beneficiaries (alphabetical)
- `clean_duplicates.php` — Auto-detect and remove duplicate entries
- `manual_clean_duplicates.php` — Manual cleanup with `--preserve`, `--delete`, and `--rename` arguments

---

> **📝 Developed by**: Mark Jordan Ugtong — DOLE LDNPFO OJT  
> **📧 Contact**: `markjordanugtongspc` on GitHub  
> **⚖️ License**: Internal project for the Department of Labor and Employment (DOLE)
