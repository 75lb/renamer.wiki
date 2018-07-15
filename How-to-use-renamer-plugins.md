All renamer behaviour is defined by chaining together one or more replacement plugins. The built-in behaviour chains default and index.

A plugin is a module which exports a function returning a class. This is the most simple possible plugin module. The module exports a function which returns the plugin class. The class must define a `replace` method which receives each `filePath` (e.g. `/user/Lloyd/Pictures/something.jpg`) as input and returns a modified path. This example simply appends a `jpg` extension to each file.

```js
module.exports = () => class Example {
  replace (filePath) {
    return filePath + '.jpg'
  }
}
```