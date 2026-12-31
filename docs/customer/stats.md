# Customer Statistics

<details> <summary><strong>Document Metadata</strong></summary> <br>

<strong>Category</strong>: Management → Customer → Stats<br>
<strong>Audience</strong>: Administrators, Engineers, Support Team, Account Managers<br>
<strong>Difficulty</strong>: Beginner<br>
<strong>Time Required</strong>: 10–15 minutes<br>
<strong>Prerequisites</strong>: ConnexCS account with access to Management → Customer<br>
<strong>Related Topics</strong>: <a href="https://docs.connexcs.com/customer/routing/">Routing</a>, <a href="https://docs.connexcs.com/customer/cdr/">CDR</a>, <a href="https://docs.connexcs.com/logging/">Logging</a><br>
<strong>Next Steps</strong>: Investigate issues in <a href="https://docs.connexcs.com/logging/">Logging</a>, review <a href="https://docs.connexcs.com/customer/routing/">Routing</a> and channel limits<br>

</details>

**Management :material-menu-right: Customer :material-menu-right: [Customer Name] :material-menu-right: Stats**

## Overview

**Customer Statistics** gives you real-time insights into a customer's outbound traffic in one place: call volume, call quality, network performance, SIP response codes, carrier performance, ASR+ activity and capacity breaches.

Use it to check the health of a customer's traffic, spot problems early, and find the carrier, destination or CLI behind an issue.

### Date Range and Refresh

All tabs show data for the selected date range.

* **Date range**: Select a start and end date and time at the top right.
* **`Refresh`**: Click to reload the data for the selected range.
* **:material-help-circle-outline:**: Opens help for the page.

!!! tip "Chart details"
    Click **:material-information-outline:** next to a chart or card title for a description of what it shows. Hover over any chart to see the exact values at that point.

## Statistics Tabs

=== "Overview"

    The **Overview** tab gives a quick summary of the customer's traffic and overall health.

    <img src= "/customer/img/statsoverview.png" style="border: 2px solid #4472C4; border-radius: 8px;">

    **Summary Cards**

    | Card | Description |
    | --- | --- |
    | **Health Score** | An overall score for the customer's traffic, with a rating such as *Good*. It's based on the metrics in [Health Check Criteria](#health-check-criteria). |
    | **Total Attempts** | The total number of calls attempted, with the change compared to the previous period. |
    | **Success Rate (ASR)** | The Answer Seizure Ratio: the percentage of attempted calls that were answered. The target is above 70%. |
    | **Avg Duration (ACD)** | The Average Call Duration of answered calls, in minutes and seconds. |
    | **Peak Channels** | The highest number of concurrent calls during the period. |

    **Traffic Pulse (Total Attempts)**

    A graph of the total call attempts per day over the selected period.

    **Attention Required**

    Lists any metrics that need attention, for example **High Server Errors** when too many calls receive 5xx responses. Click **View all criteria** to open the **Health Check Criteria**.

    **Health Check Criteria**

    Shows how the Health Score is calculated. Each metric has a threshold (the minimum acceptable value) and an ideal value, along with the customer's current value and a status icon.

    | Metric | Threshold | Ideal |
    | --- | --- | --- |
    | **ASR** | > 50% | > 70% |
    | **MOS Score** | > 3.5 | > 4.0 |
    | **Server Errors** | < 10% | < 5% |
    | **PDD** | < 2000ms | < 1000ms |
    | **Packet Loss** | < 1% | < 0.5% |
    | **Channel Breaches** | 0 | 0 |

    <img src= "/customer/img/statsoverview1.png" style="border: 2px solid #4472C4; border-radius: 8px;">

    **Account Summary**

    | Card | Description |
    | --- | --- |
    | **Current Balance** | The customer's current account balance. |
    | **Avg CPS** | The average number of calls per second. |
    | **Registrations** | The number of active SIP registrations. |
    | **Channel Breaches** | The number of times the customer exceeded their channel limit. |

    **Top 10 Destinations**

    The destinations with the most connected calls.

    **Top 10 by Duration (Carriers)**

    The carriers that carried the most call duration for this customer.

=== "Traffic"

    The **Traffic** tab shows call volumes, capacity usage and the customer's balance over time.

    <img src= "/customer/img/statstraffic.png" style="border: 2px solid #4472C4; border-radius: 8px;">

    **Summary Cards**

    | Card | Description |
    | --- | --- |
    | **Total Attempts** | The total number of calls attempted. |
    | **Connected** | The number of successful (answered) calls. |
    | **Peak Channels** | The highest number of concurrent calls. |
    | **Peak CPS** | The highest number of calls per second. |
    | **Balance** | The customer's current account balance. |

    **Charts**

    | Chart | Description |
    | --- | --- |
    | **Call Volume** | Compares attempted calls with connected calls over time. |
    | **Channel Utilization** | Shows the number of concurrent channels in use over time. |
    | **Calls Per Second (CPS)** | Shows the call rate over time, to help you spot traffic bursts. |
    | **Balance Trend** | Shows how the customer's balance changed over the period, including top-ups and usage. |
    | **SIP Registrations** | Shows the customer's SIP registrations. It shows *No registration data* if the customer has none. |

=== "Quality"

    The **Quality** tab shows how well the customer's calls are being completed.

    <img src= "/customer/img/statsquality1.png" style="border: 2px solid #4472C4; border-radius: 8px;">

    **Summary Cards**

    | Card | Description |
    | --- | --- |
    | **ASR (Answer Rate)** | The percentage of attempted calls that were answered. The target is above 70%. |
    | **ACD (Avg Duration)** | The average duration of answered calls, in minutes and seconds. |
    | **PDD (Dial Delay)** | Post Dial Delay: the time between dialling and hearing ringing. The target is below 2000ms. |
    | **DTMF Detection** | The percentage of calls with DTMF (keypad) input, showing how often callers interact with IVRs. |

    **Charts**

    | Chart | Description |
    | --- | --- |
    | **ASR Trend** | The answer rate over time, with a dotted line for the 70% target. The highest and lowest points are marked. |
    | **ACD Trend** | The average call duration over time. |
    | **PDD Trend** | The dial delay over time, with a dotted line for the 2-second maximum. |
    | **DTMF Rate** | The percentage of calls with DTMF input over time. |
    | **Ring Duration Distribution** | How long calls rang before being answered or ended, from 0 seconds upwards. |
    | **Ring Duration Share** | The share of calls in each ring-time group (0–3s, 3–6s, 6–10s, 10–20s, 20–30s and 30s+) for each day. Hover over a bar to see the percentage and number of calls in each group. |

    <img src= "/customer/img/statsquality2.png" style="border: 2px solid #4472C4; border-radius: 8px;">

=== "Network"

    The **Network** tab shows the voice and network quality of the customer's calls.

    <img src= "/customer/img/statsnetwork.png" style="border: 2px solid #4472C4; border-radius: 8px;">

    **Summary Cards**

    | Card | Description |
    | --- | --- |
    | **MOS Score** | The Mean Opinion Score: voice quality on a scale of 1 to 5. |
    | **Round Trip Time** | The time a packet takes to travel to the destination and back. The target is below 100ms. |
    | **Jitter** | The variation in packet arrival times. The target is below 20ms. |
    | **Packet Loss** | The percentage of voice packets lost in transit. The target is below 1%. |

    **Charts**

    | Chart | Description |
    | --- | --- |
    | **Mean Opinion Score (MOS)** | The voice quality score over time. **4.0+** is Excellent, **3.5–4.0** Good, **3.0–3.5** Fair and **below 3.0** Poor. |
    | **Latency (RTT) & Jitter** | Network latency and jitter over time, both in milliseconds. |
    | **Packet Loss** | The percentage of packets lost over time, with a dotted line for the 1% maximum. |
    | **SIP User Latency (Last 24 Hours)** | The latency for each SIP user, showing the 10 slowest users by average. |

=== "Codes"

    The **Codes** tab shows the SIP response codes returned for the customer's calls, to help you understand why calls succeed or fail.

    <img src= "/customer/img/statscodes.png" style="border: 2px solid #4472C4; border-radius: 8px;">

    **Summary Cards**

    | Card | Description |
    | --- | --- |
    | **Success (2xx)** | The percentage of calls with a successful response. The target is above 70%. |
    | **Client Errors (4xx)** | The percentage of calls rejected with a client error, such as 404 Not Found or 487 Request Terminated. The target is below 20%. |
    | **Server Errors (5xx)** | The percentage of calls that failed with a server error, such as 503 Service Unavailable. The target is below 10%. |
    | **Unique Codes** | The number of different response codes returned. |

    **Response Code Distribution**

    A chart showing the share of calls for each response code.

    **Code Breakdown**

    A table of response codes with their **Reason**, **Count** and percentage of calls.

    * Click **:material-chevron-right:** to expand a code.
    * Click **Sample** to see example calls that received the code, with their **Call ID**, **Date/Time**, **Duration** and **SIP Code**. Click **:material-content-copy:** to copy a Call ID, for example to search for it in [Logging](https://docs.connexcs.com/logging/).
    * Click **Clear Cache** to reload the code samples.

    **Response Codes**

    Shows how the most common response codes change throughout the day.

    **Response Codes Graph**

    A bar chart of response codes per period. Use the filters to choose:

    * The response codes to show.
    * **Any count** and **Any %**: Filter codes by number of calls or percentage.
    * The time grouping: **Hour**, **Day**, **Week**, **Month**, **3M** or **6M**.

=== "Breakdown"

    The **Breakdown** tab breaks the customer's traffic down by carrier, response code, destination and CLI.

    <img src= "/customer/img/statsbreakdown1.png" style="border: 2px solid #4472C4; border-radius: 8px;">

    **Carrier Performance**

    | Chart | Description |
    | --- | --- |
    | **Quality Metrics** | Compares the quality of each carrier over time. |
    | **Duration Metrics** | Compares the ACD and total call duration of each carrier over time. |

    **Detailed Breakdown**

    A table comparing carriers. Click a column header to sort the table.

    | Column | Description |
    | --- | --- |
    | **Carrier** | The carrier that carried the calls. |
    | **ASR %** | The carrier's answer rate. |
    | **ACD** | The carrier's average call duration. |
    | **Total Duration** | The total duration of calls through the carrier. |
    | **DTMF %** | The percentage of the carrier's calls with DTMF input. |

    **Top 10 Codes per Carrier**

    * **SIP Code Distribution**: A table showing how many calls through each carrier received each response code, with totals. Turn on **%** to show percentages instead of counts.
    * **Code Distribution by Entity**: A bar chart showing the mix of response codes for each carrier.

    <img src= "/customer/img/statsbreakdown2.png" style="border: 2px solid #4472C4; border-radius: 8px;">

    **Traffic Destinations**

    * **Destinations**: A chart showing the share of calls to each destination.

    **CLI Analysis**

    * **CLI ASR Trend**: The answer rate over time for each source CLI (caller ID).
    * **CLI Performance**: A list of source CLIs with their ASR. Use it to find CLIs with poor answer rates.

=== "ASR+"

    The **ASR+** tab shows how ASR+ is handling the customer's calls.

    <img src= "/customer/img/statsasr+.png" style="border: 2px solid #4472C4; border-radius: 8px;">

    **Summary Cards**

    | Card | Description |
    | --- | --- |
    | **200 Hits** | Calls that ASR+ matched successfully. |
    | **404 Hits** | Calls that ASR+ answered with a *not found* response. |
    | **No Match** | Calls that ASR+ couldn't match. |
    | **FTC Blocked** | Calls blocked for compliance reasons. |

    **Charts**

    | Chart | Description |
    | --- | --- |
    | **ASR+ Hit Rates** | 200 hits and 404 hits over time. |
    | **FTC Block Events** | Compliance blocks over time. It shows *No data* if no calls were blocked. |
    | **No Match Events** | Unmatched calls over time, with the peak marked. |

=== "Breaches"

    The **Breaches** tab shows whether the customer has exceeded their capacity limits.

    <img src= "/customer/img/statsbreaches.png" style="border: 2px solid #4472C4; border-radius: 8px;">

    * **Status banner**: Shows **All Systems Healthy** when no capacity limits were exceeded during the selected period.
    * **Channel Breaches**: The number of times the customer's concurrent calls exceeded their channel limit.
    * **Channel Breaches chart**: Breaches over time. It shows **No Channel Breaches** if the limit was never exceeded.

    **Understanding Breaches**

    A **Channel Breach** happens when the number of concurrent active calls exceeds the configured channel limit. It affects both inbound and outbound call capacity.

    !!! tip "Resolving channel breaches"
        Review the channel limits in the customer's or carrier's settings, or consider a capacity upgrade.
