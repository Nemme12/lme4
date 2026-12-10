# 01 Storage Services – Servicebrief

*DZ HYP | Servicebeschreibung und technischer Sollkatalog*

Fassung 2.0 – Entwurf | 09.12.2026

| Merkmal | Beschreibung |
| --- | --- |
| Servicefamilie | 01 Storage Services |
| Leistungsprofile | P1 Objektspeicher für Blobs. P2 Dateifreigaben über das Dateiprotokoll. Der hierarchische Namensraum für Analysezwecke, die Warteschlangen- und Tabellendienste des Kontos, die Archivstufe, die Dateiübertragung über ein eigenes Protokoll und der Dateizugriff ohne Identitätsprüfung sind nicht freigegeben |
| Service Owner und Ansprechpartner | IT-CT |
| Bereitstellung | Zentral über den Bereitstellungsweg der Plattform, ausgelöst im Workload-Onboarding. Jedes Konto entsteht mit abgeschaltetem öffentlichem Netzzugang, privater Anbindung und eingerichtetem Löschschutz |
| Standort | Germany West Central ist der Regelstandort. West Europe und Sweden Central sind für Workloads mit dort zulässigem Datenstandort zugelassen. Die georedundante Ablage hält eine zweite Kopie innerhalb derselben Regionspaarung |
| Angestrebtes Schutzprofil | T2 · I2 · A2 · V2 · D1 |
| Dokumentstatus | Entwurf |
| Produktstatus | Freigegeben für P1 und P2. Eine verbindliche interne Verfügbarkeitszusage besteht nicht, siehe Abschnitt 5 |
| Reifegrad des Angebots | Angeboten und breit genutzt. Die Protokollierung der Datenzugriffe, die davon abhängigen Signale, der von der Bank verwaltete Schlüssel und die einheitliche Dauer der Nachfristen sind noch nicht erreicht, siehe Abschnitt 5 |

Kurzbeschreibung für den Servicekatalog: Storage Services stellt den Speicherdienst der Azure-Plattform als zentralen Service bereit. Ein Workload erhält je Umgebungsstufe ein Speicherkonto, das privat angebunden ist, über das öffentliche Netz nicht erreichbar ist, seine Daten verschlüsselt und georedundant ablegt und einen Löschschutz mit Nachfrist trägt. Der Zugriff läuft über Identitäten des Verzeichnisses und nicht über Kontoschlüssel. Die Mittel im Konto selbst holen ein gelöschtes oder verändertes Objekt zurück, sie überdauern aber den Verlust des Kontos nicht. Die fachliche Nutzung der Daten und der Wiederanlauf der Anwendung bleiben beim Workload-Team.

Geltungsbereich: Der Brief gilt für die Speicherkonten der Azure-Plattform, also für den Objektspeicher und die Dateifreigaben, einschließlich ihrer Netzanbindung, ihrer Zugriffswege, ihrer Verschlüsselung, ihres Löschschutzes, ihrer Protokollierung und ihres Lebenszyklus. Er gilt nicht für die Sicherung der Konten in einem Tresor, nicht für die Fristen und Tabellenpläne der Protokollablage, nicht für die Entstehung der Identitäten und Rollen, nicht für den Aufbau des privaten Endpunkts, nicht für die Haltung eines Verschlüsselungsschlüssels und nicht für die Detektionsinhalte und die Vorfallsbearbeitung. Der Brief gilt ebenso nicht für den Speicher, den ein anderer Dienst innerhalb seiner eigenen Grenzen führt, etwa die Datenträger einer virtuellen Maschine oder die Ablage eines Datenbankdienstes. Die Familie stellt eine gehärtete Ablage bereit. Sie ersetzt keine Datensicherung, weil Löschschutz, Versionierung und Wiederherstellung auf einen Zeitpunkt innerhalb des Kontos liegen und mit dem Konto verloren gehen. Sie ersetzt keine Archivierung, weil eine Nachfrist die Daten zur Wiederherstellung und nicht zur geordneten langfristigen Haltung vorhält. Eine verschlüsselte Ablage schützt nicht gegen einen berechtigten Aufruf, weil dieser die Daten entschlüsselt liest.

Lesehilfe. Die Spalte Zuständigkeit benennt die Stelle, die die Einstellung setzt oder den Dienstbestandteil bereitstellt. Die Spalte Trägt beschreibt einen Beitrag zu T Vertraulichkeit, I Integrität, A Authentizität, V Verfügbarkeit und D Datenschutz. Ein Eintrag D1 bedeutet keine automatische Freigabe personenbezogener Daten. Die Spalte Kennung trägt die stabile Nummer einer Vorgabe, auf die andere Dokumente verweisen. Eine Kennung wird nie neu vergeben. Der Hinweis festzulegen kennzeichnet eine inhaltlich offene Vorgabe, deren Entscheidung in Abschnitt 5 steht. Ein Sollwert ohne diesen Hinweis gilt als entschieden. Die Verfügbarkeit einer Azure Policy ist nicht mit ihrer wirksamen Durchsetzung gleichzusetzen. Ein Sollwert beschreibt den Zielzustand und nicht den heutigen Bestand, der Abgleich dazu steht in Abschnitt 5.

## Verhältnis zu den übrigen Steckbriefen

Dieser Brief legt fest, wie ein Speicherkonto aussieht und wie auf seine Daten zugegriffen wird. Für alles, was eine Querschnittsfamilie allgemein festlegt, trägt er allein die Ausprägung dieses Dienstes und wiederholt die dortigen Sollwerte nicht.

| Thema | Festgelegt in diesem Brief | Festgelegt im anderen Steckbrief |
| --- | --- | --- |
| Private Anbindung und Namensauflösung | Dass ein Konto ohne öffentlichen Netzzugang betrieben wird und welche Teilressource je genutztem Dienst privat anzubinden ist | Aufbau des privaten Endpunkts, Zielsubnetz, Namensauflösung und Filterung in Familie 05 Networking & Connectivity, Abschnitt 1.8 Private Anbindung der Plattformdienste |
| Berechtigung gegenüber Netzweg | Dass ein privater Endpunkt das Konto an ein Netz bindet und nicht beschränkt, wer auf seine Daten zugreifen darf | Dass eine Rollenzuweisung die Zugriffsberechtigung trägt, in Familie 15 Identity & Access Services, Abschnitt 1.5 Rollenmodell, Fachrollen und Vergabeebenen |
| Rollen, Befristung und Rezertifizierung | Welche Datenrollen an diesem Dienst gebraucht werden und auf welcher Ebene sie zugewiesen werden | Entstehung der Identitäten, Vergabeebene, Befristung und Rezertifizierung in Familie 15 Identity & Access Services, Abschnitt 1.5 Rollenmodell, Fachrollen und Vergabeebenen |
| Verschlüsselungsschlüssel | Dass die Ablage verschlüsselt ist und welche Folge die Schlüsselhoheit für die Wiederherstellbarkeit hat | Haltung, Rotation und Lebenszyklus eines von der Bank verwalteten Schlüssels in Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.5 Kryptographie und Schlüsselverwaltung |
| Zugriffstoken mit begrenzter Geltung | Dass ein solches Token aus einer Verzeichnisidentität abgeleitet wird und welche Geltungsdauer gilt | Haltung und Lebenszyklus eines Geheimnisses in Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.7 Lebenszyklus von Geheimnissen |
| Protokollierung und Aufbewahrung | Welche Protokollkategorien dieser Dienst anbietet, welche davon der Pflicht unterliegen und an welcher Stelle sie entstehen | Aufnahmepfad, Arbeitsbereichsmodell, Tabellenpläne und Aufbewahrungsfrist in Familie 13 Monitoring & Observability, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Empfängerklasse und Reaktionsweg | Welcher Empfängerklasse ein Signal dieses Dienstes zugeordnet ist | Die vier Empfängerklassen, ihre Bedeutung und der Zustellweg in Familie 13 Monitoring & Observability, Abschnitt 1.8 Visualisierung, Alarmierung und Betriebsübergabe |
| Sicherung in einem Tresor | Dass die Mittel im Konto eine Sicherung ergänzen und nicht ersetzen, weil sie den Verlust des Kontos nicht überdauern | Tresorbetrieb, Tresorhärtung, Sicherungsrichtlinie, Aufbewahrung und Wiederherstellungsorganisation in Familie 14 Backup & Recovery Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Signale an der Sicherungsstrecke | Dass die Sicherungsstrecken dieses Dienstes zu überwachen sind und welche Strecken das sind | Die Signale auf den Zustand eines Tresors, auf eine Änderung der Sicherungsrichtlinie und auf die zweite Freigabestelle in Familie 14 Backup & Recovery Services, Abschnitt 1.9 Überwachung der Sicherungsläufe |
| Detektion und Vorfälle | Dass die Protokolle der Datenzugriffe für die Detektion bereitgestellt und weitergeleitet werden | Detektionsinhalte, Auswahl der Detektionsquellen und Vorfallsbearbeitung in Familie 16 Security Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Speicher innerhalb eines anderen Dienstes | Dass dieser Brief allein für eigenständige Speicherkonten gilt | Die Datenträger einer Maschine in Familie 06 Compute Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |

## 1. Sollkatalog – Zielkonfiguration

### 1.1 Schutzprofil und Geltungsbereich

| Zielklasse | Bedeutung für den Service | Wesentliche Beiträge des Sollkatalogs |
| --- | --- | --- |
| T2 – Vertraulichkeit hoch | Das Konto hält die Fachdaten einer Anwendung vollständig und im Klartext für jeden berechtigten Aufruf. Ein Kontoschlüssel ist ein Zugang zum gesamten Konto ohne Bindung an eine Person, und ein offener öffentlicher Endpunkt macht diesen Zugang aus dem Internet erreichbar | STO-10 für den abgeschalteten öffentlichen Zugang, STO-12 für die private Anbindung, STO-23 für den abgeschalteten Kontoschlüssel, STO-31 für den Berechtigungsumfang |
| I2 – Integrität hoch | Eine unbemerkte Veränderung oder Löschung einzelner Objekte ist der häufigste Schaden an diesem Dienst, und sie erzeugt keine Störung. Die Nachfristen und die Versionierung sind die Rückfallebene, und ihre Verkürzung wirkt wie eine Löschung | STO-44 bis STO-46 für die Nachfristen, STO-48 für die Versionierung, STO-54 für die Sperre gegen Löschen, STO-60 für die Protokollierung der Datenzugriffe |
| A2 – Authentizität hoch | Nachweisbar sein muss, wer welches Objekt gelesen, geschrieben oder gelöscht hat. Ein Zugriff über einen Kontoschlüssel oder über einen lokalen Benutzer ist keiner Person zuzuordnen und hebt diesen Nachweis auf, ohne eine Spur zu hinterlassen | STO-21 und STO-22 für die Authentisierung, STO-25 für die lokalen Benutzer, STO-62 für den Inhalt eines Protokolleintrags, STO-32 für die dauerhaft wirksamen Rollen |
| V2 – Verfügbarkeit hoch | Jede Anwendung, die ihre Daten hier hält, ist ohne diesen Dienst nicht arbeitsfähig, und zwar auch dann nicht, wenn sie selbst läuft. Die Wiederherstellung einzelner Objekte dauert Minuten, die eines ganzen Kontos wächst mit der Datenmenge | STO-05 für die georedundante Ablage, STO-56 für das Wiederherstellungsziel, STO-57 für die Handlungsanweisung, STO-68 für die ausgewerteten Metriken |
| D1 – Datenschutzklasse | Das Konto hält regelmäßig personenbezogene Fachdaten. Eine Nachfrist und eine Version halten diese Daten über die Löschung am Objekt hinaus vor, so dass eine Löschpflicht nicht am Löschvorgang endet. Der Ablageort entscheidet zugleich über den Ort der Verarbeitung | STO-04 für den Standort, STO-20 für die mandantenübergreifende Replikation, STO-78 für die Löschung und die Nachfrist, Abschnitt 6 für den Umgang mit personenbezogenen Daten |

Schutzbedarfsvererbung: Ein Speicherkonto trägt den höchsten Schutzbedarf aller Datenbestände, die in ihm liegen. Werden Daten unterschiedlicher Klassifizierung in einem Konto geführt, ist nach der kumulierten Wirkung zu klassifizieren und die Trennung über getrennte Konten herzustellen, weil innerhalb eines Kontos keine erzwungene Trennung wirkt. Die angebotenen Profile sind auf die genannten Zielklassen ausgerichtet. Ein höherer Schutzbedarf verlangt eine eigene Ausgestaltung, und der Weg dazu ist in Abschnitt 5.1 als offener Punkt geführt. Die Datenschutzklasse D1 beschreibt die zulässige Datenklasse und keine eigenständige technische Schutzfunktion.

### 1.2 Konto, Standort und Redundanz

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| STO-01 | Entstehung eines Kontos | Jedes Speicherkonto entsteht über den zentralen Bereitstellungsweg der Plattform. | IT-CT | I2 · T2 |
| STO-02 | Benennung | Der Name eines Kontos nennt seinen Workload, seine Umgebungsstufe und seine Region und lässt ihn ohne weitere Nachfrage einordnen. | IT-CT | I2 |
| STO-03 | Kontoart | Ein Konto ist von der Art, die alle freigegebenen Dienste und die Härtungseinstellungen dieses Briefs trägt. | IT-CT | — |
| STO-04 | Standort | Ein Konto liegt im Regelstandort. Ein abweichender Standort ist allein zulässig, wenn der Datenstandort für die enthaltenen Daten zugelassen ist. | IT-CT | T2 · D1 |
| STO-05 | Redundanz der Ablage | Die Daten liegen georedundant, so dass sie den Verlust einer Region überdauern. | IT-CT | V2 |
| STO-06 | Abweichende Redundanz | Eine nur lokal redundante Ablage ist allein für eine Umgebungsstufe ohne notfallrelevante Daten zulässig und wird mit Begründung und Frist geführt. | IT-CT | V2 |
| STO-07 | Zonenredundanz | Für welche Verfügbarkeitsklasse eine zonenredundante Ablage gefordert ist, ist festzulegen. | IT-CT | V2 |
| STO-08 | Hierarchischer Namensraum | Der hierarchische Namensraum gehört zu keinem freigegebenen Profil. Ob er in einem eigenen Profil angeboten wird, ist festzulegen. | IT-CT | — |
| STO-09 | Dimensionierung | Das Konto ist nach dem benannten Bedarf an Datenmenge, Objektzahl und Zugriffsrate dimensioniert. | IT-CT | V2 |

Abgrenzung: Dieser Abschnitt legt den Zuschnitt und die Ablage eines Kontos fest. Seine Netzanbindung steht in Abschnitt 1.3, seine Zugriffswege in Abschnitt 1.4. Die Angaben zum Bedarf bringt das Workload-Team nach Abschnitt 3.3 bei, weil sie sich aus der Konfiguration nicht ableiten lassen.

### 1.3 Netzzugang und private Anbindung

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| STO-10 | Öffentlicher Netzzugang | Ein Konto ist über das öffentliche Netz nicht erreichbar. Die Einstellung ist ausdrücklich gesetzt und nicht dem Standardverhalten des Dienstes überlassen. | IT-CT | T2 · D1 |
| STO-11 | Standardaktion der Netzregeln | Die Standardaktion der Netzregeln verweigert den Zugriff, so dass allein ausdrücklich zugelassene Pfade wirken. | IT-CT | T2 |
| STO-12 | Private Anbindung | Für jeden genutzten Dienst des Kontos besteht ein eigener privater Endpunkt. | IT-CT | T2 · D1 |
| STO-13 | Namensauflösung | Der private Name eines Kontos wird allein über den zentralen privaten Auflösungspfad aufgelöst. | IT-CT | T2 · V2 |
| STO-14 | Form des Namensendpunkts | Der Namensendpunkt eines Kontos folgt der Standardform, weil die zentrale private Auflösung allein auf diese greift. | IT-CT | A2 · V2 |
| STO-15 | Ausnahme vom abgeschalteten Zugang | Eine Ausnahme vom abgeschalteten öffentlichen Zugang ist begründet, befristet und technisch hinterlegt. | IT-CT | T2 |
| STO-16 | Zulässiger Kopierbereich | Ein serverseitiger Kopiervorgang ist auf Quellen innerhalb der privaten Anbindung begrenzt. | IT-CT | T2 · D1 |
| STO-17 | Anonymer Zugriff auf Objekte | Ein Zugriff ohne Authentisierung ist nicht erlaubt. | IT-CT | T2 |
| STO-18 | Unverschlüsselter Transport | Ein unverschlüsselter Zugriff ist abgeschaltet. | IT-CT | T2 · I2 |
| STO-19 | Mindestversion des Transportprotokolls | Die Mindestversion des Transportprotokolls ist auf die jeweils freigegebene Fassung gesetzt und lässt keine ältere zu. | IT-CT | T2 |
| STO-20 | Mandantenübergreifende Replikation | Eine Replikation über die Grenze des eigenen Mandanten hinaus ist nicht erlaubt. | IT-CT | T2 · D1 |

Abgrenzung: Der Aufbau des privaten Endpunkts, das Zielsubnetz, die Filterung und die Führung der privaten Namenszonen stehen in Familie 05 Networking & Connectivity, Abschnitt 1.8 Private Anbindung der Plattformdienste. Ein abgeschalteter öffentlicher Zugang erzeugt keinen privaten Endpunkt, beide Einstellungen sind getrennt zu setzen. Ein privater Endpunkt bindet das Konto an ein Netz und beschränkt nicht, wer auf seine Daten zugreifen darf. Die Begrenzung des Kopierbereichs nach STO-16 wirkt auf die Quelle eines serverseitigen Kopiervorgangs und ist kein allgemeiner Schutz gegen einen Datenabfluss, weil ein berechtigter Aufruf die Daten weiterhin lesen und außerhalb ablegen kann.
### 1.4 Authentisierung und Zugriff

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| STO-21 | Authentisierung am Objektdienst | Der Zugriff auf Objekte erfolgt mit einer Identität des zentralen Verzeichnisses. | IT-CT | T2 · A2 |
| STO-22 | Authentisierung an der Dateifreigabe | Der Zugriff auf eine Dateifreigabe erfolgt mit einer Identität des zentralen Verzeichnisses. Ob dafür die Verzeichnisidentität der Plattform oder eine aus dem Rechenzentrum übernommene Identität gilt, ist festzulegen. | IT-CT | T2 · A2 |
| STO-23 | Gemeinsamer Kontoschlüssel | Der Zugriff über den gemeinsamen Kontoschlüssel ist abgeschaltet. | IT-CT | T2 · A2 |
| STO-24 | Herausgabe der Kontoschlüssel | Ein Kontoschlüssel wird nicht an ein Workload-Team herausgegeben und nicht in einer Anwendung hinterlegt. | IT-CT | T2 · A2 |
| STO-25 | Lokale Benutzer | Lokale Benutzer am Konto sind abgeschaltet, weil sie einen Zugangsweg neben der Verzeichnisidentität eröffnen. | IT-CT | T2 · A2 |
| STO-26 | Dateiübertragung über ein eigenes Protokoll | Die Dateiübertragung über ein eigenes Protokoll ist abgeschaltet. | IT-CT | T2 · A2 |
| STO-27 | Dateizugriff ohne Identitätsprüfung | Der Dateizugriff über ein Protokoll ohne Identitätsprüfung ist abgeschaltet. | IT-CT | T2 · A2 |
| STO-28 | Technische Identitäten | Eine Anwendung greift mit einer vom Dienst selbst getragenen technischen Identität zu und nicht mit einem hinterlegten Geheimnis. | IT-CT | T2 · A2 |
| STO-29 | Zugriffstoken mit begrenzter Geltung | Ist ein Zugriffstoken mit begrenzter Geltung erforderlich, wird es aus einer Verzeichnisidentität abgeleitet und nicht aus einem Kontoschlüssel. | IT-CT | T2 · A2 |
| STO-30 | Geltungsdauer eines Zugriffstokens | Ein Zugriffstoken gilt für die kürzeste Dauer, die der Zweck verlangt, und wird nicht unbefristet ausgegeben. | IT-CT | T2 · A2 |
| STO-31 | Berechtigungsumfang | Eine Berechtigung auf Daten wird auf der kleinsten tragfähigen Ebene zugewiesen und nicht auf der Ebene des gesamten Kontos, wenn ein einzelner Behälter genügt. | IT-CT | T2 |
| STO-32 | Dauerhaft wirksame Rollen | Eine Rolle mit Zugriff auf Daten ist nicht dauerhaft wirksam, sondern wird für den Zeitraum der Tätigkeit aktiviert. | IT-CT | T2 · A2 |
| STO-33 | Berechtigung zur Wiederherstellung | Welche Rolle eine Wiederherstellung im Konto auslösen darf und ob sie dauerhaft wirksam ist, ist festzulegen. Die Vergabeebene und die Befristung richten sich nach Familie 15 Identity & Access Services, Abschnitt 1.5 Rollenmodell, Fachrollen und Vergabeebenen. | IT-CT | T2 · V2 |
| STO-34 | Nachvollziehbarkeit eines Datenzugriffs | Ein Zugriff auf Daten ist der handelnden Identität zuzuordnen, auch wenn er über eine Anwendung erfolgt. | IT-CT | A2 |
| STO-35 | Trennung von Verwaltung und Datenzugriff | Eine Berechtigung zur Verwaltung des Kontos schließt den Zugriff auf seine Daten nicht ein, und beide Berechtigungen werden getrennt vergeben. | IT-CT | T2 · A2 |

Abgrenzung: Die Entstehung der Identitäten, die Vergabeebene einer Rollenzuweisung, ihre Befristung und ihre Rezertifizierung stehen in Familie 15 Identity & Access Services, Abschnitt 1.5 Rollenmodell, Fachrollen und Vergabeebenen. Die Haltung eines Geheimnisses steht in Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.7 Lebenszyklus von Geheimnissen. Eine Berechtigung zur Verwaltung des Kontos erlaubt es, die Einstellungen dieses Abschnitts zu ändern, und wirkt damit mittelbar auf den Datenzugriff. Diese Abhängigkeit ist der Grund für STO-35.

### 1.5 Verschlüsselung

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| STO-36 | Verschlüsselung im Ruhezustand | Die Daten sind im Ruhezustand verschlüsselt, ohne dass dafür eine Einstellung zu setzen ist. | Microsoft | T2 |
| STO-37 | Zusätzliche Verschlüsselung der Infrastruktur | Die zusätzliche Verschlüsselung auf der Ebene der Infrastruktur ist eingeschaltet. | IT-CT | T2 |
| STO-38 | Zeitpunkt der Festlegung | Die zusätzliche Verschlüsselung der Infrastruktur wird bei der Entstehung des Kontos festgelegt, weil sie danach nicht mehr einschaltbar ist. | IT-CT | T2 |
| STO-39 | Schlüsselhoheit | Für welche Schutzbedarfsklasse ein von der Bank verwalteter Schlüssel verlangt ist, ist festzulegen. | IT-CT | T2 |
| STO-40 | Folge der Schlüsselhoheit | Liegt die Schlüsselhoheit bei der Bank, ist der Verlust des Schlüssels dem Verlust der Daten gleichzusetzen, und der Schlüssel ist entsprechend gegen Löschen geschützt. | IT-CT | T2 · V2 |
| STO-41 | Verschlüsselung der Übertragung | Die Übertragung ist verschlüsselt, sobald der unverschlüsselte Zugriff abgeschaltet ist. | Microsoft | T2 · I2 |
| STO-42 | Einheitlichkeit über die Dienste | Die Verschlüsselungseinstellung gilt für alle genutzten Dienste eines Kontos gleich, so dass kein Dienst dahinter zurückfällt. | IT-CT | T2 |
| STO-43 | Nachweis des Verschlüsselungszustands | Der Verschlüsselungszustand jedes Kontos ist zentral auswertbar und wird nicht je Konto einzeln erfragt. | IT-CT | T2 · A2 |

Abgrenzung: Die Haltung, die Rotation und der Lebenszyklus eines von der Bank verwalteten Schlüssels stehen in Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.5 Kryptographie und Schlüsselverwaltung. Eine Verschlüsselung im Ruhezustand schützt gegen den Zugriff auf den Datenträger und nicht gegen einen berechtigten Aufruf, weil dieser die Daten entschlüsselt erhält. Sie ersetzt deshalb keine der Festlegungen des Abschnitts 1.4. Ob der Löschschutz am Verschlüsselungsschlüssel dem Löschschutz der Daten entspricht, ist in Abschnitt 5.1 als offener Punkt geführt.

### 1.6 Löschschutz und Wiederherstellung im Dienst

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| STO-44 | Nachfrist für gelöschte Objekte | Ein gelöschtes Objekt bleibt für eine festgelegte Nachfrist wiederherstellbar. | IT-CT | I2 · V2 |
| STO-45 | Nachfrist für gelöschte Behälter | Ein gelöschter Behälter bleibt für eine festgelegte Nachfrist wiederherstellbar. | IT-CT | I2 · V2 |
| STO-46 | Nachfrist für gelöschte Dateifreigaben | Eine gelöschte Dateifreigabe bleibt für eine festgelegte Nachfrist wiederherstellbar. | IT-CT | I2 · V2 |
| STO-47 | Dauer der Nachfristen | Welche Dauer die Nachfristen je Umgebungsstufe tragen, ist festzulegen. | IT-CT | I2 · V2 |
| STO-48 | Versionierung | Jede Änderung an einem Objekt erzeugt eine eigene Fassung, so dass der vorherige Inhalt erhalten bleibt. | IT-CT | I2 |
| STO-49 | Fortlaufender Änderungsnachweis | Die Änderungen an den Objekten eines Kontos sind in fortlaufender Folge nachvollziehbar. | IT-CT | I2 · A2 |
| STO-50 | Wiederherstellung auf einen Zeitpunkt | Für welche Schutzbedarfsklasse die Wiederherstellung auf einen Zeitpunkt verlangt ist, ist festzulegen. | IT-CT | I2 · V2 |
| STO-51 | Momentaufnahmen der Dateifreigaben | Von einer Dateifreigabe werden Momentaufnahmen erzeugt, aus denen ein früherer Stand zurückgeholt werden kann. | IT-CT | I2 · V2 |
| STO-52 | Rhythmus und Aufbewahrung der Momentaufnahmen | In welchem Rhythmus Momentaufnahmen entstehen und wie lange sie aufbewahrt werden, ist festzulegen. | IT-CT | I2 · V2 |
| STO-53 | Verhältnis zur Sicherung im Tresor | Die Mittel dieses Abschnitts liegen im Konto und überdauern seinen Verlust nicht. Sie ergänzen die Sicherung in einem Tresor und ersetzen sie nicht. | IT-CT | V2 |
| STO-54 | Sperre gegen Löschen des Kontos | Ein Konto trägt eine Sperre, die seine versehentliche Löschung verhindert. | IT-CT | V2 · I2 |
| STO-55 | Nachweis des Löschschutzes | Welche Mittel des Löschschutzes an einem Konto wirken, ist zentral auswertbar. | IT-CT | I2 · A2 |
| STO-56 | Wiederherstellungsziel | Zu jedem Konto ist festgelegt, welcher Stand bis zu welchem Zeitpunkt zurückgeholt werden kann. | IT-CT | V2 |
| STO-57 | Handlungsanweisung | Für jeden Wiederherstellungsweg dieses Abschnitts besteht eine Handlungsanweisung, die ohne Kenntnis des Einzelfalls ausführbar ist. | IT-CT | V2 |

Abgrenzung: Die Mittel dieses Abschnitts holen ein gelöschtes oder verändertes Objekt innerhalb des Kontos zurück. Sie wirken gegen einen Bedienfehler und gegen eine fehlerhafte Anwendung. Sie wirken nicht gegen die Löschung des Kontos, nicht gegen die Löschung der Ressourcengruppe und nicht gegen einen Angreifer mit Verwaltungsrechten am Konto, weil alle drei die Nachfristen mitnehmen. Für diese Fälle ist eine Sicherung außerhalb des Kontos nötig, und sie steht in Familie 14 Backup & Recovery Services, Abschnitt 1 Sollkatalog – Zielkonfiguration. Eine Nachfrist ist keine Archivierung, weil sie die Daten zur Wiederherstellung und nicht zur geordneten langfristigen Haltung vorhält. Eine Verkürzung einer Nachfrist wirkt wie eine Löschung aller Objekte, die älter als die neue Frist sind, und ist deshalb eine Änderung mit Freigabebedarf nach Abschnitt 6.

Drei Wiederherstellungswege sind zu unterscheiden. Ein einzelnes Objekt innerhalb seiner Nachfrist wird aus der Nachfrist zurückgeholt, und das gelingt in Minuten. Ein veränderter Inhalt wird aus einer früheren Fassung zurückgeholt, und das setzt STO-48 voraus. Ein ganzer Behälter auf einen früheren Zeitpunkt wird über die Wiederherstellung auf einen Zeitpunkt zurückgeholt, und das setzt STO-48, STO-49 und STO-50 gleichzeitig voraus. Fehlt eine dieser drei Voraussetzungen, ist der dritte Weg nicht verfügbar, und zwar auch dann nicht, wenn die beiden ersten wirken.

### 1.7 Protokollierung und Metriken

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| STO-58 | Aufnahmeweg am Objektdienst | Der Objektdienst eines Kontos leitet seine Protokolle an die zentrale Protokollablage, und der Aufnahmeweg ist am Dienst selbst gesetzt. | IT-CT | A2 · I2 |
| STO-59 | Aufnahmeweg am Dateidienst | Der Dateidienst eines Kontos leitet seine Protokolle an die zentrale Protokollablage, und der Aufnahmeweg ist am Dienst selbst gesetzt. | IT-CT | A2 · I2 |
| STO-60 | Protokollierung der Datenzugriffe | Lesende, schreibende und löschende Zugriffe auf Daten werden protokolliert, nicht allein die Verwaltungsvorgänge. | IT-CT | A2 · I2 · D1 |
| STO-61 | Protokollierung der Verwaltungsvorgänge | Jede Änderung an den Einstellungen eines Kontos ist protokolliert und der handelnden Identität zugeordnet. | IT-CT | A2 · I2 |
| STO-62 | Inhalt eines Protokolleintrags | Ein Protokolleintrag nennt die handelnde Identität, den Zeitpunkt, das betroffene Objekt und das Ergebnis des Zugriffs. | IT-CT | A2 |
| STO-63 | Ziel der Protokolle | Die Protokolle gehen in die zentrale Ablage und nicht in ein Konto des Workloads. | IT-CT | I2 · A2 |
| STO-64 | Lückenlosigkeit | Die Protokollierung ist für jedes Konto ab seiner Entstehung wirksam und entsteht nicht erst mit der ersten Nutzung. | IT-CT | A2 · I2 |
| STO-65 | Abschaltbarkeit | Die Protokollierung eines Kontos ist nicht aus dem Workload heraus abschaltbar. | IT-CT | A2 · I2 |
| STO-66 | Nachweis der Protokollierung | Welches Konto seine Protokolle an die zentrale Ablage leitet, ist zentral auswertbar und wird nicht je Konto einzeln erfragt. | IT-CT | A2 |
| STO-67 | Bereitstellung für die Detektion | Die Protokolle der Datenzugriffe stehen der Sicherheitsüberwachung zur Auswertung bereit und werden ihr zugeleitet. | IT-CT | T2 · A2 |
| STO-68 | Ausgewertete Metriken | Verfügbarkeit, Antwortverhalten, Fehlerquote, Datenmenge und Zahl der Anfragen eines Kontos werden ausgewertet. | IT-CT | V2 |
| STO-69 | Auslastung eines Freigabekontingents | Die Auslastung des Kontingents einer Dateifreigabe wird ausgewertet, weil eine erreichte Grenze den Schreibzugriff beendet. | IT-CT | V2 |

Abgrenzung: Der Aufnahmepfad, das Arbeitsbereichsmodell, die Tabellenpläne und die Aufbewahrungsfrist der Protokolle stehen in Familie 13 Monitoring & Observability, Abschnitt 1 Sollkatalog – Zielkonfiguration. Dieser Brief legt allein fest, welche Kategorien dieser Dienst anbietet, welche davon der Pflicht unterliegen und an welcher Stelle sie entstehen. Die Protokollierung der Verwaltungsvorgänge und die der Datenzugriffe sind zwei getrennte Kategorien, und sie werden an verschiedenen Stellen gesetzt. Die erste wirkt auf der Ebene der Ressource, die zweite je genutztem Dienst des Kontos. Ein Konto mit protokollierten Verwaltungsvorgängen und ohne protokollierte Datenzugriffe zeigt deshalb nicht, wer welches Objekt gelesen hat, und genügt dem Schutzziel A2 nicht. Die Detektionsinhalte und die Auswahl der Detektionsquellen stehen in Familie 16 Security Services, Abschnitt 1 Sollkatalog – Zielkonfiguration.

### 1.8 Alarmierung

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| STO-70 | Einrichtung der Signale | Für jedes Signal der nachfolgenden Tabelle besteht eine Regel, die bei Eintritt des Ereignisses auslöst. | IT-CT | V2 · I2 |
| STO-71 | Empfängerklasse je Signal | Jedes Signal dieser Familie ist genau einer Empfängerklasse zugeordnet, und die Zuordnung ist begründet. | IT-CT | V2 |
| STO-72 | Voraussetzung der datenbezogenen Signale | Ein Signal auf einen Datenzugriff setzt die Protokollierung nach STO-60 voraus und ist ohne sie nicht einrichtbar. | IT-CT | A2 · T2 |

| Signal | Empfängerklasse | Begründung der Einordnung |
| --- | --- | --- |
| Öffentlicher Netzzugang eines Kontos eingeschaltet | Sofortreaktion | Das Konto ist damit aus dem Internet erreichbar, und der Zustand hält an, solange er nicht beendet wird |
| Gemeinsamer Kontoschlüssel wieder zugelassen | Sofortreaktion | Jeder Besitzer des Schlüssels erlangt damit vollen Zugriff auf das Konto ohne Bindung an eine Person |
| Löschung eines Kontos ausgelöst | Sofortreaktion | Mit dem Konto gehen die Nachfristen und die Versionen verloren, und das Zeitfenster für einen Abbruch ist kurz |
| Konto über den Datenpfad nicht erreichbar | Sofortreaktion | Jede Anwendung, die ihre Daten hier hält, ist in diesem Zustand nicht arbeitsfähig |
| Standardaktion der Netzregeln auf Zulassen geändert | Bereitschaft | Die Wirkung tritt erst mit einem offenen Netzzugang ein, so dass eine Reaktion innerhalb der Bereitschaft genügt |
| Privater Endpunkt entfernt oder nicht mehr verbunden | Bereitschaft | Der Zugriffsweg bricht ab, und die Wiederherstellung berührt die Netzkonfiguration |
| Sperre gegen Löschen des Kontos entfernt | Bereitschaft | Die Löschung wird damit möglich, ist aber noch nicht erfolgt |
| Nachfrist verkürzt oder Löschschutz abgeschaltet | Bereitschaft | Die Wirkung ist nicht rückholbar für Objekte, die älter als die neue Frist sind |
| Diagnoseeinstellung eines Kontos entfernt oder geändert | Bereitschaft | Ab diesem Zeitpunkt entsteht keine Spur mehr, und die Lücke ist nachträglich nicht zu füllen |
| Kontoschlüssel abgerufen oder neu erzeugt | Arbeitstag | Der Vorgang ist im Zielzustand nach STO-23 ohne Wirkung, zeigt aber eine Abweichung im Umgang mit dem Konto |
| Versionierung eines Kontos abgeschaltet | Arbeitstag | Bestehende Fassungen bleiben erhalten, allein neue entstehen nicht mehr |
| Anstieg fehlgeschlagener Authentisierungsversuche | Arbeitstag | Einzelne Fehlversuche sind im Betrieb normal, erst ihre Häufung ist auffällig |
| Ungewöhnlich hohe gelesene Datenmenge | Arbeitstag | Der Befund braucht den Abgleich mit dem erwarteten Zugriffsverhalten und ist ohne diesen nicht zu bewerten |
| Kontingent einer Dateifreigabe nahe der Grenze | Arbeitstag | Die Grenze beendet den Schreibzugriff, ihr Erreichen kündigt sich aber über Tage an |
| Abgeschlossene Wiederherstellung im Konto | Nachrichtlich | Der Vorgang ist beendet, und die Meldung dient dem Nachweis |
| Änderung einer Lebenszyklusregel | Nachrichtlich | Die Regel wirkt mit Verzögerung, und die Änderung läuft über die Freigabe nach Abschnitt 6 |
| Durch eine Lebenszyklusregel gelöschte Objekte | Nachrichtlich | Die Löschung ist beabsichtigt, und die Meldung belegt die Wirkung der Regel |

Abgrenzung: Die vier Empfängerklassen, ihre Bedeutung, ihr Zustellweg und die dahinter liegende Bereitschaftsorganisation stehen in Familie 13 Monitoring & Observability, Abschnitt 1.8 Visualisierung, Alarmierung und Betriebsübergabe. Dieser Brief ordnet allein die Signale dieses Dienstes ein. Die Schwellen der mengenabhängigen Signale sind in Abschnitt 5.1 als offener Punkt geführt, weil sie ohne das erwartete Zugriffsverhalten des Workloads nicht festzulegen sind.

### 1.9 Lebenszyklus, Stufen und Löschung

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| STO-73 | Ausgangsstufe | Die Daten eines Kontos liegen in der Zugriffsstufe für häufigen Zugriff. | IT-CT | V2 |
| STO-74 | Weitere Zugriffsstufen | Welche weiteren Zugriffsstufen angeboten werden und unter welcher Bedingung, ist festzulegen. | IT-CT | V2 |
| STO-75 | Automatischer Stufenwechsel | Ein automatischer Wechsel der Zugriffsstufe findet nur über eine freigegebene Regel statt und nicht auf Zuruf. | IT-CT | V2 · I2 |
| STO-76 | Automatische Löschung | Eine Regel löscht Objekte allein dann automatisch, wenn die fachliche Aufbewahrungsfrist des Workloads das vorsieht. | IT-CT | I2 · D1 |
| STO-77 | Grundlage der Frist | Die Frist einer Lebenszyklusregel geht auf die benannte fachliche Aufbewahrungsfrist zurück und nicht auf einen technischen Richtwert. | IT-CT | I2 · D1 |
| STO-78 | Löschung und Nachfrist | Eine durch eine Regel gelöschte Fassung bleibt für die Dauer der Nachfrist wiederherstellbar, so dass eine Löschpflicht nicht mit dem Löschvorgang erfüllt ist. | IT-CT | D1 · I2 |
| STO-79 | Änderung einer Lebenszyklusregel | Die Änderung einer Lebenszyklusregel läuft über die Freigabe nach Abschnitt 6, weil sie rückwirkend auf den gesamten Bestand wirkt. | IT-CT | I2 · D1 |

Abgrenzung: Eine Lebenszyklusregel wirkt auf den gesamten Bestand eines Kontos und nicht allein auf neue Objekte. Eine zu kurz gesetzte Frist löscht deshalb beim ersten Lauf alles, was älter ist. Das ist der Grund für STO-79. Die fachliche Aufbewahrungsfrist bringt das Workload-Team nach Abschnitt 3.3 bei. Die Aufbewahrungsfrist der Protokolle ist davon verschieden und steht in Familie 13 Monitoring & Observability, Abschnitt 1 Sollkatalog – Zielkonfiguration.

### 1.10 Durchsetzung und Abweichungsnachweis

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| STO-80 | Erzwingung der Härtung | Die Einstellungen dieses Abschnitts 1 sind zentral erzwungen und nicht allein im Bereitstellungsweg hinterlegt. | IT-CT | T2 · I2 |
| STO-81 | Wirkungsweise der Leitplanke | Eine Leitplanke verhindert die Entstehung eines Kontos außerhalb des Sollzustands und meldet nicht allein die Abweichung. | IT-CT | T2 · I2 |
| STO-82 | Abweichungsbericht | Der Abgleich des Bestands gegen diesen Sollkatalog wird fortlaufend ausgewertet und je Konto ausgewiesen. | IT-CT | I2 · A2 |
| STO-83 | Befristung einer Ausnahme | Eine Ausnahme von einer Einstellung dieses Abschnitts ist technisch befristet, so dass sie mit Ablauf der Frist von selbst endet. | IT-CT | T2 · I2 |
| STO-84 | Prüfung des Bestands | Der Bestand wird in festem Rhythmus gegen diesen Sollkatalog geprüft, und das Ergebnis wird berichtet. | IT-CT | I2 · A2 |
| STO-85 | Konten außerhalb der Automatisierung | Ein Konto, das nicht über den zentralen Bereitstellungsweg entstanden ist, wird erfasst und entweder überführt oder mit Begründung und Frist geführt. | IT-CT | I2 · T2 |

Abgrenzung: Eine Vorgabe ohne Durchsetzungsort ist nicht durchsetzbar. Die drei zulässigen Orte sind das Modul des Bereitstellungswegs, die zentrale Zuweisung einer Leitplanke und ein Verfahren mit benanntem Zuständigen. Welche Vorgabe dieses Briefs an welchem Ort durchgesetzt wird, steht im Anhang. Die Befristung nach STO-83 ist technisch gemeint und nicht als Vermerk in einer Liste, weil eine nicht technisch befristete Ausnahme unbemerkt dauerhaft wird.

### 1.11 Leistungsgrenzen und Kapazität

| Grenze | Bedeutung für Workloads |
| --- | --- |
| Durchsatz und Anfragerate je Konto | Die Grenze gilt je Konto und nicht je Behälter. Mehrere lastintensive Anwendungen in einem Konto teilen sie, so dass eine Anwendung die andere ausbremst |
| Kontingent einer Dateifreigabe | Die Grenze ist je Freigabe gesetzt. Ist sie erreicht, endet der Schreibzugriff, und bestehende Daten bleiben lesbar |
| Zahl der Momentaufnahmen je Dateifreigabe | Die Zahl ist begrenzt. Ein engerer Rhythmus verkürzt deshalb den Zeitraum, der insgesamt abgedeckt ist |
| Wirksamkeit der Nachfrist | Die Nachfrist wirkt innerhalb des Kontos. Mit dem Konto, mit seiner Ressourcengruppe oder mit dem Abonnement geht sie verloren |
| Umfang der Wiederherstellung auf einen Zeitpunkt | Der Weg deckt Objekte innerhalb eines Behälters ab. Er holt keinen gelöschten Behälter und keine Dateifreigabe zurück |
| Dauer einer Wiederherstellung großer Datenmengen | Die Dauer wächst mit der Datenmenge und der Zahl der Objekte. Für große Bestände ist sie nicht aus der Dauer einer Einzelwiederherstellung abzuleiten |
| Einheitlichkeit der Verschlüsselungseinstellung | Die zusätzliche Verschlüsselung der Infrastruktur ist nach der Entstehung des Kontos nicht mehr einschaltbar. Ein bestehendes Konto ist dafür neu aufzubauen |
| Umstellung der Redundanz | Eine Umstellung der Redundanzart ist nicht in jeder Richtung möglich und nicht ohne Kopiervorgang. Die Ablageart ist deshalb bei der Entstehung zu entscheiden |
| Gültigkeitsbereich der Netzregeln | Die Netzregeln wirken auf dem öffentlichen Endpunkt. Über einen privaten Endpunkt greifen sie nicht, so dass dort allein die Berechtigung begrenzt |
| Trennung innerhalb eines Kontos | Innerhalb eines Kontos wirkt keine erzwungene Trennung zwischen Behältern. Eine Trennung unterschiedlicher Schutzbedarfe entsteht allein über getrennte Konten |

## 2. Servicelevel, Leistung und Wiederanlauf

### 2.1 Servicelevel und Abhängigkeiten

| Kennzahl | Standardprofil | Grenze |
| --- | --- | --- |
| Verfügbarkeitszusage des Herstellers | Der Hersteller sagt für den Lesezugriff und den Schreibzugriff je Redundanzart eine Verfügbarkeit zu. Der zugesagte Wert steht im Vertragswerk des Herstellers und ändert sich mit diesem | Die Zusage gilt für den Dienst und nicht für den IT-Service. Fällt die Anbindung, die Namensauflösung oder die Berechtigung aus, ist das Konto für die Anwendung nicht erreichbar, ohne dass die Zusage verletzt ist |
| Interne Verfügbarkeitszusage | Eine verbindliche interne Zusage für diesen Service besteht nicht | Ohne interne Zusage ist eine Verfügbarkeitsanforderung eines IT-Service nicht gegen diesen Service abgesichert. Der Punkt ist in Abschnitt 5.1 geführt |
| Haltbarkeit der Ablage | Die Ablage hält mehrere Kopien innerhalb eines Standorts. Die georedundante Ablage hält zusätzlich eine Kopie in der gepaarten Region | Die Haltbarkeit schützt gegen den Verlust von Datenträgern und nicht gegen eine Löschung. Eine gelöschte Fassung ist in allen Kopien gelöscht |
| Verzögerung der georedundanten Kopie | Die Kopie in der gepaarten Region entsteht fortlaufend und zeitversetzt | Die Verzögerung ist nicht zugesagt und nicht abfragbar. Bei einem Regionsausfall kann der zuletzt geschriebene Stand fehlen |
| Umschaltung in die gepaarte Region | Die Umschaltung ist für die georedundante Ablage vorgesehen | Sie steht nicht für jede Redundanzart zur Verfügung und ist nicht umkehrbar, ohne eine erneute Umschaltung auszuführen. Die Übung dieses Wegs ist in Abschnitt 5.1 geführt |
| Antwortverhalten und Durchsatz | Der Hersteller nennt je Kontoart und Zugriffsstufe eine Anfragerate und einen Durchsatz | Beide Werte gelten je Konto. Die Grenzen stehen in Abschnitt 1.11 |
| Bereitstellung der Metriken | Der Hersteller stellt die Metriken zu Verfügbarkeit, Antwortverhalten, Fehlerquote und Datenmenge bereit | Die Auswertung und die Alarmierung entstehen nicht von selbst, sondern nach STO-68 und STO-70 |
| Wiederanlaufzeit und tolerierbarer Datenverlust | Dieser Service unterstellt keinen Standardwert, weil beide Größen je IT-Service aus der Betroffenheitsanalyse abgeleitet werden | Ohne benannte Werte ist nicht zu beurteilen, ob die Mittel dieses Briefs ausreichen. Die Werte werden nach STO-87 und STO-88 eingefordert |

### 2.2 Technische Wiederherstellung nach Fehlerbild

| Fehlerbild | Technische Leistung | Voraussetzung / Grenze |
| --- | --- | --- |
| Einzelnes Objekt versehentlich gelöscht | Rückholung aus der Nachfrist | Setzt STO-44 voraus und wirkt allein innerhalb der laufenden Nachfrist |
| Inhalt eines Objekts fehlerhaft überschrieben | Rückholung einer früheren Fassung | Setzt STO-48 voraus. Ohne Versionierung ist der vorherige Inhalt verloren |
| Behälter versehentlich gelöscht | Rückholung des Behälters aus der Nachfrist | Setzt STO-45 voraus. Die Nachfrist für Behälter ist von der für Objekte verschieden |
| Dateifreigabe versehentlich gelöscht | Rückholung der Freigabe aus der Nachfrist | Setzt STO-46 voraus |
| Fehlerhafter Lauf einer Anwendung über viele Objekte | Rückführung eines Behälters auf einen Zeitpunkt vor dem Lauf | Setzt STO-48, STO-49 und STO-50 gleichzeitig voraus. Fehlt eine der drei, steht der Weg nicht zur Verfügung |
| Früherer Stand einer Dateifreigabe benötigt | Rückholung aus einer Momentaufnahme | Setzt STO-51 voraus. Der erreichbare Stand richtet sich nach dem Rhythmus nach STO-52 |
| Konto gelöscht | Keine Leistung dieses Briefs | Mit dem Konto gehen Nachfristen, Fassungen und Momentaufnahmen verloren. Die Wiederherstellung setzt eine Sicherung außerhalb des Kontos nach Familie 14 Backup & Recovery Services, Abschnitt 1.8 Wiederherstellung voraus |
| Ressourcengruppe oder Abonnement gelöscht | Keine Leistung dieses Briefs | Gleiche Begründung wie beim gelöschten Konto |
| Angreifer mit Verwaltungsrechten am Konto | Keine Leistung dieses Briefs | Wer die Einstellungen ändern darf, kann Nachfrist und Versionierung abschalten und danach löschen. Die Rückfallebene liegt außerhalb des Kontos |
| Ausfall der Region | Umschaltung in die gepaarte Region bei georedundanter Ablage | Setzt STO-05 voraus. Der zuletzt geschriebene Stand kann fehlen, und die Umschaltung ist nicht für jede Redundanzart verfügbar |
| Ausfall der privaten Anbindung | Keine Leistung dieses Briefs | Das Konto ist unversehrt und für die Anwendung nicht erreichbar. Der Weg liegt in Familie 05 Networking & Connectivity, Abschnitt 1.8 Private Anbindung der Plattformdienste |
| Verlust eines von der Bank verwalteten Schlüssels | Keine Leistung dieses Briefs | Ohne den Schlüssel sind die Daten nicht lesbar. Der Löschschutz am Schlüssel liegt in Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.5 Kryptographie und Schlüsselverwaltung |

Ein Zeitwert in diesem Abschnitt ist ein technischer Planungswert ab Erkennung und Auslösung und keine Zusage.

### 2.3 Wiederanlaufkette

Die Kette benennt je Glied genau einen Zuständigen. Eine Summe über die ganze Kette entsteht hier nicht, weil die Glieder des Workload-Teams je IT-Service verschieden sind.

| Glied | Zuständig | Technischer Planungswert | Herkunft des Werts |
| --- | --- | --- | --- |
| Erkennung des Schadens | IT-CT | festzulegen | Hängt an der Schwelle des auslösenden Signals, die nach Abschnitt 5.1 offen ist. Ein Schaden ohne Signal wird erst durch eine Meldung des Workload-Teams erkannt |
| Meldung und Einordnung | IT-CT | festzulegen | Richtet sich nach der Empfängerklasse nach STO-71 und dem Reaktionsweg in Familie 13 Monitoring & Observability, Abschnitt 1.8 Visualisierung, Alarmierung und Betriebsübergabe |
| Entscheidung über den Weg | IT-CT | festzulegen | Setzt die Angabe des Workload-Teams nach STO-87 und STO-88 voraus, weil erst sie den geeigneten Weg bestimmt |
| Bereitstellung der Berechtigung | IT-CT | festzulegen | Hängt daran, ob die Rolle für die Wiederherstellung dauerhaft wirksam ist. Die Entscheidung dazu ist in STO-33 offen |
| Technische Wiederherstellung eines einzelnen Objekts | IT-CT | Minuten | Leistungsmerkmal des Dienstes, Rückholung aus der Nachfrist ohne Datenbewegung |
| Technische Wiederherstellung eines Behälters auf einen Zeitpunkt | IT-CT | wächst mit der Datenmenge | Leistungsmerkmal des Dienstes. Ein belastbarer Wert für große Bestände liegt nicht vor und ist in Abschnitt 5.1 geführt |
| Fachliche Prüfung des zurückgeholten Stands | Workload-Team | festzulegen | Hängt am Prüfumfang der Anwendung und ist je IT-Service verschieden |
| Wiederaufnahme der Verarbeitung | Workload-Team | festzulegen | Hängt am Anlaufverhalten der Anwendung und ist je IT-Service verschieden |

Die Summe der Glieder von IT-CT ist erst zu bilden, wenn die mit festzulegen gekennzeichneten Werte entschieden sind. Bis dahin ist die Kette nicht gegen eine Wiederanlaufanforderung zu prüfen, und der Punkt ist in Abschnitt 5.1 geführt.

## 3. Zuständigkeiten und Beiträge

### 3.1 Zuständigkeitsmatrix

| Aufgabe | IT-CT | Workload-Team | Microsoft | SO-SEC |
| --- | --- | --- | --- | --- |
| Bereitstellung eines Speicherkontos | führt | beantragt | stellt bereit | — |
| Härtung der Kontoeinstellungen nach Abschnitt 1 | führt | — | stellt bereit | — |
| Private Anbindung und Namensauflösung | führt | wirkt mit | stellt bereit | — |
| Klassifizierung der abgelegten Daten | wirkt mit | führt | — | wirkt mit |
| Benennung der fachlichen Aufbewahrungsfrist | — | führt | — | — |
| Vergabe der Berechtigungen auf Daten | führt | beantragt | stellt bereit | — |
| Verschlüsselung im Ruhezustand | setzt um | — | stellt bereit | — |
| Einrichtung des Löschschutzes und der Nachfristen | führt | — | stellt bereit | — |
| Einrichtung der Protokollierung | führt | — | stellt bereit | — |
| Auswertung der Protokolle zur Detektion | stellt bereit | — | — | führt |
| Bearbeitung eines Sicherheitsvorfalls | wirkt mit | wirkt mit | — | führt |
| Einrichtung und Pflege der Signale | führt | wirkt mit | stellt bereit | — |
| Durchführung einer Wiederherstellung | führt | wirkt mit | stellt bereit | — |
| Fachliche Abnahme eines zurückgeholten Stands | — | führt | — | — |
| Einrichtung einer Lebenszyklusregel | setzt um | beantragt | stellt bereit | — |
| Freigabe einer Ausnahme vom Sollkatalog | führt | beantragt | — | wirkt mit |
| Prüfung des Bestands gegen den Sollkatalog | führt | — | — | — |

SO-SEC erscheint in dieser Matrix allein bei der Detektion, bei der Vorfallsbearbeitung und bei der Mitwirkung an einer Ausnahme. Die operative Umsetzung in der Cloud liegt vollständig bei IT-CT.

### 3.2 Was über den zentralen Bereitstellungsweg entsteht

Ein Workload-Team erhält ein Speicherkonto, das ohne eigenes Zutun bereits in seinem Sollzustand steht. Es ist über das öffentliche Netz nicht erreichbar, es ist für jeden genutzten Dienst privat angebunden, seine Daten liegen verschlüsselt und georedundant, der gemeinsame Kontoschlüssel ist abgeschaltet, der Löschschutz mit Nachfrist und die Versionierung sind eingerichtet, das Konto trägt eine Sperre gegen seine Löschung, und seine Protokolle gehen in die zentrale Ablage. Das Team muss keine dieser Einstellungen selbst setzen und kann sie auch nicht abschalten.

Zwei Dinge entstehen auf diesem Weg heute nicht. Die Protokollierung der Datenzugriffe ist an keinem Konto gesetzt, so dass die darauf aufbauenden Signale nach STO-72 nicht einrichtbar sind. Die Dauer der Nachfristen ist nicht einheitlich festgelegt, so dass sie sich je Konto unterscheidet. Beide Punkte stehen in Abschnitt 5.1 und sind keine Aufgabe des Workload-Teams.

### 3.3 Was die konsumierende Seite bereitstellt

| Kennung | Thema | Beitrag des Workload-Teams | Erwarteter Nachweis |
| --- | --- | --- | --- |
| STO-86 | Klassifizierung der Daten | Benennt je Datenbestand den Schutzbedarf und ob personenbezogene Daten enthalten sind | Eingetragene Schutzbedarfsfeststellung des IT-Service |
| STO-87 | Wiederanlaufzeit | Benennt die Zeit, innerhalb derer die Daten nach einem Schaden wieder verfügbar sein müssen | Ableitung aus der Betroffenheitsanalyse des IT-Service |
| STO-88 | Tolerierbarer Datenverlust | Benennt den Zeitraum, dessen Datenverlust der fachliche Betrieb verkraftet | Ableitung aus der Betroffenheitsanalyse des IT-Service |
| STO-89 | Fachliche Aufbewahrungsfristen | Benennt je Datenbestand, wie lange er aufzubewahren und wann er zu löschen ist | Dokumentierte Frist mit ihrer fachlichen oder rechtlichen Grundlage |
| STO-90 | Identitäten | Benennt die Identitäten und Gruppen, die auf die Daten zugreifen, und ihren Zweck | Liste der benötigten Identitäten mit benanntem Verantwortlichen |
| STO-91 | Rechtebedarf | Benennt je Identität, welche Art von Zugriff sie braucht, und begrenzt ihn auf das Nötige | Begründeter Rechtebedarf je Identität und Behälter |
| STO-92 | Kommunikationsbeziehungen | Benennt, aus welchen Netzen und von welchen Diensten aus auf das Konto zugegriffen wird | Übersicht der Zugriffswege zur Prüfung der privaten Anbindung |
| STO-93 | Kapazitätsbedarf | Benennt die erwartete Datenmenge, die Zahl der Objekte und die Zugriffsrate | Dimensionierungsangabe mit ihrem Planungshorizont |
| STO-94 | Geeignete Clients | Stellt sicher, dass die eingesetzten Programmbibliotheken die geforderte Transportversion und die Authentisierung über das Verzeichnis beherrschen | Nachweis der eingesetzten Fassungen |
| STO-95 | Durchführung einer Wiederherstellung | Löst die Wiederherstellung aus, benennt den Zielstand und wirkt an der Übung mit | Protokoll der ausgelösten Wiederherstellung |
| STO-96 | Fachliche Abnahme | Prüft nach einer Wiederherstellung die fachliche Brauchbarkeit des zurückgeholten Stands und gibt ihn frei | Dokumentierte Abnahme des Stands |
| STO-97 | Zugriffsverhalten | Benennt, wie häufig und wie zeitnah die Daten im Verlauf ihres Lebens gelesen werden | Angabe zum Zugriffsverhalten als Grundlage für Stufen und Schwellen |

Betreibt IT-CT selbst eine Anwendung auf der Plattform, erbringt sie dieselben Beiträge in der Rolle des Workload-Teams. Die Beiträge entfallen nicht deshalb, weil Bereitstellung und Nutzung in derselben Organisationseinheit liegen.

## 4. Herstellerleistung, Vertrag und Kosten

### 4.1 Herstellerleistung und Datenverarbeitung

| Bereich | Beschreibung |
| --- | --- |
| Dienst | Azure Storage mit den Diensten Blob Storage und Azure Files. Die Warteschlangen- und Tabellendienste des Kontos sind nicht freigegeben |
| Betriebsmodell | Der Hersteller betreibt die Infrastruktur, den Datenträgerunterbau und die Replikation. Die Konfiguration des Kontos und seine Härtung liegen bei IT-CT |
| Verschlüsselung im Ruhezustand | Der Hersteller verschlüsselt die Daten ohne Zutun der Bank. Bei einem von der Bank verwalteten Schlüssel liegt die Hoheit über den Schlüssel bei der Bank, der Verschlüsselungsvorgang bleibt beim Hersteller |
| Standort der Verarbeitung | Die Daten liegen in der gewählten Region. Die georedundante Ablage hält eine Kopie in der gepaarten Region derselben geografischen Zone |
| Zugriff des Herstellers | Ein Zugriff des Herstellerpersonals auf Kundendaten ist vertraglich geregelt. Die Prüfung der Wirksamkeit dieser Regelung liegt nicht in diesem Brief |
| Zertifizierungen und Prüfberichte | Der Hersteller weist Zertifizierungen und Prüfberichte für den Dienst nach. Die Bewertung ihrer Reichweite liegt beim Auslagerungsmanagement |
| Änderungen am Dienst | Der Hersteller ändert Leistungsmerkmale und kündigt die Abkündigung eines Merkmals an. Die Beobachtung dieser Ankündigungen liegt bei IT-CT |
| Unterstützung im Störungsfall | Die Unterstützung läuft über den Supportvertrag des Herstellers. Die Störungsbearbeitung gegenüber dem Workload-Team bleibt bei IT-CT |

### 4.2 Kosten und Abrechnung

| Kostentreiber | Bedeutung |
| --- | --- |
| Abgelegte Datenmenge | Der größte Anteil der Kosten. Er wächst mit jeder Fassung, mit jeder Momentaufnahme und mit jedem Objekt in einer Nachfrist, auch wenn diese fachlich nicht mehr gebraucht werden |
| Redundanzart | Die georedundante Ablage kostet mehr als die lokal redundante, weil sie eine zweite Kopie hält |
| Zugriffsstufe | Eine Stufe für seltenen Zugriff senkt die Kosten der Ablage und erhöht die Kosten je Zugriff. Bei häufigem Zugriff kehrt sich der Vorteil um |
| Zahl der Vorgänge | Jeder Lese-, Schreib- und Auflistungsvorgang wird abgerechnet. Eine Anwendung mit vielen kleinen Vorgängen kostet mehr als eine mit wenigen großen |
| Abgehender Datenverkehr | Der Verkehr aus der Region heraus wird abgerechnet. Der Verkehr innerhalb der Region über die private Anbindung nicht in gleicher Weise |
| Versionierung und Änderungsnachweis | Beide erzeugen zusätzliche Ablage. Ohne eine Lebenszyklusregel für alte Fassungen wächst sie unbegrenzt |
| Wiederherstellung auf einen Zeitpunkt | Der Weg setzt Versionierung und Änderungsnachweis voraus und trägt deren Kosten mit |
| Mindestaufbewahrung je Zugriffsstufe | Eine Stufe für seltenen Zugriff rechnet eine Mindestdauer ab. Ein früher gelöschtes Objekt wird dennoch für diese Dauer berechnet |

Die Kosten der Protokollablage entstehen nicht in diesem Service. Sie fallen in Familie 13 Monitoring & Observability, Abschnitt 1 Sollkatalog – Zielkonfiguration an und wachsen mit der Protokollierung der Datenzugriffe nach STO-60 deutlich, weil diese je Zugriff und nicht je Verwaltungsvorgang entsteht.

## 5. Offene Entscheidungen und Abgleich mit dem Bestand

### 5.1 Offene Entscheidungen

| Entscheidung | Verbleibende Festlegung | Zuständig |
| --- | --- | --- |
| Zonenredundante Ablage, STO-07 | Für welche Verfügbarkeitsklasse eine zonenredundante Ablage gefordert ist und ob sie neben der Georedundanz oder an ihrer Stelle tritt | IT-CT |
| Hierarchischer Namensraum, STO-08 | Ob für den hierarchischen Namensraum ein eigenes Leistungsprofil entsteht, und wenn ja, mit welchen abweichenden Sollwerten für Berechtigung und Protokollierung | IT-CT |
| Identitätsmodell der Dateifreigabe, STO-22 | Ob die Authentisierung an einer Dateifreigabe über die Verzeichnisidentität der Plattform oder über eine aus dem Rechenzentrum übernommene Identität erfolgt, und welche Folge das für die Nachvollziehbarkeit hat | IT-CT |
| Berechtigung zur Wiederherstellung, STO-33 | Welche Rolle eine Wiederherstellung im Konto auslösen darf und ob sie dauerhaft wirksam ist oder für den Zeitraum der Tätigkeit aktiviert wird | IT-CT |
| Schlüsselhoheit, STO-39 | Für welche Schutzbedarfsklasse ein von der Bank verwalteter Schlüssel verlangt ist, und wie die davon betroffenen bestehenden Konten überführt werden | IT-CT |
| Dauer der Nachfristen, STO-47 | Welche Dauer die Nachfrist für Objekte, für Behälter und für Dateifreigaben je Umgebungsstufe trägt, und wie die bestehenden abweichenden Fristen vereinheitlicht werden | IT-CT |
| Wiederherstellung auf einen Zeitpunkt, STO-50 | Für welche Schutzbedarfsklasse der Weg verlangt ist. Die Vorfassung hatte den Punkt als entschieden geführt, ohne eine Begründung zu nennen | IT-CT |
| Momentaufnahmen der Dateifreigaben, STO-52 | In welchem Rhythmus Momentaufnahmen entstehen, wie lange sie aufbewahrt werden und wie sich der Rhythmus zur begrenzten Zahl je Freigabe verhält | IT-CT |
| Weitere Zugriffsstufen, STO-74 | Welche weiteren Zugriffsstufen angeboten werden, unter welcher Bedingung ein Wechsel stattfindet und ob die Archivstufe freigegeben wird | IT-CT |
| Protokollierung der Datenzugriffe, STO-58 bis STO-60 | Wie die Protokollierung der Datenzugriffe für den gesamten Bestand eingerichtet wird, in welcher Reihenfolge und mit welcher Wirkung auf das Kostenvolumen der Protokollablage | IT-CT |
| Zulässiger Kopierbereich, STO-16 | Welcher Kopierbereich gilt und wie die Konten überführt werden, die heute drei verschiedene Zustände tragen. Die Vorfassung hatte den Punkt als entschieden geführt | IT-CT |
| Verfügbarkeitszusage und Servicezeiten | Ob für diesen Service eine verbindliche interne Verfügbarkeitszusage und eine Servicezeit entstehen, und mit welchem Wert | IT-CT |
| Schwellen der Signale, STO-70 | Welche Schwelle jedes mengen- und zeitabhängige Signal trägt. Die Festlegung setzt das Zugriffsverhalten nach STO-97 voraus | IT-CT |
| Summe der Wiederanlaufkette, Abschnitt 2.3 | Welchen Planungswert die mit festzulegen gekennzeichneten Glieder tragen, damit die Summe der Glieder von IT-CT bildbar wird | IT-CT |
| Wiederherstellung großer Datenmengen | Welcher Planungswert für die Wiederherstellung eines großen Bestands gilt, und ob er durch eine Übung belegt wird | IT-CT |
| Übung der Umschaltung in die gepaarte Region | Ob die Umschaltung geübt wird, in welchem Rhythmus und mit welchem Nachweis | IT-CT |
| Sonderfälle der Zugriffstoken, STO-29 und STO-30 | Für welche Zwecke ein Zugriffstoken zulässig bleibt, welche Geltungsdauer je Zweck gilt und wie die Ausgabe nachgewiesen wird | IT-CT |
| Nachvollziehbarkeit bei Dateizugriffen, STO-34 | Wie ein Zugriff auf eine Dateifreigabe der handelnden Identität zugeordnet wird, wenn er über eine Anwendung oder über eine Einbindung im Betriebssystem erfolgt | IT-CT |
| Löschschutz am Verschlüsselungsschlüssel, STO-40 | Ob der Löschschutz am Schlüssel dem Löschschutz der Daten entspricht. Die Festlegung ist mit Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.5 Kryptographie und Schlüsselverwaltung gemeinsam zu treffen | IT-CT |
| Höherer Schutzbedarf als T2 und I2 | Welche Ausgestaltung ein Datenbestand über dem angebotenen Schutzprofil erhält, und ob dafür ein eigenes Leistungsprofil entsteht. Die Festlegung erfolgt unter Mitwirkung von SO-SEC | IT-CT |
| Durchsetzungsort je Sollwert, Abschnitt 1.10 | Welche Vorgabe dieses Briefs am Modul, an einer zentralen Leitplanke oder über ein Verfahren durchgesetzt wird. Eine Vorgabe ohne einen dieser drei Orte ist nicht durchsetzbar | IT-CT |
| Technische Befristung der Ausnahmen, STO-83 | Wie eine Ausnahme technisch befristet wird, so dass sie mit Ablauf der Frist von selbst endet und nicht in einer Liste weiterlebt | IT-CT |
| Konten außerhalb der Automatisierung, STO-85 | Welche Konten nicht über den zentralen Bereitstellungsweg entstanden sind, und ob sie überführt oder mit Frist geführt werden | IT-CT |
| Betriebsleistungen innerhalb IT-CT | Welche Leistung dieses Briefs welche Rolle innerhalb IT-CT erbringt, insbesondere die Auslösung einer Wiederherstellung außerhalb der Regelarbeitszeit | IT-CT |
| Weitere Nutzungsprofile | Ob über P1 und P2 hinaus weitere Profile entstehen, insbesondere für die Warteschlangen- und Tabellendienste des Kontos | IT-CT |
| Trennung nach Schutzbedarf, Abschnitt 1.1 | Ab welcher Konstellation ein eigenes Konto verlangt ist, da innerhalb eines Kontos keine erzwungene Trennung wirkt | IT-CT |
| Angaben des Workload-Teams, STO-86 bis STO-88 | Wie die Klassifizierung, die Wiederanlaufzeit und der tolerierbare Datenverlust je Konto erfasst und mit dem Konto verbunden werden, damit sie bei einer Wiederherstellung vorliegen | Workload-Team |

### 5.2 Abgleich mit dem Bestand

Stichtag 07.12.2026. Grundlage sind drei Abfragen über die Konfigurationsdaten der Plattform, nämlich die Eigenschaften je Speicherkonto, die Eigenschaften des Objektdienstes je Konto und die Diagnoseeinstellungen je Konto. Alle drei sind vollständig und erfassen 126 Speicherkonten. Zwei der drei Abfragen holen ihre Angaben beim Dienst selbst und nicht aus dem Ressourcenverzeichnis.

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| STO-01 Entstehung über den zentralen Weg | nicht belegt, zu prüfen. Die Erhebung unterscheidet nicht, welches Konto über den Bereitstellungsweg und welches von Hand entstanden ist | Merkmal der Herkunft je Konto erfassen und auswertbar machen |
| STO-02 Benennung | nicht belegt, zu prüfen. Die Benennungsregel ist nicht festgelegt, deshalb ist der Bestand nicht gegen sie prüfbar | Benennungsregel festlegen und den Bestand danach prüfen |
| STO-03 Kontoart | erfüllt. Alle 126 Konten sind von der freigegebenen Art | Keine Maßnahme |
| STO-04 Standort | 70 Konten liegen im Regelstandort, 31 in Sweden Central und 25 in West Europe. Ob für die 56 Konten außerhalb des Regelstandorts ein zugelassener Datenstandort vorliegt, ist nicht belegt | Je Konto außerhalb des Regelstandorts die Zulässigkeit des Datenstandorts belegen |
| STO-05 Georedundante Ablage | 71 von 126 Konten liegen georedundant. 52 liegen nur lokal redundant, 3 zonenredundant | Für die 52 lokal redundanten Konten je Konto entscheiden, ob STO-06 greift oder die Redundanz umzustellen ist |
| STO-06 Abweichende Redundanz mit Begründung und Frist | nicht belegt, zu prüfen. Zu keinem der 52 lokal redundanten Konten liegt eine erfasste Begründung mit Frist vor | Begründung und Frist je Konto erfassen oder die Redundanz umstellen |
| STO-07 Zonenredundanz | 3 von 126 Konten liegen zonenredundant. Ein Sollwert besteht noch nicht, der Punkt ist in 5.1 geführt | Entscheidung nach 5.1 treffen, danach den Bestand prüfen |
| STO-08 Hierarchischer Namensraum | 16 von 126 Konten tragen einen hierarchischen Namensraum und werden damit außerhalb eines freigegebenen Leistungsprofils betrieben | Entscheidung nach 5.1 treffen und die 16 Konten bis dahin mit Frist führen |
| STO-09 Dimensionierung | nicht belegt, zu prüfen. Der benannte Bedarf je Konto ist nicht erfasst | Bedarf je Konto nach STO-93 erfassen |
| STO-10 Öffentlicher Netzzugang abgeschaltet | 113 von 126 Konten haben den öffentlichen Netzzugang abgeschaltet. Bei 10 Konten ist er eingeschaltet, bei 3 Konten ist die Einstellung nicht gesetzt und verhält sich wie eingeschaltet. 13 Konten sind damit über das öffentliche Netz erreichbar | Die 13 Konten schließen. Bei den 3 nicht gesetzten die Einstellung ausdrücklich setzen, weil das Standardverhalten offen ist |
| STO-11 Standardaktion verweigert | 122 von 126 Konten verweigern als Standardaktion. 4 Konten lassen zu | Die Standardaktion der 4 Konten auf Verweigern setzen |
| STO-12 Privater Endpunkt je genutztem Dienst | 120 von 126 Konten tragen mindestens einen privaten Endpunkt. 6 Konten tragen keinen. Ob je genutztem Dienst ein eigener Endpunkt besteht, ist nicht belegt | Die 6 Konten privat anbinden. Die Vollständigkeit je genutztem Dienst gesondert erheben |
| STO-13 Namensauflösung über den zentralen Pfad | nicht belegt, zu prüfen. Die Zuordnung der privaten Namenszonen ist nicht Gegenstand dieser Erhebung | Gemeinsam mit Familie 05 Networking & Connectivity, Abschnitt 1.8 Private Anbindung der Plattformdienste erheben |
| STO-14 Form des Namensendpunkts | 116 von 126 Konten tragen die Standardform. Bei 10 Konten ist die Einstellung nicht gesetzt | Bei den 10 Konten die Form prüfen und ausdrücklich setzen |
| STO-15 Befristete Ausnahme vom offenen Zugang | nicht belegt, zu prüfen. Zu keinem der 13 offenen Konten liegt eine erfasste befristete Ausnahme vor | Ausnahme je Konto erfassen und befristen oder den Zugang schließen |
| STO-16 Zulässiger Kopierbereich | 58 von 126 Konten begrenzen den Kopierbereich auf die private Anbindung, 10 auf den eigenen Mandanten, bei 58 ist die Einstellung nicht gesetzt | Entscheidung nach 5.1 treffen und die 68 abweichenden Konten danach einstellen |
| STO-17 Anonymer Zugriff abgeschaltet | erfüllt. Bei allen 126 Konten ist der anonyme Zugriff abgeschaltet | Keine Maßnahme |
| STO-18 Unverschlüsselter Transport abgeschaltet | erfüllt. Bei allen 126 Konten ist der unverschlüsselte Zugriff abgeschaltet | Keine Maßnahme |
| STO-19 Mindestversion des Transportprotokolls | erfüllt. Alle 126 Konten lassen keine Fassung unterhalb der freigegebenen zu | Keine Maßnahme |
| STO-20 Mandantenübergreifende Replikation | erfüllt. Bei allen 126 Konten ist sie nicht erlaubt | Keine Maßnahme |
| STO-21 Authentisierung am Objektdienst über das Verzeichnis | nicht belegt, zu prüfen. Die Rollenzuweisungen je Konto sind nicht Gegenstand dieser Erhebung. Der zugelassene Kontoschlüssel bei 58 Konten zeigt aber, dass der Zugriff dort nicht ausschließlich über das Verzeichnis läuft | Rollenzuweisungen je Konto erheben, gemeinsam mit Familie 15 Identity & Access Services, Abschnitt 1.5 Rollenmodell, Fachrollen und Vergabeebenen |
| STO-22 Authentisierung an der Dateifreigabe | nicht belegt, zu prüfen. Der Sollwert ist inhaltlich offen, der Punkt ist in 5.1 geführt | Entscheidung nach 5.1 treffen |
| STO-23 Gemeinsamer Kontoschlüssel abgeschaltet | 68 von 126 Konten haben den gemeinsamen Kontoschlüssel abgeschaltet. Bei 58 Konten ist er zugelassen | Den Kontoschlüssel bei den 58 Konten abschalten. Vorher je Konto prüfen, welche Anwendung ihn heute nutzt |
| STO-24 Keine Herausgabe der Kontoschlüssel | nicht belegt, zu prüfen. Wo ein Kontoschlüssel hinterlegt ist, lässt sich aus der Konfiguration des Kontos nicht ablesen | Hinterlegte Kontoschlüssel gemeinsam mit Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.7 Lebenszyklus von Geheimnissen suchen |
| STO-25 Lokale Benutzer abgeschaltet | 27 von 126 Konten haben lokale Benutzer abgeschaltet. Bei 99 Konten sind sie aktiv | Lokale Benutzer bei den 99 Konten abschalten, nachdem je Konto geprüft ist, ob ein Zugang darauf aufsetzt |
| STO-26 Dateiübertragung über ein eigenes Protokoll | erfüllt. Bei keinem der 126 Konten ist sie aktiv | Zustand erhalten und über eine Leitplanke sichern |
| STO-27 Dateizugriff ohne Identitätsprüfung | erfüllt. Bei keinem der 126 Konten ist er aktiv | Zustand erhalten und über eine Leitplanke sichern |
| STO-28 Technische Identitäten | nicht belegt, zu prüfen. Die von einer Anwendung genutzte Identität ist am Konto nicht erkennbar | Gemeinsam mit Familie 15 Identity & Access Services, Abschnitt 1.5 Rollenmodell, Fachrollen und Vergabeebenen erheben |
| STO-29 Zugriffstoken aus einer Verzeichnisidentität | nicht belegt, zu prüfen. Ein ausgegebenes Token hinterlässt in der Konfiguration keine Spur. Ohne die Protokollierung der Datenzugriffe ist auch seine Nutzung nicht erkennbar | Nach Einrichtung der Protokollierung erneut prüfen |
| STO-30 Geltungsdauer eines Zugriffstokens | nicht belegt, zu prüfen. Gleiche Begründung wie bei STO-29 | Nach Einrichtung der Protokollierung erneut prüfen |
| STO-31 Berechtigungsumfang | nicht belegt, zu prüfen. Die Vergabeebene der Rollenzuweisungen ist nicht Gegenstand dieser Erhebung | Rollenzuweisungen je Konto und Behälter erheben |
| STO-32 Keine dauerhaft wirksamen Rollen | nicht belegt, zu prüfen. Gleiche Begründung wie bei STO-31 | Gemeinsam mit Familie 15 Identity & Access Services, Abschnitt 1.5 Rollenmodell, Fachrollen und Vergabeebenen erheben |
| STO-33 Berechtigung zur Wiederherstellung | nicht belegt, zu prüfen. Der Sollwert ist inhaltlich offen, der Punkt ist in 5.1 geführt | Entscheidung nach 5.1 treffen |
| STO-34 Nachvollziehbarkeit eines Datenzugriffs | nicht erfüllt. Ohne Protokollierung der Datenzugriffe ist kein Zugriff einer Identität zuzuordnen. Der Befund gilt für alle 126 Konten | Mit der Einrichtung der Protokollierung nach 5.1 beheben |
| STO-35 Trennung von Verwaltung und Datenzugriff | nicht belegt, zu prüfen. Die Trennung zeigt sich allein in den Rollenzuweisungen | Gemeinsam mit Familie 15 Identity & Access Services, Abschnitt 1.5 Rollenmodell, Fachrollen und Vergabeebenen erheben |
| STO-36 Verschlüsselung im Ruhezustand | erfüllt. Alle 126 Konten sind im Ruhezustand verschlüsselt | Keine Maßnahme |
| STO-37 Zusätzliche Verschlüsselung der Infrastruktur | 46 von 126 Konten verlangen sie. 80 Konten verlangen sie nicht | Für die 80 Konten entscheiden. Da die Einstellung nachträglich nicht einschaltbar ist, bedeutet die Entscheidung einen Neuaufbau |
| STO-38 Zeitpunkt der Festlegung | erfüllt in der Sache. Die Einstellung ist bei allen 126 Konten bei der Entstehung gesetzt worden, weil sie danach nicht mehr änderbar ist | Die Einstellung in den Bereitstellungsweg aufnehmen, damit neue Konten sie tragen |
| STO-39 Schlüsselhoheit | Bei allen 126 Konten liegt die Verschlüsselung auf einem herstellerverwalteten Schlüssel. Kein Konto nutzt einen von der Bank verwalteten Schlüssel | Entscheidung nach 5.1 treffen. Ohne sie ist nicht zu beurteilen, ob der Zustand abweicht |
| STO-40 Folge der Schlüsselhoheit | gegenstandslos, solange kein Konto einen von der Bank verwalteten Schlüssel nutzt. Der Prüfpunkt bleibt bestehen, weil der Sollwert besteht | Mit der Entscheidung zu STO-39 erneut prüfen |
| STO-41 Verschlüsselung der Übertragung | erfüllt. Da der unverschlüsselte Zugriff bei allen 126 Konten abgeschaltet ist, ist die Übertragung verschlüsselt | Keine Maßnahme |
| STO-42 Einheitlichkeit über die Dienste | nicht belegt, zu prüfen. Die Erhebung erfasst die Eigenschaften des Objektdienstes, nicht die des Dateidienstes | Eigenschaften des Dateidienstes je Konto gesondert erheben |
| STO-43 Nachweis des Verschlüsselungszustands | erfüllt. Der Zustand ist für alle 126 Konten zentral auswertbar, wie diese Erhebung zeigt | Keine Maßnahme |
| STO-44 Nachfrist für gelöschte Objekte | 88 von 126 Konten tragen eine Nachfrist für gelöschte Objekte. 38 Konten tragen keine. In diesen 38 Konten ist ein gelöschtes Objekt sofort und endgültig verloren | Nachfrist bei den 38 Konten einrichten |
| STO-45 Nachfrist für gelöschte Behälter | 95 von 126 Konten tragen eine Nachfrist für gelöschte Behälter. 31 Konten tragen keine | Nachfrist bei den 31 Konten einrichten |
| STO-46 Nachfrist für gelöschte Dateifreigaben | nicht belegt, zu prüfen. Die Eigenschaften des Dateidienstes sind nicht erhoben | Eigenschaften des Dateidienstes je Konto erheben |
| STO-47 Dauer der Nachfristen | Die Dauer ist nicht einheitlich. Bei Objekten tragen 51 Konten 91 Tage, 31 Konten 7 Tage, 3 Konten 30 Tage und 3 Konten 15 Tage. Bei Behältern tragen 50 Konten 90 Tage, 38 Konten 7 Tage, 4 Konten 30 Tage und 3 Konten 15 Tage | Dauer nach 5.1 festlegen und die abweichenden Konten nachziehen. Eine Verkürzung wirkt wie eine Löschung und braucht die Freigabe nach Abschnitt 6 |
| STO-48 Versionierung | 65 von 126 Konten tragen die Versionierung. 61 Konten tragen sie nicht. In diesen 61 Konten ist ein überschriebener Inhalt nicht zurückholbar | Versionierung bei den 61 Konten einrichten und die Wirkung auf die Ablagemenge beachten |
| STO-49 Fortlaufender Änderungsnachweis | 66 von 126 Konten tragen den Änderungsnachweis. 60 Konten tragen ihn nicht | Änderungsnachweis bei den 60 Konten einrichten, soweit die Wiederherstellung auf einen Zeitpunkt verlangt ist |
| STO-50 Wiederherstellung auf einen Zeitpunkt | 55 von 126 Konten tragen sie. 71 Konten tragen sie nicht. Die Zahl liegt unter der der Versionierung, weil der Weg Versionierung und Änderungsnachweis gleichzeitig voraussetzt | Entscheidung nach 5.1 treffen und die betroffenen Konten nachziehen |
| STO-51 Momentaufnahmen der Dateifreigaben | nicht belegt, zu prüfen. Freigaben und Momentaufnahmen des Dateidienstes sind nicht erhoben | Eigenschaften und Momentaufnahmen des Dateidienstes je Konto erheben |
| STO-52 Rhythmus und Aufbewahrung der Momentaufnahmen | nicht belegt, zu prüfen. Der Sollwert ist inhaltlich offen, der Punkt ist in 5.1 geführt | Entscheidung nach 5.1 treffen |
| STO-53 Verhältnis zur Sicherung im Tresor | nicht erfüllt. Nach der Erhebung zur Sicherung sind 10 von 126 Konten in einem Tresor gesichert. 116 Konten sind allein durch die Mittel im Konto geschützt und überdauern den Verlust des Kontos nicht | Sicherungsumfang gemeinsam mit Familie 14 Backup & Recovery Services, Abschnitt 1.5 Umfang der Sicherung festlegen |
| STO-54 Sperre gegen Löschen des Kontos | nicht belegt, zu prüfen. Ressourcensperren je Konto sind nicht Gegenstand dieser Erhebung | Ressourcensperren je Konto erheben |
| STO-55 Nachweis des Löschschutzes | teilweise erfüllt. Die Mittel im Objektdienst sind zentral auswertbar, die des Dateidienstes und die Ressourcensperren nicht | Die beiden fehlenden Gegenstände in die Erhebung aufnehmen |
| STO-56 Wiederherstellungsziel | nicht belegt, zu prüfen. Je Konto ist nicht erfasst, welcher Stand bis zu welchem Zeitpunkt zurückgeholt werden kann | Je Konto aus den gesetzten Mitteln ableiten und erfassen |
| STO-57 Handlungsanweisung | nicht belegt, zu prüfen. Das Vorliegen einer Handlungsanweisung ist aus der Konfiguration nicht ablesbar | Vorhandensein je Wiederherstellungsweg nachweisen |
| STO-58 Aufnahmeweg am Objektdienst | nicht erfüllt. Kein einziges der 126 Konten trägt eine Diagnoseeinstellung am Objektdienst | Aufnahmeweg für alle 126 Konten einrichten |
| STO-59 Aufnahmeweg am Dateidienst | nicht erfüllt. Kein einziges der 126 Konten trägt eine Diagnoseeinstellung am Dateidienst | Aufnahmeweg für alle 126 Konten einrichten |
| STO-60 Protokollierung der Datenzugriffe | nicht erfüllt. Bei keinem der 126 Konten entsteht eine Spur über lesende, schreibende oder löschende Zugriffe auf Daten | Mit STO-58 und STO-59 gemeinsam einrichten. Dies ist der gewichtigste Befund dieses Abgleichs |
| STO-61 Protokollierung der Verwaltungsvorgänge | erfüllt über die zentrale Vorgangsprotokollierung der Plattform, die je Abonnement und nicht je Konto wirkt | Zusammenhang mit Familie 13 Monitoring & Observability, Abschnitt 1 Sollkatalog – Zielkonfiguration abgleichen |
| STO-62 Inhalt eines Protokolleintrags | gegenstandslos, solange keine Protokolle der Datenzugriffe entstehen. Der Prüfpunkt bleibt bestehen | Nach Einrichtung der Protokollierung prüfen |
| STO-63 Ziel der Protokolle | nicht belegt, zu prüfen. Ohne Diagnoseeinstellung ist kein Ziel gesetzt | Mit der Einrichtung des Aufnahmewegs auf die zentrale Ablage setzen |
| STO-64 Lückenlosigkeit ab Entstehung | nicht erfüllt. Da kein Konto protokolliert, ist die Lücke vollständig und ab der Entstehung jedes Kontos vorhanden | Aufnahmeweg in den Bereitstellungsweg aufnehmen, damit neue Konten ihn von Beginn an tragen |
| STO-65 Abschaltbarkeit | nicht belegt, zu prüfen. Ohne eingerichtete Protokollierung ist nicht zu prüfen, ob sie abschaltbar wäre | Nach Einrichtung über eine Leitplanke sichern und erneut prüfen |
| STO-66 Nachweis der Protokollierung | erfüllt in der Auswertbarkeit. Die Abfrage zeigt für alle 126 Konten den Zustand, und sie zeigt ihn als durchgehend nicht gesetzt | Keine Maßnahme an der Auswertbarkeit |
| STO-67 Bereitstellung für die Detektion | nicht erfüllt. Ohne Protokolle der Datenzugriffe steht der Sicherheitsüberwachung zu diesem Dienst keine Quelle bereit | Mit STO-60 gemeinsam beheben und mit Familie 16 Security Services, Abschnitt 1 Sollkatalog – Zielkonfiguration abstimmen |
| STO-68 Ausgewertete Metriken | nicht belegt, zu prüfen. Welche Metriken ausgewertet werden, ist am Konto nicht erkennbar | Bestand der Auswertungen gemeinsam mit Familie 13 Monitoring & Observability, Abschnitt 1 Sollkatalog – Zielkonfiguration erheben |
| STO-69 Auslastung eines Freigabekontingents | nicht belegt, zu prüfen. Die Kontingente des Dateidienstes sind nicht erhoben | Eigenschaften des Dateidienstes je Konto erheben |
| STO-70 Einrichtung der Signale | nicht belegt, zu prüfen. Der Bestand der Signalregeln ist nicht Gegenstand dieser Erhebung. Die datenbezogenen Signale sind nach STO-72 ohnehin nicht einrichtbar | Bestand der Signalregeln erheben und die nicht datenbezogenen Signale einrichten |
| STO-71 Empfängerklasse je Signal | nicht belegt, zu prüfen. Gleiche Begründung wie bei STO-70 | Mit dem Bestand der Signalregeln erheben |
| STO-72 Voraussetzung der datenbezogenen Signale | nicht erfüllt. Da bei keinem Konto die Datenzugriffe protokolliert werden, ist kein datenbezogenes Signal einrichtbar | Mit STO-60 gemeinsam beheben |
| STO-73 Ausgangsstufe | erfüllt. Alle 126 Konten liegen in der Zugriffsstufe für häufigen Zugriff | Keine Maßnahme |
| STO-74 Weitere Zugriffsstufen | Kein Konto nutzt eine andere Stufe. Ein Sollwert besteht noch nicht, der Punkt ist in 5.1 geführt | Entscheidung nach 5.1 treffen |
| STO-75 Automatischer Stufenwechsel | nicht belegt, zu prüfen. Lebenszyklusregeln je Konto sind nicht Gegenstand dieser Erhebung | Lebenszyklusregeln je Konto erheben |
| STO-76 Automatische Löschung | nicht belegt, zu prüfen. Gleiche Begründung wie bei STO-75. Eine Regel, die ohne fachliche Frist löscht, wäre so nicht zu erkennen | Lebenszyklusregeln je Konto erheben und je Regel die Grundlage ihrer Frist belegen |
| STO-77 Grundlage der Frist | nicht belegt, zu prüfen. Gleiche Begründung wie bei STO-76 | Mit den Lebenszyklusregeln erheben |
| STO-78 Löschung und Nachfrist | Bei den 38 Konten ohne Nachfrist für Objekte ist eine gelöschte Fassung sofort entfernt. Bei den übrigen 88 wirkt die Nachfrist, so dass eine Löschpflicht erst mit ihrem Ablauf erfüllt ist | Zusammenspiel von Nachfrist und fachlicher Löschpflicht je Konto klären |
| STO-79 Änderung einer Lebenszyklusregel | nicht belegt, zu prüfen. Der Freigabeweg für eine Änderung ist aus der Konfiguration nicht ablesbar | Freigabeweg nach Abschnitt 6 nachweisen |
| STO-80 Erzwingung der Härtung | nicht erfüllt. Die Streuung der Befunde zeigt, dass die Einstellungen dieses Abschnitts nicht zentral erzwungen sind. Bei durchgesetzter Erzwingung wäre kein Konto mit offenem Netzzugang und kein Konto ohne Nachfrist vorhanden | Leitplanken je Sollwert zuweisen und den Durchsetzungsort nach 5.1 festlegen |
| STO-81 Wirkungsweise der Leitplanke | nicht belegt, zu prüfen. Welche Leitplanke zugewiesen ist und ob sie verhindert oder allein meldet, ist nicht Gegenstand dieser Erhebung | Zugewiesene Leitplanken und ihre Wirkungsweise je Sollwert erheben |
| STO-82 Abweichungsbericht | nicht belegt, zu prüfen. Ein fortlaufender Abgleich je Konto liegt nicht vor. Dieser Abgleich ist eine Momentaufnahme | Fortlaufende Auswertung einrichten, damit der Abgleich nicht je Durchgang neu entsteht |
| STO-83 Befristung einer Ausnahme | nicht erfüllt. Zu keiner der bestehenden Abweichungen liegt eine technisch befristete Ausnahme vor | Technische Befristung nach 5.1 festlegen und die bestehenden Abweichungen darin erfassen |
| STO-84 Prüfung des Bestands | teilweise erfüllt. Die Prüfung findet im Rahmen dieser Durchgänge statt, ein fester Rhythmus ist nicht festgelegt | Rhythmus festlegen und den Bericht an einen Empfänger binden |
| STO-85 Konten außerhalb der Automatisierung | nicht belegt, zu prüfen. Die Herkunft je Konto ist nicht erfasst, so dass die Zahl dieser Konten unbekannt ist | Herkunft je Konto erfassen, siehe STO-01 |

Einordnung der Befunde. Der gewichtigste Befund ist die vollständig fehlende Protokollierung. Kein einziges der 126 Konten trägt eine Diagnoseeinstellung, und zwar an keinem der drei geprüften Orte. Damit fallen sieben Prüfpunkte gleichzeitig aus, nämlich STO-58 bis STO-60, STO-64, STO-67, STO-72 und mittelbar STO-34. Die Folge ist, dass zu keinem Zeitpunkt feststellbar ist, wer welches Objekt gelesen, geschrieben oder gelöscht hat, und dass diese Lücke nachträglich nicht zu füllen ist. Das Schutzziel A2 ist für diesen Dienst damit heute nicht erreicht. Der Befund ist nicht auf einzelne Konten verteilt, sondern betrifft den Bestand als Ganzes, und er ist durch eine Änderung am Bereitstellungsweg zusammen mit einem Nachzug des Bestands behebbar. Er ist gegengeprüft worden, weil ein gleichlautendes Ergebnis in einer früheren Erhebung auf einem Werkzeugfehler beruhte.

Der zweite gewichtige Befund liegt an der Rückfallebene. 116 von 126 Konten sind in keinem Tresor gesichert, und gleichzeitig tragen 38 Konten keine Nachfrist für Objekte, 61 keine Versionierung und 71 keine Wiederherstellung auf einen Zeitpunkt. Für ein Konto, auf das mehrere dieser Befunde gleichzeitig zutreffen, besteht nach dem Verlust eines Objekts kein Weg zurück. Welche Konten das sind, ist aus dieser Erhebung nicht zu bilden, weil sie die Merkmale je Konto zählt und nicht schneidet. Diese Schnittmenge je Konto zu bilden, ist die vordringlichste Auswertung, weil erst sie die Konten benennt, die ohne jede Rückfallebene betrieben werden.

Der dritte Befund betrifft die Zugangswege. 58 Konten lassen den gemeinsamen Kontoschlüssel zu, 99 tragen aktive lokale Benutzer und 13 sind über das öffentliche Netz erreichbar. Jeder dieser drei Wege führt an der Verzeichnisidentität vorbei. Ob sie bei denselben Konten zusammentreffen, ist aus der Erhebung ebenfalls nicht zu bilden. Ein Konto, auf das alle drei zutreffen, wäre aus dem Internet mit einem nicht personenbezogenen Zugang erreichbar und würde dabei keine Spur hinterlassen.

## 6. Verfahrensbezogene Vorgaben

| Thema | Vorgabe |
| --- | --- |
| Schutzbedarfsfeststellung | Für jeden Datenbestand in einem Speicherkonto liegt eine Schutzbedarfsfeststellung vor. Sie entsteht vor der Ablage der Daten und nicht danach. Ein Konto trägt den höchsten Schutzbedarf der in ihm liegenden Bestände |
| Störungsbearbeitung | Eine Störung dieses Dienstes wird nach dem Verfahren der Bank aufgenommen, eingeordnet und bearbeitet. Die Einordnung richtet sich nach der Empfängerklasse des auslösenden Signals. Ein Verlust von Daten wird nicht als Störung, sondern als Notfall behandelt, sobald ein Wiederanlaufziel betroffen ist |
| Änderungen | Eine Änderung an den Einstellungen des Abschnitts 1 läuft über das Änderungsverfahren. Das gilt ausdrücklich für die Verkürzung einer Nachfrist, für das Abschalten der Versionierung und für die Änderung einer Lebenszyklusregel, weil alle drei rückwirkend auf den Bestand wirken und nicht rückholbar sind |
| Freigabe | Die Freigabe einer Abweichung von diesem Sollkatalog erfolgt begründet und befristet. Sie wird technisch hinterlegt, so dass sie mit Ablauf der Frist endet. Eine Freigabe ohne technische Befristung gilt nicht als erteilt |
| Aufbewahrung und Löschung | Die Aufbewahrungsfrist je Datenbestand folgt der fachlichen oder rechtlichen Vorgabe. Eine Löschung ist erst mit Ablauf der Nachfrist vollzogen, weil die Daten bis dahin wiederherstellbar bleiben. Dieser Zusammenhang ist bei der Erfüllung einer Löschpflicht zu beachten |
| Umgang mit personenbezogenen Daten | Werden personenbezogene Daten abgelegt, ist die Verarbeitung in das Verzeichnis der Verarbeitungstätigkeiten aufgenommen. Der Ablageort entscheidet über den Ort der Verarbeitung, deshalb ist der Standort nach STO-04 zu belegen. Nachfristen und Fassungen halten personenbezogene Daten über die Löschung hinaus vor und sind in der Löschfrist zu berücksichtigen |
| Notfall und Wiederanlauf | Für jeden Wiederherstellungsweg des Abschnitts 1.6 besteht eine Handlungsanweisung. Die Wiederherstellung wird geübt, und das Ergebnis der Übung wird festgehalten. Eine nicht geübte Wiederherstellung gilt im Notfall nicht als verfügbar |
| Drittbezug | Der Dienst wird von einem Dritten erbracht. Die Aufnahme in das Auslagerungsregister, die Bewertung der Wesentlichkeit und die Überwachung des Dienstleisters laufen nach dem Verfahren der Bank |
| Nachweisführung | Die Nachweise zu diesem Brief entstehen aus der zentralen Auswertung der Konfiguration und nicht aus einer Abfrage je Konto. Ein Nachweis, der allein je Konto von Hand erhoben werden kann, gilt als nicht belastbar |

## Anhang: Technische Umsetzungsorte

Repository-Stand: 11.11.2026.

| Repository | Aufgabe im Zielmodell |
| --- | --- |
| `terraform-azurerm-storage` | Trägt den Bausteinort für die Einstellungen der Abschnitte 1.2 bis 1.6 und 1.9. Es erzeugt das Konto mit seiner Ressourcengruppe, den privaten Endpunkt für den Objektdienst, die Behälter und Dateifreigaben, die Eigenschaften des Objekt- und des Dateidienstes, die Lebenszyklusregeln und die Rollenzuweisungen. Es kennt auch eine Diagnoseeinstellung, die an den Aufrufstellen jedoch nicht gesetzt ist |
| `lz-workloads`, Aufruf in `modules/workload-stage` | Durchsetzungsort für STO-01. Hier entsteht das Konto je Workload und Umgebungsstufe über den zentralen Bereitstellungsweg |
| `wl-shared-services`, Aufruf in `deployments/storageaccounts` | Durchsetzungsort für die gemeinsam genutzten Konten der Plattform |
| `lz-tf-backends` | Durchsetzungsort für die Konten der Terraform-Ablage. Sie sind ein Sonderfall, weil sie den Zustand der Plattform selbst halten und deshalb nicht über den Weg eines Workloads entstehen |
| `terraform-azurerm-backup` | Ruft das Speichermodul als Baustein innerhalb eines Bausteins auf. Hier liegt die Verbindung zur Sicherung nach Familie 14 Backup & Recovery Services, Abschnitt 1.5 Umfang der Sicherung |
| `lz-caf-core` | Durchsetzungsort der zentralen Leitplanken. Hier entstehen die Definitionen, die Initiativen, die Zuweisungen an die Verwaltungsgruppen und die Ausnahmen auf allen vier Ebenen. Dies ist der Ort für STO-80 bis STO-83 |
| `wl-kubernetes-itct`, `wl-github-admin`, `wl-demo`, `wl-itct` | Weitere Aufrufstellen des Speichermoduls. Sie stehen auf älteren Fassungen des Bausteins, so dass eine Härtung am Baustein dort nicht von selbst wirkt |

Eine Vorgabe ohne Durchsetzungsort ist nicht durchsetzbar. Die drei zulässigen Orte sind der Baustein des Bereitstellungswegs, die zentrale Zuweisung einer Leitplanke und ein Verfahren mit benanntem Zuständigen. Drei Feststellungen ergeben sich daraus für diesen Brief.

Für die Protokollierung nach STO-58 bis STO-60 besteht ein Bausteinort, aber kein wirksamer Durchsetzungsort. Der Baustein kennt die Diagnoseeinstellung, keine der acht Aufrufstellen setzt sie, und eine zentrale Leitplanke, die sie nachträgt, ist nicht belegt. Das erklärt den Befund, dass keines der 126 Konten protokolliert.

Für die Einstellungen der Abschnitte 1.3 bis 1.6 besteht ein Bausteinort, und vier der acht Aufrufstellen stehen auf einer älteren Fassung des Bausteins. Eine Härtung am Baustein erreicht diese vier erst mit dem Nachzug ihrer Fassung. Der Zustand des Bestands ist deshalb nicht aus dem Baustein abzulesen, sondern allein aus der Erhebung.

Für die Angaben des Workload-Teams nach STO-86 bis STO-97 besteht kein technischer Ort. Sie werden über ein Verfahren eingefordert, und dieses Verfahren ist in Abschnitt 5.1 als offener Punkt geführt. Bis dahin liegen die Angaben bei einer Wiederherstellung nicht vor.

## Nach dem Einfügen in Confluence zu setzende Makros

| Makro | Ort |
| --- | --- |
| Inhaltsverzeichnis | Unmittelbar unter der Fassungszeile, vor den Kopfdaten |

