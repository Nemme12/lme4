# 04 Secrets, Key & Certificate Management – Servicebrief

*DZ HYP | Servicebeschreibung und technischer Sollkatalog*

Fassung 2.0 – Entwurf | 07.12.2026

| Merkmal | Beschreibung |
| --- | --- |
| Servicefamilie | 04 Secrets, Key & Certificate Management |
| Leistungsprofile | Azure Key Vault im Tarif Standard als einheitlicher Tresor für Anwendungsgeheimnisse, softwaregeschützte Schlüssel und Zertifikatsobjekte |
| Service Owner und Ansprechpartner | IT-CT |
| Bereitstellung | Standardisierte Azure-Bereitstellung durch IT-CT über den zentralen Deploymentpfad |
| Standort | Germany West Central |
| Angestrebtes Schutzprofil | T3 · I2 · A2 · V2 · D1 |
| Dokumentstatus | Entwurf |
| Produktstatus | Zielkonfiguration in Abstimmung, keine verbindliche Leistungszusage |
| Reifegrad des Angebots | Technisch verfügbar, betriebliche Festlegungen nach Abschnitt 5 noch offen |

Kurzbeschreibung für den Servicekatalog. IT-CT bietet Workload-Teams einen zentral
bereitgestellten, privat angebundenen Tresor für Anwendungsgeheimnisse an. Der Service
umfasst die Tresorkonfiguration, die private Netzanbindung, das Berechtigungsmodell, den
Löschschutz und die Anbindung an Protokollierung und Alarmierung. Microsoft erbringt die
dienstseitige Verschlüsselung, die kryptographischen Operationen und die nativen
Wiederherstellungsfunktionen. Das Workload-Team verantwortet die Inhalte, deren
Gültigkeit, die Rotation und die Anwendungseinbindung.

Geltungsbereich. Der Brief gilt für Azure Key Vault im Tarif Standard in den Umgebungen
dev, test und prod. Hardwaregeschützte Tresore und kundenverwaltete Schlüssel für die
Verschlüsselung anderer Azure-Dienste sind nicht Bestandteil des Angebots. Die
Standardverschlüsselung anderer Azure-Dienste erfolgt mit Schlüsseln des Herstellers und
setzt keinen eigenen Tresor voraus. Der Betrieb einer ausstellenden
Zertifizierungsstelle gehört nicht zum Service.

Lesehilfe. Die Spalte Zuständigkeit benennt die Stelle, die die Einstellung setzt oder
den Dienstbestandteil bereitstellt. Die Spalte Trägt beschreibt einen Beitrag zu T
Vertraulichkeit, I Integrität, A Authentizität, V Verfügbarkeit und D Datenschutz. Ein
Eintrag D1 bedeutet keine automatische Freigabe personenbezogener Daten. Die Spalte
Kennung trägt die stabile Nummer einer Vorgabe, auf die andere Dokumente verweisen. Eine
Kennung wird nie neu vergeben. Der Hinweis festzulegen kennzeichnet eine inhaltlich
offene Vorgabe, deren Entscheidung in Abschnitt 5 steht. Ein Sollwert ohne diesen Hinweis
gilt als entschieden. Die Verfügbarkeit einer Azure Policy ist nicht mit ihrer wirksamen
Durchsetzung gleichzusetzen. Ein Sollwert beschreibt den Zielzustand und nicht den
heutigen Bestand, der Abgleich dazu steht in Abschnitt 5.

## Verhältnis zu den übrigen Steckbriefen

| Thema | Festgelegt in diesem Brief | Festgelegt im anderen Steckbrief |
| --- | --- | --- |
| Protokollierung und Alarmierung | Welche Kategorien der Tresor liefert, worauf alarmiert wird und mit welchem Schwellenwert | Wie protokolliert und alarmiert wird, Schweregrade, Empfängerklassen, Zustellwege und zentrales Log-Management, Familie 13 Monitoring & Observability, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Identitäten und Rollenzuweisung | Welche Rechte am Tresor benötigt werden und wie sie getrennt sind | Wie Identitäten entstehen, wie Rollen zugewiesen, befristet und rezertifiziert werden, Familie 15 Identity & Access Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Private Netzanbindung | Dass der Tresor ausschließlich privat erreichbar ist und welche Subresource er nutzt | Aufbau der privaten Anbindung, Namensauflösung und Firewall, Familie 05 Networking & Connectivity, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Detektion und Vorfallsbearbeitung | Dass der Defender-Plan aktiv ist und welche Tresorereignisse sicherheitsrelevant sind | Detektionsinhalte, Vorfallsbearbeitung und Übergabe an SO-SEC, Familie 16 Security Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Sicherung | Dass der Service keine eigenständige vollständige Sicherung des Tresors enthält | Zentrale Sicherungs- und Wiederherstellungsverfahren, Familie 14 Backup & Recovery Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Verschlüsselung anderer Dienste | Dass dafür kein Tresor der Bank benötigt wird | Verschlüsselung des jeweiligen Dienstes im Steckbrief dieses Dienstes, jeweils Abschnitt 1 Sollkatalog – Zielkonfiguration |

## 1. Sollkatalog – Zielkonfiguration

### 1.1 Schutzprofil und Geltungsbereich

| Zielklasse | Bedeutung für den Service | Wesentliche Beiträge des Sollkatalogs |
| --- | --- | --- |
| T3 – Vertraulichkeit sehr hoch | Ein Geheimnis öffnet den Zugang zu den Daten und Funktionen des Zielsystems. Maßgeblich ist der höchste Schutzbedarf, der sich daraus ergibt. | Private Anbindung, Entra-Authentifizierung, rollenbasierte Autorisierung, kein dauerhaftes menschliches Leserecht, getrennte Tresore je Vertrauensbereich |
| I2 – Integrität hoch | Ein verändertes oder gelöschtes Geheimnis unterbricht den Zugang zum Zielsystem. | Getrennte Schreib- und Löschrechte, Objektversionierung, vorläufiges Löschen, Löschschutz, versionierte Infrastrukturänderung |
| A2 – Authentizität hoch | Jeder Zugriff auf ein Geheimnis muss einer Identität zuordenbar sein. | Eigene Identität je Anwendung und je Pflegeweg, protokollierte Datenebenenzugriffe, unabhängige Auswertung |
| V2 – Verfügbarkeit hoch | Ein nicht erreichbarer Tresor kann den Start und den Wiederanlauf einer Anwendung verhindern. | Zonenredundanz des Herstellers, native Objektwiederherstellung, Ablaufwarnung, Alarmierung auf Erreichbarkeit |
| D1 – Datenschutzklasse | Ein Geheimnis kann selbst personenbezogene Angaben enthalten, und die Protokollierung enthält Identitäten. | Regionaler Betrieb, neutrale Objektnamen, Zugriffsbeschränkung, Aufbewahrungs- und Löschregeln |

Für T2 und T3 gilt dasselbe restriktive Zugriffsmodell. Der Tresor wird deshalb
einheitlich für T3 ausgelegt. Ein höherer Bedarf bei Integrität, Authentizität oder
Verfügbarkeit ist nicht automatisch abgedeckt.

Der Schutzbedarf eines Geheimnisses folgt aus den Informationen und Funktionen, die
damit zugänglich werden, und aus den Folgen von Missbrauch oder Nichtverfügbarkeit.
Maßgeblich ist die maximal mögliche Verwendung und nicht allein die beabsichtigte. Lässt
sich der Berechtigungsumfang eines externen Zugangsschlüssels nicht auf den vorgesehenen
Zweck begrenzen, wird nach dem größten damit möglichen Schaden eingestuft. Werden mehrere
Zugänge im selben Tresor geführt, ist die kumulierte Schadenswirkung maßgeblich. Ein
Tresor muss für den höchsten Schutzbedarf seiner Inhalte geeignet sein.

T3 begründet für sich keine Pflicht zu hardwaregeschützten Schlüsseln. Ein
softwaregeschützter Schlüssel hat eine andere technische Vertrauensgrenze als ein
hardwaregeschützter. Diese Abweichung ist als Entscheidung mit benanntem
Verantwortlichen zu dokumentieren und steht in Abschnitt 5.1.

### 1.2 Tresor, Bereitstellung und Umgebungen

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| KEY-01 | Tarif | Jeder Tresor läuft im Tarif Standard. Ein höherer Tarif wird nur nach dokumentierter Entscheidung bereitgestellt. | IT-CT | — |
| KEY-02 | Bereitstellung | Jeder Tresor entsteht über den zentralen Deploymentpfad aus versionierter Infrastrukturkonfiguration. Eine Bereitstellung über das Portal ist nicht vorgesehen. | IT-CT | I2 |
| KEY-03 | Änderung der Konfiguration | Jede Änderung an Tresor, Netzanbindung oder Berechtigung läuft über die versionierte Konfiguration mit Freigabe im Vier-Augen-Prinzip. Eine Notfalländerung wird anschließend in der Konfiguration nachvollzogen. | IT-CT | I2 |
| KEY-04 | Technische Leitplanken | Zentral zugewiesene Azure Policies setzen die Mindestvorgaben dieses Abschnitts durch, erkennen Abweichungen und ergänzen vorgesehene Einstellungen. Welche Vorgabe blockierend und welche nur erkennend wirkt, ist festzulegen. | IT-CT | T3 · I2 |
| KEY-05 | Tresorzuschnitt | Je Workload und Umgebung besteht ein eigener Tresor. Ein weiterer Tresor entsteht, wenn Vertrauensbereiche zu trennen sind oder eine Kapazitätsgrenze nachgewiesen ist. | IT-CT | T3 · V2 |
| KEY-06 | Umgebungen | Die Umgebungen dev, test und prod nutzen dieselben Sicherheitseinstellungen. Eine wiederholt erzeugte nichtproduktive Umgebung erhält einen eindeutigen Namen je Bereitstellung. | IT-CT | T3 · I2 |
| KEY-07 | Region | Jeder Tresor läuft in Germany West Central. Eine andere Region wird nur nach dokumentierter Entscheidung bereitgestellt. | IT-CT | D1 |
| KEY-08 | Zuordnung und Kennzeichnung | Jeder Tresor trägt die Kennzeichnung des Plattformstandards, die ihn einem Workload, einer Umgebung, einer Kostenstelle, einem Eigentümer und einer Schutzbedarfsklasse zuordnet. | IT-CT | — |
| KEY-09 | Mandant | Jeder Tresor ist an den Mandanten der Bank gebunden. | IT-CT | A2 |
| KEY-10 | Integration über Dienstkonten | Die Freigabe des Tresors für Bereitstellungsvorgänge, Datenträgerverschlüsselung und Vorlagenbereitstellung ist abgeschaltet. Diese Wege umgehen das Berechtigungsmodell. | IT-CT | T3 |
| KEY-11 | Zonenredundanz | Der Hersteller betreibt den Tresor in den unterstützten Regionen zonenredundant. Eine kundenseitige Zonenwahl besteht nicht. | Microsoft | V2 |

### 1.3 Netzwerk und Namensauflösung

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| KEY-12 | Öffentlicher Netzzugang | Der öffentliche Netzzugang ist abgeschaltet. | IT-CT | T3 |
| KEY-13 | Privater Endpunkt | Jeder Tresor ist über einen privaten Endpunkt für die Subresource des Tresors erreichbar. | IT-CT | T3 |
| KEY-14 | Namensauflösung | Die private Namensauflösung des Tresors ist an die hybride Namensauflösung der Bank angebunden. | IT-CT | T3 · V2 |
| KEY-15 | Netzwerkregeln | Die Netzwerkregeln verweigern jeden Zugriff, der nicht über den privaten Endpunkt kommt. Eine Ausnahme nach Adresse oder Dienstendpunkt besteht nicht. | IT-CT | T3 |
| KEY-16 | Ausnahme für Dienste des Herstellers | Die Ausnahme für vertrauenswürdige Dienste des Herstellers ist abgeschaltet. Eine Integration, die sie benötigt, gehört nicht zum Standardzugriffspfad. | IT-CT | T3 |
| KEY-17 | Zugriffspfad der Datenebene | Berechtigte Anwendungs-, Betriebs- und Pflegeidentitäten erreichen die Datenebene des Tresors ausschließlich über freigegebene private Netzpfade. | IT-CT | T3 |
| KEY-18 | Ausführende Umgebungen | Eine Umgebung, die Operationen auf der Datenebene ausführt, verfügt über private Namensauflösung, Netzkonnektivität und die passenden Datenebenenrechte. | IT-CT | T3 · I2 |

Ein privater Endpunkt schaltet den öffentlichen Zugang nicht automatisch ab. Beide
Einstellungen sind getrennt zu setzen und getrennt zu prüfen.

### 1.4 Identitäten und Berechtigungen

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| KEY-19 | Authentifizierung | Der Tresor authentifiziert jeden Zugriff über den Identitätsdienst des Herstellers. | Microsoft | A2 |
| KEY-20 | Autorisierungsmodell | Die Autorisierung der Datenebene erfolgt ausschließlich rollenbasiert. Das frühere Modell der Tresorzugriffsrichtlinien wird nicht verwendet. | IT-CT | T3 · A2 |
| KEY-21 | Anwendungsidentität | Eine Anwendung greift mit einer verwalteten Identität auf den Tresor zu. Ein dauerhaft gespeichertes Zugangsgeheimnis für diesen Zugriff ist nicht vorgesehen. | Workload-Team | T3 · A2 |
| KEY-22 | Minimale Rechte | Jede Rolle, jede Gruppe und jede Identität erhält ausschließlich die minimal erforderlichen Rechte. Ein Recht wird über eine Rolle oder Gruppe vergeben und nicht als Einzelzuweisung an eine Person. | IT-CT | T3 · A2 |
| KEY-23 | Leserecht auf Werte | Nur ausdrücklich berechtigte Konsumenten erhalten das Recht, einen Geheimniswert zu lesen. Das Recht ist auf den Tresor des jeweiligen Workloads begrenzt. Bestehen unterschiedliche Vertrauensbereiche, werden getrennte Tresore verwendet. | IT-CT | T3 · A2 |
| KEY-24 | Pflegerecht | Ein Geheimniswert wird über eine dem Workload eindeutig zugeordnete Pflegeidentität eingestellt. Diese Identität erhält ausschließlich das Schreibrecht, ohne Lese-, Lösch- oder Rechtevergabeberechtigung. | IT-CT | T3 · I2 |
| KEY-25 | Menschliche Rechte auf der Datenebene | Im Regelbetrieb besteht kein dauerhaftes menschliches Recht, Geheimniswerte zu lesen. Ein privilegiertes Recht wird nur befristet und nach unabhängiger Freigabe aktiviert. Die Genehmigung ist von der Einrichtung organisatorisch getrennt, und der Begünstigte ist am Genehmigungsverfahren nicht beteiligt. | IT-CT | T3 · A2 |
| KEY-26 | Befristung privilegierter Rechte | Ein befristet aktiviertes privilegiertes Recht gilt höchstens 24 Stunden. Die Notwendigkeit der Nutzung ist nachvollziehbar zu dokumentieren und einem Auftrag zuzuordnen. | IT-CT | T3 · A2 |
| KEY-27 | Weitergabe von Rechten | Ein dauerhaftes menschliches Recht, Leserechte auf Geheimnisse selbst zu vergeben, besteht nicht. Das gilt auch für ein Recht, das von einer übergeordneten Ebene vererbt wird. | IT-CT | T3 · A2 |
| KEY-28 | Trennung von Verwaltung und Datenebene | Die Verwaltung des Tresors und der Zugriff auf Geheimniswerte sind getrennte Berechtigungsbereiche. Ein Verwaltungsrecht allein erlaubt kein Auslesen eines Geheimniswerts. | Microsoft | T3 · A2 |
| KEY-29 | Trennung von Administration und Auswertung | Die Auswertung der Protokolldaten des Tresors ist von seiner Administration getrennt. Wer den Tresor verwaltet, wertet seine Protokolle nicht aus. | IT-CT | A2 · I2 |
| KEY-30 | Konten des Pflegewegs | Jedes Konto mit Zugriff auf den Tresor ist genau einer natürlichen Person als Eigentümer zugeordnet, auch ein technisches Konto. Ein personalisiertes Hauptkonto erhält keine privilegierte Berechtigung am Tresor. | IT-CT | A2 |
| KEY-31 | Wiederkehrende Prüfung | Die eingerichteten Rechte am Tresor werden mindestens jährlich mit den genehmigten abgeglichen, privilegierte Rechte mindestens halbjährlich. Die Rezertifizierung der Berechtigten folgt demselben Takt. | IT-CT | T3 · A2 |
| KEY-32 | Rechte der Wiederherstellung | Die Wiederherstellung eines Objekts und die Wiederherstellung des Tresors sind getrennt berechtigt. Eine Wiederherstellungsidentität erhält kein pauschales Leserecht auf Geheimniswerte. | IT-CT | I2 · V2 |
| KEY-33 | Berechtigungskonzept | Für den Tresor besteht ein dokumentiertes Berechtigungskonzept mit Rollen, Gruppen, Konten, Authentifizierungsverfahren und Zugriffsrechten. Es ist festzulegen. | IT-CT | T3 · A2 |

### 1.5 Kryptographie und Schlüsselverwaltung

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| KEY-34 | Verschlüsselung ruhender Objekte | Der Hersteller verschlüsselt jedes gespeicherte Geheimnis, jeden Schlüssel und jedes Zertifikat dienstseitig. | Microsoft | T3 |
| KEY-35 | Transportverschlüsselung | Der Tresor nimmt ausschließlich verschlüsselte Verbindungen an. Das eingesetzte Verfahren unterstützt Perfect Forward Secrecy. Ein Konsument verwendet einen dazu passenden Client. | Microsoft | T3 · I2 |
| KEY-36 | Zulässige Verfahren | Es werden ausschließlich Verfahren eingesetzt, die dem Mindeststandard der Bank entsprechen und keine bekannte Sicherheitslücke aufweisen. Wird eine Lücke bekannt, wird das Verfahren schnellstmöglich ausgetauscht. Ist das nicht möglich, wird eine Kompensation dokumentiert und dem Risikomanagement zugeführt. | IT-CT | T3 · I2 |
| KEY-37 | Quantensichere Verfahren | Wo ein quantensicheres oder hybrides Verfahren verfügbar und vom Dienst unterstützt ist, wird es verwendet. Ein rein vor-quantensicheres Verfahren ist bis 2030 abzulösen. | IT-CT | T3 |
| KEY-38 | Zweckbindung eines Schlüssels | Ein Schlüssel dient genau einem Verwendungszweck. Eine Mehrfachnutzung für verschiedene Zwecke ist nicht zulässig. | Workload-Team | T3 · I2 |
| KEY-39 | Schutzniveau des Schlüsselmaterials | Geheimes Schlüsselmaterial liegt mindestens auf dem Schutzniveau der damit geschützten Daten. Der Zugriff darauf ist im Berechtigungskonzept dokumentiert. | IT-CT | T3 |
| KEY-40 | Dokumentation je Schlüssel | Für jedes Schlüsselmaterial sind Erzeugung, Verwendungszweck, Speicherort, Zugriffsberechtigte sowie Deaktivierung und Vernichtung dokumentiert. | Workload-Team | I2 · A2 |
| KEY-41 | Schlüsselwechsel | Ein Schlüssel wird mindestens alle drei Jahre gewechselt. Ein längerer Zyklus ist als Ausnahme zu dokumentieren und als Schwachstelle zu erfassen. | Workload-Team | T3 · I2 |
| KEY-42 | Verzeichnis | Jeder erzeugte Schlüssel und jedes Zertifikat ist in einem Verzeichnis erfasst. Der Tresor selbst gilt nicht als dieses Verzeichnis. | Workload-Team | I2 · A2 |
| KEY-43 | Zentrale Verwaltung | Kryptographische Lösungen werden zentral verwaltet und standardisiert betrieben. Eine nicht verwaltete Behelfslösung ist nur ausnahmsweise und höchstens vier Wochen zulässig. | IT-CT | T3 |
| KEY-44 | Operationen im Dienst | Der Hersteller führt unterstützte kryptographische Operationen innerhalb des Dienstes aus. Privates Schlüsselmaterial wird dafür nicht an die Anwendung herausgegeben. | Microsoft | T3 · A2 |
| KEY-45 | Vernichtung | Nicht mehr benötigtes Schlüsselmaterial wird sicher vernichtet, nachdem die Aufbewahrungsfrist der damit geschützten Daten abgelaufen ist. | Workload-Team | T3 |
| KEY-46 | Hardwareschutz | Hardwaregeschützte Schlüssel sind nicht Bestandteil des Angebots. Ein Anwendungsfall, der sie erfordert, wird gesondert bewertet. | IT-CT | — |
| KEY-47 | Verschlüsselung anderer Dienste | Die Standardverschlüsselung anderer Azure-Dienste erfolgt mit Schlüsseln des Herstellers. Ein kundenverwalteter Schlüssel aus diesem Tresor wird dafür nicht bereitgestellt. | IT-CT | — |

### 1.6 Zertifikate

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| KEY-48 | Ausstellung | Ein Zertifikat wird von der Zertifizierungsstelle der Bank ausgestellt. Der Tresor stellt kein Zertifikat selbst aus und betreibt keine Zertifizierungsstelle. Antrag und Ausstellung laufen über die dafür zuständige Stelle der Bank. | Workload-Team | T3 · A2 |
| KEY-49 | Antragsberechtigung | Ein Serverzertifikat wird nur von einem berechtigten, authentifizierten Administrator oder vom Anwendungsverantwortlichen beantragt. | Workload-Team | A2 |
| KEY-50 | Gültigkeitsdauer | Ein Server-, Client- oder Codesignaturzertifikat ist höchstens zwei Jahre gültig. Ein Benutzer- oder VPN-Zertifikat ist höchstens ein Jahr gültig. | Workload-Team | T3 · A2 |
| KEY-51 | Schlüsselstärke | Der Schlüssel eines Zertifikats weist mindestens eine Stärke von 2048 Bit bei RSA oder eine gleichwertige Stärke auf. | Workload-Team | T3 |
| KEY-52 | Name im Zertifikat | Der Name im Zertifikat bezieht sich auf den vollständigen Namen der Ressource. Ein Zertifikat mit Platzhalter im Namen ist nicht zulässig und bedarf der ausdrücklichen Freigabe durch die Informationssicherheitsbeauftragte. | Workload-Team | A2 |
| KEY-53 | Änderung | Ein Zertifikat wird nicht nachträglich verändert. Bei Bedarf wird ein neues beantragt und das alte gesperrt. | Workload-Team | I2 · A2 |
| KEY-54 | Sperrung | Ein Zertifikat, das nicht mehr korrekt ist oder dessen privater Schlüssel abhanden gekommen oder kompromittiert ist, wird unverzüglich und spätestens innerhalb von 72 Stunden nach Meldung gesperrt. Der Verdacht auf Kompromittierung wird spätestens 24 Stunden nach Entdeckung gemeldet. | Workload-Team | T3 · A2 |
| KEY-55 | Prüfung vor Vertrauen | Vor dem Vertrauen in ein Zertifikat werden Gültigkeitszeitraum, Verwendungsbeschränkung, Sperrstatus und die vollständige Kette bis zu einem vertrauenswürdigen Wurzelzertifikat geprüft. | Workload-Team | A2 · I2 |
| KEY-56 | Privater Schlüssel eines abgelegten Zertifikats | Ein als exportierbar angelegtes Zertifikat ist einschließlich seines privaten Schlüssels über den Geheimnispfad desselben Tresors abrufbar. Zertifikatsrichtlinie und vergebene Leserechte werden deshalb gemeinsam bewertet. Ob ein Zertifikat exportierbar angelegt werden darf, ist festzulegen. | IT-CT | T3 |
| KEY-57 | Treuhänderische Hinterlegung | Ein privater Schlüssel einer Zertifizierungsstelle wird nicht treuhänderisch hinterlegt. Ein hinterlegter Schlüssel eines Zertifikatseigentümers wird verschlüsselt und mindestens so gut geschützt wie bei seiner Erstellung abgelegt. | Workload-Team | T3 |

### 1.7 Lebenszyklus von Geheimnissen

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| KEY-58 | Einstellen eines Werts | Ein Geheimniswert wird über einen benannten, privaten Pflegeweg mit eigener Pflegeidentität eingestellt. Der Weg ist festzulegen. | IT-CT | T3 · I2 |
| KEY-59 | Trennung von der Infrastrukturkonfiguration | Die Infrastrukturkonfiguration verwaltet den Tresor und die Berechtigungen. Ein produktiver Geheimniswert wird nicht über sie eingebracht. | IT-CT | T3 |
| KEY-60 | Schutz des Werts | Ein Geheimniswert erscheint nicht in einem Quelltextverwaltungssystem, in einem Zustandsspeicher der Infrastrukturkonfiguration, in einem Artefakt oder Protokoll eines Bereitstellungsvorgangs oder in einer Befehlshistorie. | Workload-Team | T3 |
| KEY-61 | Notfallzugangsdaten | Zugangsdaten, Wiederherstellungscodes und Wiederherstellungsmittel für Notfallkonten werden nicht in diesem Tresor abgelegt. Für jeden Identitätsanbieter bestehen mindestens zwei getrennt aufbewahrte Notfallkonten, deren Zugangsdaten nur im Vier-Augen-Prinzip und physisch gesichert zugänglich sind. Ihre Verwahrung setzt keinen funktionierenden Zugriff auf diesen Tresor voraus. | IT-CT | A2 · V2 |
| KEY-62 | Gültigkeit | Jedes produktive Geheimnis trägt einen fachlichen Eigentümer und ein Ablaufdatum. Die Höchstdauer beträgt 365 Tage. | Workload-Team | T3 · V2 |
| KEY-63 | Wirkung des Ablaufs | Ob der Dienst den Abruf eines abgelaufenen Geheimnisses technisch verweigert, ist beim Hersteller zu bestätigen. Davon hängt ab, ob ein unbemerkter Ablauf eine Störung auslöst und wie früh die Warnung greifen muss. Festzulegen. | IT-CT | V2 · I2 |
| KEY-64 | Versionierung | Der Dienst erzeugt beim erneuten Setzen eines bestehenden Geheimnisses eine neue Version und behält die vorherige. | Microsoft | I2 · V2 |
| KEY-65 | Rotation | Das Workload-Team stellt eine neue Version bereit, ändert erforderlichenfalls die Zugangsdaten am Zielsystem, prüft den Konsumenten und deaktiviert die vorherige Version, sobald sie nicht mehr benötigt wird. | Workload-Team | T3 · I2 · V2 |
| KEY-66 | Widerruf bei Kompromittierung | Bei Verdacht auf Kompromittierung wird das Geheimnis am Zielsystem widerrufen und ersetzt. Eine Löschung im Tresor allein behandelt den Vorfall nicht. | Workload-Team | T3 |
| KEY-67 | Ablaufwarnung | Der Dienst erzeugt Ereignisse für ein demnächst ablaufendes Geheimnis, einen Schlüssel und ein Zertifikat. Diese Ereignisse sind an den zentralen Benachrichtigungsweg angebunden. | IT-CT | V2 |
| KEY-68 | Objektnamen | Der Name eines Geheimnisses, eines Schlüssels und eines Zertifikats enthält keine personenbezogenen Daten und keine schützenswerten Informationen. | Workload-Team | T3 · D1 |
| KEY-69 | Verhalten des Konsumenten | Eine Anwendung behandelt eine Abweisung wegen Überlast mit Wiederholung und Wartezeit, hält ein Geheimnis bei Bedarf geschützt im eigenen Kontext vor und berücksichtigt Versionswechsel und Widerruf. | Workload-Team | V2 · T3 |
| KEY-70 | Stilllegung | Entfällt der Verwendungszweck, werden der Geheimniswert und die zugehörigen Zugangsdaten am Zielsystem widerrufen oder rotiert. | Workload-Team | T3 |

Der Abruf eines Geheimnisses wird am Tresor protokolliert. Seine spätere Verwendung bei
einer externen Gegenstelle ist damit nicht zuordenbar. Unterstützt die Gegenstelle eine
geeignete Identitätsföderation, wird diese einem langfristig gespeicherten Zugangsschlüssel
vorgezogen.

### 1.8 Löschschutz und Wiederherstellung

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| KEY-71 | Vorläufiges Löschen | Der Dienst stellt das vorläufige Löschen für jeden neuen Tresor bereit. Die Funktion kann nicht abgeschaltet werden. | Microsoft | I2 · V2 |
| KEY-72 | Aufbewahrungsfrist | Die Frist des vorläufigen Löschens beträgt 90 Tage. Sie wird bei der Erstellung des Tresors festgelegt und ist danach nicht mehr änderbar. | IT-CT | I2 · V2 |
| KEY-73 | Löschschutz | Der Löschschutz ist aktiv. Danach verhindert der Dienst die vorzeitige endgültige Löschung bis zum Ablauf der Aufbewahrungsfrist. | IT-CT | I2 · V2 |
| KEY-74 | Ressourcensperre | Auf der Tresorressource liegt eine Sperre gegen Löschung. | IT-CT | I2 · V2 |
| KEY-75 | Handhabung der Sperre | Das Setzen und Entfernen der Sperre ist Bestandteil des Bereitstellungswegs und einer benannten Betriebsrolle zugeordnet. Eine gesetzte Sperre verhindert auch den regulären Abbau durch die Infrastrukturkonfiguration und ist beim wiederholten Aufbau nichtproduktiver Umgebungen zu berücksichtigen. | IT-CT | I2 |
| KEY-76 | Wiederherstellung eines Objekts | Der Dienst stellt die Wiederherstellung eines vorläufig gelöschten Geheimnisses, Schlüssels und Zertifikats innerhalb der Aufbewahrungsfrist bereit. | Microsoft | I2 · V2 |
| KEY-77 | Wiederherstellung des Tresors | Der Dienst stellt die Wiederherstellung eines vorläufig gelöschten Tresors bereit. Danach stellt IT-CT die fehlenden Rollenzuweisungen, Ereignisabonnements und technischen Anbindungen erneut her. | IT-CT | I2 · V2 |
| KEY-78 | Wiederherstellungstest | IT-CT prüft die Wiederherstellung eines Objekts und des Tresors einschließlich Berechtigungen und privater Anbindung mindestens jährlich und nach jeder wesentlichen Änderung des Verfahrens. Das Ergebnis wird protokolliert. | IT-CT | I2 · V2 |
| KEY-79 | Eigenständige Sicherung | Eine eigenständige vollständige Sicherung des Tresors ist nicht Bestandteil des Angebots. Der Schutz beruht auf vorläufigem Löschen, Löschschutz und Versionierung. | IT-CT | — |

Die Ressourcensperre schützt die Ressource und nicht den einzelnen Geheimniswert. Der
Löschschutz verhindert das endgültige Löschen und nicht das Auslesen eines zuvor
kompromittierten Geheimnisses. Ein gelöschter Tresorname bleibt während der
Aufbewahrungsfrist blockiert.

### 1.9 Protokollierung und Alarmierung

Dieser Abschnitt legt fest, welche Kategorien der Tresor liefert und worauf alarmiert
wird. Wie protokolliert und alarmiert wird, legt Familie 13 Monitoring & Observability
in Abschnitt 1 Sollkatalog – Zielkonfiguration fest. Die dortigen Sollwerte werden hier
nicht wiederholt.

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| KEY-80 | Protokoll der Datenebene | Der Tresor liefert Auditereignisse für jede Operation auf Geheimnissen, Schlüsseln und Zertifikaten. | Microsoft | A2 · I2 |
| KEY-81 | Weiterleitung | Jeder Tresor leitet seine Auditereignisse über eine Diagnoseeinstellung an das zentrale Log-Management weiter. Die Weiterleitung erfolgt zeitnah auf einen zentralen, geschützten Protokollserver. | IT-CT | A2 · I2 |
| KEY-82 | Verwaltungsereignisse | Jede Änderung an der Tresorressource und an ihren Rollenzuweisungen wird protokolliert und zentral ausgewertet. Das umfasst Änderungen am Netzzugang und am Löschschutz. | IT-CT | A2 · I2 |
| KEY-83 | Zeitstempel | Jeder Protokolleintrag trägt Datum, Uhrzeit und Zeitzone. Die Zeitgebung ist über die vorgegebene Zeitquelle der Bank synchronisiert. | Microsoft | A2 · I2 |
| KEY-84 | Aufbewahrung | Sicherheitsrelevante Protokolldaten des Tresors werden 18 Monate aufbewahrt. Greift für einen Eintrag eine längere gesetzliche oder aufsichtsrechtliche Frist, gilt die längere. | IT-CT | A2 |
| KEY-85 | Schutz vor Veränderung | Die Protokolldaten sind vor Veränderung geschützt. Der Schutz beruht auf der zeitnahen Übertragung vom Quellsystem auf den zentralen Protokollserver. | IT-CT | I2 · A2 |
| KEY-86 | Unabhängige Auswertung | Protokolldaten, die auf eine unberechtigte Handlung einer internen Person hinweisen können, werden durch eine vom Betrieb des Tresors unabhängige Stelle überwacht. | IT-CT | A2 · I2 |
| KEY-87 | Detektion | Der Defender-Plan für Key Vault ist im erforderlichen Umfang aktiv. Der Hersteller erzeugt die verfügbaren Erkennungen und Sicherheitswarnungen. | IT-CT | T3 · I2 |
| KEY-88 | Datensparsamkeit | Ein Geheimniswert wird nicht durch eine Anwendung, einen Bereitstellungsvorgang oder ein Betriebswerkzeug in einen Protokolleintrag geschrieben. | Workload-Team | T3 · D1 |

Tresorspezifische Signale, auf die alarmiert wird.

| Signal und Schwellenwert | Empfängerklasse | Reaktionsweg |
| --- | --- | --- |
| Der Tresor ist über 15 Minuten zu weniger als 99 Prozent erreichbar | Betrieb mit Quittierung | IT-CT prüft Dienstzustand, private Anbindung und Namensauflösung und informiert die betroffenen Workload-Teams |
| Der Anteil der wegen Überlast abgewiesenen Anfragen übersteigt über 15 Minuten ein Prozent | Workload-Team mit Bearbeitung am nächsten Arbeitstag | Das Workload-Team prüft Abrufverhalten und Zwischenspeicherung, IT-CT bewertet bei Dauer den Tresorzuschnitt |
| Eine Identität erzeugt innerhalb von 15 Minuten mehr als zehn abgewiesene Zugriffe | Betrieb mit Bearbeitung am nächsten Arbeitstag | IT-CT ordnet die Identität dem Zielobjekt zu und übergibt an SO-SEC, sobald ein Missbrauchsverdacht besteht |
| Die Detektion erzeugt eine Sicherheitswarnung zum Tresor | Betrieb und Detektion mit Quittierung | IT-CT entzieht den betroffenen Zugang und veranlasst die Rotation des betroffenen Geheimnisses im Zielsystem, SO-SEC führt die Vorfallsbewertung |
| Der öffentliche Netzzugang wird aktiviert, eine Netzwerkausnahme ergänzt oder der Löschschutz abgesenkt | Betrieb und Detektion mit Quittierung | IT-CT stellt den Sollzustand wieder her und dokumentiert die Abweichung |
| Am Tresor oder an einem übergeordneten Bereich entsteht eine Zuweisung einer verwaltenden Tresorrolle | Betrieb und Detektion mit Quittierung | IT-CT gleicht die Zuweisung gegen das Berechtigungskonzept ab und entfernt eine ungenehmigte Zuweisung |
| Ein Lösch- oder Endgültiglöschvorgang an einem Tresor oder an einem Objekt wird protokolliert | Betrieb mit Quittierung | IT-CT stellt das Objekt innerhalb der Aufbewahrungsfrist wieder her, sofern kein freigegebener Änderungsauftrag vorliegt |
| Ein Geheimnis, ein Schlüssel oder ein Zertifikat erreicht 30 Tage Restlaufzeit | Workload-Team mit Bearbeitung am nächsten Arbeitstag | Das Workload-Team erneuert das Objekt und passt die Anwendungsbindung an |
| Ein Geheimnis, ein Schlüssel oder ein Zertifikat erreicht 7 Tage Restlaufzeit oder ist abgelaufen | Workload-Team und Betrieb mit Quittierung | Das Workload-Team erneuert unverzüglich, IT-CT eskaliert eine ausbleibende Erneuerung an den Service Owner |

Die Schwellenwerte sind Erstwerte für die Inbetriebnahme und werden nach drei Monaten
Betrieb gegen das tatsächliche Aufkommen nachkalibriert. Die Zuordnung einer
Empfängerklasse zu einem Zustellweg wirkt erst, sobald die Zustellwege und
Bereitschaftszeiten in Familie 13 Monitoring & Observability, Abschnitt 1 Sollkatalog –
Zielkonfiguration festgelegt sind.

### 1.10 Leistungsgrenzen und Kapazität

| Grenze | Bedeutung für Workloads |
| --- | --- |
| Größe eines Geheimnisses | Der Dienst begrenzt den Wert eines Geheimnisses. Große Binärdaten und vollständige Konfigurationsdateien werden nicht als Geheimnis abgelegt. |
| Transaktionsgrenze | Der Dienst begrenzt die Zahl der Operationen je Zeitfenster und Tresor. Schreibende und kryptographische Operationen haben eigene, niedrigere Grenzen. |
| Grenze je Abonnement | Zusätzlich zur Tresorgrenze bestehen Grenzen je Abonnement. Weitere Tresore heben diese nicht unbegrenzt auf. |
| Verhalten bei Überlast | Bei Überschreitung weist der Dienst die Anfrage ab. Der Konsument wiederholt mit Wartezeit und speichert geeignet zwischen. |
| Tresorzuschnitt | Bei getrennten Vertrauensbereichen oder nachgewiesenem Durchsatzbedarf wird ein weiterer Tresor je Workload und Umgebung bereitgestellt. |

Die konkreten Zahlenwerte des Herstellers sind vor jeder Freigabe oder Änderung des
Angebots gegen den dann gültigen Stand abzugleichen. Sie werden hier nicht festgeschrieben,
weil der Hersteller sie ohne Vorlauf ändern kann.

## 2. Servicelevel und Wiederherstellung

### 2.1 Servicelevel und Abhängigkeiten

| Kennzahl | Standardprofil | Grenze |
| --- | --- | --- |
| Verfügbarkeit des Herstellers | Die geltende Zusage des Herstellers für den Dienst | Umfasst nicht die Netz-, Namensauflösungs-, Identitäts- und Anwendungsabhängigkeiten der Bank |
| Internes Verfügbarkeitsziel | 99,9 Prozent als betriebliches Ziel, festzulegen | Noch keine verbindliche interne Zusage |
| Lokale Resilienz | Zonenredundanz des Herstellers in den unterstützten Regionen | Kein von IT-CT steuerbares Umschalten zwischen Zonen |
| Technisch stützbare Wiederanlaufzeit | Die Wiederherstellung eines einzelnen Objekts ist bei vorhandenen Rechten und erreichbarem Dienst innerhalb von Minuten ausführbar | Gilt für den Fehlerfall eines gelöschten Objekts. Für einen regionalen Ausfall besteht keine stützbare Zusage |
| Regionaler Ausfall | Der Hersteller steuert die Umschaltung und replizierte asynchron | Nach der Umschaltung zunächst nur lesender Betrieb. Keine zugesagte Wiederanlaufzeit |

Dieser Abschnitt nennt die technische Leistung der Plattform. Die Wiederanlaufzeit und
der tolerierbare Datenverlust des Workloads werden je IT-Service einzeln aus der Business
Impact Analyse abgeleitet und sind kein Standardwert dieses Service. Der Beitrag des
Workload-Teams dazu steht in Abschnitt 3.3.

Ein Workload betrachtet seine Zugriffe auf den Tresor beim Start, im Betrieb, bei der
Skalierung und beim Wiederanlauf. Eine geeignete Zwischenspeicherung schützt laufende
Vorgänge, sie ersetzt aber keinen zwingenden Aufruf einer kryptographischen Operation.

### 2.2 Technische Wiederherstellung nach Fehlerbild

| Fehlerbild | Technische Leistung | Voraussetzung / Grenze |
| --- | --- | --- |
| Einzelne Verfügbarkeitszone ausgefallen | Der Hersteller behandelt den Ausfall dienstseitig | Anwendung, privater Netzpfad und Identitätsdienst müssen funktionieren |
| Einzelnes Objekt gelöscht | Wiederherstellung innerhalb von Minuten nach Erkennung und Auslösung | Objekt innerhalb der Aufbewahrungsfrist, berechtigte Wiederherstellungsidentität und verfügbarer Betriebsweg |
| Fehlerhafte Version eines Geheimnisses | Rückstellung auf die Vorversion innerhalb von Minuten | Vorversion vorhanden und Konsument kann auf sie wechseln |
| Vollständiger Tresor gelöscht | Wiederherstellung innerhalb von ein bis zwei Stunden als technischer Planungswert | Tresor wiederherstellen, Rollenzuweisungen, Ereignisabonnements und private Anbindung prüfen, Anwendung testen |
| Geheimnis kompromittiert | Kein technischer Zeitwert | Sperrung, Rotation und Widerruf am Zielsystem erforderlich, gegebenenfalls bei einem externen Anbieter |
| Überlast oder kurzzeitige Störung | Überbrückung durch Wiederholung mit Wartezeit und Zwischenspeicherung | Abhängig vom Verhalten des Konsumenten |
| Vollständiger regionaler Ausfall | Kein Wiederanlaufwert | Umschaltung durch den Hersteller und asynchrone Replikation |

### 2.3 Wiederanlaufkette und Abgleich mit der Anforderung

Die Wiederanlaufzeit eines Geschäftsprozesses ist eine Summe. IT-CT besitzt nur die
technischen Glieder dieser Kette. Die übrigen Glieder liegen beim Workload-Team und
werden je IT-Service aus der Business Impact Analyse abgeleitet.

| Glied | Zuständig | Technischer Planungswert | Herkunft des Werts |
| --- | --- | --- | --- |
| Erkennung des Fehlerbilds | IT-CT | Innerhalb einer Stunde bei vorhandener Alarmierung auf den Tresor | Technischer Planungswert der Plattform |
| Einordnung und Entscheidung über den Wiederherstellungsweg | IT-CT | Innerhalb einer Stunde | Technischer Planungswert der Plattform |
| Technische Wiederherstellung eines einzelnen Objekts | IT-CT | Innerhalb von Minuten | Technischer Planungswert der Plattform |
| Technische Wiederherstellung eines vollständigen Tresors | IT-CT | Innerhalb von ein bis zwei Stunden | Technischer Planungswert der Plattform, abhängig von der Zahl der Objekte und Rollenzuweisungen |
| Wechsel des Konsumenten auf das wiederhergestellte Objekt | Workload-Team | Kein Wert der Plattform | Je IT-Service aus der Business Impact Analyse |
| Fachliche Abnahme und Wiederanbindung der Anwendung | Workload-Team | Kein Wert der Plattform | Je IT-Service aus der Business Impact Analyse |
| Zeitreserve der Wiederanlaufplanung | Workload-Team | Kein Wert der Plattform | Je IT-Service, Teil der Wiederanlaufplanung des Workloads |

Die Summe der Glieder von IT-CT beträgt für ein einzelnes Objekt bis zu zwei Stunden und
für einen vollständigen Tresor bis zu vier Stunden. Diese Summe ist kein Wiederanlaufwert
des Geschäftsprozesses, weil die Glieder des Workload-Teams fehlen.

Der Abgleich findet beim Onboarding des IT-Service statt. Dort wird die technisch
stützbare Wiederanlaufzeit der Plattform gegen das geforderte RTO und RPO des IT-Service
gestellt. Reicht die Leistung der Plattform für einen Bedarf nicht, ist das ein offener
Punkt und keine Zusage. Für einen vollständigen regionalen Ausfall besteht kein
Wiederanlaufwert, weil der Hersteller die Umschaltung steuert und asynchron repliziert.

## 3. Betriebsmodell und Zuständigkeiten

### 3.1 Zuständigkeitsmodell

| Aufgabe | IT-CT | Workload-Team | Microsoft | SO-SEC |
| --- | --- | --- | --- | --- |
| Tresor bereitstellen und konfigurieren | führt | wirkt mit | — | — |
| Private Anbindung und Namensauflösung | führt | wirkt mit | — | — |
| Berechtigungen einrichten | führt | beantragt | — | — |
| Geheimniswerte pflegen | stellt den Weg bereit | führt | — | — |
| Kryptographische Operationen ausführen | — | ruft auf | führt aus | — |
| Zertifikate beantragen und erneuern | wirkt mit | führt | — | — |
| Protokolle weiterleiten | führt | — | liefert | — |
| Protokolle auswerten | wirkt mit | — | — | führt |
| Sicherheitsvorfall bearbeiten | setzt um | wirkt mit | — | führt |
| Objekt oder Tresor wiederherstellen | führt | bestätigt fachlich | stellt bereit | — |
| Wiederherstellung testen | führt | wirkt mit | — | — |

Die Zertifizierungsstelle der Bank stellt Zertifikate aus und sperrt sie. Das
Berechtigungsmanagement führt die zentrale Bestellung und Rezertifizierung der Rechte.
Beide Stellen handeln außerhalb der Plattform und sind in den betroffenen Sollwerten
benannt.

### 3.2 Automatisierte Plattformleistung im Onboarding

Ein Workload-Team erhält über den zentralen Bereitstellungsweg ohne eigenes Zutun einen
Tresor im Tarif Standard mit abgeschaltetem öffentlichem Netzzugang, privatem Endpunkt,
angebundener privater Namensauflösung, rollenbasierter Autorisierung, vorläufigem
Löschen über 90 Tage, aktivem Löschschutz, Sperre gegen Löschung, abgeschalteter
Integration über Dienstkonten, Diagnoseeinstellung auf das zentrale Log-Management und
aktivem Defender-Plan. Die Alarmregeln dieses Briefs entstehen über denselben Weg.

### 3.3 Was die konsumierende Seite bereitstellt

| Kennung | Thema | Beitrag des Workload-Teams | Erwarteter Nachweis |
| --- | --- | --- | --- |
| KEY-89 | Stammdaten | Eigentümer, Umgebung, Kostenstelle und Bezug zur Konfigurationsdatenbank benennen | Eintrag im Onboarding-Dokument |
| KEY-90 | Schutzbedarf | Den höchsten relevanten Schutzbedarf der im Tresor geführten Zugänge je Schutzziel aus Daten, möglichen Handlungen und kumulierter Wirkung ableiten und benennen | Dokumentierte Schutzbedarfsfeststellung mit Begründung |
| KEY-91 | Wiederanlaufzeit | Die aus der Business Impact Analyse abgeleitete Wiederanlaufzeit des eigenen IT-Service benennen und die Abhängigkeit vom Tresor darin berücksichtigen | Verweis auf den Eintrag in der Konfigurationsdatenbank |
| KEY-92 | Tolerierbarer Datenverlust | Den aus der Business Impact Analyse abgeleiteten tolerierbaren Datenverlust benennen und für die im Tresor geführten Zugänge bewerten | Verweis auf den Eintrag in der Konfigurationsdatenbank |
| KEY-93 | Identitäten und Rechte | Die benötigten Anwendungs- und Pflegeidentitäten und ihre Operationen angeben | Berechtigungsantrag mit Begründung je Identität |
| KEY-94 | Anbindung | Die Konsumenten und ihre private Erreichbarkeit beschreiben | Netzdiagramm oder Eintrag im Onboarding-Dokument |
| KEY-95 | Pflege der Werte | Geheimniswerte ausschließlich über den vorgesehenen Pflegeweg einstellen, Eigentümer und Ablaufdatum pflegen und die Rotation am Zielsystem verantworten | Protokoll des Pflegewegs und gesetztes Ablaufdatum je Objekt |
| KEY-96 | Externe Zugänge | Die maximalen Berechtigungen eines externen Zugangsschlüssels, den technischen Widerruf und die Möglichkeit einer Identitätsföderation ermitteln | Bewertung je externem Zugang |
| KEY-97 | Anwendungsverhalten | Fehlerbehandlung, geschützte Zwischenspeicherung, Versionswechsel und Verhalten bei fehlender Erreichbarkeit umsetzen | Testnachweis aus der Abnahme |
| KEY-98 | Dokumentation des Schlüsselmaterials | Erzeugung, Zweck, Speicherort, Zugriffsberechtigte, Deaktivierung und Vernichtung je Schlüssel dokumentieren und im Verzeichnis erfassen | Eintrag im Verzeichnis der Schlüssel und Zertifikate |
| KEY-99 | Wiederherstellung | Nach der Wiederherstellung eines Objekts oder des Tresors die betroffene Anwendungsfunktion prüfen und den fachlichen Wiederanlauf bestätigen | Testprotokoll mit Datum und Uhrzeit |
| KEY-100 | Stilllegung | Geheimniswerte und externe Zugangsdaten widerrufen oder rotieren, wenn der Verwendungszweck entfällt | Bestätigung der Stilllegung |

Gilt auch für die Plattformfunktion. Eine von IT-CT betriebene Anwendung, die den Tresor
nutzt, erbringt dieselben Beiträge wie ein Workload-Team.

Nicht im Service enthalten. Die Verwahrung von Notfallzugangsdaten, die automatische
Rotation beliebiger externer Zugangsdaten, die fachliche Pflege der Inhalte, der Betrieb
einer ausstellenden Zertifizierungsstelle, kundenverwaltete Schlüssel für andere Dienste,
hardwaregeschützte Schlüssel und eine eigenständige vollständige Sicherung des Tresors.

## 4. Weitere Serviceinformationen

### 4.1 Hersteller, Zertifizierungen und Datenverarbeitung

| Bereich | Beschreibung |
| --- | --- |
| Nachweise des Herstellers | Der Hersteller stellt Nachweise zu den einschlägigen Normen und zum Anforderungskatalog für Cloud-Computing bereit. Maßgeblich ist jeweils der konkrete Geltungsbereich des Nachweises |
| Datenstandort | Bereitstellung in Germany West Central. Resilienzmechanismen des Herstellers können eine gekoppelte Region innerhalb derselben Geografie nutzen |
| Datenarten | Anwendungsgeheimnisse, Metadaten der Objekte, softwaregeschützte Schlüssel, Zertifikatsobjekte und Auditereignisse |
| Sicherheitsgrenze | Ein Geheimniswert ist für eine berechtigte Identität der Datenebene im Klartext abrufbar. Das Protokoll belegt den Zugriff auf den Tresor und nicht die spätere Verwendung bei einem Dritten |
| Einordnung als Drittbezug | Der Dienst wird über den Drittbezug des Herstellers erbracht. Die Einstufung und die Aufnahme in das zugehörige Register erfolgen außerhalb dieses Briefs |

### 4.2 Kosten und Kapazität

| Kostentreiber | Bedeutung |
| --- | --- |
| Operationen auf der Datenebene | Abrufe, Änderungen und kryptographische Operationen |
| Private Anbindung | Privater Endpunkt und die zugehörigen zentralen Netzkomponenten |
| Protokollierung | Übertragung und Aufbewahrung der Protokolldaten über 18 Monate |
| Detektion | Der Defender-Plan je Abonnement |
| Kapazität und Betrieb | Weitere Tresore bei Trennung von Vertrauensbereichen oder Lastbedarf, zusätzliche Betriebsbereitschaft und besondere Wiederanlaufmaßnahmen |

## 5. Noch offene Produktfestlegungen

### 5.1 Zu entscheidende Festlegungen

| Entscheidung | Verbleibende Festlegung | Zuständig |
| --- | --- | --- |
| Berechtigungskonzept des Tresors, KEY-33 | Lese-, Pflege-, Verwaltungs- und Wiederherstellungsrechte sowie deren Trennung festlegen, dazu die zulässigen Zuweisungsbereiche, das Genehmigungsverfahren und die Aktivierungsdauer. Dabei ist zu klären, wie ein schreibender Pflegeweg ohne Leserecht abgebildet wird, weil die eingebauten Tresorrollen Schreib-, Lese- und Löschrechte bündeln und dafür eine eigene Rollendefinition nötig sein kann | IT-CT |
| Pflegeweg für Geheimniswerte, KEY-58 | Das freigegebene Betriebswerkzeug, die private Anbindung der ausführenden Umgebung, die zulässige Quelle eines Werts und die auf das Schreiben begrenzte Berechtigung festlegen und bereitstellen | IT-CT |
| Wirkung des Ablaufdatums, KEY-63 | Beim Hersteller bestätigen, ob der Abruf eines abgelaufenen Geheimnisses technisch verweigert wird, und die Vorwarnzeit danach ausrichten | IT-CT |
| Exportierbare Zertifikate, KEY-56 | Festlegen, ob ein Zertifikat exportierbar angelegt werden darf, und die Leserechte auf den Geheimnispfad entsprechend begrenzen | IT-CT |
| Wirkung der technischen Leitplanken, KEY-04 | Je Vorgabe festlegen, ob sie blockierend oder nur erkennend wirkt, und die bestehenden Ausnahmen gegen diesen Sollkatalog abgleichen | IT-CT |
| Internes Verfügbarkeitsziel, Abschnitt 2.1 | Das Ziel von 99,9 Prozent bestätigen und die Betriebsbereitschaft benennen, die es stützt | IT-CT |
| Softwaregeschützte Schlüssel bei T3, Abschnitt 1.1 | Die abweichende Vertrauensgrenze softwaregeschützter Schlüssel bei Vertraulichkeit sehr hoch als Entscheidung mit benanntem Verantwortlichen dokumentieren | IT-CT |
| Nichtproduktive Umgebungen, KEY-06 und KEY-75 | Den wiederholten Aufbau mit 90 Tagen Aufbewahrung, aktivem Löschschutz und gesetzter Sperre bestätigen und die Namensvergabe je Bereitstellung festlegen | IT-CT |
| Alarmierung, Abschnitt 1.9 | Die Alarmregeln einrichten und die Erstschwellenwerte nach der Messperiode bestätigen. Die Zuordnung der Empfängerklassen wirkt erst mit den in Familie 13 Monitoring & Observability, Abschnitt 1 Sollkatalog – Zielkonfiguration offenen Zustellwegen und Bereitschaftszeiten | IT-CT |
| Nachweis der Gültigkeit von Geheimnissen, KEY-62 | Einen Weg festlegen, der die Einhaltung der Höchstdauer von 365 Tagen belegt, ohne dass die prüfende Stelle ein Leserecht auf die Werte erhält | IT-CT |
| Verzeichnis der Schlüssel und Zertifikate, KEY-42 | Festlegen, welches Verzeichnis die Bank dafür führt und wie ein Eintrag entsteht | IT-CT |

### 5.2 Abgleich mit dem Bestand

Stichtag 07.12.2026. Grundlage ist die Erhebung über den Azure Resource Graph und die
Nacherhebung der Diagnoseeinstellungen je Tresor. Erhoben wurden 106 Tresore in 48
Abonnements. Die Erhebung liest ausschließlich Metadaten und berührt die Datenebene
nicht.

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| KEY-01 Tarif Standard | 101 Tresore im Tarif Standard, 5 im Tarif Premium | Die 5 Abweichungen bewerten und entweder zurückführen oder als Entscheidung dokumentieren |
| KEY-07 Region Germany West Central | 66 Tresore in Germany West Central, 28 in West Europe, 12 in Sweden Central | Die 40 Tresore außerhalb der Sollregion bewerten. Der Befund berührt die Datenschutzklasse und ist vorrangig |
| KEY-10 Integration über Dienstkonten abgeschaltet | Die Freigabe für Datenträgerverschlüsselung ist bei 64 von 106 Tresoren aktiv. Die Freigaben für Bereitstellung und Vorlagenbereitstellung sind nirgends aktiv | Die 64 Tresore prüfen und die Freigabe abschalten, wo sie nicht nachweislich benötigt wird |
| KEY-12 Öffentlicher Netzzugang abgeschaltet | 101 Tresore abgeschaltet, 5 Tresore mit aktivem öffentlichem Netzzugang. Vier davon führen zugleich keine Netzwerkregeln, haben keinen privaten Endpunkt und nutzen Tresorzugriffsrichtlinien statt Rollen. Der fünfte verweigert über Netzwerkregeln und lässt zwei Adressbereiche zu | Die vier offenen Tresore sofort bewerten. Sie fallen an jedem Netz- und Berechtigungspunkt dieses Katalogs gleichzeitig und bilden den schwerwiegendsten Befund der Erhebung. Der fünfte Tresor ist eingeschränkt erreichbar und gesondert zu bewerten |
| KEY-13 Privater Endpunkt | 100 Tresore mit einem privaten Endpunkt, 1 Tresor mit zwei, 6 Tresore ohne. Zwei der sechs haben den öffentlichen Zugang abgeschaltet und sind damit über keinen Pfad erreichbar | Die vier offenen Tresore anbinden oder stilllegen. Bei den zwei abgeschalteten ohne Endpunkt klären, ob sie noch benötigt werden |
| KEY-14 Private Namensauflösung | Eine private Zone für die Namensauflösung der Tresore ist vorhanden | Kein Handlungsbedarf |
| KEY-15 Netzwerkregeln verweigern | 86 Tresore verweigern den Zugriff, 20 Tresore führen keine Netzwerkregeln. Bei 16 der 20 ist der öffentliche Netzzugang abgeschaltet, sie sind dadurch trotz fehlender Regel geschlossen. Bei 4 ist er aktiv. Nur 3 Tresore führen überhaupt Adressregeln, je zwei Bereiche | Bei den 4 offenen Tresoren die Regel setzen, vorrangig aber den öffentlichen Zugang abschalten. Bei den 16 übrigen die Regel ergänzen, damit der Schutz nicht an einer einzigen Einstellung hängt. Die 3 Adressregeln gegen den Sollkatalog prüfen, der keine Ausnahme nach Adresse vorsieht |
| KEY-16 Ausnahme für Dienste des Herstellers abgeschaltet | Nur 2 von 106 Tresoren haben die Ausnahme abgeschaltet, 84 lassen sie zu, 20 führen keine Netzwerkregeln | Die Ausnahme bei 84 Tresoren abschalten. Nach dem Sollkatalog gehört eine Integration, die sie benötigt, nicht zum Standardzugriffspfad |
| KEY-20 Rollenbasierte Autorisierung | 102 Tresore rollenbasiert, 4 Tresore nutzen weiterhin Tresorzugriffsrichtlinien. Es sind dieselben vier Tresore mit aktivem öffentlichem Netzzugang | Die 4 Tresore umstellen, gemeinsam mit der Netzkorrektur |
| KEY-72 Aufbewahrungsfrist 90 Tage | 9 Tresore auf 90 Tagen, 64 auf 30, 8 auf 7, 25 ohne Angabe im Erhebungsergebnis | Nicht belegt, zu prüfen, welcher Wert bei den 25 Tresoren ohne Angabe gilt. Die Frist ist nach der Erstellung nicht änderbar, die 72 Tresore unterhalb von 90 Tagen sind deshalb nur durch Neuaufbau zu korrigieren. Entscheidung über den Umgang erforderlich |
| KEY-73 Löschschutz aktiv | 103 Tresore mit aktivem Löschschutz, 3 ohne Angabe | Die 3 Tresore prüfen und den Löschschutz aktivieren |
| KEY-74 Ressourcensperre | Kein Tresor trägt eine Sperre gegen Löschung | Den Sollwert umsetzen oder ihn gegen den vorhandenen Löschschutz abwägen und gegebenenfalls streichen |
| KEY-81 Weiterleitung der Auditereignisse | Jeder der 106 Tresore trägt genau eine Diagnoseeinstellung. 100 liefern an einen Log-Analytics-Arbeitsbereich, 3 nur an ein Speicherkonto, und 3 haben eine Einstellung ohne jede aktivierte Protokollkategorie. 103 Tresore haben eine Kategorie aktiv, davon 90 die Sammelkategorie aller Protokolle, 4 allein die Auditkategorie und 9 beide. Die Ziele verteilen sich auf 16 Arbeitsbereiche, überwiegend je Workload | Für die 6 Tresore ohne Weiterleitung an einen Arbeitsbereich die Einstellung korrigieren. Vier davon sind dieselben Tresore mit aktivem öffentlichem Netzzugang. Festlegen, ob die Auditkategorie einzeln oder über die Sammelkategorie geliefert wird, damit die Einstellung einheitlich entsteht. Prüfen, ob 16 getrennte Arbeitsbereiche mit der zentralen Auswertung nach KEY-86 vereinbar sind |
| KEY-84 Aufbewahrung 18 Monate | Nicht belegt, zu prüfen. Die Aufbewahrungsdauer liegt im zentralen Log-Management und war nicht Gegenstand dieser Erhebung | Gegen die Erhebung der Familie 13 Monitoring & Observability, Abschnitt 1 Sollkatalog – Zielkonfiguration abgleichen |
| KEY-87 Defender-Plan aktiv | Der Plan ist in allen 48 Abonnements im Tarif Standard aktiv | Kein Handlungsbedarf |
| KEY-46 Keine hardwaregeschützten Schlüssel | Kein hardwaregeschützter Tresor vorhanden | Kein Handlungsbedarf |
| KEY-04 Wirkung der technischen Leitplanken | Von 2394 Bewertungen sind 2361 konform, 28 nicht konform und 5 befreit. Betroffen sind elf Vorgaben, unter anderem Löschschutz, rollenbasierte Autorisierung, Abschaltung des öffentlichen Netzzugangs, aktive Firewall, Protokollierung des Tresors, Ablaufdatum eines Geheimnisses sowie Gültigkeit und Ausstellung von Zertifikaten | Die 28 nicht konformen Bewertungen den Tresoren zuordnen. Die 5 Befreiungen gegen diesen Sollkatalog abgleichen. Der Effekt je Zuweisung ist nicht erhoben und bleibt Prüfpunkt |
| KEY-62 Ablaufdatum und Eigentümer je Geheimnis | Nicht belegt, zu prüfen. Der Resource Graph führt die Objekte eines Tresors nicht. Eine Erhebung wäre nur über die Datenebene möglich und setzt Leserechte voraus, die KEY-25 ausschließt | Den in 5.1 benannten Nachweisweg festlegen. Bis dahin ist die Einhaltung der Höchstdauer nicht prüfbar |
| KEY-22 bis KEY-32 Berechtigungen | Nicht belegt, zu prüfen. Rollenzuweisungen waren nicht Gegenstand dieser Erhebung, sie gehören zur Familie 15 Identity & Access Services, Abschnitt 1 Sollkatalog – Zielkonfiguration | Gegen die Erhebung der Familie 15 Identity & Access Services abgleichen, sobald sie vorliegt |
| KEY-78 Wiederherstellungstest | Nicht belegt, zu prüfen. Ein Testprotokoll liegt nicht vor | Den Test durchführen und das Protokoll ablegen |

Der Bestand weicht an elf von 23 geprüften Punkten ab. Der gewichtigste Befund ist eine
Gruppe von vier Tresoren, die gleichzeitig öffentlich erreichbar sind, keine
Netzwerkregeln führen, keinen privaten Endpunkt haben, Tresorzugriffsrichtlinien statt
Rollen nutzen und ihre Auditereignisse nicht an das zentrale Log-Management liefern. Sie
sind vorrangig zu behandeln, weil bei ihnen kein Schutzmechanismus dieses Katalogs
greift.

Breit verteilt sind drei weitere Abweichungen, nämlich die zugelassene Ausnahme für
Dienste des Herstellers bei 84 Tresoren, die aktive Freigabe für die
Datenträgerverschlüsselung bei 64 und die Aufbewahrungsfrist unterhalb von 90 Tagen bei
72. Die erste und die zweite sind durch Änderung behebbar, die dritte nur durch Neuaufbau.

Die Protokollierung ist entgegen einer früheren Auswertung weitgehend eingerichtet. 100
von 106 Tresoren liefern an einen Arbeitsbereich. Die erste Auswertung beruhte auf einem
Auswertungsfehler des Erhebungsskripts und ist verworfen.

## 6. Verfahrensbezogene Vorgaben

| Thema | Vorgabe |
| --- | --- |
| Störungsbearbeitung | Jede Störung des Tresors wird über den Störungsprozess erfasst und gesteuert, unabhängig davon, wer den Dienst betreibt. Reaktions- und Wiederherstellungszeiten werden gemessen und berichtet. Eine Störung mit erheblicher Auswirkung auf den Geschäftsbetrieb löst die anlassbezogene Berichterstattung an die Leitenden aus |
| Ursachenbehebung | Wird eine Ursache erkannt, wird sie über den Problemprozess untersucht und nachhaltig behoben. Eine vorgeschlagene Lösung wird durch eine andere Person als den Bearbeiter im Vier-Augen-Prinzip geprüft und freigegeben |
| Änderungen | Jede Änderung an einem produktiven Tresor läuft über den Änderungsprozess. Vor der Freigabe werden Nutzen, Priorität und Risiko bewertet und Grund, erwartetes Ergebnis, Risiken, Rückfallmöglichkeiten, Verantwortlichkeiten und Wechselwirkungen dokumentiert. Die Umsetzung erfolgt nur durch autorisierte Personen nach formaler Genehmigung. Eine Notfalländerung wird nachträglich vollständig dokumentiert |
| Freigabe | Vor der Produktivsetzung einer Anwendung, die den Tresor nutzt, wird der Schutzbedarf unter Einbindung der Informationssicherheitsbeauftragten überprüft. Ein Code Review erfolgt zwingend im Vier-Augen-Prinzip durch eine andere Person als die entwickelnde. Nach der Produktivsetzung werden Abweichungen vom Regelbetrieb überwacht |
| Aufbewahrung | Die Aufbewahrungsfrist je Unterlagenart ist in der Verfahrensdokumentation hinterlegt. Greifen für eine Unterlage zwei Fristen, gilt die längere. Die Frist beginnt mit dem Schluss des Kalenderjahres der letzten Änderung |
| Notfall | Ist der Tresor Bestandteil eines kritischen oder wichtigen IT-Assets, wird er jährlich im Notfalltest berücksichtigt. Für jeden Test wird vorab ein Testprotokoll mit Erfolgs- und Abbruchkriterien vereinbart. Das Ergebnis wird protokolliert |
| Wiederanlaufplanung | Für ein notfallrelevantes IT-Asset besteht eine dokumentierte Wiederanlaufplanung, die die Reihenfolge der Wiederaufnahme und die voraussichtliche Gesamtdauer benennt. Eine Wiederherstellung erfolgt nur nach Freigabe des Verantwortlichen für das betroffene Asset |
| Drittbezug | Der Dienst wird über einen Drittbezug erbracht. Die Einstufung, die Aufnahme in das zugehörige Register und die laufende Überwachung der Dienstgüte erfolgen im dafür vorgesehenen Verfahren |
| Schutzbedarfsfeststellung | Der Schutzbedarf wird je Schutzziel einzeln eingestuft, begründet und freigegeben, auch wenn keine Relevanz festgestellt wird. Die Einstufung wird mindestens jährlich wiederholt |

## Anhang: Technische Umsetzungsorte

| Repository | Aufgabe im Zielmodell |
| --- | --- |
| Geteiltes Modul für Key Vault | Tresor, Netzwerkregeln, privater Endpunkt, Löschschutz und Aufbewahrungsfrist |
| Landing-Zone-Repositories | Zuweisung der technischen Leitplanken, private Namensauflösung und zentrale Netzkomponenten |
| Workload-Repositories | Aufruf des Moduls je Workload und Umgebung, Rollenzuweisungen und Diagnoseeinstellung |
| Monitoring-Repository | Alarmregeln und Aktionsgruppen dieses Briefs |

Der Durchsetzungsort einer Vorgabe ist entweder das Modul, die zentrale Zuweisung einer
Leitplanke oder ein Verfahren. Eine Vorgabe ohne einen dieser drei Orte ist nicht
durchsetzbar und gehört in Abschnitt 5.1. Die konkreten Repository- und Modulnamen sind
gegen das Infrastrukturinventar abzugleichen.

Repository-Stand: nicht erhoben.

## Nach dem Einfügen in Confluence zu setzende Makros

| Nr. | Makro-Typ | Platzierung, Überschrift im Dokument | Parameter oder Text | Quelle im Markdown |
| --- | --- | --- | --- | --- |
| 1 | Inhaltsverzeichnis | vor 1. Sollkatalog – Zielkonfiguration | Mindeststufe 2, Höchststufe 2, kein Gliederungsformat | — |
