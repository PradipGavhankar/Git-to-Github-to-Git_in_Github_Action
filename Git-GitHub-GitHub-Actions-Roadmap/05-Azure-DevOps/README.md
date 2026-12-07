# 05 — Azure DevOps | अलग platform, अलग terminology

> ⚠️ **Azure DevOps guide — यह GitHub Actions configuration नहीं है.** YAML syntax may look familiar, but schema, service connections, agents, task catalog, environments and permissions differ.
>
> **Prerequisite:** Modules 01 and 03. Read the mapping table, then use Azure DevOps documentation for current product behavior.

## 1. YAML pipelines and classic pipelines

**Azure DevOps YAML pipelines** define stages, jobs, steps, triggers, variables, templates and resources in version-controlled YAML. They support code review and repeatable pipeline-as-code patterns.

**Azure DevOps classic pipelines** are configured through the web UI using a visual designer. Classic build/release definitions have distinct task, stage and release UI concepts; their capabilities and migration paths can differ. Do not call GitHub Actions workflows “classic pipelines.” GitHub Actions workflow files are YAML; a UI may configure some settings, but that is not Azure DevOps classic pipeline authoring.

YAML skeleton below is **illustrative Azure DevOps syntax**, not Actions YAML. Validate against your Azure DevOps organization, installed task versions and current docs:

```yaml
trigger:
  branches:
    include:
      - main

pool:
  vmImage: ubuntu-latest

stages:
  - stage: Validate
    jobs:
      - job: Tests
        steps:
          - script: echo "Run safe sandbox validation"
            displayName: "Validation example"
```

## 2. Agents, pools, parallelism and matrix

- **Microsoft-hosted agents:** managed compute images with installed tools; availability/image contents and parallel-job capacity depend on organization, project, hosted image lifecycle and plan.
- **Self-hosted agents:** customer-managed machines; you own patching, isolation, credentials, disk, network, cleanup, uptime and agent upgrades.
- **Agent pool:** logical group from which jobs request agents; secure pool access and demands/capabilities.
- **Parallel jobs:** concurrency entitlement/limits and queued-job behavior are organization-specific; verify current subscription/parallel-job settings.
- **Matrix:** expands a job over declared variable combinations; bound combinations and secure all targets.

The YAML `pool` selects an agent pool or hosted image depending on schema. Do not copy GitHub Actions `runs-on`, runner groups or `needs` into Azure YAML.

## 3. Stages, conditions, dependencies, parameters, templates

Azure YAML separates parameters (compile-time template inputs) and variables (runtime/configuration values) with different evaluation timing. Use explicit `dependsOn` and `condition` for promotion; default stage/job conditions normally encode success dependencies, but custom conditions can unintentionally bypass failure/approval expectations. Use protected resources/checks for authorization, not only a YAML `condition`.

Templates centralize stages/jobs/steps and policy patterns; pin or review template source and avoid untrusted template overrides. Parameterize environment/subscription/resource identifiers only through validated allowlists. Secret variables should be scoped and not echoed.

## 4. Service connections and Workload Identity Federation (WIF)

**Azure DevOps concept:** a service connection is the pipeline’s managed connection to an external service. For Azure authentication, prefer a supported Workload Identity Federation (WIF) configuration where available: the pipeline obtains a short-lived federated token based on a trusted issuer/subject/audience relationship rather than storing a long-lived client secret.

Prerequisites: an authorized Entra identity/app or managed identity arrangement supported by the selected service connection; an Azure DevOps service connection configured for federation; matching trust claims; least-privilege Azure RBAC at the narrowest scope; authorized pipeline access; owner/admin approval; and test verification. Exact setup screens and supported identities evolve—follow current Microsoft Learn docs.

Never put client secrets in YAML or variable values. Scope the federated principal to the intended organization/project/pipeline/ref/environment where supported. Audit both Azure DevOps service connection use and Azure activity logs.

## 5. Variable groups, Key Vault, environments and approvals

- **Variable groups:** share configuration across pipelines; control library permissions and pipeline authorization. Secret variables are not safe to print or pass into untrusted scripts.
- **Azure Key Vault integration:** link a variable group to a vault for retrieving selected secrets; grant minimum vault permissions and verify secret refresh/authorization behavior. The pipeline should consume only required values.
- **Environments:** deployment history and checks/approvals around targets; protect production resources independently of YAML.
- **Approvals and checks:** can gate protected resources, service connections, environments and other configured resources. Configure named owners, timeout/timeout outcome and break-glass audit.
- **Manual triggers:** use approval/checks or explicitly gated stages; avoid relying on a user-supplied variable as the only production authorization.

## 6. Deployment groups, task groups and Azure Artifacts

- **Deployment groups:** Azure DevOps deployment-target grouping associated with deployment jobs/agents in supported classic release patterns; understand its scope and current support before adopting. It is not the same as a GitHub runner group.
- **Task groups:** classic pipeline reusable task sequences; in YAML, templates are the common reusable pipeline-as-code mechanism. Do not conflate classic task groups with YAML templates.
- **Azure Artifacts:** package feeds for supported ecosystems; configure upstreams, permissions, retention, provenance and credential handling. This is distinct from GitHub Actions uploaded workflow artifacts.

## 7. Multi-subscription Terraform and multi-environment deployment

Recommended architecture:

```text
PR validation (no deployment credentials)
  → plan per allowed subscription/environment using federation
  → review plan + policy checks + artifact digest
  → auto-apply only low-risk approved dev/test changes
  → protected manual approval for higher environments
  → apply same reviewed plan/artifact with scoped identity
  → record run, commit, subscription alias, approval and result
```

Use separate service connections/federated identities or tightly controlled claims per subscription/environment; map friendly aliases to approved IDs in protected configuration. Do not accept arbitrary subscription IDs from PR text. Isolate Terraform state per environment with backend access/locking and avoid exposing state contents in logs/artifacts. The plan may contain sensitive values: restrict retention and access. Validate provider/backend credentials and policy before any apply.

Example is an **architecture pattern**, not deploy-ready YAML:

```text
for target in approved_targets:
    assert target is allowlisted
    token = federate(service_connection[target])
    plan = terraform_plan(target, token, locked_state[target])
    publish restricted plan summary and immutable plan artifact
    if target.requires_approval:
        wait_for_protected_environment_approval()
    verify artifact/source commit and plan freshness
    apply_exact_plan(target, token)
    record sanitized audit event
```

## 8. Monitoring and operations

Use Azure DevOps pipeline run/stage/job/task logs, project dashboards, test results, deployment history and authorized analytics integrations. Monitor queue time, agent availability, parallel job saturation, duration, flaky failures, service connection errors, artifact/feed retention and approval wait. Avoid dashboards exposing secret values or high-sensitivity Terraform output.

### Hands-on labs (sandbox only)

1. Create a YAML pipeline from the skeleton and inspect run, stage, job and task logs.
2. Define a tiny matrix and confirm expanded job count; keep concurrency bounded.
3. Add a template parameter and a non-production variable group.
4. In a dedicated sandbox subscription, configure a WIF service connection and read-only identity; verify token access without printing tokens. Do not configure production access for this lab.
5. Add a protected environment approval and confirm a manual approval is required despite YAML stage conditions.
6. If Azure Artifacts is available, publish/consume a harmless sample package and inspect feed permissions.

## Troubleshooting

| Symptom | Checks |
|---|---|
| Pipeline queued | Agent pool authorization, online agent/capacity, parallel-job entitlement, demands and concurrency |
| WIF authentication fails | Issuer/subject/audience match, service connection authorization, federated credential state, clock and RBAC scope |
| Variable is empty | Variable-group authorization, variable name/scope, secret handling and stage/job mapping; do not echo it |
| Approval did not gate | Confirm protected resource/check attachment and correct environment/service connection; YAML condition alone may not gate |
| Terraform subscription mismatch | Validate allowlist alias, federated identity scope, backend/state isolation and provider configuration |
| Task works in classic but not YAML | Task/version/schema availability and YAML-specific inputs; classic task groups do not automatically become YAML templates |

## Review questions

1. Why are Azure DevOps agents not called GitHub Actions runners?
2. How do classic pipelines differ from YAML pipelines in authoring and reuse?
3. What security property does WIF improve, and which permissions remain necessary?
4. Why must production approval be enforced outside a caller-controlled parameter?
5. How do Azure Artifacts, pipeline artifacts, and GitHub Actions artifacts differ?

## Official docs

- [Azure Pipelines overview](https://learn.microsoft.com/azure/devops/pipelines/)
- [YAML schema reference](https://learn.microsoft.com/azure/devops/pipelines/yaml-schema/)
- [Classic pipelines](https://learn.microsoft.com/azure/devops/pipelines/get-started/pipelines-get-started)
- [Microsoft-hosted agents](https://learn.microsoft.com/azure/devops/pipelines/agents/hosted)
- [Service connections and workload identity federation](https://learn.microsoft.com/azure/devops/pipelines/library/connect-to-azure)
- [Approvals and checks](https://learn.microsoft.com/azure/devops/pipelines/process/approvals)
- [Variable groups and Key Vault](https://learn.microsoft.com/azure/devops/pipelines/library/link-variable-groups-to-key-vaults)
- [Azure Artifacts](https://learn.microsoft.com/azure/devops/artifacts/)
