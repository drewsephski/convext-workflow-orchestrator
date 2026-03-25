---
description: Add new database entity with full CRUD operations
---

## Add New Entity Workflow

1. **Define Schema**
   Add to `convex/schema.ts`:
   ```typescript
   entityName: defineTable({
     id: v.id("entityName"),
     field1: v.string(),
     field2: v.optional(v.string()),
     createdAt: v.number(),
   })
   .index("by_field1", ["field1"]),
   ```

2. **Update API Contracts**
   Update `.windsurf/CONTRACTS-TEMPLATE.md`:
   ```markdown
   ## EntityName
   
   ### Schema
   [Add schema definition]
   
   ### Queries
   - entityName.get: `{ id: Id<"entityName"> }` → `EntityName | null`
   - entityName.list: `{ filter?: string }` → `EntityName[]`
   
   ### Mutations  
   - entityName.create: `{ ...fields }` → `Id<"entityName">`
   - entityName.update: `{ id: Id<"entityName">, ...updates }` → `void`
   - entityName.delete: `{ id: Id<"entityName"> }` → `void`
   ```

3. **Implement Convex Functions**
   Create `convex/entityName.ts`:
   ```typescript
   import { v } from "convex/values";
   import { query, mutation } from "./_generated/server";
   
   export const get = query({
     args: { id: v.id("entityName") },
     handler: async (ctx, args) => {
       return await ctx.db.get(args.id);
     },
   });
   
   export const create = mutation({
     args: { /* schema fields */ },
     handler: async (ctx, args) => {
       return await ctx.db.insert("entityName", {
         ...args,
         createdAt: Date.now(),
       });
     },
   });
   ```

4. **Create Frontend Components**
   ```bash
   mkdir components/entityName
   touch components/entityName/{entity-card,entity-form,entity-list,index}.tsx
   ```

5. **Add Tests**
   ```bash
   touch convex/__tests__/entityName.test.ts
   touch components/entityName/__tests__/entity-card.test.tsx
   ```

// turbo
bun run convex:dev
