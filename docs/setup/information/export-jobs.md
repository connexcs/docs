# Export Jobs

<details> <summary><strong>Document Metadata</strong></summary> <br>

<strong>Category</strong>: Developer → IDE → Jobs<br>
<strong>Audience</strong>: Developers, Engineers<br>
<strong>Difficulty</strong>: Intermediate<br>
<strong>Time Required</strong>: 10–15 minutes<br>
<strong>Prerequisites</strong>: ConnexCS account with access to the IDE, and a script that defines a job<br>
<strong>Related Topics</strong>: Jobs (Setup → Information → Jobs)<br>
<strong>Next Steps</strong>: Move your job functions into their own files, import them where the job is queued, and check the job's runs on the Jobs page.<br>

</details>

## Overview

A **job** runs a function in the background, such as sending an email or updating a server's state. You can now **export** a job's function and the **script ID** it runs under, and use them from another file.

- **Before:** The job's ID was used only internally, inside the same file. You couldn't export a job or reuse it elsewhere.
- **Now:** You can define the job's process function in one file, export it, and import it wherever the job is set up. You can also export the script ID, so another file can tell the job which script to run.

This keeps job logic in one place and lets several scripts share it.

### Step 1: Define and Export the Process Function

1. Create a separate file for the job's logic.

2. Define the function that does the job's work, for example `processJob`, and export it:

    ```js
    // process-job.js
    export async function processJob(job) {
      // Do the job's work here.
      return {
        // Add the keys the job's result needs.
      };
    }
    ```

3. Return the result the job should store. You may need to add a key to the result, depending on what the job produces. The result appears in the job's **Return Value** on the Jobs page.

### Step 2: Import the Function Where the Job Runs

1. Open the file where the job is set up.

2. Import the process function:

    ```js
    import { processJob } from './process-job.js';
    ```

3. Pass `processJob` to the job instead of defining the function inline.

### Step 3: Get the Script ID With `scriptForId`

Importing the function isn't enough on its own. The job also needs to know which script to run, so you pass it the script's ID.

1. Call `scriptForId` to get the ID of the script that contains the job.
2. Pass that ID to `cxJob.add`, together with the name of the exported process function.

> **Note:** Jobs in the current IDE still need the script UUID. Always get it from `scriptForId` rather than hard-coding it.

**process-job.js** (from Step 1)

```js
import { set } from 'cxRegistry'

export async function processJob ({ resultKey, startedAt }) {
  const finishedAt = Date.now()

  const result = {
    done: true,
    startedAt,
    finishedAt,
    latencyMs: finishedAt - startedAt
  }

  await set(resultKey, result) // lets main() read the result back
  return result                // shown as Return Value on the Jobs page
}
```

**queue-job.js**

```js
import cxJob from 'cxJob'
import { get } from 'cxRegistry'
import { scriptForId } from 'cxScript'            // ASSUMPTION: module name
import { processJob } from './process-job.js'

export const QUEUE = true
export { processJob }                             // ASSUMPTION: the job is found by its exported name

export async function main () {
  const resultKey = `queue-test.${Date.now()}`
  const scriptUUID = await scriptForId()          // ASSUMPTION: no argument = current script

  await cxJob.add(scriptUUID, 'processJob', {
    resultKey,
    startedAt: Date.now()
  })

  for (let i = 0; i < 30; i++) {
    const result = await get(resultKey)
    if (result) return result
    await new Promise(resolve => setTimeout(resolve, 500))
  }

  throw new Error('Timed out waiting for job')
}
```

### Step 4: Use the Script ID in Another File

If another file needs a script's ID, import `SCRIPT_ID` from that script, the same way you imported `processJob`. Here `./script-id.js` is the script whose ID you need.

```js
import { SCRIPT_ID } from './script-id.js'

export async function main () {
  return SCRIPT_ID
}
```

Run the script and check that the script ID is returned.

To use the imported ID in a job, pass it to `cxJob.add` instead of calling `scriptForId()` in the same file:

```js
await cxJob.add(SCRIPT_ID, 'processJob', { resultKey, startedAt: Date.now() })
```

### Step 5: Check the Job Runs

1. Navigate to **Setup :material-menu-right: Information :material-menu-right: Jobs**.

2. Open the job's queue tab and find the job by **Added At**.

3. Check **State**, **Failed Reason**, and **Return Value** to confirm the imported function ran and returned what you expected.

## Example

The **Spam Score** feature uses a job and a queue function defined in a single file. Using the pattern above, you could move the job's process function into its own file, export it, and import it where the queue is set up.

## Best Practices

- **Keep each job's process function in its own file** so several scripts can share it.
- **Always pass the script ID** with `scriptForId`; an imported function won't run without it.
- **Return a clear result** from the process function, so the job's **Return Value** on the Jobs page is easy to read.
- **Test the job after moving it** and check its run on the Jobs page.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The job doesn't run after importing the function | Check that you also passed the script ID from `scriptForId`. |
| `scriptForId` isn't recognised | Check that you're using the current IDE; the UUID concept was removed from the older IDE. |
| The import fails | Check the file path and that the function is exported by name. |
| The job's **Return Value** is missing a key | Add the key to the object the process function returns. |

## Summary

You can now define a job's process function in one file, export it, and import it where the job runs. Pass the script ID from `scriptForId` so the job knows which script to run, and export that ID when another file needs it. Check each job's runs on the **Jobs** page.
