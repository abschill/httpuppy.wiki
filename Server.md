# `useServer`

## returns [`HTTPServer`](https://github.com/webpuppy/httpuppy/blob/workspaces/packages/httpuppy/src/internal/types/index.ts#L22)

## Methods

`static(href, path)` | serves `path` relative to local fs at `href` on server


`method(url, (req, res) => cb(req, res)` | when `url` is called with HTTP method `method`, `cb()` or `await cb()` is returned

All HTTP Methods available


`use(url, (req, res) => cb(req, res)` | middleware handler for given url