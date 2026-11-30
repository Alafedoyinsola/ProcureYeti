# ProcureYeti Web App

The Next.js 16 frontend for ProcureYeti: purchase requests, supplier directory, quotation comparison, policy configuration and owner approvals, wired to the `procureyeti` Move package on Sui Testnet.

See the [project README](../README.md) for the full architecture, contract security model and testnet deployment details.

## Run locally

Requires Node.js 20.9+ and a Sui wallet extension set to Testnet.

```bash
npm install
cp .env.example .env.local   # optional
npm run dev                  # http://localhost:3000
```

`NEXT_PUBLIC_PROCUREYETI_PACKAGE_ID` is optional. If it is unset, [`app/config.ts`](app/config.ts) falls back to the deployed testnet package `0xc12fc458…390e0a`.

## Scripts

| Command | Purpose |
|---|---|
| `npm run dev` | Development server |
| `npm run build` | Production build |
| `npm run start` | Serve the production build |
| `npm run lint` | ESLint |
| `npx tsc --noEmit` | Type-check |

## Layout

| Path | Role |
|---|---|
| `app/page.tsx` | Workspace shell and navigation |
| `app/ProcurementWorkspace.tsx`, `SupplierWorkspace.tsx`, `QuotationWorkspace.tsx` | Requests, suppliers and quotes (stored in browser `localStorage`) |
| `app/PolicyWorkspace.tsx`, `ApprovalWorkspace.tsx` | On-chain policy creation, purchase approval and agent execution |
| `app/policy-engine.ts` | Off-chain policy evaluation rules |
| `app/config.ts` | Network, package and object IDs |
| `app/WalletProvider.tsx`, `DAppKitClientProvider.tsx`, `dapp-kit.ts` | Sui dApp Kit wallet wiring |
