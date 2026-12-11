# 07 Kubernetes Services – Servicebrief

*DZ HYP | Servicebeschreibung und technischer Sollkatalog*

Fassung 1.0 – Entwurf | 09.12.2026

| Merkmal | Beschreibung |
| --- | --- |
| Servicefamilie | 07 Kubernetes Services |
| Leistungsprofile | P1 Privat erreichbarer, verwalteter Cluster für zustandslose Anwendungen. P2 Privat erreichbarer, verwalteter Cluster für zustandsbehaftete Anwendungen mit dauerhaften Datenträgern. Ein öffentlich erreichbarer Verwaltungsendpunkt, Knoten mit einem anderen Betriebssystem als Linux, selbstverwaltete Cluster auf virtuellen Maschinen, ein Verbund mehrerer Cluster unter einer gemeinsamen Steuerung und eine knotenweise Bereitstellung ohne feste Knotenpools sind nicht freigegeben |
| Service Owner und Ansprechpartner | IT-CT |
| Bereitstellung | Zentral über den Bereitstellungsweg der Plattform. Jeder Cluster entsteht mit privatem Verwaltungsendpunkt, eigener privater Namenszone, erzwungenem ausgehenden Pfad, abgeschalteten lokalen Clusterkonten und aktivierter Richtliniendurchsetzung |
| Standort | Germany West Central ist der Regelstandort. West Europe trägt bestehende Cluster und ist für neue Cluster nicht vorgesehen |
| Angestrebtes Schutzprofil | T2 · I2 · A2 · V2 · D1 |
| Dokumentstatus | Entwurf |
| Produktstatus | Freigegeben für P1. P2 ist nur mit einer vereinbarten Sicherung der dauerhaften Datenträger freigegeben, siehe Abschnitt 5 |
| Reifegrad des Angebots | Angeboten und genutzt. Die Protokollierung der Zugriffe auf die Kubernetes-Schnittstelle, die Zulassungskontrolle gegen unsichere Abbilder, die Sicherung des Clusterzustands, ein einheitliches Netzmodell und die Zonenverteilung der Knotenpools sind noch nicht erreicht, siehe Abschnitt 5 |

Kurzbeschreibung für den Servicekatalog: Kubernetes Services stellt eine privat erreichbare Laufzeitumgebung für containerisierte Anwendungen als zentralen Service bereit. Ein Workload erhält einen verwalteten Cluster, dessen Verwaltungsendpunkt nur aus dem internen Netz erreichbar ist, dessen Knoten automatisch aktualisiert und verschlüsselt werden und dessen Zugang über Identitäten des Verzeichnisses und nicht über lokale Clusterkonten läuft. Der Hersteller betreibt die Steuerebene. Die Plattform betreibt den Cluster, seine Knotenpools und die zentral freigegebenen Clusterdienste. Die Anwendung, ihre Container, ihre Kubernetes-Objekte und die Richtigkeit ihrer Daten bleiben beim Workload-Team.

Geltungsbereich: Der Brief gilt für die verwalteten Kubernetes-Cluster der Azure-Plattform, einschließlich ihrer Steuerebene, ihrer Knotenpools, ihrer Knotenabbilder, ihrer Netzeinbindung, ihres Zugangsmodells, ihrer dauerhaften Datenträger, ihrer Richtliniendurchsetzung, ihrer Protokollierung und ihres Lebenszyklus. Er gilt nicht für die Entstehung des Spoke-Netzes und seiner Filterung, nicht für die Entstehung der Identitäten und Rollenzuweisungen, nicht für die Fristen und Tabellenpläne der Protokollablage, nicht für den Tresorbetrieb der Sicherung, nicht für die Haltung eines Verschlüsselungsschlüssels, nicht für die Registrierung und Prüfung der Container-Abbilder und nicht für die Detektionsinhalte und die Vorfallsbearbeitung. Der Brief gilt ebenso nicht für die Anwendung selbst, also nicht für ihre Abbilder, ihre Kubernetes-Objekte, ihre Verfügbarkeitsauslegung innerhalb des Clusters und ihre fachlichen Daten. Ein laufender Cluster ist keine laufende Anwendung. Ein Cluster stellt Rechenzeit, Netz und Ablage bereit und sagt über die Arbeitsfähigkeit einer Anwendung nichts aus. Ein Namensraum ist keine erzwungene Mandantentrennung, weil die Knoten einen gemeinsamen Betriebssystemkern tragen. Ein verwalteter Cluster ersetzt keine Datensicherung, weil ein Container seinen Zustand nicht erhält und ein dauerhafter Datenträger allein durch seine Bindung an einen Pod nicht gesichert ist.

Lesehilfe. Die Spalte Zuständigkeit benennt die Stelle, die die Einstellung setzt oder den Dienstbestandteil bereitstellt. Die Spalte Trägt beschreibt einen Beitrag zu T Vertraulichkeit, I Integrität, A Authentizität, V Verfügbarkeit und D Datenschutz. Ein Eintrag D1 bedeutet keine automatische Freigabe personenbezogener Daten. Die Spalte Kennung trägt die stabile Nummer einer Vorgabe, auf die andere Dokumente verweisen. Eine Kennung wird nie neu vergeben. Der Hinweis festzulegen kennzeichnet eine inhaltlich offene Vorgabe, deren Entscheidung in Abschnitt 5 steht. Ein Sollwert ohne diesen Hinweis gilt als entschieden. Dieser Brief unterscheidet durchgehend zwischen der Verwaltungsebene, auf der der Cluster als Azure-Ressource entsteht und konfiguriert wird, und der Datenebene innerhalb des Clusters, auf der Kubernetes-Objekte wirken. Eine Vorgabe auf der Verwaltungsebene ist zentral erhebbar und durchsetzbar, eine Vorgabe auf der Datenebene ist es nicht. Ein Sollwert beschreibt den Zielzustand und nicht den heutigen Bestand, der Abgleich dazu steht in Abschnitt 5.

## Verhältnis zu den übrigen Steckbriefen

Dieser Brief legt fest, wie ein verwalteter Cluster aussieht, wie er erreichbar ist und wie seine Knoten und dauerhaften Datenträger geführt werden. Für alles, was eine Querschnittsfamilie allgemein festlegt, trägt er allein die Ausprägung dieses Dienstes und wiederholt die dortigen Sollwerte nicht.

| Thema | Festgelegt in diesem Brief | Festgelegt im anderen Steckbrief |
| --- | --- | --- |
| Spoke-Netz, Subnetzschnitt und Adressplanung | Welche Adressräume ein Cluster für Pods und Dienste braucht und dass sie sich nicht mit dem Netz überschneiden dürfen | Topologie, Zonenschnitt und Adressplanung in Familie 05 Networking & Connectivity, Abschnitt 1.2 Topologie, Zonenschnitt und Adressplanung |
| Erzwungener ausgehender Pfad | Dass der ausgehende Verkehr eines Clusters über den erzwungenen Pfad läuft und welche Ziele ein Cluster dafür braucht | Routing, erzwungener Pfad und zentrale Verkehrsfilterung in Familie 05 Networking & Connectivity, Abschnitt 1.3 Routing und erzwungener Pfad |
| Segmentierung zwischen Lasten | Die Netzwerkpolitik zwischen den Lasten innerhalb des Clusters und ihr Grundzustand | Die Segmentierung auf Subnetzebene außerhalb des Clusters in Familie 05 Networking & Connectivity, Abschnitt 1.4 Segmentierung auf Subnetzebene |
| Namensauflösung des Verwaltungsendpunkts | Dass ein Cluster einen privaten Verwaltungsendpunkt mit eigener privater Namenszone trägt | Aufbau der privaten Namenszone, ihre Verknüpfung mit dem Netz und die Weiterleitung in Familie 05 Networking & Connectivity, Abschnitt 1.7 Namensauflösung |
| Eingehende Veröffentlichung einer Anwendung | Dass eine Anwendung im Grundzustand nur innerhalb des Netzes erreichbar ist und dass eine Veröffentlichung über den zentralen Weg läuft | Aufbau des Veröffentlichungswegs, Lastverteilung und Prüfung der Anwendungsschicht in Familie 05 Networking & Connectivity, Abschnitt 1.9 Eingehende Veröffentlichung und Lastverteilung |
| Rollenzuordnung innerhalb des Clusters | Welche Rollen auf der Kubernetes-Schnittstelle gebraucht werden und auf welcher Ebene sie zugewiesen werden | Entstehung der Identitäten, Vergabeebene, Befristung und Rezertifizierung in Familie 15 Identity & Access Services, Abschnitt 1.5 Rollenmodell, Fachrollen und Vergabeebenen |
| Aktivierung administrativer Rechte | Dass ein administrativer Zugang zur Kubernetes-Schnittstelle nicht dauerhaft wirkt | Aktivierungsweg, Begründungspflicht und Höchstdauer in Familie 15 Identity & Access Services, Abschnitt 1.6 Privilegierter Zugriff und Aktivierung von Rollen |
| Technische Identität eines Workloads | Dass eine Last im Cluster über eine föderierte Verzeichnisidentität auf Azure-Ressourcen zugreift und nicht über ein hinterlegtes Geheimnis | Entstehung und Lebenszyklus der technischen Identität in Familie 15 Identity & Access Services, Abschnitt 1.8 Technische Identitäten für Azure-Ressourcen |
| Geheimnisse einer Anwendung | Dass ein Geheimnis zur Laufzeit bezogen und nicht im Cluster oder im Repository hinterlegt wird | Ablage, Abruf und Lebenszyklus eines Geheimnisses in Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.7 Lebenszyklus von Geheimnissen |
| Verschlüsselungsschlüssel der Knotendatenträger | Dass die Datenträger eines Clusters verschlüsselt sind und welche Folge die Schlüsselhoheit für die Wiederherstellbarkeit hat | Haltung, Rotation und Lebenszyklus eines von der Bank verwalteten Schlüssels in Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.5 Kryptographie und Schlüsselverwaltung |
| Protokollierung und Aufbewahrung | Welche Protokollkategorien ein Cluster anbietet, welche davon der Pflicht unterliegen und an welcher Stelle sie entstehen | Aufnahmepfad, Arbeitsbereichsmodell, Tabellenpläne und Aufbewahrungsfrist in Familie 13 Monitoring & Observability, Abschnitt 1.5 Datenaufnahme, Protokollklassen und Agenten |
| Azure-seitige Beobachtbarkeit des Clusters | Welche Quellen dieser Dienst für die Beobachtung bereitstellt und welche Kennzahlen auszuwerten sind | Aufnahmepfad und Auswertung der Kubernetes-Quellen bis zur Azure-Ressourcengrenze in Familie 13 Monitoring & Observability, Abschnitt 1.9 Kubernetes-Observability |
| Clusterintern betriebene Beobachtung | Dass ein clusterintern betriebener Beobachtungsstapel den Vorgaben dieses Briefs für Ablage, Zugang und Aufbewahrung unterliegt | Dass ein solcher Stapel nicht Bestandteil der Überwachungsfamilie ist, in Familie 13 Monitoring & Observability, Abschnitt 1.9 Kubernetes-Observability |
| Empfängerklasse und Reaktionsweg | Welcher Empfängerklasse ein Signal dieses Dienstes zugeordnet ist | Die vier Empfängerklassen, ihre Bedeutung und der Zustellweg in Familie 13 Monitoring & Observability, Abschnitt 1.8 Visualisierung, Alarmierung und Betriebsübergabe |
| Sicherung des Clusterzustands und der dauerhaften Datenträger | Dass der Clusterzustand und die dauerhaften Datenträger zu sichern sind, welchen Umfang eine Sicherung hat und welche Wiederherstellungswege bestehen | Tresorbetrieb, Tresorhärtung, Sicherungsrichtlinie, Aufbewahrung und Wiederherstellungsorganisation in Familie 14 Backup & Recovery Services, Abschnitt 1.5 Umfang der Sicherung |
| Signale an der Sicherungsstrecke | Dass die Sicherungsstrecke eines Clusters zu überwachen ist | Die Signale auf den Zustand eines Tresors und auf einen fehlgeschlagenen Sicherungslauf in Familie 14 Backup & Recovery Services, Abschnitt 1.9 Überwachung der Sicherungsläufe |
| Herkunft und Prüfung eines Container-Abbilds | Dass ein Cluster nur Abbilder aus der freigegebenen Quelle zulässt und wie die Zulassungskontrolle wirkt | Registrierung, Verwahrung, Schwachstellenprüfung und Freigabe eines Abbilds in Familie 08 Artifact & Container Registry Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Detektion und Vorfälle | Dass die Protokolle der Kubernetes-Schnittstelle und die Befunde der Containerüberwachung für die Detektion bereitgestellt werden | Detektionsinhalte, Auswahl der Detektionsquellen und Vorfallsbearbeitung in Familie 16 Security Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Knoten als Rechenressource | Knotenpools, Knotenabbild, Knotenaktualisierung und Lebenszyklus der Clusterdatenträger | Dass eine eigenständig bereitgestellte Maschine und ihre Datenträger nicht zu dieser Familie gehören, in Familie 06 Compute Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Ablage in einem Speicherkonto | Dass ein Cluster ein Speicherkonto über einen Datenträgertreiber einbinden kann und welche Folge das für die Sicherung hat | Härtung, Netzanbindung und Löschschutz des Speicherkontos in Familie 01 Storage Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Datenbank einer Anwendung | Dass ein Cluster keine Datenhaltung ersetzt und ein zustandsbehafteter Dienst außerhalb des Clusters zu führen ist | Betrieb, Härtung und dienstinterne Sicherung eines Datenbankdienstes in Familie 02 Database Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |

## 1. Sollkatalog – Zielkonfiguration

### 1.1 Schutzprofil und Geltungsbereich

| Zielklasse | Bedeutung für den Service | Wesentliche Beiträge des Sollkatalogs |
| --- | --- | --- |
| T2 – Vertraulichkeit hoch | Die Kubernetes-Schnittstelle führt den gesamten Cluster. Wer sie erreicht und wer dort umfassende Rechte trägt, liest jedes Geheimnis und jede Konfiguration jedes Namensraums. Ein öffentlich erreichbarer Verwaltungsendpunkt und ein lokales Clusterkonto heben diese Grenze gleichzeitig auf | KUB-10 für den privaten Verwaltungsendpunkt, KUB-37 für die abgeschalteten lokalen Konten, KUB-39 für den Verzicht auf dauerhafte Vollrechte, KUB-25 für die Netzwerkpolitik zwischen den Lasten |
| I2 – Integrität hoch | Der Zustand eines Clusters entsteht aus vielen kleinen Änderungen, von denen jede einzelne unauffällig ist. Ein nicht geprüftes Abbild, ein privilegierter Container und eine Änderung an der Datenebene außerhalb des Bereitstellungswegs verändern den Cluster ohne Spur in der Azure-Vorgangsprotokollierung | KUB-69 für die Abbildquelle, KUB-73 für die Zulassungskontrolle, KUB-76 für die privilegierten Lasten, KUB-05 für den Bereitstellungsweg |
| A2 – Authentizität hoch | Nachweisbar sein muss, wer auf der Kubernetes-Schnittstelle welche Handlung ausgeführt hat. Dieser Nachweis liegt allein in den Zugriffsprotokollen der Schnittstelle. Eine Handlung innerhalb des Clusters erscheint in der Azure-Vorgangsprotokollierung nicht | KUB-105 für die Zugriffsprotokolle der Schnittstelle, KUB-33 für die Verzeichnisanbindung, KUB-35 für die Autorisierung über Azure, KUB-108 für die Protokollierung privilegierter Handlungen |
| V2 – Verfügbarkeit hoch | Der Ausfall eines Clusters nimmt jeder Anwendung auf ihm gleichzeitig die Laufzeit. Der Cluster stellt dabei nur die Laufzeit. Ob eine Anwendung einen Knotenverlust übersteht, entscheidet ihre eigene Auslegung und nicht dieser Dienst | KUB-120 für die Zonenverteilung der Knotenpools, KUB-54 für die automatische Skalierung, KUB-96 für die Sicherung des Clusterzustands, KUB-126 für die ausgewerteten Kennzahlen |
| D1 – Datenschutzklasse | Personenbezogene Daten liegen nicht im Cluster selbst, sondern auf seinen dauerhaften Datenträgern und in seinen Protokollen. Ein Datenträger überdauert den Pod, der ihn angefordert hat, und wird mit dem Namensraum nicht gelöscht. Die Zugriffsprotokolle der Schnittstelle enthalten Benutzerkennungen | KUB-91 für den Lebenszyklus eines dauerhaften Datenträgers, KUB-94 für die Löschung eines nicht mehr gebundenen Datenträgers, KUB-114 für die Protokollinhalte, Abschnitt 6 für den Umgang mit personenbezogenen Daten |

Schutzbedarfsvererbung: Ein Cluster trägt den höchsten Schutzbedarf aller Anwendungen, die auf ihm laufen. Ein Namensraum ist keine erzwungene Trennung, weil die Lasten einen gemeinsamen Betriebssystemkern und gemeinsame Knoten nutzen. Werden Anwendungen unterschiedlicher Klassifizierung auf einem Cluster geführt, ist nach der kumulierten Wirkung zu klassifizieren. Verlangt eine Anwendung eine erzwungene Trennung, ist ein eigener Cluster zu betreiben, und der Weg dazu ist in Abschnitt 5.1 als offener Punkt geführt. Die angebotenen Profile sind auf die genannten Zielklassen ausgerichtet. Ein höherer Verfügbarkeitsanspruch verlangt eine eigene Ausgestaltung über mehrere Cluster und wird durch einen einzelnen Cluster nicht erreicht. Die Datenschutzklasse D1 beschreibt die zulässige Datenklasse und keine eigenständige technische Schutzfunktion.

### 1.2 Cluster, Bereitstellung und Umgebungstrennung

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| KUB-01 | Angebotsform | Ein Cluster wird als verwalteter Dienst betrieben. Der Hersteller führt die Steuerebene, die Bank führt die Knoten und die Konfiguration. Ein selbst aufgebauter Cluster auf eigenständigen Maschinen ist nicht Teil des Angebots. | IT-CT | I2 · V2 |
| KUB-02 | Zuschnitt eines Clusters | Ein Cluster trägt die Anwendungen eines Verantwortungsbereichs und einer Umgebungsstufe. Ein Cluster über mehrere Verantwortungsbereiche hinweg entsteht nur mit einer begründeten Festlegung zur Trennung. | IT-CT | T2 |
| KUB-03 | Trennung der Umgebungsstufen | Entwicklungs-, Integrations- und Produktionsumgebung laufen in getrennten Clustern. Eine gemeinsame Nutzung eines Clusters durch eine produktive und eine nicht produktive Anwendung ist nicht zugelassen. | IT-CT | T2 · I2 |
| KUB-04 | Regionszuordnung | Ein Cluster entsteht im Regelstandort. Ein bestehender Cluster in einer anderen zugelassenen Region bleibt dort, und ein neuer Cluster entsteht dort nicht. | IT-CT | D1 |
| KUB-05 | Bereitstellungsweg | Ein Cluster und jede Änderung an seiner Azure-seitigen Konfiguration entstehen über den Bereitstellungsweg der Plattform. Eine Änderung am Portal ist eine Abweichung und wird in den Bereitstellungsweg zurückgeführt. | IT-CT | I2 · A2 |
| KUB-06 | Änderungen an der Datenebene | Eine Änderung an den Kubernetes-Objekten eines Namensraums entsteht aus einem beschriebenen und nachvollziehbaren Lauf. Eine Änderung von Hand an der laufenden Datenebene ist eine Abweichung und wird festgehalten. | Workload-Team | I2 · A2 |
| KUB-07 | Kennzeichnung | Ein Cluster trägt die Pflichtkennzeichen der Plattform für Verantwortlichkeit, Kostenstelle, Umgebungsstufe und Schutzbedarf. Die Kennzeichen entstehen bei der Bereitstellung und nicht danach. | IT-CT | — |
| KUB-08 | Dienstklasse des Clusters | Ein produktiver Cluster nutzt die Dienstklasse mit einer Verfügbarkeitszusage für die Steuerebene. Welche Dienstklasse für eine nicht produktive Umgebung gilt, ist festzulegen. | IT-CT | V2 |
| KUB-09 | Einheitlichkeit der Clustergeneration | Die Cluster des Bestands folgen einem einheitlichen Netz- und Abbildmodell. Welches Modell gilt und auf welchem Weg bestehende Cluster darauf gebracht werden, ist festzulegen. | IT-CT | I2 · V2 |

Begründung zur Einheitlichkeit: Ein Bestand mit zwei Netzmodellen und drei Knotenbetriebssystemen verlangt jede Härtung zweimal und jeden Nachweis dreimal. Der Aufwand dafür fällt nicht bei der Bereitstellung an, sondern bei jeder späteren Änderung. KUB-09 ist deshalb keine Vereinheitlichung um ihrer selbst willen, sondern die Voraussetzung dafür, dass eine Vorgabe dieses Briefs an einer Stelle gesetzt werden kann und überall wirkt.

### 1.3 Steuerebene und administrative Erreichbarkeit

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| KUB-10 | Erreichbarkeit des Verwaltungsendpunkts | Die Kubernetes-Schnittstelle eines Clusters ist aus dem öffentlichen Netz nicht erreichbar. Sie wird allein über einen privaten Endpunkt im internen Netz angeboten. | IT-CT | T2 · A2 |
| KUB-11 | Öffentlicher Name des privaten Endpunkts | Ein Cluster bietet neben dem privaten Namen keinen öffentlich auflösbaren Namen für seine Schnittstelle an. | IT-CT | T2 |
| KUB-12 | Eigene private Namenszone | Jeder Cluster trägt eine eigene private Namenszone für seinen Verwaltungsendpunkt. Die Zone liegt in der zentralen Verwaltung der Namensauflösung und nicht beim Workload. | IT-CT | T2 · V2 |
| KUB-13 | Zugelassene Herkunftsbereiche | Bei einem privat erreichbaren Cluster tritt die Begrenzung auf Herkunftsbereiche hinter die Netzbegrenzung zurück. Wird ein Cluster abweichend öffentlich betrieben, ist die Begrenzung auf benannte Herkunftsbereiche verbindlich. | IT-CT | T2 |
| KUB-14 | Betrieb der Steuerebene | Der Hersteller betreibt die Steuerebene, ihre Fassungen, ihre Verfügbarkeit und ihre Skalierung. Die Bank setzt keine Einstellungen innerhalb der Steuerebene. | Microsoft | V2 |
| KUB-15 | Verschlüsselung des Clusterspeichers | Der Zustandsspeicher der Steuerebene ist durch den Hersteller verschlüsselt. | Microsoft | T2 |
| KUB-16 | Administrativer Zugangsweg | Der Zugang zur Kubernetes-Schnittstelle läuft über einen benannten Verwaltungsweg innerhalb des internen Netzes. Ein direkter Zugang von einem Arbeitsplatzgerät ohne diesen Weg ist nicht zugelassen. | IT-CT | T2 · A2 |
| KUB-17 | Zugang zu den Knoten | Ein unmittelbarer Zugang zum Betriebssystem eines Knotens besteht im Regelbetrieb nicht. Eine Störungsbearbeitung am Knoten läuft über einen begründeten, befristeten und protokollierten Weg. | IT-CT | T2 · A2 |

Abgrenzung: Dass ein privater Endpunkt entsteht, wie sein Zielsubnetz aussieht und wie die private Namenszone mit dem Netz verknüpft wird, steht in Familie 05 Networking & Connectivity, Abschnitt 1.8 Private Anbindung der Plattformdienste. Dieser Brief legt allein fest, dass die Schnittstelle privat angeboten wird und dass jeder Cluster eine eigene Zone trägt. Ein privater Endpunkt bindet die Schnittstelle an ein Netz. Er entscheidet nicht, wer auf ihr etwas tun darf, das entscheidet Abschnitt 1.5.

### 1.4 Netzmodell, Netzwerkrichtlinie und Verkehrslenkung

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| KUB-18 | Netzmodell der Pods | Ein Cluster nutzt ein Netzmodell, bei dem die Pod-Adressen aus einem eigenen Adressraum stammen und nicht aus dem Adressraum des Spoke-Netzes. Damit bleibt der Adressbedarf eines Clusters im Netz klein und unabhängig von der Zahl seiner Pods. | IT-CT | V2 |
| KUB-19 | Einheitliches Netzmodell | Alle Cluster nutzen dasselbe Netzmodell. Welches Modell das ist, ist über KUB-09 festzulegen, und bis dahin bleibt der Bestand zweigeteilt. | IT-CT | I2 |
| KUB-20 | Adressraum der Pods | Der Adressraum der Pods überschneidet sich mit keinem Adressraum des Unternehmensnetzes und mit keinem anderen Cluster, der mit demselben Netz verbunden ist. | IT-CT | V2 |
| KUB-21 | Adressraum der Dienste | Der Adressraum der clusterinternen Dienste ist vom Adressraum der Pods und vom Netz getrennt und wird nicht geroutet. | IT-CT | V2 |
| KUB-22 | Ausgehender Pfad | Der ausgehende Verkehr eines Clusters verlässt ihn über den erzwungenen Pfad der Plattform. Ein eigener Weg ins öffentliche Netz über eine dem Cluster zugeordnete Adresse besteht nicht. | IT-CT | T2 |
| KUB-23 | Ausgehende Ziele | Die vom Cluster benötigten ausgehenden Ziele sind benannt und ausdrücklich zugelassen. Ein Cluster erhält keine pauschale Freigabe ins öffentliche Netz. | IT-CT | T2 |
| KUB-24 | Lastverteiler des Clusters | Ein Cluster nutzt die Lastverteilerklasse, die Zonen und benannte Adressen unterstützt. | IT-CT | V2 |
| KUB-25 | Netzwerkpolitik zwischen den Lasten | Im Cluster wirkt eine Netzwerkpolitik. Ihr Grundzustand verweigert Verbindungen zwischen Namensräumen, und die benötigten Verbindungen werden ausdrücklich zugelassen. | IT-CT | T2 |
| KUB-26 | Notwendige Systemkommunikation | Die Kommunikation zur Namensauflösung, zur Beobachtung und zu den zentralen Clusterdiensten bleibt von der Netzwerkpolitik ausdrücklich zugelassen. | IT-CT | V2 |
| KUB-27 | Netzwerkpolitik je Namensraum | Jeder Namensraum einer Anwendung trägt eine eigene Netzwerkpolitik mit den von dieser Anwendung benötigten Verbindungen. Ein Namensraum ohne Politik gilt als offen und ist eine Abweichung. | Workload-Team | T2 |
| KUB-28 | Eingehende Erreichbarkeit einer Anwendung | Eine Anwendung ist im Grundzustand nur innerhalb des internen Netzes erreichbar. | IT-CT | T2 |
| KUB-29 | Veröffentlichung nach außen | Eine Veröffentlichung einer Anwendung über das interne Netz hinaus läuft über den zentralen Veröffentlichungsweg der Plattform mit Prüfung der Anwendungsschicht. Ein unmittelbar aus dem Cluster veröffentlichter Dienst ist nicht zugelassen. | IT-CT | T2 |
| KUB-30 | Transportverschlüsselung im Cluster | Der Verkehr zwischen Lasten innerhalb eines Clusters ist verschlüsselt, soweit er fachliche Daten trägt. Ob die Verschlüsselung durch die Anwendung oder durch eine Clusterfunktion erbracht wird, ist festzulegen. | IT-CT | T2 |

Abgrenzung: Die Topologie, der Zonenschnitt und die Adressplanung des Netzes stehen in Familie 05 Networking & Connectivity, Abschnitt 1.2 Topologie, Zonenschnitt und Adressplanung. Der erzwungene Pfad und die zentrale Filterung stehen dort in Abschnitt 1.3 Routing und erzwungener Pfad. Die Segmentierung auf Subnetzebene steht dort in Abschnitt 1.4 Segmentierung auf Subnetzebene. Dieser Brief legt die Segmentierung innerhalb des Clusters fest, also zwischen Lasten, die dasselbe Subnetz teilen und für das Netz nicht unterscheidbar sind. Diese Grenze ist wesentlich: eine Filterung außerhalb des Clusters sieht zwei Pods auf demselben Knoten nicht und kann zwischen ihnen nichts verhindern.

### 1.5 Identitäten, Zugang zur Kubernetes-API und Geheimnisse

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| KUB-31 | Identität des Clusters | Ein Cluster trägt eine ihm zugeordnete, von der Plattform verwaltete Identität für seine Zugriffe auf Azure-Ressourcen. Ein hinterlegtes Geheimnis für diese Zugriffe besteht nicht. | IT-CT | T2 · A2 |
| KUB-32 | Ablage der Clusteridentität | Die Identität eines Clusters liegt im Verantwortungsbereich des Clusters und wird nicht von mehreren Clustern geteilt. | IT-CT | T2 |
| KUB-33 | Anbindung an das Verzeichnis | Der Zugang zur Kubernetes-Schnittstelle läuft über Identitäten des Unternehmensverzeichnisses. Eine clusterinterne Benutzerverwaltung besteht nicht. | IT-CT | A2 · T2 |
| KUB-34 | Verwaltete Verzeichnisanbindung | Die Verzeichnisanbindung eines Clusters wird vom Dienst verwaltet und nicht über eine eigene Anwendungsregistrierung geführt. | IT-CT | A2 |
| KUB-35 | Autorisierung über Azure | Die Berechtigung auf der Kubernetes-Schnittstelle wird über die Rollenvergabe von Azure entschieden. Damit wirkt die Vergabe über denselben Weg wie für jede andere Azure-Ressource und ist zentral auswertbar. | IT-CT | A2 · T2 |
| KUB-36 | Hinterlegte Verwaltungsgruppen | Jeder Cluster trägt mindestens eine hinterlegte Verzeichnisgruppe für den administrativen Zugang. Ein Cluster ohne hinterlegte Gruppe ist allein über die Rollenvergabe von Azure erreichbar, was im Störungsfall den Zugang entscheidet. | IT-CT | A2 · V2 |
| KUB-37 | Lokale Clusterkonten | Die lokalen Clusterkonten eines Clusters sind abgeschaltet. Ein Zugang über eine lokal erzeugte Konfigurationsdatei ohne Verzeichnisprüfung besteht nicht. | IT-CT | T2 · A2 |
| KUB-38 | Rollen auf der Schnittstelle | Für den Zugang zur Kubernetes-Schnittstelle bestehen getrennte Rollen für die Betriebsführung, für die Arbeit in einem Namensraum und für den lesenden Einblick. | IT-CT | T2 |
| KUB-39 | Keine dauerhaften Vollrechte | Eine umfassende Berechtigung über den gesamten Cluster wirkt nicht dauerhaft. Sie wird begründet und befristet aktiviert. | IT-CT | T2 · A2 |
| KUB-40 | Vergabeebene | Eine Berechtigung auf einen Namensraum wird auf der Ebene des Namensraums und nicht auf der Ebene des Clusters zugewiesen. | IT-CT | T2 |
| KUB-41 | Namensräume | Jede Anwendung erhält einen eigenen Namensraum. Ein Namensraum trägt die Lasten genau einer Anwendung. | IT-CT | T2 |
| KUB-42 | Dienstkonten einer Anwendung | Eine Anwendung nutzt ein eigenes Dienstkonto mit den von ihr benötigten Rechten auf der Kubernetes-Schnittstelle. Das Standarddienstkonto eines Namensraums trägt keine Rechte. | Workload-Team | T2 · I2 |
| KUB-43 | Zugriff einer Last auf Azure | Eine Last greift auf eine Azure-Ressource über eine föderierte Verzeichnisidentität zu. Ein hinterlegtes Geheimnis oder ein Kontoschlüssel in einem Pod ist nicht zugelassen. | IT-CT | T2 · A2 |
| KUB-44 | Herausgeber der Föderation | Ein Cluster bietet einen eigenen Herausgeber für die Föderation an, über den eine Last ihre Identität nachweist. | IT-CT | A2 |
| KUB-45 | Geheimnisse einer Anwendung | Ein Geheimnis einer Anwendung wird zur Laufzeit aus dem zentralen Geheimnisspeicher bezogen. Ein Geheimnis als Kubernetes-Objekt im Cluster ist ein Zwischenstand und kein Ablageort. | Workload-Team | T2 |

Abgrenzung: Wie eine Identität entsteht, auf welcher Ebene eine Rolle zugewiesen wird und wie Befristung und Rezertifizierung laufen, steht in Familie 15 Identity & Access Services, Abschnitt 1.5 Rollenmodell, Fachrollen und Vergabeebenen. Der Aktivierungsweg für eine umfassende Berechtigung steht dort in Abschnitt 1.6 Privilegierter Zugriff und Aktivierung von Rollen. Die Ablage und der Abruf eines Geheimnisses stehen in Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.7 Lebenszyklus von Geheimnissen. Dieser Brief legt fest, welche Rollen dieser Dienst braucht und welche Zugangswege er abschaltet.

Zweistufigkeit des Zugangs: Der Zugang zu diesem Dienst läuft über zwei Ebenen, und das ist die wichtigste Besonderheit dieser Familie. Die erste Ebene ist Azure. Dort entscheidet eine Rollenzuweisung, wer die Kubernetes-Schnittstelle überhaupt erreicht. Die zweite Ebene ist Kubernetes selbst. Dort entscheiden Rollen und Bindungen innerhalb des Clusters, was eine Identität dort tun darf. KUB-35 bindet die zweite Ebene an die erste, damit nicht zwei getrennte Berechtigungsbestände entstehen. Ohne diese Bindung wäre die Rechtelage eines Clusters von außen nicht lesbar.

### 1.6 Knotenpools, Knotenabbild und Härtung der Knoten

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| KUB-46 | Trennung von System und Anwendung | Ein Cluster trägt einen eigenen Knotenpool für die Systembestandteile und mindestens einen weiteren für die Lasten der Anwendungen. Eine Anwendungslast läuft nicht auf dem Systempool. | IT-CT | V2 · T2 |
| KUB-47 | Durchsetzung der Trennung | Die Trennung wird über Knotenmerkmale und Abweisungsregeln erzwungen und nicht über eine Vereinbarung. Ein Pod ohne passende Merkmale erreicht den Systempool nicht. | IT-CT | V2 |
| KUB-48 | Betriebssystem der Knoten | Die Knoten eines Clusters laufen unter einem Betriebssystem, das der Hersteller für diesen Dienst pflegt und aktualisiert. | IT-CT | I2 |
| KUB-49 | Einheitliches Knotenabbild | Alle Cluster nutzen dieselbe Abbildreihe für ihre Knoten. Welche Reihe das ist, ist über KUB-09 festzulegen. | IT-CT | I2 |
| KUB-50 | Herkunft des Knotenabbilds | Das Knotenabbild stammt aus der vom Hersteller für diesen Dienst gepflegten Abbildquelle. Ein eigenes Knotenabbild der Bank wird nicht eingesetzt. | Microsoft | I2 |
| KUB-51 | Maschinengrößen | Die für Knotenpools zugelassenen Maschinengrößen sind benannt. Eine Größe ohne Unterstützung für die verlangte Härtung ist nicht zugelassen. | IT-CT | V2 |
| KUB-52 | Verschlüsselung auf dem Knoten | Die Datenträger eines Knotens sind einschließlich ihres flüchtigen Teils bereits auf dem Wirtssystem verschlüsselt. | IT-CT | T2 |
| KUB-53 | Vertrauenswürdiger Start der Knoten | Ein Knoten startet mit Prüfung der Startkette. Ob dieser Start für die Knoten dieses Dienstes verfügbar ist und wie er gesetzt wird, ist festzulegen. | IT-CT | I2 |
| KUB-54 | Automatische Skalierung | Jeder Knotenpool skaliert nach Bedarf zwischen einer Untergrenze und einer Obergrenze. Die Untergrenze eines produktiven Pools ist so gewählt, dass der Verlust eines Knotens die Lasten nicht ohne Ausweichkapazität lässt. | IT-CT | V2 |
| KUB-55 | Obergrenze der Knotenzahl | Die Obergrenze eines Knotenpools ist auf die erwartete Last bemessen und bildet gleichzeitig die Kostengrenze. Eine Obergrenze ohne Bezug zur Last ist eine offene Kostenstelle. | IT-CT | V2 |
| KUB-56 | Keine öffentliche Adresse am Knoten | Ein Knoten trägt keine eigene öffentlich erreichbare Adresse. | IT-CT | T2 |
| KUB-57 | Kapazitätsreserve für die Verdrängung | Ein produktiver Knotenpool hält Reserve für die Verdrängung der Lasten eines Knotens während einer Wartung. Wie diese Reserve bemessen wird, ist festzulegen. | IT-CT | V2 |

Begründung zur Trennung der Pools: Die Systembestandteile eines Clusters führen seine Namensauflösung, seine Beobachtung und seine Richtliniendurchsetzung. Verdrängt eine Anwendungslast sie von einem Knoten, fallen diese Funktionen für den gesamten Cluster aus und nicht nur für die verursachende Anwendung. KUB-47 verlangt deshalb die erzwungene und nicht die vereinbarte Trennung.

Abgrenzung: Eine eigenständig bereitgestellte Maschine, ihre Abbildherkunft, ihre Sicherung und ihre Gastkonfigurationsprüfung stehen in Familie 06 Compute Services, Abschnitt 1 Sollkatalog – Zielkonfiguration. Ein Knoten dieses Dienstes ist technisch eine Maschine, gehört aber nicht dorthin, weil der Dienst ihn selbst erzeugt, austauscht und verwirft. Die dortigen Vorgaben zur Abbildpflege, zur Gastkonfiguration und zur Sicherung einer Maschine gelten für einen Knoten deshalb nicht. Ihre Entsprechung für diesen Dienst stehen in diesem Abschnitt und in Abschnitt 1.7.

### 1.7 Aktualisierung der Steuerebene und der Knoten

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| KUB-58 | Unterstützte Fassung | Ein Cluster läuft auf einer Nebenfassung, die der Hersteller im regulären Supportplan führt. Eine Fassung, die nur noch über einen gesonderten verlängerten Supportplan getragen wird, gilt als nicht unterstützt. | IT-CT | I2 · V2 |
| KUB-59 | Abstand zur jüngsten Fassung | Ein Cluster liegt höchstens zwei Nebenfassungen hinter der jüngsten vom Hersteller angebotenen Fassung. Wie dieser Abstand nachgehalten wird, ist festzulegen. | IT-CT | I2 |
| KUB-60 | Einheitlicher Fassungsstand | Die Cluster einer Umgebungsstufe tragen denselben Fassungsstand. Eine nicht produktive Umgebung liegt nicht hinter der zugehörigen produktiven Umgebung. | IT-CT | I2 |
| KUB-61 | Aktualisierung der Steuerebene | Die Aktualisierung der Steuerebene innerhalb einer Nebenfassung läuft automatisch über einen eingerichteten Kanal. Ein Wechsel auf eine neue Nebenfassung läuft über das Änderungsverfahren und nicht automatisch. | IT-CT | I2 · V2 |
| KUB-62 | Aktualisierung des Knotenabbilds | Das Abbild der Knoten wird automatisch auf den jeweils aktuellen Stand der Abbildreihe gebracht. Ein Knoten wird dabei ersetzt und nicht im laufenden Betrieb verändert. | IT-CT | I2 |
| KUB-63 | Wartungsfenster der Steuerebene | Für die Aktualisierung der Steuerebene besteht ein eingerichtetes Wartungsfenster mit festem Rhythmus und fester Dauer. | IT-CT | V2 |
| KUB-64 | Wartungsfenster der Knoten | Für die Aktualisierung der Knotenabbilder besteht ein eigenes, vom Fenster der Steuerebene getrenntes Wartungsfenster. | IT-CT | V2 |
| KUB-65 | Staffelung über die Umgebungen | Das Wartungsfenster einer nicht produktiven Umgebung liegt vor dem Fenster der zugehörigen produktiven Umgebung. Damit wirkt ein Fehler zuerst dort, wo er keinen fachlichen Schaden anrichtet. | IT-CT | V2 · I2 |
| KUB-66 | Verdrängung während der Wartung | Während einer Aktualisierung werden die Lasten eines Knotens geordnet verdrängt. Eine Anwendung, die keine geordnete Verdrängung verträgt, benennt das vor der Aufnahme. | Workload-Team | V2 |
| KUB-67 | Fehlgeschlagene Aktualisierung | Eine fehlgeschlagene Aktualisierung der Steuerebene oder der Knotenabbilder erzeugt ein Signal und wird nicht bis zum nächsten Fenster abgewartet. | IT-CT | V2 · I2 |
| KUB-68 | Nachweis der Aktualisierung | Je Cluster ist nachweisbar, wann die Steuerebene und wann das Knotenabbild zuletzt erfolgreich aktualisiert wurden. | IT-CT | A2 · I2 |

Begründung zum Fassungsabstand: Ein Cluster auf der ältesten noch regulär unterstützten Nebenfassung hat keinen Vorlauf mehr. Verliert diese Fassung den Support, ist der Wechsel nicht planbar, sondern dringlich, und ein dringlicher Wechsel über eine Nebenfassung hinweg trifft gleichzeitig die Steuerebene, die Knoten und die Schnittstellen der Anwendungen. KUB-59 hält den Vorlauf offen, KUB-60 verhindert, dass eine Umgebung allein zurückfällt und der Wechsel zweimal geübt werden muss.

### 1.8 Herkunft und Zulassung der Container-Abbilder

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| KUB-69 | Zugelassene Abbildquelle | Ein Cluster bezieht Container-Abbilder allein aus der freigegebenen Abbildquelle der Bank. Ein Bezug unmittelbar aus einer öffentlichen Quelle ist nicht zugelassen. | IT-CT | T2 · I2 |
| KUB-70 | Netzweg zur Abbildquelle | Der Bezug eines Abbilds läuft über eine private Anbindung an die Abbildquelle und nicht über das öffentliche Netz. | IT-CT | T2 |
| KUB-71 | Identität für den Bezug | Der Cluster bezieht ein Abbild über eine eigene Identität mit allein lesender Berechtigung. Eine Identität, die Abbilder veröffentlichen darf, ist davon getrennt. | IT-CT | T2 |
| KUB-72 | Eindeutige Abbildangabe | Eine Last benennt ihr Abbild unveränderlich. Eine veränderliche Angabe wie die jeweils jüngste Fassung ist nicht zugelassen, weil sie denselben Stand bei jedem Neustart verändern kann. | Workload-Team | I2 |
| KUB-73 | Zulassungskontrolle gegen unsichere Abbilder | Der Cluster weist die Bereitstellung eines Abbilds mit schwerwiegenden bekannten Schwachstellen ab. Die Kontrolle wirkt verhindernd und nicht allein meldend. | IT-CT | T2 · I2 |
| KUB-74 | Schwellwert der Abweisung | Welche Schwere einer Schwachstelle zur Abweisung führt und welche Ausnahmen gelten, ist festzulegen. | IT-CT | T2 |
| KUB-75 | Grundzustand der Lastrechte | Eine Last läuft ohne Rechte des Systemverwalters im Container, ohne beschreibbares Wurzelverzeichnis und ohne zusätzliche Fähigkeiten des Betriebssystemkerns. | Workload-Team | T2 · I2 |
| KUB-76 | Privilegierte Lasten | Eine privilegierte Last, eine Last im Netz des Wirtssystems und eine Last mit Zugriff auf das Dateisystem des Knotens sind nicht zugelassen. Eine Abweichung ist begründet, befristet und je Namensraum erfasst. | IT-CT | T2 |
| KUB-77 | Ressourcenangaben einer Last | Jede Last benennt ihren Bedarf an Rechenzeit und Arbeitsspeicher sowie ihre Obergrenze. Eine Last ohne Angabe verdrängt andere Lasten und wird abgewiesen. | Workload-Team | V2 |
| KUB-78 | Herkunftsnachweis eines Abbilds | Ein Abbild trägt einen prüfbaren Nachweis seiner Herkunft aus dem freigegebenen Erzeugungsweg. Ob und wie dieser Nachweis im Cluster geprüft wird, ist festzulegen. | IT-CT | I2 · A2 |

Abgrenzung: Die Registrierung eines Abbilds, seine Verwahrung, seine Schwachstellenprüfung, seine Freigabe und die Aufbewahrung alter Fassungen stehen in Familie 08 Artifact & Container Registry Services, Abschnitt 1 Sollkatalog – Zielkonfiguration. Dieser Brief legt allein fest, was ein Cluster annimmt und was er abweist. Die Trennung ist wesentlich: die Prüfung eines Abbilds findet vor dem Cluster statt, die Durchsetzung der Prüfung findet im Cluster statt. Eine Prüfung ohne Durchsetzung bleibt ein Bericht.

### 1.9 Richtliniendurchsetzung im Cluster

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| KUB-79 | Durchsetzungsbestandteil | Jeder Cluster trägt den Bestandteil, über den zentrale Leitplanken auf der Datenebene durchgesetzt werden. | IT-CT | I2 · T2 |
| KUB-80 | Zugewiesene Leitplanken | Dem Cluster ist ein benanntes Bündel von Leitplanken zugewiesen. Ein aktiver Durchsetzungsbestandteil ohne zugewiesene Leitplanken setzt nichts durch. | IT-CT | I2 |
| KUB-81 | Wirkungsweise | Je Leitplanke ist festgelegt, ob sie verhindert oder allein meldet. Welche Leitplanken verhindernd wirken, ist festzulegen. | IT-CT | I2 |
| KUB-82 | Mindestinhalt der Leitplanken | Die Leitplanken umfassen mindestens die Abweisung privilegierter Lasten, die Abweisung des Zugriffs auf das Dateisystem des Knotens, die Pflicht zu Ressourcenangaben und die Begrenzung der zugelassenen Abbildquellen. | IT-CT | T2 · I2 |
| KUB-83 | Wirksamkeitsnachweis | Je Cluster ist auswertbar, welche Leitplanke wie oft gegriffen hat. Ein Nachweis allein über die Aktivierung des Bestandteils gilt nicht als Wirksamkeitsnachweis. | IT-CT | A2 · I2 |
| KUB-84 | Ausnahme von einer Leitplanke | Eine Ausnahme von einer Leitplanke ist begründet, auf einen Namensraum begrenzt und technisch befristet. | IT-CT | I2 |
| KUB-85 | Eigene Zulassungsregeln eines Workloads | Ein Workload-Team richtet keine eigenen Zulassungsregeln ein, die die zentralen Leitplanken aufheben oder überschreiben. | Workload-Team | I2 |

Begründung zum Wirksamkeitsnachweis: Dass der Durchsetzungsbestandteil aktiv ist, lässt sich von außen an der Azure-Ressource ablesen. Welche Regel er trägt und ob sie greift, lässt sich dort nicht ablesen. Die Lücke zwischen beidem ist die größte Nachweislücke dieser Familie, weil alle Vorgaben des Abschnitts 1.8 zu den Lastrechten allein über diesen Weg durchsetzbar sind. KUB-83 schließt die Lücke nicht durch eine weitere Einstellung, sondern durch eine Auswertung.

### 1.10 Dauerhafte Datenträger und clusterinterne Ablage

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| KUB-86 | Zugelassene Ablagearten | Für dauerhafte Daten einer Last sind benannte Ablagearten zugelassen, nämlich der blockorientierte Datenträger und die Dateifreigabe. Eine Ablage im Dateisystem des Knotens ist nicht zugelassen. | IT-CT | I2 · V2 |
| KUB-87 | Verschlüsselung der Ablage | Ein dauerhafter Datenträger ist im Ruhezustand verschlüsselt. | IT-CT | T2 |
| KUB-88 | Schlüsselhoheit | Für welche Schutzbedarfsklasse ein von der Bank verwalteter Schlüssel verlangt ist, ist festzulegen. Liegt die Schlüsselhoheit bei der Bank, hängt die Lesbarkeit der Daten am Fortbestand des Schlüssels. | IT-CT | T2 |
| KUB-89 | Netzzugriff auf die Ablage | Die Ablage eines dauerhaften Datenträgers ist aus dem öffentlichen Netz nicht erreichbar. | IT-CT | T2 |
| KUB-90 | Redundanz der Ablage | Ein dauerhafter Datenträger einer produktiven Last ist zonenredundant abgelegt, soweit seine Art das trägt. | IT-CT | V2 |
| KUB-91 | Lebenszyklus eines Datenträgers | Ein dauerhafter Datenträger überdauert den Pod, der ihn angefordert hat. Je Ablageart ist festgelegt, ob er mit der Löschung seiner Anforderung gelöscht oder erhalten wird. | IT-CT | I2 · D1 |
| KUB-92 | Löschung mit dem Namensraum | Wird ein Namensraum gelöscht, sind seine dauerhaften Datenträger ausdrücklich zu behandeln. Sie werden nicht stillschweigend erhalten und nicht stillschweigend gelöscht. | IT-CT | D1 · I2 |
| KUB-93 | Nicht mehr gebundene Datenträger | Ein dauerhafter Datenträger ohne Bindung an eine Last ist als solcher erkennbar und wird fortlaufend ausgewertet. | IT-CT | D1 |
| KUB-94 | Frist für einen nicht gebundenen Datenträger | Ein nicht mehr gebundener Datenträger wird nach einer festgelegten Frist gelöscht. Die Frist ist festzulegen. Ein unbefristet liegender Datenträger trägt Daten ohne Zuordnung, ohne Überwachung und ohne Sicherung. | IT-CT | D1 · T2 |
| KUB-95 | Clusterintern betriebene zustandsbehaftete Dienste | Ein zustandsbehafteter Fachdienst wie eine Datenbank oder eine Nachrichtenablage wird nicht im Cluster betrieben, sondern über den dafür vorgesehenen Dienst der Plattform bezogen. Eine Abweichung ist begründet und befristet. | IT-CT | V2 · I2 |

Abgrenzung: Die Härtung, die Netzanbindung und der Löschschutz eines Speicherkontos, das ein Cluster über einen Datenträgertreiber einbindet, stehen in Familie 01 Storage Services, Abschnitt 1 Sollkatalog – Zielkonfiguration. Der Betrieb und die dienstinterne Sicherung eines Datenbankdienstes stehen in Familie 02 Database Services, Abschnitt 1 Sollkatalog – Zielkonfiguration. Dieser Brief legt fest, welche Ablagearten ein Cluster einbindet und wie der Lebenszyklus eines aus dem Cluster heraus angeforderten Datenträgers aussieht.

Begründung zum Lebenszyklus: Ein aus dem Cluster heraus angeforderter Datenträger entsteht ohne eigenen Bereitstellungsvorgang und ohne Zuordnung zu einem Antragsteller. Er trägt den Namen seiner Anforderung und nicht den Namen einer Anwendung. Fällt die Anforderung weg, bleibt er als namenloses Objekt zurück. Er läuft dann außerhalb jeder Maschinenüberwachung, außerhalb jeder Sicherung und außerhalb jeder Zuordnung zu einem Schutzbedarf. KUB-93 und KUB-94 sind deshalb keine Aufräumregeln, sondern die einzige Stelle, an der dieser Objekttyp überhaupt erfasst wird.

### 1.11 Sicherung und Wiederherstellung des Clusterzustands

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| KUB-96 | Sicherungspflicht für den Clusterzustand | Der Zustand eines produktiven Clusters wird gesichert, also seine Kubernetes-Objekte je Namensraum. Ein Cluster ohne gesicherten Zustand ist nach einem Verlust nur über einen vollständigen neuen Lauf des Bereitstellungswegs herstellbar. | IT-CT | V2 · I2 |
| KUB-97 | Sicherungspflicht für dauerhafte Datenträger | Die dauerhaften Datenträger einer produktiven Last werden gesichert. Eine Last mit dauerhaften Daten wird ohne vereinbarte Sicherung nicht aufgenommen. | IT-CT | V2 |
| KUB-98 | Umfang einer Sicherung | Je Sicherung ist festgelegt, welche Namensräume und welche Datenträger sie umfasst. Ein Umfang, der sich auf alles bezieht, umfasst nicht die Objekte, die der Dienst nicht sichern kann, und ist deshalb kein belastbarer Umfang. | IT-CT | V2 |
| KUB-99 | Frequenz und Aufbewahrung | Frequenz und Aufbewahrungsdauer einer Sicherung richten sich nach dem Wiederanlaufziel der Anwendung. Beide sind festzulegen. | IT-CT | V2 |
| KUB-100 | Reproduzierbarkeit aus dem Bereitstellungsweg | Die Azure-seitige Konfiguration eines Clusters und die Kubernetes-Objekte der zentralen Clusterdienste sind aus dem Bereitstellungsweg vollständig reproduzierbar. Dies ist die Rückfallebene für den Verlust des Clusters selbst. | IT-CT | V2 · I2 |
| KUB-101 | Wiederherstellung eines Namensraums | Ein einzelner Namensraum ist ohne Eingriff in die übrigen Namensräume desselben Clusters wiederherstellbar. | IT-CT | V2 |
| KUB-102 | Wiederherstellung in einen anderen Cluster | Eine Wiederherstellung in einen neu aufgebauten Cluster ist möglich. Dies ist der einzige Weg nach dem Verlust des Clusters und nicht nur eines Namensraums. | IT-CT | V2 |
| KUB-103 | Wiederherstellungsproben | Die Wiederherstellung eines Namensraums und die Wiederherstellung eines dauerhaften Datenträgers werden geprobt. Umfang, Rhythmus und Nachweisform sind festzulegen. | IT-CT | V2 · I2 |
| KUB-104 | Fachliche Abnahme nach einer Wiederherstellung | Nach einer Wiederherstellung stellt das Workload-Team die fachliche Arbeitsfähigkeit seiner Anwendung fest. Ein wiederhergestellter Namensraum ist keine abgenommene Anwendung. | Workload-Team | I2 · V2 |

Abgrenzung: Der Tresorbetrieb, die Tresorhärtung, der Aufbau einer Sicherungsrichtlinie, die Aufbewahrung und die Wiederherstellungsorganisation stehen in Familie 14 Backup & Recovery Services, Abschnitt 1.5 Umfang der Sicherung. Dieser Brief legt fest, was an diesem Dienst zu sichern ist und welche Wiederherstellungswege bestehen.

Warum der Clusterzustand eigens zu sichern ist: Eine Sicherung erfasst einen Datenträger über die Maschine, an der er hängt. Ein dauerhafter Datenträger eines Clusters hängt an keiner benannten Maschine, sondern an einem Pod, der ihn jederzeit auf einen anderen Knoten mitnimmt. Deshalb erfasst die Sicherung einer Maschine ihn nicht. Der Zustand eines Clusters liegt zudem nicht auf einem Datenträger, sondern im Zustandsspeicher der Steuerebene, auf den die Bank keinen Zugriff hat. Beides zusammen bedeutet, dass ein Cluster ohne eine eigens eingerichtete Sicherung in keinem Sicherungsbestand erscheint, auch wenn jede Maschine der Umgebung gesichert ist.

### 1.12 Protokollierung und Metriken

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| KUB-105 | Zugriffsprotokolle der Kubernetes-Schnittstelle | Die Zugriffe auf die Kubernetes-Schnittstelle werden protokolliert und in die zentrale Protokollablage aufgenommen. Dies ist die einzige Quelle, aus der eine Handlung innerhalb des Clusters einer Identität zuzuordnen ist. | IT-CT | A2 · T2 |
| KUB-106 | Umfang der Zugriffsprotokolle | Aufgenommen werden sowohl die Zugriffe auf die Schnittstelle insgesamt als auch die auf Verwaltungshandlungen eingegrenzte Fassung. Die eingegrenzte Fassung allein genügt nicht, weil ein lesender Zugriff auf ein Geheimnis darin nicht erscheint. | IT-CT | A2 · T2 |
| KUB-107 | Protokolle der Steuerebenenbestandteile | Die Protokolle der Steuerebenenbestandteile für Planung, Steuerung, Skalierung, Zugangsprüfung und Datenträgeranbindung werden aufgenommen. | IT-CT | A2 · V2 |
| KUB-108 | Protokollierung privilegierter Handlungen | Eine Handlung über eine aktivierte umfassende Berechtigung ist in den Zugriffsprotokollen als solche erkennbar. | IT-CT | A2 |
| KUB-109 | Beobachtung der Lasten | Zustand, Neustartzahl und Ressourcenverbrauch der Knoten und Lasten werden aufgenommen. | IT-CT | V2 |
| KUB-110 | Ereignisse des Clusters | Die Ereignisse der Kubernetes-Ebene werden aufgenommen, soweit sie die Planung und den Zustand der Lasten betreffen. | IT-CT | V2 |
| KUB-111 | Anwendungsausgaben | Die Ausgaben der Container einer Anwendung werden aufgenommen. Das Workload-Team verantwortet, dass sie keine Geheimnisse und keine nicht erforderlichen personenbezogenen Daten enthalten. | Workload-Team | A2 · D1 |
| KUB-112 | Kennzahlenablage | Die Kennzahlen des Clusters werden in einer abfragbaren Ablage geführt, damit eine Auswertung über die Zeit möglich ist. Ob dafür die verwaltete Kennzahlenablage genutzt wird, ist festzulegen. | IT-CT | V2 |
| KUB-113 | Sichtbarkeit der Kosten je Namensraum | Die Kosten eines Clusters sind je Namensraum zurechenbar. Ohne diese Zurechnung trägt der Cluster die Kosten aller Anwendungen gemeinsam. | IT-CT | — |
| KUB-114 | Inhalt eines Protokolleintrags | Ein Eintrag der Zugriffsprotokolle trägt die aufrufende Identität, den Zeitpunkt, den Namensraum, das betroffene Objekt und das Ergebnis. | IT-CT | A2 |
| KUB-115 | Zeitbezug | Die Knoten eines Clusters beziehen ihre Zeit aus der Zeitquelle der Plattform, damit die Einträge unterschiedlicher Quellen zusammenführbar sind. | Microsoft | A2 · I2 |
| KUB-116 | Clusterintern betriebene Beobachtung | Wird ein Beobachtungsstapel im Cluster selbst betrieben, unterliegt seine Ablage den Vorgaben des Abschnitts 1.10, sein Zugang den Vorgaben des Abschnitts 1.5 und seine Aufbewahrung einer ausdrücklichen Festlegung. Seine sicherheitsrelevanten Inhalte werden an die Detektionsumgebung weitergegeben. | IT-CT | T2 · A2 |

Abgrenzung: Der Aufnahmepfad, das Arbeitsbereichsmodell, die Tabellenpläne und die Aufbewahrungsfrist stehen in Familie 13 Monitoring & Observability, Abschnitt 1.5 Datenaufnahme, Protokollklassen und Agenten. Die Azure-seitige Auswertung der Kubernetes-Quellen steht dort in Abschnitt 1.9 Kubernetes-Observability. Dieser Brief legt allein fest, welche Quellen dieser Dienst liefert und welche davon der Pflicht unterliegen.

Warum die Zugriffsprotokolle hier den Vorrang haben: Eine Handlung an der Azure-Ressource eines Clusters erscheint in der zentralen Vorgangsprotokollierung. Eine Handlung innerhalb des Clusters erscheint dort nicht. Wer einen Namensraum löscht, ein Geheimnis liest oder eine Berechtigung in der Datenebene erweitert, hinterlässt in Azure keine Spur. Die Zugriffsprotokolle der Kubernetes-Schnittstelle sind die einzige Quelle für diese Handlungen. Fehlen sie, ist von der gesamten Datenebene eines Clusters nichts nachweisbar, obwohl dort der Schaden entsteht. Das Schutzziel A2 ist ohne KUB-105 und KUB-106 für diesen Dienst nicht erreichbar.

### 1.13 Alarmierung

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| KUB-117 | Einrichtung der Signale | Für die unten aufgeführten Signale bestehen Regeln je Cluster. Ein Signal ohne eingerichtete Regel ist nicht wirksam, auch wenn die zugrunde liegende Quelle aufgenommen wird. | IT-CT | V2 · T2 |
| KUB-118 | Empfängerklasse je Signal | Jedes Signal ist einer der vier Empfängerklassen zugeordnet. Die Zuordnung steht in der folgenden Tabelle und ist je Signal begründet. | IT-CT | V2 |
| KUB-119 | Voraussetzung der clusterinternen Signale | Ein Signal auf einen Zustand innerhalb des Clusters setzt die Aufnahme der zugehörigen Quelle nach Abschnitt 1.12 voraus. Ein solches Signal ist ohne sie nicht einrichtbar. | IT-CT | V2 |

| Signal | Auslöser | Empfängerklasse | Begründung der Einordnung |
| --- | --- | --- | --- |
| Verwaltungsendpunkt öffentlich erreichbar | Eine Änderung schaltet die öffentliche Erreichbarkeit der Kubernetes-Schnittstelle ein | Sofortreaktion | Der gesamte Cluster ist damit aus dem Internet ansprechbar. Die Wirkung tritt sofort ein und betrifft jeden Namensraum gleichzeitig |
| Lokale Clusterkonten eingeschaltet | Eine Änderung aktiviert die lokalen Clusterkonten | Sofortreaktion | Ein Zugang ohne Verzeichnisprüfung entsteht, und jede Handlung darüber ist keiner Person zuzuordnen. Der Nachweis nach A2 fällt rückwirkend aus |
| Privilegierte Last angenommen | Eine Last mit Rechten des Systemverwalters, mit Zugriff auf das Dateisystem des Knotens oder im Netz des Wirtssystems wird bereitgestellt | Sofortreaktion | Eine solche Last erreicht den Knoten und damit die Lasten aller anderen Namensräume auf ihm. Die Namensraumtrennung ist aufgehoben |
| Befund der Containerüberwachung mit hoher Schwere | Die Sicherheitsüberwachung meldet einen Befund hoher Schwere an einem Cluster | Sofortreaktion | Ein laufender Angriff auf der Datenebene ist anzunehmen. Die Eingriffe am Cluster erbringt der Betrieb, die Bewertung die Detektion |
| Steuerebene nicht erreichbar | Die Kubernetes-Schnittstelle antwortet nicht | Bereitschaft | Laufende Lasten arbeiten weiter, neue Bereitstellungen und jede Selbstheilung fallen aus. Die Lage verschlechtert sich mit jedem weiteren Knotenverlust |
| Knotenpool an der Obergrenze | Ein Knotenpool erreicht seine festgelegte Obergrenze | Bereitschaft | Weitere Lasten werden nicht mehr geplant. Eine Erhöhung der Grenze ist eine Entscheidung mit Kostenfolge und keine Routinehandlung |
| Lasten dauerhaft ohne Planung | Lasten verbleiben über eine festgelegte Dauer ohne zugewiesenen Knoten | Bereitschaft | Entweder fehlt Kapazität oder eine Anforderung ist nicht erfüllbar. In beiden Fällen läuft die Anwendung nicht an |
| Fehlgeschlagene Aktualisierung | Die Aktualisierung der Steuerebene oder des Knotenabbilds schlägt fehl | Bereitschaft | Der Cluster bleibt auf einem Stand mit bekannten Schwachstellen, und das nächste Fenster liegt eine Woche entfernt |
| Fehlgeschlagener Sicherungslauf | Ein Sicherungslauf für den Clusterzustand oder einen dauerhaften Datenträger schlägt fehl | Bereitschaft | Die Rückfallebene fehlt ab diesem Zeitpunkt. Der Schaden entsteht nicht jetzt, sondern beim nächsten Verlust |
| Fassung ohne regulären Support | Die Nebenfassung eines Clusters verlässt den regulären Supportplan | Arbeitstag | Die Lage ist seit Wochen absehbar und ändert sich nicht über Nacht. Der Wechsel ist ein geplanter Vorgang mit Wartungsfenster |
| Zulassungskontrolle abgeschaltet | Die Kontrolle gegen unsichere Abbilder oder der Durchsetzungsbestandteil ist nicht aktiv | Arbeitstag | Bestehende Lasten laufen unverändert weiter. Die Wirkung tritt erst mit der nächsten Bereitstellung ein |
| Nicht gebundene dauerhafte Datenträger | Die Zahl der Datenträger ohne Bindung an eine Last überschreitet einen festgelegten Wert | Arbeitstag | Kein unmittelbarer Schaden. Es entstehen Kosten und eine Datenablage ohne Zuordnung, beides mit Handlungsbedarf am Arbeitstag |
| Knotenpool ohne Zonenverteilung | Ein produktiver Knotenpool liegt vollständig in einer Zone | Arbeitstag | Die Abhilfe ist ein Neuaufbau des Pools und damit ein geplanter Vorgang. Der Zustand ist unverändert riskant, aber nicht akut |
| Netzwerkpolitik eines Namensraums fehlt | Ein Namensraum trägt keine Netzwerkpolitik | Arbeitstag | Der Namensraum ist innerhalb des Clusters offen. Das ist eine Abweichung mit klarer Abhilfe und ohne Zeitdruck in Minuten |
| Knotenabbild aktualisiert | Die Knoten eines Clusters wurden erfolgreich auf einen neuen Abbildstand gebracht | Nachrichtlich | Der Vorgang ist erwünscht und erfolgreich. Die Nachricht dient dem Nachweis nach KUB-68 |
| Kostenentwicklung eines Clusters | Die Kosten eines Clusters überschreiten den erwarteten Rahmen | Nachrichtlich | Keine technische Störung. Der Befund gehört in die Kapazitäts- und Kostenbetrachtung und nicht in die Störungsbearbeitung |

Abgrenzung: Die vier Empfängerklassen, ihre Bedeutung und der Zustellweg stehen in Familie 13 Monitoring & Observability, Abschnitt 1.8 Visualisierung, Alarmierung und Betriebsübergabe. Die Signale auf den Zustand eines Sicherungstresors stehen in Familie 14 Backup & Recovery Services, Abschnitt 1.9 Überwachung der Sicherungsläufe. Dieser Brief ordnet allein die Signale dieses Dienstes ein.

### 1.14 Verfügbarkeit, Zonen und Lebenszyklus

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| KUB-120 | Zonenverteilung der Knotenpools | Ein produktiver Knotenpool verteilt seine Knoten über mehrere Verfügbarkeitszonen der Region. | IT-CT | V2 |
| KUB-121 | Zonenverteilung des Systempools | Der Systempool eines produktiven Clusters ist über mehrere Zonen verteilt. Ein Systempool in einer Zone macht den Ausfall dieser Zone zum Ausfall des Clusters. | IT-CT | V2 |
| KUB-122 | Verteilung der Lasten über Zonen | Eine produktive Anwendung verteilt ihre Replikate über die Zonen der Knotenpools. Eine Anwendung mit mehreren Replikaten in einer Zone ist nicht zonenredundant. | Workload-Team | V2 |
| KUB-123 | Selbstheilung durch den Dienst | Der Dienst ersetzt einen ausgefallenen Knoten und plant die Lasten auf verbleibende Knoten um. Die Leistung setzt freie Kapazität in den verbleibenden Zonen voraus. | Microsoft | V2 |
| KUB-124 | Mindestzahl der Replikate | Eine produktive Anwendung läuft mit mehr als einem Replikat. Ein einzelnes Replikat fällt bei jedem Knotenwechsel aus, auch bei einem geplanten. | Workload-Team | V2 |
| KUB-125 | Verdrängungsbudget einer Anwendung | Eine produktive Anwendung benennt, wie viele ihrer Replikate gleichzeitig entfallen dürfen. Ohne diese Angabe entfernt eine Wartung alle Replikate eines Knotens gleichzeitig. | Workload-Team | V2 |
| KUB-126 | Ausgewertete Kennzahlen | Ausgewertet werden die Auslastung der Knoten, die Zahl der nicht geplanten Lasten, die Neustartzahl der Container, der freie Platz auf den Knotendatenträgern und die Erreichbarkeit der Steuerebene. | IT-CT | V2 |
| KUB-127 | Regionale Wiederherstellung | Eine Wiederherstellung in einer zweiten Region gehört nicht zum Angebot. Ein Anspruch darauf verlangt einen zweiten Cluster in einer zweiten Region und ist eine eigene Ausgestaltung. | IT-CT | V2 |
| KUB-128 | Stilllegung eines Clusters | Die Stilllegung eines Clusters umfasst den Cluster, seine Knotenpools, seine dauerhaften Datenträger, seine Identität, seine private Namenszone, seine Protokollziele und seine Sicherungsobjekte. | IT-CT | D1 · T2 |

### 1.15 Durchsetzung und Abweichungsnachweis

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| KUB-129 | Erzwingung der Azure-seitigen Vorgaben | Die Vorgaben dieses Briefs, die an der Azure-Ressource eines Clusters wirken, werden über eine zentral zugewiesene Leitplanke erzwungen und nicht je Cluster vereinbart. | IT-CT | I2 |
| KUB-130 | Wirkungsweise der Leitplanke | Je Vorgabe ist festgelegt, ob die zugewiesene Leitplanke verhindert oder allein meldet. | IT-CT | I2 |
| KUB-131 | Abweichungsbericht | Je Cluster liegt ein fortlaufender Abgleich gegen die Vorgaben dieses Briefs vor. Der Bericht ist an einen benannten Empfänger gebunden. | IT-CT | A2 · I2 |
| KUB-132 | Befristung einer Ausnahme | Eine Ausnahme von einer Vorgabe dieses Briefs ist begründet, auf einen Cluster begrenzt und technisch befristet. | IT-CT | I2 |
| KUB-133 | Zwei Durchsetzungsebenen | Die Vorgaben dieses Briefs wirken auf zwei Ebenen. Die Azure-seitigen Vorgaben werden über eine Leitplanke der Plattform erzwungen, die clusterinternen über den Durchsetzungsbestandteil nach Abschnitt 1.9. Je Vorgabe ist die zuständige Ebene benannt. | IT-CT | I2 |
| KUB-134 | Prüfung des Bestands | Der Bestand der Cluster wird in einem festen Rhythmus gegen diesen Brief geprüft. Der Rhythmus ist festzulegen. | IT-CT | A2 |

### 1.16 Leistungsgrenzen und Kapazität

| Grenze | Bedeutung für Workloads |
| --- | --- |
| Ein Cluster ist keine Anwendungsverfügbarkeit | Ein laufender Cluster sagt nichts darüber, ob eine Anwendung erreichbar ist. Replikate, Verdrängungsbudgets, Bereitschaftsprüfungen und Ressourcenangaben entscheiden darüber, und sie liegen beim Workload-Team |
| Ein Namensraum trennt nicht erzwungen | Die Lasten verschiedener Namensräume teilen Knoten und Betriebssystemkern. Eine Trennung auf Kernebene verlangt getrennte Cluster |
| Kein Erhalt lokaler Containerdaten | Ein Container kann jederzeit beendet und auf einem anderen Knoten neu gestartet werden. Daten im Container selbst sind danach verloren |
| Keine automatische Sicherung | Weder der Clusterzustand noch ein dauerhafter Datenträger ist ohne eine eigens eingerichtete Sicherung gesichert. Die Sicherung der Maschinen einer Umgebung erfasst einen Cluster nicht |
| Keine regionale Wiederherstellung | Der Verlust der Region bedeutet den Verlust des Clusters. Ein Wiederanlauf in einer zweiten Region ist nicht Teil des Angebots |
| Kapazität der Zone beim Neuaufbau | Ein Knotenpool erhält seine Knoten nur, soweit die gewählte Maschinengröße in der Zone verfügbar ist. Eine Reservierung der Kapazität besteht nicht |
| Adressbedarf im Netz | Ein Cluster belegt Adressen im Spoke-Netz für seine Knoten und für die Lastverteilung. Die Zahl der Pods wirkt darauf nur beim netzgebundenen Modell |
| Fassungswechsel ist nicht rückholbar | Ein Wechsel auf eine neue Nebenfassung lässt sich nicht zurücknehmen. Die Verträglichkeit der Anwendungsschnittstellen ist vorher zu prüfen |
| Die Datenebene ist von außen nicht lesbar | Welche Rollen, Richtlinien und Objekte im Cluster wirken, ist über die Azure-Verwaltungsebene nicht erhebbar. Jeder Nachweis dazu entsteht aus einer Quelle im Cluster |

## 2. Servicelevel, Leistung und Wiederanlauf

Einordnung: Die Verfügbarkeitszusage des Herstellers bezieht sich auf die Erreichbarkeit der Kubernetes-Schnittstelle und ist von der gewählten Dienstklasse abhängig. Sie sagt nichts über die Verfügbarkeit einer Anwendung auf dem Cluster. Eine interne Zusage für den Dienst besteht nicht, die Entscheidung dazu steht in Abschnitt 5.1.

### 2.1 Kennzahlen und Grenzen

| Kennzahl | Standardprofil | Grenze |
| --- | --- | --- |
| Erreichbarkeit der Steuerebene | Zusage des Herstellers nach gewählter Dienstklasse | Gilt für die Schnittstelle, nicht für die Lasten. Laufende Lasten arbeiten bei einer gestörten Steuerebene weiter, neue Bereitstellungen und die Selbstheilung fallen aus |
| Verfügbarkeit einer Anwendung | Keine Zusage durch diesen Dienst | Ergibt sich aus Replikatzahl, Zonenverteilung, Verdrängungsbudget und Bereitschaftsprüfung der Anwendung |
| Zonenausfall | Verbleibende Zonen tragen die Lasten weiter, soweit Pools und Lasten verteilt sind | Setzt freie Kapazität in den verbleibenden Zonen und eine zonentaugliche Ablage voraus |
| Regionsausfall | Keine Zusage | Ein Wiederanlauf verlangt einen zweiten Cluster in einer zweiten Region |
| Wiederanlaufzeit nach Verlust eines Namensraums | Abhängig von der eingerichteten Sicherung | Ohne Sicherung des Clusterzustands besteht kein Wiederanlaufweg außer einem vollständigen neuen Lauf des Bereitstellungswegs |
| Wiederanlaufpunkt dauerhafter Daten | Letzter erfolgreicher und wiederherstellbarer Sicherungspunkt des Datenträgers | Ohne eingerichtete Sicherung besteht kein Wiederanlaufpunkt |
| Aktualisierungsfenster | Ein Fenster je Woche für die Steuerebene und ein getrenntes für die Knoten, je vier Stunden | Innerhalb des Fensters werden Knoten ersetzt und Lasten verdrängt. Eine Anwendung ohne Verdrängungsbudget ist in dieser Zeit nicht durchgehend erreichbar |
| Höherer Verfügbarkeitsanspruch | Nicht durch einen einzelnen Cluster erreichbar | Verlangt mehrere Cluster und eine Lastverteilung darüber, beides ist eine eigene Ausgestaltung |

### 2.2 Technische Wiederherstellung nach Fehlerbild

| Fehlerbild | Technische Leistung | Voraussetzung / Grenze |
| --- | --- | --- |
| Eine Last beendet sich | Der Dienst startet sie neu und plant sie bei Bedarf auf einen anderen Knoten | Die Last muss ohne lokalen Zustand neu starten können |
| Ein Knoten fällt aus | Der Dienst ersetzt den Knoten und plant die Lasten um | Freie Kapazität im Pool und mehrere Replikate der betroffenen Lasten |
| Eine Verfügbarkeitszone fällt aus | Die verbleibenden Zonen tragen die Lasten weiter | Knotenpools und Lasten müssen über Zonen verteilt sein. Ein Pool in einer Zone fällt vollständig aus |
| Die Steuerebene ist gestört | Der Hersteller stellt sie wieder her | Kein Eingriff durch den Betrieb möglich. Die Wiederanlaufzeit ist nicht steuerbar |
| Eine fehlerhafte Anwendungsfassung ist bereitgestellt | Rücknahme auf die vorige Fassung aus dem Bereitstellungsweg | Die vorige Abbildfassung muss in der Abbildquelle noch vorhanden sein |
| Die Clusterkonfiguration ist fehlerhaft | Korrektur über einen erneuten Lauf des Bereitstellungswegs | Die Konfiguration muss vollständig aus dem Bereitstellungsweg entstehen |
| Ein Namensraum ist gelöscht | Wiederherstellung aus der Sicherung des Clusterzustands | Setzt eine eingerichtete Sicherung mit diesem Namensraum im Umfang voraus |
| Ein dauerhafter Datenträger ist gelöscht | Wiederherstellung aus seinem Sicherungspunkt | Setzt eine eingerichtete Sicherung des Datenträgers voraus. Eine Rückholung ohne Sicherung besteht nicht |
| Der Cluster ist verloren | Neuaufbau über den Bereitstellungsweg und Wiederherstellung der Namensräume in den neuen Cluster | Setzt die vollständige Reproduzierbarkeit nach KUB-100 und eine Sicherung nach KUB-96 voraus. Fehlt eines von beiden, ist der Verlust endgültig |
| Ein Abbild mit einer Schwachstelle läuft | Austausch des Abbilds und neue Bereitstellung | Die Behebung liegt beim Workload-Team. Der Cluster kann die Last beenden, aber nicht reparieren |
| Eine Last greift auf fremde Daten zu | Begrenzung über Netzwerkpolitik und Entzug der Berechtigung | Die Wirksamkeit setzt eine Netzwerkpolitik je Namensraum nach KUB-27 voraus |
| Ein Knoten ist kompromittiert | Entfernen des Knotens aus dem Pool und Ersatz durch einen neuen | Die Lasten auf dem Knoten gelten als betroffen. Der Umfang ist ohne Zugriffsprotokolle nicht bestimmbar |
| Die Region ist gestört | Kein Wiederanlauf im Standardangebot | Zweiter Cluster und Datenhaltung in einer zweiten Region wären eine eigene Ausgestaltung |

### 2.3 Wiederanlaufkette nach dem Verlust eines Clusters

| Glied | Zuständig | Technischer Planungswert | Herkunft des Werts |
| --- | --- | --- | --- |
| Feststellung des Verlusts | IT-CT | festzulegen | Hängt an der Signalregel nach KUB-117 und an der Empfängerklasse. Ohne eingerichtete Regel beginnt die Kette mit einer Meldung des Workload-Teams |
| Entscheidung über den Neuaufbau | IT-CT | festzulegen | Verfahrensentscheidung, in Abschnitt 5.1 geführt |
| Neuaufbau des Netzes und der Namenszone | IT-CT | festzulegen | Vorleistung aus Familie 05 Networking & Connectivity, Abschnitt 1.8 Private Anbindung der Plattformdienste |
| Neuaufbau des Clusters über den Bereitstellungsweg | IT-CT | festzulegen | Setzt KUB-100 voraus. Der Wert ist nicht belegt, weil ein Neuaufbau nicht geprobt ist |
| Neuaufbau der Knotenpools | IT-CT | festzulegen | Hängt an der Verfügbarkeit der Maschinengrößen in den Zonen. Eine Reservierung besteht nicht, siehe KUB-127 |
| Wiederherstellung der zentralen Clusterdienste | IT-CT | festzulegen | Aus dem Bereitstellungsweg. Der Wert ist nicht belegt |
| Wiederherstellung der Namensräume | IT-CT | festzulegen | Setzt KUB-96 voraus. Ohne Sicherung des Clusterzustands besteht dieses Glied nicht |
| Wiederherstellung der dauerhaften Datenträger | IT-CT | festzulegen | Setzt KUB-97 voraus. Wächst mit der Datenmenge |
| Erneute Bereitstellung der Anwendungen | Workload-Team | festzulegen | Aus dem Bereitstellungsweg des Workloads, nicht aus der Sicherung |
| Prüfung der Erreichbarkeit | IT-CT | festzulegen | Setzt den wiederhergestellten Veröffentlichungsweg voraus |
| Fachliche Abnahme | Workload-Team | festzulegen | Nach KUB-104. Liegt außerhalb der technischen Kette |

Kein Glied dieser Kette trägt einen belegten Planungswert. Der Grund ist, dass ein Neuaufbau eines Clusters nicht geprobt ist und dass die beiden Glieder zur Wiederherstellung der Namensräume und der dauerhaften Datenträger eine Sicherung voraussetzen, die am Stichtag nicht eingerichtet ist. Die Kette ist deshalb vollständig beschrieben und vollständig unbelegt. Die Festlegung der Werte ist in Abschnitt 5.1 geführt.

## 3. Zuständigkeiten und Beiträge

Ein Workload-Team soll keinen Cluster aufbauen, härten, aktualisieren und überwachen müssen, um eine containerisierte Anwendung betreiben zu können. Die Familie wird deshalb als zentral bereitgestellter und gehärteter Service angeboten. Die Verantwortung für den Cluster, seine Knoten, seine Netzeinbindung, seine Richtliniendurchsetzung und seine Protokollierung liegt bei IT-CT. Die Verantwortung für die Anwendung, ihre Abbilder, ihre Kubernetes-Objekte und ihre Verfügbarkeitsauslegung liegt beim Workload-Team. Diese Grenze verläuft innerhalb desselben Clusters und nicht zwischen zwei Ressourcen, und darin unterscheidet sich diese Familie von jeder anderen.

### 3.1 Zuständigkeitsmatrix

| Aufgabe | IT-CT | Workload-Team | Microsoft | SO-SEC |
| --- | --- | --- | --- | --- |
| Bereitstellung des Clusters | führt | beantragt | stellt bereit | — |
| Betrieb der Steuerebene | — | — | stellt bereit | — |
| Fassungsstand des Clusters | führt | wirkt mit | stellt bereit | — |
| Netzeinbindung und privater Verwaltungsendpunkt | führt | wirkt mit | stellt bereit | — |
| Adressplanung für Pods und Dienste | führt | wirkt mit | — | — |
| Netzwerkpolitik der Plattform im Cluster | führt | — | stellt bereit | wirkt mit |
| Netzwerkpolitik je Namensraum | wirkt mit | führt | — | — |
| Veröffentlichung einer Anwendung | führt | beantragt | stellt bereit | — |
| Verzeichnisanbindung und Autorisierung über Azure | führt | — | stellt bereit | — |
| Berechtigungen auf der Kubernetes-Schnittstelle | führt | beantragt | — | wirkt mit |
| Aktivierung umfassender Clusterrechte | führt | beantragt | — | wirkt mit |
| Namensräume und ihre Zuordnung | führt | beantragt | — | — |
| Dienstkonten und Rechte innerhalb eines Namensraums | wirkt mit | führt | — | — |
| Föderierte Identität einer Last | führt | beantragt | stellt bereit | — |
| Bezug der Geheimnisse zur Laufzeit | wirkt mit | führt | stellt bereit | — |
| Knotenpools, Größen und Grenzen | führt | wirkt mit | stellt bereit | — |
| Knotenabbild und seine Aktualisierung | setzt um | — | stellt bereit | — |
| Härtung der Knoten | führt | — | stellt bereit | wirkt mit |
| Wartungsfenster und seine Staffelung | führt | wirkt mit | stellt bereit | — |
| Verträglichkeit der Anwendung mit einem Fassungswechsel | wirkt mit | führt | — | — |
| Zugelassene Abbildquelle und Netzweg dorthin | führt | — | stellt bereit | wirkt mit |
| Erzeugung, Prüfung und Freigabe eines Abbilds | wirkt mit | führt | — | wirkt mit |
| Zulassungskontrolle gegen unsichere Abbilder | führt | wirkt mit | stellt bereit | wirkt mit |
| Grundzustand der Lastrechte im Abbild | wirkt mit | führt | — | wirkt mit |
| Zentrale Leitplanken auf der Datenebene | führt | — | stellt bereit | wirkt mit |
| Ausnahme von einer Leitplanke | führt | beantragt | — | wirkt mit |
| Zugelassene Ablagearten und Datenträgerklassen | führt | wirkt mit | stellt bereit | — |
| Anforderung eines dauerhaften Datenträgers | wirkt mit | führt | — | — |
| Auswertung und Löschung nicht gebundener Datenträger | führt | wirkt mit | — | — |
| Sicherung des Clusterzustands | führt | wirkt mit | stellt bereit | — |
| Sicherung der dauerhaften Datenträger | führt | beantragt | stellt bereit | — |
| Wiederherstellungsproben | führt | wirkt mit | — | — |
| Fachliche Abnahme nach einer Wiederherstellung | wirkt mit | führt | — | — |
| Protokollierung der Kubernetes-Schnittstelle | führt | — | stellt bereit | wirkt mit |
| Aufnahme der Anwendungsausgaben | wirkt mit | führt | stellt bereit | — |
| Signalregeln und Empfängerklassen | führt | wirkt mit | stellt bereit | — |
| Sicherheitsüberwachung der Container | setzt um | — | stellt bereit | führt |
| Bearbeitung eines Sicherheitsvorfalls im Cluster | setzt um | wirkt mit | — | führt |
| Klassifizierung der verarbeiteten Daten | wirkt mit | führt | — | wirkt mit |
| Replikatzahl, Verdrängungsbudget und Zonenverteilung der Lasten | wirkt mit | führt | — | — |
| Kostenzurechnung je Namensraum | führt | wirkt mit | stellt bereit | — |
| Stilllegung eines Clusters | führt | beantragt | — | — |

Die Lesart der Matrix. Führt bedeutet die Entscheidung und die Durchführung. Wirkt mit bedeutet einen erforderlichen Beitrag ohne Entscheidung. Stellt bereit bedeutet eine Produkteigenschaft des Herstellers. Beantragt bedeutet die Auslösung über das Verfahren. Setzt um bedeutet die technische Umsetzung einer an anderer Stelle getroffenen Entscheidung. Ein Gedankenstrich bedeutet keine Beteiligung.

SO-SEC setzt in der Cloud nichts um. Die Stelle wirkt an der Festlegung der Härtung, an der Bewertung von Befunden und an der Vorfallsbearbeitung mit und führt die Detektion. Die technischen Eingriffe am Cluster erbringt in jedem Fall IT-CT.

### 3.2 Was über den zentralen Bereitstellungsweg entsteht

Über den Bereitstellungsweg entstehen der Cluster, seine Identität, seine Knotenpools, sein privater Verwaltungsendpunkt mit der zugehörigen privaten Namenszone, seine Verzeichnisanbindung, die Abschaltung der lokalen Clusterkonten, seine Wartungsfenster, sein Durchsetzungsbestandteil, seine Diagnoseeinstellung samt Protokollziel und seine Anbindung an die Containerüberwachung. Ein Workload-Team richtet keinen dieser Gegenstände selbst ein und kann keinen davon abschalten.

Nicht über diesen Weg entstehen die Kubernetes-Objekte einer Anwendung, ihre Namensraumpolitik, ihre Dienstkonten, ihre dauerhaften Datenträgeranforderungen und ihre Abbilder. Diese entstehen über den Bereitstellungsweg des Workloads, der eigenen Regeln folgt und dessen Nachweis nicht aus der Azure-Verwaltungsebene zu führen ist.

### 3.3 Was die konsumierende Seite bereitstellt

| Kennung | Thema | Beitrag des Workload-Teams | Erwarteter Nachweis |
| --- | --- | --- | --- |
| KUB-135 | Begründung der Betriebsform | Legt dar, warum die Anwendung einen Cluster braucht und nicht über einen Plattformdienst für Anwendungslaufzeiten betrieben werden kann | Begründung im Aufnahmeantrag |
| KUB-136 | Schutzbedarf der Anwendung | Benennt den Schutzbedarf der Anwendung und die Klassen der verarbeiteten Daten, einschließlich personenbezogener Daten | Schutzbedarfsfeststellung |
| KUB-137 | Verträglichkeit mit der Mitnutzung | Erklärt, ob die Anwendung die Mitnutzung eines Clusters durch andere Anwendungen verträgt oder einen eigenen Cluster verlangt | Erklärung im Aufnahmeantrag |
| KUB-138 | Abbilder und ihre Herkunft | Benennt die eingesetzten Abbilder, ihre Herkunft, ihre Abhängigkeiten und den Weg, auf dem sie erzeugt werden | Abbildverzeichnis je Anwendungsfassung |
| KUB-139 | Behandlung von Schwachstellen | Benennt, wie Schwachstellen in den eigenen Abbildern bewertet und behoben werden und in welcher Frist | Verfahrensbeschreibung des Workloads |
| KUB-140 | Kubernetes-Objekte | Stellt die Objekte der Anwendung in beschreibender Form bereit, so dass sie reproduzierbar sind | Ablage im Bereitstellungsweg des Workloads |
| KUB-141 | Ressourcenbedarf | Benennt Bedarf und Obergrenze je Last für Rechenzeit und Arbeitsspeicher sowie den erwarteten Skalierungsbereich | Angabe im Aufnahmeantrag |
| KUB-142 | Netzbedarf | Benennt die benötigten eingehenden und ausgehenden Verbindungen mit Ziel, Port und Protokoll | Netzbedarfsliste |
| KUB-143 | Netzwerkpolitik des eigenen Namensraums | Stellt die Politik für den eigenen Namensraum bereit und hält sie bei Änderungen nach | Politik im Bereitstellungsweg des Workloads |
| KUB-144 | Benötigte Rechte | Benennt die auf der Kubernetes-Schnittstelle und auf Azure-Ressourcen benötigten Rechte je Identität | Rechteantrag |
| KUB-145 | Geheimnisse zur Laufzeit | Benennt die benötigten Geheimnisse und bezieht sie zur Laufzeit aus dem zentralen Geheimnisspeicher | Liste der Geheimnisbezüge |
| KUB-146 | Dauerhafte Daten | Benennt, welche Daten dauerhaft gehalten werden, in welcher Ablageart, in welchem Umfang und mit welchem Wiederanlaufpunkt | Angabe im Aufnahmeantrag |
| KUB-147 | Verfügbarkeitsanspruch | Benennt den Verfügbarkeitsanspruch der Anwendung und legt Replikatzahl, Verdrängungsbudget und Zonenverteilung darauf aus | Angabe im Aufnahmeantrag |
| KUB-148 | Verträglichkeit mit einer Verdrängung | Erklärt, ob die Anwendung eine geordnete Verdrängung ihrer Lasten während einer Wartung verträgt | Erklärung im Aufnahmeantrag |
| KUB-149 | Anwendungsseitige Beobachtung | Stellt die fachlichen Ausgaben und Kennzahlen der Anwendung bereit und benennt die fachlichen Signale samt Empfänger | Beobachtungsbeschreibung des Workloads |
| KUB-150 | Fachliche Abnahme | Nimmt die Anwendung nach einer Wiederherstellung oder einem Fassungswechsel in Betrieb und gibt die Arbeitsfähigkeit zurück | Abnahmeprotokoll |
| KUB-151 | Stilllegung | Veranlasst die Löschung der Daten, das Ende der Zugänge, die Prüfung der Aufbewahrung und den Austrag der Anwendung aus dem Bestandsverzeichnis | Stilllegungsmeldung |

## 4. Herstellerleistung, Vertrag und Kosten

### 4.1 Herstellerleistung und Datenverarbeitung

| Bereich | Beschreibung |
| --- | --- |
| Dienstbestandteil | Azure Kubernetes Service erbringt die Steuerebene, die Knotenverwaltung, die Abbildpflege der Knoten, die automatische Skalierung und die Selbstheilung nach einem Knotenverlust |
| Betriebsteilung | Der Hersteller betreibt die Steuerebene und den Zustandsspeicher des Clusters ohne Zugriff der Bank. Die Bank betreibt die Knoten, die Konfiguration und alles innerhalb des Clusters |
| Abbildquelle der Knoten | Die Abbilder der Knoten stammen aus einer vom Hersteller gepflegten Quelle in dessen eigener Umgebung. Die Bank erzeugt und prüft sie nicht und kann eine Fassung nicht zurückhalten |
| Verwandte Dienstbestandteile | Azure Container Registry für die Abbildquelle, Azure Monitor für die Aufnahme der Protokolle und Kennzahlen, Microsoft Defender for Containers für die Sicherheitsüberwachung, Azure Policy für die Durchsetzung auf der Datenebene und Azure Backup für die Sicherung des Clusterzustands und der dauerhaften Datenträger |
| Herstellerseitige Nachweise | Der Hersteller stellt Nachweise zu den einschlägigen Normen und zum Kriterienkatalog des Bundesamts bereit. Maßgeblich ist der jeweilige Geltungsbereich eines Nachweises, der den Dienst einschließen muss |
| Datenstandort | Der Cluster, seine Knoten und seine dauerhaften Datenträger liegen in der gewählten Region. Die Protokolle liegen in der Region ihrer Ablage. Ein über einen Datenträgertreiber eingebundener Dienst kann einen abweichenden Standort haben |
| Verarbeitete Daten | Konfiguration des Clusters, Abbilder und ihre Inhalte, die Kubernetes-Objekte einschließlich der dort hinterlegten Werte, die dauerhaften Daten der Anwendungen, die Zugriffsprotokolle der Schnittstelle einschließlich Benutzerkennungen und die Ausgaben der Container |
| Sicherheitsgrenze | Die Lasten eines Clusters teilen Knoten und Betriebssystemkern. Ein Namensraum ist eine Verwaltungsgrenze und keine erzwungene Trennung. Ein höherer Isolationsbedarf verlangt getrennte Cluster |
| Zugriff des Herstellers | Der Hersteller hat Zugriff auf die Steuerebene und auf die Knoten, soweit das für den Dienstbetrieb nötig ist. Ein Zugriff auf die fachlichen Daten einer Anwendung ist nicht Teil des Dienstes |

### 4.2 Kosten und Abrechnung

| Kostentreiber | Bedeutung |
| --- | --- |
| Knotenpools | Der größte Anteil. Er entsteht aus Zahl, Größe und Laufzeit der Knoten und wächst mit der Untergrenze der automatischen Skalierung, nicht mit der tatsächlichen Last |
| Dienstklasse des Clusters | Die Dienstklasse mit Verfügbarkeitszusage für die Steuerebene wird je Cluster und Stunde berechnet. Bei vielen kleinen Clustern fällt dieser Anteil ins Gewicht |
| Knotendatenträger | Betriebssystemdatenträger je Knoten, abhängig von Klasse und Größe |
| Dauerhafte Datenträger | Je angeforderter Datenträger nach Klasse und Größe. Ein nicht mehr gebundener Datenträger kostet unverändert weiter, und das ist der Kostenanteil, der am häufigsten unbemerkt bleibt |
| Netz | Private Anbindung, Lastverteilung, der erzwungene ausgehende Pfad und der ausgehende Datenverkehr. Ein Abbildbezug aus einer entfernten Quelle fällt hier mit ins Gewicht |
| Abbildquelle | Verwahrung der Abbilder, Abrufe und Replikation. Der Anteil steigt mit der Zahl der Knoten, weil jeder Knoten seine Abbilder selbst bezieht |
| Beobachtbarkeit | Die Aufnahme der Protokolle und Kennzahlen fällt in Familie 13 Monitoring & Observability, Abschnitt 1.6 Aufbewahrung und Tabellenpläne an. Die Zugriffsprotokolle der Kubernetes-Schnittstelle nach KUB-105 sind dabei die volumenstärkste Quelle dieses Dienstes |
| Sicherheitsüberwachung | Die Überwachung der Container wird je Knoten und Monat berechnet |
| Datensicherung | Sicherungsobjekte für den Clusterzustand und die dauerhaften Datenträger samt Ablage der Sicherungspunkte |
| Kapazitätsreserve | Die Reserve für die Verdrängung nach KUB-57 und die Ausweichkapazität nach KUB-54 sind Knoten, die im Regelbetrieb nicht gebraucht werden und dennoch laufen |

Die Kostenlage dieses Dienstes hat eine Besonderheit. Die Untergrenze eines Knotenpools bestimmt die Kosten, nicht die Last. Ein Cluster mit vier Pools und einer Untergrenze von je einem Knoten trägt vier Knoten, auch wenn keine Anwendung läuft. Die Kosten eines Clusters beginnen deshalb nicht bei der ersten Anwendung, sondern bei seiner Bereitstellung. Das ist der wesentliche Grund für KUB-02 und KUB-113: ein Cluster je Anwendung ist teuer, und ohne Zurechnung je Namensraum ist ein gemeinsamer Cluster nicht abrechenbar.

## 5. Offene Entscheidungen und Abgleich mit dem Bestand

### 5.1 Offene Entscheidungen

| Entscheidung | Verbleibende Festlegung | Zuständig |
| --- | --- | --- |
| Betriebsverantwortung je Cluster | Die Cluster des Bestands sind heute verschiedenen Bereichen zugeordnet. Festzulegen ist, welche Stelle je Cluster die Betriebsführung trägt und wo die Grenze zum Workload-Team verläuft | IT-CT |
| Einheitliches Netz- und Abbildmodell nach KUB-09, KUB-19 und KUB-49 | Festzulegen ist, welches Netzmodell und welche Knotenabbildreihe gelten und auf welchem Weg und in welcher Frist bestehende Cluster darauf gebracht werden. Ein Wechsel des Netzmodells bedeutet einen Neuaufbau des Clusters | IT-CT |
| Dienstklasse nicht produktiver Cluster nach KUB-08 | Festzulegen ist, ob eine nicht produktive Umgebung die Dienstklasse mit Verfügbarkeitszusage trägt oder ohne sie betrieben wird | IT-CT |
| Nachhalten des Fassungsabstands nach KUB-59 | Festzulegen ist, wie der Abstand zur jüngsten Fassung nachgehalten wird und wer entscheidet, wann ein Wechsel auf eine neue Nebenfassung ausgelöst wird | IT-CT |
| Vertrauenswürdiger Start der Knoten nach KUB-53 | Festzulegen ist, ob der Dienst diesen Start für seine Knoten anbietet, ob er für den Bestand nachträglich erreichbar ist und ob er verlangt wird | IT-CT |
| Kapazitätsreserve für die Verdrängung nach KUB-57 | Festzulegen ist, wie die Reserve bemessen wird, nämlich als Zahl von Knoten oder als Anteil der Poolgröße | IT-CT |
| Transportverschlüsselung im Cluster nach KUB-30 | Festzulegen ist, ob die Verschlüsselung zwischen den Lasten durch die Anwendung erbracht wird oder durch eine Clusterfunktion, und für welche Schutzbedarfsklasse sie verlangt ist | IT-CT |
| Zulassungskontrolle gegen unsichere Abbilder nach KUB-73 und KUB-74 | Festzulegen ist der Schwellwert der Abweisung, der Umgang mit einem bereits laufenden Abbild, das den Schwellwert verletzt, und der Ausnahmeweg | IT-CT |
| Herkunftsnachweis eines Abbilds nach KUB-78 | Festzulegen ist, ob der Nachweis der Herkunft im Cluster geprüft wird und mit welchem Mittel. Die Entscheidung ist gemeinsam mit Familie 08 Artifact & Container Registry Services, Abschnitt 1 Sollkatalog – Zielkonfiguration zu treffen | IT-CT |
| Verhindernde Leitplanken nach KUB-81 | Festzulegen ist, welche der zugewiesenen Leitplanken verhindernd und welche allein meldend wirken. Eine verhindernd wirkende Leitplanke kann eine bestehende Bereitstellung am Lauf hindern, weshalb die Reihenfolge der Umstellung mitzuentscheiden ist | IT-CT |
| Schlüsselhoheit der dauerhaften Datenträger nach KUB-88 | Festzulegen ist, für welche Schutzbedarfsklasse ein von der Bank verwalteter Schlüssel verlangt ist. Die Entscheidung ist gemeinsam mit Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.5 Kryptographie und Schlüsselverwaltung zu treffen | IT-CT |
| Lebenszyklus eines dauerhaften Datenträgers nach KUB-91 und KUB-92 | Festzulegen ist je Ablageart, ob ein Datenträger mit der Löschung seiner Anforderung gelöscht oder erhalten wird, und wie bei der Löschung eines Namensraums mit seinen Datenträgern umzugehen ist | IT-CT |
| Frist für einen nicht gebundenen Datenträger nach KUB-94 | Festzulegen ist die Frist bis zur Löschung und die Stelle, die vor der Löschung die Zuordnung prüft | IT-CT |
| Sicherung des Clusterzustands nach KUB-96 bis KUB-99 | Festzulegen sind das Sicherungsprodukt, der Umfang je Cluster, die Frequenz, die Aufbewahrung und der Wiederanlaufpunkt. Die Entscheidung ist gemeinsam mit Familie 14 Backup & Recovery Services, Abschnitt 1.5 Umfang der Sicherung zu treffen | IT-CT |
| Wiederherstellungsproben nach KUB-103 | Festzulegen sind Umfang, Rhythmus und Nachweisform. Zu proben sind die Wiederherstellung eines Namensraums, die eines dauerhaften Datenträgers und der Neuaufbau eines Clusters | IT-CT |
| Planungswerte der Wiederanlaufkette nach Abschnitt 2.3 | Festzulegen sind die Werte für alle elf Glieder. Sie sind erst nach der ersten Probe nach KUB-103 belegbar | IT-CT |
| Kennzahlenablage nach KUB-112 | Festzulegen ist, ob die verwaltete Kennzahlenablage genutzt wird. Die Entscheidung hat eine Kostenfolge und ist gemeinsam mit Familie 13 Monitoring & Observability, Abschnitt 1.9 Kubernetes-Observability zu treffen | IT-CT |
| Signalregeln und Empfängerklassen nach KUB-117 und KUB-118 | Festzulegen sind die Regeln je Signal, ihre Schwellwerte und die Empfänger je Klasse. Fünf der sechzehn Signale setzen eine Quelle voraus, die am Stichtag nicht aufgenommen wird | IT-CT |
| Interne Verfügbarkeitszusage | Festzulegen ist, ob für diesen Dienst eine interne Zusage besteht, worauf sie sich bezieht und welche Betriebszeiten und Bereitschaftszeiten gelten | IT-CT |
| Weg zu einem eigenen Cluster | Festzulegen ist, unter welchen Voraussetzungen eine Anwendung einen eigenen Cluster erhält und wer die Kosten dafür trägt | IT-CT |
| Zonenverteilung des Bestands nach KUB-120 und KUB-121 | Festzulegen ist, ob die bestehenden Knotenpools auf eine Zonenverteilung gebracht werden. Eine nachträgliche Verteilung bedeutet einen Neuaufbau des Pools | IT-CT |
| Kostenzurechnung je Namensraum nach KUB-113 | Festzulegen ist, über welches Mittel die Zurechnung erfolgt und ob die dafür nötige Auswertung eingeschaltet wird | IT-CT |
| Umgang mit clusterintern betriebenen zustandsbehafteten Diensten nach KUB-95 | Festzulegen ist, ob ein solcher Betrieb zugelassen wird und welche zusätzlichen Vorgaben dann für seine Ablage und seine Sicherung gelten | IT-CT |
| Umgang mit einem clusterintern betriebenen Beobachtungsstapel nach KUB-116 | Festzulegen sind die Aufbewahrungsfrist seiner Daten und der Weg, auf dem seine sicherheitsrelevanten Inhalte in die Detektionsumgebung gelangen. Die Entscheidung ist gemeinsam mit Familie 16 Security Services, Abschnitt 1 Sollkatalog – Zielkonfiguration zu treffen | IT-CT |
| Zugang zu den Knoten nach KUB-17 | Festzulegen ist der Weg für eine Störungsbearbeitung am Knoten, einschließlich Begründung, Befristung und Protokollierung | IT-CT |
| Rhythmus der Bestandsprüfung nach KUB-134 | Festzulegen ist der Rhythmus und die Stelle, die den Bericht erhält | IT-CT |
| Verfahren zur Einforderung der Angaben nach Abschnitt 3.3 | Festzulegen ist, an welcher Stelle des Aufnahmeverfahrens die siebzehn Angaben erhoben werden und wer die Aufnahme ohne sie verweigert | IT-CT |

### 5.2 Abgleich mit dem Bestand

Erhebungsgrundlage: Abfrage über den Ressourcengraphen und ergänzende lesende Abrufe je Cluster am 07.12.2026, gegen den Dienst geprüft. Erfasst sind 11 verwaltete Cluster mit 44 Knotenpools in zwei Regionen. Die Angaben zu den Datenträgern, die aus einem Cluster heraus entstanden sind, stammen aus der Erhebung der Rechenressourcen vom gleichen Stichtag. Der Stand der Repositorien ist der 11.11.2026.

Die Cluster bilden drei Gruppen, die im Folgenden benannt werden. Die Gruppe itct umfasst vier Cluster im Regelstandort. Die Gruppe engineering umfasst einen Cluster in der zweiten Region. Die Gruppe devops und pksp umfasst sechs Cluster, drei im Regelstandort und drei in der zweiten Region.

Cluster, Bereitstellung und Umgebungstrennung

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| KUB-01 Angebotsform | erfüllt. Alle 11 Cluster sind verwaltete Cluster. Ein selbst aufgebauter Cluster auf eigenständigen Maschinen besteht im Bestand nicht | Keine Maßnahme |
| KUB-02 Zuschnitt eines Clusters | nicht belegt, zu prüfen. Die Namen der Cluster weisen auf vier Verantwortungsbereiche hin, nämlich itct, engineering, devops und pksp. Welche Anwendungen je Cluster laufen, ist auf der Verwaltungsebene nicht erkennbar | Zuordnung der Namensräume je Cluster erheben, siehe Erhebungsgrenze zur Datenebene |
| KUB-03 Trennung der Umgebungsstufen | erfüllt. Die Namen der Cluster unterscheiden durchgehend die Umgebungsstufen, und es besteht kein Cluster, der zwei Stufen gemeinsam trägt. Die Gruppe itct trägt vier Stufen, die Gruppen devops und pksp je drei | Keine Maßnahme an der Trennung. Die Belegung je Namensraum bleibt nach KUB-02 offen |
| KUB-04 Regionszuordnung | teilweise erfüllt. 7 der 11 Cluster liegen im Regelstandort, 4 in der zweiten Region. Die vier bestehen dort fort, ein neuer Cluster ist dort am Stichtag nicht entstanden | Keine Maßnahme am Bestand. Bei einer Neuanlage den Regelstandort durchsetzen |
| KUB-05 Bereitstellungsweg | teilweise erfüllt. Für die Cluster der Gruppe itct besteht eine Aufrufstelle im Bereitstellungsweg der Plattform. Für die Gruppen engineering, devops und pksp ist eine Aufrufstelle im dokumentierten Bestand der Repositorien nicht geführt | Herkunft der sieben übrigen Cluster klären und in den Bereitstellungsweg aufnehmen |
| KUB-06 Änderungen an der Datenebene | nicht belegt, zu prüfen. Eine Änderung an der Datenebene erscheint auf der Verwaltungsebene nicht. Ohne die Zugriffsprotokolle nach KUB-105 ist nicht feststellbar, ob eine Änderung aus einem Lauf oder von Hand stammt | Mit KUB-105 lösen. Dies ist der erste von acht Prüfpunkten, die daran hängen |
| KUB-07 Kennzeichnung | nicht belegt, zu prüfen. Die Abfrage zieht das Feld der Kennzeichen, die Auswertung je Pflichtkennzeichen ist in dieser Erhebung nicht erfolgt | Kennzeichen je Cluster gegen die Pflichtliste der Plattform auswerten |
| KUB-08 Dienstklasse des Clusters | nicht belegt, zu prüfen. Die Abfrage zieht das Feld der Dienstklasse, die Auswertung ist in dieser Erhebung nicht erfolgt. Der Sollwert ist für nicht produktive Umgebungen zudem inhaltlich offen | Dienstklasse je Cluster auswerten und die Entscheidung nach 5.1 treffen |
| KUB-09 Einheitlichkeit der Clustergeneration | nicht erfüllt. Der Bestand trägt zwei Netzmodelle und drei Knotenbetriebssysteme. Die vier Cluster der Gruppe itct nutzen das Modell mit eigenem Pod-Adressraum und der Netzwerkrichtlinie des Herstellers, die sieben übrigen ein älteres Modell mit einer Netzwerkrichtlinie eines Dritten. Beim Knotenbetriebssystem stehen drei Stände nebeneinander | Entscheidung nach 5.1 treffen. Ein Wechsel des Netzmodells bedeutet einen Neuaufbau des Clusters |

Steuerebene und administrative Erreichbarkeit

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| KUB-10 Erreichbarkeit des Verwaltungsendpunkts | erfüllt. Bei allen 11 Clustern ist der private Betrieb der Kubernetes-Schnittstelle eingeschaltet. Kein Cluster trägt einen öffentlich erreichbaren Verwaltungsendpunkt. Der Befund ist für einen Cluster gegen den Dienst bestätigt | Keine Maßnahme |
| KUB-11 Öffentlicher Name des privaten Endpunkts | erfüllt. Bei allen 11 Clustern ist der zusätzliche öffentlich auflösbare Name abgeschaltet | Keine Maßnahme |
| KUB-12 Eigene private Namenszone | erfüllt. Jeder der 11 Cluster ist an eine eigene private Namenszone gebunden. Die Zonen liegen in der Subscription der Konnektivität und damit in der zentralen Verwaltung, getrennt nach den beiden Regionen | Keine Maßnahme |
| KUB-13 Zugelassene Herkunftsbereiche | erfüllt als Feststellung. Das Feld der zugelassenen Herkunftsbereiche ist bei allen 11 Clustern leer. Bei einem privat betriebenen Cluster ist es nicht einschlägig, weil die Netzbegrenzung an seine Stelle tritt | Keine Maßnahme. Bei einem abweichend öffentlich betriebenen Cluster wird der Prüfpunkt einschlägig |
| KUB-14 Betrieb der Steuerebene | erfüllt. Die Leistung erbringt der Hersteller ohne Zutun des Betriebs | Keine Maßnahme |
| KUB-15 Verschlüsselung des Clusterspeichers | erfüllt. Die Leistung erbringt der Hersteller | Keine Maßnahme |
| KUB-16 Administrativer Zugangsweg | nicht belegt, zu prüfen. Der Weg, über den ein Verwalter die Kubernetes-Schnittstelle erreicht, ist auf der Verwaltungsebene nicht erkennbar. Die tatsächliche Erreichbarkeit und Namensauflösung aus dem jeweiligen Spoke-Netz ist ebenfalls nicht erhoben | Zugangsweg je Cluster benennen und die Namensauflösung gemeinsam mit Familie 05 Networking & Connectivity, Abschnitt 1.7 Namensauflösung prüfen |
| KUB-17 Zugang zu den Knoten | nicht belegt, zu prüfen. Ob ein unmittelbarer Zugang zum Knotenbetriebssystem besteht, ist auf der Verwaltungsebene nicht erkennbar. Der Sollwert ist zudem inhaltlich offen | Entscheidung nach 5.1 treffen |

Netzmodell, Netzwerkrichtlinie und Verkehrslenkung

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| KUB-18 Netzmodell der Pods | teilweise erfüllt. Die vier Cluster der Gruppe itct nutzen das Modell mit eigenem Pod-Adressraum. Die sieben übrigen nutzen ein älteres Modell, das die Pod-Adressen ebenfalls außerhalb des Netzes führt, aber vom Hersteller nicht mehr für neue Cluster angeboten wird | Mit der Entscheidung zu KUB-09 regeln |
| KUB-19 Einheitliches Netzmodell | nicht erfüllt. Zwei Netzmodelle stehen nebeneinander, 4 Cluster gegen 7 | Mit der Entscheidung zu KUB-09 regeln |
| KUB-20 Adressraum der Pods | teilweise erfüllt. Alle 11 Cluster tragen einen Pod-Adressraum außerhalb des Netzes. Die vier Cluster der Gruppe itct nutzen denselben Adressraum, ebenso die sieben übrigen untereinander. Ob sich daraus eine Überschneidung zwischen zwei mit demselben Netz verbundenen Clustern ergibt, ist aus dem Datensatz allein nicht zu beurteilen | Überschneidungsfreiheit gemeinsam mit Familie 05 Networking & Connectivity, Abschnitt 1.2 Topologie, Zonenschnitt und Adressplanung prüfen |
| KUB-21 Adressraum der Dienste | erfüllt. Alle 11 Cluster tragen einen eigenen Dienstadressraum, getrennt vom Pod-Adressraum und vom Netz | Keine Maßnahme |
| KUB-22 Ausgehender Pfad | erfüllt. Bei allen 11 Clustern läuft der ausgehende Verkehr über den erzwungenen Pfad und nicht über eine dem Cluster zugeordnete Adresse | Keine Maßnahme |
| KUB-23 Ausgehende Ziele | nicht belegt, zu prüfen. Welche Ziele für einen Cluster zugelassen sind, liegt in der zentralen Filterung und nicht am Cluster | Zugelassene Ziele je Cluster gemeinsam mit Familie 05 Networking & Connectivity, Abschnitt 1.5 Zentrale Verkehrsfilterung erheben |
| KUB-24 Lastverteiler des Clusters | erfüllt. Alle 11 Cluster nutzen die Lastverteilerklasse, die Zonen und benannte Adressen trägt | Keine Maßnahme |
| KUB-25 Netzwerkpolitik zwischen den Lasten | teilweise erfüllt. Alle 11 Cluster tragen eine Netzwerkrichtlinie, die vier der Gruppe itct die des Herstellers, die sieben übrigen die eines Dritten. Ob der Grundzustand verweigert und welche Verbindungen zugelassen sind, liegt auf der Datenebene und ist nicht erhoben | Grundzustand und Politiken je Cluster erheben, siehe Erhebungsgrenze zur Datenebene |
| KUB-26 Notwendige Systemkommunikation | nicht belegt, zu prüfen. Liegt auf der Datenebene | Mit KUB-25 erheben |
| KUB-27 Netzwerkpolitik je Namensraum | nicht belegt, zu prüfen. Liegt auf der Datenebene. Dies ist der Prüfpunkt mit der größten Wirkung unter den nicht erhebbaren, weil ein Namensraum ohne Politik innerhalb des Clusters offen ist | Mit KUB-25 erheben und mit der Entscheidung zu KUB-81 verhindernd durchsetzen |
| KUB-28 Eingehende Erreichbarkeit einer Anwendung | nicht belegt, zu prüfen. Welche Dienste ein Cluster nach außen anbietet, liegt auf der Datenebene | Veröffentlichte Dienste je Cluster erheben |
| KUB-29 Veröffentlichung nach außen | nicht belegt, zu prüfen. Gleiche Begründung wie bei KUB-28. Auf der Verwaltungsebene ist allein belegt, dass kein Cluster eine eigene öffentliche Adresse für den ausgehenden Weg trägt | Mit KUB-28 erheben |
| KUB-30 Transportverschlüsselung im Cluster | nicht belegt, zu prüfen. Der Sollwert ist inhaltlich offen, und der Zustand liegt auf der Datenebene | Entscheidung nach 5.1 treffen |

Identitäten, Zugang zur Kubernetes-API und Geheimnisse

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| KUB-31 Identität des Clusters | erfüllt. Alle 11 Cluster nutzen eine ihnen zugeordnete, von der Plattform verwaltete Identität. Keiner nutzt eine systemseitig erzeugte Identität und keiner ein hinterlegtes Geheimnis | Keine Maßnahme |
| KUB-32 Ablage der Clusteridentität | erfüllt. Die Identität jedes Clusters liegt in der Ressourcengruppe des jeweiligen Clusters. Keine Identität ist von zwei Clustern geteilt | Keine Maßnahme |
| KUB-33 Anbindung an das Verzeichnis | erfüllt. Bei allen 11 Clustern ist die Verzeichnisanbindung eingeschaltet | Keine Maßnahme |
| KUB-34 Verwaltete Verzeichnisanbindung | erfüllt. Bei allen 11 Clustern ist die Anbindung vom Dienst verwaltet und nicht über eine eigene Anwendungsregistrierung geführt | Keine Maßnahme |
| KUB-35 Autorisierung über Azure | erfüllt. Bei allen 11 Clustern entscheidet die Rollenvergabe von Azure über die Berechtigung auf der Kubernetes-Schnittstelle. Der Befund ist für einen Cluster gegen den Dienst bestätigt | Keine Maßnahme an der Einstellung. Welche Rollen tatsächlich zugewiesen sind, bleibt nach der Erhebungsgrenze zur Rollenvergabe offen |
| KUB-36 Hinterlegte Verwaltungsgruppen | teilweise erfüllt. Die sieben Cluster der Gruppen engineering, devops und pksp tragen je genau eine hinterlegte Verzeichnisgruppe, bei jedem Cluster eine andere. Die vier Cluster der Gruppe itct tragen keine. Sie sind damit allein über die Rollenvergabe von Azure erreichbar | Für die vier Cluster der Gruppe itct eine Verwaltungsgruppe hinterlegen oder die Abweichung begründen. Ob die sieben hinterlegten Gruppen bestehen und wer ihnen angehört, ist nach der Erhebungsgrenze zum Verzeichnis offen |
| KUB-37 Lokale Clusterkonten | erfüllt. Bei allen 11 Clustern sind die lokalen Clusterkonten abgeschaltet. Der Befund ist für einen Cluster gegen den Dienst bestätigt. Dies ist der wichtigste erfüllte Prüfpunkt dieser Familie, weil er den einzigen Zugangsweg ohne Verzeichnisprüfung verschließt | Keine Maßnahme |
| KUB-38 Rollen auf der Schnittstelle | nicht belegt, zu prüfen. Die Rollenzuweisungen auf den Clustern sind nicht Gegenstand dieser Erhebung und gehören zur Identitätsfamilie | Rollenzuweisungen je Cluster gemeinsam mit Familie 15 Identity & Access Services, Abschnitt 1.5 Rollenmodell, Fachrollen und Vergabeebenen erheben |
| KUB-39 Keine dauerhaften Vollrechte | nicht belegt, zu prüfen. Gleiche Begründung wie bei KUB-38 | Mit KUB-38 erheben |
| KUB-40 Vergabeebene | nicht belegt, zu prüfen. Gleiche Begründung wie bei KUB-38 | Mit KUB-38 erheben |
| KUB-41 Namensräume | nicht belegt, zu prüfen. Liegt auf der Datenebene | Namensräume je Cluster erheben |
| KUB-42 Dienstkonten einer Anwendung | nicht belegt, zu prüfen. Liegt auf der Datenebene. Die nativen Rollen und Bindungen innerhalb des Clusters sind über die Verwaltungsebene nicht erreichbar | Mit KUB-41 erheben |
| KUB-43 Zugriff einer Last auf Azure | teilweise erfüllt. Bei allen 11 Clustern ist die Voraussetzung für den Zugriff über eine föderierte Verzeichnisidentität eingeschaltet. Ob eine Last sie nutzt oder stattdessen ein hinterlegtes Geheimnis verwendet, liegt auf der Datenebene | Nutzung je Namensraum erheben. Die Voraussetzung ist geschaffen, der Nachweis der Nutzung fehlt |
| KUB-44 Herausgeber der Föderation | erfüllt. Bei allen 11 Clustern ist der eigene Herausgeber eingeschaltet, jeweils mit einer clusterspezifischen Adresse | Keine Maßnahme |
| KUB-45 Geheimnisse einer Anwendung | nicht belegt, zu prüfen. Liegt auf der Datenebene | Mit KUB-43 erheben, gemeinsam mit Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.7 Lebenszyklus von Geheimnissen |

Knotenpools, Knotenabbild und Härtung der Knoten

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| KUB-46 Trennung von System und Anwendung | erfüllt. Jeder der 11 Cluster trägt vier Knotenpools. Die Namen der Pools unterscheiden durchgehend einen Systempool von Anwendungspools | Keine Maßnahme an der Aufteilung |
| KUB-47 Durchsetzung der Trennung | nicht belegt, zu prüfen. Knotenmerkmale und Abweisungsregeln sind in dieser Erhebung nicht ausgewertet | Merkmale und Abweisungsregeln je Pool erheben |
| KUB-48 Betriebssystem der Knoten | erfüllt. Alle 44 Knotenpools laufen unter Linux und beziehen ihr Abbild aus der vom Hersteller für diesen Dienst gepflegten Quelle | Keine Maßnahme |
| KUB-49 Einheitliches Knotenabbild | nicht erfüllt. Drei Abbildstände stehen nebeneinander, nämlich die Herstellerdistribution bei den vier Clustern der Gruppe itct, eine neuere Fassung einer anderen Distribution bei dem Cluster der Gruppe engineering und eine ältere Fassung derselben Distribution bei den sechs Clustern der Gruppe devops und pksp. Alle drei Stände tragen dieselbe Abbildfassung vom November 2026 | Mit der Entscheidung zu KUB-09 regeln |
| KUB-50 Herkunft des Knotenabbilds | erfüllt. Alle 44 Knotenpools beziehen ihr Abbild aus der Abbildquelle des Herstellers in dessen eigener Umgebung. Ein eigenes Knotenabbild der Bank besteht nicht | Keine Maßnahme. Die Kehrseite ist, dass die Bank eine Abbildfassung nicht zurückhalten kann |
| KUB-51 Maschinengrößen | teilweise erfüllt. Über die 44 Pools verteilen sich sechs Maschinengrößen. Die stärkste Gruppe trägt 15 Pools, die kleinste 3. Eine Liste der für diesen Dienst zugelassenen Größen ist nicht belegt. Eine der genutzten Größen gehört einer älteren Maschinengeneration an | Liste der zugelassenen Größen festlegen und die ältere Generation prüfen |
| KUB-52 Verschlüsselung auf dem Knoten | erfüllt. Alle 44 Knotenpools tragen die Verschlüsselung auf dem Wirtssystem. Dies ist der einzige Prüfpunkt der Härtung, der über alle 44 Pools ohne Ausnahme erfüllt ist | Keine Maßnahme |
| KUB-53 Vertrauenswürdiger Start der Knoten | nicht erfüllt. Keiner der 44 Knotenpools trägt die Prüfung der Startkette. Der Sollwert ist zudem inhaltlich offen | Entscheidung nach 5.1 treffen. Zu klären ist zuerst, ob der Dienst diese Eigenschaft für seine Knoten überhaupt anbietet |
| KUB-54 Automatische Skalierung | teilweise erfüllt. Bei allen 44 Knotenpools ist die automatische Skalierung eingeschaltet, mit Grenzen zwischen 1 und 6 Knoten. Ein Pool mit der Untergrenze 1 lässt seine Lasten beim Verlust des einzigen Knotens ohne Ausweichkapazität | Untergrenze je produktivem Pool auf mindestens zwei Knoten anheben oder die Abweichung begründen |
| KUB-55 Obergrenze der Knotenzahl | nicht belegt, zu prüfen. Die Obergrenzen liegen zwischen 1 und 6 Knoten. Ob sie auf die erwartete Last bemessen sind, ist ohne Lastangabe je Cluster nicht zu beurteilen | Lastangabe je Cluster nach KUB-141 erheben und die Obergrenzen dagegen prüfen |
| KUB-56 Keine öffentliche Adresse am Knoten | nicht belegt, zu prüfen. Die Adressen der Knoten sind in dieser Erhebung nicht ausgewertet. Der erzwungene ausgehende Pfad nach KUB-22 spricht gegen eine öffentliche Adresse, belegt sie aber nicht | Adressen der Knotenschnittstellen auswerten |
| KUB-57 Kapazitätsreserve für die Verdrängung | nicht erfüllt. Bei einer Untergrenze von einem Knoten besteht keine Reserve für die Verdrängung. Der Sollwert ist zudem inhaltlich offen | Entscheidung nach 5.1 treffen, gemeinsam mit KUB-54 |

Aktualisierung der Steuerebene und der Knoten

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| KUB-58 Unterstützte Fassung | erfüllt. Alle 11 Cluster liegen auf einer Nebenfassung, die der Hersteller am Stichtag im regulären Supportplan führt. Keiner liegt auf einer Fassung, die nur noch über den verlängerten Supportplan getragen wird. Alle 11 tragen am Cluster den regulären Supportplan | Keine Maßnahme. Die Lage ist bei KUB-59 jedoch knapp |
| KUB-59 Abstand zur jüngsten Fassung | nicht erfüllt. Kein Cluster liegt auf der jüngsten angebotenen Fassung. Die vier Cluster der Gruppe itct liegen eine Fassung zurück, der Cluster der Gruppe engineering zwei und die sechs Cluster der Gruppe devops und pksp drei. Diese sechs liegen damit auf der ältesten noch regulär unterstützten Nebenfassung und haben keinen Vorlauf mehr | Die sechs Cluster der Gruppe devops und pksp vorrangig anheben. Entscheidung zum Nachhalten des Abstands nach 5.1 treffen |
| KUB-60 Einheitlicher Fassungsstand | teilweise erfüllt. Innerhalb jeder der drei Gruppen tragen alle Cluster denselben Stand, und keine nicht produktive Umgebung liegt hinter ihrer produktiven. Über die Gruppen hinweg stehen drei Stände nebeneinander | Mit der Entscheidung zu KUB-59 regeln |
| KUB-61 Aktualisierung der Steuerebene | erfüllt. Bei allen 11 Clustern läuft die Aktualisierung innerhalb der Nebenfassung automatisch über den eingerichteten Kanal. Kein Cluster steht auf automatischem Wechsel der Nebenfassung | Keine Maßnahme |
| KUB-62 Aktualisierung des Knotenabbilds | erfüllt. Bei allen 11 Clustern läuft die Aktualisierung des Knotenabbilds automatisch auf den jeweils aktuellen Stand der Abbildreihe. Alle 44 Pools tragen denselben Abbildstand vom November 2026, was die Wirksamkeit belegt | Keine Maßnahme |
| KUB-63 Wartungsfenster der Steuerebene | erfüllt. Jeder der 11 Cluster trägt eine eingerichtete Wartungskonfiguration für die Steuerebene mit wöchentlichem Rhythmus und einer Dauer von vier Stunden | Keine Maßnahme |
| KUB-64 Wartungsfenster der Knoten | erfüllt. Jeder der 11 Cluster trägt eine zweite, davon getrennte Wartungskonfiguration für die Knotenabbilder, ebenfalls wöchentlich und mit vier Stunden Dauer | Keine Maßnahme |
| KUB-65 Staffelung über die Umgebungen | erfüllt. Der Wochentag der Fenster ist über die Umgebungsstufen gestaffelt. Die Fenster der Entwicklungs- und Integrationsumgebungen liegen an einem anderen Wochentag als die der zugehörigen Produktionsumgebung derselben Gruppe | Keine Maßnahme |
| KUB-66 Verdrängung während der Wartung | nicht belegt, zu prüfen. Liegt auf der Datenebene und bei der Anwendung | Angaben nach KUB-148 je Anwendung einholen |
| KUB-67 Fehlgeschlagene Aktualisierung | nicht belegt, zu prüfen. Die Signalregeln sind nicht Gegenstand dieser Erhebung. Ob die eingerichteten Fenster tatsächlich genutzt wurden oder ob zuletzt außerhalb des Fensters aktualisiert wurde, ist ebenfalls nicht erhoben | Mit dem Bestand der Signalregeln nach KUB-117 erheben |
| KUB-68 Nachweis der Aktualisierung | teilweise erfüllt. Der Abbildstand je Pool ist am Cluster ablesbar und für alle 44 Pools gleich. Der Zeitpunkt der letzten erfolgreichen Aktualisierung der Steuerebene ist aus dem Datensatz nicht ablesbar | Nachweis des Aktualisierungszeitpunkts je Cluster erschließen |

Herkunft und Zulassung der Container-Abbilder

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| KUB-69 Zugelassene Abbildquelle | nicht belegt, zu prüfen. Aus welcher Quelle ein Cluster Abbilder bezieht, liegt in den Kubernetes-Objekten und damit auf der Datenebene | Abbildquellen je Namensraum erheben, gemeinsam mit Familie 08 Artifact & Container Registry Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| KUB-70 Netzweg zur Abbildquelle | nicht belegt, zu prüfen. Die Anbindung der Abbildquelle ist nicht Gegenstand dieser Erhebung | Mit KUB-69 erheben |
| KUB-71 Identität für den Bezug | nicht belegt, zu prüfen. Welche Identität ein Cluster für den Abbildbezug nutzt und welche Rechte sie an der Abbildquelle trägt, ist nicht erhoben | Mit KUB-69 erheben |
| KUB-72 Eindeutige Abbildangabe | nicht belegt, zu prüfen. Liegt auf der Datenebene | Mit KUB-69 erheben |
| KUB-73 Zulassungskontrolle gegen unsichere Abbilder | nicht erfüllt. Bei allen 11 Clustern ist die Zulassungskontrolle gegen unsichere Abbilder abgeschaltet. Kein Cluster weist ein Abbild wegen einer bekannten Schwachstelle ab | Entscheidung nach 5.1 treffen und die Kontrolle einschalten. Die Umstellung ist zu staffeln, weil sie bestehende Bereitstellungen treffen kann |
| KUB-74 Schwellwert der Abweisung | nicht belegt, zu prüfen. Der Sollwert ist inhaltlich offen, und die Kontrolle ist nach KUB-73 nicht eingeschaltet | Entscheidung nach 5.1 treffen |
| KUB-75 Grundzustand der Lastrechte | nicht belegt, zu prüfen. Liegt auf der Datenebene | Lastrechte je Namensraum erheben |
| KUB-76 Privilegierte Lasten | nicht belegt, zu prüfen. Liegt auf der Datenebene. Durchsetzbar allein über die Leitplanken nach Abschnitt 1.9, deren Wirksamkeit nach KUB-83 ebenfalls nicht belegt ist | Mit KUB-75 erheben und mit der Entscheidung zu KUB-81 verhindernd durchsetzen |
| KUB-77 Ressourcenangaben einer Last | nicht belegt, zu prüfen. Liegt auf der Datenebene | Mit KUB-75 erheben |
| KUB-78 Herkunftsnachweis eines Abbilds | nicht erfüllt. Eine Prüfung des Herkunftsnachweises ist an keinem der 11 Cluster eingerichtet. Der Sollwert ist zudem inhaltlich offen | Entscheidung nach 5.1 treffen |

Richtliniendurchsetzung im Cluster

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| KUB-79 Durchsetzungsbestandteil | erfüllt. Bei allen 11 Clustern ist der Bestandteil für die Durchsetzung zentraler Leitplanken auf der Datenebene eingeschaltet. Der Befund ist für einen Cluster gegen den Dienst bestätigt | Keine Maßnahme an der Aktivierung |
| KUB-80 Zugewiesene Leitplanken | nicht belegt, zu prüfen. Welche Leitplanken den Clustern zugewiesen sind, ist nicht Gegenstand dieser Erhebung. Ein aktiver Bestandteil ohne zugewiesene Leitplanken setzt nichts durch, und genau diese Unterscheidung ist offen | Zuweisungen je Cluster erheben. Dies ist der vordringlichste der nicht belegten Prüfpunkte dieses Abschnitts |
| KUB-81 Wirkungsweise | nicht belegt, zu prüfen. Gleiche Begründung wie bei KUB-80. Der Sollwert ist zudem inhaltlich offen | Entscheidung nach 5.1 treffen, nachdem KUB-80 erhoben ist |
| KUB-82 Mindestinhalt der Leitplanken | nicht belegt, zu prüfen. Gleiche Begründung wie bei KUB-80 | Mit KUB-80 erheben |
| KUB-83 Wirksamkeitsnachweis | nicht erfüllt. Eine Auswertung, welche Leitplanke an welchem Cluster wie oft gegriffen hat, liegt nicht vor. Erhebbar ist allein, dass der Bestandteil aktiv ist, und das ist die Verfügbarkeit und nicht die Wirksamkeit | Auswertung einrichten. Fünf Prüfpunkte sind allein über diesen Weg durchsetzbar und nachweisbar, nämlich KUB-69, KUB-72, KUB-75, KUB-76 und KUB-77 |
| KUB-84 Ausnahme von einer Leitplanke | nicht belegt, zu prüfen. Die Ausnahmen sind nicht Gegenstand dieser Erhebung | Mit KUB-80 erheben und nach 5.1 technisch befristen |
| KUB-85 Eigene Zulassungsregeln eines Workloads | nicht belegt, zu prüfen. Liegt auf der Datenebene | Mit KUB-80 erheben |

Dauerhafte Datenträger und clusterinterne Ablage

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| KUB-86 Zugelassene Ablagearten | teilweise erfüllt. Alle 11 Cluster tragen die Steuerebenenbestandteile für den blockorientierten Datenträger und für die Dateifreigabe, womit beide Ablagearten verfügbar sind. Eine Liste der zugelassenen Arten und Klassen ist nicht belegt | Liste der zugelassenen Ablagearten und Datenträgerklassen festlegen |
| KUB-87 Verschlüsselung der Ablage | erfüllt. Die 11 aus einem Cluster heraus entstandenen Datenträger des Bestands sind im Ruhezustand verschlüsselt | Keine Maßnahme |
| KUB-88 Schlüsselhoheit | nicht erfüllt. Bei allen 11 Clustern ist kein eigener Verschlüsselungssatz eingebunden. Die Verschlüsselung läuft über den herstellerverwalteten Schlüssel, keine Ablage nutzt einen von der Bank verwalteten Schlüssel. Der Befund ist für einen Cluster gegen den Dienst bestätigt. Der Sollwert ist zudem inhaltlich offen | Entscheidung nach 5.1 treffen, gemeinsam mit Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.5 Kryptographie und Schlüsselverwaltung |
| KUB-89 Netzzugriff auf die Ablage | erfüllt. Die 11 aus einem Cluster heraus entstandenen Datenträger verweigern jeden Netzzugriff | Keine Maßnahme |
| KUB-90 Redundanz der Ablage | nicht erfüllt. Die 11 aus einem Cluster heraus entstandenen Datenträger sind lokal redundant abgelegt. Keiner ist zonenredundant | Zonenredundanz für die Datenträger produktiver Lasten durchsetzen. Eine nachträgliche Umstellung verlangt einen Neuaufbau des Datenträgers |
| KUB-91 Lebenszyklus eines Datenträgers | nicht belegt, zu prüfen. Welche Regel je Ablageart gilt, liegt in den Ablageklassen auf der Datenebene. Der Sollwert ist zudem inhaltlich offen | Entscheidung nach 5.1 treffen und die Ablageklassen je Cluster erheben |
| KUB-92 Löschung mit dem Namensraum | nicht belegt, zu prüfen. Gleiche Begründung wie bei KUB-91. Der Befund zu KUB-93 legt nahe, dass die Datenträger beim Wegfall ihrer Anforderung erhalten bleiben | Mit KUB-91 regeln |
| KUB-93 Nicht mehr gebundene Datenträger | nicht erfüllt. Im Bestand liegen 11 Datenträger, die aus einem Cluster heraus entstanden sind und an keine Last gebunden sind. Sie liegen alle in einer Ressourcengruppe, die einem der Cluster der Gruppe itct zugeordnet ist, tragen Namen aus dem Anforderungsverfahren und sind zwischen 1 und 5 Gigabyte groß. Zehn bestehen seit zwei Wochen, einer seit dem Stichtag. Eine fortlaufende Auswertung besteht nicht. Es besteht kein gebundener Datenträger aus einem Cluster, so dass alle Datenträger dieses Typs im Bestand ungebunden sind | Fortlaufende Auswertung einrichten und die 11 Datenträger einzeln einer Anwendung zuordnen oder löschen |
| KUB-94 Frist für einen nicht gebundenen Datenträger | nicht erfüllt. Eine Frist besteht nicht, zehn der 11 Datenträger liegen seit zwei Wochen. Der Sollwert ist zudem inhaltlich offen | Entscheidung nach 5.1 treffen |
| KUB-95 Clusterintern betriebene zustandsbehaftete Dienste | nicht belegt, zu prüfen. Liegt auf der Datenebene. Die Größe der ungebundenen Datenträger zwischen 1 und 5 Gigabyte spricht gegen einen clusterintern betriebenen Fachdatenbestand, belegt aber nichts | Mit der Erhebung der Namensräume nach KUB-41 klären |

Sicherung und Wiederherstellung des Clusterzustands

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| KUB-96 Sicherungspflicht für den Clusterzustand | nicht belegt, zu prüfen. Die Sicherung ist nicht Gegenstand dieser Erhebung. Die Erhebung der Sicherung führt für diese Familie keinen Eintrag, und die Familie 14 Backup & Recovery Services führt in ihrem Abschnitt 5.2 Abgleich mit dem Bestand als offenen Befund, dass der Verweisadressat für den Clusterzustand fehlt und offen ist, wer ihn sichert | Bestand der Sicherungsobjekte für Cluster erheben. Dies ist der vordringlichste offene Punkt dieser Familie |
| KUB-97 Sicherungspflicht für dauerhafte Datenträger | nicht belegt, zu prüfen. Gleiche Begründung wie bei KUB-96. Für die 11 ungebundenen Datenträger ist aus der Erhebung der Rechenressourcen belegt, dass keiner von ihnen gesichert ist, weil eine Sicherung einen Datenträger allein über seine Maschine erfasst | Mit KUB-96 erheben |
| KUB-98 Umfang einer Sicherung | nicht belegt, zu prüfen. Gleiche Begründung wie bei KUB-96 | Mit KUB-96 erheben |
| KUB-99 Frequenz und Aufbewahrung | nicht belegt, zu prüfen. Gleiche Begründung wie bei KUB-96. Der Sollwert ist zudem inhaltlich offen | Entscheidung nach 5.1 treffen |
| KUB-100 Reproduzierbarkeit aus dem Bereitstellungsweg | teilweise erfüllt. Für die vier Cluster der Gruppe itct besteht eine Aufrufstelle im Bereitstellungsweg. Für die sieben übrigen ist sie nicht geführt, so dass ihre Reproduzierbarkeit nicht belegt ist | Mit KUB-05 klären. Ohne diesen Nachweis besteht für sieben Cluster keine Rückfallebene gegen den Verlust des Clusters |
| KUB-101 Wiederherstellung eines Namensraums | nicht belegt, zu prüfen. Setzt eine Sicherung nach KUB-96 voraus, die nicht belegt ist | Mit KUB-96 erheben |
| KUB-102 Wiederherstellung in einen anderen Cluster | nicht belegt, zu prüfen. Gleiche Begründung wie bei KUB-101 | Mit KUB-96 erheben |
| KUB-103 Wiederherstellungsproben | nicht erfüllt. Ein Nachweis einer geprobten Wiederherstellung oder eines geprobten Neuaufbaus liegt nicht vor. Damit bleiben alle elf Glieder der Wiederanlaufkette in Abschnitt 2.3 ohne belastbaren Planungswert | Umfang, Rhythmus und Nachweisform nach 5.1 festlegen und die erste Probe durchführen |
| KUB-104 Fachliche Abnahme nach einer Wiederherstellung | gegenstandslos am Stichtag. Eine Wiederherstellung hat nicht stattgefunden | Mit der ersten Probe nach KUB-103 prüfen |

Protokollierung und Metriken

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| KUB-105 Zugriffsprotokolle der Kubernetes-Schnittstelle | nicht erfüllt. Jeder der 11 Cluster trägt genau eine Diagnoseeinstellung, und bei allen 11 ist die Kategorie der Zugriffe auf die Kubernetes-Schnittstelle abgeschaltet. Kein Cluster leitet diese Protokolle an die Protokollablage weiter. Damit ist von der gesamten Datenebene aller 11 Cluster keine Handlung einer Identität zuzuordnen | Kategorie bei allen 11 Clustern einschalten. Das Schutzziel A2 ist für diesen Dienst heute nicht erreicht |
| KUB-106 Umfang der Zugriffsprotokolle | nicht erfüllt. Bei allen 11 Clustern sind beide Fassungen abgeschaltet, sowohl die vollständige als auch die auf Verwaltungshandlungen eingegrenzte | Mit KUB-105 einschalten. Die vollständige Fassung ist die volumenstärkste Quelle dieses Dienstes, weshalb die Kostenwirkung vorab zu bemessen ist |
| KUB-107 Protokolle der Steuerebenenbestandteile | erfüllt. Bei allen 11 Clustern sind die Kategorien für die Steuerung, die Planung, die Skalierung, die Zugangsprüfung, die Datenträgeranbindung für den blockorientierten Datenträger und die Dateifreigabe sowie die Momentaufnahmen eingeschaltet. Neun Kategorien sind aktiv | Keine Maßnahme |
| KUB-108 Protokollierung privilegierter Handlungen | nicht erfüllt. Setzt KUB-105 voraus. Eine Handlung über eine aktivierte umfassende Berechtigung ist ohne die Zugriffsprotokolle nicht erkennbar | Mit KUB-105 lösen |
| KUB-109 Beobachtung der Lasten | erfüllt. Bei allen 11 Clustern ist die Containerbeobachtung eingeschaltet, je Gruppe mit demselben Arbeitsbereich wie die Diagnoseeinstellung | Keine Maßnahme |
| KUB-110 Ereignisse des Clusters | teilweise erfüllt. Die Ereignisse der Kubernetes-Ebene gelangen über die Containerbeobachtung in die Ablage. Welche Tabellen dabei gefüllt werden, ist in dieser Erhebung nicht ausgewertet | Aufgenommene Tabellen gemeinsam mit Familie 13 Monitoring & Observability, Abschnitt 1.9 Kubernetes-Observability prüfen |
| KUB-111 Anwendungsausgaben | teilweise erfüllt. Die Containerbeobachtung nimmt die Ausgaben der Container auf. Ob sie Geheimnisse oder nicht erforderliche personenbezogene Daten enthalten, liegt beim Workload-Team und ist nicht erhoben | Angaben nach KUB-149 je Anwendung einholen |
| KUB-112 Kennzahlenablage | nicht erfüllt. Bei allen 11 Clustern ist die verwaltete Kennzahlenablage abgeschaltet. Eine Auswertung der Kennzahlen über die Zeit ist damit nur über die Containerbeobachtung möglich. Der Sollwert ist zudem inhaltlich offen | Entscheidung nach 5.1 treffen |
| KUB-113 Sichtbarkeit der Kosten je Namensraum | nicht erfüllt. Bei allen 11 Clustern ist die Auswertung der Kosten abgeschaltet. Eine Zurechnung der Kosten eines Clusters je Namensraum ist damit nicht möglich | Entscheidung nach 5.1 treffen. Ohne diese Zurechnung ist ein von mehreren Anwendungen genutzter Cluster nicht abrechenbar |
| KUB-114 Inhalt eines Protokolleintrags | nicht belegt, zu prüfen. Setzt KUB-105 voraus. Der Inhalt eines Eintrags ist erst nach dem Einschalten der Kategorie zu beurteilen | Mit KUB-105 lösen |
| KUB-115 Zeitbezug | erfüllt. Die Zeitquelle der Knoten erbringt der Hersteller mit dem Knotenabbild | Keine Maßnahme |
| KUB-116 Clusterintern betriebene Beobachtung | nicht belegt, zu prüfen. Ob ein Beobachtungsstapel im Cluster selbst betrieben wird, liegt auf der Datenebene. Der Sollwert ist zudem inhaltlich offen | Mit der Erhebung der Namensräume nach KUB-41 klären und die Entscheidung nach 5.1 treffen |

Alarmierung

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| KUB-117 Einrichtung der Signale | nicht belegt, zu prüfen. Die Signalregeln sind nicht Gegenstand dieser Erhebung. Die Alarmierung auf einen fehlgeschlagenen Sicherungslauf und auf ein sicherheitsrelevantes Ereignis ist ausdrücklich als nicht erhoben vermerkt | Bestand der Signalregeln je Cluster erheben und die fehlenden nach 5.1 einrichten |
| KUB-118 Empfängerklasse je Signal | nicht belegt, zu prüfen. Gleiche Begründung wie bei KUB-117 | Mit KUB-117 erheben |
| KUB-119 Voraussetzung der clusterinternen Signale | nicht erfüllt. Fünf der sechzehn Signale des Abschnitts 1.13 setzen eine Quelle voraus, die bei allen 11 Clustern nicht aufgenommen wird. Betroffen sind die Signale zu den lokalen Clusterkonten, zur privilegierten Last, zur fehlenden Netzwerkpolitik eines Namensraums, zur abgeschalteten Zulassungskontrolle und zum fehlgeschlagenen Sicherungslauf | Mit KUB-105 und KUB-96 lösen. Vorher sind diese fünf Signale nicht einrichtbar |

Verfügbarkeit, Zonen und Lebenszyklus

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| KUB-120 Zonenverteilung der Knotenpools | nicht belegt, zu prüfen. Die Zonenzuordnung der 44 Knotenpools ist in dieser Erhebung nicht ausgewertet. Die Lastverteilerklasse nach KUB-24 trägt Zonen, was die Voraussetzung schafft, aber keine Verteilung belegt | Zonenzuordnung je Knotenpool erheben. Dies ist die größte Erhebungslücke dieses Abschnitts |
| KUB-121 Zonenverteilung des Systempools | nicht belegt, zu prüfen. Gleiche Begründung wie bei KUB-120 | Mit KUB-120 erheben, für die Systempools vorrangig |
| KUB-122 Verteilung der Lasten über Zonen | nicht belegt, zu prüfen. Liegt auf der Datenebene | Angaben nach KUB-147 je Anwendung einholen |
| KUB-123 Selbstheilung durch den Dienst | erfüllt. Die Leistung erbringt der Hersteller. Die automatische Skalierung nach KUB-54 ist bei allen 44 Pools eingeschaltet und schafft die Voraussetzung für den Ersatz eines Knotens | Keine Maßnahme an der Leistung. Die Ausweichkapazität bleibt nach KUB-54 offen |
| KUB-124 Mindestzahl der Replikate | nicht belegt, zu prüfen. Liegt auf der Datenebene | Mit KUB-122 erheben |
| KUB-125 Verdrängungsbudget einer Anwendung | nicht belegt, zu prüfen. Liegt auf der Datenebene | Mit KUB-122 erheben |
| KUB-126 Ausgewertete Kennzahlen | nicht belegt, zu prüfen. Welche Kennzahlen ausgewertet werden, ist am Cluster nicht erkennbar. Die Kennzahlkategorie der Diagnoseeinstellung ist bei allen 11 Clustern abgeschaltet, die Kennzahlen gelangen stattdessen über die Containerbeobachtung in die Ablage | Bestand der Auswertungen gemeinsam mit Familie 13 Monitoring & Observability, Abschnitt 1.9 Kubernetes-Observability erheben |
| KUB-127 Regionale Wiederherstellung | erfüllt als Feststellung. Kein Cluster hat einen Zwillingscluster in einer zweiten Region. Die vier Cluster in der zweiten Region sind eigenständige Cluster und keine Ausweichkapazität für die sieben im Regelstandort | Keine Maßnahme. Ein Anspruch auf regionale Wiederherstellung ist in 5.1 als eigene Ausgestaltung geführt |
| KUB-128 Stilllegung eines Clusters | nicht belegt, zu prüfen. Eine Stilllegung hat am Stichtag nicht stattgefunden. Die 11 ungebundenen Datenträger nach KUB-93 zeigen jedoch, dass die Auflösung der aus einem Cluster entstandenen Nebenobjekte nicht gesichert ist | Stilllegungsverfahren nach 5.1 festlegen und die Nebenobjekte darin aufnehmen |

Durchsetzung und Abweichungsnachweis

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| KUB-129 Erzwingung der Azure-seitigen Vorgaben | teilweise erfüllt. Die Einheitlichkeit über alle 11 Cluster bei privatem Verwaltungsendpunkt, abgeschalteten lokalen Konten, Verzeichnisanbindung, Autorisierung über Azure, föderierter Identität, erzwungenem ausgehenden Pfad, Aktualisierungskanälen, Wartungsfenstern, Durchsetzungsbestandteil, Sicherheitsüberwachung und Containerbeobachtung spricht für eine wirksame Erzwingung. Die Streuung bei Netzmodell, Knotenabbild, Fassungsstand, hinterlegter Verwaltungsgruppe und Aufrufstelle im Bereitstellungsweg zeigt, dass sie dort nicht wirkt | Leitplanken für die fünf abweichenden Themen zuweisen |
| KUB-130 Wirkungsweise der Leitplanke | nicht belegt, zu prüfen. Welche Leitplanke zugewiesen ist und ob sie verhindert oder allein meldet, ist nicht Gegenstand dieser Erhebung | Zugewiesene Leitplanken und ihre Wirkungsweise je Sollwert erheben |
| KUB-131 Abweichungsbericht | nicht belegt, zu prüfen. Ein fortlaufender Abgleich je Cluster liegt nicht vor. Dieser Abgleich ist eine Momentaufnahme | Fortlaufende Auswertung einrichten |
| KUB-132 Befristung einer Ausnahme | nicht belegt, zu prüfen. Die Ausnahmen sind nicht Gegenstand dieser Erhebung | Ausnahmen erheben und nach 5.1 technisch befristen |
| KUB-133 Zwei Durchsetzungsebenen | nicht erfüllt. Eine Zuordnung je Sollwert, welche der beiden Ebenen ihn durchsetzt, besteht nicht. Für die Prüfpunkte, deren Zustand auf der Datenebene liegt, ist damit kein Durchsetzungsort benannt | Zuordnung je Sollwert bilden. Dies ist die Voraussetzung dafür, dass die Befunde zur Datenebene überhaupt adressierbar werden |
| KUB-134 Prüfung des Bestands | teilweise erfüllt. Die Prüfung findet im Rahmen dieses Durchgangs statt, ein fester Rhythmus ist nicht festgelegt | Rhythmus festlegen und den Bericht an einen Empfänger binden |

Einordnung der Befunde. Der Bestand dieser Familie ist an der Verwaltungsebene ungewöhnlich einheitlich und an der Datenebene vollständig unbelegt. Alle 11 Cluster tragen den privaten Verwaltungsendpunkt, abgeschaltete lokale Clusterkonten, die Verzeichnisanbindung, die Autorisierung über Azure, eine eigene verwaltete Identität, die föderierte Identität für ihre Lasten, den erzwungenen ausgehenden Pfad, beide Aktualisierungskanäle, zwei gestaffelte Wartungsfenster, den Durchsetzungsbestandteil, die Sicherheitsüberwachung, die Containerbeobachtung und die Verschlüsselung auf dem Wirtssystem. Das ist eine geschlossene Grundhärtung, und sie ist gegen den Dienst geprüft und damit kein Erhebungsfehler.

Der gewichtigste Befund ist die abgeschaltete Protokollierung der Zugriffe auf die Kubernetes-Schnittstelle nach KUB-105. Sie ist bei allen 11 Clustern aus, in beiden Fassungen. Neun andere Protokollkategorien sind eingeschaltet, nämlich genau die Kategorien der Steuerebenenbestandteile, die betrieblich nützlich und sicherheitlich nachrangig sind. Die eine Kategorie, aus der hervorgeht, wer im Cluster etwas getan hat, fehlt. Daran hängen vier weitere Prüfpunkte unmittelbar, nämlich KUB-06, KUB-108, KUB-114 und eines der fünf nicht einrichtbaren Signale, und das Schutzziel A2 ist für diesen Dienst heute nicht erreicht. Der Grund dafür ist absehbar ein Kostengrund, weil diese Kategorie die volumenstärkste des Dienstes ist. Das macht sie zu einer Entscheidung und nicht zu einem Versehen.

Der zweite gewichtige Befund ist die fehlende Rückfallebene. Eine Sicherung des Clusterzustands ist nicht belegt, eine Sicherung der dauerhaften Datenträger ist nicht belegt, eine Wiederherstellungsprobe hat nicht stattgefunden, und für sieben der 11 Cluster ist die Reproduzierbarkeit aus dem Bereitstellungsweg nicht belegt. Alle elf Glieder der Wiederanlaufkette in Abschnitt 2.3 tragen deshalb keinen Planungswert. Die Familie 14 Backup & Recovery Services, Abschnitt 5.2 Abgleich mit dem Bestand führt denselben Sachverhalt aus ihrer Richtung als offenen Befund, nämlich dass offen ist, wer den Clusterzustand sichert. Beide Dokumente zeigen damit auf dieselbe Lücke, und keines von beiden schließt sie allein.

Der dritte Befund ist die Zweiteilung des Bestands. Vier Cluster stehen auf einer neueren Plattformgeneration mit eigenem Pod-Adressraum, der Netzwerkrichtlinie des Herstellers und der Herstellerdistribution als Knotenbetriebssystem. Sieben Cluster stehen auf einem älteren Netzmodell mit einer Netzwerkrichtlinie eines Dritten und zwei verschiedenen Fassungen einer anderen Distribution. Dazu kommen drei Fassungsstände, von denen der älteste sechs Cluster trägt und keinen Vorlauf mehr hat. Die Zweiteilung ist kein Mangel an einem einzelnen Cluster, sondern sie verdoppelt jede Härtung und verdreifacht jeden Nachweis. Sie ist zugleich der Grund dafür, dass die Einheitlichkeit der Grundhärtung gegen den Dienst zu prüfen war und nicht als selbstverständlich gelten konnte.

Der vierte Befund ist die abgeschaltete Zulassungskontrolle gegen unsichere Abbilder nach KUB-73. Sie ist bei allen 11 Clustern aus. Zusammen mit dem nicht belegten Inhalt der Leitplanken nach KUB-80 und dem fehlenden Wirksamkeitsnachweis nach KUB-83 bedeutet das, dass kein Prüfpunkt des Abschnitts 1.8 zu den Lastrechten durchgesetzt nachweisbar ist. Der Durchsetzungsbestandteil ist an allen 11 Clustern aktiv, und was er durchsetzt, ist unbekannt. Das ist der Unterschied zwischen einer verfügbaren und einer wirksamen Funktion, und er fällt in dieser Familie besonders ins Gewicht, weil die Datenebene anders nicht erreichbar ist.

Der fünfte Befund ist die Lesbarkeit des eigenen Zustands. 59 der 134 Prüfpunkte tragen den Befund nicht belegt, zu prüfen, und sie gehen auf acht Erhebungsgrenzen zurück. Die schwerste ist die Datenebene des Clusters. Sie ist in 21 dieser Befunde als Grund ausdrücklich benannt und trägt über die Rückverweise innerhalb der Tabellen weitere. Ein Zustand innerhalb des Clusters ist über die Azure-Verwaltungsebene grundsätzlich nicht erhebbar. Dazu kommen die nicht erhobenen Richtlinienzuweisungen, die Rollenzuweisungen, die Sicherung, die Signalregeln, die Zonenzuordnung der Knotenpools, die Netzadressen der Knoten und die tatsächliche Nutzung der Wartungsfenster. Diese Familie hat damit eine Eigenart, die keine andere teilt: ihr Zustand ist zur Hälfte grundsätzlich nicht von außen erhebbar, und jeder Nachweis dazu muss aus einer Quelle im Cluster selbst kommen. Genau diese Quelle ist nach KUB-105 abgeschaltet.

## 6. Verfahrensbezogene Vorgaben

| Thema | Vorgabe |
| --- | --- |
| Schutzbedarfsfeststellung | Für jede Anwendung auf einem Cluster liegt eine Schutzbedarfsfeststellung vor. Sie entsteht vor der Aufnahme und nicht danach. Ein Cluster trägt den höchsten Schutzbedarf aller auf ihm betriebenen Anwendungen, weil ein Namensraum keine erzwungene Trennung bildet |
| Aufnahme einer Anwendung | Eine Anwendung wird nur aufgenommen, wenn die Angaben nach Abschnitt 3.3 vollständig vorliegen. Fehlt der Verfügbarkeitsanspruch, die Angabe zu den dauerhaften Daten oder die Erklärung zur Verträglichkeit mit der Mitnutzung, ist die Anwendung nicht aufzunehmen, weil Sicherungsbedarf, Zonenauslegung und Clusterzuordnung dann nicht bestimmbar sind |
| Zuordnung zu einem Cluster | Die Entscheidung, ob eine Anwendung einen bestehenden Cluster mitnutzt oder einen eigenen erhält, wird vor der Aufnahme getroffen und begründet. Sie richtet sich nach Schutzbedarf, Verfügbarkeitsanspruch und Verträglichkeit mit der Mitnutzung und nicht nach der verfügbaren Kapazität |
| Abgrenzung zur Plattformleistung | Dieser Brief regelt den Cluster und seine Knoten. Die Anwendung innerhalb des Clusters ist nicht Teil der Plattformleistung. Eine Vorgabe dieses Briefs, die auf der Datenebene wirkt, ist eine Anforderung an das Workload-Team und wird über die Leitplanken nach Abschnitt 1.9 durchgesetzt, nicht über eine Vereinbarung |
| Änderungen an der Infrastruktur | Eine Änderung an den Azure-seitigen Einstellungen eines Clusters läuft über das Änderungsverfahren. Das gilt ausdrücklich für den Wechsel der Nebenfassung, für die Änderung des Netzmodells, für die Änderung einer Zonenzuordnung und für das Einschalten einer verhindernd wirkenden Leitplanke, weil die ersten drei einen Neuaufbau und die vierte eine Unterbrechung bestehender Bereitstellungen bedeuten können |
| Änderungen an der Datenebene | Eine Änderung an den Kubernetes-Objekten eines Namensraums entsteht aus einem beschriebenen Lauf. Eine Änderung von Hand an der laufenden Datenebene ist begründet, befristet und nachträglich in den Bereitstellungsweg zu übernehmen |
| Aktualisierung | Die Aktualisierung der Steuerebene innerhalb einer Nebenfassung und die der Knotenabbilder laufen automatisch in den eingerichteten Fenstern. Der Wechsel auf eine neue Nebenfassung läuft über das Änderungsverfahren, geht in einer nicht produktiven Umgebung voraus und setzt die Prüfung der Anwendungsschnittstellen voraus. Ein Fassungswechsel ist nicht rückholbar |
| Störungsbearbeitung | Eine Störung dieses Dienstes wird nach dem Verfahren der Bank aufgenommen, eingeordnet und bearbeitet. Die Einordnung richtet sich nach der Empfängerklasse des auslösenden Signals. Der Verlust eines Clusters ohne verfügbare Wiederherstellung wird nicht als Störung, sondern als Notfall behandelt |
| Sicherheitsvorfälle im Cluster | Ein Befund der Containerüberwachung, ein privilegierter Container oder ein Fund eines Geheimnisses in einem Kubernetes-Objekt wird als Sicherheitsvorfall aufgenommen. Die Bearbeitung liegt bei der Detektion, die Eingriffe am Cluster erbringt das Cloud-Team. Die Entfernung eines Knotens aus dem Pool und die Beendigung einer Last sind dabei zulässig und dem Weiterbetrieb vorzuziehen. Ein kompromittierter Knoten wird ersetzt und nicht bereinigt |
| Wiederherstellung | Für jeden Wiederherstellungsweg des Abschnitts 2.2 besteht eine Handlungsanweisung. Die Wiederherstellung eines Namensraums, die eines dauerhaften Datenträgers und der Neuaufbau eines Clusters werden geübt, und das Ergebnis wird festgehalten. Eine nicht geübte Wiederherstellung gilt im Notfall nicht als verfügbar |
| Umgang mit den dauerhaften Datenträgern | Ein aus dem Cluster heraus angeforderter Datenträger wird einer Anwendung zugeordnet und in der Bestandsführung geführt. Die Auswertung der nicht mehr gebundenen Datenträger läuft in einem festen Rhythmus, und vor jeder Löschung wird die Zuordnung geprüft. Ein Datenträger ohne Zuordnung wird nicht stillschweigend aufbewahrt |
| Freigabe und Ausnahmen | Die Freigabe einer Abweichung von diesem Sollkatalog erfolgt begründet und befristet. Sie wird technisch hinterlegt, so dass sie mit Ablauf der Frist endet. Eine Freigabe ohne technische Befristung gilt nicht als erteilt. Eine Ausnahme von einer Leitplanke der Datenebene wird auf einen Namensraum begrenzt und nicht auf den Cluster |
| Umgang mit personenbezogenen Daten | Werden personenbezogene Daten auf einem dauerhaften Datenträger dieses Dienstes verarbeitet, ist die Verarbeitung in das Verzeichnis der Verarbeitungstätigkeiten aufgenommen. Die Zugriffsprotokolle der Kubernetes-Schnittstelle enthalten Benutzerkennungen und unterliegen demselben Verzeichnis. Sicherungspunkte und nicht gebundene Datenträger halten Daten über die Löschung am Namensraum hinaus vor und sind in der Löschfrist zu berücksichtigen |
| Stilllegung | Die Stilllegung eines Clusters umfasst den Cluster, seine Knotenpools, seine dauerhaften Datenträger, seine verwaltete Identität, seine private Namenszone, seine Diagnoseeinstellung samt Protokollziel und seine Sicherungsobjekte. Ein Sicherungsobjekt bleibt nur so lange bestehen, wie seine Aufbewahrung begründet ist. Die Stilllegung eines Namensraums umfasst seine dauerhaften Datenträger ausdrücklich |
| Drittbezug | Der Dienst wird von einem Dritten erbracht. Die Aufnahme in das Auslagerungsregister, die Bewertung der Wesentlichkeit und die Überwachung des Dienstleisters laufen nach dem Verfahren der Bank. Das gilt auch für die Knotenabbilder, die ausschließlich aus der Quelle des Herstellers stammen, und für die Container-Abbilder, die aus dem Angebot Dritter bezogen werden |
| Nachweisführung | Die Nachweise zu diesem Brief entstehen aus zwei getrennten Quellen. Die Azure-seitigen Vorgaben sind aus der zentralen Auswertung der Konfiguration nachweisbar. Die Vorgaben auf der Datenebene sind allein aus den Zugriffsprotokollen der Kubernetes-Schnittstelle und aus der Auswertung der Leitplanken nachweisbar. Ein Nachweis, der eine Anmeldung am einzelnen Cluster verlangt, gilt als nicht belastbar |
| Überprüfung des Briefs | Dieser Brief wird überprüft, sobald sich der Leistungsumfang, das Schutzprofil oder eine der Festlegungen des Abschnitts 5.1 ändert, und darüber hinaus in einem festen Rhythmus. Die Überprüfung umfasst den Abgleich des Abschnitts 5.2 gegen eine frische Erhebung, die auch die Datenebene erreicht |

## Anhang: Technische Umsetzungsorte

Repository-Stand: 11.11.2026.

| Repository | Aufgabe im Zielmodell |
| --- | --- |
| `wl-kubernetes-itct` | Durchsetzungsort für die vier Cluster der Gruppe itct. Hier entstehen der Cluster, seine Knotenpools, seine Identität, seine Verzeichnisanbindung, seine Diagnoseeinstellung und seine Wartungskonfigurationen. Dies ist die einzige im Bestand geführte Aufrufstelle dieser Familie |
| `wl-aks-devops` | Aufrufstelle für die Cluster der Gruppe devops. Ihr Zuschnitt und ihr Verhältnis zum Bereitstellungsweg der Plattform sind in Abschnitt 5.1 als offener Punkt geführt |
| `lz-caf-core` | Durchsetzungsort der zentralen Leitplanken auf der Azure-Ebene. Hier entstehen die Definitionen, die Initiativen, die Zuweisungen an die Verwaltungsgruppen und die Ausnahmen. Dies ist der Ort für KUB-129 bis KUB-132. Die Zuweisung der Initiative für die Datenebene entsteht ebenfalls hier und wirkt über den Durchsetzungsbestandteil nach Abschnitt 1.9 |
| `lz-caf-connectivity` | Durchsetzungsort für die privaten Namenszonen der Verwaltungsendpunkte und für den erzwungenen ausgehenden Pfad. Hier liegt die Verbindung zu Familie 05 Networking & Connectivity, Abschnitt 1.7 Namensauflösung |
| `lz-workloads`, Aufruf in `modules/workload-stage` | Durchsetzungsort für die Umgebung, in der ein Cluster eines Workload-Bereichs entsteht, einschließlich Ressourcengruppe, Netzzuordnung und Rollenvergabe |
| `lz-alerting` | Durchsetzungsort für die Signale und die Empfängerklassen nach KUB-117 und KUB-118. Die Einordnung je Signal entsteht hier und nicht am Cluster |
| `terraform-azurerm-backup` | Vorgesehener Durchsetzungsort für die Sicherung nach KUB-96 und KUB-97. Ob der Baustein Sicherungsobjekte für diesen Dienst trägt, ist in Abschnitt 5.1 als offener Punkt geführt |
| `wl-shared-services`, Aufruf in `deployments/base` | Trägt die Aufnahmeregeln und Arbeitsbereiche, in die die Protokolle und Kennzahlen dieses Dienstes laufen. Hier liegt die Verbindung zu Familie 13 Monitoring & Observability, Abschnitt 1.5 Datenaufnahme, Protokollklassen und Agenten |

Eine Vorgabe ohne Durchsetzungsort ist nicht durchsetzbar. Die drei zulässigen Orte sind der Baustein des Bereitstellungswegs, die zentrale Zuweisung einer Leitplanke und ein Verfahren mit benanntem Zuständigen. Diese Familie hat dabei eine Besonderheit, die keine andere teilt: sie trägt zwei Durchsetzungsebenen, und die zweite liegt innerhalb des Clusters. Vier Feststellungen ergeben sich daraus für diesen Brief.

Für die Vorgaben auf der Datenebene besteht kein Ort im Bereitstellungsweg. Betroffen sind die Netzwerkpolitik je Namensraum, der Grundzustand der Lastrechte, die privilegierten Lasten, die Ressourcenangaben, die Dienstkonten, die eindeutige Abbildangabe und die Herkunft eines Abbilds. Keine dieser Vorgaben ist über eine Azure-Ressource setzbar. Ihr einziger Durchsetzungsort ist der Durchsetzungsbestandteil nach Abschnitt 1.9, und sein Inhalt ist nach KUB-80 nicht belegt. Diese Vorgaben sind damit beschrieben, aber nicht durchgesetzt und nicht nachgewiesen.

Für sieben der 11 Cluster besteht kein belegter Bausteinort. Allein für die vier Cluster der Gruppe itct ist eine Aufrufstelle im dokumentierten Bestand geführt. Für die sieben übrigen ist offen, aus welchem Weg sie entstehen und ob sie reproduzierbar sind. Das ist nicht nur eine Lücke in der Nachweisführung, sondern nach KUB-100 die fehlende Rückfallebene gegen den Verlust dieser Cluster.

Für die Sicherung nach Abschnitt 1.11 besteht ein möglicher Bausteinort, aber kein belegter Durchsetzungsort. Der Baustein für die Sicherung trägt die Sicherungsobjekte der Maschinen. Ob er Sicherungsobjekte für den Clusterzustand und für die aus einem Cluster heraus entstandenen Datenträger kennt, ist nicht belegt. Solange das offen ist, hat keine der neun Vorgaben des Abschnitts 1.11 einen Ort, an dem sie wirkt.

Für die Angaben des Workload-Teams nach KUB-135 bis KUB-151 besteht kein technischer Ort. Sie werden über ein Verfahren eingefordert, und dieses Verfahren ist in Abschnitt 5.1 als offener Punkt geführt. Bis dahin liegen der Verfügbarkeitsanspruch, der Sicherungsbedarf der dauerhaften Daten und die Verträglichkeit mit der Mitnutzung bei einer Wiederherstellung und bei der Clusterzuordnung nicht vor.

## Nach dem Einfügen in Confluence zu setzende Makros

| Makro | Ort |
| --- | --- |
| Inhaltsverzeichnis | Unmittelbar unter der Fassungszeile, vor den Kopfdaten |
