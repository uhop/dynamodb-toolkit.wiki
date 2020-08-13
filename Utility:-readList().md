This utility retrieves a list of items. It can be used to iterate over items.

For REST-style services consider using [paginateList()](./Utility:-paginateList()).

An alternative way to iterate over retrieved items is [iterateList()](./Utility:-iterateList()) &mdash; it implements an asynchronous generator, which provides an arguably cleaner version of iterations.

# How to use

Two interfaces and a shortcut are provided:

```js
// signatures
const readList = async (client, params, fn) => { /*...*/ };
readList.getItems = async (client, params) => { /*...*/ };

// convenience shortcut
readList.byKeys = readListByKeys;
```

It can be included like that:

```js
const readList = require('dynamodb-toolkit/utils/readList');
```

Example:

```js
const readList = require('dynamodb-toolkit/utils/readList');

// ...

// #1
let p = params;
while(p) {
  p = await readList(client, p, data => {
    data.Items.forEach(item => console.log(item));
  });
}

// #2
let p = params;
while(p) {
  const result = await readList.getItems(client, p);
  result.items.forEach(item => console.log(item));
  p = result.nextParams;
}
```

# Arguments

The following parameters are supported:

* `client` &mdash; a **required** object. It is an instance of [AWS.DynamoDB](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#constructor-property) or [AWS.DynamoDB.DocumentClient](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html#constructor-property).
* `params` &mdash; a **required** `params` object suitable for DynamoDB's `query()` or `scan()` operations.
* `fn` &mdash; a **required** function (can be asynchronous). It is required only for `readList()`. It takes the result of [query()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#query-property) or [scan()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#scan-property). Its possible returned value is ignored.

# Behavior and the returned value

`readList()` returns the next `params` object or `null` if no more items.

`readList.getItems` returns an object with two properties:

* `nextParams` &mdash; the next `params` object or `null`.
* `items` &mdash; an array of retrieved items.

Internally it uses DynamoDB's [query()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#query-property) if `KeyConditionExpression` is present in `params` or [scan()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#scan-property) otherwise. If `client` is an instance of [AWS.DynamoDB.DocumentClient](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html), then its [query()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html#query-property) and [scan()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html#scan-property) will be used.
