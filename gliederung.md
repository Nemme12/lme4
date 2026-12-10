# Gliederung und Sollkonfiguration

Verbindliche Form jedes Servicesteckbriefs. Sie gilt in jedem Arbeitsschritt. Weicht ein
bestehendes Dokument ab, wird es beim Fortschreiben angepasst und nicht die Form.

Beweglich ist allein die Themenliste in der Mitte von Abschnitt 1. Alles andere liegt
fest.

## 1 Datei und Seitentitel

Die führende Fassung liegt in `latest` und trägt den Confluence-Seitentitel als
Dateinamen, ohne Fassungsnummer.

Der Seitentitel lautet `<Nummer> <Servicefamilie> – Servicebrief`, also zum Beispiel
`13 Monitoring & Observability – Servicebrief`. Die Nummer vorn sortiert den Ordner nach
Familien und macht einen Verweis eindeutig.

Die heutigen sechs Dateien folgen dieser Form nicht. Bis zu ihrem nächsten
Fortschreiben gilt diese Zuordnung.

| Familie | Datei in `latest` |
| --- | --- |
| 01 Storage Services | `Azure Storage Servicebrief.md` |
| 05 Networking & Connectivity | `Servicebrief für Networking & Connectivity in Azure- Technische Beschreibung und Anforderungen.md` |
| 06 Compute Services | `Compute Services- Servicebeschreibung und technische Sollkatalog für Azure Virtual Machines und Managed Disks.md` |
| 13 Monitoring & Observability | `Monitoring & Observability – Servicebeschreibung und technischer Sollkatalog für Azure Monitor.md` |
| 15 Identity & Access Services | `Servicebrief zu Identity & Access Services- Microsoft Entra ID und Azure RBAC.md` |

Wird eine dieser Dateien fortgeschrieben, entsteht die neue Fassung unter dem neuen
Seitentitel und der alte Name wandert mit der alten Fassung nach `Archiv`.

Familie 04 ist auf diesem Weg bereits umgestellt und liegt als
`04 Secrets, Key & Certificate Management – Servicebrief.md` vor.

## 2 Kopf

Genau eine Überschrift ersten Grades am Dateianfang, der Seitentitel. Die heutigen
Dateien tragen zwei, das ist zu beheben.

Danach in dieser Reihenfolge:

Eine Zeile zur Einordnung des Dokuments, kursiv, nach dem Muster
`DZ HYP | Servicebeschreibung und technischer Sollkatalog`.

Eine Fassungszeile nach dem Muster `Fassung <X.Y> – <Dokumentstatus> | <TT.MM.JJJJ>`.

Die Kopfdatentabelle mit den Spaltenköpfen `| Merkmal | Beschreibung |` und genau diesen
neun Zeilen in dieser Reihenfolge.

| Merkmal | Inhalt |
| --- | --- |
| Servicefamilie | Nummer und Name nach der Zielstruktur |
| Leistungsprofile | Die enthaltenen Dienste, bei mehreren Profilen mit Kennzeichnung P1, P2 und so weiter |
| Service Owner und Ansprechpartner | Die Organisationseinheit |
| Bereitstellung | Wie der Dienst bezogen wird |
| Standort | Die Region |
| Angestrebtes Schutzprofil | Notation T2 · I2 · A2 · V2 · D1 |
| Dokumentstatus | Entwurf, in Abstimmung oder freigegeben |
| Produktstatus | Freigabe des Dienstes |
| Reifegrad des Angebots | Ob das Angebot heute verfügbar ist |

Keine Hervorhebung in den Kopfdaten. Ein Dienst kann freigegeben und gleichzeitig noch
nicht angeboten sein, deshalb sind Dokumentstatus, Produktstatus und Reifegrad drei
Felder und nicht eines.

Die Zielstruktur nennt in ihrer Standardstruktur zusätzlich enthaltene Dienste,
Sicherheitsfunktion, Betriebsmodell und Verbindlichkeit. Diese vier entfallen im Kopf.
Enthaltene Dienste stehen in den Leistungsprofilen, das Betriebsmodell in Abschnitt 3,
und die Verbindlichkeit ergibt sich aus Dokumentstatus und Produktstatus.

Danach ein Absatz Kurzbeschreibung für den Servicekatalog, höchstens fünf Sätze.

Danach ein Absatz Geltungsbereich, der benennt, was der Brief abdeckt und was nicht.

Danach die Lesehilfe nach Abschnitt 3 dieser Datei.

Bei einer Querschnittsfamilie danach die Abgrenzungstabelle nach `referenz/verweise.md`.

Danach das Inhaltsverzeichnis-Makro nach `referenz/confluence.md`. Im Markdown steht an
dieser Stelle nichts, das Makro wird erst in Confluence gesetzt und erscheint in der
Makroliste.

Ein eigener Abschnitt Referenzen entsteht nicht. Ein Verweis steht dort, wo die Aussage
steht, die er stützt.

Es gibt keine Änderungshistorie und keinen Absatz zu Änderungen gegenüber der
Vorfassung.

## 3 Lesehilfe, wörtlich

Dieser Absatz steht wortgleich in jedem Steckbrief. Er wird nicht umformuliert.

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

## 4 Abschnitt 1, Sollkatalog mit der Zielkonfiguration

Überschrift wörtlich `## 1. Sollkatalog – Zielkonfiguration`.

Der erste Unterabschnitt liegt fest. `### 1.1 Schutzprofil und Geltungsbereich` mit
dieser Tabelle.

| Zielklasse | Bedeutung für den Service | Wesentliche Beiträge des Sollkatalogs |
| --- | --- | --- |

Je Schutzziel eine Zeile, also fünf Zeilen für T, I, A, V und D. Die Zielklasse steht als
Klasse mit ihrer Bedeutung, etwa T2 – Vertraulichkeit hoch. Diese Tabelle trägt keine
Kennung, weil sie die Einordnung und nicht die Konfiguration beschreibt.

Der letzte Unterabschnitt liegt ebenfalls fest. `### 1.n Leistungsgrenzen und Kapazität`
mit den Spaltenköpfen `| Grenze | Bedeutung für Workloads |`. Er trägt keine Kennung.

Dazwischen liegt die Themenliste frei. Sie richtet sich nach der Perspektive des
Service. Eine über alle Familien gleiche Themenliste gibt es nicht. Jeder dieser
Unterabschnitte besteht aus einem optionalen Begriffsabsatz, der Sollkonfigurationstabelle
und einem optionalen Absatz zur Abgrenzung.

### 4.1 Die Sollkonfigurationstabelle

Genau diese Spaltenköpfe, in dieser Reihenfolge.

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |

Die Kennung besteht aus dem Kürzel der Familie nach der Zielstruktur, einem Bindestrich
und einer laufenden Nummer, etwa `MON-07`. Die Nummer ist zweistellig und wird ab 100
dreistellig. Die Nummerierung beginnt je Familie bei 01 und läuft über alle Abschnitte
des Dokuments fort, nicht je Unterabschnitt.
Eine Kennung wird nie neu vergeben und nie umnummeriert. Entfällt eine Zeile, bleibt ihre
Nummer unbenutzt.

Die Einstellung benennt das fachliche Konfigurationsthema in wenigen Wörtern, nicht den
Parameter.

Der Sollwert steht als vollständiger Satz und beschreibt nur den Zielzustand. Keine
Parameternamen, keine Modulnamen, keine Dateinamen. Diese gehören in den Anhang. Ist der
Sollwert noch offen, steht der Hinweis festzulegen im Satz, und die Entscheidung steht in
Abschnitt 5.1.

Die Zuständigkeit trägt genau einen von drei Werten, nämlich IT-CT, Workload-Team oder
Microsoft. Kein Schrägstrich, keine Mehrfachbelegung. SO-SEC ist allein im Steckbrief der
Familie 16 Security Services zulässig. Handeln bei einem Sollwert zwei Stellen, wird die
Zeile geteilt, weil jede Zeile ihre eigene Kennung trägt und für sich prüfbar sein muss.
Handelt eine weitere Stelle, etwa SO-PBO im OIM, die PKI oder das
Berechtigungsmanagement, wird sie im Satz des Sollwerts benannt. Die Spalte trägt dann die
Stelle, die den Sollwert gegenüber der Plattform verantwortet. Der Wert Microsoft bleibt
nötig, weil ein Eintrag IT-CT bei einer von Microsoft verwalteten Funktion eine falsche
Aussage wäre.

Die Spalte Trägt nennt die Schutzziele mit Klasse, getrennt durch einen Mittelpunkt,
etwa `T2 · A2`. Trägt eine Zeile zu keinem Schutzziel bei, steht dort ein Gedankenstrich.

Bei mehreren Leistungsprofilen bleibt es bei einer Sollwert-Spalte. Gilt ein Sollwert für
alle Profile, steht er einmal. Weicht er ab, wird die Zeile je Profil geteilt, das Profil
steht vorn in der Einstellung, und jede geteilte Zeile trägt ihre eigene Kennung. Zwei
Profilspalten entstehen nicht, auch nicht bei zwei Profilen.

## 5 Abschnitt 2, Servicelevel und Wiederherstellung

Überschrift `## 2. Servicelevel und Wiederherstellung`.

`### 2.1 Servicelevel und Abhängigkeiten` mit den Spaltenköpfen
`| Kennzahl | Standardprofil | Grenze |`.

Dieser Unterabschnitt nennt die technische Leistung der Plattform und ihre Grenze. Er
unterstellt keinen Standardwert für RTO und RPO. Diese Werte werden je IT-Service einzeln
aus der Business Impact Analyse abgeleitet und außerhalb des Steckbriefs geführt. Der
Steckbrief benennt, welche Wiederanlaufzeit die Plattform technisch stützen kann und
unter welcher Voraussetzung. Die Festlegung des Werts selbst ist eine Leistung des
Workload-Teams und steht mit Kennung in Abschnitt 3.3.

`### 2.2 Technische Wiederherstellung nach Fehlerbild` mit den Spaltenköpfen
`| Fehlerbild | Technische Leistung | Voraussetzung / Grenze |`.

`### 2.3 Wiederanlaufkette und Abgleich mit der Anforderung` mit den Spaltenköpfen
`| Glied | Zuständig | Technischer Planungswert | Herkunft des Werts |`.

Die drei Unterabschnitte tragen keine Kennung. Eine Kennung trägt allein die Zeile in
3.3, mit der das Workload-Team das geforderte RTO und RPO beibringt.

### Die drei Größen und wer sie bringt

Abschnitt 2 führt drei Größen, und jede hat genau einen Eigentümer. Werden sie vermischt,
setzt der Steckbrief eine Anforderung, die ihm nicht zusteht.

| Größe | Wer bringt sie | Was sie sagt |
| --- | --- | --- |
| Technisch stützbare Wiederanlaufzeit | IT-CT | Wie lange die technische Wiederherstellung je Fehlerbild dauert und wovon die Dauer abhängt |
| Erreichbarer Wiederherstellungspunkt | IT-CT | Welcher Datenstand je Wiederherstellungsweg verfügbar ist |
| Gefordertes RTO und RPO des IT-Service | Workload-Team aus der Business Impact Analyse | Was der Geschäftsprozess verträgt |

Für die Leistung der Plattform gelten die Begriffe technisch stützbare Wiederanlaufzeit
und erreichbarer Wiederherstellungspunkt. Die Begriffe RTO und RPO bleiben der
Anforderung des IT-Service vorbehalten. Eine Formulierung wie angestrebtes RPO beschreibt
eine Fähigkeit mit dem Wort der Anforderung und dreht damit die Richtung um.

### Die Wiederanlaufkette

Die Wiederanlaufzeit des Geschäftsprozesses ist eine Summe, und die Plattform besitzt nur
einen Teil der Glieder. Abschnitt 2.3 zerlegt die Kette und benennt je Glied genau eine
zuständige Stelle. Ein Glied ohne Zuständigen oder mit zwei Zuständigen ist unzulässig,
ebenso ein gemeinsames Zeitbudget als eigenes Glied.

Der Steckbrief nennt die Summe der Glieder von IT-CT. Die Summe der ganzen Kette nennt er
nicht, weil die übrigen Glieder je IT-Service aus der Business Impact Analyse kommen.

Zum Schluss steht der Abgleich. Der Vergleich der technisch stützbaren Leistung mit dem
geforderten RTO und RPO findet beim Onboarding des IT-Service statt. Reicht die Leistung
der Plattform für einen erwarteten Bedarf nicht, steht das als offener Punkt in 5.1 und
nicht als Zusage in Abschnitt 2.

Eine Zuordnung der Verfügbarkeitsklassen V0 bis V3 auf Zeitbänder nimmt der Steckbrief
nicht vor. Die Klassen tragen im Schutzprofil die Stufen gering, mittel, hoch und sehr
hoch. Ein Zeitband je Klasse ist in den Vorgaben der Bank nicht belegt.

## 6 Abschnitt 3, Betriebsmodell und Zuständigkeiten

Überschrift `## 3. Betriebsmodell und Zuständigkeiten`.

`### 3.1 Zuständigkeitsmodell` als Matrix mit einer Spalte je Akteur. Die Akteure sind
IT-CT, Workload-Team und Microsoft, bei Familie 16 zusätzlich SO-SEC. Handelt eine
weitere Stelle, erhält sie hier eine Spalte, weil die Matrix das Betriebsmodell und nicht
die Sollkonfiguration beschreibt.

`### 3.2 Automatisierte Plattformleistung im Onboarding` als Absatz ohne Tabelle. Er
benennt, was ein Workload-Team ohne eigenes Zutun erhält.

`### 3.3 Was die konsumierende Seite bereitstellt` mit den Spaltenköpfen
`| Kennung | Thema | Beitrag des Workload-Teams | Erwarteter Nachweis |`.

Jede Zeile trägt eine Kennung aus demselben Nummernraum wie die Sollkonfiguration. Jede
Zeile trägt einen erwarteten Nachweis, also das prüfbare Artefakt, mit dem das Team die
Pflicht als erbracht belegt. Ohne diese Angabe wird bei jeder Freigabe neu verhandelt, was
als erbracht gilt.

RTO und RPO stehen hier als Beitrag des Workload-Teams.

Danach zwei Absätze. Einer dazu, was ebenso für die Plattformfunktion gilt. Einer dazu,
was nicht im Service enthalten ist.

## 7 Abschnitt 4, Weitere Serviceinformationen

Überschrift `## 4. Weitere Serviceinformationen`.

`### 4.1 Hersteller, Zertifizierungen und Datenverarbeitung` mit den Spaltenköpfen
`| Bereich | Beschreibung |`.

`### 4.2 Kosten und Kapazität` mit den Spaltenköpfen `| Kostentreiber | Bedeutung |`.

Beide tragen keine Kennung. Ein Preis steht ohne Quellenangabe und ohne Betrag, soweit
der Betrag nicht verbindlich zugesagt ist. Benannt wird der Kostentreiber.

## 8 Abschnitt 5, Noch offene Produktfestlegungen

Überschrift `## 5. Noch offene Produktfestlegungen`. Hier und nur hier stehen offene
Punkte. Außerhalb von Abschnitt 5 steht kein offener Punkt.

`### 5.1 Zu entscheidende Festlegungen` mit den Spaltenköpfen
`| Entscheidung | Verbleibende Festlegung | Zuständig |`.

Hierher gehören jeder Sollwert mit dem Hinweis festzulegen, jede Plattformlücke, jeder
Verweis ohne Ziel, jeder Widerspruch zwischen Herstellerempfehlung und interner Vorgabe
und jede Definition ohne Anker außerhalb. Eine Plattformlücke wird ausdrücklich als
solche benannt und nie zur Pflicht des Workload-Teams.

`### 5.2 Abgleich mit dem Bestand`. Davor ein Absatz mit Stichtag und
Erhebungsgrundlage. Danach eine oder mehrere Tabellen mit den Spaltenköpfen
`| Prüfpunkt | Befund | Zu veranlassen |`.

Jede Aussage in 5.2 führt auf eine Abfrage der Erhebung zurück. Was keine Abfrage
abdeckt, steht als nicht belegt und zu prüfen und wird damit zum Prüfpunkt. Ein geratener
Befund entsteht nicht.

Unterschieden wird zwischen Ist-Zustand, beschlossenem Soll-Zustand, Empfehlung und
Annahme, und ebenso zwischen verfügbaren, konfigurierten, erzwungenen und nachweislich
wirksamen Funktionen.

## 9 Abschnitt 6, Verfahrensbezogene Vorgaben

Überschrift `## 6. Verfahrensbezogene Vorgaben` mit den Spaltenköpfen
`| Thema | Vorgabe |`.

Hier stehen die organisatorischen Anforderungen, die den Dienst betreffen, etwa
Störungsbearbeitung, Änderungen, Freigabe, Aufbewahrung und Notfall. Übernommen wird die
Festlegung und nicht das Verfahren. Die Richtlinie wird nicht genannt. Grundlage ist die
Richtlinienzuordnung.

Der Abschnitt ist Pflicht. Ohne ihn haben organisatorische Vorgaben keinen Ort und
wandern in die Sollwerte.

## 10 Anhang, technische Umsetzungsorte

Überschrift `## Anhang: Technische Umsetzungsorte` mit den Spaltenköpfen
`| Repository | Aufgabe im Zielmodell |`, danach ein Absatz zum Durchsetzungsort und eine
Zeile `Repository-Stand: TT.MM.JJJJ.`.

Der Anhang ist Pflicht. Er richtet sich an IT-CT und nicht an das Workload-Team. Er
benennt knapp den Ort der Umsetzung und enthält keinen Code. Grundlage ist der Skill
`dzhyp-cloud-infra`, dessen Inhalte nicht wiederholt werden.

## 11 Redaktion

Deutsch, sachlich, kurze Sätze, einheitliche Terminologie. Tabellen und Aufzählungen vor
Fließtext. Fließtext nur, wo eine Tabelle die Aussage verfehlt.

Verbindliche Anforderung und Empfehlung werden unterschieden.

Keine allgemeine Technologiebeschreibung. Das Dokument setzt das Wissen von IT-CT und dem
Workload-Team voraus.

Keine Quellenangabe. Keine Quellenspalte, keine Fußnote, kein Belegverweis, auch nicht
für Preise und Herstellerzusagen.

CP-DIN wird nicht erwähnt.

Keine Semikolons. Keine Fettschrift.

Innerhalb des Dokuments steht keine Aussage zweimal.

Es wird nichts aufgenommen, was der Steckbrief für eine Entscheidung oder eine Umsetzung
nicht braucht.

## 12 Ausgeschlossen

Eine Bedrohungsmatrix, auch nicht als Anhang und auch nicht bei einer Erstbewertung.

Ein eigener Abschnitt Referenzen.

Eine Änderungshistorie und ein Absatz zu Änderungen gegenüber der Vorfassung.

Ein zweites, kompaktes Entscheidungsblatt mit Ankreuzfeldern. Je Familie gibt es ein
Dokument.

Eine Angabe von Spaltenbreiten. Die Tabellen bleiben schmal, damit die automatische
Breite in Confluence trägt.
