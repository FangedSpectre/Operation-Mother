# Mother threat model — initial draft

| Threat | Impact | Initial mitigation |
|---|---|---|
| Prompt injection from retrieved content | Unauthorized tool use | Treat retrieved text as data; capability checks outside model context |
| Secret leakage in logs or commits | Account compromise | Secret scanning, redaction, no `.env`, runtime secret injection |
| Overbroad agent permissions | Irreversible changes | Deny-by-default, task-scoped grants, short expiry |
| Replay or duplicate execution | Double side effects | Idempotency keys and operation ledger |
| Unverified completion claims | False operational confidence | Evidence-linked status labels and independent checks |
| Provider outage | Lost or partial work | Explicit timeouts, retries only for idempotent operations, dead-letter queue |

## Open questions
- Which actions require two-person approval?
- What is the retention policy for audit records?
- Which data classes are prohibited from external providers?
- How are emergency revocations distributed and verified?
