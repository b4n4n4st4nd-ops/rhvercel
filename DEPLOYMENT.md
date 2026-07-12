# Deployment — ryanhambleton-space

## Policy

- **No production deploy** and **no Vercel / DNS / domain / env changes** from this migration.
- Production domain: `ryanhambleton.space` — existing production; do not modify without explicit approval.

## Observed (read-only)

- GitHub repo homepage field: `https://rhvercel.vercel.app`
- Do not retarget or unlink projects from here.

## Local production-mode check (not a deploy)

```powershell
npm run build
npm start
```

## Future cutover (planned only)

1. Review draft PR (`migrate/import-cursor-working-tree`)
2. Decide how to reconcile Vercel stub `main` vs imported history (may need supervised merge strategy)
3. Preview verification
4. Production only with explicit approval
