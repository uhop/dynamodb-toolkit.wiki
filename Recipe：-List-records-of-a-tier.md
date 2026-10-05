# Recipe: List records of a single tier

> **The SQL-equivalent question this answers:** `SELECT * FROM rentals WHERE tier = 'state'` (all state records) or `SELECT * FROM rentals WHERE tier = 'facility'` (all facility records). Works across partitions — not just "all facilities in TX".
>
> **Pattern:** sparse GSI on an auto-populated `typeField`. Each record carries a `kind` attribute matching its tier; a single GSI keyed on `kind` lets one Query return every record of a tier in one round-trip.

## Why you can't just Query the base table

DynamoDB's base-table Query takes a partition key. "All states" spans partitions — one state per partition, in a `state | facility | vehicle` hierarchy. A pure base-table Query can't express it. Three honest fallbacks:

1. **Scan + FilterExpression** — `Scan` the entire table, filter for `tier = 'state'`. Works, but costs O(table size) — wrong for anything beyond small tables.
2. **N Queries, one per partition** — works only when you know the state names up front. Still N round-trips.
3. **Secondary index keyed on tier** — materializes tier membership into an indexed attribute. One Query; O(tier size). **This recipe.**

## The pattern

Declare a single GSI keyed on a `typeField` the toolkit auto-populates on write:

```js
import {Adapter} from 'dynamodb-toolkit';

const adapter = new Adapter({
  client: docClient,
  table: 'rentals',

  technicalPrefix: '_',
  keyFields: ['state', 'facility', 'vehicle'],
  structuralKey: '_sk',

  // Three labels, paired 1:1 with keyFields.
  typeLabels: ['state', 'facility', 'vehicle'],

  // `typeField` — written on every full-write by the built-in prepare
  // step. Value = `typeOf(item)`: 'state' for a record with only `state`
  // set; 'facility' with `state + facility`; 'vehicle' at the leaf.
  typeField: 'kind',

  // Same name as typeField — so `typeOf` reads back what the built-in
  // wrote on the next Query / read.
  typeDiscriminator: 'kind',

  indices: {
    // Sparse GSI: every record carries `kind` (auto-populated) so every
    // record is in the index. Partition per tier (4 partitions total in
    // this example: state, facility, car, boat).
    'by-kind': {
      type: 'gsi',
      pk: 'kind',                          // string shorthand for {name, type: 'string'}
      sk: {name: '_sk', type: 'string'},   // structural key as secondary sort
      projection: 'all'
    }
  }
});
```

Leaf records that carry their own `kind` (e.g. `kind: 'car'` vs `kind: 'boat'`) override the depth-based label — so the GSI's partition set becomes `{state, facility, car, boat}`, not `{state, facility, vehicle}`.

## Query shape

```js
// All states (global, across every partition):
const states = await client.send(
  new QueryCommand({
    TableName: 'rentals',
    IndexName: 'by-kind',
    KeyConditionExpression: '#k = :k',
    ExpressionAttributeNames: {'#k': 'kind'},
    ExpressionAttributeValues: {':k': 'state'}
  })
);

// All cars across every facility:
const cars = await client.send(
  new QueryCommand({
    TableName: 'rentals',
    IndexName: 'by-kind',
    KeyConditionExpression: '#k = :k',
    ExpressionAttributeNames: {'#k': 'kind'},
    ExpressionAttributeValues: {':k': 'car'}
  })
);

// All facilities under a specific state — narrow via the structural-key sk:
const txFacilities = await client.send(
  new QueryCommand({
    TableName: 'rentals',
    IndexName: 'by-kind',
    KeyConditionExpression: '#k = :k AND begins_with(#sk, :prefix)',
    ExpressionAttributeNames: {'#k': 'kind', '#sk': '_sk'},
    ExpressionAttributeValues: {':k': 'facility', ':prefix': 'TX|'}
  })
);
```

The `sk` on `_sk` isn't strictly required — with the pk alone you get every record of that tier — but projecting the structural key into the sk lets you additionally narrow by subtree (`begins_with(_sk, 'TX|')` picks only TX facilities) with no extra round-trip.

## Cost — read it before you ship

Every base-table write fans out to the GSI. Every attribute (per `projection`) replicates. Pick the projection that balances read cost against storage:

| Projection    | Index storage cost                | Reads from the index                      | Follow-up            |
| ------------- | --------------------------------- | ----------------------------------------- | -------------------- |
| `'all'`       | ~1× base table (same bytes)       | Full item — no second hop                 | None                 |
| `'keys-only'` | Tiny — just primary + index keys  | Just the keys                             | BatchGetItem on base |
| `['col1', …]` | Intermediate — the listed columns | Caller picks which attributes materialize | Targeted second hop  |

Writes to the base table count _twice_ (base + GSI) for provisioned-capacity math; on-demand doesn't care.

**Hot-partition risk.** Every record of a tier shares the same GSI partition (`kind = 'state'` → one partition). For small tier cardinalities (~50 states) this is fine. For leaf tiers with millions of records (e.g. every car in a nationwide fleet), the per-partition throughput limit kicks in:

- **Reads:** 3000 RCU per partition (strongly consistent; ~6000 eventually consistent).
- **Writes:** 1000 WCU per partition.

When you're approaching those, shard the pk — `kind = 'car#A'`, `kind = 'car#B'`, … (see [Pattern-2 sharded markers](Recipe：-Per-tier-sparse-GSI-markers)) for the scatter-gather variant.

## When this pattern fits

- Tier cardinality is small to moderate (≤ low thousands per tier).
- You need cross-partition listing (otherwise use [an LSI](Recipe：-List-records-of-a-tier-within-a-partition)).
- Record count per tier stays under ~1000 WPS / 3000 RPS aggregate.
- You want ONE GSI covering every tier, not one per tier.

## When it doesn't fit

- Leaf-tier record counts push past the per-partition throughput ceiling → shard or go per-tier.
- You only need tier listings _within_ a partition (e.g. "all facilities in TX" but never "all facilities globally") → [an LSI is cheaper](Recipe：-List-records-of-a-tier-within-a-partition) (shares the base partition, no extra GSI cost).
- You need fine-grained tier scoping ("only cars whose status is 'available'") and tier + status have the same cardinality profile → consider a compound pk (`kind#status`) or a [per-tier marker GSI](Recipe：-Per-tier-sparse-GSI-markers).
- You list one tier only, other tiers are write-heavy, and that tier already carries an attribute the others lack → [key a GSI on that attribute](Recipe：-List-a-tier-by-an-attribute-only-it-carries), so the other tiers' writes never touch the index.

## Related

- [Adapter: Constructor options](Adapter：-Constructor-options) — `typeField`, `typeLabels`, `typeDiscriminator`, `indices` declarations.
- [Adapter: CRUD methods](Adapter：-CRUD-methods) — `typeOf` method for runtime classification.
- [examples/car-rental/](https://github.com/uhop/dynamodb-toolkit/tree/master/examples/car-rental) — runnable walkthrough including this pattern.
