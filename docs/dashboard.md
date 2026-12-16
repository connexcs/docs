# Dashboard

<details> <summary><strong>Document Metadata</strong></summary> <br>

<strong>Category</strong>: Dashboard & Monitoring<br>
<strong>Audience</strong>: Administrators, Engineers, Support Team<br>
<strong>Difficulty</strong>: Beginner to Intermediate<br>
<strong>Time Required</strong>: Approximately 30–45 minutes<br>
<strong>Prerequisites</strong>: Active ConnexCS Platform account with access to the Customer Portal<br>
<strong>Related Topics</strong>: <a href="https://docs.connexcs.com/customer-portal/cp-dashboard/">Customer Portal Overview</a>, <a href="https://docs.connexcs.com/logging/">Logging & Call Trace</a>, <a href="https://docs.connexcs.com/report/">Analytics & Reporting</a><br>
<strong>Next Steps</strong>: <a href="https://docs.connexcs.com/customer/alerts/">Configuring Alerts & Balance Notifications</a>, <a href="https://docs.connexcs.com/customer/stats/">Detailed Call Stats</a>, <a href="https://docs.connexcs.com/customer/cdr/">CDR Export</a><br>

</details>

The ConnexCS **Dashboard** provides a real-time overview of active customers, channels, and key system metrics. It includes interactive elements for monitoring traffic, analyzing trends, and customizing data displays.

## Overview

The **Dashboard** is the first page you see after logging in. It gives you a real-time summary of your system, including live channel usage, account totals, peak traffic and live call flows.

+ Summary cards show **Live Channels**, **Customers**, **Carriers** and **Rate Cards** at a glance.
+ Live sections update in real time, marked with a green **Live** badge.
+ For detailed account activities, use the **Menu** on the left.

<img src= "/misc/img/dash1.png" style="border: 2px solid #4472C4; border-radius: 8px;">

### Summary Cards

The four cards at the top of the Dashboard show your account totals:

| Card | Description |
| --- | --- |
| **Live Channels** | The number of channels currently in use, out of your total channel capacity (for example, `0 / 1,000`). The gauge shows usage as a percentage. |
| **Customers** | The total number of customers on your account. |
| **Carriers** | The total number of carriers on your account. |
| **Rate Cards** | The total number of rate cards on your account. |

#### Live Channels per Server (Total Servers Channels Utilization (Used/Total Allowed) in %)

Hover over the gauge on the **Live Channels** card to see a breakdown by server:

* **Total Servers**: The number of servers on your account.
* **Overall usage**: Channels in use out of total capacity, with the highest usage in the last 30 days (**30D Peak**).
* **Per server**: Each server's channels in use, its channel limit, usage percentage and 30-day peak, with a bar showing how full it is.

<img src= "/misc/img/dash7.png" style="border: 2px solid #4472C4; border-radius: 8px;">

### 7D Peak

Shows the highest traffic on your system in the last 7 days:

* **CPS**: The highest number of calls per second, with the date it happened.
* **Channels**: The highest number of channels in use at the same time, with the date it happened.

### Channels

A table of active channels, split into three tabs:

* **Customers**: Channels in use by each customer.
* **Carriers**: Channels in use by each carrier.
* **DIDs**: Channels in use by each DID.

Each tab is sorted by channels in use. When there is no traffic, the tab shows a message such as *No active customer channels*.

### Live Channels

Shows the number of active channels in real time on a **Graph**. Use the buttons at the top right of the section to change the view:

| Option | Description |
| --- | --- |
| **Legacy view** | Shows the live channels graph in the previous Dashboard design. |
| **C4** | Shows live channels on your **Class 4** (SIP switch) servers. |
| **C5** | Shows live channels on your **Class 5** (PBX) servers. |

When **C5** is selected, use the dropdown to choose how the channels are grouped:

* **Group by Server**: Shows channels for each Class 5 server.
* **Group by ID**: Shows channels for each ID.

When there are no active channels, the section shows a message such as *No C5 channels right now*.

### Customer / Provider Flow

Shows how live calls flow from your customers to your providers (carriers) in real time. Use it to see which customers are sending traffic and which carriers it is being routed to.

* Click **:material-fullscreen:** to expand the section to full screen.
* When there are no live calls, the section shows *No active flows*.

!!! Note "**This information is available for 7 days**"

=== "Channels"

    <img src= "/misc/img/dash2.png" style="border: 2px solid #4472C4; border-radius: 8px;">

=== "CPS"

    <img src= "/misc/img/dash3.png" style="border: 2px solid #4472C4; border-radius: 8px;">

=== "Customer/Provider Spend"

    <img src= "/misc/img/dash4.png" style="border: 2px solid #4472C4; border-radius: 8px;">

=== "Profit"

    <img src= "/misc/img/dash5.png" style="border: 2px solid #4472C4; border-radius: 8px;">

=== "Registration Count"

    <img src= "/misc/img/dash6.png" style="border: 2px solid #4472C4; border-radius: 8px;">

## Customization

+ Fully Customizable using [Custom Pages](/setup/settings/options/)

+ Users can modify and integrate analytics into the dashboard.

+ New reports and insights can be pushed dynamically.

This structured dashboard guide ensures customers can effectively monitor system performance, analyze data, and customize their experience with ConnexCS.
!!! Info " Download Control Panel Application"
    To download our Control Panel Application. Click ![alt text](image-4.png) on your browser while you are logged into your account and hit Install.
    <img src= "/customer/img/controlpanelapp.png" style="border: 2px solid #4472C4; border-radius: 8px;">

## Version of the Control Panel

The **Version** represents the deployed build or release identifier of the Control Panel currently running for the customer.

It reflects the exact codebase snapshot deployed in that environment.

---

### Purpose

The Version field enables:

- Identification of outdated deployments
- Correlation with known bugs or release notes
- Feature availability verification
- Upgrade or rollback decision-making
- Regression analysis
- Behaviour comparison across deployments

---

### When It Is Used

Version becomes relevant when:

- A feature behaves unexpectedly
- UI inconsistencies are reported
- A newly released feature is not visible
- A previously fixed bug appears again
- Behaviour differs across customers
- Engineering requires build verification

---

### Escalation & Governance Requirements

When handling control panel issues:

1. Confirm and log the Version.
2. Compare against the latest stable deployment.
3. If outdated:
   1. Confirm upgrade schedule.
   2. Check if issue is resolved in a newer release.
4. If on latest version:
   1. Escalate as potential new defect.
   2. Include Version in engineering report.

**Version must always be logged in technical escalations**

## Zone of the Control Panel

### Definition

The **Zone** identifies the infrastructure cluster or server environment where the customer instance is hosted.

It indicates the specific infrastructure region or deployment cluster responsible for serving that account.

---

### Purpose

The Zone field enables:

- Infrastructure-level debugging
- Identification of environment-specific issues
- Correlation of incidents affecting multiple accounts
- Faster routing to the correct DevOps / Network team
- Impact assessment during outages

---

### When It Is Used

Zone becomes relevant when:

- Call routing behaviour is inconsistent
- Performance degradation is reported
- SSL or domain configuration issues occur
- Database or service latency is observed
- Multiple customers report similar symptoms
- Infrastructure alerts are triggered

---

### Escalation & Governance Requirements

When escalating a technical issue:

1. Zone **must** be captured in the support ticket.
2. Verify whether other accounts in the same Zone are impacted.
3. If multi-account impact is identified, classify as a potential zone-level incident.
4. Route to the responsible infrastructure team.

**Zone is mandatory metadata for infrastructure debugging.**

[top of page]: /misc/img/topofpage.png "Top of Page"
[dashboard]: /misc/img/dashboard.png "Dashboard"
[profit]: /misc/img/profit.png "Graph Actions"
