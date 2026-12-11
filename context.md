scenario: public internet facing agentic application provided by a government agency.
- purpose: showcase microsoft security solutions as agentic SOC for citizen facing application
- the agentic app takes citizen submission of suspicious scam reports via browser web application, email and telegram.
- the agent analyzes each submitted report to investigate if it is a scam.
- the agent is equipped with scam intelligence RAG to verify if entities on the report (phone number, email, URL) has been seen on the scam intelligence knowledge base
- for new entities, the agent perform web search via various web search tools to research if it is suspicious, and adds to the scam knowledge base if malice is found
- the agentic application runs on Azure infrastructure
    - Foundry model provider
    - application package build as image in Azure Container Registry
    - Azure container apps runtime
    - application data on Azure PostgreSQL flexible server
    - scam intel knowledge base on Sentinel - to augment with security analysis

build security architecture documentation (`security.md`) and output as chat attachment:
- identify the trust boundaries in the app
- threat model the risks, mapping to MITRE ATT&CK Enterprise matrix tactics
- explain how microsoft security controls addresses the risks
    - agent 365
        - identity and access management with Entra Agent Identity, with agent identity governance, agent lifecycle management
        - security for AI to detect malicious attempts to exploit the public facing AI agent
        - data security controls on AI agent data access
        - AI agent instrumented with microsoft opentelemetry to ship observability data for security analysis and forensics
    - defender for cloud: secure container runtime/registry, cspm, secure postgres - provide preventive controls and serves security data telemetry to Perception
    - Perception: agent SOC
        - Triage agent to automatically respond to detected security incidents surfaced from defender and security for AI
        - Protect web app playbook: runs web app pen test agent to assess weaknesses on the agentic app, then runs risk reduction agent to identify remediation controls to mitigate the threats on the azure setup
        - Protect against a threat playbook: proactive agentic threat hunting to assess if the government resources are susceptible to various threat profiles (e.g. Artex)