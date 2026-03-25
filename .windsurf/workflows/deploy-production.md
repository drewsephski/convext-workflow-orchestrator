---
description: Production deployment with Vercel and environment setup
---

## Production Deployment Workflow

1. **Pre-Deployment Checklist**
   ```bash
   # Run all tests
   bun run test
   bun run test:e2e
   
   # Check code quality
   bun run lint
   bun run build  # Verify build succeeds
   ```

2. **Environment Variables**
   Verify production variables in Vercel dashboard:
   - `NEXT_PUBLIC_CONVEX_URL` - Convex production URL
   - `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` - Clerk live key
   - `CLERK_SECRET_KEY` - Clerk production secret
   - `STRIPE_SECRET_KEY` - Stripe live mode key
   - `STRIPE_WEBHOOK_SECRET` - Stripe webhook secret
   - `RESEND_API_KEY` - Resend API key
   - `NEXT_PUBLIC_POSTHOG_KEY` - PostHog production key
   - `NEXT_PUBLIC_SENTRY_DSN` - Sentry DSN

3. **Deploy Convex**
   ```bash
   bun run convex:deploy
   # Verify deployment in Convex dashboard
   ```

4. **Deploy Application**
   ```bash
   # Push to main branch
   git add .
   git commit -m "Production deployment"
   git push origin main
   
   # Deploy to Vercel (if auto-deploy not configured)
   vercel --prod
   ```

5. **Post-Deployment Verification**
   ```bash
   # Test production endpoints
   curl https://your-domain.vercel.app/api/health
   
   # Check Vercel Function Logs
   # Check Sentry for errors
   # Verify PostHog events
   ```

## Vercel Configuration

### `vercel.json`
```json
{
  "framework": "nextjs",
  "buildCommand": "bun run build",
  "installCommand": "bun install",
  "regions": ["iad1"],
  "crons": [
    {
      "path": "/api/cron/weekly-digest",
      "schedule": "0 9 * * 1"
    }
  ],
  "functions": {
    "app/api/webhooks/stripe/route.ts": {
      "maxDuration": 10
    }
  }
}
```

### Environment Setup
```bash
# Production domains
NEXT_PUBLIC_APP_URL=https://your-domain.vercel.app

# Convex production
CONVEX_DEPLOYMENT=prod:hustlestack-prod

# Clerk live mode
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_live_xxx
CLERK_SECRET_KEY=sk_live_xxx
CLERK_WEBHOOK_SECRET=whsec_xxx

# Stripe live mode
STRIPE_SECRET_KEY=sk_live_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_live_xxx

# Update webhook endpoints in Stripe dashboard
# Clerk → Connect → Stripe webhooks
```

## Monitoring Setup

### Sentry Configuration
```typescript
// sentry.client.config.ts
import * as Sentry from '@sentry/nextjs';

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  tracesSampleRate: 0.1,
  replaysSessionSampleRate: 0.1,
  replaysOnErrorSampleRate: 1.0,
  environment: process.env.NODE_ENV,
  release: process.env.VERCEL_GIT_COMMIT_SHA,
});
```

### Performance Monitoring
- **Vercel Analytics** - Core Web Vitals
- **Sentry Performance** - Transaction tracing
- **PostHog** - Feature performance correlation

## Rollback Procedures

### Emergency Rollback
```bash
# Quick rollback to previous deployment
vercel rollback --to <previous-deployment-url>

# Database rollback (if needed)
convex deploy --to <previous-convex-version>
```

### Hotfix Deployment
```bash
# Create hotfix branch
git checkout -b hotfix/critical-issue

# Deploy hotfix
git push origin hotfix/critical-issue
vercel --prod

# Merge back to main
git checkout main
git merge hotfix/critical-issue
git push origin main
```
