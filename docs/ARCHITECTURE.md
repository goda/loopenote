# LoopNote — Architecture

## Overview

```
┌─────────────────────────────────────────────────────────────┐
│                        Browser                              │
│  React + TypeScript + Vite                                  │
│  TipTap Editor · FlexSearch · TanStack Query · Zustand      │
└────────────────────────┬────────────────────────────────────┘
                         │ HTTPS / REST
┌────────────────────────▼────────────────────────────────────┐
│                  Node.js API (Fastify)                       │
│  TypeScript · Drizzle ORM · Zod validation · JWT auth       │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│              SQLite (MVP) → Postgres (Phase 2)               │
│  Drizzle schema · migration files                           │
└─────────────────────────────────────────────────────────────┘
```

---

## Frontend Architecture

### Directory Structure

```
client/
├── src/
│   ├── components/          # Shared UI components
│   │   ├── editor/          # TipTap editor wrapper + extensions
│   │   ├── sidebar/         # Folder tree, tag list, search
│   │   ├── panels/          # Backlinks, metadata, sharing panels
│   │   └── templates/       # Template picker and rendering
│   ├── pages/               # Route-level components
│   │   ├── NoteView.tsx
│   │   ├── SearchView.tsx
│   │   ├── SharedNoteView.tsx
│   │   └── SettingsView.tsx
│   ├── hooks/               # Custom React hooks
│   ├── store/               # Zustand state (UI state only)
│   ├── api/                 # TanStack Query API calls
│   ├── lib/                 # Utilities: markdown parser, tag extractor
│   ├── types/               # Shared TypeScript types
│   └── main.tsx
├── index.html
├── vite.config.ts
└── tsconfig.json
```

### Key Libraries

| Library | Purpose | Rationale |
|---|---|---|
| TipTap | Rich Markdown editor | Extensible, great ecosystem, Markdown storage mode |
| TanStack Query | Server state management | Cache, loading states, optimistic updates |
| Zustand | UI state (sidebar, panels) | Lightweight, TypeScript-native |
| FlexSearch | Client-side full-text search | Zero-dependency, fast for ≤ 5k notes |
| React Router v7 | Routing | File-based routes, nested layouts |
| date-fns | Date formatting | Lightweight, tree-shakable |

### Editor Strategy

**TipTap** is recommended over CodeMirror for this use case:
- Supports a real Markdown storage extension — the canonical value is always Markdown text
- Has first-class extensions for `[[links]]`, `#tags`, slash commands, mention autocomplete
- Renders a WYSIWYG surface, matching what managers expect (not raw Markdown text area)
- Custom extensions can be added for LoopNote-specific block types in Phase 2

Tradeoff: TipTap adds ~100KB gzipped. For a notes app, this is acceptable.

---

## Backend Architecture

### Directory Structure

```
server/
├── src/
│   ├── routes/              # Fastify route handlers
│   │   ├── notes.ts
│   │   ├── folders.ts
│   │   ├── tags.ts
│   │   ├── shares.ts
│   │   ├── search.ts
│   │   ├── auth.ts
│   │   └── templates.ts
│   ├── db/
│   │   ├── schema.ts        # Drizzle schema (SQLite + Postgres compatible)
│   │   └── migrations/      # Drizzle migration files
│   ├── services/            # Business logic
│   │   ├── noteService.ts
│   │   ├── tagParser.ts     # Extracts #tags and [[links]] from Markdown
│   │   ├── searchService.ts
│   │   └── shareService.ts
│   ├── middleware/
│   │   ├── auth.ts          # JWT validation
│   │   └── errors.ts
│   ├── lib/
│   │   └── markdown.ts      # Markdown parsing utilities
│   └── app.ts               # Fastify app bootstrap
├── package.json
└── tsconfig.json
```

### Why Fastify over Express or NestJS?

- Fastify is 2–3× faster than Express in benchmarks.
- Has built-in TypeScript support, JSON schema validation, and a plugin system.
- NestJS adds more structure but also more complexity and boilerplate for an MVP.
- Fastify is the right size: easy to start, scales with the team.

---

## Database Strategy

### SQLite first, Postgres later

Using **Drizzle ORM** with SQLite dialect for MVP. The schema is written once; switching to Postgres requires:
1. Changing the Drizzle `dialect` config
2. Updating the DB connection string
3. Running migrations against the Postgres instance

Drizzle generates standard SQL — no ORM-specific abstractions that break on dialect switch.

### What goes in SQLite

- All structured metadata: notes, folders, tags, shares, users, versions
- Tag associations and link index
- Markdown body (stored as TEXT)
- Note version snapshots (TEXT blobs)

### What lives outside DB (Phase 2+)

- Large file attachments → S3 / object storage
- Full-text search index → Meilisearch or Postgres FTS

---

## Search Strategy

### MVP: FlexSearch (client-side)

- On login, fetch all note titles + bodies and build an in-memory FlexSearch index
- Search is instant (<5ms) for ≤ 5,000 notes
- Index rebuilds on any note create/update event
- No server round-trip for search queries

**Tradeoff:** Not suitable for very large note collections (>10k notes). Acceptable for MVP single-user or small-team use.

### Phase 2: Meilisearch or Postgres FTS

- Meilisearch is a self-hosted, developer-friendly search engine with typo-tolerance
- Postgres FTS with `tsvector` is a zero-infra alternative if already on Postgres
- Replace the `searchService.ts` interface, not the route handler
