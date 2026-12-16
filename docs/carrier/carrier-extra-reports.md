# Extra Reports

<details> <summary><strong>Document Metadata</strong></summary> <br>

<strong>Category</strong>: Carrier Management / Analytics & Custom Reporting<br>
<strong>Audience</strong>: Administrators, Engineers, Support Team<br>
<strong>Difficulty</strong>: Intermediate<br>
<strong>Time Required</strong>: Approximately 30–45 minutes<br>
<strong>Prerequisites</strong>: Active ConnexCS account with Carrier-module access; basic understanding of call traffic metrics (ASR, ACD) and routing prefixes<br>
<strong>Related Topics</strong>: <a href="https://docs.connexcs.com/carrier/carrier-stats/">Carrier Stats</a>, <a href="https://docs.connexcs.com/report/">Global Custom Reports</a><br>
<strong>Next Steps</strong>: Navigate to the <code>Carrier → Custom Reports</code> screen, select the desired report type (e.g., ASR per Route), specify your date range, generate the report, and export results for carrier performance analysis<br>

</details>

**Management :material-menu-right: Carrier :material-menu-right: Extra Reports**

## Overview

The **Extra Report** feature allows you to generate detailed, carrier-specific analytics beyond the standard reporting options.
This feature provides insights into call performance, quality, and usage metrics at a more granular level.

## Types of Reports

### DTMF

The **DTMF** report shows DTMF (keypad tone) activity on calls routed through a carrier, along with the customer and provider charges for those calls. Use it to check whether the carrier passes DTMF digits correctly, and to troubleshoot issues with IVRs, voicemail menus and calling-card services that rely on keypad input.

* **Group**: The time period the records are grouped by. The number in brackets is the number of records in that group. Click **:material-chevron-right:** to expand a group and see its records.
* **Date**: The date and time of the call.
* **Customer Charge**: The amount charged to the customer for the calls.
* **Provider Charge**: The amount charged by this carrier for the calls.
* **DTMF Count**: The number of DTMF digits detected on the calls.

Use **Select Customers** to show results only for calls from specific customers.

Use the **Date Range** selector to see results for the specific dates.

**When to Use?**

1. A customer reports that callers can't navigate an IVR or enter a PIN, and you suspect the carrier is dropping DTMF.
2. You want to check which customers' calls through this carrier have DTMF issues, using **Select Customers**.
3. You're investigating calls where DTMF is expected (such as calling-card or voicemail calls) but the DTMF count is `0`.

<img src= "/carrier/img/extrareportdtmf1.png" style="border: 2px solid #4472C4; border-radius: 8px;">

### USA Rate Center

The **USA Rate Center** report groups calls routed through a carrier by U.S. rate center, showing the call volume and charges for each one. A rate center is a geographic area in the U.S. used to decide how calls are rated and billed.

Use this report to see where the carrier's traffic is going and to compare what you bill customers with what the carrier charges you.

* **Rate Center**: The U.S. rate center the calls were made to.
* **Prefix**: The dialled number prefix (NPA-NXX) linked to the rate center.
* **Calls**: The number of calls to the rate center.
* **Customer Charge**: The total amount charged to customers for these calls.
* **Provider Charge**: The total amount this carrier charged for these calls.

**When to Use?**

1. To find the rate centers with the highest call volume through this carrier.
2. To compare customer charges with carrier costs per rate center and spot low-margin or loss-making destinations.
3. To check a carrier's invoice against your own call and charge records.

<img src= "/carrier/img/extrareportusa.png" style="border: 2px solid #4472C4; border-radius: 8px;">

### **ASR per Route Report**

The **ASR per Route Report** provides detailed visibility into the **Answer-Seizure Ratio** (ASR) for each individual route (**Provider Rate Card**) configured under a single carrier.

Instead of viewing ASR at the carrier level, this report breaks down performance per provider_card_id, making it easier to identify high-performing and low-performing routes.

The report consists the following key fields:

1. **Date_time** represents the reporting period or timestamp for which the call statistics are generated. This allows you to analyze ASR and ACD trends over specific time ranges, such as hourly, daily, or monthly.

2. **Provider_card_id** identifies the individual Provider Rate Card (Route) within a carrier. Since a single carrier may have multiple routes configured, this field ensures that the ASR and ACD values are reported for each route separately.

3. **ASR (Answer Seizure Ratio)** is a key performance metric that shows the percentage of successfully answered calls out of the total call attempts on a given route. It reflects how effectively calls are being connected.

4. **ACD (Average Call Duration)** indicates the average length of successfully answered calls on a route. It helps evaluate the quality of the call experience.

!!! question "When to Use?"
    1. Monitor the quality of individual routes within a carrier.

    2. Compare ASR performance across multiple routes.
    
    3. Identify and prioritize routes that deliver the best call completion rates.

<img src= "/carrier/img/extrareportcarrierasr.png" style="border: 2px solid #4472C4; border-radius: 8px;">

## Comparsion of the Reports

|**Report Type**|**Purpose**|**Use Case**|
| --------------|-----------|------------|
|**USA Rate Center**| Groups calls routed through the carrier by U.S. rate center to analyze call volume and charges.| Helps identify high-volume rate centers, compare customer charges with carrier costs, and verify carrier invoices.|
|**ASR Per Route**| Shows the Answer Seizure Ratio (ASR) and Average Call Duration (ACD) for each route through the carrier over time.| Helps monitor route quality, spot routes with low ASR or short ACD, and detect failing routes.|
|**DTMF**| Shows DTMF digit counts and charges for calls routed through the carrier, filterable by customer.| Helps check whether the carrier passes DTMF correctly and troubleshoot keypad input issues with IVRs, PINs and calling-card services.|

## Steps to Generate Extra Reports

1. Login to your **Control Panel**.
2. Navigate to **Management :material-menu-right: Carrier :material-menu-right: Extra Reports**.
3. Select any report from the selector drop-down and click on `Generate Report`.
4. Use the date selector to define the specific date range for which the report should be generated.

<img src="/carrier/img/customrepcarrier.png" style="border: 2px solid #4472C4; border-radius: 8px;">
