# ConnexCS ScriptForge Migration Guide: Old to New Implementation

## Overview

This guide shows developers what changes they need to make to scripts written following the old ConnexCS official documentation to work with the new improved implementation.

---

## Class 4 Routing (Routes & DID)

**Old Pattern:**

```js
function main (data = {}) {
    // data.routing contains the same data you will find in the Logs
}
```

**New Pattern:**

```js
export function main(data = {}) {
    // data.routing contains the same data
}
```

**Changes Required:**
- Add `export` keyword

---

## Class 5 Programmable Voice

**Old Pattern:**

```js
async function main (data , ctx) {
    await ctx.answer();
}
```

**New Pattern:**

```js
import cxC5Server from 'cxC5Server';

export async function main(data) {
    const ctx = new cxC5Server(process.env.CORRELATION_ID);
    await ctx.answer();
}
```

**Changes Required:**
- Add `import cxC5Server from 'cxC5Server'` at top
- Add `export` keyword
- Remove `ctx` from parameters
- Initialize `ctx` inside function: `const ctx = new cxC5Server(process.env.CORRELATION_ID);`

---

## C4 Call Control (C4)

**Old Pattern:**

```js
const {C4} = require('cxCallControl');
async function main() {
    const c4 = await C4(['myServerName']);
    const registrations = await c4.registrations('7900');
}
```

**New Pattern:**

```js
import { C4 } from "cxCallControl";
export async function main() {
    const c4 = await C4(['myServerName']);
    const allRegistrations = await c4.registrations();
    const registrations = await c4.registrations('7900');
}
```

**Changes Required:**
- Add `export` keyword to `main` function
- Use ES module `import` instead of `require`

---

## C5 Call Control (C5)

**Old Pattern:**

```js
const {C5} = require('cxCallControl');
async function main() {
    const c5 = await C5(['am1fs1']);
    const callEmitter = await c5.originate(...);
}
```

**New Pattern:**

```js
import { C5 } from "cxCallControl";
export async function main() {
    const c5 = await C5(['am1fs1']);
    const callEmitter = await c5.originate(...);
}
```

**Changes Required:**
- Add `export` keyword to `main` function
- Use ES module `import` instead of `require`

---

## `cxOriginate` Outbound Calls

Use the `originate` function in `cxCallControl` instead of `cxOriginate`.

**Old Pattern:**

```js
const cxOriginate = require('cxOriginate');
async function main() {
    const call = await cxOriginate.originate(1234, 'myServerName', '441234567890', '1122334455', '160', {});
}
```

**New Pattern:**

```js
import { C5 } from "cxCallControl";
export async function main() {
    const c5 = await C5(['am1fs1']);
    const callEmitter = await c5.originate(1234, 'myServerName', '441234567890', '1122334455', '160', {});
}
```

**Changes Required:**
- Replace `cxOriginate` with `originate` from `cxCallControl`
- Keep the arguments in the same order. The parameter names changed, but their positions didn't: `(companyId, class4ServerAlias, internalDestination, cli, destinationNumber, vars)`
- Pass the PBX server names to `C5([...])`. With an empty list, `C5()` picks a random PBX server on the account
- Add `export` keyword to `main` function

---

## AI Call Control (AI)

**Old Pattern:**

```js
const {AI} = require('cxCallControl');
async function main() {
    const ai = await AI();
    const callEmitter = await ai.originate(...);
}
```

**New Pattern:**

```js
import { AI } from "cxCallControl";
export async function main() {
    const ai = await AI();
    const callEmitter = await ai.originate(...);
}
```

**Changes Required:**
- Add `export` keyword to `main` function
- Use ES module `import` instead of `require`

---

## cxJob Background Jobs

**Old Pattern:**

```js
const cxJob = require('cxJob');
async function main(data) {
    const job = await cxJob.add(...);
}
```

**New Pattern:**

```js
import cxJob from "cxJob";

export async function main(data) {
    const job = await cxJob.add(process.env.SCRIPTFORGE_ID, 'processJob', { items }, { attempts: 5 });
    return await job.result;
}

export async function processJob(data) {
    cxJob.setProgress(...);
    cxJob.setData(data);
}
```

**Changes Required:**
- Add `export` keyword to all functions (`main` and `processJob`)
- Use ES module `import` instead of `require`

---

## `cxUserspace` Data Storage (removed)

`cxUserspace` **isn't available** in the new ScriptForge runtime. Scripts that import it will fail to load.

**Old Pattern:**

```js
const { get, create, update, random, sql } = require('cxUserspace');
async function main() {
    const record = await get(...);
}
```

**Changes Required:**
- Remove the `cxUserspace` import
- Store simple values with [`cxKV`](#cxkv-key-value-storage) instead
- Read and write platform data through [`cxRest`](#cxrest-api-calls) instead

---

## cxPubSub Messaging

**Old Pattern:**

```js
const { subscribe, publish } = require('cxPubSub');
async function main() {
    await subscribe('myEvent', '1234', (data) => {});
}
```

**New Pattern:**

```js
import { subscribe, publish } from 'cxPubSub';
export async function main() {
    await subscribe('myEvent', '1234', (data) => {});
    await publish('myEvent', '1234', { my: 'data' });
}
```

**Changes Required:**
- Change `require` to ES module `import`
- Add `export` keyword to `main` function

---

## cxRest API Calls

**Old Pattern:**

```js
const cxRest = require('cxRest');
const api = cxRest.auth("api@test.com");

async function main() {
    const customers = await api.get('customer');
}
```

**New Pattern:**

```js
import cxRest from 'cxRest';

export async function main() {
    const api = cxRest.auth('your-api-token');
    const customers = await api.get('customer');
}
```

**Changes Required:**
- Change `require` to ES module `import`
- Keep calling `cxRest.auth(...)`. The default export is the `cxRest` class, not a function, so `auth(...)` on its own doesn't work
- Pass an API token to `cxRest.auth()` instead of an API user's email address. Email addresses are no longer accepted
- Add `export` keyword to `main` function

---

## cxKV Key-Value Storage

**Old Pattern:**

```js
const { kv, ko } = require('cxKV');
async function main(data) {
    await kv.set('hello', 'world');
}
```

**New Pattern:**

```js
import { kv, ko } from 'cxKV';
export async function main(data) {
    await kv.set('hello', 'world');
    const value = await kv.get('hello');
}
```

**Changes Required:**
- Change `require` to ES module `import`
- Add `export` keyword

---

## cxSend (Email & SMS)

**Old Pattern:**

```js
const { email, sms } = require('cxSend');
async function main(data) {
    await email({...});
}
```

**New Pattern:**

```js
import { email, sms } from 'cxSend';
export async function main(data) {
    await email({...});
    await sms('447870296546', 'Hello World!');
}
```

**Changes Required:**
- Change `require` to ES module `import`
- Add `export` keyword

---

## Database Queries with `knex` (removed)

Direct database access **isn't available** in the new ScriptForge runtime. `cxUserspace.knex()` no longer exists, and there is no `cxKysely` module.

**Old Pattern:**

```js
const cxUserspace  = require('cxUserspace');
async function main() {
    const db = await cxUserspace.knex({}, 'mydatabase');
}
```

**Changes Required:**
- Remove the `knex` call and the `cxUserspace` import
- Move the data to [`cxKV`](#cxkv-key-value-storage), or access it through [`cxRest`](#cxrest-api-calls)

---

## External Libraries (dayjs)

**New Pattern:**

```js
import dayjs from 'esm.sh/dayjs';

export function main() {
    return dayjs().format('YYYY-MM-DD HH:mm:ss');
}
```

---

## Event Polling

**Old Pattern:**

```js
async function main() {
    env.cxTest.on('countTo5');
    const results = [];
    setInterval(() => {
        const result = env.cxTest.poll('countTo5');
        if (result) results.push(...result)
    }, 100)
}
```

**New Pattern:**

```js
export async function main() {
    env.cxTest.on('countTo5');
    const results = [];
    setInterval(() => {
        const result = env.cxTest.poll('countTo5');
        if (result) results.push(...result)
    }, 100)
    return results;
}
```

**Changes Required:**
- Add `export` keyword

---

## Importing a Function From a Different File inside same App

**Old Pattern:**

**Previous  syntax to export function**

```js
// get_customer_record
function getCustomerRecord() {
  // your logic here
}
module.exports = { getCustomerRecord };
```

**Previous  syntax to import function**

```js
const { getCustomerRecord } = require('get_customer_record');

async function main() {
  return getCustomerRecord();
}
```

**New Pattern**

**Export**

```js
// get_customer_record
export function getCustomerRecord() {
  // your logic here
}
```

**Import**

```js
import { getCustomerRecord } from './get_customer_record';

export async function main() {
  return getCustomerRecord();
}
```

**Changes Required**:

* **Add the `export` keyword** in the fucntion.
* Replace `require` with `import` and use './' in starting of file name - Use ES module `import` instead of require.
* Remove `module.exports` and export functions directly.

> Notes
> - These patterns focus on the most common migration changes: switching to ES module imports, adding `export` to entry functions, and initializing services inside the function (instead of receiving context objects).<br>
> - When adding `import` statements that reference environment-provided libraries, follow the same exact import path used by the platform's runtime (case-sensitive).</br>
> - Test each script in a staging environment before promoting to production.

## AI-Assisted ScriptForge Migration

ConnexCS provides an AI-powered migration button to help convert code written in the legacy ScriptForge format into the new ScriptForge format.

When clicked, the button generates AI suggestions that guide and simplify the migration process by proposing updated syntax and structure based on the new format. This serves as an assistive tool, not an automatic conversion.

All AI-generated changes **must be reviewed and confirmed by the user** before acceptance to ensure correctness, security, and intended behavior.

<img src= "/apps/img/scmigrationbtn.png" style="border: 2px solid #4472C4; border-radius: 8px;">

Click `Accept Changes` if the you are satisfied with the result.

Click on `Edit Changes` if you notice anything incorrect or unexpected in your code, please review and update it accordingly.

An **AI Assistant** chat window will appear with the following options:

+ **Add context**: Lets you provide additional information to give more background to the AI.
This context is used to generate more accurate, relevant, and informed responses without changing the main content.

+ **Mode**: Select `Standard` for quicker results or `Expert` for more in-depth analysis.

<img src= "/apps/img/editwindow.png" style="border: 2px solid #4472C4; border-radius: 8px;">
