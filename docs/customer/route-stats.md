# Route Stats

<details> <summary><strong>Document Metadata</strong></summary> <br>

<strong>Category</strong>: Management → Customer → Route Stats<br>
<strong>Audience</strong>: Administrators, Engineers, Support Team, Account Managers<br>
<strong>Difficulty</strong>: Beginner<br>
<strong>Time Required</strong>: 10–15 minutes<br>
<strong>Prerequisites</strong>: ConnexCS account with access to Management → Customer, and a customer with at least one configured route<br>
<strong>Related Topics</strong>: <a href="https://docs.connexcs.com/customer/routing/">Routing</a>, <a href="https://docs.connexcs.com/customer/cdr/">CDR</a><br>
<strong>Next Steps</strong>: Adjust channel and CPS limits in <a href="https://docs.connexcs.com/customer/routing/">Routing</a>, review individual calls in <a href="https://docs.connexcs.com/customer/cdr/">CDR</a><br>

</details>

**Management :material-menu-right: Customer :material-menu-right: [Customer Name] :material-menu-right: Route Stats**

## Overview

**Route Stats** (Route Performance Intelligence) shows how each of a customer's routes is performing: how much capacity it uses, how many calls it connects, how much it costs, and how it compares with the customer's other routes.

Use it to plan capacity, spot routes with poor answer rates, and understand where a customer's traffic and spend are going.

!!! warning "Beta version"
    Route Stats is currently in beta. Features and data may change.

### Select a Route and Date Range

* **Route**: Select the route to show from the dropdown.
* **Date range**: Select a start and end date and time. Times in the charts are shown in UTC.
* **`Refresh`**: Click to reload the data.
* **:material-help-circle-outline:**: Opens help for the page.

!!! tip "Chart details"
    Click **:material-information-outline:** next to a card or chart title for a description of what it shows. Hover over any chart to see the exact values at that point.

## Route Stats Tabs

=== "Performance"

    The **Performance** tab shows how much capacity the route uses and whether it hits its limits.

    <img src= "/customer/img/routestatsperformance.png" style="border: 2px solid #4472C4; border-radius: 8px;">

    **Summary Cards**

    | Card | Description |
    | --- | --- |
    | **Peak Concurrent Calls** | The highest number of calls on the route at the same time. |
    | **Channel Breaches** | The number of calls rejected because the route reached its channel (concurrent call) limit. |
    | **CPS Breaches** | The number of times the call rate exceeded the route's CPS (calls per second) limit. |

    **Charts**

    | Chart | Description |
    | --- | --- |
    | **Channel Utilization** | The number of concurrent calls on the route over time, with its average. |
    | **Channel Breach** | Channel limit breaches over time. It shows **No Capacity Breaches Detected** when all calls stayed within the limit. |
    | **CPS Breach** | CPS limit breaches over time. It shows **Call Rate Within Limits** when there were no CPS breaches. |

    **Understanding Your Route Metrics**

    | Metric | What it tells you |
    | --- | --- |
    | **Route Capacity (Channels)** | Shows the concurrent calls on the route. Peaks show your busiest periods, so you can plan capacity upgrades before bottlenecks affect customers. |
    | **Channel Breaches** | Calls rejected because the route was at capacity. No breaches means callers connect without problems. Frequent breaches mean it's time to increase the route's capacity. |
    | **CPS Breaches (Call Rate)** | Bursts of traffic that exceed the configured call rate. Occasional spikes are normal, but frequent breaches suggest you should use traffic shaping or raise the CPS limit. |

=== "Call Analytics"

    The **Call Analytics** tab shows how many calls the route carries and how many are answered.

    <img src= "/customer/img/routestatscallanalytics.png" style="border: 2px solid #4472C4; border-radius: 8px;">

    **Summary Cards**

    | Card | Description |
    | --- | --- |
    | **Total Calls** | All call attempts on the route during the period. |
    | **Connected Calls** | Calls that were answered successfully. |
    | **Success Rate (ASR)** | The Answer Seizure Ratio: the percentage of calls that were answered. The target is above 70%. |
    | **Avg Duration (ACD)** | The average duration of answered calls, in minutes and seconds. |

    **Charts**

    | Chart | Description |
    | --- | --- |
    | **Attempts vs Connected** | Compares call attempts with connected calls over time. |
    | **ASR Trend** | The answer rate over time, with a dotted line for the target. |
    | **ACD Trend** | The average call duration over time. |

=== "Billing"

    The **Billing** tab shows how much the customer has spent on the route.

    <img src= "/customer/img/routestatsbilling.png" style="border: 2px solid #4472C4; border-radius: 8px;">

    **Summary Cards**

    | Card | Description |
    | --- | --- |
    | **Total Spend** | The total amount charged for calls on the route. |
    | **Total Duration** | The total billable time of calls on the route. |
    | **Avg Cost / Call** | The average cost of each call attempt. |

    **Revenue Over Time**

    A chart showing how the spend on the route built up over the period.

=== "Route Summary"

    The **Route Summary** tab compares all of the customer's routes.

    <img src= "/customer/img/routestatsroutesummary.png" style="border: 2px solid #4472C4; border-radius: 8px;">

    **Top Routes by Call Volume**

    A bar chart of the customer's routes, ranked by the number of calls.

    **Route Usage Breakdown**

    A table comparing the routes, with a **Total** row at the bottom.

    | Column | Description |
    | --- | --- |
    | **Route** | The name of the route. |
    | **Calls** | The number of call attempts on the route. |
    | **Connected** | The number of answered calls. |
    | **ASR%** | The route's answer rate. |
    | **Duration** | The total duration of calls on the route. |
    | **Spend** | The total amount charged for calls on the route. |
