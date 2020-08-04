This utility is used to run a batch of updates efficiently (in parallel and out of order) as defined in [batchWriteItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#batchWriteItem-property). It uses [batch objects](./Batch-objects) as input and process only "put" and "delete" actions ignoring the rest. These objects can be created by [makePost()](./Adapter:-batch-methods#async-makepostitem), [makePut()](./Adapter:-batch-methods#async-makeputitem--force--params) and/or [makeDelete()](./Adapter:-batch-methods#async-makedeletekey--params) of [Adapter's batch methods](./Adapter:-batch-methods) or manually.

If you want to read multiple objects consider [getBatch()](./Utility:-getBatch()) or [getTransaction()](./Utility:-getTransaction()).

# How to use

The utility is an asynchronous function, which takes a variable number of parameters:

```js
// signature
const applyBatch = async (client, ...requests) => { /*...*/ };
```

It can be included like that:

```js
const applyBatch = require('dynamodb-toolkit/utils/applyBatch');
```

Example (remove all existing children and create three predefined ones):

```js
await applyBatch(
  adapter.client,
  ...await Promise.all(childrenKeys.map(key => adapter.makeDelete(key))),
  await adapter.makePost(child1),
  await adapter.makePost(child2),
  await adapter.makePost(child3)
);
```

# Arguments

The first argument is mandatory and it should be a client object to process a batch. See [creating client](./Creating-client) for more information on what it is and where to get one.

All other arguments are batch requests, which can be one of these:

* `null` &mdash; ignored.
* [Batch object](./Batch-objects) &mdash; an individual request.
* Array of [batch objects](./Batch-objects) &mdash; all of them will be run.
  * `null` items will be safely ignored.

Only "put" and "delete" actions are included for processing.

# Behavior and the returned value

The function filters and unpacks all batch objects skipping `null`s, and forms as many batches as needed (up to 25 items per batch). When all batches are successfully finished it returns a promise resolved to a total number of processed batch objects. Otherwise, it fails with an underlying AWS error. It returns the number of executed batch objects.

If it fails, successfully finished individual items will be committed to a database. If you want a transactional behavior (all or nothing), or more advanced actions like "check" or "patch" consider [applyTransaction()](./Utility:-applyTransaction()). Otherwise, `applyBatch()` is more efficient because it can run multiple actions in parallel and out of order.

Internally it is based on [batchWriteItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#batchWriteItem-property) with an [exponential backoff and jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/) algorithm as defined by [backoff()](./Utility:-backoff()) and all `params` properties of actions are subject to restrictions described in the documentation for that method.