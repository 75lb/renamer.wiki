First read the [API docs](). 

### Typical usage

```js
const Renamer = require('renamer')
const renamer = new Renamer()
renamer.on('rename-start', replaceResult => {
  console.log(replaceResult)
})
renamer.rename({
  files: [ 'pics/*' ],
  find: 'pic',
  replace: 'photo',
  dryRun: false
})
```

Assuming your current folder looks like this: 

```
pics
├── pic1.jpg
├── pic2.jpg
└── pics
```

Running the above script will result in the following output. 

```
$ node example.js
{ from: 'pics/pic1.jpg',
  to: 'pics/photo1.jpg',
  renamed: true }
{ from: 'pics/pic2.jpg',
  to: 'pics/photo2.jpg',
  renamed: true }
{ from: 'pics/pics',
  to: 'pics/photos',
  renamed: true }
```

Remove the `dryRun: true` flag to complete the renames on disk.