_Instead of compressing assets [on the fly](https://whatis.techtarget.com/definition/on-the-fly), I decided to pre-compress assets with [Brotli](https://brotli.org/) and [GZIP](https://www.gzip.org/) and write a middleware function that will serve the compressed files. HTML is compressed on the fly._
***

### Pre-compression

There are many packages out there that allow for pre-compression, like [Compress Brotli](https://www.npmjs.com/package/compress-brotli), [gZipper](https://www.npmjs.com/package/gzipper), [Node GZIP](https://www.npmjs.com/package/node-gzip), [Compression](https://www.npmjs.com/package/compression), but I used [Bread Compressor CLI](https://www.npmjs.com/package/bread-compressor-cli).

You might be wondering why...

_**`Compress Brotli:`**_ Only has support for `Brotli` compression and that's a problem since [brotli isn't supported on all browsers](https://caniuse.com/#feat=brotli) and not all servers support `Brotli` encoding headers. We need `GZIP` as a fallback.

_**`Node GZIP:`**_ Doesn't support `Brotli` compression

_**`Compression:`**_ Doesn't support `Brotli` compression

_**`gZipper:`**_ Has everything I want; `Brotli` and `GZIP` compression and `CLI` support. The small downside is that you have to run 2 separate commands in order to compress assets to `Brotli` and `GZIP`. Also, [gZipper](https://www.npmjs.com/package/gzipper) is harder to configure than [Bread Compressor CLI](https://www.npmjs.com/package/bread-compressor-cli).

_**`Bread Compressor CLI:`**_ Has everything I need, out of the box. In order to compress all JavaScript assets to `Brotli` and `GZIP` you only have to run one command in the `CLI`: `bread-compressor 'build/assets/js/*.js'`. The same is applied to CSS assets: `bread-compressor 'build/assets/css/*.css'`. Winner!

After compressing the files look like this:

<img src="https://webgaan.nl/images/build.png" alt="Build" width="250" />


***

### Compression

Only HTML is compressed on the fly. Because it's server-side rendered, we can't actually pre-compress it. 

[Shrink Ray Current](https://www.npmjs.com/package/shrink-ray-current) is used to compress only the HTML. It compresses to `Brotli` and if `Brotli` is not supported it automatically compresses to `GZIP`. That's exactly what we want. 

By default Shrink Ray Current compresses all assets, so we have to change that to only HTML. We can do that by adding a filter to only compress files that include the `text/html` [Content Type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Type).

```JavaScript
app.use(
  shrinkRay({
    filter: req => req.headers['accept'].includes(['text/html'])
  })
)
```

Another functionality of Shrink Ray Current is that the module sets a [ETag response header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/ETag). In this case only for the HTML because of the filter, but that's exactly what we want. You don't want ETags on your assets; browser or memory cache is used to remember assets.

That's it! Shrink Ray Current takes care of the rest.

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

First we have to check the accepted [encoding headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Encoding), because we have to know if `Brotli` and `GZIP` are supported.

```JavaScript
const encoding = req.headers['accept-encoding']
```

Most of the time `encondig` will result in `gzip, deflate, br`. `br` is short for `Brotli`.

After that we check the extension of the given files, so we can later set the correct [Content Type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Type).

```JavaScript
const extensionIndex = req.originalUrl.lastIndexOf('.')
const extension = req.originalUrl.slice(extensionIndex)
```

`extension` will result in `.js` or `.css`.

Now we check if `Brotli` or `GZIP` are supported. `Brotli` files have priority, they will be served if supported, otherwise `GZIP` files. If neither are supported (which is unlikely nowadays), the regular file will be served.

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

![Compression bar chart](https://github.com/Mennauu/pt-team-19-20/blob/development/docs/compression-chart.png?raw=true)

### Feedback

I asked Folkert, student assistent at Project Tech for feedback on this subject and code. He also thought this was the way to go, but the code could be improved. He said you could split it up in two middleware functions: one for setting the `content encoding` and one for setting the `content type`, since it's better for readability and usability, and I agree! Folkert also mentioned null checks.

First of all, we split up the two middleware functions and call them both in `server.js`.

```javascript
// Middleware for serving correct content type and encoding header
app.get(['*.js', '*.css'], type.setContentType, encoding.setContentEncoding)
```

Folkert also gave coding advice/examples to improve the old code.

Instead of getting the file extension like this.

```JavaScript
const extensionIndex = req.originalUrl.lastIndexOf('.')
const extension = req.originalUrl.slice(extensionIndex)
```

You can get it like this.

```javascript
// path.extname to get extension of file
// .substr(1) to remove dot at beginning of extension
const extension = path.extname(req.originalUrl).substr(1)
```

End result of serving correct content type:

```JavaScript
exports.setContentType = (req, res, next) => {
  const types = {
    js: 'text/javascript',
    css: 'text/css'
  }
  // path.extname to get extension of file
  // .substr(1) to remove dot at beginning of extension
  const extension = path.extname(req.originalUrl).substr(1)
	
  if (extension && types[extension]) res.set('Content-Type', types[extension])
	
  next()
}
```

Checking for `Brotli` or `GZIP` support was changed in setting the correct content type:

```JavaScript
exports.setContentEncoding = (req, res, next) => {
  const encodeHeader = req.headers['accept-encoding']
  const encoding = findOneInString(['br', 'gzip'], encodeHeader)
	
  if (!encoding) return next()
	
  req.url = `${req.url}.${encoding}`
  res.set('Content-Encoding', encoding)
	
  next()
}
```

`findOneInString` returns the first string from the array that is in the given string. So if the browser supports `Brotli` it will return `br`.


