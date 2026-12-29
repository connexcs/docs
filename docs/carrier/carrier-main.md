# Main

<details> <summary><strong>Document Metadata</strong></summary> <br>

<strong>Category</strong>: Carrier Management / Monitoring & Call-Detail Insights<br>
<strong>Audience</strong>: Administrators, Engineers, Support Team<br>
<strong>Difficulty</strong>: Intermediate<br>
<strong>Time Required</strong>: Approximately 30–45 minutes<br>
<strong>Prerequisites</strong>: Active ConnexCS account with Carrier-module access; overview of call-flow monitoring and carrier performance metrics<br>
<strong>Related Topics</strong>: <a href="https://docs.connexcs.com/carrier/carrier-main/">Carrier Main Configuration</a>, <a href="https://docs.connexcs.com/carrier/carrier-stats/">Carrier Stats</a><br>
<strong>Next Steps</strong>: Review the “Latest Calls” table for the carrier, filter by time-window (Live/Last 24h/Daily/Monthly), export if needed, and use insights to validate routing, detect anomalies (e.g., false answer supervision, high failure counts), or trigger deeper investigation via CDR or logging<br>

</details>

**Management :material-menu-right: Carrier :material-menu-right: Main**

## Configure Carrier

To configure a **Carrier**, select the Carrier from the list, then configure the following areas:

<img src= "/carrier/img/carriermain.png" style="border: 2px solid #4472C4; border-radius: 8px;">

+ **Contacts**: Helpful for keeping track of Support contacts for individual carriers.
+ **Rates Grid**: Associated rate cards for this provider. See [**Provider Rate Cards**](https://docs.connexcs.com/provider-ratecard/) for configuration.
+ **Code Consistency**: The purpose is to assess carrier reliability by comparing SIP 200 (OK) and 404 (Not Found) response codes. Consistent response codes help identify route quality and detect carriers who may misrepresent call outcomes.
    * **Analyzing Inconsistencies**: 200 vs. 404 Comparison: Our primary measure of code consistency. A clear distinction between 404 and 200 responses helps identify whether a provider is connecting calls inappropriately or mislabeling the status of a non-existent number.
This provider should have returned a 404 at least once for reliable data.
+ **Consecutive Failure**: Shows a count of failed calls based on specific SIP failure responses.  
  The counter doesn't include SIP 200 responses for connected calls.
  This simplistic measurement can measure a carrier's ability to connect calls or a particular route: a connected call resets the counter, a failed call increments the counter by one.
Some Fails aren't alarming, but be on the lookout for higher numbers in the thousands.
+ **Trust Score**: The **Trust Score** card rates how reliable and genuine a carrier's traffic is, based on its recent calls. Use it to spot carriers that may be faking answers, inflating call durations or routing calls poorly, before they affect your margins or customers. <br><img src= "/carrier/img/trustscorecarrier.png" alt="Trust Score card showing the score, rating, focus area and signal areas for a carrier" style="border: 2px solid #4472C4; border-radius: 8px;"></br>

| Field | Description |
| --- | --- |
| **Score** | A value out of 100 that combines all the signal areas below into one figure. A higher score means more trustworthy traffic. |
| **Rating** | A label for the score, for example *Excellent*. |
| **Focus area** | The signal area that most needs attention. When every area is healthy, it shows **All signal areas are performing well**. |
| **Last updated** | When the score was last calculated. |

  * **Signal Areas**: Each signal area has a progress bar and a status such as **Good**. Hover over **?** next to a signal for more details.

| Signal | What it checks |
| --- | --- |
| **Response Consistency** | Whether the carrier responds to calls in a consistent way, without unusual or erratic SIP responses. |
| **Network Agreement** | Whether the carrier's call results match what the wider network sees for the same destinations. |
| **Route Directness** | Whether calls take a direct route to the destination rather than passing through unnecessary hops. |
| **Signalling Health** | Whether the carrier's SIP signalling is well-formed and free of errors. |
| **Verdict Stability** | Whether the carrier's trust assessment stays steady over time rather than swinging up and down. |
| **Answer Integrity** | Whether answered calls are genuinely answered, for example no false answer supervision (FAS) or calls answered by the carrier itself. |

!!! note "How the score is calculated"
    * **Calls assessed** shows how many calls the score is based on.
    * Scores refresh daily.

!!! note "Consec fails and false positives"
    This mechanism can show false positives if the customer sends missed call traffic or calls wrong numbers.

    The counter is a quick way to see if a route is failing, but you shouldn't use it as a comprehensive success monitor.

+ **Summary**: Display All calls through this carrier, whether in Live (last 24 hours), Daily, or Monthly formats are in 24-hour UTC. This data updates every hour.

!!! warning "Auto Generate Invoice"
    Don't use "Auto Generate Invoice" under the Carrier. You should manage invoices via the [**Customer Invoice**](https://docs.connexcs.com/customer/invoices/) section.  
