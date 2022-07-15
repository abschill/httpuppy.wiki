# `useServer`

## returns [`HTTPServer`](https://github.com/webpuppy/httpuppy/blob/workspaces/packages/httpuppy/src/internal/types/index.ts#L22)

## Methods

`static(href, path)` | serves `path` relative to local fs at `href` on server

`use(url, (req, res) => cb(req, res)` | middleware handler for given url