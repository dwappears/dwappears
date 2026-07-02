# David Wolf / AI Security LLC

![Status](https://img.shields.io/badge/Status-Active-success.svg) ![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)

**AI Security Engineer & Product Security Architect**

I help teams ship secure AI products, pass enterprise security review, and
build credible AI security engineering workflows. My work focuses on LLM
security, RAG architectures, agentic systems, MCP (Model Context Protocol)
tool integrations, Secure AI SDLC, code evaluation, and evidence-ready
remediation.

## The problem

AI product security is not only model behavior. It is the intersection of
software architecture, data flows, identity and authorization, tenant
isolation, prompts and instructions, retrieved content, tools and agents,
browser and workflow automation, generated code, CI/CD, and runtime
evidence. A system can fail because a prompt is weak — but it can also fail
because retrieved content is trusted as instruction, an agent has excessive
tool permissions, a RAG filter fails open, or scanner output never becomes
engineering evidence.

## What I do

- **Agentic Workflow Testing:** Securing delegated actions, MCP servers, and browser native messaging hosts.
- **Evidence-Ready Remediation:** Bridging the gap from executive risk to engineering backlogs with SARIF outputs, evidence bundles, and claim-readiness.
- **Tooling & Orchestration:** Building and deploying scanning modules and artifact analysis workflows — see `seceng-scan-lite` below for a small, real example, not a mock.
- **Secure AI SDLC:** Integrating AI risk controls directly into the developer lifecycle, so AI governance produces actionable engineering evidence.

## M.A.D.E. — Map, Attack, Defend, Evidence

The practical cycle behind all of the work below — see
[`made-method`](https://github.com/dwappears/made-method) for the full
methodology, templates, and worked examples.

```mermaid
flowchart LR
    subgraph you [dwappears/dwappears]
        C((this profile))
    end
    C -->|Map| P1[agentic-security-patterns]
    C -->|Attack| P2[rag-agent-security-harness]
    C -->|Defend| P3[seceng-scan-lite]
    C -->|Evidence| P4[ai-security-evidence-pack]
    C -->|Method| P5[made-method]
    C -->|Field notes| P6[ai-security-field-notes]
```

## Pinned work

My public GitHub acts as a practical proof surface for the capabilities I
bring to a team — real code where the repo claims real code (a working
scanner with genuine tests, not a mock), and clearly labeled examples
elsewhere.

- **[made-method](https://github.com/dwappears/made-method):** The Map, Attack, Defend, Evidence (MADE) method for securing AI systems, with templates and worked examples.
- **[ai-security-evidence-pack](https://github.com/dwappears/ai-security-evidence-pack):** Buyer- and release-ready security evidence, validated against real JSON Schemas by a real validator.
- **[rag-agent-security-harness](https://github.com/dwappears/rag-agent-security-harness):** Test cases and a real pytest harness for RAG pipelines, agentic workflows, MCP servers, and browser automation.
- **[seceng-scan-lite](https://github.com/dwappears/seceng-scan-lite):** A small, real AST-based static analyzer producing genuine SARIF output — not a demo script.
- **[agentic-security-patterns](https://github.com/dwappears/agentic-security-patterns):** Design patterns for agentic security, focused on source-to-sink AI risk paths.
- **[ai-security-field-notes](https://github.com/dwappears/ai-security-field-notes):** Practical writing on AI security engineering, grounded in concrete failure modes.

## About

<!-- TODO: confirm and fill in — employment history and LinkedIn URL are
     intentionally left as placeholders rather than published unverified. -->

David Wolf is an AI Security Engineer and Product Security Architect. His
background spans product security, application security, secure SDLC, SAST
and DAST automation, CI/CD controls, SaaS identity architecture, enterprise
security review, detection engineering, browser automation, applied ML/NLP,
and AI security tooling.

## Contact

Website: https://aisecurity.llc

Email: hello@aisecurity.llc

<!-- TODO: add LinkedIn once the correct profile URL is confirmed. -->

## Disclaimers

The material in these repositories is based on analyzed job-description
signals, public hiring signals, and aggregate ecosystem benchmarks. It does
not reflect proof of any individual company's internal security controls,
maturity, or operating model. GitHub references are ecosystem signals, not
endorsements.

---
*Building credible AI security engineering workflows. Let's make the emerging AI Security Engineering market legible.*
