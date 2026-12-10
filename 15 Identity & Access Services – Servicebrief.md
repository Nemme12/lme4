# 15 Identity & Access Services – Servicebrief

*DZ HYP | Servicebeschreibung und technischer Sollkatalog*

Fassung 3.0 – Entwurf | 09.12.2026

| Merkmal | Beschreibung |
| --- | --- |
| Servicefamilie | 15 Identity & Access Services |
| Leistungsprofile | P1 Verzeichnis und Authentifizierung mit Microsoft Entra ID. P2 Autorisierung mit Azure RBAC einschließlich der befristeten Aktivierung privilegierter Rollen. P3 Technische Identitäten, also verwaltete Identitäten, die Föderation der Bereitstellungsidentitäten und Anwendungsregistrierungen. Berechtigungspakete und Lebenszyklusabläufe der Entra-Governance sind nicht freigegeben |
| Service Owner und Ansprechpartner | IT-CT |
| Bereitstellung | Zentral über den Bereitstellungsweg der Plattform, ausgelöst im Workload-Onboarding. Die für die Rechtevergabe benötigten Gruppen werden über das zentrale Berechtigungsmanagement bestellbar gemacht |
| Standort | Der Mandantendienst ist nicht an eine Region gebunden und hält die Verzeichnisdaten im europäischen Datenstandort. Verwaltete Identitäten sind regionale Ressourcen und liegen in der Region des für den Workload zulässigen Datenstandorts |
| Angestrebtes Schutzprofil | T2 · I3 · A3 · V3 · D1 |
| Dokumentstatus | Entwurf |
| Produktstatus | Freigegeben für P1, P2 und P3. Berechtigungspakete und Lebenszyklusabläufe der Entra-Governance nicht freigegeben |
| Reifegrad des Angebots | Angeboten. Die Abdeckung des Aktivierungsverfahrens, die Vergabe ausschließlich über Gruppen und die Umstellung der Anmeldemittel sind noch nicht erreicht, siehe Abschnitt 5 |

Kurzbeschreibung für den Servicekatalog: Identity & Access Services stellt die Identitäts- und Autorisierungsgrundlage der Azure-Plattform als zentralen Service bereit. Menschliche Zugriffe erfolgen über dedizierte Administrationskonten, ausschließlich über Gruppenmitgliedschaften und für verändernde Tätigkeiten nur über eine befristete, begründete und je nach Rolle genehmigte Aktivierung. Änderungen an produktiven Ressourcen entstehen über den Bereitstellungsweg und nicht über einen interaktiven Zugriff. Technische Zugriffe erfolgen über passwortlose verwaltete Identitäten, für die Bereitstellung getrennt in eine lesende und eine schreibende Identität je Workload und Umgebungsstufe. Für alle übrigen Steckbriefe ist diese Familie die führende Quelle für Autorisierung, Rollenvergabe und technische Identitäten.

Geltungsbereich: Der Brief gilt für die Autorisierung auf der Infrastrukturebene der Azure-Plattform, also für Entra-Identitäten, Gruppen, Azure-Rollen, deren Vergabeebenen und die technischen Identitäten der Plattform- und der Workload-Ebene. Er gilt nicht für die Vergabe von Berechtigungen innerhalb einer Anwendung, nicht für Detektionsinhalte und Vorfallsbearbeitung, nicht für die Ablage und Aufbewahrung der Identitätsprotokolle, nicht für die Haltung von Anwendungsgeheimnissen und nicht für den privilegierten Administrationspfad auf Betriebssystemebene. Benutzerkonten, Austritts- und Wechselvorgänge, Rezertifizierung und die Nachweisführung über vergebene Rechte verantwortet das zentrale Berechtigungsmanagement im OIM. Die Familie stellt Identität und Autorisierung auf der Infrastrukturebene bereit. Sie ersetzt keine Berechtigungsprüfung innerhalb einer Anwendung und keine Prüfung, ob eine erlaubte Handlung fachlich richtig ist. Ein vollständig beschriebenes Rollenmodell ist kein Nachweis über die tatsächliche Rechtelage, dieser Nachweis entsteht allein aus einer Messung des Bestands.

Lesehilfe. Die Spalte Zuständigkeit benennt die Stelle, die die Einstellung setzt oder den Dienstbestandteil bereitstellt. Die Spalte Trägt beschreibt einen Beitrag zu T Vertraulichkeit, I Integrität, A Authentizität, V Verfügbarkeit und D Datenschutz. Ein Eintrag D1 bedeutet keine automatische Freigabe personenbezogener Daten. Die Spalte Kennung trägt die stabile Nummer einer Vorgabe, auf die andere Dokumente verweisen. Eine Kennung wird nie neu vergeben. Der Hinweis festzulegen kennzeichnet eine inhaltlich offene Vorgabe, deren Entscheidung in Abschnitt 5 steht. Ein Sollwert ohne diesen Hinweis gilt als entschieden. Die Verfügbarkeit einer Azure Policy ist nicht mit ihrer wirksamen Durchsetzung gleichzusetzen. Ein Sollwert beschreibt den Zielzustand und nicht den heutigen Bestand, der Abgleich dazu steht in Abschnitt 5.

## Verhältnis zu den übrigen Steckbriefen

| Thema | Festgelegt in diesem Brief | Festgelegt im anderen Steckbrief |
| --- | --- | --- |
| Rollen eines einzelnen Dienstes | Fachrollen, Vergabeebenen, Gruppenmodell, Vergabeweg und Rezertifizierung | Welche Rollen der Dienst für Verwaltung und Datenzugriff anbietet und welche davon tragend sind, im Steckbrief des jeweiligen Dienstes |
| Technische Identität eines Dienstes | Identitätsart, Erstellung, Benennung, Rechtegrundsatz und Lebenszyklus | Ob der Dienst eine eigene Identität benötigt und auf welche Zielressourcen sie zugreift, im Steckbrief des jeweiligen Dienstes |
| Protokollierung und Aufbewahrung | Welche Quellen der Identitätsebene aufgenommen werden und welche Signale alarmiert werden | Aufnahmepfad, Aufbewahrung, Tabellenpläne und Alarmierungsmechanik in Familie 13 Monitoring & Observability, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Detektion und Vorfälle | Dass die Identitätsquellen für die Detektion bereitgestellt werden | Detektionsinhalte, Auswahl der Detektionsquellen und Vorfallsbearbeitung in Familie 16 Security Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Geheimnisse und Zertifikate von Anmeldemitteln | Welche Anmeldemittel zulässig sind und in welcher Rangfolge | Haltung, Rotation und Lebenszyklus der Geheimnisse und Zertifikate in Familie 04 Secrets, Key & Certificate Management, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Private Anbindung und Netzzugang | Dass eine Rollenzuweisung die Zugriffsberechtigung trägt und nicht der Netzweg | Dass ein privater Endpunkt eine Ressource an ein Netz bindet und nicht beschränkt, wer auf sie zugreifen darf, in Familie 05 Networking & Connectivity, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Sicherung und Wiederherstellung | Dass die Identitätsebene keine Datensicherung im Sinne eines Tresors führt | Sicherungs- und Wiederherstellungsverfahren in Familie 14 Backup & Recovery Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Rechtevergabe innerhalb eines Clusters | Die Azure-seitige Rolle, die den Zugang zum Cluster gewährt | Die Rollenzuordnung innerhalb des Clusters in Familie 07 Kubernetes Services, Abschnitt 1 Sollkatalog – Zielkonfiguration |
| Privilegierter Administrationspfad auf Betriebssystemebene | Die Azure-Rolle, die den Verwaltungszugriff auf die Ressource gewährt | Sprungsysteme, Tresorlösung und Sitzungsaufzeichnung in Familie 10 Hybrid Server Management, Abschnitt 1 Sollkatalog – Zielkonfiguration |

## 1. Sollkatalog – Zielkonfiguration

### 1.1 Schutzprofil und Geltungsbereich

| Zielklasse | Bedeutung für den Service | Wesentliche Beiträge des Sollkatalogs |
| --- | --- | --- |
| T2 – Vertraulichkeit hoch | Verzeichnisinhalte, Gruppenmitgliedschaften und Rollenzuweisungen sind interne Informationen, aus denen die Rechtelage der gesamten Plattform ablesbar ist | IAM-03 und IAM-04 für die getrennten Administrationskonten, IAM-24 für die Trennung von Verwaltung und Daten, IAM-27 für die Begrenzung der Rechtevergaberechte |
| I3 – Integrität sehr hoch | Eine unbemerkte Änderung an einer Rollenzuweisung, einer Gruppenmitgliedschaft oder einer Vertrauensstellung hebt die Wirkung aller übrigen Kontrollen auf | IAM-18 für die dokumentierte Verknüpfung, IAM-36 und IAM-37 für den Bereitstellungsweg, IAM-80 für die Alarmierung der Änderungen |
| A3 – Authentizität sehr hoch | Jede Kontrolle jeder anderen Familie stützt sich auf die Identität des Aufrufers. Die Nachvollziehbarkeit eines Zugriffs entsteht aus der Kette von Gruppenmitgliedschaft, Rollenaktivierung und Protokolleintrag und ist nur so belastbar, wie diese Kette geschlossen ist | IAM-07 bis IAM-09 für die Authentifizierung, IAM-29 bis IAM-31 für die Aktivierung, IAM-34 für das Protokoll des Verfahrens |
| V3 – Verfügbarkeit sehr hoch | Ohne Authentifizierung und Autorisierung ist kein Dienst der Plattform nutzbar, und zwar auch dann nicht, wenn der Dienst selbst verfügbar ist. Für die Verwaltungsvorgänge der Rechtevergabe verschiebt eine Störung nur den Zeitpunkt | IAM-06 für die Notfallzugänge, IAM-42 für die benannten Ausnahmen, IAM-75 für die Überwachung des Ablaufs |
| D1 – Datenschutzklasse | Verzeichnisdaten, Anmeldeprotokolle und Rollenaktivierungen enthalten durchgängig personenbezogene Inhalte. Eine Speicherung sensibler Fachdaten in Identitätsattributen oder Gruppennamen ist nicht zulässig | IAM-19 für das Namensschema, IAM-79 für die nachweispflichtigen Inhalte, Abschnitt 6 für den Umgang mit personenbezogenen Daten |

Schutzbedarfsvererbung: Eine Rollenzuweisung wirkt auf die gewählte Vergabeebene und auf alles, was darunter liegt. Der Schutzbedarf einer Vergabeebene folgt deshalb der höchsten Klassifizierung der Ressourcen unterhalb dieser Ebene. Eine Zuweisung auf der Ebene einer Verwaltungsgruppe trägt den höchsten Schutzbedarf aller darunter liegenden Abonnements, und eine Zuweisung auf der Wurzel der Ressourcenhierarchie den höchsten Schutzbedarf der gesamten Plattform.

### 1.2 Mandant, Verzeichnisgrundlage und Administrationskonten

Begriffsklärung: Eine Gruppe trägt die Berechtigung und wird über das OIM bestellbar gemacht. Eine Fachrolle beschreibt den Aufgabenumfang und ist der Name, unter dem die Gruppe im OIM geführt wird. Eine Azure-Rolle ist die technische Rollendefinition, die der Gruppe in Azure zugeordnet wird. Eine Rollenaktivierung ist die befristete Inanspruchnahme einer Rolle, zu der eine Gruppenmitgliedschaft berechtigt. Ohne Aktivierung besteht die Mitgliedschaft, aber keine Wirkung in Azure. Verzeichnisrollen sind die Rollen des Mandanten selbst und sind von den Azure-Rollen auf der Ressourcenhierarchie getrennt.

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| IAM-01 | Mandant | Die Azure-Plattform wird in genau einem Entra-Mandanten geführt. Ein zweiter Mandant besteht nicht und steht auch nicht als Rückfallebene zur Verfügung. Die verifizierten Domänen des Mandanten sind festgehalten. | IT-CT | I3 · A3 |
| IAM-02 | Verzeichnisanbindung | Benutzerkonten entstehen im führenden Verzeichnis der Bank und werden nach Entra ID übertragen. Im Mandanten selbst entsteht kein Benutzerkonto für eine Person. | IT-CT | I3 · A3 |
| IAM-03 | Administrationskonten | Der interaktive administrative Zugriff auf die Azure-Plattform erfolgt über eigens dafür erstellte, dedizierte Administrationskonten. | IT-CT | T2 · A3 |
| IAM-04 | Trennung der Nutzung | Ein Administrationskonto dient allein der Administration der Plattform. Büroanwendungen, Postfach und Internetzugriff laufen über das persönliche Arbeitskonto. | IT-CT | T2 · A3 |
| IAM-05 | Verzeichnisrollen | Die Rollen des Mandanten selbst werden getrennt von den Azure-Rollen auf der Ressourcenhierarchie vergeben und ebenfalls nur befristet aktiviert. Dauerhaft besetzt bleiben allein die Notfallzugänge und die Rollen, die ein Dienstprinzipal für einen festgehaltenen Zweck benötigt. | IT-CT | T2 · I3 · A3 |
| IAM-06 | Notfallzugänge | Zwei ausschließlich in der Cloud geführte Notfallkonten tragen die höchste Verzeichnisrolle dauerhaft und sind keiner Person zugeordnet. Auslöser, Verwahrung, Nutzung, Nachbereitung und Erprobung sind in einer eigenen Arbeitsanweisung geregelt. | IT-CT | V3 · A3 |

### 1.3 Authentifizierung und Zugriffsbedingungen

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| IAM-07 | Mehrfaktorauthentifizierung | Jeder menschliche Zugriff auf die Azure-Plattform erfordert eine Mehrfaktorauthentifizierung, unabhängig von Fachrolle, Umgebungsstufe und Vergabeebene. | IT-CT | A3 · T2 |
| IAM-08 | Zugelassene Verfahren | Zugelassen sind ausschließlich phishing-resistente und anwendungsbasierte Verfahren. Verfahren über Kurznachricht und Telefonanruf sind als Faktor nicht zugelassen. | IT-CT | A3 |
| IAM-09 | Authentifizierungsstärke | Administrationskonten und Inhaber privilegierter Fachrollen authentifizieren sich mit einem phishing-resistenten Verfahren. | IT-CT | A3 |
| IAM-10 | Zugriffsbedingungen | Die Zugriffsbedingungen des Mandanten werden zentral und deklarativ gepflegt. Verbindlich sind die Sperrung veralteter Authentifizierungsverfahren, die Beschränkung des Zugriffs von Administrationskonten auf das Unternehmensnetz, die Prüfung der Gerätekonformität oder der Verzeichniseinbindung und die erhöhte Authentifizierungsstärke für privilegierte Konten. | IT-CT | T2 · A3 |
| IAM-11 | Ausschluss der Schlüsselwege | Zugriffsschlüssel und gemeinsam genutzte Anmeldedaten sind als Zugangsweg zu den Diensten der Plattform abgeschaltet. | IT-CT | T2 · A3 |
| IAM-12 | Anmeldung der Anwendung | Eine Anwendung authentifiziert sich über eine Entra-Identität mit kurzlebigen Token und nicht über einen Zugriffsschlüssel. | Workload-Team | T2 · A3 |
| IAM-13 | Protokollierung durch den Dienst | Der Dienst protokolliert Anmeldungen, Änderungen am Verzeichnis und Verwaltungsoperationen auf Ressourcen. | Microsoft | A3 · I3 |

### 1.4 Gruppen, Namensschema und Berechtigungsvergabe

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| IAM-14 | Vergabe über Gruppen | Personen erhalten Azure-Rollen ausschließlich über Gruppenmitgliedschaften. Eine Zuweisung unmittelbar an ein Benutzerkonto entsteht nicht. | IT-CT | A3 · T2 |
| IAM-15 | Eine Gruppe je Vergabeebene und Fachrolle | Für jede Fachrolle einer Vergabeebene besteht eine eigene Gruppe. Die Vergabeebene bestimmt dabei allein, auf welcher Ebene der Ressourcenhierarchie die Rolle zugewiesen wird. | IT-CT | T2 · I3 |
| IAM-16 | Gruppenbereitstellung | Die für die Azure-Rechtevergabe benötigten Gruppen werden vom Berechtigungsmanagement im OIM eingerichtet, dort bestellbar gemacht und über die vorgesehene Schnittstelle nach Entra ID übertragen. Der Zielweg ist festzulegen. | IT-CT | I3 · A3 |
| IAM-17 | Rollenbeschreibung | Jede Gruppe trägt im OIM eine Rollenbeschreibung, die den Aufgabenumfang und die damit verknüpften Azure-Rollen benennt. Die Beschreibung liefert IT-CT an das Berechtigungsmanagement. | IT-CT | A3 |
| IAM-18 | Verknüpfung mit Azure-Rollen | Den bereitgestellten Gruppen werden die vorgesehenen Azure-Rollen auf der jeweiligen Vergabeebene zugeordnet. Die Zuordnung je Fachrolle und Vergabeebene ist festgehalten und ist die verbindliche Grundlage der Bereitstellung. Sie ist festzulegen. | IT-CT | I3 · A3 |
| IAM-19 | Namensschema | Ein Gruppenname trägt die Segmente Einordnung, Kontext, Umgebungsstufe und Fachrolle in einer einheitlichen Form, aus der die verbundenen Rechte ablesbar sind. Das Zielschema ist festzulegen. | IT-CT | I3 |
| IAM-20 | Genehmigergruppen | Je Bereich und Fachrolle besteht eine eigene Gruppe für den Genehmigerkreis, die von der Gruppe mit der Berechtigung verschieden ist. Die Einrichtung erfolgt über das Berechtigungsmanagement. | IT-CT | A3 |
| IAM-21 | Nachweisführung | Das OIM bleibt das führende System für die Dokumentation der vergebenen Rechte und für deren Lebenszyklus. Die Führung liegt beim Berechtigungsmanagement. | IT-CT | A3 |
| IAM-22 | Rezertifizierung | Die Gruppenmitgliedschaften werden vom Berechtigungsmanagement im OIM in festem Turnus rezertifiziert. Die Prüfung der Rollenverfügbarkeit in Azure ergänzt diese Rezertifizierung und ersetzt sie nicht. Der Turnus ist festzulegen. | IT-CT | A3 · T2 |

Vergabeweg: IT-CT erkennt den Bedarf und die Vergabeebene, fordert beim Berechtigungsmanagement die benötigten Gruppen samt Genehmigergruppe an und liefert die Rollenbeschreibung. Das Berechtigungsmanagement richtet die Gruppen im OIM ein und macht sie bestellbar. Die Gruppen entstehen über die Schnittstelle in Entra ID. IT-CT ordnet ihnen die Azure-Rollen zu, womit die Einrichtung in Azure abgeschlossen ist. Eine Person bestellt anschließend im OIM die Mitgliedschaft und kann die Rolle danach nach dem geltenden Aktivierungsverfahren in Anspruch nehmen.

### 1.5 Rollenmodell, Fachrollen und Vergabeebenen

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| IAM-23 | Rollentypen | Für ein Einsatzszenario wird die passende Standardrolle des Herstellers verwendet. Reicht der Standardsatz nicht aus, wird er nach Prüfung des Fehlkonfigurations- und Pflegerisikos ergänzt oder verkleinert. Eine eigene Rollendefinition trägt einen benannten Verantwortlichen, und die zugehörigen Gruppen entstehen auf demselben Weg wie die Standardgruppen. | IT-CT | I3 · T2 |
| IAM-24 | Trennung der Wirkungsbereiche | Rechte zur Verwaltung einer Ressource und Rechte auf die in ihr gespeicherten Daten werden über getrennte Rollen vergeben. | IT-CT | T2 · I3 |
| IAM-25 | Niedrigste Vergabeebene | Eine Rolle wird auf der niedrigsten Ebene vergeben, die die Aufgabe zulässt. Für Workloads ist das in der Regel das Abonnement der jeweiligen Umgebungsstufe. | IT-CT | T2 |
| IAM-26 | Inanspruchnahme auf der niedrigsten Ebene | Eine Rolle wird auf der niedrigsten ausreichenden Ebene in Anspruch genommen, auch wenn sie auf einer höheren Ebene verfügbar ist. | Workload-Team | T2 |
| IAM-27 | Rechtevergaberechte | Die Berechtigung, selbst Rechte zu vergeben, ist auf die ausdrücklich dafür vorgesehenen Fachrollen und technischen Identitäten begrenzt. | IT-CT | T2 · I3 |
| IAM-28 | Unterscheidung der Umgebungsstufen | Produktive Vergabeebenen unterliegen den strengeren Aktivierungsbedingungen aus Abschnitt 1.6. Vorkonfigurierte Einzelressourcen gelten unabhängig von ihrer Nutzung durchgängig als produktiv. | IT-CT | T2 · A3 |

Fachrollen auf der Verwaltungsebene:

| Fachrolle | Umfang |
| --- | --- |
| Viewer | Erlaubt ausschließlich den lesenden Zugriff auf die Konfiguration von Ressourcen |
| Manager | Erlaubt das Lesen, Erstellen, Ändern und Löschen von Ressourcen ohne Zugriff auf deren Daten und ohne die Vergabe von Rechten |
| Administrator | Erlaubt zusätzlich zum Umfang des Managers die Vergabe von Rechten |
| Security Viewer | Erlaubt den lesenden Zugriff auf die Konfiguration der Sicherheitsdienste |
| Security Manager | Erlaubt das Lesen und Verwalten der Konfiguration der Sicherheitsdienste |
| Policy Manager | Erlaubt die Verwaltung der zentralen Richtlinien |

Fachrollen auf der Datenebene:

| Fachrolle | Umfang |
| --- | --- |
| Data Viewer | Erlaubt ausschließlich den lesenden Zugriff auf die Daten einer Ressource |
| Data Manager | Erlaubt den lesenden und schreibenden Zugriff auf die Daten einer Ressource |
| Secrets Viewer | Erlaubt ausschließlich den lesenden Zugriff auf Zertifikate, Schlüssel und Geheimnisse eines Tresors |
| Secrets Manager | Erlaubt den lesenden und schreibenden Zugriff auf Zertifikate, Schlüssel und Geheimnisse eines Tresors |

Vergabeebenen:

| Vergabeebene | Einordnung und Vergabe |
| --- | --- |
| Mandant | Dient der Handlungsfähigkeit in Notfällen und dem mandantenweiten Lesezugriff. Verändernde Rechte stehen einem ausdrücklich benannten, minimalen Personenkreis zur Verfügung und werden auf der Wurzel der Ressourcenhierarchie vorgehalten. Eine Zuweisung auf dieser Ebene wirkt auf alle Abonnements des Mandanten |
| Zentrale Plattform | Umfasst die gemeinsam genutzten Dienste und wird durchgängig als produktiv behandelt. Die Vergabe erfolgt auf der Verwaltungsgruppe der Plattform |
| Kubernetes-Plattform | Gehört zur zentralen Plattform. Die Vergabe erfolgt auf der Verwaltungsgruppe der Kubernetes-Plattform |
| Kubernetes-Anwendungsumgebung | Versetzt ein Anwendungsteam in die Lage, die Ressourcen seiner Anwendung innerhalb der bereitgestellten Umgebung selbst zu verwalten. Die Rechtevergabe innerhalb des Clusters erfolgt dort und entspricht der festgehaltenen Fachrolle |
| Workload | Umfasst die einem Workload-Team bereitgestellte Infrastruktur. Die Vergabe erfolgt auf dem Abonnement der jeweiligen Umgebungsstufe und unterscheidet produktive von nicht produktiven Umgebungen |
| Plattform der vorkonfigurierten Einzelressourcen | Umfasst die Verwaltung dieser Ressourcen durch IT-CT. Die Vergabe der Verwaltungsrechte erfolgt auf der übergeordneten Ebene dieses Bereichs |
| Einzelne vorkonfigurierte Ressource | Umfasst die Nutzung durch die konsumierende Seite. Diese erhält ausschließlich Rechte auf der Datenebene, vergeben auf der Ressourcengruppe der jeweiligen Ressource |
| Sandbox | Umfasst vollständig isolierte Umgebungen für zeitlich begrenzte Erprobung. Die vorgesehenen Personen erhalten bei der Bereitstellung Lese- und Schreibrechte, die mit dem Rückbau entfernt werden |
| Dekommissionierte Umgebung | Umfasst die aus dem aktiven Bereich verschobenen Abonnements bis zu ihrer Löschung. Hier besteht ausschließlich eine administrative Fachrolle für den Rückbau |

### 1.6 Privilegierter Zugriff und Aktivierung von Rollen

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| IAM-29 | Aktivierungsverfahren | Alle Rollenzuweisungen mit privilegierten Rechten werden über das Aktivierungsverfahren des Mandanten umgesetzt und nicht dauerhaft vergeben. | IT-CT | T2 · A3 |
| IAM-30 | Dauerhafte Rechte | Dauerhaft wirksam bleibt ausschließlich die lesende Fachrolle Viewer. Alle übrigen Fachrollen werden anlassbezogen aktiviert. | IT-CT | T2 · A3 |
| IAM-31 | Begrenzung der Aktivierung | Jede Aktivierung ist in ihrer Dauer begrenzt, erfordert eine Begründung und je nach Fachrolle und Umgebungsstufe eine Genehmigung sowie in jedem Fall eine Mehrfaktorauthentifizierung. | IT-CT | T2 · A3 |
| IAM-32 | Genehmigerkreis | Je Bereich besteht ein benannter Genehmigerkreis in einer eigenen Gruppe, die das Berechtigungsmanagement führt. Der Genehmiger ist von der anfordernden Person verschieden. | IT-CT | A3 |
| IAM-33 | Einheitlichkeit der Bedingungen | Gleichartige Fachrollen tragen über alle Vergabeebenen hinweg denselben Satz an Aktivierungsbedingungen. | IT-CT | I3 · A3 |
| IAM-34 | Protokollierung des Aktivierungsverfahrens | Der Dienst protokolliert jede Rollenverfügbarkeit, jede Aktivierung samt Begründung und jede Genehmigung revisionsfest. | Microsoft | A3 · I3 |
| IAM-35 | Prüfung der Rollenverfügbarkeit | In festem Turnus wird geprüft und bewertet, ob der Personenkreis, dem eine Fachrolle verfügbar ist, noch angemessen ist. Das Ergebnis führt zur Angleichung der verfügbaren Berechtigungen. Die Mitwirkung des Berechtigungsmanagements ist festzulegen. | IT-CT | A3 · T2 |

Aktivierungsbedingungen für produktive Vergabeebenen:

| Fachrolle | Wirkungsbereich | Zuweisungsart | Maximale Dauer | Begründung | Genehmigung |
| --- | --- | --- | --- | --- | --- |
| Viewer | Verwaltungsebene | dauerhaft wirksam | entfällt | entfällt | entfällt |
| Manager | Verwaltungsebene | aktivierbar | 12 Stunden | erforderlich | erforderlich |
| Administrator | Verwaltungsebene | aktivierbar | 2 Stunden | erforderlich | erforderlich |
| Security Viewer | Verwaltungsebene | aktivierbar | 12 Stunden | erforderlich | nicht erforderlich |
| Security Manager | Verwaltungsebene | aktivierbar | 12 Stunden | erforderlich | erforderlich |
| Policy Manager | Verwaltungsebene | aktivierbar | 12 Stunden | erforderlich | erforderlich |
| Data Viewer | Datenebene | aktivierbar | 12 Stunden | erforderlich | nicht erforderlich |
| Data Manager | Datenebene | aktivierbar | 12 Stunden | erforderlich | erforderlich |
| Secrets Viewer | Datenebene | aktivierbar | 12 Stunden | erforderlich | erforderlich |
| Secrets Manager | Datenebene | aktivierbar | 2 Stunden | erforderlich | erforderlich |

Aktivierungsbedingungen für nicht produktive Vergabeebenen:

| Fachrolle | Wirkungsbereich | Zuweisungsart | Maximale Dauer | Begründung | Genehmigung |
| --- | --- | --- | --- | --- | --- |
| Viewer | Verwaltungsebene | dauerhaft wirksam | entfällt | entfällt | entfällt |
| Manager | Verwaltungsebene | aktivierbar | 12 Stunden | erforderlich | nicht erforderlich |
| Data Viewer | Datenebene | aktivierbar | 12 Stunden | erforderlich | nicht erforderlich |
| Data Manager | Datenebene | aktivierbar | 12 Stunden | erforderlich | nicht erforderlich |
| Secrets Viewer | Datenebene | aktivierbar | 12 Stunden | erforderlich | erforderlich |
| Secrets Manager | Datenebene | aktivierbar | 2 Stunden | erforderlich | erforderlich |

In beiden Tabellen gilt die Mehrfaktorauthentifizierung durchgängig als erforderlich. Eine Aktivierung erfolgt auf der angegebenen Vergabeebene oder auf jeder darunter liegenden Ebene, wobei die niedrigste ausreichende Ebene zu wählen ist. Beide Tabellen sind ein Vorschlag und in Abschnitt 5.1 zu bestätigen.

### 1.7 Änderungsweg für produktive Ressourcen

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| IAM-36 | Regelweg für Plattformressourcen | Produktive Ressourcen der Plattform werden über den Bereitstellungsweg aus einer versionierten Konfiguration erstellt, geändert und gelöscht. Der Weg über den Pull Request stellt die Prüfung durch eine zweite Person sicher. | IT-CT | I3 · A3 |
| IAM-37 | Regelweg für Workload-Ressourcen | Produktive Ressourcen eines Workloads entstehen und ändern sich über den dem Team bereitgestellten Bereitstellungsweg aus einer versionierten Konfiguration. | Workload-Team | I3 · A3 |
| IAM-38 | Interaktiver Zugriff auf produktive Ressourcen | Der lesende interaktive Zugriff steht über die dauerhaft wirksame Fachrolle Viewer zur Verfügung. Ein verändernder interaktiver Zugriff bleibt auf die Störungsbehebung und auf Maßnahmen beschränkt, die der Bereitstellungsweg nicht leisten kann. | IT-CT | T2 · I3 |
| IAM-39 | Voraussetzung des verändernden Zugriffs | Ein verändernder interaktiver Zugriff auf eine produktive Ressource setzt die Aktivierung der zugehörigen Fachrolle nach Abschnitt 1.6 voraus. | IT-CT | A3 · T2 |
| IAM-40 | Dauerhafte verändernde Rechte | Eine Person hält auf einer produktiven Vergabeebene keine dauerhaft wirksamen verändernden Rechte. | IT-CT | T2 · A3 |
| IAM-41 | Rechte der technischen Identitäten | Eine Bereitstellungsidentität hält ihre verändernden Rechte dauerhaft, weil das Aktivierungsverfahren für Dienstprinzipale nicht greift. Ihre Begrenzung entsteht aus der Bindung der Vertrauensstellung und den Schutzregeln der Ausführungsumgebung nach Abschnitt 1.9. | IT-CT | T2 · I3 |
| IAM-42 | Benannte Ausnahmen | Eine Fachrolle für die technische Wiederherstellung bleibt dauerhaft wirksam, soweit der Steckbrief des betroffenen Dienstes dies begründet und ihren Umfang auf die Wiederherstellung begrenzt. Der zulässige Kreis dieser Ausnahmen ist festzulegen. | IT-CT | V3 · A3 |
| IAM-43 | Nicht produktive Ressourcen | Berechtigte Personen verändern nicht produktive Ressourcen interaktiv. Die Aktivierung der dafür nötigen Rolle bleibt befristet und begründungspflichtig. | IT-CT | A3 |
| IAM-44 | Nachführung einer manuellen Änderung | Eine von Hand gesetzte Änderung an einer produktiven Ressource wird in die versionierte Konfiguration nachgeführt. | Workload-Team | I3 |
| IAM-45 | Überwachung des Änderungswegs | Eine verändernde Verwaltungsoperation einer menschlichen Identität auf einer produktiven Vergabeebene wird gegen eine bestehende Aktivierung abgeglichen und bei fehlendem Anlass alarmiert. | IT-CT | A3 · I3 |

Abgrenzung: Ein Zurücksetzen der Konfiguration stellt bereits veränderte oder gelöschte Daten nicht wieder her. Der Bereitstellungsweg ersetzt damit keine Sicherung, deren Verfahren in Familie 14 Backup & Recovery Services, Abschnitt 1 Sollkatalog – Zielkonfiguration festgelegt sind.

### 1.8 Technische Identitäten für Azure-Ressourcen

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| IAM-46 | Rangfolge der Identitätsarten | Eine Azure-Ressource, die auf eine andere Ressource zugreift, verwendet eine verwaltete Identität. Diese Form ist vorzuziehen, weil der Hersteller ihre Anmeldedaten selbst führt und kein Geheimnis abrufbar ist. Eine Anwendungsregistrierung entsteht nur dort, wo eine verwaltete Identität technisch nicht einsetzbar ist. | IT-CT | T2 · A3 |
| IAM-47 | Wahl der Identitätsform | Eine benutzerseitig zugewiesene Identität wird verwendet, wenn mehrere Ressourcen dieselben Rechte benötigen oder die Rechte bereits vor der Bereitstellung der Ressource vergeben werden. Eine systemseitig zugewiesene Identität wird verwendet, wenn die Identität genau einer Ressource dient, mit ihr entfallen soll und die Protokollierung die handelnde Ressource ausweisen soll. | IT-CT | T2 · A3 |
| IAM-48 | Erstellung | Die Identität entsteht über den dem Workload-Team bereitgestellten Bereitstellungsweg aus einer versionierten Konfiguration. | Workload-Team | I3 · A3 |
| IAM-49 | Keine Rechtevergaberechte | Eine Identität, die eine Azure-Ressource repräsentiert, erhält keine Berechtigung, selbst Rechte zu vergeben. | IT-CT | T2 · I3 |
| IAM-50 | Benennung und Ablage | Die Identität trägt das Namensschema der Plattform und liegt in der dafür vorgesehenen Ressourcengruppe des Workloads. Das Schema ist festzulegen. | Workload-Team | I3 |
| IAM-51 | Kennzeichnung | Die Identität trägt die Kennzeichnung der Plattform einschließlich Kostenstelle, Eigentümer, Team, Workload, Umgebungsstufe, Kennung im Bestandsverzeichnis und Klassifizierung. | Workload-Team | T2 |
| IAM-52 | Lebenszyklus | Entfällt die Ressource, werden die Identität und ihre Rollenzuweisungen über denselben Weg entfernt. Eine systemseitig zugewiesene Identität entfällt dabei mit ihrer Ressource, eine benutzerseitig zugewiesene wird ausdrücklich gelöscht. | Workload-Team | I3 · T2 |
| IAM-53 | Verwaiste Rollenzuweisungen | Rollenzuweisungen, deren Identität nicht mehr besteht, werden in festem Turnus erkannt und entfernt. | IT-CT | T2 · I3 |
| IAM-54 | Wiederkehrende Prüfung | Die Berechtigungen der technischen Identitäten werden in festem Turnus geprüft und das Ergebnis wird festgehalten. Turnus, prüfende Stelle und Nachweisform sind festzulegen. | IT-CT | A3 · T2 |

### 1.9 Bereitstellungsidentitäten und Föderation

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| IAM-55 | Bereitstellung | Je Umgebungsstufe werden dem Workload-Team zwei Bereitstellungsidentitäten bereitgestellt, eine für die Planungsausführung und eine für die Anwendung der Änderungen. Weitere Identitäten entstehen auf Anforderung. | IT-CT | T2 · I3 |
| IAM-56 | Anmeldeverfahren | Die Anmeldung erfolgt über eine Vertrauensstellung nach dem OpenID-Connect-Verfahren zur Ausführungsumgebung des Bereitstellungswegs. Die Identität tauscht das Token der Ausführungsumgebung gegen ein kurzlebiges Azure-Token. Geheimnisse oder Zertifikate für den Azure-Zugriff entstehen nicht. | IT-CT | T2 · A3 |
| IAM-57 | Merkmale der Vertrauensstellung | Eine Vertrauensstellung benennt Aussteller, Subjekt und Zielgruppe. Diese drei Merkmale stimmen unter Beachtung der Groß- und Kleinschreibung mit dem Token der Ausführungsumgebung überein. | IT-CT | I3 · A3 |
| IAM-58 | Bindung der Vertrauensstellung | Eine Vertrauensstellung ist auf das zugehörige Repository und die zugehörige Ausführungsumgebung gebunden, getrennt für die lesende und die schreibende Identität. | IT-CT | T2 · A3 · I3 |
| IAM-59 | Zulässige Bindungsart | Eine Vertrauensstellung verweist ausschließlich auf eine Ausführungsumgebung. Eine Bindung auf einen Zweig oder eine Markierung des Repositorys ist nicht zulässig, weil sie die Schutzregeln der Ausführungsumgebung umgeht. | IT-CT | T2 · I3 · A3 |
| IAM-60 | Ausschluss der Umgebungsvermischung | Eine Identität trägt entweder nur Vertrauensstellungen auf lesende oder nur auf schreibende Ausführungsumgebungen. | IT-CT | T2 · I3 |
| IAM-61 | Rechte der lesenden Identität | Die lesende Identität erhält den Lesezugriff auf die Ressourcen ihrer Umgebung, den Lesezugriff auf den Zustandsspeicher und die für die Planerstellung zusätzlich erforderlichen Einzelrechte. Rechte zum Erstellen, Ändern, Löschen oder zur Rechtevergabe erhält sie nicht. | IT-CT | T2 · I3 |
| IAM-62 | Rechte der schreibenden Identität | Die schreibende Identität erhält den verwaltenden Zugriff auf die freigegebenen Ressourcentypen ihrer Umgebung, den Schreibzugriff auf den Zustandsspeicher und die Berechtigung zur Vergabe von Rechten an technische Identitäten. | IT-CT | I3 · A3 |
| IAM-63 | Begrenzung der Rechtevergabe | Die Berechtigung zur Rechtevergabe ist durch eine Bedingung begrenzt. Sie erlaubt die Zuweisung und das Entfernen von Rollen ausschließlich an technische Identitäten und schließt alle Rollen aus, die selbst zur Rechtevergabe berechtigen. | IT-CT | T2 · I3 |
| IAM-64 | Freigegebene Ressourcentypen | Die Beschränkung auf die für die Nutzung freigegebenen Ressourcentypen wird über die zentralen Richtlinien durchgesetzt. | IT-CT | I3 |
| IAM-65 | Bereitstellungsidentitäten der Plattform | Die Bereitstellungsidentitäten der zentralen Plattform dürfen Identitäten erzeugen, die selbst Rechte vergeben können. Diese Kette ist zweistufig und endet dort. | IT-CT | T2 · I3 |
| IAM-66 | Vier-Augen-Kontrolle | Die Rechteausstattung der Bereitstellungsidentitäten der Plattform wird über einen nachvollziehbaren Pull Request geprüft und freigegeben. | IT-CT | A3 · I3 |

Abgrenzung: Die Trennung in eine lesende und eine schreibende Identität wirkt nur, solange die Vertrauensstellungen genau auf die jeweils zugehörige Ausführungsumgebung gebunden bleiben. Eine zusätzliche Vertrauensstellung an einer bestehenden Identität erweitert deren Nutzungskreis ohne Änderung der Rollenzuweisungen und ohne Hinweis im Rechteinventar.

### 1.10 Anwendungsregistrierungen und Schnittstellenidentitäten

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| IAM-67 | Einsatzfall | Eine Anwendungsregistrierung entsteht nur dort, wo eine verwaltete Identität technisch nicht einsetzbar ist, etwa für Zugriffe auf Verzeichnisschnittstellen oder für die Anbindung von Anwendungen außerhalb von Azure. | IT-CT | T2 · A3 |
| IAM-68 | Rangfolge der Anmeldemittel | Die Registrierung meldet sich über eine verwaltete Identität oder über eine Vertrauensstellung zu einem vertrauenswürdigen externen Anbieter an. Ist beides nicht möglich, wird ein Zertifikat einer vertrauenswürdigen Zertifizierungsstelle verwendet, dessen Haltung in Familie 04 Secrets, Key & Certificate Management, Abschnitt 1 Sollkatalog – Zielkonfiguration festgelegt ist. | IT-CT | T2 · A3 |
| IAM-69 | Ausschluss von Kennwörtern | Ein Kennwort ist als Anmeldemittel einer Anwendungsregistrierung nicht zugelassen. | IT-CT | T2 · A3 |
| IAM-70 | Durchsetzung der Anmeldemittel | Der Ausschluss von Kennwörtern und die maximale Laufzeit eines Zertifikats werden über die Anwendungsverwaltungsrichtlinie des Mandanten durchgesetzt und nicht über eine Vorgabe an die Workload-Teams. | IT-CT | I3 · T2 |
| IAM-71 | Anwendungen außerhalb von Azure | Eine Anwendung außerhalb von Azure, einschließlich einer als Dienst bezogenen Anwendung, meldet sich über eine Vertrauensstellung nach dem OpenID-Connect-Verfahren an. | IT-CT | T2 · A3 |
| IAM-72 | Berücksichtigung bei der Auswahl | Das Verfahren der Anmeldung wird bei der Auswahl und der Anbindung einer Anwendung außerhalb von Azure vorab geprüft und als Anforderung gestellt. | Workload-Team | T2 · A3 |
| IAM-73 | Verantwortlicher | Jede Registrierung trägt einen benannten fachlichen und technischen Verantwortlichen sowie einen festgehaltenen Verwendungszweck. Eine Registrierung ohne Verantwortlichen wird nicht weiterbetrieben. | IT-CT | A3 |
| IAM-74 | Verzeichnisberechtigungen | Die Berechtigungen auf Verzeichnisschnittstellen werden namentlich je Einzelberechtigung vergeben und von einer benannten Stelle freigegeben. Das Freigabeverfahren ist festzulegen. | IT-CT | T2 · I3 |
| IAM-75 | Überwachung des Ablaufs | Der bevorstehende Ablauf eines Anmeldemittels wird überwacht und einer benannten Gruppe mit ausreichendem Vorlauf gemeldet. | IT-CT | V3 · A3 |
| IAM-76 | Lebenszyklus | Entfällt der Verwendungszweck, werden die Registrierung und ihre Rollenzuweisungen entfernt. | IT-CT | T2 · I3 |

Übergang für den Bestand: Für eine Registrierung, die heute ein Kennwort führt, gilt bis zur Umstellung auf Föderation oder Zertifikat eine Rotation in festem Turnus. Je betroffener Registrierung sind der Verantwortliche, die Umstellungsform und der Umstellungstermin benannt. Umfang und Frist stehen in Abschnitt 5.

### 1.11 Protokollierung und Überwachung der Identitätsebene

Dieser Unterabschnitt legt fest, welche Quellen der Identitätsebene aufgenommen werden und welche Signale alarmiert werden. Wie aufgenommen, aufbewahrt und alarmiert wird, legt Familie 13 Monitoring & Observability, Abschnitt 1 Sollkatalog – Zielkonfiguration fest. Ein Signal, das nicht aus der Identitätsebene stammt, sondern aus dem Aufnahmepfad, bleibt ein Alarm dieser Familie. Der Ausfall der Aufnahme der Anmeldeprotokolle ist deshalb dort geregelt und nicht hier, auch wenn die betroffene Quelle zu diesem Dienst gehört.

| Kennung | Einstellung | Sollwert | Zuständigkeit | Trägt |
| --- | --- | --- | --- | --- |
| IAM-77 | Protokollquellen | Anmeldeprotokolle, Überwachungsprotokolle des Verzeichnisses, Protokolle der Rollenaktivierungen und die Risikoerkennungen des Mandanten werden in den Arbeitsbereich der Sicherheitsüberwachung aufgenommen. | IT-CT | A3 · I3 |
| IAM-78 | Abgrenzung der Quellen | Die Protokolle des Mandanten sind nicht Bestandteil des Aktivitätsprotokolls von Azure und werden über einen eigenen Aufnahmepfad angebunden. | IT-CT | A3 |
| IAM-79 | Nachweispflichtige Inhalte | Die Anmeldungen der Administrationskonten, die Änderungen an Rollenzuweisungen und die Aktivierungen privilegierter Rollen unterliegen einer Nachweispflicht. Eine davon abweichende Aufbewahrungsfrist wird bei der Protokollablage angefordert. | IT-CT | A3 · D1 |
| IAM-80 | Alarme | Die Signale der folgenden Tabelle sind als Alarmregeln eingerichtet. Jede Regel trägt eine Empfängerklasse und einen Reaktionsweg. | IT-CT | A3 · I3 |
| IAM-81 | Betriebsübergabe | Die Alarme der Identitätsebene gehen an den Plattformbetrieb, die sicherheitsrelevanten Signale zusätzlich an SO-SEC. IT-CT führt die Behebung, SO-SEC bewertet den Vorgang als Vorfall. Eskalationsweg und Handlungsanweisung sind je Regelgruppe benannt. | IT-CT | V3 |
| IAM-82 | Auswertung privilegierter Zugriffe | Die Aktivierungen privilegierter Rollen werden in festem Turnus gegen die festgehaltenen Anlässe ausgewertet. | IT-CT | A3 |

#### Signale der Identitätsebene

Die Empfängerklassen und ihre Reaktionswege sind in Familie 13 Monitoring & Observability, Abschnitt 1 Sollkatalog – Zielkonfiguration festgelegt und gelten hier unverändert.

| Signal | Empfängerklasse | Reaktionsweg |
| --- | --- | --- |
| Anmeldung eines Notfallkontos | Sofortreaktion | IT-CT prüft den Vorgang auch außerhalb der Bürozeiten gegen den festgehaltenen Anlass und unterrichtet SO-SEC |
| Zuweisung einer privilegierten Verzeichnisrolle außerhalb des Aktivierungsverfahrens | Sofortreaktion | IT-CT nimmt die Zuweisung zurück oder bestätigt sie mit Begründung und unterrichtet SO-SEC |
| Abschaltung oder Löschung einer wirksamen Zugriffsbedingung | Bereitschaft | IT-CT stellt den Sollzustand nach Abschnitt 1.3 wieder her |
| Entfernen einer Bedingung an einer Zuweisung mit Rechtevergabeberechtigung | Bereitschaft | IT-CT setzt die Bedingung nach Abschnitt 1.9 erneut und prüft die in der Zwischenzeit vergebenen Rechte |
| Dauerhafte Vergabe einer Rolle mit Vollzugriff oder Rechtevergabeberechtigung auf der Ebene einer Verwaltungsgruppe oder eines Abonnements | Bereitschaft | IT-CT überführt die Zuweisung in eine aktivierbare Zuweisung oder hält die Ausnahme fest |
| Hinzufügen einer Vertrauensstellung an einer bestehenden technischen Identität | Bereitschaft | IT-CT prüft Aussteller und Zuordnung gegen Abschnitt 1.9 und entfernt eine nicht vorgesehene Bindung |
| Verändernde Verwaltungsoperation einer menschlichen Identität auf einer produktiven Vergabeebene ohne zugehörige Aktivierung | Bereitschaft | IT-CT klärt den Anlass und führt die Änderung nach Abschnitt 1.7 in die versionierte Konfiguration nach |
| Vergabe eines Anwendungsrechts auf die Verzeichnisschnittstelle an eine Anwendungsregistrierung | Bereitschaft | IT-CT prüft die Vergabe gegen das Freigabeverfahren nach Abschnitt 1.10 |
| Hinzufügen eines Kennworts an einer Anwendungsregistrierung | Bereitschaft | IT-CT entfernt das Kennwort und stellt die Registrierung auf das vorgesehene Anmeldemittel um |
| Änderung einer Aktivierungsrichtlinie bei Genehmigungspflicht, Aktivierungsauflage oder maximaler Dauer | Arbeitstag | IT-CT gleicht die Richtlinie am nächsten Arbeitstag gegen den Sollsatz nach Abschnitt 1.6 ab |
| Rollenzuweisung unmittelbar an ein einzelnes Benutzerkonto | Arbeitstag | IT-CT überführt die Zuweisung auf eine Gruppe nach Abschnitt 1.4 |
| Rollenzuweisung an eine Gruppe außerhalb des vorgesehenen Namensschemas | Arbeitstag | IT-CT klärt die Herkunft der Gruppe und führt sie in den vorgesehenen Bereitstellungsweg über |
| Anmeldemittel einer Anwendungsregistrierung läuft in weniger als 30 Tagen ab | Arbeitstag | IT-CT unterrichtet den benannten Verantwortlichen der Registrierung und verfolgt die Erneuerung |
| Einladung eines Gastkontos | Arbeitstag | IT-CT prüft die Einladung gegen die Entscheidung über Gastzugänge |
| Rollenzuweisung ohne bestehende Identität | Arbeitstag | IT-CT entfernt den verwaisten Eintrag nach Abschnitt 1.8 |
| Aktivierung einer privilegierten Rolle | Nachrichtlich | IT-CT wertet die Aktivierungen gegen die festgehaltenen Anlässe aus |

Zwei Signale verlangen eine Sofortreaktion und sieben einen Bereitschaftsweg mit Quittierung. Ein solcher Zustellweg besteht technisch nicht, siehe Abschnitt 5.

### 1.12 Leistungsgrenzen und Kapazität

| Grenze | Bedeutung für Workloads |
| --- | --- |
| Wirkung eines ausgestellten Tokens | Ein bereits ausgestelltes Token behält seine Ansprüche bis zum Ablauf. Der Entzug einer Rolle oder einer Gruppenmitgliedschaft wirkt deshalb nicht im Moment der Änderung, sondern erst mit der nächsten Tokenausstellung. Für die sofortige Unterbrechung eines laufenden Zugriffs ist zusätzlich der Widerruf der Sitzung erforderlich |
| Vererbung der Vergabeebenen | Eine Rollenzuweisung auf einer höheren Ebene wirkt auf alle darunter liegenden Ressourcen, und eine Begrenzung auf der niedrigeren Ebene hebt sie nicht auf. Die tatsächliche Wirkung einer Vergabeebene ist deshalb aus der Liste der Zuweisungen dieser Ebene allein nicht ablesbar |
| Abhängigkeit des Aktivierungsverfahrens von der Lizenzierung | Entfällt die Lizenzierung, werden die aktivierbaren Zuweisungen entfernt und nur die dauerhaft wirksamen bleiben bestehen. Das Modell verliert damit seine privilegierten Rollen vollständig, während die dauerhaften Rechte unverändert weiterwirken |
| Lebensdauer einer manuellen Änderung | Eine von Hand gesetzte Änderung ist nicht dauerhaft, weil der nächste Lauf des Bereitstellungswegs den beschriebenen Zustand wiederherstellt |
| Zurückbleibende Rollenzuweisungen | Eine Rollenzuweisung wird beim Löschen einer Identität nicht mitgelöscht, und zwar bei keiner der beiden Identitätsformen. Sie bleibt als verwaister Eintrag zurück, wird in der Oberfläche ohne Identität ausgewiesen und belastet weiter das Zuweisungsbudget des Abonnements |
| Objektkennung nach Neuanlage | Eine gelöschte und erneut angelegte Identität erhält eine neue Objektkennung, auch bei gleichem Namen, womit vorhandene Zuweisungen und Vertrauensstellungen ins Leere greifen. Eine verwaltete Identität ist nach der Löschung nicht wiederherstellbar, und eine gelöschte systemseitig zugewiesene Identität belastet das Objektlimit des Mandanten noch dreißig Tage |
| Auswertbarkeit der Föderationsbindung | Die Bindung einer Identität an Repository und Ausführungsumgebung ist über das Ressourceninventar nicht auswertbar. Erkennbar ist nur, dass eine Vertrauensstellung besteht, nicht worauf sie zeigt |
| Erkennbarkeit der Nutzung einer Identität | Ob eine Identität über einen produktspezifischen Mechanismus an eine Ressource gebunden ist, ist über das Ressourceninventar nicht durchgängig erhebbar. Eine Aussage über eine ungenutzte Identität ist deshalb nur so stark wie der erfasste Bindungsweg |
| Wirkung eines abgelaufenen Anmeldemittels | Ein abgelaufenes Anmeldemittel führt zum Ausfall der Schnittstelle ohne Vorwarnung durch den Dienst. Die Vorwarnung entsteht allein aus der eingerichteten Überwachung. Ein Kennwort ist zudem übertragbar und hinterlässt bei einer Weitergabe keine Spur, weshalb seine Rotation die Offenlegung nicht erkennbar macht |

## 2. Servicelevel und Wiederherstellung

Einordnung: Die Verfügbarkeit der Authentifizierung, die Verfügbarkeit der Verwaltungsvorgänge und die Wirksamkeit einer Rechteänderung sind drei verschiedene Leistungen. Die folgenden Werte sind technische Planungsgrößen und keine Zusage.

### 2.1 Servicelevel und Abhängigkeiten

| Kennzahl | Standardprofil | Grenze |
| --- | --- | --- |
| Herstellerverfügbarkeit | Der Hersteller sagt für die Benutzerauthentifizierung eine Verfügbarkeit von 99,99 Prozent zu und plant keine Wartungsfenster mit Unterbrechung | Die Zusage gilt für die Authentifizierung und nicht für die Verwaltungsvorgänge der Rechtevergabe |
| Nachweis der Verfügbarkeit | Der Hersteller weist die erreichte Authentifizierungsverfügbarkeit mandantenbezogen aus, sofern der Mandant die dafür geforderte Zahl monatlich aktiver Benutzer erreicht | Ohne diese Schwelle steht nur der weltweite Wert zur Verfügung |
| Zusätzliche Widerstandsfähigkeit | Der Hersteller betreibt ein nachgelagertes Authentifizierungssystem, das Anmeldungen bei einer Störung des Hauptsystems übernimmt, soweit der Zugriff in den vorangehenden Tagen vom selben Gerät erfolgte und keine entgegenstehende Zugriffsbedingung greift | Der Schutz deckt nicht alle Anwendungen und keine erstmaligen Anmeldungen ab |
| Verwaltungsvorgänge | Die Vergabe und Änderung von Rechten folgt der Verfügbarkeit der Verwaltungsschnittstelle und des Verzeichnisses | Eine Störung verschiebt den Zeitpunkt einer Rechteänderung, ohne bestehende Zugriffe zu unterbrechen |
| Wirksamkeitsverzögerung | Eine Rollenzuweisung wirkt in der Regel innerhalb weniger Minuten, eine Änderung der Hierarchie bis zu 30 Minuten später | Ein Rechteentzug wirkt erst mit der nächsten Tokenausstellung |
| Belastbarkeit der Autorisierung | Die Autorisierung ist nur so belastbar, wie die Pflege der Gruppen und Rollenzuweisungen es zulässt | Eine technische Verfügbarkeit des Dienstes sagt nichts über die Richtigkeit der vergebenen Rechte |
| Abhängigkeit der übrigen Familien | Alle anderen Familien setzen auf diesen Dienst auf. Eine Störung der Authentifizierung wirkt gleichzeitig auf Plattform, Workloads und Bereitstellungswege | Es gibt keinen Ersatzpfad, der ohne Entra-Identitäten auskommt |
| Regionale Störung | Der Mandantendienst ist nicht an eine Region gebunden und übersteht den Ausfall einer Region | Verwaltete Identitäten sind regionale Ressourcen und fallen mit ihrer Region aus |

### 2.2 Technische Wiederherstellung nach Fehlerbild

| Fehlerbild | Technische Leistung | Voraussetzung / Grenze |
| --- | --- | --- |
| Rollenzuweisung entfernt | Neusetzen aus dem Bereitstellungsweg | Im Ausfallzeitraum verweigerte Zugriffe werden nicht nachgeholt |
| Gruppe oder Gruppenmitgliedschaft entfernt | Wiederherstellung über das OIM und die Schnittstelle nach Entra ID | Eine gelöschte Gruppe ist 30 Tage wiederherstellbar, danach entsteht sie neu mit neuer Kennung und verliert ihre Rollenzuweisungen |
| Benutzerkonto gelöscht | Wiederherstellung innerhalb von 30 Tagen | Nach Ablauf entsteht ein neues Konto ohne die bisherigen Mitgliedschaften |
| Verwaltete Identität gelöscht | Neuanlage über den Bereitstellungsweg | Die Identität erhält eine neue Objektkennung. Rollenzuweisungen und Vertrauensstellungen sind neu zu setzen, verwaiste Zuweisungen bleiben zurück |
| Vertrauensstellung einer Bereitstellungsidentität verloren | Neusetzen aus dem Bereitstellungsweg | Der betroffene Bereitstellungsweg kann sich bis dahin nicht anmelden |
| Anmeldemittel einer Anwendungsregistrierung abgelaufen | Erneuerung durch den Verantwortlichen | Die Schnittstelle ist bis zur Erneuerung ausgefallen, eine Vorwarnung entsteht nur aus der Überwachung |
| Anwendungsregistrierung gelöscht | Wiederherstellung innerhalb von 30 Tagen | Nach Ablauf sind Registrierung, Verzeichnisberechtigungen und Zustimmungen neu einzurichten |
| Eigene Rollendefinition gelöscht | Neusetzen aus dem Bereitstellungsweg | Die auf ihr beruhenden Zuweisungen verlieren ihre Wirkung sofort |
| Aktivierungsverfahren nicht nutzbar | Zugriff über die dauerhaft wirksame lesende Fachrolle, verändernde Tätigkeiten über den Notfallzugang | Der Notfallzugang ist kein Betriebsweg und erzeugt einen Alarm |
| Unzulässig vergebene Rechte | Entzug der Zuweisung, Widerruf der Sitzungen und Auswertung der Protokolle | Bereits durchgeführte Änderungen und ausgelesene Inhalte werden nicht zurückgeholt |
| Mandantenweite Störung | Herstellerseitige Maßnahmen ohne gesteuerten Wiederanlauf | Es gibt kein selbstgesteuertes Umschalten und keinen zweiten Mandanten |

Wiederanlaufgrundlage: Die Identitätsebene kennt keine Datensicherung über einen Tresor. Die Wiederherstellbarkeit des Modells ergibt sich aus der versionierten Konfiguration der Rollenzuweisungen und der technischen Identitäten sowie aus dem OIM als führendem System für Gruppen und Mitgliedschaften.

### 2.3 Wiederanlaufkette und Abgleich mit der Anforderung

| Glied | Zuständig | Technischer Planungswert | Herkunft des Werts |
| --- | --- | --- | --- |
| Erkennung einer unzulässigen Rechteänderung | IT-CT | Innerhalb von zwei Stunden | Auswertungsperiode der Signale aus Abschnitt 1.11 |
| Einordnung und Entscheidung über das Vorgehen | IT-CT | Innerhalb einer Stunde | Erfahrungswert des Plattformbetriebs |
| Entzug einer Zuweisung und Widerruf der Sitzungen | IT-CT | Innerhalb einer Stunde | Wirksamkeitsverzögerung des Dienstes nach Abschnitt 2.1 |
| Wiederherstellung einer Rollenzuweisung oder einer Vertrauensstellung | IT-CT | Innerhalb einer Stunde | Laufzeit des zentralen Bereitstellungswegs |
| Wiederherstellung einer Gruppe samt Mitgliedschaften | IT-CT | Kein Planungswert dieses Briefs, möglich nur innerhalb von 30 Tagen nach der Löschung | Führung im OIM beim Berechtigungsmanagement |
| Wiederanlauf der Anwendung mit wiederhergestellter Berechtigung | Workload-Team | Kein Planungswert der Plattform | Business Impact Analyse des jeweiligen IT-Service |
| Fachliche Abnahme der Wiederherstellung | Workload-Team | Kein Planungswert der Plattform | Business Impact Analyse des jeweiligen IT-Service |

Summe der Glieder von IT-CT: bis zu vier Stunden für den Entzug einer unzulässig vergebenen Berechtigung und ebenso bis zu vier Stunden für die Wiederherstellung einer Rollenzuweisung. Diese Summe ist keine Wiederanlaufzeit eines Geschäftsprozesses, weil die übrigen Glieder der Kette nicht bei IT-CT liegen.

Abgleich: Der Vergleich der technisch stützbaren Leistung mit dem geforderten RTO und RPO des IT-Service findet beim Onboarding des IT-Service statt. Reicht die Leistung der Plattform für einen erwarteten Bedarf nicht, wird das als offener Punkt in Abschnitt 5.1 geführt und nicht in Abschnitt 2 zugesagt.

## 3. Betriebsmodell und Zuständigkeiten

Grundsatz: Ein Workload-Team soll kein eigenes Berechtigungsmodell entwerfen müssen, um Azure-Dienste nutzen zu können. Die Familie wird deshalb als zentral bereitgestellter und gehärteter Service angeboten. IT-CT verantwortet das Modell und seine technische Umsetzung, das zentrale Berechtigungsmanagement die Gruppen und die Nachweisführung, das Workload-Team die Rechteausstattung der von ihm angelegten technischen Identitäten.

### 3.1 Zuständigkeitsmodell

| Leistung | IT-CT | Berechtigungsmanagement | Workload-Team | Microsoft |
| --- | --- | --- | --- | --- |
| Rollenmodell und Fachrollen | führt | wirkt mit | — | stellt bereit |
| Zuordnung der Azure-Rollen je Fachrolle und Vergabeebene | führt | — | — | stellt bereit |
| Einrichtung und Bestellbarkeit der Gruppen | fordert an | führt | — | — |
| Aufnahme von Personen in Gruppen | — | führt | beantragt | — |
| Konfiguration des Aktivierungsverfahrens | führt | wirkt mit | — | stellt bereit |
| Genehmigung einzelner Aktivierungen | Genehmigerkreis der Plattform | — | Genehmigerkreis des Workloads | — |
| Zugriffsbedingungen des Mandanten | führt | — | — | stellt bereit |
| Notfallzugänge | führt | — | — | stellt bereit |
| Einhaltung des Änderungswegs für Plattformressourcen | führt | — | — | — |
| Einhaltung des Änderungswegs für Workload-Ressourcen | wirkt mit | — | führt | — |
| Bereitstellungsidentitäten | führt | — | nutzt | stellt bereit |
| Technische Identitäten der Workload-Ressourcen | setzt den Standard | — | führt | stellt bereit |
| Anwendungsregistrierungen | führt | — | wirkt mit | stellt bereit |
| Anwendungsverwaltungsrichtlinie des Mandanten | führt | — | — | stellt bereit |
| Rezertifizierung der Mitgliedschaften | wirkt mit | führt | wirkt mit | — |
| Prüfung der Rollenverfügbarkeit in Azure | führt | wirkt mit | — | stellt bereit |
| Protokollweiterleitung der Identitätsebene | führt | — | — | stellt bereit |
| Lebenszyklus der Vergabeebenen | führt | wirkt mit | meldet den Bedarf | — |

Die Detektionsinhalte und die Vorfallsbearbeitung erscheinen in dieser Matrix nicht, weil sie nicht zu dieser Familie gehören. Die Auswahl der Identitätsquellen für die Detektion und die Arbeitsteilung mit SO-SEC sind in Familie 16 Security Services, Abschnitt 3 Zuständigkeiten und Beiträge geregelt. Die Matrix ist ein vorgeschlagenes Zielmodell und in Abschnitt 5.1 zu entscheiden.

### 3.2 Automatisierte Plattformleistung im Onboarding

Mit den Angaben Workload, Umgebungsstufe, Standort und Schutzbedarf stellt IT-CT ohne weiteres Zutun des Workload-Teams bereit: die Anforderung der benötigten Gruppen einschließlich der Genehmigergruppe beim Berechtigungsmanagement nach IAM-16 und IAM-20, die Verknüpfung dieser Gruppen mit den Azure-Rollen der jeweiligen Vergabeebene nach IAM-18, die Konfiguration der Aktivierungsbedingungen nach IAM-29 bis IAM-33, die lesende und die schreibende Bereitstellungsidentität samt Vertrauensstellung und Rechteausstattung nach IAM-55 bis IAM-62, die Begrenzung der Rechtevergabeberechtigung über eine Bedingung nach IAM-63 sowie die Anbindung der Identitätsprotokolle an die Sicherheitsüberwachung nach IAM-77. Nicht automatisiert bereitgestellt sind die Zuordnung der Azure-Rollen nach IAM-18, das Gruppennamensschema nach IAM-19 und das Freigabeverfahren für Verzeichnisberechtigungen nach IAM-74, weil ihnen eine Festlegung fehlt. Diese drei stehen als offener Punkt in Abschnitt 5.1.

### 3.3 Was die konsumierende Seite bereitstellt

| Kennung | Thema | Beitrag des Workload-Teams | Erwarteter Nachweis |
| --- | --- | --- | --- |
| IAM-83 | Stammdaten | Eigentümer, Umgebungsstufe, Schutzbedarf und zulässigen Standort der Umgebung benennen | Eintrag im Bestandsverzeichnis mit diesen vier Angaben |
| IAM-84 | Personenkreis | Die Personen benennen, die je Fachrolle und Umgebung Zugriff benötigen, und die Mitgliedschaften über das OIM bestellen | Bestellung je Person und Fachrolle im OIM |
| IAM-85 | Genehmigerkreis | Den Genehmigerkreis für die Aktivierungen der eigenen Umgebung benennen und besetzen | Besetzte Genehmigergruppe je Fachrolle der eigenen Umgebung |
| IAM-86 | Zusätzlicher Rechtebedarf | Rechte, die über den Standardsatz hinausgehen, mit Aufgabenbezug und Begründung anmelden | Freigegebene Bedarfsmeldung je zusätzlichem Recht |
| IAM-87 | Technische Identitäten | Die Identitäten der eigenen Ressourcen anlegen, ihnen die benötigten Rechte nach dem Grundsatz der minimalen Rechtevergabe zuweisen und sie mit der Ressource wieder entfernen | Versionierte Konfiguration der Identitäten und ihrer Rollenzuweisungen |
| IAM-88 | Anwendungsregistrierungen | Den Verwendungszweck, den Verantwortlichen und die benötigten Verzeichnisberechtigungen benennen | Benannter Verantwortlicher und Zweck je Registrierung |
| IAM-89 | Änderungsweg | Änderungen an produktiven Ressourcen über den Bereitstellungsweg führen und einen verändernden interaktiven Zugriff mit Anlass, verwendeter Berechtigung und Nachführung festhalten | Eintrag je verändernder interaktiver Zugriff |
| IAM-90 | Gefordertes RTO und RPO | Das geforderte RTO und RPO des IT-Service aus der Business Impact Analyse beibringen und gegen die technisch stützbaren Werte aus Abschnitt 2.3 stellen | Eintrag der beiden Werte am IT-Service im Bestandsverzeichnis |
| IAM-91 | Mitwirkung an der Prüfung | An der Rezertifizierung und an der Prüfung der Rollenverfügbarkeit mitwirken und nicht mehr benötigte Rechte melden | Bestätigung je Rezertifizierungslauf |
| IAM-92 | Betrieb | Erreichbarkeit für die zugeordneten Alarme sicherstellen und die zugehörigen Handlungsanweisungen pflegen | Benannte Erreichbarkeit und gepflegte Handlungsanweisung je Regelgruppe |

Gilt auch für die Plattformfunktion: Die Vergabeebenen von IT-CT unterliegen denselben Sollwerten wie eine Workload-Umgebung. IT-CT gewährt sich keine dauerhaften verändernden Rechte und keine von Abschnitt 1.6 abweichenden Aktivierungsbedingungen. Betreibt IT-CT selbst eine Anwendung auf der Plattform, erbringt sie die Beiträge aus IAM-83 bis IAM-92 ebenso.

Nicht im Service enthalten: die Berechtigungsvergabe innerhalb einer Anwendung, Detektionsinhalte und Vorfallsbearbeitung, der Identitätslebenszyklus von Personen, der privilegierte Administrationspfad auf Betriebssystemebene, Berechtigungspakete und Lebenszyklusabläufe der Entra-Governance, Gastzugänge bis zur Entscheidung, die Rollenzuordnung innerhalb eines Kubernetes-Clusters, ein zweiter Mandant als Rückfallebene und eine Zusage über die Vollständigkeit des Rechteinventars.

## 4. Weitere Serviceinformationen

### 4.1 Hersteller, Zertifizierungen und Datenverarbeitung

| Bereich | Beschreibung |
| --- | --- |
| Hersteller und Dienstmodell | Microsoft Entra ID ist ein von Microsoft betriebener, mandantenweiter Verzeichnis- und Authentifizierungsdienst. Azure RBAC, das Aktivierungsverfahren für privilegierte Rollen, die verwalteten Identitäten und die Anwendungsregistrierungen sind Bestandteile dieses Dienstes |
| Zertifizierungen und Drittparteien | Maßgeblich ist der Geltungsbereich des jeweiligen Herstellernachweises. Hersteller-, Unterauftragnehmer- und Austrittsaspekte werden über die zentralen Verfahren der Bank bewertet |
| Datenstandort | Der Mandantendienst ist nicht an eine Region gebunden. Die Verzeichnisdaten werden im europäischen Datenstandort geführt. Verwaltete Identitäten sind regionale Ressourcen und liegen in der Region ihres Workloads |
| Datenarten | Benutzer- und Gruppenobjekte, Dienstprinzipale und deren Anmeldemittel, Rollendefinitionen und Rollenzuweisungen, Anmeldeprotokolle, Überwachungsprotokolle des Verzeichnisses sowie Protokolle der Rollenaktivierungen einschließlich Begründung und Genehmigung |
| Personenbezug | Benutzerprinzipalnamen, Anzeigenamen, Netzadressen, Gerätebezüge, Standortangaben aus der Anmeldung sowie Begründungstexte der Rollenaktivierungen. Der Dienst speichert diese Werte im Klartext |
| Austritt und Übertragbarkeit | Verzeichnisobjekte, Rollendefinitionen und Rollenzuweisungen sind über die Verzeichnisschnittstelle auslesbar und exportierbar. Das Modell der Vergabeebenen, die Aktivierungsbedingungen und die Föderation sind an den Dienst gebunden und erfordern einen eigenen Migrationspfad |

### 4.2 Kosten und Kapazität

| Kostentreiber | Bedeutung |
| --- | --- |
| Lizenzierung des Aktivierungsverfahrens | Die befristete Aktivierung privilegierter Rollen und die wiederkehrende Prüfung der Rollenverfügbarkeit setzen für jede beteiligte Person eine höherwertige Lizenz voraus. Erfasst sind dabei nicht nur die Personen mit aktivierbaren Rollen, sondern auch die Genehmiger und die Prüfenden |
| Lizenzierung der Zugriffsbedingungen | Die Zugriffsbedingungen des Mandanten setzen eine kostenpflichtige Lizenz voraus und sind kein Bestandteil der kostenfreien Stufe |
| Weitergehende Governance-Funktionen | Berechtigungspakete, Lebenszyklusabläufe und ein Teil der Prüffunktionen erfordern eine eigene Governance-Lizenz, die über die höherwertige Lizenz hinausgeht |
| Gastzugänge | Für Gastbenutzer gilt in den Governance-Funktionen eine Abrechnung nach monatlich aktiven Benutzern und damit ein anderes Modell als für eigene Mitarbeitende |
| Protokollvolumen | Anmelde- und Überwachungsprotokolle des Mandanten erzeugen in der Sicherheitsüberwachung ein eigenes Aufnahmevolumen, dessen Kostentreiber in Familie 13 Monitoring & Observability, Abschnitt 4 Weitere Serviceinformationen beschrieben sind |
| Technische Identitäten | Verwaltete Identitäten selbst werden nicht berechnet. Der Aufwand entsteht in der Pflege ihrer Rollenzuweisungen und der wiederkehrenden Prüfung |
| Fehlende Lizenzierung | Entfällt die Lizenzierung des Aktivierungsverfahrens, werden die aktivierbaren Zuweisungen entfernt. Das Modell verliert seine privilegierten Rollen, ohne dass die dauerhaften Rechte berührt werden |

## 5. Noch offene Produktfestlegungen

Vorbemerkung: Dieser Abschnitt hat zwei Teile. Zuerst stehen die Entscheidungen, ohne die der Brief IT-CT auf nicht abgestimmte Leistungen verpflichtet. Danach folgt der Abgleich mit dem Bestand.

Einordnung: Das Modell ist technisch solider gebaut, als die Papierlage vermuten lässt. Das Aktivierungsverfahren ist eingerichtet und mit Genehmigerkreisen, Begründungspflicht und begrenzten Aktivierungsdauern konfiguriert, die Notfallzugänge bestehen in der empfohlenen Form, die Zugriffsbedingungen erzwingen für privilegierte Konten ein phishing-resistentes Verfahren und sperren die veralteten Authentifizierungsverfahren, die Bereitstellungsidentitäten arbeiten passwortlos über Föderation mit getrennten Rechten, und die erforderliche Lizenzstufe ist vorhanden. Die Befunde liegen in vier Mustern. Erstens reicht die Abdeckung des Aktivierungsverfahrens nicht an den Bestand heran. Zweitens fehlt die vorgesehene Bedingung an der Rechtevergabeberechtigung durchgängig. Drittens weichen Papierlage und Umsetzung beim Fachrollen- und Gruppenmodell so weit voneinander ab, dass eine der beiden Seiten angeglichen werden muss. Viertens hängt die Hälfte der Anwendungsregistrierungen an Kennwörtern.

### 5.1 Zu entscheidende Festlegungen

| Entscheidung | Verbleibende Festlegung | Zuständig |
| --- | --- | --- |
| Betriebsmodell | Das Zuständigkeitsmodell aus Abschnitt 3.1 entscheiden, insbesondere die Abgrenzung zwischen IT-CT und dem zentralen Berechtigungsmanagement bei der Prüfung der Rollenverfügbarkeit. Die übrigen Abschnitte dieses Briefs sind auf dieses Modell hin formuliert | IT-CT |
| Schutzprofil | Die Einstufung aus Abschnitt 1.1 über die Schutzbedarfsfeststellung bestätigen. Zu klären ist insbesondere die Datenschutzklasse, weil der Dienst personenbezogene Daten aller Beschäftigten mit Plattformzugang führt | IT-CT |
| Abdeckung des Aktivierungsverfahrens | Entscheiden, welche dauerhaft wirksamen Zuweisungen in aktivierbare überführt werden und bis wann. Für Zuweisungen an technische Identitäten ist gesondert zu entscheiden, weil das Aktivierungsverfahren für sie nicht greift | IT-CT |
| Umsetzung des Fachrollenmodells | Entscheiden, ob das Fachrollenmodell aus Abschnitt 1.5 auf das im Mandanten umgesetzte Modell angeglichen wird oder umgekehrt. Alle übrigen Sollwerte zu Gruppen, Aktivierung und Vergabeebenen hängen an dieser Entscheidung | IT-CT |
| Zuordnung der Azure-Rollen | Die Zuordnung erstellen, die je Fachrolle und Vergabeebene die zugeordneten Azure-Rollen benennt. IAM-18 setzt sie als Grundlage der Bereitstellung voraus, und sie besteht noch nicht | IT-CT |
| Gruppennamensschema und Bereitstellungsweg | Zielschema und Bereitstellungsweg der Gruppen entscheiden, siehe IAM-16 und IAM-19. Bei Beibehaltung des Bestands ist das Konzept des Berechtigungsmanagements anzugleichen | IT-CT |
| Eigene Rollendefinitionen | Den Umgang mit den im Bestand tragenden eigenen Rollen entscheiden, je eigene Rolle einen Verantwortlichen benennen und die Pflege regeln. Der Grundsatz, ausschließlich Standardrollen zu verwenden, ist in dieser Form nicht haltbar und in IAM-23 entsprechend offener formuliert | IT-CT |
| Rollen für die Bereitstellungswege | Entscheiden, ob eigene Rollen für die Planungs- und die Anwendungsausführung eingeführt werden. Ohne sie wird die zusätzliche Berechtigung über Standardrollen mit größerem Umfang abgedeckt | IT-CT |
| Vergabe ausschließlich über Gruppen | Den Übergang auf die ausschließliche Vergabe über Gruppen nach IAM-14 entscheiden und terminieren | IT-CT |
| Aktivierungsbedingungen je Fachrolle und Umgebungsstufe | Den verbindlichen Satz je Fachrolle und Umgebungsstufe entscheiden, einschließlich der Mehrfaktorauthentifizierung als Aktivierungsauflage, der Genehmigungspflicht und der maximalen Dauer. Die beiden Tabellen in Abschnitt 1.6 sind der Vorschlag dazu | IT-CT |
| Verzeichnisrollen | Den Umfang der dauerhaft besetzten Verzeichnisrollen nach IAM-05 festlegen und je Rolle entscheiden, welche Anwendung sie benötigt | IT-CT |
| Zugelassene Authentifizierungsverfahren | Den Ausschluss von Kurznachricht und Telefonanruf als Faktor nach IAM-08 bestätigen und die Richtlinie der Authentifizierungsmethoden entsprechend setzen. Der heutige Stand war mit den Rechten der Erhebung nicht lesbar | IT-CT |
| Zugriffsbedingungen | Den Umgang mit den abgeschalteten herstellerseitig vorgeschlagenen Richtlinien entscheiden sowie die Frage, ob der wirksame Satz um Bedingungen an Sitzungsdauer und Anmeldehäufigkeit ergänzt wird | IT-CT |
| Bedingungsbasierte Einschränkungen | Entscheiden, für welche Rollen eine Bedingung zur Einschränkung des Zugriffs verbindlich wird. Für die Rechtevergaberolle ist die Bedingung in IAM-63 bereits gesetzt | IT-CT |
| Ausnahmen vom Änderungsweg | Entscheiden, welche Fachrollen nach IAM-42 dauerhaft wirksam bleiben dürfen. Betroffen sind insbesondere die Rollen für die technische Wiederherstellung, für die Familie 01 Storage Services, Abschnitt 1 Sollkatalog – Zielkonfiguration heute eine dauerhaft wirksame Rolle ohne Aktivierung vorsieht. Entweder trägt dieser Brief die Ausnahme oder der dortige Sollwert wird angeglichen | IT-CT |
| Identitätsform für Ressourcen | Die Entscheidungsregel aus IAM-47 bestätigen und entscheiden, ob die vom Dienst selbst erzeugte Identität zulässig bleibt. Davon hängt ab, ob der Bestand an benutzerseitig zugewiesenen Identitäten reduziert wird | IT-CT |
| Benennung und Ablage technischer Identitäten | Das Namens- und Ablageschema nach IAM-50 verbindlich festlegen und gegen den Bestand abgleichen | IT-CT |
| Prüfung der Rechte technischer Identitäten | Turnus, prüfende Stelle, Nachweisform und den Umgang mit Identitäten ohne erkennbaren Verwendungszweck nach IAM-54 festlegen | IT-CT |
| Anmeldemittel der Anwendungsregistrierungen | Die Anwendungsverwaltungsrichtlinie des Mandanten nach IAM-70 setzen, die das Hinzufügen eines Kennworts unterbindet und die Laufzeit eines Zertifikats begrenzt. Dazu die Frist für die Umstellung des Bestands und den Rotationsturnus für die Übergangszeit entscheiden | IT-CT |
| Verzeichnisberechtigungen der Anwendungen | Das Freigabeverfahren nach IAM-74 einrichten und den Bestand einmalig gegen den Verwendungszweck prüfen | IT-CT |
| Zuordnung der Dienstprinzipale | Das Verfahren festlegen, mit dem ein Dienstprinzipal einem Verwendungszweck zugeordnet wird | IT-CT |
| Vergabeebene der vorkonfigurierten Einzelressourcen | Entscheiden, ob die Benennung der zugehörigen Verwaltungsgruppe angeglichen und ihre Einordnung in der Hierarchie belassen wird, und das Konzept auf das Ergebnis anpassen | IT-CT |
| Vergabeebene dekommissionierter Umgebungen | Die Vorgabe entscheiden, dass diese Ebene ausschließlich dem Rückbau dient und nicht als Ablage für noch nicht zugeordnete Umgebungen | IT-CT |
| Gastzugänge | Entscheiden, ob Gastkonten für die Azure-Plattform angeboten werden. Bei Bejahung sind Einladungsweg, Genehmigung, Befristung und Abrechnungsmodell festzulegen, bei Ablehnung ist der Bestand zu bereinigen | IT-CT |
| Nachweis der Rechtelage | Ein Nachweisverfahren erstellen, das die effektiven Rechte einschließlich der Vererbung je Vergabeebene ausweist. Eine Zuweisung auf einer höheren Ebene hebt jede Begrenzung darunter auf, und die Wirkung ist aus der Liste der Zuweisungen allein nicht ablesbar | IT-CT |
| Nachweis der Föderationsbindung | Das Verfahren festlegen, mit dem die Bindung der Bereitstellungsidentitäten an Repository und Ausführungsumgebung gemessen und berichtet wird. Über das Ressourceninventar ist diese Bindung nicht auswertbar | IT-CT |
| Rezertifizierungsturnus | Den Turnus der Rezertifizierung im OIM nach IAM-22 und den Turnus der Prüfung der Rollenverfügbarkeit in Azure nach IAM-35 festlegen und aufeinander abstimmen, einschließlich der Behandlung eines nicht bestätigten Rechts und der Mitwirkung des Berechtigungsmanagements | IT-CT |
| Alarmregeln der Identitätsebene | Der Katalog der Signale steht in Abschnitt 1.11 und ist entschieden. Festzulegen bleiben die Empfängergruppe je Regelgruppe und die Handlungsanweisung je Signal. Die Regeln sind anschließend über den zentralen Bereitstellungsweg einzurichten | IT-CT |
| Zustellweg für die dringenden Signale | Neun Signale der Identitätsebene verlangen die Empfängerklasse Sofortreaktion oder Bereitschaft und damit einen Zustellweg mit Quittierung. Dieser Weg wird in Familie 13 Monitoring & Observability, Abschnitt 1 Sollkatalog – Zielkonfiguration bereitgestellt und ist dort offen. Solange die Aktionsgruppen allein über ein Postfach zustellen, ist der Reaktionsweg dieser Signale nicht herstellbar | IT-CT |
| Bereitschaft | Bereitschaftszeiten und Eskalationswege für die Alarme der Identitätsebene festlegen, insbesondere für die Anmeldung eines Notfallkontos und für die Zuweisung einer privilegierten Verzeichnisrolle außerhalb des Aktivierungsverfahrens | IT-CT |
| Abgrenzung zur Detektion | Die Arbeitsteilung mit SO-SEC verbindlich ausformen, insbesondere welche Identitätsquellen als Detektionsquelle angebunden werden und wer die Aufbewahrung der zugehörigen Tabellen festlegt. Das Ergebnis gehört nach Familie 16 Security Services, Abschnitt 3 Zuständigkeiten und Beiträge | IT-CT |
| Durchsetzungsort je Sollwert | Für jeden Sollwert festlegen, ob er über ein Repository, über eine zentrale Leitplanke, über eine Konfiguration des Mandanten, über die Anwendungsverwaltungsrichtlinie, über ein Verfahren oder derzeit nicht durchgesetzt wird, siehe Anhang. Ein Sollwert ohne benannten Durchsetzungsort ist eine Absicht und keine Kontrolle | IT-CT |
| Anbindung der Klassifizierung | Die Klassifizierung aus IAM-51 an die Schutzbedarfsfeststellung anbinden und festlegen, welches Schema gilt. Als Steuerungsgröße für die Vergabeebenen ist die Klassifizierung derzeit nicht nutzbar | IT-CT |
| Erhebung des Mandanten nachziehen | Die Erhebung des Mandanten auf den Stand der Ressourcenerhebung ziehen. Der Abruf der befristeten und verfügbaren Zuweisungen privilegierter Rollen wurde abgelehnt, weil dem erhebenden Konto die Berechtigungsbereiche für die Rollenverwaltung fehlen. Ohne sie bleibt offen, ob die Verzeichnisrollen demselben Aktivierungsverfahren unterliegen wie die Azure-Rollen | IT-CT |
| Ungenutzte verwaltete Identitäten | Den Umgang mit Identitäten ohne erkennbaren Gebrauch entscheiden, einschließlich der Frage, ab welcher Beobachtungsdauer eine Identität als ungenutzt gilt und wer sie entfernt | IT-CT |
| Erkennbarkeit der Bindung über produktspezifische Mechanismen | Ein Verfahren festlegen, das die Bindung einer Identität auch dort erkennt, wo sie nicht über das Ressourceninventar sichtbar ist, etwa über einen Zugriffsconnector. Ohne dieses Verfahren bleibt jede Aussage über eine ungenutzte Identität vorläufig | IT-CT |

### 5.2 Abgleich mit dem Bestand

Dieser Abschnitt trägt zwei Stichtage, und jede Tabelle benennt ihren eigenen. Die Azure-Ressourcenebene ist zum 07.12.2026 erhoben, über sechs Abfragen des Ressourceninventars gegen die Tabellen für Autorisierungsobjekte und für Ressourcen, mit vollständiger Seitenfolge. Erfasst sind 2627 Rollenzuweisungen, 1065 Rollendefinitionen, die Verweigerungszuweisungen und 289 benutzerzugewiesene verwaltete Identitäten. Jede Abfrage ist vollständig, die Zahl der gelieferten Datensätze entspricht der Gesamtzahl und es verbleibt keine Fortsetzungsmarke. Ein Abonnement ist gegen die Verwaltungsschnittstelle kontrolliert, die dort gemeldeten 36 Zuweisungen stimmen mit der Auswertung überein.

Der Mandant selbst ist zum 04.12.2026 erhoben, über die Verzeichnisschnittstelle. Erfasst sind die aktivierbaren Zuweisungen samt Aktivierungsrichtlinien, die dauerhaft besetzten Verzeichnisrollen, die Zugriffsbedingungen, die Gruppen, die Anwendungsregistrierungen und Dienstprinzipale samt Anmeldemitteln, die Gastkonten, der Lizenzbestand und die Vertrauensstellungen. Diese Gegenstände sind in der Erhebung vom 07.12.2026 nicht enthalten, weil sie über das Ressourceninventar nicht erreichbar sind.

#### Rollenvergabe und technische Identitäten, Stichtag 07.12.2026

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| Bestandsumfang der Rollenzuweisungen | 2627 Zuweisungen. Nach Hauptkontotyp 2069 an einen Dienstprinzipal, 289 an eine Gruppe und 269 unmittelbar an ein Benutzerkonto. Das Feld ist bei allen 2627 belegt | Den Übergang auf die Vergabe über Gruppen nach IAM-14 terminieren. Jede zehnte Zuweisung verstößt heute gegen diesen Sollwert |
| Geltungsebene der Zuweisungen | 1494 Zuweisungen greifen auf Abonnementebene, 815 auf eine einzelne Ressource, 213 auf eine Verwaltungsgruppe und 105 auf eine Ressourcengruppe | Den Sollwert der niedrigsten Vergabeebene nach IAM-25 gegen diesen Bestand stellen. Nur knapp ein Drittel ist auf eine einzelne Ressource begrenzt |
| Umfang privilegierter Rechte | 111 Zuweisungen der Rolle mit Vollzugriff und 89 der Rolle mit Mitwirkungsrechten, zusammen 200. Von den 111 greifen 108 auf Verwaltungsgruppen- oder Abonnementebene, davon 90 an einen Dienstprinzipal und 18 an ein Benutzerkonto | Je Zuweisung über die Überführung in eine aktivierbare Zuweisung entscheiden, siehe Abschnitt 5.1 |
| Auflösbarkeit der Zuweisungen | Jede der 2627 Zuweisungen ließ sich einer Rollendefinition zuordnen, keine blieb unaufgelöst | Keine Maßnahme |
| Eigene Rollendefinitionen | 1065 Rollendefinitionen, davon 1044 eingebaute und 21 eigene. Jede der 21 eigenen liegt genau einmal vor und ist nicht je Abonnement dupliziert. 130 Zuweisungen setzen eine eigene Rolle ein | Je eigene Rolle einen Verantwortlichen benennen und die Pflege regeln, siehe Abschnitt 5.1 |
| Verweigerungszuweisungen | Es besteht keine Verweigerungszuweisung im erfassten Bestand | Entscheiden, ob dieses Mittel für einzelne Schutzziele eingesetzt wird |
| Bestandsumfang der verwalteten Identitäten | 289 benutzerzugewiesene Identitäten über 44 Abonnements und 130 Ressourcengruppen. Die am stärksten belegte Ressourcengruppe trägt 13 | Die Entscheidungsregel aus IAM-47 gegen den Bestand anwenden, siehe Abschnitt 5.1 |
| Benennung der verwalteten Identitäten | 250 der 289 folgen dem Namensschema der Plattform. 33 sind durch einen Dienst selbst erzeugt, 2 tragen ein abweichendes Präfix und 4 tragen einen von einem Analysedienst vergebenen Namen | Das Schema nach IAM-50 festlegen und entscheiden, ob die dienstseitig erzeugte Identität zulässig bleibt |
| Kennzeichnung der verwalteten Identitäten | Alle 289 Identitäten tragen die Kennzeichnung für Team und Workload. Keine ist ohne Kennzeichnung | Keine Maßnahme an diesen beiden Merkmalen. Die übrigen Merkmale aus IAM-51 sind nicht erhoben |
| Gebrauch der verwalteten Identitäten | 257 der 289 tragen mindestens eine Rollenzuweisung, 75 sind von einer anderen Ressource als zugewiesene Identität benannt. Zusammen ergibt sich für 283 ein erkennbarer Gebrauch | Keine Maßnahme am Verfahren |
| Identitäten ohne erkennbaren Gebrauch | 6 Identitäten tragen weder eine Rollenzuweisung noch einen Verweis von einer anderen Ressource. Bei 4 davon kann der Dienst sie über einen eigenen Connector nutzen, ohne dass dies im Inventar sichtbar wird, weshalb der Befund dort schwächer zu lesen ist. Bei 2 mit sprechendem Namen besteht kein Merkmal einer dienstseitig erzeugten Identität | Die 2 belastbaren Fälle klären und entfernen. Für die 4 übrigen den Bindungsweg prüfen, siehe Abschnitt 5.1 |

#### Mandant, Konten und Authentifizierung, Stichtag 04.12.2026

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| Lizenzierung | Der Mandant führt eine Lizenz, die die für das Aktivierungsverfahren erforderliche Stufe einschließt, mit 1475 vorhandenen und 1421 zugewiesenen Einheiten | Keine Maßnahme |
| Notfallzugänge | Genau zwei ausschließlich in der Cloud geführte Konten tragen die höchste Verzeichnisrolle dauerhaft. Das entspricht IAM-06 | Verwahrung, Nutzung und Erprobung nach der Arbeitsanweisung nachweisen |
| Zugriffsbedingungen | 18 Richtlinien bestehen, 14 davon aktiv. Die vier abgeschalteten sind herstellerseitig vorgeschlagene Richtlinien, darunter zwei zur Mehrfaktorauthentifizierung | Über die vier abgeschalteten Richtlinien entscheiden, siehe Abschnitt 5.1 |
| Veraltete Authentifizierungsverfahren | Die Richtlinie zur Sperrung veralteter Authentifizierungsverfahren ist aktiv und blockiert die Altprotokolle | Keine Maßnahme, der Bestand entspricht IAM-10 |
| Authentifizierungsstärke | Für privilegierte Konten und für die Administrationskonten der Plattform erzwingen eigene Richtlinien ein phishing-resistentes Verfahren und beschränken den Zugriff auf das Unternehmensnetz | Keine Maßnahme, der Bestand entspricht IAM-09 und IAM-10 |
| Verzeichnisrollen | 35 dauerhafte Mitgliedschaften über 12 Rollen, überwiegend von Dienstprinzipalen, darunter je 6 Mitgliedschaften in den beiden Rollen für die Anwendungs- und die Gruppenverwaltung | Für diese beiden Rollen prüfen, welche Anwendung sie benötigt, weil sie auf das Berechtigungsmodell zurückwirken |
| Gastkonten | Vier eingeladene Gastkonten, von denen drei die Einladung nicht angenommen haben | Über Gastzugänge entscheiden, siehe Abschnitt 5.1 |
| Aktivierbare Zuweisungen auf Verzeichnisrollen | Nicht belegt, zu prüfen. Der Abruf wurde abgelehnt, weil dem erhebenden Konto die Berechtigungsbereiche für die Rollenverwaltung fehlen | Mit den dafür nötigen Rollen nachziehen, siehe Abschnitt 5.1 |
| Richtlinie der Authentifizierungsmethoden | Nicht belegt, zu prüfen. Die Richtlinie und die Definitionen der Authentifizierungsstärken waren mit den Rechten der Erhebung nicht lesbar | Ebenso nachziehen. Ohne sie ist IAM-08 nicht nachweisbar |

#### Aktivierung privilegierter Rollen, Stichtag 04.12.2026

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| Abdeckung des Aktivierungsverfahrens | 22 aktivierbare Zuweisungen gegenüber 2432 dauerhaft wirksamen. Keine der dauerhaften Zuweisungen ist befristet | Die Überführung entscheiden, siehe Abschnitt 5.1. IAM-29 und IAM-30 sind im Bestand nicht erfüllt |
| Empfänger der aktivierbaren Zuweisungen | Die aktivierbaren Zuweisungen gehen durchgängig an Gruppen | Keine Maßnahme, das ist der Zielzustand |
| Aktivierungsauflagen | Bei 9 der 22 aktivierbaren Zuweisungen ist die Mehrfaktorauthentifizierung nicht als Aktivierungsauflage gesetzt, darunter bei der Rolle mit Vollzugriff auf der Wurzel der Ressourcenhierarchie. Dort wird allein eine Begründung verlangt | Die Auflage nach IAM-31 durchgängig setzen. Die Zugriffsbedingungen erzwingen die starke Authentifizierung bereits bei der Anmeldung |
| Einheitlichkeit der Bedingungen | Eine eigene Rolle verlangt auf vier Verwaltungsgruppen eine Genehmigung, auf einer fünften nicht. Die maximale Aktivierungsdauer derselben Rolle schwankt zwischen zwei und acht Stunden | Einen verbindlichen Satz je Fachrolle und Umgebungsstufe setzen, siehe Abschnitt 5.1. IAM-33 ist nicht erfüllt |
| Selbstgenehmigung | Bei einer eigenen Rolle auf einer Verwaltungsgruppe ist die Genehmigergruppe die Rollengruppe selbst, womit die Mitglieder ihre eigene Aktivierung genehmigen. Alle übrigen Rollen tragen eine eigene Genehmigergruppe | Die Genehmigergruppe korrigieren. Der Befund widerspricht IAM-32 und der Trennung von Antrag und Genehmigung in Abschnitt 6 |
| Begrenzung der Rechtevergabe | 33 Zuweisungen der Rolle, die zur Rechtevergabe berechtigt, davon 25 auf Abonnementebene. Keine dieser 33 Zuweisungen trägt eine Bedingung | Die Bedingung aus IAM-63 an allen 33 Zuweisungen setzen und ihre Wirksamkeit nachweisen. Ohne sie kann ein Bereitstellungsweg eines Workloads Rechte auch an Personen und in privilegierten Rollen vergeben. Das ist der wirkungsvollste Einzelpunkt dieses Abschnitts, weil er allein durch eine Ergänzung an bestehenden Zuweisungen zu lösen ist |
| Bedingungsbasierte Einschränkungen | 50 von 2629 damals erfassten Zuweisungen tragen eine Bedingung, und keine davon liegt auf einer Rolle mit Rechtevergabeberechtigung | Den verbindlichen Umfang entscheiden, siehe Abschnitt 5.1 |
| Fachrollenmodell | Das Fachrollenmodell aus Abschnitt 1.5 ist nicht umgesetzt. Im Mandanten bestehen vier eigene Rollenarten je Workload sowie vier eingebaute Rollen auf den oberen Ebenen | Eine der beiden Seiten angleichen, siehe Abschnitt 5.1 |
| Rollen für die Bereitstellungswege | Eigene Rollen für die Planungs- und die Anwendungsausführung bestehen nicht | Über die Einführung entscheiden, siehe Abschnitt 5.1 |
| Momentaufnahme der Aktivierungen | Zum Zeitpunkt der Erhebung war keine Rolle aktiviert. Eine Aktivierung besteht nur für die Dauer ihrer Gültigkeit, weshalb diese Zahl keine Aussage über die Nutzung trägt | Die Aktivierungen über einen Zeitraum auswerten, siehe IAM-82 |

#### Gruppen und Bereitstellungsweg, Stichtag 04.12.2026

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| Namensschema | Keine einzige Gruppe trägt das im Konzept vorgesehene Präfix. 1064 Gruppen folgen einem abweichenden, in sich einheitlichen Muster | Zielschema entscheiden, siehe Abschnitt 5.1. IAM-19 ist nicht erfüllt |
| Bereitstellungsweg | Von den 1064 Gruppen sind 1035 aus dem Verzeichnis synchronisiert und nur 29 rein in der Cloud geführt. IAM-16 und das Konzept verlangen den Weg aus dem OIM ohne Umweg über das Verzeichnis | Den Zielweg entscheiden und bei Beibehaltung des Bestands das Konzept angleichen, siehe Abschnitt 5.1 |

#### Bereitstellungsidentitäten und Föderation, Stichtag 04.12.2026

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| Föderation | 254 Vertrauensstellungen bestehen. Die Bereitstellungsidentitäten arbeiten passwortlos | Keine Maßnahme am Verfahren, der Bestand entspricht IAM-56 |
| Zweigbindung mit Rechtevergabe | Eine Bereitstellungsidentität einer Testumgebung trägt eine Vertrauensstellung auf einen Zweig statt auf eine Ausführungsumgebung. Sie hält die Rolle zur Rechtevergabe ohne Bedingung, eine Datenbesitzerrolle und eine eigene Rolle auf dem Testabonnement sowie ein Recht im Produktionsabonnement desselben Workloads | Die Bindung nach IAM-59 auf eine Ausführungsumgebung umstellen. Heute erreicht ein Lauf auf einem beliebigen Zweig eine Identität, die Rechte vergeben kann, ohne die Schutzregeln der Ausführungsumgebung zu durchlaufen. Das ist der schwerwiegendste Einzelbefund |
| Weitere Abweichungen der Bindung | Eine zweite Identität trägt ausschließlich eine Zweigbindung. Die lesende Identität der Wurzel trägt zusätzlich die schreibende Ausführungsumgebung | Beide Bindungen nach IAM-59 und IAM-60 korrigieren. Die zweite wirkt in der ungefährlichen Richtung, hebt aber die Trennung auf |
| Vollständigkeit der Identitätspaare | Für 51 von 66 Namensstämmen besteht ein Paar aus lesender und schreibender Identität. Bei 14 Stämmen fehlt die lesende, bei einem die schreibende | Entscheiden, ob das Paar nach IAM-55 verbindlich wird, und die 15 Abweichungen behandeln |
| Rechteverteilung in den Bereitstellungswegen | Geprüft und bestätigt. Die lesenden Identitäten tragen durchgängig lesende Rollen, die schreibenden die verwaltenden Rollen einschließlich der Rolle zur Rechtevergabe | Keine Maßnahme an der Konfiguration. Die im Repository-Stand vom 01.12.2026 beschriebene gegenläufige Verteilung ist ein Fehler in der Moduldokumentation und dort zu korrigieren |

#### Vergabeebenen und Klassifizierung, Stichtag 04.12.2026

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| Vergabeebene der vorkonfigurierten Einzelressourcen | Die Ebene besteht. Eine Verwaltungsgruppe trägt den vorgesehenen Anzeigenamen, ihr technischer Name lautet abweichend davon, und sie liegt unterhalb der Landezonenebene statt als eigener Zweig | Benennung und Einordnung entscheiden, siehe Abschnitt 5.1 |
| Vergabeebene dekommissionierter Umgebungen | Die Ebene besteht und ist gegenüber dem Vorjahresstand bereinigt. Sie trägt ein Kind, die zuvor dort geführten produktionsnah benannten Abonnements sind nicht mehr vorhanden | Prüfen, ob Richtlinienzuweisungen weiterhin ausschließend auf eine Verwaltungsgruppe verweisen, die in der Hierarchie nicht existiert |
| Klassifizierung der Umgebungen | 827 von 889 Ressourcengruppen tragen in der Klassifizierung einen Platzhalter, nur 62 einen inhaltlichen Wert | Die Anbindung an die Schutzbedarfsfeststellung herstellen, siehe Abschnitt 5.1. Als Steuerungsgröße ist die Klassifizierung derzeit nicht nutzbar |

#### Anwendungsregistrierungen und Schnittstellenidentitäten, Stichtag 04.12.2026

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| Anmeldemittel | Von 250 Anwendungsregistrierungen tragen 125 mindestens ein Kennwort, insgesamt 135 Kennwörter. Nur 9 arbeiten mit einem Zertifikat, keine mit beidem. Zusätzlich tragen 55 der 1246 anwendungsbezogenen Dienstprinzipale ein eigenes Kennwort | Die Anwendungsverwaltungsrichtlinie nach IAM-70 setzen und den Übergang terminieren. IAM-69 ist bei der Hälfte des Bestands nicht erfüllt |
| Ablauf der Anmeldemittel | Zwei Registrierungen tragen ein abgelaufenes Anmeldemittel, sieben weitere Objekte ein innerhalb von 60 Tagen ablaufendes | Die Überwachung nach IAM-75 einrichten und für die abgelaufenen Registrierungen klären, ob sie noch benötigt werden |
| Verzeichnisberechtigungen | 86 Registrierungen tragen Berechtigungen auf die Verzeichnisschnittstelle, einzelne davon mehr als zehn Anwendungsrechte | Das Freigabeverfahren nach IAM-74 einrichten und den Bestand einmalig prüfen |
| Dienstprinzipale ohne Anmeldemittel | Von den 1246 anwendungsbezogenen Dienstprinzipalen tragen 1190 kein eigenes Anmeldemittel, was für eine Nutzung über Föderation oder ausschließlich als Zielobjekt spricht | Je Objekt bestätigen und das Zuordnungsverfahren festlegen, siehe Abschnitt 5.1 |

#### Alarmierung, Stichtag 07.12.2026

| Prüfpunkt | Befund | Zu veranlassen |
| --- | --- | --- |
| Alarmregeln der Identitätsebene | Nicht belegt, zu prüfen. Die Erhebung der Protokollablage erfasst 102 abfragebasierte Regeln und 65 Metrikalarme, aber keine Zuordnung zu den Signalen aus Abschnitt 1.11 | Den Bestand je Signal erheben und die fehlenden Regeln einrichten, siehe Abschnitt 5.1 |
| Zustellweg | Von 170 Empfängereinträgen über die Aktionsgruppen der Plattform sind 148 ein unmittelbar hinterlegtes Postfach und 22 ein Postfach über Rollenmitglieder. Kurznachricht, Sprachanruf, Webhook, mobile Benachrichtigung, Ticketanbindung, Automatisierung und Ereignisstrom sind nirgends konfiguriert | Gemeinsam mit Familie 13 Monitoring & Observability, Abschnitt 5 Noch offene Produktfestlegungen entscheiden. Bis dahin ist der Reaktionsweg der neun dringenden Signale nicht herstellbar |

Einordnung: Zwei Befundgruppen wiegen am schwersten. Erstens ist die Bindung einer Bereitstellungsidentität mit Rechtevergabeberechtigung an einen Zweig statt an eine Ausführungsumgebung gesetzt, und zugleich trägt keine der 33 Zuweisungen dieser Rolle die vorgesehene Bedingung. Beide Befunde wirken zusammen und erlauben heute die Vergabe von Rechten über den vorgesehenen Kreis hinaus. Zweitens erreicht das Aktivierungsverfahren 22 von 2454 Zuweisungen, womit der tragende Gedanke des Modells im Bestand nicht wirksam ist. Beide Gruppen betreffen die Wirksamkeit und nicht die Vollständigkeit der Konfiguration.

## 6. Verfahrensbezogene Vorgaben

| Thema | Vorgabe |
| --- | --- |
| Abweichungen vom Rollenmodell | Ein über den Standardsatz hinausgehendes Recht wird mit IT-CT abgestimmt, mit Aufgabenbezug begründet und festgehalten |
| Anlass privilegierter Aktivierungen | Jede Aktivierung einer verändernden Fachrolle erhält einen festgehaltenen Anlass und einen benannten Genehmiger. Der Genehmiger ist von der anfordernden Person verschieden |
| Dokumentation manueller Änderungen | Ein verändernder interaktiver Zugriff auf eine produktive Ressource wird mit Anlass, verwendeter Berechtigung und anschließender Nachführung in die versionierte Konfiguration festgehalten |
| Befristung von Abweichungen | Jede Abweichung von einem Sollwert dieses Briefs trägt eine Begründung, einen Genehmiger, eine Frist und einen Behebungsplan. Eine Abweichung ohne Frist gilt als nicht genehmigt |
| Wiederkehrende Rechtebewertung | Die effektiven Rechte einschließlich der Vererbung werden in festem Turnus bewertet und nicht nur bei der Einrichtung einer Umgebung |
| Trennung von Antrag und Genehmigung | Die Stelle, die ein Recht beantragt, genehmigt es nicht. Das gilt auch für die Rechteausstattung der Bereitstellungsidentitäten über den Pull Request |
| Unabhängigkeit der Überwachung | Die auswertende Stelle ist von der überwachten Stelle organisatorisch unabhängig. Das steht in Spannung dazu, dass IT-CT das Rollenmodell betreibt und zugleich die weitreichenden Rechte auf dem Mandanten hält, und ist bei der Festlegung der Genehmigerkreise zu berücksichtigen |
| Austritt und Aufgabenwechsel | Beim Austritt oder Aufgabenwechsel einer Person werden die Mitgliedschaften über das OIM entzogen. Zusätzlich werden die auf diese Person unmittelbar vergebenen Rechte und die ihr zugeordneten Administrationskonten geprüft und entfernt |
| Verantwortliche technischer Identitäten | Jede technische Identität und jede Anwendungsregistrierung trägt einen benannten Verantwortlichen. Eine Identität ohne Verantwortlichen wird nicht weiterbetrieben |
| Erprobung der Notfallzugänge | Die Nutzbarkeit der Notfallzugänge wird in festem Turnus erprobt und das Ergebnis festgehalten |
| Umgang mit personenbezogenen Daten | Erhebungen im Mandanten und Auswertungen der Anmeldeprotokolle verarbeiten personenbezogene Daten. Umfang, Zweck und Aufbewahrung werden vorab bestimmt und festgehalten, und die Information der betroffenen Personen erfolgt über die zentralen Verfahren |
| Vollständigkeitsnachweis | Der Nachweis über die tatsächliche Rechtelage wird aus einer Messung des Bestands geführt und nicht aus der Existenz des Rollenmodells oder der Zuweisung einer Richtlinie |
| Störungsbearbeitung | Eine Störung der Identitätsebene wird über das zentrale Störungsverfahren erfasst und bearbeitet. Die Einordnung der Auswirkung richtet sich nach der bankweit geführten Stufung |
| Änderungen | Eine Änderung am Rollenmodell, an den Aktivierungsbedingungen, an den Zugriffsbedingungen oder an der Anwendungsverwaltungsrichtlinie läuft über das zentrale Änderungsverfahren |
| Notfall | Der Ausfall der Authentifizierung ist im Notfallkonzept jedes IT-Service als Abhängigkeit zu führen, weil ohne sie kein Dienst der Plattform nutzbar ist |

## Anhang: Technische Umsetzungsorte

Dieser Anhang ordnet die Sollwerte der Stelle zu, an der sie technisch umgesetzt werden. Er richtet sich an IT-CT und belegt keinen Ist-Stand.

| Repository | Aufgabe im Zielmodell |
| --- | --- |
| `lz-entra-id` | Zugriffsbedingungen, Authentifizierungsstärken und die Rollenkonfiguration des Aktivierungsverfahrens im Mandanten |
| `terraform-azurerm-pim` | Standardsatz der Aktivierungsrichtlinien je Rolle und die aktivierbaren Zuweisungen je Vergabeebene |
| `terraform-azurerm-rbac` | Rollenzuweisungen einschließlich der Bedingung zur Begrenzung der Rechtevergabe |
| `terraform-azurerm-managed-identities` | Verwaltete Identitäten samt Rollenzuweisungen und Vertrauensstellungen |
| `lz-bootstrap` | Die beiden Bereitstellungsidentitäten der Wurzel und ihre Rollenzuweisungen auf Mandantenebene, einmalig und außerhalb des laufenden Bereitstellungswegs |
| `lz-caf-core` | Zentrale Leitplanken der Governance einschließlich der Freigabe der Ressourcentypen |
| `lz-subscriptions` | Die Abonnements und damit die Vergabeebenen der Workloads |
| `lz-workloads` | Auslösen der Bereitstellung im Workload-Onboarding einschließlich Umgebungsstufe und Standort |
| `lz-github-repos`, `terraform-github-repository` | Die Ausführungsumgebungen der Repositories und ihre Schutzregeln, auf die die Vertrauensstellungen binden |
| `k8s-identities` | Identitäten, Rollenzuweisungen und Gruppen der Kubernetes-Plattform |
| Die Repositories der Anwendungsregistrierungen der Kubernetes-Werkzeuge | Je Werkzeug eine Anwendungsregistrierung samt Anmeldemittel |

Für jeden Sollwert dieses Briefs, der nicht in einem dieser Repositories durchgesetzt wird, ist festzulegen, ob er über eine zentrale Leitplanke, über eine Konfiguration des Mandanten, über die Anwendungsverwaltungsrichtlinie, über ein Verfahren oder derzeit überhaupt nicht durchgesetzt wird. Ein Sollwert ohne benannten Durchsetzungsort ist eine Absicht und keine Kontrolle.

Repository-Stand: 01.12.2026.

## Nach dem Einfügen in Confluence zu setzende Makros

| Nr. | Makro-Typ | Platzierung, Überschrift im Dokument | Parameter oder Text | Quelle im Markdown |
| --- | --- | --- | --- | --- |
| 1 | Inhaltsverzeichnis | vor 1. Sollkatalog – Zielkonfiguration | Mindeststufe 2, Höchststufe 2, kein Gliederungsformat | — |
