# Security Master Academy Asia - FY27

## Project: Citizen Services Under AI-Enabled Attack

- Domain: Agentic SOC
- Industry: Government
- Architecture scope: Azure, on-premises legacy services, AWS contact-center platform, Microsoft 365, and citizen-facing AI

### Business and industry context

A national digital-services agency faces bot farms, credential stuffing, synthetic identities, impersonation sites, deepfake-assisted contact-center fraud, and attacks against a citizen-facing eligibility assistant.
The SOC must protect citizens without creating inappropriate denial of services. Privacy, accessibility, human oversight, digital-identity controls, and government incident-reporting requirements are central to the scenario.

### Technical domain context

Relevant signals include:
- Portal and API activity
- WAF and bot telemetry
- Sign-in and identity risk
- Contact-center metadata
- Threat intelligence
- Impersonation domains
- AI assistant prompts and tool calls
- Copilot and insider access to citizen records

Citizen-affecting security actions require a carefully defined authority model. An agent may recommend or prepare an action, but consequential service or eligibility decisions require approved oversight.

### Architecture challenge

Create one investigation surface across the agency and its partner. Convert incoming threat intelligence into exposure analysis, detections, and proposed hardening.

Correlate bot, identity, portal, and contact-center signals. Add controlled workflows for identity step-up, session revocation, impersonation takedown, and regulatory notification.

### Demonstration target

Show:
1. Intake of a scam or impersonation report
2. Exposure mapping and detection proposals
3. A simulated bot or account-takeover campaign
4. Explainable agentic triage
5. Approved identity step-up or containment
6. Generation of an impersonation takedown request
7. Evidence-ready incident-notification output

### Microsoft capability choices
- iSOC in Microsoft Defender
- Microsoft Sentinel
- Microsoft Fabric
- Project Perception where available
- Microsoft Defender XDR
- Defender External Attack Surface Management
- Microsoft Defender Threat Intelligence
- Defender for Cloud Apps
- Defender for Cloud
- Microsoft Entra External ID and Verified ID
- Conditional Access, passkeys, and ID Protection
- Azure Front Door WAF and bot protection
- Azure DDoS Protection
- Microsoft Foundry Content Safety and Prompt Shields
- Microsoft Purview Insider Risk Management, DLP, and Audit
- Microsoft Agent 365
- Content-credentials tooling for official communications

### Critical design decisions
- What actions could negatively affect a citizen?
- How is human oversight enforced?
- How is biometric or identity data minimized?
- How are partner-platform blind spots addressed?
- How is assistant abuse correlated with SOC activity?
- How is time-to-protection measured?

## Deliverables

### 1. Architecture pack
- Business and technical context
- Logical and deployment architecture
- Identity and authorization flows
- Data and telemetry flows
- Trust boundaries across clouds, on-premises systems, SaaS, and endpoints

### 2. Threat model
Use domain-appropriate references:
- MITRE ATT&CK and MITRE ATLAS
Include prioritized threats, mitigations, and residual risk.

### 3. Control and evidence matrix
Map each control to:
- Secure, Govern, Observe, or Manage
- Applicable regulations or standards
- Control owner
- Required evidence
- Test or validation method

### 4. Working demonstration
Show an end-to-end sequence containing:
- An attack, weakness, or policy violation
- Prevention or containment
- Detection
- Investigation
- Response or remediation
- Approval where required
- Rollback or recovery

### 5. Operating runbook
Cover:
- Identity, agent, key, model, pipeline, or playbook lifecycle
- Incident response
- Approval and escalation
- Kill switch
- Rollback and recovery
- Cost and quota management
- Regulatory notification
- Evidence retention

### 6. Executive narrative - Explain:
- The business problem
- The material risk
- The proposed architecture
- The demonstrated outcome
- The unresolved trade-offs
- The decision required from the executive or regulator
