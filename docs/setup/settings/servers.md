# Servers

<details> <summary><strong>Document Metadata</strong></summary> <br>

<strong>Category</strong>: Setup / Settings / Servers<br>
<strong>Audience</strong>: Administrators, Network Engineers, Operations Team<br>
<strong>Difficulty</strong>: Intermediate to Advanced<br>
<strong>Time Required</strong>: Approximately 1–2 hours<br>
<strong>Prerequisites</strong>: Active ConnexCS account with Setup-Settings access; familiarity with SIP server architecture, load balancing, clustering, and media (RTP) servers.<br>
<strong>Related Topics</strong>: <a href="https://docs.connexcs.com/getting-started/#deploy-servers">Getting Started – Deploying Servers</a>, <a href="https://docs.connexcs.com/setup/settings/rtp-zones/">Setup / Settings / RTP Zones</a><br>
<strong>Next Steps</strong>: Deploy your first server in the appropriate zone, configure cluster membership and capacity limits (Channels, CPS), set up media (RTP) servers if needed, apply certificates and security settings, and monitor real-time server metrics such as status, latency and load.<br>

</details>

**Setup :material-menu-right: Settings :material-menu-right: Servers**

## Overview

The **Servers** section displays server infrastructure available on your ConnexCS account, including monitoring, configuration, authentication, load balancing, and management features.

Each server is uniquely configured, offering extensive customization to ensure optimal performance and security.

### Key Benefits & Takeaways

+ **Robust Monitoring**: Real-time latency and ping metrics help ensure optimal server performance.

+ **Flexible & Scalable Configuration**: Adaptable channel capacity and multi-region deployments cater to diverse customer needs.

+ **Enhanced Security**: Integrated support for TLS certificates and secure WebRTC communication.

+ **Efficient Resource Management**: Stateless server design allows quick re-imaging and rapid recovery from issues.

### Server Listing & Monitoring

1. **Unique IP Addresses**: Every deployed server has its own unique IP address.

2. **Latency & Ping Information**: Displays real-time ping time and ICMP latency.
A successful ping shows connectivity; a cross icon indicates a failed ping (refresh may be needed).

3. **Server Clusters & Aliases**:

      + **Clusters**: Putting multiple servers together if in a load-balancing configuration. [Click here to know more](https://docs.connexcs.com/setup/settings/servers/#clusters)

      + **Aliases**: Unique names assigned per server.

## Deploy a Server

Before deploying your first server, make sure to complete the [**Getting Started**](https://docs.connexcs.com/getting-started/) checklist.

Once this is complete, you can choose a zone and server for deployment.

Delivery is within 5 minutes.

!!! note "Available Balance needed for server deployment"
    To deploy a server, you must have $20 (+ $20 X other servers in your account) available balance.

!!! warning "Impact on services"
    If you are a serious carrier *Never let your account run out of credit*. It should go without saying, but if your account runs out of credit, it impacts the service and it's restoration may not be instant.

    It's difficult for us to consider any reactivation problems critical if you persistently top-up only enough credit to cover you for the next day.

### Add a Server

1. Login to your **Control Panel**.

2. Navigate to **Setup :material-menu-right: Settings :material-menu-right: Servers**.

3. Click on the **Deploy Server** (blue `+` button).

4. A window will appear with the following fields:

      1. **Location**: Select the region or data centre where the server will be deployed. Choose a location close to your customers or carriers to reduce latency.

      2. **Type**: Choose the type of server to deploy: **SIP Switch** (handles SIP signalling such as call setup, routing and teardown) or **RTP Server** (handles media, the audio stream of the call). <br>**The note under this field shows whether each server type is available in the selected location.**</br>

      3. **Server Name**: Enter a unique name for the server, for example `mycompany-switch-01`.

      4. **Channels**: Pick the channel tier for the server. A channel is one concurrent call, so this sets how many calls the server can handle at the same time. The selected tier sets the server's **minimum monthly charge**:

        | Channels | Minimum per month |
        | --- | --- |
        | 0 – 500 | $20.00 USD |
        | 501 – 1,000 | $30.00 USD |
        | 1,001 – 1,500 | $40.00 USD |
        | 1,501 – 2,000 | $60.00 USD |
        | 2000+ | Contact us for a custom deployment |

    !!! note "Billing"
        The tier price is a monthly minimum. Usage above this minimum is billed per minute. Click **How does billing work?** in the window for more details.

5. Click **`Deploy`** to create the server, or **`Cancel`** to close the window without saving.

    <img src= "/setup/img/newserver.png" width= "400" style="border: 2px solid #4472C4; border-radius: 8px;">

### Server Zone & Data Routing

+ **Deployment Zones**:

    + Servers can be deployed in multiple regions (US, EU, UK, etc.).
    + Manual selection allows prioritization of local backends (e.g., US servers for local AMQP server routing).

+ **CDR Data Handling**:
    + Local emission of Call Detail Record (CDR) data minimizes latency.
    + Helps avoid cross-continent network bottlenecks, ensuring reliable data transmission.

## Server List

The **Servers** section provides an overview of deployed servers:

+ **IP**: The unique server IP address. To view SIP and ICMP latency, hover over the status icon next to the server IP.
+ **Type**: Typically either **Dispatcher** (load-balancer) or **Switch** (cluster member).
+ **Cluster**: Indicates which cluster the server belongs to.
+ **Channels**: The number of available active calls in use.
+ **CPS**: Maximum calls per second.
+ **Expires**: When the test period ends, it disables the server.
+ **Status**: Indicates if the server is able to process calls.

    For example, if an account is unpaid, the Status lists the server as "Expired."

## Channels by Server

**Channels by Server** shows how many channels (concurrent calls) each of your servers has used over time. Use it to spot busy periods, compare load across servers, and check whether a server is close to its channel capacity before you [resize](#resize-a-server) it.

<img src= "/setup/img/channelsbyserver.png" style="border: 2px solid #4472C4; border-radius: 8px;">

### Graph

The graph plots channels in use for each server, with one colored line per server.

* **Time range**: Click **Last 24 Hours** or **Last 7 Days** to change the period shown.
* **Refresh**: Click **:material-refresh:** to reload the latest data.
* **Legend**: Shows which color belongs to which server.
* **Tooltip**: Hover over the graph to see the channels in use at that time. It shows:
    * The date and time.
    * **Total**: Channels in use across all servers.
    * Each server's channels in use out of its capacity, for example `115 / 1,000`.

### Server Table

The table below the graph summarises each server for the selected period:

| Column | Description |
| --- | --- |
| **Server** | The server's name and IP address. The colored dot matches its line on the graph. |
| **Peak** | The highest number of channels in use at the same time. |
| **Average** | The average number of channels in use. |
| **Capacity** | The server's maximum number of channels. |
| **Peak Utilisation** | The peak as a percentage of capacity (**Peak** ÷ **Capacity**). |

!!! tip "Planning a resize"
    If a server's **Peak Utilisation** is regularly high, consider upgrading it to a higher channel tier. If it stays low, you may be able to downgrade it to reduce your minimum spend.

    Downgrading within 30 days of an upgrade incurs a one-time downgrade fee. See [Resize a Server](#resize-a-server) for details.

## Clusters

### Overview

The **Cluster** feature is designed to join servers together, ensuring that rate limits and resource sharing are synchronized across your infrastructure.

Although you can technically create as many clusters as needed, in most real-life scenarios a single, well-managed cluster is sufficient.

!!! question "When to use the Cluster feature?"
    1. If you have multiple servers in a load-balancing configuration, we recommend putting them into a Cluster.
    2. They enable coordinated handling of traffic between different servers.

!!! Example "Customer Example"
    If customer Joe is allowed 10 calls per second, without clustering, Server A and Server B would each permit 10 calls per second, potentially doubling the limit to 20 CPS if both servers are used. **This would violate the intended rate limit of 10 CPS for Joe**.

To create a **Cluster**, click **`Cluster`**, and then click **:material-plus:** to enter the name.

When you deploy a new server, there is an option to select one of the configured Clusters.

!!! info "Benefits of clustering"

    1. **Better control over CPS and Channel load-balancing:** If you set CPS to 10, clustered servers will allow 10 CPS total; un-clustered servers will allow 10 CPS per server, going over the allowed CPS with a particular carrier.
    2. **Shared User Location Information:** Un-Clustered servers will have difficulty sharing registration information. It's possible to select "UAC Location Sharing" for each of the un-clustered servers to share this information.

        But, this isn't recommended as it requires supplementary  communications (and increases overhead) for each server to connect to the User Account Control (UAC) every second to check for new/changed registrations.

## Real-Time Transport Protocol Servers

Real-Time Transport Protocol (RTP) Servers handle streaming media.

ConnexCS allows you to route your media through a global array of dedicated media servers.

These servers operate independently of your server.

If your server is in London, you can choose to run your media in New York (if you have customers there). Each regional zone encompasses multiple servers to provide high availability.

To view RTP Servers:

1. Click **`RTP Servers`**.

     A list of your current RTP servers appears, with columns for IP address, aliases, and zones.

2. Click **`Refresh`** to reload the page to show the most current changes, if any.

    <img src= "/setup/img/serverrtp.png" style="border: 2px solid #4472C4; border-radius: 8px;">

!!! Tip "Media Server Selection"
    You should choose a media server that adds the least latency to the call.
    If your customer is in Bangalore and your carrier is in New York, use either Bangalore or New York as your media proxy.

!!! info "VPN connections to carriers"
    Servers don't offer VPN connections to external networks, such as a carrier's network, as standard. This is because RTP runs on separate media servers from your SIP server (see above), so a VPN on the SIP server alone wouldn't carry the audio.

    Interconnect with carriers over their public IP addresses. If you have a specific requirement for a private connection, contact support to discuss a custom deployment.

## Server Details

Click the server's IP address to view details.

### Summary

These are the same fields found under **Server List** above.

### Capacity Failover

When enabled, we can specify another server in the cluster to route the traffic, if the server reaches capacity based on the allowed CPS and Channels.

For example, if the CPS or Channels limits have reached, capacity failover will block the next call unless there is another server to route the call.

### Server Config

**Switch**

+ **Cluster:** Group servers to share information such as dialogues and throughput.

    For example, if you set CPS to 10, clustered servers will allow 10 CPS and un-clustered servers will allow 10 CPS per server.
  
+ **Interconnect:** Where the server is in the visible routing.
    + **Portal Page Visibility**:
        + Determines server presence in the portal for:
          + Termination (ingress/egress)
          + Origination (ingress/egress)

+ **UAC Auth:** Enables ConnexCS to register as a UAC (rather than a UAS) with upstream providers with a username and password.
    + **Core Functionality**:
        + Implements standard SIP registration (UAC sends a register to UAS).
        + Also supports scenarios where a UAS connects to another UAS (effectively switching roles to UAC).
        + Enables registration with upstream providers.

+ **WebRTC and TLS**: Enabled when the FQDN sets live.

    They also require a secure certificate.

    They're required for [**WebPhone**](https://docs.connexcs.com/webphone/).

!!! Tip "FQDN Usage"
    + Specifically used for provisioning TLS certificates.

  + **WebRTC Integration**:
    + **Key Feature**: Allows SIP functionality within a web browser, enables calling directly from the browser.
    + **Requirements**:
        + A fully qualified domain name.
        + A valid TLS certificate for secure WebRTC communication.

+ **Auto Upgrade:** When your server is ready for an upgrade, select this box to allow it to perform when your server is at zero channels.
    + System automatically applies updates during periods of no traffic.
  
+ **UAC Ping & Performance**
    + **Purpose**: Maintains NAT mappings on firewalls using periodic pings.
    + **Performance Option**: `Disable UAC Ping` can provide slight performance improvements by reducing ping frequency. It automatically sends out ping messages every second to registered UACs, retaining open NAT ports. Select this box to disable that functionality.
  
+ **UAC Location Array Sharing:** By sharing registration information with servers, not in the cluster, calls connect between two ConnexCS servers.

    Clustering servers is the recommended method whenever possible.

    If you use this setting, you can disable UAC Ping above to gain some minor performance enhancements.
  
+ **TLS Internals:** The routing engine consists of the Requests made to the Transport Layer Security (TLS), useful for high security (TLS) environments.
    + **Security enhancements**:
        + Manages booting engine requests over TLS.
        + Disabled by default as most traffic is non-TLS, minimizing extra routing benefits.

+ **Restrict Direct:** Prevents calls from being sent directly to a server. AnyEdge-enabled servers require routing through AnyEdge to communicate with one another thus avoiding direct access errors.
  
+ **TCP SIP Trace:** If you want to ensure that ALL your Session Initiation Protocol (SIP) Traces get captured, you can use Transmission Control Protocol (TCP) instead of User Datagram Protocol (UDP).

    While providing higher reliability, in high-traffic scenarios there may be a decrease in packet processing time.

    **Capture Servers**:

    + SIP trace data is relayed to external capture servers.
    + Heavy load on capture servers can cause TCP back pressure issues.

!!! Note "UDP vs TCP"
    **UDP (Default):**

       + Implements a “send and forget” method ensuring rapid message dispatch.
       
       + Reduces risk of call event delays during high server load.

    **TCP:**
      
      + Ensures delivery through back pressure and acknowledgments.
      
      + May result in message buildup if the remote server is unavailable.
  
+ **Use AnyReg Server:** This is an experimental platform SIP Registrar; use only if you are confident. When used in conjunction with AnyEdge, the AnyEdge server will take the registration information and pass it to AnyReg, avoiding the need to check customer equipment for registration. This negates the need for the UAC options above. It reduces load on customer infrastructure, ensuring quick and global registration response times (e.g., community nodes in Australia).
  
+ **US, EU:** Servers in the US zone will process data (ex: CDRs, routing engines) at local servers rather than in some remote zone, avoiding server capacity issues due to longer data transit times.
  
+ **UDP, TCP, TLS Ports:** Specify port(s) for each protocol with the protocol default.
  + **Port Defaults**:
    + **Standard Port Assignments**:
        + SIP (UDP): Port 5060
        + TCP & TLS: Port 5061
  + **Custom Port Options**:
      + Alternative ports can be configured for TCP to bypass local ISP firewall restrictions.
      + TLS can be enabled on different ports as required.


    !!! Example "For example, to avoid firewall rules or ISP restrictions."

!!! note "Whenever any of the above settings get modified, it's recommended to hit the Install Server."

### Certificates

Select certificates to apply to a server.

**Certificate Provisioning**:

+ Certificates are provided **free of charge**.
+ Provisioning is handled by ConnexCS (sometimes requires manual intervention).

<img src= "/setup/img/server1.png" width= "800" style="border: 2px solid #4472C4; border-radius: 8px;">

To add a Certificate to a sever,

1. Click :material-plus:.
2. **Certificate**: Select from a list of Certificates managed under **Setup :material-menu-right: Information :material-menu-right: [Certificate](/setup/information/certificate/)**.
3. **Type**: Select Server or Client as appropriate.
4. **Match SIP Domain**: You can add **SIP Domain** and it will be associated with mentioned certificates. For example, if you enter **test1.com** and **test2.com**, and you communicate with either of these domains, you'll be served with the certificate associate with these domains.
5. Click **`Save`**.

### Server Actions Menu

Click **`Actions`** to open the **Server Actions Menu**. The following actions are available:

+ **Install Server**: Installs the latest script on your server. Re-image the server to restore a consistent state.
+ **Start Server**: Activates the server (bring the server online).
+ **Stop Server**: Deactivates the server Take the server offline.
+ **Restart Server**: Reboots the server. Generally not recommended for troubleshooting due to the stateless nature of the system.
+ **OS Cycle**: Shuts down the server using the operating system's mechanisms.
+ **Power Cycle**: Shuts down the server using a hard reset (emulating pressing the power button).

!!! warning "Impact on Services"

    These actions occur in real-time, and performing any of them could affect services.

    We recommend you avoid using them unless you understand the results. 
    
    Keep in mind that the ConnexCS system is designed to run statelessy, and actions such as reboots, restarts, etc, rarely correct the types of issues seen in less sophisticated systems like PBX or common laptops. 
    
    The only exception to this is the use of **Install Server**, which is used for a clean installation from a standard image.

**Stateless Architecture**:

+ Servers are deployed using consistent images.
+ Minimal state retention (no CDR data, persistent databases, or direct user interface access).

### Resize Capacity (Resize a Server)

You can **resize** a server to change its channel tier: **upgrade** to handle more concurrent calls, or **downgrade** to reduce your minimum spend.

#### Resize Pricing

When you resize a server, the new channel tier sets the server's **minimum monthly spend**. These are the same prices used when you [deploy a new server](#add-server).

Usage above the minimum is billed per minute. For current pricing details, visit the [ConnexCS website](https://connexcs.com/pricing).

#### Upgrades and Downgrades

* **Upgrade**: Always free. There's no extra charge to move to a higher channel tier.
* **Downgrade after 30 days**: Free, if your last upgrade was more than 30 days ago.
* **Downgrade within 30 days**: A one-time **downgrade fee** is charged if you downgrade within 30 days of your last upgrade. The fee equals the minimum monthly spend of the server's current tier.

!!! warning "Downgrade fee after upgrading"
    If you upgrade a server and then downgrade it within 30 days, you pay a one-time downgrade fee. Only upgrade if you plan to keep the higher tier for at least 30 days.

#### Server Resize Fields

| Field | Description |
| --- | --- |
| **Last Resize** | How long ago the server was last resized. Use it to check whether you're still within the 30-day downgrade fee period. |
| **Downgrade Fee** | The one-time charge you'd pay if you downgraded the server now. Shows zero once 30 days have passed since the last upgrade. |

#### Account Balance Requirement

To resize a server, your account balance must cover the total minimum monthly spend of **all your active servers**.

!!! example "Example"
    If you have three active servers, your account balance must be at least the combined minimum monthly spend of all three servers before you can resize any of them.

If your balance is too low, top up your account in **Payments** before you resize.

Use this to update the Channels for the selected server. The update will be active in 15 minutes.  

!!! warning "Impact on services"
    If you increase Channels to 1001 or more, the server will reboot as soon as you click **`Save`**. All calls will stop, and the server can take up to 10 minutes to finish rebooting and begin services again.

#### Run Server Update

**Update Mechanism**:

When an update is pending, the service is flagged as **stale**. The system automatically applies updates once the account is idle.

It ensures that servers remain current with minimal manual intervention.

!!! Warning "This only needs to run when the system indicates "There's a pending update on the server" at the top of the server details.""

<img src= "/setup/img/serverrtp1.png" width= "400" style="border: 2px solid #4472C4; border-radius: 8px;">

## Network Tools

You can use **Ping** and **MTR**  to test network connectivity and performance.

1. Navigate to **Setup :material-menu-right: Settings :material-menu-right: Servers**.
2. Click on ![alt text](image.png) icon next to your IP address.
3. A window will pop-up where you enter the Hostname or IP Address. <br><img src="/setup/img/server1.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br>
4. A window will open and you select between `Ping` or `MTR`. Click on `Run`. <br><img src="/setup/img/servernt.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br>
5. The results are visible on the **CLI Terminal**.
6. **Ping Results**: <br><img src="/setup/img/ping.png" width= "400" style="border: 2px solid #4472C4; border-radius: 8px;"></br><br><img src="/setup/img/ping1.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br><img src="/setup/img/ping2.png" style="border: 2px solid #4472C4; border-radius: 8px;">
7. **MTR Results**: </br><img src="/setup/img/mtr.png" width= "600" style="border: 2px solid #4472C4; border-radius: 8px;">

## Server Clustering and User Location Registration

### User Location Registration

When a call initiates, this generates a SIP `INVITE` sent to the remote server. When users connect from dynamic IP addresses, there must be a way to map a known constant address (for example, a username) to a dynamic endpoint such as an IP address or port. User Agent Client (UAC), or a softphone / hard phone, helps in accomplishing this by connecting to the ConnexCS server with a `REGISTER` message, which includes their current location and their username, along with extra information. The information is then stored, and made available as a lookup. When someone calls a user, it routes the call to their IP address.

### Network Address Translation Keep Alives

When a user endpoint registers with UDP via NAT, it creates a port mapping. Thus, the NAT will time out (and the call will disconnect) if the connection isn't maintained by keep-alive by traffic. ConnexCS will periodically send keep-alive messages to the registered UAC, as either UDP or full SIP `OPTIONS` messages. While both work in this scenario, the SIP ```OPTIONS``` ping will reply to the ConnexCS Server. From this ping, we can monitor the latency of the connection and discern if NAT has destroyed the connection or if the user has gone offline without notifying the system. Once a user is registered via UDP, the connection is verified once again.

### Deployment Options

1. **Single Server**: No additional configuration is needed for a single server.
2. **Server Array**: For multiple servers, decide whether users registered with *Server A* can call users on *Server B*. If so, set the **UAC Location Array Sharing** option (found under [**Server Config**](https://docs.connexcs.com/setup/settings/servers/#server-config)) for the servers that will make the registrations.
3. **Server Cluster**: Servers in a cluster share all user location registrations. This is the best solution for scaling to thousands of registrations.

    Recommendation: You won't be able to route calls to users registered against any servers outside the cluster.

!!! tip "Ping Overhead"
    Due to design constraints that occur with multiple servers in an array, NAT Keep Alive Pings can be quite intensive. You could use *Disable UAC Ping* from the server page, upgrade to a cluster, or use a single registration server to solve this.

    We can help with more intricate measures on a case-by-case basis.

## APIBAN Integration

APIBAN integration with ConnexCS is a third-party system provided by [apiban.org](https://www.apiban.org/).

It automatically blocks malicious traffic to your servers. 

APIBAN proactively prevents unwanted SIP traffic by identifying and blocking IP addresses of known bad actors before they can target your system.

These bad actors are identified through globally deployed honeypots and curated by APIBAN to ensure comprehensive protection.

[server-update]: /setup/img/server-update.png "Update Server" style="border: 2px solid #4472C4; border-radius: 8px;"
[server-cert1]: /setup/img/server-cert1.png "Server Certificates" style="border: 2px solid #4472C4; border-radius: 8px;"
[server-6]: /setup/img/reactivateserver.png "Reactivate Server" style="border: 2px solid #4472C4; border-radius: 8px;"
