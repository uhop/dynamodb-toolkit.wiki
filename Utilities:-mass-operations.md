The following utilities implement operations on groups of database objects:

* Read with pagination:
  * [paginateList()](./Utility:-paginateList()) &mdash; reads items by pages using a `params` object.
  * [paginateListNoLimit()](./Utility:-paginateListNoLimit()) &mdash; less optimal version. Automatically used when `FilterExpression` is present.
  * [getTotal()](./Utility:-getTotal()) &mdash; returns a total number of items satisfying a `params` object.
* Read:
  * [readList()](./Utility:-readList()) &mdash; reads using a `params` object.
  * [readListByKeys()](./Utility:-readListByKeys()) &mdash; reads using a list of keys.
  * [readOrderedListByKeys()](./Utility:-readOrderedListByKeys()) &mdash; reads using a list of keys in the specified order.
  * [iterateList()](./Utility:-iterateList()) &mdash; reads using a `params` object as an asynchronous generator.
* Write:
  * [writeList()](./Utility:-writeList()) &mdash; writes a list of items with remapping objects.
* Delete:
  * [deleteList()](./Utility:-deleteList()) &mdash; deletes using a `params` object.
  * [deleteListByKeys()](./Utility:-deleteListByKeys()) &mdash; deletes using a list of keys.
* Copy/clone:
  * [copyList()](./Utility:-copyList()) &mdash; copies using a `params` object.
  * [copyListByKeys()](./Utility:-copyListByKeys()) &mdash; copies using a list of keys.
* Move/rename:
  * [moveList()](./Utility:-moveList()) &mdash; moves using a `params` object.
  * [moveListByKeys()](./Utility:-moveListByKeys()) &mdash; moves using a list of keys.


