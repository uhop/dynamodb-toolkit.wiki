This function is basically a drop-in replacement for [paginateList()](./Utility:-paginateList()). The main difference is it uses a different algorithm to retrieve items close to page borders. Because of that, it doesn't need a technical parameter `minLimit`. The rest of the parameters are identical.

It can be less efficient than `paginateList()`, especially for `params` that do not have `FilterExpression`, and don't benefit from a special algorithm. In most cases, it doesn't make much sense to use this function directly, because `paginateList()` redirects when required automatically.
