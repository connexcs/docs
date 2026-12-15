# Jobs

<details> <summary><strong>Document Metadata</strong></summary> <br>

<strong>Category</strong>: Setup & Configuration → Information → Jobs<br>
<strong>Audience</strong>: Administrators, Engineers, Support Team<br>
<strong>Difficulty</strong>: Beginner<br>
<strong>Time Required</strong>: 5–10 minutes<br>
<strong>Prerequisites</strong>: ConnexCS account with permission to access Setup → Information → Jobs<br>
<strong>Related Topics</strong>: CDR Heuristics (Management → Report → CDR Heuristics), Packages (Setup → Config → Packages)<br>
<strong>Next Steps</strong>: Use the Jobs page to confirm whether a background job ran, when it ran, and why it failed. When contacting support about a job, send its ID and the <strong>Copy JSON</strong> output.<br>

</details>

**Setup :material-menu-right: Information :material-menu-right: Jobs**

## Overview

**Jobs** is a read-only monitor of the background work your account queues up, such as outgoing emails and SMS. Use it to check whether a job ran, when it ran, and why it failed.

- Each job belongs to a **queue** (for example, *Send*). Every queue has its own tab.
- You can't create, edit, retry, or delete jobs on this page. The system creates jobs when something triggers them.
- Jobs replaces the older **Jobs (Old)** page, which is still listed beside it for now.

### Step 1: Open the Jobs Page

1. Navigate to **Setup :material-menu-right: Information :material-menu-right: Jobs** in the **Control Panel** (address `/setup/information/job3`). <br><img src="/setup/img/newjobs1.png" alt="ConnexCS Jobs page showing the queue tabs, Search box, and jobs list" style="border: 2px solid #4472C4; border-radius: 8px;"></br>

2. Select a queue tab across the top. The first queue opens by default.

3. Type in **Search** to filter that queue. The list updates as you type.

4. Click **:material-refresh:** (refresh) to fetch the latest jobs. Switching tabs reuses what was already loaded, so refresh when you need current data. <br><img src="/setup/img/newjobs2.png" alt="ConnexCS Jobs search and refresh" style="border: 2px solid #4472C4; border-radius: 8px;"></br>

5. Click a job's **ID** to open its details window. The header shows the job name, a coloured state badge, and the job number (for example, `ds_set_state`, **failed**, `#27114`). The window has five tabs:

    === "Overview"

        The **Overview** tab summarises the job in five panels.

        | Panel | Fields | What it shows |
        |---|---|---|
        | Job Info | Queue, Name, State, Priority, Progress, Seq | Which queue and kind of job this is, its current state, its priority (`0` when none is set), and how far it got as a percentage. |
        | Timing | Added At, Process At, Processed At, Finished At, Locked Until | When the job was queued, when it became eligible to run, when it started and finished, and when any current lock expires. Times are shown in your time zone. |
        | Attempts | Attempts Made, Attempts Started, Delay (ms), Processed By | Attempts used out of the maximum (for example, `4 / 4`), how many times a worker picked the job up, any delay before it ran, and the worker that ran it. |
        | Scheduling & Locks | Lock Token, Stalled Count, Stalled Marked, Dedup ID, Scheduler ID | Lock and stall details, plus the de-duplication key and the schedule that created the job, if any. A dash means the value isn't set. |
        | Failure | Failed Reason, Deferred Failure, Stacktrace | Appears when the job failed. **Failed Reason** gives the error message, and **Stacktrace** lists the technical error for each failed attempt. |

        In the example, the `ds_set_state` job on the **c4** queue failed with `10 Failed to Complete` after using all 4 of its attempts, so it won't run again.

        <img src="/setup/img/newjobs3.png" alt="Job details window showing the Overview tab with Job Info, Timing, Attempts, Scheduling and Locks, and Failure panels" style="border: 2px solid #4472C4; border-radius: 8px;">

    === "Data"

        The **Data** tab shows the input the job was given. It has two sub-tabs:

        - **Overview**: A structured summary of the input. For **Send** jobs this shows To, Template, Subject, and Account ID. For other queues, it shows **No structured overview available for this data**.

            <img src="/setup/img/newjobs4.png" alt="Data tab Overview sub-tab showing No structured overview available for this data" style="border: 2px solid #4472C4; border-radius: 8px;">

        - **Raw JSON**: The full input as JSON. In the example, the C4 job's data includes the `type`, `group`, and target `state`, and a `result` entry for each server with any `error` it returned (here, `JSON-RPC 404: destination not found`).

            <img src="/setup/img/newjobs5.png" alt="Data tab Raw JSON sub-tab showing the job input with the server result and error message" style="border: 2px solid #4472C4; border-radius: 8px;">

    === "Options"

        The **Options** tab shows the settings the job ran with, as JSON. In the example, `attempts: 4` allows four tries, and `backoff` waits a fixed 100 ms between them.

        <img src="/setup/img/newjobs6.png" alt="Options tab showing backoff type fixed, delay 100, and attempts 4" style="border: 2px solid #4472C4; border-radius: 8px;">

    === "Return Value"

        The **Return Value** tab shows what the job produced. It has two sub-tabs:

        - **Overview**: A structured summary of the result. For **Send** jobs this shows the mail server's response, with **Envelope**, **Recipients**, and **EHLO** details. For other queues, it shows **No structured overview available for this return value**.

            <img src="/setup/img/newjobs7.png" alt="Return Value tab Overview sub-tab showing No structured overview available for this return value" style="border: 2px solid #4472C4; border-radius: 8px;">

        - **Raw JSON**: The full result as JSON. A failed job produces no result, so it shows an empty object (`{}`).

            <img src="/setup/img/newjobs8.png" alt="Return Value tab Raw JSON sub-tab showing an empty object" style="border: 2px solid #4472C4; border-radius: 8px;">

    === "Raw JSON"

        The **Raw JSON** tab shows the whole job record in one place: `queue`, `id`, `seq`, `name`, `state`, `data`, options, results, and timings.

        <img src="/setup/img/newjobs9.png" alt="Raw JSON tab showing the complete job record" style="border: 2px solid #4472C4; border-radius: 8px;">

    Click **Copy JSON** at the bottom of any tab to copy the whole job to your clipboard, or **Close** to return to the list.

!!! Note "Search, sorting, and refresh apply to the open tab only."

### Step 2: Select a Queue Tab

Each tab across the top is one queue: **C4**, **Cdr-heuristics**, Cron**Cron-package**, and **Send**. **The server sends the list of queues, so an account may see more or fewer tabs.**

<img src="/setup/img/newjobs10.png" alt="Different Jobs" style="border: 2px solid #4472C4; border-radius: 8px;">

| Tab | What it holds | Where the work starts |
|---|---|---|
| `C4` | Background tasks for Class 4 switching. | The switch and routing setup. |
| `Cdr-heuristics` | CDR Heuristics report runs: Metrics, Modalities, Convergence, and Anomalies. | **Management :material-menu-right: Report :material-menu-right: CDR Heuristics**, limited to 20 reports a day. |
|`Cron-dns`| Scheduled, recurring DNS tasks.|**Setup :material-menu-right: Settings :material-menu-right: DNS**.|
| `Cron-package` | Scheduled, recurring tasks for packages. | **Setup :material-menu-right: Config :material-menu-right: Packages**. |
| `Send` | Outgoing messages, mainly emails the system sends on your behalf. | The feature that sends the email or SMS. |

The **Send** tab is the only tab with extra columns and a structured view in the details window. The **C4**, **Cdr-heuristics**, and **Cron-package** tabs show the standard columns only, and their **Data**, **Options**, and **Return Value** appear as `raw JSON`.

### Step 3: Read the Jobs List

The list shows the newest jobs first, sorted by **Added At**. Columns marked *Hidden* can be switched on from the grid's column menu. <br><img src="/setup/img/newjobs11.png" alt="Jobs grid column menu showing the available columns" style="border: 2px solid #4472C4; border-radius: 8px;"></br>

On the **Send** tab, the **Name** column shows an **Email** (blue) or **SMS** (green) badge. The **Email** column lists the recipient address, with several recipients separated by commas, and the **Subject** column shows the email's subject line.

!!! Note "Email and Subject are filled only for email jobs. You can read and search on them, but the column filter and column sort don't apply to them."

#### Column Reference

The column menu groups every available column under the headings below. Select or clear a column to show or hide it in the grid.

**Basics**

| Field | What it means |
|---|---|
| **ID** | The job's unique number in its queue. Click it to open the job's details. |
| **Seq** | A sequence number used to order jobs. |
| **Queue** | The queue the job belongs to: Send, C4, Cdr-heuristics, Cron-dns, or Cron-package. Each tab is already one queue, so this column usually repeats the same value. |
| **Name** | The kind of job, such as Email or SMS. |
| **State** | Where the job is in its life: Created, Active, Completed, Retry, Failed, Expired, or Cancelled. |
| **Priority** | Which jobs run first. A lower number means higher priority, and 0 means no priority was set. |
| **Progress** | How far the worker has got, usually as a percentage. |
| **Processed By** | The name of the worker that ran the job. |

**Data**

| Field | What it means |
|---|---|
| **Data** | The input the job was given. For an email, that's the recipient, template, subject, and account. |
| **Options** | The settings the job was created with, such as attempts, backoff, delay, priority, and clean-up rules. |

**Retry**

| Field | What it means |
|---|---|
| **Delay (ms)** | How long the job waits, in milliseconds, before it can run. This can be an initial delay or a retry backoff. |
| **Max Attempts** | The most tries the job is allowed. |
| **Attempts Made** | How many attempts have been used. When this reaches Max Attempts, the job goes to Failed instead of Retry. |
| **Attempts Started** | How many times a worker picked the job up. This can be higher than Attempts Made if a run was cut off, for example when a worker crashed. |
| **Stalled Count** | How many times the job stalled: its worker stopped renewing the lock and the job had to be taken back. Stalling too often makes the job fail. |
| **Stalled Marked** | Whether the stalled-job check has flagged the job as possibly stalled right now. |

**Result**

| Field | What it means |
|---|---|
| Return Value | What the job produced. For an email, this is the mail server's reply, where 250 means it was accepted. |
| Failed Reason | The error message from the last failed attempt. |
| Stacktrace | The technical error trace from each failed attempt, mainly useful to developers and support. |
| Deferred Failure | A failure saved to be applied later, typically when a child job it depends on has failed. |

**Dates**

| Field | What it means |
|---|---|
| **Added At** | When the job was queued. The list is sorted by this, newest first. |
| **Process At** | The earliest time the job may run, which is Added At plus any delay. |
| **Processed At** | When a worker started the job. |
| **Finished At** | When the job completed or finally failed. |

**Lock** (which worker is holding the job right now)

| Field | What it means |
|---|---|
| **Lock Token** | An ID for the worker that currently holds the job, so no other worker runs it at the same time. |
| **Locked Until** | When that lock runs out. The worker keeps renewing it, and if it runs out, the job is treated as stalled. |

**Relations** (links to other jobs)

| Field | What it means |
|---|---|
| **Dedup ID** | A de-duplication key. While a job with this key exists, new jobs with the same key are ignored. |
| **Scheduler ID** | The recurring schedule that created the job, such as cron-style package tasks. |
| **Parent Queue** | The queue of the parent job, if this job is part of a group of linked jobs. |
| **Parent ID** | The parent job's ID. |
| **Parent Key** | The parent's full reference, combining its queue and ID. |
| **Pending Deps** | Child jobs that haven't finished yet. A parent job waits until this is empty. |

**Data** (email details)

| Field | What it means |
|---|---|
| **Email** | The recipient address of an email job. Several recipients are listed comma-separated. Other jobs show a dash. |
| **Subject** | The subject line of an email job. Other jobs show a dash. |

!!! Note "The column menu is the same on every queue tab. Email and Subject are selected by default only on the **Send** tab; on other tabs they're cleared because those jobs have no email details."

### Step 4: Understand Job States

Every job shows one of seven states, colour-coded in the list and the details window. A failing job moves to **Retry** and runs again until **Attempts Made** reaches **Max Attempts**; only then is it marked **Failed**.

| State | Colour | Meaning |
|---|---|---|
| **Created** | Grey | Queued, waiting to run. |
| **Active** | Blue | Running now. |
| **Completed** | Green | Finished successfully. |
| **Retry** | Orange | Failed an attempt; will run again. |
| **Failed** | Red | Failed with no attempts left. |
| **Expired** | Red | Stopped because it ran out of time. |
| **Cancelled** | Grey | Stopped before it finished. |

### Step 5: View Job Details

1. Click a job's **ID**, or any **View** link, to open the details window. The header shows the job name, a coloured state badge, and the job number. <br><img src="/setup/img/newjobs3.png" alt="Job details window showing the Overview, Data, Options, Return Value, and Raw JSON tabs" style="border: 2px solid #4472C4; border-radius: 8px;"></br>

2. Use the tabs to review the job:

    | Tab | What it shows |
    |---|---|
    | Overview | Job info (queue, state, priority, progress), timing, attempts, locks, and scheduling. A **Failure** block appears when the job failed, with the reason and stacktrace. A **Dependencies** block appears when the job belongs to a parent job. |
    | Data | The job's input. For email jobs: recipient, template, subject, and account. An **HTML** sub-tab previews the email as it was sent. **Raw JSON** shows everything. |
    | Options | The settings the job ran with, as JSON. |
    | Return Value | The result. For email jobs: the mail server's response (green when accepted), message ID, size, and timings. Sub-tabs show the **Envelope**, **Recipients** (accepted and rejected addresses), and the server's **EHLO** capabilities. |
    | Raw JSON | The whole job record. |

3. Click **Copy JSON** at the bottom of the window to copy the whole job to your clipboard. Paste it into a support ticket when you need help with a job.

For **Send** jobs, the details window gives the most detail of any queue:

- **Data :material-menu-right: Overview** shows To, Template, Subject, and Account ID.
- **Data :material-menu-right: HTML** previews the email exactly as it was rendered.
- **Return Value :material-menu-right: Overview** shows the mail server's reply. A response starting with **250** (green) means the server accepted the message; anything else is red.
- **Return Value :material-menu-right: Recipients** splits addresses into **Accepted** and **Rejected**, so you can see which one bounced.
- **Return Value :material-menu-right: Envelope** and **EHLO** show the sending address and the mail server's capabilities, for support investigations.

### Step 6: Investigate an Email That Didn't Arrive

1. Open the **Send** tab and type the recipient's address in **Search**. Click **:material-refresh:** if the email went out in the last few minutes.

2. Find the job by **Added At** and check its **State**:

    - **Completed**: The mail server took the job. Go to step 3.
    - **Retry** or **Active**: The job is still being worked on. Check back shortly.
    - **Failed**: Read **Failed Reason**, then open the job's **Overview** tab for the full failure detail and attempts used.

3. Click the job's **ID** and open **Return Value :material-menu-right: Overview**. A green response starting with **250** means the mail server accepted the message.

4. Open **Return Value :material-menu-right: Recipients**. An address under **Rejected** was refused by the mail server; check it for typos or a full or closed mailbox.

5. Open **Data :material-menu-right: Overview** to confirm the To address and Subject are what you expected, and **Data :material-menu-right: HTML** to see the email as it was sent.

6. If the server accepted the email but the recipient still can't find it, it was delivered onward; ask them to check spam or quarantine. For support, copy the job with **Copy JSON** and send it with the job ID.

!!! Note "This page doesn't resend emails. A new email has to come from the feature that sent the first one."

**Example (sample data):** A job to `jane@example.com` shows State **Completed**, Response `250 2.0.0 OK` in green, and the address under **Accepted**. The mail server took it, so the next place to look is the recipient's spam folder. Had the address appeared under **Rejected**, the address itself would be the problem.

### Step 7: Check a Report or Scheduled Task

When a report or scheduled task didn't produce what you expected:

1. Open the matching tab: **Cdr-heuristics** for CDR Heuristics reports, **Cron-package** for package tasks, or **C4** for Class 4 switching tasks.

2. Find the job by **Added At**.

3. Check **State**, **Failed Reason**, and **Return Value**.

## Best Practices

- **Refresh before you judge.** Tab switches show cached results until you click refresh.
- **Search by recipient** on the **Send** tab to find a specific email quickly.
- **Compare Attempts Made with Max Attempts** before treating a failure as final; a job in **Retry** will run again.
- **Check Return Value → Recipients** before assuming an email failed; a **250** response means the mail server accepted it.
- **Include the job ID and Copy JSON output** in every support request about a job.

## Troubleshooting

| Issue | Resolution |
|---|---|
| An email never arrived | Open the job. **Return Value → Recipients** shows whether the address was accepted or rejected. A response starting with 250 means the mail server took it. |
| State is **Failed** | Read **Failed Reason** in the list, then the **Failure** block on the **Overview** tab. Compare **Attempts Made** with **Max Attempts** to see whether it will try again. |
| State is **Retry** | The job failed but has attempts left. It will run again; check back later. |
| A job you expect is missing | Make sure you're on the right queue tab, clear the search box, then click refresh. |
| The list looks out of date | Click refresh. Tab switches show cached results until you do. |
| An error panel appears instead of the list | Your user may lack permission for Jobs. Ask an account administrator. |

## Summary

The Jobs page lets administrators and support staff monitor background work queued by the account, such as emails, SMS, reports, and scheduled package tasks. Use the queue tabs and Search to find a job, the **State** and **Failed Reason** columns to see what happened, and the details window to inspect the job's input and result. When you need help, send support the job ID and its **Copy JSON** output.