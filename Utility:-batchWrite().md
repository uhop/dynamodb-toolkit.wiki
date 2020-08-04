This low-level utility is a thin wrapper for [batchWriteItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#batchWriteItem-property). It implements retries using [backoff()](./Utility:-backoff()) and [sleep()](./Utility:-sleep()).

In most cases you may prefer to use the more high-level utility [applyBatch()](./Utility:-applyBatch()).

# How to use

The utility is an asynchronous function, which takes two mandatory parameters:

```js
// signature
const batchWrite = async (client, params) => { /*...*/ };
```

It can be included like that:

```js
const batchWrite = require('dynamodb-toolkit/utils/batchWrite');
```

Example (delete a child and overwrite a parent):

```js
await batchWrite(
  adapter.client,
  {
    RequestItems: {
      [adapter.tableName]: [
        {DeleteRequest: {Key:  adapter.toDynamoKey(childKey)}},
        {PutRequest:    {Item: adapter.toDynamo(newParentItem)}}
      ]
    }
  }
);
```

# Arguments

Both arguments are mandatory:

* `client` &mdash; a client object to process a batch. See [creating client](./Creating-client) for more information on what it is and where to get one.
* `params` &mdash; an object described in [batchWriteItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#batchWriteItem-property).

# Behavior and the returned value

This asynchronous function returns nothing.