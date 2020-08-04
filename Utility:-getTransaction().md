This utility is used to run a batch of reads sequentially as a single transaction as defined in [transactGetItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#transactGetItems-property). It uses [batch objects](./Batch-objects) as input and can process "get" actions ignoring the rest. These objects can be created by [makeGet()](./Adapter:-batch-methods#async-makegetkey--fields--params) of [Adapter's batch methods](./Adapter:-batch-methods) or manually.

If you want to modify/create multiple objects consider [applyBatch()](./Utility:-applyBatch()) or [applyTransaction()](./Utility:-applyTransaction()).

# How to use

The utility is an asynchronous function, which takes a variable number of parameters:

```js
// signature
const getTransaction = async (client, ...requests) => { /*...*/ };
```

It can be included like that:

```js
const getTransaction = require('dynamodb-toolkit/utils/getTransaction');
```

Example (read multiple objects):

```js
const result = await getTransaction(
  adapter.client,
  await adapter.makeGet({name: 'abc'}),
  await adapter.makeGet({name: 'def'})
);
```

# Arguments

The first argument is mandatory and it should be a client object to process a batch. See [creating client](./Creating-client) for more information on what it is and where to get one.

All other arguments are batch requests, which can be one of these:

* `null` &mdash; ignored.
* [Batch object](./Batch-objects) &mdash; an individual request.
* Array of [batch objects](./Batch-objects) &mdash; all of them will be run.
  * `null` items will be safely ignored.

Only "get" actions are included for processing.

# Behavior and the returned value

The function can read items from different tables. The returned value is an array of items with the following properties:

* `table` &mdash; a table name for the item.
* `item` &mdash; the item itself.
* `adapter` &mdash; the adapter instance used to create the corresponding batch.

Don't forget that this is an asynchronous function, so you should either deal with promises or `await` the result.

The function filters and unpacks all batch objects skipping `null`s, and forms a transaction. It is up to a developer not to exceed the size of the transaction (currently up to 25 actions). It returns an array of retrieved items.

All actions are applied sequentially. If any of the actions fail the whole transaction is rejected and the function fails with an underlying AWS error. Otherwise, the function returns the requested items.

If you do not want a transactional behavior (all or nothing) consider more efficient [getBatch()](./Utility:-getBatch()).

Internally it is based on [transactGetItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#transactGetItems-property) and all `params` properties of actions are subject to restrictions described in the documentation for that method.