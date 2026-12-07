# 07 — Credential expiry alert & escalation policy

> 🔐 **Configurable example:** the cadence below is the requested policy shape, not a platform default. Confirm legal, security, service-owner and incident-management requirements before adopting.
>
> **Prerequisite:** Module 06; use synthetic expiry records in the lab. Never include a real credential or secret value.

## 1. Exact example schedule

Define `T_expiry` as the authoritative UTC expiry timestamp and `T_deadline` as the approved unresolved deadline for the credential/service. Compute elapsed calendar duration consistently; choose calendar-day vs exact-hour semantics with the policy owner and document it.

| When | Required action |
|---|---|
| **30 days before expiry** | Notify the credential owner and service owner |
| **15 days before expiry** | Automatically create a ticket, if one is not already open for this credential/expiry cycle |
| **7 days before expiry** | Notify three times per day |
| **2 days before expiry** | Notify every hour |
| **If still unresolved at the defined deadline** | Raise a **P1 ticket in Helix** |

The policy owner must define the deadline explicitly (for example, expiry time or an earlier service-specific cutoff), what “unresolved” means, Helix assignment group/service mapping, and whether P1 creation updates an existing ticket or creates a linked escalation. This example does not invent a deadline or imply that expiry itself automatically means P1.

## 2. Safe architecture and implementation

```text
metadata-only inventory (identity/key ID/owner/expiry)
   → UTC normalization + data freshness check
   → policy evaluator (versioned schedule + business calendar)
   → dedupe/idempotency ledger
   → notification and ticket adapters
   → owner acknowledgement/resolution state
   → audit record + daily exception report
```

**Prerequisites:** supported metadata source, owner/service catalog, approved notification channels, ticket sandbox/API, Helix classification and P1 process, defined calendar/timezone rules, delivery retry policy, on-call/escalation ownership, retention and privacy review.

**Permissions:** inventory identity may read only identity/credential metadata; it must not retrieve credential material. Notification identity can send to approved recipients only. Ticket identity can create/update only the intended ticket types/assignment group. Helix P1 integration should use a separate approved connector and explicit policy check. Rotation/revocation is a separate, human-approved workflow.

**Workflow:**

1. Collect only non-secret fields: credential/object ID or approved alias, key ID/fingerprint where permitted, service, owner, expiry timestamp, status, source timestamp.
2. Validate ownership, expiry format, inventory freshness and source. If missing/ambiguous, open a data-quality escalation instead of silently treating the credential as safe.
3. Convert timestamps to UTC; compute schedule events with a versioned policy and record the time-zone/calendar used for user-facing messages.
4. Generate deterministic dedupe key, e.g. `credential-alias + key-id + expiry-cycle + policy-stage`; do not use credential value.
5. Send the scheduled notification or create/update ticket; honor quiet hours for ordinary notifications, not a documented critical escalation.
6. Retry transient delivery errors with bounded backoff and idempotency. Alert the integration owner if delivery remains blocked.
7. Recheck resolution/rotation state from authoritative metadata. Stop reminders only on verified completion or approved exception; never infer completion from an email response alone.
8. At `T_deadline`, if still unresolved under the documented definition, create or escalate to a P1 Helix ticket and notify the responsible on-call/owner.
9. Record sanitized evidence and close the escalation only after verified rotation/revocation or approved risk acceptance.

### Evaluator pseudocode (not production code)

```text
for item in metadata_inventory:
    if source_is_stale(item) or owner_missing(item):
        create_data_quality_alert(item.alias)
        continue

    expiry_utc = normalize_to_utc(item.expiry)
    state = resolution_state(item.alias, item.key_id, expiry_utc)

    if state.verified_resolved:
        record_suppressed_reminder(reason="verified_resolved")
        continue

    stage = policy_stage(now_utc, expiry_utc, policy_version)
    key = dedupe_key(item.alias, item.key_id, expiry_utc, stage)

    if stage == "30d":
        notify_once(key, owners(item))
    elif stage == "15d":
        create_ticket_once(key, owner_group(item))
    elif stage == "7d":
        notify_at_three_scheduled_slots_per_local_day(key, owners(item))
    elif stage == "2d":
        notify_at_most_once_per_hour(key, on_call_and_owners(item))

    if now_utc >= defined_deadline(item) and not state.verified_resolved:
        escalate_helix_p1_once(dedupe_key(item, "deadline-p1"))
```

The sample uses abstract adapters and a policy stage; it is **pseudocode**, not directly executable. Production implementation must handle missed runs by evaluating all due schedule slots without sending an uncontrolled burst.

## 3. Policy details that prevent unsafe or noisy alerts

### Deduplication

- One active ticket per credential/key and expiry cycle, linked to subsequent reminder events.
- Idempotency keys should be stable across retries and include policy stage and schedule slot.
- On rescheduling/renewal, close or supersede the old cycle only after authoritative metadata confirms the new expiry.
- Prevent duplicate Helix P1 tickets with a unique correlation key; update existing ticket per Helix policy.

### Quiet hours, time zones, daylight saving

- Store timestamps in UTC; present local time with IANA zone, e.g. `America/Los_Angeles`, not a fixed `UTC-8` offset.
- Define each owner's time zone and fallback on-call zone. Daylight-saving transitions can create missing/repeated local times; schedule against UTC and test both transitions.
- At 7-day stage, schedule three explicit notification slots per local day; define slots in configuration and honor quiet hours by deferring routine reminders within the stage window.
- At 2-day stage, notify hourly in UTC, then apply an explicit critical-notification policy for quiet hours. Do not accidentally suppress deadline/P1 escalation.
- Avoid catch-up floods after downtime: send one concise missed-window summary and continue at the next scheduled slot.

### Retries and false positives

- Retry network/timeouts and rate limits with bounded exponential backoff, jitter, and idempotency; do not retry permanent authorization/validation failures forever.
- Respect API `Retry-After`, ticket limits and notification provider quotas.
- Validate expiry source, revoked/rotated state, duplicate credential records, clock skew and metadata freshness.
- Mark uncertain records as **needs verification**, not “expired” or “safe.” Provide a human correction path and retain who changed metadata.

### Ownership, audit, storage, and disclosure prevention

- Maintain primary owner, backup/service owner, escalation manager, platform integration owner, Helix assignment group, and out-of-hours route.
- Store tokens/connector credentials only in an approved vault or federated identity system. Never include any secret value in the inventory, example, ticket, email, logs, metrics, or prompt.
- Keep PII and credential identifiers to the minimum approved form; use aliases where possible. Restrict reports/tickets and set retention.
- Audit policy version, source snapshot timestamp, expiry metadata reference, timezone calculation, dedupe key, message/ticket IDs, attempt/response code, actor, approval and resolution verification.
- Notifications should say what credential alias/service needs rotation, the expiry timestamp/time zone, owner, required action and secure runbook link—never a token, secret, private key or full credential-bearing URL.

## 4. Lab: test policy without credentials

Use a local fixture with only synthetic fields:

```json
{
  "credential_alias": "demo-build-identity",
  "key_id": "key-demo-017",
  "owner": "team-sample",
  "expires_at_utc": "2030-10-30T12:00:00Z",
  "status": "active"
}
```

1. Inject a fixed test clock at 31, 30, 15, 7 and 2 days before expiry, then at the configured deadline.
2. Assert exactly one 30-day notification and one 15-day ticket per expiry cycle.
3. Assert three notifications per configured local day in the 7-day stage and no more than one per UTC hour in the 2-day stage.
4. Replay the same scheduled event twice; assert idempotency.
5. Mark metadata stale, owner missing, or key rotated; assert data-quality escalation or verified suppression, not false “success.”
6. Simulate notification and ticket API outages; verify bounded retries, no duplicate ticket, and integration-owner alert.
7. Test a daylight-saving transition and a quiet-hours window with synthetic timestamps.

No live directory, ServiceNow, Helix, email, or credential API is needed for this lab.

## 🧠 Review questions

1. What exact policy facts must be defined before the “deadline” escalation can run?
2. Why dedupe on credential metadata and expiry cycle instead of the secret value?
3. How do you handle a missed three-times-daily notification window after an outage?
4. What is the correct state when inventory data is stale?
5. Which permissions should the monitoring identity never have?
6. How do you avoid both quiet-hours alert suppression and overnight alert floods?
