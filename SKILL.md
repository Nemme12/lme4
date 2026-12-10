---
name: servicebrief
description: Erstellt, prüft und schreibt die Servicesteckbriefe der DZ HYP für die Azure-Plattform fort. Nutze diesen Skill, sobald ein Servicesteckbrief, ein Sollkatalog oder eine Zielkonfiguration zu einer Servicefamilie entstehen, geprüft oder aktualisiert werden soll, und ebenso bei der Erhebung des Ist-Stands einer Familie über den Azure Resource Graph. Greif auch zu, wenn nur eine Servicefamilie genannt wird, etwa "Steckbrief Storage", "Sollkatalog für Key Vault" oder "Familie 13 prüfen". NICHT für Terraform-Code, dafür `dzhyp-terraform-standards`. NICHT für Zuständigkeitsfragen im Bestand, dafür `dzhyp-cloud-plattform`.
---

# Servicesteckbrief

Erzeugt und pflegt die Servicesteckbriefe der DZ HYP. Je Servicefamilie gibt es genau
ein Dokument. Es beschreibt die Sollkonfiguration der Familie und enthält deren Inhalte
vollständig.

## Aufruf

Der Nutzer gibt die Servicefamilie an, sonst nichts. Zulässig sind die zweistellige
Nummer und der Name, also sowohl `13` als auch `Monitoring & Observability`. Löse beides
gegen die Servicefamilientabelle der Zielstruktur auf. Trifft die Angabe keine Familie,
brich ab und nenne die 16 zulässigen Familien.

Nennt der Nutzer den Arbeitsschritt nicht, frage nach und biete die fünf Schritte an.

| Schritt | Zweck | Referenz |
| --- | --- | --- |
| Erheben | Ist-Stand und Belegbasis zu einem Stichtag ermitteln | `referenz/erheben.md` |
| Erstellen | Neuen Servicesteckbrief erzeugen | `referenz/erstellen.md` |
| Fortschreiben | Bestehenden Servicesteckbrief aktualisieren | `referenz/fortschreiben.md` |
| Prüfen | Lücken und Abweichungen finden, ohne das Dokument zu ändern | `referenz/pruefen.md` |
| Harmonisieren | Konsistenz zwischen mehreren Steckbriefen herstellen | `referenz/harmonisieren.md` |

Lies die Referenzdatei des gewählten Schritts erst, wenn der Schritt beginnt. Fehlt sie,
melde den Schritt als noch nicht verfügbar und brich ab. Erfinde seinen Ablauf nicht.

Für Gliederung, Sollkonfiguration und Redaktion gilt in jedem Schritt
`referenz/gliederung.md`. Für Verweise, Querschnitt und die Anker in den Vorgaben der
Bank gilt `referenz/verweise.md`. Für die Übergabe nach Confluence gilt
`referenz/confluence.md`.

## Skripte

Alles, was ohne Urteil entscheidbar ist, prüft ein Skript. Zwei stehen bereit, eines für
ein einzelnes Dokument und eines für die Beziehungen zwischen allen Dokumenten.

### Ein Dokument prüfen

Lass dieses Skript jeden Schritt abschließen, der ein Dokument geschrieben hat, und nutze
es im Schritt Prüfen als ersten Zugriff.

```
node "${CLAUDE_SKILL_DIR}/scripts/steckbrief-pruefen.mjs" "<pfad zur datei>"
```

Es prüft Abschnitte, feste Unterabschnitte, Kopfdaten, Spaltenköpfe, Kennungen, die
Werte der Spalte Zuständigkeit, die Lage der offenen Punkte, die Verweisform, die
Makroliste und die Redaktionsregeln. Es meldet je Befund die Zeile und gibt 1 zurück,
sobald ein roter Befund vorliegt. Mit `--json` wird die Ausgabe maschinenlesbar, mit
`--kuerzel KEY` wird das Familienkürzel vorgegeben.

Suche diese Punkte nicht von Hand. Das Skript findet sie vollständig und in Sekunden.
Die inhaltliche Beurteilung bleibt deine Aufgabe.

### Verweise über alle Dokumente sammeln

Dieses Skript trägt den Schritt Harmonisieren. Es liest einen Ordner mit Steckbriefen und
baut das Verweisregister neu.

```
node "${CLAUDE_SKILL_DIR}/scripts/verweise-sammeln.mjs" "<ordner>" [--json]
```

Es bestimmt je Datei die Familie, erfasst beide Verweisformen, prüft jeden Verweis gegen
sein Ziel und berichtet die Familien ohne Dokument mit der Zahl der Verweise, die auf sie
zeigen. Diese Zahl sagt, welches fehlende Dokument am meisten blockiert. Eine Datei, deren
Familie sich nicht bestimmen lässt, nennt es ausdrücklich. Ihre Verweise sind dann erfasst,
aber keiner Zeile der Matrix zugeordnet.

Das Skript ändert nichts. Es liest und berichtet.

### Fertigstellungsstand aller Familien berichten

Dieses Skript trägt die Statusmeldung. Es fasst für alle 16 Servicefamilien zusammen, was
vorliegt und wie weit es ist.

```
node "${CLAUDE_SKILL_DIR}/scripts/stand-berichten.mjs" "<ordner>" [--json] [--markdown]
```

Es ruft `steckbrief-pruefen.mjs` je vorhandenem Dokument und `verweise-sammeln.mjs` über
den Ordner auf und gibt je Familie die Nummer, den Namen, die Rolle, die Zahl der
Kennungen, die roten und gelben Befunde, die Zahl der eingehenden Verweise und den
Fertigstellungswert aus. Mit `--markdown` entsteht eine Tabelle zum Einfügen in eine
Arbeitsdatei, mit `--json` eine maschinenlesbare Ausgabe.

Der Fertigstellungswert trägt genau einen von fünf Zuständen.

| Wert | Bedeutung |
| --- | --- |
| fehlt | Für die Familie liegt kein Dokument vor |
| in Überführung, n rot | Das Dokument liegt vor und trägt rote Befunde |
| grün mit n gelb | Keine roten, aber gelbe Befunde |
| grün, Dateiname noch umzubenennen | Keine Befunde, aber der Dateiname folgt noch nicht dem Seitentitel |
| fertig | Keine Befunde und der Dateiname folgt dem Seitentitel |

Der Wert beurteilt allein die mechanisch prüfbare Form. Ein Dokument mit dem Wert fertig
kann inhaltlich offene Punkte tragen. Die stehen in seinem Abschnitt 5 und nicht in diesem
Bericht. Sage das in der Meldung mit, damit der Wert fertig nicht als inhaltliche Freigabe
gelesen wird.

Das Skript ändert nichts. Es liest und berichtet.

## Pfade

Alle Pfade bilden sich unter zwei Wurzeln, die als Umgebungsvariablen gesetzt sind. Der
Skill enthält keinen absoluten Pfad, weil er sonst nur auf einem Rechner läuft.

| Variable | Inhalt |
| --- | --- |
| `DZHYP_SERVICEBRIEF_ROOT` | Ordner mit den Steckbriefen, Arbeitsdateien und Erhebungen |
| `DZHYP_RICHTLINIEN_ROOT` | Ordner mit den Richtlinien und Arbeitsanweisungen der Bank |

| Zweck | Pfad unter der Wurzel |
| --- | --- |
| Führende Steckbriefe | `$DZHYP_SERVICEBRIEF_ROOT\latest` |
| Überholte Fassungen | `$DZHYP_SERVICEBRIEF_ROOT\Archiv` |
| Ordnende Vorgabe | `latest\DZ HYP – Zielstruktur des Cloud-Servicekatalogs.md` |
| Richtlinienzuordnung | `$DZHYP_SERVICEBRIEF_ROOT\Richtlinienzuordnung.md` |
| Verweisregister | `$DZHYP_SERVICEBRIEF_ROOT\Verweisregister.md` |
| Vorlage der Erhebungsnotiz | `$DZHYP_SERVICEBRIEF_ROOT\Erhebungsnotiz-Vorlage.md` |
| Abfragen und Ergebnisse | `$DZHYP_SERVICEBRIEF_ROOT\<Domäne>` |
| Richtlinien der Bank | `$DZHYP_RICHTLINIEN_ROOT` |

Ist eine der beiden Variablen nicht gesetzt, brich ab und nenne sie. Rate keinen Pfad
und suche nicht im Dateisystem danach.

Fehlt eine der genannten Dateien, brich mit einer Meldung ab, die die fehlende Datei
benennt. Arbeite nicht auf halber Grundlage weiter.

## Quellenlage

Lies Steckbriefe ausschließlich aus `latest`. Die versionierten Dateien im
übergeordneten Ordner Service Bewertung sind überholt, auch wenn eine von ihnen jünger
oder vollständiger wirkt.

Die Fassungszeile im Dokument ist eine Angabe im Text und kein Nachweis des Inhalts.
Zwei Dateien mit derselben Fassungsnummer können verschieden sein. Ermittle die
Fassungsnummer aus der jüngsten vorhandenen Fassung und erhöhe sie um eine Stufe.

Führend für Ordnung und Gliederung ist die Zielstruktur des Cloud-Servicekatalogs. Sie
trägt die 16 Servicefamilien mit Nummer und Kürzel, die Auflösung des Schutzprofils, die
Standardstruktur und die Dokumentationsgrundsätze.

## Regeln, die in jedem Schritt gelten

Ist-Stand und Aussagen zur Sicherheitsabdeckung werden nie aus Terraform-Code
abgeleitet. Code belegt den deklarierten und nicht den wirksamen Zustand. Die Erhebung
hat Vorrang.

Ein Sollwert steht als vollständiger Satz und beschreibt nur den Zielzustand, ohne
Parameter- und Modulnamen. Parameter und Umsetzungsorte stehen im Anhang.

Die operative Security liegt bei IT-CT. SO-SEC verantwortet Detektion und Vorfälle und
setzt in der Cloud nichts um.

Der Azure Resource Graph wird über `az rest` abgefragt. Die CLI-Erweiterung
`resource-graph` ist nicht installiert, `az graph query` steht nicht zur Verfügung.

Keine Semikolons und keine Fettschrift, weder im Dokument noch in der Meldung an den
Nutzer.

### Ein Dokument entsteht in Abschnitten

Ein vollständiger Steckbrief trägt zwischen 70 und 115 Kennungen und 90 bis 125 Kilobyte
Text. Das ist für einen einzigen Schreibvorgang zu viel. Ein solcher Vorgang läuft in die
Zeitgrenze der Werkzeugkette, und bricht er ab, ist nicht erkennbar, wie viel angekommen
ist.

Schreibe deshalb nie ein ganzes Dokument in einem Zug. Lege den ersten Teil mit dem
Schreibwerkzeug an und hänge jeden folgenden Teil an die bestehende Datei an. Fünf bis
neun Teile haben sich bewährt. Die Aufteilung je Arbeitsschritt steht in
`referenz/erstellen.md` und in `referenz/fortschreiben.md`.

Vier Regeln gelten dabei in jedem Schritt.

Plane die Kennungsvergabe vollständig, bevor der erste Teil geschrieben wird, und ändere
sie danach nicht mehr. Ein späterer Teil verweist auf Kennungen eines früheren.

Teile einen Teil weiter, sobald er mehr als etwa 25 Kilobyte trägt. Warte nicht auf den
Abbruch.

Beende jeden Teil an einer Abschnittsgrenze und nie innerhalb einer Tabelle. Bricht ein
Teil mitten in einer Tabellenzeile ab, entsteht eine zerfallene Tabelle, die der Prüfer
nicht als solche meldet.

Prüfe nach dem letzten Teil mit dem Prüfskript. Ein Zwischenlauf über eine unvollständige
Datei meldet nur die noch fehlenden Abschnitte und sagt nichts über die geschriebenen.

### Der Stand wird regelmäßig berichtet

Berichte dem Nutzer den Fertigstellungsstand aller 16 Servicefamilien nach jedem
abgeschlossenen Durchgang und bei jeder Unterbrechung der Arbeit. Grundlage ist
`scripts/stand-berichten.mjs`. Zähle den Stand nicht von Hand aus den Dokumenten zusammen.

Der Bericht besteht aus der Tabelle je Familie und drei Sätzen dazu, nämlich wie viele
Familien fertig sind, welche Familie als nächste ansteht und welche Entscheidung beim
Nutzer liegt.

## Grenzen

Triff keine Freigabe-, Risikoakzeptanz- oder Architekturentscheidung. Lege sie vor und
hole die Entscheidung ein.

Erzeuge nie Terraform-Code und ändere kein Repository.

Übernimm kein Wissen aus den anderen Skills, sondern verweise. Für den Anhang mit den
technischen Umsetzungsorten lies `dzhyp-cloud-infra`. Für Zuständigkeiten und fehlende
Plattformvorleistungen lies `dzhyp-cloud-plattform`. Wiederhole deren Inhalte nicht.

Nimm nichts in den Steckbrief auf, was er für eine Entscheidung oder eine Umsetzung
nicht braucht.

## Ablauf eines Durchgangs

1. Servicefamilie auflösen. Arbeitsschritt klären. Pfade prüfen.
2. Erhebung prüfen. Ist die jüngste Erhebung der Familie älter als sieben Tage, erhebe
   neu nach `referenz/erheben.md`. Das gilt für jeden Schritt außer Prüfen, der den
   Stichtag nur bewertet.
3. Referenzdatei des Schritts lesen und ihr folgen.
4. Kennungsvergabe vollständig planen, dann das Dokument in Abschnitten schreiben. Siehe
   Ein Dokument entsteht in Abschnitten.
5. Mit dem Prüfskript über das fertige Dokument laufen, bis es grün ist.
6. Verweise gegen ihre Ziele prüfen und das Verweisregister beidseitig nachhalten.
7. Ergebnis ablegen und die Makroliste anhängen.
8. Dem Nutzer berichten, was entstanden ist, welche offenen Punkte neu sind und welche
   Entscheidung bei ihm liegt, und dazu den Fertigstellungsstand aller 16 Familien nach
   `scripts/stand-berichten.mjs`.
