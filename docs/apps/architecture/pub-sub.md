# Pub/Sub Bus

<details> <summary><strong>Document Metadata</strong></summary> <br>

<strong>Category</strong>: Applications Platform / Messaging<br>
<strong>Audience</strong>: Engineers, Developers, DevOps & Integration Teams<br>
<strong>Difficulty</strong>: Beginner to Intermediate<br>
<strong>Time Required</strong>: 15–20 minutes<br>
<strong>Prerequisites</strong>: Access to the ConnexCS Apps IDE and familiarity with ScriptForge<br>
<strong>Related Topics</strong>: <a href="https://docs.connexcs.com/apps/architecture/cxPubSub/">cxPubSub API Reference</a>, <a href="https://docs.connexcs.com/apps/architecture/cxWebSocket/">cxWebSocket API Reference</a>, <a href="https://docs.connexcs.com/apps/architecture/scriptforge/">ScriptForge</a><br>
<strong>Next Steps</strong>: Choose channel names and event IDs for your application, then use <code>publish</code> and <code>subscribe</code> from <code>cxPubSub</code> in your ScriptForge scripts<br>

</details>

## Introduction

A **Pub/Sub** bus, short for **Publish/Subscribe** bus, is a messaging system that enables asynchronous communication between different parts of an application or system. It functions like a central communication hub where:

* **Publishers**: Emit events or messages containing information about something that happened (for example, a user logged in, a product was purchased, a sensor detected a change).

* **Subscribers**: Register to receive specific types of events. They're notified and receive the published messages whenever an event relevant to their interests occurs.

The `cxPubSub` module provides Pub/Sub in ScriptForge. Publishers and subscribers communicate through a named **channel** and an **event ID**. A subscriber can listen for one event ID, or use `'*'` to receive every event on the channel.

For the full list of functions and parameters, see the [cxPubSub API reference](cxPubSub.md).

## Example: Server Side Chat Application

This example combines `cxPubSub` with [`cxWebSocket`](cxWebSocket.md) to relay chat messages between every client connected to the same chat room.

Before you start, set the script's **App Type** to **App+** in the script settings. App+ supports persistent WebSocket connections and the `cxWebSocket` and `cxPubSub` modules.

```js linenums="1"
import { subscribe, publish } from 'cxPubSub';
import * as socket from 'cxWebSocket';

export async function main(data) {
	const room = data.room || 'lobby';

	// Forward every message published to this room to the connected client
	await subscribe('chat', room, (message) => socket.send(message));

	// Publish every message the client sends to the room
	socket.on('data', async (event) => {
		// Router WebSockets put the message in event.data.
		// Function WebSockets put the message fields on the event itself.
		const { eventId, ...fields } = event;
		const message = 'data' in event ? event.data : fields;
		await publish('chat', room, message);
	});

	// Keep the connection open until the client disconnects
	return await socket.waitForClose();
}
```

Thus, this code:

1. Imports the `cxPubSub` and `cxWebSocket` modules.
2. Subscribes to the `chat` channel for the chosen room, and forwards each message to the client over the WebSocket.
3. Listens for incoming messages on the WebSocket and publishes them to the `chat` channel, so every other subscriber in the same room receives them.
4. Keeps the WebSocket open until the client disconnects.
