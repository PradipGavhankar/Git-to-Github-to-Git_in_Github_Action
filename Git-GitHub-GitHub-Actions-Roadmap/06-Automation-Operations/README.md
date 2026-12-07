# 06 — Automation & operations scenarios | Safe automation patterns

> **Scope:** Architecture and sandbox pseudocode, not deploy-ready integrations. Map each step to your approved platform APIs, identity model, retention, privacy and incident policy. GitHub Actions and Azure DevOps are labeled separately where their features differ.
>
> **Prerequisite:** Modules 02–05. Use mock services or a sandbox, and require owners to authorize any real change.

## 0. Shared architecture and safety gates

```text
approved event/schedule
   → authenticate with least-privilege short-lived identity
   → validate request + plan desired changes (dry run)
   → policy checks + idempotency + human approval for sensitive action
   → apply only approved scope
   → verify result + emit sanitized audit record
   → notify owner; retry only safe transient operations
```

For all scenarios: define a service owner, data classification, retention, rate limit, dedupe key, timeout, retry policy and recovery path before rollout. Separate **read** identity from **write** identity. Keep secrets in platform-approved secret stores or use federation. Audit actor, request ID, target, before/after summary, approval, decision, timestamp, result and correlation/run ID—never the secret value.

### Common permission boundary

| Action class | Default automation posture |
|---|---|
| Read inventory/reporting | Narrow read-only API scopes; paginate and respect rate limits |
| Create a draft repository/team/project | Approved template/catalog and owner confirmation; no broad org admin token |
| Change roles, visibility, policies, user lifecycle | Plan first; dual approval or delegated owner review; small scope; rollback plan |
| Deploy, restart, delete, rotate credentials, change quotas | No autonomous action by AI/MCP; explicit human authorization and operational runbook |

## 1. Project, group/team, user, repository and RBAC setup

**Architecture:** request form/catalog → approval and schema validation → idempotent provisioning service/API → organization/team/repository policy → post-change access verification → audit/report. The same desired-state manifest can describe project/team/repo ownership and permission bindings; do not treat membership synchronization as permission-free.

- **Prerequisites:** approved naming/ownership catalog, lifecycle and deprovisioning policy, API documentation, sandbox org, test identities, duplicate detection and an owner-approved RBAC matrix.
- **Permissions:** separate read inventory from narrowly scoped create/update operations. Organization/user/team administration may require elevated owner/admin privileges; grant only through an approved broker with scoped, time-limited access. Do not put an org-owner credential in a repo workflow.
- **Workflow:** validate requester/owner → dry-run diff → review team and repository grants → approve → create or update idempotently → verify membership/inheritance and protections → notify owner.
- **Failure handling:** distinguish already-exists from partial failure; resume safely with idempotency key; compensate only with explicit approval; open a tracked request for orphaned resources.
- **Audit/logging:** request ID, requester, approver, actor identity, target IDs, before/after permission summary, API result and verification timestamp. Avoid exporting private user attributes.
- **Security:** default-private or approved visibility, no broad default teams, no implicit admin, periodic access review, protected break-glass and recorded exceptions.
- **Safe lab / pseudocode:**

```text
request = fixture("project-demo", team="demo-maintainers", repo="sample-repo")
assert requester_is_owner(request)
plan = compare_catalog_to_sandbox(request)
print(redacted(plan))
require_approval_if(permission_or_visibility_changes(plan))
apply_to_mock_directory(plan, idempotency_key=request.id)
assert mock_access_check("demo-maintainers", "sample-repo") == "write"
```

## 2. Repository creation automation

**Architecture:** validated request → approved repository template → API/CLI provisioner → baseline controls → team access → smoke check. This can be triggered by an internal portal rather than a general repository workflow.

- **Prerequisites:** supported API/CLI, standard template, desired visibility, owning team, license/README policy, CODEOWNERS, branch protection/rulesets, Actions/security defaults, retention, logging and deletion lifecycle.
- **Permissions:** repository creation scope only; separate policy/permission-management grant if required. GitHub fine-grained token/app permissions or Azure DevOps project-scoped identity differ—select current documented scopes, never use a personal broad PAT by default.
- **Workflow:** check name/owner → detect duplicate → produce plan → owner approval → create once → apply team grants/settings → verify branch rules, workflow permissions and default branch.
- **Failure handling:** use idempotency/reconciliation; report partial state, avoid silently making an existing private repo public, and retry only rate-limited/transient API requests with backoff.
- **Audit/logging:** request, template/version, actor, repo ID, visibility, policy results, team bindings, run correlation and errors.
- **Security:** no secret-bearing example repo; protect template changes; prevent untrusted request fields from becoming shell commands or API scopes.
- **Safe lab:** provision a private sandbox repo from a fictional template with read-only-by-default Actions permissions. Test duplicate request and simulate policy-application failure; verify the result is visible and recoverable.

## 3. PR checker using an AI agent — human review and safeguards

**Architecture:** PR event → isolated read-only checker → bounded diff/context retrieval → advisory findings with evidence → human review/normal checks → human-authorized merge. An AI agent can summarize, classify or suggest; it must not be the sole approver.

- **Prerequisites:** written scope, supported model/provider policy, data-retention review, prompt-injection testing, allowed file/path limits, output schema, evaluation set, human reviewer and off switch.
- **Permissions:** read PR diff/check metadata only; no contents write, merge, issue/label mutation or secret access by default. GitHub Actions `pull_request` workflows should not receive privileged credentials for untrusted code. Do not solve fork restrictions by moving execution into a privileged event that checks out/runs PR code.
- **Workflow:** sanitize bounded inputs → treat PR text and repository content as untrusted → request findings with file/line evidence and uncertainty → validate output schema/paths → publish clearly labeled advisory comment/check → human verifies → existing required checks and policy gate merge.
- **Failure handling:** fail closed with “AI check unavailable” rather than success-shaped approval; time out, dedupe comments per commit, retain minimal evidence, allow human escalation and disable rapidly if unsafe.
- **Audit/logging:** model/version/config, source commit, prompt-template version, requested scope, latency/error, sanitized response, human disposition. Avoid storing full private source externally unless explicitly approved.
- **Security:** no agent-generated command execution, no secrets in context, defend against prompt injection, protect provider credentials, test false positives/negatives, and never permit autonomous approval/merge.
- **Safe lab / pseudocode:**

```text
diff = mock_diff(max_files=10, max_bytes=20000)
findings = advisory_agent(read_only=True, secrets=[], input=mark_untrusted(diff))
assert findings contain only {severity, path, line, evidence, suggestion}
if provider_failed or output_invalid:
    report("advisory unavailable; human review required")
else:
    post_advisory_for_human_review(findings)
```

## 4. Pipeline failure notification, root-cause analysis and ServiceNow ticket

**Architecture:** pipeline event/webhook → sanitizer/deduper → deterministic run metadata + bounded RCA hints → notification and ServiceNow incident/task adapter → owning team triage. AI may summarize evidence but must not invent a confirmed root cause or create a priority-1 incident without policy authorization.

- **Prerequisites:** event/API access, incident classification, assignment groups, ServiceNow test instance, dedupe/update rules, on-call mapping, approved log retention and ticket templates.
- **Permissions:** read pipeline metadata/log excerpts; ticket integration may create/update only records in an approved category/table. Store connector credentials in a vault or use approved federation; never grant arbitrary ticket administration.
- **Workflow:** detect failed terminal run → collect run ID, failed step, timestamp, commit, sanitized error code → dedupe by pipeline/ref/failure window → attach evidence links and hypotheses marked unconfirmed → create/update ticket per policy → notify owner → close/resolve only after verified recovery.
- **Failure handling:** if ticket API unavailable, retry with bounded exponential backoff/idempotency and alert fallback channel; do not lose the event. If RCA is uncertain, say so and assign human investigation.
- **Audit/logging:** event ID, source run URL/ID, ticket number, classification rule, payload hash/reference, retries, identity, assignment and final disposition. Exclude secrets, full environment dumps and sensitive logs.
- **Security:** validate webhook signatures, protect against replay, minimize text, sanitize HTML/markdown, restrict ticket visibility and prevent log injection.
- **Safe lab:** feed a fake failed-run JSON fixture to a mock ServiceNow endpoint; test duplicate delivery, malformed payload and endpoint outage. Create no production tickets.

## 5. Pipeline monitoring and dashboards

**Architecture:** authorized pipeline/run APIs + runner/agent health telemetry → normalization/time-window store → threshold/SLO queries → team dashboard and deduplicated alerts.

- **Prerequisites:** metric definitions, data owner, API pagination, time zone, retention, known quotas and dashboard access model.
- **Permissions:** read-only monitoring identity; separate alert delivery permission. Never give dashboards pipeline mutation or deploy rights.
- **Workflow:** ingest workflow/pipeline status, queue delay, duration, retries, failure reason, environment approvals, artifact age, runner availability and plan parallelism → calculate trend and alert on actionable thresholds → link to source run.
- **Failure handling:** expose stale-data/collector errors; handle API rate limits and gaps. Do not display “healthy” when telemetry is missing; mark data freshness.
- **Audit/logging:** query version, time window, freshness, data sources, alert decision and recipient; filter sensitive repo names if needed.
- **Security:** role-based dashboard access, aggregation/minimization, retention, no secret-bearing logs or unnecessary individual leaderboards.
- **Safe lab:** generate a static set of ten fictional run events, compute pass/fail, median duration and queue age, then simulate stale ingestion and confirm the dashboard flags unknown data.

## 6. Self-healing scenarios using MCP — human oversight required

**Architecture:** monitor → incident classifier → read-only MCP tools for evidence → proposed remediation plan → policy/approval checkpoint → narrowly scoped executor → post-check/rollback record. MCP is a tool interface, not an authorization or safety guarantee.

- **Prerequisites:** tool inventory/schema review, trusted server/operator identity, allowlisted resources/actions, threat model, sandbox, explicit approval UX, rollback and emergency stop.
- **Permissions:** start read-only. Separate approval service and executor identity. No agent-held broad admin credential; bind each approved action to exact target, arguments, expiration and request ID.
- **Workflow:** detect → gather read-only state → propose one bounded action with expected effect/risk → human approves exact plan → executor revalidates current state and authorization → apply → verify result → stop if drift from plan.
- **Failure handling:** default to no action on ambiguous state, stale approval, tool mismatch, timeout or partial success. Preserve evidence and hand off to operator.
- **Audit/logging:** MCP tool/version, request/response references, caller, model/agent version, proposed vs approved arguments, approver, executor, target, result and verification.
- **Security:** defend against prompt injection/tool poisoning, constrain network and tool scopes, scrub secrets, prevent command/path traversal, enforce immutable policy outside the model. Never permit unreviewed deletes, user/role changes, credential rotation, production deploys or incident severity changes.
- **Safe lab:** mock a stopped sandbox runner. Agent may inspect status and draft a restart plan; human approves a fixed mock target; mock executor verifies exact target and records outcome. No real infrastructure mutation.

## 7. Agent reports: disk utilization

**Architecture:** scheduled read-only agent/runner probe → normalized disk/inode metrics with host identity → threshold/forecast → owner report/ticket; no automatic deletion.

- **Prerequisites:** approved host inventory, sampling interval, mount exclusions, thresholds, owner map and privacy/retention.
- **Permissions:** read-only OS metrics; reporting identity only. Disk write/delete permissions are not needed.
- **Workflow:** collect total/free bytes and inode use per approved mount → exclude ephemeral/secret paths → calculate utilization and trend → report host alias, timestamp, metric and runbook link.
- **Failure handling:** missing/stale host data is “unknown,” not zero; retry collection with bounds and notify owner on sustained loss.
- **Audit/logging:** agent version, host inventory version, sample timestamp, sanitized measurements and threshold decision.
- **Security:** do not report directory names or file contents; restrict host identifiers; protect telemetry transport.
- **Safe lab:** report `df` output from a disposable container or generated fixture, without running cleanup commands. Confirm stale data renders unknown.

## 8. Near-expiry service-principal / credential notifications

**Architecture:** read-only identity inventory → expiry metadata normalization → policy scheduler → owner notifications/tickets; rotation is a separate, approved workflow.

- **Prerequisites:** authorized directory metadata API, registered owners, expiry timezone/precision, notification channels and credential rotation runbook.
- **Permissions:** metadata-only read scope; no ability to retrieve secret material or reset credentials. A separate rotation process uses approval and just-in-time identity.
- **Workflow:** retrieve object ID, credential key ID, expiry date, owner and status; compare to schedule; dedupe by object/key/stage; notify/ticket owner.
- **Failure handling:** missing expiry or owner is an explicit data-quality alert; API outage marks data stale, does not suppress imminent alerts.
- **Audit/logging:** object aliases/IDs permitted by policy, key ID, expiry timestamp, calculation version, notification and ticket outcome—never credential value.
- **Security:** metadata-only endpoint, narrow directory role, encrypted transport, restricted reports, no credential export.
- **Safe lab:** seed a local fixture with fictional object/key IDs and future expiry dates; test each notification boundary without calling a directory API.

## 9. PAT/token expiry monitoring

**Architecture:** approved inventory of token owner, token ID/fingerprint and expiry metadata → scheduler → deduped owner alert and escalation. Do not attempt to enumerate or retrieve token values.

- **Prerequisites:** token inventory policy, platform support for expiry metadata, owner/contact source, approved admin/read API and expiry alert cadence.
- **Permissions:** read token metadata only, scoped to approved organization/tenant; no token-value read permission. User-owned tokens may not be visible to organization admins depending on platform.
- **Workflow:** ingest metadata via supported API/export → normalize UTC expiry → warn/escalate → record owner acknowledgement → report unresolved/unknown metadata.
- **Failure handling:** distinguish “no expiry metadata” from “no expiry”; track connector freshness and platform API limitations.
- **Audit/logging:** token ID/fingerprint only if policy permits, owner, expiry, state, source timestamp and notification references. Do not include token value in log, ticket, email or command line.
- **Security:** use supported PAT policies/SSO/short-lived app credentials; rotate/revoke through approved owner flow. Store monitor credential in approved vault/federation, not another PAT long-lived by default.
- **Safe lab:** synthetic inventory with `token-demo-01` and dates; validate dedupe and message rendering. Never create a live token to test expiry alerts.

## 10. Parallel-job limit and time-limit monitoring/automation

**Architecture:** read-only usage/queue/run telemetry → compare with verified plan-specific limits and configured timeout → alert/forecast → approved capacity or workflow configuration change.

- **Prerequisites:** current entitlement/limit source, run/job telemetry, service owner, alert threshold, time-limit definitions and operational change process.
- **Permissions:** read usage/queue data; separate change permission under ticket/approval. Do not scrape or infer plan limits from undocumented behavior.
- **Workflow:** query queue age and concurrent jobs → compare against documented limits → alert if sustained saturation or timeout trend → propose matrix/concurrency/timeout/runner changes → approve and apply change through reviewed configuration.
- **Failure handling:** mark metric unknown if entitlement endpoint unavailable; avoid auto-reducing job timeouts to force green or dropping required checks. Tune only with test evidence.
- **Audit/logging:** plan/limit source and check date, query window, threshold, proposed change, approver, config PR and outcome.
- **Security:** avoid exposing billing/organization metadata to broad audiences; changes cannot weaken mandatory checks or security controls.
- **Safe lab:** use fictional limit and generated queue events; verify alert at threshold and no alert when data freshness expires.

## 11. Weekly PR reports

**Architecture:** scheduled read-only GitHub or Azure DevOps API query → documented metric calculations → aggregate by repository/team → report to restricted audience with links to source items.

- **Prerequisites:** reporting scope, authorized API, bot/draft/exclusion policy, week boundary/timezone, metric definitions, recipient list and retention.
- **Permissions:** read-only PR/review/status metadata. GitHub Actions can use a minimally scoped token; Azure DevOps uses a separate identity/API scope. No merge or write permissions required.
- **Workflow:** retrieve all pages → filter time window and states → calculate volume/age/review latency/check outcome distributions → compare with prior period cautiously → publish summary and blocked-item links.
- **Failure handling:** detect incomplete pagination, rate limit and stale data; publish “report incomplete” rather than partial-success totals.
- **Audit/logging:** query time/window, repo scope, API version, record count, exclusions, report run ID and publication destination.
- **Security:** avoid exposing private repo details broadly, minimize user-level data, anonymize/aggregate where appropriate, and never rank individuals by raw PR count.
- **Safe lab:** calculate metrics from a hand-written fixture of fictional PRs; include a draft, bot, merged and open item to verify exclusions and age buckets.

## 🧠 Review questions

1. Why should “self-healing” begin read-only and use an external approval boundary?
2. Which identity should read a token’s expiry metadata, and why should it never see token contents?
3. What makes an alert/report idempotent under duplicate webhooks?
4. Why is stale telemetry not equivalent to a healthy system?
5. Which scenarios require a separate approval before mutation?
