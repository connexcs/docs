# Carrier Statistics

<details> <summary><strong>Document Metadata</strong></summary> <br>

<strong>Category</strong>: Management → Carrier → Stats<br>
<strong>Audience</strong>: Administrators, Engineers, Support Team, Account Managers<br>
<strong>Difficulty</strong>: Beginner<br>
<strong>Time Required</strong>: 10–15 minutes<br>
<strong>Prerequisites</strong>: ConnexCS account with access to Management → Carrier<br>
<strong>Related Topics</strong>: <a href="https://docs.connexcs.com/carrier/carrier/">Carrier</a>, <a href="https://docs.connexcs.com/logging/">Logging</a>, <a href="https://docs.connexcs.com/customer/routing/">Routing</a><br>
<strong>Next Steps</strong>: Review carrier channel and CPS limits, investigate failing calls in <a href="https://docs.connexcs.com/logging/">Logging</a><br>

</details>

**Management :material-menu-right: Carrier :material-menu-right: [Carrier Name] :material-menu-right: Stats**

## Overview

**Carrier Statistics** gives you real-time insights into the traffic you send to a carrier in one place: call volume, call quality, network performance, SIP response codes, the customers sending traffic through the carrier, and capacity breaches.

Use it to check how well a carrier is performing, spot problems early, and find the customer, destination or CLI behind an issue.

### Date Range and Refresh

All tabs show data for the selected date range.

* **Date range**: Select a start and end date and time at the top right.
* **`Refresh`**: Click to reload the data for the selected range.
* **:material-help-circle-outline:**: Opens help for the page.

!!! tip "Chart details"
    Click **:material-information-outline:** next to a card or chart title for a description of what it shows. Hover over any chart to see the exact values at that point.

## Statistics Tabs

=== "Overview"

    The **Overview** tab gives a quick summary of the carrier's traffic and overall health.

    <img src= "/carrier/img/carrierstatsoverview.png" style="border: 2px solid #4472C4; border-radius: 8px;">

    **Summary Cards**

    | Card | Description |
    | --- | --- |
    | **Health Score** | An overall score for the carrier's traffic, with a rating such as *Good* or *Needs Attention*. It's based on the metrics in [Health Check Criteria](#health-check-criteria). |
    | **Total Attempts** | The total number of calls attempted, with the change compared to the previous period. |
    | **Success Rate (ASR)** | The Answer Seizure Ratio: the percentage of attempted calls that were answered. The target is above 70%. |
    | **Avg Duration (ACD)** | The Average Call Duration of answered calls, in minutes and seconds. |
    | **Peak Channels** | The highest number of concurrent calls during the period. |

    **Traffic Pulse (Total Attempts)**

    A graph of the total call attempts over the selected period.

    **Attention Required**

    Lists any metrics that need attention, for example **High Server Errors** when too many calls receive 5xx responses. Click **View all criteria** to open the **Health Check Criteria**.

    **Health Check Criteria**

    Shows how the Health Score is calculated. Each metric has a threshold (the minimum acceptable value) and an ideal value, along with the carrier's current value and a status icon.

    | Metric | Threshold | Ideal |
    | --- | --- | --- |
    | **ASR** | > 50% | > 70% |
    | **MOS Score** | > 3.5 | > 4.0 |
    | **Server Errors** | < 10% | < 5% |
    | **PDD** | < 2000ms | < 1000ms |
    | **Packet Loss** | < 1% | < 0.5% |
    | **Channel Breaches** | 0 | 0 |

    <img src= "/carrier/img/carrierstatsoverview2.png" style="border: 2px solid #4472C4; border-radius: 8px;">

    **Top 10 Destinations**

    The destinations with the most connected calls through the carrier.

    **Top 10 by Duration (Customers)**

    The customers whose calls used the most duration on this carrier.

=== "Traffic"

    The **Traffic** tab shows call volumes and capacity usage over time.

    <img src= "/carrier/img/carrierstatstraffic.png" style="border: 2px solid #4472C4; border-radius: 8px;">

    **Summary Cards**

    | Card | Description |
    | --- | --- |
    | **Total Attempts** | The total number of calls attempted. |
    | **Connected** | The number of successful (answered) calls. |
    | **Peak Channels** | The highest number of concurrent calls. |
    | **Peak CPS** | The highest number of calls per second. |

    **Charts**

    | Chart | Description |
    | --- | --- |
    | **Call Volume** | Compares attempted calls with connected calls over time. |
    | **Channel Utilization** | Shows the number of concurrent channels in use over time. |
    | **Calls Per Second (CPS)** | Shows the call rate over time, to help you spot traffic bursts. |
    | **Consecutive Failures** | Shows repeated call failures in a row, which can point to connectivity or capacity problems with the carrier. |

=== "Quality"

    The **Quality** tab shows how well calls through the carrier are being completed.

    <img src= "/carrier/img/carrierstatsquality1.png" style="border: 2px solid #4472C4; border-radius: 8px;">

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
    | **PDD Trend** | The dial delay over time. |
    | **DTMF Rate** | The percentage of calls with DTMF input over time. |
    | **Ring Duration Distribution** | How long calls rang before being answered or ended, from 0 seconds upwards. |
    | **Ring Duration Share** | The share of calls in each ring-time group (0–3s, 3–6s, 6–10s, 10–20s, 20–30s and 30s+) for each time period. Hover over a bar to see the percentage and number of calls in each group. |

    <img src= "/carrier/img/carrierstatsquality2.png" style="border: 2px solid #4472C4; border-radius: 8px;">

=== "Network"

    The **Network** tab shows the voice and network quality of calls through the carrier.

    <img src= "/carrier/img/carrierstatsnetwork1.png" style="border: 2px solid #4472C4; border-radius: 8px;">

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
    | **Packet Loss** | The percentage of packets lost over time. |
    | **SIP User Latency (Last 24 Hours)** | The latency for each SIP user, showing the 10 slowest users by average. It shows *No data* if there's nothing to report. |

    <img src= "/carrier/img/carrierstatsnetwork2.png" style="border: 2px solid #4472C4; border-radius: 8px;">

=== "Codes"

    The **Codes** tab shows the SIP response codes returned for calls through the carrier, to help you understand why calls succeed or fail.

    <img src= "/carrier/img/carrierstatcodes1.png" style="border: 2px solid #4472C4; border-radius: 8px;">

    **Summary Cards**

    | Card | Description |
    | --- | --- |
    | **Success (2xx)** | The percentage of calls with a successful response. The target is above 70%. |
    | **Client Errors (4xx)** | The percentage of calls rejected with a client error, such as 403 Forbidden or 487 Request Terminated. The target is below 20%. |
    | **Server Errors (5xx)** | The percentage of calls that failed with a server error, such as 503 Service Unavailable. The target is below 10%. |
    | **Unique Codes** | The number of different response codes returned. |

    **Response Code Distribution**

    A chart showing the share of calls for each response code.

    **Code Breakdown**

    A table of response codes with their **Reason**, **Count** and percentage of calls.

    * Click **:material-chevron-right:** to expand a code.
    * Click **Sample** to see example calls that received the code, for example to look them up in [Logging](https://docs.connexcs.com/logging/).

=== "Breakdown"

    The **Breakdown** tab breaks the carrier's traffic down by customer, response code, destination and CLI.

    <img src= "/carrier/img/carrierstatsbreakdown1.png" style="border: 2px solid #4472C4; border-radius: 8px;">

    **Customer Performance**

    | Chart | Description |
    | --- | --- |
    | **Quality Metrics** | Compares the quality of each customer's traffic through the carrier over time. |
    | **Duration Metrics** | Compares the ACD and total call duration of each customer over time. |

    **Detailed Breakdown**

    A table comparing the customers that send traffic through the carrier. Click a column header to sort the table.

    | Column | Description |
    | --- | --- |
    | **Customer** | The customer that sent the calls. |
    | **ASR %** | The answer rate of the customer's calls. |
    | **ACD** | The average duration of the customer's calls. |
    | **Total Duration** | The total duration of the customer's calls through the carrier. |
    | **DTMF %** | The percentage of the customer's calls with DTMF input. |

    **Top 10 Codes per Customer**

    * **SIP Code Distribution**: A table showing how many of each customer's calls received each response code, with totals. Turn on **%** to show percentages instead of counts.
    * **Code Distribution by Entity**: A bar chart showing the mix of response codes for each customer.

    <img src= "/carrier/img/carrierstatsbreakdown2.png" style="border: 2px solid #4472C4; border-radius: 8px;">

    **Traffic Destinations**

    * **Destinations**: A chart showing the share of calls to each destination.

    **CLI Analysis**

    * **CLI ASR Trend**: The answer rate over time for each source CLI (caller ID).
    * **CLI Performance**: A list of source CLIs with their ASR. Use it to find CLIs with poor answer rates.

    <img src= "/carrier/img/carrierstatsbreakdown3.png" style="border: 2px solid #4472C4; border-radius: 8px;">

=== "Breaches"

    The **Breaches** tab shows whether the carrier's capacity limits were exceeded or its calls failed repeatedly.

    <img src= "/carrier/img/carrierstatsbreaches.png" style="border: 2px solid #4472C4; border-radius: 8px;">

    **Status Banner**

    * **All Systems Healthy**: No limits were exceeded during the selected period.
    * **Critical Limit Breaches Detected**: Shows the number of breach events. Review the charts to see when limits were exceeded, and consider adjusting capacity or routing settings.

    **Summary Cards**

    | Card | Description |
    | --- | --- |
    | **Channel Breaches** | The number of times concurrent calls exceeded the channel limit, with the peak value. |
    | **CPS Breaches** | The number of times the call rate exceeded the CPS limit. |
    | **Consecutive Failures** | The number of times calls failed repeatedly in a row. |

    **Charts**

    Each breach type has its own chart over time. A chart shows a green confirmation, such as **No CPS Breaches** or **No Consecutive Failures**, when there were none.

    **Understanding Breaches**

    | Breach | What it means | Action |
    | --- | --- | --- |
    | **Channel Breach** | Concurrent active calls exceeded the configured limit. It affects both inbound and outbound call capacity. | Review the channel limits in the carrier or customer settings, or consider a capacity upgrade. |
    | **CPS Breach** | New calls were set up faster than the calls-per-second limit allows. This often happens during traffic spikes. | Increase the CPS limit, or use traffic shaping to smooth out bursts. |
    | **Consecutive Failures** | Calls failed repeatedly, which points to connectivity or capacity problems with the carrier. | Check the carrier's status and trunk configuration, or consider failover routing. |