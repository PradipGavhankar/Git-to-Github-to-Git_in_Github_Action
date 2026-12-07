# 08 — Capstone, glossary & references | अंतिम अभ्यास

> **Prerequisite:** Modules 00–07. Use a disposable GitHub repository and mock any external service. This capstone validates concepts; it is not a production deployment template.

## 🏆 Capstone: governed repository-to-release learning pipeline

### Goal

Build a small documentation or sample-code repository with safe Git collaboration, GitHub governance, Actions validation, a protected sandbox deployment simulation, weekly reporting fixture, and an auditable mock expiry monitor. Then write a short comparison of how the same controls would map to **Azure DevOps** without copying platform-specific YAML.

### Architecture

```text
Learner topic branch
   → Pull request + CODEOWNERS + required CI
   → main (protected; no direct push in hosted sandbox)
   → build/test once → artifact with source commit/digest
   → sandbox environment gate → simulated deploy + verification
   → run summary and retention policy

Synthetic operational fixtures
   → expiry/report evaluator → mock notification + mock ticket
   → deduplicated audit record; no secret values
```

### Prerequisites and permissions

- A new private test repository in an account/organization where you are authorized to create it.
- Git installed; optionally GitHub CLI installed from official docs.
- GitHub Actions enabled under the repository's applicable policy.
- Read-only CI token permissions; no production cloud, directory, ServiceNow, Helix or repository-admin credentials.
- A protected sandbox environment can be used if available; otherwise make the deployment step a no-op simulation and label it clearly.
- A peer reviewer or self-review checklist; never configure an AI agent as sole reviewer/approver.

### Build steps

1. **Foundation:** create a topic branch, add a README and `.gitignore`, stage selected content, inspect staged diff, commit with a focused message.
2. **Governance:** add PR template and CODEOWNERS for workflow/security files. Configure a test branch rule/ruleset requiring PR and CI check if your sandbox allows it. Record policy/version.
3. **CI:** add a minimal workflow under `.github/workflows/` triggered on PR and push. Start with `contents: read`. Lint/validate Markdown or run a harmless test.
4. **Artifact:** create a tiny text output containing only the commit ID and build timestamp; upload/download it only if the exercise needs to demonstrate artifact transfer. Set appropriate retention.
5. **Promotion:** add a sandbox deployment job dependent on successful validation and reference a protected sandbox environment if available. Deploy a harmless static artifact or print “simulation only.” Do not use cloud credentials.
6. **Observability:** summarize run ID, source commit, job result, duration and artifact reference. Never emit secrets or full environment dumps.
7. **Operations fixtures:** evaluate synthetic PR and credential-expiry records with a local script or pseudocode. Use a mock notification/ticket adapter; test duplicate events and stale data.
8. **Review and release:** request human review, resolve feedback, merge according to test policy, create an annotated tag and a draft/rehearsal release if allowed.
9. **Azure comparison:** write a mapping of workflow→pipeline, runner→agent, reusable workflow/template, environment/check, and artifact/package. Do not copy Actions YAML into Azure DevOps.
10. **Cleanup:** delete only the test repository/environment if appropriate and authorized; retain learning notes without credentials.

### Completion checklist / measurable acceptance

- [ ] Each change is on a topic branch and reviewed through a PR.
- [ ] PR CI runs for the expected event and has only necessary permissions.
- [ ] A failing test prevents the dependent promotion job from running.
- [ ] Promotion is sandbox-only and cannot be selected by arbitrary user text.
- [ ] Artifact is treated as output, not confused with cache; source commit is recorded.
- [ ] Required checks and any environment approval are verified in host settings, not assumed from YAML.
- [ ] Mock ticketing is idempotent on duplicate event delivery.
- [ ] Expiry test covers 30-day notify, 15-day ticket, 7-day three-per-day, 2-day hourly, and unresolved-deadline P1 decision without real credentials.
- [ ] Logs and report contain no token, private key, credential value or sensitive environment output.
- [ ] Troubleshooting note explains one workflow failure and evidence-based root cause.
- [ ] Azure DevOps comparison uses correct product terminology and points to official docs.

## 📋 Decision tables

### Git recovery choices

| Situation | First choice | Avoid |
|---|---|---|
| Unstaged file edit should be discarded | Inspect diff; `git restore <path>` if certain | Restore before checking for valuable edits |
| Change should leave staging but stay in worktree | `git restore --staged <path>` | Reset entire branch unnecessarily |
| Local unpublished commit should be revised | Amend/rebase/reset after confirming no one depends on it | Rewrite shared/published history |
| Published commit is wrong | `git revert <commit>` and review | Force-reset shared branch |
| Local commit appears missing | Stop cleanup; inspect `git reflog`; create recovery branch | `git gc`, pruning or hard reset before recovery |
| Remote changes need inspection | `git fetch`, inspect graph/diff, then integrate | Blind `pull` if integration mode/effect is unclear |

### GitHub Actions building blocks

| Need | Use | Do not use it as |
|---|---|---|
| Transfer output between jobs | Artifact | Dependency cache or security attestation by itself |
| Speed up dependency downloads | Cache keyed by lockfile/platform | Durable build output or secret storage |
| Share complete jobs/pipeline pattern | Reusable workflow | A step-level composite action |
| Share a sequence of steps | Composite action | A separately scheduled workflow |
| Protect deployment target | Environment protection/settings | A YAML environment name without configured rules |
| Reduce simultaneous runs for a ref | Concurrency group | A substitute for environment approval or deployment lock policy |
| Select self-hosted capacity | Runner group/labels plus access policy | Authorization based on a label alone |

### Platform terminology

| Concern | GitHub Actions | Azure DevOps |
|---|---|---|
| Automation definition | Workflow | Pipeline |
| Execution host | Runner | Agent |
| Compute grouping | Runner group/labels | Agent pool/demands |
| UI-authored legacy-style definition | Not called a classic pipeline | Classic pipeline |
| Reusable workflow logic | Reusable workflow / composite action | YAML template / classic task group |
| Package feed | Depends on package service integration | Azure Artifacts |
| Identity connection to Azure | GitHub OIDC / federated credential patterns | Azure service connection with supported WIF configuration |

The mapping is conceptual only. Verify each product's schema, permissions, plan and feature support.

## 📖 Git command reference

| Command | What it does / safe note |
|---|---|
| `git status --short --branch` | Show current branch and concise working/index state |
| `git diff` | Unstaged worktree changes |
| `git diff --cached` | Staged changes proposed for commit |
| `git add <path>` | Stage selected content |
| `git commit -m "..."` | Record staged snapshot locally |
| `git log --oneline --graph --decorate --all` | Inspect graph and refs |
| `git show <ref>` | Inspect a commit/tag/object |
| `git switch -c <branch>` | Create and switch to branch |
| `git switch <branch>` | Switch branches |
| `git fetch <remote>` | Update remote-tracking refs/objects without integrating |
| `git pull --ff-only <remote> <branch>` | Fetch and integrate only if fast-forward is possible |
| `git push -u <remote> <branch>` | Publish a branch and set upstream |
| `git merge <branch>` | Integrate another branch into current branch |
| `git rebase <base>` | Replay local commits; do not casually rewrite shared history |
| `git stash push -m "..."` | Temporarily shelve work |
| `git cherry-pick <commit>` | Apply a selected commit as a new commit |
| `git restore <path>` | Discard unstaged path changes; inspect first |
| `git restore --staged <path>` | Unstage path, keep worktree content |
| `git revert <commit>` | Add a reversing commit; generally safer for shared history |
| `git reset --soft <ref>` | Move current branch ref, retain staged changes |
| `git reset --mixed <ref>` | Move ref, retain worktree changes unstaged |
| `git reset --hard <ref>` | Overwrite index/worktree; high data-loss risk |
| `git reflog` | Inspect local recent ref movement for recovery |
| `git tag -a <tag> -m "..."` | Create annotated tag |
| `git push <remote> <tag>` | Publish one selected tag |
| `git blame -L <start>,<end> <file>` | Inspect line-change history |
| `git bisect start` | Begin binary search for a regression; finish with `git bisect reset` |

## 🧾 GitHub Actions YAML quick reference

Minimal workflow shape (GitHub Actions syntax):

```yaml
name: Example

on:
  pull_request:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - name: Validate a file
        run: test -f README.md
```

| Key | Purpose |
|---|---|
| `name` | Human-readable workflow name |
| `on` | Event triggers and optional filters/inputs |
| `permissions` | `GITHUB_TOKEN` scope; prefer minimum necessary |
| `jobs` | Independent or dependent scheduled work |
| `runs-on` | Runner image or self-hosted selector |
| `needs` | Job dependency |
| `if` | Conditional execution expression |
| `strategy.matrix` | Expand a job over controlled combinations |
| `steps` | Ordered commands or actions within one job |
| `uses` | Reference an action or reusable workflow (placement differs) |
| `run` | Shell command executed by runner |
| `env` | Non-secret or explicitly controlled environment variables |
| `with` | Action/workflow input values |
| `outputs` | Explicit step/job output interface |
| `environment` | Deployment target and associated configured protections |
| `concurrency` | Group and optionally cancel related runs |
| `timeout-minutes` | Bound job execution; choose within current platform limits |

YAML indentation and GitHub expression evaluation both matter. The snippet does not pin actions because it uses no external action. If adding third-party actions, review source and pin to a verified immutable commit SHA in a production workflow; keep versions updated.

## 🧠 Glossary

| Term | Short definition |
|---|---|
| Agent | **Azure DevOps** machine that executes pipeline jobs |
| Artifact | Named build/test output retained or passed between jobs |
| Branch | Movable Git ref naming a line of development |
| Cache | Disposable reusable data to speed subsequent work |
| CODEOWNERS | Path-to-owner mapping used to request/require code review |
| Commit | Immutable Git snapshot plus metadata and parent references |
| Concurrency | Limit/grouping of simultaneous work, with platform-specific semantics |
| DVCS | Distributed version control system; each clone can hold repository history |
| Environment | Deployment target and/or policy boundary, semantics vary by platform |
| HEAD | Current Git checkout reference, often a branch |
| Index | Git staging area for next commit |
| Job | Scheduled unit of work; called job in both products, details differ |
| Matrix | Strategy to expand work over a defined set of configurations |
| MCP | Model Context Protocol; interface for tools/resources, not an authorization model |
| OIDC | Identity protocol used for federated authentication; trust claims and permissions still matter |
| PAT | Personal access token; a credential with scope/expiry policy |
| Pull request (PR) | Hosted proposal to review/integrate changes |
| RBAC | Role-based access control: permissions assigned through roles |
| Reflog | Local log of recent Git reference movements |
| Remote | Named connection to another Git repository |
| Runner | **GitHub Actions** machine that executes workflow jobs |
| Ruleset | GitHub governance rules applied to selected repositories/refs |
| SBOM | Software bill of materials listing software components |
| Service connection | **Azure DevOps** configured connection/identity to a service |
| Staging area | Proposed Git snapshot, not yet committed |
| WIF | Workload Identity Federation; short-lived identity trust without storing long-lived secret |
| Workflow | GitHub Actions YAML automation definition |

## 🛠️ Final troubleshooting and review

1. Draw the data path from edit to protected release. Mark each identity and permission boundary.
2. Explain one difference between an Actions artifact and an Azure Artifacts feed.
3. Demonstrate a safe recovery path for an unpublished commit versus a published bad commit.
4. Identify a platform quota/feature in your examples and find its current official documentation.
5. Review your capstone logs, fixtures, Git history and artifacts for accidental secrets.
6. For every automated mutation, identify its human owner, approval, rollback and audit record.

## 🔗 Further learning — official sources

### Git and GitHub

- [Git reference](https://git-scm.com/docs)
- [Pro Git book](https://git-scm.com/book/en/v2) — concepts and internals
- [GitHub Docs](https://docs.github.com/)
- [GitHub pull requests](https://docs.github.com/pull-requests)
- [GitHub repositories and access](https://docs.github.com/repositories)
- [About rulesets](https://docs.github.com/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets)
- [GitHub CLI manual](https://cli.github.com/manual/)

### GitHub Actions

- [Actions documentation](https://docs.github.com/actions)
- [Workflow syntax](https://docs.github.com/actions/writing-workflows/workflow-syntax-for-github-actions)
- [Workflow security](https://docs.github.com/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions)
- [OIDC security hardening](https://docs.github.com/actions/security-for-github-actions/security-hardening-for-github-actions/about-security-hardening-with-openid-connect)
- [Actions billing and usage](https://docs.github.com/billing/managing-billing-for-your-products/managing-billing-for-github-actions) — verify current plan/usage terms
- [GitHub Actions limits](https://docs.github.com/actions/learn-github-actions/usage-limits-billing-and-administration) — verify current limits

### Azure DevOps

- [Azure Pipelines documentation](https://learn.microsoft.com/azure/devops/pipelines/)
- [YAML schema](https://learn.microsoft.com/azure/devops/pipelines/yaml-schema/)
- [Agents and pools](https://learn.microsoft.com/azure/devops/pipelines/agents/agents)
- [Approvals and checks](https://learn.microsoft.com/azure/devops/pipelines/process/approvals)
- [Azure service connections](https://learn.microsoft.com/azure/devops/pipelines/library/connect-to-azure)
- [Variable groups and Key Vault](https://learn.microsoft.com/azure/devops/pipelines/library/link-variable-groups-to-key-vaults)
- [Azure Artifacts](https://learn.microsoft.com/azure/devops/artifacts/)

> 🔄 **Keep current:** GitHub and Microsoft update features, quotas, runner/agent images, security plans, retention, API versions and YAML schemas. Use official documentation and organization policy as the source of truth; record the date/version when adopting a production pattern.
