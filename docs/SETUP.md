# Setup

```sh
pnpm install
vercel link
vercel env pull .env.local                        # DATABASE_URL, BLOB_READ_WRITE_TOKEN, KIMI_API_KEY
node --env-file=.env.local scripts/init-db.mjs    # tables and sample data, safe to rerun
pnpm dev
```

| Variable | Needed | Notes |
|---|---|---|
| `DATABASE_URL` | yes | A Neon Postgres connection string |
| `BLOB_READ_WRITE_TOKEN` | yes | A Vercel Blob store token |
| `KIMI_API_KEY` | for Kimi labelling | A Moonshot key. Without it clips are scored on the technical checks and open source labels only |
| `KIMI_MODEL`, `KIMI_BASE_URL` | no | Default `kimi-k2.6` on `https://api.moonshot.ai/v1` |
| `KIMI_THINKING` | no | Set to `1` to turn on Kimi's reasoning mode. Slower: about 15 seconds instead of 2 |

Keep secrets in Vercel (`vercel env add`). `vercel env pull` overwrites `.env.local`.

- **Tests:** `pnpm test` (scoring, pricing, duplicate check, request matching, reputation, finger counting)
- **Sample seller with a month of sales:** `node --env-file=.env.local scripts/seed-wong.mjs <password>`
- **Mark a seller's licence as checked:** `node --env-file=.env.local scripts/verify-seller.mjs seller@example.com`
- **Deploy:** `vercel --prod`

[Back to README](../README.md)
