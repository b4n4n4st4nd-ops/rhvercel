# Migration â€” ryanhambleton-space

## Known current state

- **Authoritative working source:** `C:\Users\rhamb\Drive\Cursor\ryanhambleton-space`
  - Full personal site (bio, work/art portfolio, resume, AI lab, Streamlit demo)
  - Next.js 16 + React 19 + TypeScript + Tailwind v4
  - Clean Git history (10 commits); working tree clean at migration time
  - Local `origin` previously pointed at placeholder `YOUR-USERNAME` (not used for push)
- **GitHub `b4n4n4st4nd-ops/ryanhambleton-space`:** single Vercel â€œInitial commitâ€ stub â€” **unrelated history**, much smaller tree
- **Canonical local path:** `C:\Users\rhamb\Drive\RyGuy Studio\01_Development\Projects\ryanhambleton-space`
- **Branch:** `migrate/import-cursor-working-tree`
- **Domain:** `ryanhambleton.space` (production â€” do not modify DNS/Vercel from this migration)
- **Vercel homepage URL observed:** `https://rhvercel.vercel.app` (read-only observation)

## Candidates

| Path | Relevance | Verdict |
|------|-----------|---------|
| `Drive\Cursor\ryanhambleton-space` | Full site + useful Git history | **Authoritative** |
| GitHub `main` (Vercel stub) | Public repo exists; 1 commit; missing most site content vs local | Conflicting remote tip â€” do **not** treat as working source |
| `Projects\ryanhambleton-space` placeholder | Bootstrap `CLONE_PENDING` only | Destination |

**Conflict handling:** Two divergent Git histories (no merge-base). Migration preserves **local Cursor history** on a new branch and opens a **draft PR** into stub `main`. No force-push to `main`. No deploy.

## Procedure

1. Inventory local + GitHub (read-only)
2. Clone Cursor repo â†’ Projects path (copy; original untouched)
3. Exclude/remove `node_modules`, `.next`, `.env.local` from working copy
4. Set `origin` to `b4n4n4st4nd-ops/ryanhambleton-space`
5. Branch `migrate/import-cursor-working-tree`
6. Fix `.gitignore` / add `.env.example` (names + safe local defaults only)
7. `npm install` / `npm run lint` / `npm run build`
8. Push branch + draft PR (allow unrelated histories at PR level)
9. Do not merge / deploy / change Vercel

## Secret-removal checklist

- [x] `.env.local` not present in migrated working tree
- [x] `.env*` ignored; `.env.example` force-included
- [x] No `OPENAI_API_KEY` value committed

## Build verification checklist

- [x] `npm install`
- [x] `npm run lint`
- [x] `npm run build`
- [x] Document local run command

## Git-history decision

- **Preserve Cursor local history** (clean, useful, 10 commits)
- GitHub stub remains on `main` until human merges PR (may require allowing unrelated histories)

## Deployment decision

- **Not deployed** from this migration
- **Do not** change Vercel project, domains, DNS, or production env

## Rollback

- Cursor original remains at `Drive\Cursor\ryanhambleton-space`
- Abandon migration branch; do not force-push `main`

## Acceptance criteria

- [x] Authoritative source identified despite remote conflict
- [x] History-preserving clone in canonical path
- [x] Lint + build pass
- [x] Draft PR opened
- [x] Original Cursor tree untouched
- [x] No production/Vercel changes
