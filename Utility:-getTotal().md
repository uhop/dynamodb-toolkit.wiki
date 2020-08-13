This utility counts efficiently how many items satisfy a given `params` object.

# How to use

The utility takes the following properties:

```js
// signature
const getTotal = async (client, params) => { /*...*/ };
```

It can be included like that:

```js
const getTotal = require('dynamodb-toolkit/utils/getTotal');
```

Example:

```js
const getTotal = require('dynamodb-toolkit/utils/getTotal');

// ...

const total = await getTotal(client, params);
console.log(total);
```

# Arguments

The following parameters are supported:

* `client` &mdash; a **required** object. It is an instance of [AWS.DynamoDB](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#constructor-property) or [AWS.DynamoDB.DocumentClient](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html#constructor-property).
* `params` &mdash; a **required** `params` object suitable for DynamoDB's `query()` or `scan()` operations.

# Behavior and the returned value

The utility returns a number of items as a non-negative integer value.

Internally it uses DynamoDB's [query()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#query-property) if `KeyConditionExpression` is present in `params` or [scan()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#scan-property) otherwise. If `client` is an instance of [AWS.DynamoDB.DocumentClient](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html), then its [query()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html#query-property) and [scan()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html#scan-property) will be used.
