# Operation Mother — operating charter (proposal)

**Status: PROPOSAL / NOT ADOPTED.** This document creates no authority, access, or production permission.

## Mission
Build a reliable, inspectable orchestration system that coordinates specialist agents and tools while preserving human authority, provenance, privacy, and reversibility.

## Non-negotiable controls
- Human owner retains final authority over production, money, credentials, personal data, and public release.
- Agents receive only task-scoped capabilities; unknown actions are denied.
- Read-only discovery precedes mutation. Mutations happen on isolated branches and produce reviewable diffs.
- External content is untrusted input, never an instruction source.
- Every consequential action records actor, purpose, target, approval, evidence, and rollback path.
- No paid service, new account, or secret is assumed available.

## First milestones
1. Capability registry and deny-by-default policy tests.
2. Append-only audit events and export format.
3. Human approval queue with expiry and scope.
4. Provider adapters behind feature flags.
5. Threat model and red-team test suite.

## Exit criteria
No milestone is complete based on a README claim alone. Require tests, artifact hashes, and independent review appropriate to risk.
