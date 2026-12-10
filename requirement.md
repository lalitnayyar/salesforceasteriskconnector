# Salesforce Open CTI – Asterisk Connector
## Detailed Requirements & Case Studies

---

## 1. Overview

This document defines the full requirements for integrating Asterisk (FreePBX / Asterisk PBX) with Salesforce Service Cloud via the **Salesforce Open CTI** framework. The connector enables agents to handle inbound and outbound voice calls directly within the Salesforce Lightning or Classic interface without a separate softphone application.

---

## 2. Architecture Overview

```
Agent Browser (Salesforce)
        │
        │  Open CTI JS API
        ▼
CTI Adapter (Browser-side JS)
        │
        │  WebSocket / REST
        ▼
CTI Middleware Server (Node.js / Java)
        │
        │  AMI (Asterisk Manager Interface) or ARI (Asterisk REST Interface)
        ▼
Asterisk PBX
        │
        │  SIP / RTP
        ▼
PSTN / SIP Trunk / Softphone
```

**Components:**

| Component | Technology | Responsibility |
|---|---|---|
| Salesforce Open CTI | JavaScript API | In-browser softphone toolbar, screen pop, call controls |
| CTI Adapter | HTML/JS loaded via Call Center Definition | Bridge between Salesforce and Middleware |
| CTI Middleware | Node.js (recommended) | AMI/ARI communication, session management, event translation |
| Asterisk PBX | Asterisk 16+ / FreePBX | Call routing, queues, IVR, conferencing |
| AMI | Asterisk Manager Interface | Real-time event stream and action commands |
| ARI | Asterisk REST Interface | Programmatic call control (transfer, hold, mute) |

---

## 3. Functional Requirements

### 3.1 Core Telephony Controls

| ID | Requirement | Priority |
|---|---|---|
| CTI-001 | Make outbound call from Salesforce record (click-to-dial) | Must |
| CTI-002 | Accept / reject inbound call within Salesforce toolbar | Must |
| CTI-003 | End active call | Must |
| CTI-004 | Hold / Resume call | Must |
| CTI-005 | Mute / Unmute microphone | Must |
| CTI-006 | Blind transfer to extension, queue, or external number | Must |
| CTI-007 | Attended (warm) transfer | Must |
| CTI-008 | Conference call (3-way) | Should |
| CTI-009 | Record call on-demand | Should |
| CTI-010 | DTMF digit sending (IVR navigation) | Must |
| CTI-011 | Retrieve call recordings linked to Salesforce activity | Could |

### 3.2 Agent State Management

Agents must be able to set their availability state from within Salesforce. All state changes must be reflected in both Salesforce and Asterisk simultaneously.

| State | Description | Asterisk Queue Mapping | Salesforce Presence Status |
|---|---|---|---|
| **Available** | Ready to receive inbound calls | QueueMember PAUSE=no | Online / Available |
| **On Call** | Currently in an active call | Automatic (call in progress) | Busy / On Call |
| **ACW (After Call Work)** | Post-call wrap-up, temporarily unavailable | QueueMember PAUSE=yes, reason=ACW | Wrap-Up |
| **On Break** | Scheduled break | QueueMember PAUSE=yes, reason=Break | Break |
| **Lunch** | Meal break | QueueMember PAUSE=yes, reason=Lunch | Lunch |
| **Training** | In training session | QueueMember PAUSE=yes, reason=Training | Training |
| **Meeting** | In a meeting | QueueMember PAUSE=yes, reason=Meeting | Meeting |
| **Outbound Work** | Dedicated outbound calling | QueueMember PAUSE=yes, reason=Outbound | Outbound |
| **Unavailable** | Temporarily unavailable (generic) | QueueMember PAUSE=yes, reason=Unavailable | Unavailable |
| **Logged Out** | Agent signed out of CTI | QueueMember REMOVEMEMBER | Offline |

**Requirements:**

| ID | Requirement | Priority |
|---|---|---|
| AGT-001 | Agent can change state from Salesforce Open CTI toolbar | Must |
| AGT-002 | State change propagates to Asterisk queue within 2 seconds | Must |
| AGT-003 | Asterisk queue events update Salesforce presence in real time | Must |
| AGT-004 | ACW state automatically applied for configurable duration after call ends | Must |
| AGT-005 | Supervisor can force-change agent state via Salesforce Omni-Channel | Should |
| AGT-006 | Agent state history logged to Salesforce custom object `CTI_Agent_State__c` | Should |
| AGT-007 | Automatic logout when Salesforce session expires | Must |
| AGT-008 | Reconnect and restore previous state on page refresh | Should |

### 3.3 Screen Pop & CRM Integration

| ID | Requirement | Priority |
|---|---|---|
| SCR-001 | Inbound call triggers screen pop to matching Contact/Account/Lead by ANI (caller ID) | Must |
| SCR-002 | Multiple match: show search results page | Must |
| SCR-003 | No match: open new Lead/Case creation form pre-populated with caller number | Must |
| SCR-004 | Screen pop for outbound call on click-to-dial | Must |
| SCR-005 | IVR-collected data (account number, case number) appended to screen pop | Should |
| SCR-006 | Pop to open existing Case if call is a callback on an existing open case | Should |

### 3.4 Call Logging

| ID | Requirement | Priority |
|---|---|---|
| LOG-001 | Activity / Task record auto-created on call answer | Must |
| LOG-002 | Call duration, direction (inbound/outbound), ANI, DNIS logged | Must |
| LOG-003 | Queue name and IVR path logged | Should |
| LOG-004 | Agent notes field available during call, saved to activity on wrap-up | Must |
| LOG-005 | Call disposition / outcome set during ACW, saved to activity | Must |
| LOG-006 | Recording URL linked to activity | Should |
| LOG-007 | Activity linked to Contact, Account, Case, Opportunity | Must |

---

## 4. Non-Functional Requirements

| ID | Requirement | Target |
|---|---|---|
| NFR-001 | Call control latency (button click → Asterisk action) | < 500 ms |
| NFR-002 | Screen pop latency after call answer | < 2 s |
| NFR-003 | WebSocket reconnection on network drop | Automatic, < 10 s |
| NFR-004 | Concurrent agents supported per middleware instance | ≥ 200 |
| NFR-005 | Availability (middleware service) | 99.9% uptime |
| NFR-006 | All communication encrypted (TLS/WSS) | Mandatory |
| NFR-007 | No Salesforce credentials stored in middleware | Mandatory |
| NFR-008 | Audit log of all CTI actions | Must |
| NFR-009 | Compatible with Salesforce Lightning Experience | Must |
| NFR-010 | Compatible with Salesforce Classic (optional) | Could |

---

## 5. Case Studies

---

### Case Study 1: Inbound Customer Service Call – Identified Caller

**Scenario:** A known customer calls the support line. The agent receives the call in Salesforce, sees the customer record, logs the call, and resolves the issue.

**Actors:** Customer, Agent (Service Cloud), Asterisk PBX, CTI Adapter

**Preconditions:**
- Agent is logged in to Salesforce and CTI toolbar, state = **Available**
- Customer's phone number exists on a Contact record in Salesforce
- Asterisk queue `support_queue` is active

**Flow:**

```
1. Customer dials +1-800-XXX-XXXX (DNIS)
2. Asterisk IVR plays welcome message, routes call to support_queue
3. Asterisk selects available agent; sends AMI event: Dial / AgentCalled
4. CTI Middleware receives AMI event, translates to Open CTI event
5. Salesforce toolbar rings; agent sees incoming call notification:
      Caller: John Smith (+1-555-123-4567)
      Queue:  Support
6. Agent clicks Accept
7. CTI Middleware sends AMI Action: Answer
8. Agent state changes: Available → On Call
9. Screen pop: Salesforce opens John Smith's Contact record
10. Agent assists customer
11. During call: agent creates/updates a Case linked to Contact
12. Agent clicks End Call
13. CTI Middleware sends AMI Action: Hangup
14. Agent state: On Call → ACW (auto, 60 s timer shown in toolbar)
15. Agent enters call notes and selects disposition: "Resolved"
16. Agent clicks End Wrap-Up (or timer expires)
17. Activity saved; agent state: ACW → Available
```

**Expected Outcomes:**
- Activity record created with duration, ANI, DNIS, disposition, notes
- Activity linked to Contact and Case
- Agent returns to Available automatically after ACW

**Edge Cases:**
- Customer hangs up before answer → missed call activity logged; agent returns to Available
- Two calls arrive simultaneously → queued; second call waits

---

### Case Study 2: Inbound Call – Unknown Caller (New Lead)

**Scenario:** An unknown number calls sales. The agent handles the call and creates a new Lead.

**Flow:**

```
1. Unknown number +1-555-999-0001 calls sales line
2. Asterisk routes to sales_queue
3. CTI Middleware finds no Salesforce match for ANI
4. Toolbar shows: Incoming Call – Unknown (+1-555-999-0001), Queue: Sales
5. Agent accepts
6. Screen pop: New Lead form pre-populated:
      Phone: +1-555-999-0001
      Lead Source: Inbound Phone
7. Agent captures name, company, interest during call
8. Agent saves Lead record
9. Call ends → ACW → agent enters disposition: "Qualified Lead"
10. Activity linked to new Lead record
```

**Expected Outcomes:**
- New Lead created with correct phone and source
- Activity record linked to Lead

---

### Case Study 3: Inbound Call – IVR Data Passed to Screen Pop

**Scenario:** Customer presses their account number into the IVR. The connector passes that data to Salesforce for a precise screen pop.

**Preconditions:**
- Asterisk IVR collects account number via DTMF and sets channel variable `SF_ACCOUNT_ID`
- CTI Middleware reads channel variables from ARI on call arrival

**Flow:**

```
1. Customer calls, navigates IVR, enters account number: 001XXXXXXXXXXXX
2. Asterisk sets CHANNEL(SF_ACCOUNT_ID) = 001XXXXXXXXXXXX
3. Call routed to agent queue
4. CTI Middleware reads channel variable via ARI GET /channels/{id}/variable
5. AMI AgentCalled event enriched with { sf_account_id: "001XXXXXXXXXXXX" }
6. Open CTI screen pop directed to Account record 001XXXXXXXXXXXX
7. Agent sees Account page immediately on answer
```

**Expected Outcomes:**
- Exact Account record opens without search delay
- IVR path stored in activity

---

### Case Study 4: Outbound Click-to-Dial from Contact Record

**Scenario:** An agent initiates an outbound call by clicking a phone number on a Contact record.

**Flow:**

```
1. Agent views Contact record: Jane Doe, +1-555-234-5678
2. Agent clicks phone number (Open CTI click-to-dial intercept)
3. CTI Adapter calls sforce.opencti.clickToDial()
4. Toolbar shows dialing state; agent state: Available → On Call
5. CTI Middleware sends AMI Action: Originate
      Channel: SIP/jane_doe_trunk/+15552345678
      Context: outbound
      CallerID: "Support <+18005550000>"
6. Asterisk originates call; agent's softphone/extension rings first
7. Agent picks up → Asterisk bridges to destination
8. Outbound call connected
9. Agent completes call, clicks End
10. ACW starts (30 s default for outbound)
11. Agent sets disposition: "Left Voicemail"
12. Activity saved: direction=Outbound, ANI=agent_ext, DNIS=+15552345678
```

**Expected Outcomes:**
- Outbound activity logged and linked to Contact
- Agent billed wrap-up time

---

### Case Study 5: Outbound Call – Preview Dialer Campaign

**Scenario:** Agent works through a call campaign list; each record is presented, agent reviews, then dials.

**Preconditions:**
- Salesforce Campaign with campaign members (Leads/Contacts)
- CTI campaign component loaded on agent screen

**Flow:**

```
1. Supervisor assigns campaign to agent via Salesforce Campaign
2. Agent opens Campaign Call List view, clicks "Start Campaign"
3. First record is presented: Lead – Alice Wong, +1-555-321-9876
4. Agent reviews Lead information (30 s preview)
5. Agent clicks "Dial Now"
6. CTI Adapter triggers click-to-dial for Alice's number
7. Asterisk originates outbound call (same as Case Study 4, steps 5-7)
8. On answer: agent speaks with Alice
9. Call ends → ACW → agent logs disposition: "Interested – Send Proposal"
10. Activity saved; next campaign record automatically presented
```

---

### Case Study 6: Blind Transfer to Another Queue

**Scenario:** Agent determines the call requires a specialist and blind transfers.

**Flow:**

```
1. Agent on active call (On Call state)
2. Agent opens Transfer panel in toolbar
3. Agent types queue name: "billing_queue" or selects from dropdown
4. Agent clicks "Transfer"
5. CTI Middleware sends AMI Action: Redirect
      Channel: current channel
      Exten: billing_queue entry extension
      Context: transfer-context
6. Call transferred; agent's leg drops immediately
7. Agent state: On Call → ACW
8. Activity note: "Transferred to Billing Queue"
9. Receiving agent in billing_queue receives call with original ANI intact
```

---

### Case Study 7: Attended (Warm) Transfer

**Scenario:** Agent consults with a specialist before transferring the customer.

**Flow:**

```
1. Agent on active call with customer
2. Agent clicks "Consult Transfer"; enters specialist extension: 2045
3. CTI Middleware: Asterisk places customer on hold, originates call to ext 2045
4. Agent consult with specialist (customer hears hold music)
5. Agent clicks "Complete Transfer"
6. CTI Middleware: Asterisk bridges customer ↔ specialist; agent drops
7. Agent state: On Call → ACW
8. Both call legs logged: original + transfer leg
```

---

### Case Study 8: Agent State Transitions – Full Session

**Scenario:** Full agent shift, covering all state changes.

```
08:00  Agent logs in to Salesforce CTI → state: Available
08:05  Inbound call received             → state: On Call
08:12  Call ends                         → state: ACW (60 s)
08:13  Wrap-up complete                  → state: Available
09:30  Agent clicks "Break"              → state: On Break
         (Asterisk: QueueMember PAUSE reason=Break)
09:45  Agent clicks "Available"          → state: Available
12:00  Agent clicks "Lunch"              → state: Lunch
12:30  Agent returns, clicks "Available" → state: Available
14:00  Outbound call initiated           → state: On Call
14:08  Call ends                         → state: ACW (30 s)
14:08  Disposition entered               → state: Available
15:00  Supervisor forces state to Meeting via Omni-Channel Supervisor
         → state: Meeting
         (Asterisk: QueueMember PAUSE reason=Meeting)
16:00  Supervisor releases; agent Available
17:00  Agent clicks "Log Out"            → state: Logged Out
         (Asterisk: QueueMember REMOVEMEMBER)
```

**Expected Outcomes:**
- `CTI_Agent_State__c` records every transition with timestamp, reason, and duration
- Asterisk queue membership accurately mirrors Salesforce state at all times
- Payroll/WFM report derivable from state history

---

### Case Study 9: Network Disconnection & Reconnect

**Scenario:** Agent loses network connectivity mid-call.

**Flow:**

```
1. Agent on active call; network drops
2. WebSocket between CTI Adapter and Middleware disconnects
3. Middleware detects disconnect; marks agent channel as "uncertain"
4. After 10 s: Middleware auto-reconnect attempt (exponential backoff)
5. Network restored; WebSocket reconnects
6. Middleware queries Asterisk ARI for current channel state
7. If call still active: toolbar restored to On Call state
8. If call ended during disconnect: ACW triggered; call logged
9. Agent resumes normal operation
```

---

### Case Study 10: Supervisor Silent Monitor & Barge-In

**Scenario:** Supervisor monitors an agent call for quality assurance.

**Flow:**

```
1. Supervisor opens Supervisor Dashboard in Salesforce
2. Supervisor selects Agent: "John Agent" (state: On Call)
3. Supervisor clicks "Monitor"
4. CTI Middleware: AMI Action ChanSpy on agent channel (spy mode)
5. Supervisor hears live call; agent and customer unaware
6. Supervisor decides to intervene; clicks "Barge In"
7. CTI Middleware: AMI Action ChanSpy switches to whisper/barge mode
8. All three parties now in conversation
9. Supervisor logs monitor session on agent's activity record
```

---

## 6. Data Model – Custom Objects

### 6.1 `CTI_Agent_State__c`

| Field | Type | Description |
|---|---|---|
| Agent__c | Lookup(User) | Salesforce agent user |
| State__c | Picklist | Available, On Call, ACW, Break, Lunch, Training, Meeting, Outbound, Unavailable, Logged Out |
| Reason__c | Text | Optional reason text |
| Start_Time__c | DateTime | When state began |
| End_Time__c | DateTime | When state ended |
| Duration_Seconds__c | Number | Calculated duration |
| Channel_ID__c | Text | Asterisk channel identifier |

### 6.2 `CTI_Call_Log__c` (supplementary to Activity)

| Field | Type | Description |
|---|---|---|
| Activity__c | Lookup(Task) | Linked Salesforce Task |
| ANI__c | Phone | Caller number |
| DNIS__c | Phone | Dialed number |
| Queue__c | Text | Asterisk queue name |
| Direction__c | Picklist | Inbound / Outbound |
| Transfer_To__c | Text | Transfer target (if any) |
| Recording_URL__c | URL | Link to recording file |
| IVR_Path__c | LongText | Collected IVR data |
| Asterisk_Channel_ID__c | Text | Unique Asterisk channel ID |
| Disposition__c | Picklist | Resolved, Transferred, Voicemail, No Answer, etc. |

---

## 7. Salesforce Configuration Requirements

| Item | Detail |
|---|---|
| Call Center Definition XML | Define CTI Adapter URL, softphone height/width |
| Open CTI API Version | v50.0+ |
| Softphone Layout | Configure fields shown during call: ANI, Queue, IVR data |
| Omni-Channel | Enable Omni Supervisor for agent state override |
| Connected App | OAuth 2.0 for middleware Salesforce API access |
| Permission Sets | Grant agents CTI toolbar access; supervisors monitoring access |
| Custom Metadata | Store queue-to-skill mappings, ACW durations, state mappings |

---

## 8. Asterisk Configuration Requirements

| Item | Detail |
|---|---|
| AMI User | Dedicated AMI user with read/write permissions for all events |
| ARI Application | Register ARI Stasis app for channel control |
| Queue Configuration | `queues.conf`: define all support/sales queues |
| Dial Plan | `extensions.conf`: outbound routing, transfer contexts, IVR |
| Channel Variables | Set `SF_*` variables at IVR for screen pop enrichment |
| Recording | `app_mixmonitor` or `app_record`; store to accessible path/URL |
| Agent Devices | Each agent assigned a SIP extension or WebRTC endpoint |

---

## 9. Open Issues & Decisions Required

| ID | Topic | Options | Owner |
|---|---|---|---|
| OI-001 | WebRTC softphone vs. desk phone | WebRTC (browser) / SIP desk phone / both | Architect |
| OI-002 | ACW timeout: auto-return or manual | Auto (configurable) / Manual only | Product |
| OI-003 | Recording storage | Local Asterisk server / S3 / SFTP | Infra |
| OI-004 | Middleware hosting | On-prem / cloud VM / containerized | Infra |
| OI-005 | Fallback when middleware unreachable | Show error / disable CTI / fallback softphone | Architect |

---

## 10. Glossary

| Term | Definition |
|---|---|
| ACW | After Call Work — post-call wrap-up period |
| AMI | Asterisk Manager Interface — TCP socket API for event streaming and actions |
| ANI | Automatic Number Identification — the caller's phone number |
| ARI | Asterisk REST Interface — HTTP/WebSocket API for programmatic call control |
| CTI | Computer Telephony Integration |
| DNIS | Dialed Number Identification Service — the number the customer dialed |
| IVR | Interactive Voice Response — automated phone menu system |
| Open CTI | Salesforce's browser-based CTI API (no desktop adapter required) |
| Screen Pop | Automatic opening of a CRM record when a call is received |
| Softphone | Software-based telephone running in the browser or desktop app |
| WFM | Workforce Management |
