# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

UIGen is an AI-powered React component generator. The user chats with Claude in the left pane; the right pane shows a live preview (or code view) of components the model writes into a **virtual, in-memory file system** — nothing is ever written to disk.

## Commands

- `npm run setup` — install deps + `prisma generate` + `prisma migrate dev`. Run this before the first `npm run dev`.
- `npm run dev` — Next.js dev server with Turbopack on http://localhost:3000.
- `npm run dev:daemon` — same, backgrounded with stdout/stderr written to `logs.txt`.
- `npm run build` / `npm run start` — production build/serve.
- `npm run lint` — `next lint`.
- `npm test` — Vitest (jsdom). Run a single test with e.g. `npx vitest run src/lib/__tests__/file-system.test.ts` or filter with `-t "name"`.
- `npm run db:reset` — `prisma migrate reset --force` (drops the SQLite DB at `prisma/dev.db`).

All `next` and `vitest`-relevant scripts preload `node-compat.cjs` via `NODE_OPTIONS`. That shim deletes `globalThis.localStorage`/`sessionStorage` on the server to fix Node 25+ Web Storage SSR breakage — keep it in place when adding new scripts that boot Next.

## Architecture

### Mock provider when no API key is set
`src/lib/provider.ts` exports `getLanguageModel()`. If `ANTHROPIC_API_KEY` is missing/empty it returns a hand-rolled `MockLanguageModel` that emits a scripted sequence of tool calls (counter/form/card) so the app stays usable offline. Real mode uses `claude-haiku-4-5` via `@ai-sdk/anthropic`. The chat route also caps `maxSteps` at 4 for the mock vs 40 for the real model to prevent the canned script from looping.

### Virtual file system is the source of truth
`src/lib/file-system.ts` (`VirtualFileSystem`) holds the entire generated project in memory as a tree of `FileNode`s. There is no disk I/O for generated code. Everything that "edits files" — tool calls, the preview, the editor, persistence — goes through this class. Key methods: `serialize()` → flat `Record<string, FileNode>` for transport/storage, `deserializeFromNodes()` to rehydrate, plus the editor-style `viewFile` / `createFileWithParents` / `replaceInFile` / `insertInFile` used by the LLM tools.

### How a chat turn flows
1. `ChatProvider` (`src/lib/contexts/chat-context.tsx`) uses `@ai-sdk/react`'s `useChat` and posts to `/api/chat` with `messages`, the serialized `files`, and optional `projectId`.
2. `src/app/api/chat/route.ts` rebuilds a server-side `VirtualFileSystem` from the posted `files`, prepends `generationPrompt` (with Anthropic ephemeral cache control), and `streamText`s with two tools:
   - `str_replace_editor` (`src/lib/tools/str-replace.ts`) — Anthropic-style text editor commands (view/create/str_replace/insert).
   - `file_manager` (`src/lib/tools/file-manager.ts`) — rename/delete.
3. As tool calls stream back, `useChat`'s `onToolCall` dispatches into `FileSystemProvider.handleToolCall`, which **replays the same edits on the client's** `VirtualFileSystem`. The server FS exists only to validate/echo results; the client FS is what the editor and preview render. Both must stay in sync — when adding a tool, implement it on both sides.
4. `onFinish` persists `messages` + `fileSystem.serialize()` JSON onto `Project.messages` / `Project.data` (both are `String` columns) **only if** `projectId` is set and `getSession()` resolves.

### Live preview pipeline
`src/components/preview/PreviewFrame.tsx` runs `src/lib/transform/jsx-transformer.ts`, which uses `@babel/standalone` in-browser to transpile JSX/TSX, builds an import map (rewriting `@/` aliases against the virtual FS, stubbing missing modules with placeholder components), and writes the result into a sandboxed iframe. CSS imports are extracted and injected as `<style>`. Tailwind is loaded via CDN inside the iframe — it does not share the host app's Tailwind config.

### Auth, sessions, and anonymous mode
- JWT in an httpOnly `auth-token` cookie, signed via `jose` with `JWT_SECRET` (falls back to a dev key). See `src/lib/auth.ts`.
- `src/middleware.ts` only gates `/api/projects` and `/api/filesystem` (currently no such routes exist — chat is unauthenticated by design so anonymous users can use the mock).
- Anonymous users keep their work in `sessionStorage` via `src/lib/anon-work-tracker.ts`. The signup/signin flows are expected to read that buffer and create a Project from it on first auth.
- `src/app/page.tsx` redirects authenticated users to their most recent project (creating one if none exist); the `[projectId]` route requires auth and 404s redirect to `/`.

### Prisma
SQLite at `prisma/dev.db`. The generated client is committed to **`src/generated/prisma`** (see `schema.prisma` `output`), and `src/lib/prisma.ts` imports from there — don't import from `@prisma/client` directly. Two models: `User` and `Project`; `Project.messages` and `Project.data` are JSON-encoded strings, not relational columns.

### Path aliases
`@/*` → `src/*` (configured in `tsconfig.json` and `vite-tsconfig-paths` for tests). The generation prompt instructs the LLM to use `@/` for all non-library imports, and the JSX transformer resolves `@/` against the virtual FS root.

### UI
shadcn/ui (New York style, neutral base) under `src/components/ui`. Tailwind v4 via `@tailwindcss/postcss`. Layout uses `react-resizable-panels`; the code editor is Monaco.
