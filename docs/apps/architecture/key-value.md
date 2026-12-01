# Key Value Store

<details> <summary><strong>Document Metadata</strong></summary> <br>

<strong>Category</strong>: Applications Platform / Key-Value Store<br>
<strong>Audience</strong>: Engineers, Developers, Platform Integrators<br>
<strong>Difficulty</strong>: Intermediate<br>
<strong>Time Required</strong>: Approximately 15–20 minutes<br>
<strong>Prerequisites</strong>: Access to the ConnexCS Apps Platform IDE, familiarity with basic data-storage concepts (key-value pairs) and how your application will use lightweight state or lookup tables<br>
<strong>Related Topics</strong>: <a href="https://docs.connexcs.com/apps/architecture/database/">Databases – Types & Usage</a>, <a href="https://docs.connexcs.com/apps/architecture/scriptforge/">ScriptForge</a>, <a href="https://docs.connexcs.com/apps/architecture/cxKV/">cxKV API Reference</a><br>
<strong>Next Steps</strong>: Identify key-value data → create Store in IDE → define keys/values → access in app logic → document naming and retention rules<br>

</details>

## Introduction

A **Key-Value Store**, also known as a key-value database, is a simple and efficient type of database that uses a "key-value" pair format to store data.

It's like a giant dictionary where each key acts as a unique identifier for a specific piece of information (the value).

## Key-value Pairs

Each data item is stored as a pair of a unique key and its associated value.
Think of it like a dictionary entry with a word (key) and its definition (value).

The Key Value Store is globally synced. You can manage keys in the IDE, or read and write them from ScriptForge with the `cxKV` module.

## How to use the Key Value Stores

1. Login to your account.

2. Navigate to **IDE** :material-menu-right: `+` sign :material-menu-right: **Key Value Store**.

<img src= "/apps/img/key1.png" width="500" style="border: 2px solid #4472C4; border-radius: 8px;">

3. Enter the **Key**, **Value** and click on `Save`.

<img src= "/apps/img/key2.png" width="350" style="border: 2px solid #4472C4; border-radius: 8px;">

4. The created **Key Value** will be visible on the IDE panel under **Global :material-menu-right: Database :material-menu-right: Key Value Store** tab.

5. Click on your created **Key Value**.

<img src= "/apps/img/key3.png" style="border: 2px solid #4472C4; border-radius: 8px;">

6. Click on **load** to see the **value** you entered.

<img src= "/apps/img/key4.png" style="border: 2px solid #4472C4; border-radius: 8px;">

## Using the Key Value Store in ScriptForge

Import `kv` (for string values) or `ko` (for objects) from the `cxKV` module.

```js linenums="1"
import { kv, ko } from 'cxKV';

export async function main(data) {
	await kv.set('hello', 'world');
	await ko.set('record', { hello: 'world' });

	const a = await kv.get('hello');
	const b = await ko.get('record');

	return { a, b };
}
```

The `cxKV` module also provides atomic counters (`incr`), locks (`lock`), and functions to list keys and check storage usage and quota.

!!! info "API reference"
    For the full list of functions and parameters, see the [cxKV API reference](cxKV.md).
