# Express to Fastify/Hono Migration Reference

## Why Migrate

Express has slow release cycles and lacks built-in TypeScript support, schema validation, and async error handling. Fastify is 2-3x faster in benchmarks due to its radix-tree router and JSON serialization. Hono is ultralight, runs on edge runtimes (Cloudflare Workers, Deno, Bun), and has built-in middleware for common tasks.

**Choose Fastify** when: staying on Node.js, need plugin ecosystem, want schema-based validation with JSON Schema.
**Choose Hono** when: targeting edge/serverless, want minimal bundle size, need multi-runtime compatibility.

## Coexistence Strategy

### Fastify: Mount Express as a Plugin

```typescript
import Fastify from 'fastify';
import expressPlugin from '@fastify/express';
import { expressApp } from './legacy-express-app';

const fastify = Fastify({ logger: true });

await fastify.register(expressPlugin);
fastify.use(expressApp);

// New routes go here as native Fastify routes
fastify.get('/api/v2/health', async () => ({ status: 'ok' }));

await fastify.listen({ port: 3000 });
```

This lets Express handle all existing routes while new routes are written in Fastify. Migrate one route at a time by moving it from Express to Fastify.

### Hono: Proxy Unmigrated Routes

Hono does not have an Express compatibility layer. Use a reverse proxy pattern:

```typescript
import { Hono } from 'hono';

const app = new Hono();

// Migrated routes
app.get('/api/v2/users', async (c) => {
  const users = await getUsers();
  return c.json(users);
});

// Proxy unmigrated routes to Express (during migration only)
app.all('/api/v1/*', async (c) => {
  const resp = await fetch(`http://localhost:3001${c.req.path}`, {
    method: c.req.method,
    headers: c.req.raw.headers,
    body: c.req.method !== 'GET' ? await c.req.raw.text() : undefined,
  });
  return new Response(resp.body, { status: resp.status, headers: resp.headers });
});
```

## Middleware Translation

| Express | Fastify | Hono |
|---------|---------|------|
| `app.use(cors())` | `fastify.register(fastifyCors)` | `app.use(cors())` from `hono/cors` |
| `app.use(helmet())` | `fastify.register(fastifyHelmet)` | `app.use(secureHeaders())` from `hono/secure-headers` |
| `app.use(express.json())` | Built-in (auto-parses JSON) | Built-in (use `c.req.json()`) |
| `app.use(compression())` | `fastify.register(fastifyCompress)` | `app.use(compress())` from `hono/compress` |
| `app.use(session())` | `fastify.register(fastifySession)` | Use cookie-based sessions or external store |
| Custom `(req, res, next)` | `fastify.addHook('onRequest', fn)` | `app.use(async (c, next) => { ... })` |

## Error Handling

Express uses `(err, req, res, next)` middleware. Both Fastify and Hono handle errors differently:

**Fastify:**
```typescript
fastify.setErrorHandler((error, request, reply) => {
  request.log.error(error);
  reply.status(error.statusCode || 500).send({ error: error.message });
});
```

**Hono:**
```typescript
app.onError((err, c) => {
  console.error(err);
  return c.json({ error: err.message }, err.status || 500);
});
```

Async errors are caught automatically in both Fastify and Hono. No need for `express-async-errors` or try-catch wrappers.

## Request/Response API Changes

| Express | Fastify | Hono |
|---------|---------|------|
| `req.params.id` | `request.params.id` | `c.req.param('id')` |
| `req.query.page` | `request.query.page` | `c.req.query('page')` |
| `req.body` | `request.body` | `await c.req.json()` |
| `req.headers['x-token']` | `request.headers['x-token']` | `c.req.header('x-token')` |
| `res.status(200).json(data)` | `reply.status(200).send(data)` | `return c.json(data, 200)` |
| `res.redirect('/path')` | `reply.redirect('/path')` | `return c.redirect('/path')` |
| `res.cookie('k', 'v')` | `reply.setCookie('k', 'v')` (with `@fastify/cookie`) | `setCookie(c, 'k', 'v')` from `hono/cookie` |

## Validation

Express typically uses `express-validator` or manual checks. Both targets have better options:

**Fastify:** Uses JSON Schema natively for request validation. Define schemas per-route:
```typescript
fastify.post('/users', {
  schema: {
    body: { type: 'object', required: ['name', 'email'], properties: {
      name: { type: 'string' },
      email: { type: 'string', format: 'email' }
    }}
  }
}, async (request, reply) => { ... });
```

**Hono:** Use `zod-validator` middleware:
```typescript
import { zValidator } from '@hono/zod-validator';
import { z } from 'zod';

app.post('/users', zValidator('json', z.object({
  name: z.string(),
  email: z.string().email()
})), async (c) => {
  const body = c.req.valid('json');
  // body is fully typed
});
```

## Common Gotchas

- **Fastify is async-first.** Route handlers must return the response or use `reply.send()`. Never use `res.end()` or `res.write()` from Express patterns.
- **Hono returns Response objects.** Every handler must return a Response (or use `c.json()`, `c.text()`, `c.html()` which return Responses).
- **Middleware order matters differently in Fastify.** Fastify uses a plugin encapsulation model. Middleware registered inside a plugin scope does not leak to sibling scopes. Use `fastify.register()` with `{ prefix }` to scope middleware.
- **Socket.io with Fastify:** Use `@fastify/websocket` instead. Socket.io can work but requires accessing the underlying HTTP server via `fastify.server`.
