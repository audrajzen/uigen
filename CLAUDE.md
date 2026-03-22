# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev          # Start dev server with Turbopack (http://localhost:3000)
npm run build        # Production build
npm run lint         # ESLint
npm run test         # Run all tests with Vitest
npm run setup        # Install deps + generate Prisma client + run migrations
npm run db:reset     # Reset database (destructive)
```

Run a single test file:
```bash
npx vitest run src/lib/transform/__tests__/jsx-transformer.test.ts
```

The dev server requires `NODE_OPTIONS='--require ./node-compat.cjs'` — this is already included in the npm scripts.

## Architecture

### Request Flow

User message → `ChatContext` (Vercel AI SDK `useChat`) → `POST /api/chat/route.ts` → Claude with tools → tool calls update `FileSystemContext` → `PreviewFrame` re-renders via blob URLs.

### Virtual File System

All generated files live in memory — nothing is written to disk. `VirtualFileSystem` (`src/lib/file-system.ts`) is a Map-based tree. `FileSystemContext` (`src/lib/contexts/file-system-context.tsx`) holds the React state and handles incoming tool call results. The VFS serializes to JSON for database storage.

### AI Integration

`src/lib/provider.ts` selects either the real Anthropic provider (`claude-haiku-4-5`) or a `MockLanguageModel` when no `ANTHROPIC_API_KEY` is set. The mock simulates multi-step component creation with delays.

Two tools are exposed to Claude:
- **`str_replace_editor`** (`src/lib/tools/str-replace.ts`): create/edit files via string replacement or line insertion
- **`file_manager`** (`src/lib/tools/file-manager.ts`): rename or delete files/directories

The system prompt lives in `src/lib/prompts/generation.tsx`. Key conventions it enforces: entry point is `/App.jsx`, Tailwind CSS for styling, `@/` alias for local imports.

### Preview

`PreviewFrame` (`src/components/preview/PreviewFrame.tsx`) renders a sandboxed iframe. `src/lib/transform/jsx-transformer.ts` uses Babel standalone to transpile JSX/TSX, resolves imports via esm.sh CDN, and creates blob URLs for in-browser module execution.

### Auth & Persistence

JWT sessions stored in an `auth-token` httpOnly cookie (7-day expiry). Server actions in `src/actions/` handle sign-up/in/out and project CRUD. Anonymous users get localStorage-based persistence via `src/lib/anon-work-tracker.ts`. Authenticated users have projects saved to SQLite via Prisma after each generation.

### Database Schema

Two models: `User` (email + bcrypt password) and `Project` (name, userId, messages as JSON string, VFS data as JSON string). Prisma client is generated to `src/generated/prisma/`.

## Key Paths

| Path | Purpose |
|------|---------|
| `src/app/api/chat/route.ts` | Streaming AI endpoint |
| `src/lib/file-system.ts` | VirtualFileSystem class |
| `src/lib/provider.ts` | LLM provider (real vs mock) |
| `src/lib/contexts/` | Chat and file system React contexts |
| `src/lib/transform/jsx-transformer.ts` | Babel JSX transpiler for preview |
| `src/lib/prompts/generation.tsx` | System prompt for Claude |
| `src/actions/` | Server actions for auth and projects |
| `prisma/schema.prisma` | Database schema |
