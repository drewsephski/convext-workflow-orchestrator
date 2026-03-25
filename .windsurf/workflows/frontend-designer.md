---
description: Create beautiful, modern frontend designs with interactive UI components and responsive layouts
---

## Frontend Design Workflow

1. **Design System Setup**
   Configure design tokens in `app/globals.css`:
   ```css
   @theme {
     /* HustleStack Brand Colors */
     --color-primary: oklch(0.65 0.19 250);
     --color-primary-foreground: oklch(0.98 0.01 250);
     --color-secondary: oklch(0.55 0.15 160);
     --color-accent: oklch(0.75 0.18 45);
     
     /* Semantic Colors */
     --color-background: oklch(0.99 0.005 250);
     --color-foreground: oklch(0.15 0.01 250);
     --color-muted: oklch(0.95 0.01 250);
     --color-success: oklch(0.65 0.18 145);
     --color-warning: oklch(0.75 0.16 65);
     --color-error: oklch(0.60 0.20 25);
     
     /* Typography */
     --font-sans: 'Inter Variable', system-ui, sans-serif;
     --font-mono: 'JetBrains Mono Variable', monospace;
   }
   ```

2. **Layout Design**
   Create responsive layout structure:
   ```typescript
   // components/layout/dashboard-layout.tsx
   import { cn } from "@/lib/utils";
   import { Sidebar } from "./sidebar";
   import { Header } from "./header";

   interface DashboardLayoutProps {
     children: React.ReactNode;
     className?: string;
   }

   export function DashboardLayout({ children, className }: DashboardLayoutProps) {
     return (
       <div className={cn("flex min-h-dvh bg-background", className)}>
         <Sidebar />
         <div className="flex flex-1 flex-col">
           <Header />
           <main className="flex-1 overflow-auto">
             {children}
           </main>
         </div>
       </div>
     );
   }
   ```

3. **Component Design Patterns**
   Use consistent component structure:
   ```typescript
   // components/ui/feature-card.tsx
   import { cva } from "class-variance-authority";
   import { cn } from "@/lib/utils";

   const featureCardVariants = cva(
     "base": "rounded-lg border bg-card p-6 shadow-sm",
     "elevated": "rounded-lg border bg-card p-6 shadow-lg",
     "outlined": "rounded-lg border-2 bg-transparent p-6",
   );

   interface FeatureCardProps {
     variant?: "base" | "elevated" | "outlined";
     children: React.ReactNode;
     className?: string;
   }

   export function FeatureCard({ 
     variant = "base", 
     children, 
     className 
   }: FeatureCardProps) {
     return (
       <div className={cn(featureCardVariants({ variant }), className)}>
         {children}
       </div>
     );
   }
   ```

4. **Interactive Components**
   Create engaging UI elements:
   ```typescript
   // components/ui/interactive-button.tsx
   "use client";

   import { useState } from "react";
   import { cva } from "class-variance-authority";

   const buttonVariants = cva(
     "base": "inline-flex items-center justify-center rounded-md font-medium transition-colors",
     "primary": "bg-primary text-primary-foreground hover:bg-primary/90",
     "secondary": "bg-secondary text-secondary-foreground hover:bg-secondary/80",
     "ghost": "hover:bg-accent hover:text-accent-foreground",
   );

   interface InteractiveButtonProps {
     variant?: "primary" | "secondary" | "ghost";
     size?: "sm" | "md" | "lg";
     children: React.ReactNode;
     onClick?: () => void;
   }

   export function InteractiveButton({
     variant = "primary",
     size = "md",
     children,
     onClick,
   }: InteractiveButtonProps) {
     const [isPressed, setIsPressed] = useState(false);

     return (
       <button
         className={cn(
           buttonVariants({ variant }),
           {
             "w-8 h-8": size === "sm",
             "w-12 h-12": size === "md", 
             "w-16 h-16": size === "lg",
           },
           "transition-transform active:scale-95"
         )}
         onClick={() => {
           setIsPressed(true);
           onClick?.();
           setTimeout(() => setIsPressed(false), 150);
         }}
       >
         {children}
       </button>
     );
   }
   ```

5. **Responsive Design**
   Implement mobile-first responsive patterns:
   ```typescript
   // components/responsive/responsive-grid.tsx
   import { cn } from "@/lib/utils";

   interface ResponsiveGridProps {
     children: React.ReactNode;
     className?: string;
   }

   export function ResponsiveGrid({ children, className }: ResponsiveGridProps) {
     return (
       <div className={cn(
         "grid gap-4",
         "grid-cols-1 md:grid-cols-2 lg:grid-cols-3",
         className
       )}>
         {children}
       </div>
     );
   }
   ```

6. **Animation and Micro-interactions**
   Add purposeful animations:
   ```typescript
   // components/ui/animated-entry.tsx
   "use client";

   import { motion } from "framer-motion";

   export function AnimatedEntry({ children }: { children: React.ReactNode }) {
     return (
       <motion.div
         initial={{ opacity: 0, y: 20 }}
         animate={{ opacity: 1, y: 0 }}
         transition={{ duration: 0.5, ease: "easeOut" }}
         className="w-full"
       >
         {children}
       </motion.div>
     );
   }
   ```

## Design Principles

### Visual Hierarchy
- **Primary Actions**: Large, prominent buttons with primary color
- **Secondary Actions**: Smaller, subtle buttons with secondary color
- **Content Sections**: Clear visual separation with cards and spacing
- **Navigation**: Consistent placement and styling

### Typography Scale
```css
.text-xs { font-size: 0.75rem; line-height: 1rem; }
.text-sm { font-size: 0.875rem; line-height: 1.25rem; }
.text-base { font-size: 1rem; line-height: 1.5rem; }
.text-lg { font-size: 1.125rem; line-height: 1.75rem; }
.text-xl { font-size: 1.25rem; line-height: 1.75rem; }
.text-2xl { font-size: 1.5rem; line-height: 2rem; }
```

### Spacing System
```css
.space-1 { margin: 0.25rem; }
.space-2 { margin: 0.5rem; }
.space-3 { margin: 0.75rem; }
.space-4 { margin: 1rem; }
.space-6 { margin: 1.5rem; }
.space-8 { margin: 2rem; }
```

### Color Usage Guidelines
- **Primary**: CTAs, important actions, active states
- **Secondary**: Secondary actions, disabled states
- **Accent**: Highlights, new features, notifications
- **Success**: Success messages, completed states
- **Warning**: Warnings, caution states
- **Error**: Errors, destructive actions

## Component Library Structure

```
components/
├── ui/                          # Design system primitives
│   ├── button.tsx
│   ├── card.tsx
│   ├── input.tsx
│   ├── dialog.tsx
│   ├── badge.tsx
│   └── avatar.tsx
├── layout/                       # Layout components
│   ├── header.tsx
│   ├── sidebar.tsx
│   └── dashboard-layout.tsx
├── forms/                        # Form components
│   ├── sign-in-form.tsx
│   ├── sign-up-form.tsx
│   └── profile-form.tsx
├── features/                     # Feature-specific components
│   ├── user-card.tsx
│   ├── project-card.tsx
│   └── value-assessment.tsx
└── responsive/                    # Responsive utilities
    ├── responsive-grid.tsx
    └── mobile-menu.tsx
```

## Accessibility Standards

### ARIA Compliance
- Semantic HTML5 elements
- Proper heading hierarchy
- Keyboard navigation support
- Screen reader compatibility

### Focus Management
- Visible focus indicators
- Logical tab order
- Skip navigation links

### Color Contrast
- WCAG AA compliance (4.5:1 contrast ratio)
- Test with color blindness simulators
- Provide high contrast mode option
