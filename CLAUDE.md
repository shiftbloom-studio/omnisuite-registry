# CLAUDE.md

The OmniSuite receipt registry: a public list of receipts for speech made with OmniSuite, plus a page where
anyone can check a file against it. One Cloudflare Worker with a D1 database; mandates are verified by a
separate stem Worker through a service binding. See README.md for the HTTP contract and what a listing proves.

## Stack

- TypeScript on Cloudflare Workers (wrangler 4), D1, Workers rate limiting bindings, vitest, esbuild.
- Node 26 for tooling (`.node-version`, `engines.node >=26`).

## Layout

- `src/index.ts`: routes (`/`, `/r/<id>`, `/api/receipts...`, `PUT /voices/<hash>/receipts/<id>`, robots/legal pages).
- `src/receipts.ts`: listing shape and validation. `src/mandates.ts`: stem `MANDATES` service binding calls.
- `src/client.ts`: browser script for the check page (bundled to `src/generated/app.txt`, git-ignored).
- `src/html.ts`, `brand.ts`, `bloom.ts`, `assets.ts`, `legal.ts`, `text.d.ts`: page rendering, branding, imprint/privacy pages.
- `migrations/0001_receipts.sql`: D1 schema. `test/`: vitest (`stand.ts` stands in for D1 via node:sqlite and for stem).
- `wrangler.jsonc`: config with placeholders only (`<your-d1-database-id>`, commented routes).

## Commands

```bash
npm ci
cp .dev.vars.example .dev.vars
npx wrangler d1 migrations apply omnisuite-registry --local
npm run dev            # build:client + wrangler dev
npm test               # build:client + vitest run
npm run typecheck      # tsc for worker and client
npm run check          # typecheck + vitest + wrangler deploy --dry-run (what CI runs)
npm run db:migrate     # remote D1 migrations
npm run deploy         # build:client + wrangler deploy
```

## Conventions

- English, Conventional Commits with short imperative subjects, squash merge PRs.
- Schema changes: new numbered file in `migrations/`; never edit an applied one.
- No account IDs, tokens or personal domains in code or config; use placeholders.
- Wording on the pages must stay careful: a listing does not prove who made a file or whose voice it is.

## Gotchas

- The statuses answered to an install (201/200/409/400/413/401/403/429/503) are a contract with OmniSuite;
  change them only together with a matching OmniSuite change.
- A mandate is signed for one origin, so `workers_dev` and `preview_urls` are off; the route must match the
  origin installs use.
- A listing is validated for form before stem is asked, because the proof is good for one request.
- First listing of a receipt id wins; a different later listing gets 409.
- `MAX_LISTINGS_PER_DAY` (default 2000, 0 = no ceiling) limits listings per mandate per day.
- Rate-limit `namespace_id` values in `wrangler.jsonc` must be unique per Cloudflare account.
- `src/generated/` must exist before typecheck/tests; use the npm scripts, which build the client first.
