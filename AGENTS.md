# AGENTS.md - Tur Empleo Project Guidelines

## Project Overview

This is a Next.js 16 application with TypeScript, Prisma ORM, and PostgreSQL. It's a job recruitment platform (tur-empleo) with user authentication, candidate management, hotel job postings, and application tracking.

## Build & Development Commands

### Installation
```bash
pnpm install
```

### Development
```bash
pnpm dev        # Start Next.js development server (http://localhost:3000)
```

### Production
```bash
pnpm build      # Build for production
pnpm start      # Start production server
```

### Linting
```bash
pnpm lint       # Run ESLint
```

### Database
```bash
pnpm prisma studio    # Open Prisma database GUI
pnpm prisma migrate   # Run database migrations
pnpm prisma generate  # Generate Prisma client
```

### Running Tests
This project does not currently have a test framework configured. Tests can be added using Vitest or Jest.

---

## Code Style Guidelines

### General Conventions

- **Language**: TypeScript for all code (use explicit types, avoid `any`)
- **Framework**: Next.js 16 App Router with Server Components
- **Styling**: Tailwind CSS v4
- **Database**: Prisma ORM with PostgreSQL

### TypeScript

- Always use explicit types for function parameters and return types
- Use strict mode enabled (`strict: true` in tsconfig.json)
- Use `interface` for object shapes, `type` for unions/intersections
- Prefer `unknown` over `any`, use type narrowing

```typescript
// Good
export async function POST(request: NextRequest): Promise<Response> {
  const data = await request.json() as { email: string; password: string };
  // ...
}

// Avoid
export async function POST(request) {  // No type annotations
  const data = await request.json();
```

### Naming Conventions

- **Files**: kebab-case for routes (`usuarios/route.ts`), PascalCase for components
- **Functions**: camelCase, use verb prefixes (`getUsuarios`, `createUsuario`, `updatePlaza`)
- **Constants**: SCREAMING_SNAKE_CASE for config values
- **Variables**: camelCase, descriptive names
- **Interfaces/Types**: PascalCase, singular nouns (`Usuario`, `CandidatoInput`)

### Import Organization

Order imports as follows (separate with blank lines between groups):
1. Node.js built-ins
2. External libraries
3. Next.js imports
4. Internal imports (@/...)
5. Type imports

```typescript
import { NextRequest } from "next/server";
import bcrypt from "bcryptjs";
import jwt from "jsonwebtoken";
import { prisma } from "@/lib/prisma";
import type { Usuario } from "@/types";
```

### Error Handling

- Use proper HTTP status codes (200, 400, 401, 404, 500)
- Return descriptive error messages in Spanish
- Wrap database operations in try-catch for critical operations

```typescript
// Good
if (!data.email || !data.password) {
  return new Response(
    JSON.stringify({ error: "email y password son obligatorios" }),
    { status: 400 }
  );
}

try {
  const usuario = await prisma.usuario.create({ data });
  return Response.json(usuario);
} catch (error) {
  console.error("Error creating usuario:", error);
  return new Response(
    JSON.stringify({ error: "Error al crear usuario" }),
    { status: 500 }
  );
}
```

### API Routes

- Use `Response.json()` for successful responses
- Use `new Response()` with status codes for errors
- Validate all input data before processing
- Handle both GET and POST exports for collections

```typescript
export async function GET() {
  const items = await prisma.model.findMany();
  return Response.json(items);
}

export async function POST(request: NextRequest) {
  const data = await request.json();
  // validation...
  const created = await prisma.model.create({ data });
  return Response.json(created);
}
```

### Database (Prisma)

- Use Prisma Client for all database operations
- Always use the singleton pattern for Prisma client:
```typescript
// lib/prisma.ts
import { PrismaClient } from '@prisma/client';
const globalForPrisma = global as unknown as { prisma?: PrismaClient };
export const prisma = globalForPrisma.prisma ?? new PrismaClient();
if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma;
```

### React/Next.js Components

- Use Server Components by default, add `'use client'` only when needed
- Use Next.js Image component with proper sizing
- Use proper metadata export in layout files

```typescript
// Server Component (default)
export default function Page() { ... }

// Client Component (when needed)
'use client';
import { useState } from 'react';
export default function ClientComponent() { ... }
```

### Tailwind CSS

- Use Tailwind v4 utility classes
- Use dark mode support with `dark:` prefix
- Use semantic class names for layout

```tsx
<div className="flex min-h-screen items-center justify-center bg-zinc-50 dark:bg-black">
  <h1 className="text-3xl font-semibold text-black dark:text-zinc-50">
```

### Security

- Never expose secrets in code (use environment variables)
- Hash passwords with bcrypt before storing
- Use JWT for authentication tokens
- Validate user input on all API routes

### Environment Variables

Required variables (create `.env` file):
```env
DATABASE_URL=postgresql://...
JWT_SECRET=your-secret-key
```

---

## Project Structure

```
tur-empleo/
├── app/                    # Next.js App Router
│   ├── api/               # API routes
│   │   ├── login/route.ts
│   │   ├── usuarios/route.ts
│   │   ├── reclu/route.ts
│   │   └── admin/proxy.ts
│   ├── layout.tsx
│   └── page.tsx
├── lib/
│   └── prisma.ts          # Prisma client singleton
├── prisma/
│   ├── schema.prisma      # Database schema
│   └── migrations/        # Database migrations
├── public/                # Static assets
└── package.json
```

---

## Common Tasks

### Adding a New Model
1. Add model to `prisma/schema.prisma`
2. Run `pnpm prisma migrate dev --name model_name`
3. Generate type with `pnpm prisma generate`

### Adding a New API Route
1. Create `app/api/<resource>/route.ts`
2. Export GET, POST, PUT, DELETE functions as needed

### Adding a New Page
1. Create `app/<path>/page.tsx`
2. Export default component
3. Add metadata export if needed
