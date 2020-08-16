This utility creates a DynamoDB client. It is implemented using [makeClient()](./Utility:-makeClient()).

This utility is left for compatibility with older versions.

# How to use

The utility takes the following parameters:

```js
// signature
const createClient = (AWS, profile, warn) => makeClient(AWS, {profile, warn});
```

It can be included like that:

```js
const createClient = require('dynamodb-toolkit/utils/createClient');
```

Example:

```js
const createClient = require('dynamodb-toolkit/utils/createClient');

// ...

const client = createClient(AWS);
```

# Arguments

See [makeClient()](./Utility:-makeClient()) for more details.

# Behavior and the returned value

See [makeClient()](./Utility:-makeClient()) for more details.
