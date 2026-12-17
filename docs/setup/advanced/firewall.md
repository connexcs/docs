# Firewall

<details> <summary><strong>Document Metadata</strong></summary> <br>

<strong>Category</strong>: Setup & Configuration → Advanced Settings → Firewall<br>
<strong>Audience</strong>: Administrators, Engineers, Support Team<br>
<strong>Difficulty</strong>: Intermediate<br>
<strong>Time Required</strong>: 10–15 minutes<br>
<strong>Prerequisites</strong>: ConnexCS account with access to the Setup → Advanced section<br>
<strong>Related Topics</strong>: <a href="https://docs.connexcs.com/security/">Security</a>, <a href="https://docs.connexcs.com/customer/auth/#ip-authentication">IP Authentication</a>, <a href="https://docs.connexcs.com/setup/settings/servers/">Servers</a><br>
<strong>Next Steps</strong>: Access Control<br>

</details>

**Setup :material-menu-right: Advanced :material-menu-right: Firewall**

## Overview

The ConnexCS **Firewall** protects your servers by blocking IP addresses that attack or scan them. It has two tabs:

* **Live Firewall**: Shows the addresses blocked automatically by the **Smart Application Firewall** on your servers, in real time.
* **Legacy Firewall**: Lets you block individual IP addresses manually.

## Live Firewall

The **Live Firewall** tab shows every address currently blocked by the Smart Application Firewall across your servers. Addresses are detected and blocked automatically, so there's nothing to configure.

!!! note "Removing a block"
    You can't remove automatic blocks yourself. If you want a block removed, contact ConnexCS support.

<img src= "/setup/img/firewalllive.png" style="border: 2px solid #4472C4; border-radius: 8px;">

### Live Updates

The page updates automatically. The time since the last update is shown at the top right, for example *Updated 5 s ago*.

* Click **`Pause`** to stop the automatic updates, for example while you look through the list.
* Click **`Refresh`** to load the latest data straight away.

### Summary Cards

| Card | Description |
| --- | --- |
| **Blocked Now** | The number of addresses currently blocked, with the number of different block reasons and how many blocks have expired. |
| **Servers Reporting** | How many of your servers are sending firewall data, out of the total, and how many aren't responding. |
| **Top Reason** | The most common block reason, and how many of the current blocks it accounts for. |

### Server Status

Under the summary cards, each server is listed with its status:

* **:material-check-circle-outline: Server name**: The server is reporting, with the number of addresses it has blocked.
* **:material-alert-circle-outline: Server name**: The server isn't responding, with the error message. Click **Retry** to try again.

### Blocks by Reason

Shows how many addresses are blocked for each reason, with a bar for each one.

| Reason | Description |
| --- | --- |
| **apiban** | The address is on the APIBAN list, a shared blocklist of IP addresses known to attack VoIP systems. |
| **unspecified** | The address was blocked without a specific reason being recorded. |
| **user-agent** | The address sent SIP requests with a User-Agent known to belong to attack or scanning tools. |
| **scanner** | The address belongs to a known network scanner. |
| **reg-scan** | The address made repeated failed SIP registration attempts, a sign of password guessing. |
| **injection** | The address sent requests containing injection attacks, such as malicious code in SIP headers. |

### Current Blocks

A list of the blocked addresses. Use **Filter by address, reason, detail or server** to search the list.

| Column | Description |
| --- | --- |
| **Address** | The blocked IP address. |
| **Reason** | Why the address was blocked. See [**Blocks by Reason**](#blocks-by-reason) above. |
| **Detail** | More information about the block, such as the scanner's name (for example *censys.io*), the User-Agent (for example *friendly*) or the result (for example *no-success*). |
| **Server** | The server that blocked the address. |
| **First seen** | How long ago the address was first blocked. |
| **Expires** | When the block ends, for example *in 6 d 15 h*. Shows **expired** once the block has ended. |

## Legacy Firewall

Use the **Legacy Firewall** tab to block an IP address manually.

The list shows each manual block with its **Date**, **IP**, **Action** and **Notes**.

### Block an IP Address

1. Click **:material-plus:**.
2. Enter the **IP** address you want to block. You can only enter a **single IP Address**.
3. Select **Block** from the **Action** dropdown menu.
4. You can add additional information in the **Notes** section, for example the reason for the block.
5. Click **`Save`**.

<img src= "/setup/img/firewalllegacy.png" style="border: 2px solid #4472C4; border-radius: 8px;">

### IP Lookup

Click an IP address in the list to open **IP Lookup**, which shows information about where the address is located and who it belongs to.

| Information | Fields |
| --- | --- |
| **Address** | **Ip** and **Version** (IPv4 or IPv6). |
| **Location** | **City**, **Region**, **Region Code**, **Postal**, **Latitude** and **Longitude**. |
| **Country** | **Country**, **Country Name**, **Country Code**, **Country Code Iso3**, **Country Capital**, **Country Tld**, **Continent Code**, **In Eu**, **Country Calling Code**, **Country Area** and **Country Population**. |
| **Time** | **Timezone** and **Utc Offset**. |
| **Currency and Language** | **Currency**, **Currency Name** and **Languages**. |
| **Network** | **Asn** (the network's Autonomous System Number) and **Org** (the organisation or ISP that owns the address). |

<img src= "/setup/img/firewalliplookup.png" style="border: 2px solid #4472C4; border-radius: 8px;">

## Threat Detection System

**Threat Detection** is always on and, along with other key identifiers, analysing traffic hitting our platform.

It primarily pays attention to authentication failures on both registration and the firewall at a particular threshold.

If it exceeds certain criteria, the system will issue a system-wide block.

## Remove an IP from the Blocked list

If you inadvertently blocked a valid attempt from your client or carrier, you can unblock it by selecting the checkbox next to the IP address and clicking on the delete icon.

!!! note "Updating removed IP"
    After you remove an IP from the block list, it can take up to 15 minutes to get updated across the entire platform.

## False Positive

If you have a customer or carrier who makes several unauthorised calls, they may get added to the Block list.

## False Negatives

You may see attempts hit your switch that aren't authorized and then fail.

These are attempts that our system has effectively declined to process.

You don't need to take further action to stop these calls.

It's important that calls such as these are visible for two reasons:

1. If we block an IP address too soon, this may be a customer who is trying to connect with you. Once blocked, you lose the ability to view debugging information since the packets get dropped before logging.
2. If we block an IP address too soon, we lose the ability to identify attack patterns and profile an attack. Having some data allows us to see progressive attacks spanning several IP addresses.
