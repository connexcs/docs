# Global Search

<details> <summary><strong>Document Metadata</strong></summary> <br>

<strong>Category</strong>: Getting Started → Control Panel → Global Search<br>
<strong>Audience</strong>: Administrators, Engineers, Support Team, All Control Panel Users<br>
<strong>Difficulty</strong>: Beginner<br>
<strong>Time Required</strong>: 5–10 minutes<br>
<strong>Prerequisites</strong>: ConnexCS account with access to the Control Panel<br>
<strong>Related Topics</strong>: <a href="https://docs.connexcs.com/logging/">Logging</a>, <a href="https://docs.connexcs.com/customer/routing/">Routing</a><br>
<strong>Next Steps</strong>: <a href="https://docs.connexcs.com/logging/">Logging</a><br>

</details>

**:material-menu-right: Global Search**

## Overview

**Global Search** lets you find any page, setting, record or document in the Control Panel from a single search box. You can also run common actions without leaving the page you are on.

Without Global Search, you need to know which menu a page or setting is under and navigate to it manually, which takes time on a platform with many sections.

With Global Search, you type what you are looking for (even in everyday words) and jump straight to it, whether it's a page, a customer, a call log or a documentation article.

You only see results that your user account has permission to open.

## Open Global Search

1. Click the **Search** bar in the header, or press **Ctrl + K** (Windows and Linux) or **⌘ + K** (Mac) from any page.
2. Start typing. Results appear immediately, grouped by type.
3. Use **↑** / **↓** to move through the results and press **Enter** to open one.
4. Press **Esc** or click **esc** in the search box to close it.

!!! tip "Move and resize the search window"
    You can drag the search window by its top edge and resize it from its edges.

<img src= "/misc/img/gs1.png" style="border: 2px solid #4472C4; border-radius: 8px;">

## What You Can Search

| Group | What it finds |
| --- | --- |
| **Pages** | Any page in the side menu that your account can open, for example *Rate Card*, *DID* or *Payments*. Search a menu section to see what's inside it. |
| **Page content** | Buttons, columns, tabs and settings inside pages, so you can find a setting without knowing which page it's on. |
| **On pages** | Text currently shown on pages you opened recently, such as dashboard figures, form values and chart labels. |
| **Customers** and **Carriers** | Customers and carriers by name or ID. |
| **Found in grids** and **Records** | Matching rows in the lists on your pages. Some lists, such as Alerts and Payments, are searched on the server. |
| **Data Browser** | Databases and tables in the Data Browser, if you have access to it. |
| **App Store** | Apps published in the App Store. |
| **Anvil app files** | Files in your Anvil apps. |
| **Documentation** | Articles from the ConnexCS documentation. |
| **Notifications** | Your current notifications. |
| **Look up** | Shortcuts for values you paste. See [**Pasting a Value**](#pasting-a-value) below. |
| **Create** | Shortcuts that open the "add new" form of a page, for example a new customer. |
| **Actions** | Control Panel commands. See [**Actions**](#actions) below. |

<img src= "/misc/img/gs2.png" style="border: 2px solid #4472C4; border-radius: 8px;">

### Search Tips

* **Small typos are fine.** `custmer` still finds *Customer*. <br><img src= "/misc/img/gs3.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br>
* **Matches are highlighted** in each result, and the line under a result shows where it's located.
* **Minimum characters**: Page content is searched from two characters, and server-side lists from three.
* **Everyday words work.** The search understands common alternative names:

| You type | Finds |
| --- | --- |
| *trunk*, *vendor*, *supplier* | **Carrier** |
| *client*, *account* | **Customer** |
| *number*, *phone number* | **DID** |
| *top up*, *recharge* | **Payments** |
| *bill*, *billing* | **Invoices** |
| *tariff*, *pricing* | **Rate Card** |
| *call history* | **CDR** |
| *logs*, *SIP trace* | **Logging** |

## Narrow Results

### Result Tabs

Once you type something, tabs appear under the search box: **All**, **Pages**, **Content**, **Data**, **Records**, **Apps**, **Docs**, **Files**, **Notifications** and **Actions**.

* Each tab shows how many results it has. Tabs with no results are hidden.
* Click a tab, or press **Tab** / **Shift + Tab** while typing to move between tabs.
* **All** shows the best few results from every group. A single tab shows up to 50 results.

### Shortcut Prefixes

Start your search with one of these characters to search only one type of result:

| Prefix | Searches | Example |
| --- | --- | --- |
| `>` | Actions | `> dark` <br><img src= "/misc/img/gs4.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br>|
| `?` | Documentation | `? billing` <br><img src= "/misc/img/gs5.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br> |
| `#` | Records | `# 1024` <br><img src= "/misc/img/gs6.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br>|

## Pasting a Value

Paste an **IP address**, **phone number** or **SIP Call-ID** into the search to get **Look up** shortcuts:

* **Search call logs for …** opens [Logging](https://docs.connexcs.com/logging/) and searches for the value.
* **Open call …** (for a Call-ID) opens that call directly in Logging.

<img src= "/misc/img/gs7.png" style="border: 2px solid #4472C4; border-radius: 8px;">

## Actions

Type `>` (or search for an action by name) to run Control Panel commands from the keyboard:

* Open or close the **CLI terminal** and the **AI agent**.
* Switch between the **classic and new design**, **light and dark mode**, and **classic and modern navigation**.
* **My profile**, **Change password**, **Change language**, **Change timezone**.
* **Open notifications**, **Customise header**, **Add or remove this page from favourites**.
* **Expand or collapse the side menu**, **Copy app version**.
* **Open authorization portal**, **Open compliance checklist** (when you have one), and **Log out**.
  
<img src= "/misc/img/gs8.png" style="border: 2px solid #4472C4; border-radius: 8px;">

!!! note "Available actions"
    The actions you see depend on the design (classic or new) you are using.

## Ask AI or Run a Command

Anything you type in the search box can also be sent elsewhere:

* **Ask AI**: Click **Ask AI** in the search box or press **Ctrl / ⌘ + I** to send your text to the AI agent. If the box is empty, a new AI chat opens.
* **Run in terminal**: Press **Ctrl / ⌘ + `** to run your text in the CLI terminal.

## Empty Search

Before you type anything, the search shows:

* **Recent**: The last few results you opened from the search.
* **Recently visited**: Menu pages you opened recently, however you navigated to them.
* **Actions**: The commands listed in [**Actions**](#actions).

### Privacy of Recent History

Recent results and recently visited pages are **saved only in your browser**.

They're not sent to or stored on ConnexCS servers.

* History is kept separately for each account and user, so people sharing a computer don't see each other's history.
* History doesn't follow you to another browser or device. Clearing your browser's site data removes it.
* Only pages, documentation, files, tables and apps are remembered.

!!! info "What's never saved"
    **Customers, carriers, list rows and values you paste are never saved** as recents.

    Text the search reads from your open pages is kept only while the tab is open, for up to 30 minutes. It is cleared when you log out and is never saved to your browser's storage. Password and other secret fields are never read.

## Keyboard Shortcuts

| Keys | Action |
| --- | --- |
| **Ctrl / ⌘ + K** | Open the search |
| **↑** / **↓** | Move through the results |
| **Enter** | Open the selected result |
| **Ctrl / ⌘ + Enter** | Open the selected result in a new browser tab |
| **Ctrl / ⌘ + C** | Copy a link to the selected result |
| **Tab** / **Shift + Tab** | Next / previous result tab |
| **Ctrl / ⌘ + I** | Ask the AI agent |
| **Ctrl / ⌘ + `** | Run the text in the CLI terminal |
| **Esc** | Close the search |

!!! tip "Mouse shortcuts"
    **Ctrl / ⌘-click** or middle-click a result to open it in a background tab, or right-click it to copy its link.