# ConnexCS Extension Author Guide

Vue 3 extensions for the ConnexCS Control Panel (CPaaS / Class 4+5 softswitch).

> **Key Resources:**
> - Docs: https://docs.connexcs.com
> - API spec: https://api-docs.connexcs.com (`/api-spec/v3`)
> - **Never invent endpoints** — verify all paths/verbs/responses against the spec.

---

## 1. Architecture

`App.vue` at the root is the entry point — it holds the root template, script, styles, and (optionally) i18n. Keep it thin: split larger features into components, utilities and services in their own folders and import them into `App.vue` (see **Code Organisation** in section 5). There is no `src/` directory (it's silently ignored). Multiple entry points can be registered in `backend/buttons.json` (it lives in the **backend** folder, not the frontend) by adding entries with different `path` values — see **buttons-json.md**.

**What you CAN do:**
- Widgets, settings panels, field renderers, pages, backend calls

**What you CANNOT do:**
- Router routes, nav changes, replacing host components
- Initialising Sentry, i18n, store, or router

### buttons.json — Registering Entry Points

Every extension ships a `backend/buttons.json` that controls where and how it appears in the ConnexCS panel — which area (Control Panel or Customer Portal), which placement within that area, which `.vue` file to load, and how it opens.

For the full field reference, all supported `area` values, and every valid `placement` per area, see **buttons-json.md**.

---

## 2. Backend / API

**Base URL (Control Panel Extensions):** Always use `this._api` (`'/api/cp'`) as the root for ConnexCS API calls:
```js
`${this._api}/endpoint`
```

For your own ScriptForge backend routes, build the path from `this._api` and `this.appId` (`${this._api}/sf/${this.appId}/route`). Other template types (Composition API / standalone) do not have `this._api` or `this.axiosGlobal` and use native `fetch()` with a relative URL — see **cxRouter.md**.

**HTTP Client:**
- Use `this.axiosGlobal` only — never `import axios`
- Authentication is handled by the host (cookie/JWT) — never set `Authorization` headers

**Pagination & Rate Limiting:**
- Use `_limit` and `_offset` query parameters
- Handle 429 (Too Many Requests) by backing off
- **Third-party APIs:** always route through ScriptForge, never call external origins from Vue

---

## 3. Host API Surface

The host injects these properties and methods into your component context:

| Property | Purpose |
|----------|---------|
| `this.axiosGlobal` | Pre-configured axios instance |
| `this.$store` | Vuex 4 store |
| `this.$router` / `this.$route` | Navigation (no new routes allowed) |
| `this.$t(key, params)` | i18n translations (optional — use only if the extension is multi-language) |
| `this.$i18n.locale` | Reactive current locale (optional, with i18n) |
| `this.$bus` | mitt event bus: `$on / $off / $emit` |
| `this.$message` | Toast notifications |
| `this.$confirm` | Confirmation dialogs |
| `this._api` | Base URL: `'/api/cp'` |
| `this.throwError(err)` | **Mandatory** — error reporting to host |
| `this.getCleanError(err)` | Format errors for user display |

### Standard API Call Pattern

Always follow this structure:

```js
async loadRows() {
  this.pending = true
  try {
    const { data } = await this.axiosGlobal.get(
      `${this._api}/cli`,
      { params: { _limit: 50 } }
    )
    this.rows = data
  } catch (err) {
    this.throwError(this.getCleanError(err))
  } finally {
    this.pending = false
  }
}
```

### Globally Registered Components

No imports needed — use directly in templates:

**Element Plus UI Kit:** `<el-button>`, `<el-form>`, `<el-input>`, `<el-table>`, `<el-dialog>`, `<el-select>`, etc.

**Charts:** `<chart>` (vue-echarts)

**Icons:** `<mdi icon="name-outline" size color type />` — prefer `-outline` variants

### Host Wrappers

**Grid Component:**
- **Use SR Grid (`@connexcs/sr-grid`) for every data grid** — not a plain table or data grid. Enable its column and filter side panel so users can pick columns and filter
- If you use the host's AG Grid wrapper instead — provide `gridOptions`, `columnDefs` (use `this.agGridSchema(schema)`), and `data`
- Never use AG Grid directly

**Form Components:**
- `<edit-layout>` + `<dynamic-field>` — schema-driven form rendering
- Extend `Edit/Logic.vue` for custom logic

### Schema Definition Format

Define field configurations like this:

```js
{
  name: 'pin',
  label: 'PIN',
  type: 'text',
  default: null,
  rules: [
    'digits',
    { max: 10, message: 'Max 10 chars.' }
  ],
  ag: { hide: true }  // AG Grid-specific overrides
}
```

**Supported types:** text, number, select, multiselect, boolean, date, textarea, password, json, code

**List sources:**
- Inline: `list: [{label, value}]`
- Dynamic: `list: { store: 'customer', path: '/management/customer/:value' }`

---

## 4. App.vue Context Prop (Control Panel Extensions)

Every Control Panel Extension receives these props:

| Prop | Type | Purpose |
|------|------|---------|
| `context` | Object | Host-injected page context (all fields optional — guard for absence) |
| `anvil_project_id` | String | The extension's own UUID — use it to build ScriptForge API paths |
| `ids` | Array | The rows the user selected in the grid. Only populated when the button sits on a grid placement with `min_select` / `max_select` set in `backend/buttons.json` |

Expose `anvil_project_id` as a computed so all methods can reference it consistently:

```js
props: {
	context: { type: Object, default: () => ({}) },
	anvil_project_id: { type: String, default: '' },
	ids: { type: Array, default: () => [] }
},
computed: {
	appId () { return this.anvil_project_id }
}
```

### Selected Grid Rows (`ids`)

When the user selects rows in a grid (for example an AG Grid list) and clicks your button, the host passes the selection in the `ids` prop. Keep `context.ids` as a fallback and normalise the entries into one shape, since an entry can be a plain id or a row object:

```js
computed: {
	resolvedIds () {
		return this.ids?.length ? this.ids : (this.context?.ids || [])
	},
	selectedRows () {
		return this.resolvedIds.map(entry => (entry && typeof entry === 'object')
			? { id: entry.id, did: entry.did }
			: { id: entry, did: entry })
	},
	canRun () {
		return !!(this.selectedRows.length && !this.running)
	}
}
```

- Use `selectedRows.length` to enable or disable the action button
- Guard for an empty selection — `ids` is `[]` when nothing is selected
- The `{ id, did }` shape in the example is specific to a DID grid; map to whatever fields your own grid provides

Backend calls then use `this.appId`:
```js
this.axiosGlobal.post(`${this._api}/sf/${this.appId}/my-route`, body)
```

**`context` fields** (all optional — guard for absence):

| Field | Present When |
|-------|-------------|
| `customerId` | On a Customer detail page |
| `carrierId` | On a Carrier detail page |
| `record` | Mounted as a sub-panel |
| `field`, `value`, `update(v)` | Used as a custom field renderer |
| `settings` | Extension settings have been configured |

---

## 5. Coding Standards

### ⚠️ NON-NEGOTIABLE — Auto-rejected on violation

#### Formatting

- **Options API** (Composition API only in `composables/`)
- TypeScript allowed (`<script lang="ts">`); avoid `any`
- **Tabs (4 spaces)** — no mixed indentation
- No trailing whitespace; empty lines must be truly empty
- No semicolons in JS/TS
- Space before `(` in function declarations

#### Logic

- **No debug output:** No `console.log`, `console.warn`, `console.info`, `alert()`, `confirm()`, `prompt()` — use `this.throwError` + Element Plus instead
- **Always log errors:** every `catch` block, in the frontend and the backend, must call `console.error` with a clear message and the error, so every failure can be traced. This is the only allowed `console.*` call
  ```js
  } catch (err) {
  	console.error('[loadRows] failed:', err)
  	this.throwError(this.getCleanError(err))
  }
  ```
- **Single responsibility per function:** Red flags include:
  - Function names with "and" or multiple verbs
  - `// Step 1`, `// Step 2` comments
  - Mixing `setTimeout` + `$nextTick` chains
  - Combining fetch + transform + UI in one function
- **No meaningless wrapper functions:** Bind directly (`@click="loadData"`) instead of wrapping
- **Clean imports:** Remove all unused variables and imports
- **No "handle" in function names:** name functions after what they do (`loadRows`, `saveNotes`), not `handleX`
- **Unit tests** for non-trivial logic

#### UI

- Use Element Plus components exclusively
- Icons: `<mdi icon="name-outline" />` — set color via `background-color` on `.mdi`, not the `color` attribute. Icons must never be left at the default black: always set a colour from the theme palette (and from the brand palette when the app has one, e.g. Siperb)
- **Fully responsive, always:** every screen, dialog and component must work from ~300px phones up to desktop. No fixed widths that cause horizontal scrolling; stack or reflow on small screens. Dialogs: about 80% width above 768px and about 88% below
- **Confirmation dialogs** (`this.$confirm`) for logout and for any destructive action such as clear-all or delete
- No `!important` in styles — use Element Plus CSS variables:
  - `--el-color-primary`
  - `--el-text-color-regular`
  - `--el-border-color`
  - `--el-bg-color`
  - (and others)
- Always use `<style scoped>`

#### Internationalization (i18n) — Optional

i18n is **optional**. Plain strings in the template are fine; only add translations when the extension needs to support more than one language. If you do use i18n:

- Wrap visible strings in `$t(...)` and namespace keys under your extension id:
  ```js
  $t('myExt.title')
  $t('myExt.buttonLabel')
  ```
- Use locale-aware formatting:
  ```js
  new Date(iso).toLocaleString(this.$i18n.locale)
  ```
- Define translations inline in `App.vue` via the `i18n` component option — no separate `lang/` files

#### Code Organisation

- Treat `App.vue` (frontend) and `backend/index.js` (backend) as **entry points**, not as the place for all the code
- **Frontend:** create separate components and organise them into folders such as `components/`, `utils/` and `services/`, then import them into `App.vue`
- **Backend:** put logic in utilities, services or route modules and import them into `index.js`
- For related functionality, prefer **extendable, reusable classes** over copy-pasted code

#### Configuration & Stored Values

- **Never hardcode** default or environment-specific values (URLs, IDs, keys, thresholds) in the code
- Tell the user where a value should live:
  - **Environment variables** — published together with the app
  - **cxRegistry** — does not need to be published with the app, so values can change without a release

#### Development Workflow

- If the user is actively working on the app, assume it is in **development mode**
- **Do not push, build or publish** unless the user explicitly says they want to publish. Development and testing do not need a publish; only publish or build when the user asks for it

#### Socket Messages

- A socket message can be **double-encoded** (JSON inside a JSON string), so one `JSON.parse` may return a string. If the parsed result is still a string, parse it again

---

## 6. Reference Example

A minimal but complete extension:

```vue
<template>
	<el-card
		v-loading="pending"
		class="cx-notes"
	>
		<template #header>
			<span>
				<mdi icon="note-text-outline" />
				Customer Notes
			</span>
		</template>

		<el-input
			v-model="notes"
			type="textarea"
			:rows="6"
			placeholder="Type notes…"
		/>

		<div class="cx-notes__actions">
			<el-button
				type="primary"
				:loading="saving"
				@click="save"
			>
				<mdi icon="content-save-outline" />
				Save
			</el-button>
		</div>
	</el-card>
</template>

<script>
export default {
	name: 'CustomerNotesApp',

	props: {
		context: {
			type: Object,
			default: () => ({})
		}
	},

	data () {
		return {
			pending: false,
			saving: false,
			notes: ''
		}
	},

	computed: {
		customerId () {
			return this.context.customerId
		}
	},

	watch: {
		customerId: {
			immediate: true,
			handler (id) {
				if (id) this.load(id)
			}
		}
	},

	methods: {
		async load (id) {
			this.pending = true
			try {
				const { data } = await this.axiosGlobal.get(
					`${this._api}/customer/${id}`
				)
				this.notes = data?.notes ?? ''
			} catch (err) {
				this.throwError(this.getCleanError(err))
			} finally {
				this.pending = false
			}
		},

		async save () {
			if (!this.customerId) return

			this.saving = true
			try {
				await this.axiosGlobal.patch(
					`${this._api}/customer/${this.customerId}`,
					{ notes: this.notes }
				)
				this.$message.success('Notes saved')
			} catch (err) {
				this.throwError(this.getCleanError(err))
			} finally {
				this.saving = false
			}
		}
	}
}
</script>

<style scoped>
.cx-notes__actions {
	margin-top: 12px;
	display: flex;
	justify-content: flex-end;
}
</style>
```

---

## 7. ScriptForge — Backend & Third-Party APIs

Use ScriptForge for:
- Custom backend logic that needs to access restricted APIs
- Secrets and environment variables
- Third-party API calls (never call external origins from Vue)

**How it works:**
- Scripts run server-side with Node.js
- A script named `index` with `export const router = true` becomes a Hono HTTP router
- How Vue calls the backend depends on the template type — Control Panel Extensions use `this.axiosGlobal` with the full SF path; other template types use native `fetch()` with a relative URL

### URL Mapping

The calling pattern differs by template type. See **cxRouter.md** for the full breakdown with examples for each.

### cxRegistry — Persistent Key-Value Storage

ScriptForge provides a built-in encrypted key-value store via the `cxRegistry` module — use it to persist tokens, UUIDs, credentials, and any state that must survive between requests.

For the full API — `get`, `set`, `delete`, `keys`, `list`, `listPublic`, and encryption options — see **cxRegistry.md**.

**Sensitivity:** Decide for every value whether it is sensitive before storing it.
- Sensitive values (tokens, passwords, API keys) must be stored with `{ sensitive: true }` so they are encrypted at rest.
- Third-party API tokens that scripts only need to *send* should use `visibility: 'proxy'`: write-only, never readable by a script, and used through the `__AUTH_<KEY>__` sentinel in a fetch header.
- **Confirm with the user:** whenever a cxRegistry value is about to be used (read, stored or displayed), ask the user whether it contains sensitive information before proceeding, and do not log or return sensitive values.

### Rules

- **Secrets via `cxRegistry`:** Store API tokens, credentials, and sensitive state using `set`/`get` from `cxRegistry` (with `sensitive: true` or `visibility: 'proxy'`) — not in frontend state or `process.env`
- **Never pass secrets from frontend** — only from ScriptForge backend

### Backend Routes

`backend/index.js` uses Hono as the HTTP framework, imported from `https://esm.sh/hono`. Every router must declare `export const router = true` and export the app instance by name.

**Common mistakes that break routing:**

| Mistake | Correct |
|---------|---------|
| Missing `export const router = true` | Always declare it at the top of `backend/index.js` |
| `export default app` | Use named export: `export { app }` |
| `import { Hono } from 'hono'` | Both `'hono'` (auto-replaced) and `'https://esm.sh/hono'` work; the examples use the full URL |

For route examples, error handling, status codes, and Zod-OpenAPI usage, see **cxRouter.md**.

---

## 8. Submission Checklist

Use this checklist before submitting your extension, and again at the end of every task before saying the work is done:

- [ ] Single entry point: `App.vue` at root, takes `context` prop
- [ ] No `@/...` imports; no custom router routes
- [ ] All endpoints verified against https://api-docs.connexcs.com
- [ ] All HTTP calls use `this.axiosGlobal` + `${this._api}/...` (Control Panel Extensions) or `fetch()` with relative URL (other template types)
- [ ] Pagination with `_limit` / `_offset` params; 429 backoff implemented
- [ ] All errors reported via `this.throwError(this.getCleanError(err))`
- [ ] No debug `console.*`, `alert()`, `confirm()`, or `prompt()`; `console.error` in every `catch` (frontend and backend)
- [ ] If i18n is used (optional): strings wrapped in `$t(...)` with namespaced keys, translations defined inline in the `i18n` component option
- [ ] Formatting: Tabs (4), no trailing spaces, no `;` in JS/TS, space before `(`
- [ ] No "handle" in function names; no single-call wrapper functions
- [ ] Element Plus + `<mdi>` for UI; CSS variables for theming; no `!important`
- [ ] `<style scoped>` on all stylesheets
- [ ] One responsibility per function
- [ ] Unit tests for non-trivial logic
- [ ] Third-party APIs routed through the backend with secrets stored in `cxRegistry`
- [ ] Works in development — nothing was pushed, built or published unless the user asked
- [ ] No hardcoded or fallback values (company ID, app ID, URLs); values live in env or `cxRegistry`
- [ ] No dummy or mock data, test code, or leftover debug logs
- [ ] Grids use SR Grid with the column/filter panel
- [ ] Fully responsive from ~400px up; icons coloured (not black)
- [ ] Logout and destructive actions (clear-all, delete) have a confirmation dialog
- [ ] `App.vue` and `index.js` kept thin; code split into components, utils and services
- [ ] Socket messages parsed defensively (double-encoded JSON)
- [ ] Sensitive values confirmed with the user and stored with `sensitive: true` or `visibility: 'proxy'`
