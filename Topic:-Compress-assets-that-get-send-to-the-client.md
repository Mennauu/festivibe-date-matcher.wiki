## Made by: Menno

_Instead of compressing [assets on the fly](https://whatis.techtarget.com/definition/on-the-fly), I decided to pre-compress assets with [brotli](https://brotli.org/) and [GZIP](https://www.gzip.org/) and write a middleware function that will serve the compressed files. Only HTML is compressed on the fly._
***

### Compression


### Pre-compression

There are many packages out there that allow for compression, like [Compress Brotli](https://www.npmjs.com/package/compress-brotli), [gZipper](https://www.npmjs.com/package/gzipper), [Node GZIP](https://www.npmjs.com/package/node-gzip), [Compression](https://www.npmjs.com/package/compression), but I used [Bread Compressor CLI](https://www.npmjs.com/package/bread-compressor-cli).

You might be wondering why...

_**`Compress Brotli:`**_ Only has support for brotli compression and that's a problem since [brotli isn't supported on all browsers](https://caniuse.com/#feat=brotli) and not all servers support brotli encoding headers. We need GZIP as a fallback.

_**`Node GZIP:`**_ Doesn't support Brotli compression

_**`Compression:`**_ Doesn't support Brotli compression

_**`gZipper:`**_ Has everything I want; Brotli and GZIP compression and CLI support. The small downside is that you have to run 2 separate commands in order to compress assets to Brotli and GZIP. Also, gZipper is harder to configure than Bread Compressor CLI.

_**`Bread Compressor CLI:`**_ Has everything I need, out of the box. In order to compress all JavaScript assets to Brotli and GZIP you only have to run one command in the CLI: `bread-compressor 'build/assets/js/*.js'`. The same is applied to CSS assets: `bread-compressor 'build/assets/css/*.css'`. Winner!

After compressing the files look like this:

<img src="https://webgaan.nl/images/build.png" alt="Build" width="250" />


***


### Serve assets

I wrote a middleware function that allows us to serve the compressed assets, since this doesn't happen automatically. 

In the server file, `server.js`, I added the line underneath.

```JavaScript
app.get(['*.js', '*.css'], serve.serveContentTypes)
```

It sends all served CSS and JavaScript files to the declared function `serveContentTypes`, which is exported nicely from `serve.js` that's placed in the `middleware` folder.

```JavaScript
exports.serveContentTypes = (req, res, next) => {
   ...
}
```

First we have to check the accepted [encoding headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Encoding), because we have to know if `brotli` and `gzip` are supported.

```JavaScript
const encoding = req.headers['accept-encoding']
```

Most of the time `encondig` will result in `gzip, deflate, br`. `br` is short for `brotli`.

After that we check the extension of the given files, so we can later set the correct [Content Type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Type).

```JavaScript
const extensionIndex = req.originalUrl.lastIndexOf('.')
const extension = req.originalUrl.slice(extensionIndex)
```

`extension` will result in `.js` or `.css`.

Now we check if Brotli or gZIP are supported. Brotli files have priority, they will be served if supported, otherwise gZIP files. If neither are supported (which is unlikely nowadays), the regular file will be served.

```JavaScript
if (encoding && encoding.includes('br')) {
  req.url = `${req.url}.br`
  res.set('Content-Encoding', 'br')
} else if (encoding && encoding.includes('gzip')) {
  req.url = `${req.url}.gz`
  res.set('Content-Encoding', 'gzip')
}

```
The request URL is set with the compressed file extension `.br` or `.gz`. Afterwards the [Content Encoding](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Encoding) header is set.

Lastly we set the [Content Type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Type) for the given extension.

```JavaScript
res.set('Content-Type', extension === '.js' ? 'text/javascript' : 'text/css')
```

The full code looks like this:

```javascript
exports.serveContentTypes = (req, res, next) => {
  const encoding = req.headers['accept-encoding']
  const extensionIndex = req.originalUrl.lastIndexOf('.')
  const extension = req.originalUrl.slice(extensionIndex)

  if (encoding && encoding.includes('br')) {
    req.url = `${req.url}.br`
    res.set('Content-Encoding', 'br')
  } else if (encoding && encoding.includes('gzip')) {
    req.url = `${req.url}.gz`
    res.set('Content-Encoding', 'gzip')
  }

  res.set('Content-Type', extension === '.js' ? 'text/javascript' : 'text/css')
  next()
}
```

### Results comparison

