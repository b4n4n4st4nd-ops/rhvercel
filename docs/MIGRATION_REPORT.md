# Migration report — ryanhambleton-space

Generated: 2026-07-12

## Inventory summary

### Candidates

| Path | Role | Notes |
|------|------|-------|
| `C:\Users\rhamb\Drive\Cursor\ryanhambleton-space` | **Authoritative** | Full site; 10 Git commits; clean tree; broken placeholder remote `YOUR-USERNAME` |
| `github.com/b4n4n4st4nd-ops/ryanhambleton-space` `main` | Conflicting remote tip | Single Vercel “Initial commit”; **no merge-base** with local; missing most site content |
| `Projects\ryanhambleton-space` (pre-migration) | Placeholder | `CLONE_PENDING.md` only |

### Authoritative source details

| Item | Value |
|------|-------|
| Framework / language | Next.js 16.2.9, React 19.2.4, TypeScript, Tailwind v4 |
| Git | Local history preserved (10 commits → `a2a2254`); remote tip was stub `636ce1d` |
| Last modification | Tip commit 2026-07-08; local clone established 2026-07-12 |
| Build commands | `npm run dev`, `npm run lint`, `npm run build`, `npm start` |
| Env names | `NEXT_PUBLIC_SITE_URL`, `AGENT_DEMO_MODE`, optional `OPENAI_API_KEY` |
| Large files (in history) | `public/audio/biolume-subglow.wav` (~46MB), `public/videos/visual-reactive-wizard.MOV` (~36MB) — already tracked locally; preserved with history |
| Secrets | `.env.local` ignored; not present in migrated working tree |

## Approach used

1. Declared Cursor tree authoritative despite GitHub stub conflict  
2. `git clone` Cursor → Projects path (**copy**; original untouched)  
3. Set `origin` to real GitHub; branch `migrate/import-cursor-working-tree`  
4. Did **not** force-push `main`; did **not** touch Vercel  
5. Verified install/lint/build  
6. Draft PR for supervised review (unrelated histories)

## Verification

| Check | Result |
|-------|--------|
| `npm install` | PASS |
| `npm run lint` | PASS |
| `npm run build` | PASS |
| Cursor original intact | PASS |
| `.env.local` absent in dest | PASS |

## Local run

```powershell
cd "C:\Users\rhamb\Drive\RyGuy Studio\01_Development\Projects\ryanhambleton-space"
npm install
npm run dev
```

## Remaining human decisions

- How to merge unrelated histories into `main` (supervised)
- Whether production Vercel should track the imported branch after merge
- Whether large media should later move to LFS/CDN (not done here)
