# Azure Blob Storage – Steckbrief

DZ HYP | Servicebeschreibung und technischer Konfigurationsstandard

Version 0.1 – Entwurf | Stand: 11.12.2026

| Merkmal | Beschreibung |
| --- | --- |
| Dienst | Azure Blob Storage |
| Zweck | Speicherung unstrukturierter Daten, beispielsweise Dokumente, Dateien und Anwendungsergebnisse |
| Standardprofil | Block Blobs in einem Standard-Storage-Account vom Typ StorageV2, ohne hierarchischen Namensraum, Zugriff über die Blob-API und HTTPS |
| Technischer Umfang | Storage Account, Blob-Dienst, Container und Block Blobs einschließlich privater Anbindung, Berechtigungen, Verschlüsselung, Protokollierung und Datensicherung |
| Nicht enthalten | Azure Files, Azure Data Lake Storage Gen2, Queue Storage, Table Storage, Page Blobs, Append Blobs, SFTP, NFS und Archivierung mit unveränderlicher Aufbewahrung |
| Bereitstellung | Zentral über den versionierten Terraform-Bereitstellungsweg. Nutzung durch Workloads oder als Bestandteil der zentralen Plattform |
| Standorte | Germany West Central als Regelstandort. West Europe und Sweden Central nur bei zugelassenem Datenstandort einschließlich der jeweiligen Replikationsregion |
| Angestrebter Schutzbedarf | Vertraulichkeit T2, Integrität I2, Authentizität A2 und Verfügbarkeit V2, jeweils hoch. Datenschutzklasse D1 gemäß bankinterner Klassifizierung |
| Dokumentstatus | Entwurf. Die Sollwerte sind zur Abstimmung formuliert. Noch unentschiedene Parameter sind ausdrücklich gekennzeichnet |

Azure Blob Storage stellt einen zentral bereitgestellten Objektspeicher für Anwendungen und Plattformfunktionen bereit. Der Zugriff erfolgt über private Netzwerkverbindungen und Microsoft-Entra-Identitäten. Container begrenzen den Berechtigungsumfang innerhalb eines Kontos. Versionierung und Soft Delete ermöglichen die Wiederherstellung veränderter oder gelöschter Daten innerhalb des Kontos. Für sicherungspflichtige Daten kommt eine unabhängige Sicherung hinzu.

Dieser Steckbrief beschreibt den Zielzustand und bestätigt keinen bereits erreichten Implementierungsstand. Das Zuständigkeitsmodell zwischen IT-CT und SO-SEC bleibt offen. Abschnitt 3 unterscheidet technische Plattformleistungen und Beiträge des Workload-Teams, ohne dieses Organisationsmodell vorwegzunehmen.

## 1. Sollkatalog

Die Vorgaben gelten nach Freigabe des Steckbriefs. Eine bedingte Vorgabe gilt, sobald ihre genannte Voraussetzung erfüllt ist. Benötigte Parameter müssen vor der betreffenden Nutzung einen dokumentierten Wert erhalten. Ein offener Wert gilt nicht als erfüllte Vorgabe.

Gemeinsame Anforderungen aus Netzwerk, IAM, Monitoring, Security und Backup sind hier soweit wiederholt, wie sie für die Nutzung von Blob Storage erforderlich sind. Die Verweise in Abschnitt 4 ergänzen gemeinsame Verfahren.

### 1.1 Bereitstellung, Konto und Standort

| ID | Einstellung | Sollwert |
| --- | --- | --- |
| BLOB-001 | Kontoart und Blob-Typ | `kind=StorageV2`, Leistungsstufe Standard. Dieses Profil unterstützt ausschließlich Block Blobs. |
| BLOB-002 | Bereitstellung und Trennung | Konto und Konfiguration werden über Terraform mit dokumentierter Änderung und Vier-Augen-Prüfung bereitgestellt. Je Workload und Umgebungsstufe besteht ein getrenntes Konto mit Zuordnung zu Workload, Umgebung, Datenverantwortung und Kostenstelle. |
| BLOB-003 | Standort | Standardregion `germanywestcentral`. Eine Nutzung von `westeurope` oder `swedencentral` setzt eine bestätigte Standortentscheidung für Primär- und Replikationsdaten voraus. |
| BLOB-004 | Redundanz | Standard ist georedundante Speicherung. Die verbindliche Auswahl zwischen `Standard_GRS` und `Standard_GZRS` wird im Verfügbarkeitsprofil festgelegt. Diese Zuordnung ist noch offen. LRS ist nur als begründete und befristete Ausnahme für nicht notfallrelevante Daten zulässig. |
| BLOB-005 | Ausgeschlossene Funktionen | `isHnsEnabled=false`, `isSftpEnabled=false`, `isNfsV3Enabled=false` und `isLocalUserEnabled=false`. Eine Erweiterung auf andere Speicherdienste im selben Konto benötigt einen eigenen freigegebenen Konfigurationsumfang. |
| BLOB-006 | Zugriffsstufe | `accessTier=Hot` als Ausgangskonfiguration. Abweichende Stufen auf Konto- oder Blob-Ebene werden erst nach Prüfung von Zugriffskosten, Mindestaufbewahrung und Wiederherstellung freigegeben. Archive ist nicht Bestandteil dieses Profils. |

### 1.2 Netzwerk und Transport

| ID | Einstellung | Sollwert |
| --- | --- | --- |
| BLOB-007 | Öffentlicher Netzwerkzugriff | `publicNetworkAccess=Disabled`. |
| BLOB-008 | Storage-Firewall | `networkAcls.defaultAction=Deny`. Zusätzliche Ausnahmen für Microsoft-Dienste werden nur für einen nachgewiesenen Bedarf eingerichtet, beispielsweise für die konkrete Sicherungs- oder Sicherheitsfunktion. |
| BLOB-009 | Anonymer Datenzugriff | `allowBlobPublicAccess=false`. Container erhalten keine öffentliche Leseberechtigung. |
| BLOB-010 | Private Anbindung und DNS | Private Endpoint für die Teilressource `blob`. Die Zone `privatelink.blob.core.windows.net` ist in die zentrale DNS-Auflösung eingebunden. Clients verwenden den regulären Blob-Dienstnamen, der auf den privaten Endpunkt aufgelöst wird. |
| BLOB-011 | Transportverschlüsselung | `supportsHttpsTrafficOnly=true` und `minimumTlsVersion=TLS1_2`. Clients verwenden HTTPS. |
| BLOB-012 | Serverseitige Kopiervorgänge | `allowedCopyScope` wird zusammen mit dem Wiederherstellungsverfahren festgelegt. Bei Point-in-Time Restore darf keine Einschränkung auf `AAD` oder `PrivateLink` gesetzt sein, da diese Kombination nicht unterstützt wird. Ohne PITR ist der verbindliche Kopierumfang noch festzulegen. [M2] |
| BLOB-013 | Mandantenübergreifende Objektreplikation | `allowCrossTenantReplication=false` für die native Objektreplikation. Technisch erforderliche Abweichungen für einen Sicherungsdienst sind vorab separat zu bewerten und mit festgelegtem Ziel und Berechtigungsumfang nachzuweisen. |

Private Netzwerkverbindung und Datenberechtigung sind getrennte Voraussetzungen. Eine vorhandene Private-Endpoint-Verbindung erteilt keine Leserechte. Die Einschränkung serverseitiger Kopiervorgänge verhindert nicht, dass eine berechtigte Anwendung Daten liest und anschließend weitergibt.

### 1.3 Identitäten, Berechtigungen und Verschlüsselung

| ID | Geltung | Einstellung und Sollwert |
| --- | --- | --- |
| BLOB-014 | Alle Datenzugriffe | Authentisierung über Microsoft Entra ID. Anwendungen verwenden eine Managed Identity oder eine freigegebene föderierte technische Identität. |
| BLOB-015 | Alle Konten | `allowSharedKeyAccess=false`. Kontoschlüssel werden nicht an Workload-Teams ausgegeben und nicht in Anwendungen hinterlegt. |
| BLOB-016 | Alle Berechtigungen | Datenrechte werden auf die benötigten Container begrenzt. Für reinen Lesezugriff ist `Storage Blob Data Reader` vorgesehen. `Storage Blob Data Contributor` wird nur bei benötigtem Schreib- und Löschumfang verwendet. Abweichender Rechtebedarf erhält eine passende freigegebene Rolle. Verwaltungsrechte werden getrennt geprüft. |
| BLOB-017 | Privilegierte Zugriffe | Privilegierte menschliche Zugriffe werden zeitlich begrenzt aktiviert. Technische Identitäten erhalten die für den Laufzeitbetrieb erforderlichen Minimalrechte. Die Rechtevergabe einschließlich geerbter Berechtigungen wird regelmäßig überprüft. |
| BLOB-018 | Nutzung einer Shared Access Signature | Nur User Delegation SAS mit minimalem Objektumfang, minimalen Rechten und festem Ablauf. Die bankseitige Höchstlaufzeit ist noch festzulegen. Bis dahin gehört die Ausgabe von SAS nicht zum Standardprofil. Nach Festlegung wird die SAS Expiration Policy mit `Block` konfiguriert. SAS dürfen nicht in Protokolle oder URLs für unberechtigte Empfänger gelangen. [M3] |
| BLOB-019 | Datenzugriff über Anwendungen | Storage-Protokolle weisen die aufrufende Identität nach. Wenn eine gemeinsame Anwendungsidentität verwendet wird und der fachlich handelnde Benutzer nachvollziehbar sein muss, ergänzt die Anwendung diese Zuordnung in ihrer eigenen Protokollierung. |
| BLOB-020 | Alle Konten | Verschlüsselung im Ruhezustand mit Microsoft-verwalteten Schlüsseln als Standard. Zusätzlich wird Infrastructure Encryption bei der Anlage mit `requireInfrastructureEncryption=true` aktiviert. [M4] |
| BLOB-021 | Anforderung eines Customer-Managed Key | CMK werden nur mit freigegebenem Schlüsselkonzept eingesetzt. Dieses legt Berechtigung, Rotation, Überwachung, Soft Delete, Purge Protection und die erforderliche Wiederherstellbarkeit des Schlüssels fest. Die Zuordnung zu Schutzbedarfsklassen ist noch offen. |

### 1.4 Löschschutz, Sicherung und Lifecycle

| ID | Geltung | Einstellung und Sollwert |
| --- | --- | --- |
| BLOB-022 | Alle Konten | Blob Soft Delete ist aktiviert. Die Aufbewahrungsdauer in Tagen wird im Schutzprofil dokumentiert. Ein bankweiter Mindestwert ist noch festzulegen. |
| BLOB-023 | Alle Konten | Container Soft Delete ist aktiviert. Seine Aufbewahrungsdauer wird separat festgelegt und mit Blob Soft Delete sowie den Wiederherstellungsanforderungen abgestimmt. |
| BLOB-024 | Alle Konten | Blob Versioning ist aktiviert. Die Aufbewahrung früherer Versionen wird über ausdrücklich festgelegte Lifecycle-Regeln gesteuert. |
| BLOB-025 | Alle Konten | Blob Change Feed ist aktiviert. Seine Aufbewahrung wird ausdrücklich festgelegt und mit PITR beziehungsweise dem gewählten Backupverfahren abgestimmt. Der Change Feed ersetzt keine Zugriffsprotokollierung. |
| BLOB-026 | Bedarf an Wiederherstellung eines früheren Datenbestands | Für Point-in-Time Restore werden Wiederherstellungsfenster und Geltungsbereich festgelegt. Blob Soft Delete, Versioning und Change Feed müssen aktiv sein. Die Aufbewahrung für Blob Soft Delete und einen befristeten Change Feed muss mindestens einen Tag über dem PITR-Fenster liegen. BLOB-012 ist zu beachten. [M2] |
| BLOB-027 | Alle Konten | Resource Lock `CanNotDelete` gegen versehentliche Löschung des Kontos. Der Lock verhindert keine Löschung einzelner Blobs über die Datenebene. Änderungen am Lock sind auf den kontrollierten Verwaltungsweg begrenzt. |
| BLOB-028 | Fachliche, nicht vollständig reproduzierbare Daten | Sicherung außerhalb des Quellkontos, vorgesehen über Azure Backup Vaulted Backup für unterstützte Block Blobs. Containerumfang, Sicherungsplan, Aufbewahrung und Wiederherstellungsziel werden vor Nutzung festgelegt. Eine ausschließliche Operational-Backup-Konfiguration erfüllt diese Vorgabe nicht. Vollständig reproduzierbare Daten ohne Sicherung werden ausdrücklich dokumentiert. [M5] |
| BLOB-029 | Sicherungspflichtige Konten | Neue und bestehende Container werden gegen den tatsächlichen Sicherungsumfang abgeglichen. Der letzte erfolgreich abgeschlossene und nutzbare Sicherungspunkt wird überwacht. Wiederherstellungstests müssen die ausgewählte Kombination aus Netzwerkzugriff, Berechtigungen, Kopiereinstellungen und Verschlüsselung bestätigen. |
| BLOB-030 | Lifecycle-Regeln | Regeln benennen Container beziehungsweise Präfixe oder Tags, betroffene aktuelle und frühere Versionen, Zeitbezug und Aktion. Automatische Löschung folgt der fachlich festgelegten Aufbewahrung. Die Wirkung auf bereits vorhandene Daten wird vor einer Änderung geprüft. |
| BLOB-031 | Löschung und Stilllegung | Aktuelle Blobs, frühere Versionen, Snapshots, Soft-Delete-Bestände und Sicherungen werden im Löschkonzept berücksichtigt. Bei Stilllegung werden die erforderliche Aufbewahrung, Wiederherstellbarkeit sowie abhängige Zugänge und Schlüssel geprüft. |

Die Verkürzung einer Soft-Delete-Frist führt nicht pauschal zur sofortigen Löschung aller bereits geschützten älteren Daten. Für bereits gelöschte Container gilt die bei ihrer Löschung wirksame Frist. Blob Soft Delete legt den Ablaufzeitpunkt beim Löschen oder unterstützten Überschreiben fest. [M6]

### 1.5 Protokollierung, Sicherheitsüberwachung und Metriken

| ID | Einstellung | Sollwert |
| --- | --- | --- |
| BLOB-032 | Datenzugriffsprotokolle | Diagnostic Setting an `Microsoft.Storage/storageAccounts/blobServices/default` mit `StorageRead`, `StorageWrite` und `StorageDelete`. Ziel ist der zugeordnete zentrale Log-Analytics-Workspace im ressourcenspezifischen Modus mit der Tabelle `StorageBlobLogs`. [M7] |
| BLOB-033 | Verwaltungsvorgänge | Das Activity Log der Subscription wird zentral aufgenommen. Änderungen an Kontoeinstellungen, Rollenzuweisungen, Private Endpoints, Locks und Diagnoseeinstellungen sind dem betroffenen Konto zuordenbar. |
| BLOB-034 | Protokollaufbewahrung und Schutz | Für Storage-Zugriffsprotokolle gilt der Tabellenplan Analytics mit 90 Tagen unmittelbar abfragbarer Aufbewahrung. Bei festgelegter Nachweispflicht wird die Gesamtdauer nach dem vorhandenen Monitoring-Standard auf 18 Monate erweitert. Ein höherer konkreter Nachweisbedarf ist vor Nutzung zu entscheiden. Workload-Identitäten dürfen die Aufnahme nicht abschalten oder die Aufbewahrung ändern. |
| BLOB-035 | Defender for Storage | Defender for Storage einschließlich On-upload Malware Scanning und Erkennung sensibler Daten ist für das Konto aktiviert. Scanlimits und Ausnahmen werden dokumentiert. Überschrittene Limits oder fehlende Scanergebnisse gelten nicht als Nachweis eines schadsoftwarefreien Inhalts. [M8] |
| BLOB-036 | Betriebsmetriken | Auswertung von Verfügbarkeit, Anfragen, Authentisierungs- und Serverfehlern, Antwortzeiten, Blob-Datenmenge sowie ein- und ausgehendem Datenvolumen. Schwellen und Auswertefenster werden anhand des erwarteten Workload-Verhaltens festgelegt. |
| BLOB-037 | Alarmierung und Aufnahmeüberwachung | Für die nachfolgend genannten Ereignisse bestehen Regeln, benannte Empfänger und ein vereinbarter Reaktionsweg. Konfiguration und tatsächlicher Eingang der Protokolle werden geprüft. Ausbleibende Datenzugriffe allein sind kein Nachweis einer Störung der Logaufnahme. |

### 1.6 Mindestumfang der Alarmierung

Die Klassen beschreiben den vorgesehenen Reaktionsweg. Konkrete Reaktionszeiten, Betriebszeiten, Empfänger und Vertretungen werden vor Inbetriebnahme festgelegt.

| Ereignis | Einstufung | Erforderliche Unterscheidung |
| --- | --- | --- |
| Nicht genehmigte Aktivierung öffentlicher Zugriffe oder Shared Key | Sofortreaktion | Änderung und tatsächliche Exposition prüfen |
| Kritischer Defender-Befund oder konkreter Verdacht auf Datenabfluss | Sofortreaktion | Betroffene Identität, Daten und Anwendungswirkung feststellen |
| Datenpfad für einen produktiven Workload ausgefallen | Nach vereinbarter Kritikalität, bei kritischem Ausfall Sofortreaktion | Netzwerk, DNS, Authentisierung und Storage-Dienst unterscheiden |
| Pflichtprotokollierung oder Sicherheitsüberwachung unwirksam | Bereitschaft, bei Manipulationsverdacht Sofortreaktion | Tatsächlichen Ausfall von einer zulässigen Änderung unterscheiden |
| Sicherung fehlgeschlagen oder Sicherungspunkt zu alt | Bereitschaft, Eskalation bei Verletzung des vereinbarten RPO | Vorhandene nutzbare Sicherungspunkte berücksichtigen |
| Anhaltend erhöhte Fehler oder Antwortzeiten | Bereitschaft | Schwelle und Beobachtungszeit anhand des Workloads festlegen |
| Auffälliges Datenwachstum oder Kostenanstieg | Arbeitstag | Erwartetes Wachstum und verbleibende Kapazität berücksichtigen |
| Genehmigte Wiederherstellung erfolgreich abgeschlossen | Nachrichtlich | Fachliche Abnahme gesondert dokumentieren |

## 2. Betrieb, Verfügbarkeit und Wiederherstellung

### 2.1 Leistungsgrenzen und Abhängigkeiten

Die Hersteller-SLA gilt für die gewählte Storage-Konfiguration. Sie ist keine Zusage für die gesamte Anwendung. Eine interne Verfügbarkeitszusage sowie verbindliche technische Wiederherstellungszeiten sind in diesem Entwurf nicht festgelegt.

Ein Workload benötigt zusätzlich funktionierende private Netzwerkverbindungen, DNS, Identitäten und Berechtigungen. Bei CMK gehört der Zugriff auf den verwendeten Schlüssel zu diesen Abhängigkeiten.

Georedundanz schützt vor bestimmten Infrastruktur- und Regionsausfällen. Änderungen und Löschungen werden ebenfalls repliziert. Sie ersetzt daher keine Sicherung gegen Datenfehler oder Löschung. Die Replikation in die sekundäre Region erfolgt asynchron. `Last Sync Time` zeigt, bis zu welchem Zeitpunkt Daten sicher repliziert wurden, und unterstützt die Bewertung eines möglichen Datenverlusts. [M9]

| Primärregion | Zugehörige sekundäre Region bei Georedundanz |
| --- | --- |
| Germany West Central | Germany North |
| West Europe | North Europe |
| Sweden Central | Sweden South |

Beide Standorte sind Teil der Standortentscheidung. Ein Regionswechsel erfolgt nach einem geprüften Ablauf für die gewählte Konfiguration. Geplanter Failover, ungeplanter Failover und Wiederherstellung aus Backup sind unterschiedliche Verfahren. [M10]

### 2.2 Wiederherstellung nach Fehlerbild

| Fehlerbild | Vorgesehener Wiederherstellungsweg | Grenze |
| --- | --- | --- |
| Blob versehentlich gelöscht | Blob Soft Delete beziehungsweise erhaltene Version | Nur innerhalb der wirksamen Aufbewahrung und bei noch vorhandenem Konto |
| Blob fehlerhaft überschrieben | Frühere Version | Wiederherzustellenden Inhalt fachlich bestätigen |
| Container gelöscht | Container Soft Delete | PITR stellt keinen gelöschten Container wieder her |
| Viele Block Blobs fehlerhaft geändert | PITR, wenn eingerichtet | Nur innerhalb des konfigurierten Fensters. Datenzugriffe auf den betroffenen Bereich können während des Restore blockiert sein |
| Konto gelöscht oder Daten im Quellkonto nicht mehr nutzbar | Neuaufbau und Wiederherstellung aus unabhängiger Sicherung | Konfiguration, Daten, Private Endpoints, DNS und Berechtigungen müssen zusammen wiederhergestellt werden |
| Region ausgefallen | Geprüfter Failover oder freigegebener Wiederherstellungsweg | Möglicher Replikationsrückstand, verfügbare Zielregion und Auswirkungen auf Backup und PITR beachten |
| Verschlüsselungsschlüssel nicht verfügbar | Schlüssel beziehungsweise Zugriffsweg wiederherstellen | Ein Datenbackup allein beseitigt keine fehlende Schlüsselabhängigkeit |

Azure kann unter Voraussetzungen einen gelöschten Storage Account innerhalb von 14 Tagen wiederherstellen. Diese Möglichkeit ist nicht garantiert und wird nicht als zugesicherter Wiederanlaufweg eingeplant. [M11]

### 2.3 RTO, RPO und Wiederherstellungsnachweis

Das Workload-Team benennt das fachliche RTO, also die maximal tolerierbare Wiederanlaufzeit, und das fachliche RPO, also den maximal tolerierbaren Datenverlust in Zeit. Daraus werden das technische Zeitbudget für die Datenwiederherstellung und der benötigte Sicherungsstand abgeleitet.

Je Nutzung werden dokumentiert:

- benötigter Datenbestand und tolerierbarer Datenverlust
- gewählter Wiederherstellungsweg einschließlich Zielkonto und Zielregion
- Sicherungsintervalle, Aufbewahrung und tatsächlich erreichbarer Wiederherstellungspunkt
- gemessene technische Wiederherstellungszeit aus einem geeigneten Test
- verbleibende Schritte bis zur fachlichen Wiederaufnahme der Anwendung

Ein Sicherungsintervall allein belegt kein eingehaltenes RPO. Maßgeblich ist der nutzbare Wiederherstellungspunkt. Für größere Datenbestände wird die Wiederherstellungsdauer mit repräsentativen Datenmengen geprüft.

### 2.4 Kostentreiber

Kosten entstehen insbesondere durch gespeicherte Daten einschließlich Versionen und Soft-Delete-Beständen, Transaktionen, Redundanz, Private Endpoints und Datenverkehr. Hinzu kommen Protokollaufnahme und -aufbewahrung, Defender-Funktionen sowie Backup und Wiederherstellung. Lifecycle-Regeln müssen aktuelle Daten und frühere Versionen berücksichtigen. Konkrete Preise gehören in die Kostenplanung des Workloads.

## 3. Plattformleistung und Beiträge des Workload-Teams

Als Zielumfang der zentralen Bereitstellung gelten Konto, private Anbindung, technische Grundkonfiguration, Identitätsanbindung, Protokollierung, Sicherheitsüberwachung und technische Standardalarme. Das vereinbarte Sicherungsprofil wird eingerichtet und nachgewiesen. Daraus folgt keine Aussage, dass diese Funktionen bereits im gesamten Bestand umgesetzt sind.

Das Workload-Team liefert die folgenden Angaben und setzt die Anforderungen an seine Anwendung um:

| ID | Beitrag | Erwarteter Nachweis |
| --- | --- | --- |
| BLOB-038 | Datenbestände, Schutzbedarf, personenbezogene Inhalte sowie zulässige Speicher- und Replikationsstandorte benennen | Daten- und Schutzbedarfsbeschreibung |
| BLOB-039 | Datenmenge, typische und maximale Objektgröße, Zugriffsrate, Zugriffsverhalten und erwartetes Wachstum benennen | Dimensionierung mit Planungshorizont |
| BLOB-040 | Benötigte Container, Identitäten und Lese-, Schreib- beziehungsweise Löschrechte begründen | Berechtigungsmatrix |
| BLOB-041 | Quellnetze und zugreifende Dienste benennen. Clients mit Entra-Authentisierung, HTTPS und geeigneter Fehlerbehandlung einsetzen | Kommunikationsübersicht und Anwendungstest |
| BLOB-042 | Fachliche Aufbewahrung und Löschung je Datenbestand festlegen, einschließlich der Behandlung wiederhergestellter Daten | Aufbewahrungs- und Löschkonzept |
| BLOB-043 | RTO, RPO, Sicherungsbedarf und notwendigen Wiederherstellungsumfang benennen | Abgestimmtes Wiederherstellungsprofil |
| BLOB-044 | Bei Datei-Uploads aus nicht vertrauenswürdigen Quellen die Weiterverarbeitung an ein geeignetes Scanergebnis binden. Fehlende, fehlerhafte oder negative Ergebnisse dürfen nicht als Freigabe behandelt werden | Dokumentierter Verarbeitungsweg und Funktionstest |
| BLOB-045 | Erforderliche Zuordnung von Endbenutzer und Datenzugriff sowie fachliche Fehler- und Erfolgssignale bereitstellen | Anwendungsprotokollierung und Monitoringbeschreibung |
| BLOB-046 | Datenkonsistenz nach Wiederherstellung prüfen und die fachliche Arbeitsfähigkeit bestätigen | Abnahmeprotokoll |

## 4. Umsetzung, Cloud Controls und Nachweise

### 4.1 Zuordnung zu Governance-Vorgaben

Die BLOB-IDs kennzeichnen technische Vorgaben dieses Steckbriefs. Sie sind keine erfundenen bankweiten Cloud-Control-IDs. Die Zuordnung zu den tatsächlich geltenden Cloud Controls erfolgt je BLOB-ID im Kontrollkatalog. Eine Vorgabe kann mehrere Controls unterstützen. Organisatorische Kontrollen, beispielsweise Datenklassifizierung und Risikoakzeptanz, benötigen zusätzlich ein Verfahren und dessen Nachweis.

| Sollvorgaben | Unterstütztes Kontrollziel | Geeigneter Umsetzungs- und Nachweisweg |
| --- | --- | --- |
| BLOB-001 bis BLOB-006 | Standardisierte Bereitstellung und zugelassener Datenstandort | Terraform-Konfiguration, Änderungsfreigabe und Abgleich mit den tatsächlich bereitgestellten Ressourceneigenschaften |
| BLOB-007 bis BLOB-013 | Begrenzter Netzwerkzugriff und geschützte Übertragung | Konfigurationsprüfung, geeignete Azure Policies sowie Tests erlaubter und verweigerter Zugriffe |
| BLOB-014 bis BLOB-019 | Nachvollziehbarer Zugriff mit minimalen Berechtigungen | Rollen- und Identitätsprüfung, Aktivierungsnachweise sowie Datenzugriffs- und Anwendungsprotokolle |
| BLOB-020 bis BLOB-021 | Verschlüsselung und Schutz der Schlüsselabhängigkeiten | Ressourceneigenschaften und bei CMK dokumentierte Schlüssel- und Wiederherstellungsprüfung |
| BLOB-022 bis BLOB-031 | Wiederherstellbarkeit und kontrollierter Datenlebenszyklus | Schutzkonfiguration, Sicherungsabdeckung, nutzbare Sicherungspunkte, Restore-Tests und Löschkonzept |
| BLOB-032 bis BLOB-037 | Nachweisbarkeit und rechtzeitige Erkennung von Störungen | Diagnostic Settings, tatsächlich eingehende Protokolle, Defender-Konfiguration und getestete Alarmwege |
| BLOB-038 bis BLOB-046 | Geeignete Nutzung durch den Workload | Dokumentierte Angaben, Anwendungstests und fachliche Abnahmen |

Eine Azure Policy mit `Deny` wird eingesetzt, wo sie die betreffende Konfigurationsabweichung zuverlässig verhindern kann. Andere Anforderungen benötigen Konfigurationsbereitstellung, Auswertung oder ein Verfahren. Eine vorhandene Policy-Zuweisung ist noch kein Wirksamkeitsnachweis. Das Ablaufen einer Ausnahme korrigiert eine bestehende Fehlkonfiguration nicht automatisch.

### 4.2 Prüfung vor Inbetriebnahme und bei relevanten Änderungen

Nachzuweisen sind mindestens die korrekten Ressourceneinstellungen, die private DNS-Auflösung, ein erlaubter und ein verweigerter Datenzugriff, der Eingang von Read-/Write-/Delete-Protokollen und ein getesteter Alarmweg. Für sicherungspflichtige Daten kommen der vollständige Sicherungsumfang und eine erfolgreiche Wiederherstellung hinzu.

Je Prüfpunkt werden BLOB-ID, Konto beziehungsweise Container, Profil, Sollwert, tatsächlicher Wert, Prüfmethode, Zeitpunkt und Ergebnis erfasst. Abweichungen erhalten Begründung, genehmigten Umfang, Ablaufdatum und eine Maßnahme zur Behebung. Für den laufenden Bestand wird ein Prüfintervall festgelegt.

### 4.3 Noch festzulegende Parameter

Die folgenden Werte sind in den vorhandenen Unterlagen nicht abschließend entschieden. Sie werden nicht durch angenommene Zahlen ersetzt.

| Parameter | Benötigte Festlegung |
| --- | --- |
| Redundanzprofil | Verbindliche Zuordnung von GRS beziehungsweise GZRS zum Verfügbarkeitsbedarf |
| Soft Delete | Mindest- und gegebenenfalls Höchstaufbewahrung für Blobs und Container |
| Change Feed und PITR | PITR-Pflicht beziehungsweise Auswahl je Nutzung, Wiederherstellungsfenster, Change-Feed-Aufbewahrung und damit vereinbarer Kopierumfang |
| Unabhängige Sicherung | Unterstütztes Backup-Profil mit Containerumfang, Intervall, Aufbewahrung, Schutz des Backup Vaults und Restore-Ziel |
| SAS | Bankseitige Höchstlaufzeit und zulässige Anwendungsfälle |
| CMK | Anwendungsbereich nach Schutzbedarf und vollständig unterstütztes Schlüsselkonzept |
| Protokolle | Zuordnung der Tabellen zur Nachweispflicht und gegebenenfalls längere erforderliche Aufbewahrung |
| Alarmierung | Numerische Schwellen, Beobachtungsfenster, Empfänger, Betriebszeiten und Reaktionszeiten |
| Betriebsnachweise | Prüfintervalle, Restore-Testumfang und belegte technische Wiederherstellungswerte |

### 4.4 Weiterführende interne Verfahren

Die bestehenden Querschnittssteckbriefe bleiben bis zu ihrer Anpassung Referenzen für gemeinsame Verfahren. Die benötigten Blob-Konfigurationen stehen in diesem Dokument.

| Referenz | Ergänzende Inhalte |
| --- | --- |
| Networking & Connectivity | Netzaufbau, Routing und Betrieb der zentralen privaten DNS-Auflösung |
| Identity & Access Services | Identitätslebenszyklus, Rollenaktivierung, Genehmigung und Rezertifizierung |
| Secrets, Key & Certificate Management | Betrieb und Lebenszyklus von Schlüsseln und Geheimnissen. Eine CMK-Leistung für Storage wird durch diesen Verweis nicht automatisch zugesagt |
| Monitoring & Observability | Betrieb der zentralen Protokollplattform und gemeinsame Alarmwege. Die Werte für 90 Tage und bedingt 18 Monate stammen aus MON-40 bis MON-42 |
| Backup & Recovery Services | Tresorhärtung und gemeinsame Sicherungs- und Wiederherstellungsverfahren. BAK-27 bis BAK-31 bilden die Grundlage für die Sicherungspflicht |
| Security Services | Auswertung von Sicherheitsbefunden und Vorfallsbearbeitung. Die Storage-spezifischen Schutzfunktionen sind in BLOB-035 festgelegt |

### 4.5 Technische Quellen

Die Quellen erläutern Herstellerfunktionen und Grenzen. Sie ersetzen keine bankinterne Freigabe der vorgeschlagenen Sollwerte.

- [M1 – Storage Account und unterstützte Dienste](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-overview)
- [M2 – Point-in-Time Restore: Voraussetzungen und Einschränkungen](https://learn.microsoft.com/en-us/azure/storage/blobs/point-in-time-restore-overview)
- [M3 – SAS Expiration Policy](https://learn.microsoft.com/en-us/azure/storage/common/sas-expiration-policy)
- [M4 – Infrastructure Encryption](https://learn.microsoft.com/en-us/azure/storage/common/infrastructure-encryption-enable)
- [M5 – Azure Blob Backup](https://learn.microsoft.com/en-us/azure/backup/blob-backup-overview) und [Supportmatrix](https://learn.microsoft.com/en-us/azure/backup/blob-backup-support-matrix)
- [M6 – Blob Soft Delete](https://learn.microsoft.com/en-us/azure/storage/blobs/soft-delete-blob-overview) und [Container Soft Delete](https://learn.microsoft.com/en-us/azure/storage/blobs/soft-delete-container-overview)
- [M7 – Monitoring von Azure Blob Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/monitor-blob-storage-reference)
- [M8 – Defender for Storage](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-storage-introduction)
- [M9 – Last Sync Time](https://learn.microsoft.com/en-us/azure/storage/common/last-sync-time-get)
- [M10 – Azure-Regionspaare](https://learn.microsoft.com/en-us/azure/reliability/regions-paired) und [Storage Account Failover](https://learn.microsoft.com/en-us/azure/storage/common/storage-disaster-recovery-guidance)
- [M11 – Wiederherstellung eines gelöschten Storage Accounts](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-recover)
