# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. Users describe React components in natural language; Claude generates fully functional components previewed in real-time via a dual-panel interface (chat + code editor/preview).

## Commands

```bash
npm run setup       # First-time setup: install deps, generate Prisma client, run migrations
npm run dev         # Start dev server with Turbopack at http://localhost:3000
npm run build       # Production build
npm run lint        # ESLint
npm run test        # Vitest unit tests
npm run db:reset    # Reset SQLite database
```

Run a single test file:
```bash
npx vitest run src/lib/transform/__tests__/jsx-transformer.test.ts
```

Environment: set `ANTHROPIC_API_KEY` in `.env`. Without it, the app falls back to a mock provider that returns static component samples.

## Architecture

### Data Flow

```
User Input → ChatContext → POST /api/chat → Claude (claude-haiku-4-5) with tools
→ Tool calls (str_replace_editor, file_manager) → FileSystemContext update → PreviewFrame refresh
```

### Key Contexts (`src/lib/contexts/`)

- **`FileSystemContext`** — Wraps `VirtualFileSystem` (in-memory, no disk I/O). Handles tool call execution from AI responses and exposes file state to editor/preview.
- **`ChatContext`** — Manages message history, streaming state, and calls `/api/chat`.

### AI Tool System (`src/lib/tools/`)

The AI uses two tools that operate on the `VirtualFileSystem`:
- `str_replace_editor` — view/create/str_replace/insert operations on files
- `file_manager` — rename/delete operations

Tool results are processed client-side via `FileSystemContext`, which maps AI tool calls to `VirtualFileSystem` mutations and triggers re-renders.

### Preview (`src/components/preview/PreviewFrame.tsx`)

Generated JSX is transformed client-side using `@babel/standalone` and rendered in an iframe. Module imports are resolved via blob URL import maps.

### Authentication

JWT-based auth with httpOnly cookies (7-day sessions). `src/lib/auth.ts` is server-only. Routes are protected via `src/middleware.ts`. Anonymous users are supported — `userId` is optional on `Project`.

### API Route (`src/app/api/chat/route.ts`)

Single POST endpoint using Vercel AI SDK `streamText()` with tool definitions. After the AI response completes, project state (messages + file system JSON) is auto-saved to SQLite via Prisma.

### Database

SQLite via Prisma. Two models: `User` (email/password) and `Project` (messages and file system data stored as JSON strings). Schema at `prisma/schema.prisma`.

## Tech Stack

- Next.js 15 App Router, React 19, TypeScript (strict)
- Tailwind CSS v4, shadcn/ui (New York style) at `src/components/ui/`
- Vercel AI SDK v4 + `@ai-sdk/anthropic` for streaming
- Monaco Editor for code editing
- Prisma + SQLite for persistence
- Vitest + Testing Library for tests (jsdom environment)
- Path alias: `@/*` → `src/*`
