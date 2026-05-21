# LoopNote

> A Markdown-first note-taking app for work — combining OneNote hierarchy, Loop-style sharing, and Obsidian-style linking and tagging.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## Vision

LoopNote is a **snappy, calm, and practical** notes app designed for managers and supervisors who need to organize meeting notes, 1:1s, project notes, SOPs, decisions, and follow-ups.

- **OneNote** gave you hierarchy and organization.
- **Loop** gave you sharing and live collaboration.
- **Obsidian/Notable** gave you Markdown, links, and tags.

LoopNote combines the best of all three — without the bloat.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React + TypeScript + Vite |
| Editor | TipTap (Markdown mode) |
| Backend | Node.js + TypeScript + Fastify |
| ORM | Drizzle ORM |
| Database (MVP) | SQLite |
| Database (Prod) | Postgres (migration-ready) |
| Search | FlexSearch (client-side MVP) → Meilisearch (Phase 2) |
| Auth | JWT + Magic Link / Microsoft SSO |
| Realtime (Phase 2) | Yjs + WebSocket |
| Deployment | Docker / Vercel + Railway |

---

## Quick Start

```bash
# Clone the repo
git clone https://github.com/goda/loopenote.git
cd loopenote

# Install root deps
npm install

# Start dev (frontend + backend)
npm run dev
```

See [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) for full setup.

---

## Documentation

- [Product Requirements Document (PRD)](docs/PRD.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Data Model](docs/DATA_MODEL.md)
- [API Reference](docs/API.md)
- [UI Layout](docs/UI_LAYOUT.md)
- [Roadmap](docs/ROADMAP.md)
- [Development Guide](docs/DEVELOPMENT.md)

---

## License

MIT
