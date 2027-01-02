# PonyPlanner Stage 0 Baseline

- **Status:** Lean direction approved; VPS ordering and external account validations are open; no application implementation has started
- **Decision date:** 2027-01-01
- **Expected usage:** 20–30 registered users
- **Scope:** Requirements and architecture baseline only
- **Implementation plan:** [ImplementationPlan.md](ImplementationPlan.md)
- **Architecture:** [SystemArchitecture.md](SystemArchitecture.md)
- **VPS operations checklist:** [IonosVpsRunbook.md](IonosVpsRunbook.md)
- **Acceptance fixtures:** [AcceptanceFixtures.md](../Requirements/AcceptanceFixtures.md)
- **Provider history:** [ProviderComparison.md](ProviderComparison.md)
- **Superseded offer draft:** [IonosOfferAnfrage.md](IonosOfferAnfrage.md)

## 1. Confirmed lean decisions

| ID | Decision | Status and remaining action |
| --- | --- | --- |
| D-01 | The platform is a server-side NestJS monolith with a responsive, server-rendered web application/PWA and PostgreSQL. Native Flutter applications are excluded from the lean MVP, and all planning writes require an online connection. | Approved and aligned in SystemIntention.md, SR-G-02, and SystemArchitecture.md. |
| D-02 | Production runs on one IONOS VPS in a confirmed German data center with an AVV. The user is initially responsible for operations; an external partner is optional later. | Approved. This replaces the previous managed-hosting requirement. VPS order, region, resources, and costs remain open. |
| D-03 | Operational targets remain RPO 24 hours, RTO one business day, and a 95th-percentile plan-read response below two seconds. | Confirmed for 20–30 expected users. Evidence uses a lightweight performance smoke test on the VPS rather than a large load-test environment. |
| D-04 | After the applicable deletion workflow completes, live personal data is deleted immediately. Daily application-consistent backups are encrypted, stored off-server, and expired within at most 30 days. Completed deletions are reapplied after every restore. | Unchanged. The user owns the backup, encryption-key, restore, and deletion-reapplication procedures. |
| D-05 | The user initially owns OS, Docker, application, database, firewall, SSH, secrets, monitoring, updates, backups, restores, and incident handling. | Approved. An external technical partner or emergency contact is optional but recommended before production. |
| D-06 | The lean platform is Web/PWA only. | Approved. Apple/Google developer accounts, signing credentials, store privacy declarations, and native releases are not required. |
| D-07 | Kubernetes, microservices, message brokers, multi-region high availability, and offline write synchronization remain non-goals. | Confirmed. The MVP uses Docker Compose on one VPS without a broker or cluster. |
| D-08 | Auth0 EU remains selected for web-only OIDC using a confidential server-side client and secure cookie sessions. Flutter PKCE flows are removed. | Provider selection retained. Contract, cost, data-residency, subprocessor, retention/deletion, and email validations remain open. |
| D-09 | NestJS and PostgreSQL remain mandatory. The server-side monolith is approved; PHP/MariaDB, WordPress, and DeployNow are not selected. | Confirmed. Previous PHP/WordPress evaluations remain historical research only. |
| D-10 | IONOS remains the provider for the VPS, domain/DNS, and backup Object Storage. Auth0 and the transactional email provider remain external services. | Confirmed. Push services and app stores are no longer applicable. |
| D-11 | Training reporting uses an authorized, print-optimized browser view instead of a PDF worker and PDF file storage. | Approved. SR-4.2 and UC 4.2 are updated; other functional requirements remain unchanged. |
| D-12 | QA and accessibility use risk-based automation for critical domain/security rules, release smoke tests, semantic HTML, keyboard operation, labels, contrast/zoom checks, and one basic screen-reader pass. | Approved. No formal WCAG certification, native device lab, or large device matrix is planned. Applicable legal obligations still require review before production. |
| D-13 | Expected usage is 20–30 registered users, and functional requirements otherwise remain unchanged. | Confirmed. The baseline retains 64 system requirements and 31 stakeholder use cases for traceability. |

## 2. Approved technical baseline

| ID | Decision | Owner |
| --- | --- | --- |
| T-01 | Use the OIDC pair `(issuer, sub)` as the unique external identity key, separate from the internal user ID. Email addresses are not identity keys. Identity linking and unlinking are audited; changing issuers requires a migration. | Technical Lead and Security & Privacy Owner |
| T-02 | Target current stable Chrome, Edge, Firefox, and Safari on a best-effort basis. No formal legacy-browser matrix or native OS-version policy is maintained. PWA use is online-only. | Technical Lead |
| T-03 | Use Handlebars (`hbs`) for server-side templates, standard HTML forms, and minimal vanilla JavaScript/CSS. Do not introduce React, TanStack Query, a separate SPA, or a generated mobile client. | Technical Lead |
| T-04 | Use Docker Compose on one VPS with Caddy, NestJS, PostgreSQL, and a small cron/outbox worker. Use daily encrypted `pg_dump` exports to IONOS Object Storage; no separate worker host, broker, or registry unless a measured need appears. | User with Technical Lead |

T-01 is retained. The former native-mobile T-02 is replaced by the browser baseline. T-03 and T-04 are implementation choices within the approved lean direction.

## 3. Superseded directions

| Previous direction | Current lean baseline |
| --- | --- |
| React SPA plus native Flutter applications | Server-side NestJS monolith plus responsive Web/PWA |
| Managed Linux, managed PostgreSQL, or another managed platform | One IONOS VPS with initial user operation |
| Shared TSVS and external-partner operations | User operation initially; external partner optional later |
| PDF worker and PDF file storage | Authorized print-optimized browser view |
| Formal device lab and extensive accessibility certification | Risk-based QA and basic accessibility checks |
| Paused IONOS product selection | IONOS VPS selected; order and configuration pending |
| Apple/Google store preparation | Not required for Web/PWA |

[ProviderComparison.md](ProviderComparison.md) and [IonosOfferAnfrage.md](IonosOfferAnfrage.md) are retained only as decision history and must not be used unchanged for new orders.

## 4. Decision and approval tracker

Open items prevent Stage 0 from closing; closed items remain here for traceability.

| ID | Required outcome | Owner | Status |
| --- | --- | --- | --- |
| O-01 | Order and configure the IONOS VPS: German data center, AVV, resources, firewall, SSH keys, root access, and costs. | User | Open; VPS selected, order pending |
| O-02 | Select the web application-OIDC provider. | User/TSVS with Technical Lead | Closed; Auth0 EU selected for web-only OIDC |
| O-03 | Name an operational backup or emergency contact. | User | Open; optional but recommended before production |
| O-04 | Confirm Apple/Google accounts, signing, and store preparation. | User/TSVS | Closed; not required for Web/PWA |
| O-05 | Approve the technical baseline. | User/TSVS with Technical Lead | Closed; lean baseline approved 2027-01-01 |
| O-06 | Approve the acceptance fixtures and lean execution model. | Product Owner | Closed; approved 2027-01-01 |
| O-07 | Validate Auth0 EU web production features, data residency, DPA/SCC/subprocessors, retention/deletion, and costs. | User/TSVS with Technical Lead and Security & Privacy Owner | Open |
| O-08 | Configure encrypted off-server backups: German Object Storage region, private bucket, key management, lifecycle of at most 30 days, and restore test. | User | Open |
| O-09 | Select a low-volume transactional email provider for verification, deletion, and substitute notifications. | User | Open |
| O-10 | Configure domain, DNS, and Caddy-managed TLS. | User | Open |
| O-11 | Review and accept the operations runbooks for updates, monitoring, backup, restore, incidents, and deletion reapplication. | User | Open |
| O-12 | Confirm an owner and recorded outcome for every open operational point before final Stage 0 sign-off. External completion may continue into Stage 1. | Product Owner | Open |

## 5. Current sources and history

- [IONOS VPS product page](https://www.ionos.de/server/vps)
- [IONOS AVV information](https://www.ionos.de/hilfe/datenschutz/allgemeine-informationen-zur-datenschutz-grundverordnung-dsgvo/vereinbarung-zur-auftragsverarbeitung-avv-mit-ionos-abschliessen/)
- [IONOS Object Storage endpoints](https://docs.ionos.com/cloud/storage-and-backup/ionos-object-storage/endpoints)
- [Auth0 tenant regions](https://auth0.com/docs/get-started/auth0-overview/create-tenants)
- [Auth0 refresh-token revocation](https://auth0.com/docs/secure/tokens/refresh-tokens/revoke-refresh-tokens)

Earlier Managed Linux, DBaaS, Render, Upsun, WordPress, and DeployNow evaluations are preserved in [ProviderComparison.md](ProviderComparison.md) for history only.
