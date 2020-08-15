This utility writes a list of items to the database.

It is modeled after [readListByKeys()](./Utility:-readListByKeys()).

# How to use

The following interface is provided:

```js
// signature
const writeList = async (client, tableName, items, mapFn) => { /*...*/ };
```

It can be included like that:

```js
const writeList = require('dynamodb-toolkit/utils/writeList');
```

Example:

```js
const writeList = require('dynamodb-toolkit/utils/writeList');

// ...

const items = await writeList(client, 'main-db', [item1, item2, item3]);
```

# Arguments

The following parameters are supported:

* `client` &mdash; a **required** object. It is an instance of [AWS.DynamoDB](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#constructor-property) or [AWS.DynamoDB.DocumentClient](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html#constructor-property).
* `tableName` &mdash; a **required** table name as a string. It will override `TableName` in `params`.
* `items` &mdash; a **required** array of items to write.
* `mapFn` &mdash; a **required** function. It takes an item from `items` and returns a transformed item.
  * Botht the original and transfomed items are in `db-raw` or `raw` format depending on `client`'s type. See [data representations](./Adapter:-general-ideas#three-data-representations) for more details.

# Behavior and the returned value

All items will be written to the database overriding existing items. It returns a number of processed items.

Internally it uses [applyBatch()](./Utility:-applyBatch()).
