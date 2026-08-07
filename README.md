# Stadium Concessions Express — DynamoDB Data Modeling Challenge

Submission for **Challenge 3: The Stadium Concessions Express**, part of the AWS
DynamoDB Data Modeling Challenge series on AWS Builder Center.

## The problem

Design a DynamoDB-powered order fulfillment system for stadium concessions that can:
- Handle up to 100,000 fans placing orders during a halftime surge (order volume
  spiking from near-zero to tens of thousands of writes per minute)
- Track order fulfillment status in real time
- Give concession stand operators a live view of unfulfilled orders, sorted so the
  longest-waiting fan is always served next
- Route each order to the concession stand closest to the fan's seat

## What's in this repo

| File | Contents |
|---|---|
| [`DESIGN.md`](./DESIGN.md) | Full design write-up: table/index design, key schema rationale, the access pattern matrix, and an explicit trade-offs section explaining *why* each design decision was made |
| [`concessions-model.json`](./concessions-model.json) | NoSQL Workbench data model export — table, GSIs, key schemas, and sample data items covering fans, stands, orders (in `PENDING`, `IN_PROGRESS`, and `FULFILLED` states), section-to-stand routing, and per-stand inventory |

## Design at a glance

A single DynamoDB table (`Concessions`) with three GSIs:

- **Base table**, keyed by a randomly-distributed order ID, so 100k simultaneous
  writes spread evenly across partitions instead of creating a hot spot.
- **GSI1** gives each concession stand a query for their own pending orders, sorted
  oldest-first (longest wait first), with VIP orders automatically prioritized.
- **GSI2** answers the venue-wide "all pending orders, oldest first" view using a
  sharded scatter-gather pattern, since DynamoDB doesn't support sorting across
  partitions natively.
- **GSI3** maps each seating section to its nearest concession stands, used to route
  new orders and to fail over to the next-closest stand if one is out of stock or
  overloaded.

Full reasoning, every access pattern, and the cost/consistency trade-offs behind each
choice are in [`DESIGN.md`](./DESIGN.md).

## What I learned

DynamoDB has no native way to sort items across partitions — a query only sorts within
a single partition key. Getting a "globally sorted, oldest-first" view of pending
orders across the whole venue meant deliberately sharding the data into a fixed number
of partitions and merging the (already sorted) results back together in the
application layer, rather than trying to force a single sort operation the database
was never designed to do.
