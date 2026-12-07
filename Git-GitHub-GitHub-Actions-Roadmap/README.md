# Git, GitHub & CI/CD Roadmap — शून्य से Production तक

> **Goal:** Git fundamentals से लेकर सुरक्षित collaboration, GitHub Actions, Azure DevOps और operational automation तक step-by-step सीखें।
>
> **Learning flow:** `Concept → Why and trade-offs → Example → Hands-on lab → Review → Troubleshooting`

Git, GitHub, GitHub Actions और Azure DevOps related हैं, लेकिन एक ही product नहीं हैं। इस roadmap में **GitHub Actions** और **Azure DevOps** के नाम, terminology और examples साफ़ तौर पर अलग रखे गए हैं। सभी values fictional हैं; secrets कभी source files या logs में नहीं डालें।

## 🧭 Module map और recommended study order

| क्रम | विषय | क्या सीखेंगे |
|---|---|---|
| 00 | [Introduction & prerequisites](./00-Introduction-Prerequisites/README.md) | Roadmap, setup, prerequisites, learning method |
| 01 | [Git foundations](./01-Git-Foundations/README.md) | DVCS, repository lifecycle, branches, collaboration, recovery, history |
| 02 | [GitHub collaboration & administration](./02-GitHub-Collaboration-Administration/README.md) | Organizations, RBAC, pull requests, governance, reports |
| 03 | [GitHub Actions foundations](./03-GitHub-Actions-Foundations/README.md) | Workflow model, YAML, triggers, jobs, runners, reusable components |
| 04 | [GitHub Actions operations & security](./04-GitHub-Actions-Operations-Security/README.md) | Environments, deployment, artifacts, scanning, monitoring, reliability |
| 05 | [Azure DevOps — separate platform guide](./05-Azure-DevOps/README.md) | YAML/classic pipelines, agents, pools, WIF, Azure integrations |
| 06 | [Automation & operations scenarios](./06-Automation-Operations/README.md) | Governance automation, AI PR checks, incident workflows, monitoring |
| 07 | [Credential expiry & escalation policy](./07-Credential-Expiry-Escalation/README.md) | Configurable notification/ticket schedule and safe implementation |
| 08 | [Capstone, glossary & references](./08-Capstone-Glossary-References/README.md) | End-to-end project, review, reference tables, official documentation |

### Suggested pacing

1. Complete modules 00–02 before automating repository workflows.
2. Complete module 03 before building deployment pipelines; module 04 adds production controls.
3. Study module 05 as an **Azure DevOps** comparison, not as GitHub Actions configuration.
4. Use modules 06–07 for operational designs; do the capstone in module 08.
5. Revisit labs with a new fictional repository; do not experiment with production credentials or systems.

> 📌 Platform features, quotas, retention, plan availability and UI labels change. Treat examples as teaching patterns, check the linked official docs for current behavior, and verify policy in your own organization before rollout.

## 🧰 Conventions used throughout

- **[Git]**, **[GitHub]**, **[GitHub Actions]**, **[Azure DevOps]** label platform-specific details.
- `example.invalid`, `demo-org`, `sample-repo`, and fictional resource names are placeholders.
- YAML examples are executable-shaped only where stated. Any `PSEUDOCODE` or service-specific API operation is labeled.
- Never print a secret, token, private key, credential-bearing URL, or sensitive ticket payload.
- For labs, use a throwaway local repository or a private sandbox with least-privilege access.

## 📚 Roadmap-level review

1. Why is Git distributed, while GitHub is not Git itself?
2. What is the difference between a runner/agent, workflow/pipeline, and artifact?
3. Which module is the source of truth for Azure DevOps `classic` pipelines?
4. Which safety controls must exist before automating a production permission change?
5. Where should current product limits and plan requirements be verified?

Start at [00 — Introduction & prerequisites](./00-Introduction-Prerequisites/README.md).
