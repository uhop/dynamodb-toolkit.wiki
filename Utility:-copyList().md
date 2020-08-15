This utility copies a list of items.

# How to use

The following interface and a shortcut are provided:

```js
// signatures
const copyList = async (client, params, mapFn) => { /*...*/ };
copyList.viaKeys = async (client, params, mapFn, keyFn) => { /* ... */ }

// convenience shortcut
copyList.byKeys = copyListByKeys;
```

It can be included like that:

```js
const copyList = require('dynamodb-toolkit/utils/copyList');
```

Example:

```js
const copyList = require('dynamodb-toolkit/utils/copyList');

// ...

// #1

const addCopy = item => {
  item.name += ' (copy)';
  return item;
};

const total1 = await copyList(client, params1, addCopy);

// #2

const selectKeys = item => ({name: item.name});

const total2 = await copyList.viaKeys(client, params2, addCopy, selectKeys);
```

# Arguments

The following parameters are supported:

* `client` &mdash; a **required** object. It is an instance of [AWS.DynamoDB](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#constructor-property) or [AWS.DynamoDB.DocumentClient](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html#constructor-property).
* `params` &mdash; a **required** `params` object suitable for DynamoDB's `query()` or `scan()` operations.
* `mapFn` &mdash; a **required** function. It takes an item from `items` and returns a transformed item.
  * Both the original and transfomed items should be in `db-raw` or `raw` format depending on `client`'s type. See [data representations](./Adapter:-general-ideas#three-data-representations) for more details.
* `keyFn` &mdash; an optional function, which takes an item and returns an key object. The default: `x => x` &mdash; the identity function.
  * If `keyFn` is not used, `params` should be set up to return only raw key values, otherwise, the function will fail.
  * Items will come in the `db-raw` or `raw` format (see [data representations](./Adapter:-general-ideas#three-data-representations) for more details) depending on a client. It should return a key in the same format.
  * In the most frequent case, `keyFn` just returns values for the partition and sort keys ignoring the rest.

# Behavior and the returned value

`deleteList()` removes all matching items and returns their number.

Internally it uses [readList()](./Utility:-readList()) and [deleteListByKeys()](./Utility:-deleteListByKeys()) to delete items.