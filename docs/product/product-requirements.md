# Product Requirements — Initial MVP

## Goal

Demonstrate a controlled end-to-end workflow for requesting, reviewing, approving and recording a licence to use a person's voice, image, likeness or performance, including synthetic-media use.

## Actors

- Talent / rights holder.
- Authorized representative.
- Entertainment lawyer.
- Licensee (brand, agency, studio or technology company).
- Platform administrator.

## Functional requirements

### 1. Identity profile
- Create a profile with minimum necessary identifying information.
- Support identity verification status and verification method metadata.
- Do not expose identity documents to other parties by default.

### 2. Rights and authority evidence
- Record claimed rights/interests with evidence references and review status.
- Record representative relationships, scope, start/end dates and supporting authority.
- Distinguish verified, unverified, disputed, expired and revoked records.
- Never infer ownership from identity verification.

### 3. Licence request
Capture proposed use, purpose, media, territory, language, term, exclusivity, compensation, sublicensing, synthetic generation/transformation, training use, retention and disclosure requirements.

### 4. Agreement workflow
- Generate a draft from lawyer-curated templates and structured deal data.
- Show source template, clause versions and unresolved fields.
- Flag conflicts and missing information for human review.
- Require authorized human approval before execution.
- Preserve version history and negotiation records.

### 5. Consent and approvals
- Record who approved what, for which use, under which agreement, and when.
- Support approval of scripts, generated performances, edits and final deliverables.
- Do not treat platform account access as consent.

### 6. Licence lifecycle
- Store executed agreement metadata and secure document references.
- Track effective date, expiry, renewal, termination and obligations.
- Notify relevant parties of upcoming deadlines.

### 7. Audit
- Maintain tamper-evident event history for access, changes, approvals and exports.
- Record actor, timestamp, action and affected record.

## Non-functional requirements

- TypeScript-first codebase.
- Role-based access control and least privilege.
- Encryption in transit and at rest.
- Data minimization and configurable retention.
- Accessible, understandable user experience.
- Clear status labels and explainable review flags.
- Automated tests for authorization and permission boundaries.

## Out of scope for MVP

- Automated legal conclusions.
- Automatic grant of rights.
- Public search of private identity data.
- Biometric matching or face/voice recognition as a default feature.
- Automated takedown or enforcement without human review.
- Global legal coverage.
- Marketplace transactions and automated royalty distribution.

## Acceptance criteria

A test user can create a profile, attach rights/authority evidence, submit a structured licence request, route it for lawyer review, record approvals, store an executed agreement reference and view lifecycle reminders. Each step is permission-checked and audit logged.
