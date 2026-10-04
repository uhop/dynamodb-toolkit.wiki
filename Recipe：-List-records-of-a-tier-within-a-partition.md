# Recipe: List records of a single tier within a partition

> **The SQL-equivalent question this answers:** `SELECT * FROM rentals WHERE state = 'TX' AND tier = 'facility'` — every facility under TX, but no vehicles, no state row. Works within the partition you already know (unlike [Pattern 1](Recipe：-List-records-of-a-tier), which spans every partition).
>
> **Pattern:** sparse LSI on a per-tier marker attribute that's present only on records of that tier. Shares the base partition (no GSI cost); only the tier's records are indexed (sparse).

## Why an LSI and not a GSI

LSIs share the base table's partition key. That's the whole point: when you already know the partition (you're listing _within_ TX, not _across every state_), an LSI is free-ish — just another sort key on the same partition. No cross-partition replication, no GSI storage cost, no extra write capacity.

GSIs (like [Pattern 1](Recipe：-List-records-of-a-tier)) are right when the question spans partitions. LSIs are right when it doesn't.

## The pattern

Add a per-tier marker attribute that's present _only on records of that tier_:

- `_facilityMarker: 'Y'` on facility records only.
- State records and vehicle records don't carry the attribute.

Then declare an LSI keyed on `(state, _facilityMarker)`:

```js
import {Adapter} from 'dynamodb-toolkit';

const adapter = new Adapter({
  client: docClient,
  table: 'rentals',

  technicalPrefix: '_',
  keyFields: ['state', 'facility', 'vehicle'],
  structuralKey: '_sk',
  typeLabels: ['state', 'facility', 'vehicle'],
  typeField: 'kind',
  typeDiscriminator: 'kind',

  indices: {
    // Sparse LSI: only records that carry `_facilityMarker` show up.
    // Shares the base pk (state); scoped to "facilities under this state".
    'facilities-in-state': {
      type: 'lsi',
      sk: '_facilityMarker',                     // string shorthand
      projection: 'keys-only'                    // cheap; second-hop BatchGet hydrates
    }
  },

  hooks: {
    prepare: (item, isPatch) => {
      if (isPatch) return item;
      // Stamp the marker on facility-tier records (state + facility defined,
      // vehicle absent).
      if (item.state !== undefined && item.facility !== undefined && item.vehicle === undefined) {
        return {...item, _facilityMarker: 'Y'};
      }
      return item;
    }
  }
});
```

The LSI has exactly one attribute `_facilityMarker`, and only facility records carry it — so the index is sparse. State records and vehicles are excluded from the index by their absence.

## Query shape

```js
// All facilities in TX — one Query, base-partition scoped:
const facilities = await client.send(
  new QueryCommand({
    TableName: 'rentals',
    IndexName: 'facilities-in-state',
    KeyConditionExpression: '#pk = :pk',
    ExpressionAttributeNames: {'#pk': 'state'},
    ExpressionAttributeValues: {':pk': 'TX'}
  })
);

// If `projection: 'keys-only'`, follow up with BatchGetItem on the base
// table to hydrate full items:
const keys = facilities.Items.map(i => ({state: i.state, facility: i.facility, vehicle: i.vehicle}));
const full = await adapter.getByKeys(keys);
```

The second hop is why `'keys-only'` is usually the right projection here: index storage stays tiny (just key attributes), and the full item read only pays for the rows you actually want.

## Cost — read it before you ship

LSIs are "free-ish" but not actually free:

- **Storage** — LSI entries live next to their base partition. Per-record overhead is small (key attributes only for `'keys-only'`), but it's still there. At `'all'` projection the LSI effectively duplicates the partition.
- **Writes** — every write that touches the indexed sk (or the marker attribute in a sparse LSI) updates the LSI entry. `'keys-only'` minimises the write amplification.
- **10 GB partition limit** — DynamoDB caps a single base partition + all its LSIs at 10 GB. If your hottest state grows past that, LSIs stop working. Size your partitions.

**No hot-partition risk at the LSI level** — the LSI only exists within the base partition; its throughput is the base partition's. If the base partition is fine, the LSI is fine.

## When this pattern fits

- The question is always scoped to a partition value you already know ("facilities in TX", not "facilities globally").
- You can live with a `'keys-only'` + BatchGet follow-up for full items (or the partition is small enough that `'all'` projection's storage cost is acceptable).
- Total partition size stays well under 10 GB.
- You control writes enough to stamp the marker in `prepare` (or can use `typeField` auto-populate — see [Pattern 1 variant](#typefield-variant-below)).

## When it doesn't fit

- Cross-partition listing ("all facilities across every state") → use [Pattern 1 (GSI on typeField)](Recipe：-List-records-of-a-tier) or [Pattern 2 (per-tier GSI marker)](Recipe：-Per-tier-sparse-GSI-markers).
- LSI can't be added after table creation — LSIs are immutable on existing tables. If you didn't declare it at CreateTable, you can't retrofit without creating a new table + migrating.

## `typeField` variant

If you've already declared `typeField: 'kind'` (Pattern 1 style), you can skip the custom `prepare` hook and let the built-in auto-populate write `kind` on every record, then gate the LSI on `kind`:

```js
// Instead of a bespoke _facilityMarker, reuse the auto-populated typeField.
// The LSI is no longer sparse — every record has `kind` — so it's larger,
// but you get ONE hook instead of a custom marker per tier.
indices: {
  'within-partition-by-kind': {
    type: 'lsi',
    sk: 'kind',
    projection: 'keys-only'
  }
}

// Query "facilities in TX" requires filtering on kind via the sort-key
// condition:
new QueryCommand({
  TableName: 'rentals',
  IndexName: 'within-partition-by-kind',
  KeyConditionExpression: '#pk = :pk AND #sk = :sk',
  ExpressionAttributeNames: {'#pk': 'state', '#sk': 'kind'},
  ExpressionAttributeValues: {':pk': 'TX', ':sk': 'facility'}
});
```

This trades index density (everyone is in it) for hook simplicity (no custom marker stamping). Pick based on which axis matters more for your write rate.

## Related

- [Pattern 1 — cross-partition tier listing via GSI on typeField](Recipe：-List-records-of-a-tier).
- [Adapter: Constructor options](Adapter：-Constructor-options) — `indices` declaration shape.
- [Adapter: Indirect indices](Adapter：-Indirect-indices) — for the `'keys-only'` + BatchGet follow-up pattern, generalised.
- [AWS docs: Local secondary indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/LSI.html).
