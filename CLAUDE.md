# CLAUDE.md — Pitchly AI

This file provides guidance for AI assistants (Claude and others) working in
this repository. Keep it up to date as the project evolves.

---

## Project Overview

**Pitchly** is an AI-powered pitch-deck / presentation creation platform built
by Pitchly AI. The goal is to let users generate, refine, and export
professional pitch decks through a conversational AI interface.

> Update this section once the product vision, target users, and core features
> are finalized.

---

## Repository Structure

```
pitchly/
├── CLAUDE.md            # This file — AI assistant guide
├── README.md            # Human-facing project overview
├── package.json         # Node dependencies & scripts  (add when initialized)
├── tsconfig.json        # TypeScript configuration      (add when initialized)
├── .env.example         # Environment variable template (add when initialized)
├── src/
│   ├── app/             # Next.js App Router pages & layouts (if Next.js)
│   ├── components/      # Reusable UI components
│   ├── lib/             # Shared utilities, helpers, constants
│   ├── services/        # External API clients (AI, storage, auth, etc.)
│   ├── types/           # TypeScript type definitions
│   └── hooks/           # Custom React hooks
├── tests/               # Test files (mirror src/ structure)
└── public/              # Static assets
```

> Update the tree above once the initial scaffold is committed.

---

## Tech Stack

> Fill in the actual choices once decided / scaffolded.

| Layer | Technology |
|---|---|
| Language | TypeScript |
| Framework | (e.g., Next.js 14 App Router / Vite + React) |
| Styling | (e.g., Tailwind CSS) |
| AI / LLM | Anthropic Claude API (`@anthropic-ai/sdk`) |
| Database | (e.g., PostgreSQL via Prisma / Supabase) |
| Auth | (e.g., NextAuth.js / Clerk) |
| Testing | (e.g., Vitest + React Testing Library) |
| Linting | ESLint + Prettier |
| CI/CD | (e.g., GitHub Actions) |
| Deployment | (e.g., Vercel / AWS) |

---

## Development Setup

### Prerequisites

- Node.js >= 20
- pnpm (preferred) or npm
- Any required external accounts (database, AI API keys, etc.)

### First-time Setup

```bash
# 1. Install dependencies
pnpm install

# 2. Copy environment template and fill in values
cp .env.example .env.local

# 3. Run database migrations (if applicable)
pnpm db:migrate

# 4. Start development server
pnpm dev
```

### Environment Variables

| Variable | Description | Required |
|---|---|---|
| `ANTHROPIC_API_KEY` | Anthropic API key for Claude | Yes |
| `DATABASE_URL` | Connection string for the database | Yes |
| `NEXTAUTH_SECRET` | Random secret for session encryption | Yes |
| `NEXTAUTH_URL` | Base URL of the running app | Yes |

> Keep `.env.local` out of version control. Never commit real secrets.
> Update the table above as new variables are added.

---

## Available Scripts

```bash
pnpm dev          # Start local dev server (hot reload)
pnpm build        # Production build
pnpm start        # Start production server
pnpm lint         # ESLint check
pnpm lint:fix     # ESLint auto-fix
pnpm format       # Prettier format
pnpm typecheck    # tsc --noEmit
pnpm test         # Run all tests
pnpm test:watch   # Tests in watch mode
pnpm test:ui      # Vitest UI (if configured)
pnpm db:migrate   # Run database migrations
pnpm db:studio    # Open Prisma Studio (if using Prisma)
```

> Update this list to match `scripts` in `package.json` once it exists.

---

## Coding Conventions

### General

- **TypeScript everywhere.** No `any` — use `unknown` and narrow. Avoid
  disabling strict checks.
- **Functional style preferred.** Favour pure functions, immutability, and
  composability over classes.
- **Small, single-responsibility modules.** A file should do one thing well.
- **Explicit over implicit.** Prefer explicit return types on exported
  functions. Prefer named exports over default exports (except for Next.js
  pages/layouts where the framework requires defaults).
- **No dead code.** Remove unused imports, variables, and commented-out blocks
  before committing.

### Naming

| Artifact | Convention | Example |
|---|---|---|
| Files / folders | `kebab-case` | `pitch-editor.tsx` |
| React components | `PascalCase` | `PitchEditor` |
| Hooks | `camelCase` prefixed `use` | `usePitchStore` |
| Functions / variables | `camelCase` | `generateSlide` |
| Constants | `SCREAMING_SNAKE_CASE` | `MAX_SLIDE_COUNT` |
| Types / Interfaces | `PascalCase` | `PitchDeck`, `SlideProps` |
| Enum members | `PascalCase` | `SlideLayout.FullBleed` |

### Component Structure (React)

```tsx
// 1. Imports — third-party first, then internal
import { useState } from 'react'
import { Button } from '@/components/ui/button'
import type { SlideProps } from '@/types/pitch'

// 2. Types local to this file
interface Props {
  slide: SlideProps
  onEdit: (id: string) => void
}

// 3. Component definition
export function SlideCard({ slide, onEdit }: Props) {
  // hooks first
  const [isEditing, setIsEditing] = useState(false)

  // derived values
  const title = slide.title ?? 'Untitled'

  // handlers
  const handleEdit = () => {
    setIsEditing(true)
    onEdit(slide.id)
  }

  // render
  return (
    <div>
      <h2>{title}</h2>
      <button onClick={handleEdit}>Edit</button>
    </div>
  )
}
```

### API / Service Calls

- All AI calls go through `src/services/ai.ts` (or equivalent) — never call
  `@anthropic-ai/sdk` directly from component code.
- Use server actions or API route handlers for any operation that requires
  secrets or database access.
- Always handle errors explicitly — do not silently swallow them.

---

## AI Integration (Claude / Anthropic)

- Use the official `@anthropic-ai/sdk` package.
- Keep prompts in dedicated files under `src/lib/prompts/` so they are easy to
  review and version-control.
- Use structured outputs (JSON mode / tool-use) for any AI response that must
  be parsed programmatically.
- Apply prompt caching (`cache_control`) on large, static system prompts to
  reduce latency and cost.
- Never log full prompt content or user data in production.

Example pattern:

```ts
// src/services/ai.ts
import Anthropic from '@anthropic-ai/sdk'

const client = new Anthropic()   // reads ANTHROPIC_API_KEY from env

export async function generateSlideContent(prompt: string) {
  const message = await client.messages.create({
    model: 'claude-opus-4-6',
    max_tokens: 1024,
    messages: [{ role: 'user', content: prompt }],
  })
  return message.content
}
```

---

## Testing

- **Unit tests** live alongside source files as `*.test.ts(x)` or in `tests/`.
- **Integration / E2E tests** (if any) live in `tests/e2e/`.
- Mock all external services (AI, database, auth) in unit tests.
- Aim for high coverage on `src/lib/` and `src/services/`.
- Tests must pass before merging to `main`.

```bash
pnpm test              # run once
pnpm test:watch        # re-run on change
```

---

## Git Workflow

### Branch Naming

| Purpose | Pattern | Example |
|---|---|---|
| Feature | `feat/<short-description>` | `feat/slide-generator` |
| Bug fix | `fix/<short-description>` | `fix/export-pdf-crash` |
| Chore / tooling | `chore/<short-description>` | `chore/upgrade-deps` |
| Claude Code sessions | `claude/<description>-<id>` | `claude/claude-md-mlvb8yaiq0diilt5-yxb5P` |

### Commit Style (Conventional Commits)

```
<type>(<scope>): <short summary>

[optional body]

[optional footer]
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`

Examples:
```
feat(editor): add drag-and-drop slide reordering
fix(ai): handle rate-limit errors with exponential backoff
docs: add environment variable table to CLAUDE.md
```

### Pull Request Process

1. Open a PR from your feature branch → `main`.
2. Title must follow Conventional Commits format.
3. CI must be green (lint, typecheck, tests).
4. Request at least one human review before merging.
5. Squash-merge preferred to keep `main` history clean.

---

## Common Tasks for AI Assistants

### Adding a new page (Next.js App Router)

1. Create `src/app/<route>/page.tsx` and (if needed) `layout.tsx`.
2. Add any new server actions to `src/app/<route>/actions.ts`.
3. Export only what the framework requires as default; use named exports elsewhere.

### Adding a new API service

1. Create `src/services/<service-name>.ts`.
2. Export typed functions — no raw `fetch` calls outside service files.
3. Add integration tests under `tests/<service-name>.test.ts`.

### Adding a new AI prompt

1. Create or update the relevant file in `src/lib/prompts/`.
2. Document the expected input/output in a JSDoc comment.
3. Write a unit test that mocks the Anthropic client.

### Updating environment variables

1. Add the variable to `.env.example` with a placeholder value and comment.
2. Update the table in this file.
3. Update any deployment configuration (Vercel, GitHub Actions secrets, etc.).

---

## Things to Avoid

- **Never commit `.env.local` or any file containing real secrets.**
- **Never use `any` in TypeScript** without a comment explaining why it is
  unavoidable.
- **Never call AI APIs from the browser** — always proxy through the server to
  protect API keys.
- **Never bypass ESLint / TypeScript errors** with `// eslint-disable` or
  `// @ts-ignore` without a documented reason.
- **Never force-push to `main`.**
- **Never skip tests** when a feature has logic that can be unit-tested.

---

## Getting Help

- Anthropic SDK docs: <https://docs.anthropic.com>
- Claude API reference: <https://docs.anthropic.com/en/api>
- Report Claude Code issues: <https://github.com/anthropics/claude-code/issues>

---

*Last updated: 2026-02-20 — repository freshly initialized, no source files
yet. Update this file as the project grows.*
