[← Back to journal home](../README.md)

# Lindfosec — Vulnerability Management Lab

**A self-built enterprise simulation for hands-on VMDR practice**

I'm an entry-level Vulnerability Management learner (background: Health Education graduate, TEFL teacher) building practical Qualys + AWS experience ahead of my VMDR certification. Since I don't have an employer lab to practice in, I built my own — a fictional company called **Lindfosec**, based in Asturias, Spain, with departments spread across AWS cloud instances and one on-premises device.

This repo documents that lab: the setup, the asset architecture, and the VMDR concepts I'm applying as I go.

---

## Lab Architecture

**Region:** Asturias, Spain
**Departments:** 5

| Department | Environment | Sensor |
|---|---|---|
| Finance | AWS (EC2) | Qualys Cloud Agent |
| Sales & Marketing | AWS (EC2) | Qualys Cloud Agent |
| HR | AWS (EC2) | Qualys Cloud Agent |
| IT Management | AWS (EC2) | Qualys Cloud Agent |
| R&D | On-premises (local laptop) | Qualys Cloud Agent |

**Tools:** Qualys Community Edition (VM + CSAM modules), AWS EC2 (eu-south-2)

---

## Screenshot 1 — Cloud Agents Deployed Across the Environment

![Cloud Agents deployed across Lindfosec departments](./screenshots/01-cloud-agents-deployed.png)

All 5 assets reporting into Qualys, each showing Inventory Scan Complete status and a **"Cloud Agent" tag**.

**Key point:** This tag is applied automatically the moment the agent installs and checks in — no manual tagging required. It's a live example of **dynamic tag behavior**: the tag reflects a real, detectable attribute (agent presence), so Qualys can apply it without a rule I have to maintain.

---

## Screenshot 2 — Agent Lifecycle: Configuration Downloaded

![Agents showing Configuration Downloaded status](./screenshots/02-configuration-downloaded.png)

Agents progressing from Inventory Scan Complete to **Configuration Downloaded**, confirming they're actively pulling their assigned configuration profile (`LindfoSec-AWS-Lab` / `LindfoSec-On Prem Lab`) and checking in on schedule.

**Key point:** This stage confirms the agent isn't just installed — it's actively managed and receiving policy from the platform. Useful for verifying agent health before trusting the vulnerability data it reports.

---

## Screenshot 3 — IP Inventory in Address Management

![IPs listed in Address Management](./screenshots/03-ip-added.png)

All 5 IPs (four `172.31.x.x` AWS addresses, one `192.168.x.x` on-prem address) now listed under **Assets → Address Management**.

**Key point:** This is the prerequisite step before any IP can be added to an Asset Group. It also visually surfaces the network-origin difference between the AWS-hosted departments and the on-prem R&D laptop — a distinction that matters later for tagging strategy (see below).

---

## Screenshot 4 — Asset Group Created: "Spain Asturias"

![Spain Asturias Asset Group details](./screenshots/04-asset-group-created.png)

A manually created Asset Group containing all 5 IPs, Business Impact rated **MEDIUM**, Location set to **Asturias Office**, with **0 Appliances** attached.

**Key point:** "Asturias HQ" isn't a technical attribute Qualys can detect — there's no OS, cloud-provider, or IP-range pattern that cleanly captures "this is our regional office" (the AWS assets and the on-prem laptop don't even share a subnet). That makes it a textbook case for a **static Asset Group** rather than a dynamic tag rule. The `0 Appliances` field also confirms this group is built entirely from Cloud Agent-reported hosts, showing Asset Groups aren't tied to a single sensor type.

---

## What This Lab Demonstrates

- **Dynamic tags vs. static Asset Groups** — when Qualys can infer membership automatically (agent type, OS, cloud provider) vs. when it requires organizational knowledge a human has to supply (regional office, business unit).
- **Cloud Agent deployment and lifecycle monitoring** across mixed environments (AWS + on-prem).
- **Asset inventory fundamentals** (Address Management → Asset Groups) as the foundation VMDR prioritization and reporting are built on.

More lab notes and screenshots will be added as I work through Prioritization, Patch Management, and reporting.

---

*Built while studying for the Qualys VMDR certification. Connect with me on [LinkedIn](https://www.linkedin.com/in/eunicechibuike) for progress updates.*
