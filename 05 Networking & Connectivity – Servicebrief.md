# 05 Networking & Connectivity – Servicebrief

*DZ HYP | Servicebeschreibung und technischer Sollkatalog*

Fassung 2.0 – Entwurf | 09.12.2026

| Merkmal | Beschreibung |
| --- | --- |
| Servicefamilie | 05 Networking & Connectivity |
| Leistungsprofile | P1 Netzwerkzone eines Workloads mit Adressblock, Subnetzen, Netzwerksicherheitsgruppen, benutzerdefiniertem Routing und Anbindung an die zentrale Konnektivitätszone. P2 Zentrale Konnektivität mit Firewall, hybrider Anbindung über eine dedizierte Leitung und zentraler Namensauflösung. P3 Private Anbindung der Plattformdienste über private Endpunkte. P4 Veröffentlichung ins Internet über die zentrale Veröffentlichungsstrecke mit Abwehrrichtlinie. Ein verwalteter Sprungdienst, ein Dienst zur Adressumsetzung für ausgehenden Verkehr, der netzweite Schutz gegen Überlastungsangriffe und die Verschlüsselung auf Ebene des virtuellen Netzes sind nicht freigegeben |
| Service Owner und Ansprechpartner | IT-CT |
| Bereitstellung | Zentral über den Bereitstellungsweg der Plattform, ausgelöst im Workload-Onboarding. Die Veröffentlichung über die zentrale Strecke und jede Freigabe auf der zentralen Firewall entstehen auf Antrag |
| Standort | Germany West Central ist der Regelstandort und trägt die einzige Konnektivitätszone. West Europe und Sweden Central sind für Workloads mit dort zulässigem Datenstandort zugelassen und über dieselbe Anbindung an die Konnektivitätszone angeschlossen |
| Angestrebtes Schutzprofil | T2 · I3 · A2 · V3 · D1 |
| Dokumentstatus | Entwurf |
| Produktstatus | Freigegeben für P1, P2, P3 und P4. Angriffserkennung, Prüfung verschlüsselter Verbindungen, netzweiter Schutz gegen Überlastungsangriffe, zweite hybride Anbindung und zweite Konnektivitätszone nicht freigegeben |
| Reifegrad des Angebots | Angeboten. Die Segmentierung innerhalb einer Netzwerkzone und die Sichtbarkeit über den Verkehr innerhalb einer Zone sind noch nicht erreicht, ebenso die Alarmierung auf den Rückfall eines Härtungssollwerts, siehe Abschnitt 5 |

Kurzbeschreibung für den Servicekatalog: Networking & Connectivity stellt die Netzwerkgrundlage der Azure-Plattform als zentralen Service bereit. Jeder Workload erhält je Umgebungsstufe eine eigene Netzwerkzone mit einem Adressblock aus dem Unternehmensadressplan, einer Anbindung an die zentrale Konnektivitätszone und einem Routing, das den gesamten Verkehr zwischen Zonen und nach außen über die zentrale Firewall führt. Eine unmittelbare Verbindung zwischen zwei Workload-Zonen besteht nicht. Die Anbindung an das Unternehmensnetz erfolgt ausschließlich über die zentrale dedizierte Leitung, die Namensauflösung ausschließlich über den zentralen Auflösungspfad und der Zugriff auf Plattformdienste ausschließlich über private Endpunkte. Eine Veröffentlichung ins Internet erfolgt allein über die zentrale Veröffentlichungsstrecke mit Abwehrrichtlinie. Für alle übrigen Steckbriefe ist diese Familie die führende Quelle für Erreichbarkeit, Segmentierung, Namensauflösung und private Anbindung.

Geltungsbereich: Der Brief gilt für die Netzwerkebene der Azure-Plattform, also für die Netzwerkzonen der Workloads, die zentrale Konnektivitätszone und die Veröffentlichungsstrecke. Er gilt nicht für die Netzwerkpolitik innerhalb eines Kubernetes-Clusters, nicht für die Fristen und Tabellenpläne der Protokollablage, nicht für die Identitäten und Rollen, mit denen eine Netzwerkänderung vorgenommen wird, nicht für die Detektionsinhalte und die Vorfallsbearbeitung und nicht für die Haltung der eingesetzten Zertifikate und Schlüssel. Das Zonenmodell und die Gegenstelle auf der Seite des Unternehmensnetzes verantwortet IT-OPS-PCN gemeinsam mit IT-CT. Die Familie stellt Erreichbarkeit, Trennung und Filterung bereit. Sie ersetzt keine Authentifizierung, keine Autorisierung und keine Transportverschlüsselung auf Anwendungsebene. Eine Zonentrennung schützt nicht gegen einen Angriff über eine erlaubte Kommunikationsbeziehung. Eine konfigurierte Regel ohne regelmäßige Überprüfung ihrer fachlichen Notwendigkeit bleibt dauerhaft wirksam und erzeugt keine Betriebsleistung. Eine Filterung und eine Abwehrrichtlinie sind präventive Kontrollen dieser Familie und keine Detektionsleistung.

Lesehilfe. Die Spalte Zuständigkeit benennt die Stelle, die die Einstellung setzt oder den Dienstbestandteil bereitstellt. Die Spalte Trägt beschreibt einen Beitrag zu T Vertraulichkeit, I Integrität, A Authentizität, V Verfügbarkeit und D Datenschutz. Ein Eintrag D1 bedeutet keine automatische Freigabe personenbezogener Daten. Die Spalte Kennung trägt die stabile Nummer einer Vorgabe, auf die andere Dokumente verweisen. Eine Kennung wird nie neu vergeben. Der Hinweis festzulegen kennzeichnet eine inhaltlich offene Vorgabe, deren Entscheidung in Abschnitt 5 steht. Ein Sollwert ohne diesen Hinweis gilt als entschieden. Die Verfügbarkeit einer Azure Policy ist nicht mit ihrer wirksamen Durchsetzung gleichzusetzen. Ein Sollwert beschreibt den Zielzustand und nicht den heutigen Bestand, der Abgleich dazu steht in Abschnitt 5.

## Verhältnis zu den übrigen Steckbriefen

Dieser Brief legt fest, wie Erreichbarkeit entsteht und begrenzt wird. Der Steckbrief eines einzelnen Dienstes legt fest, was dieser Dienst dazu beiträgt, und wiederholt die Sollwerte dieses Briefs nicht.

| Thema | Festgelegt in diesem Brief | Festgelegt im anderen Steckbrief |
| --- | --- | --- |
| Topologie, Adressvergabe und Routing | Zonenschnitt, Anbindung an die Konnektivitätszone, Adressplan, Standortbindung und der erzwungene Pfad über die zentrale Firewall | Zusätzliche Routen und Subnetzanforderungen, soweit der Dienst sie benötigt, im Steckbrief des jeweiligen Dienstes |
| Segmentierung auf Subnetzebene | Dass jedes Subnetz einer Netzwerkzone eine Netzwerksicherheitsgruppe trägt und nach welchem Grundsatz deren Regeln entstehen | Die Ports und Protokolle, die der Dienst innerhalb der Zone benötigt, im Steckbrief des jeweiligen Dienstes |
| Private Anbindung | Das Verfahren, das Zielsubnetz und die Verknüpfung mit der Namensauflösung | Welche Ziele der private Anbindungsdienst anbietet und welche davon verbindlich sind, im Steckbrief des jeweiligen Dienstes |
| Namensauflösung | Der Auflösungspfad, die Führung der Zonen und die Weitergabe der Unternehmensnamensräume | Die Einträge, die der Dienst in den bereitgestellten Zonen benötigt, im Steckbrief des jeweiligen Dienstes |
| Clusterinterne Segmentierung | Die Netzwerkzone, das Subnetz und der erzwungene Pfad des Clusters | Die Netzwerkpolitik zwischen den Lasten innerhalb des Clusters in Familie 07 Kubernetes Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Protokollierung und Aufbewahrung | Welche Quellen der Netzwerkebene erhoben werden und welche Signale alarmiert werden | Aufnahmepfad, Aufbewahrung, Tabellenpläne, Arbeitsbereichsmodell und Alarmierungsmechanik in Familie 13 Monitoring & Observability, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Empfängerklasse und Reaktionsweg | Welcher Empfängerklasse ein Signal dieser Familie zugeordnet ist | Die vier Empfängerklassen, ihre Bedeutung und der Zustellweg in Familie 13 Monitoring & Observability, Abschnitt 1.8 Visualisierung, Alarmierung und Betriebsübergabe |
| Detektion und Vorfälle | Dass die Netzwerkquellen für die Detektion bereitgestellt und weitergeleitet werden | Detektionsinhalte, Auswahl der Detektionsquellen und Vorfallsbearbeitung in Familie 16 Security Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Zertifikate der Veröffentlichungsstrecke | Dass ein veröffentlichter Zugang ein Zertifikat führt und dass dessen Erneuerung überwacht wird | Haltung, Rotation und Lebenszyklus der Zertifikate in Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.6 Zertifikate |
| Schlüssel der Leitungsverschlüsselung | Dass die physischen Verbindungen der dedizierten Leitung verschlüsselt sind | Haltung und Lebenszyklus des zugehörigen Schlüssels in Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.5 Kryptographie und Schlüsselverwaltung |
| Berechtigung gegenüber Netzweg | Dass ein privater Endpunkt eine Ressource an ein Netz bindet und nicht beschränkt, wer auf sie zugreifen darf | Dass eine Rollenzuweisung die Zugriffsberechtigung trägt und nicht der Netzweg, in Familie 15 Identity & Access Services, Abschnitt 1.5 Rollenmodell, Fachrollen und Vergabeebenen |
| Änderung an einer Netzwerkressource | Dass eine Änderung über den zentralen Bereitstellungsweg entsteht und protokolliert wird | Der Änderungsweg, die Identität des Änderers und der interaktive Zugriff in Familie 15 Identity & Access Services, Abschnitt 1.7 Änderungsweg für produktive Ressourcen |
| Sicherung der Konfiguration | Dass die Netzwerkebene keine Datensicherung führt und ihre Wiederherstellbarkeit allein aus der versionierten Konfiguration entsteht | Zentrale Sicherungs- und Wiederherstellungsverfahren in Familie 14 Backup & Recovery Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Private Anbindung der Protokollablage | Der gemeinsame private Endpunkt in der Konnektivitätszone | Welche Aufnahme- und Abfragepfade privat anzubinden sind, in Familie 13 Monitoring & Observability, Abschnitt 1.3 Aufnahme- und Abfragepfade, private Anbindung und Regionsbindung |
| Private Anbindung des Tresors | Der private Endpunkt und das Zielsubnetz | Aufbau und Pflicht der privaten Anbindung des Tresors in Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.3 Netzwerk und Namensauflösung |
| Netzanforderungen eines Servers | Die Netzwerkzone, das Subnetz und der erzwungene Pfad | Der administrative Zugriffspfad auf Betriebssystemebene in Familie 10 Hybrid Server Management, Abschnitt 1 Sollkatalog – Zielkonfiguration |

## 1. Sollkatalog – Zielkonfiguration

### 1.1 Schutzprofil und Geltungsbereich

| Zielklasse | Bedeutung für den Service | Wesentliche Beiträge des Sollkatalogs |
| --- | --- | --- |
| T2 – Vertraulichkeit hoch | Adressplan, Regelwerk, Anbindungsbeziehungen und Zoneninhalte geben die Struktur der gesamten Plattform preis. Flussdaten, Protokolle der Filterung und Namensanfragen enthalten Adressen und Namen der kommunizierenden Systeme. Die Trennung der Workloads entsteht auf dieser Ebene und wirkt für alle darüber liegenden Dienste | NET-03 für die Trennung der Zonen, NET-14 und NET-21 für den einzigen Ausgangspfad, NET-33 für die Grundhaltung der Filterung, NET-64 für die private Anbindung |
| I3 – Integrität sehr hoch | Eine unbemerkte Änderung an einer Route, an einer Anbindung, an einer Regel oder an einer Namenszone hebt die Wirkung aller übrigen Netzwerkkontrollen auf, ohne eine Störung zu erzeugen | NET-11 für den Bereitstellungsweg, NET-15 für die abgeschaltete Routenweitergabe, NET-36 für die Adressobjekte, NET-61 für den Änderungsweg an Zonen |
| A2 – Authentizität hoch | Die Netzwerkebene weist die Herkunft eines Pakets über die Adresse und den Pfad nach und nicht über eine Identität. Die Protokolle der Filterung belegen den Aufruf an der Netzwerkgrenze und sind kein Nachweis darüber, wer eine Handlung veranlasst hat. Der Nachweis über eine Netzwerkänderung folgt dagegen der Identität des Änderers | NET-20 für den Nachweis des Pfads, NET-40 und NET-41 für den Antragsweg, NET-95 für die Pflichtprotokollierung |
| V3 – Verfügbarkeit sehr hoch | Jeder Dienst jeder anderen Familie ist nur über diese Familie erreichbar, und zwar auch dann nicht, wenn der Dienst selbst verfügbar ist. Für die Konnektivitätszone, die Filterung, die Namensauflösung und die hybride Anbindung gilt deshalb die kürzeste tolerierbare Ausfallzeit der Plattform. Für eine Änderung am Regelwerk verschiebt eine Störung nur den Zeitpunkt | NET-32 für die Verteilung über die Verfügbarkeitszonen, NET-49 für die Redundanz der Leitung, NET-75 für die Verfügbarkeit der Veröffentlichungsstrecke, NET-98 für die Metriken |
| D1 – Datenschutzklasse | Flussdaten, Namensanfragen, Protokolle der Filterung und Zugriffsprotokolle der Veröffentlichungsstrecke enthalten regelmäßig personenbezogene Inhalte, darunter Quelladressen, Gerätenamen und aufgerufene Adressen. Eine Speicherung sensibler Fachdaten in Netzwerkbezeichnungen und Namen ist nicht zulässig | NET-10 für die Benennung, NET-99 für die Datenminimierung, Abschnitt 6 für den Umgang mit personenbezogenen Daten |

Schutzbedarfsvererbung: Der Schutzbedarf einer Netzwerkzone folgt der höchsten Klassifizierung der Systeme, die in ihr betrieben werden, weil innerhalb einer Zone keine erzwungene Filterung wirkt. Werden Systeme unterschiedlicher Klassifizierung in einer Zone geführt, ist nach der kumulierten Wirkung zu klassifizieren und die Trennung auf Subnetzebene nach Abschnitt 1.4 herzustellen. Die zentrale Konnektivitätszone trägt den höchsten Schutzbedarf aller angebundenen Zonen, weil jeder Verkehr sie durchläuft.

### 1.2 Topologie, Zonenschnitt und Adressplanung

Begriffe: Eine Netzwerkzone ist das virtuelle Netz eines Workloads in einer Umgebungsstufe samt seiner Subnetze, Routen und Netzwerksicherheitsgruppen. Die Konnektivitätszone ist das zentrale virtuelle Netz, in dem Firewall, Gateway der hybriden Anbindung und Namensauflösung liegen. Eine Anbindung verbindet zwei virtuelle Netze und erzeugt dabei Systemrouten zwischen ihnen, ohne selbst zu filtern. Über den Gateway-Durchgriff nutzt eine Netzwerkzone das Gateway der Konnektivitätszone, ohne ein eigenes zu besitzen. Der erzwungene Pfad bezeichnet die Kombination aus Anbindung, benutzerdefinierter Standardroute und abgeschalteter Routenweitergabe, durch die kein Verkehr die Filterung umgehen kann.

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| NET-01 | Topologie | Die Plattform folgt einer Sterntopologie mit einer zentralen Konnektivitätszone. Jede Netzwerkzone ist beidseitig an diese Zone angebunden und nutzt deren Gateway über den Gateway-Durchgriff. | IT-CT | I3 · V3 |
| NET-02 | Zonenschnitt | Je Workload und Umgebungsstufe wird eine Netzwerkzone in einem eigenen Abonnement bereitgestellt. | IT-CT | T2 · I3 |
| NET-03 | Verbindung zwischen Zonen | Eine Kommunikation zwischen zwei Netzwerkzonen läuft über die Konnektivitätszone und wird dort gefiltert. Eine unmittelbare Verbindung zweier Netzwerkzonen besteht nicht. | IT-CT | T2 · I3 |
| NET-04 | Adressvergabe | Der Adressblock einer Netzwerkzone wird aus dem zentralen Unternehmensadressplan zugewiesen. Eine Zone erhält einen zusammenhängenden Block, dessen Größe den erwarteten Bedarf einschließlich Reserve abdeckt. | IT-CT | I3 · V3 |
| NET-05 | Überlappungsfreiheit | Die vergebenen Blöcke sind untereinander und gegenüber dem Unternehmensnetz überlappungsfrei. Die Führung erfolgt in einem benannten Bestandsverzeichnis, dessen Form festzulegen ist. | IT-CT | I3 · V3 |
| NET-06 | Subnetzschnitt | Die Subnetze innerhalb des zugewiesenen Blocks werden nach Funktionsgruppen geschnitten, getrennt für Anbindung, Laufzeitumgebung und Datenhaltung. | Workload-Team | T2 |
| NET-07 | Zulässige Delegationen | Ein Subnetz wird an einen Plattformdienst delegiert, soweit dieser Dienst es verlangt. Welche Delegationen zulässig sind, ergibt sich aus dem Steckbrief des jeweiligen Dienstes. | IT-CT | I3 |
| NET-08 | Einrichtung einer Delegation | Die benötigte Delegation wird bei der Bereitstellung der eigenen Subnetze benannt und eingerichtet. | Workload-Team | I3 |
| NET-09 | Standort | Eine Netzwerkzone liegt an dem für den Workload zulässigen Datenstandort. Zugelassen sind Germany West Central, West Europe und Sweden Central. | IT-CT | T2 · D1 |
| NET-10 | Benennung und Kennzeichnung | Netzwerkzone, Subnetze, Routentabellen und Netzwerksicherheitsgruppen tragen das Namensschema der Plattform. Die Ressourcengruppe der Zone trägt die Pflichtkennzeichnung der Plattform einschließlich der Schutzbedarfsangabe. | IT-CT | I3 |
| NET-11 | Bereitstellung | Eine Netzwerkzone entsteht ausschließlich über den zentralen Bereitstellungsweg, ausgelöst im Workload-Onboarding. Eine Änderung an Topologie, Adressraum oder Anbindung erfolgt auf demselben Weg. | IT-CT | I3 |
| NET-12 | Isolierte Umgebungen | Eine Umgebung zur Erprobung oder zur Schulung wird ohne Anbindung an die Konnektivitätszone betrieben und erhält einen Adressbereich außerhalb des Unternehmensadressplans. Ihr Geltungsbereich gegenüber den übrigen Sollwerten dieses Briefs ist festzulegen. | IT-CT | T2 · I3 |
| NET-13 | Stilllegung | Eine Netzwerkzone wird mit ihrer Anbindung, ihren Adressobjekten im zentralen Regelwerk, ihren Verknüpfungen zur Namensauflösung und ihrem Adressblock gemeinsam zurückgenommen. | IT-CT | I3 |

Abgrenzung: Ein Adressblock ist nach der Bereitstellung erweiterbar, aber ohne Neuaufbau nicht verkleinerbar und nicht verschiebbar. Eine Netzwerkzone wechselt ihren Standort nicht. Ein nachträglich ergänzter zweiter Adressraum erhöht die Zahl der Adressobjekte im zentralen Regelwerk und erschwert dessen Pflege.

### 1.3 Routing und erzwungener Pfad

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| NET-14 | Standardroute | Jedes Subnetz einer Netzwerkzone trägt eine Routentabelle mit einer Standardroute auf die zentrale Firewall. Der gesamte ausgehende Verkehr und der gesamte Verkehr zwischen Zonen läuft dadurch über die Filterung. | IT-CT | T2 · I3 |
| NET-15 | Gelernte Routen | Die Weitergabe der über die hybride Anbindung gelernten Routen ist in den Routentabellen der Netzwerkzonen abgeschaltet, damit sie die Standardroute nicht überschreiben. | IT-CT | I3 |
| NET-16 | Gegenrouten in der Konnektivitätszone | Die Routentabellen der Subnetze der Konnektivitätszone führen den Rückweg zu den Netzwerkzonen ebenfalls über die Firewall, damit die Systemroute der Anbindung den Pfad nicht verkürzt. | IT-CT | I3 |
| NET-17 | Antrag auf eine zusätzliche Route | Eine zusätzliche Route wird mit fachlicher Begründung beantragt. | Workload-Team | I3 |
| NET-18 | Setzen einer zusätzlichen Route | Eine beantragte zusätzliche Route wird geprüft und über den zentralen Bereitstellungsweg gesetzt. | IT-CT | I3 |
| NET-19 | Ausnahmen vom Zwangspfad | Das Subnetz der Firewall und die Subnetze der Veröffentlichungsstrecke führen ihren ausgehenden Verkehr unmittelbar ins Internet, weil beide Funktionen diesen Pfad für ihren Betrieb benötigen. Die Ausnahme ist auf diese Subnetze begrenzt. | IT-CT | V3 |
| NET-20 | Nachweis des Pfads | Die Wirksamkeit des erzwungenen Pfads wird über die effektiven Routen je Netzschnittstelle stichprobenweise nachgewiesen und nicht allein über die Definition der Routentabellen. Das Messverfahren ist festzulegen. | IT-CT | I3 · A2 |
| NET-21 | Alternative Ausgangspfade | Der ausgehende Verkehr verlässt die Plattform ausschließlich über die zentrale Firewall. Ein eigener Ausgangspfad einer Netzwerkzone wird nicht angeboten. | IT-CT | T2 |

Abgrenzung: Der erzwungene Pfad wirkt zwischen Subnetzen verschiedener Zonen und nach außen. Innerhalb einer Zone wirkt er nicht, weil der Verkehr zwischen zwei Subnetzen derselben Zone die Firewall nicht erreicht. Für diese Richtung ist Abschnitt 1.4 maßgeblich. Eine fehlende Routentabelle an einem einzelnen Subnetz hebt den Zwangspfad für dieses Subnetz auf, ohne eine Störung zu erzeugen.

### 1.4 Segmentierung auf Subnetzebene

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| NET-22 | Grundsatz der Segmentierung | Jedes Subnetz einer Netzwerkzone trägt eine Netzwerksicherheitsgruppe. Die Subnetze, die der Hersteller für Gateway-, Firewall- und Sprungdienstzwecke vorgibt, sind davon ausgenommen. | IT-CT | T2 · I3 |
| NET-23 | Regelinhalt | Die Regeln einer Netzwerksicherheitsgruppe lassen ausschließlich die fachlich benötigten Verbindungen zu, aufgeschlüsselt nach Quelle, Ziel, Protokoll und Port. Die Herleitung erfolgt aus der Kommunikationsmatrix des Workloads. | Workload-Team | T2 |
| NET-24 | Plattformseitiger Ausgangsregelsatz | IT-CT stellt je Funktionsgruppe einen Ausgangsregelsatz bereit, der übernommen und anforderungsgerecht ergänzt wird. Umfang und Verbindlichkeit dieses Satzes sind festzulegen. | IT-CT | T2 |
| NET-25 | Wirkung auf private Endpunkte | Die Netzwerkrichtlinien der Subnetze sind so gesetzt, dass Netzwerksicherheitsgruppen und Routentabellen auch auf private Endpunkte wirken. | IT-CT | T2 · I3 |
| NET-26 | Impliziter Internetzugang | Ein Subnetz entsteht ohne eigenen impliziten Ausgang ins Internet. | IT-CT | T2 |
| NET-27 | Dienstendpunkte | Der Zugriff auf Plattformdienste erfolgt über private Endpunkte nach Abschnitt 1.8. Ein Dienstendpunkt auf Subnetzebene wird nicht angeboten. | IT-CT | T2 |
| NET-28 | Zulässigkeit einer Regel an einer Netzschnittstelle | Die Filterung erfolgt auf Subnetzebene. Eine Regel unmittelbar an einer Netzschnittstelle ist allein dort zulässig, wo ein Dienst sie erzwingt. | IT-CT | T2 · I3 |
| NET-29 | Begründung einer Regel an einer Netzschnittstelle | Eine Regel an einer Netzschnittstelle wird mit dem erzwingenden Dienst begründet und dokumentiert. | Workload-Team | I3 |
| NET-30 | Überprüfung der Regeln | Die Regeln einer Netzwerksicherheitsgruppe werden in festem Turnus gegen die Kommunikationsmatrix geprüft und nicht mehr benötigte Regeln zurückgenommen. | Workload-Team | T2 |
| NET-31 | Wirkungslose Gruppen | Eine Netzwerksicherheitsgruppe, die weder einem Subnetz noch einer Netzschnittstelle zugeordnet ist, wirkt auf keine Ressource und wird zurückgenommen. Die Erkennung erfolgt in festem Turnus, dessen Länge festzulegen ist. | IT-CT | I3 |

Abgrenzung: Eine Netzwerksicherheitsgruppe ohne eigene Regeln lässt den gesamten Verkehr innerhalb des Adressraums der Zone zu, weil die Standardregeln des Herstellers diesen Verkehr erlauben. Die Existenz der Gruppe ist deshalb kein Nachweis einer Segmentierung. Eine belastbare Herleitung der Regeln setzt Sichtbarkeit über die tatsächlichen Verbindungen voraus, siehe Abschnitt 1.11.

### 1.5 Zentrale Verkehrsfilterung

Begriffe: Eine Regelgruppe bündelt die Regeln einer Landing Zone und trägt ein eigenes Prioritätsband. Innerhalb des zentralen Regelwerks entscheidet die Priorität über die Auswertungsreihenfolge, wobei eine niedrigere Zahl früher ausgewertet wird. Ein Adressobjekt ist ein benanntes Bündel von Adressen, auf das eine Regel verweist, statt Adressen unmittelbar zu führen. Eine Netzregel filtert auf Adresse, Protokoll und Port, eine Namensregel zusätzlich auf den vollqualifizierten Namen des Ziels.

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| NET-32 | Zentrale Instanz | Der Verkehr zwischen Zonen und nach außen wird durch eine zentrale Firewall in der Konnektivitätszone gefiltert. Die Instanz ist über die Verfügbarkeitszonen des Standorts verteilt. | IT-CT | T2 · V3 |
| NET-33 | Grundhaltung | Die Filterung verweigert jede Verbindung, die nicht durch eine Regel ausdrücklich erlaubt ist. | IT-CT | T2 |
| NET-34 | Leistungsstufe | Die Filterung wird in einer Leistungsstufe betrieben, die Angriffserkennung, Angriffsabwehr und die Prüfung verschlüsselter Verbindungen umfasst. Die Einführung ist festzulegen. | IT-CT | T2 · A2 |
| NET-35 | Bedrohungsdaten | Die Auswertung der Bedrohungsdaten des Herstellers blockiert bekannt bösartige Adressen und Namen und beschränkt sich nicht auf deren Protokollierung. | IT-CT | T2 |
| NET-36 | Adressobjekte | Eine Regel verweist auf ein benanntes Adressobjekt. Sie führt keine Adresse unmittelbar und keinen Platzhalter als Quelle oder Ziel. | IT-CT | I3 · T2 |
| NET-37 | Freigabeform für Internetziele | Ein Ziel im Internet wird über seinen vollqualifizierten Namen freigegeben und nicht über eine Adresse. | IT-CT | T2 |
| NET-38 | Angabe des Internetziels | Für ein benötigtes Internetziel wird der vollqualifizierte Name angegeben. | Workload-Team | T2 |
| NET-39 | Gliederung des Regelwerks | Jede Landing Zone erhält eine eigene Regelgruppe mit einem eigenen Prioritätsband. Die plattformweit gültigen Regeln werden in einer Gruppe geführt, die vor allen Regelgruppen der Landing Zones ausgewertet wird. | IT-CT | I3 |
| NET-40 | Antrag einer Freigabe | Eine Freigabe wird mit Quelle, Ziel, Protokoll, Port und fachlicher Begründung beantragt. | Workload-Team | T2 · A2 |
| NET-41 | Prüfung und Umsetzung einer Freigabe | Eine beantragte Freigabe wird geprüft und über den zentralen Bereitstellungsweg umgesetzt. | IT-CT | T2 · A2 |
| NET-42 | Befristete Freigaben | Eine Freigabe für einen zeitlich begrenzten Zweck trägt eine Frist und einen benannten Verantwortlichen und wird nach Ablauf zurückgenommen. | IT-CT | T2 |
| NET-43 | Eingehende Übersetzung | Eine eingehende Veröffentlichung über die zentrale Firewall wird nicht angeboten. Eingehender Verkehr aus dem Internet erreicht die Plattform ausschließlich über die Strecke nach Abschnitt 1.9. | IT-CT | T2 |
| NET-44 | Überprüfung des Regelwerks | Das Regelwerk wird in festem Turnus auf fachliche Notwendigkeit geprüft, leere Regelgruppen werden zurückgenommen und Regeln ohne Treffer bewertet. Turnus und Verfahren sind festzulegen. | IT-CT | T2 |
| NET-45 | Namensauflösung an der Firewall | Die Firewall nimmt Namensanfragen der Netzwerkzonen an und leitet sie an den zentralen Auflösungspfad weiter, damit Namensregeln und Namensauflösung dieselben Antworten verwenden. | IT-CT | I3 · V3 |

Abgrenzung: Eine Namensregel greift nur, soweit der Name in der Anfrage erkennbar ist. Ohne Prüfung verschlüsselter Verbindungen bleibt die Filterung auf Adresse, Port und den beim Verbindungsaufbau übermittelten Namen beschränkt. Ohne Angriffserkennung wird der Inhalt einer erlaubten Verbindung nicht bewertet. Eine Regelgruppe mit einem niedrigeren Prioritätswert als die plattformweite Gruppe wird vor dieser ausgewertet und kann deren Wirkung vorgreifen.

### 1.6 Hybride Anbindung an das Unternehmensnetz

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| NET-46 | Anbindungsweg | Die Verbindung zum Unternehmensnetz erfolgt über eine dedizierte Leitung mit privatem Peering. Eine Anbindung über das öffentliche Internet wird nicht angeboten. | IT-CT | T2 · V3 |
| NET-47 | Zentrale Terminierung | Die Leitung endet an einem Gateway in der Konnektivitätszone. Alle Netzwerkzonen nutzen dieses Gateway über den Gateway-Durchgriff und erhalten kein eigenes. | IT-CT | I3 · V3 |
| NET-48 | Eigene Tunnel | Eine Netzwerkzone unterhält keine eigene Verbindung zum Unternehmensnetz und keinen eigenen Tunnel zu einem Dritten. | IT-CT | T2 · I3 |
| NET-49 | Redundanz des Pfads | Die hybride Anbindung ist gegen den Ausfall eines Standorts, einer Leitung und eines Gateways abgesichert. Zielausbau und Zeitplan sind gemeinsam mit IT-OPS-PCN festzulegen. | IT-CT | V3 |
| NET-50 | Verschlüsselung der Leitung | Die physischen Verbindungen der dedizierten Leitung sind auf Verbindungsebene verschlüsselt. Die Haltung und der Lebenszyklus des zugehörigen Schlüssels folgen Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.5 Kryptographie und Schlüsselverwaltung. | IT-CT | T2 |
| NET-51 | Zonenmodell der Gegenstelle | Das Zonenmodell auf der Seite des Unternehmensnetzes und die dortige Filterung sind mit IT-OPS-PCN abgestimmt und beidseitig dokumentiert. | IT-CT | T2 · I3 |
| NET-52 | Filterung in beiden Richtungen | Der Verkehr zwischen Unternehmensnetz und Plattform wird in beiden Richtungen über die zentrale Firewall geführt. | IT-CT | T2 |
| NET-53 | Überwachung der Strecke | Zustand, Auslastung und Nachbarschaftsbeziehungen der Leitung werden überwacht und an eine benannte Gruppe gemeldet. | IT-CT | V3 |

Abgrenzung: Die zugesagte Bandbreite der Leitung ist unabhängig von der Bandbreite des physischen Anschlusses. Eine Erhöhung ist ohne Neuaufbau möglich, eine zweite Leitung erfordert eine eigene Bereitstellung. Die Verschlüsselung auf Verbindungsebene schützt die Strecke zwischen dem Anschluss und dem Netz des Herstellers und ersetzt keine Transportverschlüsselung auf Anwendungsebene, siehe Abschnitt 1.10.

### 1.7 Namensauflösung

Begriffe: Eine private Namenszone löst Namen nur innerhalb der mit ihr verknüpften Netze auf und trägt die Adressen der privaten Endpunkte. Eine öffentliche Namenszone ist im Internet abfragbar und trägt die nach außen bekannten Namen der Bank. Ein Weiterleitungsregelsatz bestimmt, welche Namensräume an die Namensserver des Unternehmensnetzes weitergegeben werden. Der eingehende Endpunkt des zentralen Auflösungsdienstes nimmt Anfragen aus dem Unternehmensnetz an, der ausgehende Endpunkt stellt Anfragen dorthin.

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| NET-54 | Auflösungspfad | Die Netzwerkzonen richten ihre Namensauflösung auf den zentralen Auflösungspfad in der Konnektivitätszone. Ein Workload setzt keine eigenen Namensserver. | IT-CT | I3 · V3 |
| NET-55 | Führung der privaten Zonen | Die privaten Namenszonen werden zentral in der Konnektivitätszone geführt und mit den Netzwerkzonen verknüpft. Eine eigene private Zone eines Workloads entsteht nicht. | IT-CT | I3 · T2 |
| NET-56 | Einträge der privaten Endpunkte | Der Eintrag eines privaten Endpunkts entsteht bei seiner Einrichtung in der zuständigen zentralen Zone. | IT-CT | I3 · V3 |
| NET-57 | Interne Namensräume | Die Namensräume des Unternehmensnetzes werden über den Weiterleitungsregelsatz an die Namensserver der Bank weitergegeben. Die weitergeleiteten Namensräume sind dokumentiert. | IT-CT | I3 |
| NET-58 | Auflösung aus dem Unternehmensnetz | Namen der Plattform sind aus dem Unternehmensnetz über den eingehenden Endpunkt des zentralen Auflösungsdienstes abfragbar. | IT-CT | V3 |
| NET-59 | Führung der öffentlichen Zonen | Die öffentlichen Namenszonen der Bank werden zentral in der Konnektivitätszone geführt. Jede Zone trägt einen benannten fachlichen Verantwortlichen. | IT-CT | I3 · A2 |
| NET-60 | Einträge ohne Ziel | Ein öffentlicher Eintrag, dessen Ziel nicht mehr besteht, wird zurückgenommen. Die Erkennung erfolgt in festem Turnus über einen Abgleich der Einträge gegen die vorhandenen Ziele. | IT-CT | T2 · I3 |
| NET-61 | Änderungen an Zonen | Eine Änderung an einer Namenszone oder an einem Eintrag erfolgt über den zentralen Bereitstellungsweg und wird protokolliert. | IT-CT | I3 · A2 |
| NET-62 | Antrag eines eigenen Namens | Ein benötigter Name in den bereitgestellten Zonen wird beantragt und ein nicht mehr benötigter gemeldet. | Workload-Team | I3 |
| NET-63 | Einrichtung eines eigenen Namens | Ein beantragter Name wird nach dem Namensschema der Bank eingerichtet. | IT-CT | I3 |

Abgrenzung: Eine Netzwerkzone ohne Anbindung an die Konnektivitätszone erreicht den zentralen Auflösungspfad nicht, auch wenn sie auf ihn verweist. Die Namensauflösung schlägt dort ohne erkennbare Ursache fehl. Eine private Zone wirkt nur in den mit ihr verknüpften Netzen, eine fehlende Verknüpfung führt deshalb zur Auflösung des öffentlichen Namens statt der privaten Adresse. Ein verwaister öffentlicher Eintrag ist der verbreitetste Weg zur Übernahme eines Namens durch einen Dritten.

### 1.8 Private Anbindung der Plattformdienste

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| NET-64 | Grundsatz der privaten Anbindung | Der Zugriff auf einen Plattformdienst erfolgt über einen privaten Endpunkt in der Netzwerkzone des Workloads. Der öffentliche Endpunkt des Dienstes ist abgeschaltet. | IT-CT | T2 |
| NET-65 | Bereitstellung des Zielsubnetzes | Jede Netzwerkzone erhält ein für private Endpunkte vorgesehenes Subnetz, dessen Größe den erwarteten Bedarf einschließlich Reserve abdeckt. | IT-CT | T2 · I3 |
| NET-66 | Nutzung des Zielsubnetzes | Die privaten Endpunkte eines Workloads werden in dem dafür vorgesehenen Subnetz seiner Zone eingerichtet. | Workload-Team | T2 |
| NET-67 | Verknüpfung mit der Namensauflösung | Ein privater Endpunkt wird bei seiner Einrichtung mit der zuständigen zentralen Namenszone verknüpft, damit der Dienstname auf die private Adresse auflöst. | IT-CT | I3 · V3 |
| NET-68 | Genehmigung der Verbindung | Eine private Verbindung zu einer Ressource der Plattform ist ausdrücklich genehmigt. Eine Verbindung aus einem fremden Mandanten entsteht nicht. | IT-CT | T2 · A2 |
| NET-69 | Zentrale private Endpunkte | Für die plattformweit genutzten Dienste bestehen gemeinsame private Endpunkte in der Konnektivitätszone. Dazu gehören der Zugang zur Protokollablage und zur Sicherheitsüberwachung. | IT-CT | T2 · V3 |
| NET-70 | Ausnahmen | Ein Dienst, der ohne öffentlichen Endpunkt nicht betreibbar ist, wird über eine befristete und begründete Ausnahme geführt und auf die benötigten Herkunftsadressen eingeschränkt. | IT-CT | T2 |
| NET-71 | Bereitstellung durch den Dienst | Bietet ein Dienst mehrere Ziele für die private Anbindung an, benennt sein Steckbrief die verbindlich einzurichtenden Ziele. | IT-CT | T2 |
| NET-72 | Veröffentlichung eigener Dienste | Ein eigener Dienst wird anderen Zonen über die Filterung nach Abschnitt 1.5 zugänglich gemacht. Ein eigener Dienst zur privaten Anbindung durch Dritte wird nicht angeboten. | IT-CT | T2 · I3 |

Abgrenzung: Ein privater Endpunkt bindet eine Ressource an ein Netz, er beschränkt nicht, wer auf sie zugreifen darf. Die Zugriffsberechtigung trägt die Rollenzuweisung nach Familie 15 Identity & Access Services, Abschnitt 1.5 Rollenmodell, Fachrollen und Vergabeebenen. Ein Dienst mit abgeschaltetem öffentlichem Endpunkt bleibt über die Verwaltungsschnittstelle erreichbar, und die Steuerung dieses Pfads erfolgt über Rollen und nicht über das Netz.

### 1.9 Eingehende Veröffentlichung und Lastverteilung

Begriffe: Die Veröffentlichungsstrecke ist der zentrale Zugangspunkt, über den eine Anwendung aus dem Internet erreichbar wird. Ein Zugang ist die Kombination aus Name, Port und Zertifikat, unter der eine Anwendung an dieser Strecke angeboten wird. Eine Abwehrrichtlinie prüft jede eingehende Anfrage gegen Regelsätze bekannter Angriffsmuster und gegen einen Regelsatz zur Erkennung automatisierter Zugriffe. Im abwehrenden Modus wird eine erkannte Anfrage verworfen, im protokollierenden Modus allein gemeldet.

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| NET-73 | Veröffentlichungsstrecke | Eine Anwendung wird ins Internet ausschließlich über die zentrale Veröffentlichungsstrecke mit Abwehrrichtlinie veröffentlicht. | IT-CT | T2 · A2 |
| NET-74 | Trennung von Zugang und Backend | Die Veröffentlichungsstrecke und die Netzwerkzonen der angebotenen Anwendungen sind voneinander getrennt. | IT-CT | T2 |
| NET-75 | Verfügbarkeit der Strecke | Die Veröffentlichungsstrecke ist über die Verfügbarkeitszonen des Standorts verteilt und skaliert mit der Last. Die untere Grenze der Skalierung ist so gesetzt, dass eine Lastspitze ohne Anlaufzeit bedient wird. | IT-CT | V3 |
| NET-76 | Verschlüsselung am Zugang | Ein Zugang nimmt ausschließlich verschlüsselte Verbindungen an. Ein unverschlüsselter Zugang dient allein der Weiterleitung auf den verschlüsselten Zugang. | IT-CT | T2 |
| NET-77 | Vorgabe zur Verschlüsselung zum Backend | Die Verbindung von der Veröffentlichungsstrecke zur angebotenen Anwendung ist verschlüsselt. | IT-CT | T2 |
| NET-78 | Bereitstellung der Verschlüsselung am Backend | Die angebotene Anwendung nimmt die Verbindung von der Veröffentlichungsstrecke verschlüsselt an. | Workload-Team | T2 |
| NET-79 | Verschlüsselungsvorgabe | Für die Zugänge gilt eine vorgegebene Verschlüsselungsrichtlinie, die veraltete Protokollfassungen und Verfahren ausschließt. | IT-CT | T2 |
| NET-80 | Zertifikate | Ein veröffentlichter Zugang führt ein Zertifikat, das über eine zugewiesene Identität bezogen wird. Die Erneuerung erfolgt vor Ablauf und wird überwacht. Haltung und Lebenszyklus folgen Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.6 Zertifikate. | IT-CT | T2 · V3 |
| NET-81 | Schutzmodus der Abwehrrichtlinie | Jeder veröffentlichte Zugang wird durch eine Abwehrrichtlinie im abwehrenden Modus geschützt. Der protokollierende Modus dient allein der befristeten Einführung einer neuen Richtlinie und trägt eine Frist. | IT-CT | T2 · A2 |
| NET-82 | Regelsätze | Eine Abwehrrichtlinie verwendet den jeweils aktuellen vom Hersteller gepflegten Regelsatz und den Regelsatz zur Erkennung automatisierter Zugriffe. Die eingesetzte Fassung ist über alle Richtlinien einheitlich, und die zu verwendende Fassung sowie das Übernahmeverfahren sind festzulegen. | IT-CT | T2 |
| NET-83 | Abweichungen von den Regelsätzen | Die Abschwächung einer Regel ist begründet, auf den betroffenen Zugang und die betroffene Regel begrenzt, befristet und dokumentiert. | IT-CT | T2 |
| NET-84 | Prüfung des Anfrageinhalts | Die Prüfung des Anfragerumpfs ist aktiv. Die Obergrenzen für Rumpf und Dateiübertragung sind auf den fachlichen Bedarf gesetzt. | IT-CT | T2 |
| NET-85 | Zugriffsbegrenzung | Ein Zugang, der nur intern genutzt wird, ist über eine eigene Regel auf die zulässigen Herkunftsnetze eingeschränkt. | IT-CT | T2 |
| NET-86 | Richtlinien ohne Zuordnung | Eine Abwehrrichtlinie, die keinem Zugang und keiner Pfadregel zugeordnet ist, prüft keinen Verkehr und wird zurückgenommen oder zugeordnet. | IT-CT | I3 |
| NET-87 | Lastverteilung innerhalb einer Zone | Die Lastverteilung innerhalb einer Netzwerkzone erfolgt über interne Lastverteiler. Ein Lastverteiler mit öffentlicher Adresse wird nicht angeboten. | IT-CT | T2 |
| NET-88 | Öffentliche Adressen | Eine öffentliche Adresse besteht ausschließlich an der zentralen Firewall, an der Veröffentlichungsstrecke und am Gateway der hybriden Anbindung. Jede dieser Adressen ist statisch und trägt den adressbezogenen Schutz gegen Überlastungsangriffe. | IT-CT | T2 · V3 |
| NET-89 | Schutz gegen Überlastungsangriffe | Die öffentlichen Adressen der Plattform tragen den adressbezogenen Schutz. Die Einführung des netzweiten Schutzes ist festzulegen. | IT-CT | V3 |
| NET-90 | Antrag einer Veröffentlichung | Eine Veröffentlichung wird mit Name, angebotener Anwendung, Schutzbedarf, Zertifikatsbedarf, erwarteter Last und Nutzerkreis beantragt. | Workload-Team | T2 · A2 |
| NET-91 | Prüfung und Umsetzung einer Veröffentlichung | Eine beantragte Veröffentlichung wird geprüft und über den zentralen Bereitstellungsweg umgesetzt. | IT-CT | T2 · A2 |

Abgrenzung: Eine Abwehrrichtlinie bewertet Anfragen gegen bekannte Angriffsmuster und ersetzt keine Prüfung der Anwendungslogik. Der protokollierende Modus erzeugt Erkennungsdaten, verhindert aber keinen Angriff. Ein Zertifikat, dessen Erneuerung ausbleibt, führt zum Ausfall des betroffenen Zugangs. Die Zahl der Zugänge, Zertifikate und Backend-Gruppen je Zugangspunkt ist begrenzt, was den Ausbau einer gemeinsam genutzten Strecke nach oben beschränkt.

### 1.10 Transportverschlüsselung

Einordnung: Die Netzwerkebene kann Transportverschlüsselung nicht für jede Verbindung zusichern. Die folgende Aufstellung trennt, was die Plattform leistet, von dem, was beim Workload bleibt. Sie trägt keine Kennung, weil sie die Leistung des Herstellers und nicht eine Konfiguration beschreibt.

| Strecke | Leistung der Plattform |
| --- | --- |
| Verkehr zwischen Rechenzentren des Herstellers | Der Hersteller verschlüsselt Verkehr, der physische Standortgrenzen überschreitet. Das ist Herstellerleistung und kein Nachweis für eine Verschlüsselung innerhalb eines Standorts |
| Physische Verbindungen der hybriden Anbindung | Die Verbindungen der dedizierten Leitung sind auf Verbindungsebene verschlüsselt. Der Schutz endet an den Anschlusspunkten und wirkt nicht über die gesamte Strecke bis zum Zielsystem |
| Verkehr zwischen zwei Systemen desselben Standorts | Die Plattform verschlüsselt diesen Verkehr nicht. Die Verschlüsselung auf Ebene des virtuellen Netzes ist nicht freigegeben |
| Eingehende Veröffentlichung | Der Zugang und die Verbindung zur angebotenen Anwendung sind verschlüsselt, siehe NET-76 bis NET-79 |
| Zugriff auf Plattformdienste | Die Plattformdienste nehmen ausschließlich verschlüsselte Verbindungen an. Die Vorgabe je Dienst steht im Steckbrief des jeweiligen Dienstes |

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| NET-92 | Verantwortung für die Transportverschlüsselung | Die Transportverschlüsselung der Verbindungen einer Anwendung wird vom Workload-Team hergestellt und in seiner Kommunikationsmatrix ausgewiesen. | Workload-Team | T2 |
| NET-93 | Unsichere Protokolle | Eine Verbindung zwischen Unternehmensnetz und Plattform verwendet kein Protokoll ohne Transportverschlüsselung. Die zentrale Firewall gibt die betroffenen Ports nicht frei. | IT-CT | T2 |
| NET-94 | Nachweis der Verschlüsselung | Für jede Kommunikationsbeziehung mit Schutzbedarf wird die verwendete Verschlüsselung nachgewiesen. | Workload-Team | T2 · A2 |

### 1.11 Protokollierung, Sichtbarkeit und Alarmierung

Einordnung: Aufnahmepfad, Fristen, Tabellenpläne, Arbeitsbereichsmodell und Alarmierungsmechanik regelt Familie 13 Monitoring & Observability, Abschnitt 1 Sollkatalog – Zielkonfiguration. Dieser Abschnitt benennt die Protokollquellen der Netzwerkebene, deren Erhebung Plattformleistung ist, und die Signale, auf die alarmiert wird.

| Quelle | Inhalt und Zweck | Zuständigkeit |
| --- | --- | --- |
| Protokolle der zentralen Firewall | Treffer je Regel, verworfene Verbindungen, Auswertung der Bedrohungsdaten und Namensanfragen des Auflösungspfads. Diese Quelle ist der zentrale Nachweis über den Verkehr zwischen Zonen und nach außen | IT-CT |
| Zugriffs- und Abwehrprotokolle der Veröffentlichungsstrecke | Jede eingehende Anfrage und jeder Treffer einer Regel der Abwehrrichtlinie | IT-CT |
| Flussdaten der Netzwerkzonen | Die tatsächlichen Verbindungen innerhalb einer Zone einschließlich der verworfenen. Diese Quelle ist die Grundlage für die Herleitung der Regeln nach NET-23 und für die Erkennung von Verkehr, der die Filterung nicht erreicht | IT-CT |
| Protokolle der hybriden Anbindung | Zustand und Auslastung von Anschluss, Leitung und Gateway | IT-CT |
| Aktivitätsprotokoll der Netzwerkressourcen | Jede Änderung an Netzwerkzone, Subnetz, Routentabelle, Netzwerksicherheitsgruppe, Anbindung, Regelwerk und Namenszone | IT-CT |
| Metriken der Netzwerkkomponenten | Durchsatz, Zustand, Trefferzähler und Kapazitätsauslastung der zentralen Komponenten | IT-CT |

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| NET-95 | Pflichtprotokollierung | Die Protokolle der zentralen Firewall, der Veröffentlichungsstrecke, der hybriden Anbindung und der Netzwerkzonen gehören zur Pflichtklasse und werden über eine zentrale Leitplanke erhoben. | IT-CT | A2 · I3 |
| NET-96 | Flussdaten | Die Flussdaten der Netzwerkzonen werden erhoben und ausgewertet. Umfang, Ziel, Aufbewahrung und Auswertungsform sind festzulegen. | IT-CT | T2 · A2 |
| NET-97 | Weiterleitung in die Detektionsumgebung | Die sicherheitsrelevanten Netzwerkquellen werden zusätzlich in die Detektionsumgebung geschrieben, und dieser Pfad wird von IT-CT betrieben. Welche Quellen für die Detektion ausgewählt werden, verantwortet SO-SEC und ist in Familie 16 Security Services, Abschnitt 3 Zuständigkeiten und Beiträge geregelt. | IT-CT | A2 · T2 |
| NET-98 | Metriken | Die Metriken der zentralen Netzwerkkomponenten werden erhoben und für Auswertung und Alarmierung bereitgestellt. | IT-CT | V3 |
| NET-99 | Datenminimierung | Netzwerkbezeichnungen und Namen enthalten keine Fachdaten. Die Reduktion datenschutzkritischer Felder der Flussdaten erfolgt bei der Aufnahme. | IT-CT | D1 |
| NET-100 | Zentrale Auswertungen | IT-CT stellt zentrale Auswertungen für Topologie, Treffer der Filterung, Auslastung der hybriden Anbindung und Zustand der Veröffentlichungsstrecke bereit. | IT-CT | V3 |
| NET-101 | Trennung der Protokollziele | Die Protokolle einer Netzwerkressource werden in den Arbeitsbereich ihrer eigenen Umgebungsstufe geschrieben. Das Arbeitsbereichsmodell selbst folgt Familie 13 Monitoring & Observability, Abschnitt 1.3 Aufnahme- und Abfragepfade, private Anbindung und Regionsbindung. | IT-CT | I3 · T2 |

Signale dieser Familie: Diese Signale überwachen die Netzwerkebene selbst und bestehen unabhängig davon, welche Dienste ein Workload nutzt. Die Empfängerklasse benennt den Reaktionsweg. Die vier Klassen und der Zustellweg sind in Familie 13 Monitoring & Observability, Abschnitt 1.8 Visualisierung, Alarmierung und Betriebsübergabe festgelegt.

| Signal | Auslöser | Empfängerklasse |
| --- | --- | --- |
| Ausfall der hybriden Anbindung | Die Nachbarschaftsbeziehung oder die Verbindung der dedizierten Leitung fällt aus | Sofortreaktion |
| Ausfall der zentralen Firewall | Der Zustandswert der Firewall verlässt den Normalbereich | Sofortreaktion |
| Ausfall eines veröffentlichten Zugangs | Ein veröffentlichter Zugang hat keine erreichbare Anwendung mehr | Sofortreaktion |
| Ausfall der Namensauflösung | Der zentrale Auflösungspfad antwortet nicht oder der Weiterleitungsregelsatz greift nicht | Sofortreaktion |
| Rückfall eines Härtungssollwerts | Eine Standardroute auf die Firewall wird entfernt, die Weitergabe gelernter Routen wird eingeschaltet, eine Netzwerksicherheitsgruppe wird von einem Subnetz gelöst oder eine Abwehrrichtlinie wechselt in den protokollierenden Modus | Bereitschaft |
| Entstehen eines nicht vorgesehenen Pfads | Eine Anbindung zu einer anderen Gegenstelle als der Konnektivitätszone, eine öffentliche Adresse an einer Workload-Ressource oder ein eigener Ausgangspfad entsteht | Bereitschaft |
| Ablauf eines Zertifikats der Veröffentlichungsstrecke | Ein eingesetztes Zertifikat läuft innerhalb der festgelegten Vorwarnzeit ab | Bereitschaft |
| Überlastungsangriff auf eine öffentliche Adresse | Der Schutz gegen Überlastungsangriffe erkennt einen laufenden Angriff | Bereitschaft |
| Treffer der Bedrohungsdaten | Die Auswertung der Bedrohungsdaten erkennt eine Verbindung zu einer bekannt bösartigen Gegenstelle | Arbeitstag |
| Häufung von Abwehrtreffern | Die Treffer der Abwehrrichtlinien überschreiten den festgelegten Schwellenwert | Arbeitstag |
| Auslastung der hybriden Anbindung | Die Auslastung der Leitung überschreitet dauerhaft den festgelegten Anteil der zugesagten Bandbreite | Arbeitstag |
| Auslastung der Veröffentlichungsstrecke | Die Kapazitätsauslastung der Strecke überschreitet den festgelegten Anteil der Obergrenze | Arbeitstag |
| Abweichung einer Anbindung | Eine Anbindung verlässt den synchronen Zustand | Arbeitstag |
| Verwaister öffentlicher Eintrag | Ein öffentlicher Eintrag verweist auf ein nicht mehr vorhandenes Ziel | Arbeitstag |
| Ausbleiben einer Protokollquelle | Eine Protokollquelle der Netzwerkebene liefert über die festgelegte Dauer keine Daten | Arbeitstag |
| Änderung am zentralen Regelwerk | Eine Regel, eine Regelgruppe oder ein Adressobjekt der zentralen Firewall wird geändert oder entfernt | Nachrichtlich |
| Änderung an Topologie oder Routing | Eine Anbindung, eine Routentabelle, ein Subnetz oder eine Netzwerksicherheitsgruppe wird geändert oder entfernt | Nachrichtlich |
| Änderung an einer Namenszone | Eine Zone oder ein Eintrag wird geändert oder entfernt | Nachrichtlich |

Vorgabe an die übrigen Steckbriefe: Der Steckbrief eines Dienstes benennt keines dieser Signale erneut. Er benennt allein die Signale des Dienstes selbst.

Abgrenzung: Ohne Flussdaten ist der Verkehr innerhalb einer Zone nicht sichtbar, die Regeln der Netzwerksicherheitsgruppen sind dann nicht herleitbar und ihre Wirkung nicht prüfbar. Ein Signal auf eine Metrik, die ohne den zugehörigen Schutz nicht befüllt wird, löst nicht aus und erzeugt auch keinen Hinweis darauf. Die Protokolle der Filterung belegen den Verkehr, der sie erreicht, und nicht den Verkehr, der sie umgeht.

### 1.12 Leistungsgrenzen und Kapazität

| Grenze | Bedeutung für Workloads |
| --- | --- |
| Anbindungen je virtuellem Netz | Die Zahl der an eine Konnektivitätszone anbindbaren Netzwerkzonen ist begrenzt. Mit dem Wachstum der Plattform wird die Grenze zur Planungsgröße |
| Adressraum einer Zone | Ein zugewiesener Block ist erweiterbar, aber nicht verkleinerbar und nicht verschiebbar. Ein zu klein geschnittener Block führt zu einem zweiten, nicht zusammenhängenden Adressraum |
| Standortbindung | Eine Netzwerkzone wechselt ihren Standort nicht. Eine Korrektur bedeutet einen Neuaufbau samt Umzug der darin betriebenen Systeme |
| Regeln und Adressobjekte der zentralen Firewall | Die Zahl der Regelgruppen, Regeln und Adressobjekte sowie der Durchsatz der Instanz sind begrenzt. Der Durchsatz ist zugleich ein Kostentreiber |
| Prioritätsbänder | Die Prioritätsbänder der Regelgruppen sind endlich und werden bei der Aufnahme einer neuen Landing Zone vergeben. Eine nachträgliche Umnummerierung ändert die Auswertungsreihenfolge |
| Zugänge je Zugangspunkt der Veröffentlichungsstrecke | Die Zahl der Zugänge, Zertifikate, Backend-Gruppen und Regeln ist begrenzt. Eine gemeinsam genutzte Strecke erreicht diese Grenze vor einer je Workload betriebenen |
| Bandbreite der hybriden Anbindung | Die zugesagte Bandbreite begrenzt den gesamten Verkehr zwischen Plattform und Unternehmensnetz über alle Workloads hinweg |
| Private Endpunkte je Zone | Jeder private Endpunkt belegt eine Adresse im vorgesehenen Subnetz. Dessen Größe begrenzt die Zahl der privat angebundenen Dienste |
| Verknüpfungen je privater Namenszone | Die Zahl der Verknüpfungen einer privaten Zone mit Netzwerkzonen ist begrenzt und wächst mit der Zahl der Landing Zones |
| Namensauflösung über die zentrale Firewall | Die Zahl der gleichzeitigen Namensanfragen über die Firewall ist begrenzt. Ein Ausfall dieses Pfads wirkt auf alle Zonen gleichzeitig |

## 2. Servicelevel und Wiederherstellung

Einordnung: Die Verfügbarkeit einer einzelnen Netzwerkkomponente, die Erreichbarkeit eines Systems und die Wirksamkeit der Filterung sind unterschiedliche Leistungen. Die folgenden Werte sind technische Planungswerte und keine freigegebene interne Dienstgütevereinbarung.

### 2.1 Servicelevel und Abhängigkeiten

| Kennzahl | Standardprofil | Grenze |
| --- | --- | --- |
| Herstellerverfügbarkeit | Der Hersteller führt für die zentrale Firewall, die Veröffentlichungsstrecke, die dedizierte Leitung, die Lastverteiler und die Namensdienste je eigene Zusagen. Für virtuelles Netz, Subnetz, Netzwerksicherheitsgruppe und Routentabelle besteht keine eigene Zusage, weil sie Teil der Netzstruktur sind | Eine Zusage gilt für den jeweiligen Dienst und nicht für den Pfad als Ganzes |
| Zusammengesetzte Verfügbarkeit | Der Pfad aus dem Unternehmensnetz zu einem System der Plattform führt über Leitung, Gateway, Konnektivitätszone, Filterung, Anbindung und Netzwerkzone. Die Verfügbarkeit des Pfads ist niedriger als die jeder einzelnen Komponente | Eine zusammengesetzte Zusage wird nicht gegeben |
| Ausfall einer Verfügbarkeitszone | Die zentrale Firewall, die Veröffentlichungsstrecke und die internen Lastverteiler sind über die Verfügbarkeitszonen des Standorts verteilt. Das Gateway der hybriden Anbindung ist zonenredundant ausgelegt | Der Schutz gilt gegen Infrastrukturvorfälle und nicht gegen eine standortweite Störung |
| Standortweite Störung | Es besteht eine Konnektivitätszone an einem Standort. Eine Störung dieses Standorts trennt die gesamte Plattform vom Unternehmensnetz, auch die Workloads an den anderen beiden Standorten | Eine zweite Konnektivitätszone und eine zweite hybride Anbindung sind nicht freigegeben |
| Hybride Anbindung | Die Strecke besteht aus einem Anschluss an einem Standort mit einer Leitung, terminiert durch ein Gateway. Die physischen Verbindungen des Anschlusses sind doppelt ausgelegt | Ein Ausfall des Standorts oder des Anschlusses trennt die Plattform vom Unternehmensnetz |
| Namensauflösung | Der Auflösungspfad liegt in der Konnektivitätszone und wird von allen Netzwerkzonen genutzt | Eine Störung wirkt auf alle Zonen gleichzeitig und äußert sich als Anwendungsfehler ohne erkennbaren Netzwerkbezug |
| Wirksamkeit der Filterung | Die Filterung wirkt für den Verkehr, der die zentrale Firewall erreicht. Der erzwungene Pfad ist über Routing und Topologie gesichert | Der Verkehr innerhalb einer Netzwerkzone erreicht die Filterung nicht. Eine Zusage über die Wirksamkeit der Segmentierung innerhalb einer Zone besteht nicht |
| Wiederanlaufzeit und Datenverlust | Die Netzwerkebene hält keine Fachdaten und kennt deshalb keinen Wiederherstellungspunkt. Welche Wiederanlaufzeit die Plattform je Fehlerbild technisch stützen kann, steht in Abschnitt 2.3 | Die geforderte Wiederanlaufzeit des IT-Service wird aus der Business Impact Analyse abgeleitet und nach NET-112 beigebracht. Dieser Brief unterstellt keinen Wert |

### 2.2 Technische Wiederherstellung nach Fehlerbild

| Fehlerbild | Technische Leistung | Voraussetzung / Grenze |
| --- | --- | --- |
| Netzwerkzone gelöscht | Neuaufbau über den zentralen Bereitstellungsweg mit demselben Adressblock | Die in der Zone betriebenen Systeme und ihre Adressen entstehen nicht mit. Private Endpunkte sind neu einzurichten |
| Anbindung entfernt | Neusetzen über den zentralen Bereitstellungsweg | Die Zone ist für die Dauer des Ausfalls vom Unternehmensnetz und von allen anderen Zonen getrennt |
| Routentabelle oder Standardroute verloren | Neusetzen über den zentralen Bereitstellungsweg | Der Verkehr läuft bis zur Korrektur über den Systemroutenpfad und umgeht damit die Filterung. Der Ausfall ist still |
| Netzwerksicherheitsgruppe gelöst oder gelöscht | Neusetzen über den zentralen Bereitstellungsweg | Die Verbindungen innerhalb der Zone bleiben offen. Der Ausfall ist still |
| Regel oder Regelgruppe des zentralen Regelwerks verloren | Neusetzen über den zentralen Bereitstellungsweg | Die betroffene Kommunikation bricht ab und ist bis zur Korrektur nicht herstellbar |
| Zentrale Firewall ausgefallen | Herstellerseitige Wiederherstellung am Standort, ergänzt um den Neuaufbau über den Bereitstellungsweg | Jede Kommunikation zwischen Zonen und nach außen ist für die Dauer des Ausfalls unterbrochen |
| Hybride Anbindung gestört | Entstörung gemeinsam mit IT-OPS-PCN und dem Netzanbieter | Ein selbstgesteuerter Ersatzpfad besteht nicht. Die Plattform bleibt in sich erreichbar |
| Namensauflösung gestört | Wiederherstellung durch IT-CT in der Konnektivitätszone | Betrifft alle Zonen gleichzeitig. Zwischengespeicherte Antworten verdecken den Ausfall anfangs |
| Namenszone oder Eintrag gelöscht | Neusetzen über den zentralen Bereitstellungsweg | Ein öffentlicher Eintrag bleibt bis zum Ablauf der Zwischenspeicherung weltweit in der alten Form sichtbar |
| Veröffentlichter Zugang gestört | Neusetzen der Zuordnung über den Bereitstellungsweg | Der Zugang ist aus dem Internet nicht erreichbar. Ein Ersatzweg besteht nicht |
| Zertifikat abgelaufen | Erneuerung im Tresor und erneuter Bezug durch die Veröffentlichungsstrecke | Der betroffene Zugang ist bis zur Erneuerung nicht nutzbar |
| Adressblock überlappend vergeben | Neuaufbau der betroffenen Zone mit einem neuen Block | Eine Umadressierung im Betrieb ist nicht möglich |
| Standort ausgefallen | Herstellerseitige Maßnahmen ohne gestützten Wiederanlauf | Ein selbstgesteuertes Umschalten besteht nicht, eine zweite Konnektivitätszone ist nicht freigegeben |

### 2.3 Wiederanlaufkette und Abgleich mit der Anforderung

Die Netzwerkebene führt keine Datensicherung. Ihre Wiederherstellbarkeit entsteht allein aus der versionierten Konfiguration und dem zugehörigen Zustandsspeicher. Maßgeblich ist deshalb die Wiederanlauffähigkeit des Bereitstellungswegs.

| Glied | Zuständig | Technischer Planungswert | Herkunft des Werts |
| --- | --- | --- | --- |
| Erkennung des Ausfalls oder der Abweichung | IT-CT | Innerhalb von 15 Minuten für ein Signal der Empfängerklasse Sofortreaktion | Auswertungsperiode der Signale aus Abschnitt 1.11 |
| Einordnung und Entscheidung über das Vorgehen | IT-CT | Innerhalb einer Stunde | Erfahrungswert des Plattformbetriebs |
| Neusetzen einer Routentabelle, einer Netzwerksicherheitsgruppe oder einer Anbindung | IT-CT | Innerhalb einer Stunde | Laufzeit des zentralen Bereitstellungswegs |
| Neusetzen einer Regel oder einer Regelgruppe des zentralen Regelwerks | IT-CT | Innerhalb einer Stunde | Laufzeit des zentralen Bereitstellungswegs |
| Neuaufbau einer vollständigen Netzwerkzone | IT-CT | Innerhalb von vier Stunden ohne die darin betriebenen Systeme | Laufzeit des zentralen Bereitstellungswegs über alle Teilschritte |
| Wiederherstellung der zentralen Firewall | Microsoft | Kein Planungswert dieses Briefs | Zusage des Herstellers für den jeweiligen Dienst |
| Entstörung der hybriden Anbindung | IT-CT | Kein Planungswert dieses Briefs | Gemeinsame Entstörung mit IT-OPS-PCN und dem Netzanbieter |
| Wiederanlauf der Anwendung mit wiederhergestellter Erreichbarkeit | Workload-Team | Kein Planungswert der Plattform | Business Impact Analyse des jeweiligen IT-Service |

Summe der Glieder von IT-CT: bis zu zwei Stunden und 15 Minuten für das Neusetzen einer verlorenen Netzwerkkontrolle und bis zu fünf Stunden und 15 Minuten für den Neuaufbau einer vollständigen Netzwerkzone. Diese Summe ist keine Wiederanlaufzeit eines Geschäftsprozesses, weil die übrigen Glieder der Kette nicht bei IT-CT liegen. Für den Ausfall der zentralen Firewall und für eine Störung der hybriden Anbindung stützt die Plattform überhaupt keinen eigenen Wert, weil die Wiederherstellung dort nicht in ihrer Hand liegt.

Abgleich: Der Vergleich der technisch stützbaren Leistung mit der geforderten Wiederanlaufzeit des IT-Service findet beim Onboarding des IT-Service statt. Reicht die Leistung der Plattform für einen erwarteten Bedarf nicht, wird das als offener Punkt in Abschnitt 5.1 geführt und nicht in Abschnitt 2 zugesagt.

## 3. Betriebsmodell und Zuständigkeiten

Grundsatz: Ein Workload-Team soll kein Netzwerk betreiben müssen, um Azure-Dienste nutzen zu können. Die Familie wird deshalb als zentral bereitgestellter und gehärteter Service angeboten. IT-CT verantwortet Topologie, Filterung, hybride Anbindung, Namensauflösung und Veröffentlichungsstrecke. Das Workload-Team verantwortet den fachlichen Kommunikationsbedarf und die Segmentierung innerhalb der eigenen Netzwerkzone.

### 3.1 Zuständigkeitsmodell

| Leistung | IT-CT | IT-OPS-PCN | Workload-Team | Microsoft |
| --- | --- | --- | --- | --- |
| Topologie und Zonenschnitt | führt | — | beantragt | stellt bereit |
| Adressvergabe und Adressplan | führt | wirkt mit | beantragt | — |
| Anbindung an die Konnektivitätszone | führt | — | — | stellt bereit |
| Zentrales Routing und erzwungener Pfad | führt | — | — | stellt bereit |
| Subnetzschnitt und Delegationen | wirkt mit | — | führt | stellt bereit |
| Regeln der Netzwerksicherheitsgruppen | stellt bereit | — | führt | — |
| Kommunikationsmatrix der Anwendung | wirkt mit | — | führt | — |
| Betrieb der zentralen Firewall | führt | — | — | stellt bereit |
| Prüfung und Umsetzung von Freigaben | führt | — | beantragt | — |
| Überprüfung des Regelwerks | führt | — | wirkt mit | — |
| Hybride Anbindung | führt | setzt um | — | stellt bereit |
| Namensauflösung und private Namenszonen | führt | wirkt mit | beantragt | stellt bereit |
| Öffentliche Namenszonen | führt | — | wirkt mit | stellt bereit |
| Private Anbindung der Plattformdienste | führt | — | setzt um | stellt bereit |
| Betrieb der Veröffentlichungsstrecke | führt | — | beantragt | stellt bereit |
| Abwehrrichtlinien | führt | — | wirkt mit | stellt bereit |
| Transportverschlüsselung der Anwendung | wirkt mit | — | führt | — |
| Protokollquellen der Netzwerkebene | führt | — | — | stellt bereit |
| Flussdaten erheben und auswerten | führt | — | wirkt mit | stellt bereit |
| Signale und Betriebsübergabe | führt | — | wirkt mit | — |
| Netzwerkseitige Isolierung im Sicherheitsvorfall | führt | wirkt mit | wirkt mit | — |
| Netzwerkkonformität und Richtlinienausnahmen | führt | — | beantragt | — |

Die Detektionsinhalte und die Vorfallsbearbeitung erscheinen in dieser Matrix nicht, weil sie nicht zu dieser Familie gehören. Die Auswahl der Netzwerkquellen für die Detektion, die Anordnung einer Isolierung und die Arbeitsteilung mit SO-SEC sind in Familie 16 Security Services, Abschnitt 3 Zuständigkeiten und Beiträge geregelt. IT-CT erbringt dort die operative Umsetzung. Die Matrix ist ein vorgeschlagenes Zielmodell und in Abschnitt 5.1 zu entscheiden.

### 3.2 Automatisierte Plattformleistung im Onboarding

Mit den Angaben Workload, Umgebungsstufe, Standort, Schutzbedarf und Adressbedarf stellt IT-CT ohne weiteres Zutun des Workload-Teams bereit: die Netzwerkzone mit Adressblock nach NET-02 und NET-04, die beidseitige Anbindung an die Konnektivitätszone nach NET-01, die Routentabellen mit der Standardroute auf die zentrale Firewall und abgeschalteter Weitergabe gelernter Routen nach NET-14 und NET-15, je Subnetz eine Netzwerksicherheitsgruppe nach NET-22, die Ausrichtung der Namensauflösung auf den zentralen Pfad nach NET-54, das Subnetz für die privaten Endpunkte nach NET-65, eine eigene Regelgruppe mit eigenem Prioritätsband im zentralen Regelwerk nach NET-39, die Adressobjekte der Zone nach NET-36, die Pflichtprotokollierung der Netzwerkebene nach NET-95 und die Signale dieser Familie nach Abschnitt 1.11.

Nicht automatisiert bereitgestellt sind der plattformseitige Ausgangsregelsatz nach NET-24, die Erhebung der Flussdaten nach NET-96 und das Bestandsverzeichnis der Adressvergabe nach NET-05, weil ihnen eine Festlegung fehlt. Diese drei stehen als offener Punkt in Abschnitt 5.1.

### 3.3 Was die konsumierende Seite bereitstellt

| Kennung | Thema | Beitrag des Workload-Teams | Erwarteter Nachweis |
| --- | --- | --- | --- |
| NET-102 | Stammdaten | Eigentümer, Umgebungsstufe, Schutzbedarf der betriebenen Systeme und zulässigen Standort benennen | Eintrag im Bestandsverzeichnis mit diesen vier Angaben |
| NET-103 | Adressbedarf | Zahl und Größe der benötigten Subnetze einschließlich Reserve angeben | Freigegebene Bedarfsmeldung je Netzwerkzone |
| NET-104 | Subnetzschnitt | Die Subnetze nach Funktionsgruppen schneiden und die erforderlichen Delegationen benennen | Versionierte Konfiguration der Subnetze mit ihren Delegationen |
| NET-105 | Kommunikationsmatrix | Je Kommunikationsbeziehung Quelle, Ziel, Protokoll, Port und fachliche Begründung dokumentieren und aktuell halten, für ein Internetziel den vollqualifizierten Namen angeben | Genehmigte und versionierte Kommunikationsmatrix je Anwendung |
| NET-106 | Segmentierung | Die Regeln der Netzwerksicherheitsgruppen aus der Kommunikationsmatrix herleiten und in festem Turnus prüfen | Ergebnis je Überprüfungslauf mit den zurückgenommenen Regeln |
| NET-107 | Veröffentlichungsbedarf | Name, angebotene Anwendung, Schutzbedarf, Zertifikatsbedarf, erwartete Last und Nutzerkreis angeben | Freigegebener Veröffentlichungsantrag je Zugang |
| NET-108 | Transportverschlüsselung | Die Verbindungen der eigenen Anwendung verschlüsseln, einschließlich der Verbindung von der Veröffentlichungsstrecke | Nachweis der verwendeten Verschlüsselung je Kommunikationsbeziehung mit Schutzbedarf |
| NET-109 | Private Endpunkte | Die privaten Endpunkte der eigenen Plattformdienste im vorgesehenen Subnetz einrichten und mit der Ressource wieder entfernen | Versionierte Konfiguration der eigenen privaten Endpunkte |
| NET-110 | Namen | Benötigte Einträge in den bereitgestellten Namenszonen beantragen und nicht mehr benötigte melden | Antrag je Eintrag und Meldung je Rücknahme |
| NET-111 | Betrieb | Erreichbarkeit für die zugeordneten Signale sicherstellen und die zugehörigen Handlungsanweisungen pflegen | Benannte Erreichbarkeit und gepflegte Handlungsanweisung je zugeordnetem Signal |
| NET-112 | Geforderte Wiederanlaufzeit | Die geforderte Wiederanlaufzeit des IT-Service aus der Business Impact Analyse beibringen und gegen die technisch stützbaren Werte aus Abschnitt 2.3 stellen | Eintrag des Werts am IT-Service im Bestandsverzeichnis |
| NET-113 | Netzanforderungen des Wiederanlaufplans | Benennen, welche Erreichbarkeit und welche Kommunikationsbeziehungen zu welchem Zeitpunkt des eigenen Wiederanlaufs bestehen müssen | Netzwerkabschnitt des Wiederanlaufplans je IT-Service |

Gilt auch für die Plattformfunktion: Die Netzwerkzonen der Plattformdienste von IT-CT unterliegen denselben Sollwerten wie die Zone eines Workloads. IT-CT gewährt sich keinen abweichenden Pfad und keine abweichende Filterung. Betreibt IT-CT selbst eine Anwendung auf der Plattform, erbringt sie die Beiträge aus NET-102 bis NET-113 ebenso.

Nicht im Service enthalten: ein verwalteter Sprungdienst als Administrationspfad, ein eigener Ausgangspfad je Netzwerkzone, eine unmittelbare Verbindung zweier Netzwerkzonen, eine eingehende Veröffentlichung über die zentrale Firewall, ein Lastverteiler mit öffentlicher Adresse, eine öffentliche Adresse an einer Workload-Ressource, der netzweite Schutz gegen Überlastungsangriffe bis zur Entscheidung, die Verschlüsselung auf Ebene des virtuellen Netzes, Angriffserkennung und Prüfung verschlüsselter Verbindungen bis zur Entscheidung über die Leistungsstufe, eine zweite Konnektivitätszone, eine zweite hybride Anbindung, ein selbstgesteuertes standortübergreifendes Umschalten, ein eigener Dienst zur privaten Anbindung durch Dritte, eine Zusage über die Wirksamkeit der Segmentierung innerhalb einer Zone, die Detektionsinhalte und die Vorfallsbearbeitung.

## 4. Weitere Serviceinformationen

### 4.1 Hersteller, Zertifizierungen und Datenverarbeitung

| Bereich | Beschreibung |
| --- | --- |
| Hersteller und Dienstmodell | Virtual Network, Azure Firewall mit Firewall Policy und IP Groups, ExpressRoute Direct mit Circuit und Gateway, Application Gateway mit Web Application Firewall, Load Balancer, Private Link mit Private Endpoints, Azure DNS und DNS Private Resolver sind von Microsoft betriebene, in Azure integrierte Dienste. Der physische Anschluss der hybriden Anbindung wird gemeinsam mit einem Rechenzentrumsbetreiber und einem Netzanbieter erbracht |
| Compliance und Drittparteien | Für ISO/IEC 27001, 27017, 27018 und BSI C5 ist der konkrete Geltungsbereich des Herstellernachweises maßgeblich. Die Bewertung von Hersteller, Unterauftragnehmern und Ausstieg erfolgt über die zentralen Verfahren der Bank. Für die hybride Anbindung ist zusätzlich der Nachweis des Netzanbieters und des Rechenzentrumsbetreibers zu führen |
| Datenstandort | Die Netzwerkkomponenten sind standortgebundene Ressourcen und halten ihre Konfiguration an ihrem Standort. Private Namenszonen und der Adressplan sind mandantenweite beziehungsweise übergreifende Informationen. Der Verkehr selbst verlässt die Plattform nur über die hybride Anbindung und über die Veröffentlichungsstrecke |
| Datenarten | Konfigurationsdaten wie Adressräume, Regeln, Routen und Anbindungsbeziehungen. Betriebsdaten wie Flussdaten, Protokolle der Filterung, Namensanfragen, Zugriffs- und Abwehrprotokolle der Veröffentlichungsstrecke sowie Metriken. Fachliche Nutzdaten werden durchgeleitet und nicht gespeichert |
| Personenbezug | Flussdaten, Protokolle der Filterung, Namensanfragen und Zugriffsprotokolle enthalten Quelladressen, Zieladressen, Gerätenamen, aufgerufene Namen und Kennungen von Benutzeragenten. Die Dienste speichern diese Werte im Klartext |
| Ausstieg und Übertragbarkeit | Adressplan, Zonenschnitt und Kommunikationsmatrix sind herstellerunabhängig dokumentiert und übertragbar. Das zentrale Regelwerk, die Abwehrrichtlinien, die Verknüpfungen der privaten Anbindung und die privaten Namenszonen sind plattformspezifisch und erfordern einen eigenen Migrationspfad. Die hybride Anbindung ist an Standort und Anbieter gebunden |

### 4.2 Kosten und Kapazität

| Kostentreiber | Bedeutung |
| --- | --- |
| Zentrale Firewall | Betriebsstunden der Instanz und verarbeitetes Datenvolumen. Der dominierende Faktor der Familie. Eine höhere Leistungsstufe erhöht den Stundensatz deutlich |
| Hybride Anbindung | Anschluss, Leitung und Datenvolumen. Der Anschluss wird unabhängig von der Auslastung berechnet, eine zweite Leitung erhöht die Grundkosten |
| Veröffentlichungsstrecke | Betriebsstunden und Kapazitätseinheiten je Zugangspunkt. Eine gemeinsam genutzte Strecke ist deutlich günstiger als eine Strecke je Workload, bindet aber die Workloads aneinander |
| Datentransfer über Anbindungen | Jede Richtung wird berechnet. Der erzwungene Pfad über die zentrale Firewall erzeugt diesen Transfer zweimal je Verbindung zwischen zwei Zonen |
| Private Endpunkte | Jeder Endpunkt wird je Stunde und nach Datenvolumen berechnet. Mit der Zahl der privat angebundenen Dienste wächst dieser Posten linear |
| Protokollvolumen | Die Protokolle der Filterung und die Flussdaten gehören zu den volumenstärksten Quellen der Plattform. Die Kosten entstehen in Familie 13 Monitoring & Observability, Abschnitt 1.6 Aufbewahrung und Tabellenpläne und werden dort über Tabellenplan und Filterung gesteuert |
| Schutz gegen Überlastungsangriffe | Der adressbezogene Schutz wird je Adresse berechnet, der netzweite Schutz als Festbetrag je Mandant mit einer enthaltenen Zahl geschützter Netze. Ab einer bestimmten Zahl öffentlicher Adressen ist der netzweite Schutz günstiger |
| Öffentliche Adressen und Namenszonen | Eine öffentliche Adresse wird je Adresse berechnet, eine Namenszone je Zone und nach Abfragevolumen. Ein umfangreiches Zonenportfolio erzeugt einen eigenständigen, dauerhaften Posten |
| Interne Lastverteiler | Regelzahl und verarbeitete Daten. Gegenüber den übrigen Posten nachrangig |

## 5. Noch offene Produktfestlegungen

Vorbemerkung: Dieser Abschnitt hat zwei Teile. Zuerst stehen die Entscheidungen, ohne die der Brief IT-CT auf nicht abgestimmte Leistungen verpflichtet. Danach folgt der Abgleich mit dem Bestand.

Der Abgleich hat drei Befunde, die für die Freigabe maßgeblich sind. Die Makroebene der Architektur erfüllt die Sollwerte dieses Briefs weitgehend und belegbar, nämlich keine unmittelbare Verbindung zweier Netzwerkzonen, ein durchgesetzter Pfad über die zentrale Firewall, eine durchgängig private Anbindung der Plattformdienste und keine öffentliche Adresse an einer produktiven Ressource. Die Mikroebene innerhalb einer Zone ist dagegen nicht umgesetzt, weil 152 von 168 Netzwerksicherheitsgruppen keine eigenen Regeln führen und keine Flussdaten erhoben werden, womit die Regeln auch nicht herleitbar sind. Und von den achtzehn Signalen aus Abschnitt 1.11 sind vier umgesetzt, während vierzehn bestehende Alarmregeln auf eine Metrik zielen, die ohne den nicht vorhandenen netzweiten Schutz nicht befüllt wird. Vor der Freigabe ist deshalb zu entscheiden, ob der Brief als Zielbild veröffentlicht wird oder erst nach der Herstellung der Sichtbarkeit innerhalb der Zonen und der Einrichtung der fehlenden Signale.

### 5.1 Zu entscheidende Festlegungen

| Entscheidung | Verbleibende Festlegung | Zuständig |
| --- | --- | --- |
| Betriebsmodell | Das Zuständigkeitsmodell aus Abschnitt 3.1 entscheiden und mit SO-SEC abstimmen. Daran hängt insbesondere, wer die Regeln der Netzwerksicherheitsgruppen herleitet, pflegt und überprüft. Die übrigen Abschnitte dieses Briefs sind auf das vorgeschlagene Modell hin formuliert | IT-CT |
| Schutzprofil | Die Einstufung T2 · I3 · A2 · V3 · D1 im Verfahren der Schutzbedarfsfeststellung nach Abschnitt 6 bestätigen und die tolerierbare Ausfallzeit je Komponente benennen. Für die Konnektivitätszone, die Filterung, die Namensauflösung und die hybride Anbindung ist sie maßgeblich für die Entscheidung über die Redundanz | IT-CT |
| Segmentierung innerhalb der Zone | Zu NET-24 den plattformseitigen Ausgangsregelsatz je Funktionsgruppe festlegen und entscheiden, ob er verbindlich ausgerollt oder als Vorlage angeboten wird. Die Umsetzungsdokumentation der Cloud Controls sagt zu, dass die Plattform eine Netzwerksicherheitsgruppe mit Standardregeln bereitstellt. Diese Zusage ist heute nicht erfüllt, und entweder der Regelsatz oder die Zusage ist anzupassen | IT-CT |
| Flussdaten | Zu NET-96 über die flächendeckende Erhebung entscheiden, einschließlich Umfang, Ziel, Aufbewahrung, Tabellenplan und Auswertungsform. Ohne diese Entscheidung bleiben die Regeln der Segmentierung nicht herleitbar, der Verkehr innerhalb einer Zone unsichtbar und der Nachweis der Wirksamkeit nicht führbar. Die Entscheidung ist zugleich eine Kosten- und Volumenfrage | IT-CT |
| Leistungsstufe der Filterung | Zu NET-34 über die Einführung von Angriffserkennung, Angriffsabwehr und der Prüfung verschlüsselter Verbindungen entscheiden. Die heutige Stufe bietet beides nicht. Ohne diese Entscheidung bleibt die Perimeterprüfung auf Adresse, Port und den beim Verbindungsaufbau übermittelten Namen beschränkt | IT-CT |
| Umgang mit Bedrohungsdaten | Zu NET-35 entscheiden, ob die Auswertung von der reinen Protokollierung auf Blockieren umgestellt wird. Das ist eine einzelne Einstellung ohne Stufenwechsel und ohne zusätzliche Kosten | IT-CT |
| Redundanz der hybriden Anbindung | Zu NET-49 über einen zweiten Pfad entscheiden, also über eine zweite Leitung, einen zweiten Anschluss an einem zweiten Standort oder eine bewusst dokumentierte Risikoübernahme. Auf dem vorhandenen Anschluss ist nur ein Zehntel der Anschlussbandbreite als Leitung belegt, die Kapazität für eine zweite Leitung ist also vorhanden. Die Entscheidung ist für die Bewertung der digitalen operationalen Resilienz maßgeblich und mit IT-OPS-PCN zu treffen | IT-CT |
| Zweite Konnektivitätszone | Entscheiden, ob eine zweite Konnektivitätszone an einem zweiten Standort vorbereitet wird. Heute trennt eine Störung des einen Standorts die gesamte Plattform vom Unternehmensnetz, auch die Workloads an den anderen beiden Standorten | IT-CT |
| Schutz gegen Überlastungsangriffe | Zu NET-89 entscheiden, ob der netzweite Schutz beschafft wird oder der adressbezogene Schutz fortgeführt wird. Davon hängt ab, ob die vierzehn vorhandenen Alarmregeln auf die netzbezogene Angriffsmetrik überhaupt auslösen können. Die bestehende Richtlinienausnahme ist entsprechend zu präzisieren oder zurückzunehmen | IT-CT |
| Administrationspfad | Entscheiden, über welchen Pfad der interaktive administrative Zugriff auf Systeme der Plattform erfolgt. In der Konnektivitätszone bestehen drei für einen verwalteten Sprungdienst vorgesehene Subnetze ohne Instanz, und der Pfad läuft faktisch über Sprungsysteme und die Tresorlösung in den geteilten Diensten. Der Sollpfad ist zu benennen und die ungenutzten Subnetze sind aufzulösen oder zu befüllen | IT-CT |
| Adressverwaltung | Zu NET-05 entscheiden, ob ein Werkzeug zur Adressverwaltung eingeführt wird. Eine technische Prüfung auf Überlappung besteht nicht, und elf Zonen führen bereits mehrere nicht zusammenhängende Adressräume. Mit der Zahl der Landing Zones wächst das Risiko einer Fehlvergabe | IT-CT |
| Prioritätsbänder | Zu NET-39 die Vergabe der Prioritätsbänder festlegen und sicherstellen, dass die plattformweite Regelgruppe vor allen Regelgruppen der Landing Zones ausgewertet wird. Heute liegt eine Regelgruppe einer Landing Zone vor der plattformweiten Gruppe | IT-CT |
| Überprüfung des Regelwerks | Zu NET-44 den Turnus und das Verfahren für die Überprüfung von Regeln, Adressobjekten und Abwehrrichtlinien festlegen, einschließlich der Behandlung von Regeln ohne Treffer und der Rücknahme leerer Regelgruppen | IT-CT |
| Befristung von Freigaben und Ausnahmen | Zu NET-42 und NET-70 die Befristung technisch verankern. Keine der 53 Richtlinienausnahmen trägt heute ein Ablaufdatum, und 52 von ihnen sind ohne Behebungsplan geführt. Ohne Fristen ist ein Ausnahmeverfahren nicht belastbar, und die Abweichungen dieses Briefs sind nicht nachverfolgbar | IT-CT |
| Einheitliche Fassung der Regelsätze | Zu NET-82 entscheiden, auf welche Fassung des herstellergepflegten Regelsatzes und des Regelsatzes zur Erkennung automatisierter Zugriffe vereinheitlicht wird, und das Verfahren für die Übernahme einer neuen Fassung festlegen. Heute laufen zwei Fassungen des einen und zwei des anderen Regelsatzes parallel | IT-CT |
| Protokollierende Abwehrrichtlinien | Zu NET-81 für die Richtlinien im protokollierenden Modus entscheiden, ob sie in den abwehrenden Modus wechseln oder als dauerhafte Ausnahme mit Begründung und Frist geführt werden. Die bestehende Begründung verweist auf eine interne Nutzung, was den Schutzbedarf des veröffentlichten Zugangs nicht aufhebt | IT-CT |
| Abwehrrichtlinien ohne Zuordnung | Zu NET-86 für die acht Richtlinien ohne Zuordnung entscheiden, ob sie zurückgenommen oder einem Zugang zugeordnet werden, und den Turnus für die Erkennung festlegen. Vier von ihnen stehen zugleich im protokollierenden Modus und erzeugen damit den Anschein einer Kontrolle, ohne Verkehr zu prüfen | IT-CT |
| Unverschlüsselte Zugänge | Zu NET-76 je unverschlüsseltem Zugang bestätigen, dass er allein der Weiterleitung auf den verschlüsselten Zugang dient, und die verbleibenden Fälle umstellen. Dasselbe gilt zu NET-77 für die unverschlüsselten Verbindungen zu angebotenen Anwendungen | IT-CT |
| Zertifikatsüberwachung | Zu NET-80 die Vorwarnzeit für den Ablauf der eingesetzten Zertifikate festlegen und das Signal einrichten. Ein solches Signal besteht heute nicht, und ein abgelaufenes Zertifikat führt unmittelbar zum Ausfall eines veröffentlichten Zugangs | IT-CT |
| Öffentliches Zonenportfolio | Zu NET-59 und NET-60 das Portfolio der 166 öffentlichen Namenszonen bewerten, je Zone einen fachlichen Verantwortlichen benennen und den Turnus für den Abgleich der Einträge gegen vorhandene Ziele festlegen. Die Zonen tragen 8611 Einträge, und ein verwaister Eintrag ist der verbreitetste Weg zur Übernahme eines Namens durch einen Dritten | IT-CT |
| Dienstendpunkte | Zu NET-27 entscheiden, ob Dienstendpunkte auf Subnetzebene vollständig entfallen, und für die 24 Subnetze mit Dienstendpunkten den Umstellungsweg auf private Endpunkte festlegen. Die bestehende Ausnahme ist mit dem Abbau der alten Kubernetes-Plattform verknüpft und entsprechend zu befristen | IT-CT |
| Regeln an Netzschnittstellen | Zu NET-28 und NET-29 für die zwölf Netzwerksicherheitsgruppen an Netzschnittstellen entscheiden, ob sie auf Subnetzebene überführt werden, und die verbleibenden Fälle begründet dokumentieren | IT-CT |
| Wirkungslose Netzwerksicherheitsgruppen | Zu NET-31 für die eine Gruppe ohne jede Zuordnung entscheiden, ob sie zurückgenommen wird, und den Turnus für die Erkennung festlegen | IT-CT |
| Isolierte Umgebungen | Zu NET-12 den Geltungsbereich dieses Briefs für Erprobungs- und Schulungsumgebungen festlegen. Die Netzwerkzone `vnet-lz-xaversu-vnet01-dev-gwc` belegt heute einen Block aus dem produktiven Adressplan, ist nicht an die Konnektivitätszone angebunden, trägt eine Routentabelle ohne jede Route und verweist dennoch auf den zentralen Auflösungspfad, womit ihre Namensauflösung nicht funktionsfähig ist. Dieselbe Umgebung trägt einen offenen Widerspruch in Familie 04 Secrets, Key & Certificate Management, Abschnitt 5.1 Zu entscheidende Festlegungen und ist gemeinsam zu klären | IT-CT |
| Private Endpunkte im Fehlerzustand | Zu NET-64 die beiden privaten Endpunkte für Container-App-Umgebungen in Sweden Central klären, die im Fehlerzustand stehen. Ohne sie erfolgt der Zugriff auf diese Umgebungen nicht privat | IT-CT |
| Signale dieser Familie | Die vierzehn fehlenden Signale aus Abschnitt 1.11 einrichten, insbesondere die Signale auf den Rückfall eines Härtungssollwerts, auf das Entstehen eines nicht vorgesehenen Pfads und auf eine Änderung an Regelwerk, Topologie und Namenszonen. Der schwerwiegendste stille Fehlerfall dieser Familie, nämlich die entfernte Standardroute, hat heute kein Signal | IT-CT |
| Schwellenwerte | Die Schwellenwerte für die Auslastung der hybriden Anbindung, die Kapazität der Veröffentlichungsstrecke, die Häufung von Abwehrtreffern und die Trefferzähler der Filterung festlegen. Die bestehenden Trefferzähler-Alarmregeln arbeiten ohne hergeleitete Vergleichsgrundlage | IT-CT |
| Metrikerhebung | Zu NET-98 entscheiden, welche Metriken der Netzwerkkomponenten über den Metrikspeicher hinaus in die Protokollablage geschrieben werden. Heute ist die Metrikerhebung in keiner Diagnoseeinstellung der Netzwerkebene aktiviert | IT-CT |
| Protokollierung der hybriden Anbindung | Zu NET-95 die Diagnoseeinstellungen für Anschluss und Leitung einrichten. Beide tragen heute keine, womit über Zustand und Auslastung der Strecke keine Protokollhistorie entsteht | IT-CT |
| Trennung der Protokollziele | Zu NET-101 das Protokollziel je Umgebungsstufe festlegen. Heute schreibt die Veröffentlichungsstrecke der Testumgebung in den Arbeitsbereich der produktiven Umgebungsstufe | IT-CT |
| Isolationsverfahren | Das Verfahren für die netzwerkseitige Isolierung einer Netzwerkzone im Sicherheitsvorfall festlegen, einschließlich auslösender Rolle, Hebel, Reihenfolge und Wiederanlauf. Die Hebel bestehen technisch, nämlich Anbindung, Routentabelle und eigene Regelgruppe, das Verfahren und die Rechtezuordnung sind nicht festgelegt. Die Anordnung liegt bei SO-SEC und ist in Familie 16 Security Services, Abschnitt 3 Zuständigkeiten und Beiträge zu regeln | IT-CT |
| Wiederanlauferprobung | Zu Abschnitt 2.3 den Turnus und den Umfang der Erprobung des Wiederanlaufs aus der versionierten Konfiguration festlegen. Eine Erprobung ist nicht nachgewiesen, und die Planungswerte in Abschnitt 2.3 sind deshalb hergeleitet und nicht gemessen | IT-CT |
| Nachweis des erzwungenen Pfads | Zu NET-20 das Verfahren festlegen, mit dem die effektiven Routen je Subnetz und die Wirksamkeit des Zwangspfads gemessen und berichtet werden. Die Definition der Routentabellen allein ist kein Nachweis | IT-CT |
| Erhebung auf die nicht abgedeckten Gegenstände ausweiten | Die Erhebung vom 07.12.2026 deckt elf Gegenstände der Ressourcenebene ab. Dreizehn weitere stehen weiterhin auf dem Stand vom 04.12.2026, darunter der Regelinhalt des zentralen Regelwerks, die hybride Anbindung, der Auflösungsdienst, die Flussdatenerhebung, die Alarmregeln und die Richtlinienausnahmen. Die Erhebung ist auf diese Gegenstände auszuweiten, damit Abschnitt 5.2 künftig einen einzigen Stichtag trägt | IT-CT |
| Durchsetzungsort je Sollwert | Für jeden Sollwert dieses Briefs festlegen, ob er über ein Repository, über eine zentrale Leitplanke, über ein Verfahren oder derzeit nicht durchgesetzt wird, siehe Anhang | IT-CT |
| Kennzahlen der Netzwerkebene | Die Kennzahlen für die Steuerung des Service festlegen, mit Definition, Quelle, Ausgangswert und Zielwert. Sie betreffen die Abdeckung der Segmentierung, den Anteil der Zonen mit vollständigem Zwangspfad, das Alter und die Trefferquote der Regeln, den Anteil der abwehrend betriebenen Veröffentlichungen, die Zahl der unbefristeten Ausnahmen und die Auslastung der hybriden Anbindung | IT-CT |

### 5.2 Abgleich mit dem Bestand

Grundlage ist eine Erhebung über Azure Resource Graph mit Stichtag 07.12.2026 aus elf Abfragen, nämlich über die virtuellen Netze mit ihren Subnetzen und Anbindungen, die Netzwerksicherheitsgruppen mit ihren eigenen Regeln, die privaten Endpunkte, die Routentabellen, die zentrale Firewall mit ihrer Richtlinie, die Zugangspunkte der Veröffentlichungsstrecke, die Abwehrrichtlinien, die privaten Namenszonen mit ihren Verknüpfungen und die öffentlichen Namenszonen. Jede Abfrage ist über den Vergleich der gelieferten mit der gemeldeten Satzzahl und das Fehlen einer Fortsetzungsmarke als vollständig belegt.

Dreizehn Gegenstände deckt diese Erhebung nicht ab, nämlich den Regelinhalt des zentralen Regelwerks, die hybride Anbindung, den zentralen Auflösungsdienst, die Dienstendpunkte und Delegationen der Subnetze, die Netzwerkrichtlinien für private Endpunkte, die öffentlichen Adressen, die internen Lastverteiler, die Zertifikate und Backend-Einstellungen der Veröffentlichungsstrecke, die Flussdatenerhebung, die Diagnoseeinstellungen, die Alarmregeln, die Richtlinienzuweisungen und die Richtlinienausnahmen. Für sie gilt der Stichtag 04.12.2026 aus Resource-Graph- und Verwaltungsabfragen. Jede Tabelle nennt ihren Stichtag, und jeder Befund, der vom Stichtag seiner Tabelle abweicht, trägt den Stand im Befund selbst. Die Ausweitung der Erhebung steht als offener Punkt in Abschnitt 5.1.

#### Topologie, Adressierung und Routing

Stichtag dieser Tabelle ist der 07.12.2026, soweit im Befund nichts anderes steht.

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| Bestandsumfang | 52 virtuelle Netze mit 164 Subnetzen und 92 Anbindungseinträgen, die 46 beidseitige Verbindungen bilden. Die Verteilung über die Standorte mit 35, 12 und 5 steht auf dem Stand vom 04.12.2026 | Keine Maßnahme |
| Sterntopologie | Die Konnektivitätszone ist mit 46 der 52 virtuellen Netze verbunden. Jede dieser Anbindungen erlaubt den Gateway-Durchgriff und lässt weitergeleiteten Verkehr durch, und jede Gegenseite nutzt das Gateway der Konnektivitätszone. Eine unmittelbare Verbindung zweier Netzwerkzonen besteht nicht | Keine Maßnahme, der Bestand entspricht NET-01 und NET-03 |
| Zustand der Anbindungen | Alle 46 Verbindungen stehen im Zustand Verbunden. Der Abgleichstand ist in dieser Erhebung nicht erfasst, und Verbunden belegt ihn nicht. Auf dem Stand vom 04.12.2026 steht eine Anbindung nicht im synchronen Zustand, nämlich die der Entwicklungsumgebung von kpdi in Sweden Central | Den Abgleich auslösen und die Ursache klären, weil eine Änderung an der Konnektivitätszone in dieser Zone sonst nicht wirksam wird |
| Nicht angebundene Netze | 5 der 52 virtuellen Netze tragen keine Anbindung. Vier liegen in der Ressourcengruppe `azure_test1` und nutzen Adressräume außerhalb des Unternehmensplans. Das fünfte, `vnet-lz-xaversu-vnet01-dev-gwc`, folgt dem Namensschema der Landing-Zone-Netze und trägt dennoch keine Anbindung | Den Geltungsbereich entscheiden, siehe Abschnitt 5.1 |
| Adressplan | Die produktiven Zonen liegen im zusammenhängenden Unternehmensblock. Auf dem Stand vom 04.12.2026 führen 11 Zonen mehrere nicht zusammenhängende Adressräume, davon drei Zonen mit vier Räumen, und `vnet-lz-xaversu-vnet01-dev-gwc` belegt einen Block aus dem produktiven Plan | Bei der nächsten Erweiterung zusammenhängend vergeben und die Adressverwaltung entscheiden, siehe Abschnitt 5.1 |
| Weitergabe gelernter Routen | 48 der 50 Routentabellen haben die Weitergabe abgeschaltet. Aktiv ist sie allein bei den beiden Routentabellen der Konnektivitätszone, was für das Subnetz der Firewall und das Gateway-Subnetz erforderlich ist | Keine Maßnahme, der Bestand entspricht NET-15 |
| Standardroute auf die zentrale Firewall | 48 der 50 Routentabellen tragen eine Standardroute, davon 45 auf die private Adresse der zentralen Firewall. Die 3 übrigen zeigen unmittelbar ins Internet und gehören zum Subnetz der Firewall selbst und zu den beiden Subnetzen der Veröffentlichungsstrecke | Keine Maßnahme, der Bestand entspricht NET-14 und der Ausnahme nach NET-19 |
| Routentabellen ohne Standardroute | 2 Tabellen tragen keine Standardroute. `rt-lz-conn-gateway-prod-gwc` führt 66 einzelne Routen zu Adressräumen der angebundenen Zonen. `rt-lz-xaversu-default-dev-gwc` führt überhaupt keine Route | Für die Gateway-Tabelle bestätigen, dass die 66 Einzelrouten den Rückweg nach NET-16 vollständig abdecken. Die leere Tabelle mit der Entscheidung zur Zone auflösen |
| Abdeckung mit Routentabellen | 158 der 164 Subnetze tragen eine Routentabelle. Von den 6 ohne sind drei für einen verwalteten Sprungdienst vorgesehene Subnetze und das Subnetz der Firewall, die beiden übrigen sind gewöhnliche Subnetze in den isolierten Testnetzen | Für die Subnetze der Konnektivitätszone bestätigen, dass die Ausnahme erforderlich ist. Die beiden Testsubnetze mit der Entscheidung zu NET-12 auflösen |
| Mehrfachabweichung einer Zone | `vnet-lz-xaversu-vnet01-dev-gwc` weicht an drei Stellen gleichzeitig ab, nämlich keine Anbindung an die Konnektivitätszone, keine Standardroute und eine Routentabelle ohne jede Route, bei gleichzeitig auf die zentrale Firewall gerichteter Namensauflösung. Die Konfiguration zeigt damit eine beabsichtigte, netzwerktechnisch aber nicht hergestellte Anbindung | Gemeinsam mit dem Widerspruch zum Tresor derselben Umgebung in Familie 04 Secrets, Key & Certificate Management, Abschnitt 5.1 Zu entscheidende Festlegungen klären |
| Effektive Routen | Nicht belegt, zu prüfen. Ein Nachweis über die effektiven Routen je Subnetz oder Netzschnittstelle liegt nicht vor, weil er über das Ressourceninventar nicht erhebbar ist und eine eigene Messung je Netzschnittstelle voraussetzt | Das Messverfahren festlegen, siehe Abschnitt 5.1. NET-20 ist nicht nachgewiesen |

#### Segmentierung und Sichtbarkeit

Stichtag dieser Tabelle ist der 07.12.2026, soweit im Befund nichts anderes steht.

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| Abdeckung mit Netzwerksicherheitsgruppen | 156 der 164 Subnetze tragen eine Netzwerksicherheitsgruppe. Von den 8 ohne betreffen 6 Subnetztypen, für die der Hersteller keine Gruppe vorsieht, nämlich viermal ein Subnetz für den verwalteten Sprungdienst, einmal das Subnetz der Firewall und einmal das Gateway-Subnetz. Die beiden übrigen sind gewöhnliche Subnetze in den isolierten Testnetzen und tragen keine erkennbare Ausnahmebegründung | Die beiden Testsubnetze mit der Entscheidung zu NET-12 auflösen. An der übrigen Abdeckung keine Maßnahme |
| Regelinhalt | 152 der 168 Netzwerksicherheitsgruppen tragen keine eigene Regel und bestehen allein aus den sechs Standardregeln des Herstellers. Sie lassen damit den gesamten Verkehr innerhalb des Adressraums der Zone zu | Den Ausgangsregelsatz entscheiden und ausrollen, siehe Abschnitt 5.1. NET-23 ist im Bestand nicht erfüllt |
| Eigene Regeln | 16 der 168 Gruppen tragen eigene Regeln, mehrheitlich für die Plattformen KPDI und Databricks mit je zwei bis fünf Regeln sowie für die beiden Subnetze der Veröffentlichungsstrecke | Keine Maßnahme an diesen 16 |
| Offene eingehende Freigaben | 4 eingehende Freigaben tragen eine offene Quelle oder ein offenes Ziel, alle vier an den beiden Gruppen der Subnetze der Veröffentlichungsstrecke. Je Gruppe öffnet eine Regel den vom Hersteller für die Verwaltung vorgeschriebenen Portbereich, je Gruppe erlaubt eine weitere Regel den öffentlichen Zugangsverkehr ohne Porteinschränkung. Keine der 168 Gruppen trägt eine eingehende Freigabe mit der Quelle ausdrücklich Internet | Die Regel für den öffentlichen Zugangsverkehr gegen NET-85 prüfen und auf die benötigten Ports einschränken |
| Wirkungslose Gruppen | Eine Netzwerksicherheitsgruppe, `basicNsgsl-nic-vm2` in der Ressourcengruppe `azure_test1`, trägt weder ein Subnetz noch eine Netzschnittstelle und wirkt damit auf keine Ressource. Der Befund ist gegen die Rohantwort des Dienstes kontrolliert | Die Gruppe zurücknehmen und den Erkennungsturnus festlegen, siehe Abschnitt 5.1. NET-31 ist nicht erfüllt |
| Regeln an Netzschnittstellen | Auf dem Stand vom 04.12.2026 sind 12 Gruppen einer Netzschnittstelle statt einem Subnetz zugeordnet. Die Erhebung vom 07.12.2026 prüft die Zuordnung zu Netzschnittstellen nur für den Einzelfall der wirkungslosen Gruppe und zählt die übrigen nicht | Überführung oder begründete Dokumentation entscheiden, siehe Abschnitt 5.1 |
| Flussdaten | Auf dem Stand vom 04.12.2026 besteht keine Ressource zur Flussprotokollierung. 46 Beobachterinstanzen sind vorhanden, erheben aber keine Flussdaten | Die Erhebung entscheiden, siehe Abschnitt 5.1. Ohne sie ist der Verkehr innerhalb der 52 Netze unsichtbar und NET-96 nicht erfüllt |
| Netzwerkrichtlinien für private Endpunkte | Auf dem Stand vom 04.12.2026 lassen 159 der 164 Subnetze Netzwerksicherheitsgruppen und Routentabellen auf private Endpunkte wirken. Die 5 Ausnahmen liegen in einer Erprobungsumgebung | Keine Maßnahme |
| Dienstendpunkte | Auf dem Stand vom 04.12.2026 führen 24 Subnetze Dienstendpunkte. Eine unbefristete Richtlinienausnahme deckt dies für die alte Kubernetes-Plattform mit dem Hinweis auf deren Abbau | Den Umstellungsweg festlegen und die Ausnahme befristen, siehe Abschnitt 5.1. NET-27 ist nicht erfüllt |
| Delegationen | Auf dem Stand vom 04.12.2026 sind 43 Subnetze an Plattformdienste delegiert | Keine Maßnahme |
| Öffentliche Adressen an Arbeitslasten | Auf dem Stand vom 04.12.2026 bestehen 6 öffentliche Adressen im gesamten Mandanten, alle statisch. Vier gehören zur zentralen Firewall, zu den beiden Zugangspunkten der Veröffentlichungsstrecke und zum Gateway der hybriden Anbindung. Die beiden übrigen liegen in einer Erprobungsumgebung, eine davon ohne Zuordnung. Kein produktives System trägt eine öffentliche Adresse | Die nicht zugeordnete Adresse entfernen. An NET-88 im Übrigen keine Maßnahme |
| Schutz der Netze gegen Überlastungsangriffe | Alle 52 virtuellen Netze haben den Schutz der Stufe Standard abgeschaltet. Das bestätigt den Befund zum fehlenden netzweiten Schutz auf der Ebene des einzelnen Netzes | Gemeinsam mit der Entscheidung zu NET-89 auflösen |

#### Zentrale Verkehrsfilterung

Stichtag dieser Tabelle ist der 07.12.2026, soweit im Befund nichts anderes steht. Der Regelinhalt der Richtlinie ist über das Ressourceninventar nicht erhebbar, weil die Regeln in einer eigenen Teilressource je Regelgruppe liegen.

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| Instanz | Eine zentrale Firewall in der Konnektivitätszone mit einer zugeordneten Richtlinie. Auf dem Stand vom 04.12.2026 ist sie über die Verfügbarkeitszonen 1 bis 3 verteilt | Keine Maßnahme, der Bestand entspricht NET-32 |
| Leistungsstufe | Instanz und Richtlinie laufen übereinstimmend in der Stufe Standard, die Angriffserkennung, Angriffsabwehr und die Prüfung verschlüsselter Verbindungen nicht umfasst | Über die Stufe entscheiden, siehe Abschnitt 5.1. NET-34 ist nicht erfüllt |
| Bedrohungsdaten | Der Bedrohungsdatenmodus steht bei Instanz und Richtlinie übereinstimmend auf Melden. Ein Treffer gegen die Bedrohungsdatenbank wird protokolliert und nicht blockiert | Auf Blockieren umstellen, siehe Abschnitt 5.1. NET-35 ist nicht erfüllt |
| Grundhaltung und Regelwerk | Die Richtlinie trägt 21 Regelgruppen. Der Regelinhalt ist in dieser Erhebung nicht erfasst. Auf dem Stand vom 04.12.2026 enthalten diese Gruppen 97 Regelsammlungen mit 222 Regeln, davon 183 auf Adress- und Portebene und 39 auf Namensebene, ausnahmslos Freigaben vor der abschließenden Sperre, und keine Regel zur eingehenden Übersetzung | Keine Maßnahme an der Grundhaltung, der Bestand entspricht NET-33 und NET-43 |
| Adressobjekte | Auf dem Stand vom 04.12.2026 bestehen 126 Adressobjekte, und keine Regel verwendet einen Platzhalter als Quelle oder Ziel | Keine Maßnahme, der Bestand entspricht NET-36 |
| Prioritätsbänder | Auf dem Stand vom 04.12.2026 liegt eine Regelgruppe einer Landing Zone auf dem Prioritätswert 1900 und wird damit vor der plattformweiten Gruppe auf dem Wert 10000 ausgewertet | Die Priorität dieser Gruppe in ihr Band verschieben, siehe Abschnitt 5.1. NET-39 ist nicht erfüllt |
| Leere Regelgruppen | Auf dem Stand vom 04.12.2026 sind 4 Regelgruppen leer, darunter eine für befristete Maßnahmen und eine für die Schulungsumgebung | Im Rahmen der Überprüfung nach NET-44 bewerten und zurücknehmen |
| Namensauflösung an der Firewall | Die Richtlinie hat den Namensauflösungsdienst aktiv, und 47 der 52 virtuellen Netze richten ihre Namensauflösung auf die private Adresse der Firewall. Die 5 Abweichungen sind die Konnektivitätszone selbst, die dem Standardpfad folgt, und die vier isolierten Testnetze | Keine Maßnahme, der Bestand entspricht NET-45 und NET-54 |
| Protokollierung der Filterung | Auf dem Stand vom 04.12.2026 führen zwei Diagnoseeinstellungen alle Protokollkategorien in ressourcenspezifischen Tabellen an den Arbeitsbereich der Verwaltung und an den Arbeitsbereich der Sicherheitsüberwachung. Die Metrikerhebung ist in beiden abgeschaltet | Die Metrikerhebung entscheiden, siehe Abschnitt 5.1 |
| Auswertung des Regelwerks | Auf dem Stand vom 04.12.2026 ist die Regelwerksanalyse der Richtlinie aktiv und schreibt mit einer Aufbewahrung von 30 Tagen in den Arbeitsbereich der Verwaltung | Die Aufbewahrung gegen den Turnus der Überprüfung nach NET-44 stellen |

#### Hybride Anbindung

Stichtag dieser Tabelle ist der 04.12.2026. Die Erhebung vom 07.12.2026 deckt die hybride Anbindung nicht ab.

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| Aufbau | Ein dedizierter Anschluss mit 10 Gbit/s am Standort Frankfurt, darauf eine Leitung mit 1 Gbit/s im verbrauchsabhängigen Tarif, ein privates Peering, terminiert durch ein Gateway in der Konnektivitätszone | Keine Maßnahme, der Bestand entspricht NET-46 und NET-47 |
| Redundanz | Die physischen Verbindungen des Anschlusses sind doppelt ausgelegt und beide aktiv. Anschluss, Standort, Leitung und Gateway bestehen jeweils einfach | Über den zweiten Pfad entscheiden, siehe Abschnitt 5.1. Auf dem Anschluss ist ein Zehntel der Bandbreite belegt. NET-49 ist nicht erfüllt |
| Verschlüsselung der Verbindungen | Beide physischen Verbindungen sind auf Verbindungsebene verschlüsselt. Der zugehörige Schlüssel liegt in dem Tresor `kv-core-erdirectsec-weu`, dessen öffentlicher Netzzugang über eine unbefristete Richtlinienausnahme offen gehalten wird. Die Erhebung vom 07.12.2026 bestätigt für diesen Tresor den aktiven öffentlichen Zugang, das Fehlen von Netzwerkregeln, das Fehlen eines privaten Endpunkts und die Verwendung von Zugriffsrichtlinien statt Rollen | Der Befund ist derselbe Sachverhalt wie in Familie 04 Secrets, Key & Certificate Management, Abschnitt 5.2 Abgleich mit dem Bestand und gemeinsam zu bereinigen. Die Ausnahme ist zu befristen |
| Nutzung des Gateways | Alle angebundenen Netzwerkzonen nutzen das Gateway der Konnektivitätszone über den Gateway-Durchgriff und führen kein eigenes | Keine Maßnahme, der Bestand entspricht NET-47 |
| Beschleunigter Pfad | Die Verbindung nutzt weder einen beschleunigten Pfad noch eine Umgehung des Gateways | Keine Maßnahme |
| Protokollierung | Das Gateway trägt eine über eine zentrale Leitplanke gesetzte Diagnoseeinstellung mit allen Protokollkategorien. Anschluss und Leitung tragen keine Diagnoseeinstellung | Die Diagnoseeinstellungen einrichten, siehe Abschnitt 5.1. NET-95 ist für diese Quelle nicht erfüllt |
| Überwachung | Vier Alarmregeln überwachen die Nachbarschaftsbeziehungen und den Durchsatz der Verbindung je Richtung. Alle vier tragen im Schweregradfeld des Dienstes den Wert 3 | Die vier Regeln der Empfängerklasse Sofortreaktion zuordnen, weil der Ausfall der Strecke in Abschnitt 1.11 dieser Klasse zugeordnet ist, und Schwellenwerte für die Auslastung ergänzen |

#### Namensauflösung

Stichtag dieser Tabelle ist der 07.12.2026, soweit im Befund nichts anderes steht.

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| Private Namenszonen | 91 private Namenszonen mit zusammen 102 Verknüpfungen zu virtuellen Netzen. Keine Zone trägt null Verknüpfungen, und die Summe des gemeldeten Verknüpfungszählers deckt sich mit der Zahl der tatsächlichen Verknüpfungsobjekte. 89 der 102 Verknüpfungen laufen auf die Konnektivitätszone, die übrigen 13 auf 12 einzelne Netzwerkzonen | Keine Maßnahme an der Verknüpfung, der Bestand entspricht NET-55 |
| Doppelte Zonennamen | Zwei Zonennamen bestehen doppelt als zwei getrennte Zonenressourcen in unterschiedlichen Ressourcengruppen beziehungsweise Abonnements, nämlich die Zonen für Databricks und für den Dateidienst | Die doppelten Zonen zurücknehmen, weil eine dezentrale Zone den zentralen Namen überdeckt und NET-55 widerspricht |
| Nicht funktionsfähiger Auflösungspfad | `vnet-lz-xaversu-vnet01-dev-gwc` richtet seine Namensauflösung auf die private Adresse der zentralen Firewall, kann diese ohne Anbindung an die Konnektivitätszone aber nicht erreichen | Gemeinsam mit der Entscheidung zur Zone auflösen, siehe Abschnitt 5.1 |
| Zentraler Auflösungsdienst | Auf dem Stand vom 04.12.2026 liegt der Auflösungsdienst in der Konnektivitätszone und ist verbunden. Der Weiterleitungsregelsatz ist über den ausgehenden Endpunkt an die Namensserver des Unternehmensnetzes angebunden und gibt vier interne Namensräume weiter | Die weitergeleiteten Namensräume dokumentieren, siehe NET-57 |
| Öffentliche Namenszonen | 166 öffentliche Namenszonen mit zusammen 8611 Einträgen. Jede Zone trägt mindestens drei Einträge, keine ist leer. Die Hauptzone trägt 641 Einträge, die Mehrzahl der übrigen zwischen 48 und 50, überwiegend Marken- und Namenssicherungen ohne aktiven Dienst dahinter | Das Portfolio bewerten, je Zone einen fachlichen Verantwortlichen benennen und den Abgleich gegen vorhandene Ziele einrichten, siehe Abschnitt 5.1. NET-59 ist nicht erfüllt |
| Art der Einträge | Nicht belegt, zu prüfen. Welche Art von Eintrag eine Zone im Einzelnen veröffentlicht, ist in dieser Erhebung nicht erfasst, weil es eine weitere Ressourcenebene je Zone voraussetzt. Erhoben ist allein die Zahl der Einträge je Zone | Mit der Bewertung des Portfolios erheben |
| Verwaiste Einträge | Nicht belegt, zu prüfen. Ein Verfahren zur Erkennung von Einträgen ohne Ziel besteht nicht, und ohne die Art der Einträge ist ein Abgleich gegen vorhandene Ziele nicht führbar | Das Verfahren einrichten, siehe Abschnitt 5.1. NET-60 ist nicht erfüllt |

#### Private Anbindung der Plattformdienste

Stichtag dieser Tabelle ist der 07.12.2026, soweit im Befund nichts anderes steht.

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| Umfang | 367 private Endpunkte über 22 beobachtete Zieltypen. Die größten Gruppen sind der Blobspeicher mit 113, der Tresor mit 100, der Dateidienst mit 27, das Speicherkonto allgemein mit 17 und die verwalteten Datenträger mit 16 | Keine Maßnahme am Umfang |
| Zustand der Endpunkte | 365 der 367 Endpunkte stehen im Zustand Erfolgreich. 2 stehen im Fehlerzustand, beide auf Container-App-Umgebungen ausgerichtet | Die beiden Endpunkte klären, siehe Abschnitt 5.1. Für diese beiden Umgebungen ist NET-64 nicht erfüllt |
| Durchsetzung | Auf dem Stand vom 04.12.2026 weist die Leitplanke zur Abschaltung öffentlicher Zugänge der Plattformdienste keine abweichende Ressource aus | Keine Maßnahme an der Durchsetzung |
| Ausnahmen | Auf dem Stand vom 04.12.2026 halten mehrere unbefristete Ausnahmen öffentliche Zugänge offen, darunter für den Tresor mit dem Schlüssel der Leitungsverschlüsselung, für Speicherkonten zur Verzeichnissynchronisation und für Dienste, die von externen Dienstleistern genutzt werden | Je Ausnahme die Herkunftsadressen einschränken, befristen und einen Behebungsplan hinterlegen, siehe NET-70 |
| Verknüpfung mit der Namensauflösung | Auf dem Stand vom 04.12.2026 tragen zwei private Endpunkte für Container-Umgebungen in Sweden Central keine Verknüpfung mit der zuständigen zentralen Namenszone | Die Verknüpfung nachziehen, weil der Dienstname dort nicht auf die private Adresse auflöst. NET-67 ist für diese beiden nicht erfüllt |
| Eigener Dienst zur privaten Anbindung | Auf dem Stand vom 04.12.2026 besteht kein eigener Dienst zur privaten Anbindung durch Dritte | Keine Maßnahme, der Bestand entspricht NET-72 |

#### Veröffentlichung und Lastverteilung

Stichtag dieser Tabelle ist der 07.12.2026, soweit im Befund nichts anderes steht.

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| Veröffentlichungsstrecke | Zwei Zugangspunkte in der Leistungsstufe mit Abwehrrichtlinie, beide mit Autoskalierung und beide mit einer eigenen Abwehrrichtlinie als Standardrichtlinie verknüpft. Der produktive Punkt führt 30 Zugänge, der Punkt der Testumgebung 19. Auf dem Stand vom 04.12.2026 liegen beide in einem eigenen Abonnement, sind über die Verfügbarkeitszonen 1 bis 3 verteilt und von den Netzen der angebotenen Anwendungen getrennt | Keine Maßnahme am Aufbau, der Bestand entspricht NET-73 bis NET-75 |
| Skalierung | Auf dem Stand vom 04.12.2026 skaliert die produktive Strecke von 1 bis 10 Kapazitätseinheiten, die Teststrecke von 0 bis 10 | Die untere Grenze der produktiven Strecke gegen die erwartete Lastspitze prüfen, siehe NET-75 |
| Verschlüsselung am Zugang | Auf dem Stand vom 04.12.2026 sind von den 30 produktiven Zugängen 16 verschlüsselt und 14 unverschlüsselt, von den 19 Zugängen der Testumgebung 10 verschlüsselt und 9 unverschlüsselt. Die Erhebung vom 07.12.2026 bestätigt die Zahl der Zugänge, erfasst aber ihr Protokoll nicht | Je unverschlüsseltem Zugang den Weiterleitungszweck bestätigen oder umstellen, siehe Abschnitt 5.1. NET-76 ist nicht durchgängig erfüllt |
| Verschlüsselung zur angebotenen Anwendung | Auf dem Stand vom 04.12.2026 führt die produktive Strecke 18 Backend-Einstellungen, davon 16 verschlüsselt und 2 unverschlüsselt. Die Teststrecke führt 10, alle verschlüsselt | Die beiden unverschlüsselten Verbindungen umstellen, siehe NET-77 |
| Verschlüsselungsvorgabe | Auf dem Stand vom 04.12.2026 verwenden beide Strecken dieselbe vorgegebene Richtlinie, die veraltete Protokollfassungen ausschließt | Keine Maßnahme, der Bestand entspricht NET-79 |
| Zertifikate | Auf dem Stand vom 04.12.2026 bestehen 13 Zertifikate auf der produktiven und 10 auf der Teststrecke, alle aus einem Tresor über eine zugewiesene Identität bezogen | Keine Maßnahme an der Herkunft, der Bestand entspricht NET-80 |
| Überwachung des Zertifikatsablaufs | Nicht belegt, zu prüfen. Die Ablaufdaten der eingesetzten Zertifikate sind über das Ressourceninventar nicht erhebbar. Auf dem Stand vom 04.12.2026 besteht keine Alarmregel auf den Ablauf eines Zertifikats | Die Vorwarnzeit festlegen und das Signal einrichten, siehe Abschnitt 5.1 |
| Schutzmodus der Abwehrrichtlinien | 27 Abwehrrichtlinien, davon 21 im abwehrenden und 6 im protokollierenden Modus. Keine ist über ihr eigenes Zustandsfeld abgeschaltet. Von den 6 im protokollierenden Modus sind 4 an keinen Zugang angehängt, die übrigen 2 an je zwei Zugänge der Testumgebung. Für den dadurch abgedeckten Verkehr wird ein Regelverstoß gemeldet und nicht abgewehrt | Die beiden wirksamen protokollierenden Richtlinien entscheiden, siehe Abschnitt 5.1. NET-81 ist für zwei Zugänge der Testumgebung nicht erfüllt |
| Richtlinien ohne Zuordnung | 8 der 27 Abwehrrichtlinien sind an keinen Zugang und keine Pfadregel angehängt und prüfen damit keinen Verkehr. Vier von ihnen stehen zugleich im protokollierenden Modus. Einer dieser Fälle ist gegen die Rohantwort des Dienstes kontrolliert | Die acht Richtlinien zurücknehmen oder zuordnen, siehe Abschnitt 5.1. NET-86 ist nicht erfüllt |
| Konformität des Schutzmodus | Auf dem Stand vom 04.12.2026 weist die Leitplanke zum Schutzmodus vier Richtlinien als abweichend aus. Zwei unbefristete Ausnahmen begründen dies mit einer internen Nutzung, was den Schutzbedarf des veröffentlichten Zugangs nicht aufhebt | Die Ausnahmen befristen und mit einem Behebungsplan versehen |
| Regelsätze | Die 27 Richtlinien verwenden den herstellergepflegten Regelsatz in der Fassung 2.1 auf 16 und 2.2 auf 11 Richtlinien sowie den Regelsatz zur Erkennung automatisierter Zugriffe in der Fassung 1.0 auf 25 und 1.1 auf 2 Richtlinien. Jede Richtlinie trägt mindestens einen Regelsatz | Auf je eine Fassung vereinheitlichen und das Übernahmeverfahren festlegen, siehe Abschnitt 5.1. NET-82 ist nicht erfüllt |
| Abweichungen von den Regelsätzen | Auf dem Stand vom 04.12.2026 tragen zwei Richtlinien je 17 Abschwächungen auf Regelgruppenebene und drei weitere je eine. Zwei Richtlinien führen Ausschlüsse | Je Abschwächung Begründung, Umfang und Frist dokumentieren, siehe NET-83 |
| Prüfung des Anfrageinhalts | Auf dem Stand vom 04.12.2026 ist die Prüfung des Anfragerumpfs auf allen 27 Richtlinien aktiv mit einer Obergrenze von 128 Kilobyte | Die Obergrenze gegen den fachlichen Bedarf bestätigen, siehe NET-84 |
| Protokollierung der Strecke | Auf dem Stand vom 04.12.2026 führen beide Strecken Zugriffs- und Abwehrprotokolle in ressourcenspezifischen Tabellen an den Arbeitsbereich der Sicherheitsüberwachung und zusätzlich alle Kategorien über eine zentrale Leitplanke in einen Arbeitsbereich. Die Teststrecke schreibt dabei in den Arbeitsbereich der produktiven Umgebungsstufe | Das Protokollziel je Umgebungsstufe trennen, siehe Abschnitt 5.1. NET-101 ist nicht erfüllt |
| Lastverteilung | Auf dem Stand vom 04.12.2026 bestehen 20 interne Lastverteiler, alle in der Standardstufe und alle ausschließlich intern angebunden | Keine Maßnahme, der Bestand entspricht NET-87 |
| Schutz gegen Überlastungsangriffe | Auf dem Stand vom 04.12.2026 tragen die vier Plattformadressen den adressbezogenen Schutz. Ein netzweiter Schutz besteht nicht, und die Erhebung vom 07.12.2026 bestätigt, dass kein virtuelles Netz ihn trägt. Eine Richtlinienausnahme begründet dies mit dem Verhältnis von Kosten und Nutzen | Über den netzweiten Schutz entscheiden, siehe Abschnitt 5.1. Der in der Ausnahme behauptete adressbezogene Schutz ist für die Plattformadressen belegt |

#### Alarmierung und Richtlinienkonformität

Stichtag dieser Tabelle ist der 04.12.2026. Die Erhebung vom 07.12.2026 deckt Alarmregeln, Diagnoseeinstellungen, Richtlinienzuweisungen und Richtlinienausnahmen nicht ab.

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| Regelbestand | 44 netzwerkbezogene Alarmregeln, alle aktiviert. Davon 13 auf der Veröffentlichungsstrecke, 14 auf der netzbezogenen Angriffsmetrik, 4 auf der zentralen Firewall, 4 auf der hybriden Anbindung, 2 auf den öffentlichen Adressen der Plattform und 7 auf Aktivitätsprotokoll und Hilfsressourcen einer Landing Zone | Keine Maßnahme am Bestand selbst |
| Abdeckung der Signale dieser Familie | Von den achtzehn Signalen aus Abschnitt 1.11 sind vier umgesetzt, nämlich der Ausfall der zentralen Firewall, der Ausfall eines veröffentlichten Zugangs, die Häufung von Abwehrtreffern und die Auslastung der Veröffentlichungsstrecke. Keine Regel überwacht den Rückfall eines Härtungssollwerts, das Entstehen eines nicht vorgesehenen Pfads, eine Änderung an Regelwerk, Topologie oder Namenszonen, den Ablauf eines Zertifikats oder den Ausfall der Namensauflösung | Die vierzehn fehlenden Signale einrichten, siehe Abschnitt 5.1 |
| Regeln ohne Datengrundlage | 14 der 44 Regeln zielen auf die netzbezogene Angriffsmetrik. Diese Metrik wird ohne netzweiten Schutz nicht befüllt, womit die Regeln nicht auslösen können | Gemeinsam mit der Entscheidung zu NET-89 auflösen. Bis dahin besteht kein Signal auf einen Überlastungsangriff |
| Einordnung der Regeln | Das Schweregradfeld des Dienstes ist über die Regeln hinweg uneinheitlich belegt. Die zentrale Firewall trägt den Zustandsalarm mit dem Wert 0 und drei Zählalarme mit dem Wert 3, die hybride Anbindung alle vier Regeln mit dem Wert 3, die Veröffentlichungsstrecke drei Regeln mit dem Wert 0, zwei mit 1 und acht mit 2 | Jede Regel einer der vier Empfängerklassen aus Abschnitt 1.11 zuordnen. Das Schweregradfeld des Dienstes ist eine Produkteigenschaft und ersetzt die Zuordnung nicht |
| Metrikerhebung | In keiner Diagnoseeinstellung der Netzwerkebene ist die Metrikerhebung aktiviert | Die Metrikerhebung entscheiden, siehe Abschnitt 5.1. NET-98 ist nicht erfüllt |
| Netzwerkbezogene Leitplanken | 8 Zuweisungen wirken auf die Netzwerkebene, darunter die Abschaltung öffentlicher Zugänge, die Verknüpfung mit den privaten Namenszonen, das Verbot öffentlicher Adressen, das Verbot eigener privater Zonen, die Vorgabe privater Subnetze und die empfohlenen Netzwerkleitplanken | Keine Maßnahme an der Zuweisung |
| Konformität | Die empfohlenen Leitplanken weisen 13 abweichende Ressourcen über 5 Leitplanken aus, die Verknüpfung mit den privaten Namenszonen 2. Die Vorgaben zu privaten Subnetzen und zur Abschaltung öffentlicher Zugänge weisen keine Abweichung aus. Von den 13 Abweichungen betreffen 4 den Schutzmodus der Abwehrrichtlinien, die übrigen 9 liegen ausnahmslos in einer Erprobungsumgebung | Die vier Abweichungen des Schutzmodus auflösen. Für die Erprobungsumgebung den Geltungsbereich entscheiden, siehe Abschnitt 5.1 |
| Richtlinienausnahmen | 53 Ausnahmen im Mandanten, von denen keine ein Ablaufdatum trägt. 52 sind ohne Behebungsplan geführt, eine ist als anderweitig abgedeckt eingeordnet. Netzwerkbezogen sind die Ausnahme zum netzweiten Schutz, zwei zum Schutzmodus der Abwehrrichtlinien, eine zu Dienstendpunkten und mehrere zu offenen öffentlichen Zugängen von Plattformdiensten | Die Befristung technisch verankern, siehe Abschnitt 5.1 |

Einordnung der Befunde: Gewichtig ist nicht die breit verteilte Einzelabweichung, sondern die Gruppe von Befunden, die gleichzeitig auf dieselbe Lücke zeigt. Drei solche Gruppen bestehen.

Die erste ist die Segmentierung innerhalb einer Netzwerkzone. 152 Gruppen ohne eigene Regel, keine Flussdatenerhebung und kein festgelegter Ausgangsregelsatz sind nicht drei Befunde, sondern einer. Ohne Sichtbarkeit über die tatsächlichen Verbindungen sind die Regeln nicht herleitbar, und ohne Regeln ist die Trennung innerhalb einer Zone nicht wirksam. Diese Lücke ist die größte der Familie, weil die Makroebene der Architektur ihre Sollwerte sonst erfüllt.

Die zweite ist die Wirksamkeit der Veröffentlichungsstrecke. Acht Abwehrrichtlinien ohne Zuordnung, zwei wirksame Richtlinien im protokollierenden Modus, 23 unverschlüsselte Zugänge, zwei unverschlüsselte Verbindungen zur angebotenen Anwendung, vier Fassungen von Regelsätzen im Parallelbetrieb und kein Signal auf den Zertifikatsablauf treffen denselben Pfad. Eine Richtlinie ohne Zuordnung ist dabei schwerer zu beurteilen als eine fehlende, weil sie den Anschein einer Kontrolle erzeugt.

Die dritte ist die eine Netzwerkzone `vnet-lz-xaversu-vnet01-dev-gwc`. Sie weicht an drei Stellen gleichzeitig ab und trägt zugleich den offenen Widerspruch zum Tresor derselben Umgebung in Familie 04 Secrets, Key & Certificate Management, Abschnitt 5.1 Zu entscheidende Festlegungen. Sie ist damit das Objekt mit den meisten gleichzeitigen Abweichungen im Bestand.

## 6. Verfahrensbezogene Vorgaben

Dieser Abschnitt sammelt die Anforderungen, die nicht als technische Einstellung durchgesetzt werden können, sondern an ein Verfahren und an eine Organisationseinheit gebunden sind.

| Thema | Vorgabe |
| --- | --- |
| Kommunikationsmatrix | Jedes Workload-Team führt eine genehmigte und versionierte Kommunikationsmatrix seiner Anwendung und hält sie über die geforderte Nachweisdauer abrufbar |
| Antrag und Genehmigung von Freigaben | Eine Freigabe auf der zentralen Firewall und eine Veröffentlichung tragen einen dokumentierten fachlichen Anlass und einen benannten Genehmiger |
| Überprüfung des Regelwerks | Regeln und Adressobjekte des zentralen Regelwerks, die Abwehrrichtlinien und die Regeln der Netzwerksicherheitsgruppen werden in festem Turnus auf fachliche Notwendigkeit geprüft. Das Ergebnis wird dokumentiert |
| Befristung von Abweichungen | Jede Abweichung von einem Sollwert dieses Briefs trägt eine Begründung, einen Genehmiger, eine Frist und einen Behebungsplan. Eine Abweichung ohne Frist gilt als nicht genehmigt |
| Adressvergabe | Die Vergabe der Adressblöcke erfolgt ausschließlich durch IT-CT und wird in einem benannten Bestandsverzeichnis geführt, dessen Aktualität regelmäßig geprüft wird |
| Abstimmung mit der Gegenstelle | Eine Änderung an Routing, Adressplan oder Filterung, die das Unternehmensnetz betrifft, wird mit IT-OPS-PCN abgestimmt und beidseitig dokumentiert |
| Verantwortung für öffentliche Namen | Jede öffentliche Namenszone trägt einen benannten fachlichen Verantwortlichen. Die Aufnahme und die Rücknahme einer Zone folgen einem dokumentierten Verfahren |
| Negativtests | Je Kontrolle dieser Familie besteht ein definierter Negativtest, insbesondere für den Pfad zwischen produktiven und nicht produktiven Netzwerkzonen, für die Umgehung der zentralen Firewall und für den unmittelbaren Zugriff auf eine angebotene Anwendung |
| Isolierung im Sicherheitsvorfall | Das Verfahren zur netzwerkseitigen Isolierung einer Netzwerkzone ist dokumentiert, die auslösende Rolle benannt und die Wirkung erprobt. Die operative Umsetzung liegt bei IT-CT, die Anordnung bei SO-SEC nach Familie 16 Security Services, Abschnitt 3 Zuständigkeiten und Beiträge |
| Wiederanlauf | Der Wiederanlauf der Netzwerkebene aus der versionierten Konfiguration ist beschrieben und wird in festem Turnus erprobt. Die Abhängigkeiten Zustandsspeicher, Adressplan, Anbindung an die Konnektivitätszone, Zonenverknüpfungen und eigene Regelgruppe sind darin benannt |
| Unabhängigkeit der Überwachung | Die auswertende Stelle ist von der überwachten Stelle organisatorisch unabhängig. Das steht in Spannung dazu, dass IT-CT die Filterung sowohl betreibt als auch deren Protokolle führt, und ist bei der Festlegung der Auswertungsrechte zu berücksichtigen |
| Umgang mit personenbezogenen Daten | Flussdaten, Namensanfragen und Zugriffsprotokolle enthalten personenbezogene Inhalte. Ihre Auswertung folgt dem Verfahren der Bank zur Nutzung solcher Daten, und eine Auswertung zur Leistungs- oder Verhaltenskontrolle findet nicht statt |
| Schutzbedarfsfeststellung | Der Schutzbedarf der in einer Netzwerkzone betriebenen Systeme wird vor der Bereitstellung festgestellt und an der Ressourcengruppe der Zone gekennzeichnet. Ohne diese Angabe ist die Vererbung nach Abschnitt 1.1 nicht nachvollziehbar |
| Vollständigkeitsnachweis | Der Nachweis, dass der erzwungene Pfad und die Segmentierung wirken, wird aus Messung und Negativtest geführt und nicht aus der Zuweisung einer Leitplanke |

## Anhang: Technische Umsetzungsorte

Dieser Anhang ordnet die Sollwerte der Stelle zu, an der sie technisch umgesetzt werden. Er richtet sich an IT-CT und belegt keinen Ist-Stand.

| Repository | Aufgabe im Zielmodell |
| --- | --- |
| `lz-workloads` | Auslösen der Netzwerkbereitstellung im Workload-Onboarding einschließlich Adressräume, Subnetzschnitt, Delegationen, Regeln der Netzwerksicherheitsgruppen und Prioritätsband im zentralen Regelwerk |
| `terraform-azurerm-spoke-network` | Gehärtete Netzwerkzone mit Anbindung, Routentabellen, Netzwerksicherheitsgruppen und Ausrichtung der Namensauflösung. Der Erweiterungsbedarf für den Ausgangsregelsatz nach NET-24 liegt hier |
| `lz-caf-connectivity` | Die Konnektivitätszone mit zentraler Firewall samt Richtlinie, hybrider Anbindung, zentralem Auflösungsdienst, Routing, privaten und öffentlichen Namenszonen und den zentralen privaten Endpunkten |
| `terraform-azurerm-firewall-rules` | Regeln, Regelsammlungen und Adressobjekte des zentralen Regelwerks |
| `terraform-azurerm-private-dns-record` | Einträge in den zentralen privaten Namenszonen |
| `wl-appgw` | Die Veröffentlichungsstrecke mit Zugängen, öffentlicher Adresse, Abwehrrichtlinien, Zertifikatsbezug und der dafür zugewiesenen Identität |
| `lz-caf-core` | Netzwerkbezogene Leitplanken, Verwaltungsgruppenhierarchie, Rollendefinitionen für Netzwerkaufgaben und Richtlinienausnahmen |
| `lz-alerting`, `terraform-azurerm-alerts`, `terraform-azurerm-action-group` | Netzwerkbezogene Standardalarmierung und Empfängerbausteine |
| `wl-firewall-rezertifizierung` | Die wiederkehrende Überprüfung des zentralen Regelwerks nach NET-44. Das Repository trägt keinen Terraform-Code, sondern eine eigene Anwendung |
| `lz-workbooks` | Ablage der zentralen Auswertungen nach NET-100. Durchsetzend ist dieses Repository nicht, weil die Auswertungen über die Oberfläche gepflegt und hier gesichert werden |

Das Repository der Sicherheitsüberwachung ist noch zu benennen. Die Anbindung der Netzwerkquellen an die Detektionsumgebung nach NET-97 hat damit heute keinen benannten Durchsetzungsort.

Für jeden Sollwert dieses Briefs, der nicht in einem dieser Repositories durchgesetzt wird, ist festzulegen, ob er über eine zentrale Leitplanke, über ein Verfahren oder derzeit überhaupt nicht durchgesetzt wird. Ein Sollwert ohne benannten Durchsetzungsort ist eine Absicht und keine Kontrolle.

Repository-Stand: 01.12.2026.

## Nach dem Einfügen in Confluence zu setzende Makros

| Nr. | Makro-Typ | Platzierung, Überschrift im Dokument | Parameter oder Text | Quelle im Markdown |
| --- | --- | --- | --- | --- |
| 1 | Inhaltsverzeichnis | vor 1. Sollkatalog – Zielkonfiguration | Mindeststufe 2, Höchststufe 2, kein Gliederungsformat | — |
