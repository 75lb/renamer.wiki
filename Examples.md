Some real-world examples.

**Please note:**
* **The examples are tailored for Windows users, therefore use double-quotes. Mac/Linux users must use single quotes for the examples to function correctly**.
* All examples include the dry-run `-d` flag to avoid any accidents caused by copy-pasting the commands.
* These examples assume renamer is installed globally for general use on the command line (`npm install --global renamer`).

#### Contents

* [The basics](#the-basics)
* [Regular expression examples](#regular-expression-examples)
* [{{index}} token examples](#index-token-examples)
* [`--force` mode](#force-mode)
* [Plugin examples](#plugin-examples)

## The basics

Some examples using plain text `--find` and `--replace` strings.

### Simple replace

The `*` wildcard in this command means "all files and directories in the current working directory".

```
$ renamer -d --find "[bad]" --replace "[good]" *
```

<table>
    <thead>
        <tr><th>Before</th><th>After</th></tr>
    </thead>
    <tbody>
        <tr>
            <td><pre><code>.
├── A poem [bad].txt
├── A story [bad].txt</code></pre></td>
            <td><pre><code>.
├── A poem [good].txt
├── A story [good].txt</code></pre></td>
        </tr>
    </tbody>
</table>

### Rename files and folders, recursively

The `**` wildcard in this command matches all files and directories recursively from the current working directory downward.

```
$ renamer -d --find "pic" --replace "photo" "**"
```

<table>
    <thead>
        <tr><th>Before</th><th>After</th></tr>
    </thead>
    <tbody>
        <tr>
            <td><pre><code>.
├── pic1.jpg
├── pic2.jpg
└── pics
    ├── pic3.jpg
    └── pic4.jpg
</code></pre></td>
            <td><pre><code>.
├── photo1.jpg
├── photo2.jpg
└── photos
    ├── photo3.jpg
    └── photo4.jpg</code></pre></td>
        </tr>
    </tbody>
</table>

### Operate only on directories

If the `**` pattern is followed by a `/`, only directories and subdirectories match.

```
$ renamer -d --find pic --replace photo "**/"
```

<table>
    <thead>
        <tr><th>Before</th><th>After</th></tr>
    </thead>
    <tbody>
        <tr>
            <td><pre><code>.
├── pic1.jpg
├── pic2.jpg
└── pics
    ├── pic3.jpg
    └── pic4.jpg
</code></pre></td>
            <td><pre><code>.
├── pic1.jpg
├── pic2.jpg
└── photos
    ├── pic3.jpg
    └── pic4.jpg</code></pre></td>
        </tr>
    </tbody>
</table>

### Exclude certain directories

Renamer supports standard bash [pattern matching](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Pattern-Matching), which includes the `!(pattern-list)` exclusion syntax. 

For example, rename `.js` files to `.mjs` files in all folders except `node_modules` and `coverage`:

```
$ renamer -d --find /\.js$/ --replace .mjs --path-element ext "!(node_modules|coverage)/**"

Dry run 

✔︎ bin/cli.js → bin/cli.mjs
✔︎ lib/cli-app.js → lib/cli-app.mjs
✔︎ lib/cli-args.js → lib/cli-args.mjs
✔︎ lib/config.js → lib/config.mjs
✔︎ lib/middleware-plugin.js → lib/middleware-plugin.mjs
```

### Strip out unwanted text

If omitted, `--replace` defaults to an empty string.

```
$ renamer -d --find "Season 1 - " *
```

<table>
    <thead>
        <tr><th>Before</th><th>After</th></tr>
    </thead>
    <tbody>
        <tr>
            <td><pre><code>.
├── Season 1 - A boring episode.mp4
├── Season 1 - Not boring episode.mp4</code></pre></td>
            <td><pre><code>.
├── A boring episode.mp4
├── Not boring episode.mp4</code></pre></td>
        </tr>
    </tbody>
</table>

### Replace a specific path element

This diagram below highlights the different elements of a path. You can operate on a specific element using the `--path-element` option - valid values are `base` (the default), `name` and `ext`.

```
┌─────────────────────┬────────────┐
│          dir        │    base    │
├──────┬              ├──────┬─────┤
│ root │              │ name │ ext │
"  /    home/user/dir / file  .txt "
└──────┴──────────────┴──────┴─────┘
```

This example renames only the file extension.

```
$ renamer -d --path-element ext --find txt --replace log *
```

<table>
    <thead>
        <tr><th>Before</th><th>After</th></tr>
    </thead>
    <tbody>
        <tr>
            <td><pre><code>.
└── A txt file.txt</td>
            <td><pre><code>.
└── A txt file.log</td>
        </tr>
    </tbody>
</table>

### Replace all `.mjs` file extensions with `.js`

Real-life example of changing file extensions in a software project.

```
$ renamer -d --path-element ext rollup.config.mjs index.mjs bin/* lib/* test/*.mjs -f ".mjs" -r ".js"

Dry run

✔︎ rollup.config.mjs → rollup.config.js
✔︎ index.mjs → index.js
✔︎ bin/downloads.mjs → bin/downloads.js
✔︎ bin/npms.mjs → bin/npms.js
✔︎ bin/registry.mjs → bin/registry.js
✔︎ lib/downloads.mjs → lib/downloads.js
✔︎ lib/npms-api.mjs → lib/npms-api.js
✔︎ lib/registry.mjs → lib/registry.js
✔︎ test/downloads.mjs → test/downloads.js
✔︎ test/npms-api.mjs → test/npms-api.js
✔︎ test/registry.mjs → test/registry.js

Rename complete: 11 of 11 files renamed.
```


## Regular Expression examples

The `--find` option accepts a plain string or [Javascript regular expression literal](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions). These examples demonstrate using regular expressions in find expressions.

### Prefix files and folders, recursively

```
$ renamer -d --find "/^/" --replace "good-" "**"
```

<table>
    <thead>
        <tr><th>Before</th><th>After</th></tr>
    </thead>
    <tbody>
        <tr>
            <td><pre><code>.
├── pic1.jpg
├── pic2.jpg
└── pics
    ├── pic3.jpg
    └── pic4.jpg
</code></pre></td>
            <td><pre><code>.
├── good-pic1.jpg
├── good-pic2.jpg
└── good-pics
    ├── good-pic3.jpg
    └── good-pic4.jpg</code></pre></td>
        </tr>
    </tbody>
</table>

### Append suffix to files and folders, recursively

```
$ renamer -d --find "/$/" --replace=-good --path-element name "**"
```

<table>
    <thead>
        <tr><th>Before</th><th>After</th></tr>
    </thead>
    <tbody>
        <tr>
            <td><pre><code>.
├── pic1.jpg
├── pic2.jpg
└── pics
    ├── pic3.jpg
    └── pic4.jpg
</code></pre></td>
            <td><pre><code>.
├── pic1-good.jpg
├── pic2-good.jpg
└── pics-good
    ├── pic3-good.jpg
    └── pic4-good.jpg</code></pre></td>
        </tr>
    </tbody>
</table>

### Add a conditional suffix

Add a `(done)` suffix to the `name` element only in cases where it does not already exist.

```
$ renamer -d --path-element name --find "/(data\d+)$/" --replace "$1 (done)" *
```

<table>
    <thead>
        <tr><th>Before</th><th>After</th></tr>
    </thead>
    <tbody>
        <tr>
            <td><pre><code>.
├── data1.csv
├── data2 (done).csv
├── data3.xls</code></pre></td>
            <td><pre><code>.
├── data1 (done).csv
├── data2 (done).csv
├── data3 (done).xls</code></pre></td>
        </tr>
    </tbody>
</table>

### Case insensitive finds

```
$ renamer -d --find "/mpeg4/i" --replace "mp4" *
```
<table>
    <thead>
        <tr><th>Before</th><th>After</th></tr>
    </thead>
    <tbody>
        <tr>
            <td><pre><code>.
├── A video.MPEG4
├── Another video.Mpeg4</code></pre></td>
            <td><pre><code>.
├── A video.mp4
├── Another video.mp4</code></pre></td>
        </tr>
    </tbody>
</table>

### Replace all matches

By default, matches are replaced only once. Use a regular expression with the `g` flag to replace all matches.

```
$ renamer -d --find "/e/g" --replace "_" *
```
<table>
    <thead>
        <tr><th>Before</th><th>After</th></tr>
    </thead>
    <tbody>
        <tr>
            <td><pre><code>.
├── A video.mp4
├── Another video.mp4</code></pre></td>
            <td><pre><code>.
├── A vid_o.mp4
├── Anoth_r vid_o.mp4</code></pre></td>
        </tr>
    </tbody>
</table>

### Strip out whitespace

```
$ renamer -d --find "/\s/g" *
```
<table>
    <thead>
        <tr><th>Before</th><th>After</th></tr>
    </thead>
    <tbody>
        <tr>
            <td><pre><code>.
├── video A .mp4
├── video -  B.mp4</code></pre></td>
            <td><pre><code>.
├── videoA.mp4
├── video-B.mp4</code></pre></td>
        </tr>
    </tbody>
</table>

### Simplify noisy filenames

```
$ renamer -d --find "/.*_(\d+)_.*/" --replace "Video $1.mp4" *
```

<table>
    <thead>
        <tr><th>Before</th><th>After</th></tr>
    </thead>
    <tbody>
        <tr>
            <td><pre><code>.
├── [New]_Annoying_filename_-_3_[38881CD1].mp4
├── [New]_Annoying_filename_-_34_[38881CD1].mp4
├── [New]_Annoying_filename_-_53_[38881CD1].mp4</code></pre></td>
            <td><pre><code>.
├── Video 3.mp4
├── Video 34.mp4
├── Video 53.mp4</code></pre></td>
        </tr>
    </tbody>
</table>

### Do something about all those full stops

This example replaces all full-stops within the `name` path element.

```
$ renamer -d --path-element name --find "/\./g" --replace " " *
```

<table>
    <thead>
        <tr><th>Before</th><th>After</th></tr>
    </thead>
    <tbody>
        <tr>
            <td><pre><code>.
├── loads.of.full.stops.every.where.jpeg
├── loads.of.full.stops.every.where.mp4</code></pre></td>
            <td><pre><code>.
├── loads of full stops every where.jpeg
├── loads of full stops every where.mp4</code></pre></td>
        </tr>
    </tbody>
</table>

## `{{index}}` token examples

### Give your images a new numbering scheme

The special `{{index}}` token in the `--replace` string will be replaced with a number, incremented every time a file is renamed. This example also highlights that if omitted, the `--find` value defaults to the full filename.

```
$ renamer -d --replace "Image{{index}}.jpg" *
```

<table>
    <thead>
        <tr><th>Before</th><th>After</th></tr>
    </thead>
    <tbody>
        <tr>
            <td><pre><code>.
├── IMG_5776.JPG
├── IMG_5777.JPG
├── IMG_5778.JPG</code></pre></td>
            <td><pre><code>.
├── Image1.jpg
├── Image2.jpg
├── Image3.jpg</code></pre></td>
        </tr>
    </tbody>
</table>

### Give your images a new numbering scheme, starting from _n_.

By default, the `{{index}}` value begins at 1. You can override this by specifying an `--index-root` value.

```
$ renamer -d --replace "Image{{index}}.jpg" --index-root 10 *
```

<table>
    <thead>
        <tr><th>Before</th><th>After</th></tr>
    </thead>
    <tbody>
        <tr>
            <td><pre><code>.
├── IMG_5776.JPG
├── IMG_5777.JPG
├── IMG_5778.JPG</code></pre></td>
            <td><pre><code>.
├── Image10.jpg
├── Image11.jpg
├── Image12.jpg</code></pre></td>
        </tr>
    </tbody>
</table>

### Use a custom index format

You can specify the format of the `{{index}}}` value by passing a [printf format string](https://en.wikipedia.org/wiki/Printf_format_string) to `--index-format`.

```
$ renamer -d --replace "Image{{index}}.jpg" --index-format %03d *
```

<table>
    <thead>
        <tr><th>Before</th><th>After</th></tr>
    </thead>
    <tbody>
        <tr>
            <td><pre><code>.
├── IMG_5776.JPG
├── IMG_5777.JPG
├── IMG_5778.JPG</code></pre></td>
            <td><pre><code>.
├── Image001.jpg
├── Image002.jpg
├── Image003.jpg</code></pre></td>
        </tr>
    </tbody>
</table>

## Force mode


### Changing file name case on a case-insensitive OS

On a case-insensitive system (e.g. macOS or Windows), this command (renaming `file.jpg` to `File.jpg`) will fail as the target file already exists.

```
$ renamer -d --find file --replace File file.jpg
```

You can override this behaviour by setting the `--force` flag.

```
$ renamer -d --find file --replace File file.jpg --force
```

<table>
    <thead>
        <tr><th>Before</th><th>After</th></tr>
    </thead>
    <tbody>
        <tr>
            <td><pre><code>.
├── file.jpg</code></pre></td>
            <td><pre><code>.
├── File.jpg</code></pre></td>
        </tr>
    </tbody>
</table>

## Plugin Examples

First, please read the tutorial on [using replace chain plugins](https://github.com/75lb/renamer/wiki/How-to-use-replace-chain-plugins).

### Format all filenames as camel case

This example uses the [renamer-case plugin](https://github.com/75lb/renamer-case) to change the case of all input file names to camel-case. For the `--case` option, you can specify `camel`, `kebab`, `lower`, `upper`, `snake` or `start`.

```
$ renamer install --global renamer-case
$ renamer --dry-run --chain renamer-case --case camel lib/*

Dry run

✔︎ lib/cli-app.mjs → lib/cliApp.mjs
✔︎ lib/cli-options.mjs → lib/cliOptions.mjs
✔︎ lib/rename-file.mjs → lib/renameFile.mjs
✔︎ lib/replace-chain.mjs → lib/replaceChain.mjs

Rename complete: 4 of 7 files renamed.
```