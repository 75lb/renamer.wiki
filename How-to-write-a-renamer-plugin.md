A renamer plugin is a module which exports a function accepting a base class as input, returning a class extending that base. This is the most simple possible plugin module. The class must define a `replace` method which receives each `filePath` (e.g. `/user/Lloyd/Pictures/something.jpg`) as input and returns a modified path. This trivial example appends a `jpg` extension to each file.

```js
module.exports = PluginBase => class Example extends PluginBase {
  replace (filePath) {
    return filePath + '.jpg'
  }
}
```

You can pass variables into the plugin via command-line options. 

```js
module.exports = PluginBase => class Example extends PluginBase {
  optionDefinitions () {
    return [
      {
        name: 'ext-name',
        description: 'The extension to append to each file.'
      }
    ]
  }

  replace (filePath, options) {
    return filePath + options.extName
  }
}
```

The finishing touch is to give your plugin a description which will be printed in the replace chain details.

```js
module.exports = PluginBase => class Example extends PluginBase {
  description () {
    return 'Appends a file extension.'
  }
  
  optionDefinitions () {
    return [
      {
        name: 'ext-name',
        description: 'The extension to append to each file.'
      }
    ]
  }
  replace (filePath, options) {
    return filePath + options.extName
  }
}
```

If your plugin module is saved locally, you can load it by its path. 

```
$ renamer --plugin ./example-plugin.js --help
```

You can publish the plugin as a npm package to share with others. Other users can install and use your plugin like so.

```
$ npm install -g renamer-example-plugin
$ renamer --plugin renamer-example-plugin --help
```
