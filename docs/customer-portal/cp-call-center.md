# Call Center

<details>
<summary><strong>Document Metadata</strong></summary>
<br>

<strong>Category</strong>: Customer Portal / PBX / Call Center<br>
<strong>Audience</strong>: Customers, Contact Center Supervisors, Administrators<br>
<strong>Difficulty</strong>: Beginner<br>
<strong>Time Required</strong>: Approximately 10–15 minutes<br>
<strong>Prerequisites</strong>: Customer Portal access with Call Center enabled; at least one Call Center queue configured for your account<br>
<strong>Related Topics</strong>: SIP Users, Recordings<br>
<strong>Next Steps</strong>: Monitor your queues from the Dashboard, review queue settings, and manage your agents' status from the Consumers list.<br>

</details>

**PBX :material-menu-right: Call-Center**

## Overview

The **Call Center** in the Customer Portal lets you monitor and manage the call queues set up for your account. Incoming calls are placed in a queue and routed to your available agents.

From here you can:

* See live queue activity, agent availability and service levels on the **Dashboard**.
* View your queues in the **List**.
* Open a queue to review its settings, see its agents and callers, and change an agent's status.

!!! note
    Call Center queues are created and configured by your provider. In the Customer Portal you can view queue settings and manage agent status, but not create queues.

## Dashboard

The **Dashboard** gives a real-time overview of your Call Center: agent availability, live calls, call handling and service levels. Click **:material-refresh:** to update it.

<img src= "/customer-portal/img/cpcc1.png" style="border: 2px solid #4472C4; border-radius: 8px;">

### Dashboard Widgets

Click **:material-help-circle-outline:** on a widget for a description of what it shows.

| Widget | Description |
| --- | --- |
| **Agents** | The number of agents logged in, out of the total assigned to your queues. |
| **Live Calls** | The number of active calls, and how many callers are waiting. |
| **Calls Answered** | The number of calls answered by your agents. |
| **Abandonment Rate** | The percentage of callers who hung up before reaching an agent, with the number of abandoned calls. |
| **SLA Breaches** | The number of callers who waited longer than the queue's maximum wait time. |
| **Staffing Risk** | The number of agents assigned to a queue tier who are logged out. |
| `Near Auto-Removal` | The number of agents close to their missed-call limit, who may soon be removed from the queue automatically. |
| **On External Call** | The number of agents skipped by queue routing because they're on a call outside the queue. |
| **Untiered Agents** | The number of agents who aren't in any queue, so they can't receive queue calls. |
| **Unstaffed Queues** | The number of queues with no agents assigned. |

### Live Calls

Shows all calls currently waiting or being served, with the longest-waiting caller first.

| Column | Description |
| --- | --- |
| **Caller** | The caller's number or Caller ID. |
| **Queue** | The queue handling the call. |
| **Agent** | The agent the call is connected to, if any. |
| **State** | The call's current state, for example Waiting, Ringing or Connected. |
| **Wait Time** | How long the caller has been waiting. |

### Queue Health

Shows how each queue is performing, with the highest abandonment rate first.

| Column | Description |
| --- | --- |
| **Queue** | The queue name. |
| **Live Staffing** | The number of agents currently available in the queue. |
| **Answered / Abandoned** | The number of answered and abandoned calls. |
| **Abandonment Rate** | The percentage of callers who hung up before reaching an agent. |

### Agent Leaderboard

Ranks your agents by the number of calls they answered.

| Column | Description |
| --- | --- |
| **#** | The agent's rank. |
| **Agent** | The agent's SIP user. |
| **Status** | The agent's current status, for example Available or Logged Out. |
| **Queues** | The number of queues the agent is assigned to. |
| **Answered / Missed** | The number of queue calls the agent answered and missed. |
| **Answer Rate** | The percentage of offered calls the agent answered. |
| **Talk Time** | How long the agent has spent on queue calls. |
| **Idle Since** | How long the agent has been without a queue call. |

## List

The **List** tab shows all Call Center queues on your account.

<img src= "/customer-portal/img/cpcc2.png" style="border: 2px solid #4472C4; border-radius: 8px;">

| Column | Description |
| --- | --- |
| **Name** | The queue's name. Click it to open the queue. |
| **Extension** | The extension callers dial to reach the queue. |
| **Strategy** | How calls are distributed to agents, for example `ring-all`. |

Use **Search** to find a queue, and **:material-refresh:** to reload the list.

!!! tip "Show or hide columns"
    The three columns above are the ones shown by default. Click **Columns** on the right of the grid to show the rest of the queue's settings, including **MOH Sound**, **Time Base Score**, the **Max Wait Time** limits, **Agent No-Answer Status**, the **Tier Rule** settings, **Discard Abandoned After**, **Abandoned Resume Allowed**, **Failover Destination**, **PBX Server**, **C4 Server**, **Record Template**, **Created At** and **Updated At**. These are read-only here: queues are configured by your provider.

## View a Call Center Queue

Click a queue's **Name** in the **List** tab to open it. The top of the page shows the queue's **Name** and **Extension**.

<img src= "/customer-portal/img/cpcc3.png" style="border: 2px solid #4472C4; border-radius: 8px;">

### Queue Actions

| Action | Description |
| --- | --- |
| **`Reload`** | Reloads the queue's configuration without interrupting active calls. |
| **Destructive Reload** | Open the **`Reload`** dropdown to fully reload the queue, clearing its current state. This may interrupt active calls, so use it only for troubleshooting. |
| **`Refresh Live Data`** | Updates the agent status, statistics and callers shown on the page, without reloading the queue. |
| **`Back`** | Returns to the List. |

!!! warning "Destructive Reload"
    Use **Reload** for routine updates. Only use **Destructive Reload** during maintenance or troubleshooting, as it may affect calls in progress.

### Queue Settings

Three cards summarise the queue's settings. Click a card to open its full details.

=== "Distribution Strategy"

    Shows how calls are routed to agents and how unanswered calls are handled.

    <img src= "/customer-portal/img/cpcc4.png" style="border: 2px solid #4472C4; border-radius: 8px;">

    | Setting | Description |
    | --- | --- |
    | **Strategy** | How the queue chooses the next agent, for example **Ring All**, which rings all available agents at once. |
    | **Agent No-Answer Status** | The status an agent is given when they reach their limit of missed calls, for example **Logged Out**. |
    | **Tier Rules Apply** | Whether calls are offered to agents level by level (**Yes**) or to all available agents (**No**). |

=== "Wait Time & Abandonment"

    Shows how long callers can wait and what happens when they hang up or no agent is available.

    <img src= "/customer-portal/img/cpcc5.png" style="border: 2px solid #4472C4; border-radius: 8px;">

    | Setting | Description |
    | --- | --- |
    | **Time Base Score** | Where a caller's waiting time is counted from: when they joined this queue (**Queue**) or when they first reached the system (**System**). |
    | **Max Wait Time** | The longest time a caller can wait in the queue. **0** means no limit. |
    | **Max Wait Time With No Agent** | How long a caller can wait when no agents are available. |
    | **Max Wait Time With No Agent (Time Reached)** | How long a caller can still wait after the no-agent limit has been reached. |
    | **Discard Abandoned After** | How long a caller who hung up is kept in the queue before being removed. |
    | **Abandoned Resume Allowed** | Whether a caller who hangs up and calls back can get their original place in the queue. |
    | **Failover Destination** | Where calls are sent if the queue can't handle them, for example when wait limits are exceeded. |

=== "Recording & Hold"

    Shows the music callers hear while waiting and whether calls are recorded.

    <img src= "/customer-portal/img/cpcc6.png" width= "500" style="border: 2px solid #4472C4; border-radius: 8px;">

    * **Music on hold**: The audio played to callers while they wait, shown as the card's title.
    * **Recording**: Whether queue calls are recorded, for example **No recording**.

Each card shows a label such as **Configured** or **Set** to show whether the settings have been configured.

### Consumers

**Consumers** are the agents (SIP users) who can receive calls from the queue.

<img src= "/customer-portal/img/cpcc7.png" style="border: 2px solid #4472C4; border-radius: 8px;">

| Column | Description |
| --- | --- |
| **SIP User** | The agent's SIP user. |
| **Level** | The agent's tier in the queue. When Tier Rules are on, lower levels (for example, Level 1) are offered calls first. |
| **Position** | The agent's order within their level, used by strategies that try agents one at a time. |
| **Type** | How the agent takes part in the queue, for example **Callback**. |
| **Status** | The agent's current status. Only **Available** agents receive queue calls. |
| **Waiting** | How long the agent has been idle since their last queue activity. |
| **Total Calls** | The number of queue calls the agent answered. |
| **Missed Calls** | The number of queue calls offered to the agent that they didn't answer. |

Use **Search by SIP user** to find an agent, and **:material-refresh:** to reload the list.

#### Change an Agent's Status

1. Click the agent's **Status**.
2. Select a new status from the dropdown.

The change is saved immediately.

| Status | Receives queue calls? | Description |
| --- | --- | --- |
| **Available** | ✅ | The agent is ready to take queue calls. |
| **Available (On Demand)** | ✅ When needed | The agent only takes queue calls when extra capacity is needed. |
| **On Break** | ❌ | The agent is temporarily unavailable. |
| **Logged Out** | ❌ | The agent is signed out of the queue. |

!!! note "Missed calls and automatic status changes"
    If an agent misses too many calls in a row, their status is changed automatically to the queue's **Agent No-Answer Status**. If that status is **On Break** or **Logged Out**, set the agent back to **Available** before they can receive queue calls again.

### Callers

**Callers** shows everyone currently waiting in, or being served by, the queue. The number next to the title is the current number of callers. Click **:material-refresh:** to update it.

| Column | Description |
| --- | --- |
| **Caller** | The caller's number or Caller ID. |
| **State** | The caller's current state, for example Waiting or Connected. |
| **Joined** | When the caller joined the queue. |
| **Waiting** | How long the caller has been waiting. |
| **Serving Agent** | The agent handling the call. This is empty until the call is answered. |
| **Score** | The caller's priority in the queue, used to decide which waiting caller is served next. |
