# Tracking Indian IPOs without the clutter, stale numbers, or manual chaos

**IPOUpdates** is a full-stack **Node.js, Express, and MongoDB** platform for Indian **Mainboard, SME, and DRHP** IPOs — combining a fast public tracker (live GMP board, intraday trend charts, 12-section detail pages, allotment links, and a profit calculator) with a private, role-protected editorial admin studio and staging pipeline.

> **Private source code.** This repository is a public showcase containing documentation, architecture notes, and screenshots only. The production source code is kept private; happy to walk through the codebase, data model, and engineering decisions during interviews.
>
> **Live demo:** [ipoupdate.onrender.com](https://ipoupdate.onrender.com/)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/01_home_hub_dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/01_home_hub_light.png">
  <img alt="IPOUpdates homepage and live GMP board" src="assets/01_home_hub_light.png">
</picture>

---

## The problem
Retail IPO investors in India typically bounce across five different tabs just to answer basic questions: *Is the issue still open? What is the latest GMP and how has it moved today? Where are the company's financials and OFS vs. fresh-issue split? Which registrar hosts allotment? What is my realistic listing gain per lot?*

Existing tracker sites are often slow, ad-heavy, and inconsistent about lifecycle status — showing "Open" after closing hours, overwriting historical GMP without timestamps, or publishing incomplete drafts.

**IPOUpdates** solves both sides of the problem:
1. **For retail investors:** one clean, structured, fast hub covering everything from DRHP filing to listing day.
2. **For editors / operators:** a disciplined staging, validation, and audit-logged workflow so bad or half-baked data never hits the public site.

---

## Key capabilities
1. **IST-aware IPO lifecycle engine:** automatically resolves every issue across **9 statuses** (`DRHP Filed`, `Upcoming`, `Open`, `Closing Today`, `Closed`, `Allotment Today`, `Allotment`, `Listing Today`, `Listed`) using `Asia/Kolkata` dates, with automatic homepage bucketing (`Open`, `Pending`, `DRHP`, `Closed`) and a manual override mode when dates shift unexpectedly.
2. **12-section structured IPO pages (`/ipo/:slug`):** covers price band, fresh issue vs. OFS, lot breakdowns, timelines, registrar allotment links, lead managers, market maker, financials (Revenue, EBITDA, Profit, Assets, Net Worth, Borrowings), promoters, business activities, products/services, and FAQs.
3. **Timestamped GMP history & trend charts (`/gmp`, `/gmp/:slug`):** every GMP update is stored as an immutable history entry with value, timestamp, note, and editor attribution — powering daily and intraday trend charts instead of silently overwriting the last number.
4. **Investor tools (`/calculator`, `/allotment`):** built-in profit estimator and direct registrar allotment directory.
5. **Private editorial staging pipeline (`/admin`):** newly discovered IPOs land in a `PendingIPO` review queue, pass completeness checks, and require explicit approval before publishing to live listings.
6. **Full operational audit trail:** tracks **10 distinct actions** across content, GMP, subscriptions, staff roles, and staging reviews (`IPO_CREATE`, `IPO_UPDATE`, `IPO_DELETE`, `GMP_UPDATE`, `SUBSCRIPTION_UPDATE`, `USER_ROLE_UPDATE`, `PENDING_STAGED`, `PENDING_SCAN`, `PENDING_APPROVED`, `PENDING_REJECTED`).
7. **Dual-theme UI (Light & Dark):** every public page and the private admin studio are designed and tested in both light and dark modes.

---

## Product tour
Every view is shown in **both Light and Dark themes** (the hero banner above automatically adapts to your GitHub theme).

**1. Public IPO hub (`/`):** Mainboard, SME, and DRHP listings grouped cleanly by live status bucket.

| Light Mode | Dark Mode |
| :---: | :---: |
| ![Public IPO hub - Light](assets/01_home_hub_light.png) | ![Public IPO hub - Dark](assets/01_home_hub_dark.png) |

**2. 12-section IPO detail page (`/ipo/:slug`):** full issue profile, key dates, lot table, multi-period financials, and company overview.

| Light Mode | Dark Mode |
| :---: | :---: |
| ![IPO detail page - Light](assets/02_ipo_detail_light.png) | ![IPO detail page - Dark](assets/02_ipo_detail_dark.png) |

**3. Live GMP board & trend charts (`/gmp`, `/gmp/:slug`):** daily and intraday grey market premium movements with full update timestamps.

| Light Mode | Dark Mode |
| :---: | :---: |
| ![GMP board and trend chart - Light](assets/03_gmp_trends_light.png) | ![GMP board and trend chart - Dark](assets/03_gmp_trends_dark.png) |

**4. Profit calculator (`/calculator`):** lot-wise listing gain estimation based on live or custom GMP assumptions.

| Light Mode | Dark Mode |
| :---: | :---: |
| ![Profit calculator - Light](assets/04_calculator_light.png) | ![Profit calculator - Dark](assets/04_calculator_dark.png) |

**5. Allotment directory (`/allotment`):** direct registrar links and status guidance in one place so investors can check allotment without hunting for URLs.

| Light Mode | Dark Mode |
| :---: | :---: |
| ![Allotment directory - Light](assets/05_allotment_light.png) | ![Allotment directory - Dark](assets/05_allotment_dark.png) |

---

## System architecture & data flow

```mermaid
flowchart LR
    U[Public Investors] -->|HTTPS| S[Express.js Server]
    A[Admin / Editors] -->|HTTP-only JWT Cookie + RBAC| S

    S --> SEC[Security Middleware<br/>Helmet CSP · Rate Limiting · trust proxy]
    SEC --> API[REST API<br/>/api/auth · /api/ipos · /api/pending-ipos]
    SEC --> UI[Public UI &<br/>Non-Indexed Admin Studio]

    API --> DISC[Discovery & Staging Pipeline<br/>Pending Queue · Completeness Check]
    API --> LIFE[IST Lifecycle Engine<br/>9 Statuses · Auto/Manual Mode]
    API --> DB[(MongoDB Atlas)]
    DISC --> DB

    API -.->|/sitemap.xml| SEO[Search Engines]
    MON[Health Probe /api/health] -.-> S
```

| Layer | Responsibility | Key design choice |
| :--- | :--- | :--- |
| **API & Server** | REST endpoints, SSR-free SPA fallback, dynamic XML sitemap, error handling | `trust proxy` enabled for accurate rate limiting and secure cookies behind Render / Railway / Fly.io / Nginx |
| **Lifecycle Engine** | Computes status and homepage bucket from dates | Explicit `Asia/Kolkata` timezone math prevents off-by-one-day flips on UTC cloud servers |
| **Data Model** | `IPO`, `PendingIPO`, `User`, `AuditLog` | Normalized financial rows, lot tables, FAQs, and append-only GMP history subdocuments |
| **Staging Workflow** | Discovery → Pending queue → Completeness validation → Approval | Keeps unverified or partial records out of public listings until reviewed |
| **Security & Auth** | RBAC portal, JWT cookies, password hashing | `bcryptjs`, HTTP-only cookies, startup secret check, tiered rate limits (60 req/15 min auth, 600 req/15 min API) |
| **Container & Ops** | Production packaging and health monitoring | `node:20-alpine` Docker image running as non-root `appuser`, `/api/health` DB probe, graceful `SIGTERM`/`SIGINT` shutdown |

---

## Security & engineering choices (why you can trust the build)
- **Strict HTTP hardening:** Helmet configured with an explicit Content Security Policy (`default-src 'self'`, `script-src 'self'`), `x-powered-by` disabled, and `1mb` JSON payload cap.
- **No public signup leak:** admin registration is locked down in production (`ALLOW_PUBLIC_SIGNUP=false`), and `/admin` explicitly sends `X-Robots-Tag: noindex, nofollow`.
- **Safe production startup:** rejects weak default JWT secrets in production and warns on default admin credentials.
- **Smart caching & SEO:** dynamic `/sitemap.xml` generated straight from live IPO slugs and `updatedAt` timestamps, `no-cache` on HTML shells, and 7-day caching on image assets.
- **Automated verification:** backed by an end-to-end verification suite covering API flows, auth guards, staging workflow, and data integrity.

---

## Tech stack
- **Backend:** Node.js (≥ 18), Express.js
- **Database:** MongoDB, Mongoose
- **Frontend:** HTML5, CSS3, Vanilla JavaScript (custom responsive UI and trend charts)
- **Security & Auth:** Helmet, Express Rate Limit, JSON Web Tokens (JWT), bcryptjs, Cookie Parser
- **Deployment & Tooling:** Docker (`node:20-alpine`), MongoDB Atlas, Render / Railway / Fly.io

---

## Limitations & trade-offs
- **Client-side code visibility:** as with any web application, browser-delivered UI files are visible in DevTools; all backend logic, discovery/staging services, models, and admin APIs remain strictly private.
- **Editorial verification required:** GMP is an unofficial, sentiment-driven indicator — the platform stores timestamped history and requires editorial review rather than treating it as guaranteed listing price.
- **Private admin interface:** live admin credentials and screenshots of the internal `/admin` portal are intentionally excluded from this public showcase; the editorial studio, staging queue, and audit logs can be demoed live during an interview.
- **Cold starts on free hosting:** if deployed on a free-tier PaaS, the first request after idle periods may take ~30–50 seconds unless warmed by a health monitor against `/api/health`.

---

## Skills demonstrated
Full-stack web development (Node.js, Express, REST API design) · MongoDB schema design & Mongoose modelling · timezone-aware state machines (`Asia/Kolkata`) · data ingestion, staging & completeness validation · authentication, RBAC & audit logging · web security hardening (Helmet CSP, rate limiting, JWT cookies) · SEO engineering (dynamic XML sitemaps, caching headers, `noindex` admin isolation) · Docker containerization & cloud deployment · automated E2E verification.

---

## Author
**Harsh Trivedi**  
**MBA (Computer Management) | Data & Business Analytics & Financial Markets**

**Certifications:** NISM Research Analyst (Series XV) · NISM Equity Derivatives (Series VIII)

**GitHub:** [github.com/harsh-1817](https://github.com/harsh-1817) · **LinkedIn:** [harsh-trivedi-679657149](https://www.linkedin.com/in/harsh-trivedi-679657149/) · **Email:** [harshshivamtrivedi@gmail.com](mailto:harshshivamtrivedi@gmail.com)
