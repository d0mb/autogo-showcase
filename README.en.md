# AutoGo — sales management for car dealerships

[🇧🇷 Português](README.md) · 🇺🇸 English

> This repository is a **showcase**: it describes the product, the architecture and the technical decisions. The source code is private because AutoGo is a commercial product. In interviews I walk through the code on a screen share.

**Website:** https://autogo.com.br · **Author:** [Helder Dombroski](https://www.linkedin.com/in/helder-dombroski-1b61a237/), founder and sole developer · **In development since:** March 2023 · **Status:** in production, with real users for about 2 years, in early sales

## The problem

A car dealership runs on four things that usually live in separate places: incoming contacts (almost always through WhatsApp), the vehicle inventory, the appraisal of the car a customer wants to trade in, and the team's sales targets. When each one sits in a spreadsheet or in a salesperson's head, the manager cannot tell which contacts are stalled, salespeople forget to follow up, and trade-in appraisals take too long.

I know this problem from the inside: I was the general manager of a dealership. AutoGo solves what I saw on the sales floor every day.

## Who it is for

Independent and franchised car dealerships in Brazil, with access profiles for administrator, manager, salesperson, front desk and SDR (pre-sales). Each person only sees what their role and store allow.

## What the product does

| Area | What it delivers |
|---|---|
| Kanban CRM | Lead pipeline; leads with no activity move between stages on their own, by a job scheduled in the database |
| Lead scoring | Automatic lead scoring, in use in production |
| Inventory | Registration and tracking of the store's vehicles |
| Trade-in appraisal | Lookup against the FIPE table (the Brazilian reference for vehicle prices) |
| Targets and proposals | Team targets and sales proposals |
| Subscriptions | Paid plans with Stripe: checkout, customer portal and webhook |
| AI | Chat, analyses, report insights, text improvement and notifications with the Gemini API; per-salesperson insights precomputed by a scheduled job |
| WhatsApp | Chrome extension that connects WhatsApp Web to the CRM (see below) |

## Architecture

```mermaid
flowchart LR
    subgraph Users["Users"]
        NAV["Browser<br/>(web application)"]
        EXT["Chrome extension<br/>on WhatsApp Web"]
    end

    subgraph Vercel["Vercel (São Paulo region)"]
        MW["Security middleware"]
        APP["Next.js App Router<br/>React pages"]
        API["API Routes<br/>(TypeScript)"]
    end

    subgraph Supabase["Supabase"]
        AUTH["Auth"]
        PG[("PostgreSQL<br/>Row Level Security")]
        CRON["pg_cron<br/>scheduled jobs"]
    end

    STRIPE["Stripe"]
    GEMINI["Gemini API"]
    FIPE["FIPE table"]

    NAV --> MW --> APP
    APP --> API
    API --> AUTH
    API --> PG
    CRON --> PG
    API <--> STRIPE
    API --> GEMINI
    API --> FIPE
    EXT --> AUTH
    EXT --> PG
    EXT --> GEMINI
```

The web application is a single Next.js project: pages and API live in the same repository. The database is more than storage. The rules for who can see what live in it, as Row Level Security policies, so they apply equally to the web application and to the Chrome extension.

### Chrome extension (AutoGo Workspace)

Salespeople serve customers on WhatsApp Web. The extension opens a side panel next to the conversation and lets them, without leaving it, classify the contact as a lead, add notes, use saved replies and media, and ask the AI for a summary of the conversation.

- Manifest V3: service worker, content script and side panel (`sidePanel`).
- The user session is kept in the service worker; the content script only deals with the WhatsApp Web page.
- The WhatsApp Web DOM selectors are isolated in their own file, because they change without notice and must be replaced without touching anything else.

## Technologies and the role of each

| Technology | Role in AutoGo |
|---|---|
| TypeScript (`strict` mode) | Language of the whole web application, from component to API route |
| Next.js (App Router) and React | Pages and API in the same project |
| Tailwind CSS | Interface styling |
| Supabase (Auth and PostgreSQL) | Authentication and database |
| PostgreSQL | Data model, functions, triggers and RLS policies, in versioned SQL migrations |
| pg_cron | Scheduled jobs inside the database |
| Stripe | Subscriptions: checkout, customer portal and webhook |
| Google Gemini API | Chat, analyses, insights and conversation summaries, at request time |
| TensorFlow.js | Lead scoring (dense network) and the forecast used by the scheduled insights (LSTM) |
| Jest and Playwright | Integration and end-to-end tests |
| GitHub Actions and Husky | Continuous integration and git hooks |
| Vercel | Hosting and deployment of the web application |
| Chrome Extensions (Manifest V3) | Integration with WhatsApp Web |

## Technical decisions

**Authorization in the database, not only in the application.** Access control by role and by store is enforced with Row Level Security in PostgreSQL. A faulty API route does not leak another store's data, because the query already comes back filtered. The cost is real: there are 261 policies to maintain, and every new table means thinking about policies before code.

**Schema versioned in migrations.** Every database change is a SQL file in the repository (124 migrations); the schema history is the git history.

**Automatic lead movement inside the database.** The pipeline rules run as a SQL function scheduled with `pg_cron`, and every movement is logged. The rule does not depend on an application server being awake.

**Insights outside the request path.** Each salesperson's insights are precomputed by a scheduled job, with an in-house analysis engine, and written to a cache; the dashboard reads the finished result instead of waiting for the computation.

**A single call point for the LLM, with a fallback.** Every call to Gemini goes through the same service. When the API fails, the route returns a fallback answer, and the screen is not left empty.

**Security at the edge.** A middleware applies rate limiting, and the security headers are set in the deployment configuration.

**Outgoing webhooks that do not block the sale.** When a sale is closed, outgoing webhooks are fired asynchronously.

## How it is tested

- **Jest**: five integration suites.
- **Playwright**: end-to-end tests on three browsers, with three user roles.
- **GitHub Actions**: the continuous integration pipeline starts a test PostgreSQL and runs the suites. The pipeline passes on `main`.
- **Git hooks** (Husky): lint and type checking on commit; tests, build and dependency audit on push.

## How it is deployed

- **Production on Vercel**, in the São Paulo region.
- **Staging on a self-managed server** (Linux VPS with PM2).
- **Database on Supabase**, with the schema in versioned SQL migrations.

## Code numbers

| Metric | Value | How it was measured |
|---|---|---|
| Commits in the current repository | 437 | `git rev-list --all --count`, November 2026 |
| Versioned SQL migrations | 124 | `git ls-files` on the migration folders |
| Row Level Security policies | 261 | Occurrences of `CREATE POLICY` in the migrations |
| TypeScript files | 948 | Versioned `.ts` and `.tsx` files |

The product has gone through earlier names and versions since 2023. The current version is a complete rewrite, started in July 2025; the numbers above refer to it.

## Contact

- Email: helderd@gmail.com
- LinkedIn: https://www.linkedin.com/in/helder-dombroski-1b61a237/
- GitHub: https://github.com/d0mb
