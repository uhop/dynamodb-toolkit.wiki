This utility is used to run a batch of reads efficiently (in parallel and out of order) as defined in [batchGetItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#batchGetItem-property). It uses [batch objects](./Batch-objects) as input and process only "get" actions ignoring the rest. These objects can be created by [makeGet()](./Adapter:-batch-methods#async-makegetkey--fields--params) of [Adapter's batch methods](./Adapter:-batch-methods) or manually.

If you want to modify/create multiple objects consider [applyBatch()](./Utility:-applyBatch()) or [applyTransaction()](./Utility:-applyTransaction()).

# How to use

The utility is an asynchronous function, which takes a variable number of parameters:

```js
// signature
const getBatch = async (client, ...requests) => { /*...*/ };
```

It can be included like that:

```js
const getBatch = require('dynamodb-toolkit/utils/getBatch');
```

Example (read multiple objects):

```js
const result = await getBatch(
  adapter.client,
  ...await Promise.all(childrenKeys.map(key => adapter.makeGet({name: key}))),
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

Don't forget that this is an asynchronous function, so you should either deal with promises or `await` the result.

The function filters and unpacks all batch objects skipping `null`s, and forms as many batches as needed (up to 100 items per batch). When all batches are successfully finished it returns a promise resolved to an array of retrieved items. Otherwise, it fails with an underlying AWS error. It returns the number of successfully read items. Failed (e.g., missing) items are not included. Items can be out of order, which does not correspond to the order of batches.

If you want a transactional behavior (all or nothing), consider using [getTransaction()](./Utility:-getTransaction()). Otherwise, `getBatch()` is more efficient because it can run multiple actions in parallel and out of order.

Internally it is based on [batchGetItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#batchGetItem-property) with an [exponential backoff and jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/) algorithm as defined by [backoff()](./Utility:-backoff()) and all `params` properties of actions are subject to restrictions described in the documentation for that method.