# HTTPuppy Examples

## Serve Static Directory - commonjs
```js
const { useServer } = require('httpuppy');
const server = useServer({ port: 3000 });
server.static('/'. 'path-to-files').then(_ => server.start());
```

## Serve Static Directory - ESM/ts
```js
import { useServer } from 'httpuppy';
const server = useServer({ port: 3000 });
server.static('/'. 'path-to-files').then(_ => server.start());
```

## Custom Router
```js
import { useServer, useRouter } from 'httpuppy';
const server = useServer({ port: 3000 });
const router = useRouter(server);
router.get('/', (req, res) => res.send({ msg: "Hello World" });
server.start(); 
```
## Custom Router with Static Layer

```js
const { useServer, useRouter } = require('httpuppy');

const app = useServer({
	port: 3000
});

app.static('/', 'path/to/content') //serve arg[1] at the arg[0] href
.then(_ => {
    const router = useRouter(app);

    router.get('/api/v1/content', (req, res) => res.json({msg: "success"}));

    app.start();
});
```
the `static` method is a promise so that it can crawl the filesystem using generators, the code for that is [here](https://github.com/webpuppy/httpuppy/blob/workspaces/packages/httpuppy-vfs/src/index.ts)


## Custom Router with Middleware
```js
import { useServer, useRouter } from 'httpuppy';
const server = useServer({ port: 3000 });
const router = useRouter(server);
router.get('/', (req, res) => res.send({ msg: "Hello World" });
router.use('/', (req, res) => console.log(req.url));
server.start(); 
```

