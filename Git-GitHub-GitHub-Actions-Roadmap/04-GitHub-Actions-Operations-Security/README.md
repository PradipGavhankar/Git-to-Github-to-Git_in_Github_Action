# 04 — GitHub Actions operations & security | Production controls

> **Platform:** GitHub Actions. Plan, enterprise configuration, feature rollout, and runner-image changes can affect behavior; check current GitHub Docs and organization policy.
>
> **Prerequisite:** Module 03; understand workflow/job/runner boundaries.

## 1. Security model: every workflow is executable code

A workflow can access repository content, credentials, networks, artifacts and deployment identities. Review the event source, token permissions, action dependencies, runner isolation and deployment boundary before enabling it.

### Minimum security baseline

1. Declare the narrowest `permissions:` at workflow/job scope; grant write permissions only to the job that needs them.
2. Pin third-party actions to reviewed immutable commit SHAs in production; use dependency-update tooling and human review. Major-version tags are convenient teaching examples but can move.
3. Treat PR content, issue text, branch names and dispatch inputs as untrusted; avoid shell injection and expression-to-script interpolation.
4. Do not expose write tokens or deployment credentials to untrusted fork PRs. Review `pull_request_target` carefully: it runs in a privileged context and must not execute untrusted checked-out code.
5. Use protected environments and short-lived OIDC credentials where available; constrain cloud trust to expected repository, branch/environment and audience claims.
6. Prefer ephemeral, isolated self-hosted runners for sensitive workloads; do not run untrusted PR code on a persistent privileged runner.
7. Review logs/artifacts for accidental disclosure and limit retention/access. Masking is defense-in-depth, not a reason to print secrets.

## 2. Security and supply-chain scanning

| Control | What it helps find | Important limitation |
|---|---|---|
| Secret scanning / push protection | Credential-like values in repository history or pushes | Detection is not revocation; rotate exposed credentials immediately |
| Dependency scanning / alerts | Known vulnerable packages and update paths | Depends on manifests, ecosystem support, advisories and plan/configuration |
| Code scanning / static analysis | Certain code patterns and vulnerabilities | Findings require triage; not proof of absence |
| SBOM generation | Inventory of components in a build/release | Accuracy depends on build inputs and generation method |
| Artifact/image scanning | Known issues in container or package outputs | Scan freshness, policy thresholds and provenance matter |
| Action/dependency pinning | Reduces mutable dependency substitution risk | Pinned code still needs review and update management |

Use the platform's current GitHub Advanced Security/security-feature documentation to confirm entitlement and enablement requirements. Produce reports with minimum necessary detail; do not include secret values in findings.

## 3. Deployment, artifacts, and release integrity

Build once, test the exact output, upload it with suitable retention/access, then deploy that same immutable output. Record run ID, source commit, artifact digest and environment approval. Rebuilds can produce a different artifact even if source is unchanged.

Production deployment should have:

- explicit environment and reviewer/policy gate;
- narrowly scoped deployment job permissions and identity;
- concurrency controls that prevent conflicting deployments without canceling critical work;
- health checks, bounded rollout, rollback plan, and a human-readable change record;
- integrity/provenance verification before deployment.

## 4. Monitoring, dashboards, logs, retention, notifications

Monitor workflow and job outcomes, queue time, duration, retries, flaky checks, runner availability, cancellation, deployment state, artifact retention and permission/configuration changes. Use GitHub Actions run views and repository/organization reporting where available; external observability integrations require their own approved permissions and retention controls.

Logs are diagnostic records, not a secret store. Keep only the period required by policy. Notifications should route actionable failures to an owned team/channel, deduplicate repeated alerts, and link to restricted logs rather than embedding sensitive output.

### Pipeline failure investigation

1. Identify event, commit/ref, workflow revision, run/job/step, runner, timestamps and recent configuration changes.
2. Separate code/test failure from queue, runner, dependency, identity, quota, network or platform incident.
3. Preserve run URL/ID, sanitized logs, artifact IDs and safe error codes.
4. Retry only when failure is transient and rerun is safe; avoid masking deterministic failures with automatic retries.
5. Assign an owner, fix root cause, and add a regression check or operational action.

## 5. Runner reliability and capacity

**GitHub-hosted:** check runner image support, service health, queue state, job timeout settings, plan limits and workflow concurrency.
**Self-hosted:** check runner service health/version, labels/groups, network/DNS, disk/inode pressure, workspace cleanup, permissions, time synchronization, container/runtime availability, proxy/certificate, and resource exhaustion. Rotate/rebuild from a known image rather than manually accumulating long-lived snowflake state.

Runner/job timeout and parallel job ceilings are product-/plan-/configuration-dependent. Configure explicit job timeouts within current allowed bounds; monitor queues and notify owners when limits are approached. Automate only approved changes to settings and use dry-run/approval/audit for quota or policy adjustments.

### Example operational workflow (diagnostic-only)

```text
scheduled/read-only monitor
  → collect job state, queue age, runner labels/heartbeat, disk free percentage
  → compare with versioned thresholds
  → deduplicate alert by runner-group + failure window
  → notify on-call with run/host reference and sanitized evidence
  → require operator approval before restart, cleanup, scaling, or quota change
```

Disk cleanup is dangerous if it can delete active workspaces or evidence. Use runner-native cleanup, lifecycle-replace ephemeral machines, and scope any cleanup to verified inactive paths.

## 6. GitHub Actions vs Azure DevOps — avoid terminology drift

| Topic | GitHub Actions | Azure DevOps |
|---|---|---|
| Definition | Workflow YAML | Pipeline YAML or classic pipeline |
| Execution host | Runner | Agent |
| Shared compute selection | Runner labels/groups | Agent pool / agent demands |
| Reusable workflow logic | Reusable workflows/composite actions/templates | YAML templates/task groups |
| Protected deployment target | Environment and protection rules | Environment/checks/approvals; deployment groups have distinct role |
| Packages | External/package integrations or artifacts | Azure Artifacts feeds |

This mapping is conceptual, not a feature-by-feature equivalence. Azure-specific examples belong in module 05.

## 🧪 Hands-on labs

1. In a sandbox, set minimum workflow token permissions and confirm read-only CI still succeeds.
2. Use a harmless test variable to verify a workflow never prints a secret; do not use a real credential.
3. Generate an SBOM for a sample project, inspect format and component inventory, and document what is omitted.
4. Simulate a failing test and a missing runner label; compare code failure with queue failure using run metadata.
5. Review a third-party action’s source, release history, permissions and pinning approach before use.

## 🛠️ Troubleshooting checklist

- **Permission denied:** inspect job `permissions`, actor/event context, environment protection and token scope; do not grant broad write access as a test.
- **Fork PR cannot access secret:** expected security boundary; redesign validation to work without secret access.
- **Deployment blocked:** check environment protection, reviewer, branch/tag policy, deployment concurrency and OIDC trust claims.
- **Self-hosted job stuck:** verify runner online/labels/group access, capacity, service health, network and queue; preserve diagnostic evidence.
- **Unexpected runner disk full:** inspect workspace/cache/container storage and active job ownership before cleanup.
- **Scan results missing:** verify feature enablement/plan, workflow permissions, supported language/artifact and upload step.
- **Failure alert duplicates:** use a stable deduplication key and lifecycle-aware clear/recovery notification.

## 🧠 Review questions

1. Why should third-party actions be pinned and still updated?
2. What makes `pull_request_target` a higher-risk event context?
3. Why are retries inappropriate for every failed job?
4. What evidence belongs in a runner incident report?
5. What are the consequences of confusing GitHub runner terminology with Azure agent terminology?

## 📖 Documentation

- [GitHub Actions security hardening](https://docs.github.com/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions)
- [Using secrets in Actions](https://docs.github.com/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions)
- [OIDC in GitHub Actions](https://docs.github.com/actions/security-for-github-actions/security-hardening-for-github-actions/about-security-hardening-with-openid-connect)
- [Artifacts](https://docs.github.com/actions/using-workflows/storing-workflow-data-as-artifacts)
- [GitHub security features](https://docs.github.com/code-security)
