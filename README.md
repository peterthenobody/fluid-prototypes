# Fluid Equity Prototypes

Combined website for the two Fluid Equity prototypes with clear entrances.

## Prototypes

1. **Fluid Entry Credits** — Household contractual credits program (earn for staying, attending, stewardship). Source: [fluid-entry](https://github.com/peterthenobody/fluid-entry) repo. Live demo currently at https://fluidequity.net/entry/demo

2. **Fluid Equity Ledger** — Full residual equity model with resident / investor / operator views on a shared book. Source: private [fluid-equity-ledger](https://github.com/peterthenobody/fluid-equity-ledger) repo.

## Hub

This repo contains a simple branded hub landing page (`index.html`) with two clear entrance cards.

## How to host everything on one new website

### Option 1 — Hub + separate deployments (recommended to keep apps independent)

1. Deploy this hub repo to Vercel (or any static host). This becomes your new website root.
2. Deploy the private `fluid-equity-ledger` repo to its own Vercel project.
3. Deploy the public `fluid-entry` repo to its own Vercel project (or keep using the existing live demo).
4. Update the links in `index.html` to point to the live URLs of each deployment.
5. Optionally use Vercel rewrites in a `vercel.json` on the hub to proxy paths like `/ledger` and `/entry` to the respective deployments so everything appears under one domain.

### Option 2 — Single combined app

Because both codebases use nearly identical stacks (TanStack Start, React, Vite, Tailwind, same branding), you can merge the routes and components into one project, add the hub as the root route, and deploy once.

## Branding

Matches Fluid Equity: deep navy (#0b1622 / #102030), teal (#10b090), ivory, Fraunces + Outfit fonts.

Illustrative only — not offers.
