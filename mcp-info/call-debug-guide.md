# Resource: Call Debug Playbook

Follow the steps in order, Step 1, Step 2, Step 3, and so on. Steps 7 to 10 are conditional: do the one that matches the problem you found in Step 6.

When no predefined tool fits a step, use the **fallback tools** in Step 13: `search`, `getDetail`, `apiGet`, `searchDocumentation`, `getDocumentation`.

All dates are UTC.

## Steps at a glance

| Step | What you do | Tool |
|---|---|---|
| 1 | Get the input | ask the user |
| 2 | Find the call (all attempts) | `searchCallLogs` |
| 3 | Check whether it connected | `searchCdr` |
| 4 | Investigate the call | `investigateCall` |
| 5 | Read the SIP trace | `getSipTrace` |
| 6 | Decide the type of problem | (your decision) |
| 7 | If it did not connect | `getCustomerBalance`, rate card tools |
| 8 | If it dropped early | `getSipTrace`, `getCallQuality` |
| 9 | If the audio was bad | `getCallQuality`, `listRtpServers`, `getTranscription` |
| 10 | If an AI Agent handled it | `getAiAgentLogs` |
| 11 | Check the customer | `searchCustomers`, `getCustomerCallStatistics` |
| 12 | Check if it is a pattern | `getCallAnalytics`, `getCustomerDestinationStatistics` |
| 13 | Look up the fix | `searchDocumentation`, `getDocumentation`, `search`, `getDetail`, `apiGet` |
| 14 | Write the answer | (no tool) |

---

## Step 1. Get the input

You need one of these:

- A **Call-ID**. Best case.
- A **number** (CLI or destination) and a **date**.
- A **customer** (name, SIP user, IP or ID) and a date.

If the user gave only a symptom such as "calls fail" or "bad audio", ask for one of the above. Do not guess.

## Step 2. Find the call (all attempts)

Tool: `searchCallLogs`

- Input: `search` = the Call-ID, number or IP.
- Read: every attempt, with its `callid` and `callidb`.
- Keep the `callid` and `callidb`. Every later step needs them.
- Not found: the trace may be older than 7 days, or the ID or date is wrong. Ask the user to confirm, then go on to Step 3 anyway.
- If the logs are swamped by failures (for example many auth errors), the call you want may be hidden. Step 3 finds it.

## Step 3. Check whether the call connected

Tool: `searchCdr`

- Input: `start_date` (UTC), and `cli` or `dst` or `customer_id`. Add `end_date` to widen the range by a day on each side if needed.
- Read: whether the call is in the CDR. The CDR holds only connected calls (200 OK).
- Compare with Step 2:
  - In the logs only: the call never connected.
  - In the CDR: the call connected, so the problem is an early hang-up or quality.
  - In neither: wrong number or date, or the customer is not reaching the platform.
- Pick one clear example and note its `callid`. If you have only a customer, run `searchCustomers` first to get the `customer_id`.
- This step is required in every investigation.

## Step 4. Investigate the call

Tool: `investigateCall`

- Input: `callid`, and `callidb` if you have it.
- Read: the call type (Class 4 or Class 5), the issues it lists, the disconnect reason, and which side released the call.

## Step 5. Read the SIP trace

Tool: `getSipTrace`

- Input: `callid` (and `callidb`).
- Read:
  - The final response code, and which hop sent it.
  - Authentication: a 401 or 407 followed by a retry is normal; repeated failures are not.
  - Timing: INVITE, 100 Trying, 180 Ringing, 200 OK.
  - Codecs in the SDP, and whether both sides overlap.
  - Private IPs in the SDP or Contact headers (a NAT problem).
  - Who sent the BYE, and how long after the 200 OK.
- Traces can be lossy (UDP). A missing packet is not proof on its own.

## Step 6. Decide the type of problem

From Steps 2 to 5, choose one:

| What you found | Go to |
|---|---|
| The call never connected (4XX, 5XX, 6XX, no answer) | Step 7 |
| It connected, then dropped early or at an odd time | Step 8 |
| It connected, but the audio was bad | Step 9 |
| An AI Agent handled the call | Step 10 (and also Step 8 or 9 if it dropped or sounded bad) |
| More than one of the above | Do each matching step, then continue |
| Nothing clearly wrong | Go to Step 11 |

## Step 7. If the call did not connect

Match the final code from Step 5:

| Final code or sign | Likely cause | What to do |
|---|---|---|
| 401 or 407, repeated | Authentication failing | Check customer auth settings (use Step 13) |
| 403 | Rejected or blocked | `getCustomerBalance`, then check the IP allow-list (Step 13) |
| 404 | Number or route not found | Rate card check, below |
| 480 | Temporarily unavailable | If the SIP user is registered, send the Call-ID and time to support |
| 486 | Busy | Far end busy. Not a platform fault. |
| 5XX | Platform or carrier error | Go on to Step 12 to see if it is system-wide |
| 6XX | Global failure from the far end | Not a platform fault |
| Rejected for credit | Balance | `getCustomerBalance` |
| No response at all | Network, firewall or NAT | Compare the Via, Contact and SDP IPs in the trace |

**Rate card check** (when only some destinations fail):
1. `getCustomerRateCards` with `customerId`.
2. `getRateCardDetails` with `rateCardId`. Note the `activeRev`.
3. `getRateCardRules` with `rateCardId` and `activeRev`. Look for a missing or wrong prefix.

Remember: there is no failover on 3XX (rewritten to 503), 404, 480, 486 and 6XX. Calls that fail with these are not retried on another carrier, by design.

## Step 8. If the call dropped early

1. In the trace from Step 5, find the time between the 200 OK and the BYE, and who sent the BYE.
2. Match the time:

| Dropped after | Cause | Recommendation |
|---|---|---|
| About 5 seconds | Missing ACK | NAT or firewall on the customer side is blocking the ACK |
| 20 to 30 seconds | Missing SIP Ping reply | Enable or check SIP Ping (Customer, Routing). Check the endpoint answers OPTIONS and NAT keep-alive |
| About 5 minutes | Missing re-INVITE | Check session timer and re-INVITE handling on the endpoint |
| 30 to 60 seconds, silent | Media inactivity | Do Step 9 |
| About 1 hour | Max call duration (default 3600 minutes) | Check the route's Max Duration |
| BYE while ringing, or 183/200 after CANCEL | SIP race condition | Raise with the carrier |

3. Run `getCallQuality` with `callid`. If media stopped, the stats show it (if RTCP was on).

## Step 9. If the audio was bad

1. `getCallQuality` with `callid`. Read MOS, jitter, packet loss and round-trip time. Compare the two directions. No data means RTCP was not enabled on both ends: say so and continue.
2. Re-check the SDP from Step 5: do the codecs overlap? Are there private IPs (NAT)?
3. `listRtpServers` (and `getRtpServerGroups`). Which media zone was used? Is it far from the customer or the carrier?
4. If the complaint is about what was said, `getTranscription` with `callid` (only if transcription was on).
5. Recommend fixes in this order:
   1. Fix codec or NAT problems in the SDP (typical cause of one-way audio).
   2. Check firewalls. Media does not use the same server as SIP.
   3. Use a media zone nearer the customer or the carrier.
   4. Try a different media zone (Customer, Routing, Media, Media Proxy).
   5. Try media direct to find which side is at fault. Warning: direct media behind NAT makes it worse, and it exposes the carrier's identity.
   6. Enable RTCP on customer and carrier.
   7. Use an Echo Test or Circuit Test (MOS) to repeat the check.

## Step 10. If an AI Agent handled the call

1. `getAiAgentLogs` with `callid` and `date` (YYYY-MM-DD, UTC).
2. Read where the agent misunderstood, looped or failed.

## Step 11. Check the customer

1. `searchCustomers` with the name, SIP user, IP or ID. If several match, ask the user which one.
2. `getCustomerBalance`. A customer whose available balance (credit plus debit limit) is not positive cannot make calls.
3. `getCustomerCallStatistics` with `company_id`. Read attempts, ASR and ACD, and compare with the customer's normal.
4. Optional: `getLastTopup` if balance is the suspect.

## Step 12. Check whether it is one call or a pattern

1. `getCallAnalytics` with the same `cli` or `dst` (always pass one), the date range, and `customer_id` or `provider_id` if known. Without `cli` or `dst` it analyses only successful calls.
2. `getCustomerDestinationStatistics` with `customer_id` to see whether one destination or route is the problem.
3. Decide:

| Result | Conclusion |
|---|---|
| Only this call is bad | Isolated. Use the fix from Steps 7 to 10. |
| One customer is bad | Customer-specific (auth, channels, balance, equipment) |
| One carrier or destination is bad | Carrier or route problem. Look for False Answer Supervision (FAS) signs in the carrier Failover report. |
| Many customers and carriers are bad | System-wide. Hand over to the System Wide Debug mode. |

## Step 13. Look up the fix, and use the fallback tools

Use this step whenever a predefined tool does not give you what you need: customer authentication settings, a carrier's configuration, a SIP user's registration state, or the exact name of a setting.

**To explain a setting or find the official fix (documentation):**
1. `searchDocumentation` with a short query (for example `SIP ping timeout`, `media proxy`, `carrier failover`).
2. `getDocumentation` with the `path` of the best hit.
3. Quote the relevant part and name the page.

Useful paths: `guides/debugging`, `guides/tshoot-signal`, `guides/tshoot-media`, `guides/call-disconnection-reasons`, `guides/sip-traces`, `carrier/carrier-failover`, `logging`, `customer/routing`, `customer/auth`.

**To read platform data no specialised tool covers:**
1. `search` with a keyword (for example `customer auth`, `carrier`, `register`). It returns lines of method, path, operationId and summary. Filter with `method`, `pathPrefix` or `tag`.
2. `getDetail` with the `operationId` (no `execute`) to see its parameters.
3. `apiGet` with the `operationId`, `pathParams` and `query` as JSON. Use `fields` to shrink the response, and `resultLimit` and `offset` for long lists.
4. `getDetail` with `execute: true` makes a live call if `apiGet` is not enough.

Rules:
- Read-only. Never try to change anything.
- Do not guess operationIds. Find them with `search`.
- If `search` finds nothing, say so and rely on the documentation tools.

## Step 14. Write the answer

Follow "How to answer" in the Call Debug prompt: be brief, lead with the answer, and fit the size to the problem. There is no fixed template.

- Support the conclusion with evidence from tool results (Call-ID, SIP code, timestamp, key numbers).
- Cover the cause, the fix, and how to confirm it. Skip anything that found nothing.
- If you did not find the cause, say so and list the Call-ID and the facts to send to ConnexCS support.

---

## Checklist before you finish

The Call Debug prompt expects at least 20 tool calls, including `searchCdr`. A full run reaches that naturally. Check you have done:

- [ ] Step 2: `searchCallLogs`
- [ ] Step 3: `searchCdr`
- [ ] Step 4: `investigateCall`
- [ ] Step 5: `getSipTrace`
- [ ] The matching step from 7 to 10
- [ ] Step 11: `searchCustomers`, `getCustomerBalance`, `getCustomerCallStatistics`
- [ ] Step 12: `getCallAnalytics`, `getCustomerDestinationStatistics`
- [ ] Step 13: documentation for the fix
- [ ] More than one example call, to confirm the pattern

If a required tool (especially `searchCdr`) is not available, tell the user the tools were not loaded correctly and report it to ConnexCS. Do not guess.
