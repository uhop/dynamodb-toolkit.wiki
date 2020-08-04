This low-level utility is a thin wrapper for [batchGetItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#batchGetItem-property). It implements retries using [backoff()](./Utility:-backoff()) and [sleep()](./Utility:-sleep()).

In most cases you may prefer to use the more high-level utility [getBatch()](./Utility:-getBatch()).

# How to use

The utility is an asynchronous function, which takes two mandatory parameters:

```js
// signature
const batchGet = async (client, params) => { /*...*/ };
```

It can be included like that:

```js
const batchGet = require('dynamodb-toolkit/utils/batchGet');
```

Example (read objects by keys):

```js
await batchGet(
  adapter.client,
  {
    RequestItems: {
      [adapter.tableName]: {
        Keys: keys.map(key => adapter.toDynamoKey(key)),
        ProjectionExpression: 'AlbumTitle,AlbumYear'
      }
    }
  }
);
```

# Arguments

Both arguments are mandatory:

* `client` &mdash; a client object to process a batch. See [creating client](./Creating-client) for more information on what it is and where to get one.
* `params` &mdash; an object described in [batchGetItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#batchGetItem-property).

# Behavior and the returned value

This function returns an object organized as follows:

* Its properties are names of tables used to read requested objects &mdash; the same way as `RequestItems` in  `params` above.
* Values of those properties are arrays of read items.

**Warning:** the order of items is not guaranteed. Items' order is essentially random and do not correspond to the order of `Keys` in `params`. A developer should match returned items by keys.