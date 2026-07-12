# Architecture — ryanhambleton-space

## What this is

Personal website for Ryan Hambleton: bio, work and art portfolio, resume, and an AI lab (plus related demos such as Streamlit model-ops).

## Stack (from authoritative source)

| Layer | Choice |
|-------|--------|
| Language | TypeScript |
| Framework | Next.js 16 (App Router) |
| UI | React 19 + Tailwind CSS v4 + Framer Motion |
| Content | JSON + MDX (`content/`, `next-mdx-remote`, `gray-matter`) |
| Validation | Zod |
| Extra | Streamlit demo under `streamlit/` (Python; separate from Next build) |

## Major routes (evidence in `app/`)

- Marketing / home
- About
- Portfolio (+ dashboard demos)
- Art
- Resume
- Lab / agent shell
- API route(s) for agent demo

## Boundaries

| In scope for this migration | Out of scope |
|-----------------------------|--------------|
| Import working tree + history into GitHub via draft PR | Merging to `main` without review |
| Local lint/build verification | Changing Vercel / DNS / `ryanhambleton.space` |
| Document env **names** | Committing real API keys |

## Production caution

GitHub `main` previously held a Vercel bootstrap commit divergent from the Cursor working tree. Treat production cutover as a **supervised merge**, not an automatic deploy.
