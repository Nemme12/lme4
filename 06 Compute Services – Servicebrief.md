# 06 Compute Services – Servicebrief

*DZ HYP | Servicebeschreibung und technischer Sollkatalog*

Fassung 2.0 – Entwurf | 09.12.2026

| Merkmal | Beschreibung |
| --- | --- |
| Servicefamilie | 06 Compute Services |
| Leistungsprofile | P1 Virtuelle Windows-Server mit ihren verwalteten Datenträgern. P2 Virtuelle Linux-Server mit ihren verwalteten Datenträgern. Zum Service gehören die zentrale Abbildquelle, die Betriebssystemaktualisierung über den Aktualisierungsdienst der Plattform und die Zuordnung zur zentralen Sicherung. Die Knoten eines Kubernetes-Clusters, die über Azure Arc verwalteten Server außerhalb von Azure, die von einem Datendienst selbst erzeugten Rechenknoten und die Sitzungshosts der Arbeitsplatzvirtualisierung gehören zu keinem Profil |
| Service Owner und Ansprechpartner | IT-CT |
| Bereitstellung | Zentral über den Bereitstellungsweg der Plattform, ausgelöst im Workload-Onboarding. Jede Maschine entsteht mit vertrauenswürdigem Start, Verschlüsselung auf dem Host, privater Netzanbindung, Überwachungs- und Schutzagent, Zuordnung zu einem Wartungsfenster und Zuordnung zu einem Sicherungsprofil |
| Standort | Germany West Central ist der Regelstandort. Sweden Central ist für Workloads mit dort zulässigem Datenstandort zugelassen. Eine Maschine und ihre Datenträger liegen immer in derselben Region, und die Region ist nachträglich nicht änderbar |
| Angestrebtes Schutzprofil | T2 · I2 · A2 · V2 · D1 |
| Dokumentstatus | Entwurf |
| Produktstatus | Technischer Angebotsstandard. Eine verbindliche interne Verfügbarkeitszusage besteht nicht, und das Betriebsmodell ist nicht abgestimmt, siehe Abschnitt 5 |
| Reifegrad des Angebots | Angeboten und bisher nicht von einem Workload-Team genutzt. Alle bestehenden Maschinen gehören IT-CT selbst. Die Abbildquelle, die Zonenzuordnung, die Datenträgerredundanz, die Signale und die Wiederherstellungsproben sind nicht erreicht, siehe Abschnitt 5 |

Kurzbeschreibung für den Servicekatalog: Compute Services stellt virtuelle Windows- und Linux-Server für Workloads bereit, die sich nicht über einen Plattform- oder Containerdienst betreiben lassen. Zum Service gehören die Maschine selbst, ihre verwalteten Datenträger, die private Netzanbindung, ein freigegebenes und gehärtetes Betriebssystemabbild, der Schutz auf dem System, die geplante Betriebssystemaktualisierung und die Zuordnung zur zentralen Sicherung. Die Anwendung auf dem System und ihre fachlichen Daten bleiben beim Workload-Team. Ein Rechensystem ist die Betriebsform mit dem größten Eigenanteil der Bank, weil die Verantwortung des Herstellers an der Schnittstelle zum Gastbetriebssystem endet.

Geltungsbereich: Der Brief gilt für eigenständige virtuelle Maschinen und ihre verwalteten Datenträger, für die zentrale Abbildquelle, für die Betriebssystemaktualisierung dieser Maschinen und für die dienstspezifische Ausprägung ihrer Sicherung. Er gilt nicht für die Knoten eines Kubernetes-Clusters und die dafür genutzten Skalierungsgruppen, nicht für die über Azure Arc verwalteten Server außerhalb von Azure, nicht für die Rechenknoten, die ein Datendienst selbst erzeugt und verwaltet, nicht für die Sitzungshosts der Arbeitsplatzvirtualisierung, nicht für den Aufbau des Netzes und seine Filterung, nicht für die Protokollablage und ihre Fristen, nicht für den Tresorbetrieb und die Wiederherstellungsorganisation, nicht für die Entstehung der Identitäten und nicht für die Detektionsinhalte und die Vorfallsbearbeitung. Die Familie stellt ein gehärtetes, überwachtes und gesichertes Rechensystem bereit. Sie stellt keine hochverfügbare Fachanwendung her, weil eine einzelne Maschine bei einem Zonenausfall nicht selbsttätig in einer anderen Zone weiterläuft. Sie pflegt keine Anwendung, sie stellt keine Konsistenz einer Datenbank her und sie hält kein regionales Ausweichverfahren mit vorgehaltener Rechenkapazität vor. Ein Datenbanksystem auf einer virtuellen Maschine ist ein Workload dieser Familie und nicht das verwaltete Datenbankangebot.

Lesehilfe. Die Spalte Zuständigkeit benennt die Stelle, die die Einstellung setzt oder den Dienstbestandteil bereitstellt. Die Spalte Trägt beschreibt einen Beitrag zu T Vertraulichkeit, I Integrität, A Authentizität, V Verfügbarkeit und D Datenschutz. Ein Eintrag D1 bedeutet keine automatische Freigabe personenbezogener Daten. Die Spalte Kennung trägt die stabile Nummer einer Vorgabe, auf die andere Dokumente verweisen. Eine Kennung wird nie neu vergeben. Mit Rechensystem ist eine eigenständige virtuelle Maschine dieser Familie gemeint. Der Hinweis festzulegen kennzeichnet eine inhaltlich offene Vorgabe, deren Entscheidung in Abschnitt 5 steht. Ein Sollwert ohne diesen Hinweis gilt als entschieden. Die Verfügbarkeit einer Azure Policy ist nicht mit ihrer wirksamen Durchsetzung gleichzusetzen. Ein Sollwert beschreibt den Zielzustand und nicht den heutigen Bestand, der Abgleich dazu steht in Abschnitt 5.

## Verhältnis zu den übrigen Steckbriefen

Dieser Brief legt fest, wie ein Rechensystem gebaut, gehärtet, aktualisiert und gesichert wird. Was mit den dabei entstehenden Protokollen, Identitäten, Geheimnissen und Sicherungsdaten geschieht, legen die dafür führenden Familien fest. Für alles, was eine Querschnittsfamilie allgemein regelt, trägt dieser Brief allein die Ausprägung dieses Dienstes und wiederholt die dortigen Sollwerte nicht.

| Thema | Festgelegt in diesem Brief | Festgelegt im anderen Steckbrief |
| --- | --- | --- |
| Netzanbindung und Filterung | Dass ein System privat angebunden ist, keine öffentliche Adresse trägt und keine eigene Filterregel an seiner Netzschnittstelle führt | Adressplanung, Subnetzschnitt und Zuordnung der Sicherheitsgruppen in Familie 05 Networking & Connectivity, Abschnitt 1.4 Segmentierung auf Subnetzebene |
| Erzwungener Pfad und Ausgang | Dass der ausgehende Verkehr die Plattform über den zentralen Ausgangspfad verlässt | Routing, erzwungener Pfad und zentrale Verkehrsfilterung in Familie 05 Networking & Connectivity, Abschnitt 1.3 Routing und erzwungener Pfad |
| Namensauflösung | Dass ein System die zentrale Auflösung nutzt und keine eigenen Auflösungsserver an seiner Netzschnittstelle trägt | Aufbau und Betrieb der hybriden Namensauflösung in Familie 05 Networking & Connectivity, Abschnitt 1.7 Namensauflösung |
| Veröffentlichung einer Anwendung | Dass eine Anwendung auf einem System nur über die freigegebenen Veröffentlichungskomponenten erreichbar wird | Eingehende Veröffentlichung, Web-Firewall und Lastverteilung in Familie 05 Networking & Connectivity, Abschnitt 1.9 Eingehende Veröffentlichung und Lastverteilung |
| Rollen, Befristung und Rezertifizierung | Welche Rollen an einem Rechensystem bestehen und dass Ressourcenverwaltung und Zugang zum Gastbetriebssystem getrennt sind | Entstehung der Identitäten, Vergabeebene, Befristung und Rezertifizierung in Familie 15 Identity & Access Services, Abschnitt 1.5 Rollenmodell, Fachrollen und Vergabeebenen |
| Technische Identität der Maschine | Dass ein System eine vom Dienst getragene Identität nutzt und keine hinterlegten Zugangsdaten führt | Entstehung und Lebenszyklus der technischen Identitäten in Familie 15 Identity & Access Services, Abschnitt 1.8 Technische Identitäten für Azure-Ressourcen |
| Privilegierter Zugangsweg | Dass der administrative Zugang zum Gastbetriebssystem allein über den zentral betriebenen privilegierten Weg läuft | Aufbau und Betrieb des privilegierten Zugangswegs in Familie 15 Identity & Access Services, Abschnitt 1.7 Änderungsweg für produktive Ressourcen |
| Geheimnisse und Zertifikate | Dass auf einem System keine Zugangsdaten abgelegt sind und ein Fund als Sicherheitsereignis behandelt wird | Haltung, Rotation und Bezug eines Geheimnisses in Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.7 Lebenszyklus von Geheimnissen |
| Verschlüsselungsschlüssel der Datenträger | Dass die Datenträger verschlüsselt sind und welche Folge die Schlüsselhoheit für die Wiederherstellbarkeit hat | Haltung, Rotation und Löschschutz eines von der Bank verwalteten Schlüssels in Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.5 Kryptographie und Schlüsselverwaltung |
| Protokollierung und Aufbewahrung | Welche Quellen ein Rechensystem liefert, welche davon der Pflicht unterliegen und an welcher Stelle sie entstehen | Aufnahmepfad, Arbeitsbereichsmodell, Tabellenpläne und Aufbewahrungsfrist in Familie 13 Monitoring & Observability, Abschnitt 1.5 Datenaufnahme, Protokollklassen und Agenten |
| Empfängerklasse und Reaktionsweg | Welcher Empfängerklasse ein Signal dieses Dienstes zugeordnet ist | Die vier Empfängerklassen, ihre Bedeutung und der Zustellweg in Familie 13 Monitoring & Observability, Abschnitt 1.8 Visualisierung, Alarmierung und Betriebsübergabe |
| Tresorbetrieb und Tresorhärtung | Dass die Sicherung einer Maschine in einem Tresor der Plattform liegt, den das Workload-Team nicht verwaltet | Tresorbetrieb, Unveränderlichkeit, zweite Freigabestelle und Netzanbindung des Tresors in Familie 14 Backup & Recovery Services, Abschnitt 1.3 Härtung der Tresore |
| Sicherungsrichtlinie und Aufbewahrung | Dass eine Maschine einem von wenigen standardisierten Profilen zugeordnet ist und welche Datenträger die Sicherung umfasst | Aufbau der Sicherungsrichtlinien, Aufbewahrungsstufen und ihre Pflege in Familie 14 Backup & Recovery Services, Abschnitt 1.6 Sicherungsrichtlinien und Aufbewahrung |
| Ablageort und Redundanz der Sicherungsdaten | Dass die Sicherungsdaten produktiver Systeme eine Rückfallebene außerhalb der Region brauchen | Verschlüsselung, Ablageort und Redundanz der Sicherungsdaten in Familie 14 Backup & Recovery Services, Abschnitt 1.7 Verschlüsselung und Ablageort der Sicherungsdaten |
| Durchführung einer Wiederherstellung | Welche Fehlerbilder dieses Dienstes auf welchem Weg behoben werden | Wiederherstellungsorganisation, Berechtigung und Ablauf in Familie 14 Backup & Recovery Services, Abschnitt 1.8 Wiederherstellung |
| Detektion und Vorfälle | Dass die Sicherheitsereignisse und Befunde der Rechensysteme für die Detektion bereitgestellt und weitergeleitet werden | Detektionsinhalte, Auswahl der Detektionsquellen und Vorfallsbearbeitung in Familie 16 Security Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Knoten eines Kubernetes-Clusters | Dass die Skalierungsgruppen und Datenträger eines Clusters nicht zu dieser Familie gehören | Knotenpools, Knotenabbild, Knotenaktualisierung und Lebenszyklus der Clusterdatenträger in Familie 07 Kubernetes Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Server außerhalb von Azure | Dass dieser Brief allein für Maschinen in Azure gilt | Anbindung, Aktualisierung und Überwachung der über Azure Arc verwalteten Server in Familie 10 Hybrid Server Management, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Selbstverwaltete Rechenknoten eines Datendienstes | Dass solche Knoten keinem Leistungsprofil dieser Familie angehören und als Abweichung geführt werden | Betrieb und Härtung der Clusterknoten eines Datendienstes in Familie 11 Data & Analytics Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Speicher außerhalb der Datenträger | Dass dieser Brief allein die verwalteten Datenträger einer Maschine regelt | Eigenständige Speicherkonten mit Objektspeicher und Dateifreigaben in Familie 01 Storage Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Verwaltetes Datenbankangebot | Dass ein Datenbanksystem auf einer Maschine ein Workload dieser Familie ist | Das verwaltete Datenbankangebot mit dienstinterner Sicherung in Familie 02 Database Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |

## 1. Sollkatalog – Zielkonfiguration

### 1.1 Schutzprofil und Geltungsbereich

| Zielklasse | Bedeutung für den Service | Wesentliche Beiträge des Sollkatalogs |
| --- | --- | --- |
| T2 – Vertraulichkeit hoch | Ein Rechensystem hält die Daten seiner Anwendung im laufenden Betrieb entschlüsselt im Arbeitsspeicher und im Zwischenspeicher. Wer administrativen Zugang zum Gastbetriebssystem hat, liest alles. Eine öffentliche Adresse an der Netzschnittstelle macht diesen Zugang aus dem Internet erreichbar | COM-18 für die fehlende öffentliche Adresse, COM-25 für den privilegierten Zugangsweg, COM-26 für die Verwaltungsports, COM-34 für die nicht abgelegten Geheimnisse |
| I2 – Integrität hoch | Ein System entsteht aus einem Abbild und verändert sich danach durch jede Aktualisierung und jede Anmeldung. Eine unbemerkte Veränderung am Betriebssystem oder an der Startkette ist der Schaden, der sich am längsten hält, weil er keine Störung erzeugt | COM-03 für den vertrauenswürdigen Start, COM-04 für den Nachweis der Startintegrität, COM-06 für die Abbildquelle, COM-66 für die Gastkonfigurationsprüfung |
| A2 – Authentizität hoch | Nachweisbar sein muss, wer an der Azure-Ressource und wer im Gastbetriebssystem gehandelt hat. Das sind zwei getrennte Nachweise aus zwei getrennten Quellen, und ein geteiltes lokales Konto hebt den zweiten auf | COM-27 für die Trennung der Ebenen, COM-30 für die lokalen Konten, COM-84 für die Pflichtquellen, COM-88 für den Zeitbezug |
| V2 – Verfügbarkeit hoch | Eine einzelne Maschine ist kein hochverfügbarer Dienst. Die Plattform heilt den Ausfall eines Hosts selbsttätig, nicht aber den Ausfall einer Zone, ein fehlerhaftes Betriebssystemupdate oder einen Datenverlust. Diese drei deckt allein die Architektur des Workloads und die Sicherung | COM-72 für die Sicherungspflicht, COM-81 für die Wiederherstellungsproben, COM-94 für die Zonenzuordnung, COM-95 für die Redundanz oberhalb der Einzelmaschine |
| D1 – Datenschutzklasse | Ein Rechensystem verarbeitet personenbezogene Inhalte in Betriebssystem-, Anwendungs- und Protokolldaten, auch ohne fachlichen Personenbezug. Die Startdiagnose und ein Arbeitsspeicherabbild können fachliche Inhalte im Klartext enthalten | COM-87 für die erweiterten Quellen, COM-89 für die Startdiagnose, COM-82 für die Sicherung nach der Stilllegung, Abschnitt 6 für den Umgang mit personenbezogenen Daten |

Schutzbedarfsvererbung: Der Schutzbedarf eines Rechensystems folgt der höchsten Klassifizierung der auf ihm verarbeiteten Daten und zusätzlich der Klassifizierung der Systeme, zu denen es eine administrative oder vertrauende Beziehung hat. Ein System mit einer administrativen Funktion für andere Systeme, etwa ein Verzeichnis-, Zertifikats- oder Zugangsverwaltungsdienst, trägt den Schutzbedarf der von ihm verwalteten Umgebung und nicht den der eigenen Datenhaltung. Diese zweite Regel ist die wichtigere, weil sie bei den heute bestehenden Systemen greift. Ein höherer Schutzbedarf als das angebotene Profil verlangt eine eigene Ausgestaltung, und der Weg dazu ist in Abschnitt 5.1 als offener Punkt geführt. Die Datenschutzklasse D1 beschreibt die zulässige Datenklasse und keine eigenständige technische Schutzfunktion.

### 1.2 Ressource, Abbild und Bereitstellung

Der vertrauenswürdige Start bündelt drei Dinge, nämlich den sicheren Start, das virtuelle Sicherheitsmodul und die Prüfung der Startkette. Ein Sollwert, der ihn verlangt, verlangt alle drei. Er setzt eine Maschine der zweiten Generation voraus, und eine Maschine der ersten Generation ist dafür umzustellen.

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| COM-01 | Angebotsgrundsatz | Ein Rechensystem entsteht, wenn der Workload nachweislich nicht über einen freigegebenen Plattform- oder Containerdienst betrieben werden kann. | IT-CT | — |
| COM-02 | Bereitstellung | Ein Rechensystem entsteht über eine versionierte Konfiguration aus dem zentralen Bereitstellungsweg. Jede Änderung an Größe, Datenträgern, Netzanbindung, Erweiterungen und Berechtigungen läuft über denselben Weg mit einer Prüfung durch eine zweite Person. | IT-CT | I2 · A2 |
| COM-03 | Vertrauenswürdiger Start | Ein Rechensystem läuft mit vertrauenswürdigem Start, also mit sicherem Start, mit virtuellem Sicherheitsmodul und mit geprüfter Startkette. | IT-CT | I2 · A2 |
| COM-04 | Nachweis der Startintegrität | Der Nachweis der Startkette wird ausgewertet, so dass eine fehlgeschlagene Prüfung als Sicherheitsereignis erkennbar ist. | IT-CT | I2 · A2 |
| COM-05 | Verschlüsselung auf dem Host | Die Verschlüsselung auf dem Host ist aktiv und erfasst damit auch den temporären Datenträger, den Zwischenspeicher und den Weg zwischen Host und Datenträgerdienst. | IT-CT | T2 |
| COM-06 | Abbildquelle | Ein Rechensystem entsteht aus einer Abbildfassung der zentralen Abbildquelle der Bank und nicht unmittelbar aus einem Herstellerabbild. | IT-CT | I2 |
| COM-07 | Abbildstand | Ein neues Rechensystem entsteht aus der jeweils freigegebenen Abbildfassung. In welcher Frist ein bestehendes System auf eine aktuelle Fassung erneuert wird, ist festzulegen. | IT-CT | I2 |
| COM-08 | Maschinengröße | Die Größe folgt dem benannten Bedarf an Rechenkernen, Arbeitsspeicher und Datenträgerleistung und wird aus einer Liste freigegebener Größen gewählt. Ein produktives System läuft auf einer Größe mit vorhersagbarer Leistung und nicht auf einer verbrauchsgesteuerten Größe. | IT-CT | V2 |
| COM-09 | Kapazitätsklasse | Ein produktives Rechensystem nutzt regulär zugesagte Kapazität. Jederzeit entziehbare Kapazität bleibt den nicht produktiven Umgebungsstufen vorbehalten. | IT-CT | V2 |
| COM-10 | Zugelassene Erweiterungen | Auf einem Rechensystem laufen allein die für Überwachung, Schutz, Konfigurationsprüfung und Verzeichnisanbindung erforderlichen freigegebenen Erweiterungen. | IT-CT | I2 · T2 |
| COM-11 | Nachführung der Erweiterungen | Eine Erweiterung bezieht ihre Nebenfassungen über die automatische Nachführung durch die Plattform, so dass kein Stand von Hand nachzuziehen ist. | IT-CT | I2 |
| COM-12 | Benennung | Der Name eines Rechensystems nennt seinen Workload, seine Komponente, seine Umgebungsstufe und seine Region. Die Netzschnittstelle, die Datenträger und die Ressourcengruppe folgen demselben Aufbau. | IT-CT | I2 |
| COM-13 | Kennzeichnung | Ein Rechensystem trägt die Kennzeichen für Kostenstelle, Eigner, Team, Workload, Umgebungsstufe, Bezug zur Konfigurationsdatenbank und Klassifizierung. Das Kennzeichen der Klassifizierung trägt die nach Abschnitt 1.1 abgeleitete Klasse. | IT-CT | T2 · D1 |
| COM-14 | Umgebungstrennung | Entwicklungs-, Test- und Produktionssysteme liegen in getrennten Abonnements und getrennten Netzen. Ein produktives Betriebsprofil gilt allein für Systeme der produktiven Umgebungsstufe. | IT-CT | T2 · I2 |
| COM-15 | Sperre gegen Löschen | Ein produktives Rechensystem, seine Datenträger und die Abbildquelle tragen eine Sperre, die ihre versehentliche Löschung verhindert. | IT-CT | V2 · I2 |
| COM-16 | Stilllegung | Ein Rechensystem wird erst entfernt, wenn Datenlöschung, Widerruf der Zugänge, Aufbewahrungsfrist der Sicherungen, Austrag aus der Konfigurationsdatenbank und Entfernung verwaister Datenträger und Momentaufnahmen abgeschlossen sind. | IT-CT | T2 · D1 |

Abgrenzung: Der Hersteller stellt Rechenkapazität, Hypervisor, Firmware und die Sicherheitsfunktionen der Plattform bereit und startet eine Maschine nach dem Ausfall ihres Hosts selbsttätig auf gesunder Hardware neu. Die Sicherheit des Gastbetriebssystems und der darauf laufenden Anwendungen liegt nicht beim Hersteller. Diese Grenze unterscheidet die Familie von jedem verwalteten Plattformdienst und ist der Grund für den Angebotsgrundsatz nach COM-01. Die Begründung, warum ein Plattformdienst nicht trägt, bringt das Workload-Team nach COM-121 bei.

### 1.3 Netzanbindung und administrative Erreichbarkeit

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| COM-17 | Netzanbindung | Ein Rechensystem liegt im freigegebenen Subnetz des für seinen Workload vorgesehenen Netzes und trägt eine feste private Adresse. | IT-CT | T2 · V2 |
| COM-18 | Öffentliche Adressierung | Ein Rechensystem trägt an keiner seiner Netzschnittstellen eine öffentliche Adresse. | IT-CT | T2 |
| COM-19 | Ausgehender Pfad | Der ausgehende Verkehr eines Rechensystems verlässt die Plattform über den zentralen Ausgangspfad und nicht über einen eigenen Weg. | IT-CT | T2 |
| COM-20 | Ort der Filterung | Die Filterung des ein- und ausgehenden Verkehrs liegt am Subnetz und an der zentralen Filterung. Ein Rechensystem trägt keine eigene Filterregel an seiner Netzschnittstelle. | IT-CT | T2 |
| COM-21 | Namensauflösung | Ein Rechensystem nutzt die zentrale Namensauflösung der Plattform und trägt keine eigenen Auflösungsserver an seiner Netzschnittstelle. | IT-CT | T2 · V2 |
| COM-22 | Weiterleitung von Verkehr | Die Weiterleitung von Verkehr an der Netzschnittstelle ist abgeschaltet. Ein System mit einer Routing- oder Filterfunktion erhält sie einzeln begründet und befristet. | IT-CT | T2 |
| COM-23 | Beschleunigte Netzanbindung | Für ein System mit einer unterstützten Größe und einem Durchsatz- oder Laufzeitbedarf ist die beschleunigte Netzanbindung aktiv. | IT-CT | V2 |
| COM-24 | Administrativer Zugang | Der administrative Zugang zum Gastbetriebssystem läuft allein über den zentral betriebenen privilegierten Zugangsweg mit Aufzeichnung der Sitzung und Abruf des Kennworts. | IT-CT | T2 · A2 |
| COM-25 | Kein unmittelbarer Fernzugang | Ein unmittelbarer Fernzugang auf die Verwaltungsports eines Rechensystems aus einem Arbeitsplatznetz besteht nicht. | IT-CT | T2 |
| COM-26 | Veröffentlichung einer Anwendung | Eine Anwendung auf einem Rechensystem wird allein über die freigegebenen Veröffentlichungskomponenten erreichbar gemacht und nicht unmittelbar am System. | IT-CT | T2 |

Abgrenzung: Der private Netzpfad schützt nicht gegen einen Angriff über eine veröffentlichte Anwendung und nicht gegen eine Bewegung innerhalb desselben Subnetzes. Die Trennung zwischen Systemen unterschiedlicher Vertrauensstufe entsteht über den Subnetzschnitt in Familie 05 Networking & Connectivity, Abschnitt 1.4 Segmentierung auf Subnetzebene und nicht über eine Einstellung am Rechensystem. Eine fehlende öffentliche Adresse nach COM-18 ist keine Aussage darüber, ob das System aus dem Unternehmensnetz erreichbar ist, weil die hybride Anbindung einen eigenen Weg bildet.

### 1.4 Identitäten, Berechtigungen und Geheimnisse

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| COM-27 | Trennung der Ebenen | Die Verwaltung der Azure-Ressource und die Administration im Gastbetriebssystem sind getrennte Berechtigungen. Eine Rolle auf der Ressource gewährt keinen Zugang zum Gastbetriebssystem. | IT-CT | T2 · A2 |
| COM-28 | Rollen auf der Ressource | Verwaltende Rechte auf einem Rechensystem hält allein die Bereitstellungsidentität. Das Workload-Team erhält über eine zentral bereitgestellte Gruppe ausschließlich lesende Rechte auf die Ressource. | IT-CT | T2 |
| COM-29 | Zugang zum Betriebssystem | Ein administrativer Zugang im Gastbetriebssystem ist personenbezogen und wird befristet und genehmigt aktiviert. Die dafür genutzten Kennungen und Kennwörter führt die zentrale Zugangsverwaltung. | IT-CT | T2 · A2 |
| COM-30 | Lokale Konten | Ein Rechensystem führt kein dauerhaft nutzbares geteiltes lokales Konto. Ein unvermeidbares lokales Notfallkonto liegt in der zentralen Zugangsverwaltung, und seine Nutzung erzeugt ein Protokollereignis. | IT-CT | T2 · A2 |
| COM-31 | Anmeldung mit Kennwort | Die kennwortbasierte Anmeldung am Dienst für den Fernzugang ist abgeschaltet. Die Anmeldung erfolgt über einen Schlüssel oder über die zentrale Zugangsverwaltung. | IT-CT | T2 · A2 |
| COM-32 | Verzeichnisanbindung | Ein Rechensystem, das eine Verzeichnisanbindung benötigt, ist nach dem freigegebenen Profil angebunden, und die Anbindung wird im Betrieb überwacht. | IT-CT | A2 |
| COM-33 | Technische Identität | Ein Rechensystem trägt eine vom Dienst selbst getragene Identität und nutzt sie für jeden Zugriff auf einen Azure-Dienst. Eine Anwendungsregistrierung mit eigenen Zugangsdaten tritt allein dort auf, wo der Zielweg eine solche Identität nicht annimmt. | IT-CT | T2 · A2 |
| COM-34 | Geheimnisse auf dem System | Auf einem Rechensystem liegt kein Kennwort, kein Zugriffsschlüssel, kein privater Schlüssel und kein Token im Dateisystem, in einem Startskript oder in einer Aufgabenplanung. | IT-CT | T2 |
| COM-35 | Fund eines Geheimnisses | Ein auf einem Rechensystem gefundenes Geheimnis wird als Sicherheitsereignis behandelt, gesperrt und ersetzt, und seine Ursache wird abgestellt. | IT-CT | T2 · A2 |
| COM-36 | Geheimnisse im Bereitstellungsweg | Ein Zugangsdatum für die Erstinbetriebnahme entsteht im Bereitstellungsweg nicht im Klartext und wird nicht im Zustandsspeicher der Konfiguration abgelegt. | IT-CT | T2 |

Abgrenzung: Die Entstehung der Identitäten und Gruppen, die Vergabeebene einer Rollenzuweisung, ihre Befristung und ihre Rezertifizierung stehen in Familie 15 Identity & Access Services, Abschnitt 1.5 Rollenmodell, Fachrollen und Vergabeebenen. Der Aufbau und der Betrieb des privilegierten Zugangswegs stehen in Familie 15 Identity & Access Services, Abschnitt 1.7 Änderungsweg für produktive Ressourcen. Die Haltung und die Rotation eines Geheimnisses stehen in Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.7 Lebenszyklus von Geheimnissen. Der Bezug eines Geheimnisses zur Laufzeit über die technische Identität der Maschine ist Beitrag des Workload-Teams nach COM-131. Die Vorfallsbearbeitung nach einem Fund steht in Familie 16 Security Services, Abschnitt 1 Sollkatalog – Zielkonfiguration.

### 1.5 Datenträger und Verschlüsselung

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| COM-37 | Datenträgerart | Der Betriebssystemdatenträger und jeder Datendatenträger eines Rechensystems ist ein von der Plattform verwalteter Datenträger. Ein nicht verwalteter Datenträger und eine virtuelle Festplatte in einem Speicherkonto treten nicht auf. | IT-CT | I2 · V2 |
| COM-38 | Datenträgerklasse | Ein produktives Rechensystem nutzt Datenträger der Festkörperklasse. Welche Leistungsstufe für ein produktives Einzelsystem verlangt ist, ist festzulegen, weil der Hersteller den höheren Verfügbarkeitswert einer Einzelmaschine an die höhere Stufe bindet. | IT-CT | V2 |
| COM-39 | Redundanz der Ablage | Der Datenträger eines produktiven Rechensystems ist zonenredundant abgelegt, soweit Klasse und Region das annehmen, so dass die Daten den Ausfall einer Zone überdauern. | IT-CT | V2 · I2 |
| COM-40 | Verschlüsselung im Ruhezustand | Die Daten eines Datenträgers sind im Ruhezustand verschlüsselt. | IT-CT | T2 · D1 |
| COM-41 | Schlüsselhoheit | Für welche Schutzbedarfsklasse ein von der Bank verwalteter Schlüssel verlangt ist, ist festzulegen. Liegt die Schlüsselhoheit bei der Bank, ist der Verlust des Schlüssels dem Verlust der Daten gleichzusetzen. | IT-CT | T2 · V2 |
| COM-42 | Netzzugriff auf einen Datenträger | Der Netzzugriff auf einen Datenträger ist gesperrt und der öffentliche Zugriff abgeschaltet. | IT-CT | T2 |
| COM-43 | Export eines Datenträgers | Ein Export erfolgt allein über einen befristet erteilten privaten Zugriffspfad und nicht über einen offenen Weg. | IT-CT | T2 · D1 |
| COM-44 | Eigene Datenträger für Daten | Ein Rechensystem erhält für Anwendungs- und Fachdaten eigene Datenträger, so dass diese Daten nicht auf dem Betriebssystemdatenträger liegen. | IT-CT | I2 · V2 |
| COM-45 | Temporärer Datenträger | Der temporäre Datenträger nimmt keine Daten auf, die einen Neustart überdauern müssen, weil er nicht dauerhaft ist und nicht Teil einer Sicherung. | IT-CT | I2 |
| COM-46 | Kapazität und Leistung | Belegung, Durchsatz und Zugriffsrate der Datenträger werden ausgewertet, und eine Erweiterung erfolgt vor dem Erreichen der Grenze. | IT-CT | V2 |
| COM-47 | Momentaufnahmen | Eine Momentaufnahme entsteht allein anlassbezogen, trägt einen benannten Verantwortlichen und ein Verfallsdatum und wird nach dem Anlass entfernt. | IT-CT | I2 · T2 |
| COM-48 | Verwaiste Datenträger | Ein nicht mehr zugeordneter Datenträger wird nach dem Stilllegungsverfahren entfernt. Bis dahin unterliegt er denselben Vorgaben wie ein zugeordneter Datenträger. | IT-CT | T2 · D1 |

Abgrenzung: Die Verschlüsselung im Ruhezustand schützt gegen den Zugriff auf die Speicherebene und nicht gegen einen Zugriff über das laufende Betriebssystem, weil dieses die Daten entschlüsselt liest. Sie ersetzt deshalb keine der Festlegungen des Abschnitts 1.4. Ein zonenredundanter Datenträger hält die Daten beim Zonenausfall verfügbar, startet die Maschine aber nicht in einer anderen Zone. Die Haltung, die Rotation und der Löschschutz eines von der Bank verwalteten Schlüssels stehen in Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.5 Kryptographie und Schlüsselverwaltung. Eine Momentaufnahme nach COM-47 ist keine Sicherung, weil sie neben der Maschine liegt und mit ihrer Ressourcengruppe verloren geht. Die Ablage der Fachdaten auf den dafür bereitgestellten Datenträgern ist Beitrag des Workload-Teams nach COM-132.

### 1.6 Betriebssystemaktualisierung

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| COM-49 | Aktualisierungsdienst | Die Betriebssystemaktualisierung aller Rechensysteme läuft über den Aktualisierungsdienst der Plattform. Ein zweiter Aktualisierungsweg im Gastbetriebssystem besteht nicht. | IT-CT | I2 · V2 |
| COM-50 | Steuerung der Aktualisierung | Jedes Rechensystem ist so gestellt, dass die Plattform eine Aktualisierung allein innerhalb des vom Betrieb gesetzten Wartungsfensters ausführt und nicht nach eigener Wahl. | IT-CT | I2 · V2 |
| COM-51 | Wiederkehrende Bewertung | Die wiederkehrende Bewertung des Aktualisierungsstands ist auf jedem Rechensystem aktiv und liefert den Nachweis über die offenen Aktualisierungen. | IT-CT | I2 · A2 |
| COM-52 | Wartungsfenster | Ein Rechensystem ist einem gemeinsamen Wartungsfenster seiner Umgebungsstufe und seiner Betriebsklasse zugeordnet und trägt kein eigenes Fenster. | IT-CT | I2 · V2 |
| COM-53 | Zeitzone der Fenster | Ein Wartungsfenster ist in der örtlichen Zeitzone gepflegt, so dass es ohne Umrechnung zum Betriebskalender passt und über den Zeitumstellungswechsel hinweg an derselben Tageszeit liegt. | IT-CT | I2 |
| COM-54 | Aktualisierungsklassen | Für ein Windows-System sind kritische Aktualisierungen, Sicherheitsaktualisierungen, Updates, Definitionsupdates und Updatesammlungen eingeschlossen. Für ein Linux-System sind kritische Aktualisierungen, Sicherheitsaktualisierungen und die übrigen Paketaktualisierungen eingeschlossen. | IT-CT | I2 |
| COM-55 | Neustart im Fenster | Ein Neustart erfolgt innerhalb des Wartungsfensters, sobald die Aktualisierung ihn verlangt. | IT-CT | V2 · I2 |
| COM-56 | Fristen je Einstufung | Welche Frist eine Aktualisierung je Einstufung nach ihrer Veröffentlichung trägt, ist festzulegen. Der Nachweis der Einhaltung entsteht aus der wiederkehrenden Bewertung. | IT-CT | I2 |
| COM-57 | Aussetzung der Aktualisierung | Eine Aussetzung der Aktualisierung ist begründet, befristet, genehmigt und mit einer Ersatzmaßnahme versehen. | IT-CT | I2 |
| COM-58 | Nachgelagerte Prüfung | Nach einem Wartungslauf wird der Erfolg je System geprüft. Ein fehlgeschlagener Lauf wird im nächsten Fenster nachgeholt oder einzeln behoben. | IT-CT | V2 · I2 |
| COM-59 | Verteilte Fenster | Systeme, die dieselbe Funktion redundant erbringen, liegen in unterschiedlichen Wartungsfenstern, so dass sie nicht gleichzeitig neu starten. | IT-CT | V2 |
| COM-60 | Anwendungskomponenten | Die Aktualisierung der auf einem System installierten Anwendungen, Laufzeitumgebungen und Bibliotheken erfolgt im Wartungsfenster des Systems oder in einem eigenen abgestimmten Fenster. | Workload-Team | I2 |

Abgrenzung: Der Aktualisierungsdienst erfasst das Betriebssystem und die vom Paketverwalter geführten Komponenten. Eine Anwendung außerhalb des Paketverwalters, eine eigene Laufzeitumgebung und der Inhalt eines Containers erreicht er nicht, und das ist der Grund für COM-60. Eine Verlagerung eines Systems in eine andere Ressourcengruppe oder in ein anderes Abonnement löst die Zuordnung zum Wartungsfenster, so dass sie danach neu zu setzen ist. Die zulässige Unterbrechung und die Freigabe des Fensters bringt das Workload-Team nach COM-134 bei.

### 1.7 Schadsoftwareschutz, Schwachstellen und Gastkonfiguration

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| COM-61 | Serverschutzplan | Jedes Abonnement mit Rechensystemen ist mit der erweiterten Ausbaustufe des Serverschutzes belegt, einschließlich der Datenträgerprüfung ohne Agent. | IT-CT | T2 · I2 |
| COM-62 | Endpunktschutz | Auf jedem Rechensystem läuft die Endpunktschutzlösung mit aktivem Echtzeitschutz. | IT-CT | T2 · I2 |
| COM-63 | Zustand des Endpunktschutzes | Das Alter der Erkennungsdaten und der Abstand zur letzten vollständigen Prüfung werden ausgewertet. Welche Grenzwerte dabei gelten, ist festzulegen. | IT-CT | T2 · I2 |
| COM-64 | Schadsoftwareschutz auf Windows-Systemen | Auf einem Windows-System ist zusätzlich der Schadsoftwareschutz der Plattform aktiv und bezieht seine Aktualisierungen selbsttätig. | IT-CT | T2 · I2 |
| COM-65 | Schwachstellenbewertung | Jedes Rechensystem wird fortlaufend auf Schwachstellen im Betriebssystem und in der installierten Software bewertet. Ein Befund wird nach seiner Einstufung mit Frist verfolgt und bis zum Abschluss nachgehalten. | IT-CT | I2 |
| COM-66 | Gastkonfigurationsprüfung | Auf jedem Rechensystem ist die Gastkonfigurationsprüfung eingerichtet und bewertet die Härtung des Betriebssystems, die Verschlüsselungseinstellungen und die zugelassenen Übertragungsprotokolle. | IT-CT | I2 · T2 |
| COM-67 | Härtungsbaseline | Welche Härtungsbaseline je Betriebssystem gilt und wie sie zum bezogenen Abbild passt, ist festzulegen. Ohne eine benannte Baseline ist die Prüfung nach COM-66 inhaltlich nicht bestimmt. | IT-CT | I2 · T2 |
| COM-68 | Überwachung der Dateiintegrität | Auf einem Rechensystem mit einer administrativen Funktion für andere Systeme ist die Überwachung der Integrität von Systemdateien, Konfigurationsspeicher und sicherheitsrelevanten Verzeichnissen aktiv. | IT-CT | I2 · A2 |
| COM-69 | Firewall im Gastbetriebssystem | Die Firewall im Gastbetriebssystem ist aktiv und lässt allein die für die Funktion des Systems benötigten Verbindungen zu. | IT-CT | T2 |
| COM-70 | Minimierung | Auf einem Rechensystem laufen allein die für seine Funktion benötigten Dienste und Rollen. Ein Browser und ein Werkzeug für den interaktiven Arbeitsplatz gehören nicht zum Serverprofil. | IT-CT | T2 · I2 |
| COM-71 | Bereitstellung für die Detektion | Die Sicherheitsereignisse und Befunde der Rechensysteme stehen der Sicherheitsüberwachung zur Auswertung bereit und werden ihr zugeleitet. | IT-CT | A2 · T2 |

Abgrenzung: Die Datenträgerprüfung ohne Agent findet Schwachstellen und abgelegte Geheimnisse, ohne auf dem System zu laufen. Sie ersetzt den Echtzeitschutz nicht, weil sie in Abständen und nicht beim Zugriff prüft. Ein Befund der Gastkonfigurationsprüfung entsteht allein dort, wo die Prüfung eingerichtet ist. Ein System ohne eingerichtete Prüfung erzeugt deshalb weder einen Nachweis der Einhaltung noch einen Befund, und sein Zustand ist nicht besser, sondern unbekannt. Das ist bei der Lesung des Abschnitts 5.2 zu beachten. Die Detektionsinhalte, die Auswahl der Detektionsquellen und die Vorfallsbearbeitung stehen in Familie 16 Security Services, Abschnitt 1 Sollkatalog – Zielkonfiguration.

### 1.8 Sicherung und Wiederherstellung

Dieser Abschnitt legt allein die Ausprägung für Rechensysteme fest. Der Tresorbetrieb, die Härtung der Tresore, der Aufbau der Sicherungsrichtlinien und die Wiederherstellungsorganisation stehen in Familie 14 Backup & Recovery Services, Abschnitt 1 Sollkatalog – Zielkonfiguration.

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| COM-72 | Sicherungspflicht | Jedes produktive Rechensystem ist gesichert. | IT-CT | I2 · V2 |
| COM-73 | Zeitpunkt der Zuordnung | Die Zuordnung zur Sicherung entsteht mit der Bereitstellung des Systems und nicht in einem nachgelagerten Schritt. | IT-CT | I2 · V2 |
| COM-74 | Zuordnung zu einem Profil | Ein Rechensystem ist einem von wenigen standardisierten Sicherungsprofilen zugeordnet und trägt kein eigenes Profil. | IT-CT | I2 · V2 |
| COM-75 | Frequenz | Ein produktives Rechensystem erhält täglich einen Sicherungspunkt. Ein System mit einem engeren Wiederherstellungspunktziel erhält mehrere Punkte am Tag. | IT-CT | V2 |
| COM-76 | Aufbewahrung | Die Aufbewahrung folgt dem zugeordneten Profil und leitet sich aus den Nachweis- und Löschpflichten des Workloads ab und nicht aus einem technischen Richtwert. | IT-CT | A2 · D1 |
| COM-77 | Sofortwiederherstellung | Die jüngsten Sicherungspunkte werden zusätzlich neben der Maschine gehalten, so dass eine Wiederherstellung aus ihnen ohne Datenbewegung gelingt. | IT-CT | V2 |
| COM-78 | Anwendungskonsistenz | Ein Rechensystem mit einer Datenbank oder einem transaktionalen Dienst wird anwendungskonsistent gesichert, so dass der Sicherungspunkt einen in sich schlüssigen Zustand trägt. | IT-CT | I2 |
| COM-79 | Anwendungseigene Sicherung | Trägt die Anwendung die anwendungskonsistente Sicherung nicht, ergänzt das Workload-Team eine anwendungseigene Sicherung. | Workload-Team | I2 |
| COM-80 | Umfang der Sicherung | Der Betriebssystemdatenträger und jeder Datenträger mit dauerhaften Daten sind in der Sicherung enthalten. Ein Datenträger mit reinen Zwischenergebnissen wird ausdrücklich ausgenommen. | IT-CT | I2 · V2 |
| COM-81 | Wiederherstellungsproben | Die Wiederherstellung wird in festem Rhythmus geprobt, getrennt für eine ganze Maschine, für einen einzelnen Datenträger und für eine einzelne Datei. Das Ergebnis wird festgehalten. | IT-CT | V2 · I2 |
| COM-82 | Sicherung nach der Stilllegung | Nach der Stilllegung eines Systems bleiben die Sicherungsdaten bis zum Ablauf ihrer Aufbewahrungsfrist erhalten und werden danach gelöscht. | IT-CT | A2 · D1 |

Abgrenzung: Der erreichbare Wiederherstellungspunkt ergibt sich aus dem letzten erfolgreich abgeschlossenen Sicherungslauf. Bei täglicher Sicherung kann der Datenverlust einen Tag betragen. Die Wiederherstellung einer Maschine stellt den Systemzustand wieder her und nicht die Funktionsfähigkeit der Fachanwendung, deren Abnahme beim Workload-Team nach COM-136 liegt. Der Tresorbetrieb, die Unveränderlichkeit der Sicherungspunkte, die zweite Freigabestelle für einen kritischen Eingriff und die Netzanbindung des Tresors stehen in Familie 14 Backup & Recovery Services, Abschnitt 1.3 Härtung der Tresore. Der Aufbau der Richtlinien und die Aufbewahrungsstufen stehen in Familie 14 Backup & Recovery Services, Abschnitt 1.6 Sicherungsrichtlinien und Aufbewahrung. Die Redundanz der Sicherungsdaten und die Wiederherstellung in eine andere Region stehen in Familie 14 Backup & Recovery Services, Abschnitt 1.7 Verschlüsselung und Ablageort der Sicherungsdaten. Eine Sicherung über den Tresor erfasst einen Datenträger allein über die Maschine. Ein Datenträger ohne zugeordnete Maschine ist deshalb nicht gesichert, und das ist der Grund für COM-48.

### 1.9 Protokollierung und Metriken

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| COM-83 | Aufnahmeweg | Auf jedem Rechensystem läuft der Überwachungsagent und ist einer zentral gepflegten Aufnahmeregel seiner Betriebssystemfamilie zugeordnet. | IT-CT | A2 · V2 |
| COM-84 | Pflichtquellen | Zur Pflicht gehören die Sicherheits- und Anmeldeereignisse des Betriebssystems, die Ereignisse der Rechteerhöhung, die Ereignisse des Schadsoftwareschutzes, die Ergebnisse der Aktualisierungsbewertung und die Zustandsereignisse einschließlich Neustart und unerwarteter Beendigung. | IT-CT | A2 · I2 |
| COM-85 | Betriebsquellen | Zur Betriebsklasse gehören die Messwerte für Rechenlast, Arbeitsspeicher, Datenträgerbelegung und Datenträgerdurchsatz sowie die Systemprotokolle für die Fehleranalyse. | IT-CT | V2 |
| COM-86 | Ausgewertete Metriken | Rechenlast, Arbeitsspeicher, Datenträgerbelegung, Datenträgerdurchsatz und die Erreichbarkeit eines Rechensystems werden ausgewertet. | IT-CT | V2 |
| COM-87 | Erweiterte Quellen | Die ausführliche Befehls- und Skriptprotokollierung und die Protokollierung von Dateizugriffen laufen auf einem System mit administrativer Funktion dauerhaft und auf den übrigen Systemen allein bedarfsbezogen und befristet. | IT-CT | A2 · D1 |
| COM-88 | Zeitbezug | Ein Rechensystem bezieht seine Zeit aus der bankweit vorgegebenen Quelle, und die Abweichung wird ausgewertet. | IT-CT | A2 · I2 |
| COM-89 | Startdiagnose | Die Startdiagnose ist mit herstellerverwalteter Ablage aktiv, so dass ein nicht startendes System ohne eigenes Speicherkonto analysierbar bleibt. | IT-CT | V2 |
| COM-90 | Keine Ressourcenprotokolle der Maschine | Die Ressource einer virtuellen Maschine liefert keine Ressourcenprotokolle über eine Diagnoseeinstellung. Der Nachweis über einen Vorgang an der Ressource entsteht aus der zentralen Vorgangsprotokollierung, der Nachweis über einen Vorgang im System aus den Quellen des Betriebssystems. | IT-CT | A2 |

Abgrenzung: Der Aufnahmepfad, das Arbeitsbereichsmodell, die Tabellenpläne und die Aufbewahrungsfrist stehen in Familie 13 Monitoring & Observability, Abschnitt 1.5 Datenaufnahme, Protokollklassen und Agenten. Dieser Brief legt allein fest, welche Quellen dieser Dienst liefert und welche davon der Pflicht unterliegen. COM-90 ist kein Verzicht, sondern eine Feststellung über den Dienst. Eine virtuelle Maschine bietet an ihrer Ressource keine Protokollkategorie an, weshalb die Nachweise über die Ressource und über das System aus zwei getrennten Quellen stammen und ein Nachweis über eine Handlung im Gastbetriebssystem nicht aus der Vorgangsprotokollierung zu führen ist. Die ausführliche Befehlsprotokollierung nach COM-87 erhöht das aufgenommene Volumen deutlich, und die Kosten dafür entstehen in der zentralen Protokollablage und nicht in diesem Service.

### 1.10 Alarmierung

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| COM-91 | Einrichtung der Signale | Für jedes Signal der nachfolgenden Tabelle besteht eine Regel, die bei Eintritt des Ereignisses auslöst. | IT-CT | V2 · I2 |
| COM-92 | Empfängerklasse je Signal | Jedes Signal dieser Familie ist genau einer Empfängerklasse zugeordnet, und die Zuordnung ist begründet. | IT-CT | V2 |
| COM-93 | Voraussetzung der systemnahen Signale | Ein Signal auf einen Zustand im Gastbetriebssystem setzt den Überwachungsagenten nach COM-83 voraus und ist ohne ihn nicht einrichtbar. | IT-CT | V2 · A2 |

| Signal | Auslöser | Empfängerklasse | Begründung der Einordnung |
| --- | --- | --- | --- |
| Ausfall eines produktiven Rechensystems | Ein System meldet über einen festgelegten Zeitraum kein Lebenszeichen | Sofortreaktion | Die Anwendung auf dem System ist in diesem Zustand nicht arbeitsfähig, und der Zustand hält an, solange er nicht beendet wird |
| Unerwartete Beendigung oder Löschung | Die Vorgangsprotokollierung zeigt ein Beenden, Freigeben oder Löschen eines produktiven Systems ohne zugehörige Änderungsfreigabe | Sofortreaktion | Eine Löschung nimmt die Datenträger mit, und das Zeitfenster für einen Abbruch ist kurz |
| Rückfall eines Härtungssollwerts | Der vertrauenswürdige Start, die Verschlüsselung auf dem Host, die Sperre des Netzzugriffs auf einen Datenträger, die Steuerung der Aktualisierung oder die Sperre gegen Löschen eines produktiven Systems wird geändert | Sofortreaktion | Die Änderung hebt eine tragende Schutzwirkung auf, und sie geschieht nicht versehentlich |
| Öffentliche Adressierung eines Rechensystems | Eine Netzschnittstelle eines Rechensystems erhält eine öffentliche Adresse | Sofortreaktion | Das System ist damit aus dem Internet erreichbar, und der Zustand hält an, solange er nicht beendet wird |
| Fehlgeschlagene Sicherung | Ein Sicherungsauftrag endet mit Fehler oder ein geplanter Lauf bleibt aus | Bereitschaft | Der Wiederherstellungspunkt wächst mit jedem ausgefallenen Lauf, die Wirkung tritt aber erst im Schadensfall ein |
| Fund von Zugangsdaten auf einem System | Die Datenträgerprüfung meldet einen Schlüssel, ein Zertifikat oder einen Zugriffsschlüssel im Dateisystem | Bereitschaft | Das gefundene Geheimnis ist zu sperren und zu ersetzen, und beides verlangt den Eigner des betroffenen Zielsystems |
| Ausfall des Schadsoftwareschutzes | Der Echtzeitschutz ist abgeschaltet, die Erkennungsdaten sind veraltet oder die letzte vollständige Prüfung liegt zu lange zurück | Bereitschaft | Das System läuft in diesem Zustand ohne Schutz weiter, und der Zustand ist von außen nicht erkennbar |
| Erschöpfter Datenträgerplatz | Der freie Platz eines Datenträgers unterschreitet einen festgelegten Anteil | Bereitschaft | Ein vollständig belegter Datenträger beendet den Schreibzugriff der Anwendung, das Erreichen kündigt sich aber über Stunden an |
| Fehlgeschlagener Wartungslauf | Ein geplanter Aktualisierungslauf endet mit Fehler oder erreicht nicht alle zugeordneten Systeme | Arbeitstag | Der Lauf wird im nächsten Fenster nachgeholt, so dass eine Reaktion am Arbeitstag genügt |
| Überschrittene Aktualisierungsfrist | Eine kritische oder sicherheitsrelevante Aktualisierung ist nach Ablauf ihrer Frist weiterhin offen | Arbeitstag | Der Befund ist das Ergebnis einer Frist und kein Ereignis, und seine Behebung läuft über ein Wartungsfenster |
| Abweichung der Gastkonfiguration | Eine Gastkonfigurationsprüfung meldet eine Abweichung von der Baseline oder liefert für ein System kein Ergebnis | Arbeitstag | Die Abweichung braucht die Bewertung gegen die Baseline und ist ohne diese nicht zu beurteilen |
| Dauerhafte Rechenlast | Die Rechenlast liegt über einen festgelegten Zeitraum oberhalb eines festgelegten Anteils | Arbeitstag | Der Befund zeigt eine Dimensionierung oder ein Verhalten der Anwendung und keinen Ausfall |
| Knapper Arbeitsspeicher | Der verfügbare Arbeitsspeicher liegt über einen festgelegten Zeitraum unterhalb eines festgelegten Anteils | Arbeitstag | Gleiche Begründung wie bei der Rechenlast |
| Herstellerseitiges Wartungsereignis | Der Hersteller kündigt für ein Rechensystem eine geplante Wartung oder einen Neustart an | Nachrichtlich | Der Zeitpunkt ist angekündigt, und die Meldung dient der Vorbereitung |
| Dauerhaft angehaltenes System | Ein System ist über einen festgelegten Zeitraum freigegeben, während seine Datenträger weiter Kosten erzeugen | Nachrichtlich | Der Befund betrifft Kosten und Ordnung des Bestands und keine Schutzwirkung |

Abgrenzung: Die vier Empfängerklassen, ihre Bedeutung, ihr Zustellweg und die dahinter liegende Bereitschaftsorganisation stehen in Familie 13 Monitoring & Observability, Abschnitt 1.8 Visualisierung, Alarmierung und Betriebsübergabe. Dieser Brief ordnet allein die Signale dieses Dienstes ein. Die Schwellen und Zeiträume der mengen- und zeitabhängigen Signale sind in Abschnitt 5.1 als offener Punkt geführt, weil sie ohne das erwartete Lastverhalten des Workloads nicht festzulegen sind. Das Signal auf ein vollständig fehlendes Lebenszeichen aller Systeme einer Umgebung ist kein Signal dieses Dienstes, sondern eine Aussage über die Abdeckung des Überwachungsagenten und liegt in Familie 13 Monitoring & Observability, Abschnitt 1.5 Datenaufnahme, Protokollklassen und Agenten.

### 1.11 Verfügbarkeit, Zonen und Lebenszyklus

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| COM-94 | Zonenzuordnung | Ein produktives Rechensystem ist einer Verfügbarkeitszone ausdrücklich zugeordnet, so dass seine Zone bekannt ist und der Ausfall einer anderen Zone es nicht trifft. | IT-CT | V2 |
| COM-95 | Redundanz oberhalb der Einzelmaschine | Für einen Workload mit einem Verfügbarkeitsanspruch oberhalb der Einzelmaschine stellt der Service mehrere Rechensysteme in unterschiedlichen Zonen mit vorgeschalteter Lastverteilung bereit. | IT-CT | V2 |
| COM-96 | Verteilung redundanter Systeme | Zwei Systeme derselben Funktion liegen in unterschiedlichen Zonen und in unterschiedlichen Wartungsfenstern. | IT-CT | V2 |
| COM-97 | Selbstheilung der Plattform | Der Ausfall eines Hosts führt zum selbsttätigen Neustart der Maschine auf gesunder Hardware, ohne Zutun des Betriebs. | Microsoft | V2 |
| COM-98 | Änderung der Maschinengröße | Eine Änderung der Maschinengröße erfolgt im abgestimmten Wartungsfenster über den zentralen Bereitstellungsweg. | IT-CT | V2 |
| COM-99 | Lebenszyklus des Betriebssystems | Ein Rechensystem läuft auf einer Betriebssystemfassung innerhalb des Herstellersupports. Der Wechsel ist vor dem Ende des Supports abgeschlossen und erfolgt durch Neuaufbau aus einer aktuellen Abbildfassung. | IT-CT | I2 · V2 |
| COM-100 | Lebenszyklus der Maschinengrößen | Die Abkündigung einer Maschinengröße wird nachgehalten, und ein betroffenes System wird vor dem Abkündigungstermin umgestellt. | IT-CT | V2 |
| COM-101 | Lizenzmodell | Ob für Windows-Systeme die Anrechnung einer bestehenden Lizenz genutzt wird, ist festzulegen. | IT-CT | — |
| COM-102 | Kapazitätsreservierung | Für welche Systeme eine Reservierung der Kapazität oder der Laufzeit vorgesehen ist, ist festzulegen. Eine Reservierung der Kapazität sichert die Verfügbarkeit einer Größe in der benötigten Zone, eine Reservierung der Laufzeit senkt allein den Preis. | IT-CT | V2 |

Abgrenzung: Eine einzelne virtuelle Maschine läuft bei einem Zonenausfall nicht selbsttätig in einer anderen Zone weiter, und ein regionsübergreifendes Ausweichverfahren mit vorgehaltener Rechenkapazität gehört nicht zum Standardangebot. Der Verfügbarkeitsanspruch kommt vom Workload-Team nach COM-135, und erst er entscheidet, ob COM-95 greift. Die Zone einer bestehenden Maschine ist nachträglich nicht änderbar, deshalb ist COM-94 bei der Entstehung zu erfüllen und nicht später. Die vorgeschaltete Lastverteilung nach COM-95 entsteht in Familie 05 Networking & Connectivity, Abschnitt 1.9 Eingehende Veröffentlichung und Lastverteilung.

### 1.12 Abbildverwaltung in der zentralen Abbildquelle

Eine Abbilddefinition beschreibt ein Betriebssystemabbild mit Hersteller, Angebot und Variante. Eine Abbildfassung ist der konkrete, aus einer Quelle erzeugte Stand, aus dem eine Maschine entsteht. Eine Replik ist die Kopie einer Abbildfassung in einer Zielregion, aus der die Bereitstellung liest.

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| COM-103 | Zentrale Abbildquelle | Ob die zentrale Abbildquelle der Bank die verbindliche Herkunft jedes Rechensystems wird, ist festzulegen. Bis dahin entsteht ein System aus einem herstellerseitig gehärteten Abbild. | IT-CT | I2 |
| COM-104 | Trennung von Produktion und Test | Produktive und nicht produktive Abbilder liegen in getrennten Abbildquellen. | IT-CT | I2 |
| COM-105 | Zweite Abbildquelle | Es besteht eine zweite Abbildquelle in einer anderen Region, so dass die Bereitstellung bei einer regionalen Störung der ersten weiterhin aus einer Abbildquelle liest. | IT-CT | V2 |
| COM-106 | Erzeugung einer Abbildfassung | Eine Abbildfassung entsteht über einen automatisierten und versionierten Erzeugungslauf aus einem herstellerseitig gehärteten Abbild. Eine von Hand gepflegte Maschine ist keine Abbildquelle. Wann dieser Lauf eingerichtet wird, ist festzulegen. | IT-CT | I2 · A2 |
| COM-107 | Takt der Erneuerung | In welchem Takt eine neue Abbildfassung je Definition entsteht, ist festzulegen. | IT-CT | I2 |
| COM-108 | Prüfung vor der Freigabe | Eine Abbildfassung wird vor ihrer Freigabe automatisiert geprüft, mindestens auf Startfähigkeit, Anbindung der Agenten, Einhaltung der Härtungsbaseline und offene Sicherheitsaktualisierungen. Eine nicht freigegebene Fassung ist von der Auswahl als jüngste Fassung ausgeschlossen. | IT-CT | I2 · A2 |
| COM-109 | Verfall und Aufbewahrung | Eine Abbildfassung trägt ein Verfallsdatum und wird nach dessen Ablauf entfernt, sobald kein System mehr aus ihr entsteht. Mindestens die beiden jüngsten freigegebenen Fassungen einer Definition bleiben verfügbar. | IT-CT | I2 · V2 |
| COM-110 | Benennung der Definition | Eine Abbilddefinition übernimmt Hersteller, Angebot und Variante des zugrunde liegenden Abbilds, so dass die Betriebssystemfassung am Namen erkennbar bleibt. | IT-CT | I2 |
| COM-111 | Eigenschaft für den vertrauenswürdigen Start | Eine Abbilddefinition trägt die Eigenschaft für den vertrauenswürdigen Start, so dass eine daraus erstellte Maschine ihn nutzen kann. | IT-CT | I2 |
| COM-112 | Redundanz der Ablage | Eine Abbildfassung liegt in ihren Zielregionen zonenredundant ab. | IT-CT | V2 |
| COM-113 | Repliken | Eine produktive Abbildfassung wird mit mehr als einer Replik je Zielregion gehalten, und die Zahl richtet sich nach der Zahl der gleichzeitig zu erstellenden Maschinen. | IT-CT | V2 |
| COM-114 | Zugriff auf die Abbildquelle | Lesender Zugriff besteht für die Bereitstellungsidentitäten. Schreibender Zugriff liegt allein beim Erzeugungslauf. | IT-CT | T2 · I2 |

Abgrenzung: Eine Abbildfassung ist allein in den Regionen nutzbar, in die sie repliziert ist, und die Abbildquelle selbst ist eine regionale Ressource. Bei einer regionalen Störung lässt sich in ihr keine neue Fassung anlegen und keine bestehende ändern, und das ist der Grund für COM-105. Ein Verfallsdatum nach COM-109 wirkt als Angabe und verhindert die Nutzung nicht von selbst, weshalb der Ausschluss von der Auswahl nach COM-108 hinzutritt. Die Entstehung und der Lebenszyklus der Bereitstellungsidentitäten stehen in Familie 15 Identity & Access Services, Abschnitt 1.9 Bereitstellungsidentitäten und Föderation.

### 1.13 Durchsetzung und Abweichungsnachweis

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| COM-115 | Erzwingung der Härtung | Die Einstellungen dieses Abschnitts 1 sind zentral erzwungen und nicht allein im Bereitstellungsweg hinterlegt. | IT-CT | T2 · I2 |
| COM-116 | Wirkungsweise der Leitplanke | Eine Leitplanke verhindert die Entstehung eines Rechensystems außerhalb des Sollzustands und meldet nicht allein die Abweichung. | IT-CT | T2 · I2 |
| COM-117 | Abweichungsbericht | Der Abgleich des Bestands gegen diesen Sollkatalog wird fortlaufend ausgewertet und je Rechensystem ausgewiesen. | IT-CT | I2 · A2 |
| COM-118 | Befristung einer Ausnahme | Eine Ausnahme von einer Einstellung dieses Abschnitts ist technisch befristet, so dass sie mit Ablauf der Frist von selbst endet. | IT-CT | T2 · I2 |
| COM-119 | Prüfung des Bestands | Der Bestand wird in festem Rhythmus gegen diesen Sollkatalog geprüft, und das Ergebnis wird berichtet. | IT-CT | I2 · A2 |
| COM-120 | Selbstverwaltete Rechenknoten | Wie ein Rechenknoten behandelt wird, den ein Plattformdienst selbst erzeugt und verwaltet, ist festzulegen. Ein solcher Knoten ist in seiner Konfiguration nicht beeinflussbar und erzeugt deshalb dauerhaft eine Abweichung gegen diesen Sollkatalog. | IT-CT | I2 |

Abgrenzung: Eine Vorgabe ohne Durchsetzungsort ist nicht durchsetzbar. Die drei zulässigen Orte sind der Baustein des Bereitstellungswegs, die zentrale Zuweisung einer Leitplanke und ein Verfahren mit benanntem Zuständigen. Welche Vorgabe dieses Briefs an welchem Ort durchgesetzt wird, steht im Anhang. Die Befristung nach COM-118 ist technisch gemeint und nicht als Vermerk in einer Liste, weil eine nicht technisch befristete Ausnahme unbemerkt dauerhaft wird. COM-120 ist nicht dieselbe Frage wie der Geltungsbereich. Der Geltungsbereich nimmt diese Knoten aus dem Angebot heraus, COM-120 regelt, wie mit der Abweichung umzugehen ist, die sie dennoch erzeugen.

### 1.14 Leistungsgrenzen und Kapazität

| Grenze | Bedeutung für Workloads |
| --- | --- |
| Verfügbarkeit einer Einzelmaschine | Eine einzelne Maschine ist kein hochverfügbarer Dienst. Der höhere Verfügbarkeitswert einer Einzelmaschine gilt zudem allein bei durchgehender Nutzung der höheren Datenträgerstufe für Betriebssystem- und Datendatenträger |
| Selbstheilung nach einem Hostausfall | Der Neustart auf gesunder Hardware bedeutet eine Unterbrechung. Offene Transaktionen und Sitzungen gehen verloren, und der Workload ist so auszulegen, dass er den Neustart verträgt |
| Zone einer bestehenden Maschine | Die Zone ist nachträglich nicht änderbar. Eine Korrektur bedeutet einen Neuaufbau |
| Region einer Maschine und ihrer Datenträger | Die Region ist nachträglich nicht änderbar. Eine Verlagerung bedeutet einen Neuaufbau und einen Schnitt in der Datenhistorie |
| Zonenausfall bei zonenredundanten Datenträgern | Die Daten bleiben verfügbar, die Maschine startet aber nicht selbsttätig in einer anderen Zone. Ein Betriebssystemdatenträger lässt sich von einer gestörten Maschine nicht erzwungen lösen |
| Vertrauenswürdiger Start | Er setzt eine Maschine der zweiten Generation voraus und schließt verwaltete Abbilder im älteren Format und einzelne Datenträgerarten aus. Eine Maschine der ersten Generation ist dafür umzustellen |
| Zonenredundante Datenträger | Die Zonenredundanz steht allein für einen Teil der Datenträgerarten zur Verfügung und nicht für alle |
| Nachträgliche Verschlüsselungseinstellung | Die Verschlüsselung auf dem Host ist bei der Entstehung der Maschine zu setzen. Ein bestehendes System ist dafür anzuhalten |
| Reichweite des Aktualisierungsdienstes | Er erfasst das Betriebssystem und die vom Paketverwalter geführten Komponenten. Eine Anwendung außerhalb des Paketverwalters, eine eigene Laufzeitumgebung und der Inhalt eines Containers bleiben außerhalb |
| Wartungsfenster | Ein Fenster benötigt eine Mindestdauer und einen Vorlauf zwischen Änderung und Auslösung. Systeme desselben Verbunds werden nicht gleichzeitig aktualisiert |
| Zuordnung zum Wartungsfenster | Eine Verlagerung eines Systems in eine andere Ressourcengruppe oder in ein anderes Abonnement löst die Zuordnung zum Wartungsfenster |
| Reichweite der Gastkonfigurationsprüfung | Ein System ohne eingerichtete Prüfung erzeugt keinen Nachweis und keinen Befund. Sein Zustand ist damit unbekannt und nicht gut |
| Kapazität einer Maschinengröße | Die Verfügbarkeit einer Größe in einer Zone ist nicht zugesagt. Eine Reservierung der Kapazität sichert sie, eine Reservierung der Laufzeit nicht |
| Wiederherstellung einer Maschine | Der erreichbare Punkt ergibt sich aus dem letzten erfolgreichen Lauf. Die Dauer wächst mit Maschinengröße, Datenmenge und Zielumgebung und ist ohne Probe nicht belastbar |
| Sicherung eines Datenträgers | Eine Sicherung über den Tresor erfasst einen Datenträger allein über seine Maschine. Ein Datenträger ohne Maschine ist nicht gesichert |
| Zahl der Abbildrepliken | Die Zahl je Region ist begrenzt. Die gleichzeitige Bereitstellung vieler Maschinen aus einer Fassung benötigt entsprechend viele Repliken |
| Regionales Ausweichverfahren | Eine zweite Region mit vorgehaltener Rechenkapazität und eine laufende Replikation gehören nicht zum Angebot. Der Weg zurück führt über die Wiederherstellung aus der Sicherung |
| Abhängigkeit von der Plattform | Ein Rechensystem hängt am Netz für Zugang und Namensauflösung, an der Überwachung für Alarmierung, an der Zugangsverwaltung für den administrativen Zugang und am Schlüsseldienst für die Geheimnisse. Eine Störung des Netzes unterbricht den administrativen Zugang und die Erreichbarkeit der Anwendung, auch wenn die Maschine läuft |

## 2. Servicelevel, Leistung und Wiederanlauf

Die Verfügbarkeit der Maschine, die Verfügbarkeit der auf ihr laufenden Anwendung und die Wiederherstellbarkeit ihrer Daten sind drei verschiedene Leistungen. Die Werte dieses Abschnitts sind Planungsgrößen und keine Zusage.

### 2.1 Servicelevel und Abhängigkeiten

| Kennzahl | Standardprofil | Grenze |
| --- | --- | --- |
| Verfügbarkeitszusage des Herstellers | Der Hersteller staffelt die Zusage nach Architektur. Die niedrigste Stufe gilt für eine Einzelmaschine und setzt die durchgehende Nutzung der höheren Datenträgerstufe voraus. Die mittlere Stufe gilt für mehrere Maschinen in einem Verfügbarkeitsverbund, die höchste für mehrere Maschinen in unterschiedlichen Zonen. Der zugesagte Wert steht im Vertragswerk des Herstellers | Eine Einzelmaschine mit Datenträgern der niedrigeren Stufe fällt unter eine niedrigere Zusage als eine mit Datenträgern der höheren Stufe. Die Zusage gilt für die Maschine und nicht für den IT-Service |
| Interne Verfügbarkeitszusage | Eine verbindliche interne Zusage für diesen Service besteht nicht | Ohne interne Zusage ist eine Verfügbarkeitsanforderung eines IT-Service nicht gegen diesen Service abgesichert. Der Punkt ist in Abschnitt 5.1 geführt |
| Haltbarkeit der Datenträger | Der Hersteller hält die Daten eines verwalteten Datenträgers mehrfach. Ein zonenredundanter Datenträger hält sie zusätzlich gleichzeitig in mehreren Zonen | Die Haltbarkeit der Daten ist keine Aussage über die Verfügbarkeit der Maschine und kein Schutz gegen eine Löschung |
| Selbstheilung nach einem Hostausfall | Der Ausfall eines Hosts führt zum selbsttätigen Neustart der Maschine auf gesunder Hardware, ohne Zutun des Betriebs | Der Neustart bedeutet eine Unterbrechung. Offene Transaktionen und Sitzungen gehen verloren |
| Verhalten bei einem Zonenausfall | Ein Datenträger auf zonenredundanter Ablage bleibt verfügbar. Ein Workload auf mehreren Maschinen in unterschiedlichen Zonen läuft weiter | Eine Einzelmaschine startet nicht selbsttätig in einer anderen Zone und bleibt bis zum Ende der Störung oder bis zum Neuaufbau aus |
| Verhalten bei einer regionalen Störung | Der Hersteller ergreift Maßnahmen ohne zugesagten Wiederanlauf. Der Weg zurück führt über die Wiederherstellung aus der Sicherung in einer anderen Region | Eine zweite Region mit vorgehaltener Rechenkapazität und eine laufende Replikation gehören nicht zum Angebot. Rechenkapazität, Netz und Namensauflösung in der Zielregion sind vorher einzurichten |
| Wiederherstellungspunkt | Der letzte erfolgreich abgeschlossene Sicherungslauf des zugeordneten Profils. Bei täglicher Sicherung liegt der mögliche Datenverlust bei bis zu einem Tag | Für Daten, die zwischen zwei Sicherungspunkten entstehen, besteht ohne anwendungseigene Sicherung keine Rückfallebene |
| Wiederherstellungszeit | Abhängig von Maschinengröße, Datenmenge, Zielumgebung und Startverhalten des Betriebssystems. Die Sofortwiederherstellung verkürzt die Zeit für die jüngsten Punkte | Die Zeit ist ohne Probe nicht belastbar, und eine Probe liegt nicht vor. Das ist der Grund für COM-81 |
| Bereitstellung der Messwerte | Der Hersteller stellt die Messwerte zu Rechenlast, Arbeitsspeicher, Datenträgerbelegung und Durchsatz bereit | Die Auswertung und die Alarmierung entstehen nicht von selbst, sondern nach COM-86 und COM-91 |
| Wiederanlaufzeit und tolerierbarer Datenverlust | Dieser Service unterstellt keinen Standardwert, weil beide Größen je IT-Service aus der Betroffenheitsanalyse abgeleitet werden | Ohne benannte Werte ist nicht zu beurteilen, ob die Mittel dieses Briefs ausreichen. Die Werte werden nach COM-123 und COM-124 eingefordert |
| Abhängigkeit von der Plattform | Ein Rechensystem hängt am Netz, an der Überwachung, an der Zugangsverwaltung und am Schlüsseldienst | Eine Störung einer dieser vier Abhängigkeiten wirkt wie ein Ausfall des Systems, obwohl die Maschine läuft |

### 2.2 Technische Wiederherstellung nach Fehlerbild

| Fehlerbild | Technische Leistung | Voraussetzung / Grenze |
| --- | --- | --- |
| Ausfall des Hosts | Selbsttätiger Neustart der Maschine auf gesunder Hardware durch die Plattform | Setzt COM-97 voraus. Die Unterbrechung ist nicht vermeidbar, und der Workload muss den Neustart vertragen |
| Betriebssystem reagiert nicht | Neustart über die Steuerungsebene, Analyse über die Startdiagnose und die Protokolle | Setzt COM-89 voraus. Ein Fehler in der Anwendung ist damit nicht behoben |
| Maschine startet nach einer Aktualisierung nicht | Wiederherstellung auf den Sicherungspunkt vor dem Wartungslauf | Setzt COM-72 und einen Punkt vor dem Lauf voraus. Daten aus der Zwischenzeit fehlen |
| Datenträger beschädigt | Wiederherstellung einzelner Datenträger aus einem Sicherungspunkt und erneutes Anbinden | Setzt COM-80 voraus. Die Anwendungskonsistenz ist nachzuweisen |
| Einzelne Dateien verloren | Wiederherstellung einzelner Dateien aus einem Sicherungspunkt | Das System muss erreichbar sein, und die Sicherung muss den betroffenen Datenträger umfassen |
| Maschine versehentlich gelöscht | Neuaufbau der Azure-Ressourcen aus der versionierten Konfiguration und Wiederherstellung der Daten aus dem Sicherungspunkt | Netzanbindung, Namenseinträge, Berechtigungen und Verzeichnisanbindung sind nachzuziehen. Die Sperre nach COM-15 soll diesen Fall verhindern |
| Datenträger versehentlich gelöscht | Wiederherstellung aus einem Sicherungspunkt | Ein Datenträger ohne zugeordnete Maschine ist nicht gesichert und damit nicht wiederherstellbar |
| Zone gestört | Fortsetzung über die zweite Maschine in einer anderen Zone | Setzt COM-95 und COM-96 voraus. Ohne zweite Maschine entsteht eine Unterbrechung bis zum Ende der Störung oder bis zum Neuaufbau |
| Region gestört | Wiederherstellung der Systeme aus der Sicherung in einer anderen Region | Setzt die Redundanz der Sicherungsdaten nach Familie 14 Backup & Recovery Services, Abschnitt 1.7 Verschlüsselung und Ablageort der Sicherungsdaten voraus. Ein selbstgesteuertes Umschalten besteht nicht |
| Sicherungsdaten gelöscht | Wiederherstellung aus der Nachfrist des Tresors innerhalb ihrer Dauer | Liegt in Familie 14 Backup & Recovery Services, Abschnitt 1.3 Härtung der Tresore. Nach Ablauf der Frist entsteht endgültiger Verlust |
| Abbildfassung verloren | Neuerzeugung über den Erzeugungslauf, Bereitstellung aus der zweiten Abbildquelle oder aus einer älteren Fassung | Setzt COM-105 und COM-106 voraus. Ohne beide ist die Neuerstellung von Systemen bis zur Wiederherstellung blockiert |
| Verlust eines von der Bank verwalteten Schlüssels | Keine Leistung dieses Briefs | Ohne den Schlüssel sind die Datenträger nicht lesbar. Der Löschschutz am Schlüssel liegt in Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.8 Löschschutz und Wiederherstellung |
| Unbefugter administrativer Zugriff | Entzug der Zugänge, Austausch der auf dem System erreichbaren Geheimnisse und Neuaufbau aus einem Abbild | Ein kompromittiertes System wird neu aufgebaut und nicht bereinigt weiterbetrieben, weil eine Veränderung am Betriebssystem nicht vollständig nachweisbar ist |
| Ausfall des Netzes oder der Namensauflösung | Keine Leistung dieses Briefs | Die Maschine ist unversehrt und für die Anwendung nicht erreichbar. Der Weg liegt in Familie 05 Networking & Connectivity, Abschnitt 1.7 Namensauflösung |

Ein Zeitwert in diesem Abschnitt ist ein technischer Planungswert ab Erkennung und Auslösung und keine Zusage.

### 2.3 Wiederanlaufkette

Die Kette benennt je Glied genau einen Zuständigen. Eine Summe über die ganze Kette entsteht hier nicht, weil die Glieder des Workload-Teams je IT-Service verschieden sind.

| Glied | Zuständig | Technischer Planungswert | Herkunft des Werts |
| --- | --- | --- | --- |
| Erkennung des Schadens | IT-CT | festzulegen | Hängt an der Schwelle des auslösenden Signals, die nach Abschnitt 5.1 offen ist. Ein Schaden ohne Signal wird erst durch eine Meldung des Workload-Teams erkannt |
| Meldung und Einordnung | IT-CT | festzulegen | Richtet sich nach der Empfängerklasse nach COM-92 und dem Reaktionsweg in Familie 13 Monitoring & Observability, Abschnitt 1.8 Visualisierung, Alarmierung und Betriebsübergabe |
| Entscheidung über den Weg | IT-CT | festzulegen | Setzt die Angaben des Workload-Teams nach COM-123 und COM-124 voraus, weil erst sie zwischen Neustart, Teilwiederherstellung und Neuaufbau entscheiden |
| Bereitstellung der Berechtigung | IT-CT | festzulegen | Hängt daran, wie der privilegierte Zugangsweg im Störungsfall erreichbar ist. Der Punkt ist in Abschnitt 5.1 geführt, weil ein zweiter Weg nicht besteht |
| Neustart der Maschine über die Steuerungsebene | IT-CT | Minuten | Leistungsmerkmal des Dienstes, ohne Datenbewegung |
| Wiederherstellung einzelner Dateien oder eines Datenträgers | IT-CT | festzulegen | Hängt an der Datenmenge. Ein belastbarer Wert entsteht erst mit der Probe nach COM-81, die nicht vorliegt |
| Wiederherstellung einer ganzen Maschine | IT-CT | festzulegen | Gleiche Begründung. Die Sofortwiederherstellung nach COM-77 verkürzt die Zeit für die jüngsten Punkte, der Umfang dieser Verkürzung ist nicht belegt |
| Nachziehen von Netzanbindung, Namenseinträgen und Verzeichnisanbindung | IT-CT | festzulegen | Fällt allein beim Neuaufbau an und nicht bei einer Wiederherstellung in dieselbe Ressource |
| Start des Betriebssystems und der Dienste | IT-CT | festzulegen | Hängt am Startverhalten des Betriebssystems und der auf ihm eingerichteten Dienste |
| Fachliche Prüfung des zurückgeholten Stands | Workload-Team | festzulegen | Hängt am Prüfumfang der Anwendung und ist je IT-Service verschieden |
| Wiederaufnahme der Verarbeitung | Workload-Team | festzulegen | Hängt am Anlaufverhalten der Anwendung und ist je IT-Service verschieden |

Die Summe der Glieder von IT-CT ist erst zu bilden, wenn die Proben nach COM-81 gelaufen sind. Bis dahin ist die Kette nicht gegen eine Wiederanlaufanforderung zu prüfen, und der Punkt ist in Abschnitt 5.1 geführt. Das ist die gewichtigste offene Stelle dieses Abschnitts, weil die Wiederherstellung einer Maschine das einzige Mittel gegen fünf der Fehlerbilder in 2.2 ist.

## 3. Zuständigkeiten und Beiträge

Ein Workload-Team soll kein Betriebssystem härten, aktualisieren und sichern müssen, um einen Server nutzen zu können. Die Familie wird deshalb als zentral bereitgestellter und gehärteter Service angeboten. Die technische Verantwortung für die Azure-Ressourcen und für die sicherheitsrelevante Technik auf dem System liegt bei IT-CT, die Verantwortung für die Anwendung beim Workload-Team.

### 3.1 Zuständigkeitsmatrix

| Aufgabe | IT-CT | Workload-Team | Microsoft | SO-SEC |
| --- | --- | --- | --- | --- |
| Bereitstellung der Maschine und der Datenträger | führt | beantragt | stellt bereit | — |
| Härtung der Maschine und Abbildstand | führt | — | stellt bereit | wirkt mit |
| Erzeugung und Pflege der Abbildfassungen | führt | — | stellt bereit | wirkt mit |
| Netzanbindung und private Erreichbarkeit | führt | wirkt mit | stellt bereit | — |
| Privilegierter Zugangsweg | führt | beantragt | — | wirkt mit |
| Berechtigungen auf der Ressource | führt | beantragt | stellt bereit | — |
| Administrative Zugänge im Gastbetriebssystem | führt | beantragt | — | wirkt mit |
| Klassifizierung der verarbeiteten Daten | wirkt mit | führt | — | wirkt mit |
| Verschlüsselung der Datenträger | setzt um | — | stellt bereit | — |
| Betriebssystemaktualisierung | führt | wirkt mit | stellt bereit | — |
| Freigabe des Wartungsfensters | wirkt mit | führt | — | — |
| Schadsoftwareschutz und Schwachstellenbewertung | führt | wirkt mit | stellt bereit | wirkt mit |
| Gastkonfigurationsprüfung und Dateiintegrität | führt | — | stellt bereit | wirkt mit |
| Pflege der Härtungsbaseline | führt | — | — | wirkt mit |
| Bereitstellung der Ereignisse für die Detektion | stellt bereit | wirkt mit | — | führt |
| Bearbeitung eines Sicherheitsvorfalls | wirkt mit | wirkt mit | — | führt |
| Einrichtung und Pflege der Signale | führt | wirkt mit | stellt bereit | — |
| Bearbeitung eines ausgelösten Signals | führt | wirkt mit | — | — |
| Einrichtung und Betrieb der Sicherung | führt | wirkt mit | stellt bereit | — |
| Durchführung einer Wiederherstellung | führt | wirkt mit | stellt bereit | — |
| Wiederherstellungsproben | führt | wirkt mit | — | — |
| Fachliche Abnahme eines zurückgeholten Stands | — | führt | — | — |
| Anwendung auf dem System | — | führt | — | — |
| Fachliche Überwachung der Anwendung | wirkt mit | führt | — | — |
| Verfügbarkeitsarchitektur des Workloads | stellt bereit | führt | — | — |
| Selbsttätiger Neustart nach einem Hostausfall | — | — | führt | — |
| Freigabe einer Ausnahme vom Sollkatalog | führt | beantragt | — | wirkt mit |
| Prüfung des Bestands gegen den Sollkatalog | führt | — | — | — |
| Lebenszyklus und Stilllegung | führt | beantragt | — | wirkt mit |

SO-SEC erscheint in dieser Matrix bei der Detektion, bei der Vorfallsbearbeitung und als mitwirkende Stelle dort, wo eine Sicherheitsanforderung an die Technik auf dem System gestellt wird. Die operative Umsetzung in der Cloud liegt vollständig bei IT-CT. Die Matrix beschreibt den Zielzustand. Ihr Abstimmungsbedarf ist in Abschnitt 5.1 geführt.

### 3.2 Was über den zentralen Bereitstellungsweg entsteht

Mit den Angaben zu Workload, Umgebungsstufe, Region, Betriebssystemfamilie, Ressourcenbedarf und Schutzbedarf erhält ein Workload-Team ohne eigenes Zutun ein Rechensystem im Sollzustand. Es entsteht aus einem freigegebenen Abbild mit vertrauenswürdigem Start und Verschlüsselung auf dem Host, trägt verschlüsselte und für den Netzzugriff gesperrte Datenträger, ist privat angebunden und namensauflösbar, führt eine vom Dienst getragene Identität, trägt die Standardberechtigungen für die benannten Gruppen, trägt den Überwachungsagenten mit Zuordnung zur Aufnahmeregel, den Endpunktschutz und die Gastkonfigurationsprüfung, ist einem Wartungsfenster und einem Sicherungsprofil zugeordnet und trägt eine Sperre gegen seine Löschung sowie die Signale nach Abschnitt 1.10.

Fünf Vorleistungen entstehen auf diesem Weg heute nicht. Die zentrale Abbildquelle ist nicht die Herkunft der Maschinen, so dass COM-06 und COM-103 nicht erfüllt sind. Die Zonenzuordnung und die zonenredundante Ablage der Datenträger entstehen nicht, so dass COM-94 und COM-39 nicht erfüllt sind. Die Sperre gegen Löschen entsteht nicht. Die Signale nach Abschnitt 1.10 entstehen nur zu einem Drittel. Die Wiederherstellungsproben finden nicht statt. Alle fünf stehen in Abschnitt 5.1 und sind keine Aufgabe des Workload-Teams.

### 3.3 Was die konsumierende Seite bereitstellt

| Kennung | Thema | Beitrag des Workload-Teams | Erwarteter Nachweis |
| --- | --- | --- | --- |
| COM-121 | Begründung der Betriebsform | Legt dar, warum der Workload nicht über einen Plattform- oder Containerdienst betrieben werden kann | Dokumentierte Prüfung mit Ergebnis |
| COM-122 | Stammdaten und Schutzbedarf | Benennt Eigner, Umgebungsstufe, Kostenstelle, Bezug zur Konfigurationsdatenbank, Schutzbedarf der verarbeiteten Daten und zulässige Region | Eingetragene Schutzbedarfsfeststellung des IT-Service |
| COM-123 | Wiederanlaufzeit | Benennt die Zeit, innerhalb derer das System nach einem Schaden wieder arbeitsfähig sein muss | Ableitung aus der Betroffenheitsanalyse des IT-Service |
| COM-124 | Tolerierbarer Datenverlust | Benennt den Zeitraum, dessen Datenverlust der fachliche Betrieb verkraftet | Ableitung aus der Betroffenheitsanalyse des IT-Service |
| COM-125 | Ressourcenprofil | Benennt den Bedarf an Rechenkernen, Arbeitsspeicher, Datenträgergröße und Datenträgerleistung sowie die erwartete Entwicklung | Dimensionierungsangabe mit ihrem Planungshorizont |
| COM-126 | Betriebssystem und Versionsabhängigkeiten | Benennt die benötigte Betriebssystemfamilie und die Fassungsabhängigkeiten der Anwendung | Liste der Abhängigkeiten mit ihrem Grund |
| COM-127 | Anwendung | Verantwortet Installation, Konfiguration, Aktualisierung und fachliche Überwachung der Anwendung | Betriebsdokumentation der Anwendung |
| COM-128 | Netzbedarf | Benennt die benötigten ein- und ausgehenden Verbindungen mit Ziel, Dienst und Begründung | Übersicht der Kommunikationsbeziehungen |
| COM-129 | Zugänge | Benennt die benötigten administrativen und fachlichen Zugänge und ihren Zweck | Liste der Zugänge mit benanntem Verantwortlichen |
| COM-130 | Bestätigung der Zugänge | Bestätigt die Berechtigung der benannten Zugänge in festem Rhythmus | Dokumentierte Bestätigung je Rhythmus |
| COM-131 | Geheimnisse zur Laufzeit | Bezieht die von der Anwendung benötigten Geheimnisse zur Laufzeit über die Identität der Maschine und legt kein Zugangsdatum auf dem System ab | Nachweis des Bezugswegs der Anwendung |
| COM-132 | Datenablagen und Fristen | Benennt die Datenablagen auf dem System, ihre Aufbewahrungs- und Löschfristen und die Reihenfolge ihrer Wiederherstellung | Dokumentierte Frist mit ihrer fachlichen oder rechtlichen Grundlage |
| COM-133 | Anwendungskonsistenz | Benennt, ob die Anwendung eine anwendungskonsistente Sicherung trägt, und ergänzt andernfalls eine anwendungseigene Sicherung | Nachweis des Sicherungswegs der Anwendung |
| COM-134 | Wartungsfenster | Gibt das Wartungsfenster frei, benennt die zulässige Unterbrechung und prüft die Funktionsfähigkeit nach dem Neustart | Freigabe des Fensters und Prüfergebnis nach dem Lauf |
| COM-135 | Verfügbarkeitsanspruch | Benennt den Verfügbarkeitsanspruch und legt die Anwendung bei einem Anspruch oberhalb der Einzelmaschine auf mehrere Instanzen aus | Benannter Anspruch mit der dazu passenden Auslegung der Anwendung |
| COM-136 | Fachliche Abnahme | Nimmt die Fachanwendung nach einer Wiederherstellung in Betrieb und gibt den zurückgeholten Stand fachlich ab | Dokumentierte Abnahme des Stands |
| COM-137 | Stilllegung | Veranlasst Datenlöschung, Ende der Zugänge, Prüfung der Aufbewahrung und den Austrag der Anwendung | Abgeschlossene Stilllegungsmeldung |

Betreibt IT-CT selbst eine Anwendung auf der Plattform, erbringt sie dieselben Beiträge in der Rolle des Workload-Teams. IT-CT gewährt sich keinen abweichenden Zugang, kein abweichendes Wartungsfenster und keine abweichende Sicherung. Dieser Satz ist für diese Familie nicht theoretisch, weil heute alle bestehenden Rechensysteme IT-CT selbst gehören.

## 4. Herstellerleistung, Vertrag und Kosten

### 4.1 Herstellerleistung und Datenverarbeitung

| Bereich | Beschreibung |
| --- | --- |
| Dienst | Azure Virtual Machines, Azure Managed Disks, Azure Compute Gallery und Azure Update Manager. Die Sicherung läuft über Azure Backup und ist Gegenstand der Familie 14 Backup & Recovery Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Betriebsmodell | Der Hersteller betreibt Rechenzentrum, Hardware, Hypervisor, Firmware und die Datenträgerplattform. IT-CT betreibt die Azure-Ressourcen und die sicherheitsrelevante Technik auf dem System |
| Verantwortungsgrenze | Die Verantwortung des Herstellers endet an der Schnittstelle zum Gastbetriebssystem. Härtung, Aktualisierung, Zugänge, Schadsoftwareschutz und die Anwendungen auf dem System liegen bei der Bank. Diese Grenze unterscheidet die Familie von jedem verwalteten Plattformdienst |
| Verschlüsselung im Ruhezustand | Der Hersteller verschlüsselt die Datenträger ohne Zutun der Bank. Bei einem von der Bank verwalteten Schlüssel liegt die Hoheit über den Schlüssel bei der Bank, der Verschlüsselungsvorgang bleibt beim Hersteller |
| Standort der Verarbeitung | Maschine und Datenträger liegen in der Region des für den Workload zulässigen Datenstandorts, und die Region ist nachträglich nicht änderbar. Bei georedundanter Ablage der Sicherungsdaten liegt eine Kopie zusätzlich in der gepaarten Region derselben geografischen Zone |
| Bezogene Abbilder | Die bezogenen Betriebssystemabbilder stammen teils von Dritten. Deren Härtungsstand ist eigenständig nachzuweisen und nicht Teil des Herstellernachweises |
| Datenarten | Betriebssystem- und Konfigurationsdaten, Anwendungsdaten, Protokoll- und Ereignisdaten, Zwischenspeicherinhalte, Arbeitsspeicherabbilder bei einer Fehleranalyse sowie die fachlichen Daten des Workloads |
| Personenbezug | Benutzerkennungen, Anmeldenamen, Adressen, Gerätenamen, Befehls- und Skripttexte, Dateipfade und Anwendungsausgaben. Die Startdiagnose und ein Arbeitsspeicherabbild können fachliche Inhalte im Klartext enthalten |
| Zugriff des Herstellers | Ein Zugriff des Herstellerpersonals auf Kundendaten ist vertraglich geregelt. Die Prüfung der Wirksamkeit dieser Regelung liegt nicht in diesem Brief |
| Zertifizierungen und Prüfberichte | Der Hersteller weist Zertifizierungen und Prüfberichte für die Dienste nach. Maßgeblich ist der Geltungsbereich des jeweiligen Nachweises, und seine Bewertung liegt beim Auslagerungsmanagement |
| Änderungen am Dienst | Der Hersteller ändert Leistungsmerkmale, kündigt Maschinengrößen ab und kündigt eine geplante Wartung an. Die Beobachtung dieser Ankündigungen liegt bei IT-CT und ist der Grund für COM-100 |
| Exit und Portabilität | Ein Rechensystem ist über seine Datenträger exportierbar und damit portabel. Plattformspezifisch sind die Abbildverwaltung, die Wartungskonfiguration, das Sicherungsprofil, die Erweiterungen und die Anbindung an Überwachung und Zugangsverwaltung, die jeweils einen eigenen Migrationspfad verlangen |

### 4.2 Kosten und Abrechnung

| Kostentreiber | Bedeutung |
| --- | --- |
| Rechenkapazität | Der größte Anteil. Maschinengröße und Laufzeit bestimmen die Kosten. Ein angehaltenes, aber nicht freigegebenes System kostet weiter wie ein laufendes |
| Lizenzmodell | Das Betriebssystem ist im Preis einer Windows-Maschine enthalten. Die Anrechnung einer bestehenden Lizenz senkt diesen Anteil deutlich und ist der größte einzelne Hebel bei Windows-Systemen |
| Reservierung der Laufzeit | Eine Reservierung über ein oder drei Jahre senkt den Preis dauerhaft laufender Systeme erheblich und bindet dafür Maschinenfamilie und Region |
| Datenträger | Kapazität, Klasse und Redundanz. Ein Datenträger kostet nach seiner bereitgestellten Größe und nicht nach seiner Belegung. Zonenredundanz kostet mehr als lokale Redundanz |
| Verwaiste Ressourcen | Ein nicht zugeordneter Datenträger, eine Momentaufnahme und ein Sicherungspunkt eines stillgelegten Systems kosten weiter, ohne eine Leistung zu erbringen |
| Sicherung | Das gesicherte Datenvolumen, die Aufbewahrungsdauer, die Dauer der Sofortwiederherstellung und die Redundanz der Ablage. Mehrere Sicherungspunkte am Tag erhöhen das Volumen |
| Schutz und Überwachung | Der Serverschutzplan wird je System berechnet. Das aufgenommene Protokollvolumen fällt in Familie 13 Monitoring & Observability, Abschnitt 1.6 Aufbewahrung und Tabellenpläne an und steigt mit der ausführlichen Befehlsprotokollierung nach COM-87 deutlich |
| Abbildverwaltung | Die Abbildquelle selbst ist kostenfrei. Kosten entstehen für die Ablage der Fassungen, für jede Replik und für die Übertragung in eine weitere Region |
| Netzverkehr | Ausgehender Verkehr, Lastverteilung und der Anteil an den zentralen Netzkomponenten |
| Redundanz oberhalb der Einzelmaschine | Eine zweite Maschine in einer zweiten Zone verdoppelt Rechen- und Datenträgerkosten und verlangt zusätzlich eine Lastverteilung |

## 5. Offene Entscheidungen und Abgleich mit dem Bestand

### 5.1 Offene Entscheidungen

| Entscheidung | Verbleibende Festlegung | Zuständig |
| --- | --- | --- |
| Angebotscharakter der Familie | Ob Rechensysteme den Workload-Teams als Katalogleistung angeboten werden oder ob die Familie eine Plattformleistung für die eigenen Systeme von IT-CT bleibt. Heute gehört kein System einem Workload-Team. Daran hängt, ob der Angebotsgrundsatz nach COM-01 eine Zugangshürde ist oder eine Beschreibung | IT-CT |
| Betriebsmodell und Zuständigkeitsmatrix | Die Matrix aus Abschnitt 3.1 abstimmen, insbesondere die Trennung zwischen IT-CT, dem Betrieb des Gastbetriebssystems und einem etwaigen Betriebspartner. Ohne diese Abstimmung bleibt offen, wer die Härtungsbaseline pflegt, die Schwachstellenbefunde abarbeitet und die Wartungsläufe nachhält. Der Gegenstand ist Teil des Security Responsibility Model | IT-CT |
| Zentrale Abbildquelle, COM-103 | Ob die zentrale Abbildquelle die verbindliche Herkunft jedes Rechensystems wird. Heute entsteht kein System aus ihr, und die eine bestehende Abbildquelle führt ausschließlich Abbilder der Arbeitsplatzvirtualisierung | IT-CT |
| Automatisierter Erzeugungslauf, COM-106 | Wann der Erzeugungslauf eingerichtet wird und aus welchem Abbild er liest. Heute sind die bestehenden Abbildfassungen aus von Hand gepflegten Maschinen aufgenommen | IT-CT |
| Takt der Abbilderneuerung, COM-107 | In welchem Takt eine neue Abbildfassung je Definition entsteht und welche Frist ein bestehendes System zur Erneuerung hat, COM-07. Heute reichen die eingefrorenen Fassungen der gehärteten Windows-Abbilder von 4.0.4 bis 5.1.1 | IT-CT |
| Härtungsbaseline, COM-67 | Welche Baseline für Windows und für Linux gilt und wie sie zum bezogenen Abbild passt. Ohne eine benannte Baseline ist die Gastkonfigurationsprüfung nach COM-66 inhaltlich nicht bestimmt. Die Festlegung erfolgt unter Mitwirkung von SO-SEC | IT-CT |
| Abdeckung der Gastkonfigurationsprüfung, COM-66 | Die Prüfung auf alle Rechensysteme ausrollen und die zu bewertenden Regeln festlegen. Heute trägt sie 10 der 18 Systeme, und genau die Systeme ohne Prüfung erzeugen die Abweichungen dieser Familie | IT-CT |
| Überwachung der Dateiintegrität, COM-68 | Ob die Überwachung aktiviert wird und für welche Systeme mit administrativer Funktion. Heute ist sie im Serverschutzplan abgeschaltet | IT-CT |
| Grenzwerte am Endpunktschutz, COM-63 | Welches Alter der Erkennungsdaten und welcher Abstand zur letzten vollständigen Prüfung als Abweichung gelten. Die Vorfassung nannte zwei und sieben Tage ohne Beleg | IT-CT |
| Schlüsselhoheit der Datenträger, COM-41 | Für welche Schutzbedarfsklasse ein von der Bank verwalteter Schlüssel verlangt ist, und bei Zustimmung die Verschlüsselungsgruppen je Region und das Verfahren für den Schlüsselverlust. Die Umstellung eines bestehenden Datenträgers verlangt eine Unterbrechung. Die Festlegung erfolgt gemeinsam mit Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.5 Kryptographie und Schlüsselverwaltung | IT-CT |
| Zonenzuordnung und Datenträgerredundanz, COM-94 und COM-39 | Ob produktive Systeme zonengebunden und ihre Datenträger zonenredundant ausgelegt werden. Beides ist nachträglich nicht änderbar und bedeutet einen Neuaufbau | IT-CT |
| Datenträgerklasse, COM-38 | Welche Leistungsstufe ein produktives Einzelsystem trägt. Der Hersteller bindet den höheren Verfügbarkeitswert einer Einzelmaschine an die höhere Stufe | IT-CT |
| Verfügbarkeitsmodell, COM-95 | Welcher Workload auf mehreren Instanzen laufen muss und welcher als Einzelmaschine zulässig ist. Daran hängt die Aussage des Schutzprofils V2 | IT-CT |
| Regionales Ausweichverfahren | Ob für Rechensysteme ein regionales Ausweichverfahren angeboten wird und in welcher Form, also über die Wiederherstellung aus der Sicherung oder über eine laufende Replikation | IT-CT |
| Zweite Abbildquelle, COM-105 | Ob eine zweite Abbildquelle in einer anderen Region entsteht. Ohne sie ist die Neuerstellung von Systemen bei einer regionalen Störung blockiert | IT-CT |
| Zuordnung zu einem Sicherungsprofil, COM-74 | Auf welche wenigen Profile die heutigen Einzelrichtlinien überführt werden. Der Aufbau der Richtlinien selbst liegt in Familie 14 Backup & Recovery Services, Abschnitt 1.6 Sicherungsrichtlinien und Aufbewahrung | IT-CT |
| Anwendungskonsistenz, COM-78 | Je System festlegen, ob die Sicherung anwendungskonsistent erfolgt und wo eine anwendungseigene Sicherung hinzutritt. Betroffen sind die Systeme mit einer Datenbank oder mit einer Zertifikats- und Zugangsverwaltungsfunktion | IT-CT |
| Wiederherstellungsproben, COM-81 | Umfang, Rhythmus und Nachweisform der Proben, getrennt nach Maschine, Datenträger und Datei. Ohne diese Festlegung bleiben die Planungswerte der Wiederanlaufkette in Abschnitt 2.3 offen | IT-CT |
| Summe der Wiederanlaufkette, Abschnitt 2.3 | Welchen Planungswert die mit festzulegen gekennzeichneten Glieder tragen, damit die Summe der Glieder von IT-CT bildbar wird. Die Festlegung setzt die Proben nach COM-81 voraus | IT-CT |
| Sperren gegen Löschen, COM-15 | Das Sperrmodell für Rechensysteme, Datenträger und die Abbildquelle festlegen und das Lösen der Sperre im Stilllegungs- und Wiederherstellungsverfahren mitregeln | IT-CT |
| Gemeinsame Wartungsfenster, COM-52 und COM-53 | Die gemeinsamen Fenster je Umgebungsstufe und Betriebsklasse festlegen, die heutigen Einzelkonfigurationen darauf überführen, die Zeitzone auf die örtliche umstellen und die Fenster am Veröffentlichungstermin des Herstellers ausrichten | IT-CT |
| Aktualisierungsfristen, COM-56 | Die Frist je Einstufung und das Verfahren für eine überschrittene Frist. Daran hängt die Bewertung der heute offenen Sicherheitsaktualisierungen auf den Linux-Systemen | IT-CT |
| Administrativer Zugangsweg, COM-24 | Den Zugangsweg verbindlich beschreiben und entscheiden, ob ein zweiter Weg für den Fall einer Störung der Zugangsverwaltung selbst angeboten wird. Heute besteht kein zweiter Weg, und die Zugangsverwaltung läuft auf Rechensystemen dieser Familie | IT-CT |
| Umgang mit gefundenen Geheimnissen, COM-35 | Das Verfahren für ein auf einem System gefundenes Zugangsdatum, einschließlich Sperrung, Ersatz, Ursachenklärung und Meldeweg. Die Vorfallsbearbeitung liegt bei SO-SEC, die technische Maßnahme bei IT-CT | IT-CT |
| Lizenzmodell und Reservierung, COM-101 und COM-102 | Ob die Anrechnung bestehender Lizenzen genutzt wird und für welche Systeme eine Reservierung der Kapazität oder der Laufzeit vorgesehen ist. Beide Entscheidungen sind verschieden, weil allein die Reservierung der Kapazität die Verfügbarkeit einer Größe in einer Zone sichert | IT-CT |
| Benennung des Altbestands, COM-12 | Die Abweichungen in der Benennung bereinigen und entscheiden, ob dafür ein Neuaufbau in Kauf genommen wird. Betroffen sind Netzschnittstellen mit einem älteren Aufbau | IT-CT |
| Stilllegungsverfahren, COM-16 | Das Verfahren verbindlich beschreiben und auf den Altbestand anwenden. Offen sind die Sicherungsobjekte stillgelegter Systeme mit aufbewahrten Daten, eine Momentaufnahme aus einer Migration und die Datenträger eines dauerhaft angehaltenen Systems | IT-CT |
| Schwellen der Signale, COM-91 | Welche Schwelle und welchen Zeitraum jedes mengen- und zeitabhängige Signal trägt. Die Festlegung setzt das erwartete Lastverhalten nach COM-125 voraus | IT-CT |
| Einrichtung der fehlenden Signale, COM-91 | Die Signale für Härtungsrückfall, öffentliche Adressierung, Geheimnisfund und Ausfall des Schutzagenten einrichten. Heute besteht ein Drittel der Signale dieser Familie | IT-CT |
| Bearbeitung ausgelöster Signale | Dass ein ausgelöstes Signal in einem Vorgang geführt und abgeschlossen wird. Der Zustellweg und das Bearbeitungsverfahren liegen in Familie 13 Monitoring & Observability, Abschnitt 1.8 Visualisierung, Alarmierung und Betriebsübergabe und sind Voraussetzung dafür, dass Abschnitt 1.10 wirkt | IT-CT |
| Selbstverwaltete Rechenknoten, COM-120 | Wie ein Rechenknoten behandelt wird, den ein Plattformdienst selbst erzeugt, und ob dafür eine befristete und begründete Ausnahme geführt wird. Die betroffenen Knoten tragen weder vertrauenswürdigen Start noch Verschlüsselung auf dem Host und sind in ihrer Konfiguration nicht beeinflussbar | IT-CT |
| Einordnung der Arbeitsplatzvirtualisierung | Wo die Arbeitsplatzvirtualisierung im Servicekatalog geführt wird. Sie ist keiner der sechzehn Servicefamilien zugeordnet, und die einzige bestehende Abbildquelle dient ausschließlich ihren Sitzungshostabbildern. Daran hängt, ob diese Abbildquelle Gegenstand dieses Briefs ist | IT-CT |
| Verfügbarkeitszusage und Servicezeiten | Ob für diesen Service eine verbindliche interne Verfügbarkeitszusage und eine Servicezeit entstehen, und mit welchem Wert | IT-CT |
| Höherer Schutzbedarf als T2 und I2 | Welche Ausgestaltung ein System über dem angebotenen Profil erhält, insbesondere ein System mit einer administrativen Funktion für andere Systeme. Die Festlegung erfolgt unter Mitwirkung von SO-SEC | IT-CT |
| Durchsetzungsort je Sollwert, Abschnitt 1.13 | Welche Vorgabe dieses Briefs am Baustein, an einer zentralen Leitplanke oder über ein Verfahren durchgesetzt wird. Eine Vorgabe ohne einen dieser drei Orte ist nicht durchsetzbar | IT-CT |
| Technische Befristung der Ausnahmen, COM-118 | Wie eine Ausnahme technisch befristet wird, so dass sie mit Ablauf der Frist von selbst endet. Heute trägt keine der bestehenden Ausnahmen ein Ablaufdatum | IT-CT |
| Kennzahlen zur Steuerung der Familie | Die Kennzahlen mit Definition, Quelle, Startwert und Zielwert festlegen. Sie betreffen den Gleichstand der Abbildfassungen, die Einhaltung der Aktualisierungsfristen, die Abdeckung der Gastkonfigurationsprüfung, die Erfolgsquote der Sicherungsläufe, den Anteil geprobter Wiederherstellungen und die Kosten je System | IT-CT |
| Angaben des Workload-Teams, COM-122 bis COM-124 | Wie Klassifizierung, Wiederanlaufzeit und tolerierbarer Datenverlust je System erfasst und mit dem System verbunden werden, damit sie bei einer Wiederherstellung vorliegen | Workload-Team |

### 5.2 Abgleich mit dem Bestand

Stichtag 07.12.2026. Grundlage sind neun Abfragen über die Konfigurationsdaten der Plattform, nämlich die virtuellen Maschinen, die Skalierungsgruppen, die verwalteten Datenträger, die Abbildquelle mit ihren Definitionen und Fassungen, die Verfügbarkeitszone je Maschine, die Verfügbarkeitszone je Skalierungsgruppe, die Erweiterungen je Maschine, die Netzschnittstellen und die Zuordnung der Abbildfassungen. Alle neun sind vollständig. Eine Maschine ist zur Kontrolle zusätzlich unmittelbar beim Dienst abgefragt worden, und die Antwort bestätigt die Auswertung.

Mengengerüst: Der Rechenbestand trägt am Stichtag 21 virtuelle Maschinen, 44 Skalierungsgruppen und 66 verwaltete Datenträger. Zu dieser Familie gehören davon 18 Maschinen, nämlich 15 mit Windows und 3 mit Linux, und 21 Datenträger, nämlich 18 Betriebssystem- und 3 Datendatenträger. Nicht zu dieser Familie gehören die 44 Skalierungsgruppen mit 67 laufenden Instanzen und 40 Datenträgern, die ausschließlich Knotenpools von Kubernetes-Clustern bilden, sowie 3 Maschinen und 5 Datenträger, die ein Datenanalysedienst selbst erzeugt und verwaltet. Alle 18 Maschinen dieser Familie liegen in Germany West Central und gehören IT-CT selbst. Kein Rechensystem gehört einem Workload-Team.

Was diese Erhebung nicht erreicht: Sie liest die Konfiguration der Rechenressourcen. Sie erreicht nicht die Wartungskonfigurationen, nicht die Sicherungsrichtlinien und die Einstellungen der Tresore, nicht die zugewiesenen Richtlinien und ihre Ausnahmen, nicht den Ausbaustand des Serverschutzplans, nicht die Ressourcensperren, nicht die Momentaufnahmen, nicht die Signalregeln und nicht die Zuordnung einer Maschine zu Subnetz und Sicherheitsgruppe. Jeder Prüfpunkt, der davon abhängt, trägt den Befund nicht belegt, zu prüfen. Eine Zahl aus einem früheren Durchgang wird nicht als heutiger Befund geführt.

Bereitstellung, Abbild und Härtung

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| COM-01 Angebotsgrundsatz | gegenstandslos am Stichtag. Kein Rechensystem gehört einem Workload-Team, so dass die Regel bisher auf keinen Antrag angewandt wurde | Entscheidung zum Angebotscharakter nach 5.1 treffen |
| COM-02 Bereitstellung über den zentralen Weg | nicht belegt, zu prüfen. Die Erhebung unterscheidet nicht, welche Maschine über den Bereitstellungsweg und welche von Hand entstanden ist | Merkmal der Herkunft je Maschine erfassen und auswertbar machen |
| COM-03 Vertrauenswürdiger Start | erfüllt. Alle 18 Maschinen tragen den vertrauenswürdigen Start mit aktivem sicherem Start und aktivem virtuellem Sicherheitsmodul | Zustand über eine Leitplanke sichern |
| COM-04 Nachweis der Startintegrität | nicht erfüllt. Die Erweiterung für den Nachweis kommt in den 77 erhobenen Erweiterungen nicht vor. Der vertrauenswürdige Start wirkt damit technisch, ohne überwacht zu werden | Erweiterung auf allen 18 Maschinen einrichten und den Befund an ein Signal binden |
| COM-05 Verschlüsselung auf dem Host | erfüllt. Auf allen 18 Maschinen aktiv | Zustand über eine Leitplanke sichern |
| COM-06 Abbildquelle | nicht erfüllt. Keine der 18 Maschinen bezieht ihr Abbild aus der Abbildquelle der Bank. 10 Maschinen nutzen ein extern gehärtetes Windows-Abbild, 5 ein nicht gehärtetes Herstellerabbild und 3 ein Linux-Abbild eines Dritten | Entscheidung nach 5.1 treffen und den Erzeugungslauf einrichten |
| COM-07 Abbildstand | nicht erfüllt. Alle 18 Maschinen sind mit der Angabe der jeweils jüngsten Fassung erstellt worden. Die dabei aufgelöste Fassung bleibt danach stehen, so dass bei den extern gehärteten Windows-Abbildern Fassungen von 4.0.4 bis 5.1.1 gleichzeitig im Betrieb sind | Frist für die Erneuerung nach 5.1 festlegen und den Bestand nachziehen |
| COM-08 Maschinengröße | teilweise erfüllt. 11 der 18 Maschinen laufen auf einer Größe mit vorhersagbarer Leistung, nämlich 6 rechenoptimiert, 3 Allzweck und 2 speicheroptimiert. 7 Maschinen laufen auf einer verbrauchsgesteuerten Größe | Je der 7 Maschinen prüfen, ob die Last eine vorhersagbare Größe verlangt |
| COM-09 Kapazitätsklasse | erfüllt. Keine der 18 Maschinen nutzt jederzeit entziehbare Kapazität | Keine Maßnahme |
| COM-10 Zugelassene Erweiterungen | teilweise erfüllt. Alle 18 Maschinen tragen den Überwachungsagenten und den Endpunktschutz, alle 15 Windows-Maschinen zusätzlich den Schadsoftwareschutz. Alle 77 Erweiterungen melden einen erfolgreichen Zustand. Eine Maschine trägt eine Erweiterung für den Zugangszurücksetzung und eine ein eigenes Startskript, die beide nicht zum Satz der vier freigegebenen gehören | Die beiden abweichenden Erweiterungen je Maschine begründen oder entfernen |
| COM-11 Nachführung der Erweiterungen | nicht belegt, zu prüfen. Die Abfrage liest den Zustand und den Typ je Erweiterung, nicht aber die Einstellung zur automatischen Nachführung | Einstellung je Erweiterung in die Erhebung aufnehmen |
| COM-12 Benennung | teilweise erfüllt. Alle 18 Maschinen und alle 21 Datenträger folgen dem Aufbau. Die Benennung der Netzschnittstellen ist nicht ausgewertet | Benennung der Netzschnittstellen auswerten und den Altbestand nach 5.1 bereinigen |
| COM-13 Kennzeichnung | nicht belegt, zu prüfen. Die Kennzeichen sind in der Abfrage enthalten, aber nicht gegen den vollständigen Satz der sieben geforderten ausgewertet | Kennzeichen je Maschine gegen den geforderten Satz auswerten |
| COM-14 Umgebungstrennung | nicht belegt, zu prüfen. Alle 18 Maschinen tragen die produktive Umgebungsstufe im Namen. Eine Aussage über die Trennung verlangt die Zuordnung zu Abonnement und Netz, die nicht erhoben ist | Zuordnung zu Abonnement und Netz je Maschine erheben |
| COM-15 Sperre gegen Löschen | nicht belegt, zu prüfen. Ressourcensperren sind nicht Gegenstand dieser Erhebung | Ressourcensperren je Maschine und Datenträger erheben |
| COM-16 Stilllegung | nicht erfüllt. Der Sicherungstresor führt zwei Objekte für Maschinen, die im Bestand nicht mehr vorkommen, beide mit angehaltenem Schutz und aufbewahrten Daten. Eine Maschine ist angehalten und freigegeben, während ihre zwei Datenträger weiter bestehen | Stilllegungsverfahren nach 5.1 festlegen und auf diese drei Fälle anwenden |

Netzanbindung und administrative Erreichbarkeit

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| COM-17 Netzanbindung im freigegebenen Subnetz | nicht belegt, zu prüfen. Die Zuordnung Maschine zu Subnetz führt über die Netzschnittstelle und ist in dieser Erhebung nicht aufgelöst | Zuordnung je Maschine erheben, gemeinsam mit Familie 05 Networking & Connectivity, Abschnitt 1.4 Segmentierung auf Subnetzebene |
| COM-18 Keine öffentliche Adresse | erfüllt. Keine der 18 Maschinen trägt an einer ihrer Netzschnittstellen eine öffentliche Adresse. Die Prüfung ist über die Netzschnittstellen und nicht über die Maschine geführt, weil die Adresse an der Adresskonfiguration der Schnittstelle hängt | Zustand über eine Leitplanke sichern |
| COM-19 Ausgehender Pfad | nicht belegt, zu prüfen. Der ausgehende Pfad ergibt sich aus der Wegetabelle des Subnetzes und nicht aus der Maschine | Gemeinsam mit Familie 05 Networking & Connectivity, Abschnitt 1.3 Routing und erzwungener Pfad erheben |
| COM-20 Ort der Filterung | nicht belegt, zu prüfen. Die Sicherheitsgruppe an der Netzschnittstelle ist in dieser Erhebung nicht ausgewertet | Sicherheitsgruppen je Netzschnittstelle erheben |
| COM-21 Namensauflösung | nicht belegt, zu prüfen. Die Auflösungsserver an der Netzschnittstelle sind nicht ausgewertet | Einstellung je Netzschnittstelle erheben |
| COM-22 Weiterleitung von Verkehr | nicht belegt, zu prüfen. Gleiche Begründung wie bei COM-21 | Einstellung je Netzschnittstelle erheben |
| COM-23 Beschleunigte Netzanbindung | nicht belegt, zu prüfen. Gleiche Begründung wie bei COM-21 | Einstellung je Netzschnittstelle erheben |
| COM-24 Administrativer Zugang | nicht belegt, zu prüfen. Der genutzte Zugangsweg ist aus der Konfiguration der Maschine nicht ablesbar. Eine Maschine trägt eine Erweiterung zur Zurücksetzung des Zugangs, was auf einen Weg neben dem privilegierten Zugang hindeutet | Zugangswege je Maschine nachweisen und die eine Erweiterung klären |
| COM-25 Kein unmittelbarer Fernzugang | nicht belegt, zu prüfen. Die Erreichbarkeit der Verwaltungsports ergibt sich aus den Sicherheitsgruppen und nicht aus der Maschine | Gemeinsam mit Familie 05 Networking & Connectivity, Abschnitt 1.4 Segmentierung auf Subnetzebene erheben |
| COM-26 Veröffentlichung einer Anwendung | nicht belegt, zu prüfen. Keine der 18 Maschinen trägt eine veröffentlichte Anwendung eines Workload-Teams, weil keine einem Workload-Team gehört | Mit dem ersten Workload erneut prüfen |

Identitäten, Berechtigungen und Geheimnisse

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| COM-27 Trennung der Ebenen | nicht belegt, zu prüfen. Die Trennung zeigt sich allein in den Rollenzuweisungen, die nicht Gegenstand dieser Erhebung sind | Rollenzuweisungen je Maschine erheben, gemeinsam mit Familie 15 Identity & Access Services, Abschnitt 1.5 Rollenmodell, Fachrollen und Vergabeebenen |
| COM-28 Rollen auf der Ressource | nicht belegt, zu prüfen. Gleiche Begründung wie bei COM-27 | Rollenzuweisungen je Maschine erheben |
| COM-29 Zugang zum Betriebssystem | nicht belegt, zu prüfen. Die Kennungen im Gastbetriebssystem sind über den Ressourcengraphen nicht erreichbar | Nachweis aus der zentralen Zugangsverwaltung führen |
| COM-30 Lokale Konten | nicht belegt, zu prüfen. Gleiche Begründung wie bei COM-29 | Nachweis aus der Gastkonfigurationsprüfung führen, sobald COM-66 erfüllt ist |
| COM-31 Anmeldung mit Kennwort | nicht belegt, zu prüfen. Die Einstellung liegt im Gastbetriebssystem und ist in dieser Erhebung nicht ausgewertet. Ein Vorbefund aus einem früheren Durchgang wies sie auf den Linux-Maschinen als aktiv aus | Einstellung je Linux-Maschine erneut erheben und abschalten |
| COM-32 Verzeichnisanbindung | teilweise erfüllt. 14 der 15 Windows-Maschinen tragen die Erweiterung für die Verzeichnisanbindung. Eine Testmaschine trägt sie nicht | Bei der einen Maschine die Anbindung herstellen oder die Abweichung begründen und befristen |
| COM-33 Technische Identität | teilweise erfüllt. 17 der 18 Maschinen tragen eine vom Dienst selbst getragene Identität. Eine Testmaschine trägt keine Identität | Bei der einen Maschine die Identität einrichten |
| COM-34 Keine Geheimnisse auf dem System | nicht belegt, zu prüfen. Der Befund entsteht aus der Datenträgerprüfung des Serverschutzplans, die nicht Gegenstand dieser Erhebung ist | Befunde des Serverschutzplans erheben |
| COM-35 Fund eines Geheimnisses | nicht belegt, zu prüfen. Gleiche Begründung wie bei COM-34 | Befunde des Serverschutzplans erheben und das Verfahren nach 5.1 festlegen |
| COM-36 Geheimnisse im Bereitstellungsweg | nicht belegt, zu prüfen. Der Zustandsspeicher der Konfiguration ist nicht Gegenstand dieser Erhebung | Zustandsspeicher auf Klartextwerte prüfen |

Datenträger und Verschlüsselung

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| COM-37 Datenträgerart | erfüllt. Alle 21 Datenträger dieser Familie sind von der Plattform verwaltete Datenträger. Ein nicht verwalteter Datenträger kommt im gesamten Rechenbestand nicht vor | Keine Maßnahme |
| COM-38 Datenträgerklasse | 20 der 21 Datenträger liegen in der niedrigeren Stufe der Festkörperklasse, einer in der höheren. Damit erreicht keine Maschine außer der einen die höhere Verfügbarkeitszusage für eine Einzelmaschine | Entscheidung nach 5.1 treffen und die betroffenen Datenträger heben |
| COM-39 Redundanz der Ablage | nicht erfüllt. Alle 21 Datenträger sind lokal redundant abgelegt. Keiner ist zonenredundant | Entscheidung nach 5.1 treffen. Eine Umstellung bedeutet einen Neuaufbau |
| COM-40 Verschlüsselung im Ruhezustand | erfüllt. Alle 21 Datenträger sind im Ruhezustand verschlüsselt | Keine Maßnahme |
| COM-41 Schlüsselhoheit | Bei allen 21 Datenträgern liegt die Verschlüsselung auf einem herstellerverwalteten Schlüssel. Kein Datenträger im gesamten Rechenbestand nutzt einen von der Bank verwalteten Schlüssel | Entscheidung nach 5.1 treffen. Ohne sie ist nicht zu beurteilen, ob der Zustand abweicht |
| COM-42 Netzzugriff auf einen Datenträger | erfüllt. Alle 21 Datenträger verweigern jeden Netzzugriff, und der öffentliche Zugriff ist bei allen 21 abgeschaltet | Zustand über eine Leitplanke sichern |
| COM-43 Export eines Datenträgers | nicht belegt, zu prüfen. Ein erteilter Zugriffspfad ist ein zeitweiliger Zustand und am Datenträger nicht dauerhaft erkennbar | Erteilte Zugriffspfade über die Vorgangsprotokollierung auswerten |
| COM-44 Eigene Datenträger für Daten | teilweise erfüllt. Den 18 Betriebssystemdatenträgern stehen 3 Datendatenträger gegenüber. 15 der 18 Maschinen haben damit keinen eigenen Datendatenträger, so dass ihre Anwendungsdaten auf dem Betriebssystemdatenträger liegen oder keine dauerhaften Daten anfallen | Je Maschine klären, welcher der beiden Fälle vorliegt |
| COM-45 Temporärer Datenträger | nicht belegt, zu prüfen. Die Nutzung des temporären Datenträgers liegt im Gastbetriebssystem | Nachweis aus der Gastkonfigurationsprüfung führen, sobald COM-66 erfüllt ist |
| COM-46 Kapazität und Leistung | nicht belegt, zu prüfen. Die Belegung eines Datenträgers entsteht im Gastbetriebssystem und nicht in der Ressource | Auswertung der Messwerte nach COM-86 nachweisen |
| COM-47 Momentaufnahmen | nicht belegt, zu prüfen. Momentaufnahmen sind nicht Gegenstand dieser Erhebung. Ein Vorbefund aus einem früheren Durchgang nannte eine Momentaufnahme aus einer Migration | Momentaufnahmen erheben und gegen Verantwortlichen und Verfallsdatum prüfen |
| COM-48 Verwaiste Datenträger | nicht erfüllt. Im Rechenbestand sind 11 Datenträger keiner Maschine zugeordnet. Sie liegen alle in einer Ressourcengruppe, tragen Namen dynamisch angelegter Kubernetes-Datenträger und sind zwischen 1 und 5 Gigabyte groß. Zehn von ihnen bestehen seit zwei Wochen, einer seit dem Stichtag. Dazu sind 2 Datenträger einer angehaltenen Maschine gebunden, aber ohne laufendes System | Die 11 Datenträger gemeinsam mit Familie 07 Kubernetes Services, Abschnitt 1 Sollkatalog – Zielkonfiguration klären, weil ihr Lebenszyklus dort liegt. Sie laufen außerhalb jeder Maschinenüberwachung und außerhalb jeder Sicherung, weil eine Sicherung einen Datenträger allein über seine Maschine erfasst |

Betriebssystemaktualisierung

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| COM-49 Aktualisierungsdienst | erfüllt. Alle 18 Maschinen sind auf die plattformgesteuerte Aktualisierung gestellt | Zustand über eine Leitplanke sichern |
| COM-50 Steuerung der Aktualisierung | erfüllt. Alle 18 Maschinen stehen auf der Steuerung durch die Plattform, bei den Windows-Maschinen zusätzlich mit aktiver selbsttätiger Aktualisierung des Gastbetriebssystems | Keine Maßnahme |
| COM-51 Wiederkehrende Bewertung | nicht belegt, zu prüfen. Das Ergebnis der Bewertungsläufe ist nicht Gegenstand dieser Erhebung. Ein Vorbefund nannte 17 der 18 Maschinen mit erfolgreicher Bewertung und die angehaltene Maschine ohne | Bewertungsläufe je Maschine erneut erheben |
| COM-52 Gemeinsame Wartungsfenster | nicht belegt, zu prüfen. Wartungskonfigurationen sind nicht Gegenstand dieser Erhebung. Ein Vorbefund nannte je Maschine ein eigenes Fenster | Wartungskonfigurationen erneut erheben und nach 5.1 zusammenführen |
| COM-53 Zeitzone der Fenster | nicht belegt, zu prüfen. Gleiche Begründung wie bei COM-52 | Mit den Wartungskonfigurationen erheben |
| COM-54 Aktualisierungsklassen | nicht belegt, zu prüfen. Gleiche Begründung wie bei COM-52 | Mit den Wartungskonfigurationen erheben |
| COM-55 Neustart im Fenster | nicht belegt, zu prüfen. Gleiche Begründung wie bei COM-52 | Mit den Wartungskonfigurationen erheben |
| COM-56 Fristen je Einstufung | nicht belegt, zu prüfen. Der Sollwert ist inhaltlich offen, und der offene Aktualisierungsstand ist nicht Gegenstand dieser Erhebung. Ein Vorbefund nannte offene sicherheitsrelevante Aktualisierungen auf zwei Linux-Maschinen | Entscheidung nach 5.1 treffen und den offenen Stand erneut erheben |
| COM-57 Aussetzung der Aktualisierung | nicht belegt, zu prüfen. Eine Aussetzung ist am System nicht erkennbar | Ausgesetzte Systeme über das Verfahren nachweisen |
| COM-58 Nachgelagerte Prüfung | nicht belegt, zu prüfen. Das Ergebnis eines Wartungslaufs ist nicht Gegenstand dieser Erhebung | Ergebnisse der Wartungsläufe erheben |
| COM-59 Verteilte Fenster | nicht belegt, zu prüfen. Die Zuordnung Funktion zu Fenster verlangt beide Angaben, und das Fenster fehlt | Mit den Wartungskonfigurationen erheben |
| COM-60 Anwendungskomponenten | gegenstandslos am Stichtag. Auf keiner der 18 Maschinen läuft die Anwendung eines Workload-Teams | Mit dem ersten Workload erneut prüfen |

Schadsoftwareschutz, Schwachstellen und Gastkonfiguration

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| COM-61 Serverschutzplan | nicht belegt, zu prüfen. Der Ausbaustand des Serverschutzplans je Abonnement ist nicht Gegenstand dieser Erhebung | Ausbaustand je Abonnement erheben |
| COM-62 Endpunktschutz | erfüllt. Alle 18 Maschinen tragen die Erweiterung des Endpunktschutzes, nämlich 15 in der Windows- und 3 in der Linux-Ausführung, alle im Zustand erfolgreich | Keine Maßnahme |
| COM-63 Zustand des Endpunktschutzes | nicht belegt, zu prüfen. Der Zustand der Erweiterung sagt nichts über das Alter der Erkennungsdaten und den Abstand zur letzten vollständigen Prüfung | Grenzwerte nach 5.1 festlegen und den Zustand aus dem Schutzdienst auswerten |
| COM-64 Schadsoftwareschutz auf Windows-Systemen | erfüllt. Alle 15 Windows-Maschinen tragen zusätzlich den Schadsoftwareschutz der Plattform | Keine Maßnahme |
| COM-65 Schwachstellenbewertung | nicht belegt, zu prüfen. Die Befunde des Serverschutzplans sind nicht Gegenstand dieser Erhebung | Befunde je Maschine erheben und mit Frist verfolgen |
| COM-66 Gastkonfigurationsprüfung | nicht erfüllt. 10 der 18 Maschinen tragen die Erweiterung, nämlich 7 Windows- und 3 Linux-Maschinen. 8 Windows-Maschinen tragen sie nicht und erzeugen damit weder einen Nachweis noch einen Befund | Erweiterung auf den 8 fehlenden Maschinen einrichten |
| COM-67 Härtungsbaseline | nicht belegt, zu prüfen. Der Sollwert ist inhaltlich offen. Der Bestand zeigt drei verschiedene Abbildherkünfte und bei den gehärteten Windows-Abbildern Fassungen von 4.0.4 bis 5.1.1, so dass heute keine einheitliche Baseline wirkt | Baseline nach 5.1 festlegen und danach den Bestand prüfen |
| COM-68 Überwachung der Dateiintegrität | nicht belegt, zu prüfen. Die Einstellung liegt im Serverschutzplan. Ein Vorbefund wies sie als abgeschaltet aus | Entscheidung nach 5.1 treffen und den Zustand erneut erheben |
| COM-69 Firewall im Gastbetriebssystem | nicht belegt, zu prüfen. Die Einstellung liegt im Gastbetriebssystem | Nachweis aus der Gastkonfigurationsprüfung führen, sobald COM-66 erfüllt ist |
| COM-70 Minimierung | nicht belegt, zu prüfen. Die installierten Dienste und Rollen liegen im Gastbetriebssystem | Gleiche Maßnahme wie bei COM-69 |
| COM-71 Bereitstellung für die Detektion | nicht belegt, zu prüfen. Ob die Ereignisse der Maschinen der Sicherheitsüberwachung zugeleitet werden, ist am System nicht erkennbar | Aufnahmepfad gemeinsam mit Familie 16 Security Services, Abschnitt 1 Sollkatalog – Zielkonfiguration nachweisen |

Sicherung und Wiederherstellung

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| COM-72 Sicherungspflicht | erfüllt. Alle 18 Maschinen dieser Familie sind im Sicherungstresor geführt und stehen im Zustand geschützt. Der Abgleich der Namen gegen die Rohdaten der Sicherungserhebung bestätigt die Deckung je Maschine | Keine Maßnahme |
| COM-73 Zeitpunkt der Zuordnung | nicht belegt, zu prüfen. Der Zeitpunkt der Zuordnung ist am Sicherungsobjekt nicht erkennbar | Merkmal der Herkunft je Maschine erfassen, siehe COM-02 |
| COM-74 Zuordnung zu einem Profil | nicht belegt, zu prüfen. Die Sicherungsrichtlinien sind nicht Gegenstand dieser Erhebung. Ein Vorbefund nannte je Maschine eine eigene Richtlinie in drei Aufbewahrungsmustern | Richtlinien erneut erheben und nach 5.1 zusammenführen |
| COM-75 Frequenz | nicht belegt, zu prüfen. Gleiche Begründung wie bei COM-74. Ein Vorbefund nannte eine Maschine mit nur wöchentlicher Sicherung | Mit den Richtlinien erheben |
| COM-76 Aufbewahrung | nicht belegt, zu prüfen. Gleiche Begründung wie bei COM-74 | Mit den Richtlinien erheben |
| COM-77 Sofortwiederherstellung | nicht belegt, zu prüfen. Gleiche Begründung wie bei COM-74 | Mit den Richtlinien erheben |
| COM-78 Anwendungskonsistenz | nicht belegt, zu prüfen. Die Sicherungsart ist aus der Richtlinie und nicht aus der Maschine ablesbar | Entscheidung nach 5.1 treffen und je Maschine festlegen |
| COM-79 Anwendungseigene Sicherung | gegenstandslos am Stichtag. Auf keiner Maschine läuft die Anwendung eines Workload-Teams | Mit dem ersten Workload erneut prüfen |
| COM-80 Umfang der Sicherung | nicht belegt, zu prüfen. Welche Datenträger eine Sicherung umfasst, ist am Sicherungsobjekt und nicht an der Maschine erkennbar | Umfang je Sicherungsobjekt erheben |
| COM-81 Wiederherstellungsproben | nicht erfüllt. Ein Nachweis einer geprobten Wiederherstellung liegt nicht vor. Damit bleiben sieben der elf Glieder der Wiederanlaufkette in Abschnitt 2.3 ohne belastbaren Planungswert | Umfang, Rhythmus und Nachweisform nach 5.1 festlegen und die erste Probe durchführen |
| COM-82 Sicherung nach der Stilllegung | nicht erfüllt. Zwei Sicherungsobjekte stillgelegter Maschinen stehen auf angehaltenem Schutz mit aufbewahrten Daten, ohne dass die zugehörige Maschine noch besteht | Die beiden Objekte im Stilllegungsverfahren nach 5.1 abschließen |

Protokollierung und Metriken

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| COM-83 Aufnahmeweg | teilweise erfüllt. Alle 18 Maschinen tragen den Überwachungsagenten, nämlich 15 in der Windows- und 3 in der Linux-Ausführung, alle im Zustand erfolgreich. Die Zuordnung zu einer zentral gepflegten Aufnahmeregel ist nicht Gegenstand dieser Erhebung | Zuordnung zur Aufnahmeregel je Maschine erheben, gemeinsam mit Familie 13 Monitoring & Observability, Abschnitt 1.5 Datenaufnahme, Protokollklassen und Agenten |
| COM-84 Pflichtquellen | nicht belegt, zu prüfen. Welche Quellen eine Aufnahmeregel führt, liegt in der Regel und nicht an der Maschine | Mit den Aufnahmeregeln erheben |
| COM-85 Betriebsquellen | nicht belegt, zu prüfen. Gleiche Begründung wie bei COM-84 | Mit den Aufnahmeregeln erheben |
| COM-86 Ausgewertete Metriken | nicht belegt, zu prüfen. Welche Messwerte ausgewertet werden, ist an der Maschine nicht erkennbar | Bestand der Auswertungen gemeinsam mit Familie 13 Monitoring & Observability, Abschnitt 1.8 Visualisierung, Alarmierung und Betriebsübergabe erheben |
| COM-87 Erweiterte Quellen | nicht belegt, zu prüfen. Gleiche Begründung wie bei COM-84. Der Prüfpunkt ist bei den Maschinen mit administrativer Funktion vordringlich, weil der Sollwert dort eine dauerhafte Protokollierung verlangt | Mit den Aufnahmeregeln erheben und die Maschinen mit administrativer Funktion zuerst prüfen |
| COM-88 Zeitbezug | nicht belegt, zu prüfen. Die Zeitquelle liegt im Gastbetriebssystem | Nachweis aus der Gastkonfigurationsprüfung führen, sobald COM-66 erfüllt ist |
| COM-89 Startdiagnose | erfüllt. Auf allen 18 Maschinen ist die Startdiagnose aktiv und nutzt die herstellerverwaltete Ablage, so dass kein eigenes Speicherkonto nötig ist | Keine Maßnahme |
| COM-90 Keine Ressourcenprotokolle der Maschine | erfüllt als Feststellung. Eine virtuelle Maschine bietet an ihrer Ressource keine Protokollkategorie an, so dass der Nachweis über einen Vorgang an der Ressource aus der zentralen Vorgangsprotokollierung und der Nachweis über einen Vorgang im System aus den Quellen des Betriebssystems stammt | Zusammenhang mit Familie 13 Monitoring & Observability, Abschnitt 1.5 Datenaufnahme, Protokollklassen und Agenten abgleichen |

Alarmierung

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| COM-91 Einrichtung der Signale | nicht belegt, zu prüfen. Die Signalregeln sind nicht Gegenstand dieser Erhebung. Ein Vorbefund nannte je Landing Zone fünf Regeln und damit ein Drittel der fünfzehn Signale dieser Familie, wobei die Signale für Härtungsrückfall, öffentliche Adressierung, Geheimnisfund und Ausfall des Schutzagenten fehlten | Bestand der Signalregeln erneut erheben und die fehlenden nach 5.1 einrichten |
| COM-92 Empfängerklasse je Signal | nicht belegt, zu prüfen. Gleiche Begründung wie bei COM-91. Ein Vorbefund nannte alle bestehenden Regeln in derselben Einordnung und ohne Abstufung der Empfänger | Mit dem Bestand der Signalregeln erheben |
| COM-93 Voraussetzung der systemnahen Signale | erfüllt. Der Überwachungsagent läuft auf allen 18 Maschinen, so dass ein systemnahes Signal einrichtbar ist | Keine Maßnahme an der Voraussetzung |

Verfügbarkeit, Zonen und Lebenszyklus

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| COM-94 Zonenzuordnung | nicht erfüllt. 5 der 18 Maschinen tragen eine Zonenzuordnung, eine in Zone 1 und vier in Zone 2. 13 Maschinen tragen keine und sind regional und nicht zonengebunden | Entscheidung nach 5.1 treffen. Eine nachträgliche Zuordnung bedeutet einen Neuaufbau |
| COM-95 Redundanz oberhalb der Einzelmaschine | nicht belegt, zu prüfen. Verfügbarkeitsgruppen und Lastverteilung sind nicht Gegenstand dieser Erhebung. Der Verfügbarkeitsanspruch je System liegt ebenfalls nicht vor, so dass nicht zu beurteilen ist, wo der Sollwert greift | Entscheidung nach 5.1 treffen und den Anspruch je System nach COM-135 erheben |
| COM-96 Verteilung redundanter Systeme | teilweise erfüllt. Von den zonengebundenen Maschinen bilden zwei Paare dieselbe Funktion. Das eine Paar liegt in Zone 1 und Zone 2 und erfüllt den Sollwert. Das andere Paar liegt vollständig in Zone 2 und erfüllt ihn nicht | Das zweite Paar auf zwei Zonen verteilen, was einen Neuaufbau einer der beiden Maschinen bedeutet |
| COM-97 Selbstheilung der Plattform | erfüllt. Die Leistung erbringt der Hersteller ohne Zutun des Betriebs | Keine Maßnahme |
| COM-98 Änderung der Maschinengröße | nicht belegt, zu prüfen. Eine Größenänderung ist am System nicht als Vorgang erkennbar | Größenänderungen über die Vorgangsprotokollierung auswerten |
| COM-99 Lebenszyklus des Betriebssystems | erfüllt. Alle 15 Windows-Maschinen laufen auf Windows Server 2022, alle 3 Linux-Maschinen auf Ubuntu 22.04 oder 24.04. Alle drei Fassungen liegen innerhalb des Herstellersupports | Die Supportenden nachhalten, insbesondere für Ubuntu 22.04 |
| COM-100 Lebenszyklus der Maschinengrößen | nicht belegt, zu prüfen. Ob eine der im Bestand genutzten Größen abgekündigt ist, ist nicht gegen die Abkündigungsliste des Herstellers geprüft | Genutzte Größen gegen die Abkündigungsliste prüfen |
| COM-101 Lizenzmodell | nicht belegt, zu prüfen. Der Sollwert ist inhaltlich offen. Ein Vorbefund nannte keine Maschine mit Anrechnung einer bestehenden Lizenz | Entscheidung nach 5.1 treffen |
| COM-102 Kapazitätsreservierung | nicht erfüllt. Keine der 18 Maschinen gehört einer Reservierung der Kapazität an. Damit ist die Verfügbarkeit ihrer Größe in ihrer Zone nicht gesichert, was für einen Neuaufbau nach einem Zonenausfall gilt | Entscheidung nach 5.1 treffen |

Abbildverwaltung

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| COM-103 Zentrale Abbildquelle | nicht erfüllt. Es besteht genau eine Abbildquelle. Keine der 18 Maschinen und keine der 44 Skalierungsgruppen bezieht ihr Abbild aus ihr. Sie führt ausschließlich Abbilder für Sitzungshosts der Arbeitsplatzvirtualisierung | Entscheidung nach 5.1 treffen, dazu die Einordnung der Arbeitsplatzvirtualisierung klären |
| COM-104 Trennung von Produktion und Test | nicht erfüllt. Es besteht eine einzige Abbildquelle und damit keine Trennung | Mit der Entscheidung zu COM-103 regeln |
| COM-105 Zweite Abbildquelle | nicht erfüllt. Eine zweite Abbildquelle in einer anderen Region besteht nicht | Entscheidung nach 5.1 treffen |
| COM-106 Erzeugung einer Abbildfassung | nicht erfüllt. Die vier bestehenden Abbildfassungen sind aus von Hand gepflegten Maschinen aufgenommen, was der Name einer der beiden Abbilddefinitionen ausdrücklich sagt | Erzeugungslauf nach 5.1 einrichten |
| COM-107 Takt der Erneuerung | nicht belegt, zu prüfen. Der Sollwert ist inhaltlich offen. Die vier Fassungen tragen die Nummern 1.0.0, 2.0.0, 1.0.0 und 1.1.0 ohne erkennbaren Takt | Entscheidung nach 5.1 treffen |
| COM-108 Prüfung vor der Freigabe | nicht erfüllt. Keine der 4 Fassungen ist von der Auswahl als jüngste Fassung ausgeschlossen, so dass eine nicht geprüfte Fassung in eine Bereitstellung gelangen würde | Prüfung vor der Freigabe einrichten und den Ausschluss setzen |
| COM-109 Verfall und Aufbewahrung | nicht erfüllt. Keine der 4 Fassungen trägt ein Verfallsdatum | Verfallsdatum je Fassung setzen |
| COM-110 Benennung der Definition | teilweise erfüllt. Die eine Definition nennt das gehärtete Abbild, die andere nennt ihre Erzeugungsart von Hand und nicht Hersteller, Angebot und Variante des zugrunde liegenden Abbilds | Benennung der zweiten Definition nachziehen |
| COM-111 Eigenschaft für den vertrauenswürdigen Start | teilweise erfüllt. Eine der beiden Definitionen trägt die Eigenschaft, die andere steht auf dem Standardtyp. Aus der zweiten entstehende Maschinen können den vertrauenswürdigen Start nicht nutzen | Eigenschaft an der zweiten Definition setzen, was eine neue Definition verlangt |
| COM-112 Redundanz der Ablage | nicht belegt, zu prüfen. Die Ablageart der Abbildfassungen ist in dieser Erhebung nicht ausgewertet. Ein Vorbefund nannte 3 der 4 Fassungen zonenredundant und eine lokal redundant | Ablageart je Fassung erneut erheben |
| COM-113 Repliken | nicht erfüllt. Alle 4 Fassungen haben genau eine Replik in genau einer Region | Zahl der Repliken nach der erwarteten Zahl gleichzeitiger Bereitstellungen bemessen |
| COM-114 Zugriff auf die Abbildquelle | nicht belegt, zu prüfen. Die Rollenzuweisungen an der Abbildquelle sind nicht Gegenstand dieser Erhebung | Rollenzuweisungen an der Abbildquelle erheben |

Durchsetzung und Abweichungsnachweis

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| COM-115 Erzwingung der Härtung | teilweise erfüllt. Die Einheitlichkeit bei vertrauenswürdigem Start, Verschlüsselung auf dem Host, Startdiagnose, Steuerung der Aktualisierung, Überwachungsagent und Endpunktschutz über alle 18 Maschinen spricht für eine wirksame Erzwingung. Die Streuung bei Gastkonfigurationsprüfung, Zonenzuordnung, Datenträgerredundanz und Abbildherkunft zeigt, dass sie dort nicht wirkt | Leitplanken für die vier abweichenden Themen zuweisen |
| COM-116 Wirkungsweise der Leitplanke | nicht belegt, zu prüfen. Welche Leitplanke zugewiesen ist und ob sie verhindert oder allein meldet, ist nicht Gegenstand dieser Erhebung | Zugewiesene Leitplanken und ihre Wirkungsweise je Sollwert erheben |
| COM-117 Abweichungsbericht | nicht belegt, zu prüfen. Ein fortlaufender Abgleich je Maschine liegt nicht vor. Dieser Abgleich ist eine Momentaufnahme | Fortlaufende Auswertung einrichten |
| COM-118 Befristung einer Ausnahme | nicht belegt, zu prüfen. Die Ausnahmen sind nicht Gegenstand dieser Erhebung. Ein Vorbefund nannte keine Ausnahme mit einem Ablaufdatum | Ausnahmen erneut erheben und nach 5.1 technisch befristen |
| COM-119 Prüfung des Bestands | teilweise erfüllt. Die Prüfung findet im Rahmen dieser Durchgänge statt, ein fester Rhythmus ist nicht festgelegt | Rhythmus festlegen und den Bericht an einen Empfänger binden |
| COM-120 Selbstverwaltete Rechenknoten | nicht erfüllt. Die 3 Maschinen des Datenanalysedienstes tragen keinen vertrauenswürdigen Start, keine Verschlüsselung auf dem Host, keine Startdiagnose, keine einzige Erweiterung, keine plattformgesteuerte Aktualisierung und keine Sicherung. Sie sind in ihrer Konfiguration nicht beeinflussbar und wechseln ihre Instanzen binnen eines Tages | Entscheidung nach 5.1 treffen und bis dahin eine befristete und begründete Ausnahme führen. Die Behandlung ist gemeinsam mit Familie 11 Data & Analytics Services, Abschnitt 1 Sollkatalog – Zielkonfiguration zu klären |

Einordnung der Befunde. Die Lage dieser Familie ist zweigeteilt, und das ist der eigentliche Befund. Die Härtung der Maschine selbst ist über alle 18 Systeme einheitlich erreicht, nämlich vertrauenswürdiger Start, Verschlüsselung auf dem Host, keine öffentliche Adresse, Datenträger mit verweigertem Netzzugriff, plattformgesteuerte Aktualisierung, Überwachungsagent, Endpunktschutz, Startdiagnose und eine erfolgreiche Sicherung. Die Umgebung um die Maschine herum trägt dagegen die Lücken, nämlich eine Abbildquelle, aus der nichts entsteht, lokal redundante Datenträger, eine Zonenzuordnung bei 5 von 18 Maschinen, eine Gastkonfigurationsprüfung bei 10 von 18 und keine Wiederherstellungsprobe. Ein Angreifer oder ein Ausfall träfe deshalb nicht die Maschine, sondern die Fähigkeit, sie nach einem Schaden wieder herzustellen.

Der gewichtigste einzelne Befund ist die fehlende Wiederherstellungsprobe nach COM-81. Die Sicherung aller 18 Maschinen läuft und meldet Erfolg, aber es ist zu keinem Zeitpunkt gezeigt worden, dass aus einem dieser Sicherungspunkte eine arbeitsfähige Maschine entsteht. Daran hängen sieben der elf Glieder der Wiederanlaufkette in Abschnitt 2.3 und fünf der vierzehn Fehlerbilder in Abschnitt 2.2. Eine gelaufene Sicherung ohne geprobte Wiederherstellung ist ein Nachweis über den Lauf und nicht über die Rückfallebene.

Der zweite gewichtige Befund trifft die Erneuerungsfähigkeit. Keine Maschine entsteht aus der Abbildquelle der Bank, die vier bestehenden Abbildfassungen sind von Hand aufgenommen, keine trägt ein Verfallsdatum, keine ist von der Auswahl als jüngste Fassung ausgeschlossen, es besteht nur eine Replik in nur einer Region und eine zweite Abbildquelle fehlt. Damit ist die Fähigkeit, ein System neu aufzubauen, von einem einzelnen regionalen Dienst und von einer von Hand gepflegten Fassung abhängig. Das wirkt genau in dem Fall zusammen mit dem ersten Befund, in dem beide gebraucht werden, nämlich beim Neuaufbau nach einem Verlust.

Der dritte Befund ist die Gruppe der 3 selbstverwalteten Rechenknoten. Sie weichen an sechs Prüfpunkten gleichzeitig ab, und keiner davon ist durch eine Einstellung behebbar, weil der Datendienst sie selbst erzeugt. Sie sind die einzige Gruppe im Rechenbestand, auf die mehrere Befunde zugleich zutreffen. Die 11 ungebundenen Kubernetes-Datenträger sind der kleinere, aber gleichartige Fall. Beide zeigen dasselbe Muster, nämlich dass eine Rechenressource, die ein anderer Dienst erzeugt, die Vorgaben dieser Familie nicht erreicht und in keinem anderen Dokument einen Prüfpunkt findet.

Der vierte Befund ist die Lesbarkeit des eigenen Zustands. 67 der 120 Prüfpunkte tragen den Befund nicht belegt, zu prüfen, und sie gehen auf neun Erhebungsgrenzen zurück. Die Erhebung erreicht die Rechenressourcen, nicht aber die Wartungskonfigurationen, die Sicherungsrichtlinien, die Richtlinien und Ausnahmen, den Serverschutzplan, die Ressourcensperren, die Momentaufnahmen, die Signalregeln, die Netzzuordnung und alles, was im Gastbetriebssystem liegt. Der letzte Punkt ist der schwerwiegendste, weil acht Sollwerte dieses Briefs im Gastbetriebssystem wirken und ihr Nachweis allein über die Gastkonfigurationsprüfung zu führen ist, die auf 8 von 18 Maschinen fehlt. Solange COM-66 nicht erfüllt ist, bleibt der Zustand dieser acht Sollwerte auf diesen Maschinen unbekannt und nicht gut.

## 6. Verfahrensbezogene Vorgaben

| Thema | Vorgabe |
| --- | --- |
| Schutzbedarfsfeststellung | Für jedes System liegt eine Schutzbedarfsfeststellung vor. Sie entsteht vor der Aufnahme des Systems in den Betrieb und nicht danach. Eine Maschine trägt den höchsten Schutzbedarf der auf ihr betriebenen Anwendungen, und daraus ergeben sich die Zonenzuordnung, die Datenträgerredundanz und das Sicherungsprofil |
| Aufnahme eines Systems | Ein System wird nur in Betrieb genommen, wenn die Angaben des Workload-Teams nach Abschnitt 3.3 vollständig vorliegen. Fehlt der Verfügbarkeitsanspruch, der Wiederanlaufwunsch oder die Angabe zur Anwendungskonsistenz, ist die Maschine nicht aufzunehmen, weil ihr Sicherungs- und Wiederanlaufverhalten dann nicht bestimmbar ist |
| Abgrenzung zur Plattformleistung | Dieser Brief regelt eine Maschine, die als eigenständige Rechenressource bereitgestellt wird. Rechenknoten, die ein anderer Dienst selbst erzeugt und verwaltet, gehören nicht zum Leistungsumfang. Für sie ist im Brief des erzeugenden Dienstes festzulegen, welche Vorgaben gelten, und bis dahin ist eine begründete und befristete Ausnahme zu führen |
| Änderungen an der Infrastruktur | Eine Änderung an den Einstellungen des Abschnitts 1 läuft über das Änderungsverfahren. Das gilt ausdrücklich für den Wechsel der Maschinengröße, für den Wechsel der Datenträgerart und für jede Änderung an der Steuerung der Aktualisierung, weil alle drei einen Neustart des Systems oder einen Neuaufbau verlangen |
| Aktualisierung | Die Aktualisierung des Betriebssystems läuft nach einem festen Zeitfenster. Das Fenster, der Umfang und der Umgang mit einem fehlgeschlagenen Lauf sind je System festgelegt. Ein System, dessen Fenster zweimal aufeinanderfolgend ohne Erfolg verstreicht, wird nicht abgewartet, sondern im Störungsverfahren aufgenommen |
| Störungsbearbeitung | Eine Störung dieses Dienstes wird nach dem Verfahren der Bank aufgenommen, eingeordnet und bearbeitet. Die Einordnung richtet sich nach der Empfängerklasse des auslösenden Signals. Der Verlust eines Systems ohne verfügbare Wiederherstellung wird nicht als Störung, sondern als Notfall behandelt |
| Sicherheitsvorfälle auf einem System | Ein Befund des Endpunktschutzes oder ein Fund eines Geheimnisses im System wird als Sicherheitsvorfall aufgenommen. Die Bearbeitung liegt bei der Detektion, die Eingriffe am System erbringt das Cloud-Team. Die Abschaltung der Netzanbindung eines Systems ist dabei zulässig und dem Weiterbetrieb vorzuziehen |
| Wiederherstellung | Für jeden Wiederherstellungsweg des Abschnitts 2.3 besteht eine Handlungsanweisung. Die Wiederherstellung wird geübt, und das Ergebnis der Übung wird festgehalten. Eine nicht geübte Wiederherstellung gilt im Notfall nicht als verfügbar, auch wenn die Sicherung erfolgreich meldet |
| Abbildpflege | Ein Abbild wird nicht von Hand aufgenommen, sondern aus einem beschriebenen Lauf erzeugt. Eine Abbildfassung wird erst nach einer Prüfung zur Nutzung freigegeben und bis dahin von der Auswahl als jüngste Fassung ausgeschlossen. Eine Fassung ohne Ablaufdatum gilt als nicht gepflegt |
| Freigabe und Ausnahmen | Die Freigabe einer Abweichung von diesem Sollkatalog erfolgt begründet und befristet. Sie wird technisch hinterlegt, so dass sie mit Ablauf der Frist endet. Eine Freigabe ohne technische Befristung gilt nicht als erteilt |
| Umgang mit personenbezogenen Daten | Werden personenbezogene Daten auf einem Datenträger dieses Dienstes verarbeitet, ist die Verarbeitung in das Verzeichnis der Verarbeitungstätigkeiten aufgenommen. Sicherungspunkte und Momentaufnahmen halten solche Daten über die Löschung am System hinaus vor und sind in der Löschfrist zu berücksichtigen |
| Stilllegung | Die Stilllegung eines Systems umfasst die Maschine, ihre Datenträger, ihre Netzschnittstelle, ihr Sicherungsobjekt und ihr Konto im Verzeichnisdienst. Ein Sicherungsobjekt bleibt nur so lange bestehen, wie seine Aufbewahrung begründet ist, und wird danach aufgelöst. Ein nicht mehr gebundener Datenträger wird nach einer festgelegten Frist gelöscht |
| Drittbezug | Der Dienst wird von einem Dritten erbracht. Die Aufnahme in das Auslagerungsregister, die Bewertung der Wesentlichkeit und die Überwachung des Dienstleisters laufen nach dem Verfahren der Bank. Das gilt auch für die Abbilder, die aus dem Angebot des Herstellers oder eines Dritten bezogen werden |
| Nachweisführung | Die Nachweise zu diesem Brief entstehen aus der zentralen Auswertung der Konfiguration und nicht aus einer Anmeldung am einzelnen System. Für die Sollwerte, die im Gastbetriebssystem wirken, ist die Gastkonfigurationsprüfung der einzige belastbare Nachweisweg. Ein Nachweis, der allein von Hand je Maschine erhoben werden kann, gilt als nicht belastbar |
| Überprüfung des Briefs | Dieser Brief wird überprüft, sobald sich der Leistungsumfang, das Schutzprofil oder eine der Festlegungen des Abschnitts 5.1 ändert, und darüber hinaus in einem festen Rhythmus. Die Überprüfung umfasst den Abgleich des Abschnitts 5.2 gegen eine frische Erhebung |

## Anhang: Technische Umsetzungsorte

Repository-Stand: 11.11.2026.

| Repository | Aufgabe im Zielmodell |
| --- | --- |
| `terraform-azurerm-windowsvm` | Trägt den Bausteinort für die Windows-Maschinen. Es erzeugt die Maschine, ihre Datenträger, ihre Sicherung, ihre Wartungskonfiguration und ihre Erweiterungen einschließlich der Aufnahme in den Verzeichnisdienst. Es legt das Kennwort des lokalen Verwalterkontos in einem Tresor ab, womit es den Übergang zu Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.7 Lebenszyklus von Geheimnissen bildet |
| `terraform-azurerm-linuxvm` | Trägt den Bausteinort für die Linux-Maschinen. Es ist das Schwestermodul mit gleichem Zuschnitt und steht auf einer eigenen Fassungsreihe, so dass eine Härtung an einem der beiden Bausteine den anderen nicht erreicht |
| `wl-shared-services`, Aufrufe in `deployments/windowsvms` und `deployments/linuxvm` | Durchsetzungsort für die Maschinen der gemeinsam genutzten Dienste. Dies ist die Aufrufstelle mit dem größten Teil des Bestands dieser Familie |
| `wl-identity`, Aufruf in `deployments/entraidconnect` | Durchsetzungsort für die Maschinen mit administrativer Funktion am Verzeichnisdienst. Sie sind der Fall, für den COM-23 und COM-87 die strengeren Vorgaben tragen |
| `terraform-azurerm-backup` | Durchsetzungsort für die Sicherung. Die Bausteine der Maschinen rufen die Sicherung mit auf, so dass Sicherungsprofil und Maschine aus demselben Lauf entstehen. Hier liegt die Verbindung zu Familie 14 Backup & Recovery Services, Abschnitt 1.5 Umfang der Sicherung |
| `lz-caf-core` | Durchsetzungsort der zentralen Leitplanken. Hier entstehen die Definitionen, die Initiativen, die Zuweisungen an die Verwaltungsgruppen und die Ausnahmen. Dies ist der Ort für COM-115 bis COM-120 |
| `lz-alerting` | Durchsetzungsort für die Signale und die Empfängerklassen nach COM-91 und COM-92. Die Einordnung je Signal entsteht hier und nicht am System |
| `lz-workloads`, Aufruf in `modules/workload-stage` | Durchsetzungsort für die Umgebung, in der eine Maschine eines Workload-Teams entsteht. Hier liegen die Ressourcengruppe, die Netzzuordnung und die Rollenvergabe, auf die die Abschnitte 1.3 und 1.4 verweisen |
| `wl-kubernetes-itct` | Aufrufstelle der Kubernetes-Knoten. Sie gehören nicht zu dieser Familie, und dieser Eintrag benennt allein den Ort, an dem die Abgrenzung nach Familie 07 Kubernetes Services, Abschnitt 1 Sollkatalog – Zielkonfiguration greift |
| `wl-arc` | Aufrufstelle der angebundenen Server außerhalb der Plattform. Gleiche Lage wie bei den Kubernetes-Knoten, die Abgrenzung greift nach Familie 10 Hybrid Server Management, Abschnitt 1 Sollkatalog – Zielkonfiguration |

Eine Vorgabe ohne Durchsetzungsort ist nicht durchsetzbar. Die drei zulässigen Orte sind der Baustein des Bereitstellungswegs, die zentrale Zuweisung einer Leitplanke und ein Verfahren mit benanntem Zuständigen. Vier Feststellungen ergeben sich daraus für diesen Brief.

Für die zentrale Abbildquelle nach COM-103 bis COM-114 besteht kein Durchsetzungsort. Die Abbildquelle und ihre vier Fassungen sind in keinem der Repositorien des Bestands als verwalteter Baustein geführt. Das deckt sich mit dem Befund, dass die Fassungen von Hand aufgenommen sind, dass keine ein Ablaufdatum trägt und dass keine von der Auswahl als jüngste Fassung ausgeschlossen ist. Solange die Abbildquelle nicht aus einem Lauf entsteht, hat keine der zwölf Vorgaben des Abschnitts 1.12 einen Ort, an dem sie wirkt.

Für die Einstellungen der Abschnitte 1.2, 1.5, 1.6 und 1.8 besteht ein Bausteinort, aber die beiden Bausteine werden unabhängig voneinander versioniert und stehen auf getrennten Fassungsreihen. Eine Härtung an einem Baustein erreicht die Maschinen des anderen Betriebssystems nicht von selbst. Der Zustand des Bestands ist deshalb nicht aus einem Baustein abzulesen, sondern allein aus der Erhebung.

Für die Sollwerte, die im Gastbetriebssystem wirken, besteht kein Durchsetzungsort im Bereitstellungsweg. Betroffen sind COM-28, COM-29, COM-35, COM-54, COM-57, COM-66, COM-69 und COM-88. Sie sind allein über die Gastkonfigurationsprüfung nachweisbar, und diese fehlt auf 8 der 18 Maschinen. Der Nachweisweg ist damit der einzige Ort, an dem diese acht Vorgaben überhaupt greifen, und er trägt nur die Hälfte des Bestands.

Für die Angaben des Workload-Teams nach COM-121 bis COM-137 besteht kein technischer Ort. Sie werden über ein Verfahren eingefordert, und dieses Verfahren ist in Abschnitt 5.1 als offener Punkt geführt. Bis dahin liegen die Angaben zum Verfügbarkeitsanspruch, zum Wiederanlaufwunsch und zur Anwendungskonsistenz bei einer Wiederherstellung nicht vor.

## Nach dem Einfügen in Confluence zu setzende Makros

| Makro | Ort |
| --- | --- |
| Inhaltsverzeichnis | Unmittelbar unter der Fassungszeile, vor den Kopfdaten |
