# PonyPlanner System Architecture

- **Status:** Proposed
- **Scope:** Responsive web application, Flutter applications for Android and iOS, and a shared backend
- **Architecture style:** Modular monolith with relational persistence and asynchronous notification/reporting workers

## 1. Purpose and architectural drivers

PonyPlanner supports the day-to-day operations of the pony riding stable of the TSVS Kiel sports club. Its main functions are weekly riding lessons, rider-to-pony assignments, pony care, services, substitute arrangements, Sunday pony riding, and school-holiday plans.

The architecture must optimize for:

- A small organization with limited operational capacity.
- Complex planning and authorization rules rather than high technical throughput.
- Strong consistency for assignments and sign-ups.
- Protection of personal data, including data belonging to minors.
- A German-language, accessible user experience on desktop and mobile devices.
- A codebase that can be maintained without a large DevOps team.

### Platform decision and requirements alignment

The current architecture includes **both** a responsive web application and a Flutter application for Android and iOS.

This is a deliberate extension of the current platform scope. The earlier statements in [SystemIntention.md](../Requirements/SystemIntention.md) and SR-G-02 in [SystemRequirements.md](../Requirements/SystemRequirements.md), which exclude a native mobile application, are superseded by this decision. Those requirement statements must be aligned before implementation.

Primary requirement sources:

- [SystemIntention.md](../Requirements/SystemIntention.md)
- [StakeholderRequirements.md](../Requirements/StakeholderRequirements.md)
- [SystemRequirements.md](../Requirements/SystemRequirements.md)

## 2. High-level architecture

The system consists of three client-independent backend concerns and two client applications:

- **Web client:** React and TypeScript for desktop and mobile browsers.
- **Mobile client:** one Flutter/Dart codebase for Android and iOS.
- **Shared backend:** a NestJS modular monolith containing domain logic, authorization, persistence access, and API adapters.
- **Shared data:** PostgreSQL as the authoritative data store.
- **Asynchronous processing:** a worker using the same codebase and database for email, push notifications, PDF generation, and scheduled deletion workflows.

Core request flows:

- Web browser → Caddy/TLS → web backend-for-frontend and API → PostgreSQL.
- Flutter app → HTTPS with OAuth/OIDC → versioned REST API → PostgreSQL.
- API or scheduler → transactional outbox → worker → email, APNs/FCM, or PDF rendering.

The backend remains authoritative for every business rule. Neither client may bypass server-side validation or authorization.

## 3. Technology stack

| Layer | Selected technology | Rationale |
| --- | --- | --- |
| Web frontend | React, TypeScript, Vite, TanStack Query | Component-based responsive UI and predictable server-state handling |
| Mobile frontend | Flutter and Dart | One codebase for Android and iOS with consistent UI and native platform access |
| Mobile state and navigation | Riverpod and go_router | Explicit state ownership, dependency injection, and declarative navigation |
| Backend | NestJS with TypeScript | Modular structure, dependency injection, and testability |
| API | Versioned REST with OpenAPI | Simple client generation, documentation, and backward-compatible evolution |
| Database | PostgreSQL with Prisma migrations | Relational constraints, transactions, and reliable concurrency control |
| Background processing | Database outbox and a worker in the same repository | Reliable asynchronous work without Redis, Kafka, or another broker |
| Reverse proxy | Caddy with automatic TLS | Small operational footprint and straightforward HTTPS termination |
| Deployment | Docker Compose on a small Linux host or managed container platform | Predictable deployment without Kubernetes |
| Quality assurance | Vitest/Jest, Playwright, flutter_test, integration_test, and axe | Coverage of backend, web, mobile, and accessibility behavior |

React and Flutter use different UI toolkits, so UI components are not shared. The shared contract is the **OpenAPI specification**, generated API types, validation rules, and error model.

## 4. Backend modular monolith

| Module | Responsibility |
| --- | --- |
| **Identity & Access** | Users, roles, rider approvals, parent-child links, oversight grants, consent records, and identity-provider subject mapping |
| **Pony & Content Catalog** | Ponies, availability, service definitions, current instructions, and current checklists |
| **Planning** | Default templates, individual weeks, holiday plans, lessons, oversight, services, and the Effective Plan Resolver |
| **Substitution** | Vacant/substituted state transitions, sign-up and cancellation permissions, and conflict handling |
| **Sunday Event** | Rolling three-month plan, rider and casher positions, remarks, and adult verification |
| **Notification & Reporting** | Transactional outbox, email templates, push registration, and PDF report generation |
| **Compliance & Audit** | Authorization policies, audit events, retention rules, and deletion workflows |
| **API & Web Adapters** | REST controllers, web BFF endpoints, DTO validation, OpenAPI generation, and error mapping |

Modules may call application services in other modules through explicit interfaces. They must not access each other's database tables directly. Shared infrastructure such as authentication, validation, clock handling, auditing, and error handling is isolated in a small shared kernel.

## 5. Web application architecture

The web application uses React, TypeScript, and Vite and is organized by feature:

- `identity`: login, profile, consent, and account workflows.
- `planning`: default plans, individual weeks, holiday plans, lessons, oversight, and services.
- `substitution`: vacant slots, substitute sign-up, and cancellation.
- `sunday`: the rolling three-month Sunday plan and casher registration.
- `content`: current instructions and informational checklists.
- `admin`: user, role, pony, and availability administration.
- `reporting`: training overviews and authorized PDF downloads.

TanStack Query manages server state, caching, and invalidation after mutations. Forms use schema validation shared with the API contract where practical. Domain rules are not duplicated in React; the UI only provides immediate feedback before the authoritative server validation.

The web backend-for-frontend (BFF) handles the OIDC code exchange and establishes a session using an `HttpOnly`, `Secure`, and appropriately scoped `SameSite` cookie. Refresh tokens are never stored in browser `localStorage`.

The interface is German-language, responsive, keyboard-operable, and designed to meet WCAG 2.2 AA.

## 6. Flutter mobile architecture

### 6.1 Application structure

One Flutter/Dart codebase targets Android and iOS. A feature-first structure is combined with clear technical layers:

| Layer | Responsibility | Typical implementation |
| --- | --- | --- |
| Presentation | Screens, widgets, navigation, accessibility semantics, and UI state | Flutter widgets, go_router, Riverpod |
| Application | Use cases, sign-up/cancellation workflows, cache policy, and error mapping | Riverpod controllers and application services |
| Domain | Client-side models and invariants that do not replace server validation | Immutable Dart models |
| Infrastructure | REST API, OIDC, secure storage, push tokens, and read-only cache | Generated OpenAPI client, HTTP client, flutter_secure_storage, platform push plugins |

Recommended packages include Riverpod, go_router, an OpenAPI-generated Dio client, flutter_secure_storage, and Flutter's internationalization support. A local database such as Drift may be added for the read-only cache, but is not required for the first release.

### 6.2 Mobile scope

The first mobile release focuses on member workflows:

- Login and email verification.
- Current or selected week plans from Monday to Sunday.
- Display of `vacant`, `substituted`, and override markers.
- Substitute request, sign-up, and cancellation according to role and parent-child links.
- Sunday plan for the next three months and permitted rider/casher actions.
- Read-only service plans and current instructions.
- Optional push notifications for substitute and plan changes.

Complex administration, pony maintenance, horse-expert editing, reporting administration, and account-deletion workflows remain web-first.

### 6.3 Offline and synchronization policy

The mobile MVP is **online-first**:

- Recently loaded plans may be cached read-only with a visible timestamp.
- Sign-up and cancellation require connectivity.
- Write requests carry idempotency keys to prevent duplicates after retries.
- If a slot has already been assigned, the API returns the current plan state and a conflict response instead of overwriting it.
- Offline write synchronization is explicitly out of scope for the MVP.

### 6.4 Mobile security and push

Flutter uses OAuth 2.0/OIDC Authorization Code Flow with PKCE. No client secret is embedded in the app. Access tokens are short-lived and held in memory; refresh tokens are rotated and stored using iOS Keychain or Android Keystore through flutter_secure_storage.

Push delivery uses APNs for iOS and FCM for Android. Provider credentials remain on the backend. Device tokens are registered per user and device and are revoked on logout, token refresh failure, or account deletion. Push is optional for plan changes; account verification and deletion notices continue to use email.

## 7. Identity and authorization

A proven OIDC provider is used rather than implementing OAuth/OIDC from scratch. A managed provider is preferred to reduce operational effort; a self-hosted provider is an alternative if data-residency requirements demand it.

- **Web:** the NestJS BFF performs the code exchange and creates a secure cookie session.
- **Flutter:** the app uses Authorization Code Flow with PKCE and secure token storage.
- **API:** an authentication adapter accepts the web session or a bearer access token and validates it using the provider's JWKS or introspection endpoint.

The provider's subject identifier is mapped to the internal `User` record. Roles, rider approvals, parent-child links, and oversight grants remain in PostgreSQL because they are PonyPlanner-specific.

Authorization combines:

- Role-based access control for admin, rider, care partner, trainer, parent, and horse expert.
- Attribute-based checks for ownership, parent-child links, oversight property, age, rider approval, pony availability, and assignment state.
- Explicit policies for sensitive operations, including the intentionally broad holiday-plan edit permission.

Every endpoint and data query follows **deny by default**. Client-side role checks are only usability aids.

## 8. Data architecture

### 8.1 Main entities

- `User`, `Role`, `UserRole`, `ParentChildLink`, `OversightGrant`, and `Consent`.
- `Pony` and `PonyAvailability` with weekday, active status, and maximum group count.
- `Plan` with type `DEFAULT`, `WEEK`, or `HOLIDAY`, validity, and optional base-plan reference.
- `PlanSlot` with date or weekday, slot type, pony/service reference, group number, times, status, and override reference.
- `Assignment` with slot, user, assignment kind, creator, creation time, and cancellation time.
- `SundaySlot` with event date, position, user, remarks, and status.
- `ServiceChecklist` and `Instruction` representing only the current valid version.
- `DeletionRequest`, `NotificationOutbox`, `PushDevice`, and `AuditEvent`.

### 8.2 Effective Plan Resolver

For each requested date, the resolver applies this precedence:

**valid holiday plan → individual week plan and overrides → default week template**

The result includes the source of each slot so that current-week overrides can be displayed. Holiday-plan creation starts from the default template, removes regular assignments, and marks every resulting slot as `vacant`.

### 8.3 Status and history

The assignment state machine is:

`vacant → substituted → vacant`

No separate approval state exists. Week and holiday plans retain historical versions and assignment timestamps. Instructions, service plans, and checklists are current-only and do not retain historical versions. Account-deletion cleanup removes assigned entries from all plans, including historical plan data.

### 8.4 Consistency and time handling

- Partial unique indexes prevent multiple active assignments for the same slot/group and Sunday date/position.
- Transactions or serializable isolation protect sign-up and cancellation operations.
- Idempotency keys make client retries safe.
- Parent-link limits, rider approval, casher age, pony availability, and group limits are checked in the same transaction as the mutation.
- Plan dates use local calendar dates; timestamps use UTC. Week and local-time calculations use `Europe/Berlin` to handle daylight-saving transitions correctly.

## 9. Integration architecture

### Transactional email

A worker reads pending messages from the transactional outbox and sends them through the configured SMTP provider. Email remains the authoritative channel for verification, consent, deletion requests, objections, and deleted-data notifications. Delivery status and retry counts are persisted.

### Push notifications

The worker sends plan and substitute notifications through APNs and FCM. Push devices, provider responses, retries, and revocation are tracked. Push is optional and is not the sole channel for account-critical messages.

### PDF reports

A worker renders the monthly training report from an HTML template and returns it through an authorized download endpoint or a short-lived private URL. No publicly accessible file storage is used.

### Public event information

Public information about Sunday pony riding may be published as a static web page. It must not expose the Sunday plan, names, personal data, or unauthenticated API endpoints.

## 10. Security, privacy, and compliance

- TLS for all browser, mobile, and service communication.
- Secure web cookies and PKCE for Flutter; no mobile client secret.
- Keychain/Keystore storage for mobile refresh tokens and token rotation/revocation.
- CSRF protection for cookie-based web mutations and bearer-token protection for mobile API calls.
- Rate limiting, input validation, parameterized database access, output encoding, and current security headers.
- Encryption in transit and at rest, encrypted backups, and preferably EU-based providers with data-processing agreements.
- Versioned consent text and timestamped consent records for users and their children.
- Separate admin-initiated and parent-initiated deletion workflows, including the seven-day objection period.
- Append-only audit events for security-relevant changes without unnecessary personal payloads.
- A documented backup-expiry and deletion procedure so that deleted personal data is also handled according to the retention policy.
- Privacy-conscious crash reporting and analytics; root or jailbreak detection is not relied upon as a security boundary.

## 11. Deployment and operations

### Environments

Development, test, and production are separated. Production uses Caddy for TLS, the NestJS application, the worker, and PostgreSQL. Managed PostgreSQL and a managed OIDC provider are preferred when their data-residency and cost models are acceptable.

### Release management

- Database migrations are backward-compatible and executed as controlled deployment steps.
- The public API is versioned under `/api/v1`; breaking changes require a new version and a mobile compatibility policy.
- Web releases can be rolled out independently of mobile releases when the API contract remains compatible.
- Flutter releases use TestFlight and closed Google Play tracks before phased production rollout.
- Apple and Google developer accounts, signing credentials, store privacy declarations, and release ownership are operational prerequisites.

### Backup and monitoring

Daily encrypted backups and documented restore tests are required. A proposed initial objective is RPO 24 hours and RTO one business day; these targets require confirmation. Structured logs, uptime checks, queue-depth metrics, and privacy-conscious crash reporting are included. Personal data is excluded from logs wherever possible.

## 12. Quality assurance

| Test level | Coverage |
| --- | --- |
| Unit tests | Effective Plan Resolver, state machine, age checks, parent limits, availability, and permission policies |
| Database integration tests | Constraints, transactions, concurrent sign-ups, migrations, and deletion cleanup |
| API contract tests | OpenAPI compatibility, validation errors, idempotency, and backward compatibility |
| Web end-to-end tests | Playwright flows for planning, substitution, Sunday registration, and administration |
| Flutter tests | flutter_test unit/widget tests and integration_test for login, plans, sign-up, cancellation, and token handling |
| Accessibility | axe for web plus manual keyboard checks; VoiceOver and TalkBack checks on real devices |
| Operational tests | Backup restore, worker retry behavior, push-token revocation, and deletion scheduling |

Performance targets are proposals until load expectations are confirmed. An initial target is a 95th-percentile plan-read response below two seconds under expected club usage.

## 13. Delivery roadmap

1. **Foundation and compliance:** repositories, CI, PostgreSQL, OIDC integration, authorization policies, consent model, audit events, and backup concept.
2. **Web planning core:** pony administration, default plans, Effective Plan Resolver, availability, lessons, oversight, and services.
3. **Substitution and special plans:** status transitions, notifications, holiday plans, Sunday plan, and parent/admin child actions.
4. **Flutter MVP:** login, week and Sunday plans, substitute workflows, read-only content, secure token storage, and optional push.
5. **Content, reporting, and hardening:** current instructions/checklists, PDF reports, deletion jobs, accessibility validation, restore tests, and store rollout.

## 14. Architecture decisions and non-goals

| Decision | Rationale |
| --- | --- |
| Modular monolith instead of microservices | Lower operational complexity while preserving clear domain boundaries |
| PostgreSQL | Strong relational integrity and transaction support for planning and sign-ups |
| REST/OpenAPI instead of GraphQL | Simple versioning, client generation, and caching |
| Flutter for Android and iOS | One Dart codebase with consistent UI and access to platform capabilities |
| Database outbox instead of a message broker | Reliable asynchronous processing without additional infrastructure |
| Online-first mobile MVP | Avoids premature conflict-resolution complexity |
| Proven OIDC provider | Avoids implementing security-critical identity protocols internally |

Explicit non-goals for the initial architecture are Kubernetes, microservices, GraphQL, separate Swift and Kotlin codebases, offline write synchronization, WordPress integration, and public access to application data.
