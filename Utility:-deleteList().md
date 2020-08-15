This utility deletes a list of items.

# How to use

The following interface and a shortcut are provided:

```js
// signature
const deleteList = async (client, params, keyFn) => { /*...*/ };

// convenience shortcut
deleteList.byKeys = deleteListByKeys;
```

It can be included like that:

```js
const deleteList = require('dynamodb-toolkit/utils/deleteList');
```

Example:

```js
const deleteList = require('dynamodb-toolkit/utils/deleteList');

// ...

const total = await deleteList(client, params);
```

# Arguments

The following parameters are supported:

* `client` &mdash; a **required** object. It is an instance of [AWS.DynamoDB](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#constructor-property) or [AWS.DynamoDB.DocumentClient](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html#constructor-property).
* `params` &mdash; a **required** `params` object suitable for DynamoDB's `query()` or `scan()` operations.
* `keyFn` &mdash; an optional function, which takes an item and returns an key object. The default: `x => x` &mdash; the identity function.
  * If `keyFn` is not used, `params` should be set up to return only raw key values, otherwise, the function will fail.
  * Items will come in the `db-raw` or `raw` format (see [data representation](./Adapter:-general-ideas#three-data-representations) for more details) depending on a client. It should return a key in the same format.
  * In the most frequent case, `keyFn` just returns values for the partition and sort keys ignoring the rest.

# Behavior and the returned value

`deleteList()` removes all matching items and returns their number.

Internally it uses [readList()](./Utility:-readList()) and [deleteListByKeys()](./Utility:-deleteListByKeys()) to delete items.