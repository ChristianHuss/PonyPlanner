# PonyPlanner Implementation Plan

- **Status:** Proposed
- **Approach:** Dependency-based stages with explicit exit criteria; no calendar estimates
- **Scope:** React web application, Flutter applications for Android and iOS, shared NestJS backend, PostgreSQL, and asynchronous workers
- **Architecture baseline:** [SystemArchitecture.md](SystemArchitecture.md)

## 1. Purpose and implementation principles

This plan converts the approved architecture and system requirements into independently reviewable stages. A stage is complete only when its deliverables and exit criteria are satisfied; stage numbers do not represent durations.

Implementation follows these principles:

- The backend remains authoritative for domain rules, authorization, and data consistency.
- Features are delivered as vertical slices with API, tests, documentation, and accessibility included.
- Security, privacy, and audit requirements are designed into every stage.
- Web and Flutter clients share OpenAPI contracts, not domain logic.
- Mobile is online-first; offline write synchronization is not part of the MVP.
- Every stage produces demonstrable evidence rather than only completed tasks.

Primary sources:

- [SystemArchitecture.md](SystemArchitecture.md)
- [SystemRequirements.md](../Requirements/SystemRequirements.md)
- [StakeholderRequirements.md](../Requirements/StakeholderRequirements.md)
- [SystemIntention.md](../Requirements/SystemIntention.md)

## 2. Roles and accountability

| Role | Accountability |
| --- | --- |
| Product Owner | Scope, requirement decisions, acceptance, and pilot sign-off |
| Technical Lead | Architecture, technical dependencies, and stage-gate reviews |
| Backend Lead | NestJS modules, PostgreSQL, API contracts, transactions, and workers |
| Web Lead | React application, accessibility, and web end-to-end tests |
| Mobile Lead | Flutter application, secure storage, push integration, and store releases |
| QA Lead | Traceability, test strategy, fixtures, and release evidence |
| Security & Privacy Owner | Authorization review, DSGVO controls, deletion workflows, and security sign-off |
| Operations Lead | Environments, deployment, monitoring, backups, restores, and runbooks |

## 3. Stage overview

| Stage | Name | Primary outcome | Depends on |
| --- | --- | --- | --- |
| 0 | Requirements and architecture baseline | Contradiction-free scope and confirmed operating decisions | None |
| 1 | Foundation and environments | Runnable full-stack foundation with CI and operable infrastructure | 0 |
| 2 | Identity, roles, and compliance | Secure user, role, parent, consent, and authorization model | 1 |
| 3 | Pony and planning core | Default and effective week planning | 2 |
| 4 | Substitution and notifications | Consistent vacant/substituted workflows with notifications | 3 |
| 5 | Holiday and Sunday plans | Special-plan overrides and Sunday registration | 4 |
| 6 | Content and reporting | Current content, checklists, and PDF reporting | 4; can run parallel to 5 |
| 7 | Flutter mobile MVP | Android and iOS member application | 5 and 6 |
| 8 | Hardening, pilot, and production rollout | Accepted, operable production release | 7 and all compliance evidence |

Stages may overlap only when their dependencies allow it. In particular, Flutter foundation work may begin in Stage 1, but mobile feature implementation waits for stable APIs from Stages 4–6.

## 4. Detailed stages

### Stage 0 — Requirements and architecture baseline

**Objective:** Remove contradictions and confirm all decisions that could otherwise cause rework.

**Work packages:**

1. Update [SystemIntention.md](../Requirements/SystemIntention.md) and SR-G-02 in [SystemRequirements.md](../Requirements/SystemRequirements.md) so that both web and Flutter mobile applications are in scope; remove the obsolete native-app exclusion.
2. Record the Flutter decision and links to [SystemArchitecture.md](SystemArchitecture.md) in the requirements traceability matrix.
3. Select the OIDC provider and confirm hosting region, data-processing agreements, and identity-subject mapping.
4. Confirm RPO/RTO, performance targets, backup expiry and deletion procedures, support ownership, and mobile minimum-version policy.
5. Prepare Apple and Google developer accounts, signing responsibilities, store privacy declarations, and release ownership.
6. Approve acceptance fixtures for roles, ages, parent links, ponies, availability, plans, and deletion cases.

**Deliverables:**

- Aligned requirement documents and architecture decision record.
- Confirmed provider and operations decision log.
- Requirements traceability matrix and approved acceptance fixtures.
- Store, signing, support, and backup ownership assignments.

**Exit criteria:**

- [ ] No requirement still excludes the Flutter mobile application.
- [ ] All architecture and requirement links resolve.
- [ ] Every open operational decision has an owner and a recorded outcome.
- [ ] Acceptance fixtures cover all roles, parent limits, age boundaries, availability rules, and deletion flows.

### Stage 1 — Foundation and environments

**Objective:** Establish a reproducible full-stack foundation with secure defaults and operable CI/CD.

**Work packages:**

1. Create the initial repository structure:

```text
apps/web
apps/mobile
services/api
services/worker
packages/contracts
packages/shared
infrastructure
```

2. Initialize NestJS modules, React/Vite, Flutter with Riverpod and go_router, PostgreSQL, and Prisma migrations.
3. Configure development, test, and production-like environments with Caddy, TLS, Docker Compose, and secret injection.
4. Integrate the selected OIDC provider, web BFF session handling, mobile PKCE discovery, and API authentication adapters.
5. Create the `/api/v1` OpenAPI baseline, generated contract types, validation conventions, and error model.
6. Implement the outbox schema, worker skeleton, SMTP sandbox, structured logging without personal payloads, and uptime metrics.
7. Establish CI for linting, type checking, `dart analyze`, unit tests, contract tests, and build verification.
8. Document migration, rollback, backup, restore, and incident procedures.

**Deliverables:**

- Buildable web, API, worker, and Flutter foundations.
- Reproducible environments and secret-management process.
- CI pipeline and OpenAPI contract baseline.
- Migration, backup, restore, and incident runbooks.

**Exit criteria:**

- [ ] A clean checkout builds and starts in the development environment.
- [ ] Web and Flutter shells build successfully; API health checks pass.
- [ ] CI is green and no secrets or personal payloads appear in logs.
- [ ] A database backup is restored successfully using the documented procedure.

### Stage 2 — Identity, roles, and compliance

**Objective:** Implement the complete identity and authorization foundation before planning data is exposed.

**Work packages:**

1. Implement user creation and modification with unique usernames, normal forename preference, adult/youth email rules, and admin-only account management.
2. Implement role assignment, rider approval, care partner permissions, trainer and horse expert roles, and combinable oversight grants.
3. Enforce parent-child eligibility, at least one parent per youth, and the maximum of four parents per youth in the same transaction as each modification.
4. Implement versioned DSGVO consent, parent email verification, and consent for children.
5. Build the central RBAC/ABAC policy engine with deny-by-default behavior and explicit holiday-edit policy support.
6. Add append-only audit events and German-language, accessible identity screens.
7. Create positive and negative authorization tests for every role, property, ownership rule, and parent link.

**Deliverables:**

- Identity & Access module and policy matrix.
- User administration web screens and verification-email integration through the outbox.
- Consent and audit records.
- Authorization and parent-constraint test suites.

**Exit criteria:**

- [ ] Unauthorized and cross-user requests are denied server-side.
- [ ] Parent minimum/maximum rules and permitted oversight combinations cannot be bypassed.
- [ ] Rider approval is enforced before riding assignments.
- [ ] Verification emails and consent records are persisted and auditable.

### Stage 3 — Pony and planning core

**Objective:** Deliver the central planning model and the first effective week plans.

**Work packages:**

1. Implement pony create, modify, and delete-with-confirmation workflows, including linked-assignment and instruction checks.
2. Implement pony availability, active weekdays, and per-day two-group settings.
3. Create plan, slot, and assignment persistence with historical versions and override references.
4. Implement the default timetable from Monday to Sunday and the Effective Plan Resolver for individual weeks over the default template; keep the holiday precedence hook ready for Stage 5.
5. Add pony, service, lesson, and oversight line items, including separate assignments for permitted double groups.
6. Enforce afternoon lessons with at most two groups and up to two lesson times, each with start/end time and trainer assignment.
7. Implement rider and care partner sign-up for `Frühdienst`, `Mittagsdienst`, and `Spätdienst` without fixed start/end times.
8. Implement trainer training sign-up and cancellation with one or two groups, rider allocation, time frames, pony availability, and group settings.
9. Implement oversight sign-up and cancellation for users with the oversight property, including start/end time and at most one free-riding supervision time per day.
10. Keep services free of fixed start/end times and mark current-week overrides. Build the corresponding role-specific web views and OpenAPI endpoints.

**Deliverables:**

- Pony & Content Catalog and Planning modules.
- Effective Plan Resolver and versioned plan persistence.
- Planning web screens and API contract tests.

**Exit criteria:**

- [ ] Resolver tests prove individual-week precedence over the default template and correct override marking.
- [ ] Monday-to-Sunday, availability, group-limit, lesson-time, and supervision rules pass integration tests.
- [ ] Rider/care partner service sign-up and trainer/oversight sign-up and cancellation pass role, ownership, and availability tests.
- [ ] Pony deletion cannot proceed without the required linked-data check and confirmation.
- [ ] Plan-read performance is measured against the confirmed target.

### Stage 4 — Substitution and notifications

**Objective:** Implement safe substitute workflows and reliable original-rider notifications.

**Work packages:**

1. Implement the `vacant → substituted → vacant` state machine without an approval state.
2. Allow assigned riders to mark their own assignments as vacant; also allow parent and admin requests according to SR-3.1.1.
3. Implement rider self-sign-up/cancellation and admin/parent child sign-up/cancellation with role and parent-link checks.
4. Apply identical planning permissions to care partners while preserving the formal restriction on sitting on a pony.
5. Add partial unique indexes, transactions or serializable isolation, idempotency keys, and current-plan conflict responses.
6. Notify the original rider after every successful substitute sign-up and cancellation, including admin and parent actions for a child.
7. Complete outbox retry, deduplication, delivery-status, and audit handling.

**Deliverables:**

- Substitution module and permission matrix.
- Notification outbox and worker with retry evidence.
- Concurrency, idempotency, authorization, and notification tests.

**Exit criteria:**

- [ ] Concurrent attempts produce at most one active substitute assignment.
- [ ] Retries do not create duplicate assignments or duplicate notification events.
- [ ] Cancellation restores `vacant` and notifies the original rider for every supported actor.
- [ ] Every unauthorized actor receives a denial without a state change.

### Stage 5 — Holiday and Sunday plans

**Objective:** Complete special-plan precedence and Sunday event registration.

**Work packages:**

1. Implement admin-initiated holiday plans with public-school-holiday start/end dates, default-plan derivation, all-vacant initialization, and validity-based override.
2. Apply the confirmed registered-user view/edit policy for holiday plans and audit edits.
3. Implement the rolling three-month Sunday table grouped by month with Date, Rider 1, Rider 2, Casher, and Remarks columns.
4. Enforce at most one name per position and mark empty positions as `vacant`.
5. Implement rider registration and parent casher registration/cancellation with adult verification.
6. Publish only non-personal static event information; keep plans, names, and APIs registered-user-only.

**Deliverables:**

- Holiday planning and Sunday Event modules.
- Special-plan web views and public static event page.
- Holiday-boundary, Sunday-uniqueness, age, and data-exposure tests.

**Exit criteria:**

- [ ] Holiday precedence and start/end boundaries pass tests in `Europe/Berlin`.
- [ ] Sunday positions cannot be double-booked and casher age is verified.
- [ ] Holiday edits follow the confirmed policy and are audited.
- [ ] No public page or unauthenticated endpoint exposes personal plan data.

### Stage 6 — Content and reporting

**Objective:** Deliver current-only content and authorized PDF reporting.

**Work packages:**

1. Implement horse-expert editing of general instructions for all ponies and other animals, including cats and chickens.
2. Implement pony-specific instructions for every pony.
3. Implement current checklists for `Frühdienst`, `Mittagsdienst`, and `Spätdienst`; keep them informational and not user-fillable.
4. Enforce current-only storage for instructions, service plans, and checklists while retaining week/holiday history.
5. Implement the trainer’s monthly training overview and worker-based PDF generation with authorized download.
6. Provide read-only content endpoints required by the Flutter MVP.

**Deliverables:**

- Current-content administration and read APIs.
- PDF worker, template, and authorized download flow.
- Content-history, role-permission, and PDF authorization tests.

**Exit criteria:**

- [ ] Only horse experts can edit content; registered users receive read-only access.
- [ ] No historical instruction, service-plan, or checklist records are created.
- [ ] PDF content is correct and every download is authorized.
- [ ] Mobile read models satisfy the Flutter MVP contract.

### Stage 7 — Flutter mobile MVP

**Objective:** Release a secure Android and iOS member app against the stable API.

**Work packages:**

1. Structure Flutter into presentation, application, domain, and infrastructure layers using Riverpod, go_router, generated OpenAPI/Dio clients, and flutter_secure_storage.
2. Implement OIDC Authorization Code Flow with PKCE, short-lived access tokens, refresh-token rotation, and Keychain/Keystore storage.
3. Implement login, email verification, week and Sunday plans, role-appropriate substitute workflows, and read-only content.
4. Add online-first read-only caching with visible timestamps, idempotency keys, and current-plan conflict handling; block offline writes.
5. Integrate optional APNs/FCM push with device registration, preferences, revocation, and logout/account-deletion cleanup.
6. Add German localization, accessibility semantics, VoiceOver/TalkBack support, and dynamic-text layouts.
7. Prepare TestFlight and closed Google Play tracks, store privacy declarations, and phased rollout configuration.

**Deliverables:**

- Flutter MVP for Android and iOS.
- Mobile security and synchronization test evidence.
- Closed-track builds and store-release documentation.

**Exit criteria:**

- [ ] Real-device tests pass on Android and iOS for every MVP workflow.
- [ ] No client secret or refresh token appears in logs or insecure storage.
- [ ] Logout and account deletion revoke tokens and push devices.
- [ ] Offline content is labeled with its timestamp and offline writes are rejected cleanly.
- [ ] VoiceOver, TalkBack, dynamic text, and push opt-in/revocation checks pass.

### Stage 8 — Hardening, pilot, and production rollout

**Objective:** Prove compliance and operability, then release gradually with TSVS users.

**Work packages:**

1. Complete admin-initiated deletion with confirmation, remaining-parent checks, and child deletion only under 18.
2. Complete parent-initiated deletion with the approved German emails, seven-day objection period, automatic deletion, and other-parent notifications.
3. Verify removal of assigned entries from all current and historical plans and send deleted-data notifications.
4. Finalize backup expiry/deletion handling, encryption, rate limiting, CSRF defenses, security headers, and append-only audit reviews.
5. Execute the confirmed RPO/RTO restore test, performance test, accessibility review, and security/privacy assessment.
6. Pilot with selected TSVS admins, riders, care partners, parents, trainers, and horse experts; provide German onboarding and support guides.
7. Roll out web and mobile gradually, monitor errors, performance, email deliverability, and push delivery, and hand over operational runbooks.

**Deliverables:**

- Compliance and security evidence package.
- Restore, performance, accessibility, and pilot reports.
- Production runbooks, support guides, monitoring dashboards, and release records.

**Exit criteria:**

- [ ] Both deletion flows pass age-boundary, email, notification, and historical-cleanup tests.
- [ ] Restore meets the confirmed RPO/RTO and no critical or high security findings remain open.
- [ ] Pilot acceptance criteria are met and no critical production incident is open.
- [ ] Operations ownership, monitoring, support, and phased store rollout are active.
- [ ] The Product Owner signs off the release and the traceability matrix is complete.

## 5. Requirements traceability

| Stage | Primary requirement references | Required evidence |
| --- | --- | --- |
| 0 | SR-G-02 and the platform statement in SystemIntention.md | Aligned requirements, decision log, approved fixtures |
| 1 | SR-G-01, SR-G-02, SR-G-10, SR-G-11, SR-G-12 and architecture sections 2–3 and 11 | Build, CI, environment, migration, and restore evidence |
| 2 | SR-G-03 to SR-G-07, SR-1.1, SR-1.3, SR-6.5; UC 1.1 and UC 1.3 | Policy matrix, identity tests, consent and audit records |
| 3 | SR-G-09, SR-1.4 to SR-1.7.3, SR-2.1, SR-2.1.1, SR-3.4, SR-4.1, SR-4.1.1, SR-4.3, SR-5.1, SR-5.2, SR-C-01; UC 1.4 to UC 1.7, UC 2.1, UC 3.4, UC 4.1, UC 4.3, UC 5.1, UC 5.2 | Resolver, availability, service, training, oversight, planning API, and web E2E evidence |
| 4 | SR-G-08, SR-G-08.1, SR-1.9, SR-1.10, SR-3.1, SR-3.1.1, SR-3.2, SR-3.2.1, SR-3.3, SR-6.3, SR-6.4, SR-C-01, SR-C-02; UC 1.9, UC 1.10, UC 3.1 to UC 3.3, UC 6.3, UC 6.4 | Concurrency, idempotency, permission, and notification evidence |
| 5 | SR-1.8, SR-2.4, SR-2.5, SR-3.5, SR-6.1, SR-6.2, SR-G-09, SR-G-11, SR-C-01; UC 1.8, UC 2.1, UC 2.4, UC 3.5, UC 6.1, UC 6.2 | Holiday, Sunday, age, policy, and public-exposure tests |
| 6 | SR-G-13, SR-2.2, SR-2.3, SR-4.2, SR-7.1 to SR-7.3; UC 2.2, UC 2.3, UC 4.2, UC 7.1 to UC 7.3 | Current-only content, permission, mobile-read, and PDF evidence |
| 7 | Architecture section 6 and mobile-relevant requirements from sections 2, 3, and 6 of SystemRequirements.md | Real-device, security, accessibility, push, and closed-track evidence |
| 8 | SR-G-10 to SR-G-16, SR-1.2, SR-6.6 to SR-6.10; UC 1.2 and all release NFRs | Compliance, restore, performance, pilot, and operational sign-off |

## 6. Risk register

| Risk | Affected stages | Mitigation | Owner |
| --- | --- | --- | --- |
| Requirements still contradict the Flutter scope | 0 | Mandatory documentation alignment and Product Owner sign-off before foundation work | Product Owner |
| Authorization exposes personal data | 2, 5, 8 | Central deny-by-default policies, negative tests, query scoping, and security review | Security & Privacy Owner |
| Duplicate sign-ups or lost updates | 3, 4, 7 | Unique indexes, transactions, idempotency keys, and concurrency tests | Backend Lead |
| Incorrect deletion or retention behavior | 2, 8 | Separate workflow state machines, boundary fixtures, cleanup tests, and backup-deletion procedure | Security & Privacy Owner |
| Mobile token or push-token compromise | 7, 8 | PKCE, secure storage, rotation, revocation, and real-device security tests | Mobile Lead |
| Web/mobile API version skew | 1, 7, 8 | OpenAPI contract tests, `/api/v1`, compatibility policy, and phased releases | Technical Lead |
| Accessibility defects discovered late | 1–8 | Accessible component baselines, axe, keyboard tests, VoiceOver, and TalkBack in every relevant stage | Web and Mobile Leads |
| Backup or provider failure | 1, 8 | Encrypted backups, restore exercises, provider review, monitoring, and documented incident response | Operations Lead |
| Misuse of broad holiday-edit permission | 5, 8 | Explicit policy, audit events, admin guidance, and periodic permission review | Product Owner and Security & Privacy Owner |

## 7. Global definition of done

A feature or stage is done only when:

- [ ] Linked SR and UC acceptance criteria have passing evidence.
- [ ] Code review and all CI checks are green.
- [ ] Negative authorization tests prove that unauthorized actions fail without side effects.
- [ ] Database migrations are backward-compatible and rollback/recovery steps are documented.
- [ ] Accessibility checks are complete for the affected web or mobile UI.
- [ ] OpenAPI, architecture, requirement traceability, and operational documentation are updated.
- [ ] Logs and analytics contain no secrets or unnecessary personal data.
- [ ] Required backup, restore, monitoring, and support evidence is attached.
- [ ] Residual risks are recorded and accepted by the Product Owner and Security & Privacy Owner.

## 8. Post-MVP backlog

The following items require separate evaluation after the MVP:

- Offline write synchronization and conflict resolution.
- Live plan updates using WebSockets or another push-update mechanism.
- External school-holiday calendar imports.
- Advanced analytics and additional device integrations.
- Extracting workers or modules into independent services only if measured operational needs justify it.

## 9. Immediate next actions

1. Product Owner completes Stage 0 sign-off and the Flutter requirements alignment.
2. Technical Lead establishes the repository, CI, OpenAPI baseline, and selected OIDC integration.
3. QA Lead creates the traceability matrix, acceptance fixtures, concurrency tests, and accessibility checklists.
4. Operations Lead prepares environments, backup/restore evidence, monitoring, and store-release prerequisites.
