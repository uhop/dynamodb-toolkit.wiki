# Recipe: Find a row by an alternate key

> **The SQL-equivalent question this answers:** `SELECT * FROM users WHERE email = 'ann@example.com'` on a table keyed by `id`, where `email` is `UNIQUE`.
>
> **Pattern:** a GSI on the alternate field read with `adapter.getByIndex`, when a moment of lag and an unenforced uniqueness are acceptable; a uniqueness record written in the same transaction as the row, when the field must be unique.

## What DynamoDB gives you

- A table has one primary key, and `GetItem` reads by it alone.
- A GSI keys the table on another field, but DynamoDB doesn't enforce uniqueness on an index key: two rows with the same email both land in the index.
- A GSI is updated asynchronously, so a read through it is eventually consistent. A row written a moment ago can be missing, and a row whose email just changed can still show under the old one.

The toolkit doesn't hide either fact. Pick the pattern by whether the field must be unique.

## Pattern 1: a GSI and `getByIndex`

```js
import {Adapter} from 'dynamodb-toolkit';

const users = new Adapter({
  client: docClient,
  table: 'users',
  keyFields: ['id'],
  indices: {
    'by-email': {type: 'gsi', pk: 'email', projection: 'keys-only', indirect: true}
  }
});

const user = await users.getByIndex('by-email', {email: 'ann@example.com'});
// → the row, or undefined
```

[`getByIndex`](Adapter：-CRUD-methods#getbyindexindexname-key-fields-options) runs a `Query` on the index with `Limit: 2`:

- **No match:** `undefined`.
- **One match:** for a keys-only (indirect) index, a `GetItem` on the base table returns the whole row; for a fully projected index, the `Query` row is the answer.
- **Two matches:** `IndexKeyNotUnique`. A `findOne` with two answers is a data problem for the caller to resolve; `getListByParams` reads them all.

Cost per lookup: one `Query`, plus one `GetItem` when the index is indirect.

Use it when the field is unique by convention and a moment of lag is acceptable: a page by its slug, an order by the ID a payment provider already keeps unique.

## Pattern 2: a uniqueness record

When the field must be unique, store the value as a row of its own, keyed by the value. DynamoDB keeps a primary key unique, so `attribute_not_exists` on that row refuses a duplicate, and a `GetItem` on it can be strongly consistent.

The [`checkConsistency`](Adapter：-Transaction-auto-upgrade) hook adds the claim to the write that creates the user, so both rows land or neither does:

```js
const users = new Adapter({
  client: docClient,
  table: 'users',
  keyFields: ['id'],
  hooks: {
    checkConsistency: async batch => {
      const user = batch.action === 'put' ? batch.params.Item : null;
      if (!user?.email) return null;
      return [
        {
          action: 'put',
          params: {
            TableName: 'users',
            Item: {id: 'EMAIL#' + user.email, owner: user.id},
            ConditionExpression: 'attribute_not_exists(id) OR #owner = :id',
            ExpressionAttributeNames: {'#owner': 'owner'},
            ExpressionAttributeValues: {':id': user.id}
          }
        }
      ];
    }
  }
});

await users.post({id: 'u1', email: 'ann@example.com'});
await users.post({id: 'u2', email: 'ann@example.com'}); // throws TransactionCanceledException; nothing written

const claim = await users.getByKey({id: 'EMAIL#ann@example.com'}, null, {consistent: true});
const user = claim && (await users.getByKey({id: claim.owner}, null, {consistent: true}));
```

The `OR #owner = :id` lets a user rewrite its own row without tripping on its own claim. Two things the hook can't do for you:

- **Changing the email.** The hook sees only the new row, so it can't release the old claim. Write the user, delete the old claim, and put the new one in one `applyTransaction` with the `make*` builders.
- **List reads.** The claim rows share the table: keep them out of listings, with a `typeField` filter or a table of their own.

## Choosing

|                      | `getByIndex` on a GSI                               | Uniqueness record                                         |
| -------------------- | --------------------------------------------------- | --------------------------------------------------------- |
| Uniqueness           | Not enforced; two rows throw on read                | Enforced on write                                         |
| Consistency          | Eventual                                            | Strong, with `consistent: true`                           |
| Extra cost per write | The GSI replica                                     | A second row, and a transaction: two write units per item |
| Cost per lookup      | One `Query`, plus a `GetItem` for an indirect index | Two `GetItem`s                                            |

## Related

- [Adapter: CRUD methods](Adapter：-CRUD-methods): `getByIndex`, `getByKey`.
- [Adapter: Indirect indices](Adapter：-Indirect-indices): keys-only GSIs and the second read.
- [Adapter: Transaction auto-upgrade](Adapter：-Transaction-auto-upgrade): how `checkConsistency` bundles the claim with the write.
- [Keys-only GSI with runtime projection](Recipe：-Keys-only-GSI-with-runtime-projection): the storage side of a keys-only index.
