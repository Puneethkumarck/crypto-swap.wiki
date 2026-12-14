# Level 1: system context

**Reader:** management and anyone new to the project. **Question:** who uses crypto-swap, and what does it depend on?

![crypto-swap system context in four layers: the Guest, the planned Delegate and the Operator; crypto-swap; the Guest's wallet and the vendors BitGo, Binance, Didit and Postmark; and the blockchain networks](img/ctx_l1_system_context.svg)

| Notation | Meaning |
|---|---|
| Numbered band | One layer. Read top to bottom: each layer uses the one below it |
| Box | An element: name, [type: technology], what it does |
| Box directly under another | The lower box is what the upper one uses |
| Dashed strip between layers | How the upper layer reaches the lower one; chips name the transport |
| Chips in a box | Parts, routes or topics the element holds |
| Dashed border | Outside the system |
| Colour | Blue: ours, applications. Purple: platform. Green: money movers. Amber: books and checks. Teal: front door. Grey: people and vendors |
| `planned` in the type line | Decided but not built in v1 (ADR-0006) |
| Guest wallet under the Guest | The Guest's own wallet, outside crypto-swap; crypto-swap never calls it |

| # | From → to | What it carries |
|---|---|---|
| 1 | Guest → crypto-swap | Pair, amount, Recipient and Refund Address, approvals |
| 2 | crypto-swap → Guest | Estimate, Deposit Address, Status |
| 3 | Delegate → crypto-swap | Same Guest API, with Minimum Receive (planned, ADR-0006) |
| 4 | Operator → crypto-swap | Review decisions, recoveries, write-off approvals |
| 5 | crypto-swap → Operator | Exchanges, Postings, compliance records |
| 6 | Guest wallet → Blockchain networks | Deposit coins |
| 7 | Blockchain networks → Guest wallet | Payout and refund coins |
| 8 | crypto-swap → BitGo | Address requests, transfer requests |
| 9 | BitGo → crypto-swap | Deposit Address, transfer webhooks and details |
| 10 | BitGo ↔ Blockchain networks | On-chain transfers |
| 11 | crypto-swap → Binance | Price requests, Venue Orders, withdrawals |
| 12 | Binance → crypto-swap | Prices, fills, credits, withdrawal status |
| 13 | Binance ↔ Blockchain networks | On-chain deposits and withdrawals |
| 14 | crypto-swap → Didit | Address or transfer to screen |
| 15 | Didit → crypto-swap | Risk result |
| 16 | crypto-swap → Postmark | Email notice |
| 17 | Postmark → Guest | Email |

## Narrative

A **Guest** opens the website, gets an **Estimate** and creates an Exchange, giving a Recipient Address and optionally a Refund Address and email. crypto-swap asks **BitGo**, the custody vendor that holds the keys (ADR-0004), for a **Deposit Address** and shows it to the Guest. The Guest sends coins from their own wallet over a **blockchain network**: in v1 Bitcoin or Ethereum, the only values of the `Network` enums in exchange-service, custody-service and venue-service (BTC on Bitcoin; ETH, USDT and USDC on Ethereum). BitGo sees the transfer and calls crypto-swap's webhook. crypto-swap fetches the transfer from BitGo, then asks **Didit** to screen it. It sweeps the coins to **Binance**, the Venue (ADR-0001, ADR-0002), converts them with Venue Orders and has Binance withdraw the proceeds to the Recipient Address. Each change of Status can send an email through **Postmark** (ADR-0028). An **Operator** steps in when something needs a person: a compliance hold, a stopped Exchange, or a Write-off to approve.

A **Delegate** (ADR-0006) is decided but not built. It would use the same Guest API, with a Minimum Receive.

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
