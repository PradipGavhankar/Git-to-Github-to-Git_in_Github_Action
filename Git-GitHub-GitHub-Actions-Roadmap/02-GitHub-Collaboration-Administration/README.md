# 02 — GitHub collaboration & administration | टीम workflow और governance

> **Platform:** GitHub.com and GitHub Enterprise capabilities can vary by plan, organization settings, and rollout. Confirm current behavior in official docs and your administrator policy.
>
> **Prerequisite:** Module 01; comfortable with branches, commits, remotes, and diffs.

## 1. Organizations, repositories, teams, users, permissions

- **User account:** an individual identity. Organization membership is not the same as repository access.
- **Organization:** shared ownership, policy and billing boundary for repositories and teams.
- **Team:** group used for collaboration and permission assignment; teams can be nested depending on configuration.
- **Repository:** source, settings, issues, pull requests, releases and automation for a project.
- **Permission/RBAC:** grant least privilege through roles and team membership; review inherited/base access and outside collaborators. Avoid broad admin grants for convenience.

Administration workflow: inventory owners → define roles → create team → grant repository access via team → validate with a test identity → record approval and audit evidence → periodically review membership. Removing a user from one team may not remove access granted elsewhere.

### Branch protection and rulesets

Rules protect important branches/tags through controls such as required pull requests, approvals, required status checks, signed commits, linear history, restrictions and bypass permissions. **Branch protection rules** and **repository/organization rulesets** are related governance mechanisms, not identical labels. Evaluate precedence, bypass actors, exceptions, enforcement scope, and plan availability before rollout. Keep at least a documented break-glass path with audit and review.

## 2. Pull request lifecycle

```text
topic branch → draft PR → checks + review → requested changes addressed
             → approval(s) + required checks → merge strategy → release/deploy
```

- **Draft PR:** visible early collaboration; not ready to merge under typical policy.
- **Review types:** comment/review feedback, approval, or request-changes; review rules and required counts vary by repo.
- **CODEOWNERS:** maps paths to owners to request/require appropriate review. The file is not a substitute for permissions, branch rules, or an active owner.
- **Checks:** status checks/check runs from CI, tests, security tools or other integrations; required check names should be stable and owned.
- **Merge strategies:** merge commit preserves branch topology; squash creates one base-branch commit; rebase-and-merge replays commits. Choose policy deliberately and consider signing, audit, and backport needs.

Good PR: small scope, meaningful title/description, linked issue where appropriate, test evidence, risk/rollback note, no secrets, and reviewers who understand affected paths. Author remains accountable for correctness; approval does not transfer that responsibility.

### Lab: review a safe PR

Create a branch in a sandbox, change a documentation sentence, open a draft PR, inspect diff/checks, request a peer review, address feedback in a follow-up commit, and merge using the sandbox policy. Observe which required checks and reviewers are enforced. Do not change a real repository’s protections for this lab.

## 3. Issues, labels, projects, notifications, discussions, releases

- **Issues:** track work, defects, questions; use templates and forms to gather consistent context without requesting secrets.
- **Labels:** taxonomy for triage/priority/type; document meaning and avoid overlapping labels with unclear ownership.
- **Projects:** planning views, fields, automation and cross-repository tracking; current capabilities vary by product/version.
- **Notifications:** configure watches, participation and routing; avoid broad noisy subscriptions that hide actionable alerts.
- **Discussions:** community/team Q&A where enabled; not a private secret channel.
- **Releases:** human-facing release notes/assets associated with a tag. Protect release permissions and verify source/tag provenance.

## 4. Repository standardization and creation automation

Use organization-approved templates or repository creation automation to set defaults: license/docs, CODEOWNERS, issue/PR templates, branch policies, Actions permissions, security features, labels, teams, topics and retention. Treat templates as bootstrap, not continuous policy enforcement: detect drift and remediate through reviewed changes. Prefer API/CLI automation with a dedicated least-privilege identity, idempotency, dry-run, audit, retries, and explicit owner approval.

Safe pseudocode:

```text
INPUT: approved catalog entry {name, owner_team, template, visibility}
validate name and owner authorization
if repo exists: report current state; do not silently overwrite
dry_run = plan_repository + permissions + baseline_policies
require human approval for visibility/permission changes
apply idempotently; record request ID, actor, before/after, result
verify intended team access and required protections
```

## 5. Dashboards, engineering activity, weekly PR reports

Dashboards should answer a specific operational question: which PRs need attention, which checks are failing, what work is aging, or where review capacity is blocked? Use built-in repository/PR/project views and authorized reporting APIs; exact dashboard availability and metrics depend on plan/configuration.

**Useful weekly report measures:** PRs opened/merged/closed, open PR age buckets, time-to-first-review and time-to-merge distributions, review wait time, review load by team, rework/request-changes frequency, failed required checks, and exceptions/bypass events. State scope, time zone, definitions, and exclusions. Segment by repository/team rather than ranking individuals. Metrics are signals, not performance scores: small teams, holidays, bot PRs, and unusually large changes distort simple averages.

| Metric | Definition to publish | Caution |
|---|---|---|
| Time to first review | PR creation to first human review event | Exclude or separately count bot review |
| Time to merge | Creation to merge timestamp for merged PRs | Separate blocked/dependency PRs |
| PR age | Current time minus creation time for open PRs | Show median and buckets, not only mean |
| Check failure rate | PRs with a required check failure / PRs with checks | Re-runs and flaky checks need separate context |

## 🧪 Hands-on lab

In a sandbox organization or personal test repo: configure PR template and CODEOWNERS for `docs/`, create a draft PR, add a label, review check state, merge with the selected strategy, then publish a release on a fictional tag. For administration, produce a permission matrix before granting any access.

## 🛠️ Troubleshooting

- **Unexpected access:** inspect direct, team, inherited/base, outside-collaborator, and organization-wide access paths; remove only after owner review.
- **PR cannot merge:** check unresolved reviews, required check names/results, branch divergence, merge queue/ruleset and bypass policy.
- **CODEOWNERS not requested:** verify file location/syntax, changed path, owner team visibility and whether policy requires approval.
- **Required check missing:** check workflow trigger/permissions, branch context, check name stability and whether the PR came from a fork.
- **Report totals differ:** define query window/time zone, bot filtering, draft handling, state transitions and pagination.

## 🧠 Review questions

1. Why assign repository permissions through teams rather than many individual grants?
2. How are branch protection, rulesets, and CODEOWNERS different?
3. What safety protections belong in repository creation automation?
4. Why should weekly PR metrics not be used as individual productivity rankings?
5. What does a draft PR communicate?
