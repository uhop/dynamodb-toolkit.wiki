# Expressions: Filter builder

Two helpers for building `FilterExpression`:

- `buildFilter(searchable, query, options?, params?)` — substring filter over `-search-<field>` mirror columns.
- `buildFilterByExample(example, params?)` — equality filter from a partial object.

Both pure functions. Mutate-and-return a `params` object.

## `buildFilter`

```js
import {buildFilter} from 'dynamodb-toolkit/expressions';

const params = buildFilter(
  {name: 1, climate: 1, terrain: 1},   // searchable fields
  'tooine',                            // query
  {prefix: '-search-', caseSensitive: false},
  {/* existing params */}
);
// FilterExpression: "contains(#sr0, :flt0) OR contains(#sr1, :flt0) OR contains(#sr2, :flt0)"
// EAN: {#sr0: '-search-name', #sr1: '-search-climate', #sr2: '-search-terrain'}
// EAV: {:flt0: 'tooine'}
```

The pattern: write `-search-<field>` mirror columns containing lowercase versions of your searchable fields. The `prepare` hook on the Adapter typically does this:

```js
hooks: {
  prepare(item) {
    const out = {...item};
    for (const k of Object.keys(this.searchable || {})) {
      if (k in item) out['-search-' + k] = String(item[k]).toLowerCase();
    }
    return out;
  }
}
```

Then `buildFilter` matches case-insensitively without scanning the original fields.

### Options

```ts
interface FilterOptions {
  fields?: string | string[] | null;  // restrict search to a subset of searchable
  prefix?: string;                    // mirror column prefix; default '-search-'
  caseSensitive?: boolean;            // default false (toLowerCase the query)
}
```

`fields` lets the caller restrict which searchable columns are scanned per request — useful when the user has narrowed the projection to a subset.

## `buildFilterByExample`

Builds an equality `FilterExpression` from a partial object:

```js
import {buildFilterByExample} from 'dynamodb-toolkit/expressions';

const params = buildFilterByExample({climate: 'frozen', gravity: '1 standard'});
// FilterExpression: "#fbe0 = :fbe0 AND #fbe1 = :fbe1"
// EAN/EAV: filled with key/value pairs
```

Used by the REST handler's `?filter=...` over an example object when callers want exact-match semantics rather than substring search.

## Combining with KeyCondition

`FilterExpression` runs **after** DynamoDB has matched against `KeyConditionExpression` and **before** items are returned to the SDK. It does not reduce the read units consumed — DynamoDB still reads everything the key condition selects, then drops items the filter rejects.

For high-throughput access patterns prefer narrow `KeyConditionExpression` over broad scans + filters.
