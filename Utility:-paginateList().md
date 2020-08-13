This utility is mostly used to implement REST-style requests for a list of objects. Sending a list of objects we want to restrict its number for security and performance reasons. This utility does exactly that using [paging](./General-ideas#paging) with the predefined envelope. The main focus of the function is to implement paging efficiently.

Using a generic `params` object it can implement other important techniques, which are required for data consistency and to cut down on the bandwidth:

* [Subsetting](./General-ideas#subsetting) &mdash; retrieving only required fields (even buried deep in sub-objects).
* Filtering &mdash; selecting items server-side.
* Sorting &mdash; managing how items are ordered server-side.

Internally this utility uses [paginateListNoLimit()](./Utility:-paginateListNoLimit()) and [getTotal()](./Utility:-getTotal()).

If it is required to iterate over selected items in a utility, it doesn't make much sense to use this function, because it spends a lot of effort trying to form perfect pages. Consider using [iterateList()](./Utility:-iterateList()) for that.

# How to use

The utility takes the following properties:

```js
// signature
const paginateList = async (client, params, options,
  needTotal = true, minLimit = 10, maxLimit = 100) => { /*...*/ };
```

It can be included like that:

```js
const paginateList = require('dynamodb-toolkit/utils/paginateList');
```

Example:

```js
const paginateList = require('dynamodb-toolkit/utils/paginateList');

// ...

const result = await paginateList(client, params, {limit: 100, offset: 0});
console.log(result.total, result.offset, result.limit, result.data.length);
```

# Arguments

The following parameters are supported:

* `client` &mdash; a **required** object. It is an instance of [AWS.DynamoDB](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#constructor-property) or [AWS.DynamoDB.DocumentClient](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html#constructor-property).
* `params` &mdash; a **required** `params` object suitable for DynamoDB's `query()` or `scan()` operations.
* `options` &mdash; an optional object that controls paging. The default: `{}`. The following optional properties are recognized:
  * `offset` &mdash; a non-negative integer value where to start a list of returned items. This parameter is compatible with [Adapter's options](./Adapter:-general-ideas#options). The default: `0`.
  * `limit` &mdash; a positive integer value how many items to return. The default: `10`.
    * This number is hard-restricted from above by the `maxLimit` parameter described below.
* `needTotal` &mdash; an optional boolean. If it is truthy, the data envelope will include a total number of items that satisfy `params`. The default: `true`.
  * Calculating the total takes time, so the user can turn it off as a performance optimization. Obviously it affects what kind of UI can be presented to end-users. For example, without totals, we cannot present how many pages we have, but we can still present the "next page" and the "previous page".
* `minLimit` &mdash; an optional purely technical parameter as a positive integer. It governs how many objects it will attempt to retrieve in a single operation, when close to page borders defined by `offset` and `offset + limit`. The default: `10`.
  * This parameter exists due to the fact that DynamoDB can return a variable number of items per request up to a certain limit. Requesting too much is detrimental for performance, while requesting too little may require multiple I/O operations.
* `maxLimit` &mdash; an optional positive integer. It restricts the size of a page. The default: `100`.
  * This parameter exists for convenience. It is assumed that `options` comes from end-users, so it should be validated and restricted. `maxLimit` provides a way to specify one of such restrictions.

# Behavior and the returned value

The utility returns an envelope described in [Paging](./General-ideas#paging).

In order to form a page it uses DynamoDB's [query()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#query-property) if `KeyConditionExpression` is present in `params` or [scan()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#scan-property) otherwise. If `client` is an instance of [AWS.DynamoDB.DocumentClient](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html), then its [query()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html#query-property) and [scan()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html#scan-property) will be used.

If `FilterExpression` is present in `params`, then a less optimized but accurate version is used: [paginateListNoLimit()](./Utility:-paginateListNoLimit()).

If the utility detects that no items can be returned, [getTotal()](./Utility:-getTotal()) is used to form the result as an optimization.
