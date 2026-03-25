---
description: Bootstrap new HustleStack project with complete development environment
---

## New Project Setup

1. **Prerequisites Check**
   - Bun v1.3.1+ installed
   - Node.js 22+ available
   - Git with SSH configured
   - VS Code with extensions installed

2. **Clone and Initialize**
   ```bash
   bun install
   ```

3. **Environment Configuration**
   ```bash
   cp .env.example .env.local
   # Edit .env.local with your credentials
   ```

4. **Development Services**
   ```bash
   # Terminal 1: Convex backend
   bunx convex dev
   
   # Terminal 2: Next.js frontend
   bun run dev
   
   # Terminal 3: Email development (optional)
   bun run email:dev
   ```

5. **Verify Setup**
   - Open http://localhost:3000
   - Check Convex dashboard at http://localhost:3001
   - Run `bun run lint` to verify code quality

6. **Initial Commit**
   ```bash
   git add .
   git commit -m "Initial project setup"
   ```

## Required Environment Variables

All variables must be configured in `.env.local`:

- **Core Application**
  - `NEXT_PUBLIC_APP_URL=http://localhost:3000`

- **Convex**
  - `CONVEX_DEPLOYMENT=dev:hustlestack-us`
  - `NEXT_PUBLIC_CONVEX_URL=https://xxx.convex.cloud`

- **Clerk Authentication**
  - `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_xxx`
  - `CLERK_SECRET_KEY=sk_test_xxx`
  - `CLERK_WEBHOOK_SECRET=whsec_xxx`

- **Stripe**
  - `STRIPE_SECRET_KEY=sk_test_xxx`
  - `STRIPE_WEBHOOK_SECRET=whsec_xxx`
  - `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_xxx`

- **Resend**
  - `RESEND_API_KEY=re_xxx`

- **PostHog**
  - `NEXT_PUBLIC_POSTHOG_KEY=phc_xxx`
  - `NEXT_PUBLIC_POSTHOG_HOST=https://eu.posthog.com`

- **Sentry**
  - `NEXT_PUBLIC_SENTRY_DSN=https://xxx@xxx.ingest.sentry.io/xxx`
  - `SENTRY_AUTH_TOKEN=sntrys_xxx`
  - `SENTRY_ORG=hustlestack`
  - `SENTRY_PROJECT=hustlestack-us`

## VS Code Extensions

Install these required extensions:
- Tailwind CSS IntelliSense
- ESLint
- Prettier
- TypeScript Importer
- Prisma (for schema reference)
- MDX

## Development Scripts

- `bun run dev` - Start Next.js with Turbopack
- `bun run build` - Production build
- `bun run lint` - ESLint + TypeScript check
- `bun run format` - Prettier formatting
- `bun run test` - Unit tests
- `bun run test:e2e` - E2E tests
- `bun run convex:dev` - Convex development
- `bun run convex:deploy` - Deploy Convex
- `bun run email:dev` - Email development server
