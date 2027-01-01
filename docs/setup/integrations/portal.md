# Portal

<details> <summary><strong>Document Metadata</strong></summary> <br>

<strong>Category</strong>: Setup & Configuration → Integrations → Portal<br>
<strong>Audience</strong>: Administrators, Engineers, Support Team<br>
<strong>Difficulty</strong>: Intermediate<br>
<strong>Time Required</strong>: 10–20 minutes<br>
<strong>Prerequisites</strong>: ConnexCS account with Integrations and Branding permissions, custom domain / CNAME record access<br>
<strong>Related Topics</strong>: <a href="https://docs.connexcs.com/setup/integrations/api/">API Integrations</a>, <a href="https://docs.connexcs.com/setup/integrations/portal/#multi-brand-support">Multi-Brand Support</a><br>
<strong>Next Steps</strong>: <a href="https://docs.connexcs.com/setup/integrations/api/">API Integrations</a>, <a href="https://docs.connexcs.com/setup/integrations/opaque-tokens/">Opaque Tokens</a><br>

</details>

**Setup :material-menu-right: Integrations :material-menu-right: Portal**

The **Portal** lets you add domains and sub-domains to the Control Panel, which the customer can access through the **Customer Portal**.

You can provide several domains for your customers through different brands, and each domain can have different permissions, currencies, default, etc.

!!! Note "Deployment"
    Customers are instructed to point a CNAME record to portal.connexcs.com; secure certificates are deployed automatically upon configuration.

## Portal Setup

**Step 1: Set up the CNAME record**

1. Access your domain account at your domain host.

2. Locate the page for updating your domain's DNS (Domain Name System) records.

    You can refer the page to as DNS Management, Name Server Management, or Advanced Settings.

3. Locate the `CNAME` records for your domain.

4. Add a new domain record (such as `portal.yourdomain.com`, where `yourdomain.com` is the domain that you own).

5. Point it toward `portal.connexcs.com.`

6. If asked, we recommend setting `TTL` at 300 (seconds), which is 5 minutes.

7. You can add the domain to ConnexCS as soon as you configure it.

!!! note "Your should expose your Customer Portal via a `CNAME` which you set up. This won't work with `A` records or pointing directly."

**Step 2: Add a Domain to Portal**

1. In **Portal**, click :material-plus:.
2. Enter the details in their respective fields of the ensuing window.
3. Click the **`Save`** button. Soon after, a certificate gets issued for the domain.

!!! note
    You should expose your Customer Portal via a `CNAME` that you setup. This won't work with `A` records or by pointing directly.

    <img src= "/setup/img/portal12.png"style="border: 2px solid #4472C4; border-radius: 8px;">

## Configuration Options

**_Click each tab to view the configuration details_**

=== "Basic"

    * **Domain:** The URL your customers use to access their portal.
    * **Brand Name:** The name that appears on the portal for your customers.
    * **Customer Sign up:** Allow customers to sign up independently.
    * **Carrier Sign up:** Allow carriers to sign up independently.
    * **Flags:**
        * **Email On Signup:** Sends an email when a new customer or carrier signs up through the portal, notifying you of the new signup.
    * **Currencies:** Choose the currencies available for your customers when they sign up.
    * **Template Customer:** Select a pre-configured template customer on your account, preset with default values and gets set when a customer independently creates their account via the portal (See "Template Customer example" below). Automatically replicate settings for new customers.

        Available values for this template are:

        + Customer [Fields in the customer itself, such as debit limit]
        + Routes
        + Payments (Any associated payment configurations are copied)
        + Alerts
        + Packages
        + Contracts (Required contracts (e.g., if two contracts are needed at sign-up) are duplicated automatically)

=== "User Access Area"

    Select the sections/features displayed to your customers (see "Override Options" below). Individual settings can be customized per customer.

    **Common**

    |Feature|Description|
    |-------|-----------|
    |**Balance**|Customer's current account balance.|
    |**CDR**|Displays detailed information for each call, such as call details and destination. [Click here to know more.](https://docs.connexcs.com/customer/cdr/)|
    |**Breakout**|Offers billing-accurate CDR insights, including customer profits, costs, billed amounts, ASR, and ACD. [Click here to know more.](https://docs.connexcs.com/customer-portal/cp-breakout/)|
    |**Latest Calls**|Provides records of recent incoming and outgoing calls and their SIP traces, and lets you run simulated calls. [Click here to know more.](https://docs.connexcs.com/customer/latest-calls/)|
    |**CLI**|View and manage the approved CLIs (caller IDs) for the account. [Click here to know more.](https://docs.connexcs.com/customer-portal/cp-cli/#steps-to-add-approved-clis)|
    |**Customer ACD**|View Average Call Duration as a total or per-carrier basis. [Click here to know more.](https://docs.connexcs.com/customer/stats/)|
    |**Customer ASR**|View Answer Seizure Ratio as a total or per-carrier basis. [Click here to know more.](https://docs.connexcs.com/customer/stats/)|
    |**Customer CPS**|View calls per second over time. [Click here to know more.](https://docs.connexcs.com/customer/stats/)|
    |**Customer Channels**|View customer channels. [Click here to know more.](https://docs.connexcs.com/dashboard/#channels)|
    |**Customer DTMF**|View DTMF percentages of each carrier. [Click here to know more.](https://docs.connexcs.com/customer/stats/#customer-carrier)|
    |**Carrier CPS**|View carrier's calls per second. [Click here to know more.](https://docs.connexcs.com/customer/stats/#customer-carrier)|
    |**Carrier Channels**|View carrier's channels. [Click here to know more.](https://docs.connexcs.com/customer/stats/#main)|
    |**Carrier DTMF**|View DTMF percentages of each carrier. [Click here to know more.](https://docs.connexcs.com/customer/stats/#customer-carrier)|
    |**Carrier Portal**|Allow portal access to your carrier, just like the Customer Portal.|
    |**Rate Card**|View Customer Rate Cards and Provider Rate Cards of your customer. [Click here to know more.](https://docs.connexcs.com/rate-card-building/)|
    |**DID**|View the list of DIDs. [Click here to know more.](https://docs.connexcs.com/customer/did/)|
    |**DID (Editable)**|Allows customers to edit their DIDs.|
    |**DID Destination Lock**|Locks the DID destination so that customers cannot change it.|
    |**DID Tags (Editable)**|Allows customers to add and edit DID tags for informational purposes. [Click here to know more.](https://docs.connexcs.com/customer/did/#advanced)|
    |**IP Auth (Editable)**|Allows customers to edit their IP Auth settings. [Click here to know more.](https://docs.connexcs.com/customer/auth/#ip-authentication)|
    |**SIP User Auth (Editable)**|Allows customers to edit their SIP User Auth settings. [Click here to know more.](https://docs.connexcs.com/customer/auth/#sip-user-authentication)|
    |**User Registration**|View active registrations. [Click here to know more.](https://docs.connexcs.com/customer-portal/cp-user-reg/)|
    |**Queue**|Routes calls to the longest-idle agent in a team-based call queue, similar to **Groups**. [Click here to know more.](https://docs.connexcs.com/customer-portal/cp-queue/)|
    |**Audio**|Allows customers to upload and store audio files for IVR or Queue PBX functions. [Click here to know more.](https://docs.connexcs.com/customer-portal/cp-audio/)|
    |**Interconnect Info**|Information on termination and origination addresses. [Click here to know more.](https://docs.connexcs.com/customer-portal/interconnect/)|
    |**Packages**|Offer predefined products and services. [Click here to know more.](https://docs.connexcs.com/customer/package/)|
    |**Show RTP Servers**|Displays the RTP Servers used by your customers.|
    |**Routes (Editable)**|View, configure and edit routing options for customers. [Click here to know more.](https://docs.connexcs.com/customer/routing/#configure-routing)|
    |**Summary**|Displays summaries of live calls (last 24 hours), daily and monthly. This data updates every hour. [Click here to know more.](https://docs.connexcs.com/customer-portal/cp-dashboard/#summary)|
    |**Data Management**|Allows customers to create custom persistent data storage. [Click here to know more.](https://docs.connexcs.com/customer-portal/cp-data-management/)|
    |**Route Public Notes (Edit)**|Allows customers to edit route notes that are displayed on the Customer Portal. [Click here to know more.](https://docs.connexcs.com/customer/routing/#notes)|
    |**Recording**|Allows customers to listen to recorded calls, if this feature is available on your account. [Click here to know more.](https://docs.connexcs.com/customer-portal/cp-recording/)|
    |**Download Recording**|Allows customers to download call recordings. [Click here to know more.](https://docs.connexcs.com/customer-portal/cp-recording/)|
    |**Invoice**|Allows customers to generate invoices. [Click here to know more.](https://docs.connexcs.com/customer/invoices/)|
    |**Status**|Create customer-facing status pages that automate outage and downtime notifications. [Click here to know more.](https://docs.connexcs.com/system-status/)|
    |**Public Status**|Makes the status page publicly visible.|
    |**Alert**|Allows customers to set alerts for Balance, ASR, ACD, CDR and more. [Click here to know more.](https://docs.connexcs.com/customer/alerts/)|
    |**Editable Balance Alerts**|Allows customers to edit the Balance alert threshold. [Click here to know more.](https://docs.connexcs.com/customer/alerts/)|
    |**Payments**|Displays the available payment methods. [Click here to know more.](https://docs.connexcs.com/customer/payment/)|
    |**Pending Bank Payments**|Displays any pending bank payments.|
    |**Block PayPal**|Hides PayPal as a payment method for the customer.|
    |**Block Stripe**|Hides Stripe as a payment method for the customer.|
    |**Voucher**|Enables pre-generated codes with a monetary value to be used for account top-ups. [Click here to know more.](https://docs.connexcs.com/voucher/)|
    |**Dialog**|Displays the status of current active calls on the account. [Click here to know more.](https://docs.connexcs.com/customer/dialogs/)|
    |**Transcription**|Allows customers to view transcriptions of their calls.|
    |**Contract**|Allows customers to view their contracts.|
    |**Document**|Allows customers to view and manage their documents.|
    |**Opaque Tokens**|Allows customers to create and manage opaque API tokens.|

    **Class 5 Access**

    |Feature|Description|
    |-------|-----------|
    |**AI-Agent**|Allows customers to create AI agents that handle calls automatically. [Click here to know more.](https://docs.connexcs.com/class5/ai-agent/)|
    |**App**|Create small drag-and-drop applications using [ConneXML](https://docs.connexcs.com/class5/connexml/). [Click here to know more.](https://docs.connexcs.com/class5/apps/)|
    |**Conference**|Allows multiple participants to interact simultaneously. [Click here to know more.](https://docs.connexcs.com/class5/creating-conference/)|
    |**IVR**|An automated telephone system that lets callers interact with the system using keypad inputs or voice. [Click here to know more.](https://docs.connexcs.com/class5/creating-ivr/)|
    |**Group**|Routes calls to a designated team based on your configured strategy. [Click here to know more.](https://docs.connexcs.com/class5/creating-group/)|
    |**Call Center**|Allows customers to create and manage call-center queues with agents and tiers.|
    

=== "Breakout"

    Customized report view that shows different levels of detail depending on whether the user is a carrier or a customer.Select the columns to display in the **Report :material-menu-right: Breakout Report**.

=== "CDR"

    Select which CDR fields are available for viewing by different user types. Select the columns to display in the **Management :material-menu-right: Customer :material-menu-right: [Choose Customer] :material-menu-right: CDR Report**.

=== "Advanced"

    * **Javascript:** You can ad Custom Javascript in the form of raw Javascript.

    For example,

    ```
    alert('Hello World');
    ```

    Or in reference to an external Javascript File. Ex:

    ```
    <script src="https://www.mydomain.com/custom.js"></script>

    ```

    * **CSS** Add custom CSS to modify how various elements are displayed. For example,

    ```
    h1 {
      display: block;
      font-size: 2em;
    }
    ```

    * **Upload Logo** - Upload your logo in `jpg`, `png` or `gif` format (max 350px wide) to **Management :material-menu-right: File :material-menu-right: Public**. 
    
        A list of available files will now appear in the "Upload Logo" Box.
    * **Footer** - Enter text to display at the bottom of the page, for example _Copyright My Company_

=== "SMTP"

    You can now associate brands with Portal, and send an e-mail with your brand or domain name with this feature.

    A customer can sign into the various domains available in the system.

    Each domain can have different price points, support levels, features, etc.

!!! example "Template Customer example"
    If you want to give all your customers $5.00 credit, create an account from: Management :material-menu-right: Customer. Add $5.00 in Payments for that account.

    When a new customer creates an account from the Customer Portal, they will see a payment created for $5.00 at the same time of account creation.

!!! note "Override Options"
    To override these options for specific customers, go to **Management :material-menu-right: Customer :material-menu-right: [Choose Customer] :material-menu-right: Edit :material-menu-right: Config :material-menu-right: Portal Access**.

    Select items from the "Show" heading to display the feature, or from the Hide options to prevent it from appearing.

**Steps to create a new Domain**:

1. Go to **Setup :material-menu-right: Integrations :material-menu-right: Portal**. <img src= "/setup/img/smtp2.jpg" style="border: 2px solid #4472C4; border-radius: 8px;">

2. Click on `+` button and click on the **SMTP** tab.

3. A window with several fields will appear. You need to fill out the fields:

    3.1 **Server**: ConnexCS defines the SMTP server for your brand or domain.

    3.2 **Username**: Define the name you want for the domain.

    3.3 **Password**: Define the password for the e-mail address.

    3.4 **From Email Address**: This defines the name of your domain e-mail.

**Steps to add Domain to the Customer**:

1. Go to **Management :material-menu-right: Customer :material-menu-right: Customer Name**.
2. Select the customer you want to associate with the brand.
3. Click on **`Edit`.**
4. Click on **`Config`** and in the **Domain** field you can select the domain from the dropdown menu.
5. Click on `Save` and the customer will be associated with that particular Domain/ Brand.
<img src= "/setup/img/smtp1.jpg" style="border: 2px solid #4472C4; border-radius: 8px;">

!!! Note
    1. Multiple customers can be associated with one domain.
    2. Only one customer can log in to one Domain.

## User Access

To configure Users to access the Customer Portal, follow the steps to [**Add Contact**](https://docs.connexcs.com/customer/main/#contacts).

Any Contact configured on the account can login to the Customer Portal.

!!! note "Opaque Tokens"
    Opaque Tokens are now available in the Customer Portal as well. Enable **Opaque Tokens** to allow your customers to create and manage their own opaque API tokens.

    Customers need an opaque token to use the Customer Portal API, because it no longer accepts Basic Auth. See [**Customer Administration**](https://docs.connexcs.com/api/#customer-administration) for details. Logging in to the portal with a username and password still works as before.

## Multi Brand Support

By leveraging a single ConnexCS account, customers can seamlessly run multiple brands, each with its own distinct identity and customer base.

It's achieved by deploying independent customer portals tailored to the specific needs and preferences of each target market.

### Key Benefits

+ **Enhanced Market Penetration**:

Effectively reach and engage customers across various market segments, such as residential, business, wholesale, and international, with tailored offerings and pricing strategies for each.

Enter new markets and capture new customer bases without the overhead of managing separate infrastructure or systems.

+ **Improved Customer Segmentation**:

Maintain clear separation between customer groups, ensuring data privacy and preventing cross-contamination of services.

Deliver personalized experiences to each customer segment with customized features, pricing plans, and support channels within their dedicated portal.

+ **Increased Profitability**:

Develop and implement distinct pricing and service packages for each brand, maximizing revenue generation from each customer segment.

Reduce operational costs and improve efficiency by managing multiple brands from a single, centralized platform.

+ **Enhanced Brand Differentiation**:

Preserve the unique identity and brand image of each brand within the ConnexCS ecosystem.

Foster stronger customer loyalty by providing a seamless and personalized experience for each brand's customer base.

### ConnexCS Multi-Brand Management empowers businesses to:

+ **Operate on all levels of the market**:
  From SMBs to enterprises and wholesale, effectively serve diverse customer needs with tailored offerings.

+ **Maximize revenue potential**:
  Capture a larger market share and increase profitability by effectively targeting and serving distinct customer segments.

+ **Gain a competitive edge**:
  Differentiate themselves in the market by offering a unique and personalized experience to each customer segment.

## Pending Bank Payments

The **Pending Bank Payments** feature allows customers to notify you when they have made a **manual bank transfer** to your bank account.

This is useful when the bank transfer is made **outside of any payment integration** supported by the platform.

### How it works

1. **Customer makes a bank transfer**
      1. The customer transfers money directly to your bank account using their preferred banking method.
      2. This payment isn't processed through any payment integration.

2. **Customer submits the payment**
      1. The customer enters the **amount transferred** in the customer portal.
      2. The payment is then added to their account with a **Pending** status.

3. **Admin verifies the payment**
      1. You can view the pending payment from your side.
      2. Check your bank account to confirm that the transfer has been received.

4. **Activate the payment**
      1. Once you have confirmed the bank transfer, you can mark the payment as **active**.
      2. The amount is then applied to the customer's account balance.

!!! Example "Example"
    A customer transfers **500 dollars** directly to your bank account.<br>The customer enters **500 dollars** under Pending Bank Payments in the portal.</br>The payment appears in your system as:<br>**Amount:**500 dollars</br>**Status:** Pending.<br>After you confirm the 500 dollars transfer in your bank account, you can activate the payment, and the amount will be credited to the customer's account.</br>

> **Note:** Pending Bank Payments doesn't verify or process the bank transfer automatically. The payment must be manually verified against your bank account before being activated.
