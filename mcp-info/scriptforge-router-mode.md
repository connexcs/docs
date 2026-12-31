# ScriptForge Router Mode (Hono + Zod-OpenAPI)

ScriptForge supports HTTP routers using [Hono](https://hono.dev) and [Zod-OpenAPI](https://github.com/honojs/middleware/tree/main/packages/zod-openapi) for validation and OpenAPI docs.

**Requirements:** Script must be named `index`, export `router = true`, and export `app`.

---

## Quick Start

All Hono routes use `/api/` prefix. The proxy maps it internally — Vue calls omit `/api/`:

| Hono Definition | Vue Call |
|-----------------|----------|
| `app.get('/api/hello', ...)` | `${this._api}/sf/${this.appId}/hello` |
| `app.post('/api/users', ...)` | `${this._api}/sf/${this.appId}/users` |

> `this._api` = `/api/cp`. Use `this.axiosGlobal` (pre-configured with cookies/401 interceptor).

---

## Basic Router

```javascript
import { Hono } from 'esm.sh/hono';
export const router = true
const app = new Hono()

app.get('/api/hello', (c) => c.json({ message: 'Hello World' }))
app.get('/api/users/:id', (c) => c.json({ id: c.req.param('id'), name: 'John Doe' }))
app.post('/api/users', async (c) => c.json({ created: await c.req.json() }, 201))

export { app }
```

---

## Zod-OpenAPI Validation

```javascript
import { OpenAPIHono, createRoute, z } from 'esm.sh/@hono/zod-openapi';
export const router = true
const app = new OpenAPIHono()

const getUserRoute = createRoute({
  method: 'get',
  path: '/api/users/{id}',
  request: { params: z.object({ id: z.string().min(1).openapi({ example: '123' }) }) },
  responses: {
    200: { content: { 'application/json': { schema: z.object({ id: z.string(), name: z.string(), email: z.string().email() }) } }, description: 'User details' },
    404: { content: { 'application/json': { schema: z.object({ error: z.string() }) } }, description: 'Not found' },
  },
})

app.openapi(getUserRoute, (c) => c.json({ id: c.req.valid('param').id, name: 'John', email: 'john@example.com' }))
app.doc('/api/openapi.json', { openapi: '3.1.0', info: { title: 'My API', version: '1.0.0' } })
export { app }
```

> The docs route also uses the `/api/` prefix. From Vue it is `${this._api}/sf/${this.appId}/openapi.json`. If you use the route protection below, add `/api/openapi.json` to the platform list that may read it.

---

## Request & Response

```javascript
// Request data
c.req.param('id')              // URL params
c.req.query('page')            // Query string
c.req.header('Authorization')  // Headers
await c.req.json()             // JSON body

// Response types
c.json({ data })               // JSON
c.json({ error }, 404)         // JSON + status
c.text('Hello')                // Text
c.html('<h1>Hi</h1>')          // HTML
c.redirect('/other')           // Redirect

// Convention: { success: true, data } or { success: false, error }
```

---

## Environment Variables

```javascript
const token = process.env.my_token  // Read-only at runtime
```
> Manage via Admin Control Panel or ScriptForge MCP tool. Never pass secrets from frontend.

---

## Middleware

```javascript
import { Hono } from 'https://esm.sh/hono'
import { cors } from 'https://esm.sh/hono/cors'
export const router = true
const app = new Hono()

app.use('*', cors())
// NOT a security check: this only shows how middleware runs. It checks that the
// header exists, not that the token is valid, so any client can pass it.
app.use('/api/admin/*', async (c, next) => {
  if (!c.req.header('Authorization')) return c.json({ error: 'Unauthorized' }, 401)
  await next()
})
export { app }
```
> For real access control use the platform checks in [Authentication](#authentication) below.

---

## ScriptForge APIs

> **Unsafe until protected.** These KV routes have no authentication: anyone who can reach them can read or overwrite any key. Do not ship them as-is. Put them behind the route protection in [Authentication](#authentication) (list the prefix `/api/cached/*` only under the platforms that need it; `ROUTES` matches the real request path, so the `:key` route needs a `/*` prefix entry, and the middleware must be registered before these handlers) and restrict which keys a caller may touch.

```javascript
import { kv } from 'cxKV'

app.get('/api/cached/:key', async (c) => c.json({ value: await kv.get(c.req.param('key')) }))
app.post('/api/cached/:key', async (c) => { await kv.set(c.req.param('key'), (await c.req.json()).value); return c.json({ success: true }, 201) })
```

---

## Error Handling

```javascript
import { HTTPException } from 'https://esm.sh/hono/http-exception'

app.onError((err, c) => c.json({ success: false, error: err instanceof HTTPException ? err.message : 'Internal Error' }, err.status || 500))
app.notFound((c) => c.json({ success: false, error: 'Route not found' }, 404))
app.get('/api/protected', () => { throw new HTTPException(401, { message: 'Unauthorized' }) })
```

---

## Authentication

```javascript
app.get('/api/whoami', (c) => {
  const meta = c.env?.meta
  if (!meta?.auth) return c.json({ error: 'Not authenticated' }, 401)
  return c.json({ correlationId: meta.correlationId, auth: meta.auth })
})
```

### Platform detection

Work out which platform the request came from. Pass in the request's own auth value; do not read a process-global. `process.env` is shared by the whole process, so in a reused router process it cannot safely identify the current request. Use the request-scoped `c.env?.meta?.auth` (as in `/api/whoami`).

The value may arrive serialized (a JSON string), as `process.env` values are strings. The helper parses it; malformed input is treated as an unknown identity.

```javascript
export function detectPlatform (raw) {
	if (raw === undefined || raw === '') return 'domain'           // missing or empty = public / domain-facing
	let auth = raw
	if (typeof raw === 'string') {
		try { auth = JSON.parse(raw) } catch (e) { return null }   // malformed = unknown identity
	}
	// Parsed null ('null'), arrays and primitives are NOT "no auth": reject them.
	if (auth === null || typeof auth !== 'object' || Array.isArray(auth)) return null
	if (Object.keys(auth).length === 0) return 'domain'            // {} = no auth = public / domain-facing
	if (auth.companyId) return 'portal'                            // customer in the portal
	if (auth.a) return 'cp'                                        // control-panel admin
	return null                                                    // unknown identity
}
```

| Platform | Meaning | `AUTH` |
|----------|---------|--------|
| `domain` | Public / domain-facing, no session (webhooks) | missing, empty or `{}` |
| `portal` | Customer in the customer portal | has `companyId` |
| `cp` | Admin in the ConnexCS control panel | has `a` |
| `null` | Unrecognised | anything else, always rejected |

### Route protection in `app.use` (recommended)

List the routes each platform may call. One middleware checks the platform against the route, so a route that is not listed is rejected by default. The paths below are examples from this app; use your own.

```javascript
import { HTTPException } from 'https://esm.sh/hono/http-exception'

// Minimal logger helper. Replace with your runtime's logger if you have one.
// Log only the path and platform, never tokens or the full AUTH.
const logError = (message, data) => console.error(message, JSON.stringify(data))

// Each platform can only reach its own routes.
// An entry is an exact path, or a prefix ending in '/*' (e.g. '/api/cached/*' for '/api/cached/:key').
// Prefix entries are NOT allowed in the public 'domain' list.
const ROUTES = {
	// domain = no auth. These are the public routes.
	domain: ['/api/paymentWebhookReq'],
	// cp = control-panel admins.
	cp: ['/api/load-config', '/api/save-config', '/api/token', '/api/cached/*'],
	// portal = customers.
	portal: ['/api/pay', '/api/pay-info']
}

const isAllowed = (platform, path) => ROUTES[platform].some(p =>
	p.endsWith('/*') && platform !== 'domain' ? path.startsWith(p.slice(0, -1)) : p === path)

// Register this BEFORE every route handler (app.get/app.post/...). Hono runs
// middleware in registration order, so a handler registered earlier can answer
// the request without this check ever running.
app.use(async (c, next) => {
	const platform = detectPlatform(c.env?.meta?.auth)
	if (!platform || !isAllowed(platform, c.req.path)) {
		logError('auth: rejected', { path: c.req.path, platform })
		throw new HTTPException(401, { message: 'Unauthorized' })
	}
	await next()
})
```

How it behaves:

| Request | Platform | Result |
|---------|----------|--------|
| `POST /api/paymentWebhookReq`, no auth | `domain` | allowed |
| `POST /api/save-config`, `AUTH` has `a` | `cp` | allowed |
| `POST /api/pay`, `AUTH` has `companyId` | `portal` | allowed |
| `POST /api/save-config`, `AUTH` has `companyId` | `portal` | 401 (not a portal route) |
| `POST /api/pay`, no auth | `domain` | 401 (not a public route) |
| Unlisted route, any platform | any | 401 |

Rules:
- **Deny by default.** A route must be listed under the caller's platform to be reachable.
- **Register the protection middleware first**, before all route handlers.
- **Dynamic paths** (`/api/cached/:key`): list the prefix with `/*` (`/api/cached/*`) under the platforms that may call it. Matching is on the real request path, not the route pattern.
- **Public = the `domain` list.** Exact-match paths only, no wildcards.
- **Webhooks must authenticate another way**, e.g. verify the provider's signature inside the handler.
- **Log rejections** (path and platform) but never log tokens or the full `AUTH`.
- If a route is shared by two platforms, list it under both.
- Adding a section or route means adding it to `ROUTES`.
- `detectPlatform()` takes the request-scoped auth (`c.env?.meta?.auth`) as an argument. Don't read `process.env.AUTH` inside it: that is process-global, not per request.

---

## Vue Integration

```javascript
try {
  const { data } = await this.axiosGlobal.get(`${this._api}/sf/${this.appId}/users/123`)
} catch (err) { this.throwError(err) }
```

---

## Legacy vs Router Mode

| Legacy | Router |
|--------|--------|
| `POST /{scriptId}/{fn}` | `ANY /api/cp/sf/{appId}/*` |
| `(params, meta)` args | Web Request/Response |
| Any script name | Must be `index` |

Legacy scripts continue to work. Router mode is opt-in via `export const router = true`.
