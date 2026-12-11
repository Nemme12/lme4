# Modell der Servicesteckbriefe für den Cloud\-Servicekatalog der DZ HYP

# DZ HYP – Modell der Servicesteckbriefe

*Zuschnitt, Aufbau und Schreibregeln der Steckbriefe des Cloud-Servicekatalogs*

Fassung 1.0 – Entwurf | 11.12.2026

| Merkmal | Angabe |
| --- | --- |
| Zweck | Festlegung, wie ein Servicesteckbrief zugeschnitten, aufgebaut und geschrieben wird |
| Fachliche Verantwortung | IT-CT, verantwortliche Rolle und Stellvertretung festzulegen |
| Mitwirkende | Architektur, Plattformbetrieb, SO-SEC, SO-PBO, Netzwerkbetrieb |
| Verbindlichkeit | Entwurf zur Abstimmung |
| Verhältnis zur bisherigen Festlegung | Ersetzt die Abschnitte 3 und 6 der Zielstruktur des Cloud-Servicekatalogs in der Fassung 0.5 vom 07.12.2026. Die übrigen Abschnitte dieser Zielstruktur gelten weiter, insbesondere die Dokumentlandschaft, das Schutzprofil, die Cloud Controls und die Dokumentationsgrundsätze |

## 1. Was sich ändert

Bisher trägt jede der sechzehn Servicefamilien genau einen Steckbrief. Ein Sollwert gilt damit für die Familie, und der Leser eines einzelnen Dienstes muss aus einem Katalog von über hundert Vorgaben die heraussuchen, die seinen Dienst betreffen. Das funktioniert, solange eine Familie technisch homogen ist. Bei Storage Services, Networking & Connectivity und Data & Analytics Services ist sie das nicht.

Der Zuschnitt nach Familien hat außerdem eine Unschärfe, die im Katalog selbst sichtbar ist. Azure Storage bezeichnet eine Gruppe von Diensten, der Storage Account ist eine Ressource, und ein Storage Account kann Blob, Files, Queue und Table gleichzeitig bereitstellen. Der Ressourcentyp allein legt deshalb nicht fest, welchen Umfang ein Steckbrief hat.

Künftig beschreibt ein Steckbrief einen Dienst und nicht eine Familie. Die Familiennummer bleibt als Ordnungs- und Sortiermerkmal des Katalogs erhalten, sie trägt aber keinen eigenen Sollkatalog mehr.

## 2. Zuschnittregel

Ein Steckbrief beschreibt einen eingesetzten Azure-Dienst mit seinem freigegebenen Konfigurationsumfang. Technisch wesentlich unterschiedliche Nutzungsarten erhalten getrennte Steckbriefe oder ausdrücklich abgegrenzte Profile innerhalb eines Steckbriefs.

Der Sollkatalog bleibt das tragende Element jedes Steckbriefs. An ihm entscheidet sich auch der Zuschnitt: Wo zwei Nutzungsarten über weite Strecken verschiedene Sollwerte brauchen, gehören sie in zwei Steckbriefe.

| Merkmal einer Nutzungsart | Folge für den Zuschnitt |
| --- | --- |
| Eigene Ressourcenart oder eigene API | Eigener Steckbrief |
| Eigenes Hostingmodell mit eigener Skalierung und eigener Preisbildung | Eigener Steckbrief |
| Eigene Zusage des Herstellers zu Verfügbarkeit oder Wiederherstellung | Eigener Steckbrief |
| Eigene Mechanik für Berechtigung, Netzanbindung oder Verschlüsselung | Eigener Steckbrief |
| Gleiche Ressourcenart, abweichende Sollwerte in einzelnen Punkten | Abgegrenztes Profil im selben Steckbrief |
| Gleiche Ressourcenart, abweichende Betriebsgrenzen ohne eigene Sollwerte | Hinweis im Abschnitt Leistungsgrenzen, kein eigenes Profil |

Ein Profil wird im Steckbrief benannt, bevor der erste Sollwert steht. Dazu dient die Zuordnungstabelle am Anfang des Sollkatalogs, die Profil, erfasste Ressource, verwendetes Verfahren und wesentliche Grenze je Zeile führt. Erst sie macht entscheidbar, auf welchen Gegenstand ein nachfolgender Sollwert wirkt.

Eine Vorgabe, die nur für einen Teil der Profile technisch umsetzbar ist, benennt ihren Anwendungsbereich im eigenen Sollwert und wird nicht als allgemeine Pflicht geschrieben.

### 2.1 Gemeinsam genutzte Ressourcen

Mehrere Dienste können auf derselben Ressource liegen. Für die Steckbriefe gilt dann dreierlei.

Die Einstellungen der gemeinsamen Ressource stehen in jedem Steckbrief, der sie braucht. Ein Steckbrief bleibt allein lesbar, auch wenn dieselbe Einstellung dadurch in zwei Steckbriefen erscheint.

Die Anforderungen der beteiligten Dienste an die gemeinsame Ressource müssen miteinander vereinbar sein. Verlangt ein Dienst eine Einstellung, die ein anderer auf derselben Ressource ausschließt, ist das eine Festlegung für die Betriebsform und nicht für den Steckbrief. Sie wird in den offenen Punkten geführt.

Greifen zwei Vorgaben für denselben Gegenstand, gilt die strengere. Das gilt unverändert aus den Dokumentationsgrundsätzen der Zielstruktur.

### 2.2 Nutzungsform statt Bestellbarkeit

Ob ein Dienst von einem Workload-Team bestellt werden kann, entscheidet nicht darüber, ob er einen Steckbrief bekommt. Ein Virtual Network braucht dieselben verbindlichen Konfigurationsvorgaben, auch wenn es ausschließlich von der Plattform bereitgestellt wird.

Die Nutzungsform steht deshalb im Kopf des Steckbriefs und trägt einen von drei Werten.

| Nutzungsform | Bedeutung |
| --- | --- |
| Zentraler Plattformdienst | Die Plattform stellt den Dienst bereit und betreibt ihn. Ein Workload-Team konsumiert ihn, ohne ihn zu beantragen |
| Durch das Workload-Team beantragt | Die Plattform stellt den Dienst auf Antrag bereit und betreibt ihn |
| Durch das Workload-Team selbst bereitgestellt | Das Workload-Team erzeugt den Dienst über den Bereitstellungsweg und trägt die in seinem Sollkatalog zugewiesenen Aufgaben |

## 3. Vorgeschlagener Zuschnitt

Die folgende Aufstellung ist ein Vorschlag für den Zuschnitt und keine Aussage über den Ist-Stand. Ihre Grundlage ist eine Dienstaufstellung aus der Abstimmung und nicht das datierte Azure-Inventar. Welche Dienste tatsächlich im Einsatz sind, in welchen SKUs, mit welchen APIs und in welchen Hostingmodellen, ist vor der Verbindlichkeit gegen das Inventar abzugleichen.

### 3.1 Aufteilung der Storage Services

| Steckbrief | Abgrenzung |
| --- | --- |
| Azure Blob Storage | Objektspeicherung mit den dafür geltenden Vorgaben zu Zugriff, Verschlüsselung, Protokollierung und Wiederherstellung |
| Azure Files | Dateifreigaben. SMB und NFS werden als getrennt beschriebene Profile geführt, und nur ein ausdrücklich freigegebenes Profil ist nutzbar |
| Azure Data Lake Storage Gen2 | Eigener Steckbrief, sofern genutzt. Der Hierarchical Namespace entsteht auf einem Storage Account und ist kein eigener Kontotyp, der Konfigurationsumfang unterscheidet sich jedoch wesentlich, insbesondere bei den Berechtigungen |
| Azure Queue Storage | Eigener Steckbrief, sofern genutzt |
| Azure Table Storage | Eigener Steckbrief, sofern genutzt |

### 3.2 Übrige Dienste

| Dienst | Vorgeschlagener Zuschnitt |
| --- | --- |
| Azure AI Foundry | Eigener Steckbrief. Genutzte Plattformfunktionen, Projekte, Modellbereitstellungen und Agenten werden im Geltungsbereich abgegrenzt |
| Azure AI Search | Eigener Steckbrief |
| Azure Compute Gallery | Eigener Steckbrief als zentraler Plattformdienst |
| Azure Container Apps | Eigener Steckbrief. Die Vorgaben für die Container Apps Environment und die für eine einzelne App stehen getrennt |
| Azure Container Registry | Eigener Steckbrief |
| Azure Cosmos DB | Eigener Steckbrief. Die verwendete API und die Betriebsvariante werden benannt, wesentlich unterschiedliche Varianten tragen getrennte Profile |
| Azure Database for MySQL | Eigener Steckbrief für das verwendete Deployment Model |
| Azure Database for PostgreSQL | Eigener Steckbrief für das verwendete Deployment Model |
| Azure Databricks | Eigener Steckbrief mit abgegrenzten freigegebenen Betriebsprofilen |
| Azure DNS | Getrennte Steckbriefe für Public DNS und Private DNS. Der DNS Private Resolver tritt als eigener Steckbrief hinzu, sofern eingesetzt |
| Azure AI Document Intelligence | Eigener Steckbrief |
| Azure Firewall | Eigener Steckbrief einschließlich der zugehörigen Firewall Policies |
| Azure Functions | Eigener Steckbrief. Die verwendeten Hosting Plans werden ausdrücklich festgelegt |
| Grounding with Bing Search | Eigener kurzer Steckbrief zu Nutzung, Anbindung und Datenweitergabe. Der Dienst trägt eine eigene Ressource, die mit einem Agenten verbunden wird, und seine Vorgaben sind deshalb eigenständig auffindbar |
| Azure Key Vault | Eigener Steckbrief mit getrennten Abschnitten für Secrets, Keys und Certificates |
| Azure Kubernetes Service | Eigener Steckbrief einschließlich Node Pools und verbindlicher Clusterfunktionen |
| Azure Logic Apps | Standard und Consumption werden getrennt beschrieben, sofern beide genutzt werden. Die Hosting- und Ressourcenmodelle unterscheiden sich wesentlich |
| Azure Managed Grafana | Eigener Steckbrief als zentraler Plattformdienst |
| Azure Virtual Desktop | Eigener Steckbrief einschließlich der angebotenen Host Pool Profile |
| Azure Virtual Machines | Eigener Steckbrief. Windows und Linux tragen getrennte Anforderungen |
| Azure Virtual Network | Eigener Steckbrief als zentraler Plattformdienst einschließlich Subnetzen und zulässiger Anbindungen |
| Microsoft Defender for Cloud | Eigener Steckbrief für die Konfiguration und die freigegebenen Defender-Pläne. Dienstspezifische Anforderungen stehen zusätzlich im Steckbrief des betroffenen Dienstes |
| Microsoft Sentinel | Eigener Steckbrief als zentraler Plattformdienst |

Network Security Groups und Route Tables erhalten je einen kurzen eigenen Sollkatalog, solange sie eigenständig verwaltet und geprüft werden. Eine vollständige Produktbeschreibung mit Bestellweg und Servicezusage brauchen sie nicht.

Die Web Application Firewall besteht sowohl für das Application Gateway als auch für Azure Front Door, und ihre Einstellungen liegen in zugeordneten WAF Policies. Die verbindliche WAF-Konfiguration steht im Steckbrief des jeweils veröffentlichenden Dienstes.

### 3.3 Was in dieser Aufstellung noch fehlt

Die Aufstellung deckt die sechzehn Servicefamilien nicht ab. Vor der Verbindlichkeit sind mindestens folgende Dienste zu ergänzen oder ausdrücklich als nicht im Einsatz zu kennzeichnen: Azure SQL Database, Azure File Sync, Managed Disks, Azure Service Bus, Azure Event Grid, Azure Event Hubs, Azure App Service, Azure Arc-enabled Servers, Azure Update Manager, Microsoft Fabric, Azure AI Content Safety, Azure Monitor mit Log Analytics und Application Insights, Azure Backup mit Recovery Services Vault und Backup Vault, Microsoft Entra ID mit Managed Identities, Application Gateway, ExpressRoute, Private Link und JFrog Artifactory.

## 4. Aufbau eines Steckbriefs

Der Aufbau folgt der bisherigen Struktur. Sie hat sich über elf Briefe getragen, und ihre Kapitel bleiben unverändert, damit ein Verweis aus einem anderen Dokument gültig bleibt.

| Abschnitt | Inhalt |
| --- | --- |
| Kopfdaten | Dienstname, Zweck, freigegebene Varianten und Profile, erfasste Ressourcenarten und Funktionen, Nutzungsform, Abhängigkeiten zu anderen Diensten, Service Owner und Ansprechpartner, Bereitstellung, Standort, angestrebtes Schutzprofil, Dokumentstatus, Produktstatus und Reifegrad des Angebots |
| Kurzbeschreibung | Leistungsumfang in wenigen Sätzen |
| Geltungsbereich | Worauf der Brief wirkt und worauf nicht |
| Lesehilfe und Sprachregel | Ebenen des Briefs, bankeigene Begriffe und die Konvention zur Benennung |
| Verhältnis zu den übrigen Steckbriefen | Je Thema, was dieser Brief festlegt und was ein anderer festlegt, mit Nummer und Abschnittsüberschrift |
| 1. Sollkatalog | Zielkonfiguration mit Profilzuordnung, Schutzprofil, Konfigurationsvorgaben, dienstspezifischer Ausprägung der Querschnittsvorgaben, Alarmierung, Durchsetzung und Leistungsgrenzen |
| 2. Servicelevel, Leistung und Wiederanlauf | Zusagen, Planungsgrößen, technische Wiederherstellung nach Fehlerbild und Wiederanlaufkette |
| 3. Zuständigkeiten und Beiträge | Zuständigkeitsmatrix, was über den zentralen Bereitstellungsweg entsteht und was die konsumierende Seite beiträgt |
| 4. Herstellerleistung, Vertrag und Kosten | Leistung des Herstellers, Datenverarbeitung, Datenstandort, Exit und Kostentreiber |
| 5. Offene Entscheidungen und Abgleich mit dem Bestand | Entscheidungsbedarf mit Zuständigkeit und der datierte Soll-Ist-Abgleich je Prüfpunkt |
| 6. Verfahrensbezogene Vorgaben | Organisatorische Anforderungen und Verfahrensanschlüsse |
| Anhang | Technische Umsetzungsorte in Terraform, Azure Policy oder Verfahren |

Innerhalb von Abschnitt 1 liegen der erste und der letzte Unterabschnitt fest, nämlich die Profilzuordnung mit dem Schutzprofil und als letzter die Leistungsgrenzen. Die Themen dazwischen richten sich nach dem Dienst.

Dokumentstatus, Produktstatus und Reifegrad des Angebots sind drei verschiedene Dinge. Ein Dienst kann freigegeben und gleichzeitig noch nicht angeboten sein.

Ein eigener Abschnitt Referenzen entfällt. Ein Verweis steht an der Stelle, die er stützt, und benennt den Steckbrief sowie den Abschnitt mit Nummer und Überschrift, damit er eine Verschiebung der Nummern überlebt.

Nicht zutreffende Pflichtkapitel werden gekennzeichnet und begründet.

### 4.1 Darstellung des Sollkatalogs

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| Kürzel des Dienstes und laufende Nummer | Fachliches Konfigurationsthema | Festgelegter Zielzustand als vollständiger Satz | Umsetzungsverantwortung | Schutzbeitrag zu T, I, A, V und D |

Die Spalte Zuständigkeit trägt genau einen von drei Werten, nämlich IT-CT, Workload-Team oder Microsoft. SO-SEC ist allein in den Steckbriefen der Sicherheitsüberwachung zulässig und auch dort nur für Detektionsinhalte und Vorfallsbearbeitung. Die operative Umsetzung in der Cloud liegt bei IT-CT. Handeln bei einem Sollwert zwei Stellen, wird die Zeile geteilt, damit jede Zeile ihre eigene Kennung trägt und für sich prüfbar ist.

Sollwerte und Ist-Stand werden getrennt geführt. Der Ist-Abgleich in Abschnitt 5 trägt Stichtag, Erhebungsgrundlage, Befund je Prüfpunkt und die zu veranlassende Maßnahme.

### 4.2 Kennungen

Jeder Steckbrief trägt ein eigenes Kürzel und beginnt eine eigene Nummernfolge. Die Kennung besteht aus dem Kürzel, einem Bindestrich und einer laufenden Nummer, zweistellig und ab hundert dreistellig. Die Nummerierung läuft über alle Abschnitte des Steckbriefs fort.

Eine Kennung wird nie neu vergeben und nie umnummeriert. Entfällt eine Vorgabe, bleibt ihre Nummer unbenutzt. Entsteht beim Überarbeiten eine zusätzliche Vorgabe, bekommt sie die nächste freie Nummer des Steckbriefs und steht am Ende der Tabelle, in die sie thematisch gehört, auch wenn die Nummer dort aus der Reihe fällt.

Wird eine Vorgabe aus einem Familienbrief in einen Dienststeckbrief übernommen, erhält sie die nächste freie Nummer des Dienststeckbriefs und führt ihre Herkunftskennung in der Spalte Herkunft mit. Die alte Kennung wird dadurch nicht frei und nicht an eine andere Vorgabe vergeben. Zu jedem aufgeteilten Familienbrief wird eine Umsetzungstabelle geführt, die alte und neue Kennung einander zuordnet, damit Verweise aus dem Berechtigungskonzept, den Bestandsabgleichen und den übrigen Steckbriefen auflösbar bleiben.

Keine Kennung tragen Fließtext, die Beschreibung von Serviceleveln, offene Punkte und der Anhang.

Die Spalte Prüfpunkt im Bestandsabgleich trägt die Kennung und den unveränderten Namen des Sollwerts. Wird ein Sollwert umbenannt, wird der Prüfpunkt mitgeführt. Nach jeder Änderung an der Zahl der Sollwerte sind die Zählwerke neu zu rechnen.

## 5. Querschnittsvorgaben

Die Querschnittsvorgaben bleiben erhalten und werden vom Steckbrief des Dienstes getrennt, der sie technisch erbringt. Eine allgemeine Vorgabe zur Protokollierung ist etwas anderes als der Steckbrief für Azure Monitor. Der Steckbrief für Azure Monitor beschreibt den Dienst, die Querschnittsvorgabe beschreibt die Pflicht, die für alle Dienste gilt.

| Querschnittsthema | Gegenstand der Querschnittsvorgabe |
| --- | --- |
| Protokollierung und Überwachung | Welche Protokollklassen jeder Dienst erzeugt, wohin sie fließen, wie lange sie bleiben und welche Reaktionsklassen für Signale gelten |
| Identität und Berechtigung | Rollenmodell, Vergabeebenen, privilegierter Zugriff und technische Identitäten |
| Netzanbindung | Zulässige Anbindungsarten, private Anbindung, Namensauflösung und zentrale Verkehrsfilterung |
| Sicherung und Wiederherstellung | Umfang der zentralen Sicherung, Aufbewahrung und Nachweis der Abdeckung |
| Geheimnisse und Schlüssel | Ablage, Laufzeit, Erneuerung und Schlüsselhoheit |
| Sicherheitsüberwachung | Bewertung der Konfiguration, Bedrohungserkennung, Detektionsquellen und Vorfallsbearbeitung |

Ein Dienststeckbrief enthält die für die Nutzung seines Dienstes erforderlichen Vorgaben einschließlich der einschlägigen Querschnittsanforderungen. Weiterführende Betriebsverfahren und gemeinsam gepflegte Detailfestlegungen werden gezielt referenziert. Ein Steckbrief verbietet keinem anderen Steckbrief eine Nennung, er benennt stattdessen die Form, in der etwas zu übernehmen ist.

Erklärt eine Querschnittsvorgabe eine Klasse oder eine Regel für alle Steckbriefe verbindlich, wird sie dienstneutral definiert und nicht an den Beispielen eines einzelnen Dienstes. Die Definition nennt das Merkmal, das die Einordnung trägt, und führt die Fälle der übrigen Steckbriefe als Beispiele mit.

## 6. Verfügbarkeit und Wiederherstellung

Angaben zu Ausfalldauer und Datenverlust bleiben im Steckbrief, ihre Anwendbarkeit hängt aber vom Diensttyp ab.

| Gegenstand | Sinnvolle Darstellung im Steckbrief |
| --- | --- |
| Datenhaltender Dienst | Erreichbare Wiederherstellungspunkte, Sicherungsintervalle, Wiederherstellungsdauer und die Grenzen dieser Werte |
| Zustandsloser Dienst | Wiederbereitstellung aus Code und Konfiguration einschließlich der dafür benötigten Abhängigkeiten |
| Netzwerkkomponente | Wiederaufbau der Konfiguration. Ein Datenverlust fachlicher Daten ist hier regelmäßig nicht anwendbar |
| Gesamter Workload | Der fachliche Anspruch bleibt Anforderung des Workloads. Er ergibt sich nicht aus einem einzelnen Azure-Dienst |

Verlangt ein Steckbrief vom Workload-Team einen Verfügbarkeitsanspruch, fragt er drei Dinge getrennt ab, nämlich die tolerierbare Ausfalldauer, den tolerierbaren Datenverlust und den verlangten Rückblick auf frühere Datenstände. Jede der drei Angaben trägt eine eigene Kennung. Der Rückblick ist nicht die Aufbewahrungsdauer der Sicherung, sondern die Frage, auf die die Aufbewahrungsdauer antwortet.

Ein Planungswert für den Wiederanlauf steht nur dort, wo eine Probe ihn belegt. Ohne Probe trägt die Wiederanlaufkette die Herkunft des fehlenden Werts und keinen geschätzten Wert.

## 7. Umsetzung und Kontrollnachweise

Jede Vorgabe trägt eine von vier Durchsetzungsarten.

| Durchsetzungsart | Bedeutung | Typischer Durchsetzungsort |
| --- | --- | --- |
| Bei der Bereitstellung verhindert | Ein abweichender Zustand entsteht nicht | Zentrale Policy-Zuweisung mit Deny |
| Automatisch konfiguriert | Der Sollzustand wird selbsttätig gesetzt | Baustein des Bereitstellungswegs oder Policy-Zuweisung mit DeployIfNotExists oder Modify |
| Nachträglich erkannt | Eine Abweichung wird sichtbar und einem Zuständigen zugeordnet | Azure Policy Compliance mit benanntem Zuständigen für die Behebung |
| Über einen Nachweis erfüllt | Die Einhaltung ist eine Eigenschaft der Arbeitsweise | Verfahren mit benanntem Zuständigen und erwartetem Nachweis |

Keine Vorgabe bleibt ohne eine dieser vier Arten. Zu jeder Vorgabe wird außerdem der Prüfnachweis hinterlegt, also die Abfrage oder das Dokument, aus dem der Zustand hervorgeht, und die Zuordnung zu den Cloud Controls.

Eine ablaufende Policy Exemption stellt eine bereits abweichende Ressource nicht in den Sollzustand zurück. Mit dem Ablauf wird die Ressource wieder als abweichend ausgewiesen, und ihre Rückführung ist eine eigene Maßnahme mit benanntem Zuständigen.

Wo ein Sollwert den Zielzustand beschreibt und ein zweiter den heute zugelassenen Zwischenstand, bleibt der Zielstandard der Sollwert. Die Übergangsregel wird ausdrücklich als solche bezeichnet, verweist auf den Zielstandard und benennt das Ereignis, das sie beendet. Beide gelten nicht gleichzeitig, und der Bestandsabgleich weist getrennt aus, wie viele Ressourcen den Zielstandard erfüllen und wie viele nur die Übergangsregel.

## 8. Schreibregeln

Diese Regeln sind an einzelnen Briefen entstanden und gelten für alle Steckbriefe.

### 8.1 Satzform

Jede Tabellenzelle und jeder Absatz steht als vollständiger deutscher Satz mit Verb. Kein Telegrammstil. Ein Sollwert beschreibt nur den Zielzustand und nicht zusätzlich, was nicht gemacht werden soll. Er trägt keine Begründung und keinen wertenden Zusatz, und er ist so zu schreiben, als wäre er umgesetzt. Ein Hinweis auf eine offene Entscheidung wandert vollständig in den Abschnitt der offenen Punkte.

Terraform-Parameter- und Modulnamen stehen nicht im Sollwert, sondern im Anhang. Verständlichkeit schlägt die hauseigene Kurzform. Ein Standard wird benannt und nicht beschrieben. Wo Microsoft eine Empfehlung hat, fließt sie in den Sollwert ein.

Keine Semikolons in Prosa, Sätze werden mit Punkt getrennt. Keine Fettschrift. Gewichtung entsteht über Satzbau und Wortwahl.

### 8.2 Benennung

Eine Azure-Ressource und ihre Eigenschaften tragen den englischen Produktnamen aus der Herstellerdokumentation. Der umgebende Text bleibt deutsch. Eine deutsche Übersetzung steht nur dort, wo die Dokumentation sie selbst führt. Eine erfundene deutsche Umschreibung ist schlechter als der dokumentierte Name, weil der Produktname zugleich der Anker ist, über den ein Sollwert mit einer Policy, einem Terraform-Baustein und einem Ressourcentyp verbunden wird.

Nennt ein Sollwert nicht nur eine Eigenschaft, sondern den Wert, auf dem sie stehen soll, dann steht dort der dokumentierte Wert und keine sinngleiche Umschreibung. Public Network Access steht auf Disabled und nicht auf Deny. Ein Wert, der in einem anderen Dienst tatsächlich vorkommt, liest sich richtig und ist an dieser Ressource falsch.

Begriffe der Bank werden nicht übersetzt, also Schutzprofil, Reaktionsklasse, Protokollklasse, Bereitstellungsweg und Umgebungsstufe. Trägt ein bankeigener Begriff denselben Namen wie eine Rolle oder eine Einstellung des Herstellers, wird er ausdrücklich als bankeigen gekennzeichnet und gegen den Herstellerbegriff abgegrenzt. Jeder Steckbrief trägt dafür einen Absatz Sprachregel nach der Lesehilfe. Eine Glossartabelle entfällt, ein Begriff wird dort erklärt, wo er zuerst vorkommt.

### 8.3 Keine Wirkungsbehauptung

Kein Sollwert verspricht mehr, als seine Konfiguration herstellt. Keine Absolutaussage ohne Beleg, also kein immer, nie oder nicht wiederherstellbar. Eine Einschränkung gehört in den Abgrenzungsabsatz und nicht in die Sollwertzelle.

Ein Steckbrief sagt außerdem nicht, eine Sache gehe nicht, solange der Dienst einen Weg dafür anbietet. Besteht der Weg und ist nur nicht eingerichtet, dann heißt der Befund, dass er nicht eingerichtet ist, und der Sollwert verlangt ihn.

Bleibt ein Zugang absichtlich offen, wird er als vorgesehener Zustand geschrieben und zusammen mit der Kontrolle benannt, die tatsächlich greift. Also nicht, dass ein öffentlicher Abfragepfad offen bleibt, sondern dass Abfragen gegen den authentifizierten und autorisierten Endpunkt zugelassen sind und die Grenze aus Berechtigung und Protokollierung besteht.

Bei jedem Dienst ist zu prüfen, welche Rechte eine Verwaltungsrolle auf der Datenebene oder bei der Befehlsausführung mitbringt. Eine Verwaltungsfunktion der Ressource, die eine Befehlsausführung oder eine Rechteänderung im Gastbetriebssystem ermöglicht, gilt selbst als privilegierter Zugriff.

### 8.4 Alarmierung

Die Alarmtabelle eines Steckbriefs hat fünf Spalten, nämlich Signal mit Schwellenwert, überwachte Quelle, Reaktionsklasse, Empfänger und Reaktionsweg. Die Reaktionsklassen sind die vier zentral definierten, und eine eigene Klassenbezeichnung je Steckbrief wird nicht gebildet. Die Spalte Quelle benennt, was tatsächlich gemessen wird. Ein Signal, für das kein natives Ereignis besteht, braucht eine eigene Plattformleistung als Quelle und eine Kennung im Sollkatalog.

### 8.5 Abdeckung und Nachweis

Ein Sollwert, der die Abdeckung einer Erkennung oder einer Auswertung fordert, stützt sich nie allein darauf, dass eine Tabelle Daten trägt. Er fragt fünf Aspekte getrennt ab, nämlich welche Quellen erwartet werden, welche tatsächlich liefern, wie alt das jüngste Ereignis höchstens sein darf, ob die für die Auswertung nötigen Felder vorhanden sind und welche Auswertung von welcher Quelle abhängt. Jeder Aspekt wird ein eigener prüfbarer Sollwert.

Ein eingeschalteter Dienst gilt nicht mit dem Einschalten als erfüllt, sondern erst mit dem Nachweis, dass Agent, Berechtigung und unterstützte Ressourcenart tatsächlich tragen.

### 8.6 Aussagen über den Ist-Stand

Der Ist-Stand und die Wirksamkeit einer Kontrolle werden nie aus der Existenz, dem Fehlen oder der Nichtnutzung eines Terraform-Bausteins abgeleitet. Als Quelle gilt das datierte Azure-Inventar. Terraform zeigt eine Absicht und nicht den Zustand. Im Anhang ist deshalb der Unterschied zwischen einem fehlenden Umsetzungsort und einem bestehenden, aber nicht benutzten zu halten.

Im Bestandsabgleich steht eine Erhebungsgrenze nur dort, wo der Gegenstand tatsächlich nicht erhebbar ist. Dass eine Abfrage kein Feld zurückgibt, ist eine Eigenschaft der Abfrage und kein Befund über den Dienst. Vor dem Befund nicht belegt ist zu prüfen, ob eine Unterressource, eine andere Fassung der Schnittstelle oder eine Zusage des Herstellers den Zustand belegt.

## 9. Übergang vom Bestand

Elf Familienbriefe sind geschrieben, darunter die sechs führenden Briefe der Querschnittsthemen. Sie bleiben bis zur Aufteilung in Kraft. Ein Dienststeckbrief entsteht nicht neben seinem Familienbrief, sondern löst dessen Vorgaben zu diesem Dienst ab.

Die Aufteilung läuft je Familie in vier Schritten. Erstens werden die Dienste der Familie nach der Zuschnittregel bestimmt und gegen das Inventar geprüft. Zweitens werden die Sollwerte der Familie den Diensten zugeordnet, und die Vorgaben, die alle Dienste betreffen, wandern in die Querschnittsvorgabe des Themas. Drittens entstehen die Dienststeckbriefe mit neuen Kennungen und mitgeführter Herkunft. Viertens wird der Familienbrief außer Kraft gesetzt, und seine Umsetzungstabelle bleibt als Verweisquelle erhalten.

Bis ein Dienststeckbrief vorliegt, gilt der Familienbrief unverändert. Zwei Fassungen derselben Vorgabe gelten nicht gleichzeitig.

Die Reihenfolge der Aufteilung richtet sich nach dem Nutzen und nicht nach der Familiennummer. Vorrang haben die Familien, in denen ein Brief technisch sehr verschiedene Dienste zusammenfasst.

## 10. Offene Entscheidungen

| Entscheidung | Verbleibende Festlegung | Zuständig |
| --- | --- | --- |
| Verbindlichkeit dieses Modells | Ob der Zuschnitt nach Diensten die Zielstruktur in der Fassung 0.5 in ihren Abschnitten 3 und 6 ersetzt | IT-CT |
| Dienstliste und Profile | Welche Dienste tatsächlich im Einsatz sind, in welchen SKUs, APIs und Hostingmodellen, und welche davon einen eigenen Steckbrief tragen. Grundlage ist das datierte Azure-Inventar und nicht die Aufstellung aus Abschnitt 3 | IT-CT |
| Kürzel je Steckbrief | Welches Kürzel jeder Dienststeckbrief trägt und wo die Übersicht der Kürzel geführt wird. Ohne diese Festlegung ist keine Kennung vergebbar | IT-CT |
| Umgang mit den bestehenden Kennungen | Ob die Herkunftskennung als eigene Spalte im Sollkatalog steht oder allein in der Umsetzungstabelle. Davon hängen die Verweise aus dem Berechtigungskonzept und den Bestandsabgleichen ab | IT-CT |
| Ort der Querschnittsvorgaben | Ob die sechs Querschnittsthemen je ein eigenes Dokument tragen oder im Steckbrief des erbringenden Dienstes bleiben. Abschnitt 5 unterstellt eigene Dokumente | IT-CT |
| Reihenfolge der Aufteilung | Welche Familie zuerst aufgeteilt wird und bis wann | IT-CT |
| Zahl der Steckbriefe und ihre Pflege | Aus sechzehn Familienbriefen entstehen nach dem Vorschlag über dreißig Dienststeckbriefe. Wer sie fortschreibt und in welchem Turnus, ist festzulegen | IT-CT |
| Umfang eines kurzen Steckbriefs | Welche Pflichtkapitel ein kurzer Steckbrief für eine untergeordnete Ressourcenart wie Network Security Group oder Route Table trägt | IT-CT |
| Verhältnis zum Plattformkonzept | Welche Aussagen zum Zusammenspiel von Hub, Spokes, Routing, Firewall und Namensauflösung im Plattformkonzept bleiben und welche in die Dienststeckbriefe gehören | Architektur |

## Nach dem Einfügen in Confluence zu setzende Makros

| Makro | Ort |
| --- | --- |
| Inhaltsverzeichnis | Unmittelbar unter der Fassungszeile, vor den Kopfdaten |
