# WelfareMS — Community Welfare Management System

A full-featured web application for managing community welfare groups: members, contributions, and welfare payouts.

## Tech Stack

- **React 19** + TypeScript
- **Vite** (build tool)
- **Tailwind CSS v3**
- **Supabase** (database + auth)
- **TanStack Query** (data fetching)

---

## Quick Start

### 1. Set up Supabase

1. Go to [supabase.com](https://supabase.com) and open your project
2. Navigate to **SQL Editor**
3. Paste and run the contents of `supabase/schema.sql`

### 2. Configure environment

The `.env` file is pre-filled with your Supabase credentials. If you need to change projects:

```bash
cp .env.example .env
# Edit .env with your new credentials
```

### 3. Install dependencies

```bash
npm install
# or: yarn install
```

### 4. Run locally

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173)

### 5. Build for production

```bash
npm run build
```

Output goes to `dist/` — deploy this folder anywhere.

---

## Deploy to Vercel

1. Push this folder to a GitHub repository
2. Import the repo in [vercel.com](https://vercel.com)
3. Add environment variables in Vercel dashboard:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_PUBLISHABLE_KEY`
4. Deploy

The `vercel.json` file handles SPA routing automatically.

---

## Features

| Module | Description |
|--------|-------------|
| **Dashboard** | Stats overview, monthly collections chart, pending payouts |
| **Members** | Register members, view profiles, update status |
| **Contributions** | Record payments (M-PESA, cash, bank), filter by month/year |
| **Welfare Payouts** | Submit requests, approve/reject/disburse workflow |
| **Reports** | Member summary, contributions detail, payout history — all CSV exportable |

---

## Project Structure

```
src/
├── components/
│   └── layout/        # AppLayout, sidebar navigation
├── hooks/             # Data hooks (React Query + Supabase)
│   ├── useAuth.tsx
│   ├── useMembers.ts
│   ├── useContributions.ts
│   ├── usePayouts.ts
│   └── useDashboard.ts
├── lib/
│   ├── supabase.ts    # Supabase client
│   └── utils.ts       # Formatters, helpers
├── pages/             # Full page components
│   ├── LoginPage.tsx
│   ├── DashboardPage.tsx
│   ├── MembersPage.tsx
│   ├── ContributionsPage.tsx
│   ├── PayoutsPage.tsx
│   └── ReportsPage.tsx
├── types/index.ts     # TypeScript interfaces
├── App.tsx            # Root component + router
└── main.tsx           # Entry point

supabase/
└── schema.sql         # Full database schema — run this first
```
