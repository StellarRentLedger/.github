# StellarRentLedger

StellarRentLedger is a one-product organization building rent escrow infrastructure for informal housing markets on Stellar.

The repos in this organization are split by responsibility, not by unrelated ideas. The contract repo holds the on-chain source of truth, the frontend repo provides the tenant and landlord experience, the service repo coordinates disputes and arbitrators, and the docs repo keeps the product model aligned across the stack.

## What This Organization Builds

RentLedger is designed for markets where rent is often paid in cash or prepaid for long periods without a reliable paper trail.

The product is built around four core behaviors:

- Escrow rent and deposit in Stellar stablecoins.
- Release rent monthly to the landlord.
- Refund deposits with dual confirmation or a timeout fallback.
- Resolve disputes through a community arbitrator flow.

## Organization Structure

```mermaid
flowchart TD
  A[StellarRentLedger] --> B[rentledger-contracts]
  A --> C[rentledger-web]
  A --> D[rentledger-arbitrator-service]
  A --> E[rentledger-docs]
```

### Repo Roles

1. `rentledger-contracts`

- Soroban escrow contracts.
- Lease lifecycle, deposit settlement, and dispute logic.
- On-chain source of truth.

2. `rentledger-web`

- Mobile-first React/Vite frontend.
- Wallet connection, lease initiation, and lease status UI.
- Deployed as a SPA on Vercel.

3. `rentledger-arbitrator-service`

- Off-chain dispute intake and arbitrator coordination.
- Evidence handling and workflow state for contested leases.
- Support layer, not a settlement authority.

4. `rentledger-docs`

- Product brief, protocol model, MVP plan, and governance notes.
- Shared reference for contributors across the organization.

## End-to-End Flow

```mermaid
sequenceDiagram
  participant T as Tenant
  participant W as rentledger-web
  participant C as rentledger-contracts
  participant S as rentledger-arbitrator-service

  T->>W: Connect wallet and create lease
  W->>C: create_lease()
  C-->>W: Lease id and escrow state
  W->>C: release_month() on schedule
  T->>W: Open dispute if needed
  W->>S: Submit dispute context and evidence
  S-->>W: Review status
  S->>C: resolve_dispute() once decided
```

## Why The Split Exists

- Clear ownership for frontend, contracts, dispute operations, and docs.
- Smaller review surface for each change.
- Independent CI and release cadence per repository.
- Easier contributor onboarding.

## Current Deployment

- Frontend: [rentledger-web.vercel.app](https://rentledger-web.vercel.app)

## Start Here

- [Product Brief](https://github.com/StellarRentLedger/rentledger-docs/blob/main/specs/product-brief.md)
- [Protocol Overview](https://github.com/StellarRentLedger/rentledger-docs/blob/main/specs/protocol-overview.md)
- [MVP Plan](https://github.com/StellarRentLedger/rentledger-docs/blob/main/specs/mvp-plan.md)

## Contributing

Each repo has its own README, contribution guide, security policy, code of conduct, and CI workflow. Start with the repo that matches the part of the system you want to change.
