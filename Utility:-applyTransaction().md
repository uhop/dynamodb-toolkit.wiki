This utility is used to run a batch of updates sequentially as a single transaction as defined in [transactWriteItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#transactWriteItems-property). It uses [batch objects](./Batch-objects) as input and can process "check", "put", "patch", and "delete" actions ignoring the rest ("get" actions). These objects can be created by [makeCheck()](./Adapter:-batch-methods#async-makecheckkey-params), [makePost()](./Adapter:-batch-methods#async-makepostitem), [makePut()](./Adapter:-batch-methods#async-makeputitem--force--params), [makePatch()](./Adapter:-batch-methods#async-makepatchkey-item--params), and/or [makeDelete()](./Adapter:-batch-methods#async-makedeletekey--params) of [Adapter's batch methods](./Adapter:-batch-methods) or manually.

If you want to read multiple objects consider [getBatch()](./Utility:-getBatch()) or [getTransaction()](./Utility:-getTransaction()).

# How to use

The utility is an asynchronous function, which takes a variable number of parameters:

```js
// signature
const applyTransaction = async (client, ...requests) => { /*...*/ };
```

It can be included like that:

```js
const applyTransaction = require('dynamodb-toolkit/utils/applyTransaction');
```

Example (modify name only if its parent has "readOnly" set to false):

```js
applyTransaction(
  adapter.client,
  await adapter.makeCheck(parentKey, {
    ConditionExpression: '#ro = :f',
    ExpressionAttributeNames: {'#ro': 'readOnly'},
    ExpressionAttributeValues: {':f': {BOOL: false}}
  }),
  await adapter.makePatch(childKey, {name: 'abc'})
);
```

# Arguments

The first argument is mandatory and it should be a client object to process a batch. See [creating client](./Creating-client) for more information on what it is and where to get one.

All other arguments are batch requests, which can be one of these:

* `null` &mdash; ignored.
* [Batch object](./Batch-objects) &mdash; an individual request.
* Array of [batch objects](./Batch-objects) &mdash; all of them will be run.
  * `null` items will be safely ignored.

Almost all actions ("check", "put", "patch", "delete", but not "get") are included for processing.

# Behavior and the returned value

The function filters and unpacks all batch objects skipping `null`s, and forms a transaction. It is up to a developer not to exceed the size of the transaction (currently up to 25 actions). It returns the number of executed batch objects.

All actions are applied sequentially. If any of the actions fail the whole transaction is rejected and the function fails with an underlying AWS error. Otherwise, all actions are written to a database and the function returns a number of successful actions.

Using a "patch" action it is possible to reduce significantly the amount of data transferred to a database. Using a "check" action checks of preconditions can be done before doing any modifications: the existence of related objects (e.g., parents), certain property values (e.g., a read-only flag), and so on. The transactional nature allows us to make multiple modifications to different database records as a whole without introducing data inconsistencies.

If you do not want a transactional behavior (all or nothing), and don't use advanced actions like "check" or "patch" consider more efficient [applyBatch()](./Utility:-applyBatch()).

Internally it is based on [transactWriteItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#transactWriteItems-property) and all `params` properties of actions are subject to restrictions described in the documentation for that method.