# DZ HYP – Methodik der Service Steckbriefe

*Version 9.0 | Entwurf zur Abstimmung | 14.12.2026*

Die Methodik ergänzt den [Cloud-Servicekatalog](Cloud_Servicekatalog.md). Sie führt die fachlichen Regeln aus V8.2 fort. Die Nummern der bisherigen Methodikabschnitte 4 bis 8 sind zur Referenzierbarkeit beibehalten. Abschnittsnummern eines Service Steckbriefs sind hiervon zu unterscheiden.

## Ziel und Adressaten

Der Cloud-Servicekatalog definiert das standardisierte technische Leistungsangebot der DZ HYP auf Microsoft Azure. Er verbindet die Anforderungen der Bank mit den sicheren Sollkonfigurationen, technischen Leistungsgrenzen und den Mitwirkungspflichten der konsumierenden Workloads. Er ist eine Grundlage für die risikoorientierte Servicefreigabe durch das CCoE, das Workload-Onboarding und den laufenden Betrieb.

| Adressat | Nutzen |
| --- | --- |
| Second Line und weitere Anforderer | Erkennen, welche Sicherheitsmaßnahmen der Standard vorsieht, wie sie durchgesetzt und geprüft werden sollen und welche technischen Cloud Controls er unterstützt. |
| Workload Owner und Workload-Team | Erkennen, welche Leistungen bereitgestellt werden, welche Informationen, Konfigurationen und Nachweise sie beisteuern müssen und ob der Standard ihren Anforderungen entspricht. |
| IT-CT | Eindeutige technische Sollvorgaben, Betriebsgrenzen und Verantwortlichkeiten für Bereitstellung, Betrieb und Weiterentwicklung. |
| CCoE | Beurteilung und Freigabe des Standardangebots auf Grundlage des risikoorientierten Freigabeverfahrens. |

Die erste Ausbaustufe umfasst einen Standard je Dienst, der angestrebt rund 80 Prozent der typischen Anwendungsfälle abdeckt. Dies ist ein Zielwert, keine gemessene Abdeckungsquote. Bedarfsabhängige Parameter innerhalb des zugelassenen Standards bleiben möglich. Weitere eigenständige Standardprofile sind einer späteren Ausbaustufe vorbehalten. Außerhalb des freigegebenen Standards erfolgt eine gesonderte Entscheidung nach dem zentralen Ausnahme- beziehungsweise Servicefreigabeverfahren.

Der Service Steckbrief beschreibt ausschließlich den Sollstandard. Er belegt weder die Umsetzung im gesamten Bestand noch die tatsächliche Wirksamkeit einzelner Maßnahmen. Offene Festlegungen und bekannte Umsetzungslücken werden als interne Arbeitsnotizen am Dokumentende geführt und sind kein freigegebener Standard.

### Führender Regelungsort

Allgemeine Querschnittsanforderungen werden ausschließlich im Plattformkonzept definiert. Sie gelten im jeweiligen Geltungsbereich auch ohne Einzelverweis. Service Steckbriefe enthalten die notwendigen konkreten Einstellungen und Betriebsanforderungen, nicht nochmals die allgemeine Architektur. Ein Verweis allein ersetzt keine erforderliche dienstspezifische Sollkonfiguration. Beispielsweise beschreibt das Plattformkonzept die gemeinsame private Anbindung und den DNS-Pfad. Der Blob-Storage-Steckbrief spezifiziert die dafür erforderlichen Einstellungen des Storage Accounts, den Blob-Endpunkt und die DNS-Zuordnung.

### Herstellerabgleich

Microsoft unterscheidet übergreifende [Landing Zone Design Areas](https://learn.microsoft.com/de-de/azure/cloud-adoption-framework/ready/landing-zone/design-areas), [Well-Architected Service Guides](https://learn.microsoft.com/en-us/azure/well-architected/service-guides/) und [MCSB Security Baselines](https://learn.microsoft.com/en-us/security/benchmark/azure/). Das ist eine Orientierung, keine Microsoft-Vorgabe für die Anzahl oder den Zuschnitt interner Steckbriefe.

Die Herstellerempfehlungen werden bei der Erstellung jedes Steckbriefs geprüft. Ein eigener oder fehlender Microsoft-Leitfaden entscheidet nicht über den Zuschnitt. Der Microsoft-Abgleich ist nicht Teil der Dienstübersicht.

## 4. Einheitlicher Aufbau der Service Steckbriefe

Alle 44 Service Steckbriefe verwenden dieselbe Grundstruktur. Nicht einschlägige Themen werden knapp begründet, nicht durch allgemeine Herstellertexte aufgefüllt. Der Umfang ergibt sich aus dem Dienst und seinen Risiken, nicht aus einer Mindestzahl an Tabellenzeilen. Die folgende Struktur gilt für die Erstellung und Fortschreibung. Im frühen Abstimmungsentwurf werden die Abschnitte nur in der für die Stakeholder-Entscheidung nötigen Tiefe ausgefüllt.

| Abschnitt | Inhalt | Eigene Anforderungskennungen |
| --- | --- | --- |
| Kopf | Service, Service Owner, Version, Dokumentstatus (Reifegrad), gesonderter Freigabestatus, Bereitstellungspfad | Nein |
| 1. Leistungsbeschreibung und Geltungsbereich | Standardleistung, zulässige Nutzung, Abgrenzung, Abhängigkeiten und Leistungsgrenzen | Nein |
| 2. Technischer Sollkatalog | Sichere Konfiguration, Zuständigkeit, Durchsetzung, Prüfnachweis, Schutzzielbeitrag, Cloud-Control-Zuordnung | Ja |
| 3. Verfügbarkeit und Wiederherstellung | SLA soweit einschlägig, Redundanz, abgedeckte und nicht abgedeckte Ausfallszenarien, erreichbare Wiederherstellungsleistung, RTO/RPO und Wiederherstellungshorizont | Nein |
| 4. Betriebsmodell und Zuständigkeiten | Plattform-, Workload- und Herstellerleistungen über den Lebenszyklus | Nein |
| 5. Workload-Onboarding | Standardmäßig bereitgestellte Leistungen, erforderliche Eingaben, Entscheidungen, Konfigurationen und Nachweise des Workloads | Keine neuen Kennungen. Bestehende Sollwertbezüge bei Bedarf |
| 6. Cloud-Control-Abdeckung | Übersicht der technischen Kontrollbeiträge, verbleibende technische Anforderungen und Grenzen der Abdeckung | Bestehende Control- und Sollwertkennungen |
| 7. Weitere Serviceinformationen | Relevante Kosten-, Kapazitäts- und Datenverarbeitungsinformationen | Nein |
| 8. Verfahrensbezogene Vorgaben | Dienstspezifische technische Schnittstellen zu ITSM und anderen zentralen Verfahren, keine parallelen Prozessdefinitionen | Bestehende Sollwertbezüge |
| 9. Technische Umsetzungsorte | Terraform, GitHub, Azure Policy, RBAC und weitere technische Implementierungs- und Prüfstellen | Bestehende Sollwertbezüge |
| 10. Offene Punkte – interne Arbeitsnotiz | Noch zu entscheidende Sollwerte, bekannte Umsetzungslücken, Quellen- und Nachweislücken, Bedarf zur Integration organisatorischer Controls in ITSM | Keine neuen Kennungen. Bestehende Bezüge soweit vorhanden |

Abschnitt 10 steht immer am Ende, auch nach technischen Anhängen. Er wird während der Erstellung und Pflege mitgeführt, ist klar als intern und nicht normativ gekennzeichnet und darf bei der Veröffentlichung getrennt dargestellt werden. Freigaberelevante offene Punkte und Einschränkungen müssen für das CCoE und betroffene Workload Owner nachvollziehbar bleiben. Wesentliche ungeklärte Sollwerte werden nicht als verbindlich ausgegeben. Ein vollständiger laufender Soll-Ist-Abgleich ist nicht Teil des Steckbriefs.

### 4.0 Reifegrade und Stakeholder-Abstimmung

Der Abstimmungsentwurf und der vollständig ausgearbeitete Service Steckbrief sind zwei Bearbeitungsstände desselben führenden Dokuments. Es wird kein zusätzlicher Kurzsteckbrief im Produktivbestand angelegt. Die zehn Abschnittsüberschriften bleiben gleich. Die Reifegrade betreffen die inhaltliche Vollständigkeit, nicht die CCoE-Freigabe.

| Bearbeitungsstand | Mindestinhalt und Übergang |
| --- | --- |
| Abstimmungsentwurf | Möglichst ein bis zwei Seiten. Leistungsbeschreibung und Geltungsbereich, vorgeschlagene Plattformleistung und Grenzen, wesentliche Architektur- und Sicherheitsentscheidungen, grundsätzliche Wiederherstellbarkeit, Rollen, wesentliche Workload-Beiträge und entscheidungsrelevante offene Punkte. Technische Details in Abschnitt 2 nur auf Entscheidungsebene. Abschnitte 6 bis 9 bleiben bei fehlender Ausarbeitung ausdrücklich offen. Keine vollständige Kontrollmatrix, keine detaillierte Ist-Erhebung oder behauptete Durchsetzung als Voraussetzung. Bereits bekannte kritische Anforderungen und Konflikte nicht verschweigen. |
| Fachlich abgestimmter Rahmen | Entscheidungen, Beteiligte und verbleibende Vorbehalte im selben Dokument bzw. im zugehörigen Vorgang nachvollziehbar. Kein automatischer Wechsel zu einem freigegebenen Standard. |
| Technisch ausgearbeitet | Vollständige Abschnitte 1 bis 10, atomare Sollwerte, Quellenprüfung, technische Durchsetzung und erwartete Nachweise, abgeleitete Control-Zuordnung, Wiederherstellung und Onboarding. Offene Festlegungen eindeutig kennzeichnen. |
| Zur Freigabe vorgelegt | Fachliche und technische Prüfung, Querverweise, Altanforderungen, erforderliche Entscheidungen und Nachweise entsprechend dem gültigen Verfahren geprüft. CCoE-Entscheidung separat und versionsbezogen dokumentieren. |

Der Dokumentstatus (Reifegrad) und Freigabestatus sind getrennt zu führen. Im Abstimmungsentwurf keine neuen Sollwertkennungen allein für Entscheidungsfragen vergeben. Bereits vorhandene Kennungen und Inhalte bei Fortschreibung nicht löschen. Bei einer verkürzten Abstimmungsansicht eines bereits ausgearbeiteten Dokuments bleibt die vollständige führende Fassung erhalten. Die Ansicht ist keine zweite führende Fassung.

Stakeholder werden bedarfsbezogen einbezogen: IT-CT für Architektur, technische Machbarkeit und Betriebsumfang, SO-SEC für Sicherheitsanforderungen, SO-PBO und weitere zuständige Anforderer für betriebliche und fachliche Schnittstellen, Workload Owner für Nutzung und Leistungsanforderungen. Eine Stakeholder-Abstimmung ersetzt weder formale Freigaben noch Risikoentscheidungen.

### 4.1 Technischer Sollkatalog

| Kennung | Einstellung | Sollwert | Zuständigkeit | Durchsetzung (Soll) | Prüfnachweis (Soll) | Schutzzielbeitrag | Cloud Controls |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Dienst-01 | Konfigurationsgegenstand | Konkreter überprüfbarer Zielzustand | Umsetzende Rolle | Technischer Mechanismus und Umfang | Erwartete Prüfung des Zielzustands | Relevante Schutzziele | Bestehende Control-IDs |

Eine Zeile beschreibt eine eigenständig überprüfbare Festlegung. Verbindliche Einschränkungen des Leistungsumfangs werden im Sollkatalog konkretisiert, nicht mehrfach definiert. Bedarfsparameter erhalten zulässige Werte beziehungsweise Auswahlregeln. Der Standard muss auch ohne Lektüre der Bankrichtlinien technisch verständlich sein. Sind Werte oder Zuständigkeiten nicht entscheidungsreif, werden sie als Entwurf gekennzeichnet und im letzten Abschnitt zur Klärung aufgenommen.

Durchsetzung unterscheidet den Zielzustand von dessen technischer Absicherung. Azure Policy Deny ist präventiv im tatsächlich erfassten Geltungsbereich. Terraform beziehungsweise DeployIfNotExists/Modify setzen Konfigurationen im vorgesehenen Bereitstellungs- oder Remediation-Pfad. Audit, Konfigurationsabfragen und technische Tests erkennen Abweichungen. Herstellerseitig vorgegebene Eigenschaften werden als solche benannt. Eine technische Kontrolle kann mehrere Mechanismen kombinieren. Die Beschränkung direkter Schreibrechte ist gesondert zu betrachten. Ein Terraform-Standard allein verhindert keine nachträgliche Abweichung. Ist keine automatische Durchsetzung möglich, wird eine geeignete technische Prüfung beschrieben. Die tatsächliche Implementierung und Wirksamkeit werden außerhalb des normativen Standards nachgewiesen.

Schutzzielbeiträge (T Vertraulichkeit, I Integrität, A Authentizität, V Verfügbarkeit, D Datenschutz) beschreiben die erwartete Wirkung einer Maßnahme. Sie sind keine Schutzbedarfsfeststellung, keine Schutzklassen und kein Nachweis vollständiger Erfüllung. Der Schutzbedarf wird für den konsumierenden IT-Service ermittelt. Eine Zuordnung zu Schutzklassen erfolgt erst bei verbindlicher bankinterner Bewertungsmethodik.

### 4.2 Verfügbarkeit, RTO und RPO

Der Steckbrief beschreibt, welche Wiederherstellungsleistung der Standard technisch unterstützen kann und welche Ausfallszenarien außerhalb seiner Leistung liegen. Der Workload liefert seine geforderten Ziele aus den führenden Dokumenten, insbesondere der BIA. Die Ende-zu-Ende-Eignung wird beim Onboarding geprüft. Die Wiederherstellungszeit eines einzelnen Dienstes ist nicht das RTO des gesamten Workloads.

| Gegenstand | Darstellung im Steckbrief |
| --- | --- |
| SLA und Redundanz | Herstellerzusage für die konkrete Konfiguration, sofern einschlägig, sowie Standard-Redundanz und Abhängigkeiten. SLA ist keine RTO-Zusage. |
| Ausfallszenarien | Abgedeckte und nicht abgedeckte Fehlerbilder, Voraussetzungen und Grenzen. |
| RTO | Technisch stützbare Wiederanlaufzeit je relevantem Szenario, mit Quelle bzw. Testnachweis. Ohne belastbare Messung keine Zeitangabe erfinden. |
| RPO | Erreichbarer Wiederherstellungspunkt für Daten oder relevante Konfiguration. Kein pauschales RPO für zustandslose Dienste. |
| Wiederherstellungshorizont | Zeitlicher Rückgriff auf frühere Daten- oder Konfigurationsstände, soweit relevant. Getrennt von RPO und Sicherungsaufbewahrung. |
| Wiederanlaufkette | Wiederherstellungsobjekte, notwendige Schritte, Abhängigkeiten, Zuständigkeiten und Funktionstest. |

Datenhaltende Dienste beschreiben ihre Sicherungs- und Restore-Funktionen. Bei zustandslosen Diensten, Netzwerk- und Identitätsressourcen liegt der Schwerpunkt auf reproduzierbarer Wiederbereitstellung und Wiederherstellung von Konfiguration und Beziehungen. Fehlen belastbare Planungswerte, wird dies als Leistungsgrenze ausgewiesen und am Ende zur Klärung aufgenommen. Eine fehlende Wiederherstellungszusage darf nicht als Eignungsnachweis gewertet werden.

### 4.3 Workload-Onboarding

Der Abschnitt enthält eine konkrete Arbeitsgrundlage für den Workload Owner. Er benennt die standardmäßig vorgesehenen Plattformleistungen, die erforderlichen Eingaben des Workloads, die von ihm selbst zu erbringende Konfiguration und die erwarteten Nachweise. Typische Themen sind Namensbestandteile, Umgebung, Standort, Zweck, Daten- und Schutzbedarfsangaben, konkrete Kommunikationsbeziehungen und Netzwerkkonfiguration, Identitäten und Berechtigungen, Kapazität, Verfügbarkeit, RTO/RPO und Tests. Nur die für den Dienst erforderlichen Angaben werden abgefragt.

Konkrete Werte, Netzpläne, IP-Bedarfe, Quell- und Zielverbindungen, Rollen, Ausnahmen und Nachweise verbleiben im Workload-Datensatz. Der Steckbrief definiert nur, was benötigt wird. Die technische Umsetzung erfolgt durch den jeweils zuständigen Akteur. Plattformseitig vergebene Werte werden nicht vom Workload nochmals festgelegt.

Bei Nutzung mehrerer Dienste werden die Onboarding-Beiträge aller einschlägigen Steckbriefe und Querschnittskapitel zu einer konsolidierten Workload-Checkliste zusammengeführt. Bereits in führenden Systemen vorhandene Informationen werden referenziert, nicht erneut erhoben. Gleichartige Anforderungen werden semantisch zusammengeführt, dienstspezifische Parameter und Nachweise bleiben unterscheidbar. Die spätere Automatisierung ist eine Ausbaustufe. Heute werden einheitliche Tabellenfelder Thema, Workload-Beitrag, erwarteter Nachweis und Bezug zu bestehenden Sollwerten verwendet.

## 5. Cloud Controls und Kontrollvererbung

Der Cloud-Control-Katalog enthält technische und organisatorische cloud-relevante Anforderungen. Die technischen Anteile werden im Plattformkonzept und in Service Steckbriefen konkretisiert. Organisatorische bzw. prozessuale Anteile werden in den zuständigen ITSM- oder Fachprozessen umgesetzt, nicht im technischen Sollkatalog erneut formuliert. Noch fehlende Prozessanschlüsse werden als interne Notiz in Abschnitt 10 festgehalten.

### 5.1 Schlankes Kontrollmodell

| Feld | Inhalt |
| --- | --- |
| Control-ID und Titel | Stabile Kennung und Kurzbezeichnung |
| Risiko | Adressiertes Risikoszenario, keine individuelle Risikobewertung |
| Anforderung | Überprüfbare Anforderung aus bankinternen Dokumenten |
| Quelle | DOXIS-Dokument, Nummer, Version und Kapitel. Ohne belastbare Fundstelle bleibt das Feld leer. |
| Geltungsbereich | Betroffene Konstellationen und Anwendbarkeitsbedingungen |
| Control Owner | Fachlicher Anforderer |
| Cloud-spezifische Umsetzung | Grundsätzlicher Lösungsansatz und Verweis auf die führende technische oder prozessuale Umsetzung |
| Umsetzungsverantwortung | Plattform, Workload, Hersteller oder zuständige Prozessrolle |
| Prüfanforderung | Erwarteter Nachweis und bei Bedarf Prüfintervall |

Eine leere Quelle bedeutet keine bestätigte Richtlinienableitung. Ergänzende cloud-spezifische Anforderungen werden fachlich begründet und mit dem zuständigen Anforderer abgestimmt. Microsoft-Empfehlungen sind keine automatisch verbindlichen Bankanforderungen. Der Katalog wird aus DOXIS abgeleitet und um begründete cloud-spezifische Anforderungen ergänzt. Bestehende Controls und IDs sind vor Neuanlage zu prüfen. Konkrete Azure-Parameter stehen im führenden Sollkatalog. Technische Konfiguration, Durchsetzung und Nachweis werden nicht als alternative Anforderungen vermischt.

### 5.2 Zuordnung und Abdeckung

Die Zuordnung zwischen Controls und technischen Sollwerten ist n:m. Die Sollwertzeile führt die einschlägigen Control-IDs. Abschnitt 6 wird aus diesen Zuordnungen abgeleitet und zeigt kompakt, welche technischen Anteile unterstützt werden und welche noch durch Plattform, Workload oder andere Dienste zu erbringen sind. Für rein organisatorische Controls gibt es keine künstlichen technischen Sollwerte. Bei gemischten Controls bleibt die prozessuale Umsetzung außerhalb des Steckbriefs führend.

| Abdeckung im Sollmodell | Bedeutung |
| --- | --- |
| Vollständig vorgesehen | Alle für den betrachteten Geltungsbereich relevanten technischen Kontrollanforderungen sind durch den Standard adressiert. Keine Aussage über tatsächliche Wirksamkeit. |
| Teilweise vorgesehen | Der Dienst unterstützt einzelne technische Anforderungen. Weitere technische Beiträge sind erforderlich. |
| Nicht durch den Dienst abgedeckt | Der Dienst liefert keinen ausreichenden technischen Beitrag. Andere Regelungsorte, kompensierende Maßnahmen oder eine zulässige Ausnahme sind zu prüfen, sofern anwendbar. |
| Nicht anwendbar | Kontrollgegenstand ist für den betrachteten Geltungsbereich nicht relevant. Begründung erforderlich, soweit nicht offensichtlich. |
| Ungeklärt | Quellenlage oder fachliche Bewertung reicht noch nicht aus. Keine Erfüllungsbehauptung. |

Die Übersicht ist keine Vollständigkeitsmatrix aller Bankcontrols pro Dienst. Nicht jedes Control muss durch jeden Dienst erfüllt werden. Zentral wirksam erfüllte Kontrollen können beim Onboarding vererbt werden, wenn Geltungsbereich, Verantwortlichkeit, aktueller Nachweis und tatsächliche Wirkung belegt sind. Bloße Unterstützung, Sollwerte oder Herstellerfunktionen reichen dafür nicht aus. Verbleibende Workload-Anforderungen müssen nachgewiesen werden. Eine anwendbare unerfüllte Anforderung ist nicht automatisch akzeptiert. Individuelle Ausnahmen sind nach dem zentralen Verfahren zu behandeln.

### 5.3 Kennungssystematik

Kennungen dienen der Referenzierung eigenständig prüfbarer Anforderungen, nicht der Nummerierung jeder Tabellenzeile. Bestehende Cloud-Control-IDs bleiben im Katalog führend. Normative Querschnittsvorgaben und technische Sollwerte erhalten stabile eigene Kennungen, soweit sie referenziert werden. Beschreibende Inhalte, Servicelevel, Zuständigkeitsmatrizen, Onboarding-Eingaben, Kontrollübersichten und technische Anhänge erhalten keine zusätzlichen Anforderungskennungen. Vorhandene Sollwertkennungen werden bei Bedarf referenziert. Für eine spätere automatisierte Checkliste können eigene technische Datensatzschlüssel eingeführt werden, ohne heute neue normative Kennungen zu vergeben.

Bestehende IDs werden nicht umnummeriert oder für andere Inhalte wiederverwendet. Bei Entfall bleibt die historische Zuordnung nachvollziehbar. Bereits extern referenzierte Kennungen dürfen erst nach Prüfung der Abhängigkeiten entfallen. Prüfskripte prüfen Eindeutigkeit, Referenzintegrität und inhaltliche Konsistenz. Sie erwarten keine lückenlose Nummerierung und keine feste Anzahl von Sollwerten.

## 6. Freigabe, Ausnahmen und Change Management

Die Service Steckbriefe werden durch das CCoE auf Grundlage des risikoorientierten Azure-Onboarding- und Change-Konzepts freigegeben. IT-CT erstellt und verantwortet den technischen Sollstandard. Die fachlichen Anforderer wirken in ihren jeweiligen Zuständigkeiten mit. Die Freigabe wird versionsbezogen dokumentiert. Ein Entwurf, ein im Bestand gefundener Dienst und ein freigegebener Standard sind unterschiedliche Zustände.

Das Standardverfahren nutzt bereits freigegebene Standards und nachweislich wirksame zentrale Kontrollen wieder. Das Workload-Onboarding prüft die konkrete Nutzung, die Ende-zu-Ende-Eignung, verbleibende Kontrollen und individuelle Nachweise entsprechend dem gültigen Verfahren. Die Servicefreigabe ersetzt keine gegebenenfalls erforderliche Fachentscheidung.

Das Ausnahmeverfahren wird einmalig in einem separaten, zentralen Dokument geregelt. Ausnahmen sind workload-spezifisch und werden vom jeweiligen Auftraggeber bzw. Workload Owner in der Workload-Dokumentation erfasst und durch die nach dem Verfahren zuständige Instanz entschieden. Dokumentiert werden betroffene Anforderungen, Begründung, Restrisiko, ggf. kompensierende Maßnahmen, Entscheidung und Gültigkeit. Individuelle Ausnahmen ändern nicht den allgemeinen Sollstandard. Ein neuer allgemeiner Standard oder ein neues Profil erfordert eine entsprechende Servicefreigabe.

Änderungen an Cloud Controls, Querschnittsanforderungen, Service-Standards und Workloads werden perspektivisch in das zuständige Change Management integriert. Ein detaillierter Prozess ist eine spätere Ausbaustufe. Bis dahin sind Änderungen nachvollziehbar zu versionieren und ihre Auswirkungen auf abhängige Dokumente, Workloads und Kontrollen zu prüfen. Eine Änderung am Sollstandard allein ändert den Ressourcenbestand nicht.

## 7. Quellen, Vererbung und Qualitätssicherung

Die Regelungsorte bleiben klar getrennt. DOXIS ist führend für Bankanforderungen, der Cloud-Control-Katalog für Risiken und Kontrollanforderungen, das Plattformkonzept für gemeinsame technische Architektur und Vorgaben, der Service Steckbrief für konkrete technische Standards, die Workload-Dokumentation für individuelle Parameter und Nachweise und die ITSM-Prozesse für organisatorische Anforderungen. GitHub und Azure enthalten die Implementierung. Compliance-Nachweise und genehmigte Ausnahmen werden gesondert geführt.

### Anforderungen an die Querschnittskapitel

Die vier Querschnittskapitel sind Q01 Networking & Connectivity, Q02 Monitoring & Observability einschließlich Security Monitoring, Q03 Identity & Access Management mit Human IAM und Workload IAM sowie Q05 Backup & Recovery. Sie sind keine Service Steckbriefe. Q04 bleibt als historische Kennung reserviert, vorhandene Verweise auf den Workload-IAM-Unterabschnitt werden geprüft und kontrolliert überführt. Eine zusätzliche IAM-Familie entsteht nicht.

Ein Querschnittskapitel hat folgende Grundstruktur: Ziel und Geltungsbereich, Architektur und Schnittstellen, zentrale Plattformleistungen und Grenzen, übergreifende technische Vorgaben einschließlich Durchsetzung und erwarteter Nachweise, Mitwirkung beim Onboarding, Verantwortlichkeiten, technische Cloud-Control-Beiträge, zugehörige Service Steckbriefe, offene Punkte (intern und zuletzt). Konkrete Konfigurationsparameter der bereitstellenden und konsumierenden Services verbleiben in ihren jeweiligen Steckbriefen. Organisatorische Abläufe bleiben in den führenden Verfahren. Die Kapitel besitzen keinen eigenen Service-Freigabestatus nach dem Muster eines technischen Service Steckbriefs. Verbindlichkeit und Freigabe der übergreifenden Plattformvorgaben nach der zuständigen Regelung dokumentieren.

Im vorhandenen Plattformkonzept (Arbeitsfassung 0.9 vom 22.11.2026) werden Netzwerk, DNS und Webveröffentlichung aus 3.2–3.4 zu Q01 zusammengeführt, IAM aus 3.5 und den Identitätsanteilen aus 3.6 zu Q03, Monitoring aus 3.8 und den technischen Anteilen von 4.2/4.3 zu Q02, Backup aus 4.6 und den Sicherungsanteilen aus 3.6/3.9 zu Q05. Kapitel 4 behält die betrieblichen Prozessanschlüsse. Vor einer tatsächlichen Umstrukturierung aktuelle Fassung und vorhandene Verweise prüfen.

Zunächst werden je Thema ein schlanker Rahmen und bereits geltende Bankanforderungen festgehalten. Für die 19 zugehörigen Services werden zunächst Stakeholder-Abstimmungsentwürfe erstellt und die fachlichen Grundlagen abgestimmt. Bei der anschließenden technischen Ausarbeitung werden übergreifende Kandidaten in der bestehenden internen Arbeitszuordnung gesammelt. Sie erhalten einen bestätigten führenden Regelungsort erst nach Konsolidierung und fachlicher Entscheidung. Das jeweilige Querschnittskapitel wird dann fertiggestellt und seine zugehörigen Service Steckbriefe werden dagegen harmonisiert. Die übrigen 25 Services können bereits in der Abstimmungsphase parallel vorbereitet werden. Ihre technische Finalisierung nutzt die bestätigten Querschnittsregeln. Fehlende zentrale Festlegungen blockieren die betroffene Finalisierung, nicht jede Entwurfsarbeit.

Bestehende Plattformvorgaben gelten bis zu ihrer kontrollierten Änderung weiter. Offene Kandidaten sind keine neuen verbindlichen Anforderungen. Vor einer Ausgliederung aus einem Service Steckbrief muss der zentrale Zielregelungsort existieren und die Konkretisierung beim Service erhalten bleiben.

### Querverweise und Vererbung

- Vor der Erstellung oder Fortschreibung eines Service Steckbriefs alle vier Querschnittskapitel auf Anwendbarkeit prüfen. Vor jedem geplanten Sollwert prüfen, ob der Gegenstand bereits führend geregelt ist.
- Je einschlägigem Querschnittskapitel grundsätzlich einen gebündelten Verweis verwenden. Allgemeine Vorgaben nicht als eigene Dienst-Sollwerte duplizieren. Konkrete Einstellungen, Rollen, Schnittstellen und Grenzen müssen für den Dienst unmittelbar nachvollziehbar bleiben.
- Dienst-zu-Dienst-Verweise nur bei einer tatsächlichen technischen Abhängigkeit oder einer außerhalb des Dienstes führend geregelten Einstellung. Keine künstlichen Gegenverweise oder Verweisketten. Stabile Kennungen und tatsächlich vorhandene Kapitelanker verwenden.
- In der bestehenden internen Quellen- und Kontrollzuordnung für einschlägige Anforderungen festhalten, ob sie zentral gelten, konkretisiert werden, begründet nicht anwendbar sind oder ungeklärt bleiben. Gemeinsame Ressourcenparameter konsistent halten. Keine neue manuell zu pflegende Liste einführen.
- Das Verweisregister automatisiert aus Dokumentverweisen und strukturierten Abhängigkeiten ableiten. Nach jeder schreibenden Bearbeitung Verweisziele und Kennungen mechanisch prüfen. Die fachliche Prüfung auf fehlende Konkretisierungen, Dopplungen und Widersprüche bleibt erforderlich. Änderungen an zentralen Vorgaben lösen eine gezielte Auswirkungsanalyse aus, auch für Dienste ohne sichtbaren Einzelverweis.

### Quellenprüfung bei der Erstellung

Vor Erstellung und Fortschreibung werden die verfügbaren DOXIS-Richtlinien und Cloud Controls, das Plattformkonzept, der Bestandsnachweis, die Repository-Dokumentation sowie die einschlägigen Microsoft Service Guides, Security Baselines und Best Practices geprüft. Quellen und fachliche Herleitungen werden intern nachvollziehbar gehalten. Unbelegte Aussagen werden nicht als beschlossene Vorgabe oder wirksame Implementierung ausgegeben. Repository-Code belegt deklarierte Konfiguration, nicht automatisch deren wirksamen Zustand. Bei fehlenden Originalrichtlinien bleibt die Quellenprüfung offen. Der aktuelle Bestandsstatus wird nicht als Bestandteil des Sollstandards wiederholt.

### Verbindliche Übernahme der bisherigen Steckbriefe

Der neue Zuschnitt ist eine fachliche Migration, keine Neuerhebung ohne Vorgeschichte. Die vorhandenen Servicefamilien-Steckbriefe einschließlich Sollkatalog, Betriebsmodell, Mitwirkungspflichten, Wiederherstellungsverfahren, Leistungsgrenzen und offener Entscheidungen sind vor Erstellung jedes neuen Steckbriefs auszuwerten. Sie enthalten bereits DZ-HYP-spezifische Anforderungen und sind eine eigenständige Arbeitsgrundlage neben DOXIS, Cloud Controls, Plattformkonzept, Code und Herstellerdokumentation. Ein alter Entwurf allein ist jedoch kein Freigabe- oder Wirksamkeitsnachweis.

Für jede einschlägige alte Anforderung wird intern dokumentiert, wo sie künftig führend geregelt wird. Dabei sind folgende Entscheidungen möglich:

| Behandlung | Bedeutung |
| --- | --- |
| Übernehmen | Inhaltlich gültige dienstspezifische Sollvorgabe in den neuen Service Steckbrief übertragen. Konkrete Werte und Bedingungen erhalten, sofern fachlich bestätigt oder als Entwurf gekennzeichnet. |
| Konkretisieren oder korrigieren | Unvollständige, technisch unzutreffende oder widersprüchliche Vorgabe gezielt überarbeiten und die Änderung begründen. |
| Zentralisieren | Dienstübergreifende Vorgabe im Plattformkonzept führen und den dienstspezifischen Anteil im Steckbrief konkretisieren. |
| Anderen Dienst zuordnen | Vorgabe beim tatsächlich verantworteten technischen Dienst führen. |
| Prozessual zuordnen | Organisatorische Kontrollanteile dem führenden ITSM- oder Fachprozess zuweisen. Fehlende Integration im letzten internen Abschnitt vermerken. |
| Offenhalten | Fehlende Entscheidungen und Nachweise als offene Punkte erhalten, ohne sie als bestätigten Standard auszugeben. |
| Entfallen | Nicht anwendbare, überholte oder doppelte Anforderung nur mit dokumentierter Begründung aus dem Zielbestand entfernen. |

Alte Kennungen bleiben historisch nachvollziehbar. Werden Anforderungen aufgeteilt oder zusammengeführt, wird in der vorhandenen internen Quellen- und Kontrollzuordnung Alt-Kennung → führender Regelungsort / Zielkennung gepflegt. Keine neue manuelle Parallelmatrix erforderlich. Bei bereits extern referenzierten Kennungen muss der Referenzübergang vor Archivierung der alten Dokumente geprüft werden. Keine bloße Umnummerierung und keine stillschweigende Entschärfung. Auch alte Mitwirkungspflichten ohne zukünftige eigene Kennung müssen inhaltlich erhalten bleiben, soweit weiterhin einschlägig.

Vor Abnahme ist der neue Steckbrief gegen die einschlägigen Altdokumente auf fachlichen Verlust zu prüfen. Ein kürzerer Steckbrief ist nur dann besser, wenn alle weiterhin relevanten Anforderungen entweder konkret geregelt oder einem eindeutig führenden Regelungsort zugeordnet sind. Der vollständige Migrationsnachweis verbleibt intern. Offene Konflikte und noch fehlende Zielregelungsorte stehen am Dokumentende. Die 44 Service Steckbriefe und vier Querschnittskapitel werden dadurch nicht neu zugeschnitten.

Der Skill muss das Dokumentationsinventar aus beiden Tabellen dynamisch verarbeiten. Er unterscheidet die vier Plattformkapitel von den 44 Steckbriefen und den elf rein navigierenden Servicefamilien. Er prüft je Dienst genau einen führenden Dokumentationsort und verhindert doppelte Familien für bereits zugeordnete Querschnittsdienste. Er prüft die einheitliche Struktur, den Sollkatalog einschließlich Control-IDs und Nachweismethode, die Anwendung der Querschnittsanforderungen, die Abgrenzung der Wiederherstellungsleistung, die Onboarding-Beiträge, die abgeleitete Kontrollübersicht, die nachvollziehbare Übernahme beziehungsweise begründete Zuordnung der Altanforderungen und den letzten internen Abschnitt. Die fachliche Prüfung durch den Menschen bleibt erforderlich. Der Skill prüft je Bearbeitungsstand unterschiedliche Pflichtinhalte. Die technische Anpassung der vorhandenen Skill-Dateien und Prüfskripte ist im [GitHub-Integrationsauftrag](../skill-update/SKILL_UPDATE_AUFTRAG.md) beschrieben.

## 8. Grundlagen

- DZ HYP – Konzept des Cloud-Servicekatalogs V8.1, 12.12.2026 (unveränderte fachliche Grundlage und Dienstliste).
- DZ HYP – Modell der Servicesteckbriefe V6 und Konzept des Cloud-Servicekatalogs V7, 11.12.2026 (Dienstzuschnitt und Inventarzuordnung).
- Inventurabgleich zum Zuschnitt der Service Steckbriefe, 11.12.2026 (dienstbezogene Bestandsnachweise).
- DZ HYP – Risikobasiertes Azure Onboarding und Change Management, Konzeptvorschlag vom 10.11.2026 (Servicefreigabe und Workload-Onboarding). Verbindlichen Verfahrensstand vor Freigabe bestätigen.
- Cloud Controls Arbeitsdatei vom 07.10.2026 und technologiespezifische Umsetzung vom 21.10.2026 (bestehende Kontrollgrundlage, noch gegen DOXIS zu validieren).
- Microsoft Cloud Adoption Framework, Well-Architected Framework und Microsoft Cloud Security Benchmark (fachliche Referenzen).
- Vorhandene Servicefamilien-Steckbriefe als Migrationsgrundlage, insbesondere „15 Identity & Access Services – Servicebrief“, Fassung 3.0 vom 09.12.2026 für die IAM-Aufteilung.
- Aktuelle fachliche Festlegungen zur Standardisierung, Kontrollabdeckung, Kennungssystematik und Workload-Mitwirkung vom 12.12.2026.

Die ursprünglichen Inventurzahlen wurden unverändert aus V7 übernommen. Es erfolgte keine neue Live-Inventur. Der Bestandswiderspruch zu AVD und die vorläufige Einordnung von Bing Grounding bleiben bestehen. Die 80-Prozent-Abdeckung, die neue Struktur und das Kontrollmodell sind Zielvorgaben, keine bestätigten Betriebs- oder Freigabenachweise.
