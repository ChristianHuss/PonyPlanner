# IONOS-VPS-Bestell- und Betriebscheckliste für PonyPlanner

- **Status:** Entwurf für die freigegebene Lean-Variante; keine Bestellung erfolgt
- **Datum:** 2027-01-01
- **Nutzerbasis:** 20–30 registrierte Personen
- **Betrieb:** zunächst durch den Nutzer; ein externer Technikpartner ist optional
- **Architektur:** [SystemArchitecture.md](SystemArchitecture.md)
- **Baseline:** [Stage0Baseline.md](Stage0Baseline.md)
- **Implementierungsplan:** [ImplementationPlan.md](ImplementationPlan.md)

## 1. Bestellung und Konten

- [ ] **IONOS VPS mit Linux** bestellen und ausdrücklich ein deutsches Rechenzentrum bestätigen lassen. Root-Zugriff, IPv4, Vertragslaufzeit, Kündigungsfrist und Gesamtkosten dokumentieren.
- [ ] CPU, RAM und SSD zunächst klein dimensionieren und anhand des Performance-Smoke-Tests bei 20–30 Nutzern anpassen. Keine Hochverfügbarkeits- oder Cluster-Optionen kaufen.
- [ ] AVV- und Produktabdeckung sowie Verarbeitungsorte für VPS, Logs und Backups prüfen. Bei neuen IONOS-Verträgen ist die AVV laut IONOS bereits Bestandteil der AGB.
- [ ] IONOS-Konto mit Zwei-Faktor-Authentifizierung, einem aktuellen Wiederherstellungsweg und möglichst getrennten administrativen Zugängen absichern.
- [ ] **Domain und DNS** vorbereiten oder eine vorhandene Domain verwenden. A/AAAA-Einträge und die für Caddy benötigten Ports 80 und 443 einplanen.
- [ ] **IONOS Object Storage** in Frankfurt oder Berlin einrichten: privater Bucket, separater Zugangsschlüssel, deutsche Region, Kosten und Lifecycle-Regel mit Löschung nach höchstens 30 Tagen.
- [ ] **Auth0 EU** für einen vertraulichen serverseitigen Web-Client validieren: DPA/SCC, Subunternehmer, Datenresidenz, Retention/Löschung, Kosten und spätere Redirect-URLs.
- [ ] Einen **transaktionalen E-Mail-Anbieter** für geringe Volumina auswählen und Absenderdomain, SPF/DKIM/DMARC sowie Zustellungsprotokolle klären.
- [ ] Optional einen technischen Notfallkontakt benennen. Apple- und Google-Developer-Konten sind für Web/PWA nicht erforderlich.

## 2. VPS-Grundkonfiguration

- [ ] Ein aktuelles LTS-Linux verwenden und Sicherheitsupdates sowie den Reboot-Prozess dokumentieren.
- [ ] Einen Nicht-Root-Deployment-Benutzer mit SSH-Schlüsseln einrichten. Passwortanmeldung und direkte Root-Anmeldung nach Möglichkeit deaktivieren.
- [ ] Die Firewall auf notwendige Ports beschränken: HTTP/HTTPS und SSH nur von vertrauenswürdigen Adressen. Den PostgreSQL-Port nicht öffentlich freigeben.
- [ ] Docker Engine und Docker Compose installieren. Caddy, NestJS, PostgreSQL und den Cron-Worker mit Restart-Richtlinien und Ressourcenlimits betreiben.
- [ ] Datenträger beziehungsweise Volumes im Ruhezustand verschlüsseln und den Prozess für Schlüsseleingabe und Reboot dokumentieren. Gegebenenfalls auch Swap verschlüsseln.
- [ ] Secrets in Umgebungsdateien außerhalb von Git legen, die nur für den Root-Benutzer lesbar sind. Dateirechte restriktiv setzen und keine Secrets oder personenbezogenen Nutzdaten in Logs schreiben.
- [ ] Zeitsynchronisation aktivieren. Fachliche Datumslogik verwendet `Europe/Berlin`, technische Zeitstempel verwenden UTC.
- [ ] Log-Rotation und Speicherüberwachung einrichten.

## 3. Backup und Restore

- [ ] Täglich einen anwendungskonsistenten `pg_dump` erstellen, **vor dem Upload verschlüsseln** und in den privaten Object Storage in Deutschland hochladen.
- [ ] Den Verschlüsselungsschlüssel getrennt vom Backup und vom VPS verwalten. Schlüsselverlust und Schlüsselrotation im Runbook behandeln.
- [ ] Die Lifecycle-Regel auf höchstens 30 Tage setzen und die tatsächliche Löschung älterer Objekte stichprobenartig nachweisen.
- [ ] Backup-Exitstatus überwachen und bei fehlgeschlagenen oder ungewöhnlich kleinen Backups einen Alarm auslösen.
- [ ] Server-Snapshots nur als Zusatz verwenden, nicht als Ersatz für den anwendungskonsistenten Datenbank-Export.
- [ ] Einen Restore auf einem Ersatz-VPS dokumentieren: Datenbank wiederherstellen, Migrationen prüfen, Anwendung starten und **bereits vollzogene Löschungen vor der produktiven Nutzung nachziehen**.
- [ ] Eine RPO von 24 Stunden und eine RTO von einem Werktag vor dem Go-live und nach wesentlichen Infrastrukturänderungen nachweisen.

## 4. Releases und Updates

- [ ] Releases versionieren und vor jeder Datenbankmigration ein Backup erstellen. Prisma-Migrationen abwärtskompatibel halten.
- [ ] Einen dokumentierten Rollback für Anwendung und Datenbank bereit halten.
- [ ] Updates für Linux, Docker, NestJS, Prisma, PostgreSQL und abhängige Pakete planen und danach die kritischen Abläufe prüfen.
- [ ] Caddy-Zertifikate automatisch erneuern lassen und den Ablauf überwachen.
- [ ] CI mit Lint, Typprüfung, Unit-/Integrationstests und Build verwenden. Eine separate Registry ist nur nötig, wenn der gewählte Deployment-Workflow sie erfordert.

## 5. Monitoring und Incidents

- [ ] Einfache Checks für Uptime, Festplatte, CPU/RAM, Backup-Fehler, Cron-Fehler, E-Mail-Fehler, Zertifikatsablauf und auffällige Login-Fehler einrichten.
- [ ] Kein APM, SIEM oder anderer schwerer Observability-Stack einführen, solange die einfachen Checks ausreichen.
- [ ] Incident-Ablauf festlegen: Ursache eingrenzen, Schreibzugriffe gegebenenfalls stoppen, Beweise sichern, Backup/Restore entscheiden, Betroffene nach Bedarf informieren und Maßnahmen dokumentieren.
- [ ] Den Single Point of Failure akzeptieren und den Wechsel auf einen Ersatz-VPS in dokumentierten Abständen üben, um den RTO glaubwürdig zu halten.

## 6. Go-live-Abnahme

- [ ] Die Wiederherstellung erfüllt RPO/RTO; das Nachziehen von Löschungen ist nachgewiesen.
- [ ] Kritische Fach-, Berechtigungs- und Löschtests bestehen.
- [ ] Der Performance-Smoke-Test für 20–30 erwartete Nutzer weist am 95. Perzentil eine Antwortzeit unter zwei Sekunden nach.
- [ ] Tastaturbedienung, Labels, Kontrast, Zoom/Reflow und ein einfacher Screenreader-Durchlauf sind geprüft; offene rechtliche Punkte sind geklärt.
- [ ] Nicht authentifizierte Zugriffe auf Anwendungsdaten werden serverseitig abgelehnt; Namenseinträge in Plänen bleiben nur für registrierte Nutzer sichtbar.
- [ ] Der Nutzer hat Betrieb, Monitoring, Backup, Restore und Incident-Runbooks sowie Restrisiken akzeptiert.

## 7. Bewusst nicht erforderlich

- Kubernetes, Managed DBaaS, separate Worker-Hosts, Redis oder Kafka
- APNs/FCM, native Apps und Apple-/Google-Developer-Konten
- PDF-Worker oder PDF-Dateispeicher
- Formale WCAG-Zertifizierungen oder große Gerätelabore
- Multi-Region- oder Hochverfügbarkeitscluster

## 8. Offizielle Quellen

- [IONOS VPS](https://www.ionos.de/server/vps)
- [IONOS AVV-Informationen](https://www.ionos.de/hilfe/datenschutz/allgemeine-informationen-zur-datenschutz-grundverordnung-dsgvo/vereinbarung-zur-auftragsverarbeitung-avv-mit-ionos-abschliessen/)
- [Object Storage](https://docs.ionos.com/cloud/storage-and-backup/ionos-object-storage)
- [Object Storage Endpoints](https://docs.ionos.com/cloud/storage-and-backup/ionos-object-storage/endpoints)
- [Auth0 Tenant Regions](https://auth0.com/docs/get-started/auth0-overview/create-tenants)
- [Auth0 Refresh-Token Revocation](https://auth0.com/docs/secure/tokens/refresh-tokens/revoke-refresh-tokens)
