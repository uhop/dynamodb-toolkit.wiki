This utility is used to introduce a delay for a given number of milliseconds. It is a good companion for [backoff()](./Utility:-backoff()).

# How to use

The utility is an asynchronous function, which takes one mandatory argument:

```js
// signature
const sleep = async (ms) => { /*...*/ };
```

It can be included like that:

```js
const sleep = require('dynamodb-toolkit/utils/sleep');
```

Example:

```js
const backoff = require('dynamodb-toolkit/utils/backoff');
const sleep = require('dynamodb-toolkit/utils/sleep');

const batchWrite = async (client, params) => {
  for (const delay of backoff()) { // generate delays
    try {
      const data = await client.batchWriteItem(params).promise();
      if (!Object.keys(data.UnprocessedItems).length) break;
      params = {RequestItems: data.UnprocessedItems};
    } catch (error) {
      if (error.code !== 'ProvisionedThroughputExceededException') {
        throw error;
      }
    }
    await sleep(delay); // delay if we still have unfinished business
  }
};
```

# Arguments

The only argument is a non-negative integer number of milliseconds to sleep.

# Behavior and the returned value

The asynchronous function returns a promise, which will be resolved in a given number of milliseconds. It is useful to introduce delays between requests or to organize a server throttling.