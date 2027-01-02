# PonyPlanner Provider Comparison

> **HISTORY ONLY — SUPERSEDED ON 2027-01-01.** The approved lean baseline is one IONOS VPS with initial user operation, a server-rendered NestJS/Web-PWA monolith, PostgreSQL, Web-only Auth0 OIDC, and print-optimized browser reporting. The evaluations below preserve the earlier decision process and **must not be used unchanged for new orders or implementation work**. Use the current baseline, architecture, and VPS runbook instead.

- **Status:** Superseded by the approved lean IONOS VPS baseline on 2027-01-01; retained for decision history only. Do not use unchanged for new orders.
- **Checked:** 2027-01-01 using the official sources listed below
- **Current baseline:** [Stage0Baseline.md](Stage0Baseline.md)
- **Current architecture:** [SystemArchitecture.md](SystemArchitecture.md)
- **Current VPS checklist:** [IonosVpsRunbook.md](IonosVpsRunbook.md)

## 1. Hosting comparison — historical evaluation

The mandatory baseline is managed production hosting in Germany with an AVV, managed PostgreSQL, encrypted backups expiring within at most 30 days, restore capability, RPO 24 hours, and RTO one business day. Kubernetes remains an explicit non-goal; any offering whose operating model requires Kubernetes needs separate approval.

| Criterion | IONOS managed Linux partner offering | Render Frankfurt | Upsun Fixed Germany |
| --- | --- | --- | --- |
| German location | IONOS states German hosting generally, but the exact partner offering, locations, and backup locations still require written confirmation. | Frankfurt is explicitly listed for Render services and PostgreSQL. Render Static Sites use a global CDN without a selectable region; a strict German baseline therefore requires the frontend to run as a Frankfurt web service. | `Germany (de-2)` / `de-2.upsun.com` is explicitly listed on Google Cloud and available to new organizations. |
| Application runtime | The partner page explicitly lists Docker Services and Docker Compose, closely matching the current Caddy/Docker architecture. | Web services, private services, background workers, and cron jobs cover the API and worker without customer-managed Kubernetes clusters or manifests. Provider internals were not assessed, so compliance with a strict reading of D-07 needs explicit user acceptance. | The application/service configuration is platform-specific; its runtime and orchestration model require a separate review against D-07. |
| PostgreSQL | Explicitly listed on the Managed Database and managed Linux partner pages. | Managed PostgreSQL is available in Frankfurt. | Managed PostgreSQL is available as a platform service. |
| Backup and retention | Individually agreed backup strategies are listed; retention, expiry, restore, and deletion reapplication are not yet specified. | Paid PostgreSQL offers point-in-time recovery with a three-day Hobby or seven-day Pro+ window. Logical backups are retained for seven days and stored in the database region. This fits the 30-day maximum; Free compute has no recovery capability. | Backups are replicated within the project region. Basic retains two daily backups; Advanced includes six daily, three weekly, and twelve monthly backups. Advanced or longer retention conflicts with the 30-day maximum unless customized; Basic fits the expiry and RPO target. |
| AVV / DPA | IONOS provides AVV information; exact product and partner coverage remain open. | An official Render DPA references GDPR and Standard Contractual Clauses. The DPA, subprocessors, and transfer mechanism require legal review. | An official Upsun DPA is available. The DPA, subprocessors, and transfer mechanism require legal review. |
| Operational fit | Closest architectural fit, but the contracting party and managed-scope evidence are less concrete than a self-service platform. | Simplest operational alternative if the frontend runs as a Frankfurt web service and the user accepts a US provider with DPA/SCC review. | Credible German region and DPA, but backup-schedule selection and platform-specific configuration need closer review. |
| Cost and support | Open; written partner offer required. | Open; concrete workspace, compute, database, and support plan required. Pro+ is needed for the seven-day recovery window. | Open; concrete schedule, retention, environment, and support plan required. |

**Hosting recommendation:** Render Frankfurt is the simplest operational alternative, provided a region-pinned frontend deployment (for example, a Frankfurt web service serving the React build) is validated and the user accepts both the provider's Kubernetes operating model and the US-provider DPA/SCC model. The IONOS partner offering is preferable if exact Docker Compose/Caddy compatibility and a German contracting model carry more weight. Upsun remains an alternative if its configuration model is accepted and backup retention is explicitly limited to the approved policy. The user has not delegated the final hosting choice.

### IONOS DeployNow evaluation

| Criterion | Official finding | Consequence for PonyPlanner |
| --- | --- | --- |
| React frontend | Deploy Now supports React single-page applications. Node.js is available in GitHub Actions for the build. | The React SPA and the public static event page can be built and deployed with Deploy Now. |
| German location | The FAQ states that a European customer's website is served from an IONOS data center in Germany. | This can satisfy the German location requirement for the static frontend. Logs, build systems, subprocessors, and backup locations still require contractual review. |
| Node.js BFF and API | The FAQ explicitly states that IONOS does not provide server-side rendering with Node.js on the runtime infrastructure. | The NestJS BFF and NestJS API cannot run on Deploy Now; they require a separate backend platform. |
| Background worker | Deploy Now documents cron jobs in its shared-hosting environment, with PHP-oriented examples, but no long-running Node.js runtime. | The NestJS worker requires a separate host or a significant redesign; Deploy Now cron jobs are not a drop-in replacement. |
| PostgreSQL | The Deploy Now database documentation provides MariaDB for PHP projects. | The required PostgreSQL database must be external, for example IONOS Managed Database, with network, security, AVV, backup, and deletion reviews. |
| Web server and TLS | Websites use Apache shared hosting; custom domains and TLS are supported. | Caddy is not used for the Deploy Now frontend. This is acceptable only as a documented frontend-specific deviation. |
| Web-session integration | The BFF would be on a different origin from the Deploy Now frontend. | Custom same-site domains, CORS, CSRF protection, and the secure-cookie strategy must be designed and tested. Flutter bearer-token calls are not affected by the cookie issue. |
| Backup and deletion | A static frontend is reproducible from Git. No product-specific personal-data backup/deletion assurance was found in the reviewed Deploy Now pages. | Backend RPO/RTO and the 30-day deletion policy must be implemented on the external backend/database platform; Deploy Now AVV coverage remains to be confirmed. |

**DeployNow result:** Deploy Now alone does not cover the PonyPlanner production architecture. It is an optional frontend component in a hybrid architecture, not a replacement for the backend, worker, or PostgreSQL platform. A hybrid can preserve the React SPA and German frontend hosting, but adds cross-origin/session integration, an additional provider relationship, and potentially higher total cost than an all-in-one platform.

**Full-stack question:** Deployment-only changes cannot make Deploy Now host the complete current solution. A full PHP/MariaDB re-platforming is theoretically conceivable, but would replace NestJS, PostgreSQL/Prisma, the Node.js worker/outbox, Caddy, and the web-session implementation. Shared-hosting limits, backup expiry, RPO/RTO, AVV coverage, and deletion procedures would still require proof. Auth0, transactional email, APNs/FCM, and the Apple/Google app stores would remain external services. The user confirmed on 2027-01-01 that NestJS and PostgreSQL remain mandatory; the PHP/MariaDB re-platforming option is rejected.

### IONOS VPS evaluation

| Aspect | Reference solution and consequence |
| --- | --- |
| Reference topology | One Linux VPS with Docker Compose, Caddy/TLS, the React frontend/BFF, NestJS API, worker, and PostgreSQL. Auth0 EU, transactional email, APNs/FCM, and the app stores remain external. The exact German data-center location must be selected and confirmed for the concrete VPS product. |
| Root and operations | IONOS provides guaranteed resources and full root access. OS, Docker, application, PostgreSQL, firewall, SSH, secrets, monitoring, updates, backups, and restores become the user's or technical partner's responsibility. A plain VPS therefore does not by itself satisfy the current managed-hosting wording in D-02. |
| Backup and restore | IONOS documents High-Speed Images as point-in-time snapshots and optional backup. For PostgreSQL, the baseline should additionally use daily application-consistent `pg_dump` exports, encrypted and stored off-server with at most 30-day retention. Completed deletions must be reapplied after every restore. Snapshots alone are not the approved database-backup procedure. |
| Availability | One VPS is a single point of failure and primarily scales vertically. The advertised infrastructure availability is not application high availability. RTO one business day must be proven with a documented restore to a replacement VPS. |
| AVV and location | IONOS states that the AVV has been part of its terms for new contracts since 19 July 2022. The concrete VPS product, German location, backup location, and subprocessors still need to be recorded in the order/contract evidence. |
| Cost | Budget for the VPS, backup/storage, external monitoring if used, and the technical partner. A concrete size and price require the expected club usage and an offer; the advertised entry price alone is not a total-cost estimate. |
| Architectural fit | Closest fit to the existing Docker Compose/Caddy/NestJS/PostgreSQL architecture and no Kubernetes requirement. It is attractive with a committed technical partner, but not the simplest option for self-operation. |

**VPS result:** An IONOS VPS is a strong architectural alternative if an external technical partner explicitly owns operations, monitoring, backups, and restores. In that case D-02 should be clarified to “IONOS VPS in Germany with externally managed operations.” Without that commitment, a managed platform remains the simpler and safer baseline.

### IONOS product map without a VPS

| Need | IONOS product | What to buy or specify |
| --- | --- | --- |
| Managed application runtime | **Managed Linux Application Services** from the IONOS partner network | Request an explicit scope for Docker Services/Docker Compose, Caddy, React/BFF, NestJS API, worker, patch management, monitoring, logging, backup strategy, German location, and second-level support. The contracting party and exact service boundaries must be written into the offer. |
| Managed PostgreSQL | **DBaaS PostgreSQL**, preferably the v2 API/model | Use this only if PostgreSQL is not already included in the managed Linux package. Select a German region, set `backup.retentionDays` to at most 30, and choose a German `backup.location`. Daily base backups, WAL uploads every five minutes, and PITR are documented; actual RPO/RTO and deletion reapplication still require testing. |
| Independent off-server exports | **IONOS CLOUD Object Storage** | Optional if the managed backup concept does not already satisfy the deletion policy. Use private buckets in Frankfurt or Berlin, encrypt `pg_dump` exports before upload, and enforce lifecycle expiry within 30 days. |
| Server-level backup | **IONOS CLOUD Backup Service** powered by Acronis | Optional only when the partner concept requires server-level backup. Backup Storage, Object Storage, and NFS targets are documented. Avoid paying for overlapping backup products without a clear responsibility matrix. |
| Custom image registry | **Private Container Registry** | Optional for custom Docker images and CI/CD; documented as encrypted at rest and available in FRA. Not required if the partner's deployment workflow already supplies a suitable registry. |
| Static/React frontend only | **Deploy Now** | Optional hybrid frontend only. The managed Linux/backend and PostgreSQL products are still required, as are the cookie/CORS/CSRF and cost reviews. |
| Kubernetes alternative | **Managed Kubernetes**, optionally with Private Container Registry and DBaaS PostgreSQL | Only after an explicit change to D-07. It adds cluster, ingress, upgrade, and operating complexity and is not the recommended IONOS baseline. |

**Recommended IONOS shopping list to validate:**

1. **Managed Linux Application Services** with the explicit Docker Compose/Caddy/NestJS/worker, operations, monitoring, backup, support, and German-location scope.
2. **PostgreSQL either included in that package or DBaaS PostgreSQL v2**, not both. For DBaaS, configure retention of at most 30 days and a German backup location, then prove restore and deletion reapplication.
3. **Object Storage or Backup Service only where the approved backup concept needs an additional target.** Do not buy overlapping backup products by default.
4. **Domain/DNS** as required. A separate TLS certificate purchase is not necessary when Caddy manages the certificates. IONOS states that the AVV is already included for new contracts; product coverage still needs to be recorded.

The prepared but unsubmitted request is available in [IonosOfferAnfrage.md](IonosOfferAnfrage.md).

Auth0 EU, transactional email, APNs/FCM, and Apple/Google developer accounts remain separate external purchases or accounts. Compute Engine/Cloud Server would be another self-managed server rather than a solution to the managed-operations requirement, and Deploy Now alone remains insufficient.

## 2. Application-OIDC comparison — historical evaluation

The required flows are Authorization Code Flow for the web BFF and Authorization Code Flow with PKCE for Flutter, with no mobile client secret. Germany is preferred and the EU is acceptable for this decision. AVV/DPA, stable `(issuer, sub)`, refresh-token rotation/revocation, logout, and user deletion are required.

| Criterion | Auth0 EU | authhost Managed Keycloak | Cloud-IAM Managed Keycloak |
| --- | --- | --- | --- |
| Region | EU tenant locality and data-hosting region are selectable; this is not a Germany-specific commitment. | Germany is the default location; other locations are available on request. | Frankfurt is listed for GCP and AWS; Azure Frankfurt is available on demand. |
| AVV / DPA | Okta provides GDPR resources and a Data Processing Addendum. Exact Auth0 product coverage, subprocessors, and SCCs require review. | DPA is explicitly included. | A GDPR DPA is explicitly provided. |
| PKCE | Explicitly documented for native applications and SPAs that cannot store a client secret. | Keycloak supports PKCE; the managed realm/client configuration must be verified. | Keycloak supports PKCE; the managed realm/client configuration must be verified. |
| Refresh tokens | Rotation is explicitly documented: each exchange returns a new refresh token and invalidates the previous one. Revocation is supported but DELETE operations are asynchronous and eventually consistent. | Keycloak supports refresh-token revocation/rotation configuration; the managed configuration and test evidence remain open. | Keycloak supports refresh-token revocation/rotation configuration; the managed configuration and test evidence remain open. |
| User lifecycle | Stable `user_id`/`sub`, email verification, logout, and permanent user deletion are documented. | Keycloak user administration is available; provider-specific admin, deletion, and audit procedures must be tested. | Keycloak user administration is available; provider-specific admin, deletion, and audit procedures must be tested. |
| Operations | No Keycloak installation or version upgrades to operate. | Operations, updates, backups, and 24/7 monitoring are provided within the agreed scope. | Paid customers control upgrade timing; cold backups before upgrades and monitoring/rollback support are documented. |
| Remaining validation | Production EU tenant/features, data-residency scope, DPA/SCC/subprocessors, backup/deletion retention, pricing/MAU, custom domain, and transactional email. | Concrete price, backup expiry, RPO/RTO, refresh rotation, admin access, and deletion procedure. | Concrete price, backup expiry, RPO/RTO, support, and deletion procedure. |

**OIDC selection:** Auth0 EU is selected as the baseline under the user's delegation because it has the lowest operational overhead and explicit official evidence for EU tenancy, PKCE, refresh-token rotation/revocation, stable `user_id`/`sub`, and user deletion. This is a provider selection, not a completed account setup or contract. authhost remains the alternative if German OIDC residency is later made mandatory.

**Security constraint:** because Auth0 refresh-token revocation is eventually consistent, the PonyPlanner API shall also enforce internal disabled/deleted account status. A deleted or disabled user shall be rejected even while a previously issued token remains temporarily valid.

## 3. Decision status — current status, historical evidence above

| ID | Outcome | Status |
| --- | --- | --- |
| P-01 | Select the hosting product and operating model. | **Closed:** one self-operated IONOS VPS selected on 2027-01-01; order and configuration remain open under O-01. Managed platforms and DeployNow are not selected. |
| P-02 | Select the application-OIDC provider. | Auth0 EU selected for **Web-only OIDC** with a confidential server-side client; external validation open under O-07. Flutter/PKCE is not part of the lean MVP. |
| P-03 | Confirm VPS region, AVV/DPA, subprocessors, backups, restore, support, and costs in the concrete order/contract. | Open under O-01 and O-08; use [IonosVpsRunbook.md](IonosVpsRunbook.md), not the historical offer draft. |
| P-04 | Confirm Auth0 EU production features, data-residency scope, DPA/SCC/subprocessors, retention/deletion, email, and costs. | Open under O-07 and O-09 |
| P-05 | Name support contacts and confirm whether Apple/Google accounts and signing preparation are needed. | Support/emergency contact open under O-03; Apple/Google accounts and signing are **closed as not required** under O-04. |

## 4. Official sources

### Hosting

- [IONOS data protection](https://cloud.ionos.de/datensicherheit)
- [IONOS Managed Database](https://cloud.ionos.de/managed/database)
- [IONOS Managed Linux Application Services](https://cloud.ionos.de/partner-network/product/managed.linux.application.services/de/)
- [IONOS Deploy Now product page](https://www.ionos.de/hosting/deploy-now)
- [IONOS Deploy Now FAQ](https://docs.ionos.space/docs/faq/)
- [IONOS Deploy Now database](https://docs.ionos.space/docs/database/)
- [IONOS Deploy Now cron jobs](https://docs.ionos.space/docs/cronjobs/)
- [IONOS VPS product page](https://www.ionos.de/server/vps)
- [IONOS VPS+ image documentation](https://www.ionos.de/hilfe/server-cloud-infrastructure/images-migrierte-cloud-server/image-neu-installieren-migrierte-cloud-server-und-vps-plus/)
- [IONOS AVV information](https://www.ionos.de/hilfe/datenschutz/allgemeine-informationen-zur-datenschutz-grundverordnung-dsgvo/vereinbarung-zur-auftragsverarbeitung-avv-mit-ionos-abschliessen/)
- [IONOS DBaaS PostgreSQL overview](https://docs.ionos.com/cloud/databases/postgresql/overview)
- [IONOS PostgreSQL backup and recovery](https://docs.ionos.com/cloud/databases/postgresql/overview/backup-recovery-and-migration)
- [IONOS Object Storage](https://docs.ionos.com/cloud/storage-and-backup/ionos-object-storage)
- [IONOS Object Storage endpoints](https://docs.ionos.com/cloud/storage-and-backup/ionos-object-storage/endpoints)
- [IONOS Backup Service overview](https://docs.ionos.com/cloud/backup-and-storage/backup-service/overview)
- [IONOS Private Container Registry](https://docs.ionos.com/cloud/containers/private-container-registry/overview)
- [IONOS Managed Kubernetes](https://cloud.ionos.de/managed/kubernetes)
- [Render regions](https://render.com/docs/regions)
- [Render service types](https://render.com/docs/service-types)
- [Render PostgreSQL backups](https://render.com/docs/postgresql-backups)
- [Render DPA](https://render.com/dpa)
- [Upsun regions](https://fixed.docs.upsun.com/development/regions.html)
- [Upsun PostgreSQL](https://fixed.docs.upsun.com/add-services/postgresql.html)
- [Upsun backups](https://fixed.docs.upsun.com/environments/backup.html)
- [Upsun DPA](https://upsun.com/trust-center/privacy/dpa/)

### Application OIDC

- [Auth0 tenant regions](https://auth0.com/docs/get-started/auth0-overview/create-tenants)
- [Auth0 Authorization Code Flow with PKCE](https://auth0.com/docs/get-started/authentication-and-authorization-flow/authorization-code-flow-with-pkce)
- [Auth0 refresh-token rotation](https://auth0.com/docs/secure/tokens/refresh-tokens/refresh-token-rotation)
- [Auth0 refresh-token revocation](https://auth0.com/docs/secure/tokens/refresh-tokens/revoke-refresh-tokens)
- [Auth0 user identification](https://auth0.com/docs/manage-users/user-accounts/identify-users)
- [Auth0 user accounts and email verification](https://auth0.com/docs/manage-users/user-accounts)
- [Auth0 user deletion](https://auth0.com/docs/manage-users/user-accounts/delete-users)
- [Okta GDPR resources](https://www.okta.com/legal/gdpr/)
- [authhost Managed Keycloak](https://authhost.de/en/keycloak)
- [Cloud-IAM regions](https://documentation.cloud-iam.com/references/cloud-providers.html)
- [Cloud-IAM DPA](https://documentation.cloud-iam.com/references/data-processing-agreement.html)
- [Cloud-IAM upgrades](https://documentation.cloud-iam.com/references/keycloak-upgrades.html)
- [Keycloak Server Administration Guide](https://www.keycloak.org/docs/latest/server_admin/index.html)
