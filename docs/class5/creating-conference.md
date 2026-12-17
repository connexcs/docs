# Conference Calls

<details> <summary><strong>Document Metadata</strong></summary> <br>

<strong>Category</strong>: Class 5 Services / Conference Bridge Setup<br>
<strong>Audience</strong>: Administrators, Engineers, Support Team<br>
<strong>Difficulty</strong>: Intermediate<br>
<strong>Time Required</strong>: Approximately 30–60 minutes<br>
<strong>Prerequisites</strong>: Active ConnexCS account with Class 5 module access; familiarity with PBX configuration and multi-party audio bridging<br>
<strong>Related Topics</strong>: <a href="https://docs.connexcs.com/class5/apps/">Class 5 Apps & Workflow Builder</a>, <a href="https://docs.connexcs.com/class5/creating-ivr/">Class 5 IVR Setup</a><br>
<strong>Next Steps</strong>: Create a conference room (name, extension, PINs, quality, max members, flags), assign a PBX server, link child conferences to a parent conference if different groups need different settings, configure routing to allow external callers if needed, and test the bridge including keypad controls<br>

</details>

**Class 5 :material-menu-right: Conference**

For individual customers, navigate to **Management :material-menu-right: Customer :material-menu-right: [Customer Name] :material-menu-right: Class 5 :material-menu-right: Conference**

## Overview

A **Conference** lets several callers talk to each other on the same voice call. Callers dial the conference extension (and enter a PIN, if one is set) to join, and a moderator presides over the call.

With Conference, you can:

* **Create conference rooms** with their own extension, PINs, audio quality and member limit.
* **Control how callers join** using flags, for example joining muted, as a moderator, or ending the conference when a host leaves.
* **Link conferences together** using a parent conference, so different groups of callers can join the same conversation with different settings.
* **Let external callers join** by pointing a Customer DID to the conference extension.
* **Control audio during the call** using keypad options, such as mute and volume.

The conference list shows each conference's **Name**, **Extension**, **Active Participants** and **Customer**.

## Create a Conference Call

To create a Conference room, click **:material-plus:**.

***Field details:***

* **Name**: Enter a name for the conference call.
* **Customer**: Select the customer from the drop-down list. By default, the Conference is only available to users in this customer. However, routing can be set up to allow other customers to access it.
* **Parent Conference**: Select a main conference to link this conference to. Leave it empty to create a standalone (main) conference. See [**Parent and Child Conferences**](#parent-and-child-conferences) below.
* **Extension**: Enter the extension for the callers to call (essentially, the dial-in number).
* **PIN**: Callers are asked for this PIN when they dial the conference extension, and must enter it to join. Leave it blank to let anyone who dials the extension join without a PIN.
* **Moderator PIN**: Callers who enter this PIN instead of the regular PIN join as the moderator, who presides over the conference. Use a different value from the regular PIN, and share it only with the person running the call.
* **Quality**: Sets the amount of bandwidth available per caller in kilohertz (kHz).

    :material-menu-right: `Narrow Band`- 8 kHz (G711)

    :material-menu-right: `Wide Band`- 16 kHz

    :material-menu-right: `Ultra Wide Band`- 32 kHz

* **Max Members**: Limits the number of concurrent callers allowed in the conference.

    !!! note
        The preset of '0' Max Members allows an unlimited number of callers to join the conference.

* **Flags**: Select one or more flags to control how callers behave when they join this conference. See [**Conference Flags**](#conference-flags) below.
* **PBX Server**: Select the server that hosts the conference. **Distributed (Default)** lets the system choose the server.

Click **`Save`** and the new conference room is available for use.

<img src= "/class5/img/conference1.png" width= "400" style="border: 2px solid #4472C4; border-radius: 8px;">

!!! tip "Conference calls for external callers"
    Only customers internal to ConnexCS can use the standard Conference configuration.

    To allow external numbers to dial into the conference, set up a [**Customer DID**](https://docs.connexcs.com/customer/did/#configure-direct-inward-call) and set the **Destination** to "Internal" (set the internal destination as the extension number of the conference), and then select the available pre-configured conference.

## Parent and Child Conferences

You can link two conferences together. The **Parent Conference** is the main conference, and a **Child Conference** is linked to it. Callers in the parent and child conferences are connected and can talk to each other.

Each child conference has its own extension, PINs and flags. This lets you give different groups of people different settings while they still take part in the same conversation.

**When to Use?**

Use child conferences when different groups need different settings on the same call. For example:

* **Webinar or town hall**: Speakers join the parent conference, and the audience joins a child conference with the **Mute** flag, so only the speakers can be heard.
* **Moderated meeting**: Hosts join a child conference with the **Moderator** and **End Conference** flags, so the conference ends when the hosts leave.
* **Separate dial-in groups**: Each team or region joins its own child conference with its own PIN.

### Create a Child Conference

1. Go to **Management :material-menu-right: Customer :material-menu-right: [Customer Name] :material-menu-right: Class 5 :material-menu-right: Conference**.
2. Click **:material-plus:** to create a new conference, or click an existing conference to edit it.
3. Enter a **Name** and **Extension** for the child conference.
4. In **Parent Conference**, select the main conference to link it to.
5. Set a **PIN** and **Moderator PIN** if needed.
6. In **Flags**, select the flags for this group of callers.
7. Click **`Save`**.

<img src= "/class5/img/conference2.png" style="border: 2px solid #4472C4; border-radius: 8px;">

## Conference Flags

Flags control how callers behave when they join a conference. Select multiple flags from the **Flags** drop-down. Flags apply to everyone who joins through that conference, so you can give each child conference its own flags.

|Flag|Description|
|----|-----------|
|**Mute**|Callers join muted.|
|**Deaf**|Callers join unable to hear the conference.|
|**Mute Detect**|Sends an event when a muted caller speaks.|
|**Distribute DTMF**|Sends keypad (DTMF) digits to all other members, instead of using them as conference controls.|
|**Moderator**|Callers join as moderators.|
|**No MOH**|No music on hold plays when a caller is alone in the conference.|
|**End Conference**|The conference ends when this caller leaves.|
|**Min Two**|The conference starts only once at least two members have joined.|
|**Ghost**|Callers are not counted in the member count and are hidden from other members.|
|**Join Only**|Callers can join an existing conference but can't start one. If the conference isn't running, they're rejected.|
|**Positive Floor**|The caller takes the floor (becomes the active speaker) when they talk.|
|**Negative Floor**|Turns off **Positive Floor** for the caller.|
|**Video Bridge**|Bridges video directly to this caller when only two video participants are present.|
|**Join Video Floor**|The caller gets the video floor when they join.|
|**No Minimal Video**|Turns off video encoding minimisation, so this caller gets their own video encoding.|
|**Second Screen**|The caller receives video only, as a second screen. They don't send audio or appear on the video canvas, and are joined muted and deaf.|
|**Talk Data Events**|Sends detailed talking data events for this caller.|
|**Waste Bandwidth**|Keeps encoding video for the caller even when it isn't needed.|

!!! info "Learn more"
    Conference flags are based on FreeSWITCH member flags. For more details, see [FreeSWITCH Conferencing](https://developer.signalwire.com/freeswitch/applications/conferencing/#conference-flags).

## Conference Call Keypad Options

Callers can use the keypad to control the audio on the conference call.

|Key|Result|Description|
|-------|------|------|
|0|Mute|Mute your microphone. The other callers can't hear you.|
|1|Vol talk -|Decrease the volume (sensitivity) of your microphone by 1 unit.|
|2|Vol talk reset|Reset the volume (sensitivity) of your microphone to the default value.|
|3|Vol talk +|Increase the volume (sensitivity) of your microphone by 1 unit. The other callers hear you louder.|
|4|Vol listen +|Increase the volume of the speakers by 1 unit. You hear other callers louder.|
|5|Vol listen reset|Reset the volume of the speakers to the default value.|
|6|Vol listen -|Decrease the volume of the speakers by 1 unit.|
|7|Energy +|Increase the minimum energy threshold by 1 unit (Only when you speak, the background noise above this threshold bridges into the conference).|
|8|Energy reset|Reset the minimum energy threshold to the default value.|
|9|Energy -|Decrease the minimum energy threshold by 1 unit.|
|\*|Deaf/mute|Mute your speakers and the microphone in one action.|
|#|Hang up|Disconnect the call and leave the conference.|

!!! note
    If a conference uses the **Distribute DTMF** flag, keypad digits are sent to the other members instead, and these keypad options don't work.