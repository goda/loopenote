# LoopNote — Roadmap

## Phase 1 — MVP (Weeks 1–8)

**Goal:** Ship a working, production-quality notes app for a single user or small team.

### Week 1–2: Foundation
- [ ] Monorepo setup (Turborepo or npm workspaces)
- [ ] Vite + React + TypeScript client scaffold
- [ ] Fastify + TypeScript + Drizzle server scaffold
- [ ] SQLite DB with migrations
- [ ] Core schema: users, folders, notes, tags, note_links
- [ ] Auth: magic link login + JWT
- [ ] Basic API: CRUD notes, folders

### Week 3–4: Core Editor & Organization
- [ ] TipTap editor integration (Markdown storage mode)
- [ ] `[[link]]` extension + autocomplete
- [ ] `#tag` extension + inline highlighting
- [ ] Folder tree sidebar (expandable, drag-to-move)
- [ ] Auto-save (debounced, 500ms)
- [ ] Note list view with search bar

### Week 5–6: Search, Backlinks & Metadata
- [ ] FlexSearch integration (client-side index)
- [ ] Cmd+K search overlay with filters
- [ ] Backlinks panel + real-time update on save
- [ ] Tag browser sidebar
- [ ] Right panel: metadata, tags, sharing placeholder
- [ ] Version history list + restore

### Week 7–8: Sharing, Templates & Polish
- [ ] Share with user by email (read/edit)
- [ ] Public share link (read-only)
- [ ] 5 built-in templates (meeting, 1:1, SOP, project, decision)
- [ ] Import/export Markdown + ZIP
- [ ] Mobile responsive layout
- [ ] Keyboard shortcuts complete
- [ ] Auth: Microsoft SSO

---

## Phase 2 — Collaboration & Scale (Weeks 9–16)

- [ ] Real-time collaborative editing (Yjs + Hocuspocus WebSocket server)
- [ ] Presence indicators (who is viewing/editing)
- [ ] Postgres migration
- [ ] Meilisearch or Postgres FTS
- [ ] File attachment storage (S3 / Cloudflare R2)
- [ ] Workspace / team concept (multi-user permissions)
- [ ] Notifications (mentioned in a note, note shared with you)
- [ ] Offline-first (service worker + IndexedDB cache)
- [ ] Block-level components (similar to Loop): task list block, table block, callout block

---

## Phase 3 — AI & Intelligence (Weeks 17+)

- [ ] AI summary of meeting notes (extract action items, decisions, owners)
- [ ] AI tag suggestions based on content
- [ ] Smart search: semantic / natural language queries
- [ ] Graph view of note relationships
- [ ] Calendar integration (attach notes to calendar events)
- [ ] AI assistant for SOPs (draft from outline)
