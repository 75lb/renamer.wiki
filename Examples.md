Some real-world examples.

### Simple replace

```
$ renamer --find "[bad]" --replace "[good]" *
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

```
$ renamer --find "pic" --replace "photo" "**"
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

### Strip out unwanted text

If omitted, `--replace` defaults to an empty string.

```
$ renamer --find "Season 1 - " *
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
