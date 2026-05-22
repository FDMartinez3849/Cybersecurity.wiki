# FERPA and the Tri-Star Plan

How the Tri-Star Plan (TSP) protects Family Educational Rights and Privacy Act (FERPA) governed student data for Midland Independent School District (MISD) or relates to modern educational ecosystems.

---

The intersection of the **Family Educational Rights and Privacy Act (FERPA)** and the **Tri-Star Plan (TSP)** comes down to a fundamental shift in how student data is handled: moving from a traditional "secured perimeter" to an **identity-centric, Zero Trust architecture**.

For a school district like Midland Independent School District, student information isn’t just static data sitting in a Student Information System (SIS); it is dynamic, real-time data moving across modern operational infrastructure—such as GPS tracking, student ridership scanning systems, and AI-driven video feeds deployed across the transportation fleet.

## 1. Defining the FERPA Data Surface in Modern Fleet Infrastructure

Under FERPA, an "education record" includes any records directly related to a student and maintained by an educational agency. When a district integrates student ridership tracking (e.g., RFID badge scans, tablet check-ins) and AI-enhanced video on school buses, that data generates **Personally Identifiable Information (PII)** and student records:

* **Ridership Data:** Timestamps and geographic locations of where a specific minor enters and exits a vehicle.
* **Biometric/Video Data:** AI-enabled video feeds that process student faces or behaviors.

If an unauthorized third party, an unprivileged district employee, or an external threat actor accesses these logs, it constitutes a severe FERPA breach, threatening both student safety and federal funding.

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