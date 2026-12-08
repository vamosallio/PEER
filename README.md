# PEER (BO-HK)

**Import without fear.** A verified B2B directory, USDC payments and optional on-chain escrow for trade between Bolivian importers and Hong Kong suppliers, built on [Stellar](https://stellar.org).

> **Status:** Early-stage prototype (idea / pre-MVP). This repository currently contains an interactive demo. The 30-day Instaward sprint will turn it into a working Stellar MVP.

## The problem

- Bolivian importers cannot easily verify that a Hong Kong supplier is a legally registered, operating company.
- Access to US dollars is restricted, and SWIFT transfers are slow and expensive.
- New importers have no verifiable commercial history to show suppliers, and suppliers cannot tell which buyers are reliable.

## The solution

PEER connects verified companies on both sides of the corridor and lets them transact in USDC on Stellar:

1. **KYB-verified directory.** Only reviewed companies appear (Bolivia: NIT, SEPREC; Hong Kong: Business Registration Number, Certificate of Incorporation).
2. **USDC payments on Stellar.** Direct wallet-to-wallet payments with the order ID in a `MEMO_HASH` and the protocol fee in the same atomic transaction.
3. **Optional escrow (Soroban).** Funds are locked in a smart contract and released when shipping evidence is validated.
4. **On-chain reputation.** Completed orders, repeat trade and dispute-free rate build a verifiable commercial score.

## How the escrow flow works

| Step | What happens |
| --- | --- |
| 1. Negotiation | Importer and supplier agree on price, deadline and incoterm. |
| 2. Deposit | The importer signs with their wallet; USDC is locked in the escrow contract. |
| 3. Shipment | The supplier ships and uploads the Bill of Lading. |
| 4. Validation | A PEER administrator reviews the document. |
| 5. Release | If valid, the contract pays the supplier. |

## Demo

`PEER___Importa_sin_miedo.html` is a self-contained interactive prototype (UI in Spanish). Download it and open it in any modern browser; no installation or build step is needed.

It includes:
- The escrow walkthrough, end to end, on Stellar Testnet.
- The supplier directory, showing who vouches for each supplier.

## Architecture (target MVP)

| Layer | Technology |
| --- | --- |
| Frontend | Next.js / React, Stellar Wallets Kit (Freighter, xBull, LOBSTR, Albedo, Hana) |
| Authentication | SEP-10 (Stellar Web Authentication) |
| Payments | USDC (Circle) on Stellar, Stellar SDK |
| Escrow | Soroban smart contract in Rust (`soroban-sdk`) |
| Backend / indexer | Node.js (NestJS), Horizon streaming, Stellar RPC events |
| Database | PostgreSQL |

Off-chain: company metadata, KYB documents and cached scores. On-chain: payments, escrow state and the verifiable transaction history.

## Roadmap

**30-day Instaward sprint (in progress)**
- [ ] Stellar wallet login (SEP-10) and KYB onboarding
- [ ] Admin review dashboard and verified public directory
- [ ] USDC direct payment flow with `MEMO_HASH` and atomic protocol fee
- [ ] Horizon indexer and payment history
- [ ] Soroban escrow contract (deposit, release, refund, 2-of-3 dispute resolution) on Testnet

**Next**
- [ ] Reputation score engine (0-1000)
- [ ] Automated KYB provider integration
- [ ] Security audit and Mainnet escrow deployment
- [ ] Fiat on/off-ramps via SEP-24 anchors
- [ ] Importer buying pools

## Repository structure

```
/demo      Interactive prototype (HTML)
/docs      PRD and Statement of Work
```

## Team

[Team name], part of the Stellar Ambassador chapter in Bolivia.
Contact: [name] · [email] · [@telegram]

## License

[To be defined. Consider MIT or Apache-2.0 before making the repository public.]
