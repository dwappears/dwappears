# David Wolf

**AI Product Security Engineer** · Builder-Breaker · United States (Remote) · open to Europe/London

I build and break AI systems, then turn the research into fixes, tooling and evidence. I protect LLM apps, agents, RAG systems and MCP tools from design through launch, with a background in product and application security, so I read the code as well as the threat model.

[![aisecurity.llc](https://img.shields.io/badge/web-aisecurity.llc-111?style=flat)](https://aisecurity.llc)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-davidwolf-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/davidwolf)
[![ChatGPT](https://img.shields.io/badge/ChatGPT-trustengineer-10a37f?style=flat)](https://chatgpt.com/u/trustengineer)

## What I work on

- **AI security research.** Empirical work on how agents, tools and models fail in practice: telemetry, deployments and attack chains turned into product controls, reports and talks.
- **Product and application security.** Architecture and code review, threat modeling, penetration testing, secure SDLC and vulnerability management for enterprise software.
- **Agent and MCP security.** Authorization and attack paths for tool-using agents, prompt injection that reaches a shell or a privileged action, RAG trust boundaries.
- **AI-security forward-deployed engineering.** Working inside a customer's AI product before and after launch: threat model, adversarial testing, remediation and the evidence to prove it.

My method is **M.A.D.E.**: Map, Attack, Defend, Evidence.

## Portfolio

### AI Attack-Path Workbench for LLM and agent code
Local-first, offline-by-design security scanner for AI/LLM systems. A native Rust graph engine traces source-to-sink flows specific to AI apps (prompt injection reaching a shell, RAG output reaching a privileged action, unbounded agent tool loops), builds an evidence-backed attack-path graph, and exports reports, SARIF and CycloneDX. Ships as a CLI, a REST API with OpenAPI and a Tauri desktop app organised around Map / Attack / Defend / Evidence; a capture proxy records what an AI agent actually sends over the network. About 1,400 engine unit tests. *Rust, TypeScript, Python, Tauri.* [Case study](https://david-wolf-attack-path.snowyemu513.chatgpt.site/)

### AI code scanner and AI-BOM policy gate, five surfaces
TypeScript engine on tree-sitter WASM that runs Semgrep-format rules (all 1,292 library rules) and reproduces native Semgrep CE findings exactly on a 741-file public and a 1,911-file private corpus. Adds an AI bill of materials and a policy gate; anything unsupported is reported, never skipped. One codebase ships to Chrome, VS Code, CLI, web and macOS. *TypeScript, WebAssembly, CI/CD.*

### LLM and agentic security rule library (OWASP 2025/2026)
Semgrep-compatible rule packs for LLM, agent, MCP and RAG applications, mapped to the OWASP Top 10 for LLM Applications (2025) and for Agentic Applications (2026). Every rule has positive and negative fixtures; CI runs lint, validation, tests, a clean-room check and a census. *Python, Semgrep, CI/CD.*

### Agentic operations platform with approval gates
A personal operations agent running dozens of skills as scheduled background rounds. Every outward action passes an approval queue and guards: exact-duplicate send guard, per-day provider budget guard, an auditable sent log, and human sign-off for any new audience. *Rust core, Python, Supabase.*

### AI-native consumer app, zero to paid launch
A self-knowledge web app built with agentic tooling: Next.js on Vercel, Supabase (Postgres, edge functions), a Rust psychometrics engine compiled to WASM (seven instruments, 292 questions), 36 locales from one content model, Stripe billing in 40 local currencies, motion share cards and a green-gate release pipeline. *Next.js, TypeScript, Rust, PostgreSQL, Stripe.*

Also: **The State of AI Security Engineering Report**, built from 750K+ job descriptions, with published evaluation receipts.

## Experience highlights

- **Veracode, 2026.** Principal AI Security Researcher: agentic and MCP authorization research and attack paths, a proof-of-concept factory, and an SDLC cost harness for about 280 engineers.
- **Forescout.** Analyzed telemetry from 13M enterprise devices for IoT/OT/ICS research. Established Rapid Response, cutting event-to-customer-policy go-live from over 14 days to 48 hours.
- **Cornerstone OnDemand.** Led AppSec for 2,000 enterprise SaaS tenants; the program enabled FedRAMP ATO.
- **Splunk.** Led product security for Splunk-built apps and a 450+ app marketplace, and built Splunkbase App Certification with SAST/DAST automation. Helped the team achieve a 100/100 Veracode score for Splunk's then-largest enterprise deal.
- **Devo.** Analyzed 300+ enterprise and MSSP SIEM deployments to find maturity patterns and detection-engineering gaps.

## Talks and publications

- **WIRED:** Hackers Could Use Smart Displays to Spy on Meetings
- **aisecurity.llc:** The State of AI Security Engineering Report; AI Product Security in the Age of Mythos
- **RSA Conference:** Aligning Values, Purpose, and Meaningful Work in Cyber
- **Cloud Native Security Conference:** Mapping Motives: Analysis of 2,000 Enterprise Cloud Detections
- **Vedere Labs:** Banking on Security: Leveraging Device Data for Financial Risk; Putting Healthcare Security Under the Microscope
- **Forescout:** Connected Medical Device Security; From Events to TTPs: OT Incident Response with MITRE ATT&CK; Cybersecurity in M&A Diligence
- **Splunk .conf:** Splunkbase App Certification: Security Verification and Validation
- **Devo:** Mapping SIEM to Zero Trust and MITRE ATT&CK Cloud Matrix
- Press: Bloomberg Law, CyberScoop, NextGov, Australian Cyber Security Magazine.

## Toolbox

Rust, Go, TypeScript, Python, WebAssembly, Next.js, Supabase. Semgrep, Burp, ZAP, Garak, PyRIT, NeMo Guardrails, Presidio. MCP and agent frameworks. MITRE ATT&CK/ATLAS, NIST AI RMF, ISO 42001, OWASP. CISSP, ISSAP, ISSMP, CSSLP.

## Reach me

- Email: [david.wolf@aisecurity.llc](mailto:david.wolf@aisecurity.llc)
- LinkedIn: [linkedin.com/in/davidwolf](https://www.linkedin.com/in/davidwolf)
- Web: [aisecurity.llc](https://aisecurity.llc)

Most of my code lives in private repositories, so I keep this page as the front door. I am open to roles.
