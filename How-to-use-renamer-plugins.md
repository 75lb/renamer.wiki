All renamer behaviour is defined by chaining together one or more replacement plugins. The built-in behaviour chains default and index.

A plugin is a module which exports a function returning a class. This is the most simple possible plugin module:

```js
```