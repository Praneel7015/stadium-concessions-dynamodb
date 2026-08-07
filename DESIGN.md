# Stadium Concessions Express — DynamoDB Design

A DynamoDB-powered order fulfillment system for stadium concessions, built to absorb a
halftime surge of up to 100,000 fans ordering concurrently, while giving concession
stand operators a real-time, longest-wait-first view of their pending queue.

The full key schema, GSIs, and sample data (5+ items per table/index, spanning
`PENDING`, `IN_PROGRESS`, and `FULFILLED` order states across multiple stands) are in
`concessions-model.json`, importable directly into NoSQL Workbench.

---

## 1. Core Design Philosophy

Two conflicting access patterns drive this design:

1. **Write path (ingestion):** tens of thousands of new orders per minute, arriving in
   a burst. Writes must be spread evenly across partitions — no single "hot" partition
   key (like a stand ID) can receive a disproportionate share of writes.
2. **Read path (operations):** stand operators need pending orders **for their stand**,
   **sorted by wait time**, cheaply and continuously (polling every few seconds).

DynamoDB doesn't support ORDER BY across partitions, and a naive `PK = standId` design
for orders would create a hot partition per popular stand during the surge (e.g. every
fan near Stand #4 hits the same partition at once). So the two patterns are split:

- The **base table** is optimized for write distribution (keyed by order ID).
- **GSIs** re-project the same data into query shapes optimized for the operator
  dashboard (keyed by stand + status, sorted by time).

This is the standard "single-table, write-optimized-base / read-optimized-GSI" pattern.

---

## 2. Entities & Item Design (Single Table: `Concessions`)

| Entity | PK | SK | Notes |
|---|---|---|---|
| Fan profile | `FAN#<fanId>` | `PROFILE` | seat section/row, name, VIP tier |
| Stand profile | `STAND#<standId>` | `PROFILE` | location, sections served, capacity |
| Order | `ORDER#<orderId>` | `METADATA` | orderId = ULID (time-sortable but randomized prefix — avoids sequential hot partitions) |
| Stand → Section mapping | `STAND#<standId>` | `SECTION#<sectionId>#<rank>` | static reference data for proximity routing |
| Inventory | `STAND#<standId>` | `ITEM#<sku>` | current stock count per item, per stand |

**Order item attributes:**
```json
{
  "PK": "ORDER#01J9X7ZK3Q...",
  "SK": "METADATA",
  "fanId": "FAN#48213",
  "standId": "STAND#12",
  "seatSection": "112",
  "seatRow": "14",
  "items": [{"sku": "NACHOS", "qty": 2}],
  "status": "PENDING",
  "isVip": false,
  "orderTimestamp": 1754563200123,
  "GSI1PK": "STAND#12#STATUS#PENDING",
  "GSI1SK": "0#1754563200123"
}
```

Why `orderId` as the base table PK: with 100k fans ordering near-simultaneously, a
ULID/UUID-keyed PK scatters writes uniformly across DynamoDB's internal partitions,
letting adaptive capacity (or on-demand mode) absorb the burst without any single
partition throttling.

---

## 3. Querying Pending Orders Sorted by Wait Time (per stand)

**GSI1**
- `GSI1PK = STAND#<standId>#STATUS#PENDING`
- `GSI1SK = <tierPrefix>#<orderTimestamp>` (e.g. `0#1754563200123` for VIP, `1#...` for standard — see §6)

An operator's dashboard queries GSI1 with:
```
KeyConditionExpression: GSI1PK = "STAND#12#STATUS#PENDING"
ScanIndexForward: true   // ascending → oldest timestamp (longest wait) first
```

This gives O(log n) sorted retrieval scoped to one stand — no client-side sort needed.

**The key trick:** when an order is fulfilled, the app doesn't delete the GSI
attributes — it **overwrites `GSI1PK` to `STAND#12#STATUS#FULFILLED`**. This removes
the item from the "pending" query instantly (it's now under a different partition key
in the GSI) without needing a delete, and it's a single atomic `UpdateItem` call. This
is the standard DynamoDB pattern for status-driven sparse indexes — the GSI only ever
contains *currently relevant* items for a given key.

**Venue-wide pending dashboard (across all stands):** a single `STATUS#PENDING`
partition would be a hot-partition risk at 100k scale. Instead, shard it:

- `GSI2PK = STATUS#PENDING#<shard>` where `shard = hash(orderId) % 10`
- Query all 10 shard partitions in parallel, merge-sort the (already sorted) results
  client-side, take the top K. This is the standard **scatter-gather** pattern used to
  approximate global sort across partitions in DynamoDB.

---

## 4. Seat-to-Stand Proximity Routing

Stands don't move, so the section→stand mapping is static reference data, loaded once
and cached in the app layer (or looked up per order — cheap either way at this scale).

**GSI3** (or a plain query on the base table, since stand-section mappings live under
`STAND#<standId>` with `SK = SECTION#<sectionId>#<rank>`):

- `GSI3PK = SECTION#<sectionId>`
- `GSI3SK = PRIORITY#<rank>` (`01` = closest stand, `02` = next closest, etc.)

On order placement:
1. Look up the fan's seat section.
2. Query GSI3 for `SECTION#112`, sorted ascending by rank → ordered list of candidate
   stands, closest first.
3. Assign to rank `01` unless it's over capacity or out of stock (see §6), in which
   case fall through to `02`, `03`, ...

Distances/ranks are precomputed offline (once, from venue seating charts) rather than
computed live — this is fundamentally static data that doesn't need to be recalculated
per order.

---

## 5. Handling the Write Surge

- **Capacity mode:** On-Demand is the safer default given the 0 → tens-of-thousands/min
  spike is extreme and abrupt. If the halftime timing is known precisely in advance
  (it is — it's scheduled), **Provisioned + Auto Scaling with a pre-warm** (scale up
  capacity a few minutes before kickoff of halftime) is more cost-efficient and avoids
  any on-demand scaling lag.
- **Write distribution:** ULID-based order PKs (see §2) mean the burst is spread evenly
  across the keyspace — no artificial hot partition from a popular stand or item.
- **Buffering (optional but recommended at this scale):** front the write path with
  SQS or Kinesis, with a Lambda consumer batch-writing into DynamoDB. This smooths
  micro-bursts, decouples the fan-facing app from DynamoDB throttling, and gives a
  retry/backoff point if DynamoDB briefly throttles under extreme load.

---

## 6. Stretch Goals

### a) Per-stand queue sorted by order time, with load balancing
Already covered by GSI1 (§3). For load balancing: when a query against GSI1 for a
stand's `PENDING` partition returns more than N items (or the operator's average
fulfillment rate implies wait time > threshold), new incoming orders skip that stand
in the §4 candidate list and fall to the next-closest stand with capacity.

### b) VIP queue
Encode tier directly into the GSI1 sort key: `GSI1SK = "0#<timestamp>"` for VIP,
`"1#<timestamp>"` for standard. Because DynamoDB sorts lexicographically, all VIP
orders always sort ahead of standard orders within the same stand partition,
regardless of raw wait time — giving VIP fans queue priority while standard orders
still sort correctly (oldest-first) among themselves. If strict fairness *within* VIP
vs standard (not simple insertion-precedence) is wanted instead, use a separate GSI
partitioned by tier: `GSI4PK = STAND#<id>#TIER#VIP`.

### c) Inventory-aware routing
`STAND#<standId>` / `ITEM#<sku>` items hold a `stockCount`. Order assignment uses a
conditional `UpdateItem`:
```
UpdateExpression: SET stockCount = stockCount - :qty
ConditionExpression: stockCount >= :qty
```
If this throws `ConditionalCheckFailedException` (out of stock), the app falls through
to the next-ranked stand from the §4 candidate list and retries the conditional write
there. This atomically prevents overselling without needing a separate lock — the
condition check and decrement happen in one request.

### d) Post-game analytics
Enable **DynamoDB Streams** on the base table → Lambda → Kinesis Firehose → S3,
queryable via Athena/QuickSight for full historical sales reporting. For near-real-time
per-stand/per-product totals during the event itself, maintain a lightweight running
aggregate via atomic counters:
- `PK = STAND#<standId>#DATE#<date>`, `SK = PRODUCT#<sku>`, `ADD unitsSold :qty` on
  every fulfilled order — cheap, real-time, and avoids needing to scan/stream for
  live dashboards, while Streams still captures the full record for offline analytics.

---

## 7. Summary of Keys

| Table/Index | PK | SK | Purpose |
|---|---|---|---|
| Base | `ORDER#<orderId>` | `METADATA` | write-optimized ingestion |
| Base | `FAN#<fanId>` | `PROFILE` | fan lookup |
| Base | `STAND#<standId>` | `PROFILE` / `SECTION#<id>#<rank>` / `ITEM#<sku>` | stand data, routing, inventory |
| GSI1 | `STAND#<id>#STATUS#<status>` | `<tier>#<timestamp>` | per-stand pending queue, wait-sorted, VIP-aware |
| GSI2 | `STATUS#PENDING#<shard 0-9>` | `<timestamp>` | venue-wide dashboard (scatter-gather) |
| GSI3 | `SECTION#<sectionId>` | `PRIORITY#<rank>` | seat-to-stand proximity routing |

`entityType` is stored on every item (`FAN`, `STAND`, `ROUTING`, `INVENTORY`, `ORDER`)
purely as a debugging/filter convenience — it is never used as a key condition, since
filtering post-query on a non-key attribute would require reading more capacity than
needed. All key decisions above are made through PK/SK design, not filter expressions.

---

## 8. Access Pattern Matrix

| # | Access Pattern | Table/Index | Key Condition | Filter Expression | Notes |
|---|---|---|---|---|---|
| 1 | Place a new order | Base table `PutItem` | `PK = ORDER#<orderId>` | — | ULID `orderId` distributes writes evenly; no hot partition even at 100k concurrent writes |
| 2 | Get a fan's profile / seat location | Base table `GetItem` | `PK = FAN#<fanId>, SK = PROFILE` | — | Single-item strongly-consistent read if needed (e.g. fraud/support lookups); otherwise eventually consistent |
| 3 | Get a single order's current status | Base table `GetItem` | `PK = ORDER#<orderId>, SK = METADATA` | — | O(1) lookup for a fan checking their own order |
| 4 | Stand operator: pending orders, oldest (longest wait) first | GSI1 `Query` | `GSI1PK = STAND#<id>#STATUS#PENDING` | — | `ScanIndexForward: true`; VIP prefix (`0#`/`1#`) in `GSI1SK` naturally sorts VIP orders first without a separate query |
| 5 | Stand operator: in-progress orders for their stand | GSI1 `Query` | `GSI1PK = STAND#<id>#STATUS#IN_PROGRESS` | — | Same index, different partition value — status is encoded in the key, not filtered post-read |
| 6 | Venue-wide dashboard: all pending orders, wait-sorted | GSI2 `Query` × 10 (scatter-gather) | `GSI2PK = STATUS#PENDING#<shard>` for shard in 0-9 | — | DynamoDB has no native global sort across partitions; results from each shard arrive pre-sorted by `GSI2SK`, application merge-sorts the 10 already-sorted lists (O(n log k)) rather than sorting from scratch |
| 7 | Find candidate stands for a fan's seat section, closest first | GSI3 `Query` | `GSI3PK = SECTION#<sectionId>` | — | `ScanIndexForward: true` on `PRIORITY#<rank>`; static reference data, cacheable in-app |
| 8 | Check/decrement stand inventory atomically on order assignment | Base table `UpdateItem` | `PK = STAND#<id>, SK = ITEM#<sku>` | `ConditionExpression: stockCount >= :qty` | Conditional write — fails cleanly with `ConditionalCheckFailedException` if out of stock, triggering fallback to next-ranked stand from pattern 7 |
| 9 | Mark an order fulfilled | Base table `UpdateItem` | `PK = ORDER#<id>, SK = METADATA` | — | Also rewrites `GSI1PK`/`GSI2PK` to the `FULFILLED` value in the same call, atomically removing it from all pending-queue queries |
| 10 | Post-game per-stand, per-product sales total | Base table `UpdateItem` (running counter) + Streams → S3/Athena (historical) | `PK = STAND#<id>#DATE#<date>, SK = PRODUCT#<sku>` | — | `ADD unitsSold :qty` on every fulfillment for live totals; DynamoDB Streams capture full history for offline analytics, avoiding any table Scan |

No access pattern in this design requires a `Scan`. The only pattern that cannot be
served by a single `Query` is #6 (venue-wide sort), which is an inherent DynamoDB
limitation — addressed via the documented scatter-gather trade-off, not a Scan.

---

## 9. Trade-offs & Design Rationale

- **Why ULID order IDs instead of `standId` as the order PK:** keying orders by stand
  would make each popular stand's partition a write hot spot during the surge — up to
  3,000 WCU / 1,000 write-per-second per-partition limits could be hit by a single busy
  stand. ULID keys scatter writes uniformly across the keyspace. The trade-off: we lose
  the ability to `Query` a stand's orders directly on the base table and must rely on
  GSI1 for that — an acceptable cost since GSI1 is exactly the shape operators need.

- **Why the status is encoded in `GSI1PK`/`GSI2PK` rather than filtered:** a
  `FilterExpression` on `status` would still consume read capacity for every fulfilled
  order scanned past, even though it's excluded from results. Encoding status into the
  partition key means fulfilled orders simply aren't present in the pending partition
  at all — filtering happens for free at the index level, not the application level.

- **Why GSI2 is sharded (0–9) instead of one `STATUS#PENDING` partition:** a single
  partition for venue-wide "all pending orders" would concentrate all 100k fans' writes
  (indirectly, via the GSI) onto one partition, hitting the same 1,000 WPS ceiling this
  design otherwise avoids. Sharding trades a simple single-query read for a
  scatter-gather across 10 queries + an application-side merge — more complexity, but
  it's the only way to get an approximately globally-sorted view without a hot
  partition. If the venue-wide dashboard turned out to be a rare, low-frequency query
  (e.g. only refreshed every 30s by a handful of admin screens, not per-fan), a larger
  shard count or an OpenSearch sink off DynamoDB Streams would be worth considering
  instead, trading eventual consistency for true global sort.

- **Why proximity routing is static reference data via GSI3, not computed live:**
  seat-to-stand geography doesn't change during an event, so recomputing distance per
  order would be wasted work. The trade-off is a one-time offline setup cost (mapping
  every section to its ranked stand list) in exchange for O(1) query-time routing
  lookups at order volume.

- **Why conditional writes for inventory instead of a lock/queue:** a distributed lock
  would add latency and a new failure mode under 100k concurrent orders. A conditional
  `UpdateItem` is a single round-trip, and DynamoDB guarantees the condition check and
  the decrement are atomic — no race window exists between checking stock and
  reserving it, even under massive concurrency.

- **Consistency choices:** all operator dashboard queries (patterns 4–7) use
  **eventually consistent reads** — the default and half the cost of strongly
  consistent reads — since a queue display being a few hundred milliseconds stale is
  operationally irrelevant. Strongly consistent reads are reserved for pattern 2/3 only
  where a fan or support agent needs an authoritative single-item answer.

- **GSI projections are scoped, not `ALL`:** each GSI in §7 projects only the
  attributes that pattern actually needs (e.g. GSI3 doesn't project order `items` or
  `stockCount`, since routing lookups never need them). This keeps GSI storage and
  write costs down — every base-table write only propagates the attributes each index
  actually uses, rather than duplicating the entire item three times over.

- **Capacity mode trade-off:** On-Demand avoids any risk of throttling during an
  unpredictable-magnitude surge, at a higher per-request cost than Provisioned.
  Given halftime timing is *known* in advance, Provisioned + Auto Scaling with a
  pre-warm a few minutes before kickoff is the lower-cost choice for a recurring event
  series — On-Demand is the safer one-off/first-event choice until real traffic
  patterns are observed.

- **What would change at greater scale:** if daily order volume outgrew what a single
  table's aggregate throughput could serve even with sharding, the next step would be
  moving the GSI2 venue-wide view off DynamoDB entirely — a Streams-fed OpenSearch
  index handles arbitrary sort/facet queries far more naturally than scatter-gather
  ever will, and it's the natural evolution path already implied by this design's
  Streams usage in pattern 10.
