The following utilities dealing with [paths](./Path) and [patches](./Patching) are available:

* Paths:
  * [getPath()](./Utility:-getPath()) &mdash; gets a value from an object using a path.
  * [setPath()](./Utility:-setPath()) &mdash; sets a value to an object using a path.
  * [deletePath()](./Utility:-deletePath()) &mdash; deletes a property from an object using a path.
  * [subsetObject()](./Utility:-subsetObject()) &mdash; picks values from an object according to a list of paths.
* Patches:
  * [applyPatch()](./Utility:-applyPatch()) &mdash; applies a patch to an object.

All these utilities work with objects in memory. If you want to patch an object in the database consider [prepareUpdate()](./Utility:-prepareUpdate()).
