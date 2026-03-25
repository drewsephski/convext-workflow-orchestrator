---
description: Create React components
---

## Component Creation Workflow

1. **Choose Component Type**
   - **UI Component** (`components/ui/`) - Reusable primitives
   - **Feature Component** (`components/feature/`) - Business logic
   - **Layout Component** (`components/layout/`) - Page structure

2. **Create Component File**
   ```bash
   # Example: Feature component
   touch components/users/user-card.tsx
   touch components/users/index.ts  # Barrel export
   ```

3. **Component Structure**
   ```typescript
   // components/users/user-card.tsx
   "use client";

   import { useState } from "react";
   import { useQuery } from "convex/react";
   import { api } from "@/convex/_generated/api";
   import { cn } from "@/lib/utils";
   import { Avatar } from "@/components/ui/avatar";
   import { Card } from "@/components/ui/card";

   interface UserCardProps {
     userId: string;
     className?: string;
   }

   export function UserCard({ userId, className }: UserCardProps) {
     const user = useQuery(api.users.get, { id: userId });

     if (user === undefined) {
       return <div>Loading...</div>;
     }

     if (user === null) {
       return <div>User not found</div>;
     }

     return (
       <Card className={cn("p-4", className)}>
         <div className="flex items-center space-x-3">
           <Avatar src={user.imageUrl} name={user.name} />
           <div>
             <h3 className="font-semibold">{user.name}</h3>
             <p className="text-sm text-muted-foreground">{user.email}</p>
           </div>
         </div>
       </Card>
     );
   }
   ```

4. **Add Barrel Export**
   ```typescript
   // components/users/index.ts
   export { UserCard } from "./user-card";
   export { UserForm } from "./user-form";
   export { UserList } from "./user-list";
   ```

5. **Component Testing**
   ```typescript
   // components/users/__tests__/user-card.test.tsx
   import { render, screen } from "@testing-library/react";
   import { describe, it, expect } from "vitest";
   import { UserCard } from "../user-card";

   describe("UserCard", () => {
     it("displays user information", () => {
       render(<UserCard userId="test-user" />);
       expect(screen.getByText("Loading...")).toBeInTheDocument();
     });
   });
   ```

## Component Patterns

### Server vs Client Decision
```text
Does it need browser APIs, state, or effects?
├── YES → Client Component ("use client")
└── NO → Does it fetch data?
         ├── YES → Server Component (default)
         └── NO → Server Component
```

### Props Interface Naming
- Use `{ComponentName}Props` pattern
- Extend HTML attributes when needed
- Provide default values for optional props

### Styling Guidelines
- Use `cn()` utility for class merging
- Follow Tailwind v4 CSS variables
- Use semantic color tokens

### Import Order
1. React/Next.js imports
2. External packages
3. Internal aliases (@/)
4. Relative imports
