# UIGen - Claude Code Instructions

## What this project is
AI-powered React component generator with live preview. Users describe a UI component in plain English, Claude generates the code, and it renders live in the browser.

## How to run (Windows)
```bash
npm run dev
```
Opens at http://localhost:3001 (port 3000 may be taken, Next.js auto-picks 3001)

## Important: Windows compatibility
The original scripts used Unix-style `NODE_OPTIONS='...'` syntax which breaks on Windows.
Fixed by installing `cross-env` and updating `package.json` scripts to use:
`cross-env NODE_OPTIONS="--require ./node-compat.cjs" next dev --turbopack`

## Database setup (already done)
```bash
npx prisma generate
npx prisma migrate dev
```
Uses SQLite — database file is at `prisma/dev.db`

## API Key
Add to `.env` to enable real AI generation:
```
ANTHROPIC_API_KEY=your-key-here
```
Without it, the app returns static/dummy code.

## Key folders
- `src/app/` — pages and API routes (Next.js App Router)
- `src/components/` — UI components (chat, editor, preview, auth)
- `src/actions/` — server actions
- `src/lib/` — utilities
- `prisma/schema.prisma` — database schema

## User preferences
- Non-technical user — keep explanations simple and plain English
- Don't ask for confirmation on file edits, just do it
- Just provide the localhost URL when the server is ready
