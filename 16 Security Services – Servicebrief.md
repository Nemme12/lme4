# 16 Security Services – Servicebrief

*DZ HYP | Servicebeschreibung und technischer Sollkatalog*

Fassung 1.0 – Entwurf | 10.12.2026

| Merkmal | Angabe |
| --- | --- |
| Servicefamilie | 16 Security Services |
| Leistungsprofile | P1 Zentrale Sicherheitsüberwachung der Plattform. P2 Erweiterte Detektion für eine einzelne Arbeitslast |
| Service Owner und Ansprechpartner | IT-CT für die technische Erbringung, SO-SEC für die Detektionsinhalte und die Vorfallsbearbeitung |
| Bereitstellung | Haltungsbewertung und Bedrohungserkennung über die Schutzpläne je Abonnement. Detektion und Vorfallsbearbeitung über die zentrale Detektionsumgebung in einem einzigen Arbeitsbereich |
| Standort | Germany West Central für beide Arbeitsbereiche der Detektionsumgebung |
| Angestrebtes Schutzprofil | T3 · I3 · A2 · V2 · D2 |
| Dokumentstatus | Entwurf |
| Produktstatus | freigegeben |
| Reifegrad des Angebots | im Betrieb, erweiterte Detektion je Arbeitslast im Aufbau |

## Kurzbeschreibung

Diese Familie erbringt die Sicherheitsüberwachung der Plattform. Sie bewertet die
Konfiguration aller Ressourcen gegen einen Satz von Prüfungen, erkennt Bedrohungen je
Dienstklasse, führt die Erkennungsergebnisse aller Abonnements in einer einzigen
Detektionsumgebung zusammen, wertet sie gegen Erkennungsregeln aus und erzeugt daraus
Vorfälle, die bearbeitet werden.

Sie unterscheidet sich von allen übrigen fünfzehn Familien dadurch, dass sie keinen
eigenen Gegenstand schützt, sondern die Sichtbarkeit über die Gegenstände der anderen
herstellt. Jede andere Familie beschreibt, wie ihr Dienst konfiguriert sein soll. Diese
Familie beschreibt, woran erkannt wird, dass er es nicht ist, und was dann geschieht.

Daraus folgt die Arbeitsteilung, die dieser Brief durchgehend trägt. IT-CT erbringt die
technische Erbringung in der Cloud, also die Schutzpläne, den Zufluss der Quellen, die
Aufbewahrung, den Netzzugang und den Betrieb der Detektionsumgebung. SO-SEC verantwortet
die Detektionsinhalte und die Vorfallsbearbeitung, also welche Quelle angebunden wird,
welche Regel gilt, wie ein Vorfall eingestuft und wie er abgeschlossen wird. SO-SEC setzt
in der Cloud nichts selbst um.

## Geltungsbereich

Der Brief gilt für die Haltungsbewertung und die Bedrohungserkennung in allen 48
Abonnements der Plattform und für die zentrale Detektionsumgebung mit ihren beiden
Arbeitsbereichen.

Er gilt nicht für die Protokollierung als Betriebsleistung. Ob ein Dienst protokolliert,
wohin er protokolliert und wie lange die Betriebsprotokolle aufbewahrt werden, ist in der
Monitoringfamilie festgelegt. Diese Familie beschreibt allein, welcher Teil dieser
Protokolle als Detektionsquelle dient und was mit ihm geschieht.

Er gilt ebenfalls nicht für die Konfiguration der überwachten Dienste selbst. Dass ein
Speicherkonto verschlüsselt und eine Registrierung privat angebunden ist, steht in deren
eigenen Briefen. Diese Familie stellt fest, ob es so ist.

Zwei Sätze begrenzen den Nutzen dieser Familie, und beide sind in diesem Brief belegt. Eine
Erkennung ohne Bearbeitung erzeugt einen Bestand und keine Sicherheit. Eine Bearbeitung
ohne die Beseitigung der Ursache erzeugt eine Unterdrückung und keine Lösung.

## Lesehilfe

Der Brief trennt vier Ebenen, und die Trennung entscheidet, wer für einen Sollwert
zuständig ist.

Die Bewertungsebene stellt fest, ob eine Ressource ihrer Sollkonfiguration entspricht. Sie
erzeugt einen Befund und ändert nichts.

Die Erkennungsebene stellt fest, ob ein Verhalten auf einen Angriff hindeutet. Sie erzeugt
einen Alarm und ändert nichts.

Die Detektionsebene nimmt Befunde und Alarme auf, wertet sie gegen Regeln aus und erzeugt
Vorfälle. Hier liegt der Inhalt, den SO-SEC verantwortet.

Die Bearbeitungsebene entscheidet über einen Vorfall. Hier liegt das Verfahren, das
SO-SEC verantwortet und dessen technische Mittel IT-CT bereitstellt.

Ein Sollwert dieses Briefs nennt die Ebene, auf der er wirkt. Wo ein Sollwert die
Datenebene eines überwachten Dienstes betrifft, ist er als solcher gekennzeichnet und über
einen Nachweis nach Abschnitt 3.3 geführt.

Zwei Zahlen erscheinen in diesem Brief nicht als Sollwert, weil sie Festlegungen der Bank
und nicht der Plattform sind. Die Fristen für die Behebung eines Befundes je Einstufung
folgen dem Schwachstellenmanagement der Bank. Die Reaktionszeiten je Vorfallsklasse folgen
der Störungsbearbeitung. Beide sind in Abschnitt 5.1 als Festlegung geführt.

## Verhältnis zu den übrigen Steckbriefen

| Thema | Festgelegt in diesem Brief | Festgelegt im anderen Steckbrief |
| --- | --- | --- |
| Protokollierung als Betriebsleistung | Welcher Teil der Protokolle als Detektionsquelle dient und wie lange er in der Detektionsumgebung bleibt | Dass und wohin ein Dienst protokolliert, in Familie 13 Monitoring & Observability, Abschnitt 1.5 Datenaufnahme, Protokollklassen und Agenten |
| Aufbewahrung der Protokolle | Die Aufbewahrung der Detektionstabellen im Detektionsarbeitsbereich | Die Aufbewahrung der Betriebsprotokolle und die Tabellenpläne, in Familie 13 Monitoring & Observability, Abschnitt 1.6 Aufbewahrung und Tabellenpläne |
| Betriebliche Alarmierung | Die Benachrichtigung bei einem Sicherheitsvorfall und bei einem Ausfall der Detektion | Die betriebliche Signalregel und die Empfängerklassen, in Familie 13 Monitoring & Observability, Abschnitt 1.8 Visualisierung, Alarmierung und Betriebsübergabe |
| Erkennung auf einer Maschine | Dass die Endpunkterkennung für alle Abonnements eingeschaltet ist und ihre Ergebnisse in die Detektionsumgebung fließen | Der Schadsoftwareschutz und die Gastkonfiguration auf der Maschine selbst, in Familie 06 Compute Services, Abschnitt 1.7 Schadsoftwareschutz, Schwachstellen und Gastkonfiguration |
| Schwachstellen eines Container-Abbilds | Dass die Prüfung der Registrierungen eingeschaltet ist und ihre Befunde in die Detektionsumgebung fließen | Die Prüfung und die Freigabe eines Abbilds, in Familie 08 Artifact & Container Registry Services, Abschnitt 1.7 Schwachstellenprüfung und Freigabe eines Abbilds |
| Zulassungskontrolle im Cluster | Dass ein nicht freigegebenes Abbild als Befund erscheint | Die Richtliniendurchsetzung im Cluster, in Familie 07 Kubernetes Services, Abschnitt 1.9 Richtliniendurchsetzung im Cluster |
| Auswahl der Identitätsquellen für die Detektion | Dass die Anmelde- und Prüfprotokolle des Verzeichnisses als Detektionsquelle angebunden sind und wer die Auswahl verantwortet | Die Protokollierung der Identitätsebene selbst, in Familie 15 Identity & Access Services, Abschnitt 1.11 Protokollierung und Überwachung der Identitätsebene |
| Rechte auf der Detektionsumgebung | Dass die Rechte getrennt sind nach Lesen, Bearbeiten eines Vorfalls und Ändern einer Regel | Das Rollenmodell und die Vergabeebenen, in Familie 15 Identity & Access Services, Abschnitt 1.5 Rollenmodell, Fachrollen und Vergabeebenen |
| Privilegierter Zugriff auf die Detektionsumgebung | Dass ein Zugriff mit Änderungsrecht auf Regeln zeitlich begrenzt und nachvollziehbar ist | Die Aktivierung einer privilegierten Rolle, in Familie 15 Identity & Access Services, Abschnitt 1.6 Privilegierter Zugriff und Aktivierung von Rollen |
| Auswahl der Netzwerkquellen für die Detektion | Dass die zentrale Verkehrsfilterung und die hybride Anbindung als Detektionsquelle angebunden sind und wer die Auswahl verantwortet | Die Protokollierung und Sichtbarkeit der Netzebene, in Familie 05 Networking & Connectivity, Abschnitt 1.11 Protokollierung, Sichtbarkeit und Alarmierung |
| Isolierung einer Netzwerkzone im Vorfall | Dass die Anordnung bei SO-SEC liegt, auf welchen Befund sie sich stützt und welcher Nachweis sie trägt | Die technischen Hebel und ihre Reihenfolge, in Familie 05 Networking & Connectivity, Abschnitt 1.5 Zentrale Verkehrsfilterung |
| Private Anbindung der Detektionsumgebung | Dass die Detektionsumgebung nicht über das öffentliche Netz erreichbar ist | Der private Endpunkt und die Namenszone, in Familie 05 Networking & Connectivity, Abschnitt 1.8 Private Anbindung der Plattformdienste |
| Schlüssel für die Detektionsdaten | Dass die Detektionsdaten verschlüsselt abliegen und wer über die Schlüsselhoheit entscheidet | Der Tresor, die Schlüsselverwaltung und die Erneuerung, in Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.5 Kryptographie und Schlüsselverwaltung |
| Erkennung an einem Tresor | Dass der Schutzplan für Tresore eingeschaltet ist und seine Alarme in die Detektionsumgebung fließen | Die Protokollierung und Alarmierung am Tresor, in Familie 04 Secrets, Key & Certificate Management, Abschnitt 1.9 Protokollierung und Alarmierung |
| Erkennung an einer Datenbank | Dass die Schutzpläne für die Datenbankdienste eingeschaltet sind | Die Protokollierung der Datenbankfamilie, in Familie 02 Database Services, Abschnitt 1.10 Protokollierung und Metriken |
| Erkennung an einem Speicherkonto | Dass der Schutzplan für Speicherkonten samt Schadsoftwareprüfung beim Hochladen eingeschaltet ist | Die Protokollierung am Speicherkonto, in Familie 01 Storage Services, Abschnitt 1.7 Protokollierung und Metriken |
| Sicherung der Detektionsumgebung | Dass die Detektionsdaten über die Aufbewahrung der Tabellen gehalten werden und keine gesonderte Sicherung tragen | Der Umfang der zentralen Sicherung, in Familie 14 Backup & Recovery Services, Abschnitt 1.5 Umfang der Sicherung |
| Angriff auf die Sicherung | Dass ein Eingriff in die Sicherungsebene als Vorfall erkannt wird | Die Härtung der Tresore und der Nachweis der Abdeckung, in Familie 14 Backup & Recovery Services, Abschnitt 1.3 Härtung der Tresore |
| Erkennung an einer Arbeitslast im Cluster | Dass der Clustersensor für alle Abonnements eingeschaltet ist | Die Protokollierung des Clusters und seiner Datenebene, in Familie 07 Kubernetes Services, Abschnitt 1.12 Protokollierung und Metriken |
| Erkennung an einem Datenanalysedienst | Dass die Schutzpläne der betroffenen Dienstklassen eingeschaltet sind | Die Konfiguration des Datenanalysedienstes, in Familie 11 Data & Analytics Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Erkennung an einem KI-Dienst | Dass der Schutzplan für die KI-Dienste eingeschaltet ist und wo er heute fehlt | Die Konfiguration der KI-Dienste, in Familie 12 AI Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Erkennung an einem angebundenen Server | Dass die Erkennung auch für Server außerhalb von Azure gilt | Die Anbindung und Verwaltung dieser Server, in Familie 10 Hybrid Server Management, Abschnitt 1 Sollkatalog – Zielkonfiguration |

## 1. Sollkatalog – Zielkonfiguration

### 1.1 Schutzprofil und Geltungsbereich

Diese Familie trägt als einzige ein Schutzprofil über dem Regelwert der übrigen Familien.
Der Grund ist, dass sie die Sicherheitsdaten aller fünfzehn anderen Familien
zusammenführt. Wer die Detektionsumgebung liest, liest die Schwachstellen der gesamten
Plattform an einer Stelle. Wer in ihr schreibt, kann einen Angriff unsichtbar machen.

Die Einstufung ist ein Vorschlag dieses Briefs und in Abschnitt 5.1 zu bestätigen, weil
eine Schutzbedarfsfeststellung für die Detektionsumgebung nicht vorliegt.

| Zielklasse | Bedeutung für den Service | Wesentliche Beiträge des Sollkatalogs |
| --- | --- | --- |
| T3 Vertraulichkeit sehr hoch | Die Detektionsumgebung führt die Befunde, Alarme und Protokolle aller Abonnements zusammen. Ihre Offenlegung zeigt einem Angreifer gleichzeitig die Schwachstellen der Plattform und die Logik, mit der er erkannt würde | Abgeschalteter öffentlicher Netzzugang, private Anbindung, getrennte Rechte für Lesen und Ändern, Verschlüsselung der abgelegten Daten, kein Abfluss an eine Stelle außerhalb der Bank |
| I3 Integrität sehr hoch | Ein veränderter oder gelöschter Vorfall und eine abgeschaltete Regel machen einen Angriff unsichtbar. Der Schaden tritt nicht am Datum ein, sondern an der Erkennung, die ausbleibt | Nachvollziehbarkeit jeder Änderung an einer Regel, getrenntes Recht zum Schließen eines Vorfalls, Aufbewahrung der Vorfalls- und Alarmdaten über die Aufbewahrung der Rohdaten hinaus, Überwachung der Detektion auf Ausfall |
| A2 Authentizität hoch | Ein Befund, ein Alarm und ein Vorfall sind einer Quelle und einer bearbeitenden Identität zuzuordnen. Ohne diese Zuordnung ist eine Vorfallsbearbeitung nicht prüfbar | Zuordnung jedes Vorfalls zu einem Bearbeiter, Nachvollziehbarkeit des Schließgrundes, Trennung der selbsttätig geschlossenen von den bearbeiteten Vorfällen |
| V2 Verfügbarkeit hoch | Fällt die Detektion aus, entsteht kein Schaden am Dienst und keine Erkennung. Die Lücke fällt nicht auf, weil ein ausbleibender Alarm wie Ruhe aussieht | Überwachung des Zuflusses je Quelle, Signal bei ausbleibendem Zufluss, Signal bei einer Regel, die nicht mehr läuft, zonenredundante Ablage der Detektionsdaten |
| D2 Datenschutz erhöht | Die Detektionsdaten tragen durchgehend Personenbezug, nämlich Anmeldungen, Geräte, Benutzerkonten und Verhaltensmuster. Sie werden zu einer Verhaltensanalyse verknüpft | Begrenzte Aufbewahrung je Tabelle, Zweckbindung der Auswertung, getrennte Rechte, Verbot der Auswertung zu anderen Zwecken als der Sicherheit |

### 1.2 Abdeckung der Abonnements und Bereitstellung

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| SEC-01 | Geltung der Überwachung | Jedes Abonnement der Plattform ist überwacht. Eine Ausnahme besteht nicht, auch nicht für eine Schulungs- oder Erprobungsumgebung. | IT-CT | T3 · I3 · A2 |
| SEC-02 | Abwählbarkeit | Die Überwachung ist durch die konsumierende Seite nicht abwählbar und nicht herunterzustufen. | IT-CT | I3 · A2 |
| SEC-03 | Aufnahme eines neuen Abonnements | Ein neues Abonnement trägt die Überwachung vom Zeitpunkt seiner Anlage an. Sie entsteht über den zentralen Bereitstellungsweg und nicht durch eine nachgelagerte Handlung. | IT-CT | A2 · V2 |
| SEC-04 | Gleichartigkeit der Konfiguration | Die Überwachung ist in allen Abonnements gleich konfiguriert. Eine abweichende Konfiguration eines einzelnen Abonnements ist eine Abweichung und kein Gestaltungsraum. | IT-CT | I3 · A2 |
| SEC-05 | Durchsetzung über eine Leitplanke | Die Überwachung je Abonnement entsteht und bleibt über eine Leitplanke der Plattform. Ein von Hand gesetzter Zustand gilt nicht als erfüllt. | IT-CT | I3 · V2 |
| SEC-06 | Nachweis der Abdeckung | Zu jedem Zeitpunkt ist je Abonnement nachweisbar, welche Schutzpläne auf welcher Stufe stehen und ob die Ressourcenabdeckung vollständig ist. | IT-CT | A2 |
| SEC-07 | Standort der Detektionsumgebung | Die Detektionsumgebung liegt im Regelstandort. Eine Verarbeitung der Detektionsdaten außerhalb des vereinbarten Raums besteht nicht. | IT-CT | T3 · D2 |
| SEC-08 | Zahl der Detektionsumgebungen | Es besteht genau eine produktive Detektionsumgebung für die gesamte Plattform. Eine zweite produktive Umgebung neben ihr besteht nicht. | IT-CT | I3 · A2 |
| SEC-09 | Umgebung für Erprobung | Eine getrennte Umgebung für die Erprobung von Erkennungsinhalten ist zulässig. Sie trägt keine produktive Bearbeitung und ist als Erprobungsumgebung erkennbar benannt. | IT-CT | I3 |
| SEC-10 | Trennung von der Betriebsüberwachung | Die Detektionsumgebung ist von den Arbeitsbereichen der Betriebsüberwachung getrennt. Ein Arbeitsbereich trägt entweder Betriebsprotokolle oder Detektionsdaten, nicht beides. | IT-CT | T3 · D2 |

### 1.3 Haltungsbewertung und Befunde

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| SEC-11 | Bewertung der Konfiguration | Die Konfiguration jeder Ressource wird fortlaufend gegen einen Satz von Prüfungen bewertet. Die Bewertung läuft ohne Zutun der konsumierenden Seite. | Microsoft | A2 · I3 |
| SEC-12 | Umfang des Prüfsatzes | Der Prüfsatz umfasst den Grundumfang des Herstellers und den Sicherheitsmaßstab, den die Bank als führend festgelegt hat. Welcher Maßstab das ist, ist festzulegen. | SO-SEC | I3 · A2 |
| SEC-13 | Eigene Prüfungen | Prüfungen, die eine Festlegung dieser Briefe abbilden und im Grundumfang des Herstellers fehlen, werden ergänzt. Welche das sind, folgt aus den Sollwerten der übrigen Familien. | SO-SEC | I3 |
| SEC-14 | Befund je Ressource | Ein Befund ist einer einzelnen Ressource, ihrem Abonnement und ihrer verantwortlichen Stelle zuzuordnen. Ein Befund ohne zuordenbare Verantwortung ist nicht bearbeitbar. | IT-CT | A2 |
| SEC-15 | Zuordnung über die Kennzeichnung | Die Zuordnung eines Befundes zu einer verantwortlichen Stelle erfolgt über die Pflichtkennzeichen der Ressource. Welches Kennzeichen die Verantwortung trägt, ist festzulegen. | IT-CT | A2 |
| SEC-16 | Einstufung eines Befundes | Jeder Befund trägt eine Einstufung, die sich aus der Bewertung des Herstellers und dem Schutzbedarf der betroffenen Ressource ergibt. Die Einstufung allein des Herstellers genügt nicht. | SO-SEC | I3 · A2 |
| SEC-17 | Frist für die Behebung | Zu jeder Einstufung besteht eine Frist, innerhalb der ein Befund behoben wird. Die Fristen folgen dem Schwachstellenmanagement der Bank und sind festzulegen. | SO-SEC | I3 |
| SEC-18 | Weg der Behebung | Ein Befund wird über den zentralen Bereitstellungsweg behoben. Eine Behebung am Portal ist keine Behebung, weil der nächste Lauf des Bereitstellungswegs sie überschreibt. | IT-CT | I3 · A2 |
| SEC-19 | Ausnahme von einer Prüfung | Eine Ausnahme ist benannt, begründet, einer Verantwortung zugeordnet und befristet. Sie gilt für eine einzelne Ressource und eine einzelne Prüfung, nicht für eine Ressourcenart. | SO-SEC | I3 · A2 |
| SEC-20 | Nachhalten der Befunde | Der Bestand der offenen Befunde ist je verantwortlicher Stelle und je Einstufung sichtbar, einschließlich der Befunde, deren Frist überschritten ist. | SO-SEC | A2 |
| SEC-21 | Gesamtwert je Abonnement | Der Haltungswert je Abonnement wird fortlaufend erhoben. Er dient der Verlaufsbeobachtung und ist kein Freigabekriterium, weil er Befunde unterschiedlichen Gewichts zusammenfasst. | IT-CT | A2 |

Ein Haltungswert ist eine Verhältniszahl über ungleich schwere Prüfungen. Ein Abonnement
mit wenigen Ressourcen und einem schweren Befund kann einen höheren Wert tragen als ein
Abonnement mit vielen Ressourcen und ausschließlich leichten Befunden. Der Wert zeigt
deshalb eine Richtung und keine Risikolage. Der Sollwert SEC-20 trägt die Risikolage, nicht
SEC-21.

### 1.4 Bedrohungserkennung je Dienstklasse

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| SEC-22 | Grundschutz je Abonnement | Jedes Abonnement trägt den Grundumfang der Haltungsbewertung und der Bestandserkennung auf der höheren Stufe. | IT-CT | I3 · A2 |
| SEC-23 | Erkennung auf Maschinen | Die Bedrohungserkennung für Maschinen ist in jedem Abonnement auf der höheren Stufe eingeschaltet, einschließlich der Prüfung der Maschinen ohne Agenten. | IT-CT | I3 · A2 |
| SEC-24 | Erkennung auf angebundenen Servern | Die Erkennung gilt auch für Server außerhalb von Azure, die über die Anbindung verwaltet werden. Ein angebundener Server ist kein Sonderfall. | IT-CT | I3 · A2 |
| SEC-25 | Erkennung auf Speicherkonten | Die Erkennung für Speicherkonten ist eingeschaltet, einschließlich der Prüfung auf Schadsoftware beim Hochladen und der Erkennung sensibler Inhalte. | IT-CT | T3 · I3 |
| SEC-26 | Erkennung auf Datenbankdiensten | Die Erkennung ist für alle angebotenen Datenbankdienste eingeschaltet, unabhängig von der Datenbankmaschine. | IT-CT | T3 · I3 |
| SEC-27 | Erkennung auf Tresoren | Die Erkennung für die Tresore der Geheimnisverwaltung ist eingeschaltet, mit Abrechnung je Tresor. | IT-CT | T3 · I3 |
| SEC-28 | Erkennung auf Containerlasten | Die Erkennung für Containerlasten ist eingeschaltet, einschließlich des Sensors im Cluster und der Prüfung der Abbilder in den Registrierungen. | IT-CT | I3 · A2 |
| SEC-29 | Erkennung auf der Verwaltungsebene | Die Erkennung auf der Verwaltungsebene ist je Abonnement eingeschaltet. Sie erkennt Handlungen an den Ressourcen selbst und nicht in ihnen. | IT-CT | I3 · A2 |
| SEC-30 | Erkennung auf KI-Diensten | Die Erkennung für die KI-Dienste ist in jedem Abonnement eingeschaltet, in dem ein KI-Dienst betrieben wird. Kein anderer Schutzplan trägt diese Funktion. | IT-CT | T3 · I3 |
| SEC-31 | Erkennung auf Anwendungsdiensten | Die Erkennung für die Anwendungsdienste ist eingeschaltet. | IT-CT | I3 · A2 |
| SEC-32 | Erkennung auf Schnittstellen | Ob die Erkennung für veröffentlichte Schnittstellen eingeschaltet wird, ist nach dem Bestand der veröffentlichten Schnittstellen festzulegen. | SO-SEC | T3 · I3 |
| SEC-33 | Abgelöste Schutzpläne | Ein Schutzplan, dessen Funktion auf einen anderen übergegangen ist, wird auf die niedrige Stufe zurückgesetzt. Eine Doppelabrechnung ohne zusätzliche Funktion besteht nicht. | IT-CT | A2 |
| SEC-34 | Prüfung der Dateiintegrität | Ob die Prüfung der Dateiintegrität auf Maschinen eingeschaltet wird, ist festzulegen. Sie ist Teil des Schutzplans für Maschinen und heute nicht in Anspruch genommen. | SO-SEC | I3 |

Die Sollwerte SEC-23 bis SEC-31 beschreiben je Dienstklasse einen eingeschalteten
Schutzplan. Ein eingeschalteter Schutzplan erzeugt Alarme und verhindert nichts. Was aus
einem Alarm folgt, steht in den Abschnitten 1.7 und 1.8. Wo eine Verhinderung in der
Dienstklasse selbst möglich ist, steht sie im Brief dieser Familie und nicht hier.

### 1.5 Zufluss der Detektionsquellen

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| SEC-35 | Zusammenführung der Befunde | Die Befunde und Alarme aller Abonnements fließen in die eine produktive Detektionsumgebung. Ein Abonnement, dessen Ergebnisse dort nicht ankommen, ist unüberwacht. | IT-CT | A2 · V2 |
| SEC-36 | Gleichartigkeit des Zuflusses | Der Zufluss ist in allen Abonnements gleich eingerichtet und zeigt auf dasselbe Ziel. Ein abweichendes Ziel eines einzelnen Abonnements ist eine Abweichung. | IT-CT | A2 · V2 |
| SEC-37 | Umfang des Zuflusses | Der Zufluss umfasst die Bewertungen, die Alarme, die Teilbewertungen, den Haltungswert und die Bewertung der regulatorischen Konformität, je samt ihren Zeitpunktaufnahmen. | IT-CT | A2 |
| SEC-38 | Auswahl der Detektionsquellen | Welche Protokollquelle der Plattform als Detektionsquelle angebunden wird, verantwortet SO-SEC. Die Anbindung erbringt IT-CT. | SO-SEC | I3 · A2 |
| SEC-39 | Verzeichnisquellen | Die Anmelde- und Prüfprotokolle des Verzeichnisses sind angebunden, einschließlich der nicht interaktiven Anmeldungen und der Anmeldungen technischer Identitäten. | IT-CT | T3 · I3 · A2 |
| SEC-40 | Netzwerkquellen | Die Protokolle der zentralen Verkehrsfilterung und der veröffentlichenden Lastverteilung sind angebunden. | IT-CT | I3 · A2 |
| SEC-41 | Endpunktquellen | Die Ergebnisse der Endpunkterkennung des Herstellers sind angebunden, einschließlich der Ereignisse zu Prozessen, Dateien, Netzverbindungen und Anmeldungen auf dem Endpunkt. | IT-CT | I3 · A2 |
| SEC-42 | Quellen aus Fremdprodukten | Ein Fremdprodukt wird über eine beschriebene Schnittstelle angebunden. Je Fremdprodukt ist der Weg benannt, über den es einliefert. | IT-CT | I3 · A2 |
| SEC-43 | Bedrohungsinformationen | Bedrohungsinformationen des Herstellers sind angebunden und stehen den Erkennungsregeln zur Verfügung. | IT-CT | I3 |
| SEC-44 | Nachweis der angebundenen Quellen | Der Nachweis der angebundenen Quellen stützt sich auf die belegten Tabellen der Detektionsumgebung und nicht auf die Liste der eingetragenen Anbindungen. | IT-CT | A2 · V2 |
| SEC-45 | Überwachung des Zuflusses | Je Quelle wird überwacht, dass Daten eintreffen. Ein ausbleibender Zufluss erzeugt ein Signal, weil eine ausgefallene Quelle wie Ruhe aussieht. | IT-CT | V2 · A2 |
| SEC-46 | Zweckbindung der Detektionsdaten | Die Detektionsdaten werden allein zur Erkennung und Bearbeitung von Sicherheitsvorfällen ausgewertet. Eine Auswertung zu Zwecken der Leistungs- oder Verhaltenskontrolle besteht nicht. | SO-SEC | D2 |
| SEC-47 | Kein Abfluss nach außen | Die Detektionsdaten verlassen die Plattform nicht an eine Stelle außerhalb der Bank. Eine Weitergabe an einen Dienstleister setzt eine eigene Festlegung voraus. | IT-CT | T3 · D2 |

Der Sollwert SEC-44 ist der tragende dieses Abschnitts und folgt aus einem Befund. Die
Liste der eingetragenen Anbindungen führt fünf Quellen, während die Detektionsumgebung
Daten aus deutlich mehr Quellsystemen trägt. Ein Teil der Quellen fließt über eine
Diagnoseeinstellung oder über die Verbundanbindung an die Erkennungsplattform des
Herstellers und erscheint in dieser Liste nicht. Wer die Abdeckung aus der Liste herleitet,
unterschätzt sie. Wer sie aus den belegten Tabellen herleitet, sieht den tatsächlichen
Zustand.

### 1.6 Aufbewahrung der Detektionsdaten

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| SEC-48 | Aufbewahrung je Tabelle | Die Aufbewahrung wird je Tabelle festgelegt und nicht über den Vorgabewert der Umgebung. Der Vorgabewert gilt nur für Tabellen ohne eigene Festlegung. | IT-CT | I3 · A2 |
| SEC-49 | Aufbewahrung der Rohdaten | Die Rohdaten der Detektionsquellen bleiben so lange unmittelbar abfragbar, wie eine Untersuchung sie braucht. Der Wert folgt der Vorgabe der Bank zur Aufbewahrung von Sicherheitsprotokollen und ist festzulegen. | SO-SEC | I3 · A2 |
| SEC-50 | Aufbewahrung der Vorfallsdaten | Die Vorfalls- und Alarmdaten bleiben länger abfragbar als die Rohdaten, auf denen sie beruhen, weil sie die Nachweisführung tragen. | IT-CT | I3 · A2 |
| SEC-51 | Gesamtaufbewahrung | Über die unmittelbar abfragbare Zeit hinaus bleiben die Daten in einer nachgelagerten Ablage verfügbar. Die Gesamtdauer ist je Tabelle festgelegt. | IT-CT | I3 · A2 |
| SEC-52 | Verhältnis von Vorfall und Rohdaten | Zu einem Vorfall, der noch abfragbar ist, sind die Rohdaten seiner Entstehung nicht notwendigerweise noch vorhanden. Dieser Abstand ist bekannt und bei der Nachweisführung berücksichtigt. | SO-SEC | A2 |
| SEC-53 | Löschung nach Fristende | Nach Ablauf der Gesamtaufbewahrung werden die Daten gelöscht. Eine unbegrenzte Aufbewahrung von Detektionsdaten mit Personenbezug besteht nicht. | IT-CT | D2 |
| SEC-54 | Kostenwirkung der Aufbewahrung | Die Aufbewahrung ist mengenabhängig. Eine Verlängerung der Frist oder die Anbindung einer mengenstarken Quelle verändert die Kosten und ist als Entscheidung geführt. | IT-CT | V2 |

Der Abstand nach SEC-52 ist keine Lücke, sondern eine Eigenschaft der Ablage. Ein Vorfall
trägt seine Zusammenfassung, seine Einstufung und seinen Abschluss. Die Einzelereignisse,
aus denen er entstand, unterliegen der Frist ihrer eigenen Tabelle. Eine Untersuchung, die
Monate nach einem Vorfall beginnt, findet den Vorfall und nicht mehr seine Grundlage. Wer
eine längere Nachweisführung braucht, verlängert die Frist der Rohdatentabelle und nicht
die des Vorfalls.

### 1.7 Analyseregeln und Erkennungsinhalte

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| SEC-55 | Verantwortung für die Erkennungsinhalte | Die Erkennungsregeln verantwortet SO-SEC. IT-CT stellt die Umgebung bereit, in der sie laufen, und ändert ihren Inhalt nicht. | SO-SEC | I3 · A2 |
| SEC-56 | Abdeckung nach Angriffstaktik | Der Regelsatz deckt die Angriffstaktiken ab, die für die Plattform in Betracht kommen. Welche das sind, folgt aus einer Betrachtung der Angriffswege und ist festzulegen. | SO-SEC | I3 |
| SEC-57 | Abdeckung nach Dienstklasse | Zu jeder Dienstklasse, die die Plattform anbietet, besteht mindestens eine Erkennung. Eine Dienstklasse ohne Erkennung ist benannt und begründet. | SO-SEC | I3 · A2 |
| SEC-58 | Datengrundlage je Regel | Zu jeder Regel ist benannt, welche Quelle sie voraussetzt. Eine Regel, deren Quelle nicht fließt, läuft leer und erzeugt den Eindruck einer Erkennung. | SO-SEC | V2 · A2 |
| SEC-59 | Prüfung auf Leerlauf | Es wird regelmäßig geprüft, ob jede aktive Regel auf eine belegte Quelle zugreift. Der Nachweis stützt sich auf die Belegung der Tabellen. | SO-SEC | V2 · A2 |
| SEC-60 | Zustand einer Regel | Eine Regel ist entweder aktiv oder entfernt. Eine abgeschaltete Regel, die im Bestand bleibt, verdeckt, ob eine Erkennung gewollt ist oder vergessen wurde. | SO-SEC | I3 · A2 |
| SEC-61 | Einstufung je Regel | Jede Regel trägt eine Einstufung, die sich am möglichen Schaden und nicht an der Häufigkeit des Auslösens orientiert. | SO-SEC | I3 |
| SEC-62 | Erprobung vor der Inbetriebnahme | Eine neue oder geänderte Regel wird vor der produktiven Inbetriebnahme in der Erprobungsumgebung geprüft. | SO-SEC | I3 · A2 |
| SEC-63 | Nachvollziehbarkeit einer Änderung | Jede Änderung an einer Regel ist nachvollziehbar, einschließlich Zeitpunkt, handelnder Identität und vorherigem Stand. Der Weg dieser Nachvollziehbarkeit ist festzulegen. | SO-SEC | I3 · A2 |
| SEC-64 | Gleichstand der Umgebungen | Der Regelsatz der Erprobungsumgebung und der produktiven Umgebung ist nicht notwendigerweise gleich. Ein Unterschied ist gewollt und benannt, ein gleicher Stand beider Umgebungen ist kein Ziel. | SO-SEC | I3 |
| SEC-65 | Überwachung der Regelausführung | Es wird überwacht, dass jede aktive Regel tatsächlich läuft. Eine Regel, deren Ausführung scheitert, erzeugt ein Signal. | IT-CT | V2 · A2 |
| SEC-66 | Verknüpfende Erkennung | Die regelübergreifende Verknüpfung des Herstellers ist eingeschaltet. Sie erkennt Angriffsketten, die keine einzelne Regel erkennt. | SO-SEC | I3 |
| SEC-67 | Beobachtungslisten | Eine Liste bekannter, bewusst ausgenommener Merkmale ist benannt, befristet und begründet. Sie ist kein dauerhafter Ersatz für eine genauere Regel. | SO-SEC | I3 · A2 |

Der Sollwert SEC-58 ist der kritische dieses Abschnitts. Eine Erkennungsregel ist eine
Abfrage auf eine Tabelle. Fließt diese Tabelle nicht, läuft die Abfrage ohne Ergebnis, und
das ist von einem ruhigen Betrieb nicht zu unterscheiden. Die Regel erscheint aktiv, der
Bestand der Regeln erscheint vollständig, und die Erkennung besteht nicht. Deshalb genügt
die Zahl der aktiven Regeln als Nachweis nicht, und SEC-59 verlangt die Gegenprobe auf der
Wirkungsebene.

### 1.8 Vorfallsbearbeitung

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| SEC-68 | Verantwortung für die Bearbeitung | Die Bearbeitung eines Sicherheitsvorfalls verantwortet SO-SEC. IT-CT stellt die technischen Mittel bereit und führt angeordnete Maßnahmen in der Cloud aus. | SO-SEC | I3 · A2 |
| SEC-69 | Entstehung eines Vorfalls | Aus einem oder mehreren Alarmen entsteht ein Vorfall. Ein Alarm ohne Vorfall wird nicht bearbeitet und bleibt Datenbestand. | SO-SEC | A2 |
| SEC-70 | Zuweisung eines Bearbeiters | Jeder offene Vorfall trägt einen zugewiesenen Bearbeiter. Ein offener Vorfall ohne Bearbeiter ist unbearbeitet und nicht nur unzugewiesen. | SO-SEC | A2 |
| SEC-71 | Reaktionszeit je Einstufung | Zu jeder Einstufung besteht eine Zeit, innerhalb der die Bearbeitung beginnt. Die Zeiten folgen der Störungsbearbeitung der Bank und sind festzulegen. | SO-SEC | V2 · A2 |
| SEC-72 | Abschluss mit Feststellung | Ein Vorfall wird mit einer Feststellung abgeschlossen, nämlich als echter Treffer, als unschädlich, als Fehltreffer oder als nicht feststellbar. | SO-SEC | A2 · I3 |
| SEC-73 | Begründung des Abschlusses | Ein Abschluss trägt eine Begründung. Ein Abschluss ohne Begründung ist nicht prüfbar und zählt nicht als bearbeitet. | SO-SEC | A2 · I3 |
| SEC-74 | Abschluss ohne Feststellung | Ein Abschluss als nicht feststellbar ist zulässig und begründungspflichtig. Er ist die Ausnahme und nicht der Regelfall für eine Einstufung. | SO-SEC | A2 · I3 |
| SEC-75 | Massenabschluss | Werden mehrere Vorfälle in einem Vorgang abgeschlossen, trägt der Vorgang eine gemeinsame Begründung und ist als Massenabschluss erkennbar. | SO-SEC | A2 · I3 |
| SEC-76 | Echter Treffer | Zu einem Vorfall, der als echter Treffer festgestellt ist, folgt eine Maßnahme und eine Nachbetrachtung. Die Feststellung allein beendet den Vorfall nicht. | SO-SEC | I3 · A2 |
| SEC-77 | Beseitigung der Ursache | Zu einem wiederkehrenden Vorfall wird die Ursache beseitigt. Eine wiederholte Bearbeitung derselben Ursache ist keine Bearbeitung. | SO-SEC | I3 |
| SEC-78 | Übergabe an die Umsetzung | Eine Maßnahme in der Cloud wird an IT-CT übergeben. Der Weg dieser Übergabe und das tragende Werkzeug sind festzulegen. | SO-SEC | A2 · V2 |
| SEC-79 | Isolierung im Vorfall | Die Anordnung einer Isolierung liegt bei SO-SEC, die Ausführung bei IT-CT. Der Befund, auf den sich die Anordnung stützt, ist benannt. | SO-SEC | I3 · V2 |
| SEC-80 | Nachweis der Bearbeitung | Zu jedem Zeitpunkt ist nachweisbar, wie viele Vorfälle offen sind, wie lange sie offen sind und wie viele ohne Bearbeiter sind. | SO-SEC | A2 |
| SEC-81 | Trennung von Erkennung und Abschluss | Das Recht, einen Vorfall abzuschließen, ist von dem Recht getrennt, eine Erkennungsregel zu ändern. Wer eine Regel abschalten und einen Vorfall schließen kann, kann eine Erkennung unsichtbar beenden. | IT-CT | I3 · A2 |
| SEC-82 | Vorfälle der Erprobungsumgebung | Vorfälle, die in der Erprobungsumgebung entstehen, sind als nicht produktiv gekennzeichnet oder werden dort nicht erzeugt. Ein unbearbeiteter Bestand in einer Nebenumgebung ist zu vermeiden. | SO-SEC | A2 |

Die Sollwerte SEC-72 bis SEC-75 hängen zusammen und richten sich gegen eine bestimmte
Form. Ein Vorfall mit hoher Einstufung, der ohne Feststellung und ohne Begründung
geschlossen wird, sieht im Bestand wie ein bearbeiteter Vorfall aus. Geschieht das
einzeln, ist es ein Versäumnis. Geschieht es für eine ganze Gruppe gleichartiger Vorfälle
an einem Tag, ist es eine Entscheidung, die als solche festgehalten gehört. SEC-75
verlangt deshalb nicht, dass ein Massenabschluss ausbleibt, sondern dass er erkennbar ist.

### 1.9 Selbsttätiges Schließen und Unterdrückung

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| SEC-83 | Zulässigkeit des selbsttätigen Schließens | Eine Regel, die Vorfälle ohne menschliche Bearbeitung schließt, ist zulässig. Sie ist ein Mittel gegen Mengen und kein Mittel gegen eine schlechte Erkennung. | SO-SEC | A2 · I3 |
| SEC-84 | Benennung und Begründung | Jede schließende Regel trägt einen Namen, aus dem ihr Gegenstand hervorgeht, und eine Begründung, warum die betroffenen Vorfälle keine Bearbeitung brauchen. | SO-SEC | A2 · I3 |
| SEC-85 | Befristung | Eine schließende Regel, die als vorübergehend eingerichtet wird, trägt eine Frist und einen benannten Verantwortlichen für ihre Aufhebung. Ein Behelf ohne Frist wird zum Dauerzustand. | SO-SEC | I3 · A2 |
| SEC-86 | Technische Wirkung der Frist | Die Frist einer schließenden Regel wirkt technisch oder wird fortlaufend überwacht. Eine Frist, die allein im Namen der Regel steht, wirkt nicht. | IT-CT | I3 · A2 |
| SEC-87 | Begrenzung des Umfangs | Eine schließende Regel wirkt auf eine benannte Vorfallsklasse und nicht auf eine Einstufung als Ganzes. Eine Regel, die alle Vorfälle einer Einstufung schließt, beendet die Erkennung. | SO-SEC | I3 · A2 |
| SEC-88 | Erkennbarkeit im Bestand | Ein selbsttätig geschlossener Vorfall ist im Bestand von einem bearbeiteten Vorfall unterscheidbar. Die Zahl der bearbeiteten Vorfälle wird ohne diese Unterscheidung überschätzt. | IT-CT | A2 |
| SEC-89 | Ursache hinter der Regel | Zu einer schließenden Regel, die eine Störung ausgleicht, ist die Störung als eigener Punkt geführt. Die Regel unterdrückt das Signal und nicht die Ursache. | SO-SEC | I3 |
| SEC-90 | Überprüfung des Bestands | Der Bestand der schließenden Regeln wird regelmäßig überprüft, insbesondere darauf, ob die Lage, die eine Regel begründet hat, noch besteht. | SO-SEC | I3 · A2 |

Dieser Abschnitt ist der einzige dieses Briefs, der sich gegen ein Mittel richtet, das
sachlich richtig ist. Eine Erkennung, die tausende gleichartige Vorfälle erzeugt, ist ohne
ein schließendes Mittel nicht bearbeitbar, und eine Bearbeitung, die in der Menge erstickt,
übersieht den einen Vorfall, der zählt. Das Mittel ist deshalb nötig.

Es kippt an zwei Stellen. Es kippt, wenn der Umfang zu weit gefasst ist, weil dann eine
ganze Vorfallsklasse nicht mehr erkannt wird, obwohl die Regel, die sie erzeugt, aktiv
bleibt. Und es kippt, wenn ein als vorübergehend eingerichteter Behelf bleibt, weil dann
die unterdrückte Störung dauerhaft unbemerkt besteht. SEC-85 bis SEC-89 ziehen genau diese
beiden Grenzen.

### 1.10 Netzzugang und Schutz der Detektionsumgebung

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| SEC-91 | Öffentlicher Netzzugang | Die Detektionsumgebung ist über das öffentliche Netz nicht erreichbar, weder für die Einlieferung noch für die Abfrage. | IT-CT | T3 · I3 |
| SEC-92 | Private Anbindung | Der Zugriff auf die Detektionsumgebung läuft über eine private Anbindung. Für die Erkennungsfunktionen des Herstellers besteht eine eigene private Anbindung. | IT-CT | T3 |
| SEC-93 | Einlieferung aus den Abonnements | Die Einlieferung der Befunde und Alarme aus den Abonnements läuft auf dem internen Pfad der Plattform. | IT-CT | T3 · I3 |
| SEC-94 | Verschlüsselung der abgelegten Daten | Die Detektionsdaten liegen verschlüsselt. Ob ein Schlüssel der Bank zum Einsatz kommt, ist nach dem Schutzprofil dieser Familie festzulegen. | IT-CT | T3 |
| SEC-95 | Rechte auf der Detektionsumgebung | Die Rechte sind getrennt nach Lesen der Daten, Bearbeiten eines Vorfalls und Ändern einer Regel. Ein Recht, das alle drei umfasst, besteht nur für einen benannten, befristeten Zugang. | IT-CT | T3 · I3 |
| SEC-96 | Zugriff von IT-CT | IT-CT hat den Zugriff, den der Betrieb der Umgebung braucht. Ein Leserecht auf die Detektionsinhalte folgt daraus nicht und ist gesondert zu entscheiden. | IT-CT | T3 · D2 |
| SEC-97 | Nachvollziehbarkeit der Zugriffe | Jeder Zugriff auf die Detektionsumgebung und jede Änderung an ihrer Konfiguration ist nachvollziehbar und liegt außerhalb der Reichweite derjenigen, die sie auslösen. | IT-CT | I3 · A2 |
| SEC-98 | Löschschutz | Die Detektionsumgebung trägt einen Schutz gegen versehentliche Löschung. Ihr Verlust beendet die Nachweisführung für den gesamten Aufbewahrungszeitraum. | IT-CT | I3 · V2 |
| SEC-99 | Zonenredundante Ablage | Die Detektionsdaten liegen zonenredundant. Der Ausfall einer Zone beendet die Erkennung nicht. | IT-CT | V2 |

Der Sollwert SEC-97 richtet sich gegen einen Sonderfall dieser Familie. In jedem anderen
Brief ist die Nachvollziehbarkeit eine Frage der Protokollierung. Hier ist sie eine Frage
der Reichweite, weil die Stelle, die die Detektion betreibt, zugleich die Stelle ist, die
ihre eigenen Spuren sehen könnte. Die Protokolle über Zugriffe auf die Detektionsumgebung
gehören deshalb nicht allein in dieselbe Umgebung.

### 1.11 Alarmierung und Benachrichtigung

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| SEC-100 | Benachrichtigung je Abonnement | Je Abonnement ist ein Sicherheitskontakt eingetragen, der eine Funktion und keine Person benennt. | IT-CT | A2 · V2 |
| SEC-101 | Schwelle der Benachrichtigung | Die Schwelle, ab der eine Benachrichtigung ausgeht, ist in allen Abonnements gleich gesetzt. | IT-CT | V2 |
| SEC-102 | Weg der Benachrichtigung | Ein Vorfall erreicht die bearbeitende Stelle über einen Weg, der außerhalb der überwachten Umgebung funktioniert. Eine Benachrichtigung allein innerhalb der betroffenen Umgebung trägt im Vorfall nicht. | IT-CT | V2 · A2 |
| SEC-103 | Signale der Detektionsumgebung | Zum Ausfall des Zuflusses, zum Scheitern einer Regel und zum Überschreiten der Aufnahmemenge bestehen Signale. | IT-CT | V2 |
| SEC-104 | Empfängerklassen | Jedes Signal dieser Familie trägt eine Empfängerklasse und eine Begründung ihrer Einordnung. | IT-CT | V2 |
| SEC-105 | Stille als Zustand | Ein Ausbleiben von Vorfällen über einen festgelegten Zeitraum erzeugt selbst ein Signal, weil es ebenso auf eine ausgefallene Erkennung wie auf einen ruhigen Betrieb hindeutet. | IT-CT | V2 · A2 |

| Signal | Auslöser | Empfängerklasse | Begründung der Einordnung |
| --- | --- | --- | --- |
| Vorfall mit höchster Einstufung | Ein Vorfall der höchsten Einstufung entsteht | Sofortreaktion | Ein laufender Angriff vergrößert seinen Schaden mit jeder Stunde |
| Eingriff in die Detektionsumgebung | Eine Regel wird abgeschaltet, gelöscht oder die Aufbewahrung verkürzt | Sofortreaktion | Ein Eingriff in die Erkennung geht einem Angriff voraus oder verdeckt ihn |
| Eingriff in die Sicherungsebene | Ein Sicherungsobjekt oder ein Aufbewahrungsschutz wird verändert | Sofortreaktion | Der Angriff auf die Rückfallebene geht der Verschlüsselung der Daten voraus |
| Ausfall des Zuflusses einer Quelle | Eine angebundene Quelle liefert über eine festgelegte Zeit keine Daten | Sofortreaktion | Eine ausgefallene Quelle beendet jede Erkennung, die auf ihr beruht, und sieht wie Ruhe aus |
| Vorfall mit hoher Einstufung | Ein Vorfall der hohen Einstufung entsteht | Bereitschaft | Der mögliche Schaden rechtfertigt eine Bearbeitung außerhalb der Arbeitszeit, die Lage ist aber bewertbar |
| Scheitern einer Erkennungsregel | Die Ausführung einer aktiven Regel scheitert wiederholt | Bereitschaft | Die Lücke betrifft eine einzelne Erkennung und nicht die Umgebung |
| Schutzplan heruntergestuft | Ein Schutzplan eines Abonnements wird auf die niedrige Stufe gesetzt | Bereitschaft | Die Erkennung einer ganzen Dienstklasse endet in diesem Abonnement |
| Vorfall ohne Bearbeiter über die Reaktionszeit | Ein offener Vorfall bleibt über die Reaktionszeit seiner Einstufung ohne Bearbeiter | Bereitschaft | Die Bearbeitung hat nicht begonnen, und die Einstufung verlangt sie |
| Aufnahmemenge über der Reservierung | Die tägliche Aufnahmemenge übersteigt die gebuchte Kapazität erheblich | Arbeitstag | Die Wirkung ist zunächst eine Kostenwirkung, nicht ein Erkennungsausfall |
| Befund mit überschrittener Frist | Ein Befund überschreitet die Frist seiner Einstufung | Arbeitstag | Die Frist ist bereits verstrichen, eine Stunde ändert die Lage nicht |
| Neues Abonnement ohne Überwachung | Ein Abonnement besteht ohne vollständige Schutzpläne | Arbeitstag | Die Lücke ist zu schließen, ein unmittelbarer Angriff ist nicht angezeigt |
| Vorübergehende Schließregel über ihrer Frist | Eine als vorübergehend eingerichtete Regel besteht über ihre Frist hinaus | Arbeitstag | Die Unterdrückung läuft seit Längerem, eine sofortige Aufhebung wäre schädlicher als eine geordnete |
| Ausbleiben von Vorfällen | Über einen festgelegten Zeitraum entsteht kein Vorfall | Arbeitstag | Der Zustand ist zu prüfen und nicht zu behandeln, weil er auch ein ruhiger Betrieb sein kann |
| Massenabschluss durchgeführt | Mehr als eine festgelegte Zahl von Vorfällen wird in einem Vorgang geschlossen | Arbeitstag | Der Vorgang ist nachträglich zu würdigen, nicht zu verhindern |
| Veränderung des Haltungswerts | Der Haltungswert eines Abonnements fällt um mehr als eine festgelegte Spanne | Nachrichtlich | Der Wert ist eine Verlaufsgröße und löst keine Maßnahme aus |
| Neue Prüfung im Prüfsatz | Der Hersteller nimmt eine Prüfung in den Prüfsatz auf | Nachrichtlich | Die entstehenden Befunde laufen über die reguläre Behandlung |

### 1.12 Durchsetzung und Abweichungsnachweis

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| SEC-106 | Durchsetzung über eine Leitplanke | Die Sollwerte dieser Familie, die eine Einstellung je Abonnement betreffen, werden über eine Leitplanke der Plattform durchgesetzt und nicht über eine einmalige Zuweisung. | IT-CT | I3 · A2 |
| SEC-107 | Wirkung auf künftige Abonnements | Eine Leitplanke wirkt auch auf Abonnements, die nach ihrer Einrichtung entstehen. Eine einmalige Zuweisung auf den Bestand erfüllt den Sollwert nicht. | IT-CT | I3 · V2 |
| SEC-108 | Durchsetzungsort je Sollwert | Zu jedem Sollwert dieser Familie ist der Ort benannt, an dem er durchgesetzt wird. | IT-CT | A2 |
| SEC-109 | Sollwerte der Inhaltsebene | Die Sollwerte zu Erkennungsinhalten und zur Vorfallsbearbeitung sind als Sollwerte der Inhaltsebene gekennzeichnet. Sie sind nicht über eine Leitplanke durchsetzbar und über einen Nachweis geführt. | SO-SEC | A2 |
| SEC-110 | Abweichungsnachweis | Jede Abweichung von einem Sollwert dieser Familie ist benannt, begründet, einer Verantwortung zugeordnet und befristet. | SO-SEC | I3 · A2 |
| SEC-111 | Technische Wirkung der Frist | Die Frist einer Abweichung wirkt technisch oder wird fortlaufend überwacht. | IT-CT | I3 |
| SEC-112 | Fortlaufender Nachweis | Der Nachweis der Abdeckung ist fortlaufend abrufbar. Er umfasst die Schutzpläne je Abonnement, die belegten Tabellen der Detektionsumgebung, den Bestand und Zustand der Regeln und den Bestand der offenen Vorfälle. | IT-CT | A2 |

Der Sollwert SEC-112 benennt vier Nachweise, und drei von ihnen liegen nicht in der
Konfigurationsdatenbank der Plattform. Die Schutzpläne sind je Abonnement einzeln
abzurufen, die Regeln und Vorfälle über die Unterpfade der Detektionsumgebung, und die
belegten Tabellen über eine Abfrage auf die Umgebung selbst. Ein Nachweis für diese Familie
läuft deshalb nicht über eine einzige Abfrage.

### 1.13 Leistungsgrenzen und Kapazität

| Grenze | Bedeutung für Workloads |
| --- | --- |
| Die Haltungsbewertung läuft in Abständen und nicht fortlaufend | Eine behobene Fehlkonfiguration verschwindet nicht unmittelbar aus dem Befundbestand. Der Befund gilt bis zum nächsten Bewertungslauf |
| Ein Schutzplan erkennt und verhindert nicht | Ein Alarm belegt, dass etwas aufgefallen ist, nicht dass es verhindert wurde. Die Verhinderung liegt in der Konfiguration des überwachten Dienstes |
| Die Erkennung auf der Datenebene eines Dienstes ist begrenzt | Was innerhalb einer Anwendung, einer Datenbank oder eines Containers geschieht, erreicht die Erkennung nur, soweit der Dienst es nach außen meldet |
| Die Aufnahme ist mengenabhängig abgerechnet | Eine neue Quelle mit hohem Volumen verändert die Kosten unmittelbar. Die Entscheidung über eine Anbindung ist immer auch eine Kostenentscheidung |
| Die Aufbewahrung der Rohdaten ist kürzer als die der Vorfälle | Eine Untersuchung, die lange nach einem Vorfall beginnt, findet den Vorfall und nicht mehr seine Einzelereignisse |
| Eine Erkennungsregel wirkt erst ab ihrer Inbetriebnahme | Ein Angriff, der vor der Einrichtung einer Regel stattfand, wird durch sie nicht nachträglich erkannt, auch wenn die Daten noch vorliegen |
| Die Erkennung ist auf die angebundenen Quellen begrenzt | Eine Ressourcenart, deren Protokolle nicht angebunden sind, erzeugt keine Erkennung, unabhängig vom Regelbestand |
| Ein Vorfall ist keine Bewertung des Geschäftsrisikos | Die Einstufung folgt dem technischen Befund. Welche fachliche Bedeutung ein betroffenes System hat, trägt die konsumierende Seite bei |
| Die Detektionsumgebung ist eine einzelne Umgebung in einer Region | Ihr regionaler Ausfall beendet die Erkennung für die Dauer des Ausfalls. Eine zweite Umgebung in einer anderen Region besteht nicht |
| Die Überwachung ersetzt keine Prüfung durch eine unabhängige Stelle | Die Wirksamkeit der Detektion wird von derselben Stelle gestaltet, die sie betreibt. Eine unabhängige Beurteilung ist nicht Teil dieser Familie |

## 2. Servicelevel, Leistung und Wiederanlauf

### 2.1 Servicelevel und Abhängigkeiten

| Kennzahl | Standardprofil | Grenze |
| --- | --- | --- |
| Verfügbarkeit der Detektionsumgebung | Die Zusage des Herstellers für den Arbeitsbereich der Protokollablage | Die Zusage gilt für die Abfragbarkeit, nicht für die Vollständigkeit des Zuflusses |
| Verzögerung des Zuflusses | Von wenigen Minuten bis zu mehreren Stunden je Quelle | Die Verzögerung ist je Quelle verschieden und vom Hersteller bestimmt. Eine Erkennung wirkt nie unmittelbar am Ereignis |
| Verzögerung der Haltungsbewertung | Die Bewertung läuft in Abständen von mehreren Stunden | Eine Fehlkonfiguration bleibt bis zum nächsten Lauf unentdeckt und nach ihrer Behebung bis zum nächsten Lauf als Befund bestehen |
| Laufhäufigkeit einer Erkennungsregel | Je Regel festgelegt, üblicherweise im Minuten- bis Stundenabstand | Eine Regel erkennt erst beim nächsten Lauf. Die Summe aus Zuflussverzögerung und Laufabstand ist die kürzeste Zeit bis zum Vorfall |
| Reaktionszeit auf einen Vorfall | Nach Einstufung, festzulegen nach der Störungsbearbeitung der Bank | Die Zeit beginnt mit der Entstehung des Vorfalls und nicht mit dem Ereignis, das ihn ausgelöst hat |
| Frist für die Behebung eines Befundes | Nach Einstufung, festzulegen nach dem Schwachstellenmanagement der Bank | Die Behebung erbringt die für die Ressource verantwortliche Stelle und nicht diese Familie |
| Aufbewahrung der Rohdaten | Je Tabelle festgelegt, festzulegen nach der Vorgabe der Bank | Nach Ablauf ist das Einzelereignis nicht mehr abfragbar, auch wenn ein darauf gestützter Vorfall noch besteht |
| Aufbewahrung der Vorfalls- und Alarmdaten | Länger als die der Rohdaten | Der Vorfall bleibt, seine Grundlage nicht. Die Nachweisführung ist dadurch begrenzt |
| Aufnahmemenge | Nach gebuchter Kapazität | Eine erhebliche Überschreitung ist eine Kostenwirkung und kein Erkennungsausfall |
| Wiederanlauf nach Verlust der Detektionsumgebung | Nicht zugesagt, weil kein beschriebener Weg und keine Probe besteht | Die Planungswerte des Abschnitts 2.3 tragen deshalb keinen belegten Wert |

### 2.2 Technische Wiederherstellung nach Fehlerbild

| Fehlerbild | Technische Leistung | Voraussetzung / Grenze |
| --- | --- | --- |
| Eine Quelle liefert keine Daten mehr | Die Anbindung wird wiederhergestellt. Der Zufluss setzt mit der Wiederherstellung ein | Die Daten des Ausfallzeitraums entstehen nicht nach. Die Erkennungslücke bleibt dauerhaft |
| Eine Erkennungsregel scheitert | Die Regel wird berichtigt und läuft erneut | Eine Regel erkennt nur innerhalb des Zeitfensters, das ihre Abfrage umfasst. Zurückliegende Ereignisse außerhalb dieses Fensters werden nicht nachträglich erkannt |
| Eine Regel wurde versehentlich gelöscht | Die Regel wird erneut angelegt | Ein Verlauf der Regelstände besteht nicht gesichert. Die Wiederherstellung stützt sich auf den Bereitstellungsweg oder auf eine erneute Erstellung |
| Ein Vorfall wurde versehentlich geschlossen | Der Vorfall wird wieder geöffnet | Der Vorgang bleibt im Verlauf des Vorfalls sichtbar und ist nicht zu verbergen |
| Ein Schutzplan wurde heruntergestuft | Der Plan wird über den Bereitstellungsweg wieder gesetzt | Die Alarme des Zeitraums ohne Plan entstehen nicht nach |
| Die Aufnahmemenge übersteigt die Kapazität | Die Kapazität wird angepasst oder eine Quelle wird begrenzt | Eine Begrenzung ist eine Erkennungsentscheidung und nicht allein eine Kostenentscheidung |
| Ein einzelnes Abonnement ist nicht überwacht | Die Schutzpläne werden über die Leitplanke gesetzt | Der Zeitraum ohne Überwachung bleibt eine Lücke ohne Nachweis |
| Verlust der Abfragbarkeit der Detektionsumgebung | Der Hersteller stellt die Abfragbarkeit wieder her | Während des Ausfalls entstehen keine Vorfälle. Die eintreffenden Daten sind nach der Wiederherstellung vorhanden, die ausgebliebene Erkennung nicht |
| Regionaler Ausfall | Keine technische Leistung, weil keine zweite Umgebung in einer anderen Region besteht | Die Erkennung endet für die Dauer des Ausfalls vollständig |
| Verlust der Detektionsumgebung als Ressource | Neuanlage über den Bereitstellungsweg, erneute Anbindung der Quellen und erneute Einrichtung der Regeln | Die aufbewahrten Daten sind verloren. Eine Sicherung der Detektionsdaten außerhalb der Aufbewahrung besteht nicht |
| Eine schließende Regel unterdrückt eine echte Erkennung | Die Regel wird aufgehoben, die betroffenen Vorfälle werden erneut bewertet | Die bereits geschlossenen Vorfälle sind nur so lange nachträglich bewertbar, wie ihre Rohdaten bestehen |
| Verdacht auf einen Eingriff in die Detektion | Die Zugriffs- und Änderungsnachweise werden ausgewertet | Die Auswertung setzt voraus, dass die Nachweise außerhalb der Reichweite derjenigen liegen, die den Eingriff vorgenommen haben könnten |

### 2.3 Wiederanlaufkette

| Glied | Zuständig | Technischer Planungswert | Herkunft des Werts |
| --- | --- | --- | --- |
| Feststellung des Ausfalls der Erkennung | IT-CT | festzulegen | Hängt an SEC-45 und SEC-105. Ohne ein Signal auf das Ausbleiben wird ein Erkennungsausfall erst bei der nächsten Betrachtung bemerkt |
| Anlage der Detektionsumgebung | IT-CT | festzulegen | Keine Probe durchgeführt. Der Bereitstellungsweg für diese Umgebung ist nicht belegt |
| Wiederherstellung der privaten Anbindung | IT-CT | festzulegen | Keine Probe durchgeführt |
| Einrichtung der Lösung auf der Umgebung | IT-CT | festzulegen | Keine Probe durchgeführt |
| Erneute Anbindung der Quellen | IT-CT | festzulegen | Je Quelle verschieden. Die Zahl der tatsächlich angebundenen Quellen ist höher als die Zahl der eingetragenen Anbindungen, was den Aufwand bestimmt |
| Erneute Einrichtung der Erkennungsregeln | SO-SEC | festzulegen | Kein gesicherter Stand der Regeln außerhalb der Umgebung belegt |
| Erneute Einrichtung der schließenden Regeln | SO-SEC | festzulegen | Ohne sie entsteht unmittelbar die Vorfallsmenge, gegen die sie eingerichtet wurden |
| Wiederaufnahme der Bearbeitung | SO-SEC | festzulegen | Hängt an der Zuweisung der Rechte nach SEC-95 |
| Wiederherstellung der Nachweisführung | IT-CT | nicht erreichbar | Die aufbewahrten Daten des Zeitraums vor dem Verlust sind nicht wiederherstellbar, weil keine Sicherung außerhalb der Aufbewahrung besteht |

Kein Glied dieser Kette trägt einen belegten Planungswert. Der Grund ist derselbe wie in
den Familien 02, 06, 07 und 08, nämlich eine fehlende Probe. Diese Familie trägt zusätzlich
ein Glied, das auch mit einer Probe nicht erreichbar bleibt. Die aufbewahrten
Detektionsdaten sind nach einem Verlust der Umgebung nicht wiederherstellbar, weil die
Aufbewahrung selbst die einzige Haltung ist und keine zweite Kopie besteht.

Das ist für diese Familie schwerer als für die übrigen. In jeder anderen Familie ist der
Verlust der Protokolle ein Verlust der Nachvollziehbarkeit. Hier ist er zusätzlich der
Verlust des Nachweises, dass eine Erkennung bestand.

## 3. Zuständigkeiten und Beiträge

### 3.1 Zuständigkeitsmatrix

Diese Matrix ist die einzige im gesamten Servicekatalog, in der SO-SEC eigene Zeilen führt.
In allen übrigen Familien erscheint SO-SEC allenfalls mitwirkend, weil dort die
Detektionsinhalte nicht der Gegenstand sind. Hier sind sie es.

Die Grundlinie ist in allen Zeilen dieselbe. Wer in der Cloud eine Einstellung setzt, ist
IT-CT. Wer über den Inhalt der Erkennung und über die Behandlung eines Vorfalls
entscheidet, ist SO-SEC. Die Matrix ist ein vorgeschlagenes Zielmodell und in Abschnitt 5.1
zu entscheiden, weil das Organisationsmodell der Sicherheitsverantwortung noch nicht
abgestimmt ist.

| Aufgabe | IT-CT | Workload-Team | Microsoft | SO-SEC |
| --- | --- | --- | --- | --- |
| Anlage und Betrieb der Detektionsumgebung | führt | – | stellt bereit | wirkt mit |
| Festlegung des Standorts der Detektionsumgebung | führt | – | – | wirkt mit |
| Setzen der Schutzpläne je Abonnement | führt | – | stellt bereit | wirkt mit |
| Festlegung, welche Schutzpläne gelten | wirkt mit | – | – | führt |
| Einrichtung der Leitplanke für die Schutzpläne | führt | – | – | – |
| Aufnahme eines neuen Abonnements in die Überwachung | führt | beantragt | – | – |
| Nachweis der Abdeckung je Abonnement | führt | – | – | wirkt mit |
| Erbringung der Haltungsbewertung | – | – | führt | – |
| Festlegung des führenden Prüfmaßstabs | wirkt mit | – | – | führt |
| Ergänzung eigener Prüfungen | setzt um | – | – | führt |
| Einstufung eines Befundes | wirkt mit | – | stellt bereit | führt |
| Festlegung der Fristen für die Behebung | – | – | – | führt |
| Zuordnung eines Befundes zu einer Stelle | führt | wirkt mit | – | – |
| Behebung eines Befundes an einer Plattformressource | führt | – | – | – |
| Behebung eines Befundes an einer Arbeitslastressource | wirkt mit | führt | – | – |
| Nachhalten der offenen Befunde | wirkt mit | wirkt mit | – | führt |
| Genehmigung einer Ausnahme von einer Prüfung | wirkt mit | beantragt | – | führt |
| Erbringung der Bedrohungserkennung | – | – | führt | – |
| Auswahl der Detektionsquellen | setzt um | – | – | führt |
| Anbindung einer Detektionsquelle | führt | wirkt mit | stellt bereit | beantragt |
| Anbindung der Verzeichnisquellen | führt | – | stellt bereit | beantragt |
| Anbindung der Netzwerkquellen | führt | – | stellt bereit | beantragt |
| Anbindung der Endpunktquellen | führt | – | stellt bereit | beantragt |
| Anbindung einer Quelle einer Arbeitslast | führt | stellt bereit | – | beantragt |
| Anbindung eines Fremdprodukts | führt | – | – | beantragt |
| Nachweis der tatsächlich angebundenen Quellen | führt | – | – | wirkt mit |
| Überwachung des Zuflusses je Quelle | führt | – | – | wirkt mit |
| Festlegung der Aufbewahrung je Tabelle | setzt um | – | – | führt |
| Umsetzung der Aufbewahrung je Tabelle | führt | – | stellt bereit | – |
| Löschung nach Ablauf der Aufbewahrung | – | – | führt | – |
| Tragen der Kosten der Aufnahme und Aufbewahrung | führt | wirkt mit | – | wirkt mit |
| Erstellung einer Erkennungsregel | – | – | stellt bereit | führt |
| Änderung einer Erkennungsregel | – | – | – | führt |
| Erprobung einer Regel vor der Inbetriebnahme | stellt bereit | – | – | führt |
| Festlegung der Abdeckung nach Angriffstaktik | – | – | – | führt |
| Benennung der Datengrundlage je Regel | wirkt mit | – | – | führt |
| Prüfung der Regeln auf Leerlauf | wirkt mit | – | – | führt |
| Überwachung der Regelausführung | führt | – | – | wirkt mit |
| Pflege der Beobachtungslisten | – | – | – | führt |
| Entstehung eines Vorfalls aus Alarmen | – | – | führt | wirkt mit |
| Zuweisung eines Bearbeiters | – | – | – | führt |
| Bearbeitung eines Vorfalls | wirkt mit | wirkt mit | – | führt |
| Einstufung eines Vorfalls | – | – | stellt bereit | führt |
| Abschluss eines Vorfalls mit Feststellung | – | – | – | führt |
| Durchführung eines Massenabschlusses | – | – | – | führt |
| Beseitigung der Ursache eines wiederkehrenden Vorfalls | setzt um | setzt um | – | führt |
| Anordnung einer Maßnahme in der Cloud | – | – | – | führt |
| Ausführung einer angeordneten Maßnahme in der Cloud | führt | wirkt mit | – | – |
| Anordnung einer Isolierung einer Netzwerkzone | – | – | – | führt |
| Ausführung einer Isolierung einer Netzwerkzone | führt | – | – | – |
| Beitrag zur Einschätzung der fachlichen Betroffenheit | wirkt mit | führt | – | wirkt mit |
| Einrichtung einer schließenden Regel | setzt um | – | stellt bereit | führt |
| Befristung einer schließenden Regel | wirkt mit | – | – | führt |
| Überwachung der Fristen schließender Regeln | führt | – | – | wirkt mit |
| Überprüfung des Bestands schließender Regeln | – | – | – | führt |
| Abschaltung des öffentlichen Netzzugangs | führt | – | stellt bereit | – |
| Einrichtung der privaten Anbindung | führt | – | stellt bereit | – |
| Trennung der Rechte auf der Detektionsumgebung | führt | – | stellt bereit | beantragt |
| Vergabe eines Rechts auf der Detektionsumgebung | führt | – | – | beantragt |
| Nachvollziehbarkeit der Zugriffe und Änderungen | führt | – | stellt bereit | wirkt mit |
| Einrichtung der Signale dieser Familie | führt | – | – | wirkt mit |
| Festlegung der Empfängerklasse je Signal | wirkt mit | – | – | führt |
| Pflege des Sicherheitskontakts je Abonnement | führt | – | – | wirkt mit |
| Bereitstellung des Werkzeugs für die Befundsteuerung | führt | – | – | beantragt |
| Probe des Wiederaufbaus der Detektionsumgebung | führt | – | – | wirkt mit |
| Beurteilung der Wirksamkeit der Detektion | – | – | – | wirkt mit |

Die letzte Zeile trägt in keiner Spalte den Wert führt, und das ist kein Versehen. Die
Beurteilung, ob die Detektion wirksam ist, kann nicht von derselben Stelle erbracht werden,
die sie gestaltet und betreibt. Welche Stelle sie erbringt, ist in Abschnitt 5.1 geführt
und in diesem Brief nicht entschieden.

### 3.2 Was über den zentralen Bereitstellungsweg entsteht

Über den zentralen Bereitstellungsweg entstehen die Schutzpläne je Abonnement, die
Einlieferung der Befunde und Alarme in die Detektionsumgebung, der Sicherheitskontakt je
Abonnement, die Detektionsumgebung selbst samt ihrer privaten Anbindung und der private
Zugang zu den Erkennungsfunktionen des Herstellers. Diese Gegenstände sind für eine
Arbeitslast nicht gestaltbar und nicht abwählbar.

Über den zentralen Bereitstellungsweg entsteht nicht der Inhalt der Erkennung. Eine
Erkennungsregel, eine schließende Regel, eine Beobachtungsliste und die Einstufung eines
Vorfalls sind Inhalte der Detektionsebene. Sie entstehen in der Detektionsumgebung und
nicht in einem Baustein, und sie sind damit nicht über eine Leitplanke durchsetzbar. Der
Sollwert SEC-109 hält das ausdrücklich fest, damit diese Sollwerte nicht als
durchsetzungsfähig gelesen werden.

Über den zentralen Bereitstellungsweg entsteht ebenfalls nicht die Anbindung einer Quelle,
die in einer Arbeitslast liegt. Sie setzt voraus, dass die Arbeitslast die Quelle überhaupt
erzeugt, und das ist ein Beitrag nach Abschnitt 3.3.

### 3.3 Was die konsumierende Seite bereitstellt

| Kennung | Thema | Beitrag des Workload-Teams | Erwarteter Nachweis |
| --- | --- | --- | --- |
| SEC-113 | Zuordenbare Kennzeichnung | Jede Ressource trägt die Pflichtkennzeichen, über die ein Befund einer verantwortlichen Stelle zugeordnet wird | Vollständige Kennzeichnung je Ressource, geprüft bei der Aufnahme und bei jeder Änderung |
| SEC-114 | Benannte Stelle für Befunde | Eine Stelle ist benannt, die Befunde zu den Ressourcen der Arbeitslast annimmt und behebt, mit einer Vertretung | Eintrag im Aufnahmedokument mit Funktion und Vertretung, keine Einzelperson |
| SEC-115 | Behebung innerhalb der Frist | Befunde an den Ressourcen der Arbeitslast werden innerhalb der Frist ihrer Einstufung behoben | Nachweis der Behebung über den Bereitstellungsweg, nicht über eine Änderung am Portal |
| SEC-116 | Begründung einer Ausnahme | Eine beantragte Ausnahme trägt den fachlichen Grund, die betroffene Ressource, die Dauer und das verbleibende Risiko | Antrag mit Frist und benanntem Verantwortlichen |
| SEC-117 | Fachliche Betroffenheit | Zu einem Vorfall an einer Ressource der Arbeitslast wird beigetragen, welche fachliche Bedeutung das betroffene System hat | Angabe der Kritikalität und der betroffenen Geschäftsprozesse aus der Schutzbedarfsfeststellung |
| SEC-118 | Erreichbarkeit im Vorfall | Eine Erreichbarkeit für Sicherheitsvorfälle besteht auch außerhalb der Arbeitszeit, soweit der Schutzbedarf der Arbeitslast es verlangt | Benannter Weg der Erreichbarkeit samt Abdeckung der Zeiten |
| SEC-119 | Mitwirkung bei einer Maßnahme | Bei einer angeordneten Maßnahme wird mitgewirkt, auch wenn sie den Betrieb der Arbeitslast beeinträchtigt | Benannte Stelle, die über eine Betriebsunterbrechung entscheiden darf |
| SEC-120 | Anwendungseigene Sicherheitsprotokolle | Protokolle, die allein die Anwendung erzeugt und die für eine Erkennung von Bedeutung sind, werden benannt und bereitgestellt | Liste der Protokollarten samt Format und Erzeugungsort |
| SEC-121 | Keine eigene Detektionsumgebung | Eine eigene Umgebung für Erkennung und Vorfallsbearbeitung wird nicht betrieben. Die Erkennung läuft über die zentrale Detektionsumgebung | Erklärung im Aufnahmedokument |
| SEC-122 | Keine Abschaltung eines Schutzplans | Ein Schutzplan wird nicht abgeschaltet und nicht heruntergestuft, auch nicht aus Kostengründen | Erklärung im Aufnahmedokument, geprüft über den Nachweis nach SEC-06 |
| SEC-123 | Kostentragung mengenstarker Quellen | Die Kostenwirkung einer Quelle, die allein wegen der Arbeitslast angebunden wird, wird getragen | Zustimmung zur Kostenwirkung bei der Beantragung der Anbindung |
| SEC-124 | Technische Identitäten der Arbeitslast | Die technischen Identitäten der Arbeitslast sind benannt, damit ihre Anmeldungen in der Erkennung nicht als unbekannt erscheinen | Liste der Identitäten samt Zweck und erwartetem Anmeldemuster |
| SEC-125 | Erwartetes Verhalten | Verhaltensmuster, die in der Arbeitslast regelmäßig und erwartet auftreten und eine Erkennung auslösen könnten, werden vorab benannt | Beschreibung des Musters samt Zeitraum und auslösendem Vorgang |
| SEC-126 | Mitteilung wesentlicher Änderungen | Eine Änderung der Arbeitslast, die ihre Angriffsfläche oder ihre Protokollquellen verändert, wird vor der Umsetzung mitgeteilt | Mitteilung über den Änderungsweg der Plattform |

Der Beitrag nach SEC-125 ist der am häufigsten unterschätzte. Eine Arbeitslast, die
monatlich in einem Vorgang große Datenmengen bewegt, erzeugt dabei ein Muster, das von
einem Abfluss von Daten nicht zu unterscheiden ist. Wird das Muster vorab benannt, entsteht
eine Ausnahme mit Begründung. Wird es nicht benannt, entsteht ein Vorfall mit hoher
Einstufung, der Bearbeitungszeit verbraucht und am Ende als unschädlich abgeschlossen wird.
Die dritte Möglichkeit ist die schlechteste, nämlich eine schließende Regel, die das Muster
dauerhaft unterdrückt und damit auch den echten Abfluss.

## 4. Herstellerleistung, Vertrag und Kosten

### 4.1 Herstellerleistung und Datenverarbeitung

| Bereich | Beschreibung |
| --- | --- |
| Haltungsbewertung | Microsoft Defender for Cloud erbringt die fortlaufende Bewertung der Konfiguration gegen einen Prüfsatz, die Verdichtung zu einem Haltungswert und die Bewertung gegen Konformitätsmaßstäbe |
| Bedrohungserkennung | Microsoft Defender for Cloud erbringt die Erkennung je Dienstklasse über die Schutzpläne. Der Umfang der Erkennung je Plan ist Leistung des Herstellers und nicht gestaltbar |
| Erkennungsplattform | Microsoft Sentinel erbringt die Aufnahme, die Ausführung der Erkennungsregeln, die Bildung von Vorfällen aus Alarmen und die regelübergreifende Verknüpfung |
| Bedrohungsinformationen | Microsoft stellt Bedrohungsmerkmale bereit, gegen die der Datenbestand abgeglichen wird. Der Inhalt dieser Merkmale ist nicht gestaltbar und nicht vollständig einsehbar |
| Endpunkterkennung | Microsoft erbringt die Erkennung auf dem Endpunkt und liefert ihre Ergebnisse in die Detektionsumgebung ein |
| Verdichtete Analyse | Microsoft erbringt Verhaltensanalysen über Benutzer und Geräte. Ihre Berechnungsgrundlage ist nicht einsehbar |
| Ablage und Aufbewahrung | Microsoft erbringt die Ablage der Detektionsdaten, ihre Verschlüsselung, die Einhaltung der je Tabelle gesetzten Aufbewahrung und die Löschung nach Fristende |
| Datenverarbeitung | Die Detektionsdaten werden im gewählten Standort verarbeitet. Bedrohungsmerkmale und verdichtete Analysen setzen eine Verarbeitung durch den Hersteller voraus, deren Umfang die Vertragsunterlagen bestimmen |
| Personenbezug | Die Detektionsdaten tragen durchgehend Personenbezug. Die Zulässigkeit ihrer Verarbeitung und der Verhaltensanalyse folgt aus den Vereinbarungen der Bank und ist in Abschnitt 5.1 geführt |
| Nicht erbracht | Der Hersteller erbringt keine Bearbeitung eines Vorfalls, keine Entscheidung über eine Einstufung, keine Beseitigung einer Ursache und keine Beurteilung, ob der Regelsatz die Angriffsfläche abdeckt |

### 4.2 Kosten und Abrechnung

| Kostentreiber | Bedeutung |
| --- | --- |
| Schutzpläne je Abonnement | Jeder Plan auf der höheren Stufe wird nach der Zahl der geschützten Ressourcen abgerechnet. Der Plan für Maschinen und der Plan für Speicherkonten tragen die größten Anteile |
| Abrechnungseinheit je Plan | Die Einheit unterscheidet sich je Plan, nämlich je Ressource, je Abonnement oder je Tresor. Eine Hochrechnung über alle Pläne mit einer Einheit ist nicht möglich |
| Aufnahmemenge der Detektionsumgebung | Die Aufnahme wird nach Datenmenge abgerechnet. Die mengenstärksten Quellen bestimmen die Kosten, und das sind die Protokolle der Sicherheitsgeräte und die Ereignisprotokolle der Maschinen |
| Gebuchte Kapazität | Eine Kapazitätsreservierung senkt den Preis je Einheit und setzt eine verlässlich hohe Menge voraus. Eine Unterschreitung wird dennoch abgerechnet |
| Aufbewahrung über den Freizeitraum hinaus | Die unmittelbar abfragbare Aufbewahrung wird je Tabelle und Monat abgerechnet. Eine Verlängerung wirkt auf die gesamte gehaltene Menge |
| Nachgelagerte Ablage | Die Ablage über die abfragbare Zeit hinaus ist deutlich günstiger je Einheit, und eine Abfrage daraus ist gesondert kostenwirksam |
| Anbindung einer neuen Quelle | Eine neue Quelle verändert die laufenden Kosten dauerhaft. Die Entscheidung über eine Anbindung ist deshalb eine gemeinsame Entscheidung von SO-SEC und IT-CT |
| Erkennung ohne Bearbeitung | Eine Erkennung, deren Vorfälle selbsttätig geschlossen werden, erzeugt Aufnahmekosten ohne Erkennungsnutzen. Die Kostenseite ist ein Grund, die Ursache zu beseitigen und nicht nur das Signal zu unterdrücken |

## 5. Offene Entscheidungen und Abgleich mit dem Bestand

### 5.1 Offene Entscheidungen

| Entscheidung | Verbleibende Festlegung | Zuständig |
| --- | --- | --- |
| Organisationsmodell der Sicherheitsverantwortung | Die Grundabgrenzung steht, nämlich die operative Umsetzung in der Cloud bei IT-CT und die Detektionsinhalte samt Vorfallsbearbeitung bei SO-SEC. Offen ist der Schnitt innerhalb dieser Grenze, also ob die Steuerung zentral, je Bereich oder eigenständig erfolgt. Die Matrix in Abschnitt 3.1 unterstellt die zentrale Form | SO-SEC |
| Beurteilung der Wirksamkeit der Detektion | Welche Stelle beurteilt, ob der Regelsatz die Angriffsfläche abdeckt und ob die Bearbeitung angemessen ist. Keine Zeile der Matrix in Abschnitt 3.1 trägt für diese Aufgabe den Wert führt, weil die gestaltende Stelle sie nicht selbst erbringen kann | SO-SEC |
| Nachhalten der Behebung bei verteilter Steuerung | Falls die Steuerung je Bereich erfolgt, fehlt die Festlegung, wer die Behebung nachhält und ab welcher Schwelle eine übergeordnete Stelle eingreift. Ohne beides trägt diese Form nicht | SO-SEC |
| Schutzprofil dieser Familie nach Abschnitt 1.1 | Eine Schutzbedarfsfeststellung für die Detektionsumgebung liegt nicht vor. Der Vorschlag T3 · I3 · A2 · V2 · D2 liegt über dem Regelwert der übrigen Familien und ist zu bestätigen oder zu ersetzen | SO-SEC |
| Zulässigkeit der Verhaltensanalyse | Die Detektionsdaten werden zu Verhaltensmustern über Benutzer und Geräte verknüpft. Die datenschutzrechtliche Grundlage und die Beteiligung der Mitbestimmung sind zu klären, bevor diese Funktion als Sollwert gilt | SO-SEC |
| Führender Prüfmaßstab nach SEC-12 | Welcher Sicherheitsmaßstab neben dem Grundumfang des Herstellers als führend gilt. Ohne diese Festlegung ist der Umfang der Haltungsbewertung nicht bestimmt | SO-SEC |
| Zuordnungskennzeichen nach SEC-15 | Welches der Pflichtkennzeichen die verantwortliche Stelle für einen Befund trägt und ob es dafür eindeutig genug ist | IT-CT |
| Fristen für die Behebung nach SEC-17 | Die Fristen je Einstufung folgen dem Schwachstellenmanagement der Bank. Die zugehörige Vorgabe ist für die Cloud zu bestätigen | SO-SEC |
| Genehmigende Rolle für eine Ausnahme | Welche Rolle eine Ausnahme von einer Prüfung genehmigt. Die Festlegung muss benennen, dass die genehmigende Stelle nicht die umsetzende ist | SO-SEC |
| Erkennung auf Schnittstellen nach SEC-32 | Ob der Schutzplan für veröffentlichte Schnittstellen in Anspruch genommen wird. Die Entscheidung setzt eine Erhebung der veröffentlichten Schnittstellen voraus | SO-SEC |
| Prüfung der Dateiintegrität nach SEC-34 | Ob die Prüfung der Dateiintegrität auf Maschinen eingeschaltet wird. Sie ist im bestehenden Schutzplan enthalten und nicht in Anspruch genommen | SO-SEC |
| Aufbewahrung der Rohdaten nach SEC-49 | Wie lange die Rohdaten der Detektionsquellen unmittelbar abfragbar bleiben. Der Wert folgt der Vorgabe der Bank zur Aufbewahrung von Sicherheitsprotokollen, die für die Cloud zu bestätigen ist | SO-SEC |
| Abdeckung nach Angriffstaktik nach SEC-56 | Welche Angriffstaktiken für die Plattform in Betracht kommen und damit abzudecken sind. Die Festlegung setzt eine Betrachtung der Angriffswege voraus, die nicht vorliegt | SO-SEC |
| Nachvollziehbarkeit einer Regeländerung nach SEC-63 | Auf welchem Weg eine Änderung an einer Erkennungsregel nachvollziehbar wird. Die Verwaltungsebene führt keinen Änderungsverlauf der Regelobjekte | SO-SEC |
| Reaktionszeiten nach SEC-71 | Die Zeit je Einstufung, innerhalb der die Bearbeitung beginnt. Die Zeiten folgen der Störungsbearbeitung der Bank und sind für Sicherheitsvorfälle zu bestätigen | SO-SEC |
| Übergabeweg und Werkzeug nach SEC-78 | Über welches Werkzeug eine Maßnahme von SO-SEC an IT-CT übergeben und nachgehalten wird, und ob eine Anbindung dieses Werkzeugs aus der Cloud möglich ist | IT-CT |
| Dokumentationsstand der Vorgaben zur Vorfallsbearbeitung | Ob die Vorgaben von SO-SEC für die Vorfallsbearbeitung dokumentiert vorliegen oder nur als gelebter Ablauf bestehen. Nur eine dokumentierte Vorgabe ist Grundlage eines Nachweises | SO-SEC |
| Schlüsselhoheit nach SEC-94 | Ob die Detektionsdaten mit einem Schlüssel der Bank verschlüsselt werden. Die Entscheidung folgt aus dem Schutzprofil dieser Familie und ist nach der Anlage nicht nachrüstbar | IT-CT |
| Leserecht von IT-CT auf die Detektionsinhalte nach SEC-96 | Ob IT-CT über den betrieblichen Zugriff hinaus die Detektionsinhalte lesen darf. Die Frage betrifft die Vertraulichkeit der Erkennungslogik und den Personenbezug der Daten | SO-SEC |
| Ort der Nachweise über Zugriffe nach SEC-97 | Wohin die Zugriffs- und Änderungsnachweise der Detektionsumgebung geschrieben werden, damit sie außerhalb der Reichweite der überwachten Stellen liegen | IT-CT |
| Regionale Auslegung der Detektionsumgebung | Ob eine zweite Detektionsumgebung in einer anderen Region entsteht. Der regionale Ausfall beendet heute die Erkennung vollständig. Die Nachrüstung ist kostenwirksam | IT-CT |
| Sicherung der Erkennungsinhalte | Ob die Erkennungsregeln und die schließenden Regeln außerhalb der Detektionsumgebung gesichert werden. Ohne einen gesicherten Stand ist ihre Wiederherstellung eine Neuerstellung | SO-SEC |
| Betrieb der Umgebung im Entwicklungsstand | Ob die Umgebung im Entwicklungsstand bewusst betrieben wird, wer ihre Vorfälle verantwortet und ob sie Vorfälle überhaupt erzeugen soll | SO-SEC |
| Betrieb des dritten Arbeitsbereichs | Ein Arbeitsbereich in derselben Abonnementeinheit trägt im Namen den Bezug zur Detektionsplattform, aber nicht die Lösung. Ob er fortgeführt, umgewidmet oder stillgelegt wird, ist zu entscheiden | IT-CT |
| Behelfslösung für die Namensauflösung | Eine schließende Regel bezeichnet sich als Behelf für eine Störung der lokalen Namensauflösung und hat die mengenstärkste Vorfallsklasse geschlossen. Die Ursache ist zu beseitigen, danach ist die Regel aufzuheben | IT-CT |
| Nachbetrachtung des Massenabschlusses vom September 2025 | 298 Vorfälle mit hoher Einstufung sind in einem Monat ohne Feststellung und ohne Begründung geschlossen worden. Ob eine nachträgliche Würdigung erfolgt und ob die Rohdaten dafür noch bestehen, ist zu entscheiden | SO-SEC |
| Fehlender Schutzplan für die KI-Dienste | Der Schutzplan für KI-Dienste steht in 45 von 48 Abonnements auf der niedrigen Stufe, während die Mehrzahl der KI-Ressourcen dort liegt. Die Hochstufung ist zu entscheiden und mit Familie 12 AI Services, Abschnitt 1 Sollkatalog – Zielkonfiguration abzugleichen | SO-SEC |
| Werkzeug für die Befundsteuerung | Welches Werkzeug den Bestand der offenen Befunde je verantwortlicher Stelle führt. Die Steuerung über ein Werkzeug gilt als gesetzt, das Werkzeug ist nicht benannt | IT-CT |
| Prüfzugang einer unabhängigen Stelle | Ob eine prüfende Stelle unmittelbaren Zugang zur Detektionsumgebung erhält oder über die gestaltende Stelle berichtet wird. Der Brief unterstellt keinen der beiden Wege | SO-SEC |
| Probe des Wiederaufbaus | Wann die erste Probe des Wiederaufbaus der Detektionsumgebung erfolgt. Ohne sie trägt kein Glied der Wiederanlaufkette einen Planungswert | IT-CT |

### 5.2 Abgleich mit dem Bestand

Stichtag 07.12.2026 für die Schutzpläne, die Automatisierungen, die Kontakte und die
Haltungswerte, Stichtag 10.12.2026 für die Erkennungsinhalte, die Vorfälle, die belegten
Tabellen und die Aufbewahrung.

Abdeckung der Abonnements und Bereitstellung

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| SEC-01 Geltung der Überwachung | erfüllt. Alle 48 echten Abonnements tragen die Überwachung. Drei mandantenweite Konten tragen keine Ressourcen und sind gegenstandslos | – |
| SEC-02 Abwählbarkeit | nicht belegt, zu prüfen. Ob eine Abwahl technisch verhindert ist, hängt an der Leitplanke nach SEC-05 und ist nicht erhoben | Wirkung der Zuweisung prüfen |
| SEC-03 Aufnahme eines neuen Abonnements | nicht belegt, zu prüfen. Ob die Schutzpläne bei einem neuen Abonnement selbsttätig entstehen oder nachträglich gesetzt werden, ist nicht erhoben | Zuweisungsumfang und Wirkungszeitpunkt prüfen |
| SEC-04 Gleichartigkeit der Konfiguration | teilweise erfüllt. 13 Schutzpläne stehen bei allen 48 Abonnements gleich auf der höheren Stufe, einschließlich der Einzelsteuerung innerhalb der Pläne. Zwei Pläne weichen ab, nämlich der abgelöste Plan für die Namensauflösung bei 3 Abonnements und der Plan für die KI-Dienste bei 3 anderen | Beide Abweichungen bereinigen |
| SEC-05 Durchsetzung über eine Leitplanke | nicht belegt, zu prüfen. Die Beschreibung der 48 Automatisierungen verweist auf eine Richtlinie als ihren Entstehungsgrund. Ob eine wirkende Zuweisung besteht, ist nicht erhoben, und für die Schutzpläne selbst ist keine belegt | Zuweisungen und ihren Konformitätszustand abrufen |
| SEC-06 Nachweis der Abdeckung | erfüllt, soweit belegt. Der Zustand je Abonnement ist über die Einzelabfrage nachweisbar und war für alle 48 abrufbar. Ein fortlaufender Nachweis besteht nicht, die Abfrage ist je Abonnement einzeln zu führen | Nachweis wiederholbar einrichten |
| SEC-07 Standort der Detektionsumgebung | erfüllt. Beide Arbeitsbereiche der Familie liegen im Regelstandort | – |
| SEC-08 Zahl der Detektionsumgebungen | erfüllt. Die Lösung liegt auf genau 2 der 47 erfassten Arbeitsbereiche, davon einer produktiv und einer im Entwicklungsstand. Eine zweite produktive Umgebung besteht nicht | – |
| SEC-09 Umgebung für Erprobung | teilweise erfüllt. Eine Umgebung im Entwicklungsstand besteht und ist als solche benannt. Sie trägt 9 Vorfälle, keine Automatisierungsregel und keinen Zufluss über die 48 Automatisierungen, so dass offen ist, ob sie bewusst betrieben wird | Zweck und Verantwortung klären |
| SEC-10 Trennung von der Betriebsüberwachung | erfüllt. Die beiden Arbeitsbereiche mit der Lösung tragen die Detektionsdaten, die übrigen 45 erfassten Arbeitsbereiche tragen sie nicht. Ein dritter Arbeitsbereich trägt den Bezug zur Detektionsplattform im Namen, aber nicht die Lösung | Benennung des dritten Arbeitsbereichs klären |

Haltungsbewertung und Befunde

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| SEC-11 Bewertung der Konfiguration | erfüllt. Die Haltungsbewertung ist bei allen 48 Abonnements auf der höheren Stufe und erfasst die Ressourcen vollständig | – |
| SEC-12 Umfang des Prüfsatzes | nicht erfüllt. Ein führender Prüfmaßstab der Bank ist nicht festgelegt. Die Bewertung der regulatorischen Konformität fließt in die Detektionsumgebung, welcher Maßstab dabei gilt, ist nicht belegt | Maßstab festlegen, in 5.1 geführt |
| SEC-13 Eigene Prüfungen | nicht belegt, zu prüfen. Ob eigene Prüfungen über den Grundumfang des Herstellers hinaus bestehen, ist nicht erhoben | Bestand eigener Prüfungen abrufen |
| SEC-14 Befund je Ressource | nicht belegt, zu prüfen. Die Einzelbefunde liegen in der Bewertungsebene und sind in dieser Erhebung nicht abgerufen | Befundbestand je Abonnement abrufen |
| SEC-15 Zuordnung über die Kennzeichnung | nicht erfüllt. Welches Kennzeichen die Verantwortung trägt, ist nicht festgelegt. Die Kennzeichnung selbst ist in den geprüften Familien vollständig, ihre Eignung für die Zuordnung ist damit nicht belegt | Kennzeichen festlegen, in 5.1 geführt |
| SEC-16 Einstufung eines Befundes | nicht erfüllt. Eine über die Bewertung des Herstellers hinausgehende Einstufung nach dem Schutzbedarf der Ressource besteht nicht | Einstufungsregel festlegen |
| SEC-17 Frist für die Behebung | nicht erfüllt. Fristen je Einstufung sind für die Cloud nicht festgelegt | Fristen festlegen, in 5.1 geführt |
| SEC-18 Weg der Behebung | nicht belegt, zu prüfen. Auf welchem Weg Befunde heute behoben werden, ist über die Verwaltungsebene nicht feststellbar | Über die Nachweise nach Abschnitt 3.3 führen |
| SEC-19 Ausnahme von einer Prüfung | nicht belegt, zu prüfen. Der Bestand der Ausnahmen in der Bewertungsebene ist nicht abgerufen. Die genehmigende Rolle ist nicht benannt | Ausnahmebestand abrufen, Rolle festlegen |
| SEC-20 Nachhalten der Befunde | nicht erfüllt. Ein Werkzeug, das den Bestand der offenen Befunde je verantwortlicher Stelle führt, ist nicht benannt. Die Steuerung über ein Werkzeug gilt als gesetzt | Werkzeug benennen, in 5.1 geführt |
| SEC-21 Gesamtwert je Abonnement | erfüllt. Für alle 48 Abonnements liegt ein Haltungswert vor. Die Spanne reicht von 0 bis 97 Prozent. Zwei Abonnements stehen auf 0 Prozent, und ein produktives Kernabonnement der Netzanbindung steht mit 20 Prozent am unteren Ende der produktiven Abonnements | Niedrige Werte der produktiven Kernabonnements aufgreifen |

Bedrohungserkennung je Dienstklasse

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| SEC-22 Grundschutz je Abonnement | erfüllt. Der Grundumfang der Haltungsbewertung und die Bestandserkennung stehen bei allen 48 Abonnements auf der höheren Stufe | – |
| SEC-23 Erkennung auf Maschinen | erfüllt. Der Schutzplan für Maschinen steht bei allen 48 Abonnements auf der höheren Stufe im größeren Unterplan, und die Prüfung ohne Agenten ist bei allen 48 eingeschaltet | – |
| SEC-24 Erkennung auf angebundenen Servern | nicht belegt, zu prüfen. Der Schutzplan gilt je Abonnement und erfasst angebundene Server grundsätzlich mit. Ob die angebundenen Server tatsächlich erfasst sind, liegt auf der Datenebene und ist mit Familie 10 Hybrid Server Management, Abschnitt 1 Sollkatalog – Zielkonfiguration abzugleichen | Erfassung je angebundenen Server prüfen |
| SEC-25 Erkennung auf Speicherkonten | erfüllt. Der Schutzplan steht bei allen 48 Abonnements auf der höheren Stufe in der neueren Fassung, und sowohl die Prüfung auf Schadsoftware beim Hochladen als auch die Erkennung sensibler Inhalte sind bei allen 48 eingeschaltet | – |
| SEC-26 Erkennung auf Datenbankdiensten | erfüllt. Die Schutzpläne für den Dienst mit logischem Server, für die quelloffenen Maschinen, für die Datenbanken auf Maschinen und für den dokumentorientierten Dienst stehen bei allen 48 Abonnements auf der höheren Stufe | – |
| SEC-27 Erkennung auf Tresoren | erfüllt. Der Schutzplan steht bei allen 48 Abonnements auf der höheren Stufe mit Abrechnung je Tresor | – |
| SEC-28 Erkennung auf Containerlasten | erfüllt. Der Schutzplan für Containerlasten steht bei allen 48 Abonnements auf der höheren Stufe. Nach der Nacherhebung der Registrierungsfamilie sind der Clustersensor und die Prüfung der Registrierungen bei allen 48 eingeschaltet | – |
| SEC-29 Erkennung auf der Verwaltungsebene | erfüllt. Der Schutzplan für die Verwaltungsebene steht bei allen 48 Abonnements auf der höheren Stufe mit Abrechnung je Abonnement | – |
| SEC-30 Erkennung auf KI-Diensten | nicht erfüllt. Der Schutzplan steht bei 45 von 48 Abonnements auf der niedrigen Stufe und bei 3 auf der höheren. Der Plan ist nicht abgelöst, und kein anderer Plan trägt seine Funktion. Gegengerechnet mit dem Bestand der KI-Familie liegen 20 der 24 Dienstkonten, 10 der 12 Projekte und 5 der 7 Suchkonten außerhalb der 3 Abonnements mit aktivem Plan | Hochstufung entscheiden, in 5.1 geführt |
| SEC-31 Erkennung auf Anwendungsdiensten | erfüllt. Der Schutzplan steht bei allen 48 Abonnements auf der höheren Stufe | – |
| SEC-32 Erkennung auf Schnittstellen | nicht erfüllt. Der Schutzplan steht bei allen 48 Abonnements auf der niedrigen Stufe. Er ist nicht abgelöst, sondern nicht in Anspruch genommen. Ob er gebraucht wird, hängt am Bestand der veröffentlichten Schnittstellen | Bestand erheben und entscheiden, in 5.1 geführt |
| SEC-33 Abgelöste Schutzpläne | teilweise erfüllt. Die beiden abgelösten Pläne für Cluster und Registrierungen stehen bei allen 48 Abonnements auf der niedrigen Stufe, was der Ablösung entspricht. Der abgelöste Plan für die Namensauflösung steht bei 3 Abonnements noch auf der höheren Stufe, obwohl der Nachfolgeplan seine Funktion trägt | 3 Abonnements zurücksetzen |
| SEC-34 Prüfung der Dateiintegrität | nicht erfüllt. Die Prüfung ist bei allen 48 Abonnements ausgeschaltet, obwohl sie Teil des bereits bezahlten Schutzplans für Maschinen ist | Einschaltung entscheiden, in 5.1 geführt |

Zufluss der Detektionsquellen

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| SEC-35 Zusammenführung der Befunde | erfüllt. Es besteht genau eine Automatisierung je echtem Abonnement, also 48 von 48, ohne Lücke und ohne Abonnement mit mehr als einer. Alle 48 sind aktiv | – |
| SEC-36 Gleichartigkeit des Zuflusses | erfüllt. Alle 48 Automatisierungen tragen denselben Namen, liegen in derselben Ressourcengruppe und derselben Region, haben als Geltungsbereich genau das eigene Abonnement und bedienen denselben Arbeitsbereich als einziges Ziel | – |
| SEC-37 Umfang des Zuflusses | erfüllt. Alle 48 lösen auf dieselbe Ereignisliste aus, nämlich Bewertungen, Alarme und Teilbewertungen je Einstufung, den Haltungswert samt seinen Kontrollen und die Bewertung der regulatorischen Konformität, je mit Zeitpunktaufnahmen | – |
| SEC-38 Auswahl der Detektionsquellen | nicht erfüllt. Eine dokumentierte Auswahl der Detektionsquellen durch SO-SEC besteht nicht. Vier Briefe anderer Familien verweisen für diese Auswahl auf diesen Brief | Auswahl dokumentieren |
| SEC-39 Verzeichnisquellen | erfüllt. Fünf Tabellen des Verzeichnisses sind belegt, nämlich die nicht interaktiven Anmeldungen als mengenstärkste mit 22 Gigabyte in sieben Tagen, die interaktiven Anmeldungen, die Anmeldungen der Dienstprinzipale, die Anmeldungen der verwalteten Identitäten und die Prüfprotokolle | – |
| SEC-40 Netzwerkquellen | erfüllt. Vier Tabellen der zentralen Verkehrsfilterung sind belegt, nämlich Netzregeln, Namensabfragen, Anwendungsregeln und deren Verdichtungen, dazu zwei Tabellen der veröffentlichenden Lastverteilung | – |
| SEC-41 Endpunktquellen | erfüllt. Zehn Tabellen der Endpunkterkennung sind belegt, nämlich Prozesse, allgemeine Ereignisse, Dateien, Netzverbindungen, Registrierungsdatenbank, geladene Abbilder, Anmeldungen, Netzinformationen, Gerätedaten und Dateizertifikate. Die Prozessereignisse tragen 43 Gigabyte in sieben Tagen | – |
| SEC-42 Quellen aus Fremdprodukten | erfüllt. Zwei Fremdprodukte sind angebunden, nämlich die Protokolle einer Kennwortverwaltung über eine Abrufschnittstelle und ein Produkt zur Berechtigungsüberwachung über eine Einlieferung. Dazu tragen die Protokolle einer Schwachstellenerkennung eine eigene Tabelle | – |
| SEC-43 Bedrohungsinformationen | erfüllt. Zwei Anbindungen für Bedrohungsinformationen des Herstellers bestehen, und die zugehörigen Tabellen sind mit 3,5 Gigabyte in sieben Tagen belegt | – |
| SEC-44 Nachweis der angebundenen Quellen | nicht erfüllt als Verfahren, der Nachweis selbst ist erbracht. Die Liste der eingetragenen Anbindungen führt 5 Quellen, während 45 Tabellen aus mindestens sieben Quellsystemen belegt sind. Ein Nachweis, der die Liste liest, unterschätzt die Abdeckung erheblich | Nachweis auf die Tabellenbelegung umstellen |
| SEC-45 Überwachung des Zuflusses | nicht belegt, zu prüfen. Eine Tabelle zur Eigenüberwachung der Detektionsplattform ist mit geringem Umfang belegt. Ob daraus Signale auf einen ausbleibenden Zufluss je Quelle entstehen, ist nicht erhoben | Signalbestand abrufen |
| SEC-46 Zweckbindung der Detektionsdaten | nicht belegt, zu prüfen. Eine Festlegung zur Zweckbindung liegt nicht vor. Zwei Tabellen mit Verhaltensanalysen über Benutzer und Geräte sind belegt, was die Frage unmittelbar betrifft | Zulässigkeit klären, in 5.1 geführt |
| SEC-47 Kein Abfluss nach außen | nicht belegt, zu prüfen. Ein Abfluss der Detektionsdaten an eine Stelle außerhalb der Bank ist über die Verwaltungsebene nicht feststellbar | Ausleitungen und Abfrageberechtigungen prüfen |

Aufbewahrung der Detektionsdaten

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| SEC-48 Aufbewahrung je Tabelle | erfüllt. 112 der 868 Tabellen tragen eine eigene Festlegung, und sie umfassen 40 der 45 belegten Tabellen. Der Vorgabewert der Umgebung von 30 Tagen wirkt damit nur für nachrangige Tabellen | – |
| SEC-49 Aufbewahrung der Rohdaten | erfüllt, soweit belegt. 40 der 45 belegten Tabellen stehen auf 90 Tagen unmittelbar abfragbar, und sie tragen 952 der 954 Gigabyte der Wochenmenge. Ob 90 Tage der Vorgabe der Bank entsprechen, ist nicht belegt, weil die Vorgabe für die Cloud nicht bestätigt ist | Vorgabe bestätigen, in 5.1 geführt |
| SEC-50 Aufbewahrung der Vorfallsdaten | erfüllt. Die Vorfalls- und die Alarmtabelle stehen auf 545 Tagen unmittelbar abfragbar und damit deutlich über den 90 Tagen der Rohdaten | – |
| SEC-51 Gesamtaufbewahrung | erfüllt. Alle 112 Tabellen mit eigener Festlegung tragen eine Gesamtaufbewahrung von 545 Tagen | – |
| SEC-52 Verhältnis von Vorfall und Rohdaten | nicht belegt, zu prüfen. Der Abstand besteht und ist belegt, nämlich 545 Tage für den Vorfall gegen 90 Tage für seine Grundlage. Ob er bei der Nachweisführung berücksichtigt ist, ist eine Frage des Verfahrens und nicht erhoben | Im Vorfallsverfahren berücksichtigen |
| SEC-53 Löschung nach Fristende | erfüllt als Feststellung über den Dienst. Die Löschung nach Ablauf der Gesamtaufbewahrung erbringt der Hersteller. Eine Tabelle ohne Fristende besteht nicht | – |
| SEC-54 Kostenwirkung der Aufbewahrung | teilweise erfüllt. Die produktive Umgebung trägt eine Kapazitätsreservierung, was auf eine bewusste Mengenplanung hindeutet. Bei 954 Gigabyte in sieben Tagen und 90 Tagen Aufbewahrung ist die Kostenwirkung erheblich und als Entscheidung nicht dokumentiert | Mengen- und Kostenentwicklung je Quelle führen |

Analyseregeln und Erkennungsinhalte

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| SEC-55 Verantwortung für die Erkennungsinhalte | nicht belegt, zu prüfen. 53 Regeln bestehen. Welche Stelle sie angelegt hat und verantwortet, ist über die Verwaltungsebene nicht feststellbar und hängt am Organisationsmodell | In 5.1 geführt |
| SEC-56 Abdeckung nach Angriffstaktik | teilweise erfüllt. Die 53 Regeln benennen 14 Angriffstaktiken, am stärksten den Erstzugang mit 17 Regeln und die Persistenz mit 15. 7 Regeln tragen keine Taktik. Ob die benannten Taktiken die Angriffswege der Plattform abdecken, ist nicht beurteilt | Abdeckung festlegen, in 5.1 geführt |
| SEC-57 Abdeckung nach Dienstklasse | nicht belegt, zu prüfen. Die Taktikverteilung zeigt nicht, welche Dienstklassen beobachtet werden. Eine Zuordnung der 53 Regeln auf die Dienstklassen der Plattform liegt nicht vor | Regeln den Dienstklassen zuordnen |
| SEC-58 Datengrundlage je Regel | nicht erfüllt. Keine der 53 Regeln führt eine Angabe zu den benötigten Quellen. Aus der Regel selbst geht nicht hervor, welche Tabelle sie voraussetzt | Datengrundlage je Regel benennen |
| SEC-59 Prüfung auf Leerlauf | erfüllt, soweit belegt. Die Gegenprobe ist in dieser Erhebung einmalig geführt worden. 19 Regeln lesen die Prüfprotokolle des Verzeichnisses, und diese Tabelle ist belegt, so dass sie nicht leerlaufen. Ein wiederkehrendes Verfahren besteht nicht | Prüfung als wiederkehrenden Schritt einrichten |
| SEC-60 Zustand einer Regel | erfüllt. Alle 53 Regeln sind aktiv. Keine abgeschaltete Regel liegt im Bestand | – |
| SEC-61 Einstufung je Regel | erfüllt, soweit belegt. Alle 53 Regeln tragen eine Einstufung, nämlich 13 hoch, 20 mittel, 13 niedrig und 7 informativ. Ob die Einstufung am möglichen Schaden und nicht an der Häufigkeit ausgerichtet ist, ist nicht beurteilbar | Einstufungen gegen den möglichen Schaden prüfen |
| SEC-62 Erprobung vor der Inbetriebnahme | teilweise erfüllt. Eine Umgebung im Entwicklungsstand besteht und trägt 53 Regeln. Ob eine Regel dort vor ihrer produktiven Inbetriebnahme läuft, ist nicht belegt | Erprobungsschritt im Verfahren festhalten |
| SEC-63 Nachvollziehbarkeit einer Änderung | nicht erfüllt. Die Regelobjekte tragen über die Verwaltungsebene keinen Änderungsverlauf. Wer wann eine Regel geändert hat, ist nicht feststellbar | Weg der Nachvollziehbarkeit festlegen, in 5.1 geführt |
| SEC-64 Gleichstand der Umgebungen | nicht erfüllt. Beide Umgebungen tragen 53 Regeln, so dass der Regelsatz gleich umfangreich ist. Ob der Gleichstand gewollt ist oder aus einer gemeinsamen Herkunft folgt, ist nicht belegt, und ein benannter Unterschied besteht nicht | Zweck der zweiten Umgebung klären, in 5.1 geführt |
| SEC-65 Überwachung der Regelausführung | nicht belegt, zu prüfen. Die Tabelle zur Eigenüberwachung ist belegt. Ob daraus ein Signal auf eine scheiternde Regel entsteht, ist nicht erhoben | Signalbestand abrufen |
| SEC-66 Verknüpfende Erkennung | erfüllt. Eine Regel der regelübergreifenden Verknüpfung des Herstellers besteht und ist aktiv | – |
| SEC-67 Beobachtungslisten | erfüllt als Feststellung über den Bestand. Die produktive Umgebung trägt keine Beobachtungsliste. Die Umgebung im Entwicklungsstand trägt eine für unschädliche Rückmeldungen der Zugriffsbedingungen | – |

Vorfallsbearbeitung

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| SEC-68 Verantwortung für die Bearbeitung | nicht belegt, zu prüfen. Die Bearbeitung läuft erkennbar, nämlich 4893 von 4904 Vorfällen geschlossen. Welche Stelle sie verantwortet, ist über die Verwaltungsebene nicht feststellbar und hängt am Organisationsmodell | In 5.1 geführt |
| SEC-69 Entstehung eines Vorfalls | erfüllt. 4904 Vorfälle sind über 20 Monate aus Alarmen entstanden, vom 28.05.2025 bis zum Stichtag | – |
| SEC-70 Zuweisung eines Bearbeiters | teilweise erfüllt. 11 Vorfälle sind offen, und 4 von ihnen tragen keinen Bearbeiter. Über den gesamten Bestand tragen 2318 von 4904 eine Zuweisung, was bei selbsttätig geschlossenen Vorfällen erwartbar ist | 4 offene Vorfälle zuweisen |
| SEC-71 Reaktionszeit je Einstufung | nicht erfüllt. Zeiten je Einstufung sind für Sicherheitsvorfälle nicht festgelegt. Damit ist auch nicht feststellbar, ob die 11 offenen Vorfälle innerhalb ihrer Zeit bearbeitet werden | Zeiten festlegen, in 5.1 geführt |
| SEC-72 Abschluss mit Feststellung | teilweise erfüllt. 4360 der 4893 geschlossenen Vorfälle tragen eine Feststellung, nämlich 2992 unschädlich, 833 echter Treffer und 535 Fehltreffer. 533 tragen keine Feststellung | Anteil ohne Feststellung senken |
| SEC-73 Begründung des Abschlusses | nicht erfüllt. 885 der geschlossenen Vorfälle tragen keinen Schließvermerk. Bei den Vorfällen mit hoher Einstufung ohne Feststellung sind es 315 von 323 | Begründungspflicht im Verfahren festhalten |
| SEC-74 Abschluss ohne Feststellung | nicht erfüllt. Bei der Einstufung hoch ist der Abschluss ohne Feststellung nicht die Ausnahme, sondern mit 323 von 463 der Regelfall. Nur 7 der 463 sind als echter Treffer festgestellt | Nachbetrachtung, in 5.1 geführt |
| SEC-75 Massenabschluss | nicht erfüllt. Ein Massenabschluss ist im Bestand nicht als solcher gekennzeichnet. Er ist allein daran erkennbar, dass 299 der 323 unbestimmten Vorfälle hoher Einstufung aus einem einzigen Monat stammen und 298 denselben Titel tragen | Kennzeichnung einführen |
| SEC-76 Echter Treffer | nicht belegt, zu prüfen. 833 Vorfälle sind als echter Treffer festgestellt. Ob zu jedem eine Maßnahme und eine Nachbetrachtung erfolgte, liegt im Vorfallsverfahren und ist nicht erhebbar | Über das Vorfallsverfahren nachweisen |
| SEC-77 Beseitigung der Ursache | nicht erfüllt. Zwei Vorfallsklassen treten in großer Zahl wiederholt auf, nämlich 2093 Vorfälle eines Titels im Oktober 2026 und 298 eines Titels im September 2025. Auf die erste ist mit einer schließenden Regel reagiert worden, die sich selbst als Behelf bezeichnet. Die Ursache ist in beiden Fällen nicht als beseitigt belegt | Ursachen aufgreifen, in 5.1 geführt |
| SEC-78 Übergabe an die Umsetzung | nicht erfüllt. Ein Werkzeug und ein Weg für die Übergabe einer Maßnahme an IT-CT sind nicht benannt | Weg festlegen, in 5.1 geführt |
| SEC-79 Isolierung im Vorfall | nicht erfüllt. Das Verfahren zur Isolierung einer Netzwerkzone ist nicht festgelegt. Die technischen Hebel bestehen nach der Netzfamilie, die Rechtezuordnung und die Reihenfolge nicht | Verfahren gemeinsam mit Familie 05 Networking & Connectivity, Abschnitt 1.5 Zentrale Verkehrsfilterung festlegen |
| SEC-80 Nachweis der Bearbeitung | erfüllt, soweit belegt. Der Bestand ist je Zustand abrufbar, nämlich 4 neu, 7 in Bearbeitung und 4893 geschlossen. Die Dauer der Offenheit je Vorfall ist aus den Zeitangaben ableitbar. Ein fortlaufender Nachweis besteht nicht | Nachweis wiederholbar einrichten |
| SEC-81 Trennung von Erkennung und Abschluss | nicht belegt, zu prüfen. Die Rollenzuweisungen auf der Detektionsumgebung sind nicht erhoben und gehören zur Identitätsfamilie | Rollenzuweisungen abrufen |
| SEC-82 Vorfälle der Erprobungsumgebung | nicht erfüllt. Die Umgebung im Entwicklungsstand erzeugt 9 Vorfälle. Sie tragen keine Kennzeichnung als nicht produktiv, und die Umgebung trägt keine Automatisierungsregel | Zweck klären, in 5.1 geführt |

Selbsttätiges Schließen und Unterdrückung

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| SEC-83 Zulässigkeit des selbsttätigen Schließens | erfüllt als Feststellung über den Bestand. 8 Automatisierungsregeln bestehen, und alle 8 schließen Vorfälle. Keine benachrichtigt, weist zu oder ruft eine andere Leistung auf. Das Mittel ist in Gebrauch und bei den vorliegenden Mengen sachlich begründet | – |
| SEC-84 Benennung und Begründung | teilweise erfüllt. Alle 8 Regeln tragen einen Namen, aus dem der Gegenstand hervorgeht, und die Schließvermerke benennen den Grund. Eine Begründung, warum die betroffenen Vorfälle keiner Bearbeitung bedürfen, steht in keiner Regel | Begründung je Regel festhalten |
| SEC-85 Befristung | nicht erfüllt. 3 der 8 Regeln tragen im Namen den Zusatz vorübergehend. Keine der 3 trägt eine Frist oder einen benannten Verantwortlichen für ihre Aufhebung. Die mengenstärkste von ihnen hat 2207 Vorfälle geschlossen und läuft seit Oktober 2026 | Fristen setzen, in 5.1 geführt |
| SEC-86 Technische Wirkung der Frist | nicht erfüllt. Ein Ort, an dem die Frist einer schließenden Regel technisch wirkt, besteht nicht. Die Bezeichnung vorübergehend steht allein im Namen der Regel | Überwachung einrichten |
| SEC-87 Begrenzung des Umfangs | erfüllt. Alle 8 Regeln wirken auf eine benannte Vorfallsklasse, nämlich auf einen bestimmten Titel oder ein bestimmtes Bedrohungsmerkmal. Keine Regel schließt eine Einstufung als Ganzes | – |
| SEC-88 Erkennbarkeit im Bestand | erfüllt. Ein selbsttätig geschlossener Vorfall ist über seinen Schließvermerk erkennbar. 2986 der 4893 geschlossenen Vorfälle sind so geschlossen, also 61 Prozent. Ohne diese Unterscheidung würde die Zahl der bearbeiteten Vorfälle um das Zweieinhalbfache überschätzt | – |
| SEC-89 Ursache hinter der Regel | nicht erfüllt. Die mengenstärkste schließende Regel bezeichnet sich als Behelf für eine Störung der lokalen Namensauflösung. Die Störung ist nicht als eigener Punkt geführt, und ihre Beseitigung ist nicht belegt | Störung aufgreifen, in 5.1 geführt |
| SEC-90 Überprüfung des Bestands | nicht belegt, zu prüfen. Ob der Bestand der 8 Regeln regelmäßig überprüft wird, liegt im Verfahren und ist nicht erhebbar. Die 3 als vorübergehend bezeichneten Regeln sprechen gegen eine wirksame Überprüfung | Über das Verfahren nachweisen |

Netzzugang und Schutz der Detektionsumgebung

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| SEC-91 Öffentlicher Netzzugang | nicht belegt, zu prüfen. Für den privaten Zugang zu den Erkennungsfunktionen des Herstellers ist der öffentliche Netzzugang abgeschaltet. Für die beiden Arbeitsbereiche der Detektionsumgebung selbst ist der Zustand nicht erhoben | Netzzugang je Arbeitsbereich abrufen |
| SEC-92 Private Anbindung | teilweise erfüllt. Ein privater Zugang zur Containerfunktion der Haltungsbewertung besteht mit genehmigter und bereitgestellter Verbindung. Ob die Arbeitsbereiche selbst privat angebunden sind, ist nicht erhoben | Private Anbindung je Arbeitsbereich abrufen |
| SEC-93 Einlieferung aus den Abonnements | erfüllt, soweit belegt. Alle 48 Automatisierungen liefern in einen Arbeitsbereich derselben Plattform ein. Dass der Pfad dabei intern bleibt, folgt aus der Bauart des Dienstes und ist nicht gesondert belegt | – |
| SEC-94 Verschlüsselung der abgelegten Daten | erfüllt als Feststellung über den Dienst, die Schlüsselhoheit nicht entschieden. Die Verschlüsselung erbringt der Hersteller und ist nicht abschaltbar. Ob ein Schlüssel der Bank zum Einsatz kommt, ist nicht erhoben und nicht festgelegt | Zustand abrufen, Hoheit entscheiden, in 5.1 geführt |
| SEC-95 Rechte auf der Detektionsumgebung | nicht belegt, zu prüfen. Die Rollenzuweisungen sind nicht erhoben und gehören zur Identitätsfamilie | Rollenzuweisungen abrufen |
| SEC-96 Zugriff von IT-CT | nicht erfüllt. Eine Festlegung, welchen Zugriff IT-CT auf die Detektionsinhalte hat, besteht nicht | Festlegen, in 5.1 geführt |
| SEC-97 Nachvollziehbarkeit der Zugriffe | nicht erfüllt. Eine Tabelle für die Prüfprotokolle der Detektionsplattform besteht und ist für die Aufbewahrung eingerichtet. Sie liegt in derselben Umgebung, über die sie berichtet, und damit innerhalb der Reichweite der überwachten Stellen | Ablageort außerhalb festlegen, in 5.1 geführt |
| SEC-98 Löschschutz | nicht erfüllt. Nach der Nacherhebung der Registrierungsfamilie trägt keine Ressource im gesamten Bestand eine Sperre gegen Löschung oder Änderung. Für die Detektionsumgebung ist der Verlust gleichbedeutend mit dem Verlust der Nachweisführung über 545 Tage | Sperre setzen |
| SEC-99 Zonenredundante Ablage | nicht belegt, zu prüfen. Die Zonenredundanz der beiden Arbeitsbereiche ist nicht erhoben | Zustand je Arbeitsbereich abrufen |

Alarmierung und Benachrichtigung

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| SEC-100 Benachrichtigung je Abonnement | teilweise erfüllt. Bei allen 48 Abonnements ist derselbe Sicherheitskontakt eingetragen, und es handelt sich um eine Sammeladresse und nicht um eine Person. Ob die Adresse eine besetzte Funktion erreicht, ist nicht belegt | Erreichbarkeit der Adresse prüfen |
| SEC-101 Schwelle der Benachrichtigung | erfüllt. Bei allen 48 Abonnements steht die Warnschwelle auf der hohen Einstufung, die Alarmbenachrichtigung ist eingeschaltet und die Benachrichtigung an die Besitzerrolle ebenfalls | – |
| SEC-102 Weg der Benachrichtigung | nicht belegt, zu prüfen. Der eingetragene Weg ist eine Adresse der Bürokommunikation. Ob dieser Weg bei einer Störung der überwachten Umgebung funktioniert, ist nicht geprüft | Ausfallfesten Weg prüfen |
| SEC-103 Signale der Detektionsumgebung | nicht belegt, zu prüfen. Die Signalregeln sind in dieser Erhebung nicht erfasst | Signalbestand abrufen |
| SEC-104 Empfängerklassen | nicht belegt, zu prüfen. Ohne den Bestand der Signale ist die Zuordnung der Empfängerklassen nicht prüfbar | Signalbestand abrufen |
| SEC-105 Stille als Zustand | nicht erfüllt. Ein Signal auf das Ausbleiben von Vorfällen ist nicht belegt. Der Bestand zeigt dabei starke Schwankungen, nämlich 2717 Vorfälle im Oktober 2026 und 51 im Dezember, so dass eine Schwelle nicht offensichtlich ist | Schwelle festlegen und Signal einrichten |

Durchsetzung und Abweichungsnachweis

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| SEC-106 Durchsetzung über eine Leitplanke | nicht belegt, zu prüfen. Die Beschreibung der 48 Automatisierungen verweist auf eine Richtlinie. Für die Schutzpläne selbst ist keine Leitplanke belegt, obwohl 13 Pläne bei allen 48 Abonnements gleich stehen | Zuweisungen abrufen |
| SEC-107 Wirkung auf künftige Abonnements | nicht belegt, zu prüfen. Ob eine Zuweisung auch künftige Abonnements erfasst oder ob der gleichartige Zustand aus einer einmaligen Setzung folgt, ist nicht erhoben. Dieselbe offene Frage trägt die erste Erhebung ausdrücklich | Zuweisungsumfang prüfen |
| SEC-108 Durchsetzungsort je Sollwert | nicht erfüllt. Der Brief nennt je Sollwert eine Zuständigkeit und keinen Durchsetzungsort | Mit dem Harmonisierungspunkt lösen |
| SEC-109 Sollwerte der Inhaltsebene | erfüllt. Die Sollwerte zu Erkennungsinhalten und Vorfallsbearbeitung sind als Sollwerte der Inhaltsebene gekennzeichnet und über einen Nachweis geführt | – |
| SEC-110 Abweichungsnachweis | nicht erfüllt. Für keine der festgestellten Abweichungen besteht eine benannte, begründete und befristete Ausnahme | Abweichungen führen |
| SEC-111 Technische Wirkung der Frist | nicht erfüllt. Ein Ort, an dem die Frist einer Abweichung technisch wirkt, besteht nicht | Mit dem Harmonisierungspunkt lösen |
| SEC-112 Fortlaufender Nachweis | nicht erfüllt. Ein fortlaufender Nachweis besteht nicht. Dieser Abschnitt ist eine Momentaufnahme aus vier getrennten Abrufwegen, nämlich den Schutzplänen je Abonnement, den Unterpfaden der Detektionsumgebung, der Tabellenbelegung und der Tabellenaufbewahrung. Drei dieser vier Wege liegen außerhalb der Konfigurationsdatenbank | Nachweis über alle vier Wege einrichten |

| Bewertung | Zahl der Prüfpunkte |
| --- | --- |
| erfüllt | 42 |
| teilweise erfüllt | 11 |
| nicht erfüllt | 32 |
| nicht belegt, zu prüfen | 27 |

Von den 42 erfüllten Prüfpunkten sind 32 ohne Einschränkung erfüllt, 6 erfüllt, soweit die Erhebung reicht, und 4 als Feststellung erfüllt, weil der Sollwert einen Zustand beschreibt, den die Erhebung bestätigt, ohne dass eine Stelle ihn erzwingt.

42 von 112 ist das beste Verhältnis aller bisher überführten Familien. Das Bild ist dabei zweiseitig, und die Trennlinie liegt zwischen der Erkennung und ihrem Nachweis.

Die Erkennung steht. In allen 48 Abonnements sind dreizehn Schutzpläne auf der erweiterten Klasse und melden vollständige Abdeckung, die Einzelsteuerungen sind gleich gesetzt, der Sicherheitskontakt ist derselbe, die Schwelle ist dieselbe, und je Abonnement besteht genau eine Ausleitung mit gleicher Konfiguration und gleichem Ziel. Der Datenträgerabgleich ohne Mitlesekomponente läuft in allen 48, die Schadsoftwareprüfung beim Hochladen und die Erkennung schützenswerter Inhalte bei allen Speicherkonten. Die Detektionsumgebung nimmt in sieben Tagen 954 Gigabyte aus 45 belegten Tabellen und mindestens sieben Quellsystemen auf, 53 aktive Analyseregeln decken vierzehn Angriffstaktiken ab, 40 der 45 Tabellen stehen auf 90 Tagen interaktiv und 545 Tagen gesamt, und von 4904 Vorfällen aus achtzehn Monaten sind 4893 geschlossen und 11 offen. Das sind zwölf flächendeckend erfüllte Zustände, und für keinen von ihnen ist belegt, dass eine Leitplanke ihn erzwingt. SEC-05 ist deshalb nicht belegt und SEC-04 nur als Feststellung erfüllt.

Zwei Schutzpläne weichen ab, und ihre Abweichung bedeutet nicht dasselbe. Der abgelöste Plan für die Namensauflösung steht in 3 von 48 Abonnements noch auf der erweiterten Klasse, und das ist ein Pflegerückstand ohne Schutzwirkung, geführt in SEC-33. Der Plan für die KI-Dienste steht in 45 von 48 Abonnements auf der Grundklasse, und das ist eine echte Lücke, weil kein anderer Plan seine Funktion übernimmt und der größere Teil der KI-Ressourcen außerhalb der drei abgedeckten Abonnements liegt. SEC-30 ist der einzige nicht erfüllte Prüfpunkt der Bedrohungserkennung und mit der Familie 12 AI Services, Abschnitt 1 Sollkatalog – Zielkonfiguration gemeinsam zu lösen.

Der Nachweis fehlt. Keine der 53 Analyseregeln nennt die Quelle, die sie voraussetzt, so dass aus der Regel nicht hervorgeht, ob sie Daten sieht. Für keine Regel besteht ein nachvollziehbarer Änderungsverlauf über die Verwaltungsebene, und damit ist nicht feststellbar, wer eine Erkennung angelegt, verändert oder entfernt hat. Eine Erprobung vor der Inbetriebnahme ist nicht belegt, eine Überwachung der Regelausführung nicht eingerichtet, und ein Nachweis der Bearbeitung besteht nur insoweit, als die Vorfallsobjekte selbst ihn tragen. Die Prüfprotokolle der Detektionsumgebung liegen in der Umgebung, über die sie berichten, so dass SEC-97 nur teilweise erfüllt ist. Eine Löschsperre trägt keine Ressource im gesamten Bestand, weshalb SEC-98 nicht erfüllt ist. Das ist die Ordnung dieses Briefs: die Plattform erkennt belastbar und belegt es nicht.

Daraus folgt der tragende Befund dieser Familie. Ein Behelf im Dauerbetrieb unterdrückt die mengenstärkste Vorfallsklasse, ohne dass die Ursache beseitigt ist. Acht Automatisierungsregeln schließen Vorfälle, keine benachrichtigt und keine weist zu. Drei von ihnen tragen im Namen den Zusatz vorübergehend, keine trägt eine Frist, und die mengenstärkste bezeichnet sich selbst als Behelfslösung für eine Störung der lokalen Namensauflösung und hat 2207 Vorfälle geschlossen. 2913 der 4904 Vorfälle sind über diese acht Regeln geschlossen. Eine Erkennung, die läuft, und ein Abschluss, der sie wieder einfängt, ergeben zusammen einen ruhigen Bestand und keine beseitigte Ursache. Die Entscheidungen nach SEC-85, SEC-86 und SEC-89 sind deshalb die wichtigsten dieses Briefs, und die Ursache der Namensauflösungsstörung ist mit der Familie 05 Networking & Connectivity, Abschnitt 1.7 Namensauflösung zu klären.

Der zweite tragende Befund steht in der Form der Bewertung selbst. 323 Vorfälle mit der Einstufung Hoch sind ohne Feststellung geschlossen, und 315 von ihnen tragen keinen Schließvermerk. Für sich gelesen ist das das Bild einer versagenden Bearbeitung. 299 der 323 stammen aus einem einzigen Monat, 298 von ihnen tragen denselben Titel, und außerhalb dieser Welle bleiben 24 von 157. Dasselbe gilt für den Oktober 2026, der mit 2717 Vorfällen 55 Prozent des Bestands trägt, davon 2282 informativ eingestuft und 7 mit der Einstufung Hoch. Ein Massenvorgang verzerrt jede Verhältniszahl dieses Abschnitts, und SEC-75 verlangt deshalb, dass ein Massenabschluss als solcher erkennbar bleibt.

Die Bewertung dieses Abschnitts hat an vier Stellen einen naheliegenden Negativbefund widerlegt. Die Liste der Datenconnectoren nennt fünf Quellen, während 45 Tabellen aus mindestens sieben Quellsystemen fließen. 19 Regeln lesen die Prüfprotokolle des Verzeichnisses, für das kein Connector besteht, und die Tabelle ist belegt. Die Detektionsumgebung trägt als Vorgabewert 30 Tage Aufbewahrung, und dieser Wert ist für 40 der 45 belegten Tabellen überschrieben. Die 323 unbestimmten Vorfälle sind im Wesentlichen ein einzelner Vorgang. In allen vier Fällen zeigt eine Verwaltungsschnittstelle einen Teil und sieht dabei vollständig aus. Die vier Prüfpunkte SEC-44, SEC-48, SEC-51 und SEC-59 sind deshalb erfüllt und wären aus der jeweils naheliegenden Quelle als nicht erfüllt bewertet worden.

Die 27 nicht belegten Prüfpunkte haben drei Ursachen. 3 betreffen Verfahrensfragen, die keine Abfrage beantwortet, nämlich das Organisationsmodell der Eskalation, die Zuordnung eines Befundes über die Kennzeichnung und die Frist für eine Behebung. 1 betrifft die Datenebene, nämlich die Abdeckung der Endpunkterkennung je einzelnem Gerät, denn der Zufluss in die Tabellen belegt eine Anbindung und keine Abdeckung. Die übrigen 23 betreffen Gegenstände, die erhebbar sind und in dieser Erhebung nicht abgefragt waren, nämlich die Signalregeln der Detektionsumgebung und ihre Empfängerklassen, die Rollenzuweisungen auf den Arbeitsbereichen und damit das Recht, einen Vorfall zu schließen, die Netz- und Verschlüsselungskonfiguration der Arbeitsbereiche, die Leitplanken und Zuweisungen hinter dem gleichartigen Zustand sowie die Prüfsätze und Ausnahmen der Bewertungsebene.

## 6. Verfahrensbezogene Vorgaben

| Thema | Vorgabe |
| --- | --- |
| Schutzbedarfsfeststellung | Für die Detektionsumgebung besteht eine eigene Schutzbedarfsfeststellung. Sie trägt den höchsten Schutzbedarf aller Quellen, aus denen sie Daten aufnimmt, und sie trägt ihn unabhängig davon, welchen Schutzbedarf die überwachten Arbeitslasten einzeln haben |
| Aufnahme eines Abonnements | Ein neues Abonnement ist mit seiner Einrichtung überwacht. Die Überwachung ist keine Leistung, die beantragt wird, sondern eine Eigenschaft der Plattform, und ein Abonnement ohne Überwachung ist kein Abonnement dieser Plattform |
| Aufnahme in die erweiterte Detektion | Das Leistungsprofil für eine einzelne Arbeitslast wird beantragt. Der Antrag benennt die zusätzlichen Quellen, ihren Mengenzuwachs, die gewünschten Erkennungsinhalte und die Stelle, die die daraus entstehenden Vorfälle bearbeitet |
| Abgrenzung zur Plattformleistung | Die Plattform erbringt die Überwachung, die Bewertung, die Erkennung, den Zufluss, die Aufbewahrung und den Betrieb der Detektionsumgebung. Sie erbringt nicht die Beseitigung der Ursache eines Vorfalls in einer Arbeitslast und nicht die Behebung eines Befundes an einer Ressource der Arbeitslast |
| Meldung eines Sicherheitsvorfalls | Ein Vorfall wird über den vorgesehenen Weg gemeldet und nicht über eine persönliche Ansprache. Ein Vorfall, der nur mündlich besteht, ist nicht nachweisbar bearbeitet. Ein Verdacht ist zu melden und nicht vorab zu bewerten |
| Behebung eines Befundes | Ein Befund der Haltungsbewertung wird behoben oder als begründete Ausnahme geführt. Eine Ausnahme nennt den Grund, die verantwortende Stelle und ein Enddatum. Ein Befund, der seit Monaten besteht und nicht geführt ist, ist eine stillschweigende Risikoübernahme |
| Behandlung eines echten Treffers | Ein als echter Treffer eingeordneter Vorfall führt zu einer benannten Ursache und zu einer Maßnahme an dieser Ursache. Der Abschluss des Vorfalls ersetzt die Maßnahme nicht |
| Änderung an einem Erkennungsinhalt | Eine Analyseregel wird vor der Inbetriebnahme in der Erprobungsumgebung geprüft. Jede Änderung ist nachvollziehbar, und ihr Urheber ist feststellbar. Eine Regel, die abgeschaltet wird, trägt eine Begründung |
| Selbsttätiges Schließen | Eine Regel, die Vorfälle selbsttätig schließt, entsteht als befristete Entscheidung mit benannter Begründung. Sie wird regelmäßig überprüft, und die Überprüfung fragt nach der Ursache und nicht nach der Menge. Eine unbefristete Schließregel ist eine Abschaltung der Erkennung in anderer Form |
| Trennung von Erkennung und Abschluss | Wer einen Vorfall erzeugt, schließt ihn nicht. Wer eine Erkennung verantwortet, entscheidet nicht allein über ihre Unterdrückung |
| Übung des Vorfallswegs | Der Weg von der Erkennung über die Benachrichtigung bis zur Bearbeitung wird geprobt. Die Probe erfasst auch den Fall, dass kein Signal eintrifft, weil Stille sowohl einen ruhigen Zustand als auch einen Ausfall der Erkennung bedeuten kann |
| Austritt einer Arbeitslast | Mit dem Austritt einer Arbeitslast endet die erweiterte Detektion, nicht die Überwachung des Abonnements. Die bis dahin entstandenen Detektionsdaten bleiben bis zum Ende ihrer Aufbewahrungsfrist bestehen, und ihre Löschung folgt der Frist und nicht dem Austritt |

## Anhang: Technische Umsetzungsorte

Stand der Repositorien 11.11.2026.

| Repository | Aufgabe im Zielmodell |
| --- | --- |
| `lz-caf-management` | Nach der eigenen Beschreibung der Ort für die Konfiguration der Haltungsbewertung und der Protokollablage. Er enthält keine eigenen Ressourcen und ruft zwei Bausteine auf, nämlich eine Ressourcengruppe und einen Arbeitsbereich |
| `terraform-log-analytics-workspace` | Geteilter Baustein für einen Arbeitsbereich. Er trägt den Vorgabewert von 30 Tagen Aufbewahrung, der die Herkunft des Werts nach SEC-49 erklärt, und die Kapazitätsreservierung, die zur Tagesmenge der Detektionsumgebung passt |
| `wl-shared-services`, `modules/securitycenter` | Vorhandener Baustein für die Schutzklasse je Abonnement. Er wird von keinem Deployment aufgerufen |
| `lz-caf-core` | Leitplanken der Plattform. Vorgesehener Ort für die Zuweisung nach SEC-05 und SEC-106 |
| `lz-alerting` | Signalregeln und Empfängergruppen. Vorgesehener Ort für die Signale nach SEC-103 und SEC-104 |
| `lz-workflows` | Trägt in seinem Beschreibungsordner eine Darstellung zur Haltungsbewertung. Sie beschreibt und erzeugt nicht |

Feststellungen zum Durchsetzungsort

Für die Detektionsumgebung besteht kein Baustein. Eine Suche über alle 49 Repositorien nach den Namen der Detektionsarbeitsbereiche und nach ihrer Abonnementeinheit ergibt keinen Treffer. Kein Baustein erzeugt die Analyseregeln, die Datenconnectoren, die Automatisierungsregeln oder die Beobachtungslisten. Die 53 Analyseregeln, die 8 Automatisierungsregeln und die 5 Datenconnectoren bestehen damit ohne dokumentierten Entstehungsort, und das ist dieselbe Ursache, aus der SEC-63 nicht erfüllt ist. Ein Änderungsverlauf fehlt nicht nur auf der Verwaltungsebene, sondern auch im Code.

Der einzige Baustein, der die Schutzklasse je Abonnement setzen könnte, wird von keiner Aufrufstelle verwendet. Er ist vollständig vorhanden und wirkungslos. Gleichzeitig sind dreizehn Schutzpläne in allen 48 Abonnements gleich gesetzt. Der Zustand, den dieser Baustein herstellen würde, besteht also flächendeckend und entsteht nachweislich nicht aus ihm. Damit ist für SEC-04, SEC-05, SEC-22 bis SEC-32 und SEC-34 kein Durchsetzungsort belegt, und für SEC-107 bleibt offen, ob ein künftiges Abonnement den Zustand erbt oder ob er einmalig gesetzt wurde. Das ist die schärfste Form dieses Harmonisierungspunkts im gesamten Bestand, weil der Ort nicht fehlt, sondern besteht und nicht benutzt wird.

Die Beschreibung des Verwaltungsroots nennt eine Leistung, die er nicht erbringt. Nach seiner eigenen Darstellung stellt er die Konfiguration der Haltungsbewertung bereit, nach seinem Inhalt stellt er eine Ressourcengruppe und einen Arbeitsbereich bereit. Der Arbeitsbereich, den er erzeugt, ist nicht die Detektionsumgebung dieser Familie, sondern der Arbeitsbereich der Betriebsüberwachung. Die Trennung nach SEC-10 ist damit im Bestand gegeben, und die Beschreibung legt das Gegenteil nahe.

Die Kopplung des Arbeitsbereichs an die Diagnoseeinstellungen der übrigen Roots läuft über lokale, nicht eingecheckte Variablendateien. Sie ist im Code nicht sichtbar. Für SEC-36, SEC-37 und SEC-39 bis SEC-42 ist der Zufluss damit über die Wirkungsebene belegt, nämlich über die Belegung der Tabellen, und nicht über einen Bausteinort.

Die Sollwerte des Abschnitts 1.7, des Abschnitts 1.8 und des Abschnitts 1.9 betreffen Erkennungsinhalte und die Bearbeitung von Vorfällen. Sie sind nach SEC-109 Sollwerte der Inhaltsebene und tragen keinen technischen Durchsetzungsort. Sie sind über einen Nachweis geführt, und ihre Einhaltung ist eine Eigenschaft der Arbeitsweise und nicht einer Konfiguration.

Der gesamte Abschnitt 3.3 trägt keinen technischen Ort. Die 14 Sollwerte SEC-113 bis SEC-126 sind Beiträge des Workload-Teams und über einen erwarteten Nachweis geführt. Das ist eine Eigenschaft der Zuständigkeit und kein Mangel des Anhangs.

## Nach dem Einfügen in Confluence zu setzende Makros

| Makro | Ort |
| --- | --- |
| Inhaltsverzeichnis | Unmittelbar unter der Fassungszeile, vor den Kopfdaten |
