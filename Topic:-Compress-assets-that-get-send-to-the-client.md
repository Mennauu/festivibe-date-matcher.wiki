## Made by: Menno

Instead of compressing assets on the fly, I decided to pre-compress assets with [brotli](https://brotli.org/) and [GZIP](https://www.gzip.org/) and write a middleware function that will serve the compressed files.

### Pre-compression

There are many packages out there that allow for compression, like [Compress Brotli](https://www.npmjs.com/package/compress-brotli), [gZipper](https://www.npmjs.com/package/gzipper), [Node GZIP](https://www.npmjs.com/package/node-gzip), [Compression](https://www.npmjs.com/package/compression), but I used [Bread Compressor CLI](https://www.npmjs.com/package/bread-compressor-cli).

You might be wondering why...

_**`Compress Brotli:`**_ Only has support for brotli compression and that's a problem since [brotli isn't supported on all browsers](https://caniuse.com/#feat=brotli) and not all servers support brotli encoding headers. We also need GZIP as a fallback.

_**`Node GZIP:`**_ Doesn't support Brotli compression

_**`Compression:`**_ Doesn't support Brotli compression

_**`gZipper:`**_ Has everything I want; Brotli and GZIP compression and CLI support. The small downside is that you have to run 2 separate commands in order to compress assets to Brotli and GZIP. Also, gZipper is harder to configure than Bread Compressor CLI.

_**`Bread Compressor CLI:`**_ Has everything I need, out of the box. In order to compress all JavaScript assets to Brotli and GZIP you only have to run one command: `bread-compressor 'build/assets/js/*.js'`. The same is applied to CSS assets: `bread-compressor 'build/assets/css/*.css'`. Winner!

After compressing the files look like this:

<img src="https://webgaan.nl/images/build.png" alt="Build" width="250" />









### Serve assets

