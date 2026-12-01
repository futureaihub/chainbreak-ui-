# ChainBreak — obligation dashboard

React front end for **ChainBreak**, a supplier obligation state engine. The
dashboard shows the obligations a supplier has committed to, which suppliers are
at risk, and which breach records are currently active — each with its exposure,
regulatory flags and a verifiable audit package.

## Views

- **Obligation state breakdown** — obligations by state, with the last
  verification time for each.
- **At-risk suppliers** — suppliers whose obligations are approaching or past
  expiry.
- **Active breaches** — breach records with severity, detected time, exposure
  and expiry; acknowledge or dismiss directly from the record.
- **Audit package** — export an obligation's audit package, then verify the
  chain for that obligation.

## Configuration

Two constants at the top of `src/App.js` point the app at its backend:

```js
const API = "https://postgres-production-49a2.up.railway.app/api/v1";
const TENANT = "00000000-0000-0000-0000-000000000001";
```

Every request carries the tenant as an `X-Tenant-Id` header. Change both for a
different deployment.

Endpoints used: `/obligations/`, `/suppliers/`, `/breaches/`,
`/breaches/{id}/{action}`, `/audit/export?obligation_id=…`,
`/audit/verify/{id}`.

## Run locally

Requires Node 18+.

```bash
npm install
npm start      # http://localhost:3000
npm test       # interactive test runner
npm run build  # production bundle in build/
```

## Deploy

Built with Create React App (`react-scripts`), so any static host that runs
`npm run build` works. This repository is currently deployed on Vercel at
<https://chainbreak-ui.vercel.app>.

## Note on tests

`src/App.test.js` is still the Create React App smoke test, which asserts a
"learn react" link that this app does not render. It fails against the current
`App.js` and should be replaced with a real render test.

## Related

- `Chainbreak-web` — the static marketing site for the same product.
