# Magrathea

<details> <summary><strong>Document Metadata</strong></summary> <br>

<strong>Category</strong>: Carrier Integration / Number Management<br>
<strong>Audience</strong>: Administrators, Support Team, NOC Team<br>
<strong>Difficulty</strong>: Beginner<br>
<strong>Prerequisites</strong>: Active ConnexCS account with the Magrathea app available in the Control Panel; Magrathea API username and password; a ConnexCS carrier that represents Magrathea<br>
<strong>Related Topics</strong>: <a href="https://docs.connexcs.com/carrier/">Carrier</a>, <a href="https://docs.connexcs.com/customer/did">DID</a>, <a href="https://docs.connexcs.com/setup/appstore/">App Store</a><br>
<strong>Next Steps</strong>: Sign in, choose your Magrathea carrier, then buy or import your first number<br>

</details>

## Overview

The Magrathea app runs your Magrathea carrier account from inside the ConnexCS Control Panel. You can buy UK numbers, route them, and keep them in step with your ConnexCS DID records without switching to the Magrathea portal.

Magrathea only supplies UK numbers. Phone numbers and prefixes must start with **44**, the UK country code, and contain digits only.

## Why Use Magrathea?

Managing a carrier account and a switch separately means every number is bought in one place and recorded in another, and the two drift apart. With the app you can:

- Buy a number and create its DID record in one action.
- Spot numbers that exist in only one of the two systems, and fix them.
- Change where a number rings at Magrathea and in ConnexCS from the same screen.
- Find numbers that are never called.

## Key Features

- **Account Overview**: Live balance, tariff band, account details, SIP IP addresses and recent calls.
- **Number Purchasing**: Search by prefix and buy single numbers, or blocks of up to 100 consecutive numbers.
- **Routing and Features**: Set up to three targets per number (PSTN or SIP), and switch Caller ID and Anonymous Call Rejection on or off.
- **Regulatory Information**: Submit the account holder details Magrathea asks for.
- **Number Reconciliation**: Tags show whether each number is in ConnexCS, on Magrathea, or both.
- **Clean Up**: Find and remove numbers that are no longer active on Magrathea.
- **Usage Report**: See when each number was last used as caller ID and as destination, with CSV export.
- **Fund Transfers**: Move funds to another Magrathea account.
- **Nine Lookup**: Check the status and data records of a nine number.

## Getting Started

Setup has two parts: sign in with your Magrathea API credentials, then choose the ConnexCS carrier that represents Magrathea.

### Sign In

1. In the Control Panel, click **Magrathea** in the left-hand navigation. The header shows a **Connected** or **Not Connected** tag.
2. Enter your Magrathea API **Username** and **Password** (at least 4 characters).
3. Click `Sign in`.

Once connected, the header shows **Signed in as** your username, with `Refresh` and `Log Out` buttons. Credentials are encrypted at rest and never sent back to the browser. `Log Out` removes them.

### Choose the Magrathea Carrier

Every number you buy is saved as a DID on a ConnexCS carrier, so the app needs to know which one to use.

1. Open the **My Numbers** tab.
2. Click the gear icon (**Carrier settings**) in the top-right corner of the panel.
3. Select your Magrathea carrier.
4. Click `Save Carrier`.

<img src="/apps/img/magrathea-carrier-settings.png" alt="Choosing the Magrathea carrier in Carrier settings" style="border: 2px solid #4472C4; border-radius: 8px;">

!!! warning "Set the carrier first"
    Set the carrier before you buy anything. Without one, purchases still go through at Magrathea but are not saved to your DID database or shown in My Numbers.

## Magrathea Tabs

The app has seven tabs, each covering one job.

| Tab | What it is for |
| --- | --- |
| **Overview** | Balance, promotional funds, tariff band, restriction level, account details, SIP IP addresses and recent calls |
| **Purchase Numbers** | Search for free numbers and buy them one at a time or as a block |
| **Number Management** | Look up a number and change its routing, features and account holder information |
| **My Numbers** | Every number you hold, where it was found, bulk checks, clean-up and the usage report |
| **Number Blocks** | Find a block you own, delete numbers in it or reactivate it |
| **Billing** | Current balance, promotional funds and transfers to another Magrathea account |
| **Nine Lookup** | Status and data records for a nine number |

### Number Status Tags

In **My Numbers**, each number carries two tags that show where it was found.

| Tag | Meaning |
| --- | --- |
| **ConnexCS** | The number has a DID record on your switch |
| **Not in ConnexCS** | No DID record exists for it |
| **Magrathea** | The number is active on your Magrathea account |
| **Not on Magrathea** | Magrathea does not list it as active |
| **Magrathea check failed** | The check could not be completed |
| **Magrathea not checked** | No check has been run yet |
| **Not a UK number** | It does not start with 44, so it cannot be on Magrathea |

## How to Use Magrathea

Numbered markers on the screenshots match the step numbers beside them.

!!! warning "Live account"
    Every purchase and delete below changes your live Magrathea account. The app asks you to confirm each one.

### View Your Account

1. Open the **Overview** tab. The top row shows available funds, promotional funds, tariff band and restriction level.
2. Review the panels below it:
    - **Account Details**: account number, company, address, VAT number and contact emails.
    - **SIP IP Addresses**: the IP addresses allowed to send SIP traffic to your account.
    - **Recent Calls**: date, time, caller, dialled number, destination, duration in seconds and cost.
3. Click `Refresh` in the header to reload the data.

<img src="/apps/img/magrathea-overview.png" alt="Overview tab of the Magrathea app" style="border: 2px solid #4472C4; border-radius: 8px;">

### Buy Individual Numbers

1. Open the **Purchase Numbers** tab.
2. In **Number / Range**, type the start of the number you want, for example `441276` or `44127655`. Spaces are ignored and the maximum is 12 digits.
3. Set **Quantity** (1 to 50).
4. Click `Search`. If nothing is found, try a shorter prefix.
5. Click `Claim` next to one number, or tick several and click `Purchase Selected`.
6. Confirm. Each number is allocated and activated at Magrathea, then saved to your DID database.

<img src="/apps/img/magrathea-purchase-numbers.png" alt="Searching for available numbers on the Purchase Numbers tab" style="border: 2px solid #4472C4; border-radius: 8px;">

### Buy a Block of Consecutive Numbers

1. On **Purchase Numbers**, go to **Purchase a Number Block**.
2. Enter a prefix in **Number / Range**.
3. Set **Min Size** and **Max Size** (up to 100).
4. Click `Show Numbers` to list blocks with between Min and Max free numbers. Click a block to see its numbers.
5. Click `Purchase Block` and confirm. The app buys **Max Size** consecutive numbers.

<img src="/apps/img/magrathea-purchase-block.png" alt="Purchase a Number Block form" style="border: 2px solid #4472C4; border-radius: 8px;">

Magrathea picks the block from what is free, so it may not match a very specific prefix. Give a whole block to a single customer.

### Change Where a Number Rings

1. Open the **Number Management** tab.
2. Enter a full or partial number in **Phone Number**.
3. Click `Look Up`. Matching numbers from your DID database appear in the table.
4. Click the number’s row to open its Magrathea settings.
5. Under **Targets**, click the target to change (#1 to #3).
6. Choose **Phone Number (PSTN)** or **SIP**, enter the destination and click `Save Destination`.

<img src="/apps/img/magrathea-number-management.png" alt="Looking up a number on the Number Management tab" style="border: 2px solid #4472C4; border-radius: 8px;">

To change the ConnexCS side instead (DID destination, notes, active or deactivated), click `Edit` on the row, then `Save Changes`.

### Change Features and Account Holder Information

1. Look up the number in **Number Management** and click its row. **Status** and **Expiry** are shown as Magrathea reports them.
2. Under **Features**, click `Enable` or `Disable` for Caller ID or Anonymous Call Rejection.
3. Under **Account Holder Information**, enter the regulatory details Magrathea asks for (up to 80 characters) and mark the number as UK or international.

### View and Filter Your Numbers

1. Open the **My Numbers** tab. Each row shows the customer, the destination in ConnexCS and in Magrathea, and the status.
2. Use **Filter by number** to narrow the list.
3. Use the Magrathea state menu to show only numbers in one state.
4. Click `Refresh` in the panel for the latest data, because the list is cached.

<img src="/apps/img/magrathea-my-numbers.png" alt="My Numbers tab with filters and status tags" style="border: 2px solid #4472C4; border-radius: 8px;">

### Add a Number Bought Outside the App

1. In **My Numbers**, enter the full 12-digit number in **Add a number from your Magrathea account**, for example `441276555004`.
2. Click `Add Number`. The app confirms the number is active on Magrathea and lists it.
3. If the row shows **Not in ConnexCS**, open its actions menu (the three dots).
4. Choose **Add to ConnexCS** to create the DID record.

<img src="/apps/img/magrathea-add-number.png" alt="Adding an existing number and creating its DID record" style="border: 2px solid #4472C4; border-radius: 8px;">

Click `Manage` on any row to open that number in **Number Management**.

### Check Numbers Against Magrathea

1. In **My Numbers**, tick numbers, or use `Select` to pick the page, the filtered results or every number.
2. Click `Check on Magrathea`. A progress bar shows how far it has got; click `Stop` to end early.

Results are remembered between visits.

### Find Unused Numbers

1. In **My Numbers**, click `Usage Report`.
2. Click `Run Report` (`Run Again` if a report already exists). Each number shows when it was last used as caller ID (CLI) and as destination, or **Never**.
3. Filter by **Used** or **Never used**.
4. Click `Export CSV` to download the results.

<img src="/apps/img/magrathea-usage-report.png" alt="DID Usage Report window" style="border: 2px solid #4472C4; border-radius: 8px;">

Magrathea only returns recent calls. The app saves the history each time you run the report, so it becomes more complete over time.

### Clean Up Numbers You No Longer Hold

1. In **My Numbers**, click `Clean Up`, or `Clean Up Selected` with numbers ticked.
2. Review the list. The app checks each UK number with Magrathea and shows those that no longer look active, with the reason.
3. Tick the numbers to remove, click `Delete Selected` and confirm.

<img src="/apps/img/magrathea-clean-up.png" alt="Clean Up window when there are no UK numbers to check" style="border: 2px solid #4472C4; border-radius: 8px;">

Nothing is deleted until you confirm, and non-UK numbers are skipped. If every check fails the same way, the app suggests nothing, because that usually means a login or connection problem.

### Manage a Number Block

1. Open the **Number Blocks** tab.
2. Enter any number inside a block you own in **Number in Block**.
3. Click `Look Up`. The app lists the block’s numbers and whether each one is in your DID database.
4. Choose `Delete Selected`, `Delete Whole Block` or `Reactivate Block`.

<img src="/apps/img/magrathea-number-blocks.png" alt="Looking up a block on the Number Blocks tab" style="border: 2px solid #4472C4; border-radius: 8px;">

### Delete Numbers

!!! warning "Deletion is immediate"
    Deleting a number deactivates it at Magrathea and removes it from your DID database. It stops working immediately.

- **One number**: click `Delete` in Number Management, choose **Delete** from the row’s actions menu in My Numbers, or click `Delete Number` on its detail view.
- **Several numbers**: tick them in My Numbers and click `Delete Selected`.
- **Numbers in a block**: look up the block in Number Blocks, then use `Delete Selected` or `Delete Whole Block`.

Deleted numbers are listed under **Deleted from database** in Number Management. If Magrathea refuses to deactivate a number, the app keeps its DID record and shows the error.

### Transfer Funds

1. Open the **Billing** tab.
2. Enter the destination account number in **To Account**.
3. Enter the **Amount** (more than 0 and at most 1,000).
4. Click `Transfer` and confirm.

<img src="/apps/img/magrathea-billing.png" alt="Transfer Funds form on the Billing tab" style="border: 2px solid #4472C4; border-radius: 8px;">

!!! warning "Transfers are final"
    A transfer cannot be undone. Check the account number before you confirm.

### Look Up a Nine Number

1. Open the **Nine Lookup** tab.
2. Enter the number in **Nine Number**.
3. Click `Look Up` to see its status and data records.

<img src="/apps/img/magrathea-nine-lookup.png" alt="Nine Lookup tab" style="border: 2px solid #4472C4; border-radius: 8px;">

## Troubleshooting

Most problems come from number format, a missing carrier, or a slow response from Magrathea.

| What you see | What to do |
| --- | --- |
| **Must start with 44 and contain only digits** | Enter the number in UK format without + or a leading 0, for example `441276555004` |
| **No available numbers start with …** | Use a shorter prefix, for example `441276` instead of `44127655` |
| **Select and save the Magrathea carrier above to see purchased numbers** | Choose the carrier through the gear icon on My Numbers |
| **Bought at Magrathea, but could not be saved to the DID database** | The number is yours at Magrathea. Add it with `Add Number` on My Numbers, then **Add to ConnexCS** |
| **Login Failed** / **Invalid username or password** | Check your Magrathea API credentials and sign in again |
| **Unable to Connect** | Click `Try Again`. If it keeps failing, `Log Out` and sign in again |
| **Still working…** | Magrathea is slow to respond. Keep the page open |
| **The request timed out** | Magrathea did not answer within 30 seconds. Try again |
| A number shows **Not in ConnexCS** | It is on Magrathea but has no DID record. Use **Add to ConnexCS** from its actions menu |
| A number shows **Not on Magrathea** | It has a DID record but is not active at Magrathea. Consider `Clean Up` |
| Every number shows **Never** in the usage report | Magrathea has no recent calls for the account. Run the report again after calls are made |