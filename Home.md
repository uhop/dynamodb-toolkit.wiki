# Dashboard

[![NPM version][npm-img]][npm-url]

[![Known Vulnerabilities][snyk-img]][snyk-url]
[![Dependencies][deps-img]][deps-url]
[![devDependencies][dev-deps-img]][dev-deps-url]

[npm-img]:      https://img.shields.io/npm/v/dynamodb-toolkit.svg
[npm-url]:      https://npmjs.org/package/dynamodb-toolkit
[deps-img]:     https://img.shields.io/david/uhop/dynamodb-toolkit.svg
[deps-url]:     https://david-dm.org/uhop/dynamodb-toolkit
[dev-deps-img]: https://img.shields.io/david/dev/uhop/dynamodb-toolkit.svg
[dev-deps-url]: https://david-dm.org/uhop/dynamodb-toolkit?type=dev
[snyk-img]:     https://snyk.io/test/github/uhop/dynamodb-toolkit/badge.svg?targetFile=package.json
[snyk-url]:     https://snyk.io/test/github/uhop/dynamodb-toolkit?targetFile=package.json

# About

This toolkit is a no-dependency micro-library for [AWS DynamoDB](https://aws.amazon.com/dynamodb/) to build compact efficient RESTful APIs and high-performance command-line utilities.

The main object is [Adapter](./Adapter). That's all you need to write a command-line utility.

* [Settings](./Adapter:-settings)
* [Batch methods](./Adapter:-batch-methods)
* [CRUD](./Adapter:-CRUD-methods)
* [Mass methods](./Adapter:-mass-methods)
* [Generic methods](./Adapter:-generic-methods)
* [Utilities](./Adapter:-utilities)

If you writing a RESTful HTTP server, you can benefit from framework-specific adapters:

* [Koa](https://koajs.com/) &mdash; [KoaAdapter](./KoaAdapter).
  * [Settings](./KOaAdapter:-settings)
  * [CRUD](./KoaAdapter:-CRUD-methods)
  * [Mass methods](./KoaAdapter:-mass-methods)
  * [Utilities](./KoaAdapter:-utilities)
* *More to come. Pull requests for your favorite web frameworks are welcome!*

At any point, you can go low-level and use supplied utilities directly:

* [`params` operations](./Utilities:-params)
* [Batches and transactions](./Utilities:-batches-and-transactions)
* [Paths and patches](./Utilities:-paths-and-patches)
* [Mass operations](./Utilities:-mass-operations)
* [Miscellaneous](./Utilities:-miscellaneous)
* [Settings](./Utilities:-settings)

# Advanced

If you want to learn how some things are done do not hesitate to inspect the source code, especially the tests and utilities.

More background information can be gleaned in these pages:

* [General ideas](./General-ideas)
  * [Paths](./Path)
  * [Batch objects](./Batch-objects)
  * [Patching](./Patching)
  * [Creating client](./Creating-client)
* [Adapter's general ideas](./Adapter:-general-ideas)
