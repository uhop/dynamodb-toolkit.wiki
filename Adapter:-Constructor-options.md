# Adapter: Constructor options

```ts
new Adapter<TItem, TKey = Partial<TItem>>(options: AdapterOptions<TItem, TKey>);
```

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `client` | `DynamoDBDocumentClient` | ✓ | Construct via `DynamoDBDocumentClient.from(...)`. |
| `table` | `string` | ✓ | Base table name. |
| `keyFields` | `string[]` | ✓ | Partition key first; optional sort key second. |
| `projectionFieldMap` | `Record<string, string>` | | Alias → real field for projections. Used by [[Expressions:-Projection-builder]]. |
| `searchable` | `Record<string, 1 \| true>` | | Fields to search via `searchablePrefix + field` lowercase mirrors. Used by [[Expressions:-Filter-builder]]. |
| `searchablePrefix` | `string` | | Default `'-search-'`. |
| `indirectIndices` | `Record<string, 1 \| true>` | | `{IndexName: 1}` — mark GSIs that project keys only. See [[Adapter:-Indirect-indices]]. |
| `hooks` | `AdapterHooks<TItem>` | | Per-instance hook overrides; merges over defaults. See [[Adapter:-Hooks]]. |

The constructor throws synchronously when `client`, `table`, or a non-empty `keyFields` is missing.

## Example with all options

```js
import {Adapter} from 'dynamodb-toolkit';

const adapter = new Adapter({
  client: docClient,
  table: 'planets',
  keyFields: ['name'],
  projectionFieldMap: {description: 'desc'},
  searchable: {name: 1, climate: 1, terrain: 1},
  searchablePrefix: '-s-',
  indirectIndices: {'climate-index': 1},
  hooks: {
    prepare(item, isPatch) {
      // add lowercase search mirrors
      const out = {...item};
      for (const k of Object.keys(this.searchable || {})) {
        if (k in item) out['-s-' + k] = String(item[k]).toLowerCase();
      }
      if (!isPatch) out['-t'] = 1;
      return out;
    },
    revive(rawItem) {
      // strip technical fields
      const out = {};
      for (const k of Object.keys(rawItem)) if (!k.startsWith('-')) out[k] = rawItem[k];
      return out;
    }
  }
});
```

## Dropped from v2

`specialTypes`, `converter`, `converterOptions`, the DocumentClient sniff (`isDocClient`) — all removed. v3 always speaks `DynamoDBDocumentClient`; Sets vs Lists are handled natively by `lib-dynamodb`'s marshalling. See [[Migration:-v2-to-v3]].
