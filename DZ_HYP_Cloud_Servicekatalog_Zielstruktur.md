# DZ HYP – Cloud-Servicekatalog: Zielstruktur der Servicesteckbriefe

Fassung 0.1 – Diskussionsentwurf | 11.12.2026

| Merkmal | Beschreibung |
| --- | --- |
| Zweck | Einheitlicher Zuschnitt der Querschnittsstandards und technischen Servicesteckbriefe für die DZ HYP |
| Geltungsbereich | Azure-Plattformdienste und Azure-Workload-Dienste einschließlich relevanter technischer Abhängigkeiten |
| Grundlage | Bisherige Serviceübersicht mit 24 Cloud Services, Azure-Bestandsaufnahme vom 19.10.2026 und bisherige Abstimmungen zum Steckbriefmodell |
| Verbindlichkeit | Vorschlag zur Abstimmung durch IT-CT, keine Produkt- oder Architekturfreigabe |
| Folgeschritt | Aktuelle Inventur, Abgleich mit der Serviceübersicht und Abstimmung des Dienstregisters für `servicebrief-v2` |

## 1. Ziel und Grundprinzip

Ein Servicesteckbrief beschreibt einen eigenständigen technischen Regelungsgegenstand. Er legt fest, wie ein Dienst sicher bereitgestellt, konfiguriert, genutzt und betrieben werden soll.

Die Anzahl der Azure-Produkte, Azure-Ressourcentypen oder bestellbaren Leistungen bestimmt nicht die Anzahl der Steckbriefe. Entscheidend ist, ob ein Gegenstand einen eigenen, fachlich zusammenhängenden Sollkatalog benötigt.

Die bisherigen 16 Servicefamilien bleiben als Navigations- und Migrationsstruktur erhalten. Sie sind im Zielbild keine eigenständigen Sollkataloge mehr. Während der Überführung bleiben die bisherigen Familiensteckbriefe für ihren noch gültigen Geltungsbereich bestehen.

Ein Steckbrief muss in sich schlüssig sein. Er enthält alle konkreten Anforderungen, die für seinen Gegenstand erforderlich sind, einschließlich der dienstspezifischen Ausprägung der Querschnittsstandards. Ein Verweis allein ersetzt keinen erforderlichen Sollwert.

## 2. Entscheidungsbaum: Wann entsteht ein eigener Steckbrief?

Die Fragen sind in der folgenden Reihenfolge zu prüfen. Ein eigener Azure-Ressourcentyp ist ein Indiz, aber kein automatisches Entscheidungskriterium.

1. Liegt der Gegenstand im Geltungsbereich des Cloud-Servicekatalogs?
   - Ja: weiter mit Frage 2.
   - Nein: als externe Abhängigkeit oder außerhalb des Geltungsbereichs dokumentieren. Kein Azure-Servicesteckbrief.
   - Unklar: Geltungsbereich als offene Entscheidung aufnehmen.
2. Wird der Gegenstand tatsächlich genutzt oder ist seine Aufnahme ausdrücklich vorgesehen?
   - Technisch vorhanden oder genutzt: weiter mit Frage 3. Dabei sind produktive und nicht produktive Umgebungen zu berücksichtigen.
   - Nur im organisatorischen Katalog, in Terraform, als Policy oder als vorbereitete DNS-Zone vorhanden: Nutzung gesondert prüfen.
   - Ausschließlich perspektivisch: als Planungskandidat führen. Ein verbindlicher Steckbrief entsteht erst im vorgesehenen Aufnahmeverfahren.
   - Nicht ausreichend erhebbar: Erhebungsbedarf dokumentieren. Keine Nutzung unterstellen.
3. Handelt es sich um eine allgemeine, dienstübergreifende Anforderung?
   - Ja: dem fachlich führenden Querschnittsstandard zuordnen. Kein zusätzlicher technischer Steckbrief nur für diese Anforderung.
   - Nein, es handelt sich um den Dienst, der eine solche Leistung technisch erbringt: weiter mit Frage 4. Azure Monitor und die allgemeine Pflicht zur Protokollierung sind unterschiedliche Regelungsgegenstände.
4. Handelt es sich um eine gemeinsam genutzte technische Ressource?
   - Ja, beispielsweise einen Storage Account: gemeinsame Einstellungen in den betroffenen Dienststeckbriefen berücksichtigen. Keine separate Produktbeschreibung allein wegen der gemeinsamen Ressource. Eigenständigen Regelungsbedarf nach Frage 5 trotzdem prüfen.
   - Nein: weiter mit Frage 5.
5. Besitzt der Gegenstand einen eigenständigen technischen Regelungsbedarf?
   - Prüfe, ob er ein wesentlich eigenes Sicherheits-, Berechtigungs-, Netzwerk- oder Verschlüsselungsmodell besitzt.
   - Prüfe, ob Bereitstellung, Skalierung, Herstellerleistung, Wiederherstellung, Kosten oder Lebenszyklus wesentlich eigenständig geregelt werden müssen.
   - Prüfe, ob ein großer Teil seiner Sollwerte nicht sinnvoll im übergeordneten Steckbrief aufgehen kann.
   - Prüfe, ob er unabhängig von einem übergeordneten Dienst betrieben, konfiguriert oder geändert wird und dafür einen eigenen, zusammenhängenden Sollkatalog benötigt.
   - Wenn ein wesentlicher eigenständiger Regelungsbedarf besteht: eigener technischer Servicesteckbrief.
   - Andernfalls: weiter mit Frage 6.
6. Handelt es sich um eine Variante desselben Dienstes?
   - Ja, und nur ein Teil der Sollwerte unterscheidet sich: Leistungsprofil innerhalb des Steckbriefs. Beispiel: SMB und NFS bei Azure Files.
   - Ja, aber lediglich Leistungsgrenzen unterscheiden sich: im Abschnitt Leistungsgrenzen beschreiben. Kein zusätzliches Profil erforderlich.
   - Ja, aber das Hosting-, Sicherheits- oder Betriebsmodell ist grundlegend verschieden: zurück zu Frage 5. Eigenständige Steckbriefe prüfen. Beispiel: Logic Apps Standard und Consumption.
   - Nein: weiter mit Frage 7.
7. Kann der Gegenstand vollständig und eindeutig als Komponente eines anderen Dienstes geregelt werden?
   - Ja: verbindlicher Unterabschnitt im übergeordneten Steckbrief. Beispiel: NSGs und Route Tables innerhalb des VNet-Steckbriefs oder WAF Policies innerhalb des Application-Gateway-Steckbriefs.
   - Nein: einen eigenständigen Steckbrief prüfen. Ein kompakter Sollkatalog mit derselben Grundstruktur bleibt als Ausnahme möglich, wenn ein eigener Regelungsgegenstand besteht, aber nur wenige Kapitel fachlich relevant sind.
8. Abschließende Konsistenzprüfung
   - Hat jede relevante Einstellung einen fachlich führenden Regelungsort?
   - Ist der Steckbrief ohne Zusammenlesen mehrerer anderer Steckbriefe für seinen Gegenstand nutzbar?
   - Sind Abhängigkeiten und Zuständigkeiten eindeutig beschrieben?
   - Sind gemeinsam genutzte Ressourcen und ihre Sollwerte widerspruchsfrei?
   - Ist nachvollziehbar, welche Profile und Komponenten abgedeckt sind?
   - Kann der Gegenstand vollständig aus dem Azure-Inventar, den relevanten Nachweisen und dem Dienstregister abgeleitet werden?
   - Führt die Aufteilung zu einer tatsächlichen Verbesserung der Verständlichkeit oder lediglich zu zusätzlichem Pflegeaufwand?

Die organisatorische Bestellbarkeit ist in keinem Schritt ein Zuschnittskriterium. Zentral betriebene Dienste benötigen ebenfalls verbindliche Konfigurationsvorgaben.

### 2.1 Ergebnisarten der Entscheidung

| Ergebnis | Bedeutung | Beispiel |
| --- | --- | --- |
| Eigenständiger Dienststeckbrief | Eigener zusammenhängender Sollkatalog | Azure Blob Storage |
| Leistungsprofil | Abweichende Sollwerte innerhalb desselben Dienstes | Azure Files SMB und NFS |
| Komponente | Regelung innerhalb eines übergeordneten Steckbriefs | NSG, Route Table, AKS Node Pool |
| Gemeinsam genutzte Ressource | Einstellungen werden in den betroffenen Steckbriefen abgedeckt und harmonisiert | Storage Account |
| Querschnittsstandard | Dienstneutrale Regelung mit konkreter Ausprägung in den betroffenen Dienststeckbriefen | Monitoring & Observability |
| Externe Abhängigkeit oder separates Konzept | Kein eigenständiger Azure-Steckbrief in diesem Katalog, aber verbindlicher Regelungsort erforderlich | JFrog Artifactory, sofern außerhalb des Azure-Katalogs |
| Inventur- oder Entscheidungskandidat | Zuschnitt oder Nutzung noch nicht belastbar geklärt | Azure Cosmos DB im Oktober-Bestand nicht nachgewiesen |

## 3. Neue Dokumentlandschaft

```text
Cloud-Servicekatalog DZ HYP
├── 00 Grundlagen
│   ├── Modell der Servicesteckbriefe
│   ├── Dienstübersicht und Geltungsbereich
│   └── Schutzprofil, Nutzungsformen und Dokumentationsgrundsätze
├── 01 Querschnittsstandards
│   └── QS-01 bis QS-12 gemäß Modell 1.2
├── 02 Technische Servicesteckbriefe
│   ├── 01 Storage Services
│   ├── 02 Database Services
│   ├── 03 Integration, Messaging & Eventing
│   ├── 04 Secrets, Key & Certificate Management
│   ├── 05 Networking & Connectivity
│   ├── 06 Compute Services
│   ├── 07 Kubernetes Services
│   ├── 08 Artifact & Container Registry Services
│   ├── 09 Application Runtime
│   ├── 10 Hybrid Server Management
│   ├── 11 Data & Analytics Services
│   ├── 12 AI Services
│   ├── 13 Monitoring & Observability
│   ├── 14 Backup & Recovery
│   ├── 15 Identity & Access Management
│   └── 16 Security Services
└── 03 Archiv und Migration
    ├── Bisherige Familiensteckbriefe nach wirksamer Ablösung
    ├── Generierte Kennungsumsetzungstabellen
    └── Abgelöste Dokumentfassungen
```

Das Dienstregister, die Kennungsumsetzung, die Erhebungen und die Prüfergebnisse sind Arbeitsdaten des Skills. Sie müssen nicht als eigenständige veröffentlichte Confluence-Seiten gepflegt werden. Noch gültige Familiensteckbriefe verbleiben bis zur ausdrücklichen Ablösung im aktuellen Bestand und nicht im Archiv.

### 3.1 Querschnittsstandards

Die Querschnittsstandards bilden eine eigenständige Dokumentebene. Sie beschreiben gemeinsame Anforderungen und keine einzelnen technischen Produkte.

| Bisheriges Kürzel | Bisheriger Querschnittsbereich | Inhalt des Standards |
| --- | --- | --- |
| KEY | Secrets, Key & Certificate Management | Umgang mit Geheimnissen, Schlüsseln und Zertifikaten, Schlüsselhoheit, Rotation und Lebenszyklus |
| NET | Networking & Connectivity | Zulässige Netzanbindungen, private Kommunikation, Segmentierung, Namensauflösung, Verkehrsfilterung und Verantwortlichkeiten |
| MON | Monitoring & Observability | Protokollklassen, Sammlung, Aufbewahrung, Überwachung, Alarmierung und Reaktionsklassen |
| BAK | Backup & Recovery | Sicherungsumfang, Wiederherstellbarkeit, Nachweis der Abdeckung und Wiederherstellungstests |
| IAM | Identity & Access Management | Identitäten, Berechtigungsmodell, privilegierte Zugriffe, technische Identitäten und Rezertifizierung |
| SEC | Security Services | Sicherheitsbewertung, Bedrohungserkennung, Detektionsquellen und Vorfallsbearbeitung |

Die sechs überführten Standards behalten ihre bisherigen Anforderungskürzel. QS-02 ist gemäß bisheriger Abstimmung die Dokument-ID für Monitoring & Observability. Die vollständigen Namen, Nummern und Zuschnitte der zwölf Standards sind unverändert aus Modell 1.2 zu übernehmen. Die vollständige Fassung 1.2 liegt für diesen Entwurf nicht vor. Die sechs weiteren Standards und die übrigen QS-Nummern werden deshalb nicht erfunden.

Ein technischer Dienst, der eine Querschnittsleistung erbringt, erhält bei eigenständigem Regelungsbedarf trotzdem einen eigenen Steckbrief. Beispielsweise regelt der Monitoring-Standard die Pflicht zur Überwachung, der Azure-Monitor-Steckbrief regelt die technische Bereitstellung und der Blob-Storage-Steckbrief die konkret erforderliche Blob-Diagnostik.

### 3.2 Einheitlicher Aufbau der technischen Steckbriefe

| Bestandteil | Inhalt |
| --- | --- |
| Kopfdaten | Dienstname, Geltungsbereich, Ressourcen, Funktionen, Leistungsprofile, Nutzungsform, Abhängigkeiten, Owner, Bereitstellung, Standort, Schutzprofil und Status |
| Kurzbeschreibung, Lesehilfe und Abgrenzung | Leistungsumfang und Verhältnis zu anderen Dokumenten |
| Abschnitt 1 | Konkreter Sollkatalog einschließlich technischer und sicherheitsbezogener Konfiguration, Überwachung und Leistungsgrenzen |
| Abschnitt 2 | Servicelevel und technische Wiederherstellung einschließlich Abhängigkeiten und Wiederanlauf |
| Abschnitt 3 | Zuständigkeiten und Beiträge von Plattform, Workload-Team und weiteren zulässigen Rollen |
| Abschnitt 4 | Herstellerleistung, Vertrags- und Kostenaspekte |
| Abschnitt 5 | Offene Entscheidungen und datierter Bestandsabgleich gemäß Modell |
| Abschnitt 6 | Verfahrensbezogene Vorgaben |
| Abschnitt 7 | Abdeckung und begründete Anwendbarkeit der zwölf Querschnittsstandards |
| Anhang | Technische Umsetzungsorte und Nachweisbezug |

Die exakten Kapitelüberschriften, Tabellen und Pflichtfelder ergeben sich aus dem führenden Modell 1.2 und der darauf abgestimmten Gliederungsreferenz. Die fünf bisherigen Pflichtspalten des Sollkatalogs bleiben erhalten. Bei mehreren Profilen kommt die Spalte „Gilt für“ hinzu. Die Herkunft migrierter Kennungen wird separat geführt. Nicht anwendbare Pflichtkapitel sind zu begründen. Der Umfang ergibt sich aus dem Regelungsbedarf, nicht aus einer Mindestzahl an Sollwerten.

## 4. Vorgeschlagene Struktur der technischen Servicesteckbriefe

Die folgenden Tabellen beschreiben den vorgesehenen Regelungsumfang und begründen den Zuschnitt. Sie legen noch keine einzelnen Sollwerte, freigegebenen SKUs, Profile, Betriebsformen oder Produktfreigaben fest.

Bestandsstatus bezieht sich ausschließlich auf die Erhebung vom 19.10.2026. „P“ bedeutet Ressourcen in produktiv gekennzeichneten Resource Groups beziehungsweise dokumentierten Produktivbetrieb. „NP“ bedeutet nur nicht produktiver Bestand. „I“ bezeichnet einen Inventurkandidaten mit weiterem Nachweisbedarf. Eine produktiv getaggte Ressource beweist nicht automatisch die aktive Nutzung jeder ihrer Funktionen. Sämtliche neuen Kürzel sind Vorschläge. Die bestehenden Familienkürzel bleiben reserviert. KUB bleibt bei der unmittelbaren Überführung erhalten.

### 4.1 Storage Services (bisher STO)

| Steckbrief / Kürzel | Inhalt und enthaltene Komponenten | Begründung für eigenen Steckbrief | Bestandsstatus |
| --- | --- | --- | --- |
| Azure Blob Storage (BLOB) | Storage Account, Blob Service, Container, Blob-Typen, Zugriffsverfahren, Lifecycle Management, Versionierung, Soft Delete, Immutability, Replikation, Netz- und Diagnosekonfiguration | Eigenes Objektmodell und eigene Data-Plane-API. Objektspeicherung besitzt andere Zugriffsmuster, Wiederherstellungs- und Aufbewahrungsmechanismen als Files, Queue oder Table | I: 113 Storage Accounts, 56 in Produktion. Blob-Nutzung je Konto erheben |
| Azure Files (FILE) | Storage Account, File Shares, SMB und NFS als Profile, Protokoll- und Identitätskonfiguration, Quotas, Snapshots, Wiederherstellung, Netzwerkzugang | Eigenes Dateifreigabe- und Berechtigungsmodell mit Mount- und Protokollanforderungen. SMB und NFS werden im selben Dokument abgegrenzt, solange die gemeinsamen Sollwerte überwiegen | I: Azure File Sync vorhanden, tatsächliche Shares und Protokolle erheben |
| Azure Data Lake Storage Gen2 (ADLS) | Storage Account mit Hierarchical Namespace, File Systems, Verzeichnisse, ACLs, DFS- und Blob-Endpunkte, Zugriff und Wiederherstellung | Eigenständige Data-Lake-Nutzung mit hierarchischer Verzeichnisstruktur, ACL-Modell und abweichenden Dienstgrenzen | I: Databricks vorhanden, HNS und konkrete Nutzung nicht belegt |
| Azure File Sync (FSYNC) | Storage Sync Service, Sync Groups, Cloud und Server Endpoints, Sync Agents, Cloud Tiering, Synchronisationszustand, Wiederanlauf | Eigenes hybrides Synchronisationsverfahren mit Agenten, Serverabhängigkeit und eigenständigem Betriebs- und Wiederanlaufbedarf | P: 1/1 |

Azure Storage Account ist kein eigener Steckbrief. Es handelt sich um die gemeinsame Bereitstellungsressource für mehrere Storage-Dienste. Einstellungen wie Public Network Access, Shared Key Access, Verschlüsselung, TLS und Redundanz werden in den jeweils betroffenen Steckbriefen konkret beschrieben. Die Anforderungen werden im Quercheck gegen ihren tatsächlichen Geltungsbereich geprüft. Bei inkompatiblen Anforderungen ist eine Trennung der Accounts als Architekturentscheidung zu betrachten.

Blob-Container, File Shares und Data-Lake-Verzeichnisse benötigen keine eigenen Steckbriefe, da sie jeweils Teil des fachlichen Daten- und Konfigurationsmodells ihres Dienstes sind.

Azure Queue Storage und Azure Table Storage werden bei bestätigter Nutzung unter Integration beziehungsweise Database Services beschrieben. Ihre bloße Verfügbarkeit in einem Storage Account belegt keine Nutzung.

### 4.2 Database Services (bisher DBS)

| Steckbrief / Kürzel | Inhalt und enthaltene Komponenten | Begründung für eigenen Steckbrief | Bestandsstatus |
| --- | --- | --- | --- |
| Azure SQL Database (SQLDB) | Logical SQL Server, Datenbanken, Elastic Pools und SQL Job Agent soweit eingesetzt, Identität, Netzwerk, Verschlüsselung, Auditing, Backup und Failover | Relationale PaaS-Datenbank mit eigenem SQL-Server-/Datenbankmodell, Sicherheitsfunktionen und Wiederherstellungsverfahren | P: 11/11 Datenbanken, 5/5 Logical Server, 1/1 Job Agent |
| Azure Database for MySQL Flexible Server (MYSQL) | Server, Datenbanken, Serverparameter, TLS, Identität, Netzanbindung, Hochverfügbarkeit, Backup und Wiederherstellung | Eigenes Datenbank- und Betriebsmodell, eigene Parameter, Rollen und Wiederherstellungsoptionen | P: 4/1 |
| Azure Database for PostgreSQL Flexible Server (PGSQL) | Server, Datenbanken, Rollen, Extensions, Serverparameter, Netzwerk, Verschlüsselung, HA und Backup | Eigenes Berechtigungs- und Erweiterungsmodell sowie eigene Betriebs- und Wiederherstellungsmechanismen | P: 3/2 |
| Azure Cosmos DB (COSMOS) | Accounts, APIs, Datenbanken und Container, Konsistenz, Partitionierung, Durchsatz, Zugriff, Replikation und Backup | Eigenes verteiltes Datenmodell mit API- und konsistenzabhängigen Sollwerten, Skalierung und Wiederherstellung | I: Fotoeintrag, im Oktober kein Bestand nachgewiesen |
| Azure Table Storage (TABLE) | Storage Account, Table Service, Tabellen, Partition- und Row Keys, Zugriff, Netzwerk und Datenwiederherstellung | Eigenständiges NoSQL-Tabellenmodell mit anderer Data-Plane-API und anderen Leistungs- und Wiederherstellungsgrenzen als Blob Storage | I: Nutzung gesondert erheben |

Logical SQL Server und Datenbanken werden gemeinsam behandelt, weil der Logical Server wesentliche übergeordnete Konfigurationen für die Datenbanken bereitstellt. Der SQL Job Agent wird zunächst dem SQL-Dienst zugeordnet. Ein eigener Steckbrief ist nur bei einem wesentlich eigenständigen Betriebs- oder Sicherheitsregelungsbedarf zu prüfen.

### 4.3 Integration, Messaging & Eventing (bisher INT)

| Steckbrief / Kürzel | Inhalt und enthaltene Komponenten | Begründung für eigenen Steckbrief | Bestandsstatus |
| --- | --- | --- | --- |
| Azure Logic Apps (LOGIC oder getrennte Kürzel) | Workflows, Trigger, Actions, Connectoren und API Connections, Identitäten, Netzgrenzen, Ausführungshistorie, Fehlerbehandlung und Wiederanlauf | Eigenständige Integrationslaufzeit mit Zugriff auf angebundene Systeme und eigenem Ausführungs- und Betriebsmodell | P: 10/4 Logic Apps, 7/6 API Connections. Hostingmodelle erheben |
| Azure Event Grid (EVGRID) | System Topics, weitere Topic-Typen nur bei Nutzung, Event Subscriptions, Filter, Zustellidentitäten, Retry und Dead Letter | Eigenes ereignisorientiertes Zustellungsmodell mit Abonnement-, Berechtigungs- und Zustellanforderungen | P: 104/53 System Topics. Eigenständige Nutzung gegenüber automatisch erzeugten Topics prüfen |
| Azure Queue Storage (QUEUE) | Storage Account, Queue Service, Queues, Nachrichtenlebensdauer, Zugriff, Consumer-Verhalten, Fehler- und Wiederanlaufkonzept | Eigenes asynchrones Nachrichtenmodell mit anderen Verarbeitungs- und Zustellanforderungen als Blob oder Table Storage | I: Nutzung gesondert erheben |

Logic Apps Standard und Consumption erhalten getrennte Steckbriefe, wenn beide Hostingmodelle genutzt werden und der eigenständige Regelungsbedarf bestätigt ist. API Connections sind zunächst Komponenten der Integrationslaufzeit und kein zusätzlicher Produktsteckbrief.

Für ausschließlich automatisch durch andere Dienste erzeugte Event Grid System Topics kann die vollständige Regelung im auslösenden Dienst ausreichen. Falls zentrale Event-Verteilung, eigene Event Subscriptions oder übergreifende Event-Grid-Konfiguration genutzt werden, ist ein eigener Steckbrief sinnvoll. Service Bus, Event Hubs und API Management sind nach dem Oktober-Bestand keine nachgewiesenen aktiven Dienstkandidaten. Sie werden bei neuer Nutzung erneut bewertet.

### 4.4 Secrets, Key & Certificate Management (bisher KEY)

| Steckbrief / Kürzel | Inhalt und enthaltene Komponenten | Begründung für eigenen Steckbrief | Bestandsstatus |
| --- | --- | --- | --- |
| Azure Key Vault (AKV) | Vault, Secrets, Keys, Certificates, Zugriffsmodell, Netzschutz, Soft Delete, Purge Protection, Rotation, Protokollierung und Wiederherstellung | Eigenständiger zentraler Dienst zur sicheren Verwaltung kryptografischer und vertraulicher Objekte mit eigenem Lebenszyklus und Sicherheitsmodell | P: 99/50 Vaults |

Secrets, Keys und Certificates sind keine separaten Steckbriefe. Sie teilen Vault-Konfiguration, Zugriffs- und Netzwerkmodell, unterscheiden sich aber in ihren Objekt- und Lebenszyklusanforderungen. Diese werden in eigenen Unterabschnitten festgelegt. Bei einem tatsächlich eingesetzten Managed HSM wäre dessen eigener Betriebs- und Sicherheitsumfang gesondert zu prüfen.

Der Querschnittsstandard KEY regelt die allgemeinen Anforderungen an Geheimnisse und Schlüssel. Der AKV-Steckbrief regelt die konkrete technische Umsetzung.

### 4.5 Networking & Connectivity (bisher NET)

| Steckbrief / Kürzel | Inhalt und enthaltene Komponenten | Begründung für eigenen Steckbrief | Bestandsstatus |
| --- | --- | --- | --- |
| Azure Virtual Network (VNET) | VNets, Subnets, Adressierung, Peering, NSGs, gegebenenfalls Application Security Groups, Route Tables und UDRs, Subnet Delegations, Service Endpoints, DNS-Anbindung und Segmentierung | Eigenständige Grundlage der Netzwerksegmentierung, des Routings und der Workload-Anbindung. Die zugehörigen Komponenten bilden gemeinsam das Regelwerk für ein VNet | P: 50/24 VNets, 149/70 NSGs, 48/27 Route Tables |
| Azure Firewall (AFW) | Firewall, Firewall Policies, Rule Collection Groups, IP Groups, DNAT, Netzwerk- und Anwendungsregeln, gegebenenfalls SKU-abhängige Funktionen, Logging und HA | Zentraler Verkehrsfilter mit eigenem Regelwerk, Betriebsmodell, Durchsatz, Kosten und Sicherheitsgrenzen | P: 1/1 Firewall und Policy, 116/116 IP Groups |
| Azure Application Gateway (AGW) | Frontends, Listener, Zertifikatsanbindung, Backend Pools, HTTP Settings, Routing, Health Probes, WAF Policies, Managed und Custom Rules, Exclusions | Eigenständiger HTTP(S)-Veröffentlichungsdienst mit eigenem TLS-, Routing-, WAF-, Skalierungs- und Verfügbarkeitsmodell | P: 2/1 Gateways, 21/12 WAF Policies insgesamt. Zuordnung prüfen |
| Azure Load Balancer (ALB) | Frontends, Backend Pools, Load-Balancing Rules, Health Probes, HA Ports und Outbound Rules soweit genutzt | Eigenständige L4-Verkehrsverteilung mit eigenem Regel- und Verfügbarkeitsmodell, nicht durch Application Gateway abgedeckt | P: 17/6 interne Load Balancer |
| Azure Private Link (PLINK) | Private Endpoints, Verbindungen und Genehmigungen, Netzwerkintegration, DNS-Zuordnung, gegebenenfalls Private Link Services | Dienstübergreifend eingesetzter privater Anbindungsmechanismus mit eigenem Verbindungs- und Genehmigungsprozess. Der eigene Steckbrief vermeidet unkoordinierte Regeln für zentral verwaltete Anbindungen | P: 323/161 Private Endpoints. Eigenständige Private Link Services erheben |
| Azure Private DNS (PDNS) | Private DNS Zones, Records, VNet Links, Registrierung, zentrale Namensauflösung und Anbindung an Private Endpoints | Eigenständiger privater DNS-Namensraum mit spezifischem Auflösungs- und Verknüpfungsmodell | P: 59/57 Zonen, 70/68 VNet Links |
| Azure DNS (DNS) | Public DNS Zones, Records, Delegation, Berechtigungen und Lebenszyklus öffentlicher Einträge | Öffentliches autoritatives DNS mit anderen Expositions- und Delegationsanforderungen als Private DNS | P: 3/3 Zonen |
| Azure DNS Private Resolver (DNSR) | Inbound und Outbound Endpoints, DNS Forwarding Rulesets, VNet-Verknüpfung und Weiterleitung | Eigenständiger hybrider Auflösungs- und Weiterleitungsdienst mit eigenen Routing- und Betriebsabhängigkeiten | P: 1/1 Resolver, 2 Endpoints, 1 Ruleset |
| Azure ExpressRoute (EXR) | Circuits, Direct Port, Peering, Gateways, Connections, Routing, Redundanz, Überwachung und Wiederanlauf | Eigenständige private WAN-Konnektivität mit Providerabhängigkeit, BGP, Kapazitäts- und Verfügbarkeitsanforderungen | P: je 1 Circuit, Direct Port, Gateway und Connection |
| Azure Network Security Perimeter (NSP) | Perimeter, Profile, Associations, Access Rules, Übergang vom Lern- zum Durchsetzungsbetrieb soweit relevant, Diagnose | Eigenständiges PaaS-übergreifendes Abgrenzungs- und Regelmodell. Nicht mit NSGs für VNet-Verkehr gleichzusetzen | P: 4/2. Einsatzmodus und Zuordnung prüfen |
| Azure Bastion (BAST) | Bastion Host, SKU, Netzvoraussetzungen, Zugriffswege, Authentisierung, Protokollierung und Betriebsgrenzen | Eigenständiger administrativer Zugangsweg. Eigene Sicherheits- und Betriebsanforderungen, wenn als Betriebsleistung angeboten | NP: 1/0. Weiteren Bedarf klären |

#### Abgrenzung: Warum NSGs und Route Tables keine eigenen Steckbriefe erhalten sollen

| Komponente | Verbindlicher Regelungsort und Inhalt | Begründung gegen einen eigenen Steckbrief |
| --- | --- | --- |
| Network Security Groups (NSGs) | VNET – eigener Unterabschnitt für Inbound und Outbound Security Rules, Prioritäten, Default Rules, Service Tags, ASGs, Zuordnung zu Subnetzen und NICs, Protokollierung bzw. geeignete Nachweise, Änderung und Zuständigkeit | NSGs sind eigenständig adressierbare Ressourcen, deren Wirkung jedoch von der Zuordnung zu Subnetzen oder NICs und vom Netzwerkverkehr abhängt. Sie sind im vorgesehenen Zuschnitt Teil der VNet-Segmentierung. Die Regeln lassen sich vollständig und prüfbar im VNET-Steckbrief führen. Eine eigene Produktbeschreibung würde die Netzwerkregeln unnötig aufteilen |
| Route Tables und User Defined Routes | VNET – eigener Unterabschnitt für zulässige Next Hops, Standardrouten, Subnet-Zuordnung, Routing zur Firewall, BGP Route Propagation, Änderungsregeln, Zuständigkeit und Nachweis | Route Tables steuern den Verkehr der angebundenen Subnetze. Ihre Anforderungen müssen gemeinsam mit der Netzwerkarchitektur und der zentralen Verkehrsführung betrachtet werden. Ein separates Dokument wäre nur bei einem eigenständigen Regelungsbedarf sinnvoll |
| Subnets | VNET – Adressbereiche, Delegation, Netzrichtlinien, Segmentierung und Zuordnungen | Untergeordnete Adressierungs- und Segmentierungseinheit des VNet |
| VNet Peering | VNET – Peering-Beziehungen, Verkehrsweiterleitung, Gateway Transit und Zuständigkeiten | Anbindung zwischen VNets und damit Bestandteil der VNet-Konnektivität |
| Firewall Policy und IP Groups | AFW – Regeln, Prioritäten, referenzierte Adressen, Änderungen und Nachweise | Konfigurations- und Wiederverwendungselemente der Firewall, kein eigener Verkehrsfilterdienst |
| WAF Policy | AGW – WAF-Modus, Regelwerke, Ausschlüsse, Änderungen, Überwachung | Ohne Zuordnung zum veröffentlichenden Dienst entfaltet die Policy keine Filterwirkung. Bei zukünftigem Front Door sind dessen WAF-Anforderungen dort zu regeln |
| Private Endpoint | PLINK – Erzeugung, Verbindungsstatus, Genehmigung, DNS und Netzzuordnung. Dienstspezifische Anforderungen zusätzlich beim konsumierenden Dienst | Technische Komponente der privaten Anbindung und keine zusätzliche eigenständige Produktbeschreibung |
| Public IP Address | Beim jeweiligen nutzenden Dienst, etwa AFW, AGW, ALB, EXR oder VM, einschließlich zulässiger öffentlicher Exposition, SKU und Zuordnung | Adressressource ohne eigenständige fachliche Dienstleistung. Ein separater Sollkatalog ist nur bei unabhängig verwaltetem Adressdienst mit eigenständigem Regelungsbedarf zu prüfen |
| Network Watcher | VNET für Netzwerkdiagnostik, AZMON für die Einbindung in zentrale Überwachung. Zuständigkeitsgrenze eindeutig festlegen | Unterstützende Diagnosefunktion der Netzplattform. Eigenständiger Steckbrief nur bei separat geregelter Betriebsleistung erforderlich |

Die Entscheidung, NSGs und Route Tables innerhalb des VNET-Steckbriefs zu führen, ist ein neuer Vorschlag gegenüber dem Modell 1.0 und der bisherigen Diskussion zu kurzen eigenen Sollkatalogen. Sie setzt voraus, dass IT-CT die zentrale Regelung und die eigenständige Prüfung dieser Komponenten innerhalb des VNET-Steckbriefs sicherstellen kann. Sollten sie tatsächlich getrennt verwaltet, freigegeben oder betrieben werden und sich daraus ein wesentlich eigenständiger Sollkatalog ergeben, ist der Zuschnitt erneut zu prüfen. Die technischen Anforderungen entfallen in keinem Fall.

### 4.6 Compute Services (bisher COM)

| Steckbrief / Kürzel | Inhalt und enthaltene Komponenten | Begründung für eigenen Steckbrief | Bestandsstatus |
| --- | --- | --- | --- |
| Azure Virtual Machines (VM) | VMs, Windows- und Linux-Profile, VM Extensions, Boot Diagnostics, Identität, NICs soweit VM-spezifisch, Betriebssystemkonfiguration, Patch-Anbindung, Wiederherstellung und Betriebsgrenzen | Eigenständiges IaaS-Betriebsmodell mit Verantwortung für Betriebssystem, Konfiguration, Wartung und Wiederanlauf | P: 21/21 VMs, 77/77 Extensions |
| Azure Managed Disks (DISK) | Disk-Typen, Größen, Verschlüsselung, Disk Encryption Sets soweit genutzt, Disk Access, Snapshots, Disk-Export, Retention, Datenwiederherstellung | Eigenständige persistente Datenträger mit vom VM-Lebenszyklus abweichender Lebensdauer, Zugriffs-, Verschlüsselungs- und Schutzkonfiguration | P: 58/40 Disks, 16/5 Disk Access, 1/1 Snapshot |
| Azure Compute Gallery (GAL) | Gallery, Image Definitions, Image Versions, Replikation, Freigabe, Herkunft und Image-Lebenszyklus | Eigenständige zentrale Image-Bereitstellung mit Versions-, Integritäts-, Freigabe- und Verteilungsanforderungen | P: 1/1 Gallery |
| Azure Virtual Desktop (AVD) | Host Pools, Session Hosts, Application Groups, Workspaces, Zugriff, Sitzungssteuerung, Profile, Skalierung und Wiederanlauf | Eigenständiger Arbeitsplatz- und Session-Betrieb mit eigenen Identitäts-, Zugriffs- und Verfügbarkeitsanforderungen | P: Produktivbetrieb dokumentiert |
| Azure Virtual Machine Scale Sets (VMSS) | Eigenständige Scale Sets, Orchestration Mode, Instanzmodell, Skalierung, Upgrade und Reparatur | Nur bei eigenständigem Einsatz außerhalb eines übergeordneten Dienstes. Dann eigenes Skalierungs- und Lebenszyklusmodell | I: 36/10 VMSS im Oktober dem AKS-Kontext zugeordnet. Standalone-Nutzung nicht belegt |

VM Extensions und VM-spezifische Netzwerkinterfaces werden im VM-Steckbrief behandelt. Managed Disks werden aufgrund ihres eigenständigen Datenlebenszyklus getrennt geregelt. Restore Point Collections werden zunächst beim VM-/Backup-Wiederherstellungsverfahren berücksichtigt. Ein eigener Steckbrief ist nur bei einer eigenständigen zentralen Restore-Point-Betriebsleistung zu prüfen.

AKS-verwaltete VM Scale Sets werden nicht durch einen zusätzlichen VMSS-Steckbrief geregelt. Ihre Vorgaben gehören zum AKS-Node-Pool-Modell.

### 4.7 Kubernetes Services (bisher KUB)

| Steckbrief / Kürzel | Inhalt und enthaltene Komponenten | Begründung für eigenen Steckbrief | Bestandsstatus |
| --- | --- | --- | --- |
| Azure Kubernetes Service (KUB) | Cluster und API Server, System und User Node Pools, AKS-verwaltete VM Scale Sets, Cluster Networking, Network Policies, Identität und Workload Identity, Cluster Extensions, Kubernetes-RBAC, Ingress, Upgrade, Skalierung, Workload-Sicherheit und Wiederanlauf | Eigenständige Orchestrierungsplattform mit zusammenhängendem Cluster-, Node- und Workload-Sicherheits- und Betriebsmodell. Die bestehende Familie kann ohne Aufteilung überführt werden | P: 11/3 Cluster |

Node Pools erhalten keinen eigenen Steckbrief. Sie sind Bestandteil des Clusterbetriebs, ihre Sollwerte hängen unmittelbar vom AKS-Netz-, Identitäts-, Upgrade- und Skalierungsmodell ab. Die Node-Pool-spezifischen Vorgaben werden in klar abgegrenzten Unterabschnitten geführt. Gleiches gilt für Kubernetes-interne Cluster Services und AKS-verwaltete VM Scale Sets. Eigenständige angebundene Azure-Dienste wie ACR oder Key Vault behalten ihre eigenen Steckbriefe.

### 4.8 Artifact & Container Registry Services (bisher REG)

| Steckbrief / Kürzel | Inhalt und enthaltene Komponenten | Begründung für eigenen Steckbrief | Bestandsstatus |
| --- | --- | --- | --- |
| Azure Container Registry (ACR) | Registries, Repositories, Artefakte, Tags, Geo-Replikation, Zugriff, Netzschutz, Import und Pull/Push, Aufbewahrung und Sicherheitsintegration | Eigenständige Artefaktbereitstellung mit eigenem Zugriffsmodell, Registry-Lebenszyklus, Replikation und Supply-Chain-Schnittstellen | P: 13/8 Registries, 4 Replikationen |

Registry-Repositories und Replikationen sind Konfigurationsbestandteile von ACR. JFrog Artifactory wird als externe beziehungsweise gesondert geregelte Plattformabhängigkeit dokumentiert, sofern der Azure-Katalog nicht ausdrücklich auf diesen Dienst erweitert wird. Anforderungen an Herkunft, Integrität und Freigabe der Artefakte müssen an den Übergängen eindeutig geregelt sein.

### 4.9 Application Runtime (bisher APP)

| Steckbrief / Kürzel | Inhalt und enthaltene Komponenten | Begründung für eigenen Steckbrief | Bestandsstatus |
| --- | --- | --- | --- |
| Azure Container Apps (ACA) | Container Apps Environment, Apps, Revisions, Ingress, Skalierung, Identität, Registry-Anbindung, Secrets und Logging | Eigenständige verwaltete Containerlaufzeit mit Environment- und App-Konfiguration sowie eigenem Revisions- und Skalierungsmodell | P: 11/3 Apps, 5/2 Environments |
| Azure App Service (WEBAPP) | Web Apps, App Service Plan, Slots, Runtime, Konfigurationszugriff, Netz- und Identitätsintegration, TLS, Skalierung und Wiederherstellung | Eigene Webanwendungslaufzeit und eigenes Hosting- und Deployment-Modell | P: 3/1 Web Apps und Plans |
| Azure Functions (FUNC) | Function Apps, verwendete Hosting Plans, Trigger, Bindings, Host Storage, Identität, Netzwerk, Laufzeit und Skalierung | Eigenständige ereignisgesteuerte Laufzeit mit besonderen Trigger-, Hosting-, Speicher- und Betriebsanforderungen | I: Fotoeintrag, im Oktober nicht erkennbar |

Container Apps Environments und Revisions gehören zum ACA-Steckbrief. App Service Plans werden im jeweils nutzenden Dienst beschrieben. Gemeinsame Hosting-Einstellungen zwischen App Service, Functions und Logic Apps Standard sind auf Konsistenz zu prüfen, sofern tatsächlich dieselbe technische Ressource verwendet wird. Eigenständige Hostingmodelle sind im Geltungsbereich eindeutig abzugrenzen.

### 4.10 Hybrid Server Management (bisher HYB)

| Steckbrief / Kürzel | Inhalt und enthaltene Komponenten | Begründung für eigenen Steckbrief | Bestandsstatus |
| --- | --- | --- | --- |
| Azure Arc-enabled Servers (ARC) | Connected Machine Agent, Serverregistrierung, Extensions, Arc Private Link Scope, Identität, Verbindung, Policy- und Monitoring-Integration, Agent-Lebenszyklus | Eigenständige hybride Verwaltung nicht in Azure betriebener Server mit eigener Vertrauens-, Verbindungs- und Agentenarchitektur | P: 240/240 Server, 514/514 Extensions |
| Azure Update Manager (UPDATE) | Update-Erhebung, Maintenance Configurations, Patch-Zeitfenster, Zielzuordnungen, Ergebnisnachweise und Abgrenzung zu zentralen Patchverfahren | Bei eigenständiger zentraler Patchleistung ein separater Regelungsgegenstand für Azure-VMs und Arc-Server mit eigenem Wartungs- und Nachweisverfahren | I: 18/18 Maintenance Configurations und Update-Management im Arc-Kontext dokumentiert. Konkrete Verwendung erheben |
| Azure Migrate (MIG) | Eingesetzte Migrationstools, Move Collections soweit zugehörig, Discovery, Replikation, Berechtigungen, Migration und Bereinigung | Eigener Steckbrief nur bei dauerhaft oder wiederholt angebotener Migrationsleistung mit eigenem Betriebs- und Sicherheitsregelungsbedarf | I: 5/5 als Azure Migrate Move Collections bezeichnete Ressourcen. Produktzuordnung und Einsatz prüfen |

Arc Extensions werden im Arc-Steckbrief geregelt. Die fachlichen Anforderungen an Patchen, Defender und Monitoring werden zusätzlich im jeweils führenden Standard beziehungsweise technischen Dienst geregelt. Nicht jeder Agent benötigt einen eigenen Steckbrief.

### 4.11 Data & Analytics Services (bisher DAT)

| Steckbrief / Kürzel | Inhalt und enthaltene Komponenten | Begründung für eigenen Steckbrief | Bestandsstatus |
| --- | --- | --- | --- |
| Azure Databricks (DBX) | Workspaces, Compute- und Serverless-Profile soweit genutzt, Unity Catalog, Access Connectors, Identität, Netzwerkanbindung, Datenzugriff, Cluster- und Job-Betrieb, Datenwiederherstellung und Audit | Eigenständige Analyse- und Datenplattform mit eigenem Compute-, Datenzugriffs-, Governance- und Betriebsmodell | P: 5/2 Workspaces, 6 Access Connectors |
| Microsoft Fabric Capacity (FABRIC) | Azure-seitige Capacity, SKU, Bereitstellung, Administration, Identität, Kapazität und Abgrenzung zur Fabric-SaaS-Plattform | Eigener Regelungsbedarf für Azure-seitige Capacity-Verwaltung. Die SaaS-Daten- und Workspace-Regeln benötigen einen ausdrücklich definierten Geltungsbereich | P: 1/1 Capacity. Katalogumfang klären |

Unity Catalog und Access Connectors werden im Databricks-Steckbrief behandelt, soweit sie Bestandteil der genutzten Databricks-Plattform sind. Eigenständige Storage-Dienste behalten ihre Steckbriefe. Die Verknüpfung von Databricks und Storage wird auf beiden Seiten mit ihren jeweiligen konkreten Anforderungen geregelt.

### 4.12 AI Services (bisher AIS)

| Steckbrief / Kürzel | Inhalt und enthaltene Komponenten | Begründung für eigenen Steckbrief | Bestandsstatus |
| --- | --- | --- | --- |
| Azure AI Foundry (AIF) | Genutzte Foundry-Ressourcen, Projekte, Verbindungen, Modellbereitstellungen und Agentenfunktionen, Identität, Netzgrenzen, Datenflüsse und Betriebsprofile | Eigenständige KI-Plattform mit projekt- und modellübergreifendem Konfigurations-, Zugriffs- und Betriebsmodell | P: 11/4 Projekte. Konkrete Funktionen und Ressourcenarten erheben |
| Azure OpenAI (AOAI) | Modell-Deployments, unterstützte Modelle und Bereitstellungsarten, Endpunkte, Zugriff, Netzschutz, Quotas, Content Filtering und Datenverarbeitung | Eigenständige Modellinferenz mit spezifischen Bereitstellungs-, Datenverarbeitungs- und Kontrollanforderungen. Von der übergeordneten Foundry-Projektverwaltung abzugrenzen | I: 12 Multi-Service-Konten einschließlich OpenAI laut Inventar. Konkrete Deployments erheben |
| Azure AI Search (AISEA) | Search Service, Indexes, Indexers, Data Sources, Skillsets, Query-Zugriff, Netzwerk, Identität, Kapazität und Datenwiederaufbau | Eigenständige Such- und Indexierungsplattform mit eigenem Daten- und Abfragemodell | NP: 1/0 |
| Azure AI Document Intelligence (DOCINT) | Konten, Modelle, Analyseendpunkte, Dokumenteingabe, Ergebnisse, Zugriff, Netzschutz und Datenverarbeitung | Eigene Dokumentanalyse-API mit spezifischen Eingabedaten, Modell- und Verarbeitungsvorgaben | Bestand: 8 Form Recognizer-Konten. Produktivanzahl je Kind erheben |
| Azure AI Content Safety (AICONT) | Konten, freigegebene Analysefunktionen, Endpunkte, Identität, Netzschutz, Schwellenwerte bzw. dienstseitige Grenzen, Datenverarbeitung | Eigenständiger Inhaltsbewertungsdienst mit eigenen APIs und Kontrollfunktionen. Nicht mit der allgemeinen KI-Sicherheitsvorgabe gleichzusetzen | Bestand: 2 Konten. Produktivanzahl je Kind erheben |
| Grounding with Bing Search (BING) | Konkrete Grounding-Ressource, Verknüpfung mit Agenten, erlaubte Suchfunktion, Datenweitergabe, Identität, Nachweise und Kosten | Eigenständiger externer Such- und Datenverarbeitungspfad mit besonderem Regelungsbedarf für Datenübermittlung und zulässige Nutzung | I: 5/2 Bing Accounts. Konkreten Ressourcenzweck und Grounding-Nutzung bestätigen |
| Azure Machine Learning (AML) | Workspace, Compute, Jobs, Modelle, Endpunkte, Identität, Datenzugriff, Netzwerk und Modell-Lebenszyklus | Eigenständige ML-Entwicklungs- und Betriebsplattform mit eigenem Compute- und Modell-Lebenszyklus | NP: 1/0 Workspace |

Ein generisches Azure-AI-Services-Konto ist nicht automatisch ein weiterer eigenständiger Dienst. Die tatsächlich genutzten APIs und Funktionen sind anhand von Kind, Deployments, Endpunkten und Verbrauchsnachweisen zu ermitteln. Gemeinsame Konto-Einstellungen werden in den betreffenden Steckbriefen berücksichtigt. Bei weiteren tatsächlich verwendeten APIs ist der Zuschnitt erneut zu prüfen.

Foundry-Projekte, Modellbereitstellungen und Agenten sind zunächst Komponenten oder Profile der jeweiligen KI-Plattform. Ein Modellname allein rechtfertigt keinen eigenen Steckbrief.

### 4.13 Monitoring & Observability (bisher MON)

| Steckbrief / Kürzel | Inhalt und enthaltene Komponenten | Begründung für eigenen Steckbrief | Bestandsstatus |
| --- | --- | --- | --- |
| Azure Monitor (AZMON) | Diagnostic Settings, Azure Monitor Agent, Data Collection Rules und Endpoints, Azure Monitor Private Link Scope, Alert Rules, Action Groups, Alert Processing Rules, Plattformdiagnostik und Anbindung von Datenquellen | Eigenständige zentrale Sammel-, Überwachungs- und Alarmierungsleistung mit einem gemeinsamen Konfigurations- und Betriebsmodell | P: zahlreiche Alerts, 25/14 DCRs, 17/7 DCEs, 50/28 Action Groups, 1/1 AMPLS |
| Log Analytics (LAW) | Workspaces, Tabellen, Datenaufnahme, Retention, Abfragezugriff, Export soweit genutzt, Netzschutz und Kapazitätsgrenzen | Eigenständiger Speicher- und Abfragedienst für Telemetrie mit eigenen Zugriffen, Aufbewahrungs-, Kosten- und Datenverarbeitungsanforderungen | P: 37/22 Workspaces |
| Application Insights (APPI) | Application-Insights-Ressourcen, SDK- und Instrumentierungsanbindung, Telemetrietypen, Sampling, Identität, Netzwerk und Workload-Diagnostik | Eigenständige Anwendungstelemetrie mit spezifischem Instrumentierungs- und Datenmodell. Die Speicherung in Log Analytics ersetzt diesen Regelungsbedarf nicht | P: 11/4 |
| Azure Managed Grafana (GRAF) | Grafana-Instanz, Benutzer- und Rollenmodell, Datenquellen, Dashboards, Identitäten, private Anbindung und Betriebsgrenzen | Eigenständige Visualisierungs- und Abfrageplattform mit eigenen Zugriffen, Datenquellen und Betriebsanforderungen | P: 1/1 |

Agent, DCR, DCE, AMPLS und Alarmierungsressourcen sind in diesem Zuschnitt Komponenten der zentralen Azure-Monitor-Leistung. Sie benötigen verbindliche eigene Unterabschnitte, aber keine separaten Produktsteckbriefe. Log Analytics Query Packs und Workbooks werden den jeweils führenden Monitoring-, Log-Analytics- oder Sentinel-Regelungsorten nach tatsächlicher Verwendung zugeordnet.

Azure Monitor Workspace und Managed Prometheus sind zunächst Inventur- und Zuschnittkandidaten. Die Erhebung enthält einen nicht produktiven Azure Monitor Workspace. Bei tatsächlicher Nutzung ist zu entscheiden, ob dessen Metrikaufnahme, Speicherung und Abfrage als eigenständiger Steckbrief oder als Profil der Monitor-Leistung beschrieben werden.

### 4.14 Backup & Recovery (bisher BAK)

| Steckbrief / Kürzel | Inhalt und enthaltene Komponenten | Begründung für eigenen Steckbrief | Bestandsstatus |
| --- | --- | --- | --- |
| Azure Backup (AZBAK) | Recovery Services Vault und Backup Vault, jeweils abgegrenzte Sicherungsprofile, Policies, geschützte Instanzen, Zugriff, Löschschutz, Verschlüsselung, Sicherung und Restore, Nachweis der Abdeckung | Eigenständige zentrale Sicherungs- und Wiederherstellungsleistung mit eigenen Schutz-, Retention- und Restore-Mechanismen | P: 3/2 Recovery Services Vaults, 4/1 Backup Vaults |

Recovery Services Vault und Backup Vault sind unterschiedliche technische Ressourcen. Sie werden zunächst als getrennt beschriebene Konfigurationsbereiche beziehungsweise Profile von Azure Backup betrachtet. Das ist nur tragfähig, wenn gemeinsame Betriebs- und Sollvorgaben überwiegen. Falls die tatsächlich genutzten Sicherungsarten, Sicherheitsmechanismen und Wiederherstellungsverfahren weitgehend verschieden sind, sind zwei eigenständige Steckbriefe vorzusehen. Ein einziges undifferenziertes Vault-Regelwerk ist nicht ausreichend.

Restore Point Collections werden beim VM- und Backup-Wiederherstellungsverfahren eindeutig zugeordnet. Es ist nicht belegt, dass die Arc-Server durch Azure Backup gesichert werden. Die Zuständigkeiten und Sicherungswege sind separat zu erheben.

### 4.15 Identity & Access Management (bisher IAM)

| Steckbrief / Kürzel | Inhalt und enthaltene Komponenten | Begründung für eigenen Steckbrief | Bestandsstatus |
| --- | --- | --- | --- |
| Microsoft Entra ID (ENTRA) | Soweit im Geltungsbereich: Azure-relevante Tenant-Einstellungen, Benutzer- und Gruppenanbindung, App Registrations, Service Principals, Conditional Access und privilegierte Identitäten einschließlich PIM | Eigenständige zentrale Identitäts- und Vertrauensebene mit eigenen Konfigurations- und Sicherheitsregeln. Regelungsumfang gegenüber dem bankweiten IAM abgrenzen | I: Plattformabhängigkeit belegt. Zuständigkeit und tatsächlicher Azure-spezifischer Regelungsumfang prüfen |
| Azure Managed Identities (MID) | System-assigned und User-assigned Identitäten, Zuordnungen, Federated Identity Credentials soweit genutzt, Rollenbindung, Identitätslebenszyklus und Nachweise | Eigenständiger Steckbrief sinnvoll, wenn technische Identitäten zentral dienstübergreifend verwaltet werden und ein gemeinsamer operativer Konfigurationsstandard erforderlich ist | P: 271/127 User-assigned Managed Identities. Zuschnitt bestätigen |

Azure RBAC erhält in diesem Entwurf keinen eigenen Produktsteckbrief. Es ist der Autorisierungsmechanismus für Azure-Ressourcen. Das allgemeine Rollenmodell, Vergabeebenen und privilegierte Verwaltung gehören in den IAM-Querschnittsstandard. Dienstspezifische Rollen, Data-Plane-Berechtigungen und Zuweisungen stehen im jeweiligen Dienststeckbrief. Tenant- oder Entra-spezifische Anforderungen werden im führenden Entra-Regelungsort berücksichtigt. PIM wird als Funktion der privilegierten Identitätsverwaltung beschrieben, soweit keine eigenständige, gesondert geregelte Betriebsleistung vorliegt.

Deployment-Identitäten für GitHub und Terraform sind keine zusätzlichen Azure-Produkte. Ihre technischen Identitätstypen, Rollen, Föderationen und Lebenszyklen sind durch die führenden IAM- und Identitätsdokumente sowie das Bereitstellungsverfahren abzudecken.

### 4.16 Security Services (bisher SEC)

| Steckbrief / Kürzel | Inhalt und enthaltene Komponenten | Begründung für eigenen Steckbrief | Bestandsstatus |
| --- | --- | --- | --- |
| Microsoft Defender for Cloud (MDC) | Sicherheitskonfiguration, genutzte Defender-Pläne, Abdeckung, Integrationen, Empfehlungen, Automatisierungen, Alert-Weitergabe, Connectoren und Nachweise | Eigenständige Cloud-Sicherheitsplattform mit eigenen Aktivierungs-, Abdeckungs-, Bewertungs- und Kostenmechanismen | P: 46/22 Automatisierungen, GitHub Security Connector und Security Private Link dokumentiert. Planabdeckung erheben |
| Microsoft Sentinel (SENT) | Sentinel-Instanzen auf Log Analytics, Data Connectors, Analytics Rules, Automatisierungen, Playbooks, Incidents, RBAC, Datenquellen und Nachweise | Eigenständige SIEM-/SOAR-Leistung mit eigenem Detektions-, Vorfalls- und Automatisierungsmodell. Die Nutzung eines Log-Analytics-Workspace ersetzt die Sentinel-spezifischen Anforderungen nicht | P: Produktivbetrieb dokumentiert |

Einzelne Defender-Pläne und Sentinel-Connectoren erhalten keine eigenen Produktsteckbriefe, solange sie Bestandteil der zentralen Sicherheitsleistung sind. Die konkrete Abdeckung des einzelnen Azure-Dienstes muss zusätzlich in dessen Steckbrief nachvollziehbar geregelt sein. Zuständigkeiten für technische Umsetzung und Detektionsinhalte bzw. Vorfallsbearbeitung sind entsprechend den bankinternen Festlegungen abzugrenzen.

## 5. Übergreifende technische Abhängigkeiten und gemeinsam genutzte Ressourcen

| Gegenstand | Führender Regelungsort | Abgrenzung |
| --- | --- | --- |
| Azure Storage Account | Betroffene Storage-Dienststeckbriefe | Konto-Einstellungen in jedem betroffenen Steckbrief, gemeinsamer Quercheck statt separatem Produktsteckbrief |
| Terraform State Backend | BLOB und führendes Terraform-/Bereitstellungsverfahren | Technisch Blob Storage mit besonderen Zugriff-, Integritäts-, Sperr- und Recovery-Anforderungen. Kein zusätzlicher Azure-Dienst |
| GitHub Enterprise und Runner | Führendes DevOps-/Plattformkonzept, IAM- und VNET-Anforderungen an Azure-Anteile | Externe Toolchain mit Azure-Infrastrukturabhängigkeiten. Eigener Geltungsbereich zu entscheiden |
| JFrog Artifactory | Führendes Artefakt-/Supply-Chain-Konzept, Schnittstelle zu ACR | Kein nativer Azure-Dienst. Verantwortliche Regelungsstelle erforderlich |
| Azure Policy und Management Groups | Führendes Landing-Zone-/Governance-Konzept, relevante Querschnittsstandards und technische Steckbriefe | Governance- und Durchsetzungsmechanismen. Ein separater technischer Sollkatalog nur bei bestätigtem eigenständigem Regelungsbedarf im Azure-Katalog |
| App Service Plans | WEBAPP, FUNC, Logic Apps Standard soweit tatsächlich betroffen | Gemeinsame Hosting-Einstellungen bei überlappendem Geltungsbereich harmonisieren |
| Log Analytics Workspace | LAW, dienstspezifische Ergänzung in SENT, APPI und AZMON | Aufbewahrung, Zugriff, Kosten und Netzwerkgrenzen auf Workspace-Ebene konsistent halten |
| Azure Cognitive Services Accounts | Betroffene AI-Dienststeckbriefe | Konkrete Dienstart, API und Deployments statt bloßer Konto-Zählung berücksichtigen |
| Externe Systeme, CyberArk, PKI und On-Premises-Netze | Jeweils führendes Betriebs-/Sicherheitskonzept und technische Schnittstelle im Azure-Steckbrief | Nicht automatisch eigenständige Azure-Servicesteckbriefe |

## 6. Validierung gegen die bisherige Serviceübersicht

Das bereitgestellte Foto zeigt 24 Cloud Services und 3.322 Cloud Komponenten. Die technische Bestandsaufnahme vom 19.10.2026 dokumentiert 3.574 Ressourcen, davon 2.387 in produktiv gekennzeichneten Resource Groups, sowie 91 Dienstarten. Die Werte stammen aus verschiedenen Quellen und sind nicht direkt als identische Zählgrößen zu vergleichen.

Die folgende Matrix ordnet jeden der 24 Einträge des Fotos dem vorgeschlagenen Zielkatalog zu. Die Bestandszahlen beziehen sich auf Oktober und sind keine aktuelle Live-Inventur.

| Nr. | Eintrag im Foto | Zielsteckbrief(e) | Oktober-Befund / Prüfbedarf |
| --- | --- | --- | --- |
| 1 | Azure AI Foundry | AIF, gegebenenfalls AOAI | 11 Projekte, 4 produktiv. Funktionen erheben |
| 2 | Azure AI Search | AISEA | 1, nicht produktiv |
| 3 | Azure Compute Gallery | GAL | 1, produktiv |
| 4 | Azure Container Apps | ACA | 11 Apps, 3 produktiv |
| 5 | Azure Container Registry | ACR | 13, 8 produktiv |
| 6 | Azure Cosmos DB | COSMOS | Nicht nachgewiesen, erneut erheben |
| 7 | Azure Database for MySQL | MYSQL | 4, 1 produktiv |
| 8 | Azure Database for PostgreSQL | PGSQL | 3, 2 produktiv |
| 9 | Azure Databricks | DBX | 5 Workspaces, 2 produktiv |
| 10 | Azure DNS | DNS, PDNS, DNSR | 3 öffentliche Zonen, 59 private Zonen, 1 Resolver |
| 11 | Azure Document Intelligence | DOCINT | 8 Form Recognizer-Konten |
| 12 | Azure Firewall | AFW | 1 Firewall und 1 Policy, produktiv |
| 13 | Azure Function | FUNC | Nicht erkennbar, erneut erheben |
| 14 | Azure Grounding with Bing | BING | 5 Bing Accounts, 2 produktiv. Grounding-Zuordnung prüfen |
| 15 | Azure Key Vault | AKV | 99, 50 produktiv |
| 16 | Azure Kubernetes Service | KUB | 11 Cluster, 3 produktiv |
| 17 | Azure Logic App | LOGIC, gegebenenfalls separate Hosting-Steckbriefe | 10, 4 produktiv. Standard und Consumption erheben |
| 18 | Azure Managed Grafana | GRAF | 1, produktiv |
| 19 | Azure Storage | BLOB, FILE, ADLS, QUEUE, TABLE nach tatsächlicher Nutzung. FSYNC als zugehöriger separater Dienst | 113 Storage Accounts, 56 produktiv. Data-Plane-Funktionen und Profile getrennt erheben |
| 20 | Azure Virtual Desktop | AVD | Produktivbetrieb dokumentiert |
| 21 | Azure Virtual Machine | VM | 21, alle produktiv. Abhängigkeit zu DISK |
| 22 | Azure Virtual Network | VNET | 50, 24 produktiv. NSGs und Route Tables werden in VNET erfasst |
| 23 | Defender for Cloud | MDC | 46 Automatisierungen, 22 produktiv. Planabdeckung prüfen |
| 24 | Microsoft Sentinel | SENT | Produktivbetrieb dokumentiert |

### 6.1 Wesentliche Ergänzungen gegenüber dem Foto

| Gegenstand | Technischer Befund vom Oktober | Vorgesehener Regelungsort |
| --- | --- | --- |
| Azure Arc-enabled Servers | 240 Server, 514 Extensions | ARC |
| Application Gateway | 2 Gateways, 21 WAF Policies insgesamt | AGW |
| Load Balancer | 17 interne Load Balancer | ALB |
| ExpressRoute | Circuit, Direct Port, Gateway und Connection | EXR |
| Private Endpoints | 323 | PLINK und konsumierende Dienste |
| NSGs und Route Tables | 149 NSGs, 48 Route Tables | VNET, jeweils eigener Sollkatalog-Unterabschnitt |
| Network Security Perimeter | 4 | NSP |
| Network Watcher | 44 | VNET und AZMON |
| Azure SQL Database | 11 Datenbanken, 5 Logical Server | SQLDB |
| Azure File Sync | 1 | FSYNC |
| Managed Disks | 58 | DISK |
| Azure Event Grid | 104 System Topics | EVGRID oder auslösende Dienste nach Zuschnittprüfung |
| Azure App Service | 3 Web Apps | WEBAPP |
| Azure Monitor | Alerts, DCRs, DCEs, AMPLS und weitere Ressourcen | AZMON |
| Log Analytics | 37 Workspaces | LAW |
| Application Insights | 11 | APPI |
| Azure Backup | 7 Vaults | AZBAK, Zuschnitt nach Sicherungsprofilen prüfen |
| Managed Identities | 271 User-assigned Managed Identities | MID oder IAM plus konsumierende Dienste nach Zuschnittprüfung |
| Microsoft Fabric Capacity | 1 | FABRIC, Geltungsbereich prüfen |
| Azure AI Content Safety | 2 Konten | AICONT |
| Azure Machine Learning | 1 Workspace, nicht produktiv | AML, Nutzung/Freigabe prüfen |
| Azure Bastion | 1, nicht produktiv | BAST, Bedarf prüfen |

Die Ergänzungsliste ist aus der verfügbaren Bestandsdokumentation abgeleitet. Sie ist keine lückenlose Einzelzuordnung sämtlicher 91 Ressourcentypen, da der zugrunde liegende vollständige Rohdatenexport hier nicht vorliegt.

### 6.2 Dienste ohne bestätigten aktuellen Bestand

Azure Service Bus, Azure Event Hubs, Azure Data Factory, Azure Front Door/CDN, Azure Virtual WAN, API Management und Synapse Analytics waren laut Oktober-Erhebung nicht genutzt. Azure Cosmos DB und Azure Functions stehen zusätzlich im Foto und sind deshalb gezielt erneut zu erheben. Bei Managed HSM, weiteren Storage-Dienstarten, AI-APIs und anderen noch nicht belegten Funktionen ist der Umfang offen.

Eine vorhandene Private DNS Zone, ein registrierter Resource Provider, ein Terraform-Modul oder eine zugewiesene Policy ist kein Nachweis der Dienstnutzung. Diese Gegenstände werden als Inventur- oder Planungskandidaten geführt und nicht als produktiv genutzt oder freigegeben ausgewiesen.

## 7. Inventur als Voraussetzung für das Dienstregister

Vor der fachlichen Bestätigung der Zielstruktur ist die Bestandsaufnahme zu aktualisieren.

1. Die 24 Cloud Services aus dem Foto vollständig als organisatorische Referenzliste übernehmen und nach Möglichkeit mit einem aktuellen CMDB-Export ergänzen.
2. Das technische Azure-Inventar lesend über alle relevanten Subscriptions und Umgebungen erheben. Stichtag, Abfrage, Berechtigungsumfang und nicht erfasste Bereiche dokumentieren.
3. Ressourcentypen nach Provider, Type, Kind, SKU, Parent-Child-Beziehungen, Tags und relevanten Konfigurationseigenschaften differenzieren.
4. Bei Storage, AI, Web-Ressourcen und anderen Sammelressourcentypen die tatsächlich genutzten Funktionen über geeignete Management- und Data-Plane-Nachweise ermitteln. Keine Nutzdaten auslesen, wenn Metadaten oder Konfigurationen ausreichen.
5. Nicht über Azure Resource Graph sichtbare Dienste, etwa relevante Entra-Funktionen und Sentinel-Konfigurationen, mit geeigneten berechtigten Quellen prüfen.
6. Plattform-Repositories, Terraform-Module und Workload-Konfigurationen abgleichen. Deklarierter Sollzustand und nachgewiesener Ist-Zustand getrennt halten.
7. Jedes Element aus der organisatorischen Liste sowie jeden relevanten Typ und jede genutzte Funktion des technischen Inventars einem Ergebnis des Entscheidungsbaums zuordnen. Nicht zuordenbare Gegenstände als offene Lücke dokumentieren.
8. Gemeinsam genutzte Ressourcen, Abhängigkeiten, Profile und Betreiberzuständigkeiten ermitteln.
9. Das Dienstregister mit Nachweisen, offenen Zuschnittentscheidungen und einer Delta-Liste zur bisherigen Serviceübersicht zur Abstimmung vorlegen.
10. Erst nach fachlicher Bestätigung den produktiven Zuschnitt für die Erstellung und Migration der Steckbriefe verwenden.

### 7.1 Erforderliche Abgleichmatrix

| Feld | Inhalt |
| --- | --- |
| Organisatorischer Eintrag | Bezeichnung und gegebenenfalls CI-ID aus der Serviceübersicht |
| Technischer Gegenstand | Azure-Dienst, Ressourcentyp, Funktion oder Komponente |
| Nachweis | Quelle, Stichtag, relevante Eigenschaft und Erhebungsgrenze |
| Bestandszahl | Insgesamt und produktiv, soweit sinnvoll erhebbar |
| Nutzungsstatus | Produktiv, nicht produktiv, vorhanden ohne Nutzungsnachweis, geplant, organisatorisch erfasst ohne technischen Nachweis, nicht genutzt oder nicht erhebbar |
| Fachlicher Freigabestatus | Separat von technischer Nutzung und Existenz |
| Zuschnittentscheidung | Eigener Steckbrief, Profil, Komponente, gemeinsame Ressource, Querschnittsstandard, Abhängigkeit, außerhalb des Geltungsbereichs oder offen |
| Begründung | Anwendung der Zuschnittkriterien |
| Führender Regelungsort | Dienstkürzel, Standard oder separates Konzept |
| Abhängigkeiten | Technische und fachliche Beziehungen |
| Offene Entscheidung | Fehlende Nachweise und erforderliche fachliche Festlegungen |

Ein Dienst kann produktiv vorhanden sein, ohne dass seine fachliche Freigabe belegt ist. Ein geplanter oder freigegebener Dienst kann umgekehrt noch nicht bereitgestellt sein. Diese Zustände werden nicht vermischt.

## 8. Qualitätsanforderungen und Querchecks

Der Dienststeckbrief ist die führende Quelle für die konkreten dienstspezifischen Sollwerte. Querschnittsstandards sind führend für die gemeinsamen Regelungen. Notwendige Wiederholungen in Dienststeckbriefen sind zulässig und müssen konsistent gehalten werden.

| Quercheck | Prüfinhalt |
| --- | --- |
| Zuschnitt und Vollständigkeit | Jede relevante Ressource und jede tatsächlich genutzte Funktion hat einen nachvollziehbaren Regelungsort |
| Querschnittsabdeckung | Jeder Dienst behandelt die zwölf Standards in Abschnitt 7 und enthält die erforderlichen konkreten Sollwerte |
| Gemeinsame Ressourcen | Anforderungen auf derselben Ressourcen- und Konfigurationsebene sind gleichzeitig erfüllbar oder als Konflikt gekennzeichnet |
| Komponenten und Profile | Abweichende Sollwerte und technische Grenzen sind eindeutig zugeordnet |
| Technische Abhängigkeiten | Die Schnittstellen zwischen Dienststeckbriefen sind vollständig und konsistent |
| Zuständigkeiten | Plattform, Workload-Team und weitere zuständige Stellen sind widerspruchsfrei abgegrenzt |
| Innere Schlüssigkeit | Sollkatalog, Zuständigkeiten, Servicelevel, Wiederherstellung, Verfahren und Bestandsabgleich stimmen überein |
| Richtlinien und Cloud Controls | Relevante Anforderungen sind vollständig und nachvollziehbar berücksichtigt |
| Verweise und Kennungen | Verweisziele, Abschnitte und Kennungen sind auflösbar. Migration erhält die Nachvollziehbarkeit |
| Nachweis und Wirksamkeit | Vorhandene Ressourcen, konfigurierte Sollwerte und nachgewiesene Kontrollwirksamkeit werden getrennt bewertet |

Die Skripte gewährleisten die mechanisch prüfbare Integrität. Fachliche Konsistenz, Vollständigkeit und Angemessenheit werden zusätzlich durch den Skill geprüft. Fachliche Gültigkeit und Freigaben verbleiben beim Menschen.

## 9. Offene Entscheidungen vor der Übernahme in servicebrief-v2

| Thema | Vorgeschlagene Behandlung |
| --- | --- |
| NSGs und Route Tables | Bestandteil von VNET mit verpflichtenden eigenen Sollkatalog-Unterabschnitten. Abweichung gegenüber Modell 1.0 und früherem Vorschlag für kurze eigene Sollkataloge ausdrücklich durch IT-CT bestätigen lassen |
| Querschnittsstandards | Vollständige Liste der zwölf Standards und Nummern aus Modell 1.2 übernehmen. Keine zusätzlichen Standards aus älteren Entwürfen ableiten |
| Storage | Tatsächliche Nutzung von Blob, Files, ADLS, Queue und Table je Konto ermitteln |
| Logic Apps | Hostingmodelle ermitteln und gegebenenfalls getrennte Steckbriefe bilden |
| Event Grid | Eigenständige Nutzung gegenüber automatisch erzeugten System Topics abgrenzen |
| Azure Backup | Eigenständigen Regelungsbedarf von Recovery Services Vault und Backup Vault anhand genutzter Sicherungsarten entscheiden |
| Managed Identities und Entra ID | Eigenständige Betriebsleistung und Schnittstelle zu bankweitem IAM bestätigen |
| Azure Monitor Workspace | Nutzung von Managed Prometheus und Regelungsbedarf ermitteln |
| AI Services | Tatsächliche APIs, Modelle, Deployments und Datenverarbeitungspfade erheben |
| Fabric, JFrog, GitHub, Azure Policy | Geltungsbereich und führende Regelungsorte bestätigen |
| VM Scale Sets, Azure Migrate, Update Manager, Bastion | Eigenständigen Regelungsbedarf und Nutzung bestätigen |
| Produktkürzel und Anzahl der Steckbriefe | Erst nach Inventur und Zuschnittentscheidung bestätigen. Keine feste Zielzahl vorgeben |
| Migration | Bestehende Familiensteckbriefe und Kennungen bis zur ausdrücklichen fachlichen Ablösung erhalten |

## 10. Quellen und Abgrenzung des Entwurfs

- Foto `1000154547.webp`: organisatorische Serviceübersicht mit 24 Cloud Services, im bisherigen Projektverlauf bereitgestellt.
- `06-Service-Katalog-und-Produktivbetrieb.md`, Stand 19.10.2026, insbesondere Abschnitte 1, 2, 3 und 5: technischer Ausgangsbestand und nicht nachgewiesene Dienste.
- `Modell der Servicesteckbriefe für den Cloud-Servicekatalog der DZ HYP.md`, Fassung 1.0 vom 11.12.2026, insbesondere Abschnitte 2 bis 5: ursprüngliche Zuschnittregeln, Aufbau und Querschnittsvorgaben.
- Bisherige Abstimmungen zu Modell 1.2 und zum Skill `servicebrief-v2`: zwölf Querschnittsstandards, Abschnitt 7, Dienstregister, Kennungsumsetzung und kontrollierte Migration.

Dieser Entwurf enthält eine begründete Zielstruktur und einen vollständigen Abgleich der 24 sichtbaren Fotoeinträge gegen den dokumentierten Oktober-Bestand. Er ist keine aktuelle technische Live-Inventur. Der vollständige Rohdatenbestand der 91 Dienstarten und die vollständige Modellfassung 1.2 konnten für diesen Entwurf nicht eingesehen werden. Die abschließende Vollständigkeit, die exakten Modellvorgaben und die vorgeschlagenen Abgrenzungen sind daher vor der Übernahme in das verbindliche Dienstregister zu validieren.
