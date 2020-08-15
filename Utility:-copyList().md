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
  * Both the original and transfomed items are in `db-raw` or `raw` format depending on `client`'s type. See [data representations](./Adapter:-general-ideas#three-data-representations) for more details.
* `keyFn` &mdash; an optional function (used only `copyList.byKeys()`), which takes an item and returns an key object. The default: `x => x` &mdash; the identity function.
  * If `keyFn` is not used, `params` should be set up to return only raw key values, otherwise, `copyList.byKeys()` will fail.
  * Items will come in the `db-raw` or `raw` format (see [data representations](./Adapter:-general-ideas#three-data-representations) for more details) depending on a client. It should return a key in the same format.
  * In the most frequent case, `keyFn` just returns values for the partition and sort keys ignoring the rest.

# Behavior and the returned value

`copyList()` copies all matching items and returns their number. Internally it uses [readList()](./Utility:-readList()) and [writeList()](./Utility:-writeList()) to copy items.

`copyList.viaKeys()` reads keys of all matching items in memory with [readList()](./Utility:-readList()), then copies items with `copyList.byKeys()` (the alias of [copyListByKeys()](./Utility:-copyListByKeys()).

Why two functions? If `mapFn` creates items, which can be selected by `params`, we may be in a loop copying newly created items. `copyList.viaKeys()` avoids that by the two-pass algorithm: collecting keys first, then copying them in the second pass.

The functions have different performance trade-offs depending on how a database is organized.
