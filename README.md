# ICMP DoS Incident Lab

An interactive, bilingual learning project about an ICMP flood denial-of-service incident. It explains what happened, why the network became unavailable, how the team contained and recovered from it, and how the same case maps to the five NIST CSF functions used in the course template.

## Live demo

[Open the interactive demo](https://oromero41.github.io/icmp-dos-incident-lab/) — this is the expected GitHub Pages address. It becomes available after the repository exists and the Pages deployment finishes.

## The incident

A multimedia company that provides web design, graphic design, and social media marketing services experienced a denial-of-service (DoS) attack. A malicious actor sent a flood of ICMP packets toward the company network.

The packets passed through an unconfigured firewall. With too much unwanted traffic reaching the network, normal internal traffic could no longer access network resources. The disruption lasted two hours, until the incident team resolved it.

### What the scenario tells us

- **Attack:** ICMP flood DoS. The scenario describes one malicious actor; it does not establish a distributed DDoS attack.
- **Cause:** The firewall was not configured to prevent or limit this traffic. The scenario does not say the firewall itself was hacked.
- **Impact:** Availability of internal network resources and services was affected for two hours.
- **Not established:** The scenario reports no data theft, data modification, malware infection, packet counts, or exact event timestamps. This project does not claim those occurred.

ICMP is used by network devices for diagnostic and control messages, including ping. A large flood can consume network capacity or device resources, delaying or preventing legitimate requests from being handled. The exact bottleneck is not specified in the course scenario.

## How the incident was resolved

The incident team took immediate containment steps:

1. Blocked incoming ICMP packets to stop the flood from continuing through the firewall.
2. Took non-critical network services offline temporarily to reduce load.
3. Restored critical network services so the company could resume essential operations.

After investigating the firewall weakness, the network security team added longer-term controls:

- **ICMP rate limiting:** caps how much incoming ICMP traffic is accepted.
- **Source IP verification:** checks incoming packets for spoofed source addresses. This helps reject false or invalid sources; it does not identify the attacker by itself.
- **Network monitoring:** looks for abnormal traffic patterns and helps alert the team sooner.
- **IDS/IPS:** detects or filters some traffic that matches suspicious characteristics, as a complement to firewall rules.

The emergency block and the long-term firewall policy are different decisions. Blocking incoming ICMP can help contain an active incident; afterward, the organization should define which ICMP traffic is needed and apply filtering and rate limits carefully.

## Worked example: applying the response

Imagine the monitoring system reports a sudden ICMP spike and employees report that internal tools are not responding. The analyst should connect the signal to evidence before deciding what happened:

1. **Confirm:** Compare the alert with the normal traffic baseline. Review firewall and network-monitoring logs, and check whether internal services are reachable.
2. **Classify:** If the evidence shows excessive inbound ICMP traffic and the main effect is loss of service availability, classify the event as a suspected ICMP DoS.
3. **Contain:** Follow the incident plan to block or limit the harmful inbound traffic. Temporarily stop non-critical services if needed to preserve capacity for critical ones.
4. **Preserve evidence:** Record the time the alert was received, affected services, relevant firewall and monitoring events, actions taken, and who was notified. The course scenario gives a two-hour impact window but no exact timestamps or packet counts.
5. **Recover:** Restore critical services in priority order. Verify that legitimate internal users can reach them, then monitor for renewed spikes or service degradation.
6. **Improve:** Review the firewall configuration and incident timeline. Apply rate limiting, source IP verification, monitoring alerts, and IDS/IPS filtering; update the response procedure with lessons learned.

This example is a learning walkthrough, not additional telemetry from the original incident.

## NIST CSF walkthrough

| Function | Question it answers | Application to this incident |
|---|---|---|
| **Identify** | What assets, risks, and weaknesses matter? | Inventory firewalls, network devices, and critical services. Identify the missing firewall protection and document which internal resources were unavailable. |
| **Protect** | What safeguards lower the risk? | Review firewall rules, apply ICMP rate limits and source validation, document approved configurations, and use change reviews so important rules are not left unset. |
| **Detect** | How can the team spot an incident earlier? | Establish normal traffic patterns, alert on unusual ICMP volume, and review firewall, monitoring, and IDS/IPS events. |
| **Respond** | How will the team contain and investigate it? | Confirm and classify the alert, limit or block harmful traffic, protect critical services, communicate with stakeholders, and preserve logs and an incident timeline. |
| **Recover** | How will normal operations return? | Restore critical services, test legitimate access, watch for recurrence, and update controls and procedures after the review. |

The functions describe connected parts of risk management. In a real incident, the team may move between them as new information appears.

## Six report criteria

Use this checklist when reviewing an incident report:

1. Does it include a summary of the incident?
2. Does it identify the attack type and extent, including affected network devices or systems?
3. Does it offer a plan to protect the network from future incidents?
4. Does it describe methods for detecting future security events?
5. Does it outline how the organization will respond to similar incidents?
6. Does it list procedures for recovery from a similar event?

The demo lets you mark each criterion **Yes** or **Not yet**. Those selections stay in the current browser's local storage; they are not sent to Coursera.

## Explore the demo

- Switch between the initial firewall posture and the post-investigation controls.
- Follow the incident timeline from the flood through containment, recovery, and hardening.
- Expand each NIST card to see how that function applies.
- Switch the interface between Spanish and English.
- Use the six-item checklist to review an incident report.

## Run locally

Open index.html in a modern browser. No build step, package installation, server, or external dependency is required.

## Publish with GitHub Pages

1. Create a public GitHub repository named icmp-dos-incident-lab.
2. Add index.html and README.md to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, choose the default branch and the root folder, then save.
5. Wait for the deployment to finish. The live demo link near the top of this README should then open the page.

## Scope and safety

This is a defensive teaching visualization. It sends no network traffic, does not monitor a real network, and includes no attack scripts. The traffic bars are conceptual illustrations, not incident measurements. The project does not claim data exfiltration or any other impact beyond what the course scenario states.

## Scenario basis

Based on the course scenario provided in Google Cybersecurity Certificate Course 3, Module 4 portfolio activity: an ICMP flood passes through an unconfigured firewall; normal internal traffic cannot access network resources for two hours; the response blocks inbound ICMP, takes non-critical services offline, and restores critical services; follow-up controls include ICMP rate limiting, source IP verification, network monitoring, and IDS/IPS filtering.
