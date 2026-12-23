# atCDN worker

The public image CDN for AT Protocol blobs at `cdn.coffeencode.cc`. What it serves and why is documented in
[`docs/cdn.md`](docs/cdn.md); this file is about the code and deploying it.

## Layout

| Path | What |
|---|---|
| `public/index.html` | Homepage and playground. Served as a static asset, before the worker runs. |
| `src/index.ts` | Entry point: routes, `/clear`, `/presets`, the cron handler |
| `src/blob.ts` | `/img/…` and `/blob/…`: edge cache, PDS fetch, fallbacks |
| `src/resolve.ts` | DID → PDS: memory, D1, PLC mirrors / `plc.directory`, `did:web` |
| `src/net.ts` | Outbound safety: host checks, DNS-over-HTTPS private-IP checks, redirect following |
| `src/imgproxy.ts` | Query params, presets and `/img/` types → imgproxy options |
| `src/proxy.ts` | `/imgproxy/?url=…` for any public image |
| `src/health.ts` | `/xrpc/_health` |
| `src/config.ts` | Constants, presets, `/img/` types |
| `migrations/` | D1 schema (`did_cache`, `meta`) |

Tests are in [`test/cdn.test.ts`](test/cdn.test.ts) and run with
`npm test`. They fake PLC, PDSes, imgproxy, DNS and the edge cache.

The code sticks to TypeScript that Node can strip (no `enum`s or namespaces, `.ts`
import extensions) so the tests run the source directly.

## Commands

```sh
npm install
npm test          # tests
npm run typecheck
npm run dev       # local dev server
npm run deploy    # deploy this worker
npm run migrate   # apply migrations/ to the remote D1 database
```

## Deploying

The worker is named `atcdn` and serves `cdn.coffeencode.cc`. `keep_vars = true`
keeps variables set in the Cloudflare dashboard; secrets (`CLEAR_TOKEN`,
`IMGPROXY_SECRET`) are always kept. Migrations are not applied by a deploy, so
run `npm run migrate` when `migrations/` changes.

`npx wrangler deploy --dry-run` bundles without uploading.

Bump `VERSION` in `src/config.ts` with each release; `/xrpc/_health` reports it,
which is the easiest way to see what's live.
