---
description: Performance optimization and monitoring
---

## Performance Optimization Workflow

1. **Performance Audit**
   Run performance analysis:
   ```bash
   # Core Web Vitals check
   bun run build
   npx lighthouse http://localhost:3000 --output=json
   
   # Bundle analysis
   npx bundlephobia analyze .next/static/chunks/
   ```

2. **Image Optimization**
   Implement Next.js Image optimization:
   ```typescript
   // components/optimized-image.tsx
   import Image from 'next/image';
   import { useState } from 'react';

   export function OptimizedImage({ 
     src, 
     alt, 
     priority = false,
     className 
   }: {
     src: string;
     alt: string;
     priority?: boolean;
     className?: string;
   }) {
     const [isLoading, setIsLoading] = useState(true);

     return (
       <div className="relative">
         <Image
           src={src}
           alt={alt}
           priority={priority}
           className={className}
           width={48}
           height={48}
           onLoad={() => setIsLoading(false)}
           placeholder="blur"
           blurDataURL="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAA..."
         />
         {isLoading && (
           <div className="absolute inset-0 bg-muted animate-pulse" />
         )}
       </div>
     );
   }
   ```

3. **Code Splitting**
   Implement dynamic imports for better caching:
   ```typescript
   // Dynamic component loading
   import dynamic from 'next/dynamic';

   const DynamicChart = dynamic(
     () => import('@/components/charts/heavy-chart'),
     { 
       loading: () => <ChartSkeleton />,
       ssr: false 
     }
   );
   ```

4. **Database Optimization**
   Optimize Convex queries:
   ```typescript
   // convex/optimized-queries.ts
   import { query } from './_generated/server';
   import { v } from 'convex/values';

   export const listOptimized = query({
     args: {
       paginationOpts: paginationOptsValidator,
       userId: v.optional(v.id('users')),
     },
     handler: async (ctx, args) => {
       let q = ctx.db.query('posts').order('desc');
       
       if (args.userId) {
         q = ctx.db
           .query('posts')
           .withIndex('by_author', (q) => q.eq('authorId', args.userId))
           .order('desc');
       }

       // Use pagination for large datasets
       return await q.paginate(args.paginationOpts);
     },
   });
   ```

5. **Caching Strategy**
   Implement React Query style caching:
   ```typescript
   // hooks/use-cached-data.ts
   import { useState, useEffect, useCallback } from 'react';
   import { useQuery } from 'convex/react';

   export function useCachedData<T>(
     key: string,
     fetcher: () => Promise<T>,
     deps: any[] = []
   ) {
     const [data, setData] = useState<T | null>(null);
     const [loading, setLoading] = useState(false);

     const fetchData = useCallback(async () => {
       setLoading(true);
       try {
         const result = await fetcher();
         setData(result);
       } finally {
         setLoading(false);
       }
     }, [fetcher]);

     useEffect(() => {
       fetchData();
     }, deps);

     return { data, loading, refetch: fetchData };
   }
   ```

6. **Monitoring Setup**
   Configure performance monitoring:
   ```typescript
   // lib/performance-monitor.ts
   import { getCLS, getFID, getFCP, getLCP, getTTFB } from 'web-vitals';

   export function reportWebVitals() {
     const cls = getCLS();
     const fid = getFID();
     const fcp = getFCP();
     const lcp = getLCP();
     const ttfb = getTTFB();

     // Send to analytics
     if (typeof window !== 'undefined') {
       window.gtag?.('event', 'core_web_vitals', {
         cls: Math.round(cls.value * 1000) / 1000,
         fid: Math.round(fid),
         fcp: Math.round(fcp),
         lcp: Math.round(lcp),
         ttfb: Math.round(ttfb),
       });
     }
   }
   ```

## Performance Targets

### Core Web Vitals Goals
| Metric | Target | Maximum |
|--------|--------|---------|
| **LCP** | < 1.2s | < 2.5s |
| **INP** | < 80ms | < 200ms |
| **CLS** | < 0.03 | < 0.1 |
| **FCP** | < 0.8s | < 1.8s |
| **TTFB** | < 150ms | < 500ms |

### Bundle Size Targets
| Chunk Type | Target | Maximum |
|------------|--------|---------|
| Initial JS | < 80KB | < 150KB |
| Per-route JS | < 40KB | < 100KB |
| Total CSS | < 25KB | < 50KB |
| Third-party | < 60KB | < 100KB |

## Optimization Techniques

### Server Components
- Default to server-side rendering
- Use for static content and data fetching
- Minimize client-side JavaScript

### Streaming with Suspense
```typescript
// app/dashboard/page.tsx
import { Suspense } from 'react';

export default async function DashboardPage() {
  return (
    <>
      <Header /> {/* Instant render */}
      <Suspense fallback={<DashboardSkeleton />}>
        <DashboardContent /> {/* Stream when ready */}
      </Suspense>
    </>
  );
}
```

### Memory Management
```typescript
// Prevent memory leaks
export function useCleanup(callback: () => void) {
  useEffect(() => {
    return callback;
  }, []);
}

// Usage
useCleanup(() => {
  // Cleanup subscriptions
  subscription?.unsubscribe();
});
```

## Performance Testing

### Load Testing
```bash
# Artillery load testing
npm install -g artillery
artillery run load-test-config.yml
```

### Stress Testing
```typescript
// e2e/performance.spec.ts
import { test } from '@playwright/test';

test('handles 100 concurrent users', async ({ page }) => {
  // Simulate high load
  const promises = Array.from({ length: 100 }, () => 
    page.goto('/dashboard')
  );
  
  await Promise.all(promises);
  
  // Verify performance degrades gracefully
  await expect(page.locator('.performance-metric')).toHaveText(/<2\.0s/);
});
```

## Automated Performance CI

### Lighthouse CI
```yaml
# .github/workflows/performance.yml
name: Performance Audit

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  lighthouse:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Run Lighthouse
        uses: treosh/lighthouse-ci-action@v10
        with:
          urls: |
            https://your-app.vercel.app
            https://your-app.vercel.app/dashboard
          configPath: './lighthouse-config.js'
          
      - name: Upload Results
        uses: actions/upload-artifact@v3
        with:
          name: lighthouse-results
          path: '.lighthouseci'
```

### Bundle Analysis
```yaml
# .github/workflows/bundle-analysis.yml
name: Bundle Analysis

on:
  push:
    branches: [main]

jobs:
  analyze:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Analyze bundle
        run: |
          bun run build
          npx bundlephobia analyze .next/static/chunks/ --json > bundle-results.json
          
      - name: Check bundle size
        run: |
          node -e "
            const results = require('./bundle-results.json');
            const mainChunk = results.find(c => c.name.includes('pages/_app'));
            console.log('Main bundle:', mainChunk.size);
            if (mainChunk.size > 150000) {
              console.error('Bundle too large!');
              process.exit(1);
            }
          "
```
