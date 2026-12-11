# Proposed System Architecture

## Starting approach

Use a modular monolith rather than premature microservices. Keep domain boundaries explicit so services can be separated later if scale and operational needs justify it.

## Logical modules

1. Identity Registry — profiles and verification status.
2. Rights Registry — claims, interests, evidence and chain-of-title records.
3. Authority Registry — representative relationships and delegated powers.
4. Legal Engine — curated clauses, templates, rule packs and review records.
5. Deal Engine — requests, negotiation, counterparties and deal rooms.
6. Consent Engine — purpose-specific permissions and approvals.
7. Licence Lifecycle — executed terms, obligations, expiry and termination.
8. Financial Engine — fees, royalties, invoices and payment status.
9. Creative Approval — scripts, synthetic assets, edits and deliverable approvals.
10. Monitoring & Evidence — reported misuse, evidence and case workflow.
11. Industry API — authenticated integrations and scoped verification responses.

## Shared platform services

- Authentication and authorization.
- Audit/event log.
- Notifications.
- Secure document storage.
- Search with access-control filtering.
- Observability and incident response.

## Architectural constraints

- Enforce authorization at the server and data layer.
- Keep sensitive identity materials separate from general profile data.
- Store document references and metadata; avoid unnecessary raw biometric storage.
- Version legal clauses, rule packs and generated agreement snapshots.
- Preserve provenance for AI-assisted outputs.
- Require human approval for legal conclusions and rights grants.
- Use idempotency for external integrations and payment events.

## Initial deployment

One TypeScript application, one relational database, private object storage and a background job worker are sufficient for the first prototype. Final vendor choices remain open.
