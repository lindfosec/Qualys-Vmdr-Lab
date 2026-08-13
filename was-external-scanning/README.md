[← Back to journal home](../README.md)

# External Web Application Scanning with Qualys WAS — A VM Analyst's Case Study

## Overview

As part of my Qualys Vulnerability Management certification path, I set out to run an external scan against a live, real-world target instead of a synthetic lab environment. I used my personal website, [lindfosec.com](https://lindfosec.com), hosted on shared infrastructure via Hostinger, as the target.

What started as a simple "add a host and scan it" task turned into a much more instructive exercise in **scope, authorization, and tool selection** — the parts of vulnerability management that don't show up in a checklist but matter just as much as running the scan itself.

This document walks through what I did, why my initial approach had to change, and what I took away from it.

---

## What I Set Out to Do

Add an internet-facing web asset to my Qualys subscription and run an external vulnerability scan against it, to get hands-on practice with:

- External scanning workflows
- Coordinating with a third-party host before scanning infrastructure I don't own
- Reading and interpreting scan behavior against a real, protected target

---

## The Process

### 1. Resolving the target

Running `nslookup` against my domain returned **four different IP addresses** — two IPv4 and two IPv6 — rather than a single dedicated address. That was my first signal that something about this target wasn't a simple "one site, one IP" setup.

### 2. Getting authorization first

Before touching anything, I contacted Hostinger's support team to confirm scanning was permitted. Their response clarified that the resolved addresses were **shared front-end/proxy infrastructure**, not dedicated to my site — meaning a raw IP-based scan could technically touch infrastructure serving other customers.

They asked for a written scope of the scan (target, scanner IPs, intensity, safety settings) submitted through their formal support channel before giving the go-ahead.

### 3. Switching tools: VM → WAS

My original plan was to add the site as a host asset in Qualys VM and scan it by IP. Given the shared-infrastructure finding, that approach was no longer appropriate — scanning a shared IP directly risked scope creep into infrastructure that wasn't mine to test.

I switched to **Qualys Web Application Scanning (WAS)** instead, which scans by **FQDN using HTTPS with SNI and the correct Host header** — meaning the scan targets *my domain's content specifically*, never anything else sharing the same IP.

### 4. Configuring a conservative scan

With the target and tool now correctly matched, I configured the scan to be as safe and non-disruptive as possible:

- **Scan intensity:** Lowest
- **Password brute-forcing:** disabled
- **Enhanced/deep crawling:** disabled
- **Authentication testing:** none (public pages only)
- **Automatic stop conditions:** scan halts after 20 timeout errors or 50 unexpected errors
- **Hard time cap:** 1 hour

### 5. Formal authorization request

I retrieved the exact external scanner IP ranges tied to my Qualys account (via the platform's Help → About page) and submitted a written authorization request to Hostinger's support team, including full scan scope and safety configuration, ahead of running anything.

---

## Screenshots

**Web Application configuration in Qualys WAS:**

![WAS Web Application Details](screenshots/WAS_Details.png)

**Custom low-intensity Option Profile:**

![Initial WAS Option Profile](screenshots/Initial_WAS_Option_Profile.png)

---

## Key Lessons for a VM Analyst

1. **"My site" doesn't mean "my infrastructure."** Owning a domain doesn't mean you own the network it runs on. On shared hosting, the IP behind your domain may serve other customers too — authorization has to account for the infrastructure owner, not just the content owner.

2. **DNS resolution is not scope verification.** A single `nslookup` can reveal whether a target is dedicated or shared — and that finding should change your scanning approach before you ever launch a scan, not after.

3. **The right tool depends on the target, not the plan.** I started with Qualys VM because that's what the certification path was building toward — but VM's IP-based model wasn't the correct fit for a shared-hosting target. Qualys WAS's hostname-based scanning (with proper SNI/Host header handling) was the actual right tool for this job. Being willing to switch tools mid-plan, once new information changes the picture, is a core analyst skill.

4. **Authorization is a scope document, not a formality.** A written authorization request forces you to articulate exactly what you're scanning, from where, at what intensity, and with what safeguards — which is good practice discipline even outside of a formal engagement.

5. **A blocked or filtered scan is not a clean report.** External scans against protected, real-world targets can be partially or fully blocked by WAFs, rate limiting, or edge protections. A short scan report doesn't necessarily mean "no vulnerabilities" — it may mean "the scanner didn't get through." Learning to tell the difference is a genuine analyst skill, not a footnote.

6. **Build in automatic safety limits, not just intent.** Configuring hard stop conditions (error thresholds, time caps) means the scan protects the target even if something behaves unexpectedly — safety shouldn't rely solely on the operator noticing a problem in real time.

---

## Tools Used

- Qualys Vulnerability Management (VM/VMDR) — Community Edition
- Qualys Web Application Scanning (WAS) — Community Edition
- `nslookup` for target reconnaissance
- Hostinger support coordination for third-party authorization
