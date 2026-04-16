# Adapter: Transaction auto-upgrade

When `hooks.checkConsistency(batch)` returns `BatchDescriptor[]` (even an empty array), the Adapter upgrades a single CRUD op to a `TransactWriteItems` call covering the main op plus the consistency actions.

## Flow

1. CRUD method (`post` / `put` / `patch` / `delete`) builds a `BatchDescriptor` via the matching `make*` builder.
2. `await hooks.checkConsistency(batch)` runs.
3. If the result is `null` or `undefined`, dispatch as a single `PutCommand` / `UpdateCommand` / `DeleteCommand`.
4. If the result is an array, bundle the main op + checks into a single `TransactWriteCommand`.
5. If the combined batch exceeds `TRANSACTION_LIMIT` (100), throw `TransactionLimitExceededError`.

## Example: parent existence check

```js
const adapter = new Adapter({
  client: docClient,
  table: 'planets',
  keyFields: ['name'],
  hooks: {
    async checkConsistency(batch) {
      // Only relevant for writes that include a parent reference
      if (batch.action !== 'put' && batch.action !== 'patch') return null;
      const item = batch.params.Item || {};
      if (!item.parent) return null;

      // Demand the parent exists before this write succeeds
      return [{
        action: 'check',
        params: {
          TableName: this.table,
          Key: {name: item.parent},
          ConditionExpression: 'attribute_exists(#k0)',
          ExpressionAttributeNames: {'#k0': 'name'}
        }
      }];
    }
  }
});

// Auto-upgraded: dispatched as TransactWriteItems with [check, put]
await adapter.post({name: 'Mustafar', parent: 'Sol'});

// No parent → not upgraded; dispatched as plain Put
await adapter.post({name: 'Sol'});
```

## Returning an empty array

```js
checkConsistency: async () => []
```

This still upgrades to `TransactWriteItems`, with just the main op as a single TransactItem. Useful when you want every write to have transactional semantics for observability or downstream consumers.

## Limits

- DynamoDB caps `TransactWriteItems` at **100 actions** per call. The Adapter throws `TransactionLimitExceededError` (with `.actionCount`) when the combined main + checks would exceed it.
- Consistency actions are by definition supposed to be atomic with the main op — silently splitting them across transactions would defeat the purpose.

```js
import {TransactionLimitExceededError} from 'dynamodb-toolkit';

try {
  await adapter.put(item);
} catch (e) {
  if (e instanceof TransactionLimitExceededError) {
    console.error(`Transaction would have ${e.actionCount} actions; cap is 100`);
  }
  throw e;
}
```

## Single-table-design alternative

For consumers building single-table apps where every write fans out into many `Put`/`Update`/`Delete` actions, the auto-upgrade pattern lets you keep the high-level CRUD surface while the consistency hook handles the fan-out. For graphs of related items, [`dynamodb-onetable`](https://github.com/sensedeep/dynamodb-onetable) and [`electrodb`](https://electrodb.dev/) are dedicated tools.
