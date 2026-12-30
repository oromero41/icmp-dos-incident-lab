# ICMP DoS Incident Lab

An interactive, bilingual learning project that visualizes an ICMP flood denial-of-service incident and walks through its response using the five NIST CSF functions in the course template.

## Live demo

[Open the interactive demo](https://oromero41.github.io/icmp-dos-incident-lab/) — available after GitHub Pages is enabled for this repository.

## What the demo teaches

- How an unconfigured firewall can let excessive inbound ICMP traffic reach an internal network.
- Why a traffic flood can affect availability even when the scenario does not report data theft or modification.
- How incident containment differs from recovery and post-incident hardening.
- How Identify, Protect, Detect, Respond, and Recover apply to the same event.
- How to check an incident report against the six course self-assessment criteria.

## Interactive features

- Toggle between the initial firewall posture and the controls applied after investigation.
- Explore the incident timeline one stage at a time.
- Expand each NIST CSF function for a case-specific explanation.
- Switch the interface between Spanish and English.
- Mark the six report criteria as **Yes** or **Not yet**. The selections are stored only in the current browser's local storage.

## Run locally

Open `index.html` in a modern browser. No build step, package install, server, or external dependency is required.

## Publish with GitHub Pages

1. Create a public GitHub repository named `icmp-dos-incident-lab`.
2. Add `index.html` and `README.md` to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select the default branch and the `/ (root)` folder, then save.
5. After deployment finishes, the live demo will be available at the link above.

## Scope and safety

This is a defensive teaching visualization. It creates no network traffic, does not monitor a real network, and includes no attack scripts. The bars are conceptual illustrations, not measurements from the course scenario. The scenario gives a two-hour service interruption but does not provide packet counts, exact timestamps, or evidence of data exfiltration.

## Scenario basis

Based on the course scenario: a malicious actor sends an ICMP flood through an unconfigured firewall; normal internal traffic cannot access network resources for two hours; the response blocks inbound ICMP, takes non-critical services offline, and restores critical services; follow-up controls include ICMP rate limiting, source IP verification, network monitoring, and IDS/IPS filtering.

