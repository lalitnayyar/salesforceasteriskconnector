# Salesforce Open CTI + Asterisk Connector

<p align="center">
  <img src="https://img.shields.io/badge/Salesforce-Open%20CTI-00A1E0?style=for-the-badge&logo=salesforce&logoColor=white"/>
  <img src="https://img.shields.io/badge/Asterisk-PBX-F47C00?style=for-the-badge&logo=asterisk&logoColor=white"/>
  <img src="https://img.shields.io/badge/Node.js-Middleware-339933?style=for-the-badge&logo=node.js&logoColor=white"/>
  <img src="https://img.shields.io/badge/WebSocket-Real--Time-010101?style=for-the-badge"/>
  <img src="https://img.shields.io/github/license/lalitnayyar/salesforceasteriskconnector?style=for-the-badge"/>
  <img src="https://img.shields.io/github/actions/workflow/status/lalitnayyar/salesforceasteriskconnector/ci.yml?style=for-the-badge&label=CI"/>
</p>

<p align="center">
  <strong>Enterprise-grade, open-source telephony integration between Asterisk PBX and Salesforce Service Cloud — no expensive proprietary CTI licenses required.</strong>
</p>

---

## ✨ Why This Connector?

| Traditional CTI | This Connector |
|---|---|
| Expensive per-seat licensing | **Free & open source** |
| Vendor lock-in | **Works with any Asterisk deployment** |
| Desktop softphone install required | **100% browser-based (Open CTI)** |
| Limited customisation | **Fully extensible middleware** |
| Months to deploy | **Days to production** |

---

## 🚀 Key Features

### 📞 Complete Call Control
- **Click-to-dial** directly from any Salesforce record
- **Inbound call acceptance** with one-click answer/reject
- **Hold / Resume / Mute** without leaving Salesforce
- **Blind & Attended (warm) transfer** to queues or extensions
- **3-way conferencing** for complex escalations
- **On-demand call recording** linked to Salesforce activities

### 🧠 Intelligent Screen Pop
- Instant pop to **Contact / Account / Lead** matched by caller ID
- **IVR data passthrough** — account numbers, case IDs collected before agent answer
- New record creation for **unknown callers** (pre-filled Lead form)
- Callback detection: automatically opens the **existing open Case**

### 👤 Full Agent State Management
All 10 agent states — synced in real time between Salesforce and Asterisk queues:

| State | Icon | Asterisk Action |
|---|---|---|
| Available | 🟢 | Queue member active |
| On Call | 🔵 | Call in progress |
| After Call Work (ACW) | 🟡 | Queue paused (auto) |
| Break | ⏸️ | Queue paused |
| Lunch | 🍽️ | Queue paused |
| Training | 📚 | Queue paused |
| Meeting | 📅 | Queue paused |
| Outbound Work | 📤 | Queue paused |
| Unavailable | 🔴 | Queue paused |
| Logged Out | ⚫ | Removed from queue |

### 📋 Automatic Call Logging
- **Activity / Task** auto-created on every call (inbound & outbound)
- Captures: duration, ANI, DNIS, queue, IVR path, disposition, notes
- **Recording URL** attached to activity
- Linked to Contact, Account, Case, and Opportunity

### 🔍 Supervisor Tools
- **Silent monitoring** — listen live without agent/customer awareness
- **Barge-in** — join active calls for real-time coaching
- **Force agent state** via Omni-Channel Supervisor
- Full **agent state history** for WFM and payroll reporting

---

## 🏗️ Architecture

```
┌─────────────────────────────────────┐
│   Salesforce Service Cloud          │
│   ┌─────────────────────────────┐   │
│   │  Open CTI Toolbar (JS)      │   │
│   │  softphone.html / adapter   │   │
│   └────────────┬────────────────┘   │
└────────────────│────────────────────┘
                 │ WSS (WebSocket Secure)
┌────────────────▼────────────────────┐
│   CTI Middleware  (Node.js)         │
│   • Session & state manager         │
│   • Event translator                │
│   • Salesforce REST API client      │
└────────────────┬────────────────────┘
          AMI   │   ARI
┌────────────────▼────────────────────┐
│   Asterisk PBX                      │
│   • Queues, IVR, Dial plan          │
│   • SIP / WebRTC endpoints          │
│   • Call recording (MixMonitor)     │
└─────────────────────────────────────┘
```

---

## 📦 Repository Structure

```
salesforceasteriskconnector/
├── .github/
│   └── workflows/
│       ├── ci.yml              # Lint, test, build on every push/PR
│       └── cd.yml              # Deploy middleware on merge to main
├── middleware/                 # Node.js CTI Middleware server
│   ├── src/
│   │   ├── ami/                # Asterisk Manager Interface client
│   │   ├── ari/                # Asterisk REST Interface client
│   │   ├── salesforce/         # Salesforce REST/Open CTI bridge
│   │   ├── state/              # Agent state machine
│   │   └── server.js           # WebSocket + HTTP entry point
│   ├── tests/
│   └── package.json
├── cti-adapter/                # Browser-side Open CTI HTML/JS adapter
│   ├── softphone.html
│   ├── adapter.js
│   └── styles.css
├── asterisk-config/            # Sample Asterisk configuration files
│   ├── extensions.conf
│   ├── queues.conf
│   ├── sip.conf
│   └── manager.conf
├── salesforce/                 # Salesforce metadata (DX format)
│   ├── force-app/
│   │   └── main/default/
│   │       ├── callCenters/
│   │       ├── objects/        # CTI_Agent_State__c, CTI_Call_Log__c
│   │       └── layouts/
│   └── sfdx-project.json
├── docs/
│   ├── deployment-guide.md
│   ├── asterisk-setup.md
│   └── salesforce-setup.md
├── requirement.md              # Full requirements & case studies
└── README.md
```

---

## ⚡ Quick Start

### Prerequisites
- Asterisk 16+ (or FreePBX)
- Node.js 18+
- Salesforce org with Service Cloud license
- Salesforce CLI (`sf`)

### 1. Clone the repository
```bash
git clone https://github.com/lalitnayyar/salesforceasteriskconnector.git
cd salesforceasteriskconnector
```

### 2. Configure the middleware
```bash
cd middleware
cp .env.example .env
# Edit .env with your Asterisk AMI credentials and Salesforce Connected App details
npm install
npm start
```

### 3. Deploy Salesforce metadata
```bash
cd salesforce
sf org login web -a myorg
sf project deploy start --target-org myorg
```

### 4. Configure Asterisk
```bash
# Copy sample configs
cp asterisk-config/manager.conf /etc/asterisk/manager.conf
cp asterisk-config/queues.conf /etc/asterisk/queues.conf
# Reload Asterisk
asterisk -rx "core reload"
```

### 5. Register Call Center in Salesforce
- Go to **Setup → Call Centers → Import**
- Upload `salesforce/call-center-definition.xml`
- Add agents to the Call Center

---

## 📚 Case Studies

| # | Scenario | Docs |
|---|---|---|
| 1 | Inbound – Identified Caller + Screen Pop | [requirement.md](./requirement.md#case-study-1) |
| 2 | Inbound – Unknown Caller → New Lead | [requirement.md](./requirement.md#case-study-2) |
| 3 | Inbound – IVR Data Passed to Screen Pop | [requirement.md](./requirement.md#case-study-3) |
| 4 | Outbound Click-to-Dial | [requirement.md](./requirement.md#case-study-4) |
| 5 | Outbound Preview Dialer Campaign | [requirement.md](./requirement.md#case-study-5) |
| 6 | Blind Transfer to Queue | [requirement.md](./requirement.md#case-study-6) |
| 7 | Attended (Warm) Transfer | [requirement.md](./requirement.md#case-study-7) |
| 8 | Full Agent Shift – All State Transitions | [requirement.md](./requirement.md#case-study-8) |
| 9 | Network Disconnection & Auto-Reconnect | [requirement.md](./requirement.md#case-study-9) |
| 10 | Supervisor Silent Monitor & Barge-In | [requirement.md](./requirement.md#case-study-10) |

---

## 🔒 Security

- All browser↔middleware communication over **WSS (TLS)**
- Salesforce API access via **OAuth 2.0 Connected App** (no stored passwords)
- AMI credentials stored in environment variables, never in source code
- Audit log of every CTI action retained in Salesforce

---

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](./CONTRIBUTING.md) and open a pull request against `main`.

1. Fork the repo
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Commit with conventional commits: `git commit -m "feat: add attended transfer"`
4. Push and open a PR — CI runs automatically

---

## 📄 License

[MIT](./LICENSE) © 2024 Lalit Nayyar

---

## 🌐 Links

- 📖 [Full Requirements & Case Studies](./requirement.md)
- 🏗️ [Deployment Guide](./docs/deployment-guide.md)
- ☎️ [Asterisk Setup Guide](./docs/asterisk-setup.md)
- ☁️ [Salesforce Setup Guide](./docs/salesforce-setup.md)
- 🐛 [Report a Bug](https://github.com/lalitnayyar/salesforceasteriskconnector/issues)
