# [`useRouter`](https://github.com/webpuppy/httpuppy/blob/workspaces/packages/httpuppy/src/router.ts#L124)

## Methods

`method(url, (req, res) => cb(req, res)` | when `url` is called with HTTP method `method`, `cb()` or `await cb()` is returned
All HTTP Methods available

`static(href, path)` | serves `path` relative to local fs at `href` on server

`use(url, (req, res) => cb(req, res)` | middleware handler for given url

