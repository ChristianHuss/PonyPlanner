# PonyPlanner Implementation Plan

- **Status:** Lean direction approved; external VPS/account validations are open; no application code has been written
- **Approach:** Dependency-based stages with explicit exit criteria; no calendar estimates
- **Scope:** Server-side NestJS monolith, responsive Web/PWA, PostgreSQL, and one IONOS VPS with initial user operation
- **Architecture baseline:** [SystemArchitecture.md](SystemArchitecture.md)
- **Decision baseline:** [Stage0Baseline.md](Stage0Baseline.md)

## 1. Purpose and implementation principles

This plan converts the lean architecture and unchanged functional requirements into independently reviewable stages. A stage is complete only when its deliverables and exit criteria are satisfied; stage numbers do not represent durations.

Implementation follows these principles:

- The NestJS monolith remains authoritative for domain rules, authorization, and data consistency.
- Server-rendered Handlebars pages and standard forms avoid a separate SPA and native clients.
- Security, privacy, audit, backup, and deletion requirements are designed into every stage.
- Automation focuses on critical domain and security rules; release evidence is risk-based rather than a large formal test program.
- One VPS and simple cron/outbox processing avoid clusters, brokers, and additional managed services.
- Every stage produces demonstrable evidence rather than only completed tasks.

Primary sources:

- [SystemArchitecture.md](SystemArchitecture.md)
- [Stage0Baseline.md](Stage0Baseline.md)
- [SystemRequirements.md](../Requirements/SystemRequirements.md)
- [StakeholderRequirements.md](../Requirements/StakeholderRequirements.md)
- [SystemIntention.md](../Requirements/SystemIntention.md)
- [AcceptanceFixtures.md](../Requirements/AcceptanceFixtures.md)
- [IonosVpsRunbook.md](IonosVpsRunbook.md)

## 2. Roles and accountability

| Role | Accountability |
| --- | --- |
| Product Owner / TSVS | Scope, requirement decisions, acceptance, and pilot sign-off |
| Technical Lead | Lean architecture, technical dependencies, and stage-gate reviews |
| Backend/Web Lead | NestJS modules, Handlebars views, PostgreSQL, transactions, forms, and cron jobs |
| QA Lead | Risk-based traceability, fixtures, smoke tests, and release evidence |
| Security & Privacy Owner | Authorization review, DSGVO controls, deletion workflows, and security sign-off |
| Operations / User | VPS updates, firewall, SSH, secrets, monitoring, backups, restores, and incident handling |
| Optional Technical Partner | Emergency support and specialized reviews only when explicitly engaged |

## 3. Stage overview

| Stage | Name | Primary outcome | Depends on |
| --- | --- | --- | --- |
| 0 | Lean baseline and VPS readiness | Approved lean documents, accounts, and operations preparation | None |
| 1 | Foundation and single-VPS environments | Runnable monolith with CI and backup automation | 0 |
| 2 | Identity, roles, and compliance | Web OIDC, roles, parent links, consent, and authorization | 1 |
| 3 | Pony and planning core | Server-rendered default and effective week planning | 2 |
| 4 | Substitution, special plans, and email | Consistent substitute, holiday, Sunday, and notification workflows | 3 |
| 5 | Content and print reporting | Current content and authorized print-optimized reporting | 4 |
| 6 | Hardening, pilot, and production | Accepted deletion, restore, lean QA, and user-operated release | 5 and operational readiness |

## 4. Detailed stages

### Stage 0 — Lean baseline and VPS readiness

**Status:** Lean direction approved; VPS ordering and external account validations are open.

**Objective:** Finalize the lean baseline and prepare a realistically operable single-VPS environment.

**Work packages:**

1. Align SystemIntention.md, SR-G-02, SR-4.2, UC 4.2, SystemArchitecture.md, and this plan with the server-side monolith, Web/PWA, VPS, and print reporting.
2. Record the 20–30 user expectation and the lean QA/accessibility execution model.
3. Order and configure the IONOS VPS with a confirmed German data center, AVV, suitable resources, firewall, and SSH keys.
4. Configure private IONOS Object Storage, encryption-key management, and lifecycle expiry of at most 30 days.
5. Validate the Auth0 EU web tenant, DPA/SCC/subprocessors, retention/deletion, costs, and a low-volume transactional email provider.
6. Prepare domain/DNS and Caddy TLS, then review the operations runbooks with the user.
7. Mark earlier managed-platform and native-mobile documents as history only.

**Deliverables:**

- [Stage0Baseline.md](Stage0Baseline.md), [SystemArchitecture.md](SystemArchitecture.md), and [IonosVpsRunbook.md](IonosVpsRunbook.md).
- Approved [AcceptanceFixtures.md](../Requirements/AcceptanceFixtures.md) with lean execution guidance.
- Recorded owners and outcomes for VPS, storage, OIDC, email, domain, and operations decisions.

**Exit criteria:**

- [x] Lean platform, reporting, and architecture decisions are recorded.
- [ ] VPS, Object Storage, domain, Auth0, and email decisions have owners and recorded outcomes.
- [ ] The user has reviewed the operations runbooks.
- [x] Acceptance fixtures cover all roles, parent limits, age boundaries, availability rules, and deletion flows with lean execution guidance.
- [x] All architecture and requirement links resolve.

### Stage 1 — Foundation and single-VPS environments

**Objective:** Establish a reproducible monolith foundation with secure defaults and simple operability.

**Work packages:**

1. Create a compact repository structure:

```text
src/modules
src/shared
src/views
src/public
src/jobs
prisma
infrastructure
```

2. Initialize NestJS, Handlebars, PostgreSQL, Prisma migrations, Docker Compose, and Caddy for local development and production.
3. Add the web session adapter and Auth0 discovery configuration without introducing a native mobile flow.
4. Implement the outbox schema, cron entry point, SMTP sandbox, privacy-conscious logging, and basic uptime checks.
5. Establish CI for linting, type checking, unit/integration tests, and build verification.
6. Automate encrypted `pg_dump` exports to Object Storage and document migration, rollback, restore, and incident procedures.

**Deliverables:**

- Buildable NestJS/Handlebars monolith and cron worker.
- Reproducible local and VPS environments with secret injection.
- CI pipeline and automated backup/restore runbooks.

**Exit criteria:**

- [ ] A clean checkout builds and starts locally; the VPS health check passes.
- [ ] CI is green and no secrets or personal payloads appear in logs.
- [ ] A database backup is restored successfully using the documented procedure.
- [ ] Caddy obtains and renews a certificate for the configured domain.

### Stage 2 — Identity, roles, and compliance

**Objective:** Implement the identity and authorization foundation before planning data is exposed.

**Work packages:**

1. Implement user creation and modification with unique usernames, normal forename preference, adult/youth email rules, and admin-only account management.
2. Implement role assignment, rider approval, care partner permissions, trainer and horse expert roles, and combinable oversight grants.
3. Enforce at least one and at most four parents per youth in the same transaction as each modification.
4. Implement versioned DSGVO consent, parent email verification, and consent for children.
5. Add deny-by-default application-service authorization, including the explicit holiday-edit policy; no external policy engine is required.
6. Add append-only audit events and German-language, semantic server-rendered identity forms.
7. Create positive and negative authorization tests for every role, property, ownership rule, and parent link.

**Deliverables:**

- Identity & Access module and permission matrix.
- Server-rendered user administration and verification-email integration.
- Consent and audit records plus authorization test evidence.

**Exit criteria:**

- [ ] Unauthorized and cross-user requests are denied server-side without side effects.
- [ ] Parent minimum/maximum rules and permitted oversight combinations cannot be bypassed.
- [ ] Rider approval is enforced before riding assignments.
- [ ] Verification emails and consent records are persisted and auditable.

### Stage 3 — Pony and planning core

**Objective:** Deliver the central planning model and server-rendered effective week plans.

**Work packages:**

1. Implement pony create, modify, and delete-with-confirmation workflows, including linked-assignment and instruction checks.
2. Implement pony availability, active weekdays, and per-day two-group settings.
3. Create plan, slot, and assignment persistence with historical versions and override references.
4. Implement the Monday-to-Sunday default timetable and Effective Plan Resolver for individual weeks; keep holiday precedence ready for Stage 4.
5. Add pony, service, lesson, and oversight line items, including separate assignments for permitted double groups.
6. Enforce afternoon lessons with at most two groups and up to two lesson times, each with start/end time and trainer.
7. Implement rider and care partner sign-up for `Frühdienst`, `Mittagsdienst`, and `Spätdienst` without fixed times.
8. Implement trainer training sign-up and cancellation with group, rider, time-frame, availability, and group-setting checks.
9. Implement oversight sign-up and cancellation with start/end time and at most one free-riding supervision time per day.
10. Mark current-week overrides and build the corresponding server-rendered views and form endpoints.

**Deliverables:**

- Pony & Content Catalog and Planning modules.
- Effective Plan Resolver and versioned plan persistence.
- Server-rendered planning views and integration tests.

**Exit criteria:**

- [ ] Resolver tests prove individual-week precedence and correct override marking.
- [ ] Monday-to-Sunday, availability, group-limit, lesson-time, and supervision rules pass integration tests.
- [ ] Rider/care partner service sign-up and trainer/oversight sign-up and cancellation pass role, ownership, and availability tests.
- [ ] Pony deletion requires the linked-data check and confirmation.
- [ ] The lightweight plan-read performance smoke test meets the confirmed target.

### Stage 4 — Substitution, special plans, and email

**Objective:** Complete substitute workflows, holiday and Sunday plans, and reliable email notifications.

**Work packages:**

1. Implement the `vacant → substituted → vacant` state machine without an approval state.
2. Allow assigned riders to mark their own assignments as vacant and permitted parent/admin actors to request substitutes according to SR-3.1.1.
3. Implement rider self-sign-up/cancellation and admin/parent child sign-up/cancellation with role and parent-link checks.
4. Apply identical planning permissions to care partners while preserving the formal restriction on sitting on a pony.
5. Add unique constraints, transactions, critical-retry idempotency, and current-plan conflict responses.
6. Notify the original rider by email after every successful substitute sign-up and cancellation, including admin and parent actions for a child.
7. Complete outbox retry, deduplication, delivery-status, cron, and audit handling.
8. Implement admin-initiated holiday plans with start/end dates, default-plan derivation, all-vacant initialization, validity-based override, registered-user view/edit access, and audit events.
9. Implement the rolling three-month Sunday table grouped by month with Date, Rider 1, Rider 2, Casher, and Remarks; enforce one name per position, `vacant` markers, and adult casher verification.
10. Implement permitted rider and parent casher sign-up/cancellation and publish only non-personal static event information.

**Deliverables:**

- Substitution, holiday, and Sunday modules with server-rendered views.
- Email outbox and cron worker with retry evidence.
- Concurrency, permission, holiday-boundary, Sunday-uniqueness, age, and data-exposure tests.

**Exit criteria:**

- [ ] Concurrent attempts produce at most one active substitute assignment, and retries create no duplicates.
- [ ] Cancellation restores `vacant` and notifies the original rider for every supported actor.
- [ ] Holiday precedence and boundaries pass tests in `Europe/Berlin`; edits follow policy and are audited.
- [ ] Sunday positions cannot be double-booked and casher age is verified.
- [ ] No public page or unauthenticated route exposes personal plan data.

### Stage 5 — Content and print reporting

**Objective:** Deliver current-only content and authorized print-optimized reporting without a PDF worker.

**Work packages:**

1. Implement horse-expert editing of general instructions for all ponies and other animals, including cats and chickens.
2. Implement pony-specific instructions for every pony.
3. Implement current checklists for `Frühdienst`, `Mittagsdienst`, and `Spätdienst`; keep them informational and not user-fillable.
4. Enforce current-only storage for instructions, service plans, and checklists while retaining week/holiday history.
5. Implement the trainer's monthly overview as an authorized, print-optimized HTML view using the browser's print function; no PDF worker or file storage is introduced.

**Deliverables:**

- Current-content administration and read views.
- Print template, print CSS, and authorization tests.
- Content-history and role-permission evidence.

**Exit criteria:**

- [ ] Only horse experts can edit content; registered users receive read-only access.
- [ ] No historical instruction, service-plan, or checklist records are created.
- [ ] Print content is correct for the selected month and every view is authorized.
- [ ] Keyboard operation, labels, zoom/reflow, and print layout pass the lean accessibility checklist.

### Stage 6 — Hardening, pilot, and production

**Objective:** Prove the unchanged deletion requirements and lean operability, then release with TSVS users.

**Work packages:**

1. Complete admin-initiated deletion with confirmation, remaining-parent checks, and child deletion only under 18.
2. Complete parent-initiated deletion with the approved German emails, seven-day objection period, automatic deletion, and other-parent notifications.
3. Verify removal of assigned entries from all current and historical plans and send deleted-data notifications.
4. Finalize VPS disk/backup encryption, key management, backup expiry, deletion reapplication, rate limiting, CSRF defenses, security headers, and audit reviews.
5. Execute the RPO/RTO restore test, 20–30 user performance smoke test, lean accessibility review, and security/privacy assessment.
6. Pilot with selected TSVS admins, riders, care partners, parents, trainers, and horse experts; provide German onboarding and user operations guides.
7. Roll out on the single VPS, monitor errors, backups, certificates, cron, and email deliverability, and hand over the runbooks to the user.

**Deliverables:**

- Compliance and security evidence appropriate to the lean scope.
- Restore, performance, accessibility, and pilot reports.
- Production runbooks, monitoring checks, and release records accepted by the user.

**Exit criteria:**

- [ ] Both deletion flows pass age-boundary, email, notification, and historical-cleanup tests.
- [ ] Restore meets the confirmed RPO/RTO, deletion reapplication is proven, and no critical or high security finding remains open.
- [ ] Pilot acceptance criteria are met and no critical production incident is open.
- [ ] The user has accepted operations, monitoring, backup, restore, and incident runbooks.
- [ ] The Product Owner signs off the release and the traceability matrix is complete.

## 5. Requirements traceability

| Stage | Primary requirement references | Required evidence |
| --- | --- | --- |
| 0 | SR-G-02, SR-4.2, and the platform/reporting statements in SystemIntention.md; UC 4.2 | Lean decision log, aligned documents, VPS/runbook preparation, and approved fixtures |
| 1 | SR-G-01, SR-G-02, SR-G-10, SR-G-11, SR-G-12 and architecture sections 2–3 and 10 | Build, CI, VPS, migration, certificate, and restore evidence |
| 2 | SR-G-03 to SR-G-07, SR-1.1, SR-1.3, SR-6.5; UC 1.1 and UC 1.3 | Permission matrix, identity tests, consent, and audit records |
| 3 | SR-G-09, SR-1.4 to SR-1.7.3, SR-2.1, SR-2.1.1, SR-3.4, SR-4.1, SR-4.1.1, SR-4.3, SR-5.1, SR-5.2, SR-C-01; UC 1.4 to UC 1.7, UC 2.1, UC 3.4, UC 4.1, UC 4.3, UC 5.1, UC 5.2 | Resolver, availability, service, training, oversight, and server-rendered planning evidence |
| 4 | SR-G-08, SR-G-08.1, SR-G-09, SR-G-11, SR-1.8, SR-1.9, SR-1.10, SR-2.4, SR-2.5, SR-3.1, SR-3.1.1, SR-3.2, SR-3.2.1, SR-3.3, SR-3.5, SR-6.1 to SR-6.4, SR-C-01, SR-C-02; UC 1.8 to UC 1.10, UC 2.1, UC 2.4, UC 3.1 to UC 3.3, UC 3.5, UC 6.1 to UC 6.4 | Concurrency, email, permission, holiday, Sunday, age, and public-exposure evidence |
| 5 | SR-G-13, SR-2.2, SR-2.3, SR-4.2, SR-7.1 to SR-7.3; UC 2.2, UC 2.3, UC 4.2, UC 7.1 to UC 7.3 | Current-only content, permission, print-layout, and authorization evidence |
| 6 | SR-G-10 to SR-G-16, SR-1.2, SR-6.6 to SR-6.10; UC 1.2 and all release NFRs | Compliance, restore, performance, lean accessibility, pilot, and operational sign-off |

## 6. Risk register

| Risk | Affected stages | Mitigation | Owner |
| --- | --- | --- | --- |
| Single VPS failure | 1, 6 | Off-server encrypted backups and a documented restore to a replacement VPS within the RTO | User |
| User operations are neglected | 1, 6 | Simple runbooks, automated updates and monitoring, and an optional emergency contact | User |
| Backup key loss or restore resurrects deleted data | 1, 6 | Separate key management and mandatory deletion-reapplication tests after every restore | User and Security & Privacy Owner |
| Authorization exposes personal data | 2, 4, 6 | Deny-by-default checks, negative tests, and query scoping | Security & Privacy Owner |
| Duplicate sign-ups or lost updates | 3, 4 | Unique constraints, transactions, and critical-retry idempotency | Backend/Web Lead |
| XSS or CSRF in server-rendered forms | 1–6 | Output encoding, CSRF tokens, validation, and security headers | Backend/Web Lead |
| Delayed OIDC revocation | 2, 6 | Internal disabled/deleted account checks on every request | Backend/Web Lead |
| Scope creep back to native apps or managed stacks | 0–6 | Lean change control and explicit Product Owner approval for new scope | Product Owner |
| Misuse of broad holiday-edit permission | 4, 6 | Explicit policy, audit events, admin guidance, and periodic review | Product Owner and Security & Privacy Owner |
| Accessibility or legal obligations are missed | 3–6 | Basic accessibility checklist and legal review before production | Product Owner and QA Lead |

## 7. Global definition of done

A feature or stage is done only when:

- [ ] Linked SR and UC acceptance criteria have risk-appropriate passing evidence.
- [ ] Code review and all CI checks are green.
- [ ] Negative authorization tests prove that unauthorized actions fail without side effects.
- [ ] Database migrations are backward-compatible and rollback/recovery steps are documented.
- [ ] The lean accessibility checklist is complete for affected views.
- [ ] Architecture, requirement traceability, and operations documentation are updated.
- [ ] Logs and analytics contain no secrets or unnecessary personal data.
- [ ] Required backup, restore, monitoring, and user-operations evidence is attached.
- [ ] Residual risks are recorded and accepted by the Product Owner, user, and Security & Privacy Owner.

## 8. Post-MVP backlog

The following items require a new evaluation and explicit approval after the lean MVP:

- Native mobile applications, push notifications, or offline write synchronization.
- High availability, multiple VPS instances, or multi-region deployment.
- PDF file generation instead of the approved browser print view.
- Formal accessibility certification or a large device lab.
- Advanced analytics, external calendar imports, or additional device integrations.
- Extracting modules or workers into independent services only if measured needs justify it.

## 9. Immediate next actions

1. The user reviews the lean baseline and [IonosVpsRunbook.md](IonosVpsRunbook.md), then orders the VPS, Object Storage, and domain/DNS.
2. The user validates the Auth0 EU web tenant and selects a low-volume transactional email provider.
3. The Technical Lead prepares the Stage 1 repository, CI, and backup automation only after Stage 0 sign-off.
4. The QA Lead applies the fixture catalog risk-based and uses the lean accessibility checklist.
