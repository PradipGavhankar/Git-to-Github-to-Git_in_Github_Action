# 03 — GitHub Actions foundations | Workflow और pipeline theory

> **Platform:** GitHub Actions only. Azure DevOps uses different object names and YAML schema; see [05 — Azure DevOps](../05-Azure-DevOps/README.md).
>
> **Prerequisite:** Modules 01–02. For the YAML lab, use a throwaway GitHub repository with no production credentials.

## 1. Mental model: event → workflow → jobs → steps

| GitHub Actions concept | Meaning |
|---|---|
| **Workflow** | YAML automation definition stored under `.github/workflows/` |
| **Event / trigger** | Activity that starts a workflow, such as a push or manual dispatch |
| **Job** | Unit scheduled onto a runner; jobs run in parallel by default unless dependencies constrain them |
| **Step** | A shell command or action within one job; steps run in order and share that job's runner/workspace |
| **Action** | Reusable step component, referenced by repository, Docker image, or local path |
| **Runner** | Machine executing a job; GitHub-hosted or self-hosted |
| **Artifact** | Workflow output uploaded for later download/use; distinct from a cache |
| **Cache** | Reusable data intended to speed later runs; not the authoritative output or a durable release store |
| **Environment** | Deployment target/policy boundary with optional reviewers, protection rules, variables, and secrets |

```text
event
  └─ workflow
      ├─ job: test (runner A) ─ steps
      ├─ job: package (needs: test) ─ steps → artifact
      └─ job: deploy (environment: staging) ─ steps
             approval/policy is configured for that environment
```

Jobs do not share filesystems by default. Pass data through explicit job outputs/artifacts; use caches only for reproducible acceleration.

## 2. YAML and an annotated workflow

YAML uses indentation to express nesting. Use spaces, not tabs; quote strings where ambiguity is possible; keep expression syntax `${{ ... }}` separate from shell variable syntax. GitHub evaluates workflow expressions in context-specific phases. A YAML parser alone will not validate every GitHub schema rule.

Create `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: ci-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  checks:
    runs-on: ubuntu-latest
    steps:
      - name: Show safe context
        run: |
          printf 'Repository: %s\n' "$GITHUB_REPOSITORY"
          printf 'Event: %s\n' "$GITHUB_EVENT_NAME"
      - name: Run a lightweight check
        run: test -f README.md
```

**What it demonstrates:** automatic `push`/`pull_request`, manual `workflow_dispatch`, least-privilege read permission, cancellation of superseded runs for the same ref, one runner job, and ordered steps. `ubuntu-latest` is a moving runner image label; use a supported image and verify its current software inventory. This is a safe starter check, not a production test/deploy pipeline.

### Trigger examples and cautions

```yaml
on:
  workflow_dispatch:
    inputs:
      target:
        description: "Sandbox target"
        required: true
        type: choice
        options: [dev, test]
  schedule:
    - cron: "17 6 * * 1"
  push:
    branches: [main]
  pull_request:
    branches: [main]
```

The schedule uses UTC cron semantics on GitHub Actions and may be delayed during high load; do not use it as an exact-time or safety-critical timer. Scheduled workflow behavior has repository/default-branch and public-repository considerations; confirm current docs. Do not mix this fragment into the prior example without merging keys under one `on:` mapping.

## 3. Jobs, steps, dependencies, conditions, outputs

- Independent jobs may run concurrently, limited by available runners/plan/repository/org policy.
- `needs: [test]` makes a job wait for its dependency and provides dependency status/output access.
- `if:` conditions control execution. Be careful with default success behavior; use documented status functions for cleanup or failure handlers.
- A step can write a small, non-secret value to `$GITHUB_OUTPUT`; expose it with step/job `outputs` to downstream jobs.
- Do not pass credentials through job outputs, artifacts, URLs, or shell logs.

```yaml
jobs:
  plan:
    runs-on: ubuntu-latest
    outputs:
      result: ${{ steps.result.outputs.value }}
    steps:
      - id: result
        run: echo "value=review-required" >> "$GITHUB_OUTPUT"

  summarize:
    needs: plan
    if: ${{ needs.plan.result == 'success' }}
    runs-on: ubuntu-latest
    steps:
      - run: 'echo "Plan result: ${{ needs.plan.outputs.result }}"'
```

Values inserted into shell commands need injection-aware handling. Prefer environment variables and strict validation for untrusted PR titles, branch names, issue text, and workflow inputs; never interpolate untrusted text directly into a shell script.

## 4. Environments and multi-environment promotion

Common progression: build/test once → package immutable artifact → deploy same artifact to dev → integration checks → approval/policy gate → staging → controlled production. Rebuilding separately per environment can produce different bits; promote the tested artifact and record its digest/provenance.

**[GitHub Actions]** A job references `environment: staging` or `environment: production`; protection rules and reviewers are configured in repository/environment settings. An environment name in YAML does **not** by itself guarantee approvals. Store environment-specific values in the relevant settings and grant only necessary permissions. `workflow_dispatch` can collect an environment selector, but validate allowed values and keep production authorization in server-side environment policy.

Manual promotion can be implemented with a protected environment, a separate `workflow_dispatch`, or an approved deployment process; automatic promotion uses explicit job dependencies/conditions and tests. Do not let a user-controlled input bypass approvals.

## 5. Variables, secrets, inputs, reusable workflows

| Mechanism | Appropriate data | Boundary |
|---|---|---|
| Workflow/job/step `env` | Non-sensitive configuration | Visible in workflow context; avoid untrusted shell interpolation |
| `vars` context | Non-secret configuration managed in GitHub settings | Scope can be repository, environment, or organization subject to policy |
| `secrets` context | Credentials required by a job | Masking is not a guarantee against all disclosure; restrict access and never print |
| `workflow_dispatch` inputs | User-supplied run parameters | Validate type, allowed target, authorization and side effects |
| Reusable workflow `workflow_call` inputs/secrets | Explicit interface between workflows | Declare and pass minimum required data; pin trusted source |

Prefer short-lived OIDC/federated identity over long-lived cloud secrets where supported. GitHub Actions reusable workflows are YAML workflows called at job level using `jobs.<id>.uses`; **composite actions** package step sequences and are used as a step. Keep reusable interfaces versioned and review changes. Workflow templates help users bootstrap workflow files; they are not the same as a live reusable workflow.

## 6. Runners, labels, groups, matrix, concurrency

- **GitHub-hosted runners:** managed, ephemeral options and images; convenient isolation, but plan quotas, image availability, networking and software versions matter.
- **Self-hosted runners:** your infrastructure and maintenance responsibility; use isolated ephemeral workers for untrusted workloads. Persistent runners can leak workspace data or credentials between jobs.
- **Runner groups/labels:** restrict which repositories can target a runner and select capabilities. Labels are selectors, not authorization by themselves.
- **Parallelism:** actual concurrency depends on plan, runner availability, queue and policy. Do not hard-code assumed quotas.
- **Matrix:** expands a job across declared combinations. Bound the matrix to control cost and avoid untrusted expansion.
- **Concurrency:** group related runs; cancellation is useful for replaceable CI, not for deployments or jobs that must complete safely.

```yaml
jobs:
  test:
    strategy:
      fail-fast: false
      matrix:
        os: [ubuntu-latest, windows-latest]
        runtime: ["20", "22"]
    runs-on: ${{ matrix.os }}
    steps:
      - run: echo "Test runtime ${{ matrix.runtime }} on ${{ matrix.os }}"
```

This illustrates matrix expansion only; a real test must install/select the runtime and execute actual tests. Keep matrix values controlled by repository code, not arbitrary event input.

## 7. Artifacts, cache, dependencies, reusable components

- **Artifacts:** transfer build/test outputs between jobs or retain outputs for review. Set appropriate retention and access; verify provenance before release.
- **Cache:** restore package-manager data to reduce repeated downloads. Use lockfiles in keys and understand restore-key fallback. Never put secrets or sensitive build outputs in a cache.
- **Dependency management:** pin direct/transitive versions through lockfiles, update deliberately, review action dependencies, and use automated update alerts.
- **Outputs:** explicit small metadata between steps/jobs; avoid secret transport.
- **Reusable workflows:** share complete job-level CI/deploy patterns with declared inputs/permissions.
- **Composite actions:** share repeatable step-level logic; they still run within caller's job security context.
- **Workflow templates:** starter files; copied workflows can drift and need maintenance.

Artifacts are outputs; caches are disposable accelerators. Neither automatically proves that an artifact is safe to deploy.

## 🧪 Hands-on labs

1. Add the CI workflow above to a sandbox, push a docs change, inspect the event and logs, then run manually.
2. Add a matrix with two fictional runtime labels and verify the number of expanded jobs. Then cap the matrix and observe queue impact.
3. Add a `needs` dependency and a harmless job output; observe which job runs if a prerequisite fails.
4. Configure a non-production environment in a test repo and observe its protection gate. Do not create a real cloud deployment.
5. Add a cache only after a lockfile-based dependency setup; compare cold/warm runs and verify cache contents contain no confidential data.

## 🛠️ Troubleshooting

| Symptom | Checks |
|---|---|
| Workflow not triggered | File path under `.github/workflows`, YAML/schema, branch/path filters, event permissions, default branch rules |
| Job queued | Runner labels/group access, online capacity, concurrency group, plan/organization parallelism limits |
| `needs` job skipped | Dependency result, `if` expression, default success condition |
| Secret empty | Scope, environment assignment, fork/Dependabot restrictions, reusable-workflow declaration/passing; do not dump context |
| Artifact unavailable | Upload/download names, job dependency, retention expiry, permissions and run identity |
| Cache miss | Key/lockfile hash, OS/runtime scope, cache write restrictions; miss should be safe |
| YAML appears valid but workflow fails | GitHub schema/expression validation, event payload shape and Actions run logs |

## 🧠 Review questions

1. How does an artifact differ from a cache?
2. What does `needs` guarantee, and what does it not guarantee?
3. Why is `environment: production` alone insufficient approval enforcement?
4. When is a composite action preferable to a reusable workflow?
5. Why can a persistent self-hosted runner be riskier for untrusted PRs?

## 📖 Documentation

- [GitHub Actions concepts](https://docs.github.com/actions/get-started/understand-github-actions)
- [Workflow syntax](https://docs.github.com/actions/writing-workflows/workflow-syntax-for-github-actions)
- [Events that trigger workflows](https://docs.github.com/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows)
- [Reusable workflows](https://docs.github.com/actions/sharing-automations/reusing-workflows)
- [GitHub-hosted runners](https://docs.github.com/actions/using-github-hosted-runners)
