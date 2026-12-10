# 02 Database Services – Servicebrief

*DZ HYP | Servicebeschreibung und technischer Sollkatalog*

Fassung 1.0 – Entwurf | 09.12.2026

| Merkmal | Beschreibung |
| --- | --- |
| Servicefamilie | 02 Database Services |
| Leistungsprofile | P1 Verwaltete relationale Datenbank im Dienst mit logischem Server und mehreren Datenbanken. P2 Verwalteter relationaler Datenbankserver mit eigener Instanz, in zwei Ausprägungen für die beiden quelloffenen Maschinen. Ein Datenbanksystem auf einer eigenständigen Maschine, eine verwaltete Instanz mit vollem Sprachumfang, der dokumentorientierte Dienst und der Tabellendienst eines Speicherkontos sind nicht freigegeben |
| Service Owner und Ansprechpartner | IT-CT |
| Bereitstellung | Zentral über den Bereitstellungsweg der Plattform. Jeder Server entsteht mit abgeschaltetem öffentlichem Netzzugang, privater Anbindung, erzwungener Transportverschlüsselung und einem Administrator aus dem Verzeichnis |
| Standort | Germany West Central ist der Regelstandort. West Europe und Sweden Central tragen bestehende Server und sind für neue Server nicht vorgesehen |
| Angestrebtes Schutzprofil | T2 · I2 · A2 · V2 · D1 |
| Dokumentstatus | Entwurf |
| Produktstatus | Freigegeben für P1 und P2. Eine verbindliche interne Verfügbarkeitszusage besteht nicht, siehe Abschnitt 5 |
| Reifegrad des Angebots | Angeboten und genutzt. Die zonenübergreifende Hochverfügbarkeit, eine einheitliche Aufbewahrungsdauer der dienstinternen Sicherung, die georedundante Sicherung bei den Servern mit eigener Instanz, die abgeschaltete lokale Authentisierung bei den quelloffenen Maschinen und die Auswertung der Messwerte sind noch nicht erreicht, siehe Abschnitt 5 |

Kurzbeschreibung für den Servicekatalog: Database Services stellt verwaltete relationale Datenbanken als zentralen Service bereit. Ein Workload erhält je Umgebungsstufe einen Datenbankserver, der privat angebunden ist, über das öffentliche Netz nicht erreichbar ist, seine Daten im Ruhezustand und im Transport verschlüsselt und seinen administrativen Zugang über eine Gruppe des Verzeichnisses führt. Der Hersteller erbringt die Datenbankmaschine, ihre Wartung und ihre dienstinterne Sicherung. Die Plattform setzt die Dienstkonfiguration und bindet den Server in Netz, Überwachung und Berechtigungsvergabe ein. Das Datenmodell, die Rechte innerhalb der Datenbank, die Abfragen und die fachliche Richtigkeit der Daten bleiben beim Workload-Team.

Geltungsbereich: Der Brief gilt für die verwalteten relationalen Datenbankdienste der Azure-Plattform, einschließlich ihrer Netzanbindung, ihrer Authentisierung, ihrer Verschlüsselung, ihrer dienstinternen Sicherung, ihres Fassungsstands, ihrer Hochverfügbarkeit, ihrer Protokollierung und ihres Lebenszyklus. Er gilt nicht für die Entstehung des Spoke-Netzes und des privaten Endpunkts, nicht für die Entstehung der Identitäten und Rollenzuweisungen, nicht für die Fristen und Tabellenpläne der Protokollablage, nicht für die Sicherung in einem Tresor, nicht für die Haltung eines Verschlüsselungsschlüssels und nicht für die Detektionsinhalte und die Vorfallsbearbeitung. Er gilt ebenso nicht für die Daten selbst, also nicht für das Datenmodell, die Schemaänderungen, die Rechte innerhalb der Datenbank und die fachliche Richtigkeit. Die drei Maschinen dieser Familie sind ein Angebot, aber nicht dieselbe Technik. Netzmodell, Authentisierung, Aufbewahrung, Redundanz der Sicherung und das Ziel einer Wiederherstellung unterscheiden sich je Maschine, und eine Einstellung der einen ist nicht ungeprüft auf eine andere zu übertragen. Die dienstinterne Sicherung des Dienstes ist eine Rückfallebene innerhalb des Dienstes. Sie überdauert den Verlust des Servers nur, soweit sie georedundant abgelegt ist, und sie ersetzt keine Archivierung, weil ihre Aufbewahrung nach Tagen und nicht nach fachlichen Fristen bemessen ist.

Lesehilfe. Die Spalte Zuständigkeit benennt die Stelle, die die Einstellung setzt oder den Dienstbestandteil bereitstellt. Die Spalte Trägt beschreibt einen Beitrag zu T Vertraulichkeit, I Integrität, A Authentizität, V Verfügbarkeit und D Datenschutz. Ein Eintrag D1 bedeutet keine automatische Freigabe personenbezogener Daten. Die Spalte Kennung trägt die stabile Nummer einer Vorgabe, auf die andere Dokumente verweisen. Eine Kennung wird nie neu vergeben. Der Hinweis festzulegen kennzeichnet eine inhaltlich offene Vorgabe, deren Entscheidung in Abschnitt 5 steht. Ein Sollwert ohne diesen Hinweis gilt als entschieden. Dieser Brief unterscheidet durchgehend zwischen der Dienstebene, auf der der Server als Azure-Ressource entsteht und konfiguriert wird, und der Datenebene innerhalb der Datenbank, auf der Schemata, Rollen und Rechte wirken. Eine Vorgabe auf der Dienstebene ist zentral erhebbar und durchsetzbar, eine Vorgabe auf der Datenebene ist es nicht. Wo eine Vorgabe nur für eine der drei Maschinen gilt, nennt der Sollwert das ausdrücklich. Ein Sollwert beschreibt den Zielzustand und nicht den heutigen Bestand, der Abgleich dazu steht in Abschnitt 5.

## Verhältnis zu den übrigen Steckbriefen

Dieser Brief legt fest, wie ein verwalteter Datenbankserver aussieht, wie auf ihn zugegriffen wird und wie seine dienstinterne Sicherung beschaffen ist. Für alles, was eine Querschnittsfamilie allgemein festlegt, trägt er allein die Ausprägung dieses Dienstes und wiederholt die dortigen Sollwerte nicht.

| Thema | Festgelegt in diesem Brief | Festgelegt im anderen Steckbrief |
| --- | --- | --- |
| Private Anbindung und Namensauflösung | Dass ein Server ohne öffentlichen Netzzugang betrieben wird und welches Netzmodell je Maschine gilt | Aufbau des privaten Endpunkts, Zielsubnetz, Subnetzdelegation und Namensauflösung in Familie 05 Networking & Connectivity, Abschnitt 1.8 Private Anbindung der Plattformdienste |
| Subnetzdelegation für ein eigenes Netzmodell | Dass zwei der drei Maschinen ein eigenes Subnetz benötigen und dass dieses Subnetz keinem anderen Dienst dient | Schnitt, Delegation und Filterung eines Subnetzes in Familie 05 Networking & Connectivity, Abschnitt 1.4 Segmentierung auf Subnetzebene |
| Zugelassene Herkunftsnetze | Dass eine Verbindung allein aus benannten Netzen zugelassen ist und dass eine Adressregel am Server die Ausnahme ist | Zentrale Verkehrsfilterung und erzwungener Pfad in Familie 05 Networking & Connectivity, Abschnitt 1.5 Zentrale Verkehrsfilterung |
| Rollen, Befristung und Rezertifizierung | Welche Rollen an diesem Dienst gebraucht werden und auf welcher Ebene sie zugewiesen werden | Entstehung der Identitäten, Vergabeebene, Befristung und Rezertifizierung in Familie 15 Identity & Access Services, Abschnitt 1.5 Rollenmodell, Fachrollen und Vergabeebenen |
| Aktivierung administrativer Rechte | Dass ein administrativer Zugang zum Datenbankserver nicht dauerhaft wirkt | Aktivierungsweg, Begründungspflicht und Höchstdauer in Familie 15 Identity & Access Services, Abschnitt 1.6 Privilegierter Zugriff und Aktivierung von Rollen |
| Technische Identität einer Anwendung | Dass eine Anwendung sich über eine Verzeichnisidentität anmeldet und nicht über ein Datenbankkennwort | Entstehung und Lebenszyklus der technischen Identität in Familie 15 Identity & Access Services, Abschnitt 1.8 Technische Identitäten für Azure-Ressourcen |
| Verbleibende Datenbankkennwörter | Dass ein noch benötigtes Datenbankkennwort nicht im Code und nicht im Zustand des Bereitstellungswegs liegt | Ablage, Abruf, Rotation und Lebenszyklus eines Geheimnisses in Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.7 Lebenszyklus von Geheimnissen |
| Verschlüsselungsschlüssel im Ruhezustand | Dass die Ablage verschlüsselt ist und welche Folge die Schlüsselhoheit für die Wiederherstellbarkeit hat | Haltung, Rotation und Lebenszyklus eines von der Bank verwalteten Schlüssels in Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.5 Kryptographie und Schlüsselverwaltung |
| Serverzertifikat und Zertifikatsprüfung | Dass der Aufrufer das Zertifikat des Servers prüft und welche Mindestversion des Transportprotokolls gilt | Herkunft, Gültigkeit und Erneuerung eines Zertifikats in Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.6 Zertifikate |
| Protokollierung und Aufbewahrung | Welche Protokollkategorien dieser Dienst anbietet, welche davon der Pflicht unterliegen und auf welcher Ebene sie entstehen | Aufnahmepfad, Arbeitsbereichsmodell, Tabellenpläne und Aufbewahrungsfrist in Familie 13 Monitoring & Observability, Abschnitt 1.5 Datenaufnahme, Protokollklassen und Agenten |
| Empfängerklasse und Reaktionsweg | Welcher Empfängerklasse ein Signal dieses Dienstes zugeordnet ist | Die vier Empfängerklassen, ihre Bedeutung und der Zustellweg in Familie 13 Monitoring & Observability, Abschnitt 1.8 Visualisierung, Alarmierung und Betriebsübergabe |
| Dienstinterne Sicherung gegen Sicherung in einem Tresor | Umfang, Aufbewahrung, Redundanz und Wiederherstellungsweg der dienstinternen Sicherung, und dass sie den Verlust des Servers nur georedundant überdauert | Tresorbetrieb, Tresorhärtung, Sicherungsrichtlinie, Aufbewahrung über die dienstinterne Frist hinaus und Wiederherstellungsorganisation in Familie 14 Backup & Recovery Services, Abschnitt 1.5 Umfang der Sicherung |
| Signale an der Sicherungsstrecke | Dass die dienstinterne Sicherungsstrecke dieses Dienstes zu überwachen ist | Die Signale auf einen fehlgeschlagenen Sicherungslauf und auf eine Änderung der Sicherungsrichtlinie in Familie 14 Backup & Recovery Services, Abschnitt 1.9 Überwachung der Sicherungsläufe |
| Detektion und Vorfälle | Dass die Zugriffsprotokolle und die Befunde der Datenbanküberwachung für die Detektion bereitgestellt werden | Detektionsinhalte, Auswahl der Detektionsquellen und Vorfallsbearbeitung in Familie 16 Security Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Datenbank auf einer eigenständigen Maschine | Dass ein selbst betriebenes Datenbanksystem nicht zu dieser Familie gehört und dass das verwaltete Angebot vorzuziehen ist | Maschine, Datenträger, Betriebssystemaktualisierung und Sicherung der Maschine in Familie 06 Compute Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Datenbank innerhalb eines Clusters | Dass ein zustandsbehafteter Fachdienst über diesen Dienst und nicht im Cluster betrieben wird | Dass ein Cluster keine Datenhaltung ersetzt, in Familie 07 Kubernetes Services, Abschnitt 1.10 Dauerhafte Datenträger und clusterinterne Ablage |
| Ablage von Dateien und Objekten | Dass eine Datenbank keine Ablage für Dateien und Objekte ist und dass große Inhalte außerhalb zu halten sind | Objektspeicher und Dateifreigaben in Familie 01 Storage Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Analytische Weiterverarbeitung | Dass dieser Dienst die Verarbeitung laufender Geschäftsvorfälle trägt und keine analytische Auswertung | Analyseplattformen und ihre Datenhaltung in Familie 11 Data & Analytics Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |

## 1. Sollkatalog – Zielkonfiguration

### 1.1 Schutzprofil und Geltungsbereich

| Zielklasse | Bedeutung für den Service | Wesentliche Beiträge des Sollkatalogs |
| --- | --- | --- |
| T2 – Vertraulichkeit hoch | Die Datenbank hält die Fachdaten einer Anwendung vollständig und im Klartext für jede berechtigte Abfrage. Ein offener öffentlicher Endpunkt macht den Server aus dem Internet erreichbar, und ein Datenbankkennwort ist ein Zugang ohne Bindung an eine Person | DBS-11 für den abgeschalteten öffentlichen Zugang, DBS-14 für die private Anbindung, DBS-26 für die abgeschaltete lokale Authentisierung, DBS-31 für den Berechtigungsumfang |
| I2 – Integrität hoch | Der häufigste Schaden an diesem Dienst ist eine fehlerhafte Anweisung, die Daten verändert oder löscht, und sie erzeugt keine Störung. Die dienstinterne Sicherung ist die einzige Rückfallebene, und ihre Aufbewahrungsdauer begrenzt, wie weit zurück ein Fehler noch behebbar ist | DBS-60 für die dienstinterne Sicherung, DBS-62 für die Aufbewahrungsdauer, DBS-68 für den Wiederherstellungsweg, DBS-73 für die Wiederherstellungsprobe |
| A2 – Authentizität hoch | Nachweisbar sein muss, welche Identität welche Abfrage ausgeführt hat. Eine Anmeldung über ein geteiltes Datenbankkennwort ist keiner Person zuzuordnen, und eine Handlung innerhalb der Datenbank erscheint in der Vorgangsprotokollierung von Azure nicht | DBS-22 für den Administrator aus dem Verzeichnis, DBS-26 für die abgeschaltete lokale Authentisierung, DBS-86 für die Zugriffsprotokolle, DBS-88 für die Protokollierung der Anmeldungen |
| V2 – Verfügbarkeit hoch | Jede Anwendung, die ihre Daten hier hält, ist ohne diesen Dienst nicht arbeitsfähig, und zwar auch dann nicht, wenn sie selbst läuft. Eine Wiederherstellung erzeugt bei allen drei Maschinen ein neues Ziel und verlangt die Umschaltung der Anwendung | DBS-75 für die Hochverfügbarkeit, DBS-77 für die Zonenverteilung, DBS-70 für die georedundante Sicherung, DBS-93 für die ausgewerteten Messwerte |
| D1 – Datenschutzklasse | Die Datenbank hält regelmäßig personenbezogene Fachdaten. Die dienstinterne Sicherung hält sie über die Löschung in der Datenbank hinaus vor, so dass eine Löschpflicht nicht mit dem Löschbefehl endet. Der Ablageort entscheidet zugleich über den Ort der Verarbeitung, und die Redundanz der Sicherung über einen zweiten Ort | DBS-04 für den Standort, DBS-70 für den Ort der zweiten Kopie, DBS-62 für die Aufbewahrung, Abschnitt 6 für den Umgang mit personenbezogenen Daten |

Schutzbedarfsvererbung: Ein Datenbankserver trägt den höchsten Schutzbedarf aller Datenbestände, die auf ihm liegen. Werden Datenbanken unterschiedlicher Klassifizierung auf einem Server geführt, ist nach der kumulierten Wirkung zu klassifizieren, weil Netzzugang, Administrator, Fassungsstand und Sicherungsprofil am Server und nicht an der einzelnen Datenbank hängen. Eine erzwungene Trennung innerhalb eines Servers besteht nicht. Verlangt eine Anwendung sie, ist ein eigener Server zu betreiben, und der Weg dazu ist in Abschnitt 5.1 als offener Punkt geführt. Ein höherer Verfügbarkeitsanspruch verlangt eine eigene Ausgestaltung über zwei Regionen und wird durch einen einzelnen Server nicht erreicht. Die Datenschutzklasse D1 beschreibt die zulässige Datenklasse und keine eigenständige technische Schutzfunktion.

### 1.2 Dienstwahl, Bereitstellung und Umgebungstrennung

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| DBS-01 | Angebotsform | Eine Datenbank wird als verwalteter Dienst bezogen. Der Hersteller erbringt die Datenbankmaschine, ihre Wartung und ihre dienstinterne Sicherung. Ein selbst betriebenes Datenbanksystem auf einer eigenständigen Maschine ist nicht Teil des Angebots. | IT-CT | I2 · V2 |
| DBS-02 | Wahl der Maschine | Die Maschine richtet sich nach dem fachlichen Bedarf der Anwendung und ist mit der Aufnahme festgelegt. Sie ist nachträglich nicht ohne Datenübernahme austauschbar. | Workload-Team | — |
| DBS-03 | Zuschnitt eines Servers | Ein Server trägt die Datenbanken eines Workloads und einer Umgebungsstufe. Ein Server über mehrere Workloads hinweg entsteht nur mit einer begründeten Festlegung zur Trennung. | IT-CT | T2 |
| DBS-04 | Regionszuordnung | Ein Server entsteht im Regelstandort. Ein bestehender Server in einer anderen zugelassenen Region bleibt dort, und ein neuer Server entsteht dort nicht. | IT-CT | D1 |
| DBS-05 | Trennung der Umgebungsstufen | Entwicklungs-, Integrations- und Produktionsumgebung laufen auf getrennten Servern. Ein Zugriff aus einer nicht produktiven Umgebung auf produktive Daten besteht nicht. | IT-CT | T2 · D1 |
| DBS-06 | Produktive Daten in nicht produktiven Umgebungen | Produktive Daten gelangen nicht unverändert in eine nicht produktive Umgebung. Werden sie zur Erprobung benötigt, sind sie vorher zu verfremden. | Workload-Team | T2 · D1 |
| DBS-07 | Bereitstellungsweg | Ein Server und jede Änderung an seiner Dienstkonfiguration entstehen über den Bereitstellungsweg der Plattform. Eine Änderung am Portal ist eine Abweichung und wird in den Bereitstellungsweg zurückgeführt. | IT-CT | I2 · A2 |
| DBS-08 | Änderungen an der Datenebene | Eine Änderung am Schema oder an den Rechten innerhalb einer Datenbank entsteht aus einem beschriebenen und nachvollziehbaren Lauf. Eine Änderung von Hand an der laufenden Datenbank ist eine Abweichung und wird festgehalten. | Workload-Team | I2 · A2 |
| DBS-09 | Kennzeichnung | Ein Server trägt die Pflichtkennzeichen der Plattform für Verantwortlichkeit, Kostenstelle, Umgebungsstufe und Schutzbedarf. Die Kennzeichen entstehen bei der Bereitstellung und nicht danach. | IT-CT | — |
| DBS-10 | Einheitlichkeit je Maschine | Die Server derselben Maschine folgen innerhalb einer Umgebungsstufe demselben Netzmodell, demselben Authentisierungsmodell und demselben Sicherungsprofil. Abweichungen je Server sind begründet und befristet. | IT-CT | I2 |

### 1.3 Netzzugang und private Anbindung

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| DBS-11 | Öffentlicher Netzzugang | Der öffentliche Netzzugang eines Datenbankservers ist abgeschaltet. Der Server ist aus dem Internet nicht erreichbar. | IT-CT | T2 |
| DBS-12 | Ausnahme vom abgeschalteten Zugang | Verlangt ein Dienst außerhalb des Unternehmensnetzes den Zugriff, ist der öffentliche Zugang eine begründete, befristete und einzeln genehmigte Ausnahme. Sie setzt die Begrenzung auf benannte Adressbereiche nach DBS-17 voraus. | IT-CT | T2 |
| DBS-13 | Netzmodell beim Dienst mit logischem Server | Der logische Server wird über einen privaten Endpunkt angebunden. | IT-CT | T2 |
| DBS-14 | Netzmodell bei den Servern mit eigener Instanz | Ein Server mit eigener Instanz wird über die Einbindung in ein eigenes, dafür vorgesehenes Subnetz angebunden. Welches der beiden möglichen Netzmodelle je Maschine gilt, ist festzulegen, und bis dahin bleibt der Bestand gemischt. | IT-CT | T2 |
| DBS-15 | Eigenes Subnetz | Ein Subnetz für die Einbindung eines Datenbankservers dient keinem anderen Dienst und trägt keine weitere Ressource. | IT-CT | T2 |
| DBS-16 | Namensauflösung | Ein Server wird über seinen Namen und nicht über eine Adresse angesprochen. Die zugehörige private Namenszone liegt in der zentralen Verwaltung der Namensauflösung. | IT-CT | T2 · V2 |
| DBS-17 | Adressregeln am Server | Eine Adressregel am Server ist die Ausnahme und nennt einen benannten Adressbereich mit erkennbarem Zweck. Eine Regel ohne erkennbaren Zweck, eine Regel über den gesamten Adressraum und die pauschale Freigabe für dienstinterne Adressen des Herstellers sind nicht zugelassen. | IT-CT | T2 |
| DBS-18 | Nachweis einer Adressregel | Jede Adressregel ist einem Antrag mit Zweck, Antragsteller und Frist zugeordnet. Eine Regel ohne diesen Nachweis wird entfernt. | IT-CT | T2 · A2 |
| DBS-19 | Zugelassene Herkunftsnetze | Eine Verbindung zum Datenbankserver kommt allein aus den benannten Netzen der Anwendung, des Betriebs und des Bereitstellungswegs. | IT-CT | T2 |
| DBS-20 | Administrativer Zugangsweg | Die Administration eines Servers läuft über einen benannten Verwaltungsweg innerhalb des internen Netzes. Ein direkter Zugang von einem Arbeitsplatzgerät ohne diesen Weg ist nicht zugelassen. | IT-CT | T2 · A2 |
| DBS-21 | Ausgehende Verbindungen des Servers | Ein Datenbankserver baut keine eigenen ausgehenden Verbindungen zu Zielen außerhalb der Plattform auf. Benötigt eine Dienstfunktion ein solches Ziel, ist es benannt und ausdrücklich zugelassen. | IT-CT | T2 |

Abgrenzung: Dass ein privater Endpunkt entsteht, wie sein Zielsubnetz aussieht, wie ein Subnetz an einen Dienst delegiert wird und wie die private Namenszone mit dem Netz verknüpft wird, steht in Familie 05 Networking & Connectivity, Abschnitt 1.8 Private Anbindung der Plattformdienste. Die zentrale Filterung steht dort in Abschnitt 1.5 Zentrale Verkehrsfilterung. Dieser Brief legt fest, welches Netzmodell je Maschine gilt und unter welchen Bedingungen eine Adressregel am Server zulässig ist.

Warum das Netzmodell je Maschine zu unterscheiden ist: Der Dienst mit logischem Server kennt den privaten Endpunkt. Die beiden Maschinen mit eigener Instanz kennen zusätzlich die Einbindung in ein Subnetz, und beide Wege schließen sich für einen bestehenden Server gegenseitig aus. Ein Wechsel ist kein Umschalten, sondern ein Neuaufbau mit Datenübernahme. Eine Einstellung des einen Modells ist deshalb nicht auf das andere übertragbar, und eine Vorgabe, die beides vermischt, ist für mindestens eine Maschine nicht umsetzbar.

### 1.4 Authentisierung und Berechtigungen

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| DBS-22 | Administrator des Servers | Der administrative Zugang eines Servers liegt auf einer Gruppe des Unternehmensverzeichnisses und nicht auf einem einzelnen Konto. | IT-CT | A2 |
| DBS-23 | Mitgliederbestand der Administratorgruppe | Die Gruppe trägt allein die Personen und technischen Identitäten, die den administrativen Zugang für ihre Aufgabe benötigen. Der Bestand ist regelmäßig zu überprüfen. | IT-CT | T2 · A2 |
| DBS-24 | Verzeichnisgestützte Anmeldung | Die Anmeldung über das Unternehmensverzeichnis ist am Server eingeschaltet. | IT-CT | A2 |
| DBS-25 | Ausschließliche Verzeichnisanmeldung beim Dienst mit logischem Server | Am logischen Server ist allein die verzeichnisgestützte Anmeldung zugelassen. Eine Anmeldung über ein Datenbankkennwort ist abgeschaltet. | IT-CT | T2 · A2 |
| DBS-26 | Lokale Authentisierung bei den Servern mit eigener Instanz | Die Anmeldung über ein Datenbankkennwort ist an einem Server mit eigener Instanz abgeschaltet, sobald die verzeichnisgestützte Anmeldung für alle Zugriffe eingerichtet ist. Ob die Abschaltung bei beiden quelloffenen Maschinen technisch möglich ist, ist festzulegen. | IT-CT | T2 · A2 |
| DBS-27 | Fortbestand eines Kennwortzugangs | Besteht ein Kennwortzugang weiter, ist er benannt, einer Verantwortung zugeordnet und befristet. Ein Zugang ohne benannten Zweck wird entfernt. | IT-CT | T2 · A2 |
| DBS-28 | Ablage eines noch benötigten Kennworts | Ein noch benötigtes Datenbankkennwort liegt in der zentralen Geheimnisverwaltung und nicht in einer Konfigurationsdatei, einer Verbindungszeichenfolge im Quelltext oder einer Bereitstellungsvariablen. | IT-CT | T2 |
| DBS-29 | Anmeldung einer Anwendung | Eine Anwendung meldet sich mit ihrer eigenen verwalteten Identität an und nicht mit einem Konto, das eine Person trägt. | Workload-Team | T2 · A2 |
| DBS-30 | Eigene Identität je Anwendung und Umgebungsstufe | Jede Anwendung und jede Umgebungsstufe trägt eine eigene Identität. Eine gemeinsam genutzte Identität über mehrere Anwendungen ist nicht zugelassen. | Workload-Team | T2 · A2 |
| DBS-31 | Berechtigungsumfang innerhalb der Datenbank | Eine Anwendungsidentität erhält allein die Rechte, die ihr fachlicher Zugriff benötigt. Ein administratives Recht innerhalb der Datenbank ist für den laufenden Betrieb nicht zugelassen. | Workload-Team | T2 · I2 |
| DBS-32 | Trennung von Lese- und Schreibrechten | Ein Zugriff, der allein liest, erhält kein Schreibrecht. Für auswertende Zugriffe besteht eine eigene Berechtigung. | Workload-Team | T2 · I2 |
| DBS-33 | Schemaänderungsrechte | Ein Recht zur Änderung des Schemas liegt nicht bei der Identität, mit der die Anwendung im Betrieb arbeitet. Es wird allein für den Änderungslauf verwendet. | Workload-Team | I2 |
| DBS-34 | Zugang von Personen zu produktiven Daten | Ein lesender oder schreibender Zugriff einer Person auf produktive Fachdaten ist begründet, zeitlich begrenzt und nachvollziehbar. Ein dauerhaft stehender Personenzugang zu produktiven Daten besteht nicht. | IT-CT | T2 · D1 |
| DBS-35 | Nachweis der Berechtigungsvergabe | Die innerhalb einer Datenbank vergebenen Rechte sind dokumentiert und gegen die Vergabe nachvollziehbar. Eine Rechtevergabe ohne Nachweis gilt als unberechtigt und wird zurückgenommen. | Workload-Team | T2 · A2 |

Abgrenzung: Der Mitgliederbestand der Verzeichnisgruppen, die Bedingungen ihrer Anmeldung und die Aktivierung privilegierter Rollen stehen in Familie 15 Identity & Access Services, Abschnitt 1.4 Gruppen, Namensschema und Berechtigungsvergabe sowie Abschnitt 1.6 Privilegierter Zugriff und Aktivierung von Rollen. Die verwaltete Identität einer Anwendung entsteht nach Abschnitt 1.8 Technische Identitäten für Azure-Ressourcen derselben Familie. Dieser Brief legt fest, welche Anmeldewege am Datenbankserver zugelassen sind und welchen Umfang eine Berechtigung innerhalb einer Datenbank hat.

Warum die Rechtevergabe innerhalb der Datenbank gesondert steht: Eine Rolle in Azure entscheidet über die Verwaltung des Servers und nicht über den Zugriff auf die Daten. Wer Daten lesen oder ändern darf, steht in der Datenbank selbst und ist über die Verwaltungsebene weder sichtbar noch durchsetzbar. Die Vorgaben DBS-31 bis DBS-35 liegen deshalb beim Workload-Team und sind allein über einen Nachweis prüfbar.

### 1.5 Transportverschlüsselung

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| DBS-36 | Erzwungene Verschlüsselung des Transports | Eine Verbindung zum Datenbankserver ist verschlüsselt. Eine unverschlüsselte Verbindung wird abgewiesen. | IT-CT | T2 · I2 |
| DBS-37 | Mindestfassung des Transportprotokolls | Der Server lässt allein die aktuell als sicher geltenden Fassungen des Transportprotokolls zu. Ältere Fassungen sind abgewiesen. | IT-CT | T2 |
| DBS-38 | Prüfung des Serverzertifikats durch den Aufrufer | Die Anwendung prüft das Zertifikat des Servers und bricht die Verbindung bei einer fehlgeschlagenen Prüfung ab. Eine Verbindung mit abgeschalteter Zertifikatsprüfung ist nicht zugelassen. | Workload-Team | T2 · I2 |
| DBS-39 | Verbindungszeichenfolge | Die Verbindungsangaben einer Anwendung verlangen die Verschlüsselung ausdrücklich und enthalten keine Rückfalloption auf eine unverschlüsselte Verbindung. | Workload-Team | T2 |
| DBS-40 | Einheitliche Vorgabe über die Maschinen | Die Mindestfassung des Transportprotokolls ist über alle drei Maschinen gleich. Lässt eine Maschine die Einstellung nicht zu, ist das als Abweichung festgehalten. | IT-CT | T2 |
| DBS-41 | Nachweis der Vorgabe | Die erzwungene Verschlüsselung und die Mindestfassung sind je Server nachweisbar. Ein Server ohne diesen Nachweis gilt als nicht geprüft. | IT-CT | T2 · A2 |

Abgrenzung: Die Verschlüsselung des Transports auf der Netzebene und die zentrale Vorgabe dazu stehen in Familie 05 Networking & Connectivity, Abschnitt 1.10 Transportverschlüsselung. Dieser Brief legt die Vorgaben am Datenbankdienst und an der Verbindung der Anwendung fest.

### 1.6 Verschlüsselung im Ruhezustand

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| DBS-42 | Verschlüsselung der Daten im Ruhezustand | Die Daten eines Datenbankservers sind im Ruhezustand verschlüsselt. Ein unverschlüsselter Bestand besteht nicht. | IT-CT | T2 |
| DBS-43 | Schlüsselhoheit | Ob die Verschlüsselung im Ruhezustand mit einem Schlüssel des Herstellers oder mit einem Schlüssel der Bank erfolgt, ist je Maschine festzulegen. Bis zur Festlegung gilt der Schlüssel des Herstellers. | IT-CT | T2 |
| DBS-44 | Voraussetzung eines eigenen Schlüssels | Wird ein Schlüssel der Bank verwendet, liegt er in der zentralen Schlüsselverwaltung, trägt einen Löschschutz und ist gegen die Verfügbarkeit der Datenbank abgestimmt. Ein nicht erreichbarer Schlüssel macht die Datenbank unbenutzbar. | IT-CT | T2 · V2 |
| DBS-45 | Verschlüsselung der Sicherungsdaten | Die dienstinterne Sicherung ist mit demselben Schutz verschlüsselt wie der Datenbestand. Eine Sicherung mit geringerem Schutz besteht nicht. | IT-CT | T2 · D1 |
| DBS-46 | Verschlüsselung der zugrunde liegenden Ablage | Die Verschlüsselung der Ablageschicht unterhalb des Dienstes ist nicht abschaltbar und wird durch den Hersteller erbracht. | Microsoft | T2 |
| DBS-47 | Zusätzliche Verschlüsselung der Infrastrukturschicht | Ob die zusätzliche Verschlüsselung der Infrastrukturschicht verlangt wird, ist festzulegen. Sie ist allein bei der Anlage eines Servers einschaltbar und für einen bestehenden Server nicht nachrüstbar. | IT-CT | T2 |
| DBS-48 | Verschlüsselung einzelner Felder | Eine Verschlüsselung einzelner Felder innerhalb der Datenbank erbringt die Anwendung. Sie ist dort vorzusehen, wo besonders schutzbedürftige Angaben auch gegenüber einem administrativen Zugang verborgen bleiben müssen. | Workload-Team | T2 · D1 |
| DBS-49 | Nachweis je Server | Die Art der Verschlüsselung im Ruhezustand und die Herkunft des verwendeten Schlüssels sind je Server nachweisbar. Lässt eine Maschine diesen Nachweis nicht zu, ist das als Erhebungsgrenze festgehalten. | IT-CT | T2 · A2 |

Abgrenzung: Der Tresor, die Erzeugung eines Schlüssels, seine Erneuerung, sein Löschschutz und die Berechtigung darauf stehen in Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.5 Kryptographie und Schlüsselverwaltung und Abschnitt 1.8 Löschschutz und Wiederherstellung. Dieser Brief legt fest, ob der Datenbankdienst einen eigenen Schlüssel verwendet und welche Folgen daran hängen.

Warum die Schlüsselhoheit je Maschine offen ist: Die drei Maschinen unterscheiden sich darin, wie ein eigener Schlüssel zu hinterlegen ist, wie ein Schlüsselwechsel wirkt und ob der Zustand der Verschlüsselung über die Verwaltungsebene überhaupt auslesbar ist. Bei einer der Maschinen trägt die Ressource kein Feld zur Herkunft des Schlüssels, so dass eine Vorgabe dort nicht nachweisbar wäre. Eine einheitliche Festlegung über alle drei ohne diese Unterscheidung wäre für mindestens eine Maschine nicht prüfbar.

### 1.7 Fassungsstand und Wartung

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| DBS-50 | Unterstützte Fassung | Ein Datenbankserver läuft auf einer Fassung, die der Hersteller unterstützt. Eine Fassung außerhalb der Unterstützung wird vor dem Ende des Unterstützungszeitraums gewechselt. | IT-CT | I2 · V2 |
| DBS-51 | Einheitliche Hauptfassung je Maschine und Umgebungsstufe | Die Server einer Maschine laufen innerhalb einer Umgebungsstufe auf derselben Hauptfassung. Eine abweichende Hauptfassung ist begründet und befristet. | IT-CT | I2 |
| DBS-52 | Einspielen der Wartungsstände | Wartungs- und Sicherheitsstände werden eingespielt, sobald der Hersteller sie bereitstellt. Ein Aufschub ist begründet und befristet. | Microsoft | I2 |
| DBS-53 | Wartungsfenster | Jeder Server trägt ein definiertes Wartungsfenster außerhalb der fachlichen Hauptzeit. Ein Server ohne gesetztes Fenster wird zu einem beliebigen Zeitpunkt gewartet. | IT-CT | V2 |
| DBS-54 | Staffelung der Wartungsfenster | Die Fenster der Umgebungsstufen liegen auseinander, so dass eine Wartung zuerst die nicht produktive Stufe trifft. | IT-CT | V2 |
| DBS-55 | Wirkung einer Wartung | Eine Wartung bringt eine Unterbrechung der Verbindung mit sich. Die Anwendung ist darauf ausgelegt, eine abgebrochene Verbindung erneut aufzubauen. | Workload-Team | V2 |
| DBS-56 | Wechsel der Hauptfassung | Ein Wechsel der Hauptfassung ist ein geplantes Vorhaben mit vorheriger Erprobung in einer nicht produktiven Umgebung. Er erfolgt nicht als Nebenwirkung einer Wartung. | IT-CT | I2 · V2 |
| DBS-57 | Nachweis des Fassungsstands | Der Fassungsstand ist je Server nachweisbar. Meldet eine Maschine eine andere Angabe als die tatsächlich laufende Fassung, gilt die ausführliche Angabe. | IT-CT | A2 |
| DBS-58 | Überwachung des Unterstützungsendes | Das Unterstützungsende der eingesetzten Fassungen wird fortlaufend beobachtet, so dass ein Wechsel vor dem Ende geplant werden kann. | IT-CT | V2 |
| DBS-59 | Erweiterungen und Zusatzbestandteile | Eine Erweiterung innerhalb der Datenbankmaschine ist benannt und ausdrücklich zugelassen. Eine nicht benannte Erweiterung wird nicht betrieben. | IT-CT | T2 · I2 |

Warum der Fassungsstand bei diesem Dienst eine eigene Vorgabe braucht: Die drei Maschinen geben ihre Fassung unterschiedlich aus. Eine Maschine nennt eine Fassungsnummer, die nicht dem laufenden Stand entspricht, und führt den tatsächlichen Stand in einem zweiten Feld. Eine andere nennt allein eine allgemeine Hauptfassung und keinen Baustand. Eine Vorgabe, die sich auf eine einzige Angabe stützt, liefert deshalb bei mindestens einer Maschine ein falsches Bild.

### 1.8 Dienstinterne Sicherung und Wiederherstellung

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| DBS-60 | Dienstinterne Sicherung | Jeder Datenbankserver führt die dienstinterne Sicherung des Herstellers. Eine Datenbank ohne eingerichtete dienstinterne Sicherung besteht nicht. | IT-CT | I2 · V2 |
| DBS-61 | Umfang der dienstinternen Sicherung | Die Sicherung erfasst den Datenbestand und erlaubt die Rückkehr zu einem Zeitpunkt innerhalb des Aufbewahrungszeitraums. | Microsoft | I2 |
| DBS-62 | Aufbewahrungsdauer der zeitpunktgenauen Wiederherstellung | Die Aufbewahrungsdauer richtet sich nach dem Schutzbedarf der Daten und ist über die Maschinen einheitlich. Welcher Wert gilt, ist festzulegen. Bis zur Festlegung bleibt der Bestand ungleich. | IT-CT | I2 · V2 |
| DBS-63 | Begründung der Aufbewahrungsdauer | Die gewählte Dauer ist gegen die Zeit begründet, die eine fehlerhafte Datenänderung üblicherweise bis zu ihrer Entdeckung braucht. Eine Dauer unterhalb dieser Zeit lässt den Fehler unbehebbar werden. | IT-CT | I2 |
| DBS-64 | Langfristige Aufbewahrung | Ob über die zeitpunktgenaue Wiederherstellung hinaus eine langfristige Aufbewahrung verlangt wird, ist je Datenbestand festzulegen. Eine fachliche oder rechtliche Aufbewahrungspflicht wird nicht durch die zeitpunktgenaue Wiederherstellung erfüllt. | IT-CT | I2 · D1 |
| DBS-65 | Abgrenzung gegen die Archivierung | Die dienstinterne Sicherung ist eine Rückfallebene für den Betrieb und keine Archivierung. Eine Aufbewahrungspflicht ist über einen eigenen Weg zu erfüllen. | IT-CT | D1 |
| DBS-66 | Löschschutz der Sicherungsdaten | Die Sicherungsdaten sind gegen eine Löschung durch einen administrativen Zugriff auf den Server geschützt. Eine Löschung des Servers darf die Rückfallebene nicht in demselben Schritt beseitigen. | IT-CT | I2 |
| DBS-67 | Löschung eines Servers | Die Löschung eines Datenbankservers ist durch eine Sperre geschützt. Die Sperre schützt den Server und nicht den Inhalt der Datenbank. | IT-CT | V2 |
| DBS-68 | Wiederherstellungsweg | Eine Wiederherstellung erzeugt ein neues Ziel und ändert den bestehenden Bestand nicht zurück. Der Weg umfasst die Prüfung des wiederhergestellten Stands und die Umschaltung der Anwendung. | IT-CT | I2 · V2 |
| DBS-69 | Beteiligung der Anwendung an der Wiederherstellung | Die Anwendung ist darauf ausgelegt, auf ein neues Ziel umgeschaltet zu werden. Eine feste Verdrahtung auf einen Servernamen ohne Umschaltmöglichkeit verlängert die Wiederherstellung um einen Änderungslauf. | Workload-Team | V2 |
| DBS-70 | Zweite Kopie der Sicherungsdaten | Die Sicherungsdaten eines produktiven Servers liegen zusätzlich an einem zweiten Ort. Welche Maschinen und welche Umgebungsstufen diese Vorgabe tragen, ist festzulegen. | IT-CT | V2 · D1 |
| DBS-71 | Wiederherstellung an einem anderen Ort | Ist eine zweite Kopie vorhanden, ist der Weg zur Wiederherstellung an einem anderen Ort beschrieben. Eine vorhandene Kopie ohne beschriebenen Weg ist keine Rückfallebene. | IT-CT | V2 |
| DBS-72 | Logische Löschung innerhalb der Datenbank | Eine fehlerhafte Anweisung, die Daten verändert oder löscht, erzeugt keine Störung des Dienstes. Die Erkennung liegt bei der Anwendung und nicht beim Dienst. | Workload-Team | I2 |
| DBS-73 | Wiederherstellungsprobe | Die Wiederherstellung ist je Maschine mindestens einmal jährlich geprobt und das Ergebnis festgehalten. Eine nicht geprobte Wiederherstellung ist keine belegte Rückfallebene. | IT-CT | I2 · V2 |
| DBS-74 | Nachweis der Sicherung je Server | Die eingerichtete Sicherung, ihre Aufbewahrungsdauer und die Redundanz ihrer Ablage sind je Server nachweisbar. | IT-CT | A2 · V2 |

Abgrenzung: Der Sicherungstresor, die Sicherungsrichtlinien, die Aufbewahrung und der Nachweis der Abdeckung für die über den zentralen Sicherungsdienst gesicherten Ressourcen stehen in Familie 14 Backup & Recovery Services, Abschnitt 1.5 Umfang der Sicherung sowie Abschnitt 1.6 Sicherungsrichtlinien und Aufbewahrung. Dieser Brief legt die dienstinterne Sicherung des Datenbankdienstes fest, die unabhängig davon besteht.

Warum die dienstinterne Sicherung die tragende Rückfallebene ist: Keine der drei Maschinen ist über den zentralen Sicherungsdienst gesichert. Die einzige vorhandene Rückfallebene ist die Sicherung des Dienstes selbst. Ihre Aufbewahrungsdauer ist damit nicht eine von mehreren Angaben, sondern die Grenze dafür, wie weit zurück eine fehlerhafte Datenänderung überhaupt noch behebbar ist. Sie unterscheidet sich im Bestand zwischen den Maschinen um den Faktor fünf, ohne dass dieser Unterschied aus dem Schutzbedarf der Daten begründet wäre.

### 1.9 Hochverfügbarkeit und Zonen

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| DBS-75 | Hochverfügbarkeit eines produktiven Servers | Ein produktiver Datenbankserver trägt eine Hochverfügbarkeit mit einem Bereitschaftsstand, der bei einem Ausfall die Last übernimmt. | IT-CT | V2 |
| DBS-76 | Hochverfügbarkeit in nicht produktiven Umgebungen | Ein Server einer nicht produktiven Umgebungsstufe trägt keine Hochverfügbarkeit. Ein Ausfall führt dort zu einer Unterbrechung bis zur Wiederherstellung durch den Dienst. | IT-CT | — |
| DBS-77 | Verteilung über Zonen | Der Bereitschaftsstand eines produktiven Servers liegt in einer anderen Verfügbarkeitszone als der aktive Stand. Ein Bereitschaftsstand in derselben Zone schützt nicht gegen den Ausfall einer Zone. | IT-CT | V2 |
| DBS-78 | Zonenredundanz beim Dienst mit logischem Server | Eine produktive Datenbank des Dienstes mit logischem Server ist zonenredundant ausgelegt. Die Einstellung setzt eine Rechenklasse voraus, die sie zulässt. | IT-CT | V2 |
| DBS-79 | Voraussetzung der Zonenredundanz | Verlangt die Zonenredundanz einen Wechsel der Rechenklasse, ist dieser Wechsel Teil der Festlegung und nicht ein nachgelagerter Schritt. Eine Vorgabe ohne die zugehörige Rechenklasse ist nicht umsetzbar. | IT-CT | V2 |
| DBS-80 | Umschaltung auf den Bereitschaftsstand | Die Umschaltung auf den Bereitschaftsstand erfolgt durch den Dienst. Die Anwendung verliert dabei ihre bestehenden Verbindungen und baut sie neu auf. | Microsoft | V2 |
| DBS-81 | Verhalten der Anwendung bei einer Umschaltung | Die Anwendung behandelt einen Verbindungsabbruch als vorübergehend und wiederholt die unterbrochene Arbeit. Ein Datenverlust durch eine nicht wiederholte Schreibanweisung liegt bei der Anwendung. | Workload-Team | I2 · V2 |
| DBS-82 | Zweite Region | Eine Ausgestaltung über zwei Regionen besteht nicht und ist mit dem Angebot nicht abgedeckt. Verlangt eine Anwendung sie, ist das eine eigene Festlegung. | IT-CT | V2 |
| DBS-83 | Geprüfte Umschaltung | Die Umschaltung auf den Bereitschaftsstand ist je Maschine mindestens einmal jährlich geprüft und das Ergebnis festgehalten. | IT-CT | V2 |
| DBS-84 | Nachweis der Verfügbarkeitsauslegung | Die eingerichtete Hochverfügbarkeit und die Zonenlage des Bereitschaftsstands sind je Server nachweisbar. | IT-CT | A2 · V2 |

Warum die Verfügbarkeitsauslegung der schwerste offene Punkt dieser Familie ist: Keiner der Server im Bestand trägt eine zonenübergreifende Auslegung. Beim Dienst mit logischem Server ist die Zonenredundanz an allen Datenbanken abgeschaltet, bei einer der beiden quelloffenen Maschinen ist die Hochverfügbarkeit durchgehend abgeschaltet, und bei der anderen liegt der vorhandene Bereitschaftsstand in derselben Zone wie der aktive Stand. Ein Ausfall einer Zone trifft damit jeden Server dieser Familie unmittelbar, und die Rückkehr läuft über eine Wiederherstellung aus der Sicherung mit einem neuen Ziel. Die Zielklasse V2 ist am Stichtag an keinem Server erreicht.

### 1.10 Protokollierung und Metriken

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| DBS-85 | Diagnoseeinstellung je Ressource | Jede Ressource dieser Familie trägt eine Diagnoseeinstellung. Die Einstellung entsteht über die Leitplanke der Plattform und nicht von Hand. | IT-CT | A2 |
| DBS-86 | Ebene der Diagnoseeinstellung | Die Einstellung liegt auf der Ebene, auf der der Dienst seine Protokolle führt. Beim Dienst mit logischem Server ist das die Datenbank und nicht der Server. | IT-CT | A2 |
| DBS-87 | Umfang der Protokollkategorien | Die Einstellung führt die Protokolle, die der Dienst anbietet, vollständig. Eine Auswahl einzelner Kategorien ist begründet. | IT-CT | A2 |
| DBS-88 | Protokollierung der Anmeldungen und der Rechteänderungen | Anmeldungen, fehlgeschlagene Anmeldeversuche und Änderungen an Rechten innerhalb der Datenbank sind protokolliert. | IT-CT | T2 · A2 |
| DBS-89 | Protokollierung der Datenzugriffe | Ob über die Anmeldung hinaus die einzelnen Datenzugriffe protokolliert werden, ist je Datenbestand festzulegen. Die Entscheidung wiegt die Nachvollziehbarkeit gegen die Menge der anfallenden Daten ab. | IT-CT | T2 · A2 · D1 |
| DBS-90 | Metrikkategorie | Die Messwerte eines Servers werden in die zentrale Protokollablage übernommen. Ein Signal auf einen Messwert ohne übernommene Vorgeschichte ist nicht auswertbar. | IT-CT | V2 |
| DBS-91 | Einheitliche Herkunft der Einstellungen | Die Diagnoseeinstellungen dieser Familie entstehen aus einer einzigen Herkunft. Eine von Hand gesetzte Einstellung neben einer über die Leitplanke gesetzten wird zurückgeführt. | IT-CT | A2 |
| DBS-92 | Ziel der Protokolle | Die Protokolle laufen in die zentrale Protokollablage der Plattform. Eine Ablage allein innerhalb des Workloads besteht nicht. | IT-CT | A2 |
| DBS-93 | Ausgewertete Messwerte | Je Server sind die Messwerte benannt, die auf eine Erschöpfung der Rechenklasse, des Speicherplatzes oder der Verbindungszahl hinweisen. Ein Messwert ohne benannte Auswertung trägt keinen Betrieb. | IT-CT | V2 |
| DBS-94 | Aufbewahrung der Protokolle | Die Aufbewahrungsdauer der Protokolle richtet sich nach der zentralen Vorgabe der Protokollablage. Eine eigene Dauer je Datenbankserver besteht nicht. | IT-CT | A2 · D1 |
| DBS-95 | Protokollierung innerhalb der Datenbank | Eine Protokollierung fachlicher Vorgänge innerhalb der Datenbank erbringt die Anwendung. Sie ist nicht Teil der Dienstprotokolle. | Workload-Team | A2 |
| DBS-96 | Nachweis der Protokollierung | Die vorhandene Diagnoseeinstellung, ihre aktiven Kategorien und ihr Ziel sind je Ressource nachweisbar. Eine Auswertung liest sowohl die einzeln geführten Kategorien als auch die als Gruppe geführten. | IT-CT | A2 |

Abgrenzung: Die Protokollablage selbst, die Aufnahme der Daten, die Tabellenpläne, die Aufbewahrung und die Kostenwirkung stehen in Familie 13 Monitoring & Observability, Abschnitt 1.5 Datenaufnahme, Protokollklassen und Agenten sowie Abschnitt 1.6 Aufbewahrung und Tabellenpläne. Dieser Brief legt fest, welche Protokolle ein Datenbankserver abgibt und auf welcher Ebene die Einstellung liegt.

Warum die Ebene der Einstellung eine eigene Vorgabe braucht: Beim Dienst mit logischem Server liegt die Diagnoseeinstellung an der einzelnen Datenbank. Eine Prüfung auf der Ebene des Servers meldet für jeden Server, dass keine Einstellung besteht, obwohl die Protokollierung vollständig eingerichtet ist. Bei den beiden Maschinen mit eigener Instanz liegt die Einstellung dagegen an der Instanz selbst. Eine Prüfung, die diesen Unterschied nicht macht, liefert für eine der Angebotsformen ein falsches Ergebnis.

### 1.11 Alarmierung

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| DBS-97 | Signale je Server | Jeder produktive Datenbankserver trägt die Signale der folgenden Tabelle. Ein Server ohne Signal wird allein durch die Meldung der Anwendung bemerkt. | IT-CT | V2 |
| DBS-98 | Empfängerklasse je Signal | Jedes Signal trägt eine Empfängerklasse und eine Begründung ihrer Einordnung. Ein Signal ohne benannten Empfänger erreicht niemanden. | IT-CT | V2 |
| DBS-99 | Voraussetzung eines Signals auf einen Messwert | Ein Signal auf einen Messwert setzt voraus, dass die Messwerte in die Protokollablage übernommen werden. Ohne diese Übernahme besteht keine Vorgeschichte und kein Schwellwert. | IT-CT | V2 |

| Signal | Auslöser | Empfängerklasse | Begründung der Einordnung |
| --- | --- | --- | --- |
| Datenbankserver nicht erreichbar | Der Dienst meldet den Server oder die Datenbank als nicht verfügbar | Sofortreaktion | Jede Anwendung, die ihre Daten hier hält, ist in diesem Moment nicht arbeitsfähig. Eine eigene Rückfallebene der Anwendung besteht nicht |
| Umschaltung auf den Bereitschaftsstand erfolgt | Der Dienst hat auf den Bereitschaftsstand umgeschaltet | Sofortreaktion | Die Umschaltung hat bereits stattgefunden. Zu klären ist, ob die Anwendung ihre Verbindungen wieder aufgebaut hat und ob eine Schreibanweisung verloren ging |
| Speicherplatz erschöpft | Der belegte Speicherplatz erreicht die Grenze der Rechenklasse | Sofortreaktion | Ein voller Datenträger beendet die Schreibfähigkeit der Datenbank. Der Zustand ist nicht von außen behebbar, ohne die Rechenklasse oder den Speicherplatz zu ändern |
| Sicherung nicht gelaufen | Der Dienst meldet für einen Server keine erfolgreiche Sicherung im erwarteten Zeitraum | Bereitschaft | Die einzige Rückfallebene ist unterbrochen. Der laufende Betrieb ist nicht betroffen, der Zeitraum ohne Rückfallebene wächst aber mit jeder Stunde |
| Wiederholte fehlgeschlagene Anmeldung | Eine auffällige Zahl fehlgeschlagener Anmeldeversuche an einem Server | Bereitschaft | Der Versuch kann ein fehlkonfigurierter Aufrufer oder ein Angriff sein. Die Unterscheidung verlangt eine Bewertung und keine Sofortmaßnahme |
| Erschöpfung der Rechenklasse | Die Auslastung der Rechenklasse liegt dauerhaft an der Grenze | Bereitschaft | Die Datenbank antwortet langsam und bricht Abfragen ab, bleibt aber erreichbar. Die Behebung verlangt eine Änderung der Rechenklasse und damit eine Planung |
| Verbindungszahl an der Grenze | Die Zahl gleichzeitiger Verbindungen erreicht die Grenze der Rechenklasse | Bereitschaft | Weitere Aufrufer werden abgewiesen, während die bestehenden weiterarbeiten. Die Ursache liegt häufig in der Anwendung und nicht im Dienst |
| Speicherplatz wächst auffällig | Der belegte Speicherplatz wächst schneller als erwartet | Arbeitstag | Der Zustand führt bei unverändertem Verlauf zur Erschöpfung, aber nicht heute. Die Ursache ist zu klären, bevor die Grenze erreicht wird |
| Öffentlicher Netzzugang eingeschaltet | An einem Server ist der öffentliche Netzzugang aktiv geworden | Sofortreaktion | Der Server ist in diesem Moment aus dem Internet erreichbar. Der Zustand widerspricht DBS-11 unmittelbar |
| Adressregel hinzugefügt | An einem Server ist eine Adressregel entstanden | Arbeitstag | Eine neue Regel erweitert den erreichbaren Kreis. Sie ist gegen den Nachweis nach DBS-18 zu prüfen |
| Fassung nähert sich dem Unterstützungsende | Die laufende Fassung eines Servers erreicht in absehbarer Zeit das Ende der Unterstützung | Arbeitstag | Der Wechsel ist ein geplantes Vorhaben mit Erprobung. Er braucht Vorlauf und keine Sofortmaßnahme |
| Wartung angekündigt | Der Hersteller kündigt eine Wartung für einen Server an | Arbeitstag | Die Wartung bringt eine Unterbrechung mit sich. Betroffene Workloads sind zu unterrichten, bevor sie eintritt |
| Hochverfügbarkeit abgeschaltet | An einem produktiven Server ist die Hochverfügbarkeit nicht mehr aktiv | Bereitschaft | Der Server läuft weiter, trägt aber keinen Bereitschaftsstand mehr. Ein Ausfall führt ab diesem Zeitpunkt zur Wiederherstellung aus der Sicherung |
| Diagnoseeinstellung entfernt | An einer Ressource dieser Familie besteht keine Diagnoseeinstellung mehr | Arbeitstag | Die Nachvollziehbarkeit endet ab diesem Zeitpunkt. Der laufende Betrieb ist nicht betroffen |
| Wartungsstand eingespielt | Der Hersteller hat einen Wartungsstand an einem Server eingespielt | Nachrichtlich | Die Angabe gehört in die Nachweisführung des Fassungsstands. Eine Handlung ist nicht veranlasst |
| Wiederherstellung durchgeführt | An einem Server ist eine Wiederherstellung gelaufen | Nachrichtlich | Die Wiederherstellung war eine beabsichtigte Handlung. Die Meldung belegt sie für die Nachweisführung |

Abgrenzung: Die Übergabe eines Signals an den Betrieb, die Empfängergruppen und die Verarbeitung im Betriebswerkzeug stehen in Familie 13 Monitoring & Observability, Abschnitt 1.8 Visualisierung, Alarmierung und Betriebsübergabe. Dieser Brief legt fest, welche Signale ein Datenbankserver erzeugt und welche Empfängerklasse sie tragen.

### 1.12 Rechenklasse, Kapazität und Lebenszyklus

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| DBS-100 | Wahl der Rechenklasse | Die Rechenklasse richtet sich nach der erwarteten Last und nach den Funktionen, die der Schutzbedarf verlangt. Eine Klasse, die eine verlangte Funktion nicht zulässt, ist nicht zugelassen. | IT-CT | V2 |
| DBS-101 | Rechenklassen mit geteilter Leistung | Eine Rechenklasse, die ihre Leistung nur zeitweise bereitstellt und danach drosselt, ist für eine produktive Datenbank nicht zugelassen. | IT-CT | V2 |
| DBS-102 | Abrechnungsmodell der Rechenklasse | Innerhalb einer Maschine ist ein einheitliches Abrechnungsmodell der Rechenklasse zu verwenden. Welches Modell gilt, ist festzulegen. | IT-CT | — |
| DBS-103 | Speicherplatz | Der zugewiesene Speicherplatz trägt das erwartete Wachstum eines Jahres. Eine Erhöhung ist bei einigen Maschinen nicht umkehrbar. | IT-CT | V2 |
| DBS-104 | Leistung der Ablage | Die Leistung der Ablage ist gegen die Schreiblast der Anwendung abgestimmt. Eine Ablage mit zu geringer Leistung bremst die Datenbank, ohne eine Störung zu melden. | IT-CT | V2 |
| DBS-105 | Änderung der Rechenklasse | Eine Änderung der Rechenklasse bringt eine Unterbrechung mit sich und ist ein geplanter Schritt. | IT-CT | V2 |
| DBS-106 | Aufnahme eines Datenbestands | Ein neuer Datenbestand entsteht nach einer Prüfung, ob ein bestehender Server ihn tragen kann oder ein eigener Server nötig ist. Die Prüfung berücksichtigt den Schutzbedarf der bereits auf dem Server liegenden Bestände. | IT-CT | T2 · V2 |
| DBS-107 | Stilllegung eines Servers | Die Stilllegung umfasst die Löschung der Daten, die Entfernung der Berechtigungen, die Entfernung der Netzanbindung und die Entscheidung über die Aufbewahrung der Sicherungsdaten. | IT-CT | D1 |
| DBS-108 | Umgang mit den Sicherungsdaten nach der Stilllegung | Die Sicherungsdaten eines stillgelegten Servers werden nach einer ausdrücklichen Entscheidung aufbewahrt oder gelöscht. Eine Aufbewahrung ohne Entscheidung besteht nicht. | IT-CT | D1 |
| DBS-109 | Nicht mehr genutzte Server | Ein Server ohne erkennbare Nutzung wird dem verantwortlichen Workload vorgelegt und danach stillgelegt oder einer Verantwortung zugeordnet. | IT-CT | T2 · D1 |

Warum die Rechenklasse hier eine Sicherheitsfrage ist und keine Kostenfrage: Eine Funktion, die der Schutzbedarf verlangt, hängt bei diesem Dienst an der Rechenklasse. Die Zonenredundanz nach DBS-78 ist in den unteren Klassen des Dienstes mit logischem Server nicht verfügbar, und die Hochverfügbarkeit nach DBS-75 ist in der Klasse mit geteilter Leistung bei einer der quelloffenen Maschinen nicht verfügbar. Eine Vorgabe zur Verfügbarkeit ohne eine Vorgabe zur Rechenklasse ist deshalb bei diesem Dienst nicht umsetzbar. Im Bestand tragen sechs Server eine Klasse mit geteilter Leistung, darunter produktive, und sämtliche Datenbanken des Dienstes mit logischem Server laufen in einem Abrechnungsmodell, das die Zonenredundanz nicht zulässt.

### 1.13 Durchsetzung und Abweichungsnachweis

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| DBS-110 | Technische Durchsetzung | Ein Sollwert dieses Briefs wird technisch durchgesetzt, soweit die Verwaltungsebene die betroffene Einstellung kennt. Eine allein dokumentierte Vorgabe ist keine Durchsetzung. | IT-CT | I2 |
| DBS-111 | Durchsetzungsort je Sollwert | Je Sollwert ist benannt, an welchem Ort er durchgesetzt wird. Ein Sollwert ohne benannten Ort gilt als nicht durchgesetzt. | IT-CT | I2 |
| DBS-112 | Nicht durchsetzbare Sollwerte | Ein Sollwert, der die Datenebene innerhalb der Datenbank betrifft, ist über die Verwaltungsebene nicht durchsetzbar. Er ist als solcher gekennzeichnet und über einen Nachweis geführt. | IT-CT | I2 · A2 |
| DBS-113 | Abweichung vom Sollwert | Eine Abweichung ist benannt, begründet, einer Verantwortung zugeordnet und befristet. Eine Abweichung ohne Frist besteht nicht. | IT-CT | I2 |
| DBS-114 | Wirkung der Frist | Die Frist einer Abweichung wirkt technisch, so dass die Abweichung nach ihrem Ablauf auffällt. Eine allein im Dokument vermerkte Frist bleibt unbemerkt. | IT-CT | I2 |
| DBS-115 | Abdeckungsnachweis | Je Sollwert ist nachweisbar, wie viele Ressourcen dieser Familie ihn erfüllen. Ein Sollwert ohne Abdeckungsnachweis ist nicht geprüft. | IT-CT | A2 |

### 1.14 Leistungsgrenzen und Kapazität

| Grenze | Bedeutung für Workloads |
| --- | --- |
| Keine Ausgestaltung über zwei Regionen | Der Ausfall einer Region führt zum Ausfall der Datenbank. Die Rückkehr läuft über eine Wiederherstellung an einem anderen Ort und setzt eine zweite Kopie der Sicherungsdaten voraus |
| Keine zonenübergreifende Auslegung im Bestand | Der Ausfall einer Zone trifft am Stichtag jeden Server dieser Familie. Eine Anwendung mit einem Verfügbarkeitsanspruch oberhalb dessen ist derzeit nicht abgedeckt |
| Wiederherstellung erzeugt ein neues Ziel | Eine Wiederherstellung ist kein Zurücknehmen. Die Anwendung ist auf ein neues Ziel umzuschalten, und die Dauer dieser Umschaltung gehört zur Wiederherstellungszeit |
| Aufbewahrungsdauer begrenzt die Behebbarkeit | Eine fehlerhafte Datenänderung, die später als der Aufbewahrungszeitraum entdeckt wird, ist nicht mehr behebbar. Im Bestand reicht der Zeitraum bei zwei der drei Maschinen über sieben Tage nicht hinaus |
| Keine erzwungene Trennung innerhalb eines Servers | Datenbanken auf einem Server teilen Netzzugang, Administrator, Fassungsstand und Sicherungsprofil. Eine Trennung verlangt einen eigenen Server |
| Datenebene nicht von außen prüfbar | Rechte, Schemata und fachliche Vorgänge innerhalb einer Datenbank sind über die Verwaltungsebene nicht erhebbar. Die zugehörigen Vorgaben sind allein über einen Nachweis des Workload-Teams belegbar |
| Einstellungen sind nicht zwischen den Maschinen übertragbar | Eine Festlegung für eine der drei Maschinen gilt nicht für die anderen. Netzmodell, Authentisierung, Schlüsselhoheit und Sicherungsprofil unterscheiden sich in ihrer Umsetzung und teilweise in ihrer Verfügbarkeit |
| Keine Sicherung über den zentralen Sicherungsdienst | Die einzige Rückfallebene ist die Sicherung des Dienstes selbst. Eine zweite, davon unabhängige Kopie besteht nicht |
| Wechsel der Angebotsform ist ein Neuaufbau | Ein Wechsel zwischen den Angebotsformen oder zwischen den Netzmodellen erfolgt über einen neuen Server mit Datenübernahme und nicht über eine Umstellung |
| Wartung bringt eine Unterbrechung mit sich | Jede Wartung und jede Änderung der Rechenklasse trennt die bestehenden Verbindungen. Eine Anwendung ohne erneuten Verbindungsaufbau fällt dabei aus |

## 2. Servicelevel, Leistung und Wiederanlauf

### 2.1 Servicelevel und Abhängigkeiten

| Kennzahl | Standardprofil | Grenze |
| --- | --- | --- |
| Verfügbarkeitszusage des Herstellers für den Dienst mit logischem Server | Die Zusage des Herstellers gilt für die Erreichbarkeit der Datenbank und setzt eine zonenredundante Auslegung für den höheren Wert voraus | Die Zusage deckt nicht den Inhalt der Datenbank und keine fehlerhafte Datenänderung ab. Ohne Zonenredundanz gilt der niedrigere Wert |
| Verfügbarkeitszusage des Herstellers für die Server mit eigener Instanz | Die Zusage unterscheidet nach eingerichteter Hochverfügbarkeit und nach der Lage des Bereitschaftsstands | Ohne eingerichtete Hochverfügbarkeit gilt der niedrigste Wert. Im Bestand trägt kein Server dieser Maschinen eine zonenübergreifende Auslegung |
| Interne Zusage gegenüber dem Workload | Es besteht keine interne Verfügbarkeitszusage für diesen Dienst | Die Entscheidung über eine interne Zusage ist in Abschnitt 5.1 geführt. Bis dahin ist allein die Zusage des Herstellers die Grundlage |
| Wiederherstellungszeit | Es besteht kein belegter Planungswert. Die Zeit setzt sich aus der Wiederherstellung durch den Dienst und der Umschaltung der Anwendung zusammen | Der Anteil der Wiederherstellung ist nicht geprobt. Der Anteil der Umschaltung liegt beim Workload und ist je Anwendung verschieden |
| Wiederherstellungspunkt | Der Wiederherstellungspunkt entspricht dem Zeitpunkt, auf den die zeitpunktgenaue Wiederherstellung zurückgeht | Der Punkt liegt innerhalb des Aufbewahrungszeitraums. Außerhalb dieses Zeitraums besteht kein Wiederherstellungspunkt |
| Abhängigkeit von der Namensauflösung | Ein Server wird über seinen Namen angesprochen. Die private Namenszone ist Voraussetzung jeder Verbindung | Eine Störung der Namensauflösung wirkt wie ein Ausfall der Datenbank, obwohl der Dienst läuft |
| Abhängigkeit von der Netzanbindung | Die Verbindung läuft über die private Anbindung oder über das eingebundene Subnetz | Eine Störung der Netzanbindung wirkt wie ein Ausfall der Datenbank. Eine Rückfallebene über einen öffentlichen Endpunkt besteht nicht und ist nicht vorgesehen |
| Abhängigkeit vom Unternehmensverzeichnis | Die Anmeldung läuft über das Unternehmensverzeichnis | Eine Störung des Verzeichnisses verhindert jede neue Anmeldung. Bestehende Verbindungen bleiben bestehen |
| Abhängigkeit von der Schlüsselverwaltung | Wird ein Schlüssel der Bank verwendet, ist seine Erreichbarkeit Voraussetzung des Betriebs | Ein nicht erreichbarer Schlüssel macht die Datenbank unbenutzbar. Im Bestand verwendet kein Server einen eigenen Schlüssel |
| Wartungsfenster des Herstellers | Jeder Server trägt ein Wartungsfenster. Eine Wartung bringt eine Unterbrechung der Verbindung mit sich | Die Zahl und die Dauer der Wartungen je Jahr sind nicht zugesagt. Sie zählen nicht gegen die Verfügbarkeitszusage |

### 2.2 Technische Wiederherstellung nach Fehlerbild

| Fehlerbild | Technische Leistung | Voraussetzung / Grenze |
| --- | --- | --- |
| Einzelner Rechenknoten des Dienstes fällt aus | Der Dienst verlagert die Datenbank auf einen anderen Knoten. Die Verbindungen brechen ab und sind neu aufzubauen | Die Anwendung baut die Verbindung erneut auf. Ohne erneuten Verbindungsaufbau fällt sie aus, obwohl die Datenbank wieder läuft |
| Ausfall einer Verfügbarkeitszone | Eine zonenübergreifend ausgelegte Datenbank übernimmt auf dem Bereitschaftsstand in der anderen Zone | Im Bestand trägt kein Server eine zonenübergreifende Auslegung. Der Fall führt am Stichtag zur Wiederherstellung aus der Sicherung |
| Ausfall der Region | Keine technische Leistung des Dienstes. Die Rückkehr läuft über eine Wiederherstellung an einem anderen Ort | Setzt eine zweite Kopie der Sicherungsdaten voraus. Im Bestand besteht sie bei einem der elf Server mit eigener Instanz und bei allen Benutzerdatenbanken des Dienstes mit logischem Server |
| Fehlerhafte Datenänderung durch die Anwendung | Zeitpunktgenaue Wiederherstellung auf einen Stand vor der Änderung, in ein neues Ziel | Setzt voraus, dass der Zeitpunkt bekannt ist und innerhalb des Aufbewahrungszeitraums liegt. Die Erkennung liegt bei der Anwendung und nicht beim Dienst |
| Löschung einer Tabelle oder eines Datenbestands durch eine Anweisung | Zeitpunktgenaue Wiederherstellung in ein neues Ziel. Eine Rücknahme im bestehenden Bestand besteht nicht | Der gesamte Stand wird zurückgesetzt, nicht die einzelne Tabelle. Der Abgleich zwischen dem wiederhergestellten und dem laufenden Stand liegt bei der Anwendung |
| Löschung einer Datenbank | Wiederherstellung der gelöschten Datenbank innerhalb des Aufbewahrungszeitraums | Setzt voraus, dass der logische Server oder die Instanz noch besteht. Mit dem Server endet dieser Weg |
| Löschung eines Servers | Die Sperre gegen die Löschung verhindert den Vorgang. Ist der Server gelöscht, hängt die Rückkehr von der Aufbewahrung der Sicherungsdaten ab | Die Sperre schützt die Verwaltungsebene. Ein Löschbefehl innerhalb der Datenbank ist davon nicht betroffen |
| Beschädigung des Datenbestands | Zeitpunktgenaue Wiederherstellung auf einen Stand vor der Beschädigung | Setzt voraus, dass der Zeitpunkt der Beschädigung bestimmbar ist. Eine schleichende Beschädigung über einen längeren Zeitraum kann den Aufbewahrungszeitraum überschreiten |
| Speicherplatz erschöpft | Keine technische Leistung des Dienstes. Die Datenbank verweigert weitere Schreibvorgänge | Die Behebung verlangt eine Erhöhung des Speicherplatzes oder eine Änderung der Rechenklasse. Eine Erhöhung ist bei einigen Maschinen nicht umkehrbar |
| Erschöpfung der Rechenklasse | Keine technische Leistung des Dienstes. Die Datenbank antwortet langsam und bricht Abfragen ab | Die Behebung verlangt eine Änderung der Rechenklasse und damit eine Unterbrechung. Bei einer Klasse mit geteilter Leistung tritt der Fall nach Erschöpfung des Guthabens ein |
| Verlust des Verschlüsselungsschlüssels | Keine technische Leistung des Dienstes. Die Datenbank ist nicht mehr lesbar | Betrifft allein Server mit einem Schlüssel der Bank. Setzt den Löschschutz am Schlüssel voraus, der den Fall verhindern soll |
| Unberechtigter Zugriff auf Fachdaten | Keine technische Leistung des Dienstes. Die Nachvollziehbarkeit hängt an der Protokollierung | Setzt die Protokollierung der Anmeldungen und gegebenenfalls der Datenzugriffe voraus. Ohne diese ist der Umfang des Zugriffs nicht bestimmbar |
| Störung der Namensauflösung oder der Netzanbindung | Keine technische Leistung des Dienstes. Die Datenbank läuft und ist nicht erreichbar | Die Behebung liegt bei der Netzfamilie. Eine Rückfallebene über einen anderen Zugangsweg besteht nicht |
| Störung des Unternehmensverzeichnisses | Keine technische Leistung des Dienstes. Neue Anmeldungen schlagen fehl | Bestehende Verbindungen bleiben bestehen. Ein Kennwortzugang als Rückfallebene widerspricht DBS-25 und DBS-26 |

### 2.3 Wiederanlaufkette

| Glied | Zuständig | Technischer Planungswert | Herkunft des Werts |
| --- | --- | --- | --- |
| Erkennen des Fehlerbilds | Workload-Team | festzulegen | Keine Probe. Bei einer fehlerhaften Datenänderung liegt die Erkennung bei der Anwendung, und ein Signal des Dienstes besteht dafür nicht |
| Entscheidung über die Wiederherstellung | IT-CT | festzulegen | Keine Probe. Die Entscheidung verlangt die Bestimmung des Zeitpunkts und die Freigabe des Workloads |
| Bereitstellen des Wiederherstellungsziels | Microsoft | festzulegen | Keine Probe. Der Dienst erzeugt ein neues Ziel, und die Dauer hängt von der Größe des Datenbestands ab |
| Prüfen des wiederhergestellten Stands | Workload-Team | festzulegen | Keine Probe. Die Prüfung ist fachlich und nicht technisch |
| Umschalten der Anwendung auf das neue Ziel | Workload-Team | festzulegen | Keine Probe. Der Wert hängt davon ab, ob die Anwendung umschaltbar ausgelegt ist |
| Wiederaufnahme der Verbindungen | Workload-Team | festzulegen | Keine Probe. Der Wert hängt am Verbindungsverhalten der Anwendung |
| Abgleich zwischen wiederhergestelltem und laufendem Stand | Workload-Team | festzulegen | Keine Probe. Der Abgleich entfällt nur dann, wenn der laufende Stand vollständig verworfen wird |
| Wiederherstellung an einem anderen Ort | IT-CT | festzulegen | Keine Probe. Setzt eine zweite Kopie der Sicherungsdaten voraus, die bei zehn der elf Server mit eigener Instanz nicht besteht |
| Neuaufbau eines Servers über den Bereitstellungsweg | IT-CT | festzulegen | Keine Probe. Der Bereitstellungsweg besteht für zwei der drei Maschinen. Für die dritte ist kein Bausteinort dokumentiert |
| Wiederherstellen der Berechtigungen innerhalb der Datenbank | Workload-Team | festzulegen | Keine Probe. Die Rechte innerhalb der Datenbank gehen mit dem Datenbestand über, die Zuordnung zu Identitäten nicht zwangsläufig |

Die Kette ist vollständig beschrieben und trägt in keinem Glied einen belegten Planungswert. Das ist das Ergebnis des Abschnitts und kein Mangel seiner Darstellung. Eine Wiederherstellung ist bei keiner der drei Maschinen geprobt, und zwei Glieder setzen eine zweite Kopie der Sicherungsdaten voraus, die im Bestand weitgehend fehlt. Eine Wiederherstellungszeit ist deshalb nicht angebbar. Die Probe nach DBS-73 ist die Voraussetzung dafür, dass die Kette überhaupt Werte tragen kann.

## 3. Zuständigkeiten und Beiträge

### 3.1 Zuständigkeitsmatrix

| Aufgabe | IT-CT | Workload-Team | Microsoft | SO-SEC |
| --- | --- | --- | --- | --- |
| Bereitstellen eines Datenbankservers | führt | beantragt | stellt bereit | – |
| Wahl der Datenbankmaschine | wirkt mit | führt | – | – |
| Zuschnitt eines Servers und Zuordnung der Datenbestände | führt | wirkt mit | – | – |
| Festlegen der Rechenklasse und des Speicherplatzes | führt | wirkt mit | – | – |
| Abschalten des öffentlichen Netzzugangs | führt | – | stellt bereit | – |
| Genehmigen einer Ausnahme vom abgeschalteten Zugang | führt | beantragt | – | wirkt mit |
| Einrichten der privaten Anbindung | führt | – | stellt bereit | – |
| Einbinden eines Servers in ein Subnetz | führt | – | stellt bereit | – |
| Pflegen der privaten Namenszone | führt | – | stellt bereit | – |
| Anlegen und Nachweisen einer Adressregel | führt | beantragt | – | – |
| Entfernen einer Adressregel ohne Nachweis | führt | – | – | – |
| Eintragen der Administratorgruppe am Server | führt | – | – | – |
| Pflegen des Mitgliederbestands der Administratorgruppe | führt | – | – | wirkt mit |
| Einschalten der verzeichnisgestützten Anmeldung | führt | – | stellt bereit | – |
| Abschalten der lokalen Authentisierung | führt | wirkt mit | – | – |
| Befristen und Nachweisen eines fortbestehenden Kennwortzugangs | führt | wirkt mit | – | – |
| Ablegen eines noch benötigten Kennworts in der Geheimnisverwaltung | führt | wirkt mit | – | – |
| Bereitstellen der verwalteten Identität einer Anwendung | führt | beantragt | stellt bereit | – |
| Vergeben der Rechte innerhalb einer Datenbank | – | führt | – | – |
| Trennen von Lese-, Schreib- und Schemaänderungsrechten | – | führt | – | – |
| Nachweisen der innerhalb der Datenbank vergebenen Rechte | – | führt | – | – |
| Genehmigen eines Personenzugangs zu produktiven Daten | führt | beantragt | – | wirkt mit |
| Erzwingen der Transportverschlüsselung am Server | führt | – | stellt bereit | – |
| Setzen der Mindestfassung des Transportprotokolls | führt | – | stellt bereit | – |
| Prüfen des Serverzertifikats im Aufrufer | – | führt | – | – |
| Bereitstellen der Verschlüsselung im Ruhezustand | – | – | stellt bereit | – |
| Entscheiden über die Schlüsselhoheit je Maschine | führt | wirkt mit | – | wirkt mit |
| Hinterlegen und Erneuern eines Schlüssels der Bank | führt | – | – | – |
| Verschlüsseln einzelner Felder innerhalb der Datenbank | – | führt | – | – |
| Einspielen der Wartungs- und Sicherheitsstände | – | – | führt | – |
| Setzen und Staffeln der Wartungsfenster | führt | wirkt mit | – | – |
| Planen und Durchführen eines Wechsels der Hauptfassung | führt | wirkt mit | stellt bereit | – |
| Beobachten des Unterstützungsendes der Fassungen | führt | – | – | – |
| Zulassen einer Erweiterung innerhalb der Datenbankmaschine | führt | beantragt | – | – |
| Betreiben der dienstinternen Sicherung | – | – | führt | – |
| Festlegen der Aufbewahrungsdauer | führt | wirkt mit | – | wirkt mit |
| Entscheiden über eine langfristige Aufbewahrung | führt | beantragt | – | wirkt mit |
| Einrichten der zweiten Kopie der Sicherungsdaten | führt | – | stellt bereit | – |
| Durchführen einer Wiederherstellung | führt | beantragt | stellt bereit | – |
| Prüfen des wiederhergestellten Stands | – | führt | – | – |
| Umschalten der Anwendung auf ein neues Ziel | – | führt | – | – |
| Durchführen der Wiederherstellungsprobe | führt | wirkt mit | – | – |
| Einrichten der Hochverfügbarkeit und der Zonenverteilung | führt | – | stellt bereit | – |
| Umschalten auf den Bereitschaftsstand | – | – | führt | – |
| Wiederaufnehmen der Verbindungen nach einer Umschaltung | – | führt | – | – |
| Einrichten der Diagnoseeinstellung je Ressource | führt | – | stellt bereit | – |
| Entscheiden über die Protokollierung der Datenzugriffe | führt | wirkt mit | – | wirkt mit |
| Übernehmen der Messwerte in die Protokollablage | führt | – | stellt bereit | – |
| Benennen und Auswerten der Messwerte je Server | führt | wirkt mit | – | – |
| Protokollieren fachlicher Vorgänge innerhalb der Datenbank | – | führt | – | – |
| Einrichten der Signale je Server | führt | wirkt mit | – | – |
| Bewerten eines Sicherheitsvorfalls an einem Datenbankserver | wirkt mit | wirkt mit | – | führt |
| Beheben eines Sicherheitsvorfalls an einem Datenbankserver | führt | wirkt mit | – | wirkt mit |
| Aufnehmen eines neuen Datenbestands | führt | beantragt | – | – |
| Stilllegen eines Servers und Löschen der Daten | führt | beantragt | – | – |
| Entscheiden über die Sicherungsdaten nach der Stilllegung | führt | wirkt mit | – | wirkt mit |
| Durchsetzen der Sollwerte über die Leitplanken | führt | – | stellt bereit | – |
| Befristen und Nachweisen einer Abweichung | führt | wirkt mit | – | wirkt mit |
| Führen des Abdeckungsnachweises je Sollwert | führt | – | – | – |

### 3.2 Was über den zentralen Bereitstellungsweg entsteht

Über den Bereitstellungsweg der Plattform entstehen der Datenbankserver selbst, seine Rechenklasse und sein Speicherplatz, der abgeschaltete öffentliche Netzzugang, die private Anbindung oder die Einbindung in ein Subnetz, die Verknüpfung mit der privaten Namenszone, die Administratorgruppe aus dem Verzeichnis, die erzwungene Transportverschlüsselung, die Einstellungen der dienstinternen Sicherung, die Hochverfügbarkeit, die Wartungsfenster, die Sperre gegen die Löschung und die Pflichtkennzeichen. Die Diagnoseeinstellung entsteht nachträglich über eine Leitplanke der Plattform und nicht über den Bereitstellungsweg des Servers.

Nicht über diesen Weg entstehen die Datenbanken innerhalb eines Servers, ihre Schemata, die Rechte innerhalb einer Datenbank, die Zuordnung einer Anwendungsidentität zu einem Datenbankbenutzer und jede fachliche Änderung am Datenbestand. Diese Gegenstände liegen auf der Datenebene und entstehen aus einem eigenen Lauf des Workloads. Für eine der drei Maschinen ist kein Bausteinort dokumentiert, so dass ihre Server am Stichtag nicht über einen nachweisbaren Weg entstehen.

### 3.3 Was die konsumierende Seite bereitstellt

| Kennung | Thema | Beitrag des Workload-Teams | Erwarteter Nachweis |
| --- | --- | --- | --- |
| DBS-116 | Fachlicher Bedarf und Wahl der Maschine | Benennt den fachlichen Bedarf und die daraus folgende Datenbankmaschine zum Zeitpunkt der Aufnahme | Eintrag im Aufnahmeantrag mit der gewählten Maschine und ihrer Begründung |
| DBS-117 | Schutzbedarf des Datenbestands | Benennt den Schutzbedarf der Daten, die auf dem Server liegen sollen, einschließlich der Datenschutzklasse | Schutzbedarfsfeststellung für den Datenbestand |
| DBS-118 | Erwartete Last und Wachstum | Benennt die erwartete Last, die Zahl gleichzeitiger Verbindungen und das erwartete Wachstum des Datenbestands | Angabe im Aufnahmeantrag, gegen die die Rechenklasse gewählt wird |
| DBS-119 | Verfügbarkeitsanspruch | Benennt den Verfügbarkeitsanspruch der Anwendung und die daraus folgende Wiederanlaufzeit | Angabe im Aufnahmeantrag mit der Folge für die Verfügbarkeitsauslegung |
| DBS-120 | Anspruch an den Wiederherstellungspunkt | Benennt, wie weit zurück ein Stand im Fehlerfall benötigt wird, und begründet die daraus folgende Aufbewahrungsdauer | Angabe im Aufnahmeantrag, gegen die die Aufbewahrungsdauer festgelegt wird |
| DBS-121 | Verwaltete Identität der Anwendung | Verwendet die eigene verwaltete Identität der Anwendung für den Zugriff und kein Konto, das eine Person trägt | Nachweis der verwendeten Identität je Umgebungsstufe |
| DBS-122 | Rechte innerhalb der Datenbank | Vergibt innerhalb der Datenbank allein die Rechte, die der fachliche Zugriff benötigt, und trennt Lese-, Schreib- und Schemaänderungsrechte | Übersicht der vergebenen Rechte je Datenbank und Identität |
| DBS-123 | Verbindungsangaben | Verlangt in den Verbindungsangaben die Verschlüsselung ausdrücklich und prüft das Zertifikat des Servers | Auszug der Verbindungsangaben ohne Kennwort und ohne Rückfalloption |
| DBS-124 | Verhalten bei einem Verbindungsabbruch | Baut eine abgebrochene Verbindung erneut auf und wiederholt die unterbrochene Arbeit | Beschreibung des Verbindungsverhaltens und Nachweis aus einer Erprobung |
| DBS-125 | Umschaltbarkeit auf ein neues Ziel | Legt die Anwendung so aus, dass sie ohne Änderungslauf auf ein neues Wiederherstellungsziel umgeschaltet werden kann | Beschreibung des Umschaltwegs mit der dafür benötigten Zeit |
| DBS-126 | Erkennung einer fehlerhaften Datenänderung | Erkennt eine fehlerhafte Änderung am Datenbestand und benennt den Zeitpunkt, auf den zurückzugehen ist | Beschreibung der fachlichen Prüfung und ihrer Auslösung |
| DBS-127 | Änderungen an Schema und Rechten | Führt jede Änderung am Schema und an den Rechten aus einem beschriebenen und nachvollziehbaren Lauf aus | Nachweis des Änderungslaufs mit Zeitpunkt und auslösender Identität |
| DBS-128 | Verfremdung produktiver Daten | Verfremdet produktive Daten, bevor sie in eine nicht produktive Umgebung gelangen | Beschreibung des Verfremdungsverfahrens und Nachweis seiner Anwendung |
| DBS-129 | Fachliche Protokollierung | Protokolliert fachliche Vorgänge innerhalb der Datenbank, soweit sie für die Nachvollziehbarkeit benötigt werden | Beschreibung der fachlichen Protokollierung und ihres Aufbewahrungsorts |
| DBS-130 | Mitwirkung an der Wiederherstellungsprobe | Wirkt an der Probe mit, prüft den wiederhergestellten Stand fachlich und bestätigt das Ergebnis | Protokoll der Probe mit der fachlichen Bestätigung |

## 4. Herstellerleistung, Vertrag und Kosten

### 4.1 Herstellerleistung und Datenverarbeitung

| Bereich | Beschreibung |
| --- | --- |
| Genutzte Dienste | Azure SQL Database mit logischem Server, Azure Database for PostgreSQL Flexible Server und Azure Database for MySQL Flexible Server. Azure Cosmos DB gehört nach der Zielstruktur zu dieser Familie und ist am Stichtag nicht genutzt |
| Leistung des Herstellers | Betrieb der Datenbankmaschine, Einspielen der Wartungs- und Sicherheitsstände, Betrieb der dienstinternen Sicherung, Verlagerung einer Datenbank auf einen anderen Rechenknoten, Umschaltung auf den Bereitschaftsstand und Verschlüsselung der zugrunde liegenden Ablage |
| Nicht Leistung des Herstellers | Der Inhalt der Datenbank, das Schema, die Rechte innerhalb der Datenbank, die Erkennung einer fehlerhaften Datenänderung, die Entscheidung über eine Wiederherstellung und die Umschaltung der Anwendung |
| Betriebsmodell | Verwalteter Dienst. Ein Zugang zum Betriebssystem unterhalb der Datenbankmaschine besteht nicht. Die Konfiguration erfolgt über die Verwaltungsebene und über die Serverparameter des Dienstes |
| Ort der Verarbeitung | Germany West Central als Regelstandort. Bestehende Server liegen zusätzlich in West Europe und Sweden Central. Die Wahl der Region bestimmt den Ort, an dem die Fachdaten und die Sicherungsdaten liegen |
| Zweite Kopie der Sicherungsdaten | Die georedundante Ablage der Sicherungsdaten legt eine Kopie in die gekoppelte Region. Für Germany West Central ist das West Europe. Die Kopie verlässt den europäischen Wirtschaftsraum nicht |
| Zertifizierungen und Nachweise | Der Hersteller führt die Nachweise für die genutzten Dienste über sein Vertrauenszentrum. Die für die Bank maßgeblichen Nachweise sind über die zentrale Lieferantenbewertung geführt und nicht Gegenstand dieses Briefs |
| Auftragsverarbeitung | Die Verarbeitung personenbezogener Daten in diesen Diensten erfolgt auf Grundlage der Vereinbarung zur Auftragsverarbeitung mit dem Hersteller. Die Diensteliste dieser Vereinbarung umfasst die drei genutzten Dienste |
| Zugriff des Herstellers auf Fachdaten | Ein Zugriff des Herstellerpersonals auf den Inhalt einer Datenbank ist nicht Teil des Betriebsmodells. Ein Zugriff im Rahmen einer Störungsbearbeitung setzt eine ausdrückliche Freigabe voraus. Ob diese Freigabe für die Familie geregelt ist, ist in Abschnitt 5.1 geführt |
| Unterstützungszeitraum der Fassungen | Der Hersteller gibt je Hauptfassung einen Unterstützungszeitraum bekannt. Das Ende dieses Zeitraums bestimmt den Zeitpunkt, zu dem ein Fassungswechsel abgeschlossen sein muss |

### 4.2 Kosten und Abrechnung

| Kostentreiber | Bedeutung |
| --- | --- |
| Rechenklasse | Der größte Posten. Er fällt unabhängig von der tatsächlichen Last an, solange der Server läuft. Eine Klasse mit geteilter Leistung ist günstig und deckt den Verfügbarkeitsanspruch einer produktiven Datenbank nicht ab |
| Hochverfügbarkeit | Ein Bereitschaftsstand verdoppelt den Posten der Rechenklasse, ohne eine zusätzliche Last zu tragen. Das ist der Grund, aus dem die Hochverfügbarkeit im Bestand durchgehend fehlt |
| Zonenredundanz | Beim Dienst mit logischem Server setzt die Zonenredundanz ein Abrechnungsmodell voraus, das über dem derzeit genutzten liegt. Die Vorgabe nach DBS-78 ist damit zugleich eine Kostenentscheidung |
| Speicherplatz | Der Posten wächst mit dem belegten Platz. Eine Erhöhung ist bei einigen Maschinen nicht umkehrbar, so dass ein zu großzügig gewählter Wert dauerhaft wirkt |
| Leistung der Ablage | Eine über den Grundwert hinausgehende Leistung der Ablage ist ein eigener Posten. Sie ist bei einer schreibintensiven Anwendung nötig und bei den übrigen nicht |
| Aufbewahrungsdauer der Sicherung | Der Posten wächst mit der Dauer und mit der Änderungsrate des Datenbestands. Eine einheitliche längere Dauer nach DBS-62 erhöht ihn über alle Server |
| Zweite Kopie der Sicherungsdaten | Die georedundante Ablage ist ein eigener Posten. Im Bestand ist sie bei zehn der elf Server mit eigener Instanz abgeschaltet, was die Kosten senkt und die Rückfallebene bei einem Regionsausfall entfernt |
| Langfristige Aufbewahrung | Eine über die zeitpunktgenaue Wiederherstellung hinausgehende Aufbewahrung ist ein eigener Posten und wächst mit jeder aufbewahrten Fassung |
| Protokollmenge | Die Protokolle laufen in die zentrale Protokollablage und werden dort nach Menge abgerechnet. Die Protokollierung der einzelnen Datenzugriffe nach DBS-89 ist der mengenstärkste Anteil und der Grund, aus dem sie eine eigene Entscheidung trägt |
| Nicht mehr genutzte Server | Ein Server ohne erkennbare Nutzung trägt den vollen Posten seiner Rechenklasse. Im Bestand bestehen Server, deren Nutzung aus dem Namen nicht erkennbar ist |

## 5. Offene Entscheidungen und Abgleich mit dem Bestand

### 5.1 Offene Entscheidungen

| Entscheidung | Verbleibende Festlegung | Zuständig |
| --- | --- | --- |
| Netzmodell je Maschine | DBS-14. Für die beiden Maschinen mit eigener Instanz ist festzulegen, ob der private Endpunkt oder die Einbindung in ein Subnetz das Regelmodell ist. Ein Wechsel für einen bestehenden Server ist ein Neuaufbau mit Datenübernahme | IT-CT |
| Abschaltung der lokalen Authentisierung bei den quelloffenen Maschinen | DBS-26. Zu klären ist, ob die Abschaltung bei beiden Maschinen technisch möglich ist und welcher Zugang für den Betrieb verbleiben muss | IT-CT |
| Schlüsselhoheit je Maschine | DBS-43. Festzulegen ist, ob die Verschlüsselung im Ruhezustand mit einem Schlüssel der Bank erfolgt, und für welche Maschinen diese Festlegung gilt. Bei einer Maschine ist die Herkunft des Schlüssels über die Verwaltungsebene nicht auslesbar | IT-CT |
| Zusätzliche Verschlüsselung der Infrastrukturschicht | DBS-47. Festzulegen ist, ob sie verlangt wird. Sie ist allein bei der Anlage eines Servers einschaltbar und für die bestehenden Server nicht nachrüstbar | IT-CT |
| Einheitliche Aufbewahrungsdauer der zeitpunktgenauen Wiederherstellung | DBS-62. Festzulegen ist ein Wert, der über alle drei Maschinen gilt, und der Weg, auf dem die bestehenden Server auf diesen Wert gebracht werden | IT-CT |
| Langfristige Aufbewahrung | DBS-64. Festzulegen ist, für welche Datenbestände eine Aufbewahrung über die zeitpunktgenaue Wiederherstellung hinaus verlangt wird und über welchen Weg sie erfolgt | IT-CT |
| Umfang der zweiten Kopie der Sicherungsdaten | DBS-70. Festzulegen ist, für welche Maschinen und welche Umgebungsstufen die georedundante Ablage verlangt wird | IT-CT |
| Protokollierung der einzelnen Datenzugriffe | DBS-89. Festzulegen ist, für welche Datenbestände die Zugriffsprotokollierung verlangt wird. Die Entscheidung wiegt die Nachvollziehbarkeit gegen die Menge der anfallenden Daten ab und ist mit der Protokollfamilie gemeinsam zu treffen | IT-CT |
| Abrechnungsmodell der Rechenklasse | DBS-102. Festzulegen ist, welches Abrechnungsmodell je Maschine gilt. Beim Dienst mit logischem Server hängt die Zonenredundanz an dieser Entscheidung | IT-CT |
| Zonenredundanz der produktiven Datenbanken | DBS-78 und DBS-79. Zu entscheiden ist, ob die Zonenredundanz verlangt wird, und mit ihr der Wechsel des Abrechnungsmodells und der Rechenklasse. Am Stichtag trägt keine Datenbank sie | IT-CT |
| Hochverfügbarkeit der Server mit eigener Instanz | DBS-75 und DBS-77. Zu entscheiden ist, für welche Server eine Hochverfügbarkeit mit zonenübergreifendem Bereitschaftsstand eingerichtet wird. Am Stichtag trägt kein Server sie | IT-CT |
| Interne Verfügbarkeitszusage | Zu entscheiden ist, ob gegenüber dem Workload eine interne Zusage abgegeben wird. Eine Zusage setzt die Verfügbarkeitsauslegung und eine geprobte Wiederherstellung voraus | IT-CT |
| Behandlung des Servers mit aktivem öffentlichem Netzzugang | DBS-11 und DBS-12. Zu entscheiden ist, ob der Zugang als befristete Ausnahme fortbesteht oder ob die beiden externen Dienste über einen anderen Weg angebunden werden | IT-CT |
| Zweck der Adressregeln ohne Benennung | DBS-17 und DBS-18. Zu klären ist der Zweck der beiden Regeln ohne erkennbare Benennung. Ohne Nachweis sind sie zu entfernen | IT-CT |
| Einheitliche Hauptfassung bei einer der quelloffenen Maschinen | DBS-51. Zu entscheiden ist, auf welche Hauptfassung die produktiven Server gebracht werden. Am Stichtag laufen zwei produktive Server auf verschiedenen Hauptfassungen | IT-CT |
| Herkunft der Diagnoseeinstellungen | DBS-91. Zu entscheiden ist, ob die von Hand gesetzten Einstellungen an den Systemdatenbanken durch die Leitplanke ersetzt werden. Sie führen eine einzige Kategorie und tragen einen Namen mit Schreibfehler | IT-CT |
| Übernahme der Messwerte | DBS-90 und DBS-99. Zu entscheiden ist, ob die Metrikkategorie aktiviert wird. Ohne sie besteht für jedes Signal auf einen Messwert keine Vorgeschichte. Am Stichtag ist sie an allen Ressourcen dieser Familie abgeschaltet | IT-CT |
| Bausteinort für die dritte Maschine | DBS-07. Zu klären ist, über welchen Bausteinort die Server der dritten Maschine entstehen. Am Stichtag ist für sechs Server kein Bausteinort dokumentiert | IT-CT |
| Einordnung des Auftragsagenten | Zu klären ist, welche Aufträge der Auftragsagent ausführt, auf welche Ziele er wirkt und ob seine Steuerungsdatenbank auf dem Server mit öffentlichem Netzzugang verbleiben soll | IT-CT |
| Trennung von Datenbeständen unterschiedlicher Klassifizierung | DBS-03 und DBS-106. Zu entscheiden ist, ab welchem Unterschied im Schutzbedarf ein eigener Server verlangt wird | IT-CT |
| Zugelassene Erweiterungen je Maschine | DBS-59. Festzulegen ist die Liste der zugelassenen Erweiterungen innerhalb der Datenbankmaschinen | IT-CT |
| Wiederherstellungsprobe | DBS-73 und DBS-83. Zu entscheiden ist, wann die erste Probe je Maschine stattfindet und welche Glieder der Wiederanlaufkette sie abdeckt. Ohne Probe trägt kein Glied der Kette einen Planungswert | IT-CT |
| Freigabe eines Herstellerzugriffs im Störungsfall | Zu klären ist, ob eine Regelung für den Zugriff des Herstellerpersonals auf den Inhalt einer Datenbank im Rahmen einer Störungsbearbeitung besteht | IT-CT |
| Einordnung des dokumentorientierten Dienstes | Die Zielstruktur führt einen dokumentorientierten Datenbankdienst in dieser Familie. Er ist am Stichtag nicht genutzt. Zu entscheiden ist, ob er im Angebot verbleibt und unter welchen Bedingungen er freigegeben wird | IT-CT |
| Server ohne erkennbare Nutzung | DBS-109. Zu klären ist die Nutzung der Server, deren Zweck aus dem Namen nicht erkennbar ist, sowie ihre Stilllegung oder Zuordnung | IT-CT |

### 5.2 Abgleich mit dem Bestand

Stichtag 07.12.2026, ergänzt um eine Nacherhebung vom 09.12.2026. Grundlage sind vier vollständige Abfragen über die Konfigurationsdaten der Plattform, nämlich die logischen Server mit ihren Datenbanken, die Server mit eigener Instanz beider quelloffenen Maschinen, der vollständige Bestand aller Datenbankressourcentypen und die Suche nach einem dokumentorientierten Dienst. Ergänzend sind die Diagnoseeinstellungen für 27 Ressourcen und die Adressregeln für 16 Server einzeln abgerufen, weil keiner dieser Gegenstände über die Konfigurationsdatenbank geführt wird.

Mengengerüst: Die Familie trägt am Stichtag 16 Serverinstanzen, nämlich 5 logische Server mit 11 Datenbanken und 11 Server mit eigener Instanz. Von den 11 Datenbanken sind 6 Fachdatenbanken und 5 Systemdatenbanken. Von den 11 Servern mit eigener Instanz gehören 6 der einen und 5 der anderen quelloffenen Maschine. Ein dokumentorientierter Dienst besteht nicht, obwohl die Zielstruktur ihn dieser Familie zuordnet. Eine Failovergruppe, ein Verbund mehrerer Datenbanken und eine verwaltete Instanz bestehen nicht. Zusätzlich besteht ein Auftragsagent, dessen Steuerungsdatenbank auf dem einzigen Server mit aktivem öffentlichem Netzzugang liegt.

Was diese Erhebung nicht erreicht: Sie liest die Verwaltungsebene der Datenbankdienste. Sie erreicht nicht die Datenebene, also die Rechte, die Schemata, die Datenbankbenutzer und die fachlichen Vorgänge innerhalb einer Datenbank. Sie erreicht nicht den Mitgliederbestand der als Administrator eingetragenen Verzeichnisgruppen, nicht die Signalregeln, nicht die Ressourcensperren, nicht die Wartungsfenster, nicht die langfristigen Aufbewahrungsrichtlinien, nicht die Kennzeichnung der Ressourcen und nicht die Zuordnung eines Servers zu einem Workload. Bei einer der quelloffenen Maschinen trägt die Ressource kein Feld zur Herkunft des Verschlüsselungsschlüssels, und die erzwungene Transportverschlüsselung ist bei der anderen für einen von fünf Servern geprüft. Jeder Prüfpunkt, der davon abhängt, trägt den Befund nicht belegt, zu prüfen.

Dienstwahl, Bereitstellung und Umgebungstrennung

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| DBS-01 Angebotsform | teilweise erfüllt. Alle 16 Serverinstanzen der Familie sind verwaltete Dienste. Ob eine der 18 virtuellen Maschinen des Rechenbestands eine Datenbank betreibt, ist aus der Rechenerhebung nicht erkennbar | Rechenbestand auf selbst betriebene Datenbanksysteme prüfen und das Ergebnis festhalten |
| DBS-02 Wahl der Maschine | nicht belegt, zu prüfen. Der fachliche Bedarf je Datenbestand ist nicht erhoben, so dass die Wahl der Maschine nicht gegen einen Bedarf prüfbar ist | Fachlichen Bedarf je Server im Aufnahmeantrag erfassen |
| DBS-03 Zuschnitt eines Servers | nicht belegt, zu prüfen. Die Zuordnung eines Servers zu einem Workload ist nicht erhoben. Bei einem logischen Server mit mehreren Fachdatenbanken ist nicht erkennbar, ob sie zu demselben Workload gehören | Zuordnung Server zu Workload erfassen und auswertbar machen |
| DBS-04 Regionszuordnung | teilweise erfüllt. Der Regelstandort trägt den überwiegenden Teil der Server. Mindestens zwei Server mit eigener Instanz liegen in West Europe, einer davon mit der Kennzeichnung einer produktiven Stufe | Vollständige Regionszuordnung je Server auswerten und über die bestehenden Server außerhalb des Regelstandorts entscheiden |
| DBS-05 Trennung der Umgebungsstufen | teilweise erfüllt. Bei der einen aus den Namen erkennbaren Anwendung bestehen getrennte Server für die produktive und die nicht produktive Stufe. Für die übrigen Server ist die Stufe allein aus dem Namen erschlossen und nicht belegt | Umgebungsstufe je Server als Kennzeichen führen und gegen die Trennung prüfen |
| DBS-06 Produktive Daten in nicht produktiven Umgebungen | nicht belegt, zu prüfen. Der Inhalt einer Datenbank ist über die Verwaltungsebene nicht erreichbar | Nachweis nach DBS-128 vom Workload-Team einholen |
| DBS-07 Bereitstellungsweg | teilweise erfüllt. Für zwei der drei Maschinen besteht ein Baustein mit Aufrufstellen, nämlich einer für den Dienst mit logischem Server und einer für eine der quelloffenen Maschinen. Für die zweite quelloffene Maschine ist kein Baustein und keine Aufrufstelle dokumentiert, so dass 6 Server ohne nachweisbaren Weg entstanden sind | Bausteinort für die dritte Maschine klären und die 6 Server in den Bereitstellungsweg aufnehmen |
| DBS-08 Änderungen an der Datenebene | nicht belegt, zu prüfen. Änderungen innerhalb einer Datenbank sind über die Verwaltungsebene nicht sichtbar | Nachweis nach DBS-127 vom Workload-Team einholen |
| DBS-09 Kennzeichnung | nicht belegt, zu prüfen. Die Kennzeichen der Ressourcen sind in dieser Erhebung nicht ausgewertet | Kennzeichnung je Ressource dieser Familie auswerten |
| DBS-10 Einheitlichkeit je Maschine | nicht erfüllt. Innerhalb einer Maschine weichen Netzmodell, Authentisierung und Sicherungsprofil voneinander ab. Bei der einen quelloffenen Maschine tragen 3 von 5 Servern eine private Anbindung und 2 eine Einbindung in ein Subnetz, 3 von 5 lassen die Kennwortanmeldung weiter zu, und 1 von 5 trägt eine zweite Kopie der Sicherungsdaten | Netzmodell, Authentisierung und Sicherungsprofil je Maschine festlegen und die abweichenden Server nachziehen |

Netzzugang und private Anbindung

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| DBS-11 Öffentlicher Netzzugang | teilweise erfüllt. 15 von 16 Serverinstanzen sind aus dem Internet nicht erreichbar. Ein logischer Server trägt den öffentlichen Netzzugang aktiv, obwohl er zusätzlich eine private Anbindung besitzt | Über den Fortbestand des öffentlichen Zugangs nach 5.1 entscheiden |
| DBS-12 Ausnahme vom abgeschalteten Zugang | nicht erfüllt. Für den einen Server mit aktivem öffentlichem Zugang besteht kein Nachweis einer befristeten und einzeln genehmigten Ausnahme | Ausnahme beantragen, befristen und nachweisen oder den Zugang abschalten |
| DBS-13 Netzmodell beim Dienst mit logischem Server | erfüllt. Alle 5 logischen Server tragen eine private Anbindung | Zustand über eine Leitplanke sichern |
| DBS-14 Netzmodell bei den Servern mit eigener Instanz | teilweise erfüllt. Alle 6 Server der einen Maschine tragen eine private Anbindung. Bei der anderen tragen 3 von 5 eine private Anbindung und 2 eine Einbindung in ein eigenes Subnetz | Regelmodell je Maschine nach 5.1 festlegen |
| DBS-15 Eigenes Subnetz | nicht belegt, zu prüfen. Dass die beiden eingebundenen Server ein an den Dienst delegiertes Subnetz nutzen, ist belegt. Ob dieses Subnetz weitere Ressourcen trägt, ist in dieser Erhebung nicht ausgewertet | Belegung der delegierten Subnetze auswerten |
| DBS-16 Namensauflösung | nicht belegt, zu prüfen. Die privaten Namenszonen und ihre Verknüpfung sind in dieser Erhebung nicht ausgewertet | Namenszonen je Datenbankdienst gegen die Erhebung der Netzfamilie abgleichen |
| DBS-17 Adressregeln am Server | nicht erfüllt. 28 Adressregeln bestehen an dem einen Server mit öffentlichem Zugang, 0 an den übrigen 15. Keine Regel öffnet den gesamten Adressraum und keine trägt die Freigabe für dienstinterne Adressen des Herstellers. Zwei Regeln tragen keinen erkennbaren Zweck | Die beiden Regeln ohne erkennbaren Zweck klären und ohne Nachweis entfernen |
| DBS-18 Nachweis einer Adressregel | nicht erfüllt. Für keine der 28 Regeln besteht ein Nachweis mit Zweck, Antragsteller und Frist. 25 Regeln tragen einen Zweck im Namen, was kein Nachweis ist | Nachweis je Regel nachtragen und die Regeln ohne Nachweis entfernen |
| DBS-19 Zugelassene Herkunftsnetze | nicht belegt, zu prüfen. Die Herkunftsnetze der Verbindungen sind über die Verwaltungsebene nicht erhebbar | Herkunftsnetze über die Zugriffsprotokolle auswerten, sobald sie vorliegen |
| DBS-20 Administrativer Zugangsweg | nicht belegt, zu prüfen. Der Zugangsweg der Administration ist in dieser Erhebung nicht erfasst | Verwaltungsweg benennen und gegen die Herkunft der administrativen Verbindungen prüfen |
| DBS-21 Ausgehende Verbindungen des Servers | nicht belegt, zu prüfen. Ausgehende Verbindungen eines Datenbankdienstes sind über die Verwaltungsebene nicht erhebbar. Der Auftragsagent setzt Verbindungen zu Zielservern voraus, deren Umfang nicht erhoben ist | Ziele des Auftragsagenten erheben und benennen |

Authentisierung und Berechtigungen

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| DBS-22 Administrator des Servers | teilweise erfüllt. Alle 5 logischen Server tragen eine Verzeichnisgruppe als Administrator. Alle 5 Server der einen quelloffenen Maschine tragen zusätzlich eine Verzeichnisverwaltung. Alle 6 Server der anderen Maschine führen weiterhin ein lokales Administratorkonto | Verzeichnisgestützte Administration für die 6 Server der zweiten Maschine einrichten |
| DBS-23 Mitgliederbestand der Administratorgruppe | nicht belegt, zu prüfen. Der Mitgliederbestand liegt im Verzeichnis und ist in dieser Erhebung nicht erfasst | Mitgliederbestand je Administratorgruppe gegen die Erhebung der Identitätsfamilie abgleichen |
| DBS-24 Verzeichnisgestützte Anmeldung | teilweise erfüllt. Bei 10 von 16 Serverinstanzen ist die verzeichnisgestützte Anmeldung eingeschaltet, nämlich bei allen 5 logischen Servern und allen 5 Servern der einen quelloffenen Maschine. Bei den 6 Servern der anderen Maschine ist sie nicht erkennbar | Verzeichnisgestützte Anmeldung für die 6 verbleibenden Server einrichten |
| DBS-25 Ausschließliche Verzeichnisanmeldung beim Dienst mit logischem Server | erfüllt. An allen 5 logischen Servern ist allein die verzeichnisgestützte Anmeldung zugelassen | Zustand über eine Leitplanke sichern |
| DBS-26 Lokale Authentisierung bei den Servern mit eigener Instanz | nicht erfüllt. Bei 3 der 5 Server der einen Maschine ist die Kennwortanmeldung weiter zugelassen, obwohl die verzeichnisgestützte Anmeldung eingerichtet ist. Zwei dieser drei tragen die Kennzeichnung einer produktiven Stufe. Bei den 6 Servern der anderen Maschine ist die Kennwortanmeldung der einzige erkennbare Weg, und ob sie abschaltbar ist, ist nicht erhebbar | Kennwortanmeldung an den 3 Servern abschalten und die technische Abschaltbarkeit bei der zweiten Maschine klären |
| DBS-27 Fortbestand eines Kennwortzugangs | nicht erfüllt. Für die 9 Server mit fortbestehendem Kennwortzugang besteht kein Nachweis mit Zweck, Verantwortung und Frist | Nachweis je fortbestehendem Kennwortzugang nachtragen |
| DBS-28 Ablage eines noch benötigten Kennworts | nicht belegt, zu prüfen. Der Ablageort eines Datenbankkennworts ist über die Verwaltungsebene des Datenbankdienstes nicht erhebbar | Ablage der 9 Administratorkennwörter in der Geheimnisverwaltung nachweisen |
| DBS-29 Anmeldung einer Anwendung | nicht belegt, zu prüfen. Welche Identität sich an einer Datenbank anmeldet, liegt auf der Datenebene | Nachweis nach DBS-121 vom Workload-Team einholen |
| DBS-30 Eigene Identität je Anwendung und Umgebungsstufe | nicht belegt, zu prüfen. Die verwendeten Identitäten liegen auf der Datenebene | Nachweis nach DBS-121 vom Workload-Team einholen |
| DBS-31 Berechtigungsumfang innerhalb der Datenbank | nicht belegt, zu prüfen. Die Rechte innerhalb einer Datenbank liegen auf der Datenebene und sind über die Verwaltungsebene nicht erreichbar | Nachweis nach DBS-122 vom Workload-Team einholen |
| DBS-32 Trennung von Lese- und Schreibrechten | nicht belegt, zu prüfen. Datenebene | Nachweis nach DBS-122 vom Workload-Team einholen |
| DBS-33 Schemaänderungsrechte | nicht belegt, zu prüfen. Datenebene | Nachweis nach DBS-122 vom Workload-Team einholen |
| DBS-34 Zugang von Personen zu produktiven Daten | nicht belegt, zu prüfen. Ein Personenzugang zur Datenebene ist über die Verwaltungsebene nicht sichtbar. Die Administratorgruppen tragen den Zugang auf der Verwaltungsebene und ihr Mitgliederbestand ist nicht erhoben | Mitgliederbestand der Administratorgruppen klären und den Weg für einen fachlichen Personenzugang festlegen |
| DBS-35 Nachweis der Berechtigungsvergabe | nicht belegt, zu prüfen. Datenebene | Nachweis nach DBS-122 vom Workload-Team einholen |

Transportverschlüsselung

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| DBS-36 Erzwungene Verschlüsselung des Transports | teilweise erfüllt. Für 12 von 16 Serverinstanzen ist sie belegt, nämlich für alle 5 logischen Server, alle 6 Server der einen quelloffenen Maschine und 1 von 5 der anderen. Für 4 Server der anderen Maschine ist der Serverparameter nicht abgefragt | Serverparameter zur Transportverschlüsselung für die 4 verbleibenden Server abfragen |
| DBS-37 Mindestfassung des Transportprotokolls | teilweise erfüllt. Die 12 belegten Server lassen allein die Fassungen 1.2 und 1.3 zu. Für 4 Server ist die Angabe nicht abgefragt | Mindestfassung für die 4 verbleibenden Server abfragen |
| DBS-38 Prüfung des Serverzertifikats durch den Aufrufer | nicht belegt, zu prüfen. Das Verhalten des Aufrufers liegt in der Anwendung | Nachweis nach DBS-123 vom Workload-Team einholen |
| DBS-39 Verbindungszeichenfolge | nicht belegt, zu prüfen. Die Verbindungsangaben liegen in der Anwendung | Nachweis nach DBS-123 vom Workload-Team einholen |
| DBS-40 Einheitliche Vorgabe über die Maschinen | erfüllt, soweit belegt. Die 12 belegten Server tragen dieselbe Mindestfassung. Beim Dienst mit logischem Server lässt der Dienst eine niedrigere Fassung nicht mehr zu, so dass der Zustand dort nicht abschaltbar ist | Zustand über eine Leitplanke sichern und die 4 offenen Server nachziehen |
| DBS-41 Nachweis der Vorgabe | teilweise erfüllt. 12 von 16 Serverinstanzen sind nachgewiesen, 4 nicht | Nachweis für die 4 verbleibenden Server führen |

Verschlüsselung im Ruhezustand

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| DBS-42 Verschlüsselung der Daten im Ruhezustand | teilweise erfüllt. Für 10 von 16 Serverinstanzen ist sie belegt, nämlich für alle 5 logischen Server und alle 5 Server der einen quelloffenen Maschine. Bei den 6 Servern der anderen Maschine trägt die Ressource kein Feld dazu, auch nicht im Einzelabruf mit einer neueren Schnittstellenfassung | Herkunft und Zustand der Verschlüsselung bei der zweiten quelloffenen Maschine über einen anderen Weg belegen |
| DBS-43 Schlüsselhoheit | erfüllt, soweit belegt. Alle 10 belegten Server verwenden einen Schlüssel des Herstellers, was dem Zustand bis zur Festlegung entspricht. Eine Festlegung besteht nicht | Schlüsselhoheit je Maschine nach 5.1 festlegen |
| DBS-44 Voraussetzung eines eigenen Schlüssels | gegenstandslos am Stichtag. Kein Server verwendet einen Schlüssel der Bank | Bei einer Festlegung für einen eigenen Schlüssel erneut prüfen |
| DBS-45 Verschlüsselung der Sicherungsdaten | nicht belegt, zu prüfen. Die Verschlüsselung der Sicherungsdaten ist nicht gesondert erhoben | Verschlüsselung der Sicherungsdaten je Maschine belegen |
| DBS-46 Verschlüsselung der zugrunde liegenden Ablage | erfüllt. Die Verschlüsselung der Ablageschicht erbringt der Hersteller und sie ist nicht abschaltbar | Keine Veranlassung |
| DBS-47 Zusätzliche Verschlüsselung der Infrastrukturschicht | nicht erfüllt. An allen 11 Datenbanken des Dienstes mit logischem Server ist sie abgeschaltet. Für die 11 Server mit eigener Instanz ist die Angabe nicht erhoben. Eine Nachrüstung ist bei bestehenden Servern nicht möglich | Entscheidung nach 5.1 treffen und bei künftigen Servern bei der Anlage umsetzen |
| DBS-48 Verschlüsselung einzelner Felder | nicht belegt, zu prüfen. Datenebene | Bedarf je Datenbestand mit dem Workload-Team klären |
| DBS-49 Nachweis je Server | teilweise erfüllt. 10 von 16 Serverinstanzen sind nachgewiesen. Bei 6 lässt die Ressource den Nachweis nicht zu, was als Erhebungsgrenze festgehalten ist | Erhebungsgrenze bei der zweiten quelloffenen Maschine gegenüber dem Hersteller klären |

Fassungsstand und Wartung

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| DBS-50 Unterstützte Fassung | erfüllt, soweit belegt. Alle 11 Server mit eigener Instanz laufen auf einer Fassung innerhalb der Unterstützung. Beim Dienst mit logischem Server gibt der Hersteller keinen Baustand bekannt, so dass ein Abgleich dort nicht möglich und auch nicht erforderlich ist | Unterstützungsende der eingesetzten Hauptfassungen je Server festhalten |
| DBS-51 Einheitliche Hauptfassung je Maschine und Umgebungsstufe | nicht erfüllt. Die 6 Server der einen quelloffenen Maschine tragen alle denselben Baustand. Die 5 Server der anderen tragen vier verschiedene Fassungen aus vier Hauptfassungen, und zwei als produktiv gekennzeichnete Server laufen auf verschiedenen Hauptfassungen | Hauptfassung für die produktiven Server nach 5.1 festlegen und die abweichenden Server nachziehen |
| DBS-52 Einspielen der Wartungsstände | nicht belegt, zu prüfen. Die Zeitpunkte der eingespielten Wartungsstände sind nicht erhoben | Wartungshistorie je Server über den Dienst abrufen |
| DBS-53 Wartungsfenster | nicht belegt, zu prüfen. Die Wartungsfenster sind in dieser Erhebung nicht erfasst | Wartungsfenster je Server erheben und gegen die fachliche Hauptzeit prüfen |
| DBS-54 Staffelung der Wartungsfenster | nicht belegt, zu prüfen. Ohne die Fenster ist die Staffelung nicht prüfbar | Mit DBS-53 gemeinsam erheben |
| DBS-55 Wirkung einer Wartung | nicht belegt, zu prüfen. Das Verbindungsverhalten liegt in der Anwendung | Nachweis nach DBS-124 vom Workload-Team einholen |
| DBS-56 Wechsel der Hauptfassung | nicht belegt, zu prüfen. Ein durchgeführter Fassungswechsel ist nicht erhoben | Vorgehen für den anstehenden Wechsel nach DBS-51 beschreiben |
| DBS-57 Nachweis des Fassungsstands | teilweise erfüllt. Für die 11 Server mit eigener Instanz ist der Fassungsstand nachweisbar. Bei einer der Maschinen weicht die kurze Fassungsangabe von der tatsächlich laufenden ab, so dass allein die ausführliche Angabe tragfähig ist. Beim Dienst mit logischem Server besteht kein Baustand | Auswertungen so führen, dass sie die ausführliche Fassungsangabe lesen |
| DBS-58 Überwachung des Unterstützungsendes | nicht belegt, zu prüfen. Eine laufende Beobachtung ist nicht erhoben | Beobachtung einrichten und an ein Signal binden |
| DBS-59 Erweiterungen und Zusatzbestandteile | nicht belegt, zu prüfen. Die innerhalb der Datenbankmaschinen aktiven Erweiterungen sind nicht erhoben | Liste der zugelassenen Erweiterungen nach 5.1 festlegen und den Bestand dagegen prüfen |

Dienstinterne Sicherung und Wiederherstellung

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| DBS-60 Dienstinterne Sicherung | erfüllt. Alle 16 Serverinstanzen führen die dienstinterne Sicherung des Herstellers | Zustand über eine Leitplanke sichern |
| DBS-61 Umfang der dienstinternen Sicherung | erfüllt. Der Hersteller erbringt die zeitpunktgenaue Wiederherstellung innerhalb des Aufbewahrungszeitraums | Keine Veranlassung |
| DBS-62 Aufbewahrungsdauer der zeitpunktgenauen Wiederherstellung | nicht erfüllt. Die Dauer unterscheidet sich um den Faktor fünf. Die 6 Fachdatenbanken des Dienstes mit logischem Server und die 5 Server der einen quelloffenen Maschine tragen 7 Tage, die 6 Server der anderen Maschine 35 Tage. Eine Begründung aus dem Schutzbedarf besteht für keinen der Werte | Einheitlichen Wert nach 5.1 festlegen und die Server darauf bringen |
| DBS-63 Begründung der Aufbewahrungsdauer | nicht erfüllt. Für keinen Server besteht eine Begründung der gewählten Dauer gegen die Entdeckungszeit einer fehlerhaften Datenänderung | Begründung je Datenbestand mit dem Workload-Team erarbeiten |
| DBS-64 Langfristige Aufbewahrung | nicht belegt, zu prüfen. Langfristige Aufbewahrungsrichtlinien sind in dieser Erhebung nicht erfasst | Bestand der langfristigen Aufbewahrung erheben und Bedarf nach 5.1 festlegen |
| DBS-65 Abgrenzung gegen die Archivierung | nicht belegt, zu prüfen. Ob für einen Datenbestand dieser Familie eine Aufbewahrungspflicht besteht, ist nicht erhoben | Aufbewahrungspflichten je Datenbestand mit dem Workload-Team klären |
| DBS-66 Löschschutz der Sicherungsdaten | nicht belegt, zu prüfen. Der Löschschutz der Sicherungsdaten ist nicht erhoben | Verhalten der Sicherungsdaten bei einer Löschung des Servers je Maschine klären |
| DBS-67 Löschung eines Servers | nicht belegt, zu prüfen. Die Ressourcensperren sind in dieser Erhebung nicht erfasst | Ressourcensperren je Server erheben |
| DBS-68 Wiederherstellungsweg | nicht erfüllt. Ein beschriebener Weg mit Prüfung des wiederhergestellten Stands und Umschaltung der Anwendung besteht für keine der drei Maschinen | Wiederherstellungsweg je Maschine beschreiben |
| DBS-69 Beteiligung der Anwendung an der Wiederherstellung | nicht belegt, zu prüfen. Die Umschaltbarkeit liegt in der Anwendung | Nachweis nach DBS-125 vom Workload-Team einholen |
| DBS-70 Zweite Kopie der Sicherungsdaten | teilweise erfüllt. Alle 6 Fachdatenbanken des Dienstes mit logischem Server tragen eine zweite Kopie, die 5 Systemdatenbanken nicht. Von den 11 Servern mit eigener Instanz trägt genau einer eine zweite Kopie, und zwar ein als nicht produktiv gekennzeichneter Server. Die 6 Server der einen Maschine tragen sie durchgehend nicht | Umfang nach 5.1 festlegen und die produktiven Server mit eigener Instanz nachziehen |
| DBS-71 Wiederherstellung an einem anderen Ort | nicht erfüllt. Für die vorhandenen zweiten Kopien besteht kein beschriebener Weg zur Wiederherstellung an einem anderen Ort | Weg beschreiben und in der Probe nach DBS-73 abdecken |
| DBS-72 Logische Löschung innerhalb der Datenbank | nicht belegt, zu prüfen. Die Erkennung liegt in der Anwendung | Nachweis nach DBS-126 vom Workload-Team einholen |
| DBS-73 Wiederherstellungsprobe | nicht erfüllt. Für keine der drei Maschinen ist eine Probe belegt. Damit trägt kein Glied der Wiederanlaufkette in Abschnitt 2.3 einen Planungswert | Erste Probe je Maschine nach 5.1 ansetzen und das Ergebnis festhalten |
| DBS-74 Nachweis der Sicherung je Server | teilweise erfüllt. Die eingerichtete Sicherung, die Aufbewahrungsdauer und die Redundanz der Ablage sind je Server nachweisbar. Der Löschschutz der Sicherungsdaten ist nicht nachweisbar | Löschschutz in den Nachweis aufnehmen |

Hochverfügbarkeit und Zonen

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| DBS-75 Hochverfügbarkeit eines produktiven Servers | teilweise erfüllt. 3 von 16 Serverinstanzen tragen einen Bereitschaftsstand, alle drei bei derselben quelloffenen Maschine. Die 6 Server der anderen Maschine tragen keinen, und beim Dienst mit logischem Server besteht kein eigener Bereitschaftsstand | Über die Hochverfügbarkeit der produktiven Server nach 5.1 entscheiden |
| DBS-76 Hochverfügbarkeit in nicht produktiven Umgebungen | nicht belegt, zu prüfen. Die Umgebungsstufe je Server ist nicht belegt, so dass nicht prüfbar ist, ob die vorhandenen Bereitschaftsstände auf produktiven Servern liegen | Mit DBS-05 gemeinsam erheben |
| DBS-77 Verteilung über Zonen | nicht erfüllt. Alle 3 vorhandenen Bereitschaftsstände liegen in derselben Verfügbarkeitszone wie der aktive Stand. Der Ausfall einer Zone trifft damit jeden Server dieser Familie | Zonenübergreifende Auslegung nach 5.1 entscheiden und die 3 bestehenden Bereitschaftsstände umstellen |
| DBS-78 Zonenredundanz beim Dienst mit logischem Server | nicht erfüllt. An allen 11 Datenbanken ist die Zonenredundanz abgeschaltet | Entscheidung nach 5.1 treffen, einschließlich des dafür nötigen Abrechnungsmodells |
| DBS-79 Voraussetzung der Zonenredundanz | nicht erfüllt. Die 6 Fachdatenbanken laufen in einem Abrechnungsmodell und in Rechenklassen, die die Zonenredundanz nicht zulassen. Eine Umsetzung von DBS-78 verlangt zuerst einen Wechsel der Rechenklasse | Wechsel der Rechenklasse als Teil der Entscheidung nach 5.1 führen |
| DBS-80 Umschaltung auf den Bereitschaftsstand | erfüllt. Die Umschaltung erbringt der Hersteller | Keine Veranlassung |
| DBS-81 Verhalten der Anwendung bei einer Umschaltung | nicht belegt, zu prüfen. Das Verhalten liegt in der Anwendung | Nachweis nach DBS-124 vom Workload-Team einholen |
| DBS-82 Zweite Region | erfüllt als Feststellung über den Dienst. Eine Ausgestaltung über zwei Regionen besteht an keinem Server. Eine Failovergruppe und ein Georeplikat bestehen nicht, was die Nacherhebung durch die Abfrage des Ressourcentyps belegt | Keine Veranlassung, solange kein Workload sie verlangt |
| DBS-83 Geprüfte Umschaltung | nicht erfüllt. Für keine Maschine ist eine geprüfte Umschaltung belegt | Prüfung gemeinsam mit der Probe nach DBS-73 ansetzen |
| DBS-84 Nachweis der Verfügbarkeitsauslegung | erfüllt. Die eingerichtete Hochverfügbarkeit und die Zonenlage sind je Server nachweisbar. Der Nachweis ergibt, dass die Zielklasse V2 an keinem Server erreicht ist | Abdeckungsnachweis fortschreiben |

Protokollierung und Metriken

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| DBS-85 Diagnoseeinstellung je Ressource | erfüllt. Alle 22 Ressourcen, auf denen der Dienst seine Protokolle führt, tragen genau eine Diagnoseeinstellung, nämlich die 11 Server mit eigener Instanz und die 11 Datenbanken des Dienstes mit logischem Server | Zustand über eine Leitplanke sichern |
| DBS-86 Ebene der Diagnoseeinstellung | erfüllt. Beim Dienst mit logischem Server liegt die Einstellung an der Datenbank. Auf der Ebene der 5 logischen Server besteht keine Einstellung, was dem Aufbau des Dienstes entspricht | Auswertungen so führen, dass sie die richtige Ebene je Ressourcentyp lesen |
| DBS-87 Umfang der Protokollkategorien | teilweise erfüllt. 17 der 22 Einstellungen führen die Protokolle als Gruppe vollständig. Die 5 Einstellungen an den Systemdatenbanken führen eine einzige Kategorie | Die 5 Einstellungen an den Systemdatenbanken auf den vollständigen Umfang bringen |
| DBS-88 Protokollierung der Anmeldungen und der Rechteänderungen | teilweise erfüllt. Bei den 17 Ressourcen mit vollständigem Umfang sind Anmeldungen und Rechteänderungen enthalten. Bei den 5 Systemdatenbanken ist allein die Kategorie der Sicherheitsprüfereignisse aktiv, so dass Rechteänderungen dort nicht erfasst sind | Mit DBS-87 gemeinsam beheben |
| DBS-89 Protokollierung der Datenzugriffe | nicht belegt, zu prüfen. Ob die Protokolle der 17 Ressourcen die einzelnen Datenzugriffe enthalten, ist aus der Angabe der Gruppe nicht ableitbar. Eine Entscheidung je Datenbestand besteht nicht | Entscheidung nach 5.1 treffen und den tatsächlichen Inhalt der Gruppe gegen die Protokolltabellen prüfen |
| DBS-90 Metrikkategorie | nicht erfüllt. Die Metrikkategorie ist an allen 27 geprüften Ressourcen abgeschaltet. Jedes Signal auf einen Messwert hat damit keine gespeicherte Vorgeschichte | Entscheidung nach 5.1 treffen und die Kategorie aktivieren |
| DBS-91 Einheitliche Herkunft der Einstellungen | nicht erfüllt. Zwei Herkünfte stehen nebeneinander. 17 Einstellungen sind über eine Leitplanke der Plattform entstanden, 5 von Hand. Die von Hand gesetzten tragen einen Namen mit Schreibfehler und führen eine einzige Kategorie | Die 5 von Hand gesetzten Einstellungen durch die Leitplanke ersetzen |
| DBS-92 Ziel der Protokolle | erfüllt. Jede Einstellung zielt auf einen Arbeitsbereich der Plattform. Die 11 Server mit eigener Instanz laufen auf vier verschiedene Arbeitsbereiche, die 11 Datenbanken auf einen gemeinsamen | Zuordnung der Arbeitsbereiche gegen die Vorgabe der Protokollfamilie abgleichen |
| DBS-93 Ausgewertete Messwerte | nicht erfüllt. Je Server sind keine auszuwertenden Messwerte benannt. Ohne die Übernahme der Metrikkategorie nach DBS-90 ist eine Auswertung ohnehin nicht möglich | Messwerte je Maschine benennen, nachdem DBS-90 umgesetzt ist |
| DBS-94 Aufbewahrung der Protokolle | nicht belegt, zu prüfen. Die Aufbewahrungsdauer der Zielarbeitsbereiche ist in dieser Erhebung nicht erfasst | Aufbewahrung der vier Zielarbeitsbereiche gegen die zentrale Vorgabe prüfen |
| DBS-95 Protokollierung innerhalb der Datenbank | nicht belegt, zu prüfen. Datenebene | Nachweis nach DBS-129 vom Workload-Team einholen |
| DBS-96 Nachweis der Protokollierung | erfüllt. Die vorhandene Einstellung, ihre aktiven Kategorien und ihr Ziel sind je Ressource nachgewiesen. Die Auswertung liest sowohl die einzeln geführten als auch die als Gruppe geführten Kategorien, nachdem eine Auswertung allein über die einzelnen Kategorien alle 17 über die Leitplanke gesetzten Einstellungen fälschlich als leer gemeldet hatte | Auswertung so festhalten, dass beide Felder gelesen werden |

Alarmierung

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| DBS-97 Signale je Server | nicht belegt, zu prüfen. Die Signalregeln sind in dieser Erhebung nicht erfasst | Bestand der Signalregeln je Server erheben und gegen die Signaltabelle abgleichen |
| DBS-98 Empfängerklasse je Signal | nicht belegt, zu prüfen. Ohne den Bestand der Signale ist die Zuordnung der Empfängerklassen nicht prüfbar | Mit DBS-97 gemeinsam erheben |
| DBS-99 Voraussetzung eines Signals auf einen Messwert | nicht erfüllt. Die Voraussetzung ist an keiner Ressource gegeben, weil die Metrikkategorie durchgehend abgeschaltet ist | Mit DBS-90 gemeinsam beheben |

Rechenklasse, Kapazität und Lebenszyklus

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| DBS-100 Wahl der Rechenklasse | nicht erfüllt. Die gewählten Rechenklassen lassen verlangte Funktionen nicht zu. Die 6 Fachdatenbanken laufen in den beiden untersten Klassen eines Abrechnungsmodells, das die Zonenredundanz nicht zulässt, und 6 Server mit eigener Instanz laufen in einer Klasse mit geteilter Leistung, die keine Hochverfügbarkeit zulässt | Rechenklassen gegen die verlangten Funktionen prüfen und nach 5.1 entscheiden |
| DBS-101 Rechenklassen mit geteilter Leistung | nicht erfüllt. Alle 6 Server der einen quelloffenen Maschine laufen in der kleinsten Klasse mit geteilter Leistung. Darunter sind als produktiv gekennzeichnete Server | Rechenklasse der produktiven Server dieser Maschine wechseln |
| DBS-102 Abrechnungsmodell der Rechenklasse | nicht erfüllt. Innerhalb der Familie bestehen drei verschiedene Modelle, nämlich ein verbrauchsunabhängiges Leistungsmaß beim Dienst mit logischem Server, eine Klasse mit geteilter Leistung bei der einen und eine allgemeine Leistungsklasse bei der anderen quelloffenen Maschine. Eine Festlegung besteht nicht | Modell je Maschine nach 5.1 festlegen |
| DBS-103 Speicherplatz | nicht belegt, zu prüfen. Der zugewiesene Speicherplatz ist je Server erhoben. Das erwartete Wachstum ist nicht erhoben, so dass kein Abgleich möglich ist | Erwartetes Wachstum je Datenbestand nach DBS-118 erheben |
| DBS-104 Leistung der Ablage | nicht belegt, zu prüfen. Die Leistung der Ablage ist bei einer Maschine erhoben, die Schreiblast der Anwendungen nicht | Schreiblast je Anwendung erheben und gegen die Leistung der Ablage stellen |
| DBS-105 Änderung der Rechenklasse | nicht belegt, zu prüfen. Durchgeführte Änderungen der Rechenklasse sind nicht erhoben | Bei der Umsetzung von DBS-100 als geplanten Schritt führen |
| DBS-106 Aufnahme eines Datenbestands | nicht belegt, zu prüfen. Ein Aufnahmeverfahren mit der Prüfung nach dem Schutzbedarf der bereits vorhandenen Bestände ist nicht belegt | Aufnahmeverfahren beschreiben und die Prüfung nach 5.1 festlegen |
| DBS-107 Stilllegung eines Servers | nicht belegt, zu prüfen. Eine durchgeführte Stilllegung ist nicht erhoben | Vorgehen zur Stilllegung beschreiben |
| DBS-108 Umgang mit den Sicherungsdaten nach der Stilllegung | nicht belegt, zu prüfen. Sicherungsdaten stillgelegter Server sind nicht erhoben | Mit DBS-107 gemeinsam festlegen |
| DBS-109 Nicht mehr genutzte Server | teilweise erfüllt. Die Namen der Server lassen bei mehreren keinen Zweck erkennen, darunter einer, der eine Erprobungsbezeichnung und zugleich die Kennzeichnung einer produktiven Stufe trägt. Eine Prüfung der Nutzung ist nicht belegt | Nutzung der Server ohne erkennbaren Zweck nach 5.1 klären |

Durchsetzung und Abweichungsnachweis

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| DBS-110 Technische Durchsetzung | teilweise erfüllt. Eine Leitplanke der Plattform wirkt nachweislich, nämlich die, die 17 Diagnoseeinstellungen gesetzt hat. Für die übrigen Sollwerte ist keine wirkende Leitplanke belegt | Leitplanken für die erfüllten Zustände nach DBS-13, DBS-25, DBS-40 und DBS-60 einrichten |
| DBS-111 Durchsetzungsort je Sollwert | nicht erfüllt. Der Brief nennt je Sollwert eine Zuständigkeit und keinen Durchsetzungsort | Durchsetzungsort je Sollwert nachtragen, gemeinsam mit den übrigen Steckbriefen |
| DBS-112 Nicht durchsetzbare Sollwerte | erfüllt. Die Sollwerte der Datenebene sind als solche gekennzeichnet und über einen Nachweis des Workload-Teams nach Abschnitt 3.3 geführt | Nachweise tatsächlich einholen |
| DBS-113 Abweichung vom Sollwert | nicht erfüllt. Für keine der festgestellten Abweichungen besteht eine benannte, begründete und befristete Ausnahme | Abweichungen dieses Abschnitts als befristete Ausnahmen führen |
| DBS-114 Wirkung der Frist | nicht erfüllt. Ein Ort, an dem die Frist einer Ausnahme technisch wirkt, besteht nicht | Gemeinsam mit den übrigen Steckbriefen lösen |
| DBS-115 Abdeckungsnachweis | nicht erfüllt. Ein fortlaufender Nachweis je Sollwert besteht nicht. Dieser Abschnitt ist eine Momentaufnahme und keine laufende Auswertung | Abdeckungsnachweis je Sollwert einrichten |

Einordnung der Befunde

115 Prüfpunkte, je Sollwert des Abschnitts 1 genau einer. Die 15 Sollwerte des Abschnitts 3.3 tragen keinen Prüfpunkt, weil die Zuordnung eines Servers zu einem Workload nicht erhoben ist und damit kein Workload benannt werden kann, gegen den zu prüfen wäre.

| Befund | Zahl |
| --- | --- |
| erfüllt, einschließlich dreier Befunde erfüllt soweit belegt und einer Feststellung über den Dienst | 16 |
| teilweise erfüllt | 21 |
| nicht erfüllt | 28 |
| nicht belegt, zu prüfen | 49 |
| gegenstandslos am Stichtag | 1 |

Was diese Familie von den bisher überführten unterscheidet: Die Grundhärtung ist weitgehend vorhanden und die Verfügbarkeitsauslegung fehlt vollständig. Der Netzzugang ist bei 15 von 16 Serverinstanzen geschlossen, die Transportverschlüsselung ist bei allen belegten Servern erzwungen, die Verschlüsselung im Ruhezustand ist bei allen belegten Servern aktiv, die verzeichnisgestützte Administration besteht bei 10 von 16, die Protokollierung ist auf allen 22 Ressourcen eingerichtet, auf denen der Dienst protokolliert, und die dienstinterne Sicherung läuft auf allen 16. Dem gegenüber steht, dass keine einzige Serverinstanz eine zonenübergreifende Auslegung trägt, dass die Aufbewahrungsdauer der einzigen Rückfallebene um den Faktor fünf auseinanderliegt, dass 10 von 11 Servern mit eigener Instanz keine zweite Kopie ihrer Sicherungsdaten haben und dass keine Wiederherstellung geprobt ist. Die Vertraulichkeit ist bei diesem Dienst erkennbar bearbeitet worden, die Verfügbarkeit nicht.

Die Rechenklasse ist der Grund, aus dem die Verfügbarkeit nicht nachrüstbar ist, ohne dass eine Kostenentscheidung vorausgeht. Bei den 6 Fachdatenbanken verlangt die Zonenredundanz einen Wechsel des Abrechnungsmodells, bei den 6 Servern der einen quelloffenen Maschine verlangt die Hochverfügbarkeit einen Wechsel der Rechenklasse. Beides ist in DBS-100 und DBS-101 als nicht erfüllt geführt und in 5.1 als Entscheidung angelegt. Eine Vorgabe zur Verfügbarkeit ohne diese Entscheidung bleibt ohne Wirkung.

Die 49 nicht belegten Prüfpunkte haben zwei Ursachen. 17 betreffen die Datenebene oder das Verhalten der Anwendung und sind über die Verwaltungsebene grundsätzlich nicht erreichbar. Sie sind allein über die Nachweise des Abschnitts 3.3 schließbar. Die übrigen 32 betreffen Gegenstände, die erhebbar sind und in dieser Erhebung nicht abgefragt waren, nämlich die Wartungsfenster, die Ressourcensperren, die langfristige Aufbewahrung, die Kennzeichnung, die Signalregeln, die Namenszonen, die Erweiterungen innerhalb der Maschinen und die Zuordnung eines Servers zu einem Workload. Sie sind mit einer erweiterten Erhebung zu schließen und tragen keine Erhebungsgrenze im eigentlichen Sinn.

Eine Erhebungsgrenze im eigentlichen Sinn besteht an zwei Stellen. Bei der einen quelloffenen Maschine trägt die Ressource kein Feld zur Herkunft des Verschlüsselungsschlüssels, auch nicht im Einzelabruf mit einer neueren Schnittstellenfassung, und ob die lokale Authentisierung dort abschaltbar ist, ist über die Verwaltungsebene nicht feststellbar. Beide Grenzen betreffen dieselben 6 Server und treffen zwei Zielklassen unmittelbar.

Die Nacherhebung vom 09.12.2026 hat drei Befunde von nicht belegt auf einen Zustand gebracht. Eine Failovergruppe, ein Verbund mehrerer Datenbanken und eine verwaltete Instanz bestehen nicht, was den Befund zu DBS-82 von nicht belegt auf nicht vorhanden wechselt. Der dokumentorientierte Dienst ist nicht genutzt, was ihn aus dem Abgleich nimmt und in 5.1 als Frage an die Zielstruktur stellt. Die Diagnoseeinstellungen bestehen vollständig, was zunächst gegenteilig ausgewertet war, weil die Auswertung allein die einzeln geführten Kategorien gelesen hatte und die als Gruppe geführten nicht. Der Befund zu DBS-96 hält diesen Umstand fest, weil er bei jeder künftigen Auswertung dieser Familie wieder auftreten kann.

## 6. Verfahrensbezogene Vorgaben

| Thema | Vorgabe |
| --- | --- |
| Schutzbedarfsfeststellung | Für jeden Datenbestand, der auf einem Server dieser Familie liegt, besteht eine Schutzbedarfsfeststellung. Ein Server trägt den höchsten Schutzbedarf aller auf ihm liegenden Bestände |
| Aufnahme eines Datenbestands | Die Aufnahme läuft über einen Antrag, der den fachlichen Bedarf, den Schutzbedarf, die erwartete Last, den Verfügbarkeitsanspruch und den Anspruch an den Wiederherstellungspunkt benennt. Aus diesen Angaben folgen Maschine, Rechenklasse, Verfügbarkeitsauslegung und Aufbewahrungsdauer |
| Abgrenzung zur Plattformleistung | Die Plattform erbringt den Datenbankserver, seinen Netzzugang, seine Verschlüsselung, seine Sicherung und seine Protokollierung. Sie erbringt nicht den Inhalt, das Schema, die Rechte innerhalb der Datenbank und die Erkennung einer fehlerhaften Datenänderung |
| Änderungen an der Dienstkonfiguration | Eine Änderung an der Konfiguration eines Servers läuft über den Bereitstellungsweg der Plattform. Eine Änderung am Portal wird in den Bereitstellungsweg zurückgeführt und bis dahin als Abweichung geführt |
| Änderungen an der Datenebene | Eine Änderung am Schema oder an den Rechten innerhalb einer Datenbank läuft über einen beschriebenen Lauf des Workloads mit Zeitpunkt und auslösender Identität. Eine Änderung von Hand an der laufenden Datenbank ist eine Abweichung |
| Wechsel der Hauptfassung | Ein Wechsel der Hauptfassung ist ein geplantes Vorhaben mit vorheriger Erprobung in einer nicht produktiven Umgebung, mit einem Rückfallweg und mit einer Unterrichtung der betroffenen Workloads |
| Störungsbearbeitung | Eine Störung an einem Datenbankserver läuft über die Störungsbearbeitung der Bank. Bei einer Störung, die allein die Erreichbarkeit betrifft, ist vor jeder Maßnahme am Dienst zu klären, ob die Ursache in der Namensauflösung oder in der Netzanbindung liegt |
| Sicherheitsvorfälle | Ein Verdacht auf einen unberechtigten Zugriff auf Fachdaten wird an die Sicherheitsüberwachung gemeldet. Deren Bewertung stützt sich auf die Protokolle nach DBS-88 und gegebenenfalls DBS-89. Die Behebung am Dienst erbringt IT-CT |
| Wiederherstellung | Eine Wiederherstellung wird vom Workload beantragt, von IT-CT durchgeführt und vom Workload fachlich abgenommen. Der Antrag benennt den Zeitpunkt, auf den zurückzugehen ist. Das Ergebnis wird festgehalten |
| Wiederherstellungsprobe | Je Maschine findet mindestens einmal jährlich eine Probe statt. Sie umfasst die Wiederherstellung in ein neues Ziel, die fachliche Prüfung und die Umschaltung der Anwendung. Das Ergebnis trägt die Planungswerte der Wiederanlaufkette |
| Freigabe und Ausnahmen | Eine Abweichung von einem Sollwert dieses Briefs ist benannt, begründet, einer Verantwortung zugeordnet und befristet. Die Freigabe erteilt nicht derjenige, der die Abweichung umsetzt |
| Umgang mit personenbezogenen Daten | Die Löschung personenbezogener Daten in der Datenbank beendet ihre Aufbewahrung nicht, weil die dienstinterne Sicherung sie über den Aufbewahrungszeitraum hinaus vorhält. Eine Löschpflicht ist gegen diesen Zeitraum und gegen eine etwaige langfristige Aufbewahrung zu prüfen |
| Verfremdung produktiver Daten | Produktive Daten werden vor ihrer Nutzung in einer nicht produktiven Umgebung verfremdet. Das Verfahren und seine Anwendung sind nachweisbar |
| Stilllegung | Die Stilllegung umfasst die Löschung der Daten, die Entfernung der Berechtigungen, die Entfernung der Netzanbindung, die Entfernung der Namenseinträge und eine ausdrückliche Entscheidung über die Sicherungsdaten |
| Drittbezug | Ein Zugriff eines Dritten auf einen Datenbankserver läuft über eine benannte Identität, einen benannten Weg und eine befristete Berechtigung. Ein Zugriff über einen öffentlichen Endpunkt ist dafür nicht der vorgesehene Weg |
| Nachweisführung | Die Nachweise des Abschnitts 3.3 werden bei der Aufnahme eines Datenbestands erstmals und danach bei jeder wesentlichen Änderung eingeholt. Ein nicht eingeholter Nachweis ist ein offener Punkt und kein erfüllter Sollwert |
| Überprüfung des Briefs | Der Brief wird bei einer Änderung des Angebots, bei einer neuen Erhebung und mindestens einmal jährlich überprüft. Die Kennungen bleiben dabei unverändert |

## Anhang: Technische Umsetzungsorte

Stand der Repositorien 11.11.2026.

| Repository | Aufgabe im Zielmodell |
| --- | --- |
| `terraform-azurerm-mssqlserver` | Baustein für den logischen Server und seine Datenbanken, einschließlich der privaten Anbindung, des Verzeichnisadministrators und der Sicherungseinstellungen |
| `wl-shared-services`, `deployments/mssqldatabases` | Einzige Aufrufstelle des Bausteins für den logischen Server. Erzeugt die 5 logischen Server und ihre Datenbanken |
| `terraform-azurerm-postgresqlserver` | Baustein für die Server mit eigener Instanz der einen quelloffenen Maschine, einschließlich des Netzmodells, der Verzeichnisverwaltung und der Sicherungseinstellungen |
| `wl-shared-services`, `deployments/postgresqldatabases` | Aufrufstelle des Bausteins für die Server der gemeinsam genutzten Dienste |
| `wl-kubernetes-itct`, `deployments/postgres` | Zweite Aufrufstelle desselben Bausteins für den Server, der einem Cluster zugeordnet ist |
| `lz-caf-core` | Leitplanken der Plattform. Hier liegt die Zuweisung, die die 17 Diagnoseeinstellungen dieser Familie nachträglich gesetzt hat |
| `lz-caf-connectivity` | Private Namenszonen und ihre Verknüpfung mit den Netzen. Voraussetzung für DBS-16 |
| `lz-alerting` | Signalregeln und Empfängergruppen. Vorgesehener Ort für die Signale nach DBS-97 |

Feststellungen zum Durchsetzungsort

Für die zweite quelloffene Maschine besteht kein Baustein und keine Aufrufstelle. Die 6 Server dieser Maschine sind damit nicht über einen nachweisbaren Weg entstanden, und für sie besteht kein Ort, an dem ein Sollwert dieses Briefs durchgesetzt werden könnte. Die einzige Nennung dieser Maschine im Bestand der Repositorien ist der Name einer Auswertungsabfrage. Das betrifft 6 von 16 Serverinstanzen und damit den größten Teil der Server mit abgeschalteter Verzeichnisanmeldung, abgeschalteter Hochverfügbarkeit und fehlender zweiter Kopie der Sicherungsdaten.

Die Diagnoseeinstellung entsteht nicht am Baustein des Servers, sondern nachträglich über eine Leitplanke in einem anderen Repository. Der Durchsetzungsort für DBS-85 bis DBS-87 liegt damit außerhalb des Bausteinorts des Servers. Das erklärt, warum die 5 Systemdatenbanken eine von Hand gesetzte Einstellung tragen, die neben der Leitplanke besteht.

Die Sollwerte DBS-08, DBS-29 bis DBS-35, DBS-38, DBS-39, DBS-48, DBS-55, DBS-69, DBS-72, DBS-81 und DBS-95 betreffen die Datenebene oder das Verhalten der Anwendung. Für sie besteht kein technischer Durchsetzungsort. Sie sind allein über die Nachweise des Abschnitts 3.3 geführt.

Der gesamte Abschnitt 3.3 trägt keinen technischen Ort. Die 15 Sollwerte DBS-116 bis DBS-130 sind Beiträge des Workload-Teams und über einen erwarteten Nachweis geführt. Das ist eine Eigenschaft der Zuständigkeit und kein Mangel des Anhangs.

Die 28 Adressregeln an dem einen Server mit öffentlichem Netzzugang haben keinen dokumentierten Entstehungsort. Sie kommen im Baustein des logischen Servers nicht vor, so dass sie außerhalb des Bereitstellungswegs entstanden sind.

## Nach dem Einfügen in Confluence zu setzende Makros

| Makro | Ort |
| --- | --- |
| Inhaltsverzeichnis | Unmittelbar unter der Fassungszeile, vor den Kopfdaten |
