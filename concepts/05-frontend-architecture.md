# 5. Frontend Architecture

## Why This Matters
Frontend is where users experience your product. Good architecture makes the UI fast, maintainable, and easy to extend.

---

## Next.js App Router (Our Default)

### File-Based Routing
```
app/
├── layout.tsx              # Root layout (nav, providers)
├── page.tsx                # Home page (/)
├── dashboard/
│   ├── layout.tsx          # Dashboard layout (sidebar)
│   ├── page.tsx            # /dashboard
│   └── workflows/
│       ├── page.tsx        # /dashboard/workflows
│       └── [id]/
│           └── page.tsx    # /dashboard/workflows/:id
├── api/
│   └── clients/
│       └── route.ts        # API route: /api/clients
└── (auth)/
    ├── login/page.tsx      # /login (grouped layout)
    └── signup/page.tsx     # /signup
```

### Server vs Client Components
```
Server Components (default):
✓ Data fetching
✓ Access backend resources
✓ Reduce client bundle
✗ No useState, useEffect, event handlers

Client Components ('use client'):
✓ Interactivity (clicks, forms, state)
✓ Browser APIs
✓ useEffect, useState, event handlers
✗ Can't directly access server resources
```

**Rule of thumb:** Start with Server Components. Add `'use client'` only when you need interactivity. Push client boundaries as far down the tree as possible.

---

## Component Design

### Component Hierarchy
```
Page (server) → Layout → Feature Component (client) → UI Components
```

### Atomic Design (Simplified)
```
components/
├── ui/                 # Atoms: Button, Input, Badge, Card
├── composed/           # Molecules: SearchBar, FormField, StatCard
├── features/           # Organisms: WorkflowList, ClientDashboard
└── layouts/            # Templates: DashboardLayout, AuthLayout
```

### Component Rules
1. **Single responsibility** — One component, one job
2. **Props down, events up** — Data flows down, actions bubble up
3. **Composition over configuration** — Use children/slots, not massive prop objects
4. **Colocation** — Keep related files together (component, styles, tests, types)

```typescript
// Good: Composable
<Card>
  <CardHeader>
    <CardTitle>Workflows</CardTitle>
  </CardHeader>
  <CardContent>{children}</CardContent>
</Card>

// Bad: Mega-prop
<Card title="Workflows" headerActions={[...]} bodyContent={...} footerActions={[...]} />
```

---

## State Management

### Decision Tree
```
Where does this state live?
├── URL (search params, path)? → useSearchParams / router
├── Server data? → React Query / SWR / Server Components
├── Form state? → React Hook Form / useActionState
├── Local to one component? → useState
├── Shared between siblings? → Lift state to parent
├── Global UI state (theme, sidebar)? → Context or Zustand
└── Complex client state? → Zustand
```

### Server State (React Query)
```typescript
// hooks/use-workflows.ts
export function useWorkflows(clientId: string) {
  return useQuery({
    queryKey: ['workflows', clientId],
    queryFn: () => fetch(`/api/clients/${clientId}/workflows`).then(r => r.json()),
    staleTime: 30_000, // 30 seconds before refetch
  })
}

// Mutations
export function useCreateWorkflow() {
  const queryClient = useQueryClient()
  return useMutation({
    mutationFn: (data) => fetch('/api/workflows', { method: 'POST', body: JSON.stringify(data) }),
    onSuccess: () => queryClient.invalidateQueries({ queryKey: ['workflows'] }),
  })
}
```

### Client State (Zustand — when needed)
```typescript
import { create } from 'zustand'

interface UIStore {
  sidebarOpen: boolean
  toggleSidebar: () => void
}

export const useUIStore = create<UIStore>((set) => ({
  sidebarOpen: true,
  toggleSidebar: () => set((state) => ({ sidebarOpen: !state.sidebarOpen })),
}))
```

---

## Data Fetching Patterns

### Server Components (Preferred)
```typescript
// app/dashboard/page.tsx — No loading state needed, streams to client
async function DashboardPage() {
  const clients = await db.clients.findMany()
  return <ClientList clients={clients} />
}
```

### Client-Side with React Query
```typescript
'use client'
function WorkflowList({ clientId }: { clientId: string }) {
  const { data, isLoading, error } = useWorkflows(clientId)
  if (isLoading) return <Skeleton />
  if (error) return <ErrorState error={error} />
  return <DataTable data={data} columns={columns} />
}
```

### Server Actions (Forms)
```typescript
// actions/create-client.ts
'use server'
export async function createClient(formData: FormData) {
  const data = schema.parse(Object.fromEntries(formData))
  await db.clients.create({ data })
  revalidatePath('/dashboard/clients')
  redirect('/dashboard/clients')
}
```

---

## Styling

### Tailwind CSS + shadcn/ui (Our Default)
- Utility-first CSS with Tailwind
- Pre-built, customizable components from shadcn/ui
- Consistent design tokens via `tailwind.config`

```typescript
// Consistent spacing, colors from config
<div className="flex items-center gap-4 p-6 bg-background border rounded-lg">
  <Badge variant="success">Active</Badge>
  <h3 className="text-lg font-semibold">{workflow.name}</h3>
</div>
```

### Design Token Organization
```typescript
// tailwind.config.ts
theme: {
  extend: {
    colors: {
      brand: { 50: '...', 500: '...', 900: '...' },
      success: 'hsl(var(--success))',
      warning: 'hsl(var(--warning))',
    }
  }
}
```

---

## Forms

### React Hook Form + Zod
```typescript
const schema = z.object({
  name: z.string().min(1, 'Required'),
  email: z.string().email('Invalid email'),
})

function ClientForm() {
  const form = useForm({ resolver: zodResolver(schema) })
  const onSubmit = form.handleSubmit(async (data) => {
    await createClient(data)
  })
  return (
    <Form {...form}>
      <form onSubmit={onSubmit}>
        <FormField name="name" control={form.control} render={...} />
        <FormField name="email" control={form.control} render={...} />
        <Button type="submit">Create</Button>
      </form>
    </Form>
  )
}
```

---

## Performance Checklist
- [ ] Images: Use `next/image` with proper sizing
- [ ] Code splitting: Dynamic imports for heavy components
- [ ] Bundle size: Check with `next build` + `@next/bundle-analyzer`
- [ ] Fonts: Use `next/font` for zero layout shift
- [ ] Prefetching: `<Link>` prefetches by default in Next.js
- [ ] Suspense boundaries: Wrap slow components for streaming

---

## Anti-Patterns
- **Prop drilling 5+ levels** — Use context or composition
- **useEffect for data fetching** — Use React Query or Server Components
- **Giant components** — If it's over 200 lines, split it
- **Inline styles everywhere** — Use Tailwind classes consistently
- **Client components at the top** — Push `'use client'` boundaries down
