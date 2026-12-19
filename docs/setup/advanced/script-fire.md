# Script Fire

<details> <summary><strong>Document Metadata</strong></summary> <br>

<strong>Category</strong>: Setup & Configuration → Advanced Settings → Script Fire<br>
<strong>Audience</strong>: Developers, Engineers, Administrators<br>
<strong>Difficulty</strong>: Intermediate<br>
<strong>Time Required</strong>: 15–30 minutes<br>
<strong>Prerequisites</strong>: ConnexCS account with access to the Setup → Advanced section; basic knowledge of JavaScript<br>
<strong>Related Topics</strong>: <a href="https://docs.connexcs.com/apps/architecture/scriptforge/">ScriptForge Architecture</a>, <a href="https://docs.connexcs.com/apps/architecture/scriptforge-migration/">ScriptForge Migration Guide</a>, <a href="https://docs.connexcs.com/apps/architecture/livetranscription/">Live Transcription via WebSocket</a><br>
<strong>Next Steps</strong>: Attach your script to a route, a Class 5 destination or an app, and monitor it from the Console<br>

</details>

**Setup :material-menu-right: Advanced :material-menu-right: Script Fire**

## Overview

**Script Fire** is the ConnexCS serverless scripting platform. It replaces **ScriptForge**. Use it to write small JavaScript functions that run on ConnexCS servers, for example to customise call routing, control Class 5 calls, call the ConnexCS API, send emails and SMS, or run scheduled jobs.

You write, run and debug your scripts in the built-in editor, with live console output and ready-made code snippets to get started quickly.

!!! info "Moving from ScriptForge"
    Scripts written for ScriptForge may need small changes, such as using ES module imports and exporting your entry function. See the [ScriptForge Migration Guide](https://docs.connexcs.com/apps/architecture/scriptforge-migration/).

### Key Principles

* **No state between runs**: Global variables are reset each time a script runs. Store anything that must persist in the key-value store (`cxKV`) or a database.
* **Keep scripts fast**: Move slow or heavy work to the background job queue (`cxJob`).
* **ES modules**: Scripts use ES module syntax. Any exported function can be run.

## Create a Script

1. Go to **Setup :material-menu-right: Advanced :material-menu-right: Script Fire**.
2. Click **:material-plus:**.
3. Fill in the fields described below.
4. Click **`Save`**.

The script opens in the [Script Fire editor](#script-fire-editor).

<img src= "/setup/img/scriptfire1.png" style="border: 2px solid #4472C4; border-radius: 8px;">

### Script Fields

| Field | Description |
| --- | --- |
| **Name** | A name for the script. Required. |
| **App** | Links the script to an app on your account. Leave it empty for a standalone script. |
| **Type** | The type of script, for example **App+**. |
| **Language** | The language the script is written in, for example **JavaScript**. |
| **Timeout** | The maximum time, in seconds, the script can run before it's stopped. |
| **Processes** | The number of processes that can run the script at the same time. |
| **Active** | Turn on to allow the script to run. |
| **Async** | Turn on to run the script asynchronously. |
| **Public** | Turn on to allow the script to be called publicly. |
| **Class 5 Destination** | The Class 5 destination (for example, an extension) that runs this script when called. |
| **PBX Server** | The Class 5 (PBX) server that runs the script, for example `pbx.connexcs.com`. |
| **Global Routing Priority** | When the script runs as part of global routing: **Run First** or **Run Last**. |
| **CRON** | A CRON expression to run the script automatically on a schedule. Leave it empty if the script doesn't need a schedule. |

!!! tip "Editing the configuration later"
    Click **Edit Config** in the editor to change any of these fields after the script is created.

## Script Fire Editor

The editor shows the script's code on the left, the **Response** panel on the right, and the **Console Output** at the bottom. The bar at the top shows the script's **Type**, **Language**, **Timeout** and whether it's **Active**.

<img src= "/setup/img/scriptfire2.png" style="border: 2px solid #4472C4; border-radius: 8px;">

### Toolbar

| Button | Description |
| --- | --- |
| **`Back`** | Returns to the Script Fire list. |
| **`Run`** | Runs the script. |
| **`Hide Response`** / **`Response`** | Hides or shows the Response panel. |
| **`Hide Console`** / **`Console`** | Hides or shows the Console Output. |
| **`Code Snippet`** | Opens the [Code Snippets](#code-snippets) library. |
| **`Edit Config`** | Opens the script's configuration to edit its [fields](#script-fields). |
| **`Save`** | Saves your changes to the code. |
| **`Copy Code`** | Copies the script's code to the clipboard. |
| **:material-refresh:** | Reloads the script. |
| **:material-help-circle-outline:** | Opens help. |

### Write a Script

Scripts use ES module syntax. Export the function you want to run:

```javascript
export async function main(data, meta) {
  console.log('test')
  return 'Hello World'
}
```

Each exported function receives two arguments:

* **`data`**: The request body, query parameters or other data passed to the script.
* **`meta`**: Information about the request.

### Run a Script and View the Response

1. In **Function**, enter the name of the exported function to run, for example `main`.
2. Click **`Run`**.

The **Response** panel shows the result:

* **Response**: The status (for example **Success · HTTP 200**), how long the script took to run, the function that ran, and the value it returned.
* **Vars**: The variables available to the script.
* **Docs**: Documentation for the script.

### Console Output

The **Console Output** shows live debug output from every run of the script, such as messages from `console.log()`, each with a timestamp. **Process Complete** marks the end of each run.

* Click **Filter** to show only matching lines.
* Click **Clear** to empty the console.

## Code Snippets

Click **`Code Snippet`** to open a library of ready-made examples. Use **Search snippet...** to find one, then select it to use it in your script.

<img src= "/setup/img/scriptfire3.png" style="border: 2px solid #4472C4; border-radius: 8px;">

| Snippet | What it does |
| --- | --- |
| **Class 5 Programmable Voice Application** | Answers a call, plays an IVR prompt to collect digits, and bridges the call. |
| **Class 5 Account Jump (Pinless Calling Support)** | Identifies a customer by their CLI so they can call without entering a PIN. |
| **Uses cxRest to authenticate and fetch customer data from the ConnexCS API** | Shows how to authenticate with the ConnexCS API and read customer data. |
| **Add Custom SIP Headers to Outbound Call** | Adds custom SIP headers, such as a timestamp, to the outbound call. |
| **ASRPlus Pre-Check for Faster Call Failure** | Checks the dialled number with ASR+ and fails the call early if the number is invalid. |
| **Enforce calling schedules based on the day of the week and time** | Allows or blocks calls based on the day and time. |
| **Send an email** | Sends an email using a template. |
| **Random CLI from DID** | Sets the outgoing CLI to a random DID belonging to the customer. |
| **Choose a random CLI from a range of number ranges passed in as a variable** | Sets the outgoing CLI to a random number from the ranges you provide. |
| **Add a job to ScriptForge job queue** | Adds a job to the background job queue. |
| **PIN Verification** | Asks the caller for a PIN and checks it before continuing. |
| **Simple Greeting** | Greets the caller, using their CLI from the SIP header. |
| **Customer Credit Balance Announcer Using SIP users** | Reads out the customer's credit balance to the caller. |

<img src= "/setup/img/scriptfire4.png" style="border: 2px solid #4472C4; border-radius: 8px;">

## Available Modules

Script Fire includes built-in modules for common tasks:

| Module | Use it to |
| --- | --- |
| `cxCallControl` | Control Class 4 and Class 5 calls, originate calls and manage queues. |
| `cxC5Server` | Control live Class 5 calls, including media, text-to-speech, IVR, recording and transcription. |
| `cxJob` | Add work to the background job queue. |
| `cxKV` | Store data in a globally synced key-value store, with optional expiry. |
| `cxPubSub` | Send and receive real-time messages. |
| `cxRest` | Call the ConnexCS API with authentication. |
| `cxSend` | Send emails and SMS. |
| `cxWebSocket` | Open WebSocket connections for real-time communication. |

You can also use third-party npm libraries through [esm.sh](https://esm.sh), with no installation needed. For full details, see [ScriptForge Architecture](https://docs.connexcs.com/apps/architecture/scriptforge/).