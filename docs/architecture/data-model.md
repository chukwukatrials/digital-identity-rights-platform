# Conceptual Data Model

This is a domain sketch, not a finalized database schema.

## Core entities

- User — authenticated platform account.
- Organization — agency, studio, brand, law firm or estate organization.
- PersonProfile — person whose identity is represented.
- IdentityVerification — method, provider, status, timestamp and reviewer metadata.
- RightsClaim — claimed right or interest, jurisdiction, evidence and status.
- EvidenceRecord — reference, source, date, integrity metadata and access policy.
- RepresentationMandate — representative, represented person, scope, term and authority evidence.
- Deal — counterparties, proposed use, status and commercial terms.
- LicenceRequest — structured request for defined identity use.
- Agreement — template/version, draft versions, execution metadata and secure document reference.
- ConsentRecord — consenting party, scope, purpose, asset/use, timestamp, conditions and status.
- Approval — script, synthetic asset, edit or deliverable review.
- LicensedUse — approved use, term, territory, channels and obligations.
- PaymentObligation — fee/royalty, due date, status and supporting records.
- AuditEvent — actor, action, target, timestamp and integrity metadata.

## Critical distinctions

Identity verification does not prove rights ownership. A rights claim does not prove authority to represent. Representative authority does not automatically authorize every transaction. Consent must be linked to a specific use and legal basis.

## Data design requirements

- Use stable internal IDs; avoid exposing sequential identifiers.
- Store sensitive files in private object storage with short-lived access links.
- Apply tenant and record-level authorization.
- Keep status transitions and reviewer identity auditable.
- Support disputed, expired, withdrawn and revoked records.
- Define retention and deletion behaviour before production.
