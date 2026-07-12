# ryanhambleton.space

Personal portfolio — bio, work and art portfolio, resume, and AI lab.  
**Next.js 16, React 19, Tailwind CSS v4.**

**Canonical GitHub:** `b4n4n4st4nd-ops/ryanhambleton-space`  
**Production domain:** `ryanhambleton.space` (do not change DNS/Vercel without approval)  
**rystudio** portfolio project (ops: `ryan-studio`)

> Migration note: working tree imported from `Drive\Cursor\ryanhambleton-space` with Git history preserved. See `MIGRATION.md`.

## New here? Start learning

**→ [docs/START_HERE.md](docs/START_HERE.md)** — your step-by-step learning path from domain to live site.

Quick start:

```powershell
cd "C:\Users\rhamb\Drive\RyGuy Studio\01_Development\Projects\ryanhambleton-space"
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Edit your content (no React required)

See [content/EDIT_THESE_FIRST.md](content/EDIT_THESE_FIRST.md) — start with `content/site.json` and `content/resume.json`.

## Deploy

When ready to go live: [docs/module-9-deploy.md](docs/module-9-deploy.md)

## Project structure

| Folder | Purpose |
|--------|---------|
| `app/` | Pages and routes |
| `components/` | Reusable UI |
| `content/` | Your JSON + MDX content |
| `docs/` | Learning modules and architecture |
| `lib/` | Content loaders and helpers |
| `public/` | Images, resume PDF |

## Commands

| Command | Purpose |
|---------|---------|
| `npm run dev` | Local development server |
| `npm run build` | Production build (run before deploy) |
| `npm run lint` | Check code style |
