# TrustStay

A room rental platform for Nepal that requires landlord identity verification, holds deposits securely, and flags suspicious listings using automated fraud-risk scoring.

> Final Year Project, CS6P05NP. London Metropolitan University, delivered at Informatics College Pokhara.

## Problem

Students renting rooms in Nepal often find listings through social media groups or general classifieds pages. Scammers copy genuine listings at lower prices, pressure tenants to pay deposits before viewing, or collect identity documents under the pretext of screening. Existing platforms such as SajiloMandu make landlord verification optional and process all payments off-platform, so the tenant carries the financial risk.

## Solution

TrustStay makes verification mandatory before a landlord can list a room or receive a deposit. Deposits are paid through the platform and held until move-in is confirmed. Every listing receives a fraud-risk score from 0 to 100, so suspicious listings are reviewed before a tenant sees them.

## Key features

- **Role-based access** for tenants, landlords and administrators
- **Landlord verification** with document upload, OCR name matching, duplicate-ID detection and administrator approval
- **Listing management** with ward-based search and filters
- **Booking and viewing requests**
- **Deposit payment** through eSewa and Khalti (sandbox), restricted to verified landlords
- **Fraud reporting** from tenants, feeding the risk score
- **Automated fraud-risk scoring** using four weighted signals (see below)
- **Duplicate detection** for listing photos and ID documents using perceptual hashing
- **Administrator dashboard** with review queues, charts and an activity log
- **Email notifications** for key events

## Fraud-risk scoring

Each listing is scored from 0 to 100 using four signals:

| Signal | Maximum points | Basis |
|---|---|---|
| Price deviation | 30 | Price compared with the median of comparable active listings in the same ward and room type |
| Account age | 25 | Days since the landlord's account was created |
| Prior reports | 25 | Number of valid fraud reports against the landlord |
| Duplicate image | 20 | Photo matches an image on a different landlord's account |

| Score | Tier | Action |
|---|---|---|
| 0 to 39 | Low | Listing goes live |
| 40 to 69 | Medium | Listing goes live and is flagged for administrator review |
| 70 to 100 | High | Listing is paused and the landlord is notified |

The price signal scores zero when fewer than five comparable listings exist, and it is marked as insufficient data. The weights and thresholds were chosen by the author and tuned on synthetic test data. They are starting points, not values validated against a real market.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Next.js, React, Tailwind CSS |
| Backend | Node.js, Express |
| Database | PostgreSQL |
| Authentication | Supabase Auth (authentication only) |
| Document checks | Tesseract.js (OCR), blockhash-core (perceptual hashing) |
| Payments | eSewa and Khalti (sandbox) |
| Maps | Leaflet.js with OpenStreetMap |
| Email | Nodemailer |
| Hosting | Cloudflare Pages (frontend), Render (backend), Supabase (database) |

## Project structure

```
truststay/
├── frontend/          Next.js application
├── backend/           Node.js and Express API
├── database/          schema.sql and seed scripts
├── docs/              ERD, feature list, wireframe exports, proposal
├── tests/             test cases and results
└── README.md
```

## Getting started

### Prerequisites

- Node.js 20 or later
- PostgreSQL 15 or later, or a Supabase project
- Git

### Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/shovies/truststay.git
   cd truststay
   ```

2. Install dependencies:

   ```bash
   cd backend && npm install
   cd ../frontend && npm install
   ```

3. Copy the environment template and fill in your own values:

   ```bash
   cp backend/.env.example backend/.env
   ```

4. Create the database:

   ```bash
   psql "$DATABASE_URL" -f database/schema.sql
   ```

5. Load the test data (optional):

   ```bash
   node database/seed.js
   ```

6. Start the backend and frontend, each in its own terminal:

   ```bash
   cd backend && npm run dev
   cd frontend && npm run dev
   ```

## Environment variables

Real values must never be committed. See `backend/.env.example` for the full list.

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_ANON_KEY` | Public Supabase key |
| `ESEWA_MERCHANT_ID` | eSewa test merchant ID |
| `KHALTI_SECRET_KEY` | Khalti test secret key |
| `SMTP_HOST` | Email server for notifications |

## Running tests

```bash
cd backend && npm test
```

The tests cover the price rule, the risk-score tiers and role-based access control. Results are recorded in `tests/results.md`.

## Test data

The seed script generates synthetic listings across selected wards of Pokhara, with at least six active listings per ward and room type. It also includes deliberately suspicious listings, boundary cases and fraud reports so that each rule can be checked. All seeded records are marked with `is_seed = true`, so they can be removed and regenerated.

## Documentation

- [Proposal](docs/proposal.docx)
- [Feature list](docs/TrustStay_Feature_List.docx)
- [Entity-relationship diagram](docs/truststay_chen_erd.drawio)
- [Database schema](database/schema.sql)
- Wireframes: Figma link to be added

## Limitations

- The platform uses eSewa and Khalti sandbox environments only. No real money is processed.
- Identity checks reduce the risk of fraud but cannot prevent it entirely. A forged document can still pass automated checks, which is why administrator approval is required.
- The scoring weights were tuned on synthetic data and have not been validated against real Nepali rental listings.
- Coverage is limited to the selected wards of Pokhara.

## Author

Shourav Gurung
London Met ID: 24044491
College ID: NP04CP4A240224
Group: L3C7

## Licence

Not licensed. Academic project submitted for CS6P05NP.