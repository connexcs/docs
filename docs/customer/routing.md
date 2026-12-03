# Ingress Routing

<details> <summary><strong>Document Metadata</strong></summary> <br>

<strong>Category</strong>: Customer Account Management / Call Flow Configuration<br>
<strong>Audience</strong>: Administrators, Engineers, Support Team<br>
<strong>Difficulty</strong>: Intermediate to Advanced<br>
<strong>Time Required</strong>: Approximately 1–2 hours<br>
<strong>Prerequisites</strong>: Active ConnexCS account with “Customer” module access, a configured Customer Rate Card, and basic understanding of SIP/VoIP call routing and authentication<br>
<strong>Related Topics</strong>: <a href="https://docs.connexcs.com/routing/">Routing Overview</a>, <a href="https://docs.connexcs.com/customer/auth/">Customer – Auth</a><br>
<strong>Next Steps</strong>: <a href="https://docs.connexcs.com/routing-strategy/">Create & Apply Routing Strategies</a>, <a href="https://docs.connexcs.com/customer/routing/#security-controls">Ingress Routing Best Practices & Security Controls</a><br>

</details>

**Management :material-menu-right: Customer :material-menu-right: [Customer Name] :material-menu-right: Routing**

## Overview

Ingress Routing is the process that allocates an incoming call (dialed by our customers) based on the assigned Customer Rate Card, which then Egresses the call to a specified provider. This makes it possible to deploy several rate cards both with and without a prefix.

### Ingress Routing Process

1. **Traffic Entry**: Incoming call traffic enters ConnexCS
2. **Authentication Check**:
      1. The system verifies the call (outbound) based on the defined authentication method.
      2. If authentication fails, the call is rejected.
3. **Routing Decision**:
      1. Calls are routed based on predefined rules,Tech Prefix or Dial Strings.
4. **Call Processing**:
    1. Successfully authenticated calls proceed to the designated destination.
    2. Billing and reporting data are updated accordingly.

!!! question "How it works?"
    ```mermaid
    graph TD
    A[Traffic Entry] --> B[Authentication Check]
  
    B -- Authentication Passed --> C[Routing Decision]
    B -- Authentication Failed --> D[Call Rejected]
  
    C -- Apply Routing Rules --> E[Call Processing]
  
    E -- Forward Call --> F[Provider]
    E -- Update --> G[Billing & Reporting]
    ```

!!! Info "The multiple routes can be differentiated on the basis of _Tech Prefix_ or _Dial Strings_."

!!! info "Routing Templates and more"
    Create templates for customer routing in [**Routing Global**](https://docs.connexcs.com/global-routing/).

    For more information on Routing, see [**Routing Setup**](https://docs.connexcs.com/video-guide/#routing-setup) in our Video Guides for a detailed walk-through. 
    
    You can find additional documentation in the [**Routing Overview**](https://docs.connexcs.com/routing/) and [**Routing Strategy**](https://docs.connexcs.com/routing-strategy/) sections.

### Multi-Tenancy

**Multi-tenancy** routing enables multiple customers to share the same routing infrastructure while ensuring that calls are routed to the appropriate destination based on configurable routing identifiers.

When several routes exist, the platform requires a mechanism to distinguish which route should process an incoming call.

ConnexCS supports two methods for identifying the correct route in a multi-tenant environment:

* **Dial String**
* **Tech Prefix**

These methods can be used independently depending on how customer traffic is presented to the platform.

#### Dial String

The **Dial String** method routes calls by matching the dialled number against a configured dial pattern.

**During routing**:

1. The platform evaluates the dialled number against the configured Dial String (dial pattern).
2. If the dialled number matches the configured pattern, the route is considered eligible for call routing.
3. If multiple routes exist, only those with matching Dial Strings are evaluated further according to the routing strategy.
4. If no Dial String is configured, the route matches **all** dialled numbers and attempts to route every call.

```mermaid
flowchart TD
    A[Incoming Call] --> B[Read Dialled Number]
    B --> C{Dial String Configured?}

    C -- No --> D[Match All Dialled Numbers]
    D --> E[Route Eligible for Routing]
    E --> F[Apply Routing Strategy]
    F --> G[Forward Call]

    C -- Yes --> H[Compare Dialled Number<br/>with Dial String Pattern]
    H --> I{Pattern Matches?}

    I -- No --> J[Route Not Eligible]
    J --> K[Evaluate Next Route or Reject Call]

    I -- Yes --> E
```

This method is commonly used to separate customer traffic based on destination number patterns without requiring any prefixes to be added to the dialled number.

---

#### Tech Prefix

The **Tech Prefix** method routes calls using a technical prefix appended to the dialled number.

**During routing:**

1. The platform checks whether the dialled number contains a configured Tech Prefix.
2. The received Tech Prefix is compared against the Tech Prefix configured on each route.
3. The matching route is selected for further routing evaluation.
4. The Tech Prefix can then be removed before the call is forwarded to the destination, ensuring that the called party receives the original dialled number.

```mermaid
flowchart TD
    A[Incoming Call] --> B[Read Dialled Number]
    B --> C{Tech Prefix Present?}

    C -- No --> D[Route Not Eligible]
    D --> E[Evaluate Next Route or Reject Call]

    C -- Yes --> F[Extract Tech Prefix]
    F --> G[Compare with Configured<br/>Route Tech Prefixes]

    G --> H{Matching Route Found?}

    H -- No --> D

    H -- Yes --> I[Select Matching Route]
    I --> J[Remove Tech Prefix]
    J --> K[Apply Routing Strategy]
    K --> L[Forward Call with Original Dialled Number]
```

This method is commonly used when multiple customers or routes share the same routing infrastructure but require deterministic route selection based on a unique technical identifier embedded in the dialled number.

## Configure Routing

View and configure existing routes on the Routing tab in the Customer card. To create a new route, click `+` in **Ingress Routing**.

   <img src= "/customer/img/ingress-routing1.png" style="border: 2px solid #4472C4; border-radius: 8px;">

### Basic

+ **Rate Card**: Also known as Tariff, this allows you to select the rate card used on a customer's account. You can handle these calls in the following three ways:

    + **Internal**: Send a call to the ConnexCS Class5 (Voice Mail, Interactive Voice Response (IVR), etc.).
    + **Extension**: (uses SIP users in Customer :material-menu-right: Auth configured SIP Users) Send a call to a Session Initiation Protocol (SIP) Authenticated user on the account.
    + **Customer IP**: (uses IPs in Customer :material-menu-right: Authconfigured IPs) Send a call from an agent back to the customer's Private Branch eXchange (PBX), using either the Tech Prefix (e.g.: #9) or a Dial String (e.g.: `^[0-9](4)$`).

+ **Tech Prefix**: This lets you distinguish a route from an inbound party.
  When several customers share the same IP address, each customer needs an individual Tech Prefix so the switch can route calls correctly.
  It enables service providers to differentiate between several rate cards. You also have an option to generate a random number in one click.
+ **Dial String Prefix Set**: Helpful for commonly used sets of prefixes. Rather than entering a complete list of prefixes for the UK, for example, you can create a predefined Prefix Set (defined under **Setup :material-menu-right: Advanced :material-menu-right:** [**Prefix Set**](/setup/advanced/prefix-set/)) and then select it here for appropriate customers. A Prefix Set can also be a [global list](/setup/advanced/prefix-set/#use-2-global-lists) or a [number database](/setup/advanced/prefix-set/#use-3-number-database).
+ **Dial String**: Only allows a dialled number to pass through if it matches the defined dial string (or "dial pattern"). (If you customer enters nothing, it matches everything and attempts to send all calls).

+ **Enabled**: You can enable and [disable](https://docs.connexcs.com/customer/routing/#disabled-routes) the routes here.
+ **Auto (*Only when you select Internal*)**: It generates dial strings from all possible internal extensions.
+ **PBX Server (*Only when you select Internal*)**: A private phone system that connects internal extensions and routes calls to external networks.
+ **Inter Customer (*Only when you select Extension*)**: Allows this customer to call extensions belonging to other customers on the same account.

<img src= "/customer/img/rbasic.png" style="border: 2px solid #4472C4; border-radius: 8px;">

### Advanced

+ **On Net Call Routing**: Enabling this flag determines if a call should be routed internally  between customers to DID's.
+ **Disable Topology Hiding:** Passes SIP headers such as Via, Record-Route and Contact through unchanged, exposing the internal network addresses that ConnexCS would otherwise hide.
+ **Lock** (Allow): Ensures calls are only routed through specified carriers.
+ **Exclude** (Deny): Exclude access to one or more rate cards in the list of available providers.
  
The two options are mutually exclusive, so the UI hides Exclude once Lock is on.

- **Lock** is an **allowlist**. Only the carriers you specify are used, and everything else is already blocked.
- **Exclude** is a **denylist**. Every carrier is available except the ones you list.

With Lock enabled, every carrier not in the lock list is already excluded, so a separate Exclude list would do nothing. If you excluded a carrier that's in the lock list, the two settings would contradict each other. Hiding Exclude prevents both cases.

You could add a note to the docs:

> **Note:** **Lock** and **Exclude** are mutually exclusive. When **Lock** is enabled, **Exclude** is hidden, because only the locked carriers can be used.

!!! Info "Call Routing Process"
    ```mermaid
        graph LR
        A[Customer A makes a call using the route with the ON NET CALLING flag] --> B{Syatem checks the dialed number and compares it against DIDs added to the account across all customers}
        B -- Yes: If the dialed number matches any DID in the account--> C{Route call internally to the matching DID}
        B -- No: If the dialed number doesnt match any DID in the account--> D{Route call externally via carrier as configured}
    ```

<img src= "/customer/img/radvanced.png" style="border: 2px solid #4472C4; border-radius: 8px;">

### Security & Controls

+ **Fraud Profile**: Apply one of the Fraud Profiles configured under **Setup :material-menu-right: Advanced :material-menu-right: [Fraud Profile](https://docs.connexcs.com/setup/advanced/fraud/#setup-fraud-detection)**.

+ **Fraud Mode**: Specify how the profile will gets into application, this is dependent on the [**Fraud Mode Thresholds**](https://docs.connexcs.com/setup/advanced/fraud/#fraud-mode) configured in the Profile.

    :material-menu-right: `Disabled`

    :material-menu-right: `Low - Alert or Block Calls`

    :material-menu-right: `High - Block Calls or Account`

+ **Redial Max Count**: This a smart limitation feature that allows the carrier to restrict the maximum number of times their customers can redial. After reaching this limit, customers must wait for a certain amount of time defined by the **Redial Max Period**. For example, you select 5 for this field, it means your customer can dial only 5 times.

+ **Redial Count Mode:** Chooses which calls count towards **Redial Max Count**.

| Option | Description |
| --- | --- |
| **Count Connected** (default) | Counts only answered calls. Unanswered, busy or failed attempts don't count towards the limit. |
| **Count Attempts** | Counts every call attempt, answered or not. |

> **Example:** With **Redial Max Count** set to `3`, **Count Connected** allows unlimited attempts until 3 calls have been answered. **Count Attempts** blocks further calls after 3 attempts, even if none were answered.

Use **Count Attempts** to stop repeated dialling of unreachable numbers, which is common with auto-dialers. Use **Count Connected** to limit how often the same contact is actually reached.

+ **Redial Max Period**: It refers to the duration of time during which a customer is restricted from making further redial attempts to the same number after reaching the maximum redial count.

!!! Example "Example: Redial Max Count and Redial Max Period"
    For example, if you have set Redial Max Count (maximum redials in a given time period) as 4 and Redial Max Period as 24 hours for your customer, then your customer can **resume redialling after 24 hours after the last call "starts"/last call was placed**.
    For instance, 4 Redials in 24 hours (Time starts from 9:00 AM)

    |Redial number  |Time    |
    |---------------|--------|
    |Redial number 1|10:00 AM|
    |Redial number 2|01:00 PM|
    |Redial number 3|04:00 PM|
    |Redial number 4|08:00 PM|

    The last(4<sup>th</sup> call) redial call was placed at 08:00 PM, so the customer can start redialing at 08:00 PM the next day.

<<<<<<< HEAD
+ **DNC (Do Not Call) List**: The customer won't be able to dial the numbers in the specified DNC list. To use your own list, select a [**Prefix Set**](/setup/advanced/prefix-set/#use-3-number-database) that has the **Database** flag enabled.
=======
+ **Redial Max Period**: **Redial Max Period:** The time window over which **Redial Max Count** is measured. When the period ends, the count resets.

> **Example:** With **Redial Max Count** set to `3` and **Redial Max Period** set to `1 hour`, a number can be called 3 times in any hour. Further calls in that hour are blocked until the period resets.

**Redial Count Mode** decides which calls count towards the limit: answered calls only, or every attempt.

+ **DNC (Do Not Call) List**: The customer won't be able to able to dial the numbers in the specified DNC list. You can add the list of numbers in the [**Database**](https://docs.connexcs.com/developers/database/).
>>>>>>> c8cbdc9e903aa16400da44b130f8478ac9d706c4

    Apart from your own DNC list you can also choose [**United States Federal DNC**](https://www.donotcall.gov/) or [**United Kingdom TPS**](https://www.tpsonline.org.uk/). Choosing not to accept telemarketing calls is possible because of the National Do Not Call Registry.

    **Explore the details inside ConnexCS: [USA Federal DNC](/customer/routing/#united-states-federal-do-not-call-dnc)| [UK TPS](/customer/routing/#united-kingdom-telephone-preference-service-tps)**

+ **Block Destination Type**: You can select and block the calls to various destinations (carriers) like Mobile, Fixed, Paging, etc. [Click here to know about Destination Type Lookup & Fallback Logic — USA and International](/customer/routing/#destination-type-lookup-fallback-logic-usa-and-international).

+ **Spam Scout Scoring**: It blocks Spam calls based on the CLIs.
  You can either Block All, Allow All, Block Most Spam, or Block Least Spam.

!!! tip "Exclude Use Case"
    If a customer reports an issue with a carrier or route, you can come here and set the carrier / route to Exclude and **`Save`**, then come back and remove it, and do a **`Delay and Save`** for a later date.

 **IP Quality Score (IPQS)**: It blocks spam calls based on CLIs. It won't allow the CLIs of having a specific spam score that you've selected to pass through the system. For more information on IPQS, [click here](https://www.ipqualityscore.com/).

!!! Warning
    The **IPQS** feature requires a paid subscription. To enable this feature navigate to **Setup :material-menu-right: Settings :material-menu-right: Account** and enable this feature.

    Check [Pricing](https://connexcs.com/pricing) here for a single lookup.

 You can set a **Max Daily Quantity** for your customer's lookups. This restricts them to using only the specific number you allocate, ensuring controlled usage.

!!! Note "We don't charge you again if you repeat your lookup within 24-hours of time-span."

+ **FTC DNC Report ANI Block (USA)**: When `Enabled`, ConnexCS will take a copy of FTC data (using the [FCC's **Do Not Call (DNC) Reported Calls Data API**](https://www.ftc.gov/developer/api/v0/endpoints/do-not-call-dnc-reported-calls-data-api)) and add it to the system. We can then block callers from known spammer CLI / ANI's.

+ **FTC Log DNC Only (USA)**: When this option is enabled, the system checks whether the dialed number is listed in the FTC Do Not Call (DNC) registry and records this information in the meta column of the CDR. <br> This feature is for **monitoring purposes** only, it doesn't block or restrict calls.</br> It allows you to analyze and measure the percentage of traffic that falls under DNC, without affecting call routing or completion.

+ **DNO**: [Click here](https://docs.connexcs.com/dnc/#do-not-originate-dno-list-blocking) to know more about it.

+ **Stir Shaken Min Attest**: It enables the selection of STIR/SHAKEN attestation levels for validating incoming calls. Users can configure the system to permit only calls that meet specific attestation standards. The available validation levels are as follows:
    + **A**: Permits only calls with attestation level A, the highest level of trust. Calls with attestation levels B or C will be blocked.
    + **A + B**: Restricts incoming calls to only those with attestation levels A or B. Calls with attestation level C will be blocked.
    + **A + B + C**: Allows calls with any attestation level (A, B, or C) to pass through.

!!! Note
    In all cases, calls without attestation will also be blocked.

+ **TCPA  Litigator DNC**: Enabling this flag blocks outbound calls to known TCPA Litigators.

<img src= "/customer/img/rsecurity_new.png" style="border: 2px solid #4472C4; border-radius: 8px;">

#### Destination Type Lookup & Fallback Logic — USA and International

## 1. Overview

ConnexCS uses a multi-layered lookup mechanism to determine the destination type for any given phone number. This enables accurate routing, blocking, and classification across both **USA (NANPA) numbers** and **international numbers**.

<<<<<<< HEAD
2. **USA Number Lookup**
 
      a. **Line-Type Lookup (LRN Database)**: The system first checks the LRN line-type database for the exact number. <br> The system checks the LRN/line-type database for the exact phone number. </br> If the number exists, the classification returned here is treated as the primary and most accurate source.
 
!!! Example "Example 1"
    `201-555-0198` → Found in LRN → Fixed. <br>If the number isn't present in LRN, the system falls back to the NANPA prefix (range type)</br>.
 
!!! Example "Example 2"
    `201-2019-XXXX` → Block assigned as Mobile → Result: Mobile

b. **Prefix Type Check (Checked against the NPANXX(X) Range Holder)**: If the number doesn't exist in the line-type database, the system falls back to the USA Range Type: LRN isn't used for this check.

!!! Example "Example"
    `212-XXX-XXXX`  → RBOC
 
c. For **non-USA numbers**, NANPA and LRN don't apply. <br>The system directly uses the International Number Plan, which classifies numbers based on country numbering rules and regulator allocations.</br>
=======
## 2. Number Lookup Mechanism

### 2.1 USA Number Lookup

**a. Line-Type Lookup (LRN Database)**

The system first checks the LRN line-type database for the exact phone number. If the number exists, the classification returned by this lookup is treated as the primary and most accurate source.

!!! example "Example 1"
    `201-555-0198` → Found in LRN → Fixed

If the number isn't present in the LRN database, the system falls back to the NANPA prefix (range type).

!!! example "Example 2"
    `201-2019-XXXX` → Block assigned as Mobile → Result: Mobile

**b. Prefix Type Check (NPANXX(X) Range Holder)**

If the number doesn't exist in the line-type database, the system falls back to the USA Range Type. LRN is not used for this check.
>>>>>>> c8cbdc9e903aa16400da44b130f8478ac9d706c4

!!! example "Example"
    `212-XXX-XXXX` → RBOC

### 2.2 International Number Lookup

For **non-USA numbers**, NANPA and LRN don't apply. The system directly uses the International Number Plan, which classifies numbers based on country numbering rules and regulator allocations.

!!! example "Examples"
    - `+91 98XXXXXXX` → Mobile
    - `+971 4XXXXXXX` → Fixed

## 3. Use in Block Destination Type

### 3.1 USA Numbers

**a. LRN Number Type Check**

- Perform a line-type check using the LRN database.
- If the number is not found, use the NANPA range type.

**Output Destination Type:**

`Mobile / Fixed / VoIP / OTHER`

**b. Prefix Type Check**

Perform a USA Range Type check.

**Output Destination Type:**

`CAP / CLEC / GENERAL / ICO / IPES / L RESELLER / PCS / RBOC / ULEC / UNKNOWN / W RESELLER / WIRELESS`

### 3.2 International Numbers

Directly apply the International Number Plan classification.

**Output Destination Type:**

`FIXED / MOBILE / MOBILE/FIXED / MOBILE/PAGING / PAGING / SATELLITE / SUPPLEMENTARY SERVICES`

#### United States Federal Do Not Call (DNC)

1. **Overview**

    ConnexCS integrates the [United States Federal Do Not Call (DNC) registry](https://www.donotcall.gov/) into the platform to provide real‑time cleansing of outbound calling lists and to help customers meet regulatory obligations.

    ConnexCS makes the Federal DNC available to customers at **no additional charge** as a standard data source for DNC checking.

2. **Key points**

   - **What it is**: The **National Do Not Call Registry** (commonly called the **“Federal DNC**”) is a central list of telephone numbers registered by U.S. consumers who do not wish to receive most telemarketing calls.
   - **Scale**: The registry contains on the order of hundreds of millions of numbers (**approximately 250 million** at the time of this note).

##### How ConnexCS uses the Federal DNC

1. **Real‑time cleansing**: Outbound diallers and routing rules can query ConnexCS DNC sources (including the Federal DNC) at call time to block or flag numbers that appear on the registry.
2. **DNC lists in the Control Panel (Routing)**: Administrators can enable the `United States Federal DNC` option for a customer account so that the platform will apply the registry to outbound calls originating from that account.
3. **FTC / reported ANI feeds**: ConnexCS can optionally ingest FTC reported‑calls / ANI block feeds to help block known spammer CLIs in addition to standard DNC matching.

#### United Kingdom Telephone Preference Service (TPS)

1. **Overview**

The **Telephone Preference Service (TPS)** is the UK national opt-out register for consumers who don't wish to receive unsolicited marketing calls.

ConnexCS supports TPS lookups as an optional commercial data cleansing source that can be enabled for customers.

##### Compliance and Reporting Obligations

1. **TPS** is overseen by the [DMA (Direct Marketing Association)](https://dma.org.uk/) and regulated by the [ICO (Information Commissioner's Office)](https://ico.org.uk/).
2. Organizations that perform TPS cleansing on behalf of customers must follow TPS rules and any reporting requirements associated with commercial cleansing services.
3. Using TPS does not remove other legal obligations under UK consumer protection and marketing laws.
4. Customers remain responsible for campaign compliance and should seek legal guidance when in doubt.
5. ConnexCS are obliged to submit monthly lookup totals to the DMA.

##### How to use TPS

To enable TPS for a customer account:

1. Contact **Support Team** to add the TPS Package.
2. Log in to the **Control Panel** as an administrator.
3. Navigate to **Setup :material-menu-right: Config :material-menu-right: Package** then create a package. While creating the package, select **UK TPS Lookup** as the **ConnexCS Package type**.
4. Navigate to **Management :material-menu-right: Customer:material-menu-right: [Customer Name] :material-menu-right: Package [TPS cleansing package]** to assign the package to the customer's account. 
5. Go to **Routing :material-menu-right: Security & Controls :material-menu-right: DNC list**.
6. Enable **United Kingdom TPS** in the DNC selections for the customer.
7. ConnexCS are obliged submit monthly lookups to the DMA.

!!! Note
    1. The **TPS package is a prerequisite**. The TPS option won't appear in the account DNC selections until the package is assigned by an administrator.
    2. Once enabled, the platform will apply TPS checks as part of the customer's outbound DNC matching logic.
    3. TPS Package is **free-of-charge**.

##### Reporting and Attribution (Reseller/White-Label Scenarios)

If a customer resells TPS lookups (for example, by creating a package and selling lookup access to their customers), reporting obligations may still apply.

The reporting system typically records which account performed the lookups, and ConnexCS will report totals attributed to the account that performed the queries.

### Capacity & Quality Control

+ **Channels**: Set the maximum number of channels/live calls allowed for this route.

+ **Max Duration**: Set the maximum amount of time (in seconds) that the call gets to exist before getting terminated, typically for the case of a missed `BYE`.

!!! info "Call Timeouts"
    A VoIP call is stateful, even though its protocol is stateless. This means that both the sides should be informed on finishing of the call. They do this with a BYE message. If the BYE message goes missing, the call will continue forever.

    **Max Duration** is a method for setting up **Missing BYE Protection**. Another approach is to use a **SIP Ping** to determine when the connection has timed out. This sends a SIP packet to the remote end of the conversation every 30 seconds. This checks to see if the other side is still aware of an ongoing conversation. If it does'nt receive a response or informed that the conversation is not active, it disconnects the call.
    
    **RTP Time-out:** This is another way to check for an active call based on whether audio is passing. If there is no audio passing for a pre-set interval, our Real-time Transport Protocol (RTP) array will notify the switch and instruct it to end the call. This won't work if RTP Mode is set to direct.

!!! warning "Asterisk pings"
    Asterisk doesn't have SIP Ping (OPTIONS) enabled by default. If your customer / carrier is using Asterisk, you may need to disable this if they don't have it enabled on their side, as calls will typically disconnect after 30 seconds.

+ **Flow Speed (CPS)**: Limits the calls per second. You should set this for each customer card assigned to the customer account.

+ **CPS Spike Buffer**: Limit a spike of calls by spreading them over a longer period of time. This essentially manages a large volume of calls over a short period of time.
  Once the buffer limit reaches its threshold, the calls per second kicks in, distributing the spike of calls.

+ **ASR Plus** assists capacity management by helping you define how to handle connections for known failed numbers. For information on the ASR Plus options, see [**ASR Plus Details**](https://docs.connexcs.com/customer/routing/#answer-seizure-ratio-plus-details) below.

<img src= "/customer/img/rcapacity.png" style="border: 2px solid #4472C4; border-radius: 8px;">

### Media & Session Control

+ **Transcoding**: Transcoding manages different audio codecs to ensure compatibility between the calling and receiving systems.

Enter the number  of channels allowed for transcoding. This is a limited option. The best use case is for customers in low-bandwidth areas that want to use G.729.

!!! Danger "Be aware that if you don't have enough transcoding capacity, calls will fail."

+ **SIP Ping**:  To SIP Ping protects from long duration calls by periodically verifying call connection status.
  Send regular pings to ensure both sides of a call are still up. `Enabled` is the recommended setting.

  + **Benefits**:
       1. Prevents ghost calls.
       2. Ensures real-time call session awareness.

|Option| Result|
|------|:------|
|**Disabled**| No SIP pings will be sent |
|**Enabled Both Sides**| SIP pings sent in both directions |
|**Enabled (Downstream Only)**| SIP Pings sent to the location where the call originated |
|**Enabled (Upstream Only)**| SIP Pings sent towards where the call is TO (terminated) |

+ **SIP Session Timer (SST)**: SST is Passive by Default, but **Enabled** is the recommended setting.
  
  When enabled, SST ensures there is no ghost or long-duration calls get billed when one or both sides have hung up. A timer activates when the call starts and refreshes the call every X number of seconds by sending a RE-INVITE.
  
  SST has surpassed SIP Ping Timeout as the best way to prevent long-duration calls. Note that any SST shorter than sixty (60) seconds gets rejected.

  Session Timers periodically revalidate call sessions to ensure continued connectivity.

|SST Option| Result|
|----------|:------|
| **Default**| Passive SST, No headers gets changed and no SST gets engaged, all RE-INVITES will propagate through the system enables|
| **Enabled Both** | ConnexCS will send SIP Session Timers to both legs of the call|
| **Enabled (Upstream)** | ConnexCS will use SST with the carrier|
| **Enabled (Downstream)**| ConnexCS will use SST with the customer|
| **Suggest**| Session-Expire headers and Min-SE gets added to packets sent to the carrier encouraging the use of SST|
| **Disabled**| All ```timer``` headers are removed|

!!! warning
    **SIP Ping** and **SIP Session Timers** can't be enabled at the same time.

+ **RTP Media Proxy**: This defaults to Auto, but selecting a zone is the current recommendation. The following options allow you to set where RTP media server for this route for this customer:

!!! Info "Functionality and Benefits"
    **Functionality**:

      + Ensures media flows through the most efficient route.
      
      + Reduces audio latency by keeping media within the same geographical region as the customer and carrier.

    **Benefits**:
        
    + Minimizes delay in audio transmission.
    + Enhances call quality by reducing packet loss.

   :material-menu-right: `Direct RTP (no proxy)`- Bypass ConnexCS, so media flows directly between the customer and carrier. If the customer is using a firewall or other NAT device incorrectly, then media may not flow between the carrier and the customer. Using this setting also means that if there are audio issues, the issue can't be ConnexCS. Since it isn't likely to be the carrier, the issue would typically exist on the customer's end.

!!! Warning "Disadvantages & Risks"
    1. **Leaks Carrier Information**: Direct RTP reveals the carrier’s SDP address.
    2. **Risk of Disintermediation**: Customers can bypass ConnexCS and deal with carriers directly.
  
!!! Tip "Best Practice"
    1. Always inform customers about the risks associated with Direct RTP.
    2. Recommend using RTP Proxy when confidentiality and NAT traversal support are needed.

   :material-menu-right: `Zone`- Choose any of the regional servers, but it's recommended that you select a location close to a provider or your customer. Temporarily selecting a different region to route media traffic can be helpful in diagnosing call problems.

!!! tip "The recommended RTP Media Proxy servers are the **Closest (To ConnexCS) Server** or the **Closest (Elastic) Server**."

+ **RTP Proxy Mode**: Routes media optimally while keeping signaling intact.

   :material-menu-right: `Strict`- This will enforce the proxy engagement. If the proxy can't engage with the call, the call won't get established. If a selected proxy server fails, the call is dropped.

!!! note "Free accounts are limited to how many RTP Proxy channels get enabled, this may prevent calls from connecting if you have more channels than our free accounts allow you to have."

   :material-menu-right: `Relaxed`- This will make the best efforts to engage the RTP Proxy; if it can't get engaged because of either network errors, or because you don't have enough RTP capacity, the calls will connect directly. If the selected proxy server fails, the call is routed directly to the carrier. If a connection via our service fails and you have selected relaxed, it will automatically fail over to the backup.

!!! success "When should I use RTP Proxy?"
    Use an RTP Proxy if you don't want your customers to know your providers.

!!! warning "When should I avoid using an RTP Proxy?"
    You have other equipment in your SIP set-up that will act as a Media Relay or you want to run a test to see if audio problems are related to the ConnexCS switch.

!!! info "RTP Proxy distinctions"
    When a call gets established between the customer and the provider, audio can be setup in one of two ways:

|              |**With RTP Proxy**|**Without RTP Proxy**|
|--------------|:----------------:|--------------------:|
|**Audio Path**|Indirect|Direct|
|**Audio Quality**|Excellent|Unbeatable |
|**Latency**|Low|Lowest|
|**Information Leakage**|No|Yes*|

*While it's doubtful that any information will get logged in the customer / providers switch when the audio gets engaged, it's possible for an engineer to learn this information from a SIP trace, PCAP, or by looking at transit locations. DTMF Detection ONLY works when RTP Proxy mode gets enabled.*

!!! info "Private RTP Server"
    We provide deployment of the Private RTP Server (Media) to our customers, which is liable to some cost.
    You may be able to add Private RTP Servers to the following fields:

    + [Management :material-menu-right: Customer :material-menu-right: Routing :material-menu-right: Customer [Name] :material-menu-right: Media](https://docs.connexcs.com/customer/routing/#media)
  
    + [Management :material-menu-right: Tags :material-menu-right: Routing :material-menu-right: Customer [Name] :material-menu-right: Media](https://docs.connexcs.com/customer/tags/)
    
    + [Global :material-menu-right: Routing :material-menu-right: Routing](https://docs.connexcs.com/global-routing/)
    
    + [Management :material-menu-right: Customer :material-menu-right: Routing :material-menu-right: Customer [Name] :material-menu-right: DID (Edit DID `+`) :material-menu-right: Media](https://docs.connexcs.com/customer/did/#media)
    
    + [Global :material-menu-right: DID (Edit DID `+`) :material-menu-right: Media](https://docs.connexcs.com/global/#direct-inward-dial)
    
    + [Management :material-menu-right: Rate Card :material-menu-right: Provider Rate Card :material-menu-right: Add Provider Rate Card `+` :material-menu-right: Advanced :material-menu-right: Default RTP](https://docs.connexcs.com/provider-ratecard/#advanced)
    
    + [Management :material-menu-right: Rate Card :material-menu-right: Customer Rate Card :material-menu-right: Add Customer Rate Card `+` :material-menu-right: Advanced :material-menu-right: Default RTP](https://docs.connexcs.com/customer-ratecard/#advanced)

+ **Call Recording**: This allows you to record and store calls, which are then found in:

    * **Logging**
    * **Management:material-menu-right: Customer :material-menu-right: [Customer Name] :material-menu-right: CDR**
    * **Management :material-menu-right: File :material-menu-right: Recording**

!!! Note "Additional Charge"
    An extra charge per recorded call gets added to existing fees or charges, so choose carefully how many calls to record. Check [Pricing](https://connexcs.com/pricing) here.

:material-menu-right: `Disabled`- no calls get recorded.

:material-menu-right: `Sampling`- Choose from a 1%, 5%, 25%, or 50% sample of your calls (e.g: 1% will record 1 of every 100 calls, 25% will record 25 of every 100 calls, etc.).

:material-menu-right: `Enabled (Always On)`- Record all calls.

!!! tip "The Call Recording setting is disabled"
    You need to enable the feature first on the account in **Setup :material-menu-right: Settings :material-menu-right: [Packages](https://docs.connexcs.com/setup/settings/account/#packages)** before it gets enabled here for individual customers.

+ **Recording Duration (Seconds):** The maximum length of a call recording, in seconds. When the limit is reached, recording stops but the call continues.

> **Example:** With **Recording Duration** set to `300`, only the first 5 minutes of each recorded call are saved.

+ **Transcribe:** Its a voice to text conversion feature. [Click here](https://docs.connexcs.com/transcription/#introduction) to know more about this service.

+ **Transcribe Duration (Seconds):** The maximum length of a call to transcribe, in seconds. Speech after the limit isn't transcribed, but the call continues.

> **Example:** With **Transcribe Duration** set to `120`, only the first 2 minutes of each call are transcribed.

+ **Block DTMF:** This option allows you to either `pass` or `block` DTMF through your calls.

!!! note "Make sure your carrier supports the DTMF feature."

+ **Generate RTCP**: Enabling this feature generates RTCP packets, while disabling it allows them to pass through undisturbed.

+ **RTP Codec**: This fields allows you to have more specific control over the Codecs you choose for your system. After the selection you can assign various **Permissions** to the Codecs you select.

    + **Types of Permissions include**:
        + **Except**: This permission allows you to block all the codecs apart from the ones in the Whitelist. Codecs that weren't included in the carrier's initial codec list won't be taken into consideration.
        +  **Offer**: Offer also blocks the codecs apart from the ones in the whitelist and provides flexibility to change the order of the codecs in the list as well. Thus, the first codec in the list is treated as the primary codec (at the output) even if it was the last codec in the list.
        +  **Consume**: Identical to mask but enables the transcoding engine even if no other transcoding related options are given.
        +  **Transcode**: Transcoding manages different audio codecs to ensure compatibility between the calling and receiving systems.<br>Enter the number  of channels allowed for transcoding. This is a limited option. The best use case is for customers in low-bandwidth areas that want to use G.729.</br>
        Allows the addition of codecs in the offered codec list even if the codecs weren't included in the original list of codecs. Here, transcoding engine will be engaged meaning  behind-the-scenes translation process is happening to ensure communication.<br> You can only add those codecs which are supported by your device for both encoding and decoding process. <br>One limitation of using this option is that it will strip-off all the unsupported codecs. Note that using this option doesn't necessarily always engage the transcoding engine. If all codecs given in the transcode list were present in the original list of offered codecs, then no transcoding will be done.<br> When you use this permission it enables you to mark/modify the Ptime.

        !!! Danger "Be aware that if you don't have enough transcoding capacity, calls will fail."

        +  **Strip**: This permission allows you to remove the selected codecs or RTP Payload types from the SDP. Codecs removed using this option behaves as if they never existed in the SDP.
  
        |Strip|Transcode|Explanation|
        |-----|---------|-----------|
        |G729A|Opus|G729A is unavailable for transcoding|

        +  **Mask**: This option allows you to filter-out the selected codec from the output. Mask works well in combination with **Transcode** option. For example,

        |Input/Offering side|Mask|Transcode|Output/Outgoing Offer|Explanation|
        |-------------------|-----|---------|--------------------|-----------|
        |G729A|G729A|Opus|Opus|Transcoding happens between G729A and Opus but output is Opus, G729A is filtered out from outgoing offer|
        |G729A||Opus|G729A and Opus| Transcoding happens between G729A and Opus but outputs are both Opus and G729A since G729A wasn't filtered out|

         + **Accept**: This option is similar to **Strip** and **Mask** but it isn't removed from the codecs offered list. When you select this option, the selected codec is offered to the remote peer (output/outgoing offer), if the remote peer rejects the offered (incoming) codec it will be used for transcoding and is accepted by the input/offering side.
        In short, Accept permission allows your device to use codecs offered by the remote peer even if they weren't your initial choice.

        |Input/Offering side|Accept|Transcode|Output/Outgoing Offer|Explanation|
        |-------------------|------|---------|---------------------|-----------|
        |G729A|G729A|Opus|Reject|Transcoding still happens between G729A and Opus|

    + **Ptime(ms)**: This value determines the length of time each box (RTP packet) can hold. A higher ptime means each packet carries a longer chunk of audio/video data (bigger box), while a lower ptime means shorter chunks (smaller boxes).

<img src= "/customer/img/rmedia.png" style="border: 2px solid #4472C4; border-radius: 8px;">

### ScriptForge

+ **ScriptForge**: Set a custom JavaScript to run from within the ConnexCS platform in-line with the call. Some example operations could be checking a Do Not Call list or forcing a CLI.
  It allows running JavaScript scripts inline with call processing, enabling real-time modifications and checks.

  For more information about setup and operation, see the [**ScriptForge**](https://docs.connexcs.com/developers/scriptforge/) page.

+ **Timeout**: Set how long the script may run.
+ **Timeout Action**: This option lets you decide the action when the timeout occurs.
+ **VARS [(TOML)](https://en.wikipedia.org/wiki/TOML)**: Select the variables you want pass into the ScriptForge script.

#### Key Features and Benefits

+ **Custom Call Handling**: Modify CLI, check block lists, enforce specific caller IDs, or track call frequencies.
+ **Integration with Data Storage**: Uses TOML for configuration and variable storage.
+ **Carrier-Level Routing Controls**: Includes include (whitelist) and exclude (blacklist) carrier options.
+ **Timeout Settings**: Defines the duration a script is allowed to run before termination.

<img src= "/customer/img/rscript.png" style="border: 2px solid #4472C4; border-radius: 8px;">

### Price Management

+ **Capped Rate** and **Provider Capped Rate**: Set the maximum cost of a call. Calls that exceed the set rate won't get connected.
  **For example**, for customers with flat rate accounts, which allows to dial all UK numbers but premium numbers, you would set the Provider Capped Rate at 0.01, so any call that the provider might charge over that amount wouldn't get completed.

+ **Profit Assurance**: When `Enabled`, only calls that are profitable pass-through; any call that costs more than the retail rate aren't allowed to complete. This is particularly useful for A-Z routes or NPA-NXX [rate cards](https://docs.connexcs.com/rate-card-building/).
  
!!! Tip "When Profit Assurance Fails to Operate"
    **A. Profit Assurance may appear to fail, often due to:**

    1.**Incorrect Billing Configurations**:
    
    Billing increments (e.g., 6/6, 30/6, or 60/60) play a significant role in profitability. A mismatch between the billing increments of your carrier and customer rates can lead to unexpected losses.
    
    **For example**:
        If you buy at 30/6 and sell at 6/6, you lose money on shorter-duration calls because of rounding discrepancies.
    
    2.**Profit Assurance Enabled but Losses Persist**:
    
    Even with Profit Assurance enabled, losses may occur due to:
    
    * Specific call durations where rounding favors the carrier.
    
    3.**Misunderstanding Call Connection Logic**:
    
    Profit Assurance does not retroactively check call profitability during ongoing calls. If the buy rate is temporarily higher than the sell rate due to duration or rounding, calls may still connect.

+ **Block Connect Cost**: Block any call that has a connection fee.  

+ **Balance Disconnect** this feature checks the balance every 60 seconds. It will disconnect the call when the **balance plus the debit limit** is below $0.

!!! note
    Balance Disconnect only takes into account the **completed calls**; it excludes any **active calls**.

<img src= "/customer/img/rprice.png" style="border: 2px solid #4472C4; border-radius: 8px;">

### Strategy

For advanced routing, click :material-plus: to select a [**Prefix Set**](https://docs.connexcs.com/setup/advanced/prefix-set/) and assign a [**Routing Strategy**](https://docs.connexcs.com/routing-strategy/). This gives you greater control over how routes get selected for a given customer.

<img src= "/customer/img/rstrategy.png" style="border: 2px solid #4472C4; border-radius: 8px;">

### Notes

+ **Public Notes**: Notes entered here get displayed on the Customer Portal when logged in.
+ **Private Notes**: These will get displayed to the customer in the Control Panel.

<img src= "/customer/img/rnotes.png" style="border: 2px solid #4472C4; border-radius: 8px;">

## Disabled Routes

Routes highlighted in red on the customer Routing page gets disabled. Open the route, click **Enabled**, and then **`Save`** to enable them

<img src= "/customer/img/routing-disabled1.png" width= "400" style="border: 2px solid #4472C4; border-radius: 8px;">

## Tech Prefix

**1. What is Tech Prefix?**

A Tech Prefix is a string of numbers, added to the dialed number (DNIS) before sending the call.

**2. Purpose of Tech Prefix:**

   + **Customer Identification**: It allows routing calls for different customers using the same inbound IP by specifying which customer the call belongs to.
   + **Routing Control**: It can be used to direct calls to specific routes or carriers depending on the prefix.

**3. How it Works?**

```mermaid
graph LR
A[Tech prefix added to the dialed number before sending the call] --> B{VoIP identifies the Tech Prefix}
B --> C{Strip Tech Prefix}
C --> D{Route Call Based on Rules configured for that Prefix}
```

**Example Workflow**

```mermaid
flowchart TB
    A[Call Ingress] -- A call is made to a number with a tech prefix (e.g., 123*123456789) ---B[Prefix Matching] -- The system checks if the prefix 123* matches a configured customer or route ---C[Stripping Prefix] -- The system strips off the 123*, leaving the actual number 123456789.---D[Call Routing] --Based on the tech prefix, the call is routed to the associated customer or carrier ---End
```

**4. Advantages**

+ Flexibility in routing calls to different customers using a shared IP or trunk.

!!! Example
    ```mermaid
    graph
    A[Incoming Call with 001*123456789] -- Call will be routed to Customer A --- B[Customer A Prefix: 001]
    subgraph Customers
    B[Customer A Prefix: 001] & C[Customer B Prefix: 002]
    end
    B[Customer A Prefix: 001]-- Prefix 001* will be stripped  before passing the call to the destination number 123456789 --- Destination
    ```

## Answer Seizure Ratio Plus Details

ASR (Answer Seizure Ratio) is the number of connected calls divided by the total number of calls (represented as a %).

**ASR Plus** is a proprietary ConnexCS technology that filters known failed, non-existent / working numbers between the customer and the terminating, or destination, carrier.

It's useful with larger call volumes.

Unless it's turned off or customized otherwise, ASR+ is active for 90% of calls, which grants the opportunity for the database replenishment.

It enhances call routing by tracking the validity of dialed numbers over a 30-day period. It improves efficiency by blocking known invalid numbers and allowing successful calls to proceed.

### Key Features

1. **Call History Tracking**: The system remembers if a number was successfully connected or failed in the last 30 days
2. **Automated Call Blocking**:
      + If a number failed previously with a 404 error, it is automatically blocked for future attempts.
      + If a number has never been seen, it is allowed through.
      + If a number is connected successfully, it continues to be allowed.

3. **Customizable Configurations**: Users can tweak settings to define how ASR+ handles call failures and successes.
4. **Carrier Load Optimization**: Reduces unnecessary call attempts, preventing high call-per-second rates to invalid numbers.

| Value| Description|
|-----|-------------|
|**Off** |ASR+ Disabled|
|**ASR+ (Low)**|Active on 30% of calls|
|**ASR+**|Active|
|**ASR?**|When ASR+ gets enabled on the provider card|
|**ASR+?**|When ASR+ gets enabled on the provider card, only known connected calls pass-through specific providers|
|**ASR++**|Only known connected calls pass-through (not used frequently because it's typically overly strict)|

!!! success "Advantages of ASR"
    + Prevents excessive failed call attempts from impacting service quality.
    + Reduces response time for your customers.
    + Improves the ASR of the traffic that your upstream carrier sees.
    + Highly effective for call centre traffic.
    + Enhances call completion rates.
    + Reduces wasted carrier resources and associated costs.

!!! failure "Disadvantages of ASR"
    + Marginal impact on your NER due to false positive matches. This is usually kept within tolerances of < 0.1%.
    + Doesn't offer improvements for all destinations.

[techprefix-usecase]: /customer/img/techprefix-usecase.png "Tech Prefix Use Case" style="border: 2px solid #4472C4; border-radius: 8px;"

## Strategic Routing

Strategic Routing feature allows creating a Routing Strategy that, when applied, will route calls to specific provider rate cards, completely bypassing any routing configured in the customer rate card.

### Steps for implementation

1. **Create a Routing Strategy**:

   + Navigate to **Management :material-menu-right: Routing Strategy :material-menu-right: blue `+` icon** .
   + A window will pop-up to create a new strategy.
   + Fill in the following details:
       + **Name** of the strategy
       + Select the **Strategy** from the drop-down menu.
       + Enable the **Override Routing** option.
   + Select a **Rate Card** from the drop-down menu.
   + Click `Save`.

<img src= "/customer/img/rs.png" width="800" style="border: 2px solid #4472C4; border-radius: 8px;">

2.**Apply the Strategy to a Customer**:

+ Navigate to **Management :material-menu-right: Customer :material-menu-right: [Customer Name] :material-menu-right: Routing :material-menu-right: Ingress Routing :material-menu-right: blue `+` icon :material-menu-right: Strategy :material-menu-right: blue `+` icon**.
+ Select the **Prefix Set** or enter the **Prefix**.
+ Select the newly created **Routing Strategy** for the customer.
+ Click `Save`.

<img src= "/customer/img/rs1.png" style="border: 2px solid #4472C4; border-radius: 8px;">

!!! Info "Routing Behaviour"
    Once applied, calls from the customer will now route based on the provider rate cards specified in the strategy.
    **Important**: This will completely ignore the routing set up in the customer rate card.