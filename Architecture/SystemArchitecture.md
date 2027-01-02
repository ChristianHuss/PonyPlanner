# PonyPlanner System Architecture

- **Status:** Approved lean direction; implementation has not started
- **Scope:** Server-side NestJS monolith, responsive Web/PWA, PostgreSQL, and one IONOS VPS
- **Architecture style:** Server-rendered modular monolith with relational persistence and a small cron/outbox worker
- **Decision baseline:** [Stage0Baseline.md](Stage0Baseline.md)
- **Operations checklist:** [IonosVpsRunbook.md](IonosVpsRunbook.md)

## 1. Purpose and architectural drivers

PonyPlanner supports the day-to-day operations of the TSVS Kiel pony riding stable: weekly lessons, rider-to-pony assignments, pony care, services, substitute arrangements, Sunday pony riding, and school-holiday plans.

The lean architecture optimizes for:

- **20–30 registered users** rather than high technical throughput.
- A small club with limited budget and initial operation by the user.
- Unchanged functional requirements except the approved print-based reporting simplification.
- Strong consistency for assignments and sign-ups.
- Protection of personal data, including data belonging to minors.
- A German-language, responsive, basically accessible user experience.
- Simple operation without a DevOps team, cluster, or managed-service stack.

### Platform alignment

The approved platform is a **server-side NestJS monolith with a responsive, server-rendered Web/PWA**. Native Flutter applications are excluded from the lean MVP, and all planning writes require an online connection. This is aligned with [SystemIntention.md](../Requirements/SystemIntention.md) and SR-G-02 in [SystemRequirements.md](../Requirements/SystemRequirements.md).

The previous React/Flutter and managed-platform direction is superseded. Earlier provider research is retained only in [ProviderComparison.md](ProviderComparison.md).

Primary requirement sources:

- [SystemIntention.md](../Requirements/SystemIntention.md)
- [StakeholderRequirements.md](../Requirements/StakeholderRequirements.md)
- [SystemRequirements.md](../Requirements/SystemRequirements.md)
- [AcceptanceFixtures.md](../Requirements/AcceptanceFixtures.md)

## 2. High-level architecture

Core request flows:

- Browser → Caddy/TLS → NestJS monolith → PostgreSQL.
- Browser form → server-side validation and authorization → domain transaction → server-rendered HTML response or redirect.
- NestJS web adapter → Auth0 EU authorization-code exchange → secure cookie session.
- Scheduler/cron → transactional outbox and due jobs → transactional email or deletion workflow.
- Trainer → authorized print-optimized HTML view → browser print function.

The monolith contains the web session adapter, HTML controllers, application services, domain rules, persistence access, and background-job adapters. There is no separate React SPA, native client, public mobile API, or independently deployed BFF.

The backend remains authoritative for every business rule, authorization decision, and data consistency check.

## 3. Technology stack

| Layer | Selected technology | Lean rationale |
| --- | --- | --- |
| Web UI | Handlebars (`hbs`), semantic HTML, CSS, and minimal vanilla JavaScript | Server-rendered pages without a second frontend stack |
| PWA | Web app manifest and optional static-asset caching | Installability where supported without offline writes or personal-data caching |
| Backend | NestJS with TypeScript | One modular application for UI, domain logic, and jobs |
| Forms | Standard HTML forms with server-side DTO validation | Fewer client-side state and API contracts |
| Database | PostgreSQL with Prisma migrations | Relational integrity, transactions, and concurrency control |
| Identity | Auth0 EU confidential web client and secure cookie sessions | Proven OIDC without a self-built identity system |
| Background processing | Database outbox and cron worker in the same repository | Reliable retries without Redis, Kafka, or another broker |
| Email | External low-volume transactional SMTP provider | Verification, deletion, and substitute notifications without push infrastructure |
| Reverse proxy | Caddy with automatic TLS | Small operational footprint and automatic certificates |
| Deployment | Docker Compose on one IONOS VPS | Predictable deployment without Kubernetes |
| Quality assurance | Vitest/Jest, database integration tests, small Playwright smoke suite, and basic accessibility checks | Risk-based evidence without a large device lab |

## 4. Monolith module structure

| Module | Responsibility |
| --- | --- |
| **Identity & Access** | Users, roles, rider approvals, parent-child links, oversight grants, consent records, and OIDC subject mapping |
| **Pony & Content Catalog** | Ponies, availability, service definitions, current instructions, and current checklists |
| **Planning** | Default templates, individual weeks, holiday plans, lessons, oversight, services, and the Effective Plan Resolver |
| **Substitution** | `vacant`/`substituted` transitions, sign-up and cancellation permissions, and conflict handling |
| **Sunday Event** | Rolling three-month plan, rider and casher positions, remarks, and adult verification |
| **Notification & Reporting** | Transactional outbox, email templates, and print-optimized training overviews |
| **Compliance & Audit** | Authorization policies, audit events, retention rules, and deletion workflows |
| **Web & Job Adapters** | HTML controllers, form DTOs, session handling, cron entry points, and error mapping |

Modules call application services through explicit interfaces and must not access each other's tables directly. Authentication, validation, clock handling, auditing, and error handling form a small shared kernel.

## 5. Server-rendered Web/PWA

Feature routes are organized as:

- `identity`: login, profile, consent, and account workflows.
- `planning`: default plans, individual weeks, holiday plans, lessons, oversight, and services.
- `substitution`: vacant slots, substitute sign-up, and cancellation.
- `sunday`: the rolling three-month Sunday plan and casher registration.
- `content`: current instructions and informational checklists.
- `admin`: user, role, pony, and availability administration.
- `reporting`: authorized monthly training overviews and print views.

Standard HTML forms and server-side validation keep the interaction model simple. JavaScript is limited to usability enhancements and never replaces server validation or authorization.

The web adapter establishes sessions with an `HttpOnly`, `Secure`, and appropriately scoped `SameSite` cookie. Mutating cookie-based requests require CSRF protection. Tokens are never stored in browser `localStorage`.

A web app manifest and optional static-asset caching may support installation. Personalized HTML and planning data are not cached for offline use. All planning writes require connectivity; offline write synchronization and conflict resolution are out of scope.

The interface uses German text, semantic HTML, keyboard-operable controls, visible labels, sufficient contrast, and reflow/zoom support. Formal WCAG certification and a native device lab are not part of the lean MVP; applicable legal obligations still require review before production.

## 6. Identity and authorization

Auth0 EU remains the selected managed OIDC provider for the **web-only** flow. Its remaining contract, data-residency, retention, and cost validations are tracked in [Stage0Baseline.md](Stage0Baseline.md).

- A confidential server-side client performs the authorization-code exchange inside the monolith.
- The monolith creates the secure cookie session; no native PKCE flow, mobile refresh-token storage, or public bearer-token API is required for the MVP.
- The OIDC pair `(issuer, sub)` is the unique external identity key and is mapped separately from the internal `User` ID. Email addresses are not identity keys.
- Identity linking and unlinking are audited, and changing issuers requires a migration.
- Roles, rider approvals, parent-child links, and oversight grants remain in PostgreSQL.
- Because provider revocation can be eventually consistent, every request also checks internal disabled/deleted account status.

Authorization uses straightforward application-service checks:

- Role checks for admin, rider, care partner, trainer, parent, and horse expert.
- Ownership and attribute checks for parent-child links, oversight property, age, rider approval, pony availability, and assignment state.
- Explicit policies for sensitive operations, including the intentionally broad holiday-plan edit permission.

Every route and data query follows **deny by default**. No external policy engine is required.

## 7. Data architecture

### 7.1 Main entities

- `User`, `Role`, `UserRole`, `ParentChildLink`, `OversightGrant`, and `Consent`.
- `Pony` and `PonyAvailability` with weekday, active status, and group settings.
- `Plan` with type `DEFAULT`, `WEEK`, or `HOLIDAY`, validity, and optional base-plan reference.
- `PlanSlot` with date or weekday, slot type, pony/service reference, group number, times, status, and override reference.
- `Assignment` with slot, user, assignment kind, creator, creation time, and cancellation time.
- `SundaySlot` with event date, position, user, remarks, and status.
- `ServiceChecklist` and `Instruction` representing only the current valid version.
- `DeletionRequest`, `NotificationOutbox`, and `AuditEvent`.

### 7.2 Effective Plan Resolver

For each requested date, the resolver applies this precedence:

**valid holiday plan → individual week plan and overrides → default week template**

The result identifies the source of each slot so current-week overrides can be displayed. Holiday-plan creation starts from the default template, removes regular assignments, and marks every resulting slot as `vacant`.

### 7.3 Status and history

The assignment state machine is:

`vacant → substituted → vacant`

No separate approval state exists. Week and holiday plans retain historical versions and assignment timestamps. Instructions, service plans, and checklists are current-only. Account-deletion cleanup removes assigned entries from all current and historical plans.

### 7.4 Consistency and time handling

- Unique constraints and, where appropriate, partial unique indexes prevent multiple active assignments for the same slot/group and Sunday date/position.
- Transactions protect sign-up, cancellation, parent-link limits, rider approval, casher age, pony availability, and group limits.
- Idempotency is limited to substitution retries and scheduled job/email retries rather than every browser request.
- Plan dates use local calendar dates and timestamps use UTC. Week and local-time calculations use `Europe/Berlin`.

## 8. Integration and background processing

### Transactional email

A small cron worker on the same VPS reads pending messages from the transactional outbox and sends them through the configured SMTP provider. Delivery status and retry counts are persisted. Email remains the channel for verification, consent, deletion requests, objections, deleted-data notices, and substitute notifications. APNs, FCM, and device-token management are removed.

### Print reporting

The trainer's monthly overview is an authorized, print-optimized HTML page. The browser's print function replaces the PDF worker, PDF file storage, and public or short-lived download URLs.

### Public event information

Non-personal static information about Sunday pony riding may be published by the monolith. The Sunday plan, names, personal data, and administrative routes remain registered-user-only.

## 9. Security, privacy, and compliance

- TLS for browser and service communication, secure cookies, and CSRF protection for cookie-based mutations.
- Rate limiting, input validation, parameterized database access, output encoding, and current security headers.
- Encryption in transit and at rest. VPS disk/volume encryption and its key-entry/reboot procedure shall be documented; off-server backups are encrypted separately.
- Production hosting in a confirmed German IONOS data center with AVV. Auth0 EU requires DPA/SCC, subprocessor, retention, and cost review.
- Versioned consent text and timestamped consent records for users and their children.
- Unchanged admin-initiated and parent-initiated deletion workflows, including the seven-day objection period and other-parent notifications.
- Append-only audit events in PostgreSQL without unnecessary personal payloads.
- Daily encrypted off-server backups with at most 30-day retention and mandatory deletion reapplication after every restore.
- No third-party analytics by default and no personal payloads in logs.

## 10. Deployment and operations

### Runtime

One IONOS VPS in a confirmed German data center runs Docker Compose with Caddy, the NestJS monolith, PostgreSQL, and the small cron worker. Kubernetes, a container cluster, a message broker, and a separate worker host are not required. A container registry is optional if the deployment workflow needs one.

### Responsibility

The user initially owns OS, Docker, application and database updates, firewall, SSH keys, secrets, monitoring, backups, restores, and incident handling. An external technical partner or emergency contact is optional but recommended before production. Detailed tasks and order checks are in [IonosVpsRunbook.md](IonosVpsRunbook.md).

### Environments and releases

Local development and production are sufficient for the MVP. CI builds and tests each change; a staging environment is optional for high-risk changes. Releases use backward-compatible Prisma migrations and a documented application/database rollback procedure.

### Backup and monitoring

Daily application-consistent `pg_dump` exports are encrypted and uploaded to private IONOS Object Storage in a confirmed German region with lifecycle expiry of at most 30 days. Encryption keys are managed separately from the backups. Restore tests are required before go-live and after significant infrastructure changes, and completed deletions are reapplied before productive use.

Monitoring is limited to uptime, disk/CPU usage, backup failures, certificate expiry, cron failures, and email delivery errors. RPO remains 24 hours and RTO one business day, using a documented restore to a replacement VPS. A single VPS is an accepted single point of failure for the lean MVP.

## 11. Quality assurance and accessibility

| Evidence level | Lean coverage |
| --- | --- |
| Automated CI | Effective Plan Resolver, state machine, age and parent limits, availability, permission policies, database constraints, transactions, concurrent sign-ups, and deletion cleanup |
| Release smoke tests | Login, week plan, substitute sign-up/cancellation, Sunday plan, user/pony administration, print reporting, and one representative deletion flow |
| Operational checks | Backup restore, cron retry, deletion scheduling, and a lightweight performance smoke test for 20–30 expected users |
| Accessibility | Semantic HTML, labels, keyboard operation, contrast, zoom/reflow, and one basic screen-reader pass on a current desktop and mobile browser |
| Performance | Measure the 95th-percentile plan-read response against the two-second target on the VPS; no large load-test environment |

The full fixture catalog remains available for traceability, but not every fixture requires a manual test before every release. Test selection is risk-based and recorded with the release. Formal WCAG certification, native VoiceOver/TalkBack labs, and a large device matrix are excluded; applicable legal obligations still require review before production.

## 12. Delivery roadmap

1. **Lean baseline and VPS readiness:** confirmed decisions, VPS/Object Storage/domain accounts, Auth0 and email validation, and operations runbooks.
2. **Foundation:** NestJS/Handlebars repository, PostgreSQL/Prisma, Docker Compose, Caddy, CI, and backup automation.
3. **Identity and planning core:** web OIDC, roles, parent links, ponies, default and effective plans, services, training, and oversight.
4. **Substitution and special plans:** substitute workflows, email outbox, holiday plans, and Sunday registration.
5. **Content and print reporting:** current instructions/checklists and authorized print-optimized training overviews.
6. **Hardening and pilot:** unchanged deletion workflows, restore evidence, lean accessibility checks, user runbooks, and a small TSVS pilot.

The dependency-based details and exit criteria are in [ImplementationPlan.md](ImplementationPlan.md).

## 13. Architecture decisions and non-goals

| Decision | Rationale |
| --- | --- |
| Server-rendered modular monolith | One deployable application and fewer client/API layers |
| PostgreSQL | Strong relational integrity and transaction support for planning and sign-ups |
| Responsive Web/PWA instead of native applications | Lower development, store, device, and maintenance cost |
| Auth0 EU for web OIDC | Avoids implementing security-critical identity protocols internally |
| Database outbox and cron instead of a broker | Reliable asynchronous work without additional infrastructure |
| Print-optimized HTML instead of a PDF worker | Simpler authorized reporting with no file-storage workflow |
| One IONOS VPS with initial user operation | Lowest operational footprint while retaining direct control |

Explicit non-goals for the lean MVP are Kubernetes, microservices, a public GraphQL API, React/TanStack Query, Flutter and other native codebases, offline write synchronization, APNs/FCM push, a PDF worker, WordPress, DeployNow, a PHP/MariaDB stack, multi-region high availability, formal accessibility certification, and public access to application data.
