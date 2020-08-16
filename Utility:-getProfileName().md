This utility returns the current profile name, which can be used to set up necessary settings and credentials. It is used by [makeClient()](./Utility:-makeClient()).

# How to use

The utility takes no arguments:

```js
// signature
const getProfileName = () => { /*...*/ };
```

It can be included like that:

```js
const getProfileName = require('dynamodb-toolkit/utils/getProfileName');
```

Example:

```js
const getProfileName = require('dynamodb-toolkit/utils/getProfileName');

// ...

const profileName = getProfileName();
console.log(profileName);
```

# Arguments

No arguments are accepted.

# Behavior and the returned value

The utility returns a string, which corresponds to the requested profile:

* If it detects an AWS environment, it returns `''` (the empty string).
  * Usually no special settings are required in this case because everything is set in the environment.
* It checks the command-line parameters for `--profile`. If it is present, the next value should be the profile's name, which will be returned.
  * Example: `someUtil --profile qa`.
* If the parameter is not present, `'default'` is returned.

It is up to a developer to set up the proper `config` and `credentials` files. See [AWS configuration files](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html) for more details.