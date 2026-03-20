# REST to GraphQL Migration Reference

## Why Migrate

GraphQL eliminates over-fetching and under-fetching. A single endpoint replaces dozens of REST endpoints. Clients request exactly the fields they need. This matters most when: multiple clients (web, mobile, third-party) consume the API with different data requirements, or the frontend team is blocked waiting for backend to add new endpoints.

**Do not migrate if:** the API is simple CRUD with one consumer, or the team has no GraphQL experience and the project is time-constrained. GraphQL adds complexity (schema design, N+1 prevention, caching strategy).

## Coexistence Strategy

Run GraphQL alongside REST. Never replace REST endpoints until GraphQL equivalents are verified in production.

```typescript
// Express example — add GraphQL as a new route
import { createYoga } from 'graphql-yoga';
import { schema } from './graphql/schema';

const yoga = createYoga({ schema });

app.use('/graphql', yoga);
// All existing REST routes remain untouched
```

For Fastify, use `mercurius`. For Hono, use `graphql-yoga` with the fetch adapter.

## Migration Order

1. **Schema design first.** Map existing REST resources to GraphQL types. Do not mirror REST structure 1:1 — GraphQL schemas should model the domain, not the endpoints.
2. **Queries before mutations.** Read operations are safer to migrate. Start with the most-used GET endpoints.
3. **Resolvers wrap existing services.** Do not rewrite business logic. GraphQL resolvers should call the same service functions that REST controllers call.
4. **Migrate clients one screen at a time.** Replace REST calls with GraphQL queries per feature/page. Use Apollo Client, urql, or plain fetch.
5. **Mutations last.** Write operations have more edge cases (validation, error handling, side effects).

## Schema Design From REST

| REST Pattern | GraphQL Equivalent |
|-------------|-------------------|
| `GET /users` | `query { users { id name email } }` |
| `GET /users/:id` | `query { user(id: "123") { id name posts { title } } }` |
| `GET /users/:id/posts` | Nested field on User type (no separate query needed) |
| `POST /users` | `mutation { createUser(input: { name: "A", email: "b" }) { id } }` |
| `PUT /users/:id` | `mutation { updateUser(id: "123", input: { name: "B" }) { id } }` |
| `DELETE /users/:id` | `mutation { deleteUser(id: "123") { success } }` |
| `GET /users?role=admin&page=2` | `query { users(filter: { role: ADMIN }, pagination: { page: 2 }) { ... } }` |

## N+1 Prevention

The most common GraphQL performance problem. When resolving a list of users with their posts, a naive resolver makes 1 query for users + N queries for posts.

**Solution: DataLoader.**

```typescript
import DataLoader from 'dataloader';

// Create per-request (important — DataLoader caches results)
const postLoader = new DataLoader(async (userIds: string[]) => {
  const posts = await db.query('SELECT * FROM posts WHERE user_id = ANY($1)', [userIds]);
  // Return posts grouped by user_id, in the same order as userIds
  return userIds.map(id => posts.filter(p => p.user_id === id));
});

// In the resolver
const resolvers = {
  User: {
    posts: (user, _args, ctx) => ctx.loaders.postLoader.load(user.id),
  },
};
```

## Error Handling

REST uses HTTP status codes. GraphQL always returns 200 (the transport succeeded) and puts errors in the response body.

Map REST error patterns:

| REST | GraphQL |
|------|---------|
| 404 Not Found | Return `null` + client checks, or throw with `extensions: { code: 'NOT_FOUND' }` |
| 400 Validation | Return errors array in mutation response: `{ user: null, errors: [{ field: "email", message: "invalid" }] }` |
| 401/403 Auth | Throw `GraphQLError` with `extensions: { code: 'UNAUTHENTICATED' }` or `FORBIDDEN` |
| 500 Server | Throw `GraphQLError` — the server logs the full error, the client receives a sanitized message |

## Caching

REST caching (HTTP cache headers, CDN) does not work with GraphQL's single endpoint. Alternatives:

- **Persisted queries:** Hash queries at build time. The client sends only the hash. Enables CDN caching by hash.
- **Response caching:** Use `@cacheControl` directives per field. Apollo Server and Mercurius support this.
- **Client-side normalized cache:** Apollo Client and urql cache by `__typename + id` automatically. No additional work needed for most cases.

## Common Gotchas

- **File uploads:** REST uses `multipart/form-data`. GraphQL requires `graphql-upload` or a separate REST endpoint for uploads (pragmatic and common).
- **Pagination:** Do not return unbounded lists. Use cursor-based pagination (Relay-style `edges/nodes/pageInfo`) or offset pagination from the start.
- **Authorization:** Implement at the resolver or service layer, not at the transport layer. Every resolver that returns sensitive data must check permissions.
- **Schema evolution:** GraphQL fields should never be removed without deprecation. Use `@deprecated(reason: "Use newField instead")` and monitor usage before removal.
