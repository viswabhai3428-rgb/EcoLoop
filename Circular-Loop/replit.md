# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.

## Artifacts

- **EcoLoop** (`artifacts/ecoloop`, preview path `/`) — community waste recycling platform. Citizens schedule doorstep waste pickups, earn credits per kilogram by waste type, and redeem credits + cash on a marketplace of recycled goods. The same `/` route renders the citizen shell or the admin shell depending on `userProfiles.isAdmin`. The first user to sign in is auto-promoted to admin.
- **API Server** (`artifacts/api-server`, mounted at `/api`) — Express 5 + Drizzle. Handles Replit Auth (browser + mobile), pickups, products, orders, credits, and admin operations. All routes share Zod-validated request/response shapes from `@workspace/api-zod`.

## EcoLoop domain

- Tables (in `lib/db/src/schema/ecoloop.ts`): `user_profiles`, `pickup_requests`, `products`, `orders`, `order_items`, `credit_rules`.
- Credit rules seed: plastic 10/kg, paper 5/kg, metal 8/kg, mixed 3/kg.
- Approve flow: when an admin updates a pickup with `approve: true`, the server marks it completed, records `actualWeightKg`, computes `creditsIssued = round(weight * creditsPerKg)`, and adds those credits + the weight to the user's `userProfile`.
- Checkout flow: `POST /api/orders` with `useCredits: true` deducts up to `min(walletBalance, sum(item.priceCredits * qty))` from the wallet and reduces the cash total by that amount.

## Auth

- Replit Auth (OIDC via openid-client). Web client uses cookie session (`sid`); mobile uses bearer tokens. `useAuth()` from `@workspace/replit-auth-web` exposes `user`, `isAuthenticated`, `login`, `logout`.
- Server `authMiddleware` mounts `req.user` and `req.isAuthenticated()`. Helpers `requireAuth` / `requireAdmin` in `artifacts/api-server/src/lib/profile.ts` upsert the `userProfiles` row on first call.
