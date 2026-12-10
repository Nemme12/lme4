# 14 Backup & Recovery Services – Servicebrief

*DZ HYP | Servicebeschreibung und technischer Sollkatalog*

Fassung 1.0 – Entwurf | 09.12.2026

| Merkmal | Beschreibung |
| --- | --- |
| Servicefamilie | 14 Backup & Recovery Services |
| Leistungsprofile | P1 Sicherung virtueller Maschinen einschließlich ihrer verwalteten Datenträger. P2 Sicherung von Speicherdiensten, also von Blobs, Dateifreigaben und Data Lake Storage. Die Sicherung von Datenbankdiensten innerhalb einer virtuellen Maschine, die Sicherung des Zustands eines Kubernetes-Clusters und die Sicherung einer Skalierungsgruppe als Ganzes sind nicht freigegeben |
| Service Owner und Ansprechpartner | IT-CT |
| Bereitstellung | Zentral über den Bereitstellungsweg der Plattform. Tresore, Sicherungsrichtlinien und ihre Härtung stellt IT-CT bereit. Die Zuordnung einer einzelnen Ressource zu einer Sicherung entsteht im Onboarding des IT-Service |
| Standort | Germany West Central ist der Regelstandort. Sweden Central ist für Workloads mit dort zulässigem Datenstandort zugelassen. Die georedundante Ablage hält eine zweite Kopie innerhalb derselben Regionspaarung |
| Angestrebtes Schutzprofil | T2 · I3 · A2 · V3 · D1 |
| Dokumentstatus | Entwurf |
| Produktstatus | Freigegeben für P1 und P2. Die Sicherung von Datenbankdiensten in virtuellen Maschinen, die Sicherung eines Clusterzustands und die regionsübergreifende Wiederherstellung sind nicht freigegeben |
| Reifegrad des Angebots | Teilweise angeboten. Die Sicherung virtueller Maschinen ist breit genutzt. Die Sicherung von Speicherdiensten deckt heute nur einen kleinen Teil des Bestands. Die Unveränderlichkeit der Sicherungen, die zweite Freigabestelle für Eingriffe am Tresor und die Alarmierung auf fehlgeschlagene Sicherungen sind noch nicht erreicht, siehe Abschnitt 5 |

Kurzbeschreibung für den Servicekatalog: Backup & Recovery Services stellt die Sicherung und die Wiederherstellung von Daten der Azure-Plattform als zentralen Service bereit. Die Sicherungen liegen in Tresoren, die IT-CT betreibt, härtet und von der gesicherten Ressource trennt. Eine Sicherung schützt gegen den Verlust und gegen die unbemerkte Veränderung von Daten und damit gegen Fehlbedienung, Schadsoftware und den Verlust der Ressource selbst. Die Mittel innerhalb einer Ressource und die versionierte Konfiguration des Bereitstellungswegs leisten das nicht und ersetzen eine Sicherung nicht. Für alle übrigen Steckbriefe ist diese Familie die führende Quelle für Sicherungsverfahren, Aufbewahrung, Tresorhärtung und Wiederherstellungsorganisation.

Geltungsbereich: Der Brief gilt für die Sicherung und die Wiederherstellung der Daten, die auf der Azure-Plattform entstehen oder dort verarbeitet werden, also für die Tresore, die Sicherungsrichtlinien, den Umfang der Sicherung, die Aufbewahrung und den Weg einer Wiederherstellung. Er gilt nicht für die Sicherungsmittel innerhalb eines einzelnen Dienstes, nicht für die dienstinterne Sicherung eines Datenbankdienstes, nicht für die Fristen und Tabellenpläne der Protokollablage, nicht für die Identitäten und Rollen, mit denen am Tresor gehandelt wird, nicht für die Haltung des Verschlüsselungsschlüssels und nicht für die Detektionsinhalte und die Vorfallsbearbeitung. Die Familie stellt die Wiederherstellbarkeit von Daten bereit. Sie ersetzt keine Verfügbarkeitsarchitektur, weil eine Sicherung erst nach einem Schaden wirkt und eine Wiederherstellung Zeit braucht. Sie ersetzt keine Archivierung, weil eine Sicherung die Daten zur Wiederherstellung und nicht zur geordneten langfristigen Haltung vorhält. Eine Redundanz der Ablage schützt nicht gegen Fehlbedienung und nicht gegen Schadsoftware, weil der fehlerhafte Stand mitgeführt wird. Eine eingerichtete Sicherung ohne geprüfte Wiederherstellung ist kein Nachweis der Wiederherstellbarkeit.

Lesehilfe. Die Spalte Zuständigkeit benennt die Stelle, die die Einstellung setzt oder den Dienstbestandteil bereitstellt. Die Spalte Trägt beschreibt einen Beitrag zu T Vertraulichkeit, I Integrität, A Authentizität, V Verfügbarkeit und D Datenschutz. Ein Eintrag D1 bedeutet keine automatische Freigabe personenbezogener Daten. Die Spalte Kennung trägt die stabile Nummer einer Vorgabe, auf die andere Dokumente verweisen. Eine Kennung wird nie neu vergeben. Der Hinweis festzulegen kennzeichnet eine inhaltlich offene Vorgabe, deren Entscheidung in Abschnitt 5 steht. Ein Sollwert ohne diesen Hinweis gilt als entschieden. Die Verfügbarkeit einer Azure Policy ist nicht mit ihrer wirksamen Durchsetzung gleichzusetzen. Ein Sollwert beschreibt den Zielzustand und nicht den heutigen Bestand, der Abgleich dazu steht in Abschnitt 5.

## Verhältnis zu den übrigen Steckbriefen

Dieser Brief legt fest, wie Daten gesichert und wiederhergestellt werden. Der Steckbrief eines einzelnen Dienstes legt fest, was dieser Dienst dazu beiträgt, und wiederholt die Sollwerte dieses Briefs nicht.

| Thema | Festgelegt in diesem Brief | Festgelegt im anderen Steckbrief |
| --- | --- | --- |
| Private Anbindung der Tresore | Dass ein Tresor ohne öffentlichen Netzzugang betrieben wird und welche Teilressource privat anzubinden ist | Aufbau des privaten Endpunkts, Zielsubnetz, Namensauflösung und Filterung in Familie 05 Networking & Connectivity, Abschnitt 1.8 Private Anbindung der Plattformdienste |
| Schlüssel der Sicherungsverschlüsselung | Dass die Sicherungsdaten mit einem von der Bank verwalteten Schlüssel verschlüsselt sind und dass der Verlust dieses Schlüssels die Wiederherstellbarkeit beendet | Haltung, Rotation und Lebenszyklus des Schlüssels in Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.5 Kryptographie und Schlüsselverwaltung |
| Rollen und Berechtigungen am Tresor | Welche Tätigkeiten am Tresor getrennt sein müssen und dass die Wiederherstellung eine eigene Berechtigung voraussetzt | Entstehung der Identitäten, Vergabeebene, Befristung und Rezertifizierung der Rollen in Familie 15 Identity & Access Services, Abschnitt 1.5 Rollenmodell, Fachrollen und Vergabeebenen |
| Protokollierung und Aufbewahrung | Welche Vorgänge der Tresorebene protokolliert werden und welche Lagen ein Signal auslösen | Aufnahmepfad, Arbeitsbereichsmodell, Aufbewahrungsfrist und Alarmierungsmechanik in Familie 13 Monitoring & Observability, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Empfängerklasse und Reaktionsweg | Welcher Empfängerklasse ein Signal dieser Familie zugeordnet ist | Die vier Empfängerklassen, ihre Bedeutung und der Zustellweg in Familie 13 Monitoring & Observability, Abschnitt 1.8 Visualisierung, Alarmierung und Betriebsübergabe |
| Detektion und Vorfälle | Dass ein Eingriff in die Sicherung ein sicherheitsrelevanter Vorgang ist und für die Detektion bereitgestellt wird | Detektionsinhalte, Auswahl der Detektionsquellen und Vorfallsbearbeitung in Familie 16 Security Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Anwendungskonsistenz innerhalb des Betriebssystems | Dass eine Sicherung einen anwendungskonsistenten Stand erreichen muss, wo die Anwendung ihn für den Wiederanlauf braucht | Vorbereitung im Betriebssystem, Zusammenspiel mit dem Sicherungsvorgang und Härtung der Maschine in Familie 06 Compute Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Schutzmittel innerhalb eines Speicherkontos | Dass diese Mittel eine Sicherung im Tresor ergänzen und nicht ersetzen | Löschschutz, Versionierung und Wiederherstellung auf einen Zeitpunkt im Konto selbst in Familie 01 Storage Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Dienstinterne Sicherung eines Datenbankdienstes | Dass eine dienstinterne Sicherung eine eigene Aufbewahrung und einen eigenen Wiederherstellungsweg trägt und als solche einzuordnen ist | Umfang, Aufbewahrung und Wiederherstellungsweg der dienstinternen Sicherung in Familie 02 Database Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Zustand eines Kubernetes-Clusters | Dass der Clusterzustand nicht Gegenstand dieser Familie ist und dass die vom Cluster genutzten Datenträger und Speicherkonten es sind | Sicherung des Clusterzustands und der dauerhaften Datenträger des Clusters in Familie 07 Kubernetes Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Wiederherstellbarkeit der Konfiguration | Dass die versionierte Konfiguration des Bereitstellungswegs keine Datensicherung ist, weil sie veränderte oder gelöschte Daten nicht zurückholt | Entstehung und Versionierung der Konfiguration in Familie 05 Networking & Connectivity, Abschnitt 1 Sollkatalog – Zielkonfiguration und in Familie 15 Identity & Access Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |

## 1. Sollkatalog – Zielkonfiguration

### 1.1 Schutzprofil und Geltungsbereich

| Zielklasse | Bedeutung für den Service | Wesentliche Beiträge des Sollkatalogs |
| --- | --- | --- |
| T2 – Vertraulichkeit hoch | Eine Sicherung ist eine vollständige Kopie der Fachdaten und trägt denselben Schutzbedarf wie das Original. Wer eine Wiederherstellung an einen frei gewählten Ort auslösen kann, kann die Daten aus ihrer Umgebung herauslösen, ohne die Zugriffskontrollen am Original zu berühren | BAK-18 für den abgeschalteten öffentlichen Zugang, BAK-23 für die Trennung der Berechtigungen, BAK-51 für den Ablageort, BAK-55 für das zulässige Ziel einer Wiederherstellung |
| I3 – Integrität sehr hoch | Die Sicherung ist das letzte Mittel gegen eine unbemerkte Veränderung der Fachdaten. Ist sie selbst veränderbar, löschbar oder in ihrer Aufbewahrung verkürzbar, verliert jede andere Integritätskontrolle ihre Rückfallebene. Eine Verkürzung der Aufbewahrung wirkt wie eine Löschung, ohne eine Störung zu erzeugen | BAK-09 für die Nachfrist, BAK-11 für die Unveränderlichkeit, BAK-13 für die zweite Freigabestelle, BAK-45 für die Rückwirkungsfreiheit einer Richtlinienänderung |
| A2 – Authentizität hoch | Jede Wiederherstellung schreibt einen fremden Datenstand in eine produktive Umgebung. Nachweisbar sein muss, wer sie veranlasst, wer sie freigegeben und aus welchem Stand sie geschrieben hat. Die Sicherung selbst weist dagegen nicht nach, wer die enthaltenen Daten erzeugt hat | BAK-54 für die Freigabe durch den Eigner, BAK-57 für die Protokollierung einer Wiederherstellung, BAK-73 für die Protokollierung der Steuerungsebene |
| V3 – Verfügbarkeit sehr hoch | Die Wiederherstellbarkeit ist die Rückfallebene jeder notfallrelevanten IT-Anwendung. Fällt sie aus, ist der Datenverlust endgültig, und keine andere Kontrolle der Plattform wirkt noch. Die Sicherung ist dabei kein Mittel gegen eine Störung im Betrieb, weil sie erst nach einem Schaden und nicht ohne Zeitbedarf wirkt | BAK-05 für die georedundante Ablage, BAK-27 für die Sicherungspflicht, BAK-58 für den Wiederherstellungstest, BAK-61 für die Zugriffszeit |
| D1 – Datenschutzklasse | Eine Sicherung hält personenbezogene Daten über das Löschen am Original hinaus vor. Eine Löschpflicht endet damit nicht am Original, und eine zu lange Aufbewahrung der Sicherung hält Daten vor, die nicht mehr vorgehalten werden dürfen. Umgekehrt hebt eine Löschpflicht die Unveränderlichkeit einer bereits abgelegten Sicherung nicht auf | BAK-44 für die Löschfrist, BAK-11 für die Unveränderlichkeit als Gegenlage, Abschnitt 6 für den Umgang mit personenbezogenen Daten |

Schutzbedarfsvererbung: Ein Tresor trägt den höchsten Schutzbedarf aller Datenbestände, deren Sicherungen in ihm liegen. Werden Sicherungen unterschiedlicher Klassifizierung in einem Tresor geführt, ist nach der kumulierten Wirkung zu klassifizieren und die Trennung nach Abschnitt 1.2 herzustellen. Der Schutzbedarf einer Sicherung ist nie niedriger als der des gesicherten Datenbestands, weil sie dessen vollständige Kopie ist. Für die Verfügbarkeit gilt das nicht in gleicher Richtung, weil die Sicherung nicht im Pfad des laufenden Betriebs liegt, sondern im Pfad des Wiederanlaufs.

### 1.2 Tresore, Trennung und Ablage

Ein Tresor ist die Verwaltungseinheit, in der Sicherungen, Richtlinien und Aufträge einer Umgebung zusammenlaufen. Er ist der Ort, an dem die Trennung von der gesicherten Ressource entsteht und an dem die Härtung wirkt.

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| BAK-01 | Entstehung eines Tresors | Jeder Tresor entsteht über den zentralen Bereitstellungsweg der Plattform. | IT-CT | I3 · V3 |
| BAK-02 | Benennung | Der Name eines Tresors nennt seinen Zweck, seine Umgebungsstufe und seine Region und lässt ihn ohne weitere Nachfrage einordnen. | IT-CT | I2 |
| BAK-03 | Trennung nach Umgebungsstufe | Ein Tresor nimmt Sicherungen genau einer Umgebungsstufe auf. | IT-CT | T2 · I3 |
| BAK-04 | Regionsbindung | Ein Tresor liegt in derselben Region wie die Ressourcen, deren Sicherungen er aufnimmt. | IT-CT | V3 · D1 |
| BAK-05 | Redundanz der Ablage | Die Sicherungsdaten liegen georedundant, so dass sie den Verlust einer Region überdauern. | IT-CT | V3 |
| BAK-06 | Abweichende Redundanz | Eine nur lokal redundante Ablage ist allein für eine Umgebungsstufe ohne notfallrelevante Daten zulässig und wird mit Begründung und Frist geführt. | IT-CT | V3 |
| BAK-07 | Zuordnung zum Abonnement | Ob ein Tresor in einem eigenen Abonnement getrennt von der gesicherten Ressource liegt, ist festzulegen. | IT-CT | T2 · I3 |
| BAK-08 | Tresore außerhalb der Automatisierung | Ein Tresor, der nicht über den zentralen Bereitstellungsweg entstanden ist, wird in die zentrale Verwaltung übernommen oder abgebaut. | IT-CT | I3 · V2 |

Abgrenzung: Dieser Abschnitt legt den Zuschnitt und die Ablage der Tresore fest. Die Netzanbindung eines Tresors steht in Abschnitt 1.4, seine Härtung in Abschnitt 1.3 und die Verschlüsselung der abgelegten Daten in Abschnitt 1.7.

### 1.3 Härtung der Tresore

Die Härtung schützt die Sicherung gegen einen Angriff, der nicht die Daten, sondern ihre Rückfallebene angreift. Ein Angreifer mit Verwaltungsrechten löscht nicht die Sicherung, sondern verkürzt ihre Aufbewahrung, hält sie an oder schaltet den Löschschutz ab. Alle drei Eingriffe erzeugen keine Störung und fallen ohne Signal nicht auf.

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| BAK-09 | Nachfrist für gelöschte Sicherungen | Eine gelöschte Sicherung bleibt für eine Nachfrist wiederherstellbar, bevor sie endgültig entfernt wird. | IT-CT | I3 · V3 |
| BAK-10 | Festigkeit der Nachfrist | Die Nachfrist ist so eingerichtet, dass sie durch eine Änderung am Tresor nicht verkürzt und nicht abgeschaltet werden kann. | IT-CT | I3 |
| BAK-11 | Unveränderlichkeit der abgelegten Sicherungen | Eine abgelegte Sicherung ist bis zum Ablauf ihrer Aufbewahrungsfrist weder löschbar noch in ihrer Frist verkürzbar. | IT-CT | I3 · V3 |
| BAK-12 | Verbindlichkeit der Unveränderlichkeit | Trägt ein Tresor Sicherungen notfallrelevanter Daten, ist die Unveränderlichkeit unwiderruflich gesetzt. | IT-CT | I3 |
| BAK-13 | Zweite Freigabestelle für Eingriffe | Die Verkürzung einer Aufbewahrung, das Anhalten einer Sicherung, das Löschen eines geschützten Objekts und das Abschalten des Löschschutzes setzen die Freigabe einer zweiten, davon unabhängigen Stelle voraus. | IT-CT | I3 · V3 |
| BAK-14 | Ablage der zweiten Freigabestelle | Die Einrichtung, über die die zweite Freigabe läuft, liegt in einem anderen Abonnement als der Tresor, damit ein Verwaltungsrecht am Tresor sie nicht mit umfasst. | IT-CT | T2 · I3 |
| BAK-15 | Löschschutz für den Tresor | Ein Tresor mit geschützten Objekten ist gegen Löschen gesperrt. | IT-CT | V3 · I3 |
| BAK-16 | Trennung der Verwaltungsrechte | Wer eine Ressource verwaltet, verwaltet nicht gleichzeitig den Tresor, der ihre Sicherungen aufnimmt. | IT-CT | T2 · I3 |
| BAK-17 | Auswertbarkeit des Härtungszustands | Der Härtungszustand jedes Tresors ist zentral und fortlaufend auswertbar. | IT-CT | I2 |

Abgrenzung: Die Härtung nach diesem Abschnitt wirkt gegen einen Eingriff an der Sicherung selbst. Sie ersetzt nicht die Zugriffskontrolle am Tresor nach Abschnitt 1.4 und nicht die Alarmierung nach Abschnitt 1.9. Die Identität, mit der ein Eingriff vorgenommen wird, und ihre Befristung verantwortet Familie 15 Identity & Access Services, Abschnitt 1.5 Rollenmodell, Fachrollen und Vergabeebenen.

### 1.4 Netzanbindung und Zugriff auf die Tresore

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| BAK-18 | Öffentlicher Netzzugang | Ein Tresor ist über das öffentliche Netz nicht erreichbar. | IT-CT | T2 · A2 |
| BAK-19 | Private Anbindung | Der Zugriff auf einen Tresor läuft über einen privaten Endpunkt im dafür vorgesehenen Subnetz. | IT-CT | T2 |
| BAK-20 | Namensauflösung | Der private Name eines Tresors wird allein über den zentralen privaten Auflösungspfad aufgelöst. | IT-CT | I3 · A2 |
| BAK-21 | Ausnahme vom privaten Zugang | Eine Ausnahme vom abgeschalteten öffentlichen Zugang ist begründet, befristet und technisch hinterlegt. | IT-CT | T2 |
| BAK-22 | Anmeldung am Tresor | Der Zugriff auf einen Tresor erfolgt über eine Identität des Verzeichnisses. Ein geteiltes Geheimnis und ein Zugriffsschlüssel sind kein Zugangsweg. | IT-CT | A2 · T2 |
| BAK-23 | Trennung der Berechtigungen | Die Berechtigung zur Verwaltung eines Tresors, die Berechtigung zur Änderung einer Sicherungsrichtlinie und die Berechtigung zur Auslösung einer Wiederherstellung sind drei getrennte Berechtigungen. | IT-CT | T2 · I3 |
| BAK-24 | Befristung der Berechtigungen | Eine Berechtigung am Tresor wird befristet zugewiesen, soweit sie nicht für den automatisierten Betrieb dauerhaft gebraucht wird. Die dauerhaft wirksamen Zuweisungen sind namentlich geführt. | IT-CT | T2 · A2 |
| BAK-25 | Zugriff des Sicherungsvorgangs auf die Ressource | Der Sicherungsvorgang greift mit einer verwalteten Identität auf die zu sichernde Ressource zu, deren Rechte auf den Sicherungszweck begrenzt sind. | IT-CT | A2 · T2 |

Abgrenzung: Der Aufbau des privaten Endpunkts, das Zielsubnetz, die Filterung und die Führung der privaten Namenszonen stehen in Familie 05 Networking & Connectivity, Abschnitt 1.8 Private Anbindung der Plattformdienste. Die Entstehung der Identitäten, die Vergabeebene und die Rezertifizierung der Rollen stehen in Familie 15 Identity & Access Services, Abschnitt 1.5 Rollenmodell, Fachrollen und Vergabeebenen. Ein privater Endpunkt bindet den Tresor an ein Netz und beschränkt nicht, wer auf ihn zugreifen darf.

### 1.5 Umfang der Sicherung

Dieser Abschnitt legt fest, was gesichert wird und was nicht. Eine Sicherungslücke fällt nicht im Betrieb auf, sondern erst im Schadensfall. Sie ist deshalb nicht als Störung erkennbar, sondern allein über eine Gegenrechnung von Bestand und Sicherungsabdeckung.

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| BAK-26 | Verhältnis zur versionierten Konfiguration | Die versionierte Konfiguration des Bereitstellungswegs ist keine Datensicherung. Sie baut eine Ressource neu auf und holt veränderte oder gelöschte Daten nicht zurück. | IT-CT | V3 · I3 |
| BAK-27 | Sicherungspflicht | Eine Ressource, die Daten einer notfallrelevanten IT-Anwendung trägt, wird in einem Tresor gesichert. | IT-CT | V3 |
| BAK-28 | Schutzmittel innerhalb der Ressource | Löschschutz, Versionierung und Wiederherstellung auf einen Zeitpunkt innerhalb einer Ressource ergänzen die Sicherung im Tresor und ersetzen sie nicht, weil sie den Verlust der Ressource selbst nicht überdauern. | IT-CT | V3 |
| BAK-29 | Sicherung virtueller Maschinen | Eine virtuelle Maschine wird einschließlich ihrer verwalteten Datenträger als Einheit gesichert. | IT-CT | V3 · I3 |
| BAK-30 | Sicherung von Speicherdiensten | Ein Speicherkonto mit fachlichen Daten wird auf der Ebene der genutzten Dienste gesichert, weil eine Sicherung des Kontos als Ganzes nicht angeboten wird. | IT-CT | V3 |
| BAK-31 | Bewusst nicht gesicherte Ressourcen | Eine Ressource, die allein aus der Konfiguration neu entsteht und keine eigenen Daten hält, wird nicht gesichert. Diese Einordnung ist je Ressourcenklasse dokumentiert und nachvollziehbar. | IT-CT | V2 |
| BAK-32 | Ressourcen unter fremder Verwaltung | Führt ein übergeordneter Dienst den Lebenszyklus einer Ressource, wird die Sicherung über diesen Dienst erbracht, und die dafür verantwortliche Stelle ist benannt. | Workload-Team | V3 |
| BAK-33 | Abdeckungsgrad | Der Anteil der gesicherten Ressourcen je Ressourcenklasse ist zentral und fortlaufend auswertbar. | IT-CT | V3 · I2 |
| BAK-34 | Mindestumfang je Verfügbarkeitsklasse | Welcher Sicherungsumfang je Verfügbarkeitsklasse mindestens gilt, ist festzulegen. | IT-CT | V3 |
| BAK-35 | Skalierungsgruppen | Eine Skalierungsgruppe wird nicht als Ganzes gesichert. Fachliche Daten liegen außerhalb der Gruppe, und die Gruppe selbst entsteht aus der Konfiguration neu. | IT-CT | V2 |

Abgrenzung: Die Mittel innerhalb eines Speicherkontos verantwortet Familie 01 Storage Services, Abschnitt 1 Sollkatalog – Zielkonfiguration. Die dienstinterne Sicherung eines Datenbankdienstes verantwortet Familie 02 Database Services, Abschnitt 1 Sollkatalog – Zielkonfiguration. Der Zustand eines Kubernetes-Clusters und seine dauerhaften Datenträger stehen in Familie 07 Kubernetes Services, Abschnitt 1 Sollkatalog – Zielkonfiguration. Die Einordnung, welche Ressource fachliche Daten trägt, bringt das Workload-Team nach Abschnitt 3.3 bei.

### 1.6 Sicherungsrichtlinien und Aufbewahrung

Eine Sicherungsrichtlinie legt fest, wie oft gesichert wird, wie viele Stände vorgehalten werden und wie lange sie liegen. Sie ist damit die Stelle, an der die Anforderung des IT-Service in eine technische Einstellung übergeht.

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| BAK-36 | Risikoorientierte Festlegung | Umfang, Häufigkeit, Zahl der Generationen, Ablageort, Aufbewahrungsdauer und Zugriffsberechtigung einer Sicherung werden risikoorientiert festgelegt und nicht einheitlich über alle Datenbestände gesetzt. | IT-CT | V3 · T2 |
| BAK-37 | Herleitung aus der Anforderung | Die Sicherungsstrecke einer Ressource trägt die maximal tolerierbare Ausfallzeit, die geforderte Wiederanlaufzeit und den maximal tolerierbaren Datenverlust des IT-Service, dem die Ressource dient. | IT-CT | V3 |
| BAK-38 | Richtlinie je Ressource | Jede gesicherte Ressource ist genau einer Sicherungsrichtlinie zugeordnet. | IT-CT | I2 · V3 |
| BAK-39 | Herkunft der Richtlinien | Eine Sicherungsrichtlinie entsteht über den zentralen Bereitstellungsweg. Eine mit dem Dienst mitgelieferte Richtlinie wird nicht verwendet, weil sie außerhalb der zentralen Verwaltung liegt und ihre Werte nicht aus der Anforderung hergeleitet sind. | IT-CT | I3 · V3 |
| BAK-40 | Einheitliche Mindestaufbewahrung | Die Mindestaufbewahrungsdauer je Umgebungsstufe ist einheitlich und ist festzulegen. | IT-CT | V3 · I3 |
| BAK-41 | Häufigkeit | Der Abstand zwischen zwei Sicherungen einer Ressource überschreitet den maximal tolerierbaren Datenverlust ihres IT-Service nicht. | IT-CT | V3 |
| BAK-42 | Generationen | Die Zahl der vorgehaltenen Stände reicht aus, um auf einen Stand vor einer erst später bemerkten Veränderung zurückzugehen. | IT-CT | I3 · V3 |
| BAK-43 | Langfristige Aufbewahrung | Ob und für welche Datenbestände eine über die tägliche Aufbewahrung hinausgehende wöchentliche, monatliche oder jährliche Aufbewahrung gilt, ist festzulegen. | IT-CT | V3 · D1 |
| BAK-44 | Aufbewahrung und Löschpflicht | Die Aufbewahrungsdauer einer Sicherung überschreitet die Löschfrist der enthaltenen personenbezogenen Daten nicht. | IT-CT | D1 · T2 |
| BAK-45 | Rückwirkung einer Richtlinienänderung | Eine Verkürzung der Aufbewahrung wirkt nicht auf bereits abgelegte Sicherungen. | IT-CT | I3 |
| BAK-46 | Auswertbarkeit der Aufbewahrung | Die wirksame Aufbewahrungsdauer je gesicherter Ressource ist zentral auswertbar. | IT-CT | I2 · V3 |

Abgrenzung: Die geforderte Wiederanlaufzeit und der maximal tolerierbare Datenverlust werden je IT-Service aus der Betroffenheitsanalyse abgeleitet und vom Workload-Team nach Abschnitt 3.3 beigebracht. Dieser Steckbrief unterstellt für beide keinen Standardwert. Eine Zuordnung der Verfügbarkeitsklassen auf Zeitbänder nimmt er ebenfalls nicht vor.

### 1.7 Verschlüsselung und Ablageort der Sicherungsdaten

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| BAK-47 | Verschlüsselung im Ruhezustand | Sicherungsdaten sind im Ruhezustand verschlüsselt. | Microsoft | T2 |
| BAK-48 | Schlüsselhoheit | Die Verschlüsselung der Sicherungsdaten nutzt einen von der Bank verwalteten Schlüssel, soweit der Dienst dies trägt. | IT-CT | T2 |
| BAK-49 | Verlust des Schlüssels | Der Verlust des Verschlüsselungsschlüssels beendet die Wiederherstellbarkeit der damit verschlüsselten Sicherungen. Der Schlüssel unterliegt deshalb demselben Löschschutz und derselben Nachfrist wie die Sicherung selbst. | IT-CT | V3 · T2 |
| BAK-50 | Übertragung | Die Übertragung der Sicherungsdaten von der Ressource in den Tresor ist verschlüsselt. | Microsoft | T2 · I3 |
| BAK-51 | Ablageort | Sicherungsdaten verlassen den Europäischen Wirtschaftsraum nicht. | IT-CT | T2 · D1 |
| BAK-52 | Getrennte Ablage | Die Sicherungsdaten liegen in einer vom Speicherort der gesicherten Ressource getrennten, vom Dienst verwalteten Ablage, auf die kein Verwaltungsrecht der gesicherten Ressource reicht. | Microsoft | V3 · T2 |
| BAK-53 | Zweite Kopie | Die georedundante Ablage hält eine zweite Kopie in einer anderen Region derselben Regionspaarung und damit in einem anderen Brandabschnitt. | Microsoft | V3 |

Abgrenzung: Haltung, Rotation und Lebenszyklus des Verschlüsselungsschlüssels verantwortet Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.5 Kryptographie und Schlüsselverwaltung. Dieser Brief legt allein fest, dass die Sicherungsdaten mit einem von der Bank verwalteten Schlüssel verschlüsselt sind und welche Folge der Verlust dieses Schlüssels hat.

### 1.8 Wiederherstellung

Eine Wiederherstellung schreibt einen früheren Datenstand in eine produktive Umgebung. Sie ist damit selbst ein Eingriff in die Integrität der Daten und braucht eine Freigabe, ein zulässiges Ziel und einen Nachweis.

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| BAK-54 | Freigabe einer Wiederherstellung | Eine Wiederherstellung erfolgt erst nach Freigabe durch den Eigner des betroffenen IT-Assets. | IT-CT | I3 · A2 |
| BAK-55 | Zulässiges Ziel | Eine Wiederherstellung an einen anderen Ort als den Ursprung ist allein in eine Umgebung derselben Umgebungsstufe und desselben Schutzbedarfs zulässig. | IT-CT | T2 · D1 |
| BAK-56 | Wiederherstellung in eine zweite Region | Für notfallrelevante IT-Anwendungen ist die Wiederherstellung in eine zweite Region eingerichtet und erprobt. | IT-CT | V3 |
| BAK-57 | Nachweis einer Wiederherstellung | Jede Wiederherstellung wird mit Zeitpunkt, auslösender Identität, freigebender Stelle, Quellstand und Ziel protokolliert. | IT-CT | A2 · I3 |
| BAK-58 | Wiederherstellungstest | Die Lesbarkeit der Sicherungen und die Wiederherstellbarkeit der Daten werden mindestens jährlich und zusätzlich anlassbezogen stichprobenweise geprüft. | IT-CT | V3 · I3 |
| BAK-59 | Nachweis des Tests | Das Ergebnis eines Wiederherstellungstests wird dokumentiert, und ein dabei erkannter Mangel wird mit Frist nachverfolgt. | IT-CT | V3 · A2 |
| BAK-60 | Umfang der Stichprobe | Welche Ressourcenklassen und wie viele Objekte je Durchgang in die Stichprobe fallen, ist festzulegen. | IT-CT | V3 |
| BAK-61 | Zugriffszeit auf die Sicherung | Der Zugriff auf eine Sicherung ist hinreichend schnell, um die geforderte Wiederanlaufzeit des betroffenen IT-Service zu tragen. | IT-CT | V3 |
| BAK-62 | Wiederanlaufplanung | Für jeden notfallrelevanten IT-Service liegt eine aktuelle Geschäftsfortführungs- und Wiederanlaufplanung vor, die die Sicherungsstrecke und den Wiederherstellungsweg benennt. | Workload-Team | V3 |
| BAK-63 | Reihenfolge der Wiederherstellung | Die Reihenfolge, in der die Bestandteile eines IT-Service wiederhergestellt werden, ist festgelegt und erprobt. | Workload-Team | V3 |
| BAK-64 | Handlungsanweisung | Für jede freigegebene Ressourcenklasse liegt eine Handlungsanweisung für die Wiederherstellung vor, die ohne Vorwissen des Bearbeiters ausführbar ist. | IT-CT | V3 |

Abgrenzung: Die Rolle, über die eine Wiederherstellung ausgelöst wird, ihre Befristung und ihre Rezertifizierung stehen in Familie 15 Identity & Access Services, Abschnitt 1.5 Rollenmodell, Fachrollen und Vergabeebenen. Der fachliche Abgleich des wiederhergestellten Datenstands liegt beim Workload-Team nach Abschnitt 3.3. Ein Wiederanlauf der Anwendung selbst ist nicht Bestandteil der technischen Wiederherstellung, siehe Abschnitt 2.3.

### 1.9 Überwachung der Sicherungsläufe

Eine Sicherung, die nicht läuft, erzeugt keine Störung. Der Ausfall fällt ohne eigenes Signal erst im Schadensfall auf. Dieser Abschnitt legt deshalb fest, welche Lagen ein Signal auslösen.

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| BAK-65 | Erfolgskontrolle | Die Ausführung jeder Sicherung wird überwacht, und ihr Ergebnis ist je Ressource auswertbar. | IT-CT | V3 · I3 |
| BAK-66 | Fehlgeschlagene Sicherung | Eine fehlgeschlagene Sicherung löst ein Signal aus und zieht Maßnahmen nach sich, die die Vollständigkeit des Sicherungsbestands wiederherstellen. | IT-CT | V3 |
| BAK-67 | Ausgebliebene Sicherung | Das Ausbleiben einer nach der Richtlinie erwarteten Sicherung löst ein Signal aus. | IT-CT | V3 |
| BAK-68 | Angehaltene Sicherung | Eine angehaltene Sicherung löst ein Signal aus und wird mit Begründung und Frist geführt. | IT-CT | V3 · I3 |
| BAK-69 | Ungesicherte Ressource | Eine Ressource, die nach ihrer Einordnung zu sichern ist und keine Sicherung trägt, löst ein Signal aus. | IT-CT | V3 |
| BAK-70 | Rückfall eines Härtungssollwerts | Das Abschalten des Löschschutzes, die Verkürzung einer Aufbewahrung, das Abschalten der Unveränderlichkeit und das Öffnen des öffentlichen Netzzugangs an einem Tresor lösen ein Signal aus. | IT-CT | I3 · T2 |
| BAK-71 | Eingriff an der Sicherung | Der Versuch, einen Tresor oder ein geschütztes Objekt zu löschen, löst ein Signal aus und wird als sicherheitsrelevanter Vorgang bereitgestellt. | IT-CT | I3 · T2 |
| BAK-72 | Empfängerklasse je Signal | Jedes Signal dieser Familie ist genau einer der vier Empfängerklassen zugeordnet, und die Zuordnung ist zentral geführt. | IT-CT | V3 |

Die Einordnung der Signale dieser Familie.

| Signal | Empfängerklasse | Begründung der Einordnung |
| --- | --- | --- |
| Löschversuch an einem Tresor oder an einem geschützten Objekt | Sofortreaktion | Der Eingriff zielt auf die Rückfallebene selbst und ist nach seinem Vollzug nicht mehr abwendbar |
| Abschalten des Löschschutzes oder der Unveränderlichkeit | Sofortreaktion | Setzt den Schutz aller im Tresor liegenden Sicherungen gleichzeitig außer Kraft |
| Verkürzung einer Aufbewahrungsdauer | Sofortreaktion | Wirkt wie eine Löschung künftiger Stände und erzeugt keine Störung |
| Öffnung des öffentlichen Netzzugangs an einem Tresor | Sofortreaktion | Macht eine vollständige Kopie der Fachdaten aus dem öffentlichen Netz erreichbar |
| Fehlgeschlagene Sicherung einer notfallrelevanten Ressource | Bereitschaft | Der erreichbare Wiederherstellungspunkt entfernt sich mit jeder ausgefallenen Ausführung weiter vom tolerierbaren Datenverlust |
| Ausbleiben einer erwarteten Sicherung | Bereitschaft | Gleiche Wirkung wie ein Fehlschlag, erkennbar aber nur über das Fehlen eines Ereignisses |
| Wiederherstellung in eine produktive Umgebung | Bereitschaft | Schreibt einen fremden Datenstand und ist ohne Freigabe ein unbefugter Eingriff |
| Erschöpfung der Ablagekapazität eines Tresors | Bereitschaft | Führt ohne Eingriff zum Ausfall der folgenden Sicherungen |
| Fehlgeschlagene Sicherung einer nicht notfallrelevanten Ressource | Arbeitstag | Der Ausfall ist zu beheben, verträgt aber eine Bearbeitung innerhalb der Regelarbeitszeit |
| Angehaltene Sicherung | Arbeitstag | Entsteht regelmäßig durch einen beabsichtigten Eingriff und ist gegen die Begründung zu prüfen |
| Ressource ohne Sicherung trotz Einordnung | Arbeitstag | Die Lücke besteht dauerhaft und entsteht nicht in dem Moment, in dem sie erkannt wird |
| Tresor ohne Entstehung über den zentralen Bereitstellungsweg | Arbeitstag | Die Übernahme oder der Abbau ist zu veranlassen, der Tresor selbst sichert währenddessen weiter |
| Nur lokal redundante Ablage an einem Tresor | Arbeitstag | Die Abweichung wirkt erst beim Verlust einer ganzen Region |
| Abgeschlossener Wiederherstellungstest | Nachrichtlich | Dient dem Nachweis und verlangt keine Reaktion |
| Endgültige Entfernung einer gelöschten Sicherung nach Ablauf der Nachfrist | Nachrichtlich | Der planmäßige Ablauf einer Frist, die Reaktion war in der Nachfrist möglich |
| Änderung einer Sicherungsrichtlinie über den zentralen Bereitstellungsweg | Nachrichtlich | Der vorgesehene Änderungsweg, der Nachweis liegt im Protokoll |

Abgrenzung: Die vier Empfängerklassen, ihre Bedeutung, der Zustellweg und die Reaktionsfristen stehen in Familie 13 Monitoring & Observability, Abschnitt 1.8 Visualisierung, Alarmierung und Betriebsübergabe. Dieser Brief ordnet allein seine eigenen Signale ein. Das Schweregradfeld der Alarmregeln des Dienstes ist eine Produkteigenschaft und keine Stufung der Bank.

### 1.10 Protokollierung der Tresorebene

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| BAK-73 | Protokollierung der Steuerungsebene | Jede Änderung an einem Tresor, an einer Sicherungsrichtlinie und an der Zuordnung einer Ressource zu einer Sicherung wird mit Zeitpunkt, Identität und vorherigem Zustand protokolliert. | IT-CT | I3 · A2 |
| BAK-74 | Protokollierung der Aufträge | Jeder Sicherungs- und jeder Wiederherstellungsauftrag wird mit Ergebnis und Dauer protokolliert. | IT-CT | I3 · V3 |
| BAK-75 | Ziel der Protokolle | Die Protokolle der Tresorebene gehen in die zentrale Protokollablage. | IT-CT | I3 · A2 |
| BAK-76 | Lückenlosigkeit | Die Protokollierung eines Tresors ist mit seiner Entstehung eingerichtet, so dass kein Zeitraum ohne Protokoll besteht. | IT-CT | I3 · A2 |
| BAK-77 | Nachweis der Protokollierung | Dass ein Tresor protokolliert und in welche Ablage er liefert, ist zentral und fortlaufend auswertbar. | IT-CT | I2 |
| BAK-78 | Bereitstellung für die Detektion | Die Protokolle der Tresorebene werden in die Detektionsumgebung weitergeleitet. | IT-CT | T2 · I3 |

Abgrenzung: Der Aufnahmepfad, das Arbeitsbereichsmodell, die Tabellenpläne und die Aufbewahrungsfrist der Protokolle verantwortet Familie 13 Monitoring & Observability, Abschnitt 1 Sollkatalog – Zielkonfiguration. Die Auswahl der Detektionsinhalte und die Bearbeitung eines Vorfalls verantwortet Familie 16 Security Services, Abschnitt 1 Sollkatalog – Zielkonfiguration. Dieser Brief legt allein fest, welche Vorgänge der Tresorebene protokolliert und bereitgestellt werden.

### 1.11 Durchsetzung und Abdeckungsnachweis

Eine Vorgabe, die allein im Dokument steht, wirkt nicht. Dieser Abschnitt legt fest, wie die Sollwerte dieses Briefs technisch erzwungen werden und wie eine Abweichung sichtbar wird.

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| BAK-79 | Erzwingung der Sicherungspflicht | Die Sicherungspflicht wird über eine zentral zugewiesene Leitplanke erzwungen und nicht je Ressource von Hand eingerichtet. | IT-CT | V3 |
| BAK-80 | Erzwingung der Härtung | Der abgeschaltete öffentliche Netzzugang, der Löschschutz, die Unveränderlichkeit und die georedundante Ablage eines Tresors werden über eine zentral zugewiesene Leitplanke erzwungen. | IT-CT | I3 · T2 |
| BAK-81 | Wirkungsweise der Leitplanke | Eine zugewiesene Leitplanke wirkt für neue Ressourcen verhindernd und für den Bestand berichtend. | IT-CT | V3 · I3 |
| BAK-82 | Abweichungsbericht | Eine Abweichung von einem Sollwert dieses Briefs ist zentral sichtbar und einer verantwortlichen Stelle zugeordnet. | IT-CT | I2 · V3 |
| BAK-83 | Befristung einer Ausnahme | Eine Ausnahme von einer Leitplanke ist begründet, befristet und technisch hinterlegt. Eine Ausnahme ohne Ablaufdatum ist unzulässig. | IT-CT | T2 · I3 |
| BAK-84 | Prüfung des Bestands | Der Bestand wird fortlaufend gegen die Sollwerte dieses Briefs geprüft, und das Ergebnis ist mit Stichtag auswertbar. | IT-CT | I2 |

Abgrenzung: Die Verwaltungsgruppenhierarchie, über die eine Leitplanke zugewiesen wird, und die Entstehung einer Richtlinienausnahme stehen in Familie 15 Identity & Access Services, Abschnitt 1 Sollkatalog – Zielkonfiguration. Dieser Brief legt allein fest, welche seiner Sollwerte erzwungen sein müssen.

### 1.12 Leistungsgrenzen und Kapazität

| Grenze | Bedeutung für Workloads |
| --- | --- |
| Eine Sicherung wirkt erst nach einem Schaden | Die Sicherung ist kein Mittel gegen eine Störung im laufenden Betrieb. Wer eine durchgehende Verfügbarkeit braucht, braucht zusätzlich eine Verfügbarkeitsarchitektur im Dienst selbst |
| Die Wiederherstellung braucht Zeit, die mit der Datenmenge wächst | Eine geforderte Wiederanlaufzeit im Bereich von Minuten ist über eine Sicherung nicht erreichbar. Die technisch stützbaren Werte je Fehlerbild stehen in Abschnitt 2.2 |
| Der erreichbare Wiederherstellungspunkt folgt der Sicherungshäufigkeit | Zwischen zwei Sicherungen entstandene Änderungen gehen verloren. Ein tolerierbarer Datenverlust unterhalb des Sicherungsabstands ist nicht erfüllbar |
| Eine Redundanz der Ablage führt den fehlerhaften Stand mit | Geo- und Zonenredundanz schützen gegen den Verlust von Infrastruktur und nicht gegen Fehlbedienung, Schadsoftware oder eine unbemerkte Veränderung |
| Die Unveränderlichkeit ist nach ihrer unwiderruflichen Setzung nicht zurücknehmbar | Eine zu lang gewählte Aufbewahrung ist danach nicht verkürzbar. Die Aufbewahrungsdauer ist deshalb vor der Setzung gegen die Löschpflicht zu prüfen |
| Eine Verkürzung der Aufbewahrung wirkt nicht rückwärts | Ein bereits abgelegter Stand bleibt bis zum Ablauf seiner eigenen Frist liegen. Eine Löschpflicht ist damit nicht durch eine Richtlinienänderung erfüllbar |
| Die Wiederherstellung in eine andere Region bleibt in der Regionspaarung | Eine Wiederherstellung in eine frei gewählte Region ist nicht möglich. Für Germany West Central ist die zweite Region damit vorgegeben |
| Ein Speicherkonto wird nicht als Ganzes gesichert | Die Sicherung greift je genutztem Dienst des Kontos. Konteneigenschaften, Netzwerkregeln und Zugriffsrichtlinien entstehen aus der Konfiguration neu und sind nicht Gegenstand der Sicherung |
| Eine Skalierungsgruppe ist nicht sicherbar | Fachliche Daten einer Skalierungsgruppe gehören in einen gesicherten Dienst außerhalb der Gruppe |
| Eine anwendungskonsistente Sicherung setzt eine Vorbereitung im Betriebssystem voraus | Ohne diese Vorbereitung entsteht ein dateisystemkonsistenter Stand, aus dem eine Datenbank oder eine zustandsbehaftete Anwendung nicht ohne Weiteres anläuft |
| Die Auftragshistorie des Dienstes ist nur begrenzt abfragbar | Ein Nachweis über eine längere Reihe von Sicherungsläufen entsteht nicht aus der Abfrage des Dienstes, sondern allein aus der zentralen Protokollablage |
| Die Zahl der geschützten Objekte je Tresor ist begrenzt | Oberhalb dieser Grenze entsteht ein weiterer Tresor. Die Grenze wirkt auf den Zuschnitt nach Abschnitt 1.2 und nicht auf den Workload |

## 2. Servicelevel und Wiederherstellung

### 2.1 Servicelevel und Abhängigkeiten

Dieser Abschnitt nennt die technische Leistung der Plattform und ihre Grenze. Er unterstellt keinen Standardwert für die geforderte Wiederanlaufzeit und den maximal tolerierbaren Datenverlust. Beide werden je IT-Service aus der Betroffenheitsanalyse abgeleitet und nach Abschnitt 3.3 vom Workload-Team beigebracht.

| Kennzahl | Standardprofil | Grenze |
| --- | --- | --- |
| Verfügbarkeit des Sicherungsdienstes | Die Verfügbarkeit des Dienstes selbst wird vom Hersteller zugesagt | Die Zusage betrifft die Erreichbarkeit der Verwaltungsebene und nicht die Dauer einer Wiederherstellung |
| Technisch stützbarer Sicherungsabstand bei virtuellen Maschinen | Eine Sicherung je Kalendertag innerhalb eines festgelegten Zeitfensters | Ein Abstand unterhalb eines Tages ist für die Sicherung einer ganzen Maschine nicht vorgesehen. Ein tolerierbarer Datenverlust unterhalb eines Tages ist über diesen Weg nicht erfüllbar |
| Technisch stützbarer Sicherungsabstand bei Blobs | Eine fortlaufende Nachführung innerhalb des Aufbewahrungsfensters | Der Weg deckt den Verlust einzelner Objekte und nicht den Verlust des Kontos ab, soweit die Sicherung nicht in einem Tresor liegt |
| Erreichbarer Wiederherstellungspunkt | Der jüngste erfolgreich abgeschlossene Sicherungsstand | Ein abgebrochener oder ausgebliebener Lauf verschiebt den erreichbaren Punkt um einen vollen Sicherungsabstand nach hinten, ohne eine Störung zu erzeugen |
| Nachfrist für gelöschte Sicherungen | Eine Nachfrist von mehreren Tagen, in der eine gelöschte Sicherung wiederherstellbar bleibt | Nach Ablauf der Nachfrist ist der Stand endgültig entfernt. Die Frist ist eine Reaktionszeit und keine Aufbewahrung |
| Technisch stützbare Wiederanlaufzeit je Fehlerbild | Siehe Abschnitt 2.2 | Die Werte dort sind Planungswerte ab Auslösung der Wiederherstellung und keine Zusage |
| Summe der Glieder von IT-CT in der Wiederanlaufkette | Siehe Abschnitt 2.3 | Die Summe der ganzen Kette nennt dieser Brief nicht, weil die übrigen Glieder je IT-Service aus der Betroffenheitsanalyse kommen |
| Geforderte Wiederanlaufzeit und geforderter maximal tolerierbarer Datenverlust | Nicht Bestandteil dieses Briefs | Beide Werte bringt das Workload-Team nach BAK-85 und BAK-86 bei. Ohne sie ist die Sicherungsrichtlinie nach BAK-37 nicht herleitbar |

### 2.2 Technische Wiederherstellung nach Fehlerbild

Ein Zeitwert in dieser Tabelle ist ein technischer Planungswert ab Erkennung des Schadens und Auslösung der Wiederherstellung. Er ist keine Zusage und enthält weder die Erkennungszeit noch die Freigabe noch den Wiederanlauf der Anwendung.

| Fehlerbild | Technische Leistung | Voraussetzung / Grenze |
| --- | --- | --- |
| Versehentliches Löschen oder Überschreiben einer Datei in einer Dateifreigabe | Wiederherstellung der einzelnen Datei auf einen früheren Stand innerhalb von Minuten | Die Dateifreigabe ist einer Sicherung zugeordnet, und der gesuchte Stand liegt innerhalb der Aufbewahrung |
| Versehentliches Löschen eines einzelnen Blobs | Wiederherstellung des Objekts auf einen Zeitpunkt innerhalb des Aufbewahrungsfensters | Die Mittel im Konto nach Abschnitt 1.5 greifen hier zuerst. Sie überdauern den Verlust des Kontos nicht |
| Unbemerkte Veränderung oder Verschlüsselung von Daten durch Schadsoftware | Rückkehr auf einen Stand vor dem Eintritt des Schadens | Die Zahl der vorgehaltenen Stände nach BAK-42 reicht über den Zeitraum zwischen Eintritt und Erkennung hinaus. Ist der Schaden älter als die Aufbewahrung, ist er nicht behebbar |
| Löschen einer virtuellen Maschine einschließlich ihrer Datenträger | Neuaufbau der Maschine aus dem Sicherungsstand, Dauer im Bereich von Stunden und mit der Datenmenge wachsend | Die Maschine ist einer Sicherung zugeordnet. Ihre Netz- und Identitätskonfiguration entsteht nicht aus der Sicherung, sondern aus der Konfiguration |
| Löschen eines einzelnen verwalteten Datenträgers | Wiederherstellung des Datenträgers aus dem Stand der Maschinensicherung | Der Datenträger war zum Zeitpunkt der Sicherung an die Maschine angebunden. Ein einzeln gesicherter Datenträger besteht nicht |
| Löschen eines Speicherkontos mit gesicherten Diensten | Wiederherstellung der gesicherten Dienstinhalte in ein neu erstelltes Konto | Die Sicherung liegt in einem Tresor. Ruht der Schutz allein auf den Mitteln im Konto, ist der Verlust endgültig |
| Löschen eines geschützten Objekts im Tresor | Wiederherstellung innerhalb der Nachfrist | Nach Ablauf der Nachfrist ist der Stand endgültig entfernt. Die zweite Freigabestelle nach BAK-13 verhindert den Eingriff vorab |
| Löschen eines Tresors | Kein technischer Wiederherstellungsweg für die enthaltenen Sicherungen | Der Löschschutz nach BAK-15 und die zweite Freigabestelle nach BAK-13 sind die einzigen wirksamen Mittel. Dieses Fehlerbild ist zu verhindern und nicht zu beheben |
| Verlust des Verschlüsselungsschlüssels | Kein technischer Wiederherstellungsweg für die damit verschlüsselten Sicherungen | Der Löschschutz und die Nachfrist am Schlüssel nach BAK-49 sind die einzigen wirksamen Mittel |
| Verlust einer ganzen Region | Wiederherstellung in der zweiten Region derselben Regionspaarung | Die Ablage ist georedundant nach BAK-05, und die regionsübergreifende Wiederherstellung ist nach BAK-56 eingerichtet. Bei nur lokal redundanter Ablage besteht kein Weg |
| Fehlkonfiguration einer Sicherungsrichtlinie, die zu kurz aufbewahrt | Kein Weg zur Rückholung bereits abgelaufener Stände | Die Unveränderlichkeit nach BAK-11 und die zweite Freigabestelle nach BAK-13 verhindern die Verkürzung. Ein abgelaufener Stand ist nicht rückholbar |

### 2.3 Wiederanlaufkette und Abgleich mit der Anforderung

Die Wiederanlaufzeit eines Geschäftsprozesses ist die Summe mehrerer Glieder. Die Plattform besitzt nur einen Teil davon. Diese Tabelle zerlegt die Kette und benennt je Glied genau eine zuständige Stelle.

| Glied | Zuständig | Technischer Planungswert | Herkunft des Werts |
| --- | --- | --- | --- |
| Erkennung des Schadens | Workload-Team | Nicht benannt | Hängt an der fachlichen Überwachung der Anwendung. Ein technischer Wert der Plattform besteht nicht, weil ein logischer Datenverlust keine technische Störung erzeugt |
| Erkennung eines ausgefallenen Sicherungslaufs | IT-CT | Im Bereich von Stunden nach dem erwarteten Lauf | Folgt aus der Überwachung nach BAK-65 und BAK-67 |
| Entscheidung und Freigabe der Wiederherstellung | Eigner des IT-Assets | Nicht benannt | Eine organisatorische Entscheidung nach BAK-54. Der Wert hängt an der Erreichbarkeit des Eigners und nicht an der Technik |
| Auslösung der Wiederherstellung | IT-CT | Im Bereich von Minuten nach Freigabe | Folgt aus der Handlungsanweisung nach BAK-64 |
| Rückschreiben der Daten | IT-CT | Je Fehlerbild nach Abschnitt 2.2, von Minuten bis Stunden und mit der Datenmenge wachsend | Technische Leistung des Dienstes |
| Wiederanlauf der Anwendung auf dem wiederhergestellten Stand | Workload-Team | Nicht benannt | Hängt an der Anwendung und ihrer Reihenfolge nach BAK-63 |
| Fachliche Prüfung und Freigabe des wiederhergestellten Stands | Workload-Team | Nicht benannt | Eine fachliche Leistung nach Abschnitt 3.3 |

Abgleich mit der Anforderung: Der Vergleich der technisch stützbaren Leistung mit der geforderten Wiederanlaufzeit und dem geforderten maximal tolerierbaren Datenverlust findet beim Onboarding des IT-Service statt. Reicht die Leistung der Plattform für einen erwarteten Bedarf nicht, steht das als offener Punkt in Abschnitt 5.1 und nicht als Zusage in diesem Abschnitt. Die Summe der Glieder von IT-CT liegt bei einer einzelnen virtuellen Maschine im Bereich von Stunden. Die Summe der ganzen Kette nennt dieser Brief nicht, weil vier ihrer sieben Glieder nicht bei IT-CT liegen.

Eine Zuordnung der Verfügbarkeitsklassen auf Zeitbänder nimmt dieser Brief nicht vor. Die Klassen tragen im Schutzprofil die Stufen gering, mittel, hoch und sehr hoch, ein Zeitband je Klasse ist in den Vorgaben der Bank nicht festgelegt.

## 3. Betriebsmodell und Zuständigkeiten

### 3.1 Zuständigkeitsmodell

Der Eigner des IT-Assets erhält in dieser Matrix eine eigene Spalte, weil die Freigabe einer Wiederherstellung bei ihm liegt und weder von IT-CT noch vom Workload-Team ersetzt werden kann.

| Aufgabe | IT-CT | Workload-Team | Eigner des IT-Assets | Microsoft |
| --- | --- | --- | --- | --- |
| Tresore bereitstellen und benennen | führt | — | — | stellt bereit |
| Tresore härten und den Härtungszustand halten | führt | — | — | stellt bereit |
| Tresore privat anbinden | führt | — | — | stellt bereit |
| Sicherungsrichtlinien festlegen und pflegen | führt | wirkt mit | — | stellt bereit |
| Notfallrelevanz und Datenbestände der Anwendung benennen | wirkt mit | führt | — | — |
| Geforderte Wiederanlaufzeit und geforderten Datenverlust beibringen | wirkt mit | führt | — | — |
| Eine Ressource einer Sicherung zuordnen | führt | beantragt | — | — |
| Anwendungskonsistenten Zustand im Betriebssystem herstellen | stellt bereit | setzt um | — | stellt bereit |
| Sicherungsläufe überwachen | führt | — | — | stellt bereit |
| Eine fehlgeschlagene Sicherung bearbeiten | führt | wirkt mit | — | — |
| Eine Wiederherstellung freigeben | wirkt mit | beantragt | führt | — |
| Eine Wiederherstellung technisch ausführen | führt | — | — | stellt bereit |
| Die Anwendung auf dem wiederhergestellten Stand wieder anlaufen lassen | wirkt mit | führt | — | — |
| Den wiederhergestellten Stand fachlich prüfen und freigeben | — | wirkt mit | führt | — |
| Wiederherstellungstests planen und durchführen | führt | wirkt mit | — | — |
| Die Wiederanlaufplanung des IT-Service führen | wirkt mit | führt | — | — |
| Leitplanken für Sicherung und Härtung zuweisen | führt | — | — | stellt bereit |
| Abweichungen gegen die Sollwerte berichten | führt | setzt um | — | — |
| Protokolle der Tresorebene erheben und weiterleiten | führt | — | — | stellt bereit |
| Den Sicherungsdienst und die Ablage betreiben | — | — | — | führt |
| Die Verschlüsselung der Ablage erbringen | wirkt mit | — | — | führt |

### 3.2 Automatisierte Plattformleistung im Onboarding

Ein Workload-Team erhält über den zentralen Bereitstellungsweg ohne eigenes Zutun einen Tresor je Umgebungsstufe, der benannt, regionsgebunden, georedundant abgelegt, privat angebunden und ohne öffentlichen Netzzugang eingerichtet ist, dazu den Löschschutz mit Nachfrist, die eingerichtete Protokollierung der Tresorebene in die zentrale Ablage und die Standardalarmierung auf fehlgeschlagene und ausgebliebene Sicherungsläufe. Die Sicherungsrichtlinien liegen zentral vor, so dass das Team keine eigene Richtlinie bildet, sondern seine Ressourcen einer vorhandenen Richtlinie zuordnet.

Nicht aus dem Bereitstellungsweg kommen heute die unwiderrufliche Unveränderlichkeit der abgelegten Sicherungen nach BAK-11 und BAK-12, die zweite Freigabestelle für Eingriffe am Tresor nach BAK-13 und BAK-14, die technische Erzwingung der Sicherungspflicht nach BAK-79 und die eingerichtete regionsübergreifende Wiederherstellung nach BAK-56. Diese vier Leistungen stehen als Plattformlücke in Abschnitt 5.1 und werden nicht als Pflicht des Workload-Teams geführt.

### 3.3 Was die konsumierende Seite bereitstellt

| Kennung | Thema | Beitrag des Workload-Teams | Erwarteter Nachweis |
| --- | --- | --- | --- |
| BAK-85 | Geforderte Wiederanlaufzeit | Die aus der Betroffenheitsanalyse abgeleitete maximal tolerierbare Ausfallzeit und die geforderte Wiederanlaufzeit je IT-Service benennen | Eintrag im Onboarding des IT-Service mit Datum und Herkunft des Werts |
| BAK-86 | Geforderter maximal tolerierbarer Datenverlust | Den aus der Betroffenheitsanalyse abgeleiteten maximal tolerierbaren Datenverlust je IT-Service benennen | Eintrag im Onboarding des IT-Service mit Datum und Herkunft des Werts |
| BAK-87 | Notfallrelevanz | Benennen, ob die Anwendung notfallrelevant ist, und die Einordnung bei einer Änderung nachziehen | Schriftliche Einordnung mit Datum, abgeglichen mit der Schutzbedarfsfeststellung |
| BAK-88 | Einordnung der Datenbestände | Je Ressource benennen, ob sie fachliche Daten trägt, die ohne Sicherung nicht wiederherstellbar sind | Liste der Ressourcen mit Einordnung, fortgeschrieben bei jeder Änderung |
| BAK-89 | Anwendungskonsistenz | Die Anwendung so vorbereiten, dass der Sicherungsvorgang einen Stand erreicht, aus dem sie ohne Datenverlust anläuft | Dokumentierte Vorbereitung und ein erfolgreicher Wiederanlauf aus einer Sicherung |
| BAK-90 | Wiederanlaufplanung und Reihenfolge | Eine aktuelle Wiederanlaufplanung führen, die die Reihenfolge der Bestandteile und den Wiederherstellungsweg benennt | Aktuelle Wiederanlaufplanung mit Datum der letzten Fortschreibung |
| BAK-91 | Eigner des IT-Assets | Die Stelle benennen, die eine Wiederherstellung freigibt, samt Vertretung | Namentliche Benennung im Onboarding, bei Wechsel nachgezogen |
| BAK-92 | Mitwirkung am Wiederherstellungstest | Am mindestens jährlichen Wiederherstellungstest mitwirken und die fachliche Prüfung des Ergebnisses übernehmen | Testprotokoll mit Mitwirkung und fachlichem Urteil |
| BAK-93 | Fachliche Prüfung nach einer Wiederherstellung | Den wiederhergestellten Datenstand fachlich prüfen und seine Verwendung freigeben | Freigabevermerk mit Datum und Prüfumfang |
| BAK-94 | Ressourcen unter fremder Verwaltung | Ressourcen benennen, deren Lebenszyklus ein übergeordneter Dienst führt, und die Sicherung über diesen Dienst verantworten | Liste dieser Ressourcen mit der jeweils verantwortlichen Stelle |
| BAK-95 | Löschfristen personenbezogener Daten | Die Löschfristen der in den Ressourcen enthaltenen personenbezogenen Daten benennen, damit die Aufbewahrung der Sicherung sie nicht überschreitet | Angabe der Löschfristen je Datenbestand im Onboarding |
| BAK-96 | Änderungen am Datenbestand | Eine neue Ressource mit fachlichen Daten und den Wegfall einer bestehenden melden, damit die Sicherungszuordnung nachgezogen wird | Meldung über den Änderungsweg mit Datum |

Dasselbe gilt für die Plattformfunktion: Betreibt IT-CT selbst eine Anwendung auf der Plattform, erbringt sie für diese Anwendung dieselben Beiträge nach BAK-85 bis BAK-96 wie jedes andere Workload-Team. Eine Erleichterung aus der Doppelrolle besteht nicht, und die Freigabe einer Wiederherstellung bleibt beim Eigner des betroffenen IT-Assets.

Nicht im Service enthalten sind die Archivierung von Daten zur langfristigen geordneten Haltung, die Sicherung des Zustands eines Kubernetes-Clusters, die dienstinterne Sicherung eines Datenbankdienstes, die Sicherung einer Skalierungsgruppe als Ganzes, die Sicherung von Daten außerhalb der Azure-Plattform und der fachliche Wiederanlauf einer Anwendung. Ebenfalls nicht enthalten ist eine Zusage über die Dauer einer Wiederherstellung im Einzelfall, weil diese mit der Datenmenge und der Last des Dienstes schwankt.

## 4. Weitere Serviceinformationen

### 4.1 Hersteller, Zertifizierungen und Datenverarbeitung

| Bereich | Beschreibung |
| --- | --- |
| Hersteller und Dienst | Microsoft Azure Backup mit zwei Tresormodellen. Der Sicherungstresor nimmt die Sicherungen von Blobs, Dateifreigaben und Data Lake Storage auf, der Recovery Services Tresor die Sicherungen virtueller Maschinen |
| Zwei Tresormodelle gleichzeitig | Beide Modelle sind im Bestand gleichzeitig in Gebrauch, weil der Hersteller sie für verschiedene Ressourcenklassen vorsieht. Sie unterscheiden sich in der Verwaltung, in den Härtungseinstellungen und in der Abfragbarkeit. Eine Vereinheitlichung ist nicht möglich |
| Betriebsmodell | Der Dienst ist ein vom Hersteller verwalteter Dienst. Die Ablage der Sicherungsdaten liegt in einer vom Hersteller verwalteten Umgebung, auf die kein Verwaltungsrecht des Abonnements reicht |
| Verschlüsselung | Die Ablage ist im Ruhezustand verschlüsselt. Die Verwendung eines von der Bank verwalteten Schlüssels ist je Tresormodell und Ressourcenklasse unterschiedlich weit möglich und für den Einzelfall zu prüfen |
| Zertifizierungen | Der Hersteller weist für seine Rechenzentren und für den Dienst die üblichen Prüfberichte und Zertifizierungen nach. Der jeweils gültige Stand ist beim Drittbezug nach Abschnitt 6 zu bestätigen |
| Datenverarbeitung und Standort | Die Sicherungsdaten liegen in der Region des Tresors, die georedundante Kopie in der zweiten Region derselben Regionspaarung. Beide Regionen liegen im Europäischen Wirtschaftsraum. Verwaltungs- und Protokolldaten des Dienstes können darüber hinaus verarbeitet werden |
| Personenbezogene Daten | Eine Sicherung enthält regelmäßig alle personenbezogenen Daten der gesicherten Ressource. Die Aufbewahrung der Sicherung ist deshalb Teil der Löschfristenbetrachtung und nicht von ihr ausgenommen |
| Auftragsverarbeitung | Die Verarbeitung durch den Hersteller erfolgt im Rahmen der bestehenden vertraglichen Vereinbarung. Eine gesonderte Vereinbarung je Tresor entsteht nicht |

### 4.2 Kosten und Kapazität

| Kostentreiber | Bedeutung |
| --- | --- |
| Zahl der geschützten Instanzen | Je gesicherter Ressource entsteht ein Grundbetrag, unabhängig von der Datenmenge. Eine große Zahl kleiner gesicherter Ressourcen ist deshalb überproportional teuer |
| Abgelegtes Datenvolumen | Der größte Anteil der Kosten folgt der Menge der tatsächlich abgelegten Sicherungsdaten über alle vorgehaltenen Stände |
| Aufbewahrungsdauer und Zahl der Generationen | Jede zusätzliche Generation und jeder zusätzliche Tag Aufbewahrung erhöhen das abgelegte Volumen. Die Festlegung nach Abschnitt 1.6 ist damit unmittelbar kostenwirksam |
| Redundanzstufe der Ablage | Die georedundante Ablage ist teurer als die lokal redundante. Die Entscheidung folgt dem Schutzbedarf nach BAK-05 und nicht dem Preis |
| Regionsübergreifende Wiederherstellung | Die Bereitschaft zur Wiederherstellung in einer zweiten Region ist eine zusätzlich zu bezahlende Eigenschaft der Ablage |
| Sicherungshäufigkeit | Ein kürzerer Abstand erzeugt mehr Stände und damit mehr Volumen. Der Abstand folgt dem tolerierbaren Datenverlust nach BAK-41 |
| Wiederherstellungsvorgänge | Eine Wiederherstellung erzeugt Kosten für den Datenabruf. Ein Wiederherstellungstest nach BAK-58 ist damit kostenwirksam und gehört in die Planung |
| Unveränderlichkeit und Löschschutz | Beide Eigenschaften selbst sind nicht gesondert zu bezahlen. Sie verhindern aber die vorzeitige Löschung und halten damit das abgelegte Volumen länger vor |

## 5. Noch offene Produktfestlegungen

Dieser Abschnitt trägt die offenen Punkte des Briefs. Außerhalb von Abschnitt 5 steht kein offener Punkt.

### 5.1 Zu entscheidende Festlegungen

| Entscheidung | Verbleibende Festlegung | Zuständig |
| --- | --- | --- |
| Zuordnung der Tresore zu einem Abonnement nach BAK-07 | Festlegen, ob ein Tresor in einem vom Abonnement der gesicherten Ressource getrennten Abonnement liegt. Die Trennung verhindert, dass ein Verwaltungsrecht am Workload die Sicherung mit umfasst, und erhöht den Verwaltungsaufwand | IT-CT |
| Mindestumfang je Verfügbarkeitsklasse nach BAK-34 | Festlegen, welcher Sicherungsumfang je Verfügbarkeitsklasse mindestens gilt. Ohne diese Festlegung entscheidet die Einrichtung je Einzelfall, und ein Abdeckungsnachweis nach BAK-33 hat keinen Maßstab | IT-CT |
| Einheitliche Mindestaufbewahrung nach BAK-40 | Festlegen, welche Mindestaufbewahrungsdauer je Umgebungsstufe gilt. Im Bestand stehen zwei Aufbewahrungsbilder nebeneinander, siehe Abschnitt 5.2 | IT-CT |
| Langfristige Aufbewahrung nach BAK-43 | Festlegen, ob und für welche Datenbestände eine über die tägliche Aufbewahrung hinausgehende wöchentliche, monatliche oder jährliche Aufbewahrung gilt. Diese Entscheidung ist mit der Löschpflicht nach BAK-44 abzugleichen | IT-CT |
| Umfang der Wiederherstellungstests nach BAK-60 | Festlegen, welche Ressourcenklassen und wie viele Objekte je Durchgang in die Stichprobe fallen und wie das Ergebnis dokumentiert wird | IT-CT |
| Plattformlücke Unveränderlichkeit nach BAK-11 und BAK-12 | Die Unveränderlichkeit der abgelegten Sicherungen ist im Bestand an keinem Tresor wirksam. Sie ist einzurichten, und für notfallrelevante Umgebungen ist die unwiderrufliche Setzung zu entscheiden. Vor der Setzung ist die Aufbewahrungsdauer gegen die Löschpflicht zu prüfen, weil sie danach nicht mehr verkürzbar ist | IT-CT |
| Plattformlücke zweite Freigabestelle nach BAK-13 und BAK-14 | Eine zweite Freigabestelle für Eingriffe am Tresor besteht nicht nachweisbar. Sie ist einzurichten, und das Abonnement, in dem sie liegt, ist zu bestimmen. Ohne sie kann ein Verwaltungsrecht am Tresor die Sicherung allein entwerten | IT-CT |
| Plattformlücke Erzwingung der Sicherungspflicht nach BAK-79 | Ob die Sicherung heute technisch erzwungen oder je Ressource von Hand eingerichtet wird, ist nicht belegt. Eine Leitplanke ist zuzuweisen, andernfalls bleibt die Sicherungspflicht eine Absicht ohne Kontrolle | IT-CT |
| Plattformlücke Erzwingung der Härtung nach BAK-80 | Für den abgeschalteten öffentlichen Netzzugang, den Löschschutz, die Unveränderlichkeit und die georedundante Ablage ist keine zugewiesene Leitplanke belegt. Sie ist zuzuweisen | IT-CT |
| Plattformlücke regionsübergreifende Wiederherstellung nach BAK-56 | Die Einstellung je Tresor ist nicht erhebbar, und der Produktstatus führt die regionsübergreifende Wiederherstellung als nicht freigegeben. Für notfallrelevante IT-Anwendungen ist sie einzurichten und zu erproben, oder die Grenze ist im Onboarding offenzulegen | IT-CT |
| Plattformlücke Alarmierung auf fehlgeschlagene Sicherungen nach BAK-66 und BAK-67 | Die Alarmierung je Tresor ist nicht belegt. Sie ist einzurichten, weil eine ausgefallene Sicherung ohne eigenes Signal erst im Schadensfall auffällt | IT-CT |
| Plattformlücke Abdeckungsnachweis nach BAK-33 | Eine zentrale fortlaufende Auswertung des Abdeckungsgrads je Ressourcenklasse besteht nicht. Sie ist einzurichten. Die Zahl der geschützten Objekte aus der vereinheitlichten Sicht des Dienstes ist dafür nicht verwendbar, siehe Abschnitt 5.2 | IT-CT |
| Plattformlücke Nachweis der Wiederherstellungstests nach BAK-58 und BAK-59 | Ob Wiederherstellungstests stattfinden und mit welchem Ergebnis, ist nicht belegt. Ein Verfahren mit Jahresplan, Stichprobe und Dokumentation ist einzurichten | IT-CT |
| Herkunft der Sicherungsrichtlinien nach BAK-39 | Im Bestand sind mitgelieferte Richtlinien des Dienstes in Gebrauch. Zu entscheiden ist, ob sie durch zentral gepflegte Richtlinien ersetzt werden oder ob sie als zentral bestätigte Richtlinie weitergeführt werden. Eine Weiterführung setzt voraus, dass ihre Werte aus einer Anforderung hergeleitet sind | IT-CT |
| Abweichende Redundanz nach BAK-06 | Für den nur lokal redundanten Tresor ist zu entscheiden, ob die Umgebung dauerhaft ohne notfallrelevante Daten geführt wird oder ob die Ablage umgestellt wird. Eine Umstellung der Redundanzstufe ist nach der Einrichtung des Tresors nicht ohne Neuaufbau möglich | IT-CT |
| Tresor außerhalb der Automatisierung nach BAK-08 | Für den Tresor ohne sprechenden Namen und mit offenem öffentlichem Netzzugang ist zu entscheiden, ob er in die zentrale Verwaltung übernommen oder abgebaut wird. Vor einem Abbau ist zu klären, welche Sicherungen er trägt | IT-CT |
| Ungesicherte Speicherkonten nach BAK-27 und BAK-30 | Für die Speicherkonten ohne Sicherung in einem Tresor ist je Konto zu entscheiden, ob es fachliche Daten trägt und damit zu sichern ist oder ob es bewusst nicht gesichert wird. Die Zahl ist in Abschnitt 5.2 genannt | IT-CT |
| Ungesicherte Skalierungsgruppen nach BAK-35 | Zu bestätigen ist, dass in keiner Skalierungsgruppe fachliche Daten liegen, die ohne Sicherung verloren wären. Ohne diese Bestätigung bleibt die Einordnung nach BAK-35 eine Annahme | Workload-Team |
| Schlüsselhoheit nach BAK-48 | Zu klären ist, für welches Tresormodell und welche Ressourcenklasse ein von der Bank verwalteter Schlüssel möglich ist und wo der Dienst ihn nicht trägt. Wo er nicht möglich ist, liegt die Schlüsselhoheit beim Hersteller, und das ist offenzulegen | IT-CT |
| Zweite Freigabestelle am Verschlüsselungsschlüssel nach BAK-49 | Zu klären ist, ob der Löschschutz und die Nachfrist am Schlüssel denen der Sicherung entsprechen. Der Sachverhalt betrifft diesen Brief und Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.5 Kryptographie und Schlüsselverwaltung gemeinsam | IT-CT |
| Fehlender Verweisadressat für die Detektion | Dieser Brief stellt die Protokolle der Tresorebene nach BAK-78 für die Detektion bereit und leitet einen Eingriff an der Sicherung nach BAK-71 weiter. Der Steckbrief der Familie 16 Security Services, Abschnitt 1 Sollkatalog – Zielkonfiguration besteht noch nicht. Bis dahin ist nicht festgelegt, welche dieser Inhalte in die Detektion aufgenommen werden und wie ein Vorfall bearbeitet wird | IT-CT |
| Fehlender Verweisadressat für Datenbankdienste | Die Abgrenzung zur dienstinternen Sicherung eines Datenbankdienstes zeigt auf Familie 02 Database Services, Abschnitt 1 Sollkatalog – Zielkonfiguration, die noch nicht besteht. Bis dahin ist nicht festgelegt, welche Aufbewahrung und welcher Wiederherstellungsweg dienstintern gelten und ob sie die Anforderung des IT-Service tragen | IT-CT |
| Fehlender Verweisadressat für Clusterdienste | Die Abgrenzung zum Zustand eines Kubernetes-Clusters zeigt auf Familie 07 Kubernetes Services, Abschnitt 1 Sollkatalog – Zielkonfiguration, die noch nicht besteht. Bis dahin ist offen, wer den Clusterzustand und die dauerhaften Datenträger des Clusters sichert | IT-CT |
| Repository der Sicherheitsüberwachung | Die Weiterleitung der Protokolle in die Detektionsumgebung nach BAK-78 hat keinen benannten Durchsetzungsort, weil das Repository der Sicherheitsüberwachung nicht benannt ist. Derselbe Punkt besteht in Familie 13 Monitoring & Observability, Abschnitt 1 Sollkatalog – Zielkonfiguration und in Familie 05 Networking & Connectivity, Abschnitt 1 Sollkatalog – Zielkonfiguration | IT-CT |
| Durchsetzungsort des neueren Tresormodells | Für die Sicherungstresore ist kein Umsetzungsort im Bereitstellungsweg dokumentiert, während für die Recovery Services Tresore einer besteht, siehe Anhang. Zu klären ist, ob die Sicherungstresore in den Bereitstellungsweg aufgenommen werden oder außerhalb geführt bleiben | IT-CT |
| Verbindlichkeit der jährlichen Prüfung | Die Vorgabe zur jährlichen Prüfung der technischen Sicherungsverfahren und zur Wiederanlaufplanung befindet sich in Überarbeitung. Ihr Verbindlichkeitsstand ist zu klären, bevor BAK-58 und BAK-62 als abgeleitete Pflicht gegenüber einem Workload-Team durchgesetzt werden | IT-CT |
| Befristung der Richtlinienausnahmen nach BAK-83 | Eine technische Befristung einer Richtlinienausnahme besteht nicht. Eine Ausnahme bleibt damit über ihre fachliche Begründung hinaus wirksam. Derselbe Punkt besteht in den Familien 04, 05, 13 und 15 und ist plattformweit zu lösen | IT-CT |
| Inhalt der Schutzbedarfsangabe | Die Schutzbedarfsangabe an den Ressourcen ist inhaltlich leer, so dass sich die Sicherungspflicht nach BAK-27 nicht technisch aus der Ressource ableiten lässt, sondern an der Einordnung des Workload-Teams nach BAK-87 hängt. Derselbe Punkt besteht in den Familien 04, 05, 13 und 15 | IT-CT |
| Anker der Empfängerklassen | Die vier Empfängerklassen dieses Briefs sind eine Festlegung der Steckbriefe und haben in den Vorgaben der Bank keinen Anker. Eine verbindliche bankweite Stufung der Alarmierung ist zu schaffen. Der Punkt ist in Familie 13 Monitoring & Observability, Abschnitt 5.1 Zu entscheidende Festlegungen geführt und gilt hier gleichlautend | IT-CT |
| Durchsetzungsort je Sollwert | Für jeden Sollwert dieses Briefs ist zu bestimmen, ob er über ein Modul des Bereitstellungswegs, über eine zentral zugewiesene Leitplanke oder über ein Verfahren durchgesetzt wird. Ein Sollwert ohne benannten Durchsetzungsort ist eine Absicht und keine Kontrolle | IT-CT |

### 5.2 Abgleich mit dem Bestand

Stichtag 07.12.2026. Grundlage ist eine Erhebung über den Ressourcengraphen mit zehn Abfragen, die alle vollständig geantwortet haben, dazu eine Kontrolle gegen den Dienst selbst für einen Tresor. Erhoben sind 7 Sicherungstresore, 3 Recovery Services Tresore, 20 Wiederherstellungspunktsammlungen, 329 Einträge der vereinheitlichten Sicht, 23 geschützte Objekte in Recovery Services Tresoren, 7 Sicherungsinstanzen in Sicherungstresoren, 35 Sicherungsrichtlinien und 485 Aufträge. Die Gegenrechnung gegen den Bestand nutzt die Zahlen der Erhebungen zu den Familien 01 und 06.

Eine Zahl aus der vereinheitlichten Sicht des Dienstes ist nur mit Angabe der Sicherungslösung verwendbar. Die Sicht zählt Resilienzeigenschaften wie Geo-Replikation, redundanten Speicher und zonenredundante Lastverteiler als geschützte Objekte mit. Von ihren 329 Einträgen sind 29 eine Sicherung durch den Sicherungsdienst. Wer die Zahl 329 ohne Aufschlüsselung übernimmt, überschätzt die Sicherungsabdeckung um den Faktor elf.

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| BAK-01 Entstehung über den zentralen Bereitstellungsweg | 9 der 10 Tresore tragen einen sprechenden Namen und sind damit der Automatisierung zuzuordnen. Ein Recovery Services Tresor trägt einen aus Zufallszeichen gebildeten Namen und ist außerhalb des Bereitstellungswegs entstanden | Den betroffenen Tresor übernehmen oder abbauen, Entscheidung in Abschnitt 5.1 geführt |
| BAK-02 Benennung | 9 der 10 Tresore nennen Zweck, Umgebungsstufe und Region. Einer nennt keines davon | Mit der Entscheidung zu BAK-08 zusammen behandeln |
| BAK-03 Trennung nach Umgebungsstufe | Die Namen der 9 benannten Tresore weisen je eine Umgebungsstufe aus. Dass kein Tresor Sicherungen zweier Stufen aufnimmt, ist aus der Erhebung nicht zusätzlich belegt, weil die Zuordnung der geschützten Objekte zur Stufe nicht erhoben wurde | Die Stufenzugehörigkeit der geschützten Objekte je Tresor einmalig prüfen |
| BAK-04 Regionsbindung | Die 7 Sicherungstresore liegen in zwei Regionen, 3 in Germany West Central und 4 in Sweden Central. Die 3 Recovery Services Tresore liegen alle in Germany West Central. Eine Abweichung gegen die Region der gesicherten Ressource ist nicht erkennbar | Kein Handlungsbedarf aus diesem Befund |
| BAK-05 Georedundante Ablage | 6 der 7 Sicherungstresore und alle 3 Recovery Services Tresore sind georedundant, insgesamt 9 von 10 | Für den abweichenden Tresor Entscheidung nach BAK-06 treffen |
| BAK-06 Abweichende Redundanz | Ein Sicherungstresor ist nur lokal redundant, nämlich der Tresor der Entwicklungsstufe einer Umgebung in Sweden Central. Eine Begründung und eine Frist sind nicht hinterlegt | Umgebung dauerhaft als nicht notfallrelevant festschreiben oder Tresor mit georedundanter Ablage neu aufbauen. Eine nachträgliche Umstellung der Redundanzstufe ist nicht möglich |
| BAK-08 Tresore außerhalb der Automatisierung | Ein Recovery Services Tresor ist ohne sprechenden Namen und mit aktivem öffentlichem Netzzugang vorhanden. Beide Merkmale deuten gemeinsam auf eine Entstehung außerhalb der Plattformautomatisierung | Übernahme oder Abbau entscheiden, vorher die enthaltenen Sicherungen feststellen |
| BAK-09 Nachfrist für gelöschte Sicherungen | Alle 7 Sicherungstresore tragen den Löschschutz aktiv. Für die 3 Recovery Services Tresore ist der Zustand des Löschschutzes nicht in derselben Abfrage erhoben | Zustand des Löschschutzes für die 3 Recovery Services Tresore nacherheben |
| BAK-10 Festigkeit der Nachfrist | Nicht belegt, zu prüfen. Die Erhebung unterscheidet nicht zwischen einem abschaltbaren und einem festen Löschschutz | Je Tresor prüfen, ob der Löschschutz gegen Abschaltung gesichert ist |
| BAK-11 Unveränderlichkeit der abgelegten Sicherungen | Bei allen 7 Sicherungstresoren ist die Unveränderlichkeit abgeschaltet. Damit ist an keinem erhobenen Tresor eine abgelegte Sicherung gegen Löschung durch einen Verwaltungseingriff geschützt | Unveränderlichkeit einrichten, Plattformlücke in Abschnitt 5.1 geführt |
| BAK-12 Verbindlichkeit der Unveränderlichkeit | Folgt aus BAK-11. Eine unwiderrufliche Setzung besteht an keinem Tresor | Vor der Setzung die Aufbewahrungsdauer gegen die Löschpflicht prüfen |
| BAK-13 Zweite Freigabestelle für Eingriffe | Nicht belegt, zu prüfen. Der Zustand der zweiten Freigabestelle und der Mehrbenutzerautorisierung ist je Tresor über den Ressourcengraphen nicht abfragbar | Zustand je Tresor über den Dienst selbst erheben, dann Plattformlücke in Abschnitt 5.1 abarbeiten |
| BAK-14 Ablage der zweiten Freigabestelle | Nicht belegt, zu prüfen. Folgt aus BAK-13 | Mit BAK-13 zusammen erheben |
| BAK-17 Auswertbarkeit des Härtungszustands | Teilweise erfüllt. Redundanz, Löschschutz und Unveränderlichkeit sind für die Sicherungstresore über den Ressourcengraphen auswertbar, der öffentliche Netzzugang für die Recovery Services Tresore. Eine gemeinsame Auswertung über beide Tresormodelle mit denselben Merkmalen besteht nicht, weil die Modelle unterschiedliche Felder tragen | Eine Auswertung aufbauen, die beide Tresormodelle auf dieselben Härtungsmerkmale abbildet |

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| BAK-18 Öffentlicher Netzzugang | 2 der 3 Recovery Services Tresore haben den öffentlichen Netzzugang abgeschaltet, einer hat ihn aktiv. Für die 7 Sicherungstresore ist die Einstellung in dieser Erhebung nicht erfasst | Den offenen Zugang schließen. Einstellung für die 7 Sicherungstresore nacherheben |
| BAK-19 Private Anbindung | Nicht belegt, zu prüfen. Die Erhebung erfasst die privaten Endpunkte der Tresore nicht. Für die über das Modul des Bereitstellungswegs entstandenen Recovery Services Tresore ist die Netzanbindung dort Pflichtangabe, was den Ist-Stand jedoch nicht belegt | Privaten Endpunkt je Tresor erheben und gegen BAK-18 abgleichen |
| BAK-20 Namensauflösung | Nicht belegt, zu prüfen. Die Erhebung erfasst die Verknüpfung der privaten Namenszonen mit den Tresoren nicht | Mit BAK-19 zusammen erheben |
| BAK-21 Ausnahme vom privaten Zugang | Für den Tresor mit aktivem öffentlichem Zugang ist keine befristete Ausnahme hinterlegt | Ausnahme mit Begründung und Frist hinterlegen oder den Zugang schließen |
| BAK-22 Anmeldung am Tresor | Nicht belegt, zu prüfen. Die Erhebung erfasst nicht, ob neben der Verzeichnisidentität ein weiterer Zugangsweg besteht | Je Tresor prüfen |
| BAK-23 Trennung der Berechtigungen | Nicht belegt, zu prüfen. Die Rollenzuweisungen an den Tresoren sind in dieser Erhebung nicht erfasst | Rollenzuweisungen je Tresor erheben und gegen Familie 15 Identity & Access Services, Abschnitt 1.5 Rollenmodell, Fachrollen und Vergabeebenen bewerten |
| BAK-24 Befristung der Berechtigungen | Nicht belegt, zu prüfen. Folgt aus BAK-23 | Mit BAK-23 zusammen erheben |
| BAK-25 Zugriff des Sicherungsvorgangs | Nicht belegt, zu prüfen. Die Erhebung erfasst die Identität des Sicherungsvorgangs je Tresor nicht | Je Tresormodell einmalig prüfen |

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| BAK-27 Sicherungspflicht | 29 Objekte tragen eine Sicherung durch den Sicherungsdienst, nämlich 19 virtuelle Maschinen, 6 Blobdienste, 3 Dateifreigaben und 1 Data Lake Storage. 27 davon sind geschützt, 2 sind angehalten. Ob jede notfallrelevante Ressource darunter ist, lässt sich nicht beurteilen, weil die Notfallrelevanz je Ressource nicht erhoben ist | Notfallrelevanz je Ressource nach BAK-87 beibringen, dann die Gegenrechnung wiederholen |
| BAK-29 Sicherung virtueller Maschinen | 18 der 21 virtuellen Maschinen des Bestands sind gesichert. Die 3 ungesicherten sind Arbeitsknoten eines Analysedienstes, deren Lebenszyklus der Dienst und nicht IT-CT führt | Einordnung nach BAK-32 durch das Workload-Team bestätigen |
| BAK-30 Sicherung von Speicherdiensten | 10 der 126 Speicherkonten tragen eine Sicherung in einem Tresor. 116 Konten tragen keine. Ihr Schutz ruht damit allein auf den Mitteln im Konto selbst, die den Verlust des Kontos nicht überdauern | Je Konto entscheiden, ob es fachliche Daten trägt und zu sichern ist, Entscheidung in Abschnitt 5.1 geführt |
| BAK-31 Bewusst nicht gesicherte Ressourcen | Eine dokumentierte Einordnung je Ressourcenklasse besteht nicht. Die 116 ungesicherten Speicherkonten, die 44 Skalierungsgruppen und die 66 verwalteten Datenträger sind damit nicht als bewusst nicht gesichert belegt, sondern allein als nicht gesichert | Einordnung je Ressourcenklasse dokumentieren |
| BAK-33 Abdeckungsgrad | Eine zentrale fortlaufende Auswertung besteht nicht. Die Gegenrechnung dieser Erhebung ist einmalig und nicht fortgeschrieben. Der Sicherungskatalog des Dienstes führt 20 Maschinenobjekte, davon zwei für Maschinen, die es nicht mehr gibt. Wer die Abdeckung aus dem Katalog liest, überschätzt sie um zwei | Auswertung aufbauen, die gegen den Ressourcenbestand und nicht gegen den Sicherungskatalog rechnet. Die zwei verwaisten Katalogeinträge bereinigen |
| BAK-35 Skalierungsgruppen | Keine der 44 Skalierungsgruppen trägt eine Sicherung. Das entspricht dem Sollwert, setzt aber voraus, dass in keiner Gruppe fachliche Daten liegen. Diese Bestätigung liegt nicht vor | Bestätigung durch die Workload-Teams einholen, in Abschnitt 5.1 geführt |

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| BAK-38 Richtlinie je Ressource | Alle 23 geschützten Objekte der Recovery Services Tresore und alle 7 Sicherungsinstanzen der Sicherungstresore sind einer Richtlinie zugeordnet. Eine Ressource ohne Richtlinienzuordnung besteht nicht | Kein Handlungsbedarf aus diesem Befund |
| BAK-39 Herkunft der Richtlinien | 35 Richtlinien bestehen, 28 in den Recovery Services Tresoren und 7 in den Sicherungstresoren. Unter den 28 sind zwei mit dem Dienst mitgelieferte Richtlinien in Gebrauch, die nicht über den Bereitstellungsweg entstanden sind | Ersetzen oder als zentral bestätigte Richtlinie führen, Entscheidung in Abschnitt 5.1 geführt |
| BAK-40 Einheitliche Mindestaufbewahrung | Zwei Aufbewahrungsbilder stehen nebeneinander. Die beiden mitgelieferten Richtlinien halten täglich 30 Tage, die je Maschine angelegten Richtlinien halten täglich 7 Tage. Die Mehrheit der Maschinen liegt damit bei 7 Tagen | Mindestaufbewahrung festlegen und die Richtlinien darauf vereinheitlichen |
| BAK-41 Häufigkeit | Alle Richtlinien für virtuelle Maschinen sichern täglich. Ob der Abstand den tolerierbaren Datenverlust je IT-Service trägt, lässt sich nicht beurteilen, weil dieser Wert je IT-Service nicht vorliegt | Werte nach BAK-86 beibringen, dann je Richtlinie abgleichen |
| BAK-42 Generationen | Bei einer täglichen Aufbewahrung von 7 Tagen stehen 7 Stände zur Verfügung. Eine unbemerkte Veränderung, die älter als 7 Tage ist, ist damit nicht behebbar | Gegen die erwartete Erkennungszeit einer unbemerkten Veränderung prüfen und bei der Festlegung nach BAK-40 berücksichtigen |
| BAK-43 Langfristige Aufbewahrung | Eine wöchentliche, monatliche oder jährliche Aufbewahrung ist in keiner erhobenen Richtlinie erkennbar | Festlegung nach Abschnitt 5.1 treffen |
| BAK-44 Aufbewahrung und Löschpflicht | Nicht belegt, zu prüfen. Die Löschfristen der enthaltenen personenbezogenen Daten liegen je Datenbestand nicht vor, so dass ein Abgleich mit der Aufbewahrung nicht möglich ist | Löschfristen nach BAK-95 beibringen, dann abgleichen. Der Abgleich ist vor der Setzung der Unveränderlichkeit nach BAK-12 zu führen |
| BAK-46 Auswertbarkeit der Aufbewahrung | Teilweise erfüllt. Für die Richtlinien der virtuellen Maschinen ist die Aufbewahrungsdauer auswertbar. Für die 7 Richtlinien der Blob- und Data-Lake-Dienste liegt sie in einer verschachtelten Regelstruktur und ist je Richtlinie einzeln auszulesen | Auswertung auf beide Richtlinienarten erweitern |

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| BAK-56 Wiederherstellung in eine zweite Region | Nicht belegt, zu prüfen. Die Einstellung zur regionsübergreifenden Wiederherstellung ist je Tresor nicht abfragbar | Einstellung je Tresor über den Dienst erheben, Plattformlücke in Abschnitt 5.1 geführt |
| BAK-58 Wiederherstellungstest | Nicht belegt, zu prüfen. Aus den 485 erfassten Aufträgen ist genau ein Wiederherstellungsauftrag ersichtlich. Daraus folgt nicht, dass dieser Auftrag ein Test war, und ebenso nicht, dass im übrigen Zeitraum keiner lief | Verfahren mit Jahresplan, Stichprobe und Dokumentation einrichten, in Abschnitt 5.1 geführt |
| BAK-59 Nachweis des Tests | Nicht belegt, zu prüfen. Folgt aus BAK-58 | Mit BAK-58 zusammen behandeln |
| BAK-61 Zugriffszeit auf die Sicherung | Nicht belegt, zu prüfen. Eine Messung der Wiederherstellungsdauer liegt nicht vor, weil im erfassten Zeitraum genau eine Wiederherstellung lief und deren Dauer nicht erhoben ist | Dauer bei den Wiederherstellungstests nach BAK-58 messen und als Planungswert in Abschnitt 2.2 führen |
| BAK-65 Erfolgskontrolle | Alle 320 erfassten Aufträge der Recovery Services Tresore sind abgeschlossen, ebenso die 164 Sicherungsaufträge und der eine Wiederherstellungsauftrag der Sicherungstresore. Im erfassten Zeitraum ist kein fehlgeschlagener Auftrag enthalten. Der Zeitraum, den diese 485 Aufträge abdecken, ist nicht bestimmbar, weil der Ressourcengraph Aufträge nur begrenzt vorhält | Die Auftragshistorie aus der zentralen Protokollablage und nicht aus der Abfrage des Dienstes nachweisen |
| BAK-66 Alarmierung auf fehlgeschlagene Sicherungen | Nicht belegt, zu prüfen. Die Alarmierung je Tresor ist nicht erhebbar | Einrichten, Plattformlücke in Abschnitt 5.1 geführt |
| BAK-67 Ausgebliebene Sicherung | Nicht belegt, zu prüfen. Ein Signal auf das Fehlen eines erwarteten Laufs ist nicht erhebbar. Die Abfrage zeigt nur die vorhandenen Aufträge und nicht die fehlenden | Mit BAK-66 zusammen einrichten |
| BAK-68 Angehaltene Sicherung | 2 der 23 geschützten Objekte der Recovery Services Tresore sind gestoppt, und 1 der 7 Sicherungsinstanzen der Sicherungstresore ist gestoppt, insgesamt 3. Die beiden gestoppten Maschinenobjekte sind dieselben, deren Maschinen nicht mehr bestehen. Eine Begründung und eine Frist sind zu keinem der drei hinterlegt | Die beiden verwaisten Objekte bereinigen. Für die gestoppte Sicherungsinstanz Begründung und Frist hinterlegen oder die Sicherung fortsetzen |
| BAK-69 Ungesicherte Ressource | Ein Signal auf eine Ressource ohne Sicherung besteht nicht. Die Lücke ist heute allein über eine manuelle Gegenrechnung erkennbar | Mit der Auswertung nach BAK-33 zusammen einrichten |
| BAK-70 Rückfall eines Härtungssollwerts | Nicht belegt, zu prüfen. Ein Signal auf das Abschalten des Löschschutzes, auf die Verkürzung einer Aufbewahrung und auf das Öffnen des öffentlichen Zugangs ist nicht erhebbar | Einrichten. Der Sollwert ist ohne dieses Signal nicht überwacht, weil keiner dieser Eingriffe eine Störung erzeugt |
| BAK-71 Eingriff an der Sicherung | Nicht belegt, zu prüfen. Folgt aus BAK-70. Zusätzlich ist offen, wohin ein solcher Vorgang weitergeleitet wird, solange Familie 16 Security Services, Abschnitt 1 Sollkatalog – Zielkonfiguration nicht besteht | Mit BAK-70 zusammen einrichten |
| BAK-73 Protokollierung der Steuerungsebene | Nicht belegt, zu prüfen. Die Diagnoseeinstellungen der Tresore sind in dieser Erhebung nicht erfasst | Diagnoseeinstellung je Tresor erheben und gegen BAK-75 abgleichen |
| BAK-74 Protokollierung der Aufträge | Teilweise erfüllt. Die Aufträge sind über den Dienst abfragbar, aber nur begrenzt in die Vergangenheit. Ob sie zusätzlich in die zentrale Protokollablage gehen, ist nicht belegt | Mit BAK-73 zusammen erheben |
| BAK-77 Nachweis der Protokollierung | Nicht belegt, zu prüfen. Folgt aus BAK-73 | Mit BAK-73 zusammen erheben |
| BAK-78 Bereitstellung für die Detektion | Nicht belegt, zu prüfen. Weder die Weiterleitung noch ihr Ziel sind erhoben, und das Repository der Sicherheitsüberwachung ist nicht benannt | Nach der Benennung des Repositories erheben, in Abschnitt 5.1 geführt |
| BAK-79 Erzwingung der Sicherungspflicht | Nicht belegt, zu prüfen. Ob die Sicherung über eine Leitplanke erzwungen oder je Ressource von Hand eingerichtet wird, ist nicht erhebbar | Zuweisung der Leitplanken erheben, Plattformlücke in Abschnitt 5.1 geführt |
| BAK-80 Erzwingung der Härtung | Nicht belegt, zu prüfen. Der Befund zu BAK-11 legt nahe, dass keine erzwingende Leitplanke wirkt, weil die Unveränderlichkeit an allen 7 Sicherungstresoren abgeschaltet ist. Eine Leitplanke ist damit aber nicht widerlegt, weil sie auch berichtend zugewiesen sein kann | Zuweisung und Wirkungsmodus erheben |
| BAK-82 Abweichungsbericht | Nicht belegt, zu prüfen. Ein zentraler Bericht über Abweichungen gegen die Sollwerte dieses Briefs besteht nicht | Mit der Auswertung nach BAK-84 zusammen aufbauen |
| BAK-84 Prüfung des Bestands | Diese Erhebung ist die erste Prüfung des Bestands gegen die Sollwerte dieses Briefs. Sie ist einmalig und nicht fortgeschrieben | Die Prüfung wiederkehrend einrichten und ihren Stichtag führen |

Einordnung der Befunde. Zwei Befunde haben Vorrang, und zwar nicht wegen ihrer Zahl, sondern weil sie die Rückfallebene selbst betreffen.

Der erste ist die abgeschaltete Unveränderlichkeit an allen 7 Sicherungstresoren zusammen mit der nicht belegten zweiten Freigabestelle. Beide Mittel wirken gegen denselben Angriff, nämlich gegen einen Eingriff mit Verwaltungsrechten, der nicht die Daten, sondern ihre Sicherung entwertet. Fehlen sie gemeinsam, reicht ein einziges hinreichend berechtigtes Konto, um den Sicherungsbestand einer Umgebung ohne Störung und ohne Signal unbrauchbar zu machen. Die Alarmierung nach BAK-70, die diesen Eingriff sichtbar machen würde, ist ebenfalls nicht belegt. Damit fehlen für dieselbe Angriffsrichtung die Verhinderung, die zweite Freigabe und die Erkennung gleichzeitig.

Der zweite ist die Sicherungsabdeckung der Speicherkonten. 116 von 126 Konten tragen keine Sicherung in einem Tresor. Für sich ist das eine Zahl. Gewichtig wird sie durch zwei weitere Befunde. Zum einen besteht keine Auswertung, die diese Lücke fortlaufend sichtbar macht, so dass sie sich still weiter aufbaut. Zum anderen führt die vereinheitlichte Sicht des Dienstes 329 geschützte Objekte und erzeugt damit den Eindruck einer breiten Abdeckung, während es 29 sind. Eine Lücke, die ein Werkzeug als geschlossen ausweist, wird nicht bearbeitet.

Eine Umgebung tritt an mehreren Prüfpunkten gleichzeitig hervor, nämlich die Entwicklungsstufe einer Umgebung in Sweden Central. Sie trägt den einzigen nur lokal redundanten Tresor und die einzige gestoppte Sicherungsinstanz. Beide Abweichungen betreffen dieselbe Umgebung und sind gemeinsam zu entscheiden.

Die übrigen Befunde verteilen sich breit und sind durch eine einzelne Änderung behebbar, nämlich der eine offene öffentliche Netzzugang, der eine Tresor ohne sprechenden Namen, die zwei verwaisten Katalogeinträge und die zwei mitgelieferten Richtlinien.

Hervorzuheben ist der Umfang des nicht Belegten. 24 der 50 Prüfpunkte tragen den Befund nicht belegt, zu prüfen. Das ist kein Zufall der Methode, sondern eine Eigenschaft des Gegenstands. Der Ressourcengraph zeigt den Bestand der Tresore und ihrer Objekte, nicht aber die Härtung gegen Eingriffe, die Netzanbindung, die Berechtigungen, die Alarmierung und die Frage, ob eine Wiederherstellung überhaupt funktioniert. Genau diese fünf Punkte entscheiden darüber, ob eine Sicherung im Schadensfall trägt. Eine Aussage über die Wirksamkeit der Sicherung ist deshalb aus dem Ressourcengraphen allein nicht zu gewinnen und braucht eine Erhebung über den Dienst selbst und einen Wiederherstellungstest.

## 6. Verfahrensbezogene Vorgaben

| Thema | Vorgabe |
| --- | --- |
| Datensicherungskonzept | Für alle notfallrelevanten IT-Anwendungen liegt ein dokumentiertes Datensicherungskonzept vor, das den maximal tolerierbaren Datenverlust regelt. Es wird bei einer Änderung der Anwendung oder ihrer Datenbestände fortgeschrieben |
| Herleitung aus der Betroffenheitsanalyse | Die maximal tolerierbare Ausfallzeit, die Wiederanlaufzeit und der maximal tolerierbare Datenverlust werden je IT-Service aus der Betroffenheitsanalyse abgeleitet. Eine Stufung nach festen Güteklassen ist nicht vorgesehen |
| Risikoorientierte Festlegung | Umfang, Häufigkeit, Zahl der Generationen, Sicherungsstrategie, Datenträger, Aufbewahrungsort, Aufbewahrungsdauer und Zugriffsberechtigungen werden risikoorientiert bestimmt |
| Überwachung der Ausführung | Die Ausführung der Sicherungen wird überwacht. Eine fehlgeschlagene Sicherung zieht Maßnahmen nach sich, die die Vollständigkeit des Sicherungsbestands wiederherstellen |
| Getrennte Aufbewahrung | Die Sicherungsdaten werden physisch getrennt und redundant an einem entfernten Ort aufbewahrt, mindestens in einem eigenen Brandabschnitt. Der Zugriff auf sie ist hinreichend schnell sicherzustellen |
| Lesbarkeits- und Wiederherstellungstests | Die Lesbarkeit der Sicherungen und die Wiederherstellbarkeit der Daten werden mindestens jährlich und zusätzlich anlassbezogen stichprobenweise geprüft. Das Ergebnis wird dokumentiert |
| Geschäftsfortführung und Wiederanlauf | Für notfallrelevante IT-Anwendungen liegt eine aktuelle Geschäftsfortführungs- und Wiederanlaufplanung vor |
| Freigabe einer Wiederherstellung | Eine Wiederherstellung erfolgt erst nach Freigabe durch den Eigner des betroffenen IT-Assets |
| Störungsbearbeitung | Eine Störung an einem Tresor oder an einer Sicherungsstrecke wird über das zentrale Verfahren der Störungsbearbeitung aufgenommen und bearbeitet. Ein Eingriff in die Sicherung wird zusätzlich als sicherheitsrelevanter Vorgang behandelt |
| Änderungen | Eine Änderung an einem Tresor, an einer Sicherungsrichtlinie oder an der Zuordnung einer Ressource ist eine Änderung an einer produktiven Konfiguration und folgt dem Änderungsverfahren. Eine Verkürzung einer Aufbewahrungsdauer ist nicht umkehrbar und wird nicht als geringfügige Änderung behandelt |
| Schutzbedarfsfeststellung | Der Schutzbedarf der gesicherten Datenbestände wird im Verfahren der Schutzbedarfsfeststellung bestimmt. Eine Sicherung trägt den Schutzbedarf des gesicherten Bestands |
| Aufbewahrung und Löschung | Die Aufbewahrungsdauer einer Sicherung wird gegen die Löschfristen der enthaltenen personenbezogenen Daten geprüft. Eine Löschpflicht endet nicht am Original |
| Drittbezug | Die Leistung wird von einem Dritten bezogen. Die vertraglichen Zusagen zu Verfügbarkeit, Standort der Datenverarbeitung und Nachweisführung sind zu bestätigen. Ersetzt eine Zusage des Dritten eine eigene Anforderung, muss sie prüfbar sein |
| Notfall | Die Sicherungsstrecke und der Wiederherstellungsweg sind Bestandteil der Notfallplanung des jeweiligen IT-Service. Der Ausfall der Wiederherstellbarkeit selbst ist als eigenes Szenario zu betrachten |
| Nachweisführung | Die Erfüllung der Vorgaben dieses Briefs wird mit Stichtag nachgewiesen. Ein Nachweis allein aus der Konfiguration des Bereitstellungswegs genügt nicht, weil er den erklärten und nicht den wirksamen Zustand belegt |

## Anhang: Technische Umsetzungsorte

Dieser Anhang ordnet die Sollwerte der Stelle zu, an der sie technisch umgesetzt werden. Er richtet sich an IT-CT und belegt keinen Ist-Stand.

| Repository | Aufgabe im Zielmodell |
| --- | --- |
| `terraform-azurerm-backup` | Der Recovery Services Tresor für die Sicherung virtueller Maschinen samt Ressourcengruppe, Redundanzstufe und Netzanbindung. Die Netzanbindung ist dort Pflichtangabe, so dass ein Tresor ohne privaten Endpunkt über dieses Modul nicht entsteht |
| `wl-identity`, `wl-shared-services` | Die beiden Aufrufstellen des Sicherungsmoduls im Bestand. Der Zuschnitt nach BAK-03 und die Regionsbindung nach BAK-04 werden hier gesetzt |
| `lz-workloads` | Auslösen der Sicherungsbereitstellung im Workload-Onboarding. Der Durchsetzungsort für die automatisierte Plattformleistung nach Abschnitt 3.2 liegt hier |
| `lz-caf-core` | Leitplanken für die Sicherungspflicht und die Tresorhärtung nach BAK-79 bis BAK-81, Rollendefinitionen für die getrennten Berechtigungen nach BAK-23 und die Richtlinienausnahmen nach BAK-83 |
| `lz-caf-connectivity` | Die privaten Namenszonen und die zentralen privaten Endpunkte, über die die Tresore nach BAK-19 und BAK-20 erreichbar sind |
| `lz-alerting`, `terraform-azurerm-alerts`, `terraform-azurerm-action-group` | Die Standardalarmierung auf fehlgeschlagene, ausgebliebene und angehaltene Sicherungen nach BAK-66 bis BAK-68 und die Empfängerbausteine der Empfängerklassen nach BAK-72 |
| `terraform-azurerm-key-vault` | Der Tresor, in dem der Verschlüsselungsschlüssel nach BAK-48 geführt wird, einschließlich des Löschschutzes nach BAK-49 |
| `lz-workbooks` | Ablage der zentralen Auswertungen zum Abdeckungsgrad nach BAK-33 und zum Härtungszustand nach BAK-17. Durchsetzend ist dieses Repository nicht, weil die Auswertungen über die Oberfläche gepflegt und hier gesichert werden |

Für die Sicherungstresore nach dem neueren Modell ist kein Umsetzungsort im Bereitstellungsweg dokumentiert. Die Sollwerte zu diesem Modell, darunter die Unveränderlichkeit nach BAK-11, der Löschschutz nach BAK-09 und die Redundanzstufe nach BAK-05, haben damit heute keinen benannten Durchsetzungsort. Dieselbe Lage besteht für die zweite Freigabestelle nach BAK-13 und BAK-14 und für die Weiterleitung in die Detektionsumgebung nach BAK-78, weil das Repository der Sicherheitsüberwachung nicht benannt ist. Alle drei Punkte stehen in Abschnitt 5.1.

Für jeden Sollwert dieses Briefs, der nicht in einem dieser Repositories durchgesetzt wird, ist festzulegen, ob er über eine zentrale Leitplanke, über ein Verfahren oder derzeit überhaupt nicht durchgesetzt wird. Ein Sollwert ohne benannten Durchsetzungsort ist eine Absicht und keine Kontrolle.

Repository-Stand: 01.12.2026.

## Nach dem Einfügen in Confluence zu setzende Makros

| Nr. | Makro-Typ | Platzierung, Überschrift im Dokument | Parameter oder Text | Quelle im Markdown |
| --- | --- | --- | --- | --- |
| 1 | Inhaltsverzeichnis | vor 1. Sollkatalog – Zielkonfiguration | Mindeststufe 2, Höchststufe 2, kein Gliederungsformat | — |
