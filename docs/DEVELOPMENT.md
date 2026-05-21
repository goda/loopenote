# LoopNote — Development Guide

## Prerequisites

- Node.js 20+
- npm 10+ (or pnpm)
- Git

## Repository Structure

```
loopenote/
├── client/          # React + TypeScript + Vite frontend
├── server/          # Node.js + TypeScript + Fastify backend
├── docs/            # All project documentation
├── package.json     # Root workspace config
└── turbo.json       # Turborepo config (optional)
```

## Setup

```bash
git clone https://github.com/goda/loopenote.git
cd loopenote
npm install
```

## Environment Variables

### Server (`server/.env`)

```env
DATABASE_URL=./data/loopenote.db
JWT_SECRET=change-me-in-production
MAGIC_LINK_SECRET=change-me-in-production
FRONTEND_URL=http://localhost:5173
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=your@email.com
SMTP_PASS=your-password
FROM_EMAIL=noreply@loopenote.app
```

### Client (`client/.env`)

```env
VITE_API_URL=http://localhost:3001
```

## Running Locally

```bash
# Run everything
npm run dev

# Or individually:
npm run dev:client   # Vite dev server on :5173
npm run dev:server   # Fastify server on :3001
```

## Database Migrations

```bash
# Generate migration from schema changes
npm run db:generate

# Run pending migrations
npm run db:migrate

# Open Drizzle Studio (DB browser)
npm run db:studio
```

## Building for Production

```bash
npm run build        # Builds client + server
npm run start        # Starts production server
```

## Code Style

- ESLint + Prettier configured at root
- Strict TypeScript (no `any`)
- `zod` for all API input validation
- All DB queries go through service layer, not directly in route handlers
