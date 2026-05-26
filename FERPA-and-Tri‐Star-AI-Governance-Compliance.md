# FERPA and the Tri-Star Plan

How the Tri-Star Plan (TSP) protects Family Educational Rights and Privacy Act (FERPA) governed student data for Midland Independent School District (MISD) or relates to modern educational ecosystems.

---

The intersection of the **Family Educational Rights and Privacy Act (FERPA)** and the **Tri-Star Plan (TSP)** comes down to a fundamental shift in how student data is handled: moving from a traditional "secured perimeter" to an **identity-centric, Zero Trust architecture**.

For a school district like Midland Independent School District, student information isn’t just static data sitting in a Student Information System (SIS); it is dynamic, real-time data moving across modern operational infrastructure—such as GPS tracking, student ridership scanning systems, and AI-driven video feeds deployed across the transportation fleet.

## 1. Defining the FERPA Data Surface in Modern Fleet Infrastructure

Under FERPA, an "education record" includes any records directly related to a student and maintained by an educational agency. When a district integrates student ridership tracking (e.g., RFID badge scans, tablet check-ins) and AI-enhanced video on school buses, that data generates **Personally Identifiable Information (PII)** and student records:

* **Ridership Data:** Timestamps and geographic locations of where a specific minor enters and exits a vehicle.
* **Biometric/Video Data:** AI-enabled video feeds that process student faces or behaviors.

If an unauthorized third party, an unprivileged district employee, or an external threat actor accesses these logs, **it constitutes a severe FERPA** breach, threatening both student safety and federal funding.

## 2. How the Tri-Star Plan Enforces FERPA Compliance

The Tri-Star Plan targets this exact vulnerability by wrapping the data layer in an autonomous, identity-verified ecosystem.

### Pillar 1: Identity-Centric Zero Trust (NIST SP 800-207)
Traditional networks trust a user once they are connected via VPN or logged into the local network. The Tri-Star Plan assumes **zero implicit trust**.

* **Per-Session Verification:** If a campus administrator, a transportation routing dispatcher, or a forensic analyst requests access to ridership logs or bus video archives, TSP evaluates the request via a **Policy Decision Point (PDP)**.
* **Dynamic Context:** Access is granted not just based on a password, but on the user's role, device hygiene, and a verified "legitimate educational interest" (the core FERPA requirement for data sharing among school officials).

### Pillar 2: AI-Driven Autonomous Protection & Micro-Segmentation
Instead of pooling all data into one large network environment, TSP leverages micro-segmentation:

* **Isolating the Fleet Data Surface:** Student ridership databases and telemetry feeds are structurally isolated from general district traffic (like public Wi-Fi or general administrative networks).
* **Automated Threat Detection:** If a compromised account attempts a bulk download of student transport logs, the AI ecosystem flags the anomalous behavior instantly and cuts the session at the **Policy Enforcement Point (PEP)** before exfiltration can occur. This quantifiably minimizes the *Value of Prevented Revenue Loss* and mitigates public risk.

### Pillar 3: Governance & Framework Mapping
The Tri-Star Plan explicitly maps technical controls back to established frameworks—specifically the **NIST Cybersecurity Framework (CSF) 2.0** and the **Texas Cybersecurity Framework (TCF)**.

* **Data Lifecycle Cryptography:** TSP mandates that student PII is encrypted both **in transit** (as it cellularly transmits from a bus to the cloud) and **at rest** (stored in the district’s repositories).
* **Auditable Access Control:** FERPA requires tracking *who* has accessed a student’s record. TSP’s continuous monitoring provides automated, immutable logs of every single data read, update, or deletion, making compliance audits streamlined and irrefutable for the Board of Trustees and state auditors.

---

## The Strategic Alignment

# Consequences of an Onboard Bus Wi-Fi and Video Monitor Breach

An analysis of the operational, legal, and safety risks associated with a threat actor breaching onboard network systems, and how a Zero Trust architecture mitigates these vectors.

---

If a hacker successfully breaches an onboard school bus Wi-Fi network and gains access to the live video monitoring systems, the consequences span operational, legal, and severe safety dimensions. 

Because modern school buses operate as mobile Internet of Things (IoT) hubs, an unsecured network router that lacks proper micro-segmentation allows a basic threat actor to cross from a public-facing network right into critical internal components.

## 1. Safety and Operational Consequences

* **Real-Time Spying and Stalking:** Attackers gain live, visual access to minor students, their routines, physical descriptions, and daily locations. This completely compromises student physical safety.
* **Network Lateral Movement:** If the onboard router does not enforce strict **network segmentation**, a hacker can pivot from the passenger Wi-Fi straight into the vehicle’s Advanced Public Transportation Services (APTS). 
* **Data and GPS Manipulation:** Once inside the APTS, a hacker can access or falsify GPS location data, average speeds, or engine diagnostics. Falsifying GPS data could delay emergency response units during an actual accident, while spoofing maintenance alerts could force buses out of service maliciously, crippling district logistics.
* **Enterprise Network Entry:** If the bus cameras sync directly with a centralized transportation server back at the district offices when returning to the depot, a compromised camera system could serve as a beachhead to launch a broader ransomware attack against the district’s corporate network.

## 2. Legal and Compliance Consequences

* **Massive FERPA Violations:** Video feeds containing student faces, behavior, and specific ridership time-and-location stamps constitute **Education Records** and **Personally Identifiable Information (PII)** under FERPA. Allowing unauthorized access due to poor network security triggers federal compliance investigations and jeopardizes federal funding.
* **CIPA Non-Compliance:** School districts utilizing federal E-Rate funding for bus Wi-Fi are bound by the **Children's Internet Protection Act (CIPA)**, which requires strict monitoring and safeguarding of the network environment.
* **Loss of Judicial Admissibility:** If a security incident occurs on a bus (e.g., student misconduct, an accident, or an assault) and the video files are compromised, extracted, or altered via the breached network, the chain of custody is broken. The footage loses its **encryption integrity** and becomes inadmissible as evidence in a court of law, exposing the district to immense civil liability.

---

## How the Tri-Star Plan Mitigates This Specific Attack

A traditional network relies on a strong "perimeter"—meaning if someone guesses the Wi-Fi password or exploits an unpatched router vulnerability, they are instantly "trusted" across the entire local subnet. The Tri-Star Plan prevents this collapse through three distinct technical architectural controls:

| Threat Vector | Traditional Bus Network | Tri-Star Plan Architecture |
| :--- | :--- | :--- |
| **Wi-Fi Breach** | Attacker moves laterally into camera DVRs, telemetry systems, and GPS trackers. | **Strict Micro-Segmentation:** The public/passenger Wi-Fi layer is physically and logically isolated from the operational technology (OT) video and telemetry layers. |
| **Camera Access Attempt** | Attacker streams live footage using default or weak administrative credentials. | **Identity-Centric Zero Trust (NIST SP 800-207):** Continuous, per-session authentication via a Policy Enforcement Point (PEP). No device is trusted implicitly just by being on the physical network. |
| **Data Exfiltration** | Attacker downloads massive historical video logs unnoticed. | **AI-Driven Threat Detection:** Real-time behavior analytics spot anomalous data flows or unauthorized connection requests and terminate the session instantly, preserving the *Value of Prevented Revenue Loss*. |

By ensuring that data is encrypted both **in transit** (via secure cellular tunnels rather than unencrypted local links) and **at rest**, the Tri-Star Plan transforms the mobile fleet into a resilient extension of the district's secure perimeter, keeping physical surveillance strictly isolated from outside threat vectors.