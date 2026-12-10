# 13 Monitoring & Observability – Servicebrief

*DZ HYP | Servicebeschreibung und technischer Sollkatalog*

Fassung 2.2 – Entwurf | 10.12.2026

| Merkmal | Beschreibung |
| --- | --- |
| Servicefamilie | 13 Monitoring & Observability |
| Leistungsprofile | P1 Protokoll- und Metrikablage mit Log Analytics Workspace, Diagnostic Settings, Data Collection Rules und Data Collection Endpoints. P2 Anwendungsobservability mit Application Insights. P3 Visualisierung mit Managed Grafana. Der Azure Monitor Workspace für Managed Prometheus ist nicht freigegeben |
| Service Owner und Ansprechpartner | IT-CT |
| Bereitstellung | Zentral über den Bereitstellungsweg der Plattform, ausgelöst im Workload-Onboarding. Ein Workspace wird nicht vom Workload-Team selbst angelegt |
| Standort | Germany West Central als Regelstandort, Sweden Central für Workloads mit dort zulässigem Datenstandort |
| Angestrebtes Schutzprofil | T2 · I2 · A2 · V2 · D1 |
| Dokumentstatus | Entwurf |
| Produktstatus | Freigegeben für P1, P2 und P3. Managed Prometheus nicht freigegeben |
| Reifegrad des Angebots | Angeboten. Die Härtung des Bestands und die Alarmbearbeitung sind noch nicht erreicht, siehe Abschnitt 5 |

Kurzbeschreibung für den Servicekatalog: Monitoring & Observability stellt die Protokoll- und Metrikablage der Azure-Plattform als zentralen Service bereit. IT-CT stellt je Workload und Umgebungsstufe einen gehärteten und privat angebundenen Log Analytics Workspace samt Pflichtprotokollierung, Standardberechtigungen, Aufbewahrung und technischen Standardalarmen bereit. Das Workload-Team instrumentiert seine Anwendungen, baut fachliche Auswertungen und bearbeitet die ihm zugeordneten Alarme. Für alle übrigen Steckbriefe ist diese Familie die führende Quelle für Protokollierung, Aufbewahrung, Auswertung und Alarmierungsmechanik. Der Steckbrief eines einzelnen Dienstes beschreibt nur, welche Protokollkategorien dieser Dienst liefert, welche davon tragend sind und worauf bei ihm alarmiert wird.

Geltungsbereich: Der Brief gilt für die Monitoring-Ressourcen der Plattform- und der Workload-Ebene, also Log Analytics Workspaces, Diagnostic Settings, Data Collection Rules und Data Collection Endpoints, Application Insights, Managed Grafana und die private Anbindung dieser Dienste. Er gilt nicht für Detektionsinhalte und Vorfallsbearbeitung, nicht für die Sicherung von Protokolldaten, nicht für clusterinterne Observability-Stacks und nicht für die Identitäten selbst. Die Familie stellt Ablage, Auswertung und Alarmierungsmechanik bereit. Sie ist kein Sicherungssystem für Protokolldaten, keine Detektionsleistung und keine Bereitschaftsorganisation. Eine konfigurierte Alert Rule ohne erreichbaren Empfänger und ohne Reaktionsverfahren erzeugt keine Betriebsleistung.

Lesehilfe. Die Spalte Zuständigkeit benennt die Stelle, die die Einstellung setzt oder den Dienstbestandteil bereitstellt. Die Spalte Trägt beschreibt einen Beitrag zu T Vertraulichkeit, I Integrität, A Authentizität, V Verfügbarkeit und D Datenschutz. Ein Eintrag D1 bedeutet keine automatische Freigabe personenbezogener Daten. Die Spalte Kennung trägt die stabile Nummer einer Vorgabe, auf die andere Dokumente verweisen. Eine Kennung wird nie neu vergeben. Der Hinweis festzulegen kennzeichnet eine inhaltlich offene Vorgabe, deren Entscheidung in Abschnitt 5 steht. Ein Sollwert ohne diesen Hinweis gilt als entschieden. Die Verfügbarkeit einer Azure Policy ist nicht mit ihrer wirksamen Durchsetzung gleichzusetzen. Ein Sollwert beschreibt den Zielzustand und nicht den heutigen Bestand, der Abgleich dazu steht in Abschnitt 5.

Sprachregel. Eine Azure-Ressource und ihre Eigenschaften tragen den englischen Namen aus der Herstellerdokumentation. Eine deutsche Übersetzung steht nur dort, wo die Dokumentation sie selbst führt. Der übrige Text bleibt deutsch. Das Wort Workspace steht in diesem Brief durchgängig für den Log Analytics Workspace. Der Azure Monitor Workspace für Prometheus ist davon zu unterscheiden und nicht freigegeben.

## Verhältnis zu den übrigen Steckbriefen

| Thema | Festgelegt in diesem Brief | Festgelegt im anderen Steckbrief |
| --- | --- | --- |
| Protokollierung eines Dienstes | Aufnahmepfad, Protokollklassen, Aufbewahrung und Alarmierungsmechanik | Welche Protokollkategorien der Dienst liefert und welche davon tragend sind, im Steckbrief des jeweiligen Dienstes |
| Detektion und Vorfälle | Ablage, Aufnahmepfad und Aufbewahrung der Detektionsquellen | Detektionsinhalte, Auswahl der Detektionsquellen und Vorfallsbearbeitung in Familie 16 Security Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Private Anbindung der Monitoring-Dienste | Welche Access Modes gelten und welche Pfade privat geführt werden | Aufbau der privaten Anbindung, Namensauflösung und Filterung in Familie 05 Networking & Connectivity, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Zugriff auf Protokolldaten | Welche Rollen an einem Workspace gelten und wie der Zugriff begrenzt wird | Entstehung der Identitäten, Gruppenverwaltung, Vergabeebenen und Rezertifizierung in Familie 15 Identity & Access Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Sicherung von Protokolldaten | Protokolldaten werden nicht gesichert. Azure Backup kennt einen Workspace nicht als sicherungsfähiges Objekt. An die Stelle einer Sicherung treten die zonenredundante Haltung im Dienst, die Wiederherstellung eines gelöschten Workspace innerhalb von 14 Tagen nach MON-45 und, soweit beauftragt, ein unveränderlicher Export in ein Storage Account | Familie 14 Backup & Recovery Services deckt Protokolldaten nicht ab. Über den unveränderlichen Export als Rückfallebene wird in Abschnitt 5.1 dieses Briefs entschieden |
| Geheimnisse der Aufnahmepfade | Dass Aufnahme und Abfrage über verwaltete Identitäten laufen und Schlüssel kein Zugangsweg sind | Haltung und Lebenszyklus von Geheimnissen und Zertifikaten in Familie 04 Secrets, Key & Certificate Management, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Clusterinterne Observability | Der Azure-seitige Aufnahmepfad für Kubernetes bis zur Azure-Ressourcengrenze | Datenhaltung, Zugriffskontrolle und Aufbewahrung eines clusterintern betriebenen Stacks in Familie 07 Kubernetes Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |

## 1. Sollkatalog – Zielkonfiguration

### 1.1 Schutzprofil und Geltungsbereich

| Zielklasse | Bedeutung für den Service | Wesentliche Beiträge des Sollkatalogs |
| --- | --- | --- |
| T2 – Vertraulichkeit hoch | Protokolldaten enthalten Abfragetexte, Befehlszeilen, Dateipfade und Anwendungsausgaben und damit Fachdaten im Klartext | MON-09 bis MON-13 für die privaten Aufnahmepfade, MON-18 bis MON-21 und MON-24 für die Zugriffsgrenze, MON-22 für den Verzicht auf Schlüssel |
| I2 – Integrität hoch | Protokolltabellen sind fortschreibend, eine Löschung ist nicht rückholbar | MON-03 für die deklarative Bereitstellung, MON-23 für die eng begrenzte Löschberechtigung, MON-36 für den einheitlichen Azure Monitor Agent |
| A2 – Authentizität hoch | Ein Protokolleintrag belegt den Aufruf an der Dienstschnittstelle und nicht, wer eine Handlung in einem nachgelagerten System veranlasst hat | MON-25 bis MON-27 für die Pflichtprotokollierung, MON-30 für den Zeitbezug, MON-24 für das Abfrage-Audit |
| V2 – Verfügbarkeit hoch | Die Anforderung ist nach Funktion abgestuft. Die Aufnahme verträgt keine Unterbrechung, weil während einer Störung entstehende Daten nicht nachgeholt werden. Die Alarmierung ist zeitkritisch, weil die Reaktion aller übrigen Familien von ihr abhängt. Bei Abfrage und Visualisierung verschiebt eine Störung nur den Zeitpunkt | MON-43 für den fehlenden Daily Cap, MON-44 für die Überwachung der Aufnahme, MON-56 und MON-57 für die Alarmierung |
| D1 – Datenschutzklasse | Protokolldaten enthalten regelmäßig personenbezogene Inhalte. Eine Speicherung sensibler Fachdaten in Protokolldaten ist nicht zulässig | MON-27 für die namentliche Kategorienauswahl, MON-38 und MON-39 für die Reduktion bei der Aufnahme, MON-50 für die Datenminimierung |

Schutzbedarfsvererbung: Der Schutzbedarf eines Workspace folgt der höchsten Klassifizierung seiner Quellen. Werden Quellen unterschiedlicher Klassifizierung in einem Workspace geführt, ist nach der kumulierten Wirkung zu klassifizieren.

### 1.2 Topologie, Bereitstellung und Benennung

Begriffsklärung: Ein Log Analytics Workspace ist Ablage und Abfragegrenze für Protokolldaten. Ein Diagnostic Setting verbindet eine Azure-Ressource mit einem Ziel und entscheidet, welche Ressourcenprotokolle dort ankommen. Ohne es entstehen für die betroffene Ressource keine Ressourcenprotokolle, und zwar rückwirkend nicht nachholbar. Davon zu unterscheiden sind das Aktivitätsprotokoll und die Plattformmetriken, die ohne Konfiguration erfasst werden, sowie dienstinterne Auditfunktionen, die zusätzlich zum Diagnostic Setting eigens aktiviert werden.

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| MON-01 | Topologie | Je Workload und Umgebungsstufe wird ein Workspace bereitgestellt. Dazu kommen Plattform-Workspaces für Aktivitätsprotokolle, Basisdiagnostik und Sicherheitsüberwachung. Der Zuschnitt ist festzulegen. | IT-CT | T2 · A2 |
| MON-02 | Zusätzliche Workspaces | Ein weiterer Workspace ist zulässig, soweit unterschiedliche Schutzbedarfe, Datenstandortanforderungen, Aufbewahrungspflichten, Mandantentrennung oder notwendige Berechtigungsgrenzen ihn erfordern. | IT-CT | T2 · D1 |
| MON-03 | Bereitstellung | Ein Workspace entsteht über eine versionierte Konfiguration aus dem zentralen Bereitstellungsweg, ausgelöst im Workload-Onboarding. | IT-CT | I2 |
| MON-04 | Benennung | Der Workspace trägt das Namensschema der Plattform mit Kennung des Workloads, Umgebungsstufe und Standort und liegt in einer eigenen Ressourcengruppe desselben Schemas. | IT-CT | I2 |
| MON-05 | Automatisch erzeugte Workspaces | Ein von Azure bei Erstaktivierung eines Dienstes erzeugter Standard-Workspace ist nicht zulässig. | IT-CT | T2 · A2 |
| MON-06 | Standort | Der Workspace liegt in einer Region innerhalb Europas, die dem für den Workload zulässigen Datenstandort entspricht. Eine Region außerhalb Europas ist nicht zugelassen. Das gilt auch für rein technische Protokolle. | IT-CT | T2 · D1 |
| MON-07 | Kennzeichnung | Der Workspace trägt die Kennzeichnung der Plattform einschließlich Kostenstelle, Eigentümer, Team, Workload, Umgebungsstufe, Kennung im Bestandsverzeichnis und Klassifizierung. Die Klassifizierung trägt die nach Abschnitt 1.1 abgeleitete Klasse des Workspace und nicht die des sendenden Dienstes. | IT-CT | T2 |
| MON-08 | Stilllegung | Ein Workspace wird erst entfernt, wenn die Aufbewahrungsfrist seiner Inhalte abgelaufen oder anderweitig abgedeckt ist. | IT-CT | I2 · A2 |

### 1.3 Aufnahme- und Abfragepfade, private Anbindung und Regionsbindung

Die Pfade unterscheiden sich technisch und sind deshalb getrennt geregelt. Die Access Modes des Azure Monitor Private Link Scope, im Text kurz AMPLS, legen fest, ob ein privat angebundenes Netz nur die ihm zugeordneten Monitoring-Ressourcen erreicht oder auch Ressourcen außerhalb, getrennt einstellbar für Aufnahme und Abfrage. Am Workspace selbst regelt Public Network Access die Gegenrichtung, also ob der Workspace aus öffentlichen Netzen erreichbar ist, ebenfalls getrennt für Aufnahme und Abfrage.

Hauptanwendungsfälle: Vier Fälle erzeugen Daten, einer fragt sie ab. Die Aufnahme ist durchgängig privat geführt. Für die Abfrage ist der authentifizierte und autorisierte Endpunkt des Workspace der vorgesehene Zugang, auch aus öffentlichen Netzen.

| Anwendungsfall | Pfad | Was den Zugriff regelt |
| --- | --- | --- |
| Eine Azure-Ressource schickt ihre Protokolle | Diagnostic Setting, Übertragung innerhalb des Netzes von Microsoft | Public Network Access und die Access Modes wirken darauf nicht. Geregelt wird allein darüber, welche Identität ein Diagnostic Setting anlegen und ändern darf |
| Server und Clusterknoten schicken Betriebssystem- und Containerdaten | Azure Monitor Agent über einen Data Collection Endpoint | Es wirkt der Ingestion Access Mode Private Only |
| Eine Anwendung schickt Telemetrie | Application Insights, Aufnahme in den zugeordneten Workspace | Ingestion Access Mode und verwaltete Identität nach MON-48 |
| Ein System außerhalb von Azure schickt Protokolle | Direkte Aufnahme über die Schnittstelle und benutzerdefinierte Protokolle | Ingestion Access Mode, die Quellenauswahl verantwortet SO-SEC nach MON-37 |
| Ein Mensch oder ein Werkzeug fragt Daten ab | Abfrage gegen den Workspace aus Portal, Grafana, Entwicklungsbausteinen und Werkzeugen | Abfragen sind gegen den authentifizierten und autorisierten Endpunkt des Workspace zugelassen, auch aus öffentlichen Netzen. Die Grenze ziehen die Rollen nach MON-18 bis MON-21 und das Abfrage-Audit nach MON-24 |

Ausnahmen: Zwei Aufnahmepfade folgen dieser Regelung nicht. Sie sind Eigenschaften des Dienstes und keine Gestaltungsentscheidung, deshalb stehen sie mit ihrem Grund hier.

| Ausnahme | Warum sie besteht | Betroffene Dienste | Folge für uns |
| --- | --- | --- | --- |
| Aufnahme in einen fremden Mandanten | Die Aufnahme nutzt ressourcenspezifische Endpunkte und folgt den Access Modes des AMPLS nicht | Alle clientbasierten Aufnahmepfade, also Azure Monitor Agent, direkte Schnittstelle und benutzerdefinierte Protokolle | Der Ingestion Access Mode schützt hier nicht. Unterbunden wird über Filterregeln auf die öffentlichen Aufnahmeendpunkte, siehe MON-12 |
| Benutzerdefinierte Metriken und Gastmetriken | Diese Pfade sind über die private Anbindung nicht konfigurierbar | Benutzerdefinierte Metriken, Gastmetriken des Azure Monitor Agent | Werden nicht angeboten, siehe den Block Nicht im Service enthalten in Abschnitt 3.3 |

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| MON-09 | Grundsatz | Die Aufnahme von Protokolldaten läuft über unsere privaten Pfade oder innerhalb des Netzes von Microsoft, ein öffentlicher Aufnahmeendpunkt wird nicht angeboten. Abfragen sind gegen den authentifizierten und autorisierten Endpunkt des Workspace zugelassen, auch aus öffentlichen Netzen. Ihre Grenze ziehen die Rollen und das Abfrage-Audit. | IT-CT | T2 |
| MON-10 | Privater Pfad | Die Anbindung erfolgt über einen zentralen Azure Monitor Private Link Scope (AMPLS) im Hub. Der AMPLS ist eine globale Ressource, die Private Endpoints liegen im dafür vorgesehenen Teilnetz der Konnektivitätszone. | IT-CT | T2 |
| MON-11 | Access Modes | Der Ingestion Access Mode und der Query Access Mode werden getrennt gesetzt. Für die Aufnahme gilt Private Only. Für die Abfrage gilt Private Only, sobald alle benötigten Monitoring-Ressourcen dem AMPLS zugeordnet sind. | IT-CT | T2 · V2 |
| MON-12 | Schutz vor Abfluss in fremde Workspaces | Die Aufnahme nutzt ressourcenspezifische Endpunkte und folgt den Access Modes nicht. Eine Aufnahme in einen fremden Mandanten wird deshalb über Filterregeln auf die öffentlichen Aufnahmeendpunkte unterbunden und nicht über den Ingestion Access Mode. | IT-CT | T2 |
| MON-13 | Public Network Access für die Aufnahme | Am Workspace ist die Aufnahme aus öffentlichen Netzen abgeschaltet. Diagnostic Settings bleiben davon unberührt. | IT-CT | T2 |
| MON-14 | Public Network Access für die Abfrage | Am Workspace sind Abfragen aus öffentlichen Netzen zugelassen. Der Abfrageendpunkt verlangt eine Anmeldung und eine Berechtigung, und die Zugriffsgrenze ziehen deshalb die Rollen nach MON-18 bis MON-21 und das Abfrage-Audit nach MON-24. Der Netzstandort ist für Abfragen keine Kontrolle. Mehrere Portalansichten fragen ohnehin über den Azure Resource Manager ab und können den privaten Pfad nicht nutzen, darunter Container Insights, VM Insights, Update Management, Change Tracking und die Metrics-Ansicht in Application Insights. | IT-CT | V2 |
| MON-15 | Private Namensauflösung | Die für die Monitoring-Dienste erforderlichen privaten Zonen liegen im Hub und werden zentral gepflegt. Ein Workload legt keine eigene Zone an und registriert keinen eigenen Eintrag. | IT-CT | T2 · V2 |
| MON-16 | Data Collection Endpoints | Je Region besteht ein gemeinsamer Data Collection Endpoint, den alle Workloads dieser Region nutzen und der dem AMPLS zugeordnet ist. Ein zweiter Endpunkt entsteht nur, wenn überwachtes System und Ziel-Workspace in verschiedenen Regionen liegen. | IT-CT | T2 · V2 |
| MON-17 | Endpunkte für Live Metrics | Live Metrics und Snapshot Debugger nutzen eigene Endpunkte, die als Mitglieder im Private Endpoint des AMPLS enthalten sind. | IT-CT | V2 |

Regionsbindung: Die an der Aufnahme beteiligten Ressourcen sind regional und müssen zueinander passen. IT-CT richtet den Aufnahmepfad innerhalb der nach MON-06 zugelassenen Regionen ein. Ein Workload legt dazu nichts fest und prüft nichts.

Leistungsgrenze: Für die private Anbindung ist die Zuordnung je Workspace maßgeblich und nicht die Existenz des AMPLS, denn ein Workspace ohne Zuordnung bleibt aus öffentlichen Netzen erreichbar. Private Only wirkt auf alle Netze mit derselben privaten Namensauflösung, also über Abonnement- und Mandantengrenzen hinweg. Eine Umstellung des Query Access Mode ist deshalb keine Entscheidung je Workload.

### 1.4 Zugriff auf Protokolldaten

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| MON-18 | Zugriffsmodell | Der Zugriff auf die Daten eines Workspace wird allein durch die Rollenzuweisungen an diesem Workspace gewährt. Eine Berechtigung auf eine überwachte Ressource gewährt keinen Zugriff auf ihre Protokolle. Die Gruppen stellt das Berechtigungsmanagement bereit. | IT-CT | T2 · A2 |
| MON-19 | Leserechte | Das Workload-Team erhält über eine zentral bereitgestellte Gruppe ein Leserecht auf den Workspace seines Workloads. | IT-CT | T2 |
| MON-20 | Verwaltungsrechte | Die verwaltende Rolle auf einem Workspace erhält allein die Bereitstellungsidentität. Diese Rolle umfasst den Lesezugriff auf alle Daten des Workspace und ist deshalb keine Betriebsrolle für Auswerter. Die Vergabe läuft über das Berechtigungsmanagement. | IT-CT | T2 · A2 |
| MON-21 | Tabellenbezogene Rechte | Bei Quellen unterschiedlicher Klassifizierung in einem Workspace werden Leserechte tabellenbezogen vergeben. Die betroffenen Tabellen sind festzulegen. | IT-CT | T2 |
| MON-22 | Technische Identitäten | Aufnahme und Abfrage erfolgen über verwaltete Identitäten. Der Shared Key des Workspace ist als Zugangsweg abgeschaltet. | IT-CT | A2 · T2 |
| MON-23 | Privilegierter Zugriff und Löschung | Ein lesender Zugriff von IT-CT auf Protokollinhalte eines Workloads und jede Löschung von Protokolldaten erfolgen über eine befristete und genehmigte Rollenaktivierung und werden protokolliert. Die Löschberechtigung liegt bei einer eigenen Rolle, getrennt von den Auswertungsrollen. | IT-CT | T2 · I2 · A2 |
| MON-24 | Abfrage-Audit | Die Protokollierung der Abfragen auf schutzbedürftige Protokolldaten ist aktiviert und wird ausgewertet. Das Aktivitätsprotokoll allein belegt nicht, wer Protokollinhalte gelesen hat. | IT-CT | A2 · T2 |

Leistungsgrenze: Die Grenze eines Workspace wirkt nicht gegen Rechte, die auf Abonnement- oder Verwaltungsgruppenebene vererbt werden. Ein Berechtigungskonzept für Protokolldaten ist festzulegen.

### 1.5 Datenaufnahme, Protokollklassen und Agenten

Ein Diagnostic Setting kann die Protokollkategorien einer Ressource einzeln benennen oder auf eine Category Group verweisen. Die Gruppe aller Protokolle umfasst alle Kategorien, die der Ressourcentyp zum jeweiligen Zeitpunkt anbietet. Fügt der Hersteller später eine Kategorie hinzu, wird sie ohne eine Änderung bei uns mitaufgenommen, und Volumen, Dateninhalt und Datenschutzrisiko verschieben sich. Der Standard unterscheidet deshalb drei Protokollklassen.

| Protokollklasse | Inhalt | Bereitstellung |
| --- | --- | --- |
| Pflichtprotokollierung | Audit-, Sicherheits- und betriebsnotwendige Protokolle, je Dienst im jeweiligen Steckbrief namentlich benannt | Automatisch und richtliniengetrieben durch IT-CT, nicht abwählbar |
| Betriebsprotokollierung | Ergänzende Protokolle für Fehleranalyse, Leistung und Optimierung | Standardmäßig aktiv, je Workload anpassbar |
| Erweiterte und sensible Protokollierung | Fehlersuche, Abfragetexte, Nutzdaten und ausführliche Befehlsprotokollierung | Nur bedarfsbezogen, befristet, mit Bewertung von Datenschutz, Volumen und Kosten |

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| MON-25 | Aktivitätsprotokolle | Die Aktivitätsprotokolle aller Abonnements gehen an den Plattform-Workspace der Managementzone. Diese Anbindung ist Plattformleistung und wird im Steckbrief eines einzelnen Dienstes nicht erneut festgelegt. | IT-CT | A2 · I2 |
| MON-26 | Pflichtprotokollierung | Die Zuweisung erfolgt richtliniengetrieben je Ressourcentyp an den Workspace des jeweiligen Workloads, wirksam auf der Ebene der Verwaltungsgruppen der Landezonen. | IT-CT | A2 · I2 |
| MON-27 | Kategorienauswahl | Für Ressourcentypen mit volumen- oder datenschutzkritischen Kategorien erfolgt die Zuweisung namentlich je Kategorie. Für die übrigen Ressourcentypen bleibt die Category Group zulässig. | IT-CT | A2 · D1 |
| MON-28 | Dienstinterne Auditfunktionen | Wo ein Dienst neben dem Diagnostic Setting eine eigene Auditfunktion führt, wird deren Aktivierung im Steckbrief dieses Dienstes gesondert festgelegt. Das Diagnostic Setting allein erzeugt dort keinen vollständigen Auditdatensatz. | IT-CT | A2 |
| MON-29 | Auditfunktion der Anwendung | Führt die Anwendung selbst eine Auditfunktion, aktiviert das Workload-Team sie und meldet ihre Protokollquelle zur Aufnahme an. | Workload-Team | A2 |
| MON-30 | Zeitbezug der Plattform | Protokolleinträge tragen den Zeitstempel der Dienstschnittstelle in koordinierter Weltzeit. | IT-CT | A2 · I2 |
| MON-31 | Zeitbezug der Anwendung | Erzeugt eine Anwendung eigene Zeitstempel, nutzt sie die bankweit vorgegebene Zeitquelle und keine eigene. | Workload-Team | A2 · I2 |
| MON-32 | Plattformmetriken | Plattformmetriken entstehen ohne Konfiguration und werden in Azure Monitor Metrics 93 Tage gehalten. | Microsoft | V2 |
| MON-33 | Metrikkatalog | In den Workspace werden nur die Metriken des zentralen Metrikkatalogs geschrieben. Sein Inhalt ist festzulegen. | IT-CT | V2 |
| MON-34 | Betriebssystemdaten | Die Aufnahme erfolgt über den Azure Monitor Agent und zentral gepflegte Data Collection Rules je Betriebssystemfamilie. | IT-CT | A2 · I2 |
| MON-35 | Zuordnung der Regeln | Die Zuordnungen der Data Collection Rules werden deklarativ gesetzt. Die Vollständigkeit wird zweistufig überwacht, über den Konformitätszustand der zuweisenden Richtlinie und über den Vergleich der erwarteten Systeme mit den Systemen, die im Workspace tatsächlich einen Heartbeat erzeugen. | IT-CT | A2 · V2 |
| MON-36 | Azure Monitor Agent | Eine neue Anbindung erfolgt ausschließlich über den aktuellen Azure Monitor Agent. | IT-CT | I2 |
| MON-37 | Fremdquellen und Detektionsanbindung | IT-CT stellt die Aufnahmepfade für Protokolle aus Systemen außerhalb von Azure bereit und betreibt sie. Die Auswahl der Quellen verantwortet SO-SEC. | IT-CT | A2 · T2 |
| MON-38 | Reduktion bei der Aufnahme | Wo eine Quelle überflüssige oder datenschutzkritische Felder liefert, erfolgt die Reduktion in der Data Collection Rule und nicht erst bei der Abfrage. | IT-CT | D1 |
| MON-39 | Benennung der zu reduzierenden Felder | Das Workload-Team benennt die datenschutzkritischen und überflüssigen Felder seiner Quellen bei der Anmeldung des Protokollierungsbedarfs. | Workload-Team | D1 |

Abdeckung: Die richtliniengetriebene Zuweisung bindet die unterstützten Ressourcentypen automatisch an, auch neu entstehende Ressourcen und ohne Zutun des Workload-Teams. Nachgewiesen ist die Abdeckung damit nicht, weil fünf Ursachen eine einzelne Quelle ohne Fehlermeldung ausfallen lassen, nämlich eine Ressource außerhalb des Zuweisungsbereichs, ein erschöpftes Budget an Diagnostic Settings, eine fehlende Agentenzuordnung, eine nicht aktivierte dienstinterne Auditfunktion und eine verletzte Regionsbindung. Alle fünf sind messbar, deshalb wird der Abdeckungsgrad gemessen. Welche Ressourcentypen überhaupt keine Protokollkategorien anbieten, benennt der jeweilige Steckbrief.

### 1.6 Aufbewahrung und Table Plans

Begriffsklärung: Die Interactive Retention bestimmt, wie lange eine Tabelle unmittelbar abfragbar ist. In dieser Zeit greifen auch Alert Rules darauf zu. Die Long-term Retention hält die Daten darüber hinaus in derselben Tabelle, aber außerhalb des abfragbaren Bestands. Sie werden dort über einen Search Job oder einen Restore zugänglich, beides mit Vorlauf und eigenen Kosten. Ein Export schreibt eine Kopie aus dem Dienst heraus in ein Storage Account, wo die Abfragesprache entfällt und dafür Unveränderlichkeit möglich ist. Ein Table Plan bestimmt, welche Abfrage- und Alarmierungsfunktionen für eine Tabelle zur Verfügung stehen.

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| MON-40 | Interactive Retention | Jeder Workspace hält seine Daten 90 Tage im unmittelbar abfragbaren Bestand. | IT-CT | A2 · D1 |
| MON-41 | Long-term Retention | Eine Aufbewahrung über 90 Tage hinaus gehört nicht zum Standardangebot. Auf Anforderung wird sie für Tabellen mit Nachweispflicht eingerichtet, dann mit einer Gesamtdauer von 18 Monaten. | IT-CT | A2 · D1 |
| MON-42 | Table Plans | Für alle Tabellen gilt der Table Plan Analytics. Ein Basic Plan wird nur auf Anforderung und nur für hochvolumige Betriebstabellen ohne Nachweispflicht gesetzt. | IT-CT | A2 |
| MON-43 | Daily Cap | Die Aufnahme eines Workspace läuft ohne Daily Cap, weil das Erreichen der Obergrenze die Aufnahme stoppt und eine nicht nachholbare Lücke erzeugt. | IT-CT | A2 · V2 |
| MON-44 | Überwachung der Aufnahme | Abbruch, Verzögerung und Volumensprünge der Aufnahme werden überwacht und an eine benannte Gruppe gemeldet. | IT-CT | V2 · A2 |
| MON-45 | Wiederherstellung eines gelöschten Workspace | Ein gelöschter Workspace ist 14 Tage wiederherstellbar, danach sind die Daten endgültig verloren. | Microsoft | V2 |
| MON-46 | Verschlüsselung | Die Daten werden dienstseitig mit einem vom Hersteller verwalteten Schlüssel verschlüsselt. | Microsoft | T2 · D1 |

### 1.7 Anwendungsobservability

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| MON-47 | Komponententyp | Es werden ausschließlich workspace-basierte Komponenten verwendet. Die Zugriffssteuerung folgt dem zugeordneten Workspace. | IT-CT | T2 · A2 |
| MON-48 | Lokale Authentifizierung | Die lokale Authentifizierung ist an der Komponente abgeschaltet, die Aufnahme erfolgt über verwaltete Identitäten. | IT-CT | T2 · A2 |
| MON-49 | Instrumentierung | Die Anwendungen werden über einen herstellerunabhängigen Standard instrumentiert, der Ablauf- und Korrelationskennungen über Dienstgrenzen hinweg mitführt und damit eine Anfrage über mehrere Komponenten nachvollziehbar hält. | Workload-Team | I2 · A2 |
| MON-50 | Datenminimierung | Telemetriefelder enthalten keine Zugangsdaten, Token, Geheimnisse oder unzulässigen personenbezogenen Inhalte. Das gilt auch für Ausnahmetexte und benutzerdefinierte Dimensionen. | Workload-Team | T2 · D1 |

### 1.8 Visualisierung, Alarmierung und Betriebsübergabe

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| MON-51 | Dashboards der Plattform | IT-CT stellt zentrale Auswertungen für Netz, Konnektivität und Plattformzustand bereit. Sie werden als Code im Bereitstellungsweg gepflegt und nicht im Portal bearbeitet. | IT-CT | V2 |
| MON-52 | Zentrale Visualisierung | Es wird eine zentrale Instanz von Azure Managed Grafana betrieben. Ordner- und Dashboardrechte spiegeln die Lesegruppen der jeweiligen Workspaces, und jede Datenquelle wird mit einer auf diesen Workspace beschränkten Identität verbunden. Eine weitere Instanz entsteht nur bei Datenstandort- oder Mandantentrennung. | IT-CT | T2 · A2 |
| MON-53 | Empfängergruppe je Regel | Eine Alert Rule wird nur bereitgestellt, wenn ihr eine Action Group mit mindestens einem erreichbaren Empfänger hinterlegt ist. | IT-CT | V2 |
| MON-54 | Empfängergruppe fachlicher Alarme | Für seine fachlichen Alert Rules benennt das Workload-Team die Empfängergruppe und hält sie erreichbar. | Workload-Team | V2 |
| MON-55 | Unterdrückung | Eine Unterdrückungsregel für ein Wartungsfenster ist befristet, begründet und festgehalten. | IT-CT | V2 · A2 |
| MON-56 | Bereitstellung der Regeln | Alert Rules und Action Groups entstehen über den zentralen Bereitstellungsweg und tragen das Namensschema der Plattform. | IT-CT | I2 · V2 |
| MON-57 | Zustellung | Die Zustellung der Benachrichtigungen wird überwacht. Eine Regel ohne nachweislich erreichbaren Empfänger wird vor der Übergabe an den Betrieb korrigiert. | IT-CT | V2 |
| MON-58 | Bearbeitung der Plattformalarme | Jeder ausgelöste Alarm der Empfängerklassen Sofortreaktion, Bereitschaft und Arbeitstag wird bestätigt und mit einem Ergebnis geschlossen. Der Bearbeitungsstand ist die Nachweisgrundlage für die Betriebsleistung. | IT-CT | V2 · A2 |
| MON-59 | Bearbeitung der zugeordneten Alarme | Das Workload-Team bestätigt die ihm zugeordneten Alarme und schließt sie mit einem Ergebnis. | Workload-Team | V2 · A2 |
| MON-60 | Betriebsübergabe | Ein Plattformalarm geht an den Plattformbetrieb und ein sicherheitsrelevantes Ereignis zusätzlich an SO-SEC. Eskalationsweg und Handlungsanweisung sind je Regelgruppe benannt. Die Bereitschaftszeiten sind festzulegen. | IT-CT | V2 |
| MON-61 | Erreichbarkeit des Workload-Teams | Das Workload-Team hält für die ihm zugeordneten Alarme eine benannte Erreichbarkeit und pflegt die zugehörigen Handlungsanweisungen. | Workload-Team | V2 |

#### Aufteilung der Alarminhalte zwischen den Steckbriefen

Diese Familie legt fest, wie alarmiert wird. Der Steckbrief eines einzelnen Dienstes legt fest, worauf bei diesem Dienst alarmiert wird. Die Aufteilung folgt damit derselben Linie wie die Protokollierung in Abschnitt 1.5.

| Alarmklasse | Inhalt | Festgelegt in |
| --- | --- | --- |
| Dienstalarme des Monitorings | Alarme auf den Aufnahme- und Abfragepfad selbst sowie auf Änderungen an der Monitoring-Konfiguration | diesem Brief, siehe folgende Tabelle |
| Plattformquerschnitt | Alarme auf Aktivitätsprotokoll, Dienstzustand und Ressourcenzustand, die für alle Dienste gleich gelten | diesem Brief |
| Dienstspezifische Alarme | Signale und Schwellenwerte eines einzelnen Dienstes, etwa Verfügbarkeit von Hintergrunddiensten, fehlgeschlagene Anmeldungen oder Ablauf von Zertifikaten | dem Steckbrief des jeweiligen Dienstes |

Ein Signal, das nicht vom überwachten Dienst stammt, sondern vom Azure Monitor Agent, bleibt ein Dienstalarm dieser Familie. Der fehlende Heartbeat eines Systems gehört deshalb zur Agentenabdeckung und nicht in den Steckbrief des überwachten Systems.

Vorgabe an die übrigen Steckbriefe: Ein Steckbrief benennt seine Alarme mit Signal, Empfängerklasse und Reaktionsweg. Die Empfängerklassen dieses Abschnitts gelten dabei unverändert.

#### Dienstalarme des Monitorings

Diese Alarme überwachen den Monitoring-Service selbst. Sie bestehen unabhängig davon, welche Dienste ein Workload nutzt.

| Alarm | Auslöser | Empfängerklasse |
| --- | --- | --- |
| Aufnahmeausfall einer Quelle mit Nachweispflicht | Eine Tabelle mit Nachweispflicht nimmt über zwei Stunden keine Daten auf, obwohl sie regelmäßig Daten erhält | Sofortreaktion |
| Aufnahmeausfall eines Workspace | Ein Workspace nimmt über vier Stunden keine Daten auf | Bereitschaft |
| Löschung von Protokolldaten | Eine Löschung von Protokolldaten wird ausgeführt | Bereitschaft |
| Rückfall eines Härtungssollwerts | Die Aufnahme aus öffentlichen Netzen wird wieder zugelassen, die lokale Authentifizierung wird eingeschaltet oder eine private Zuordnung wird entfernt | Bereitschaft |
| Ausfall der Agentenabdeckung | Ein erwartetes System erzeugt über eine Stunde keinen Heartbeat | Arbeitstag |
| Volumenanomalie | Das Tagesvolumen eines Workspace weicht um mehr als 50 Prozent vom Median der letzten 30 Tage ab | Arbeitstag |
| Änderung der Aufnahmekonfiguration | Ein Diagnostic Setting, eine Data Collection Rule oder eine Zuordnung wird geändert oder entfernt | Arbeitstag |
| Änderung von Aufbewahrung oder Zugriffsmodell | Die Aufbewahrungsfrist oder das Zugriffsmodell eines Workspace wird geändert | Arbeitstag |
| Verlust einer Alert Rule oder Action Group | Eine Alert Rule oder eine Action Group wird entfernt oder abgeschaltet | Arbeitstag |

#### Empfängerklassen und Reaktionswege

| Empfängerklasse | Bedeutung | Reaktionsweg |
| --- | --- | --- |
| Sofortreaktion | Die Alarmierung selbst ist ausgefallen oder eine Quelle mit Nachweispflicht nimmt keine Daten mehr auf | Bereitschaftsweg mit Quittierung, Reaktion auch außerhalb der Bürozeiten |
| Bereitschaft | Ein Datenverlust ist eingetreten oder eine Schutzmaßnahme ist entfallen | Bereitschaftsweg mit Quittierung |
| Arbeitstag | Der Dienst arbeitet, aber eine Konfiguration oder eine Quelle weicht ab | Gruppenpostfach mit Bearbeitung am nächsten Arbeitstag |
| Nachrichtlich | Information ohne Einzelbearbeitung | Bericht und Auswertung im Turnus |

Ein Bereitschaftsweg setzt einen Zustellweg mit Quittierung voraus und ist über ein Postfach allein nicht herstellbar. Die verfügbaren Zustellwege, die Bereitschaftszeiten und der Anker dieser vier Klassen in den Vorgaben der Bank sind festzulegen.

### 1.9 Kubernetes-Observability

Dieses Profil beschreibt den Azure-seitigen Aufnahmepfad für Kubernetes. Die Trennlinie verläuft dort, wo eine Azure-Ressource entsteht.

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| MON-62 | Protokolle der Steuerungsebene | Die Protokolle der Steuerungsebene werden über ein Diagnostic Setting auf der Clusterressource aufgenommen. Zur Pflichtklasse gehören die administrative Auditierung der Schnittstelle sowie Zugriffs- und Skalierungsereignisse. Die vollständige Auditkategorie erzeugt ein Mehrfaches des Volumens und gehört zur erweiterten Klasse. | IT-CT | A2 · I2 |
| MON-63 | Container Insights | Die Aufnahme erfolgt über eine Data Collection Rule und den Azure Monitor Agent in den Workspace des Clusterbetreibers. | IT-CT | V2 |
| MON-64 | Umfang der Logaufnahme | Die Standardausgabe der Container wird gefiltert aufgenommen. Namensräume der Systemkomponenten und bekannte Rauschquellen werden ausgeschlossen. Der verbindliche Filtersatz ist festzulegen. | IT-CT | V2 |
| MON-65 | Vermeidung von Personenbezug | Das Workload-Team vermeidet Fachdaten und personenbezogene Inhalte in der Standardausgabe seiner Container. | Workload-Team | D1 · T2 |
| MON-66 | Reduktion kritischer Felder | Ergänzend zur Vermeidung reduziert IT-CT kritische Felder in der Aufnahmeregel. | IT-CT | D1 · T2 |
| MON-67 | Metriken | Plattform- und Clustermetriken werden über den Monitoring-Dienst erfasst. | IT-CT | V2 |
| MON-68 | Visualisierung | Clusterdashboards werden über die zentrale Instanz bereitgestellt. | IT-CT | T2 · V2 |
| MON-69 | Protokolle der Knoten | Betriebssystemereignisse der Knoten folgen den zentralen Betriebssystemregeln aus Abschnitt 1.5. | IT-CT | A2 |
| MON-70 | Kostensteuerung | Die Standardausgabe der Container ist die volumenstärkste Quelle der Plattform. Die Steuerung erfolgt über den Filtersatz und den Table Plan. | IT-CT | — |

Abgrenzung: Ein clusterintern selbst betriebener Observability-Stack ist nicht Bestandteil dieser Familie. Wird er betrieben, gelten für seine Datenhaltung, Zugriffskontrolle und Aufbewahrung die Festlegungen aus Familie 07 Kubernetes Services, Abschnitt 1 Sollkatalog – Zielkonfiguration, und seine sicherheitsrelevanten Daten sind an die Detektionsumgebung anzubinden.

### 1.10 Leistungsgrenzen und Kapazität

| Grenze | Bedeutung für Workloads |
| --- | --- |
| Diagnostic Settings je Ressource | Der Hersteller erlaubt höchstens fünf Einstellungen je Ressource, und diese Grenze ist nicht erweiterbar. Plattform- und Workload-Einstellungen teilen dieses Budget |
| Aufnahmeverzögerung | Zwischen Ereignis und Abfragbarkeit liegen typischerweise 20 Sekunden bis 3 Minuten, bei einzelnen Quellen länger. Eine Alert Rule mit sehr kurzer Auswertungsperiode erzeugt dadurch Fehlalarme oder verpasste Auslösungen |
| Abfragegrenzen | Laufzeit, Ergebnismenge und Zahl gleichzeitiger Abfragen sind begrenzt. Auswertungen über sehr lange Zeiträume sind zu aggregieren |
| Abfrage über den privaten Pfad im Browser | Das Azure-Portal ist eine öffentliche Website. Chromium-Browser blockieren deren Zugriffe auf private Netzadressen, solange Local Network Access nicht freigegeben ist, in Edge über eine Richtlinie für die Portaladresse |
| Abfragesprache über den privaten Pfad | Der Operator externaldata und der Azure-Data-Explorer-Proxy funktionieren über Private Link nicht, weil sie den privaten Zugriff auf das Ziel nicht garantieren |
| Table Plan | Ein Basic Plan beschränkt Abfragesprache, Alarmierung und Verknüpfung. Eine nachträgliche Umstellung ändert nicht die Form bereits aufgenommener Daten |
| Private Anbindung | Ein Workspace ohne Zuordnung bleibt öffentlich erreichbar. Die Anzahl der Zuordnungen je AMPLS ist begrenzt |
| Stille Ausfälle der Aufnahme | Eine Aufnahmeregel in der falschen Region und eine überschriebene Endpunktzuordnung erzeugen beide keine Fehlermeldung. Die Konfiguration sieht richtig aus, es kommen keine Daten an, und die Lücke fällt erst auf, wenn jemand die Daten sucht |
| Regionswechsel | Der Standort eines Workspace ist nachträglich nicht änderbar. Eine Korrektur bedeutet einen neuen Workspace und einen Schnitt in der Datenhistorie |

## 2. Servicelevel und Wiederherstellung

Einordnung: Die Verfügbarkeit des Dienstes, die Vollständigkeit der aufgenommenen Daten und die Erkennung eines Ereignisses sind drei verschiedene Leistungen. Die folgenden Werte sind technische Planungsgrößen und keine Zusage.

### 2.1 Servicelevel und Abhängigkeiten

| Kennzahl | Standardprofil | Grenze |
| --- | --- | --- |
| Herstellerverfügbarkeit | Der Hersteller führt für diesen Dienst zwei getrennte Zusagen, eine für die Abfrageverfügbarkeit von Azure Monitor Logs und eine für Alert Rules, Action Groups und die Zustellung von Benachrichtigungen | Für die Aufnahmeverzögerung besteht keine Zusage |
| Aufnahme im Normalbetrieb | Zwischen Ereignis und Abfragbarkeit liegen typischerweise 20 Sekunden bis 3 Minuten. Die Aufnahme bestätigt einen Datensatz erst nach erfolgreicher Verarbeitung, und bei einer Störung puffert der Agent und wiederholt die Übertragung über mehrere Stunden | Für Diagnostic Settings ist keine Nachlieferung dokumentiert |
| Zonenausfall | Azure Monitor Logs ist zonenredundant und repliziert die Daten über die Zonen der Region. In einem Teil der Regionen laufen Aufnahme, Abfrage und Alarmierung bei einem Zonenausfall weiter | Der Schutz gilt gegen Infrastrukturvorfälle und nicht gegen einen regionsweiten Fehler |
| Vollständigkeit der Aufnahme | Technisch hoch zuverlässig. Das praktische Risiko liegt in der eigenen Konfiguration, siehe den Abschnitt Abdeckung in 1.5 | Es besteht keine Zusage über die Vollständigkeit der Daten einer einzelnen Quelle |
| Erreichbarer Wiederherstellungspunkt | Für aufgenommene Daten gibt es keinen Rückfallpunkt. Was während einer Aufnahmestörung entsteht, fehlt dauerhaft. Für die Konfiguration ist der Stand des Bereitstellungswegs der erreichbare Punkt | Ein unveränderlicher Export als Rückfallebene ist nicht Bestandteil des Standards |
| Abhängigkeit vom privaten Pfad | Eine Störung im Hub betrifft nur die clientbasierten Pfade. Die Aufnahme über Diagnostic Settings läuft weiter, weil sie nicht über unsere Netze führt | Clientbasierte Aufnahme und Abfrage sind für die Dauer der Störung für alle Workspaces gleichzeitig betroffen |
| Regionale Störung | Es gibt keine automatische regionsübergreifende Wiederaufnahme | Eine zweite Region und eine Replikation des Workspace sind nicht Bestandteil |

### 2.2 Technische Wiederherstellung nach Fehlerbild

| Fehlerbild | Technische Leistung | Voraussetzung / Grenze |
| --- | --- | --- |
| Workspace gelöscht | Wiederherstellung innerhalb von 14 Tagen nach der Löschung | Nach Ablauf entsteht endgültiger Datenverlust |
| Diagnostic Setting entfernt | Neusetzen aus dem Bereitstellungsweg oder über die Korrektur der Richtlinie | Die Daten des Ausfallzeitraums fehlen dauerhaft |
| Data Collection Rule oder Zuordnung verloren | Wiederherstellung aus dem Bereitstellungsweg | Der Ausfall ist still, die Lücke wird erst im Nachhinein erkennbar |
| Regionsbindung verletzt | Neuaufbau von Regel und Endpunkt in der passenden Region | Es entsteht keine Fehlermeldung, nur fehlende Daten |
| Protokolldaten gelöscht | Keine technische Wiederherstellung | Ohne unveränderlichen Export gibt es keine Rückfallebene |
| Unzulässige Einsicht in Protokolldaten | Entzug der Rechte und Auswertung des Abfrage-Audits | Bereits gelesene oder ausgeleitete Inhalte werden nicht zurückgeholt |
| Alert Rule oder Action Group verloren | Wiederherstellung aus dem Bereitstellungsweg | Ereignisse im Ausfallzeitraum bleiben unbemerkt |
| Privater Pfad gestört | Wiederherstellung durch IT-CT im Hub | Betrifft alle Workspaces gleichzeitig |
| Region ausgefallen | Herstellerseitige Maßnahmen ohne gesteuerten Wiederanlauf | Es gibt kein selbstgesteuertes Umschalten, eine zweite Region ist nicht Bestandteil |

### 2.3 Wiederanlaufkette und Abgleich mit der Anforderung

| Glied | Zuständig | Technischer Planungswert | Herkunft des Werts |
| --- | --- | --- | --- |
| Erkennung eines Aufnahmeausfalls | IT-CT | Innerhalb von zwei Stunden für eine Quelle mit Nachweispflicht, innerhalb von vier Stunden für einen Workspace | Auswertungsperiode der Dienstalarme aus Abschnitt 1.8 |
| Einordnung und Entscheidung über das Vorgehen | IT-CT | Innerhalb einer Stunde | Erfahrungswert des Plattformbetriebs |
| Wiederherstellung einer Aufnahmekonfiguration | IT-CT | Innerhalb einer Stunde | Laufzeit des zentralen Bereitstellungswegs |
| Wiederherstellung eines gelöschten Workspace | IT-CT | Innerhalb von vier Stunden, möglich nur innerhalb von 14 Tagen nach der Löschung | Herstellerfunktion nach MON-45 |
| Wiederherstellung des privaten Pfads | IT-CT | Kein Planungswert dieses Briefs | Festlegung der Netzebene in Familie 05 Networking & Connectivity, Abschnitt 2 Servicelevel und Wiederherstellung |
| Wiederanlauf der Anwendung mit wiederhergestellter Beobachtbarkeit | Workload-Team | Kein Planungswert der Plattform | Business Impact Analyse des jeweiligen IT-Service |
| Fachliche Abnahme der Wiederherstellung | Workload-Team | Kein Planungswert der Plattform | Business Impact Analyse des jeweiligen IT-Service |

Summe der Glieder von IT-CT: bis zu vier Stunden für die Wiederherstellung einer Aufnahmekonfiguration und bis zu sieben Stunden für die Wiederherstellung eines gelöschten Workspace. Diese Summe ist keine Wiederanlaufzeit eines Geschäftsprozesses, weil die übrigen Glieder der Kette nicht bei IT-CT liegen.

Abgleich: Der Vergleich der technisch stützbaren Leistung mit dem geforderten RTO und RPO des IT-Service findet beim Onboarding des IT-Service statt. Reicht die Leistung der Plattform für einen erwarteten Bedarf nicht, wird das als offener Punkt in Abschnitt 5.1 geführt und nicht in Abschnitt 2 zugesagt.

## 3. Betriebsmodell und Zuständigkeiten

Grundsatz: Ein Workload-Team soll keinen Workspace betreiben müssen, um Azure-Dienste nutzen zu können. Die Familie wird deshalb als zentral bereitgestellter und gehärteter Service angeboten. Die technische Betriebsverantwortung liegt bei IT-CT, die Verantwortung für die anwendungsspezifische Nutzung beim Workload-Team.

### 3.1 Zuständigkeitsmodell

| Aufgabe | IT-CT | Workload-Team | Microsoft |
| --- | --- | --- | --- |
| Bereitstellung des Workspace | führt | — | stellt bereit |
| Härtung des Workspace | führt | — | stellt bereit |
| Private Anbindung | führt | — | stellt bereit |
| Standardberechtigungen | führt | beantragt | stellt bereit |
| Pflichtprotokollierung | führt | wirkt mit | stellt bereit |
| Aufbewahrung | führt | wirkt mit | stellt bereit |
| Technische Standardalarme | führt | setzt um | stellt bereit |
| Instrumentierung der Anwendung | wirkt mit | führt | stellt bereit |
| Fachliche Auswertungen und Alarme | wirkt mit | führt | stellt bereit |
| Bearbeitung der zugeordneten Alarme | führt | setzt um | — |
| Aufnahmepfade für Fremdquellen | führt | wirkt mit | stellt bereit |
| Lebenszyklus des Workspace | führt | beantragt | stellt bereit |

Die Detektionsinhalte und die Vorfallsbearbeitung erscheinen in dieser Matrix nicht, weil sie nicht zu dieser Familie gehören. Die Arbeitsteilung mit SO-SEC ist in Familie 16 Security Services, Abschnitt 3 Zuständigkeiten und Beiträge geregelt.

### 3.2 Automatisierte Plattformleistung im Onboarding

Mit den Angaben Workload, Umgebungsstufe, Standort und Schutzbedarf stellt IT-CT ohne weiteres Zutun des Workload-Teams bereit: den Workspace nach MON-01 bis MON-08, die private Anbindung samt Namensauflösung nach MON-10 bis MON-17, die Diagnostic Settings der Pflichtklasse nach MON-26, die Standardberechtigungen nach MON-19, die Aufbewahrung nach MON-40, die Action Groups und technischen Standardalarme nach MON-53 und MON-56 sowie die Überwachung der Aufnahme nach MON-44. Nicht automatisiert bereitgestellt sind die tabellenbezogenen Rechte nach MON-21, das Abfrage-Audit nach MON-24 und der Metrikkatalog nach MON-33, weil ihnen eine Festlegung fehlt. Diese drei stehen als offener Punkt in Abschnitt 5.1.

### 3.3 Was die konsumierende Seite bereitstellt

| Kennung | Thema | Beitrag des Workload-Teams | Erwarteter Nachweis |
| --- | --- | --- | --- |
| MON-71 | Stammdaten | Eigentümer, Umgebungsstufe, Schutzbedarf der Protokollinhalte und zulässigen Standort benennen | Eintrag im Bestandsverzeichnis mit diesen vier Angaben |
| MON-72 | Dienstspezifischer Bedarf | Protokollkategorien benennen, die über die Pflichtklasse hinausgehen, mit Begründung | Freigegebene Bedarfsmeldung je Kategorie |
| MON-73 | Personenbezug | Angeben, welche Quellen personenbezogene oder fachliche Inhalte im Klartext liefern | Liste der betroffenen Quellen und Felder |
| MON-74 | Volumen | Erwartetes Tagesvolumen und Lastspitzen angeben | Mengenangabe im Onboarding-Datensatz |
| MON-75 | Aufbewahrung | Nachweis- und Löschfristen der eigenen Protokollinhalte benennen | Fristenangabe je Tabelle oder Quelle |
| MON-76 | Gefordertes RTO und RPO | Das geforderte RTO und RPO des IT-Service aus der Business Impact Analyse beibringen und gegen die technisch stützbaren Werte aus Abschnitt 2.3 stellen | Eintrag der beiden Werte am IT-Service im Bestandsverzeichnis |
| MON-77 | Instrumentierung | Anwendungen nach Abschnitt 1.7 instrumentieren, einschließlich Korrelationskennungen und Datenminimierung | Nachweis der Instrumentierung in der Abnahme der Anwendung |
| MON-78 | Auswertung | Lesende Gruppen beantragen, fachliche Abfragen und Dashboards versioniert bereitstellen | Versionierte Ablage der Abfragen und Dashboards |
| MON-79 | Fachliche Alarme | Fachliche Alert Rules, Schwellen, Empfängergruppen und Reaktionsverfahren festlegen | Alarmdefinition mit Empfängergruppe und Reaktionsweg je Regel |
| MON-80 | Betrieb | Erreichbarkeit für die zugeordneten Alarme sicherstellen und Handlungsanweisungen pflegen | Benannte Erreichbarkeit und gepflegte Handlungsanweisung je Regelgruppe |

Gilt auch für die Plattformfunktion: Die Plattform-Workspaces von IT-CT unterliegen denselben Sollwerten wie der Workspace eines Workloads. IT-CT gewährt sich keine abweichenden Leserechte und keine abweichende Aufbewahrung. Betreibt IT-CT selbst eine Anwendung auf der Plattform, erbringt sie die Beiträge aus MON-71 bis MON-80 ebenso.

Nicht im Service enthalten: Detektionsinhalte und Vorfallsbearbeitung, eine Zusage über die Vollständigkeit der aufgenommenen Daten, die Sicherung von Protokolldaten über einen Recovery Services Vault von Azure Backup, eine Long-term Retention ohne Anforderung, ein unveränderlicher Export, eine automatische regionsübergreifende Wiederaufnahme, benutzerdefinierte Metriken und Gastmetriken, Managed Prometheus, Browser-Telemetrie, clusterinterne Observability-Stacks und die fachliche Bewertung von Protokollinhalten.

## 4. Weitere Serviceinformationen

### 4.1 Hersteller, Zertifizierungen und Datenverarbeitung

| Bereich | Beschreibung |
| --- | --- |
| Hersteller und Dienstmodell | Der Monitoring-Dienst wird von Microsoft betrieben und ist in Azure integriert. Azure Monitor Logs, Anwendungsobservability, Visualisierung und der private AMPLS sind Bestandteile dieses Dienstes |
| Zertifizierungen und Drittparteien | Maßgeblich ist der Geltungsbereich des jeweiligen Herstellernachweises. Hersteller-, Unterauftragnehmer- und Austrittsaspekte werden über die zentralen Verfahren der Bank bewertet |
| Datenstandort | Ein Workspace speichert die Daten in seiner eigenen Region, unabhängig vom Standort der sendenden Ressource. Ein Workspace außerhalb Deutschlands verlagert damit die Protokolldaten aller an ihn angebundenen Ressourcen |
| Datenarten | Ressourcen- und Aktivitätsprotokolle, Auditeinträge, Betriebssystemereignisse, Containerausgaben, Metriken, Anwendungstelemetrie, Abfragetexte und gespeicherte Auswertungen |
| Personenbezug | Benutzerkennungen, Netzadressen, Gerätenamen, aufrufende Identitäten, Abfrage- und Befehlstexte sowie Anwendungsausgaben. Der Dienst speichert diese Werte im Klartext |
| Austritt und Übertragbarkeit | Protokolldaten sind über einen Export in offene Formate überführbar. Abfragen, Alert Rules, Auswertungen und Aufnahmeregeln sind an den Dienst gebunden und erfordern einen eigenen Migrationspfad. Ein herstellerunabhängiger Instrumentierungsstandard verringert die Bindung auf Anwendungsseite |

### 4.2 Kosten und Kapazität

| Kostentreiber | Bedeutung |
| --- | --- |
| Aufnahmevolumen | Der bestimmende Faktor. Containerausgaben, Netzwerkflussdaten und ausführliche Befehlsprotokollierung verändern das Volumen um Größenordnungen |
| Aufbewahrung | Im Aufnahmepreis ist eine Grundaufbewahrung enthalten, bei aktivierter Sicherheitsüberwachung und für die Anwendungsobservability eine längere. Jeder weitere Tag und die Long-term Retention werden getrennt berechnet |
| Table Plan | Ein Basic Plan senkt die Aufnahmekosten und beschränkt Abfrage und Alarmierung. Die Entscheidung ist fachlich und nicht nur kaufmännisch |
| Wiederverfügbarmachung | Das Zurückholen von Daten aus der Long-term Retention für eine Auswertung verursacht eigene Kosten und Vorlaufzeit |
| Alarmierung und Abfragen | Abfragebasierte Alert Rules und Metric Alerts werden je Regel berechnet |
| Export und Archiv | Soweit eingerichtet, entstehen Kosten für den laufenden Export, die Speicherkapazität des Zielkontos und dessen Redundanz |
| Visualisierung | Die zentrale Visualisierung wird je Instanz berechnet, was für eine einzige Instanz spricht |
| Private Endpoints | Private Endpoints des AMPLS und der Data Collection Endpoints werden je Endpunkt berechnet |
| Capacity Reservation | Eine Reservierung senkt den Einzelpreis und bindet eine Mindestmenge. Sie trägt nur bei stabil hohem Volumen |

## 5. Noch offene Produktfestlegungen

Vorbemerkung: Dieser Abschnitt hat zwei Teile. Zuerst stehen die Entscheidungen, ohne die der Brief IT-CT auf nicht abgestimmte Leistungen verpflichtet. Danach folgt der Abgleich mit dem Bestand.

Zwei Befunde sind für die Freigabe maßgeblich. Drei Sollwerte dieses Briefs sind auf keinem der 47 Workspaces erfüllt, nämlich die abgeschaltete Aufnahme aus öffentlichen Netzen, die abgeschaltete lokale Authentifizierung und das Zugriffsmodell über Rechte am Workspace. Und von den neun Dienstalarmen aus Abschnitt 1.8 ist einer umgesetzt. Der Brief beschreibt damit in Teilen einen Zielzustand, zu dem noch kein Umsetzungsweg gehört. Vor der Freigabe ist zu entscheiden, ob er als Zielbild veröffentlicht wird oder erst nach der Härtung des Bestands.

### 5.1 Zu entscheidende Festlegungen

| Entscheidung | Verbleibende Festlegung | Zuständig |
| --- | --- | --- |
| Betriebsmodell | Das Zuständigkeitsmodell aus Abschnitt 3.1 entscheiden. Daran hängt, ob IT-CT die Workspaces der Workloads als Service betreibt oder ob die Workload-Teams sie selbst verantworten. Die übrigen Abschnitte dieses Briefs sind auf das Service-Modell hin formuliert | IT-CT |
| Zugriffsmodell | Entscheiden, ob der Zugriff allein über Rechte am Workspace läuft oder ob Ressourcenrechte für die eigenen Protokolle genügen. Private Only ist Voraussetzung dafür, dass die tabellenbezogene Rechtevergabe nach MON-21 überhaupt wirkt. MON-18 und MON-21 sind deshalb nur zusammen tragfähig | IT-CT |
| Zuschnitt der Workspaces | Entscheiden, ob MON-01 einen Workspace je Workload und Umgebungsstufe meint oder einen je Komponente und Umgebungsstufe. Eine Konsolidierung schneidet die Datenhistorie, weil Daten nicht zwischen Workspaces umziehen. Daran hängen die Berechtigungsgrenzen, die Zahl der privaten Zuordnungen und der Aufwand der Alarmierung | IT-CT |
| Nachweispflicht, Long-term Retention und Export | Klären, ob für Protokolldaten eine Nachweispflicht gegenüber Dritten besteht und für welche Tabellen. Daran hängen die Gesamtdauer aus MON-41, die nur auf Anforderung greift, und ein unveränderlicher Export samt Zielkonto, Unveränderlichkeitsfrist und Entsperrberechtigung. Ohne diese Entscheidung gibt es keine Rückfallebene für gelöschte Protokolldaten | IT-CT |
| Löschfristen und Löschverfahren | Die Fristen für die Löschung von Protokolldaten und das Verfahren für personenbezogene Inhalte festlegen. Eine Verkürzung unterhalb einer Nachweispflicht ist auszuschließen | IT-CT |
| Protokollklassen | Die Pflichtklasse je Ressourcentyp inhaltlich festlegen und entscheiden, für welche Ressourcentypen die Category Group nach MON-27 zulässig bleibt. Dazu das Verfahren festlegen, mit dem eine herstellerseitige Erweiterung der Gruppe erkannt und bewertet wird, bevor sie Volumen und Inhalt verändert | IT-CT |
| Metrikkatalog | Festlegen, welche Metriken über Azure Monitor Metrics hinaus in den Workspace geschrieben werden, siehe MON-33. Grundlage kann die Auswertung der bestehenden Alert Rules sein, denn eine Metrik, auf die alarmiert wird, ist faktisch eine benötigte Metrik | IT-CT |
| Berechtigungskonzept für Protokolldaten | Ein Konzept erstellen, das die effektiven Leserechte einschließlich Vererbung bewertet, die tabellenbezogen zu schützenden Tabellen nach MON-21 benennt und die Aktivierung sowie Auswertung des Abfrage-Audits nach MON-24 regelt | IT-CT |
| Löschberechtigung | Die Rolle für die Löschung von Protokolldaten nach MON-23 benennen, befristen und das Genehmigungsverfahren samt Genehmiger festlegen | IT-CT |
| Ausbaustufe des zentralen Bausteins | Entscheiden, welche Varianten der zentrale Baustein für Workspaces anbieten soll, und die Sollwerte dieses Briefs dort erzwingen. Betroffen sind MON-13, MON-18, MON-40 und die lokale Authentifizierung | IT-CT |
| Anwendungsobservability | Den Instrumentierungsstandard aus MON-49 verbindlich bestätigen und darauf aufbauend die Abtastregeln festlegen. Entscheiden, ob Browser-Telemetrie angeboten wird, denn der dafür nötige Baustein kann sich nicht über eine verwaltete Identität ausweisen und erfordert eine Abweichung von MON-48 | IT-CT |
| Zentrale Visualisierung | Die zentrale Bereitstellung nach MON-52 bestätigen | IT-CT |
| Managed Prometheus | Entscheiden, ob eine Prometheus-Ablage eingeführt wird, einschließlich privater Anbindung, Standort, Aufbewahrung und Zusammenspiel mit der zentralen Visualisierung. Pilotbetrieb und Produktfreigabe sind zu unterscheiden | IT-CT |
| Anker der Empfängerklassen | Die vier Empfängerklassen aus Abschnitt 1.8 haben in den Vorgaben der Bank keinen Anker. Festlegen, welche Stufung bankweit gilt, und die Klassen dieses Briefs darauf abbilden | IT-CT |
| Zustellwege und Bereitschaft | Die Zustellwege für die Klassen Sofortreaktion und Bereitschaft festlegen und einrichten. Ein Bereitschaftsweg mit Quittierung und eine Anbindung an ein Ticketsystem bestehen technisch nicht. Daran hängt die Festlegung der Bereitschaftszeiten nach MON-60 | IT-CT |
| Alarmbearbeitung | Das Verfahren für die Bearbeitung ausgelöster Alarme festlegen, einschließlich Zuordnung, Quittierung, Abschluss und Frist je Empfängerklasse. Ohne dieses Verfahren sind MON-58 und MON-59 nicht erfüllbar und die Betriebsübernahme nicht belegbar | IT-CT |
| Zwei Alarmwelten | Entscheiden, ob die Alarmierung der Kubernetes-Teams in den zentralen Bereitstellungsweg nach MON-56 überführt wird | IT-CT |
| Neukalibrierung der lautesten Regeln | Die Schwellenwerte der Regeln mit dem größten Alarmvolumen überarbeiten, bevor die Bearbeitungspflicht aus MON-58 gilt | IT-CT |
| Steuerungskennzahlen | Die Kennzahlen für die Steuerung des Service festlegen, mit Definition, Quelle, Startwert und Zielwert. Sie betreffen die Abdeckung der Protokollierung, die Bearbeitung und das Rauschen der Alarmierung, den Härtungsgrad des Bestands, den Übernahmegrad der Betriebsverantwortung und die Kosten je aufgenommenem Volumen | IT-CT |
| Alarmkatalog der übrigen Dienste | Den Katalog der dienstspezifischen Alarme je Ressourcentyp im jeweiligen Steckbrief ergänzen, nach dem Format aus Abschnitt 1.8 | IT-CT |
| Kubernetes-Filtersatz | Den verbindlichen Filtersatz nach MON-64 festlegen, einschließlich der ausgeschlossenen Namensräume, und entscheiden, ob die vollständige Auditkategorie produktiv aktiviert wird | IT-CT |
| Abdeckungsmessung | Das Verfahren festlegen, mit dem die tatsächliche Abdeckung der Diagnostic Settings, der Agentenzuordnungen, der Regionsbindung und der privaten Zuordnungen gemessen und berichtet wird. Die Zuweisung einer Richtlinie allein ist kein Nachweis | IT-CT |
| Abdeckung außerhalb der erhobenen Familien | Die Abdeckung der Diagnostic Settings ist für Networking, Compute, Datenbanken und die übrigen Dienste nicht belegt. Die Erhebung dieser Familien um diesen Prüfpunkt erweitern | IT-CT |
| Abgrenzung zur Detektion | Die Arbeitsteilung mit SO-SEC verbindlich ausformen, insbesondere welche Quellen eines Workloads als Detektionsquelle angebunden werden und wer die Aufbewahrung der Detektionstabellen festlegt. Das Ergebnis gehört nach Familie 16 Security Services, Abschnitt 3 Zuständigkeiten und Beiträge | IT-CT |
| Durchsetzungsort je Sollwert | Für jeden Sollwert festlegen, ob er über ein Repository, über eine Leitplanke, über ein Verfahren oder derzeit nicht durchgesetzt wird, siehe Anhang | IT-CT |
| Klassifizierungsschema | Die Klassifizierung aus MON-07 an die Schutzbedarfsfeststellung anbinden und festlegen, welches Schema gilt. Die Klassifizierung ist als Steuerungsgröße derzeit nicht nutzbar | IT-CT |

### 5.2 Abgleich mit dem Bestand

Stichtag 07.12.2026. Grundlage sind sechs Abfragen über den Azure Resource Graph über alle Workspaces, alle geplanten Scheduled Query Rules, alle Metric Alerts, alle Data Collection Rules, alle Action Groups und alle Application Insights-Komponenten. Erfasst sind 47 Workspaces in 23 Abonnements, 102 Scheduled Query Rules, 65 Metric Alerts, 27 Data Collection Rules, 68 Action Groups und 18 Application Insights-Komponenten. Jede Abfrage ist vollständig, die Zahl der gelieferten Datensätze entspricht der Gesamtzahl und es verbleibt keine Fortsetzungsmarke. Zwei Einzelfälle sind gegen die Rohantwort des Dienstes geprüft, nämlich ein Workspace und eine Action Group.

#### Workspaces und Aufnahme

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| Public Network Access für die Aufnahme, MON-13 | Auf allen 47 Workspaces zugelassen | Abschaltung planen, je Workspace nach vorheriger Prüfung der clientbasierten Aufnahmepfade |
| Public Network Access für die Abfrage, MON-14 | Auf allen 47 Workspaces zugelassen. Der Bestand entspricht damit dem Sollwert | Keine Maßnahme |
| Private Anbindung, MON-10 | Kein Workspace ist über Public Network Access auf den privaten Pfad beschränkt. Weitere Netzwerkregeln kennt ein Workspace nicht, die Beschränkung läuft allein über diese Eigenschaft und die Zuordnung zum AMPLS | Die Zuordnung je Workspace zum AMPLS erheben, weil die Existenz des Bereichs allein nichts belegt |
| Zugriffsmodell, MON-18 | Nicht belegt, zu prüfen. Das Zugriffsmodell je Workspace ist über den Resource Graph nicht erhoben | Je Workspace auslesen und nach der Entscheidung zum Zugriffsmodell umstellen |
| Interactive Retention, MON-40 | 33 Workspaces halten 30 Tage, 5 halten 90 Tage, einer 50 Tage, 3 halten 360 Tage und 5 halten 365 Tage. Nur 5 von 47 erfüllen den Sollwert | Auf 90 Tage vereinheitlichen und jede Abweichung nach oben einer Nachweispflicht zuordnen oder zurücknehmen |
| Aufbewahrung über ein Jahr | Die drei produktiven Workspaces eines Workloads halten 360 Tage, die zugehörigen Test-Workspaces 365 Tage. Die Produktion wird damit kürzer aufbewahrt als der Test | Die Werte angleichen und begründen |
| Daily Cap, MON-43 | Der Daily Cap steht bei allen 47 Workspaces auf unbegrenzt. Der Bestand entspricht dem Sollwert. Der Wert ist gegen die Rohantwort des Dienstes geprüft | Keine Maßnahme |
| Zuschnitt und Zersplitterung, MON-01 | 47 Workspaces in 23 Abonnements, ohne führenden Workspace. 13 Abonnements halten einen, 3 halten zwei, 3 halten drei, 2 halten vier, eines fünf und eines sechs. Ein einzelner Workload hält mindestens neun Workspaces über drei Umgebungsstufen und mehrere Plattformbestandteile | Den Zuschnitt entscheiden, siehe Abschnitt 5.1 |
| Benennung, MON-04 | Nicht belegt, zu prüfen. Die Erhebung führt die Namen, aber keinen Abgleich gegen das Namensschema | Den Abgleich gegen das Schema nachziehen |
| Standort, MON-06 | 26 Workspaces liegen in Germany West Central, 19 in Sweden Central, je einer in North Europe und West Europe. Alle 47 liegen in Europa und erfüllen damit den Sollwert | Für die beiden Workspaces außerhalb der betriebenen Regionen prüfen, ob dort ein Data Collection Endpoint und die private Anbindung bestehen. Eine Verlagerung ist im Betrieb nicht möglich, eine Korrektur wäre ein neuer Workspace |
| Pricing Tier | 46 Workspaces laufen volumenbasiert, einer auf einer Capacity Reservation, nämlich der zentrale Workspace der Sicherheitsüberwachung in der Produktion | Die Reservierung gegen das tatsächliche Volumen prüfen |
| Ingestionsvolumen | Nicht belegt, zu prüfen. Der Resource Graph führt nur die gesetzte Grenze und nicht den tatsächlichen Verbrauch, der auf der Datenebene liegt | Das Volumen je Workspace über die Datenebene erheben, als Grundlage für die Steuerungskennzahlen |
| Tabellenbezogene Aufbewahrung, MON-41 | Nicht belegt, zu prüfen. Eine von der Standardaufbewahrung abweichende Frist je Tabelle liegt in einer eigenen Einstellung und ist über den Resource Graph nicht erreichbar | Je Workspace mit Nachweispflicht einzeln auslesen |

#### Datenaufnahme und Protokollierung

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| Data Collection Rules, MON-34 | 27 Regeln, alle mit Ziel in Azure Monitor Logs. Keine Regel trägt eine andere Zielart. 26 tragen genau ein Ziel, eine trägt zwei | Keine Maßnahme am Bestand selbst |
| Konzentration der Datensammlung | Die 27 Regeln verteilen sich auf nur 7 der 47 Workspaces. Die beiden Workspaces der Sicherheitsüberwachung nehmen zusammen 14 der 28 Zielbindungen auf | Prüfen, ob die 40 Workspaces ohne Data Collection Rule Betriebssystemdaten überhaupt erhalten sollen, und MON-34 gegen das Ergebnis stellen |
| Abdeckung der Diagnostic Settings, MON-26 | Teilweise belegt. Von 126 Storage Accounts trägt keines ein Diagnostic Setting. Von 11 AKS-Clustern tragen alle 11 eines. Von 13 Container Registries tragen alle 13 eines. Von 106 Key Vaults tragen alle 106 eines, davon 100 mit Ziel in Azure Monitor Logs, 3 nur mit Ziel Storage Account und 3 ohne aktivierte Kategorie | Die Storage Accounts anbinden. Die sechs Key Vaults ohne wirksame Protokollierung korrigieren |
| Abdeckung außerhalb der vier erhobenen Familien | Nicht belegt, zu prüfen. Für Networking, Compute, Datenbanken und die übrigen Dienste ist die Abdeckung nicht erhoben | Den Prüfpunkt in die Erhebung dieser Familien aufnehmen, siehe Abschnitt 5.1 |
| Data Collection Endpoints, MON-16 | Nicht belegt, zu prüfen. Die Erhebung erfasst die Regeln, aber nicht die Endpunkte und nicht deren Zuordnung zum AMPLS | Endpunkte und Zuordnungen erheben und gegen die Regionsbindung prüfen |
| Regionsbindung, MON-16 | Nicht belegt, zu prüfen. Der Abgleich von Regel, Endpunkt und Ziel-Workspace ist nicht erhoben | Die Zuordnungen auslesen und gegen die Regionsbindung prüfen, weil eine Abweichung zu stillem Ausfall führt |
| Aktivitätsprotokolle, MON-25 | Nicht belegt, zu prüfen. Die Anbindung der Abonnements an den Plattform-Workspace ist nicht Gegenstand dieser Erhebung | Die Anbindung je Abonnement erheben |

#### Anwendungsobservability

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| Komponententyp, MON-47 | Alle 18 Ressourcen sind workspace-basiert und tragen einen zugeordneten Workspace. Der Bestand entspricht dem Sollwert | Keine Maßnahme |
| Zuordnung der Workspaces | Jede der 18 Ressourcen ist mit einem eigenen, anderen Workspace verbunden. Keine zwei teilen sich einen Workspace | Gegen den Zuschnitt aus Abschnitt 5.1 stellen, weil dieses Muster die Zersplitterung verstärkt |
| Aufbewahrung | Alle 18 Ressourcen halten 90 Tage und erfüllen damit MON-40 | Keine Maßnahme |
| Public Network Access, MON-13 und MON-14 | Bei allen 18 Ressourcen sind Erfassung und Abfrage aus öffentlichen Netzen zugelassen. Die Abfrage entspricht damit dem Sollwert, die Erfassung nicht | Die öffentliche Erfassung zusammen mit den Workspaces abschalten |
| Lokale Authentifizierung, MON-48 | Nicht belegt, zu prüfen. Die Eigenschaft ist über den Resource Graph in dieser Erhebung nicht erfasst | Je Ressource auslesen |

#### Alarmierung

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| Regelbestand | 102 Scheduled Query Rules und 65 Metric Alerts, alle eingeschaltet. Keine Regel ist abgeschaltet | Keine Maßnahme am Bestand selbst |
| Dienstalarme des Monitorings | Von den neun Dienstalarmen aus Abschnitt 1.8 ist einer umgesetzt, nämlich die Agentenabdeckung. Keine Regel überwacht einen Aufnahmeausfall oder das Volumen eines Workspace | Die acht fehlenden Dienstalarme einrichten. Der schwerwiegendste Fehlerfall dieser Familie hat heute keinen Alarm |
| Verteilung der Ziele | 78 der 102 Scheduled Query Rules hängen an AKS-Clustern, 14 an Workspaces und 10 an einem Abonnement ohne einzelne Zielressource. Die 65 Metric Alerts verteilen sich auf zehn Ressourcentypen, am stärksten auf Virtual Networks, Key Vaults, Application Gateways und Storage Accounts | Die dienstspezifischen Alarme der übrigen Ressourcentypen in den jeweiligen Steckbriefen ergänzen |
| Alarm ohne hinterlegte Action Group, MON-53 | Kommt nicht vor. Jede der 102 Scheduled Query Rules trägt genau eine Action Group, jeder der 65 Metric Alerts mindestens einen Eintrag | Keine Maßnahme |
| Action Groups ohne Empfänger, MON-53 | 3 der 68 Action Groups tragen in keinem der elf Empfängerfelder einen Eintrag, alle drei sind eingeschaltet. Geprüft über die vollständigen Ressourcenpfade, weil unter 68 Gruppen nur 46 eindeutige Namen bestehen. Ein Einzelfall ist gegen die Rohantwort des Dienstes geprüft | Die drei Gruppen mit einem Empfänger versehen oder entfernen |
| Alarm, der auslöst und niemanden erreicht | Zwei der drei leeren Action Groups sind an einen Alarm gebunden, nämlich die Scheduled Query Rule zur Sentinel-Betriebsüberwachung in der Entwicklungsumgebung und der Metric Alert auf unzustellbare Ereignisse einer Zertifikatsautomatisierung im Test | Diese beiden Alarme vorrangig mit einem Empfänger versehen, weil sie heute ohne Wirkung auslösen |
| Nicht gebundene Action Groups | 19 der 68 Action Groups sind an keinen der erfassten Alarme gebunden. Eine Bindung an Alarme des Aktivitätsprotokolls oder des Dienstzustands ist nicht Gegenstand dieser Erhebung | Die 19 Gruppen auf eine Bindung außerhalb des erfassten Bestands prüfen und ungenutzte entfernen |
| Zustellwege, MON-57 | Von 170 Empfängereinträgen über 65 Action Groups sind 148 ein direkt hinterlegtes Postfach und 22 ein Postfach über Rollenmitglieder. Kurznachricht, Sprachanruf, Webhook, mobile Benachrichtigung, Ticketanbindung, Automatisierung und Ereignisstrom sind nirgends konfiguriert | Zustellwege für die Klassen Sofortreaktion und Bereitschaft einrichten. Ein Bereitschaftsweg mit Quittierung besteht technisch nicht |
| Bearbeitung, MON-58 und MON-59 | Nicht belegt, zu prüfen. Ausgelöste Alarme und ihr Bearbeitungsstand sind über den Resource Graph nicht einsehbar | Den Bearbeitungsstand über die Datenebene erheben, zusammen mit der Festlegung des Verfahrens |
| Rauschen | Nicht belegt, zu prüfen. Das Alarmvolumen je Regel ist über den Resource Graph nicht einsehbar | Das Volumen je Regel über die Datenebene erheben, als Grundlage für die Neukalibrierung |
| Wirksamkeit der Regeln | Nicht belegt, zu prüfen. Ob eine Regel im Zeitraum ausgelöst hat, ist der Wirksamkeitsnachweis und nicht der erhobene Zustand | Über die Datenebene erheben |
| Abonnementweite Regeln | Nicht belegt, zu prüfen. Ob die 10 abonnementweiten Scheduled Query Rules und die 13 abonnementweiten Metric Alerts jede künftig entstehende Ressource des Zieltyps automatisch erfassen, ist eine Produkteigenschaft | Beim Hersteller bestätigen, weil davon abhängt, ob neue Ressourcen ohne Zutun alarmiert sind |
| Berechtigungen auf Workspaces und Action Groups | Nicht belegt in dieser Familie. Wer eine Abfrage ausführen oder eine Action Group ändern darf, gehört zu Familie 15 Identity & Access Services, Abschnitt 5 Noch offene Produktfestlegungen | Dort erheben und das Ergebnis gegen MON-18 bis MON-20 stellen |

Einordnung: Zwei Befundgruppen wiegen am schwersten. Erstens treffen auf alle 47 Workspaces gleichzeitig vier nicht erfüllte Härtungssollwerte zu, was auf den zentralen Baustein und nicht auf Einzelfälle zeigt. Die Behebung liegt deshalb an einer Stelle. Zweitens besteht für den schwerwiegendsten Fehlerfall dieser Familie, den stillen Aufnahmeausfall, heute kein Alarm, und zwei vorhandene Alarme lösen in einen leeren Empfänger aus. Beide Befunde betreffen die Wirksamkeit und nicht die Vollständigkeit der Konfiguration.

## 6. Verfahrensbezogene Vorgaben

| Thema | Vorgabe |
| --- | --- |
| Abweichung von der Topologie | Ein zusätzlicher Workspace über den Regelfall hinaus wird mit IT-CT abgestimmt und begründet festgehalten |
| Anlass privilegierter Zugriffe | Jede Rollenaktivierung für lesenden Zugriff auf Protokolle eines Workloads und jede Löschung von Protokolldaten erhält einen festgehaltenen Anlass und einen benannten Genehmiger |
| Wiederkehrende Rechtebewertung | Die effektiven Leserechte auf Protokolldaten einschließlich Vererbung werden in festem Turnus bewertet und nicht nur bei der Einrichtung |
| Kalibrierung der Schwellenwerte | Alarmschwellen werden anhand einer Ausgangsmessung kalibriert. Wartungs- und Lastläufe erzeugen ebenfalls Ausschläge und sind dabei zu berücksichtigen |
| Gespeicherte Abfragen | Eine gespeicherte Abfrage trägt einen Verantwortlichen und wird versioniert gepflegt |
| Zeitquellen | Die verwendeten Zeitquellen sind festgehalten. Für Systeme mit eigenem Zeitstempel gilt die bankweit vorgegebene Zeitquelle, deren Verfügbarkeit und Plausibilität überwacht wird |
| Unabhängigkeit der Überwachung | Die auswertende Stelle ist von der überwachten Stelle organisatorisch unabhängig. Das steht in Spannung dazu, dass IT-CT den Service betreibt und zugleich die Lösch- und Entsperrrechte hält, und ist bei der Festlegung der Löschberechtigung zu berücksichtigen |
| Informationspflicht | Die Information der von der Protokollierung betroffenen Personen erfolgt über die zentralen Verfahren und ist nicht Bestandteil der technischen Bereitstellung |
| Vollständigkeitsnachweis | Der Nachweis, dass die geforderten Protokolle vollständig erhoben werden, wird aus der Abdeckungsmessung geführt und nicht aus der Zuweisung einer Richtlinie |
| Störungsbearbeitung | Eine Störung des Monitoring-Service wird über das zentrale Störungsverfahren erfasst und bearbeitet. Die Einordnung der Auswirkung richtet sich nach der bankweit geführten Stufung |
| Änderungen | Eine Änderung an Härtungssollwerten, Aufbewahrung oder Zugriffsmodell eines Workspace läuft über das zentrale Änderungsverfahren |
| Notfall | Der Ausfall der Beobachtbarkeit ist im Notfallkonzept des jeweiligen IT-Service als Abhängigkeit zu führen, weil ohne sie der Zustand der übrigen Dienste nicht feststellbar ist |

## Anhang: Technische Umsetzungsorte

Dieser Anhang ordnet die Sollwerte der Stelle zu, an der sie technisch umgesetzt werden. Er richtet sich an IT-CT und belegt keinen Ist-Stand.

| Repository | Aufgabe im Zielmodell |
| --- | --- |
| `lz-workloads` | Auslösen der Monitoring-Bereitstellung im Workload-Onboarding, einschließlich Zuordnung von Umgebungsstufe, Standort und Schutzbedarf |
| `terraform-log-analytics-workspace` | Gehärtete Konfiguration des Workspace mit Benennung, Aufbewahrung, lokaler Authentifizierung und Public Network Access |
| `lz-caf-core` | Richtlinien für die Protokollierung, Berechtigungen und Governance |
| `lz-caf-connectivity` | Privater AMPLS, private Endpunkte und private Namenszonen |
| `lz-caf-management` | Zentraler Workspace der Managementzone und Anbindung der Aktivitätsprotokolle |
| `lz-alerting` | Plattformweite Standardalarmierung und Action Groups |
| `terraform-azurerm-alerts`, `terraform-azurerm-action-group` | Wiederverwendbare Bausteine für Alarmierung und Empfänger |
| `lz-workbooks` | Zentrale Auswertungen der Plattform |

Das Repository der Sicherheitsüberwachung ist noch zu benennen. Es liegt nicht im abgeglichenen Bestand der Plattform-Repositories.

Für jeden Sollwert dieses Briefs, der nicht in einem dieser Repositories durchgesetzt wird, ist festzulegen, ob er über eine zentrale Leitplanke, über ein Verfahren oder derzeit überhaupt nicht durchgesetzt wird. Ein Sollwert ohne benannten Durchsetzungsort ist eine Absicht und keine Kontrolle.

Repository-Stand: 01.12.2026.

## Nach dem Einfügen in Confluence zu setzende Makros

| Nr. | Makro-Typ | Platzierung, Überschrift im Dokument | Parameter oder Text | Quelle im Markdown |
| --- | --- | --- | --- | --- |
| 1 | Inhaltsverzeichnis | vor 1. Sollkatalog – Zielkonfiguration | Mindeststufe 2, Höchststufe 2, kein Gliederungsformat | — |
