# Domain Model

The entities below drive both the database design and the Django models.

## Entities

### User

The account behind every authenticated action. Authentication uses the Django user model extended with a role.

| Field | Type | Notes |
|---|---|---|
| email | text | Unique; used as the login identifier |
| password | text | Stored as a salted one-way hash (DBR11) |
| role | enum | `ADMIN`, `COMPANY`, `HOLDER` |
| is_active | boolean | |
| date_joined | timestamp | |

A buyer verifying a product is not a User. Verification is anonymous by design.

### Company

One record per company that has applied, whatever the outcome.

| Field | Type | Notes |
|---|---|---|
| owner | FK → User | The account that submitted the application |
| legal_name | text | |
| company_type | enum | `COMMERCIAL`, `ARTISAN` |
| verification_track | enum | `CHAMBER_OF_COMMERCE`, `OFFICIAL_REGISTRY`, `ARTISAN_REVIEW` |
| status | enum | `PENDING`, `APPROVED`, `REJECTED`, `SUSPENDED` |
| description | text | |
| location | text | |
| website | url | Optional |
| logo | image | Optional |
| registry_code | text | Required when `company_type` is `COMMERCIAL` (FR08) |
| status_reason | text | Required whenever status becomes `REJECTED` or `SUSPENDED` (DBR12) |
| submitted_at | timestamp | |
| status_changed_at | timestamp | |

Constraint: a commercial company uses `CHAMBER_OF_COMMERCE` or `OFFICIAL_REGISTRY`; an artisan company uses `ARTISAN_REVIEW`.

### Product

One record per physical unit, not per product line. This is the point on which the product's value rests: a code that covered a whole batch would legitimise every copy of it.

| Field | Type | Notes |
|---|---|---|
| company | FK → Company | Must exist (DBR04) |
| passport_code | text | Unique and indexed (DBR03, DBR10); generated so it cannot be derived from another code (FR21) |
| product_type | enum | `COMMERCIAL_ORIGINAL`, `ARTISAN`; must match the company type (FR23) |
| status | enum | `ACTIVE`, `REVOKED` |
| name | text | |
| description | text | |
| category | text | |
| origin | text | Place of manufacture |
| image | image | Optional |
| integrity_hash | text | Hash over the identifying fields, so later tampering is detectable |
| revocation_reason | text | Required when status becomes `REVOKED` (DBR12) |
| registered_at | timestamp | |
| updated_at | timestamp | |

### CustodyTransfer

An append-only chain. Once accepted, a row is never edited (DBR06).

| Field | Type | Notes |
|---|---|---|
| product | FK → Product | |
| from_holder | FK → User | The holder at the time of the transfer |
| to_holder | FK → User | |
| state | enum | `INITIATED`, `ACCEPTED`, `DECLINED` |
| note | text | Optional |
| created_at | timestamp | |
| resolved_at | timestamp | Set when accepted or declined |

The current holder of a product is the `to_holder` of its most recent accepted transfer, or the owner of the registering company when no transfer has been accepted.

### ScanEvent

Written on every verification. Feeds the analytics (FR46 – FR49) and holds no personal data.

| Field | Type | Notes |
|---|---|---|
| product | FK → Product | |
| scanned_at | timestamp | |
| region | text | Coarse geographic region, not a precise position |
| device_category | enum | `MOBILE`, `TABLET`, `DESKTOP`, `UNKNOWN` |
| verdict | enum | `GENUINE`, `REVOKED`, `NOT_FOUND` |

### AuditEntry

Append-only. Written on every status change of a company or a product (FR43, FR45).

| Field | Type | Notes |
|---|---|---|
| actor | FK → User | |
| action | text | For example `COMPANY_APPROVED`, `PRODUCT_REVOKED` |
| target_type | text | |
| target_id | integer | |
| reason | text | |
| created_at | timestamp | |

## Relationships

```
User 1 ──── 0..1 Company
Company 1 ──── * Product
Product 1 ──── * CustodyTransfer
Product 1 ──── * ScanEvent
User 1 ──── * CustodyTransfer   (as from_holder and as to_holder)
User 1 ──── * AuditEntry        (as actor)
```

## State machines

### Company

```
          submit
            │
            ▼
       ┌─────────┐  approve   ┌──────────┐  suspend   ┌───────────┐
       │ PENDING │───────────►│ APPROVED │───────────►│ SUSPENDED │
       └─────────┘            └──────────┘◄───────────└───────────┘
            │                              reactivate
            │ reject
            ▼
       ┌──────────┐
       │ REJECTED │──── edit and resubmit ────► PENDING
       └──────────┘
```

`PENDING` and `REJECTED` are editable by the owner; `APPROVED` and `SUSPENDED` are not (FR10, FR11).

### Product

```
   register              revoke
      │                    │
      ▼                    ▼
  ┌────────┐          ┌─────────┐
  │ ACTIVE │─────────►│ REVOKED │
  └────────┘          └─────────┘
```

Revocation is final. A revoked product accepts no custody transfer (FR39).

### Custody transfer

```
                accept
              ┌────────► ACCEPTED   (appended to the chain, never edited)
  INITIATED ──┤
              └────────► DECLINED
                decline
```

## Design notes

**Why the passport code is not sequential.** A sequential or otherwise derivable code would let anyone holding one genuine code produce codes that look valid, which defeats the purpose. The code is generated from a cryptographically secure random source and is long enough that guessing is impractical. Rate limiting on the verification endpoint (FR34) closes the remaining avenue of probing the code space in bulk.

**Why an unmatched code returns a uniform message.** Distinguishing "this code does not exist" from "this code exists but belongs to another company" would leak information about which codes are live. Every unmatched code gets the same answer (FR31).

**Why the chain is append-only.** The value of a custody record is that it cannot be rewritten after the fact. Corrections are made by appending a new transfer, never by editing an old one. The same reasoning governs the audit log.

**What replaces the blockchain.** The prototype this project builds on stored passport hashes on a public chain. Here the same guarantee is met inside the application: the identifying fields of a product are hashed at registration, custody and audit records are append-only, and every negative decision carries a stored reason. The property that matters is that history cannot be silently rewritten, and that can be enforced without the operational cost of a testnet.
