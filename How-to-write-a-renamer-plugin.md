A renamer plugin is a module which exports a function accepting a base class as input, returning a class extending that base. Below is the most simple possible plugin module. The class must define a `replace` method which receives each `filePath` (e.g. `/user/Lloyd/Pictures/something.jpg`) as input and returns a modified path. This trivial example appends a `jpg` extension to each file.

```js
module.exports = PluginBase => class Example extends PluginBase {
  replace (filePath) {
    return filePath + '.jpg'
  }
}
```

The full signature of the `replace` method looks like this. 

```js
  /**
   * @param {string} filePath - The current file path being processed
   * @param {object} options - The current options, e.g. `options.find`, `options.replace` plus any custom options.
   * @param {number} index - The index of the current filePath in the full list of files to process.
   * @param {string[]} files - The full list of files to process (after any glob expressions have been expanded).
   */
  replace (filePath, options, index, files) {
    // do work
  }
```

You can pass variables into the replace method by defining command-line options. To do this, you add an `optionDefinitions` method which returns one or more [option definition](https://github.com/75lb/command-line-args/blob/master/doc/option-definition.md) objects. In this example, we define an `--ext-name` option which expects a string argument. The `options` object passed to the `replace` method will contain (in camel-case) all option values set on the command-line. 

```js
module.exports = PluginBase => class Example extends PluginBase {
  optionDefinitions () {
    return [
      {
        name: 'ext-name',
        type: String,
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

If your plugin module is saved locally, you can load it via its path. This command will show your plugin description and custom options in the usage guide.

```
$ renamer --plugin ./example-plugin.js --help
```

To share your plugin with the world, publish it to npm. Be sure to add `renamer-plugin` to the `keywords` property in `package.json` to help us find your plugin in [this list](https://www.npmjs.com/search?q=keywords%3Arenamer-plugin). Other users can install and use your plugin like so.

```
$ npm install -g renamer-example-plugin
$ renamer --plugin renamer-example-plugin --help
```
