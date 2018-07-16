All renamer behaviour is defined by chaining together one or more replacement plugins. The built-in behaviour chains two plugins: "default" and "index". At any point, you can see a description of the loaded or built-in replace chain by viewing the CLI usage instructions (`renamer --help`):

```
Replace chain

  ↓ Default   Find and replace strings and regular expressions.
  ↓ Index     Replace the `{{index}}` token in a replace expression with a number incremented for each file renamed.
```

Further down you will see options specific to the loaded plugins. 

```
Plugin: Default

  -f, --find string      Optional find string (e.g. `one`) or regular expression literal (e.g.
                         `/one/i`). If omitted, the whole filename will be matched and replaced.
  -r, --replace string   The replace string. If omitted, defaults to a empty string. The special token
                         `{{index}}` will insert a number, incremented each time a file is replaced.
  -e, --path-element     The path element to rename, valid values are "base" (the default), "name" and
                         "ext".

Plugin: Index

  --index-format    The format of the number to replace `{{index}}` with. Specify a standard
                    printf format string, for example `%03d` would yield 001, 002, 003 etc.
                    Defaults to `%d`.
```

A plugin is a module which exports a function returning a class. This is the most simple possible plugin module. The module exports a function which returns the plugin class. The class must define a `replace` method which receives each `filePath` (e.g. `/user/Lloyd/Pictures/something.jpg`) as input and returns a modified path. This example simply appends a `jpg` extension to each file.

```js
module.exports = () => class Example {
  replace (filePath) {
    return filePath + '.jpg'
  }
}
```