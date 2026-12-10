# Verweise, Querschnitt und Anker in den Vorgaben der Bank

Gilt in jedem Arbeitsschritt. Sie regelt drei Dinge, nämlich wie ein Steckbrief auf einen
anderen zeigt, wie eine Querschnittsfunktion von ihrer Ausprägung getrennt wird und wie
eine Vorgabe der Bank in den Steckbrief gelangt.

## 1 Form eines Verweises

Ein Verweis nennt die Servicefamilie mit Nummer und Namen sowie den Abschnitt mit Nummer
und Überschrift, zum Beispiel `Familie 13 Monitoring & Observability, Abschnitt 1
Sollkatalog – Zielkonfiguration`.

Beides ist nötig. Die Nummer findet das Dokument, die Überschrift überlebt eine
Verschiebung der Abschnittsnummern. Eine blanke Abschnittsnummer ist unzulässig. Ein
Dateiname ist unzulässig, weil er sich beim Fortschreiben ändert.

Es entsteht kein Abschnitt Referenzen. Ein Verweis steht an der Stelle, die er stützt,
also in der Zeile des Sollwerts, im Erläuterungsabsatz darunter oder in der
Abgrenzungstabelle. Eine gesammelte Liste am Dokumentende ist unzulässig.

Ein Verweis auf eine Richtlinie, eine Arbeitsanweisung, ein Plattformkonzept, eine
Herstellerseite oder ein Werkzeug ist in keiner Form zulässig. Siehe Abschnitt 4.

## 2 Prüfung jedes Verweises

Bei jedem Durchgang, auch beim Prüfen, gilt für jeden Verweis im bearbeiteten Dokument:

Öffne den Zielsteckbrief in `latest`. Prüfe, ob der genannte Abschnitt existiert und ob
er die erwartete Festlegung trägt.

Trägt er sie, ist der Verweis in Ordnung. Ändere nichts.

Existiert der Zielsteckbrief nicht, bleibt der Verweis stehen und wird im Verweisregister
als offen geführt. Er beschreibt die Zuständigkeit und nicht den Bestand.

Existiert der Steckbrief, trägt aber die Festlegung nicht, entsteht ein offener Punkt in
Abschnitt 5.1 mit der fachlich führenden Familie als Zuständigem. Schreibe die Festlegung
nicht selbst in den verweisenden Steckbrief. Eine fremde Definition im eigenen Dokument
erzeugt zwei Wahrheiten.

Heißt der Zielabschnitt anders als im Verweis, ziehe den Verweis nach und suche vorher im
Verweisregister alle weiteren Stellen, die auf denselben Abschnitt zeigen.

Prüfe zusätzlich die Gegenrichtung. Ist die Definition aus dem Querschnittssteckbrief im
verweisenden Steckbrief sauber aufgenommen, also als Ausprägung und nicht als Wiederholung
der allgemeinen Regel. Eine wiederholte allgemeine Regel wird gestrichen und durch den
Verweis ersetzt.

## 3 Verweisregister

Das Register liegt unter `$DZHYP_SERVICEBRIEF_ROOT\Verweisregister.md`. Es wird nicht
veröffentlicht und in keinem Steckbrief genannt.

Es wird beidseitig nachgehalten. Jeder Verweis steht beim verweisenden und beim
Zielsteckbrief, auch wenn nur ein Dokument ihn ausspricht. Nur so fällt beim Fortschreiben
auf, dass ein anderes Dokument auf die geänderte Stelle zeigt.

Nach jedem Durchgang, der ein Dokument geändert hat, wird das Register fortgeschrieben.
Neu entstandene Verweise werden aufgenommen, entfallene entfernt, und der Stand erhält das
Datum des Durchgangs.

Vor jeder Umbenennung oder Verschiebung eines Abschnitts werden die eingehenden Verweise
auf diesen Abschnitt im Register gesucht und anschließend nachgezogen.

Ein Gegenverweis im Dokument ist nicht in jedem Fall nötig. Verweist eine konsumierende
Familie auf eine Querschnittsfamilie, genügt der eine Verweis. Verweisen zwei
Querschnittsfamilien aufeinander, muss der Verweis gegenseitig sein, weil beide festlegen
und die Grenze auf beiden Seiten gleich beschrieben sein muss. Fehlt dort die Gegenstelle,
ist das ein Mangel und wird im Register als offener Punkt geführt.

## 4 Querschnittsfunktionen

Sechs Familien sind Querschnittsfamilien.

| Familie | Gegenstand |
| --- | --- |
| 04 Secrets, Key & Certificate Management | Haltung und Lebenszyklus von Geheimnissen, Schlüsseln und Zertifikaten |
| 05 Networking & Connectivity | Netzzonen, Filterung, private Anbindung, Namensauflösung und hybride Anbindung |
| 13 Monitoring & Observability | Protokollablage, Aufnahmepfad, Aufbewahrung und Alarmierungsmechanik |
| 14 Backup & Recovery Services | Sicherungs- und Wiederherstellungsverfahren |
| 15 Identity & Access Services | Identitäten, Gruppen, Rollen, Vergabeebenen und Rezertifizierung |
| 16 Security Services | Detektionsinhalte und Vorfallsbearbeitung |

Alle übrigen Familien sind konsumierend.

Die allgemeine Sollkonfiguration einer Querschnittsfunktion steht genau einmal, nämlich
im fachlich führenden Steckbrief. Jeder andere Steckbrief trägt allein die
dienstspezifische Ausprägung, also die Protokollkategorien, die sein Dienst liefert, die
Rollen, die an seinem Dienst gebraucht werden, oder die Subresource seines privaten
Endpunkts.

Ein Querschnittssteckbrief ist für sein eigenes Thema in sich vollständig. Er trägt die
Definition ausgeschrieben, und der Leser muss für das Verständnis kein zweites Dokument
öffnen. Er ersetzt seine eigene Definition nie durch einen Verweis nach außen. Für ein
Thema, das ihm nicht gehört, verweist er.

### Abgrenzungstabelle

Jeder Querschnittssteckbrief trägt im Kopf, vor Abschnitt 1, genau eine Tabelle mit diesen
Spalten.

| Thema | Festgelegt in diesem Brief | Festgelegt im anderen Steckbrief |
| --- | --- | --- |

Die Spalte Thema nennt den Gegenstand knapp. Die zweite Spalte sagt, was dieser Brief
entscheidet. Die dritte Spalte sagt, was der andere entscheidet, und nennt ihn in der Form
aus Abschnitt 1.

Eine Zeile deckt beide Richtungen ab. Es entsteht keine zweite Tabelle für die
Gegenrichtung und kein zweiter Abschnitt mit demselben Inhalt weiter unten.

Ein konsumierender Steckbrief trägt diese Tabelle ebenfalls, soweit er mehrere
Querschnittsfunktionen berührt. Berührt er nur eine, genügt der Verweis an der Stelle.

## 5 Anker in den Vorgaben der Bank

Eine Festlegung der Bank wird im Steckbrief ausgeschrieben. Die Quelle wird nicht genannt,
weder mit Nummer noch mit Titel noch mit einer Umschreibung wie laut Richtlinie oder gemäß
Arbeitsanweisung. Dasselbe gilt für Herstellerdokumentation, Normen, Normnummern und
Rahmenwerke.

Der Steckbrief trägt also den Satz, nicht den Nachweis. Ein Beispiel. Richtig ist `Ein
Server-, Client- oder Codesignaturzertifikat ist höchstens zwei Jahre gültig.` Falsch ist
jede Fassung, die zusätzlich die Richtlinie, ihren Abschnitt oder ihre Nummer nennt.

Übernommen wird die Festlegung und nicht das Verfahren. Eine Frist, eine Höchstdauer, eine
Mindeststärke, eine Pflicht und eine Zuständigkeit gehören in den Steckbrief. Der Ablauf
eines Antrags, die Rolle, die ihn bearbeitet, und das Werkzeug, in dem er läuft, gehören
nicht hinein. Handelt eine weitere Stelle, wird sie im Satz des Sollwerts benannt und
nicht in der Spalte Zuständigkeit.

### Auswahl der zu lesenden Richtlinien

Lies je Durchgang nur die Themen, die der bearbeitete Steckbrief berührt. Die Zuordnung
steht in `$DZHYP_SERVICEBRIEF_ROOT\Richtlinienzuordnung.md`, geordnet nach sechzehn
Themen mit führender Richtlinie, den Festlegungen als ganzen Sätzen, den Begriffen, den
Konflikten und den Lücken.

Berührt der Steckbrief ein Thema, das die Zuordnung nicht führt, lies die Richtlinie
selbst unter `$DZHYP_RICHTLINIEN_ROOT` und ergänze das Thema anschließend in der
Zuordnung. Die Zuordnung ist eine Arbeitsdatei und wächst mit.

### Rangfolge

Eine interne Vorgabe hat Vorrang vor einer Herstellerempfehlung. Weicht der Hersteller ab,
gilt die interne Vorgabe, und die Abweichung wird nicht erwähnt.

Greifen zwei interne Vorgaben für denselben Gegenstand, gilt die strengere. Bei zwei
Aufbewahrungsfristen gilt die längere.

Ein Widerspruch zwischen zwei internen Vorgaben erscheint als offener Punkt in Abschnitt
5.1. Er wird nicht durch eine Quellenangabe entschieden und nicht im Dokument
auserzählt. Der Steckbrief trägt den strengeren Wert und 5.1 trägt die Klärung.

### Definition ohne Festlegung außerhalb

Braucht der Steckbrief eine Festlegung, die es bankweit nicht gibt, bleibt die Definition
im Steckbrief und erzeugt einen offenen Punkt in 5.1 mit der fachlich führenden Stelle als
Zuständigem. Der Steckbrief ist dann der Ort, an dem die Lücke sichtbar wird, und nicht
der Ort, an dem sie stillschweigend geschlossen wird.

Zwei Fälle sind bekannt. Die Schweregradskala der Alarmierung hat in den Vorgaben der Bank
keinen Anker, denn es existieren zwei verschiedene vierstufige Skalen und eine dreistufige
Eskalation, aber keine Stufung Sev0 bis Sev4. Ein Steckbrief verwendet deshalb keine
Sev-Stufe, sondern beschreibt Empfängerklasse und Reaktionsweg, und 5.1 trägt die Klärung.
Für die Cloud-Governance existiert kein verbindliches Dokument der Bank, das vorhandene
Rahmenwerk ist ausdrücklich empfehlend. Eine Vorgabe, die sich allein darauf stützen
würde, wird als Festlegung dieses Steckbriefs geführt und in 5.1 zur Entscheidung gestellt.

Ebenso hat die Stufung von Wiederanlaufzeit und tolerierbarem Datenverlust keinen Anker.
Beide werden je IT-Service einzeln aus der Business Impact Analyse abgeleitet. Ein
Steckbrief unterstellt deshalb keinen Standardwert, sondern nennt in Abschnitt 2.1 die
technische Leistung und ihre Grenze und fordert die Werte in Abschnitt 3.3 als Beitrag des
Workload-Teams ein.

### Plattformlücken

Eine Vorleistung, die die Plattform nicht erbringt, erscheint ausdrücklich als Lücke, und
zwar in Abschnitt 5.1 mit IT-CT als Zuständigem.

Ein zentral nicht erfülltes Control wird nie auf das Workload-Team übertragen. Die Prüfung
dafür ist einfach. Steht eine Anforderung in Abschnitt 3.3, muss das Workload-Team sie aus
eigener Kraft erfüllen können. Setzt sie eine zentrale Vorleistung voraus, die es nicht
gibt, gehört sie nach 5.1 und nicht nach 3.3.

## 6 Ausgeschlossen

Kein Abschnitt Referenzen. Keine Quellenangabe. Keine Nennung einer Richtlinie, einer
Arbeitsanweisung, einer Norm oder einer Herstellerseite. Keine Erwähnung von CP-DIN. Kein
Verweis über einen Dateinamen. Keine zweite Abgrenzungstabelle für die Gegenrichtung.
Keine Wiederholung einer allgemeinen Querschnittsregel im konsumierenden Steckbrief.
