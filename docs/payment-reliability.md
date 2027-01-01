# Order and payment reliability

The API separates order state from payment state. A customer can switch to cash while an online attempt is pending, so delivery and payment events can arrive in different orders.

```mermaid
flowchart LR
    Client[Customer and staff web apps] --> API[NestJS API]
    API --> Orders[Order transitions]
    API --> Payments[Payment reconciliation]
    Gateway[Razorpay] -->|Signed events| Payments
    Payments -->|Commit with order updates| Orders
    Orders -->|Row lock and history| DB[(PostgreSQL)]
    Payments -->|Payment and event records| DB
    Orders -->|After commit| Events[Status event listeners]
    Events --> Notify[Notifications and dispatch]
    API --> Queue[Redis and BullMQ]
    API --> Storage[Private document storage]
```

## Capture handling in the proposed webhook fix

```mermaid
flowchart TD
    C[Verified capture event] --> D{Already captured?}
    D -->|Yes| A[Acknowledge duplicate]
    D -->|No| E{Order already advanced on cash?}
    E -->|Yes| R[Record for manual refund review]
    E -->|No| T[Begin database transaction]
    T --> W[Update payment and order]
    W --> L[Lock order and validate transitions]
    L -->|Valid| P[Paid then packing]
    P --> H[Write history and payment log]
    H --> M[Commit and emit status event]
    L -->|Invalid| B[Roll back]
    W -->|Database error| B
    B --> F{Same capture committed concurrently?}
    F -->|Yes| A
    F -->|No| G[Return error for retry]
```

Rollback protects local state. A gateway capture can still require reconciliation. The diagram describes the normal path and known failure branches. It makes no guarantee of exactly-once delivery.
