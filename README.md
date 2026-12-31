# Awesome-Security-Orchestration-Automation-And-Response-Soar

## Top Security Orchestration, Automation & Response (SOAR) Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Playbook Automation, Case Management & Self-Hosted SOC Orchestration*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Security Orchestration, Automation & Response (SOAR)**. These tools connect security alerts from SIEM, EDR, and threat intelligence feeds to automated playbooks—enriching observables, coordinating response actions, and managing incident cases—so SOC teams can contain threats faster and more consistently without manual tool-switching [citation:1][citation:5].

**Examples** include Palo Alto Cortex XSOAR, Splunk SOAR, Tines, Torq, Swimlane, IBM QRadar SOAR, Google SecOps (Siemplify), Rapid7 InsightConnect, D3 Security, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the orchestration and case-management layers**. **Shuffle** is the closest direct open-source SOAR platform—visual drag-and-drop workflow editor, OpenAPI-based app importer with 2,500+ apps, and built-in case management [citation:1][citation:5]. **Tracecat** is an agentic automation platform positioned as a self-hosted Tines/Splunk SOAR alternative—no-code and YAML workflows stay in sync, running on Temporal for durable execution [citation:1][citation:14]. **StackStorm** provides event-driven auto-remediation with a rules engine and 160+ integration packs [citation:5]. The gap versus SaaS is **managed operations and enterprise support**—Cortex XSOAR and Splunk SOAR provide vendor-backed SLAs, while open-source SOAR swaps license fees for engineering time spent on integration upkeep, upgrades, and playbook maintenance [citation:14].

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palo Alto Cortex XSOAR](https://www.paloaltonetworks.com/cortex/cortex-xsoar)**  
  **Enterprise SOAR with playbooks, case management, and threat intelligence**—no permanent free tier; user-per-year licensing [citation:10]. **Best for**: enterprises wanting a mature, vendor-supported SOAR with deep threat intelligence integration—accepting enterprise pricing and on-prem/cloud deployment options [citation:10].

- **[Splunk SOAR](https://www.splunk.com/)**  
  **Playbook-centric automation tightly coupled with Splunk SIEM**—Community edition includes **100 actions/day**; analyst seat/event-per-day licensing [citation:10]. **Best for**: Splunk-centric SOCs wanting native SIEM-to-SOAR integration—accepting Splunk's ecosystem lock-in.

- **[Tines](https://www.tines.com/)**  
  **No-code automation platform for security and IT teams**—workflow builder with case management and AI agents. **Best for**: teams wanting a modern, user-friendly SOAR with strong no-code capabilities—accepting that it is a commercial SaaS platform.

- **[Torq](https://torq.io/)**  
  **Hyperautomation SOAR platform**—AI-driven workflow automation with a focus on speed and enterprise scale. **Best for**: enterprises wanting AI-assisted security automation—accepting commercial pricing.

- **[Swimlane](https://swimlane.com/)**  
  **Low-code security automation platform**—enterprise SOAR with case management and orchestration. **Best for**: enterprises wanting low-code SOAR with governance features—accepting commercial licensing.

- **[IBM Security QRadar SOAR](https://www.ibm.com/)**  
  **SOAR integrated with IBM QRadar SIEM**—playbook automation, case management, and threat intelligence. **Best for**: IBM QRadar customers wanting native SOAR integration—accepting IBM ecosystem dependency.

- **[Google SecOps (Siemplify)](https://cloud.google.com/security)**  
  **Cloud-native SOAR within Google's security operations platform**—playbooks, case management, and threat intelligence. **Best for**: Google Cloud-centric organizations wanting integrated SOAR—accepting Google Cloud dependency.

- **[Rapid7 InsightConnect](https://www.rapid7.com/)**  
  **Security automation and orchestration platform**—playbooks, plugins, and integration with Rapid7's security portfolio. **Best for**: Rapid7 customers wanting SOAR integrated with their security tools.

- **[D3 Security](https://d3security.com/)**  
  **SOAR platform with incident response and threat intelligence**—playbook automation and case management. **Best for**: enterprises wanting a dedicated SOAR platform with threat intelligence integration.

## Open-Source GitHub Projects

- **[Shuffle](https://github.com/Shuffle/Shuffle)**  
  **Open-source SOAR platform built around OpenAPI**—access to **11,000+ endpoints across 200+ pre-built app integrations**, visual drag-and-drop workflow editor, webhooks/event triggers, sub-workflows, distributed hybrid workers, and MSSP multi-organization support [citation:1][citation:5]. **Licensing**: Backend AGPL-3.0; apps, workflows, and SDK MIT [citation:14]. **Pricing**: **Free Starter tier covers 2,000 app-runs/month** with all 2,500+ apps; Scale tier **$29/month for 10,000 app runs**; Enterprise custom [citation:1]. **Critical caveats**: Managing backend procedures in Docker adds complexity; integrations in containerized setups have reported reliability issues; workflow execution speed is bounded by host server capacity [citation:1]. **Best for**: teams wanting the closest direct open-source SOAR platform with visual workflows and broad app coverage—accepting Docker operational overhead and host-bound performance [citation:1][citation:5].

- **[Tracecat](https://github.com/TracecatHQ/tracecat)**  
  **Open-source automation platform for security and IT engineers**—positioned as a self-hosted alternative to Tines and Splunk SOAR [citation:1]. **Workflows**: No-code drag-and-drop UI and **YAML-based configuration-as-code** stay in sync automatically [citation:1]. **Workflow engine**: Runs on **Temporal**—the same durable execution framework used by major cloud infrastructure teams [citation:1]. **Open-source features (self-hosted)**: **Unlimited workflows**, case management, built-in lookup tables, **100+ integrations**, custom Python/YAML integrations with git sync, **SAML SSO**, audit logs, Docker or AWS Fargate deployment [citation:1]. **Critical caveats**: **Active development pace**—team recommends checking changelog before updates due to breaking changes between releases; **self-hosting requirements**—operating a production stack with Temporal requires infrastructure; **relatively new**—smaller community and fewer third-party integrations than StackStorm or TheHive [citation:1]. **Best for**: teams wanting a modern, agentic SOAR with no-code/YAML dual authorship and durable execution—accepting active-development churn and smaller integration catalog [citation:1][citation:14].

- **[StackStorm](https://github.com/StackStorm/st2)**  
  **Event-driven automation platform broader than security SOAR**—triggers, rules, actions, workflows, packs, and Python automation [citation:2]. **Security automation fit**: Event-driven architecture makes it highly suitable for security automation; **160+ integration packs with 6,000+ pre-built actions**; ChatOps (Slack, Teams, Mattermost); Apache-2.0 licensed [citation:5]. **Best for**: teams wanting event-driven auto-remediation and SOC operations with a mature automation engine—accepting that it is broader than pure security SOAR [citation:2][citation:5].

- **[TheHive (StrangeBee)](https://github.com/TheHive-Project/TheHive)**  
  **Collaborative case management platform for incident response**—case tracking, alert triage, tasks, observables, analyst collaboration, and deep native integration with **Cortex** for automated analysis and **MISP** for threat intelligence sharing [citation:5]. **Critical licensing shift**: **TheHive 5 is no longer open source**—after a 14-day trial, new installations require a valid StrangeBee license or the platform enters **read-only mode**; a **free Community license** is available on request, limited to **2 users and 1 organization** [citation:1][citation:10]. **Community vs. paid**: Gold and Platinum tiers add multi-tenancy, clustering, and dedicated support [citation:10]. **Best for**: CSIRTs needing structured case management and enrichment—**accepting that TheHive 5 is commercially licensed, not open source** [citation:1][citation:14].

- **[Cortex (StrangeBee)](https://github.com/TheHive-Project/Cortex)**  
  **Observable analysis and active-response engine**—analyzes IP addresses, domains, file hashes individually or in bulk via RESTful API and web interface [citation:1]. **Capabilities**: Automated VirusTotal, WHOIS, DNS, sandbox, and threat enrichment via analyzers; active response via responders [citation:5]. **Licensing**: **Fully open source under AGPL**—unlike TheHive, Cortex remains open source [citation:1]. **Integration**: Connects to **MISP** for threat intelligence sharing across platforms [citation:1]. **Best for**: teams wanting an open-source observable enrichment engine—often paired with TheHive for case management [citation:1][citation:5].

- **[MISP](https://github.com/MISP/MISP)**  
  **Open-source threat intelligence sharing platform**—one of the most important open-source threat-intelligence platforms; can be connected to Cortex, TheHive, Shuffle, and other SOC components [citation:2]. **Capabilities**: Collects, stores, distributes, and shares cyber security indicators and threats; supports multi-organization sharing groups with data isolation [citation:2]. **Best for**: teams in intelligence-sharing communities wanting structured IOC exchange—accepting that it stores and distributes intelligence but does not orchestrate response [citation:2].

- **[Wazuh](https://github.com/wazuh/wazuh)**  
  **Unified open-source XDR and SIEM**—endpoint and cloud workload protection; **17,396 GitHub stars** [citation:2][citation:11]. **Integration**: Wazuh documents a built-in **Shuffle integration**; real-world open-source SOC automation projects demonstrate Shuffle coordinating Wazuh, DFIR-IRIS, OpenCTI, and Cortex in an end-to-end alert-processing pipeline [citation:2][citation:14]. **Best for**: teams wanting an open-source SIEM/XDR foundation that feeds SOAR platforms—accepting operational ownership of the SIEM stack [citation:2].

### Additional Strong Open-Source Options

- **DFIR-IRIS** — Collaborative incident response platform (1,603 GitHub stars)—case management and investigation workflows; often paired with Shuffle in open-source SOC stacks [citation:2][citation:11]. **Best for**: teams wanting an open-source incident response platform alongside SOAR orchestration.
- **OpenCTI** — Open-source cyber-threat-intelligence platform (10,198 GitHub stars)—knowledge graph for threat actors, campaigns, and TTPs; often integrated with Shuffle and Cortex [citation:2][citation:11]. **Best for**: teams wanting structured threat intelligence that feeds SOAR playbooks.
- **PatrOwl** — Open-source security operations orchestration platform (639 GitHub stars)—smart and scalable SOC orchestration [citation:11]. **Best for**: teams wanting an additional open-source orchestration option alongside Shuffle and StackStorm.
- **AlertChain** — Simple SOAR framework leveraging **OPA (Open Policy Agent)** and Rego—accepts structured event data via HTTP and determines actions based on user-defined policies; Apache 2.0 [citation:15]. **Best for**: teams wanting policy-as-code SOAR with OPA/Rego flexibility—accepting a smaller project with Go-based actions [citation:15].

**Frameworks for building custom systems**: For **the closest direct open-source SOAR platform with visual workflows**, **Shuffle** provides 2,500+ apps and built-in case management—accepting Docker operational overhead [citation:1][citation:5]. For **modern agentic automation with no-code/YAML dual authorship**, **Tracecat** runs on Temporal with 100+ integrations—accepting active-development churn [citation:1][citation:14]. For **event-driven auto-remediation**, **StackStorm** provides 160+ integration packs and ChatOps [citation:5]. For **case management and enrichment**, **TheHive + Cortex** provides collaborative incident response—**accepting that TheHive 5 is commercially licensed, not open source** [citation:1][citation:14]. For **threat intelligence sharing**, **MISP** connects to Cortex, TheHive, and Shuffle [citation:2]. For **policy-as-code SOAR**, **AlertChain** uses OPA/Rego for flexible action policies [citation:15]. **No open-source project matches Cortex XSOAR's or Splunk SOAR's vendor-backed SLAs and enterprise support**—open-source SOAR swaps license fees for engineering time spent on integration upkeep, upgrades, and playbook maintenance [citation:14].

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **SOAR orchestrators vs. case management vs. observable analysis are distinct layers**: **Shuffle** and **StackStorm** are **orchestration engines**—they run playbooks and automate actions [citation:1][citation:5]. **TheHive** is **case management**—it tracks incidents and analyst collaboration [citation:5]. **Cortex** is **observable analysis**—it enriches IPs, domains, and hashes [citation:1]. **MISP** is **threat intelligence**—it stores and shares IOCs [citation:2]. These solve different problems and are often combined in a layered open-source SOC stack [citation:5].
- **TheHive 5 is no longer open source**: Version 5 moved to a commercial model—after a 14-day trial, new installations require a StrangeBee license or enter **read-only mode** [citation:1]. A free Community license is available on request but limited to **2 users and 1 organization** [citation:10]. Teams relying on self-hosted TheHive 3 or 4 have **no maintained upgrade path without accepting commercial terms** [citation:1].
- **Shuffle's performance is host-bound**: Workflow execution speed is limited by the host server's capacity rather than Shuffle's own scheduler—resource-constrained teams should account for this before scaling [citation:1]. Containerized setups have reported integration reliability issues [citation:1].
- **Tracecat has active-development churn**: The team recommends checking the changelog before every update due to **breaking changes between releases** [citation:1]. It has a smaller community and fewer third-party integrations than older platforms like StackStorm or TheHive [citation:1].
- **Elastic Security is partially open source, not fully open source**: Its core is available under Elastic License 2.0/SSPL—**not an OSI-approved open-source license** [citation:3]. Elastic maintains 1,000+ prebuilt detection rules but does **not generate Snort/Suricata/YARA rules** [citation:3].
- **Open-source SOAR does not eliminate cost**: Self-hosted SOAR **swaps license fees for engineering time** spent on integration upkeep, upgrades, high availability, and playbook maintenance [citation:14]. Organisations with limited security engineering resources may find total effort exceeds managed commercial alternatives despite license savings [citation:13].

---

**Made for SOC analysts, security engineers, and platform teams evaluating SOAR and security automation infrastructure.**  
Let's make SOAR choices more open, license-aware, and honestly scoped.
