# Änderungsauftrag für den Claude-Skill `servicebrief`

*Zielstand V9.0 | Entwurf zur Integration | 14.12.2026*

## 1. Auftrag und Geltung

Aktualisiere den vorhandenen Skill in seiner tatsächlichen GitHub-Repository-Struktur. Verwende [Cloud-Servicekatalog](../docs/Cloud_Servicekatalog.md) und [Methodik der Service Steckbriefe](../docs/Methodik_Service_Steckbriefe.md) als fachliche Zielvorgaben. Der [UAMI-Abstimmungsentwurf](../examples/UAMI_Service_Steckbrief_Abstimmungsentwurf.md) und das [technisch ausgearbeitete UAMI-Muster](../examples/UAMI_Service_Steckbrief_Technisches_Muster.md) illustrieren zwei Bearbeitungsstände. Beide sind Beispiele, keine produktiven oder freigegebenen Standards. Übernimm sie nicht als zwei führende Dokumente in `latest/`.

Dieser Auftrag führt die bisherigen V4–V7-Updates und die V8.2-Entscheidungen weiter. Die aktuelle Repository-Fassung ist vor Änderungen zu ermitteln. Die hier vorliegenden V6-Update-Dateien und V7-Korrekturanweisung sind keine bestätigte aktuelle produktive Skill-Version. In Konflikten gilt die neue Zielmethodik für die Dokumentationsstruktur. Bereits verbindliche Bankvorgaben, Kennungen, Nachweise und Freigaben nicht ungeprüft überschreiben. Änderungen als gezielten Diff vorbereiten. Keine vollständige Neuentwicklung oder pauschale Migration aller Dokumente.

## 2. Erkannte Abweichungen und verbindlicher Zielstand

| Bisheriger bzw. möglicher Altstand | Zielstand V9.0 |
| --- | --- |
| V6: keine Servicefamilien | Servicefamilien als rein thematische Navigation ohne eigene Sollkataloge, Freigaben oder Templates. |
| V6: fünf Querschnittskapitel | Vier Kapitel Q01, Q02, Q03, Q05. Q03 enthält Human IAM und Workload IAM. Q04 historisch reservieren, bestehende Anker kontrolliert überführen. |
| V6: technische Dienste sämtlich direkt im Katalog | 19 zugehörige Services im Plattformkonzept unter ihren Querschnittskapiteln, 25 übrige in elf Familien. Jeder Service genau einmal. |
| Drei technische Zuschnittkriterien | Vier Kriterien: eigenständige technische Leistung, Konfiguration, Existenz und Lebenszyklus. Gemeinsame Trägerressourcen und unterschiedliche Betriebsmodelle nach Katalogzuschnitt behandeln. |
| V6/V7: ältere Gliederung, Abschnitt 1 als Sollkatalog, Abschnitt 5 als offene Punkte, ggf. fester Kopfdatensatz | Neue einheitliche Gliederung aus Methodik Abschnitt 4, Sollkatalog in Abschnitt 2, offene Punkte immer Abschnitt 10 und zuletzt. Kopfdaten gemäß Zielmethodik statt hart codierter älterer Zeilenzahl. |
| V7: Sollwerttabelle mit fünf Spalten | Acht Spalten: Kennung, Einstellung, Sollwert, Zuständigkeit, Durchsetzung (Soll), Prüfnachweis (Soll), Schutzzielbeitrag, Cloud Controls. |
| Vollständiger technischer Steckbrief als Einstieg | Schlanker Abstimmungsentwurf vor Vertiefung. Gleiche zehn Abschnittsüberschriften, keine separate Kurzsteckbrief-Kategorie. Reifegradabhängige Prüfung. |
| Ist-Erhebung vor jedem Schreibvorgang oder Ist-Abgleich im normativen Brief | Entwurf aus vorhandenen Quellen möglich. Für technische Ausarbeitung erforderliche gezielte Erhebung und Wirksamkeitsprüfung getrennt führen. Bestehende Aktualitätsregeln fachlich prüfen, keine Neuerhebung allein aufgrund redaktioneller Änderung. |
| Schutzprofil oder Schutzklassen im Kopf | Schutzbedarf beim konsumierenden IT-Service. Qualitative Schutzzielbeiträge T, I, A, V, D je technische Sollvorgabe, keine numerische Klasse ohne bestätigte Bankmethodik. |
| Durchgängige technische Detailvorgaben im Plattformkonzept oder Duplikate in mehreren Steckbriefen | Zentrale Architektur und Querschnittsanforderung einmal im Plattformkonzept, konkreter Sollwert beim zuständigen Service. Verweise bündeln und auf tatsächliche Anker prüfen. |
| Statusbericht mit fester Dokumentzahl, Bestandsstatus oder Freigabe als Synonym für fertig | Dynamische Inventarzählung, Reifegrad und Freigabestatus getrennt berichten. 44 und vier sind die erwarteten Werte für das gegenwärtige Zielinventar, keine dauerhaften Konstanten. |

## 3. Bearbeitungsmodi und Erstellungsreihenfolge

Erweitere die vorhandenen Modi Erheben, Erstellen, Fortschreiben, Prüfen und Harmonisieren um die ausdrückliche Auswahl des Bearbeitungsstands. Ein neues Dokument beginnt ohne abweichenden Auftrag mit dem Abstimmungsentwurf. Ein vorhandener technisch ausgearbeiteter Steckbrief darf bei einer gewünschten Kurzansicht nicht überschrieben oder gekürzt werden. Gib in diesem Fall eine nicht führende Abstimmungsansicht aus.

- **Abstimmen:** Vorhandene Altanforderungen, Plattformkonzept, bekannte Bankanforderungen und bestehende Controls berücksichtigen. Ziel: möglichst ein bis zwei Seiten. Leistung, Grenzen, Verantwortung, Architekturentscheidungen, grundlegende Verfügbarkeit, Workload-Beiträge und offene Entscheidungen. Fehlende Detailabschnitte als noch auszuarbeiten kennzeichnen. Keine erzwungene volle Sollwerttabelle, neue Kennung für eine bloße Entscheidungsfrage, vollständige Kontrollmatrix oder Live-Erhebung.
- **Technisch ausarbeiten:** Entscheidungen übernehmen und mit Originalquellen, Herstellerdokumentation, erforderlicher Bestands- und Codeprüfung sowie fachlichen Anforderern validieren. Alle zehn Abschnitte vollständig ausarbeiten. Bestehende IDs bewahren. Keine unbestätigten Sollwerte als freigegeben kennzeichnen.
- **Prüfen / Freigabevorbereitung:** Reifegradgerechte Form- und Fachprüfung. Freigaberelevante Fragen sichtbar halten. Wirksamkeitsnachweise getrennt vom Soll prüfen. CCoE entscheidet nach gültigem Verfahren. Stakeholder-Abstimmung ist keine Servicefreigabe.

Querschnittskapitel zunächst als Rahmen mit bestehenden verbindlichen Regeln anlegen. Die 19 zugeordneten Services zuerst in die Abstimmung und danach technische Ausarbeitung bringen. Beim Schreiben gemeinsame Kandidaten in der vorhandenen internen Quellen-/Kontrollzuordnung vormerken. Konsolidiere je Thema das Plattformkapitel, bestätige den führenden Regelungsort und harmonisiere die zugehörigen Services. Die anderen 25 Services können parallel als Abstimmungsentwurf vorbereitet werden und werden anschließend mit den bestätigten Querschnittsregeln finalisiert. Kein stillschweigender Entfall bisher geltender Anforderungen während der Übergangsphase.

## 4. Technische Zielregeln

Die Methodik ist führend. Folgende Punkte sind insbesondere in allen Schreib- und Prüfschritten durchgängig umzusetzen:

- Technischer Sollwert und tatsächliche Wirksamkeit trennen. Terraform setzt deklarierte Konfiguration, Deny verhindert im erfassten Scope, Modify/DINE konfigurieren bzw. remediieren, Audit und Tests erkennen Abweichungen. Keine Gleichsetzung mit einer aktiven oder wirksamen Zuweisung.
- Technische und organisatorische Cloud Controls unterscheiden. Technische Sollwerte mit bestehenden Control-IDs n:m verknüpfen. Abschnitt 6 daraus ableiten. Organisatorische Anteile im führenden ITSM-/Fachprozess regeln, fehlende Anschlüsse in Abschnitt 10 vormerken. DOXIS-Fundstelle leer lassen, wenn nicht bestätigt. Kein künstliches Control und keine neue normative ID zur Vervollständigung einer Tabelle.
- RTO, RPO, Wiederherstellungshorizont, Redundanz und Fehlerbilder trennen. Keine unbelegten SLA-, RTO- oder RPO-Zusagen. Bei nicht datenhaltenden Services Konfiguration, Beziehungen und Wiederbereitstellung statt fachlicher Daten-RPO behandeln. E2E-Eignung anhand der Workload-Anforderungen prüfen.
- Onboarding-Eingaben und konkrete technische Parameter/Tests eindeutig erfassen. Vorhandene Stammdaten referenzieren, nicht erneut abfragen. Keine neuen normativen IDs für beschreibende Onboarding-Zeilen. Konsolidierte Workload-Checkliste später aus einschlägigen Anforderungen ableiten.
- Alte Familiensteckbriefe sind eine Pflichtquelle der technischen Ausarbeitung. Jede einschlägige alte Anforderung in der vorhandenen internen Arbeitszuordnung nachhalten: übernehmen, konkretisieren, zentralisieren, anderem Service zuordnen, prozessual zuordnen, offenhalten oder begründet entfallen lassen. Alte Kennungen referenzierbar halten. Keine stillschweigende Entschärfung.
- Normative Anforderungen referenzierbar und atomar schreiben. IDs nicht umnummerieren oder wiederverwenden. Historische IDs und Aliasse erhalten. Kein Pflicht-ID-Schema für beschreibende Inhalte. Schutzzielbeiträge sind qualitativ, keine Schutzklassen.
- Bereits wirksam zentral erfüllte Controls nur bei belegter Anwendbarkeit, Verantwortlichkeit, aktueller Evidenz und Wirkung vererben. Unvollständige Abdeckung kennzeichnen. Individuelle Ausnahmen nach dem zentralen Verfahren und im Workload-Datensatz, nicht durch Änderung des Service-Standards.

## 5. Dateien im bestehenden Skill gezielt anpassen

Ermittle die tatsächlichen Pfade vor Änderung. Die folgenden Pfade stammen aus den früheren Skill-Updates und sind gegen das Repository zu prüfen. Sind Dateien nicht vorhanden oder wurden sie umbenannt, nutze den bestehenden äquivalenten Regelungsort. Keine zweite parallele Skill-Struktur anlegen.

| Datei / Bestandteil | Erwartete Änderung |
| --- | --- |
| `SKILL.md` | Auflösung aus Katalog und Inventar, vier Zuschnittkriterien, zwei Dokumentationstypen, Servicefamilien als Navigation, Reifegrade, kurze Abstimmung vor vollständiger technischer Ausarbeitung. |
| `referenz/modell.md` | Kataloghierarchie, 19/25-Zuordnung, Komponentenabgrenzung, IAM und IDs konsistent halten. |
| `referenz/gliederung.md` | Vollständige zehn Abschnitte aus der neuen Methodik, reifegradabhängige Pflichtinhalte, acht Sollkatalogspalten, Abschnitt 10 immer zuletzt. Alte Abschnittsnummern und Beispiele in allen Referenzen aktualisieren. |
| `referenz/querschnittskapitel.md` | Einheitliches Kapitelgerüst, vier Kapitel, IAM-Unterabschnitte, bestehende Plattformkapitel konsolidieren. Keine duplizierten Architektur- oder Prozessregeln. |
| `referenz/erstellen.md`, `referenz/fortschreiben.md` | Abstimmungs- und Vertiefungsschritt, kontrollierte Übernahme alter Anforderungen, Erhalt von Kennungen und Reifegraden. |
| `referenz/erheben.md`, `referenz/quellenpruefung.md` | Erhebungsbedarf vom Bearbeitungsstand und Änderungstyp abhängig machen. Autorisierte Quellen verwenden. Quellenlücken, deklarierte Konfiguration, tatsächlichen Bestand und Nachweis getrennt behandeln. |
| `referenz/pruefen.md`, `referenz/harmonisieren.md`, `referenz/verweise.md` | Reifegradabhängige Prüfung, Quellen- und Control-Abdeckung, stabile Anker, Vererbungs- und Impact-Analyse, semantische Prüfung auf Konflikte, Doppelungen und Lücken. |
| `referenz/confluence.md` | Standard-Markdown-Tabellen mit einer physischen Zeile pro Datensatz, keine eingebetteten Absätze, HTML-Zeilenumbrüche, verschachtelten Tabellen oder zerlegten Zellen. |
| Führendes `Steckbriefinventar.json` und vorhandene Entwurfsinventare | Daten gegen die zwei Katalogtabellen abgleichen. Service-ID, Katalognummer und Anforderungs-ID getrennt halten. Alte maschinenlesbare IDs wie `VNET` nicht durch die Anzeigenummer `01` ersetzen. Bestehende Schema-Verträge und Aliasse prüfen. Inventar aus dem führenden Katalog ableiten oder automatisiert dagegen validieren, keine manuell divergierenden Listen. |
| `scripts/steckbrief-pruefen.mjs` | Reifegrad unterscheiden. Gültige Tabellenstruktur, Abschnittsreihenfolge, IDs, Quellen-/Control-Zuordnung, Schutzzielnotation, technische Felder und Abschnitt 10 prüfen. Fehlende Detailfelder im frühen Entwurf als ausstehend und nicht als Formatfehler behandeln. |
| `scripts/verweise-sammeln.mjs` | Beide Tabellenbereiche und Q03/Q04-Aliasse erkennen, Verweisregister automatisiert erzeugen, echte Zielanker prüfen. |
| `scripts/stand-berichten.mjs` | Kapitel und Services getrennt zählen, Familien nicht mitzählen, Bearbeitungsstand und Freigabe separat ausweisen. |

Suche im gesamten Skill zusätzlich nach überholten Regeln (`keine Servicefamilien`, `fünf Querschnittskapitel`, `Dienststeckbrief`, `Abschnitt 5` als offene Punkte, `Angestrebtes Schutzprofil`, `Trägt`, alten festen Spalten- und Kopfzeilenzahlen). Nicht blind ersetzen: historische Bezüge, fachliche Schutzbedarfsklassen und tatsächlich bestehende Anker dürfen weiterhin erforderlich sein. Die Terminologie in neuen führenden Dokumenten lautet „Service Steckbrief“.

## 6. Abnahmetests im Repository

| Test | Erwartung |
| --- | --- |
| Katalog | Zwei Tabellen mit exakt den fünf vereinbarten Spalten. Je 23 und 25 Datenzeilen, davon vier Q-Zeilen und 44 Services. 19 + 25 disjunkte Service-IDs, elf weitere Familien. Q04 nicht neu vergeben. |
| Historische IDs | Bestehende Maschinen-IDs, Katalognummern und normative IDs bleiben stabil. Änderungen an Aliassen und Ankern sind begründet. |
| Abstimmungsentwurf | Das kurze UAMI-Beispiel wird mit Status Abstimmungsentwurf akzeptiert. Fehlende Detailausarbeitung wird ausgewiesen, Freigabe nicht behauptet. |
| Technisches Muster | Das ausführliche UAMI-Beispiel enthält alle zehn Abschnitte. Fehlende technische Werte, zusammengesetzte Sollwerte und unbelegte Quellen werden fachlich beanstandet, nicht automatisch als freigegeben bewertet. |
| Kontrollmapping | Rückwärts-/Vorwärtsbezüge zwischen Abschnitt 2 und 6 stimmen überein. Kein Control wird durch bloßen Verweis als wirksam erfüllt gewertet. |
| Negative Tests | Doppelte ID, fehlender Abschnitt 10, ungültige Spalten, numerische Schutzzielklasse, unauflösbarer Verweis und falsche Freigabebehauptung werden erkannt. Fehlende Details des Abstimmungsentwurfs nicht als Fehler der technischen Vollständigkeit des Entwurfs behandeln. |
| Migration | Alte Anforderungen und Kennungen bleiben nachvollziehbar. Kein Verlust von Anforderungen, keine Änderung der bisherigen Freigaben durch redaktionellen Umbau. |
| Wiederholbarkeit | Zweiter Lauf erzeugt keine Duplikate. Prüfmodus schreibt keine Dateien. |

Führe die tatsächlich vorhandenen Prüfskripte mit ihrer tatsächlichen CLI und geeigneten Testdaten aus. Wo Tests nicht möglich sind, Blocker und betroffene Teile benennen. Formprüfung und fachliche Beurteilung bleiben getrennt. Repository-interne Pfade und Versionsstand an die reale Struktur anpassen. Ergebnis: Änderungsliste, Diff, tatsächlich ausgeführte Tests, offene Entscheidungen und verbleibende Migrationsaufgaben. Nicht selbstständig produktive Freigaben erteilen, keine automatischen Git-Pushes.
