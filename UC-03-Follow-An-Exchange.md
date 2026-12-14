# UC-03 Follow an Exchange

**Goal:** let a Guest with no account see an Exchange's Status by its Exchange ID, and act on it only with the action secret from the private link.

| | |
|---|---|
| Primary actor | Guest |
| Secondary actors | Anyone the Guest shared the Exchange ID with (read only) |
| Trigger | The Guest opens the status page from the private link, the Tracker, a notice email or a pasted Exchange ID |
| Preconditions | The Exchange exists (UC-02). To act, the browser holds the action secret, or the Guest has an action token from an email that is under 7 days old. |
| Specs | [exchange-status-page](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/exchange-status-page/spec.md), [exchange-tracker](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/exchange-tracker/spec.md), [action-tokens](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/action-tokens/spec.md), [website](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/website/spec.md) |
| ADRs | [ADR-0009](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0009-exchange-id-to-view-action-secret-to-act.md), [ADR-0012](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0012-guest-and-webhook-access.md), [ADR-0023](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0023-website-and-guest-api-share-one-origin.md) |

## Sequence

The action shown is giving a Refund Address; approving or declining a new Estimate follows the same admission and is drawn in UC-06.

```mermaid
sequenceDiagram
  autonumber
  actor G as Guest
  participant TR as Tracker
  participant SP as Status Page
  participant GAPI as Guest API
  participant TOK as Action Tokens
  participant CAPI as Internal Custody API
  participant OAPI as Internal Compliance API
  participant OUT as Exchange Outbox
  participant WF as Exchange Workflow

  G->>TR: open /track, paste an Exchange ID or private link, or pick a kept Exchange
  TR->>TR: parseTrackerEntry, list Exchanges kept in this browser's localStorage
  TR-->>G: go to /exchanges/:exchangeId, with the secret fragment when the entry had one
  G->>SP: page opens
  SP->>SP: useActionSecret, fragment secret, else the kept secret, else none
  loop every 10 s while the Exchange can still change
    SP->>GAPI: GET /v1/guest/exchanges/:exchangeId [HTTPS]
    GAPI-->>SP: ExchangeResponse Status, delayed, deposit, payout or refund, approval, later deposits
    SP-->>G: the Status view, such as deposit instructions, confirmations or the payout hash
  end
  alt no action secret held
    SP-->>G: read-only page, an action asks for the private link
  else secret held and Refund Pending asks for a Refund Address
    G->>SP: enter a Refund Address
    SP->>GAPI: POST /v1/guest/exchanges/:exchangeId/refund-address Idempotency-Key, address, action secret [HTTPS]
    GAPI->>TOK: admits, the secret's hash against the Exchange's hash and tokens issued in the last 7 days
    alt not admitted
      GAPI-->>SP: 403 CSW-EXC-0030, nothing changes
    else admitted and an address is wanted
      GAPI->>CAPI: POST /internal/v1/address-validations Refund Address, send Asset [HTTP]
      GAPI->>OAPI: POST /internal/v1/screenings/recipient-address reference exchangeId:REFUND_ADDRESS:G-hash [HTTP]
      GAPI->>OUT: Refund Address saved, RefundAddressSignalEntry [outbox row, same MySQL transaction]
      GAPI-->>SP: 200 ExchangeResponse
      OUT-->>WF: signal refundAddressGiven [Temporal]
    end
  end
```

| Notation | Meaning |
|---|---|
| `->>` | Synchronous call: HTTP request or in-process call |
| `-->>` | Reply, or an asynchronous Temporal signal |
| `[HTTPS]` | From the browser through the ingress, on the same origin as the website (ADR-0023) |
| `[HTTP]` | exchange-service's Service Clients to an `/internal/v1/**` route |
| `[outbox row]` | Written with the change; the Exchange Outbox relays it to Temporal after commit |
| `G-hash` | `G` for a Guest-given address and the first 16 hex of SHA-256 of the key and address |
| `:exchangeId` | Path placeholder; Mermaid text cannot hold braces |

## Narrative

The Exchange ID opens a read-only status page (ADR-0009). It is a random UUID, so pages cannot be guessed (ADR-0012). The Tracker opens an Exchange from an ID, from a pasted private link, or from the list of Exchanges this browser created. The status page polls the Guest API every 10 s while the Exchange can still change and shows the Status by name, with what that Status needs: deposit instructions with the network, confirmations reached and needed, block explorer links, the payout or refund hash, or why a refund is pending. The action secret lives in the link's fragment or in local storage, never in server-rendered HTML. Every action sends it in the body. Action Tokens compare its hash with the Exchange's hash and with any action token from a notice email issued within `ACTION_TOKEN_LIFETIME` (7 days). An admitted Refund Address is validated by custody-service and screened by compliance-service before it is saved. The saved change and a signal entry are committed together; the Exchange Outbox then signals the Exchange Workflow.

## Alternate and error flows

- **Unknown Exchange ID.** The Guest API answers 404, and the page shows a not-found message.
- **Exchange ID only.** Anyone with the ID sees the same page, read only. An action needs the saved link or an emailed action token.
- **Wrong or expired credential.** 403 `CSW-EXC-0030`, nothing changes or is published. An action token older than 7 days admits nothing; the browser's own secret never expires.
- **Replayed action.** The same `Idempotency-Key` and address answer the saved result again.
- **No address wanted.** 409 when the Exchange is not waiting for one.
- **Refund Address refused.** Invalid: 400 with its code. Screening holds or refuses: 400 `CSW-EXC-0048`, shown beside the field.
- **Held Refund Address.** An address given after the move to the holding wallet started is held for an operator to release or refuse (ADR-0009, #135); the page says it is being checked.
- **Delayed.** An Exchange stopped for an operator reads `delayed` true; the page says it is taking longer than usual and, while Exchanging or Sending, that the funds are safe.
- **Verifying overlay.** While an extra deposit is open or a cooldown deposit is under review, the Status shown is Verifying whatever the Stage.

## Postconditions

- Reads change nothing.
- An admitted Refund Address is on the Exchange, and the Exchange Workflow has a `refundAddressGiven` signal to act on (UC-10).

## Observed in

- `website/src/tracker/ExchangeTracker.tsx`, `website/src/exchange/private-link.ts`, `website/src/exchange/exchange-store.ts`
- `website/src/exchange-status/ExchangeStatus.tsx`, `website/src/exchange-status/use-action-secret.ts`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/application/controller/guest/GuestExchangeController.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/domain/exchange/ExchangeQueryHandler.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/domain/exchange/RefundAddressService.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/domain/exchange/ActionCredentials.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/domain/exchange/model/core/ScreeningReferences.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/infrastructure/stream/ExchangeOutboxHandler.java`

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
