# P5 Notices

**Concern:** one email per notice kind per Exchange, while the Status topic is delivered at least once and Postmark is called before the notice is recorded.

**Initiators:** every Status change of an Exchange, written by P3's Activities and by P1's Guest and operator requests. **Depends on:** Postmark (ADR-0028).

## Level 2

```mermaid
flowchart LR
  classDef person fill:#e5e7eb,stroke:#374151
  classDef external fill:#d1d5db,stroke:#374151,stroke-dasharray:4
  classDef container fill:#bfdbfe,stroke:#1e3a8a
  classDef component fill:#ccfbf1,stroke:#115e59
  classDef store fill:#bbf7d0,stroke:#166534
  classDef infra fill:#fde68a,stroke:#92400e

  subgraph EXC["exchange-service [Container: Spring Boot]"]
    CHG["Status writers<br/>[Processing unit: Activities and HTTP requests]<br/>Exchange Aggregate"]:::component
    XREL["Exchange Outbox relay<br/>[Processing unit: Namastack poller, every 2 s]"]:::component
    NOT["Notifier<br/>[Processing unit: Kafka consumer group exchange-service-notifier]<br/>Postmark Adapter"]:::component
    DLC["Dead-letter consumer<br/>[Processing unit: Kafka consumer group exchange-service-dead-letters]"]:::component
    TEX[("exchange<br/>[Store: table]")]:::store
    TOUT[("exchange_outbox_record<br/>[Store: table]")]:::store
    TNO[("exchange_notice<br/>[Store: table, one per Exchange and kind]")]:::store
    TTOK[("exchange_action_token<br/>[Store: table]")]:::store
  end

  KST[("exchange-exchange-status-notifications<br/>[Topic]")]:::store
  KSTD[("exchange-exchange-status-notifications-dlq<br/>[Topic]")]:::store
  PM["Postmark<br/>[External system]"]:::external
  G(["Guest<br/>[Persona]"]):::person

  CHG -- "Stage and Status" --> TEX
  CHG -- "ExchangeStatusChangedEvent, same transaction" --> TOUT
  XREL -- "Poll NEW records" --> TOUT
  XREL -- "Key: Exchange ID [Kafka]" --> KST
  KST -- "One record per poll" --> NOT
  NOT -- "Read Exchange, check notice" --> TEX
  NOT -- "New action token" --> TTOK
  NOT -- "Email [HTTPS]" --> PM
  NOT -- "Record notice after send" --> TNO
  NOT -- "After 5 attempts [Kafka]" --> KSTD
  KSTD -- "Dead letter" --> DLC
  PM -- "Email with action link" --> G
```

| Shape / style | Meaning |
|---|---|
| Teal rectangle, `[Processing unit: ...]` | Something triggered on its own |
| Green cylinder | Data collection: `[Store: table]` or `[Topic]` |
| Dashed border | External system |
| Stadium | Persona |
| Edge label | The data element, and the transport when it leaves the container |

## Six questions

| Processing unit | Trigger | Can instances overlap? | Ordering or consistency needed | Partition key | Commit boundary | Retry without repeating the effect; shared state |
|---|---|---|---|---|---|---|
| Status writers | An Activity or an HTTP request that changes the Stage's Status | Yes, guarded by the row's version (P1, P3) | A Status change is published only if the change commits | Exchange ID | Stage change and `ExchangeStatusChangedEvent` in one transaction | See P1 and P3 |
| Exchange Outbox relay | Poll every 2 s | One instance per outbox partition | One Exchange's Status changes in order | Exchange ID | After the synchronous Kafka send | Retries for ever |
| Notifier | `exchange-exchange-status-notifications`, its own group `exchange-service-notifier` so its offsets are its own (`application.yml`) | One thread per instance; one instance per partition | One notice per Exchange and kind | Kafka key: Exchange ID | No single transaction: the handler reads the Exchange, saves an action token, calls Postmark, then records the notice (`ExchangeStatusChangedHandler.handle`). The offset commits after that | Checks `exchange_notice` first and skips a recorded kind; the insert is guarded too (`notices.record` returns false for another delivery's row). A crash or a failed insert after the Postmark call makes the redelivery send again. 5 attempts, waits 1, 3, 9, 27 s; each attempt calls Postmark at most once, 2 s connect and 5 s read, no redirects |
| Dead-letter consumer | `exchange-exchange-status-notifications-dlq` | One thread per instance | None | By key (`DlqPartitionFunction`) | After the log line | Log and count only; personal data is kept out of the dead-letter headers (learnings #41) |

## Narrative

The Status topic is exchange-service's own. The Notifier reads it on a consumer group of its own, so a later consumer of the topic, such as Delegate webhooks (ADR-0006), keeps separate offsets. Records are keyed by the Exchange ID, so one Exchange's Status changes reach the Notifier in order.

The Notifier decides from the Exchange as it is now, not from the event alone. It sends only for Awaiting Approval, Refund Pending with no Refund Address, and Finished, and only once per kind. The guard is the notice row, written after Postmark accepts the email. Postmark is called outside any transaction, as the standards require of a vendor call. The price is a narrow window: if the instance dies after the send and before the insert, the record is delivered again and the Guest gets the email twice. A token issued for the first email stays valid, so the second email works too.

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
