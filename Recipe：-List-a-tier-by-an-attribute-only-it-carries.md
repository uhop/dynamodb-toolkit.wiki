# Recipe: List a tier by an attribute only it carries

> **The SQL-equivalent question this answers:** `SELECT * FROM tenants WHERE status = 'active'`, where only accounts have a `status`, though the same table also holds each account's API keys.
>
> **Pattern:** a GSI keyed on an attribute that one tier alone carries. The other tiers never enter it, so the index lists that tier with no marker attribute, no `prepare` hook, and no backfill script.

## How it works

DynamoDB writes an index entry only for items that carry the index key attributes. In AWS's words: _"If either key attribute is missing from an item, that item does not appear in the index."_ ([Take advantage of sparse indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-indexes-general-sparse-indexes.html)). AWS's own examples use the same mechanism: an `isOpen` attribute present only on orders that haven't shipped, an `Award` attribute present only on scores that won one.

When an attribute already belongs to one tier by the shape of your data, it marks that tier for free. Adding the GSI to an existing table needs no migration either: DynamoDB backfills a new index from every existing item, writing those that carry its key attributes, and doesn't charge for the base-table reads it makes to do so ([Adding a Global Secondary Index to an existing table](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.OnlineOps.html#GSI.OnlineOps.Creating)).

## The pattern

```js
import {Adapter} from 'dynamodb-toolkit';

const adapter = new Adapter({
  client: docClient,
  table: 'tenants',

  technicalPrefix: '_',
  keyFields: ['account', 'key'],
  structuralKey: '_sk',

  indices: {
    // Only account items carry `status`, so only accounts enter this index.
    // `sparse: true` drops a `status` of `undefined` or `null` on full writes,
    // so an account without one stays out instead of failing the write.
    'by-status': {type: 'gsi', pk: 'status', sk: 'createdAt', projection: 'all', sparse: true}
  }
});

await adapter.post({account: 'acme', status: 'active', createdAt: '2026-10-04T12:00:00Z'}); // indexed
await adapter.post({account: 'acme', key: 'k1', createdAt: '2026-10-04T12:05:00Z', lastUsed: 0}); // not indexed: no `status`
```

Both key attributes must be present for an item to enter the index. The key item above carries `createdAt` but not `status`, so it stays out.

## Query shape

```js
const active = await docClient.send(
  new QueryCommand({
    TableName: 'tenants',
    IndexName: 'by-status',
    KeyConditionExpression: '#s = :s',
    ExpressionAttributeNames: {'#s': 'status'},
    ExpressionAttributeValues: {':s': 'active'},
    ScanIndexForward: false // newest accounts first, by the `createdAt` sort key
  })
);
```

## Cost

Only writes to items that carry the index keys write the index. Every other tier's traffic costs the index nothing, however hot it runs: the API keys above can update `lastUsed` on every request without a single GSI write.

That is the difference from [List records of a tier](Recipe：-List-records-of-a-tier), which keys a GSI on `typeField`. There every record carries the attribute, so every write to any tier also writes the GSI, and under `projection: 'all'` a frequent patch on a busy tier pays for an index write each time. It also differs from [Per-tier sparse GSI markers](Recipe：-Per-tier-sparse-GSI-markers), where your `prepare` hook maintains a marker attribute and existing items need a backfill before the index lists them.

## Fails when

- **Another tier starts carrying the attribute.** The index's membership rests on a fact of your data shape that nothing declares: a later feature that writes `status` on key items puts the keys into the index. Test for it. Write one item of every tier, then read the index:

  ```js
  const {Items} = await docClient.send(new ScanCommand({TableName: 'tenants', IndexName: 'by-status'}));
  assert.ok(Items.every(item => item.key === undefined), 'only accounts are indexed');
  ```

- **Another tier stores the attribute with a different type.** An index key has one type. Once the index is active, DynamoDB rejects every write that violates its key schema, and during the backfill it leaves such items out (same AWS page, § Phases of index creation). A key item with a numeric `status` would start failing its writes.
- **A value is `null`.** DynamoDB rejects NULL as an index key. `sparse: true` covers full writes; it leaves patches alone, so take an item out of the index with a patch by removing the attribute (`{delete: ['status']}`), never by setting it to `null`.
- **One value dominates.** Every account with `status = 'active'` shares one GSI partition, under the same per-partition throughput limits that [List records of a tier](Recipe：-List-records-of-a-tier) describes.

## When this pattern fits

- An attribute that exactly one tier carries already exists, and its values partition the listing you need.
- Other tiers in the same table are write-heavy, so a GSI every record enters would pay for their writes.
- You want the listing without a hook to maintain or a backfill to run.

## When it doesn't fit

- No attribute belongs to that tier alone: add a marker ([Per-tier sparse GSI markers](Recipe：-Per-tier-sparse-GSI-markers)).
- You need every tier listable from one index: key it on `typeField` ([List records of a tier](Recipe：-List-records-of-a-tier)).
- The listing is always within one partition you already know: [an LSI is cheaper](Recipe：-List-records-of-a-tier-within-a-partition).

## Related

- [Adapter: Hooks](Adapter：-Hooks): what the built-in `prepare` does with `sparse: true`.
- [Concepts](Concepts): sparse indexes in general.
- [Key expression patterns](Key-expression-patterns): a sparse marker for a small hot subset (a review queue).
