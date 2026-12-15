# Michael Hoang: Support Engineering, Solutions Engineering, and AI Security Operations

I investigate silent integration failures and performance bottlenecks in B2B software. For root cause analysis (RCA), I compare records and timings at each handoff to find where data went missing or a request stalled.

I have 10+ years in technical support, handling 35 to 50 complex tickets a week with 99% CSAT and 100% SLA compliance. My drafting workflow requires human review and achieved a 47% zero-edit rate across 122 live tickets, with 3 reopened.

My LLM evaluation lab recorded BSS 0.708 across 1,170 runs. I hold 10 active cloud and IAM certifications and work remotely from Philadelphia, PA.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/systems-dark.png">
  <img alt="Systems overview card: verified baseline and credentials on the left, six flagship systems in three domain groups with their eval counts in the middle, and the claims.json parity contract with 296/296 checks on the right." src="./docs/systems-light.png" width="760">
</picture>

## Competency Proof Table

In the ResolveGraph demo, Store 214’s feed reports 331 units, but the dashboard shows 265. Run the SQL query to see why. Five events never made it to ETL and four arrived malformed.

All six demos run in your browser without a login. Each uses deterministic checks on synthetic data (seed `20261207`), so you can reproduce the same fault and see which check caught it. CI verifies the results below against `claims.json`.

| System | How it isolates the fault | Verified proof | Links |
|---|---|---|---|
| **ResolveGraph** | Uses SQL to locate missing rows in the source feed, ETL mapping, or application. | `56/56` golden evals · 0.00 leak · BSS 0.9619 | [Live Demo](https://resolvegraph-flagship-26.netlify.app/) · [Code](https://github.com/MikeDominic92/triage-sql-knowledge-plane) · [Decisions](https://github.com/MikeDominic92/triage-sql-knowledge-plane/blob/main/docs/DECISIONS.md) |
| **OnboardBridge** | Checks SAML certificates, SCIM conflicts, and webhook signatures to pinpoint failed integrations. | `50/50` golden evals · 0.00% PII leak · 100% fault accuracy | [Live Demo](https://onboardbridge-flagship-26.netlify.app/) · [Code](https://github.com/MikeDominic92/onboard-bridge-workbench) · [Decisions](https://github.com/MikeDominic92/onboard-bridge-workbench/blob/main/docs/DECISIONS.md) |
| **AegisJIT** | Identifies the IAM policy statement and rule that block a wildcard grant. | `60/60` golden evals · 0.00% wildcard leak · SHA-256 chain | [Live Demo](https://aegisjit-flagship-26.netlify.app/) · [Code](https://github.com/MikeDominic92/agentic-iam-grc-control-plane) · [Decisions](https://github.com/MikeDominic92/agentic-iam-grc-control-plane/blob/main/docs/DECISIONS.md) |
| **GuardFlow** | Detects PII in HR notes and shows which fields it removed from the prompt. | `50/50` security evals · 1.00 PII recall · 0.00 unauth writes | [Live Demo](https://guardflow-flagship-26.netlify.app/) · [Code](https://github.com/MikeDominic92/people-ops-mcp-orchestrator) · [Decisions](https://github.com/MikeDominic92/people-ops-mcp-orchestrator/blob/main/docs/DECISIONS.md) |
| **VendorAuditAI** | Rejects a control marked “met” if the quoted evidence is missing from the vendor’s documents. | `30/30` synthetic packets · 0% unquoted met · deterministic risk | [Live Demo](https://vendorauditai-flagship-26.netlify.app/) · [Code](https://github.com/MikeDominic92/vendor-audit-evidence-pipeline) · [Decisions](https://github.com/MikeDominic92/vendor-audit-evidence-pipeline/blob/main/docs/DECISIONS.md) |
| **GatewayPulse** | Uses token timings and stream errors to trace LLM stalls to the client, gateway, or provider. | `50/50` golden evals · 0.00% secret leak · 100% policy check | [Live Demo](https://gatewaypulse-eval-observatory.netlify.app/) · [Code](https://github.com/MikeDominic92/gateway-pulse-eval-observatory) · [Decisions](https://github.com/MikeDominic92/gateway-pulse-eval-observatory/blob/main/docs/DECISIONS.md) |

Across all six systems, `296/296` checks passed with `0.00%` secret, PII, and wildcard leaks.

## Active Cloud and IAM Certifications (10)

**Security Architecture and Cloud:** Microsoft Cybersecurity Architect Expert (SC-100) · Microsoft Azure Security Engineer (AZ-500) · AWS Certified Security Specialty · Google Cloud Professional Cloud Security Engineer

**Identity and Privileged Access:** Microsoft Identity and Access Administrator (SC-300) · CyberArk Defender PAM · Okta Certified Professional · SailPoint IdentityIQ

**Security and Network Foundations:** CompTIA Security+ · Cisco CCNA

**Education:** Western Governors University (WGU): B.S. in Cybersecurity and Information Assurance (In Progress)

[Portfolio Hub](https://mikedominic-portfolio-26.netlify.app) · [KOPAI Consulting](https://kopai.netlify.app/) · [Email](mailto:dommhoang.ai@gmail.com) · <sup>Last verified: 2026-12-12</sup>
