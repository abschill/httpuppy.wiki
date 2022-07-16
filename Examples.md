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

## Custom Router with Middleware
```js
import { useServer, useRouter } from 'httpuppy';
const server = useServer({ port: 3000 });
const router = useRouter(server);
router.get('/', (req, res) => res.send({ msg: "Hello World" });
router.use('/', (req, res) => console.log(req.url));
server.start(); 
```

