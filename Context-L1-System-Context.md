# Level 1: system context

**Reader:** management and anyone new to the project. **Question:** who uses crypto-swap, and what does it depend on?

```mermaid
flowchart LR
  classDef person fill:#e5e7eb,stroke:#374151
  classDef external fill:#d1d5db,stroke:#374151,stroke-dasharray:4
  classDef container fill:#bfdbfe,stroke:#1e3a8a

  G(["Guest<br/>[Persona: external]<br/>Swaps one coin for another, no account"]):::person
  D(["Delegate<br/>[Persona: external, planned]<br/>AI agent acting for a Guest"]):::person
  O(["Operator<br/>[Persona: internal]<br/>Reviews, recovers and approves"]):::person

  CS["crypto-swap<br/>[Software system]<br/>Estimates, holds the deposit, trades on a Venue,<br/>records the Ledger, pays out"]:::container

  W["Guest wallet<br/>[External system]<br/>Guest's own wallet"]:::external
  CHAIN["Blockchain networks<br/>[External system]<br/>Bitcoin and Ethereum (USDT, USDC as ERC-20)"]:::external
  BG["BitGo<br/>[External system: custody vendor]<br/>Holds keys, Deposit Addresses, sends"]:::external
  BN["Binance<br/>[External system: Venue]<br/>Prices, Venue Orders, withdrawals"]:::external
  DI["Didit<br/>[External system: screening vendor]<br/>Address and transfer risk"]:::external
  PM["Postmark<br/>[External system: email vendor]<br/>Delivers email notices"]:::external

  G -- "Pair, amount, Recipient and Refund Address, approvals" --> CS
  CS -- "Estimate, Deposit Address, Status" --> G
  D -. "Same Guest API, with Minimum Receive (planned, ADR-0006)" .-> CS
  O -- "Review decisions, recoveries, write-off approvals" --> CS
  CS -- "Exchanges, Postings, compliance records" --> O
  W -- "Deposit coins" --> CHAIN
  CHAIN -- "Payout and refund coins" --> W
  CS -- "Address requests, transfer requests" --> BG
  BG -- "Deposit Address, transfer webhooks and details" --> CS
  BG <-->|"On-chain transfers"| CHAIN
  CS -- "Price requests, Venue Orders, withdrawals" --> BN
  BN -- "Prices, fills, credits, withdrawal status" --> CS
  BN <-->|"On-chain deposits and withdrawals"| CHAIN
  CS -- "Address or transfer to screen" --> DI
  DI -- "Risk result" --> CS
  CS -- "Email notice" --> PM
  PM -- "Email" --> G
```

| Shape / style | Meaning |
|---|---|
| Stadium, grey | Persona |
| Rectangle, blue | The crypto-swap system |
| Rectangle, dashed border | External system |
| Solid arrow | Data flow, pointing the way data moves, labelled with the data |
| Dotted arrow | Planned flow, not built in v1 |

## Narrative

A **Guest** opens the website, gets an **Estimate** and creates an Exchange, giving a Recipient Address and optionally a Refund Address and email. crypto-swap asks **BitGo**, the custody vendor that holds the keys (ADR-0004), for a **Deposit Address** and shows it to the Guest. The Guest sends coins from their own wallet over a **blockchain network**: in v1 Bitcoin or Ethereum, the only values of the `Network` enums in exchange-service, custody-service and venue-service (BTC on Bitcoin; ETH, USDT and USDC on Ethereum). BitGo sees the transfer and calls crypto-swap's webhook. crypto-swap fetches the transfer from BitGo, then asks **Didit** to screen it. It sweeps the coins to **Binance**, the Venue (ADR-0001, ADR-0002), converts them with Venue Orders and has Binance withdraw the proceeds to the Recipient Address. Each change of Status can send an email through **Postmark** (ADR-0028). An **Operator** steps in when something needs a person: a compliance hold, a stopped Exchange, or a Write-off to approve.

A **Delegate** (ADR-0006) is decided but not built. It would use the same Guest API, with a Minimum Receive.

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
