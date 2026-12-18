# token-dashboard

A Next.js dashboard for the recent activity of one ERC-20 token on Base Goerli: transfers, holders and minters.

Live: https://token-dashboard-one.vercel.app

## What it does

Three pages, one data load:

- **Transactions** (`/`): recent `Transfer` events with transaction hash, from, to, value and block time. Filter by exact transaction hash or address, sort by time, paginate 10 rows at a time.
- **Holders** (`/holders`): addresses that appeared in transfers, ranked by current `balanceOf`.
- **Minters** (`/minters`): recipients of transfers from the zero address, ranked by total minted in the window.

The token is configured in `constants/contract.ts` (AUSDC, 6 decimals, `0x4B2d...6D7A` on Base Goerli). The chain and RPC are set in `config/client.ts`.

## How it works

The browser makes one request to the route handler `app/api/tokenHistory/route.ts`. The handler:

1. Reads the latest block number with viem and calls `getLogs` for the token's `Transfer` event over the last 269,000 blocks.
2. In parallel, derives holders and minters from the logs (`utils/token.ts`) and attaches block timestamps to each log (`utils/block.ts`).
3. Holder balances are read in one `multicall` of `balanceOf`. Block timestamps are fetched with `getBlock`, deduplicated by block number, in batches of 220 with a 1 s pause between batches to stay under RPC rate limits.
4. Returns the logs, holders and minters as JSON (bigints serialised as strings).

On the client, `hooks/useTransferLogs.ts` fetches that endpoint once, and `context/AppProvider.tsx` shares the result with the three pages.

## Stack

Next.js 13 (App Router), React 18, TypeScript, viem 1.x, CSS modules, Cypress 13 for end-to-end tests.

## Setup

Requires Node.js 18 or newer and Yarn.

```
yarn install
yarn dev
```

The app runs at http://localhost:3000. No environment variables are needed; the RPC endpoint is hard-coded in `config/client.ts`.

## Scripts

| Script | What it does |
| --- | --- |
| `yarn dev` | Start the development server |
| `yarn build` / `yarn start` | Production build and server |
| `yarn lint` | Run `next lint` |
| `yarn cypress:open` | Open the Cypress runner |
| `yarn cypress:run` | Run the Cypress specs headless |

## Tests

`cypress/e2e/application` holds two specs: `tables.cy.js` checks that the transactions, holders and minters tables render with data, and `sidebar.cy.js` checks navigation and the active state. They run against `http://localhost:3000`, so start `yarn dev` first. They read live chain data through the public RPC, with a 60 s command timeout. I have not run them as part of this README update; `yarn lint` and `tsc --noEmit` pass.

## Limitations

- Base Goerli is a deprecated testnet, and the RPC endpoint is a public one that may rate-limit or go away.
- Only the last 269,000 blocks are scanned. Holders and minters cover that window, not the token's full history.
- Every page load re-queries the chain; there is no server cache and the client does not use a query cache.
- Holders are addresses seen in transfers within the window, so earlier-only holders are not listed.
- A failed request returns the serialised error with a 500 status and the UI shows empty tables.
- This is a small demo from 2023, not production code.
