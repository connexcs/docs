# Logging

<details> <summary><strong>Document Metadata</strong></summary> <br>

<strong>Category</strong>: Monitoring & Diagnostics / Logging & Audit Trails<br>
<strong>Audience</strong>: Administrators, Engineers, Support Team<br>
<strong>Difficulty</strong>: Intermediate<br>
<strong>Time Required</strong>: Approximately 25–35 minutes<br>
<strong>Prerequisites</strong>: Active ConnexCS account with access to the Logging module, ability to navigate call-records and SIP trace logs<br>
<strong>Related Topics</strong>: <a href="https://docs.connexcs.com/guides/tshoot-signal/">Troubleshooting – Signaling</a>, <a href="https://docs.connexcs.com/guides/call-disconnection-reasons/">Call Disconnection Reasons</a><br>
<strong>Next Steps</strong>: After reviewing the logging guide, locate a set of recent call-records, filter for problem calls (errors, drops), export SIP traces for deeper analysis, and set up a routine review of log alerts (e.g., elevation in error codes) to proactively track system health.<br>

</details>

**:material-menu-right: Logging**

## Overview

The **Logging** function checks real-time call attempts, Session Initiation Protocol (SIP) traces, routing status, and simulates a call.

As soon as a call hits the ConnexCS system, it will display in the Logging area. The majority of issue debugging takes place in the Logging section.

**Why do need a Logging Section?**

+ **Efficient Debugging**: Helps identify and resolve system issues quickly.
+ **Call Flow Analysis**: Tracks call routing and detects irregularities.
+ **Security Monitoring**: Logs unauthorized access attempts and suspicious activities.
+ **Performance Optimization**: Provides insights into system performance and helps with fine-tuning configurations.
+ **Regulatory Compliance**: Maintains records for audits and compliance requirements

## Register Logging

To view calls that are having issues registering, click **`Register Logging`**, and then click on a specific Call ID to view the [**Call Details**](https://docs.connexcs.com/logging/#call-id-details) and [**SIP Trace**](https://docs.connexcs.com/logging/#sip-traces).

## Fraud Logging

View the log of Fraud events. See [**Setup Fraud Detection**](https://docs.connexcs.com/setup/advanced/fraud/#setup-fraud-detection) for configuration.

## Simulate

Simulating calls lets providers identify areas of concern or just verify functionality, by testing in different setups and operational configurations.

To Simulate Calls:

Click **`Simulate`** either from the **Logging** screen or from within a specific **Call ID**:

<img src= "/misc/img/logging-41.png" style="border: 2px solid #4472C4; border-radius: 8px;">

+ **Dialed Number**: Where the call will end (destination).
+ **CLI/ANI**: Where the call will originate from (configured on ConnexCS). [Click here to know more](https://docs.connexcs.com/customer/cli/#cli-routing-rules)
+ **Switch IP**: Where the call will traverse.
+ **Customer IP**: The ConnexCS Customer IP address is where the call will originate.
+ **Registered User**: (Optional) Enter a SIP extension user.
+ **Routing Engine**: Select the regional zone.

Click **`Simulate`**.

The simulation call result will appear in logging. The Call ID will begin with a **`SIM`** tag. Click the Call ID to view the call's routing status.

!!! info "Testing a fixed issue"

    After you have fixed a routing issue with a specific call, you can go into the Call ID and run the Simulate tool to ensure any routing issues get resolved and the call is now successful.

## Compare (Call IDs)

**Compare Call IDs** refers to the process of analyzing two or more Call IDs to identify differences and similarities in their call logs.

This comparison helps in diagnosing issues by examining factors such as switch, user agent, start time, CLI, end time,proocol, sip_code, sip_reason, port number etc.

It's particularly useful for troubleshooting by highlighting discrepancies between successful and failed calls.

### How to use?

1. Login to your **Control Panel**.
2. Navigate to **:material-menu-right: Logging**.
3. Right click on the Call-IDs and click `Add to Compare`. <img src="/logging/comp11.png" width= "800" style="border: 2px solid #4472C4; border-radius: 8px;">
4. You also have the option to `Remove from Compare` to deselect the Call IDs.<img src="/logging/comp4.png" width= "800" style="border: 2px solid #4472C4; border-radius: 8px;">
5. A **Compare** field will appear on the right corner. <img src="/logging/comp22.png" style="border: 2px solid #4472C4; border-radius: 8px;">
6. Click `Compare`, a widow will appear where you need to select the Call IDs for comparison. <img src="/logging/comp3.png" style="border: 2px solid #4472C4; border-radius: 8px;">
7. Check `View only difference lines` to view only the parameters of call logs that differ between two Call IDs. <img src="/logging/comp5.png" style="border: 2px solid #4472C4; border-radius: 8px;">
8. Once the comparison is complete, you can `Clear Compare` to reset all the Call IDs comparisons.

## Call Log Search

The **Call Log Search** feature provides a unified interface for searching call records using `phone numbers`, `Call-IDs`, `IP addresses`, and other call-related information.

**The Call Log Search supports**:

- Standard keyword searches
- Boolean operators (`AND`, `OR`, `NOT`)
- Exact phrase searches
- Wildcards
- Date and time filters entered directly into the search box

### Basic Search

For everyday searches, simply enter a phone number, Call-ID, IP address, or other text.

The search automatically checks:

- Caller (CLI)
- Destination Number
- Originating Unit
- Call-ID

No special syntax is required for standard lookups.

### Search Operators

Use **uppercase** operators to combine search terms.

| Search | Result |
|--------|--------|
| `441234 OR 441235` | Finds calls matching either number. |
| `441234 AND london` | Finds calls containing both terms. |
| `441234 NOT failed` | Finds calls matching `441234` but excluding `failed`. |
| `"exact phrase"` | Finds the words together in the specified order. |
| `4412*` | Finds values beginning with `4412`. |
| `<callid-a> OR <callid-b>` | Finds either Call-ID. |

!!! Note "Note"

    - Boolean operators **must** be uppercase (`AND`, `OR`, `NOT`).
    - Lowercase words such as `and` or `or` are treated as normal search text.
    - Operators search across the following fields:
        - Caller (CLI)
        - Destination Number
        - Originating Unit
        - Call-ID

### Date and Time Filtering

Date filters can be added anywhere within the search query.

| Search | Result |
|--------|--------|
| `after:yesterday` | Finds calls from yesterday onward. |
| `before:2026-06-01` | Finds calls up to **1 June 2026**. |
| `after:2026-06-01 before:2026-06-02` | Finds calls within the specified date range. |
| `after:"last monday"` | Uses a quoted natural language date. |
| `441234 after:yesterday` | Combines a text search with a date filter. |

### Supported Keywords

|Lower Bound|Upper Bound|
|-----------|-----------|
|`after:` <br>`since:` <br>`start:`|`before:` <br>`until:` <br> `end:`|

### Supported Date Formats

|Natural language dates|ISO Dates| Date and Time|
|---------------------|----------|--------------|
|`today` <br> `yesterday`<br>`last monday`| `2026-06-01`|`2026-06-01 14:30`|

!!! Tip
    The search box can also be used together with the existing date picker and time-range controls.

### Field-Specific Search

Search within a specific field using the following format:

```text
field=value
```

!!! Example "Examples"

    | Search | Result |
    |--------|--------|
    | `cli=441234` | Finds calls where the caller (CLI) is `441234`|
    | `dest_number=44207...` | Finds calls to a specific destination number|

!!! Note "Important Notes"
    - Boolean operators must always be written in uppercase.
    - Quote multi-word natural language dates.

    ✔ Correct

    ```text
    after:"last monday"
    ```

    ✘ Incorrect

    ```text
    after:last monday
    ```

    - IP address searches (such as switch or server IPs) work normally as standalone searches. When combined with `AND`, `OR`, or `NOT`, they are matched against the searchable text fields rather than the switch or server IP fields.
    - Searching by **Call-ID-B** (the encoded `CNX...` format) works as a standalone search. When combined with boolean operators, the encoded value is **not** decoded.

### Search Cheat Sheet

| Search Type | Example |
|-------------|---------|
| Plain text | `441234567` |
| Either match | `a OR b` |
| Both terms | `a AND b` |
| Exclude | `a NOT b` |
| Exact phrase | `"customer name"` |
| Wildcard | `4412*` |
| Specific field | `cli=441234` |
| From a date | `after:yesterday` or `after:2026-06-01` |
| Up to a date | `before:2026-06-02` |
| Date range | `after:2026-06-01 before:2026-06-02` |

### Call ID Details

Click on a specific Call ID to view details and run call tools.

+ **Call Details**: The initial screen shows current details, which include Routing Status, Authentication, Induced PDD (Post-Dial Delay), Real-time Transfer Protocol (RTP), Routing Engine ID, Dual-Tone Multi-Frequency (DTMF), and more information.

    At the bottom, view the Providers, Billing details, Graphs, and Logs of the respective call.

    + **Graphs**: It will display parameters like Re=ound Trip Time, MOS, Jitter, and Packet Loss, only if the call experiences any of these issues.

!!! note "Class 5 and RTP Server mapping"
    The Call Details now show which servers handled the call:

    * **Class 5 Server**: The Class 5 (PBX) server that processed the call, for example for IVR, queues or conferences.
    * **RTP Server**: The RTP server that carried the call's media (audio).

    Use this to see where a call was processed and to troubleshoot media or latency issues. <br><img src="/customer/img/rtpandclass5.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br>

*Click each tab for field explanations:*

=== "SIP Trace"

    Visual representation of SIP communications, see details in SIP Traces.

=== "RTCP Reports"

    RTCP (Real-time Transport Control Protocol) reports provide **real-time voice quality and network performance metrics** for RTP media streams.
    
    + **Duration**: Indicates the total time span of media activity that RTCP (control protocol) data covers for a call or media session.
    
    + **MOS (Mean Opinion Score)**: Its a numerical representation of perceived voice quality, modeled to approximate what a human listener would rate the call. <br>**Scale**</br><br>1.0 → Poor (unusable)</br><br>3.0 → Fair (noticeable issues)</br><br>4.0+ → Good to Excellent</br><br>5.0 → Ideal (theoretical maximum)</br>
    
    + **Packet Loss**: It measures the percentage of RTP media packets that were sent but never received at the destination.
    
    + **Jitter**: It measures the variation in arrival time of RTP packets, not the delay itself.
    
    + **Quality Metrics Section**: It summarizes **voice quality performance** calculated from RTCP data over the duration of the call. These metrics reflect how the call would be perceived by an end user. <br> 1. **MOS (Mean Opinion Score)**: It represents **perceived audio quality** on a scale from **1.0 (poor)** to **5.0 (excellent)**. <br>**Fields Explained**</br>
    
    | **Field**|**Description**|
    | ---------|---------------|
    | **Mean** | Average MOS calculated across all RTCP reports received during the call.|
    | **Median**| Middle MOS value when all samples are ordered. Useful for identifying skewed results. |
    | **Min**| Lowest MOS observed during the call.|
    | **Max**| Highest MOS observed during the call.|
    | **Std Dev**| Variability of MOS values across the call.|
    | **Assessment** | Quality classification derived from MOS thresholds.|
    
    <br>2. **R-Factor**: Its a network quality score derived using the **ITU-T E-Model (G.107)**. It reflects the combined impact of **latency, jitter, packet loss, and codec behavior**. <br>* Scale: **0 to 100**</br><br>* Higher values indicate better call quality.</br> <br>**Fields Explained**</br>
    
    | Field| Description|
    | -----|------------|
    | **Mean**| Average R-Factor across all RTCP samples.|
    | **Median**| Middle R-Factor value.|
    | **Min**| Lowest R-Factor observed.|
    | **Max**| Highest R-Factor observed.|
    | **Std Dev**| Degree of variation in network quality.|
    | **Assessment** | Quality classification based on R-Factor thresholds. |

    !!! info "Relationship Between MOS and R-Factor" 
        * **R-Factor** measures **network performance**
        * **MOS** represents **user-perceived audio quality**

    * **Network Statistics**: It represents **RTCP-derived network performance metrics** for the RTP media stream. These metrics describe the **health and stability of the network path** between the source and destination during the call.
    
          1. **Packet Loss Statistics**: It indicates RTP packets that were **not successfully received**. Even small loss can cause audio gaps or distortion. <br>**Fields Explained**</br>

            | Field| Description|
            |------|------------| 
            | **Mean**| Average packet loss percentage across all RTCP reports.|
            | **Median**| Middle packet loss value, useful for identifying spikes.|
            | **Min**| Lowest observed packet loss during the call.|
            | **Max**| Highest observed packet loss during the call.|
            | **95th Percentile** | Packet loss level below which 95% of samples fall. Highlights worst-case behavior. |
            | **Cumulative Lost** | Total number of RTP packets lost over the call duration.|

          2. **Jitter Statistics**: It measures the **variation in packet arrival time**. High jitter can cause buffering, delay, or choppy audio. <br>**Fields Explained**</br>

            | Field| Description|
            | -----|------------|
            | **Mean**| Average jitter across all RTCP samples (milliseconds). |
            |**Median**| Middle jitter value.|
            | **Min**| Lowest jitter observed.|
            | **Max**| Highest jitter observed.|
            | **95th Percentile** | Jitter value below which 95% of samples fall.|
            | **Std Dev**| Degree of jitter variation over time.|

          3. **Network Endpoints**: This section identifies the **media endpoints** involved in the RTP stream.

             1. **Source Endpoint**: It represents the **originating RTP media source** (IP address).
             2. **Destination Endpoint**: It represents the **receiving RTP media endpoint**.

    + **Sender Information**: It summarizes **RTCP Sender Report (SR)** data for the RTP media stream. It describes the **media characteristics and transmission behavior** of the sending endpoint during the call. <be>This data is used to:</br>

          * Validate codec and bitrate usage
          * Confirm media continuity
          * Correlate media duration with signaling
          * Support quality and capacity analysis 
        
        <br>**Sender Metrics**</br>
    
        |**Field**|**Description**|
        |---------|---------------|
        |**Report Count**|Number of RTCP Sender Reports received from the sending endpoint.<br> A single report indicates a **short-duration call** or limited reporting interval.</br>|
        |**Total Packets**|Total RTP packets transmitted by the sender during the reported duration.|
        |**Total Data**|Total media payload size sent over RTP.|
        |**Primary Codec**|Codec used by the sender for media encoding.|
        |**Bitrate (Mean)**|Average RTP payload bitrate sent during the call.|
        |**Bitrate (Range)**| Minimum and maximum bitrate observed. <br>Identical values indicate **stable transmission with no bitrate fluctuation**.</br>||**Total Duration**|Total media transmission time reported by the sender.|
        |**Duration (Mean)**|Average duration per RTCP report.<br>Matches total duration due to a single report.<br>|
        |**Codec Distribution**|Describes the set of audio or video codecs used during a media session|

    + **Direction Analysis**: It evaluates RTP media quality separately for each call direction, measuring packet loss and jitter between specific source and destination `IP:port pairs`. You can click on a direction IP to see the details on this particular direction only.

    + **SSRC Details**: SSRC (Synchronization Source Identifier) is a unique identifier used in RTP and RTCP to distinguish individual media streams within a session. <br>In ConnexCS, SSRC details are used to track, correlate, and analyze media streams across RTCP reports.</br> You can click on a ssrc to check the details of a specific media stream within a session.

    + **Alerts**:It highlights **RTCP anomalies or protocol-level conditions** detected during media analysis. <br>Alerts do **not always indicate poor call quality**—they are intended to surface **diagnostic or signaling irregularities** that may require investigation.</br>

=== "RTCP Stats"

    |**Section**|**Parameter**| **Description**|
    | ----------|-------------|--------------- |
    | **Summary** | **Total Reports**| Total number of RTCP reports received during the call. Indicates how many quality samples were collected over time. |
    |             | **Avg MOS**| Average Mean Opinion Score across all RTCP reports, representing overall perceived audio quality.|
    |             | **Avg Packet Loss** | Average percentage of RTP packets lost across all reports. |
    |             | **Avg Jitter**| Average variation in packet arrival time across the call, measured in milliseconds.|

    **Quality Metrics Over Time**

    | Parameter| Description|
    | ---------|------------|
    | **MOS (Time Series)**| MOS values plotted over time to show consistency or variation in perceived audio quality during the call. |
    | **R-Factor (Time Series)** | R-Factor values plotted over time, representing network quality as calculated by the E-Model. |
    | **Time Axis**| Timestamp of each RTCP report sample, showing when metrics were recorded.|

    **MOS Trend**

    | Parameter| Description|
    | ---------|------------|
    | **MOS Bar Value** | Individual MOS reported at each RTCP interval.|
    | **Consistency**| Identical values indicate stable perceived audio quality throughout the call. |

    **Packet Loss & Jitter**

    | Parameter| Description|
    | ---------|----------- |
    | **Packet Loss %** | Percentage of RTP packets lost at each RTCP interval.|
    | **Jitter (ms)** | Packet arrival time variation at each RTCP interval.|
    | **Dual Axis**| Loss and jitter are plotted together to correlate timing instability with packet loss. |

    **Codec Distribution**

    | Parameter| Description|
    | ---------|------------|
    |**Codec Name**| Audio codec used in RTP media transmission (e.g., G.711).|
    |**Report Count per Codec** | Number of RTCP reports associated with each codec.|
    |**Unknown Codec**| Reports where codec information was not available in RTCP data.|
    |**Distribution Chart**| Visual breakdown showing codec usage proportions during the call. |

    **Traffic by Direction**

    | Parameter| Description|
    |----------|------------|
    | **Source → Destination**| RTP traffic flow direction represented by source IP:port to destination IP:port. |
    |**Directional Traffic Share** | Visual representation of how much media traffic flowed in each direction.|
    |**Directional Analysis**| Helps identify asymmetric or one-way media behavior.|

    **Bitrate & Packet Count**

    | Parameter| Description|
    | ---------|------------|
    | **Bitrate (kbps)**| RTP payload bitrate over time, indicating bandwidth usage by the codec.|
    | **Packet Count**| Number of RTP packets transmitted during each RTCP interval.|
    | **Correlation Curve** | Shows relationship between bitrate and packet volume over time.|
    | **Peak Bitrate**| Maximum observed bitrate during the call.|

=== "Logs"

    Provides a chronological trace of call setup processing, showing how the system evaluated an incoming call against CLI policies, destination rules, recording configuration, and routing logic before allowing or rejecting the call. <br>Each entry in the log reflects a policy check or routing decision executed by the platform, confirming that the call was validated against all applicable controls before proceeding.</br><br>It captures the decision flow applied at call time, including:</br>

    1. Whether the incoming destination number or CLI was rewritten.
    2. Whether the CLI matched any configured rules.
    3. Whether call recording was applied.
    4. Which routing mode and selection strategy were used.
    5. Whether the destination number (DN) was evaluated against global blocklists and allow lists.
    6. Whether the CLI (ANI) was evaluated against global and custom blocklists.

=== "Class 5"

    The **Class 5** tab displays application-level events generated during Class 5 call processing.
    
    These logs provide visibility into interactions between the call processing engine and Class 5 services, applications, and workflows.
    
    Class 5 logs are primarily used for troubleshooting feature execution, validating request processing, and analysing application behaviour during a call lifecycle.

    | Field     | Description |
    | --------- | ----------- |
    | **Time**  | Timestamp indicating when the event was generated|
    | **Event** | The event type generated by the Class 5 service or application|
    | **Value** | Event-specific data associated with the log entry|

=== "AI Logs"

    The **AI Logs** tab provides detailed execution logs for AI-powered call processing.

    It exposes the complete AI pipeline for each conversation turn, allowing administrators to inspect request flow, execution performance, model responses, and component-level processing.

    AI Logs are intended for diagnostics, performance analysis, prompt validation, and troubleshooting of AI-driven call handling workflows.

    **Conversation Structure**

    * AI interactions are organised into **Conversations** and **Turns**.
    * A **Turn** represents a single interaction cycle between the caller and the AI agent and may include multiple processing stages.

    **Processing Stages**

    | Component | Description  |
    | ----------|--------------|
    | **Speech to Text (STT)** | Transcribes caller audio into text for downstream AI processing|
    | **AI Agent (LLM)** | Executes prompt processing, context evaluation, reasoning, and response generation. |
    | **Text to Speech (TTS)** | Synthesises the generated response into audio for playback to the caller|

    The execution time displayed beside each component represents the processing duration for that stage.

    **AI Agent Execution Details**: Selecting an **AI Agent (LLM)** event displays detailed execution information for that request.

    **Performance Metrics**

    | Metric | Description |
    | -------|------------ |
    | **TTFB** | Time To First Byte. Measures the time taken for the model to begin streaming a response|
    | **Latency**     | Total request processing time from submission to completion|
    | **Environment** | Execution environment used for processing the request|

    **Execution Views**:

    | View | Description |
    | -----|------------ |
    | **Preview**| Displays formatted request and response payloads.                                              |
    | **Tools**| Displays tool calls, function executions, and external integrations invoked during processing. |
    | **Log View** | Displays detailed execution logs and diagnostic information|
    | **JSON**| Displays the raw request and response payloads in JSON format|

    **Logged Data**:

    * **Input**: Contains the prompt payload submitted to the AI model, including caller utterances, conversation history, system instructions, and contextual data used during inference.

    * **Output**: Contains the response generated by the AI model for the selected execution.

    * **Metadata**: Contains execution attributes and request metadata, including configuration parameters, processing information, and model-specific details.

=== "Raw Data"
    Underlying data that populates the call.

#### Additional Fields in Call Details

| Field | ConnexCS-Specific Explanation |
|---|---|
| **Routing Status** | The result of the call's routing attempt as processed by the ConnexCS Routing Engine (e.g., successfully routed, failed, rejected). Shown on the initial Call Details screen in the Logging section. |
| **Authentication** | The auth check result the call went through before entering the routing engine — validated via Customer Auth (IP-based or credentials) as part of the standard call flow: Carrier → ConnexCS Switch → Routing Engine → Authorisation → Ingress Routing. |
| **Call-ID** | Unique SIP call identifier for the A-leg of the call. Used across Logging, SIP Traces, Call Log Search, and the **Compare (Call IDs)** tool for correlating a call across the platform. |
| **Call-ID-B** | The Call-ID for the B-leg (outbound/terminating leg). ConnexCS encodes this in a `CNX...` format; searchable standalone in Call Log Search, though not decoded when combined with Boolean operators. |
| **Date/Time** | Timestamp of the call, filterable in Call Log Search using `after:`, `before:`, `since:`, `until:` with natural language or ISO date formats. |
| **Registered User** | The SIP extension/user tied to this call if applicable — also an optional field when running the **Simulate** tool to test routing. |
| **Induced PDD** | Post-Dial Delay artificially added by the ConnexCS platform itself during call processing (e.g., from routing/lookup steps, or **CPS Buffering** — where the system emits a "100 Trying (High CPS, Buffering)" response, increasing PDD when incoming traffic exceeds the configured CPS limit). |
| **RTP** | Real-time Transport Protocol info for the call's media path — feeds into the **RTCP Reports/Stats** tab (MOS, Jitter, Packet Loss, R-Factor, Bitrate, Codec) shown lower on the Call Details page. |
| **Timeouts** | Reflects SIP protocol timers (T1, T2, T4, Timer A–K per RFC 3261) governing retransmissions and response waits — visible in SIP Trace behavior. Also includes **Ping Timeout** as a release cause (see below). |
| **Max Duration** | The configured maximum time (in seconds) a call is allowed to stay connected before ConnexCS force-terminates it — a **Missing BYE Protection** mechanism, set at the Route/DID/Tag level. |
| **Routing Engine ID** | Identifies which regional Routing Engine instance (zone-based, e.g., US/EU server cluster) processed the call — set manually or automatically per server config. |
| **User Agent** | The SIP User-Agent header of the originating device/softswitch/PBX — used in the **Compare (Call IDs)** tool to spot differences between successful vs. failed calls. |
| **Source IP** | IP address the call entered the ConnexCS platform from. The flag shows the IP's country. This is the "Customer IP" in Simulate terminology. |
| **CX Switch IP** | The ConnexCS Switch server IP that received/processed the call (🇬🇧 = UK) — called "Switch IP" in the Simulate tool, representing "where the call will traverse." |
| **UDP** | SIP signaling transport protocol — ConnexCS notes re-transmissions (duplicate INVITEs) **only occur on UDP**, unlike TCP/SCTP. |
| **Destination Number** | The dialed number — searchable via `dest_number=` in Call Log Search field-specific syntax. |
| **LRN** | Location Routing Number — used for number portability lookups during Ingress/routing decisions. |
| **CLI** | Calling Line Identification (caller ID) — searchable via `cli=` in Call Log Search; also configurable in the **Simulate** tool as "CLI/ANI" (where the test call will originate from). |
| **Jurisdiction** | Regulatory/geographic classification of the call based on CLI and destination, used in rate card and billing logic. |
| **Card ID** | The **Rate Card** applied to the call — determines the tariff/cost path; ConnexCS rate cards represent the call path and identify the carrier for incoming calls. |
| **Script Forge** | Indicates whether a **ScriptForge** JavaScript routing script ran on this call — ConnexCS's custom scripting engine that executes within the Routing Engine, used for DNC logic, CLI/P-Asserted-ID manipulation, time-of-day restrictions, and custom routing algorithms. Configurable as Global Routing Priority (Run First/Run Last) with a Timeout Action. |
| **Direction** | Inbound (Ingress) vs. Outbound relative to ConnexCS — per the platform's core call flow: Far End → PSTN → Carrier → ConnexCS Switch → Routing Engine → Authorisation → Ingress Routing. |
| **Call Recording** | Whether recording was applied — determined by policy checks visible in the chronological **Logs** tab of Call ID Details, which traces recording configuration evaluation during call setup. |
| **Transcoding** | Whether codec conversion occurred — configurable per DID/Route with a channel limit; typically used for low-bandwidth customers needing G.729. |
| **PDD** | Actual measured Post-Dial Delay — filterable in CDR queries (e.g., "PDD less than 5 milliseconds"). |
| **Ring Duration** | Time the destination rang before being answered, timed out, or released. |
| **Release Reason** | Why the call ended — ConnexCS defines specific causes: **Downstream BYE** (originator hung up), **Upstream BYE** (receiver hung up), **MI Termination** (system-detected no audio, triggers BYE both sides), and **Ping Timeout** (missed SIP OPTIONS/200 OK response when SIP Ping is enabled). Also usable as a filter when re-rating CDRs. |
| **DTMF** | Dual-Tone Multi-Frequency (keypad tones) — shown on the Call Details screen, relevant to IVR/Class 5 application interactions. |

### Add to Compare (Compare Calls)

The Compare feature allows you to select calls and analyze their information together.

This is useful when you have, for example, a successful call and an unsuccessful call and want to investigate differences between their signaling or call information.

#### Add a Call to Compare

1. Locate the first call you want to investigate.
2. Click `Add to Compare` (Green color `+` icon).
3. Locate another call.
4. Again `Click Add to Compare` for that call.
5. The selected calls are added to the comparison set.
6. A new icon will appear which says `Search Compare`.<br><img src= "/misc/img/log1.png" width= "300" style="border: 2px solid #4472C4; border-radius: 8px;"></br>
7. You can see the 2 options from the drop-down: `View Selected` and `Clear Selected`.
8. Click on `View Selected`.
9. You will have 2 options `Compare Call IDs` or `Compare SIP Traces`. <br><img src= "/misc/img/log2.png" width= "300" style="border: 2px solid #4472C4; border-radius: 8px;"></br>
10. **Compare Call IDs**: After adding calls to the comparison, you can filter the call records to display only the selected Call IDs. <br>Use View Call IDs to focus on the calls currently included in the comparison.</br>This removes unrelated records from the current view and makes it easier to investigate the selected calls. <br><img src= "/misc/img/log3.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br> Now lets discuss the options on the top-right:
    1. `Diff`: The Diff view presents two input fields for selecting the Call IDs to compare — one for each side of the comparison. <br> **Leg A** and **Leg B** are dropdown selectors for choosing the Call IDs shown in the left and right positions of the Diff view, respectively. <br><img src= "/misc/img/log4.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br>
    2. `Raise a Ticket`: You can also raise a support ticket directly from the comparison interface. <br>This is useful when the comparison identifies an issue that requires assistance from ConnexCS Support.</br><br>When raising a ticket from the comparison workflow, relevant technical information from the selected calls or traces can be included with the ticket.</br> <br>Depending on the context, this may include: **Call ID details**, **SIP traces**, **Comparison information**, **Selected packet information**, **Call recordings**. <br>This allows the support request to retain the troubleshooting context that led to the escalation.</br><br> You can choose between **New Ticket** (currently selected) or **Append to Existing Ticket** — so a comparison can either start a fresh support case or get added as evidence to one already in progress. </br><br><img src= "/misc/img/log5.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br>
    3. You have the option to `Collapse/Expand` the comparision window.
    4. `Clear All` closes the comparision window.

11. **Compare SIP Traces**: You can use the comparison interface to review trace information associated with the selected calls. <br> This is useful when investigating signaling differences between calls.</br> <br> For example, you may compare the trace of a successful call with the trace of a failed call to identify where their signaling behavior differs.</br> <br>The comparison interface allows you to inspect the relevant information without repeatedly switching between separate call views.</br>
    1. Rest of the options like **Diff**, **Raise a Ticket**, **Collapse/Expand** and **Clear All** have the same fucntionality as discussed above.

### Packet-by-Packet Comparison

For more detailed troubleshooting, ConnexCS allows you to compare individual packets from a SIP trace.

Each entry in the trace represents a packet. You can select packets and add them to the comparison view.

**To compare packets**:

1. Click on the required `Call ID` of the first call.
2. Click on **Call Details :material-menu-right: SIP trace**.
3. Locate the **first packet** you want to inspect.
4. Click on `Add to compare`.
5. Repeat this process for the second call. <br><img src= "/misc/img/log6.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br>
6. Open the comparison view.
7. Review the packets side by side. <br><img src= "/misc/img/log7.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br>
8. Rest of the options like **Diff**, **Raise a Ticket**, **Collapse/Expand** and **Clear All** have the same fucntionality as discussed above.
9. Differences between the selected packets are highlighted in the comparison interface, making it easier to identify changes in SIP headers, values, or other packet information.

### Call Recordings

When a recording is available for a call, a call recording/audio option is displayed.

You can use this option to review the available recording as part of the call investigation.

Call recordings may also be included as supporting information when an issue is escalated through the available support workflow.

>Note: The recording option is available only when a recording exists for the selected call.

### Diagnose

#### Overview

The **Diagnose** feature in ConnexCS provides a centralized way to investigate and troubleshoot a specific call directly from its call details.

Instead of navigating through multiple sections to review the call history, analyze an issue, or check existing support activity, you can access the relevant information from the **Diagnose** interface.

**With Diagnose, you can**:

* Select from **predefined diagnostic questions** to investigate common call issues.
* Enter **custom questions** for issues specific to the selected call.
* Use **AI-assisted analysis** to review the call and help identify potential issues.
* View related **conversations and support tickets**, including their available status and history.
* **Raise a support ticket** directly from the call context when further assistance is required.

Diagnose is designed to reduce the number of steps required to troubleshoot a call and provide a single place to review its available diagnostic and support information.

#### How to diagnose a call?

The Diagnose feature provides a centralized troubleshooting interface for a selected call.

**To diagnose a call**:

1. Locate the required call in the logging section.
2. Click the `Diagnose icon` (**orange stethoscope button**) for the call.
3. The Diagnose interface opens for the selected Call ID.
4. When you open Diagnose, you can select from **predefined diagnostic questions**. <br>This allows you to start troubleshooting without manually gathering information from multiple areas of the platform.</br> Depending on the selected option, Diagnose can be used to review the call and investigate potential problems associated with it.
      1. **Custom Questions**: If the predefined options do not describe the issue you are investigating, enter a custom question.<br>This allows you to investigate an issue specific to the selected Call ID rather than being limited to the predefined diagnostic options.</br><img src= "/misc/img/log8.png" style="border: 2px solid #4472C4; border-radius: 8px;">

5. **AI-Assisted Call Review**: You can use the available **Ask AI** functionality to review information associated with the selected call.<br> This can help consolidate the relevant call information and assist with the initial investigation before further troubleshooting or escalation.</br><img src= "/misc/img/log9.png" style="border: 2px solid #4472C4; border-radius: 8px;">
6. **Chat**: The **Chat** option allows you to contact the ConnexCS Support team regarding a specific call. <br>The selected **Call ID** and your question are automatically included in the conversation, providing the **NOC team** with the relevant call context.</br> You can continue the conversation through chat and choose **Email** or **Phone** as the preferred method for receiving a response. <br><img src= "/misc/img/log10.png" width= "200" style="border: 2px solid #4472C4; border-radius: 8px;"></br>
7. **Raise a Ticket**: For a detailed explanation of the **Raise a Ticket feature**, see the **Add to Compare** section.

> Note: ConnexCS uses icons for several call actions instead of displaying text labels. Hover over an icon to identify the corresponding action where applicable.

#### Highlighted Differences

When comparable packet information differs, the comparison view highlights those differences.

This can help identify changes such as:

1. SIP header differences
2. Different parameter values
3. Signaling changes
4. Differences between successful and unsuccessful call flows

The usefulness of highlighted differences depends on the type of information being compared. Packet-level comparison generally provides the most granular view for identifying signaling differences.

### SIP Traces

**SIP Tracing** is a diagnostic tool for phone systems using SIP (Session Initiation Protocol) for interactions across trunks and between endpoints. Traces give detailed information about calls and call attempts while debugging and troubleshooting.

Uses of SIP protocol include call setup, maintenance, and tear-down, this tool is typically used only for call connection issues.

Call quality issues are often identified using other methods.

![sip trace](/logging/sipserver.jpg)

Here is an example describing a SIP trace:

```mermaid
    sequenceDiagram
    autonumber
    Alice->>Bob: INVITE
    Bob-->>Alice: 100 Trying
    Bob-->>Alice: 180 Ringing
    Bob->>Alice: 200 OK (Connected)
    Alice->>Bob: ACK
    Note over Alice,Bob: The call is active
    Alice->>Bob: BYE
    Bob->>Alice: 200 OK
```

Alice and Bob represents party on the call. Alice sends an **INVTE** packet to Bob. Then Bob sends a **100 Trying** (provides you the feedback that your request is getting processed by a SIP Application) message together with **180 Ringing** (the Destination User Agent has received the INVITE message and is alerting the user of call).

Further, **200 OK** is sent which means the calls are connected.

The **ACK** is message is sent from Alice to Bob confirming that the call has been connected.

After the call is over the **BYE** message is sent.
!!! info "SIP Trace Captures"
    The **ConnexCS** system supports always-on **SIP Trace** capture.

    We keep a record of every packet sent and received by your server over the last seven (7) days.

2. Click **`SIP traces`** to see the call as a SIP ladder diagram, with each message drawn between the parties in the order it was sent.

1. Click a **Call ID** to view its SIP traces.
2. Click **`SIP traces`** to view the SIP trace.

      <img src= "/misc/img/logging-sip1.png" style="border: 2px solid #4472C4; border-radius: 8px;">

3. Toggle between Relative Time and Absolute Time for a specific time of day.
4. Options to download as Text or an Image.

!!! tip "Packet captures (PCAP)"
    To open a call's SIP trace as a PCAP file, use the `trace` command in the [**CLI Terminal**](/cliterminal/#pcap).

!!! note "Known issues with SIP Traces"

    * **Missing SIP data**: SIP traces aren't always guaranteed. SIP packets are carried by UDP, which may cause the traces to be lossy at times. You can expect this due to the nature of the architecture.
    * **Missed call attempts**: If using SIP authentication, because there are two requests, it's possible that they hit our database out of order. This may cause the logging page to only display the first call attempt.
    * Considered for reporting calls and don't impact the calls directly. They're both rare, typically observed in less than 1 in every 50,000 calls.

+ **Re-Transmissions:** Re-transmissions occur when the same INVITE gets transmitted more than once. This means the `same` packets were sent more than once.

    Re-transmissions only happen on UDP.
    Re-transmissions occur when packets either don't reach the receiver or get lost in transmission. Thus re-transmissions are done after a certain time interval using specific timers.

    Here is an example describing Re-transmissions:

```mermaid
    sequenceDiagram
    autonumber
    rect rgb(127, 0, 255)
    rect rgb(100, 180, 255)
    rect rgb(252, 110,153)
    Alice->>Bob: INVITE (cseq 1)
    end
    Note over Alice,Bob: 500ms delay
    rect rgb(252, 110,153)
    Alice->>Bob: INVITE (cseq 1)
    end
    rect rgb(252, 110,153)
    Bob-->>Alice: 100 Trying
    end
    rect rgb(252, 110,153)
    Bob-->>Alice: 180  Ringing
    end
    rect rgb(252, 110,153)
    Bob->>Alice: 200 OK (Connected)
    end
    rect rgb(252, 110,153)
    Alice->>Bob: ACK
    end
    end
    Note over Alice,Bob: The call is active
    rect rgb(100, 180, 255)
    rect rgb(252, 110,153)
    Alice->>Bob: BYE
    end
    rect rgb(252, 110,153)
    Bob->>Alice: 200 OK
    end
    end
    end
```

Alice and Bob represents party on the call. Alice sends an **INVTE** packet to Bob. INVITE is an initial request.

Then Bob sends a **100 Trying** (provides you the feedback that your request is getting processed by a SIP Application) message along-with **180 Ringing** (the Destination User Agent has received the INVITE message and is alerting the user of call). **100 Trying** and **180 Ringing** are provisional response.

The re-invtes get absorbed when they're received. When Bob receives the **INVITE** packet and a special timer is set (please see the below timer table) as to how long it should wait for re-transmissions. If any packet is received within this time-frame, the packet gets ignored.

Further, **200 OK** is sent which means the calls are connected. **200 OK** is a final reply.

The **ACK** is message is sent from Alice to Bob confirming that the call has been connected.

Each line is a **Message**.

From 1 message (INVITE) till message 5 (ACK), it's considered as a single **Transaction**.

Similarly message 6 (BYE) and 7 (200 OK) are also considered as a single **Transaction**.

From message 1 till message 7, the whole conversation is a **Dialog**.

!!! note "Note"
    Message displayed in Pink color.
    Transaction displayed in Blue color.
    Dialog displayed in Violet color.

Here is an example describing Re-transmissions:

```mermaid
    sequenceDiagram
    autonumber
    rect rgb(127, 0, 255)
    rect rgb(100, 180, 255)
    rect rgb(252, 110,153)
    Alice->>Bob: INVITE (cseq 1)
    end
    Note over Alice,Bob: 500ms delay
    rect rgb(252, 110,153)
    Alice->>Bob: INVITE (cseq 1)
    end
    rect rgb(252, 110,153)
    Bob-->>Alice: 100 Trying
    end
    rect rgb(252, 110,153)
    Bob-->>Alice: 180  Ringing
    end
    rect rgb(252, 110,153)
    Bob->>Alice: 200 OK (Connected)
    end
    rect rgb(252, 110,153)
    Alice->>Bob: ACK
    end
    end
    Note over Alice,Bob: The call is active
    rect rgb(100, 180, 255)
    rect rgb(252, 110,153)
    Alice->>Bob: BYE
    end
    rect rgb(252, 110,153)
    Bob->>Alice: 200 OK
    end
    end
    end
```

Alice and Bob represents party on the call. Alice sends an **INVTE** packet to Bob. INVITE is an initial request.

Then Bob sends a **100 Trying** (provides you the feedback that your request is getting processed by a SIP Application) message along-with **180 Ringing** (the Destination User Agent has received the INVITE message and is alerting the user of call). **100 Trying** and **180 Ringing** are provisional response.

The re-invtes get absorbed when they're received. When Bob receives the **INVITE** packet and a special timer is set (please see the below timer table) as to how long it should wait for re-transmissions. If any packet is received within this time-frame, the packet gets ignored.

Further, **200 OK** is sent which means the calls are connected. **200 OK** is a final reply.

The **ACK** is message is sent from Alice to Bob confirming that the call has been connected.

Each line is a **Message**.

From 1 message (INVITE) till message 5 (ACK), it's considered as a single **Transaction**.

Similarly message 6 (BYE) and 7 (200 OK) are also considered as a single **Transaction**.

From message 1 till message 7, the whole conversation is a **Dialog**.

!!! note "Note"
    Message displayed in Pink color.
    Transaction displayed in Blue color.
    Dialog displayed in Violet color.

You can have take a look at the various SIP Timers in the table below:

|**Timer**|**Default value**|**Section**|**Meaning**|
|---------|-----------------|-----------|-----------|
| **T1** | 500 ms | 17.1.1.1 | Round-trip time (RTT) estimate|
| **T2** | 4 sec.| 17.1.2.2| Maximum retransmission interval for non-INVITE requests and INVITE responses |
| **T4** | 5 sec.| 17.1.2.2| Maximum duration that a message can remain in the network|
| **Timer A** | initially T1| 17.1.1.2 | INVITE request retransmission interval, for UDP only |
| **Timer B** | 64*T1| 17.1.1.2| INVITE transaction timeout timer |
| **Timer D** | > 32 sec. for UDP| 17.1.1.2 | Wait time for response retransmissions|
|| 0 sec. for TCP and SCTP|
| **Timer E** | initially T1| 17.1.2.2 | Non-INVITE request retransmission interval, UDP only|
| **Timer F** | 64*T1| 17.1.2.2| Non-INVITE transaction timeout timer|
| **Timer G** | initially T1| 17.2.1| INVITE response retransmission interval|
| **Timer H** | 64*T1| 17.2.1| Wait time for ACK receipt|
| **Timer I** | T4 for UDP| 17.2.1| Wait time for ACK retransmissions|
|| 0 sec. for TCP and SCTP|
| **Timer J** | 64*T1 for UDP| 17.2.2| Wait time for retransmissions of non-INVITE requests|
| | 0 sec. for TCP and SCTP|
| **Timer K** | T4 for UDP| 17.1.2.2| Wait time for response retransmissions|

<font size="2">*Table source*: [**IBM**](https://www.ibm.com/docs/en/was/8.5.5?topic=timers-sip-timer-summary); *Original Ref*: [**RFC 3261**](https://www.ietf.org/rfc/rfc3261.txt)</font size>

[logging-sip]: /misc/img/logging-sip.png "SIP Traces"

### Decode Identity header in SIP Trace

1. Click on the **INVITE** packet in the SIP Trace.
2. A window will appear with **Raw** and **Shaken** tabs. Only if you are signing calls using **Shaken** certificate.
3. The **Shaken** tab will have the decoded information from the **Raw** tab like **Algorithm**, **Public Certificate URL**, **Attestation Level**, **Dialled Number**, **[CLI](https://docs.connexcs.com/customer/cli/#cli-routing-rules)**, **Unique Customer ID**, **Timestamp**.

<img src= "/logging/shaken.png" style="border: 2px solid #4472C4; border-radius: 8px;">

## Call Release Reasons

The causes of a dropped call are:

 1. **Downstream BYE**: When the call disconnects from the **originator's** side via a **BYE** message.
 2. **Upstream BYE**: When the call disconnects from the **receiver** side via a **BYE** message.
 3. **MI Termination**: The system terminates the call when it finds that there has been no audio connection between the call's originator and the receiver.

     The system triggers a BYE message on both sides within the application.

 4. **Ping Timeout**: If you enable the Sip Ping feature under Customer:material-menu-right: Routing, the receiver and originator receives OPTION packets (every X seconds).

    The originator and the receiver should reply with 200 OK after receiving the OPTION packets. If either the originator or receiver misses sending the acknowledgment, the call terminates due to a "ping timeout."

    It prevents any long-duration calls as the system recognizes either the originator or receiver as inactive.
