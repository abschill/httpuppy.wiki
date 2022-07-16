# `useServer`

## returns [`HTTPServer`](https://github.com/webpuppy/httpuppy/blob/workspaces/packages/httpuppy-types/src/server.ts#L63)

## Methods

- `static(href, path)` 

serves `path` relative to local fs at `href` on server

- `use(url, (req, res) => cb(req, res)`

middleware handler for given url

- `start()` 

starts the server

- `stop()`

stops the server