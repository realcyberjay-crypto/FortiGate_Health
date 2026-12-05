# FortiGate Health — Live Analyzer

An offline, single-file web tool that watches a PuTTY (or SecureCRT / MobaXterm) session log and analyses FortiGate output as you type.

**Live:** https://realcyberjay-crypto.github.io/FortiGate_Health/

## How to use

1. In PuTTY: **Session → Logging → Printable output**, tick **Flush log file frequently**.
2. Open the page in Chrome or Edge, click **Watch log** and pick that log file.
3. Run your checks (the command pack is under **Setup & pack**). Each command is analysed the moment its output lands.

You can also open a saved log, paste output, or load the built-in sample.

## What it reads

- **Health:** system status, performance, top processes, conserve mode, crash log, config load errors, NTP
- **Interfaces:** physical status, NIC errors and duplex, transceiver optical power, ARP
- **Routing:** routing table, BGP summary and neighbours, OSPF and BFD, BGP debug
- **SD-WAN:** health checks, rules, members, link monitors, policy routes
- **IPsec:** tunnel summary and details, IKE gateways, IKE debug, ADVPN dial-up hubs (multi-VDOM aware)
- **HA:** status, config checksums, failover history
- **Traffic:** session table, packet sniffer, debug flow, traffic shapers
- **Services:** FortiGuard updates and rating servers, authentication tests, FSSO, SSL VPN, FortiAnalyzer, FortiSwitch, FortiAP, EMS
- Anything else is still read: error-looking lines are pulled out as findings.

It links related symptoms into likely root causes (for example interface down → SD-WAN dead → tunnel down → BGP not connecting).

## Tools

- **Command builder** for sniffer, debug flow, IKE and BGP debugs
- **Playbooks** for common symptoms, and a **Scenario planner** for multi-device ADVPN cases (hub and spokes)
- **Before & after** compare for change windows, **Report** (copy for tickets or print to PDF), **Trends**, custom **Thresholds**
- **Redact** view for screen sharing, **⌘K / Ctrl K** search

## Privacy

Everything runs in your browser. The log is never uploaded; baselines, thresholds and the scenario setup are saved only in this browser's local storage.

## Offline

Download `index.html` and open it in Chrome or Edge. Live log watching needs Chrome or Edge (File System Access API).

---
Part of **CyberJay Field Notes** · [@Real_CyberJay](https://x.com/Real_CyberJay)
