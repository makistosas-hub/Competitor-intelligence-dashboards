# RivalSense - Competitor Intelligence Monitor

AI-powered competitor intelligence dashboard that tracks pricing changes, product launches, website updates, hiring signals, and positioning shifts in real-time.

## Tech Stack

- **Frontend**: Next.js 16 (App Router) + React 19
- **Backend**: Convex (real-time serverless database & functions)
- **Styling**: Tailwind CSS v4
- **Payments**: Stripe (subscriptions + webhooks)
- **Icons**: Lucide React
- **Auth**: Convex Auth + Google OAuth

## Features

- **5 Monitoring Modules**: Pricing, Product, Website, Hiring, Positioning
- **AI-Powered Analysis**: Automatic significance scoring (1-10) for detected changes
- **Real-time Alerts**: Notifications for competitor changes with read/dismiss management
- **Tier-based Plans**: Free Trial, Starter, Pro, Enterprise
- **Team Collaboration**: Organization management with role-based access (Owner, Admin, Member)
- **Stripe Integration**: Subscription management with checkout and customer portal

## Getting Started

### Prerequisites

- Node.js 18+
- Convex account ([convex.dev](https://convex.dev))
- Stripe account (for payments)

### Setup

1. Install dependencies:
   ```bash
   npm install
   ```

2. Copy the environment template:
   ```bash
   cp .env.local.example .env.local
   ```

3. Fill in your environment variables in `.env.local`

4. Start the Convex dev server:
   ```bash
   npx convex dev
   ```

5. Start the Next.js dev server:
   ```bash
   npm run dev
   ```

6. Open [http://localhost:3000](http://localhost:3000)

## Environment Variables

See `.env.local.example` for the full list. Key variables:

| Variable | Description |
|----------|-------------|
| `NEXT_PUBLIC_CONVEX_URL` | Convex deployment URL |
| `CONVEX_DEPLOYMENT` | Convex deployment ID |
| `STRIPE_SECRET_KEY` | Stripe secret key |
| `STRIPE_WEBHOOK_SECRET` | Stripe webhook signing secret |
| `OPENROUTER_API_KEY` | OpenRouter API key for AI analysis |

## Project Structure

```
app/                    # Next.js App Router pages
  dashboard/            # Protected dashboard routes
  api/stripe/webhook/   # Stripe webhook handler
convex/                 # Convex backend
  schema.ts             # Database schema
  stripe/               # Stripe integration
  monitoring/           # Monitoring scheduler
  ai/                   # AI analysis
  lib/                  # Shared utilities
lib/                    # Frontend constants
```

## License

Private - All rights reserved.
