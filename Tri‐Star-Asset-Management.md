# Tri-Star Asset Management: TSP System Architecture
   *Reference: TSP Asset Management System*

**The Executive Objective**

TSP is a synergistic framework that derives its asset management database, hybrid of network-based and dynamic WI-FI based, as a built-in byproduct of your existing security stack (Aruba, CrowdStrike, and Cloudflare). By structuring the Tri-Star Plan around a unified ingestion and automation engine, technical asset visibility transforms into comprehensive **Strategic Risk Governance**. This framework replaces static, manual spreadsheets with a resilient, self-auditing security ecosystem. When presenting to the School Board, trustees, and executive stakeholders, this architecture demonstrates complete administrative oversight—ensuring e.g., every Chromebook, workstation, switch, enterprise server, and school bus system is accounted for, tracked, and secured in real time against regulatory compliance standards.

The **Total Solution Platform (TSP)** functions as a centralized hardware and software asset management and inventory repository. Rather than relying on static, manual data entries, the **Tri-Star Plan (TSP)** synthesizes live continuous insights across core architectural pillars—**Cloudflare, CrowdStrike, and Aruba**—to construct a real-time, authoritative inventory system. By utilizing a mix of active scanning (polling devices) and passive scanning (listening to network traffic), the TSP builds a live topology map and asset registry across physical, virtual, mobile, and IoT infrastructure.

**Summary of How They Intersect**
Think of the network as the brain and central nervous system of the TSP, while the Wi-Fi acts as the wireless sensors at the edge. The wired network framework establishes your isolated VLANs (like VLAN 40 - Fleet IoT for the Titans), and the Aruba Wi-Fi acts as the wireless gatekeeper that assigns mobile assets into those designated network segments the moment they come within range.

<h3 align="center">Structural Comparison Chart</h3>

| Feature / Metric | Traditional ITAM (ServiceNow, Asset Panda, Lansweeper) | Tri-Star Plan (TSP) Framework Architecture |
| :--- | :--- | :--- |
| **Primary Mechanism** | **Siloed Software Agent / Scan:** Requires a dedicated software instance to maintain and reconcile inventory. | **Unified Ingestion:** Leverages native telemetry from your existing Aruba fabric, CrowdStrike agents, and Cloudflare edge. |
| **Software Overhead Cost** | **High ($3,000 - $50,000+ annually):** Requires net-new annual capital or operational budget software expenditures. | **$0 Net-New Licensing:** Generated as an architecture byproduct. Maximizes existing **Return on Security Investment (ROSI)**. |
| **Security Enforcement** | **Passive Ledger:** Alerts you that a rogue device is on the network, but cannot natively block or quarantine it. | **Active Enforcement:** Instantly triggers an *If-Then* response—quarantining switch ports or dropping Cloudflare access tokens. |
| **Fleet & IoT Agility** | **Inconsistent:** Struggles with high-latency, intermittently connected roaming assets like the 80+ bus fleet or headless DVRs. | **Native Edge Profile:** Instantly logs assets via depot Wi-Fi handshakes or cellular handoffs using hardware MAC-to-VLAN mapping. |

---

## 1. How TSP Gathers Data and Creates the System

The discovery engine automatically populates its asset inventory database using three primary ingestion mechanisms:

* **Network Probing & Scanning:** The TSP regularly pings enterprise IP subnets using protocols like **SNMP** (Simple Network Management Protocol), **WMI** (Windows Management Instrumentation), and **SSH** (Secure Shell) to discover what is actively connected to the network fabric.
* **Passive Traffic Analysis:** By acting as a transparent network listener integrated with core network infrastructure, the TSP monitors broadcast traffic, DHCP requests, and ARP (Address Resolution Protocol) tables to automatically spot and log new devices the moment they request network connectivity.
* **API & Agent Integration:** For mobile or off-site endpoints, the TSP communicates with cloud management consoles (such as the Google Admin Console for Chromebooks) or utilizes lightweight software agents installed on the machines to report their health and telemetry status back to the central server repository.

---

## 2. Information Collected by the TSP

For every operational asset discovered, the TSP extracts and builds a granular, multi-dimensional data profile within the database:

* **Network Identity:** IP Address, **MAC Address** (the unique physical hardware identifier used to differentiate devices), Hostname, and Domain/Workgroup.
* **Hardware Specifications:** Manufacturer (e.g., HP, Dell, Apple, Aruba, Titan), Product Model, Serial Number, CPU type, RAM capacity, and Storage health metrics.
* **Software Profile:** Operating system version, security patch levels, installed application registries, and software license keys.
* **Topology Data:** Which network switch, port, or Wi-Fi access point the device is currently plugged into or wireless BSSID it is associated with.

---

## 3. Real-World Asset Scenarios within the TSP

The TSP categorizes and tracks diverse operational environments using algorithmic **"If-Then" conditional logic** to automate alerts, isolate risk, and orchestrate lifecycle tracking:

### Network & Infrastructure Core

#### Aruba Switches
The TSP continuously polls Aruba switches via SNMP to maintain a zero-drift physical topology map, identifying exactly which device is plugged into which switch port.
* `IF-THEN LOGIC:` **IF** an Aruba switch port experiences a sudden bandwidth spike or registers an unauthorized MAC address, **THEN** the TSP flags it as a security anomaly and immediately alerts the NetOps team.

#### Enterprise Servers
Both physical and virtual servers are monitored in real time for uptime, hardware resource capacity metrics, and OS patch compliance levels.
* `IF-THEN LOGIC:` **IF** a critical server’s storage capacity exceeds 90%, **THEN** the platform creates a high-priority, self-healing orchestration ticket in the inventory management system.

### Endpoint & Commuter Devices

#### Managed Workstations
Fixed desktop environments are continuously audited for hardware profile integrity, software license compliance, and unapproved peripheral attachments.

#### Chromebook Deployments
Because Chromebook fleets are highly mobile, the platform establishes an API sync with the Google Admin Console to track device serial numbers, assigned organizational units (OUs), and last-known sync timestamps.

#### Commuters & Hybrid Devices
For hybrid employees commuting in and out of corporate facilities, the TSP tracks assets via cloud endpoint agents or secure VPN handshakes.
* `IF-THEN LOGIC:` **IF** a commuter's laptop fails to check into the TSP telemetry broker for more than 14 consecutive days, **THEN** mark the asset status as *Missing/Stale* within the registry and restrict its network access certificates.

### Fleet & IoT Logistics

#### Fleet Mobility (Over 80 Buses)
In-vehicle systems on the **80+ buses** connect to the corporate network via cellular gateways or garage Wi-Fi depots. The TSP tracks onboard routers, cellular modems, and fare collection terminals as mobile network nodes.
* `IF-THEN LOGIC:` **IF** a bus rolls into the primary depot facility and establishes a connection to the maintenance yard Wi-Fi, **THEN** initiate an automatic inventory audit and push pending software or firmware updates.

#### IoT Devices (24/7 Titan DVRs)
Physical security systems, such as 24/7 Titan Digital Video Recorders, operate as headless network endpoints. The TSP profiles them implicitly by recognizing their unique MAC address blocks and open video streaming ports.
* `IF-THEN LOGIC:` **IF** a 24/7 Titan DVR stops responding to network heartbeat pings for more than 5 minutes (300 seconds), **THEN** trigger an immediate, high-priority critical outage alert to physical security personnel, ensuring these critical tracking units remain active around the clock.



**Summary of Governance Benefits**

By unifying security telemetry and asset tracking into a cohesive architecture, the Tri-Star Plan delivers a single pane of glass overview of the entire enterprise operational matrix. Every asset is verified, monitored for performance, and held accountable under a hardened Zero Trust framework from desktop workstations, WAP's, individual ports on an Aruba switches deep in the central server, mobile Chromebooks, Clevertouch, to 24/7 Titan DVR's transmitting via Buse(s) on a remote routes. .

---

## Section 2: Data Ingestion & Automated Workflows

### 1. The Data Ingestion Engine

The Tri-Star Plan constructs its authoritative inventory database by synthesizing real-time telemetry from three distinct architectural layers, creating a continuous feedback loop between the network fabric, the endpoint, and the cloud edge:

* **The Network Fabric (Aruba Switches & Access Points):** Aruba provides the foundation for the physical and wireless topology. The microsecond an asset establishes a hardware connection, Aruba captures its Layer 2 MAC address, assigns a managed IP address via DHCP, and maps its exact location down to the physical switch port or wireless BSSID. For mobile infrastructure—such as the **80+ buses** returning to the transport depot—Aruba immediately captures their wireless check-in, bridging the physical fleet with the digital security ledger.
* **The Endpoint Lens (CrowdStrike Falcon):** For fixed workstations, enterprise servers, and commuter laptops, the CrowdStrike Falcon agent functions as an advanced, continuous inventory probe. It bypasses shallow network sweeps to extract deep, host-level system data, reporting exact operating system patch levels, hardware serial numbers, comprehensive installed application registries, and internal hardware configurations directly to the TSP ecosystem.
* **The Cloud Edge (Cloudflare):** Cloudflare introduces context-aware identity and access governance to the asset database. It evaluates *who* is interacting with an asset, logs the geographic ingress network location (IP context), and verifies that the endpoint complies with strict device posture profiles prior to resource access. For headless IoT environments like the **24/7 Titan DVRs** or cloud-managed Chromebooks, Cloudflare isolates inbound/outbound paths, logs data consumption profiles, and continuously monitors for anomalous communication patterns.

---

### 2. The TSP Logic in Action: Automated Inventory Workflows

By binding these disparate telemetry sources into a unified database, the Tri-Star Plan executes algorithmic, cross-platform **If-Then conditional logic** to automate risk mitigation and asset tracking based on live database state transitions:

#### The Mobile Fleet & IoT Context

* `IF-THEN LOGIC:` **IF** one of the **80+ buses** pulls into the depot facility and its onboard **24/7 Titan DVR** establishes a wireless connection via an **Aruba Access Point**, **THEN** the TSP asset management system instantly updates the device state to *In Depot*, verifies that the broadcasting MAC address matches the cryptographic profile assigned to that specific bus, and updates routing rules to allow high-speed video offloading across an isolated, dedicated storage VLAN.
* `IF-THEN LOGIC:` **IF** an active **24/7 Titan DVR** drops from the network or fails to transmit its telemetry heartbeat within designated polling thresholds, **THEN** the TSP flags an active telemetry drop in the asset register and generates an immediate automated dispatch alert for a physical technician inspection.

#### The Commuter & Endpoint Context

* `IF-THEN LOGIC:` **IF** a commuter authenticates via a corporate **workstation** or **Chromebook** from an external, untrusted network, **THEN** Cloudflare interrogates the endpoint's device certificates, cross-references its hardware MAC and serial numbers against the authoritative inventory database, and dynamically applies calibrated, context-based access privileges.
* `IF-THEN LOGIC:` **IF** **CrowdStrike** logs an unmanaged endpoint (such as a rogue MAC address or a machine lacking an active security agent) physically plugged into an **Aruba Switch** port, **THEN** the TSP triggers an automated orchestration playbook: it commands the switch to isolate the port instantly, quarantines the network path, and indexes the device within the central database as an *Unauthorized/Rogue Asset* for rapid executive review.

---

### 3. 


## Section 2: Titan DVR IoT Inventory Master (Spreadsheet Data)

The following structure represents the master data export tracking identity, network presence, physical placement, and health telemetry for the Titan IoT segment:

| Asset Tag ID | Device Model | Serial Number | MAC Address | Assigned IP | VLAN ID | Physical Assignment | Online Status | Ping Latency (ms) | Storage Health | Last Check-in Time |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TSP-DVR-001** | Titan 8-Ch HD | TTN82026X001 | 00:1A:2B:3C:4D:01 | 10.40.10.11 | VLAN 40 - Fleet IoT | Bus #101 | Online | 12ms | 98% Optimal | 2026-05-26 8:00:00 |
| **TSP-DVR-002** | Titan 8-Ch HD | TTN82026X002 | 00:1A:2B:3C:4D:02 | 10.40.10.12 | VLAN 40 - Fleet IoT | Bus #102 | Online | 15ms | 94% Optimal | 2026-05-26 8:02:00 |
| **TSP-DVR-003** | Titan 8-Ch HD | TTN82026X003 | 00:1A:2B:3C:4D:03 | 10.40.10.13 | VLAN 40 - Fleet IoT | Bus #103 | Offline | 0ms | Unknown | 2026-05-25 16:30:00 |
| **TSP-DVR-004** | Titan 16-Ch Pro | TTN162026X04 | 00:1A:2B:3C:4D:04 | 10.40.10.5 | VLAN 40 - Fleet IoT | Main Depot Yard | Online | 4ms | 100% Optimal | 2026-05-26 8:05:00 |
| **TSP-DVR-005** | Titan 8-Ch HD | TTN82026X005 | 00:1A:2B:3C:4D:05 | 10.40.10.15 | VLAN 40 - Fleet IoT | Bus #105 | Online | 18ms | 42% Warning | 2026-05-26 7:59:00 |
| **TSP-DVR-006** | Titan 8-Ch HD | TTN82026X006 | 00:1A:2B:3C:4D:06 | 10.40.10.16 | VLAN 40 - Fleet IoT | Bus #106 | Online | 11ms | 99% Optimal | 2026-05-26 8:01:00 |
| **TSP-DVR-007** | Titan 8-Ch HD | TTN82026X007 | 00:1A:2B:3C:4D:07 | 10.40.10.17 | VLAN 40 - Fleet IoT | Bus #107 | Offline | 0ms | 88% Optimal | 2026-05-25 18:15:00 |