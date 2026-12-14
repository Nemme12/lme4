# Azure User-assigned Managed Identities – Service Steckbrief

*DZ HYP | Fassung 0.5 | Technisch ausgearbeitetes Muster (nicht freigegeben) gemäß Zielmodell V9.0 | 14.12.2026*

| Merkmal | Beschreibung |
| --- | --- |
| Dienst | Azure User-assigned Managed Identities (UAMI), Katalogposition 17 |
| Service Owner | IT-CT (Vorschlag) |
| Standard | Ein gemeinsamer Standard für technische Azure-Identitäten einschließlich der vorgesehenen Föderationsmuster |
| Bereitstellung | Vorgesehener Terraform- und GitHub-Bereitstellungspfad |
| Dokumentstatus | Technisch ausgearbeitetes Muster, zur fachlichen Prüfung |
| Freigabestatus | CCoE-Freigabe nicht belegt |

Dieses Muster zeigt die spätere Vertiefungsstufe nach Stakeholder-Abstimmung. Es ist eine Referenz, kein zweiter führender Service Steckbrief. Die fachlichen Sollwerte und historischen Kennungen wurden aus dem vorhandenen UAMI-Muster V4 übernommen. Die darin referenzierten Altquellen und Herstellerangaben sind vor Übernahme in den führenden Bestand erneut zu bestätigen. Eine neue Live-Erhebung oder vollständige DOXIS-Prüfung erfolgte nicht.

Alle nachfolgenden Sollwerte, Durchsetzungsmechanismen und Zuständigkeiten sind Vorschläge für den Zielstandard, keine Aussage über den aktuellen Ressourcenbestand oder bereits freigegebene Leistungen. Control-Zuordnungen basieren auf dem Arbeitsstand vom 21.10.2026 und sind vor Freigabe gegen den führenden Cloud-Control-Katalog zu bestätigen. Das bisherige UAMI-Muster V4 führt die UAMI-relevanten Vorgaben aus dem Servicebrief 15 Identity & Access Services (Fassung 3.0 vom 09.12.2026, insbesondere Abschnitte 1.8, 1.9, 1.11, 1.12 und 3.2–3.3) als fachliche Migrationsgrundlage. Die Originalfassung ist für diese Fortschreibung nicht erneut vollständig geprüft worden. Die dort enthaltenen Entwürfe werden nicht als bereits beschlossene Bankstandards ausgegeben.

## 1. Leistungsbeschreibung und Geltungsbereich

Der Dienst stellt eigenständig verwaltbare technische Identitäten für die Authentifizierung von Azure-Ressourcen und föderierten Workloads bereit. Microsoft verwaltet die zugrunde liegenden Anmeldedaten. Die Identität kann unabhängig von einer konkreten nutzenden Ressource angelegt und berechtigt werden. Berechtigungen müssen explizit am jeweiligen Ziel erteilt werden.

Der Standard umfasst die Identitätsressource, ihre Zuordnungen, Zielberechtigungen und Federated Identity Credentials. Direkte Nutzung durch unterstützte Azure-Ressourcen sowie GitHub-OIDC und AKS Workload Identity werden als technische Anwendungsfälle desselben Standards behandelt, nicht als getrennte Freigabeprofile. Weitere Föderationsmuster sind nicht Bestandteil dieses Entwurfs. UAMI ist insbesondere vorgesehen, wenn eine Identität vor der nutzenden Ressource berechtigt werden muss oder mehrere Ressourcen innerhalb derselben begründeten Vertrauensgrenze dieselben Rechte benötigen. Die dienstübergreifende Auswahl zwischen UAMI, System-assigned Managed Identity und App Registration wird im IAM-Kapitel geführt.

System-assigned Managed Identities werden im konsumierenden Dienst geregelt. Allgemeine Entra-Tenant-Konfiguration, klassische App Registrations, bankweite Identitätsprozesse und fachliche Datenzugriffsentscheidungen sind nicht Bestandteil dieses Dienstes.

| Querschnittsfunktion | Dienstspezifische Konkretisierung |
| --- | --- |
| Identity & Access Management | Identitätsisolation, Zuordnung, Berechtigungsumfang und Föderation |
| Monitoring & Observability | Identitätsbezogene Änderungs-, Anmelde- und Nutzungsinformationen |
| Networking & Connectivity | Kein eigener Private Endpoint oder VNet für die UAMI. Tokenpfad und Erreichbarkeit der Zielressourcen werden beim konsumierenden Dienst berücksichtigt. |
| Backup & Recovery | Reproduzierbare Wiederbereitstellung der Identität, ihrer Rollen und Vertrauensbeziehungen |

Die einschlägigen Anforderungen des Plattformkonzepts gelten zusätzlich. Die zentralen Vorgaben werden hier nicht wiederholt. Verweise auf konkrete Kapitelanker sind nach deren Festlegung zu ergänzen.

## 2. Technischer Sollkatalog

Die Spalte Durchsetzung beschreibt den vorgesehenen Mechanismus. Ein Nachweis ist die erwartete Prüfung, nicht ein bereits erbrachter Beleg. Die Schutzzielbeiträge T (Vertraulichkeit), I (Integrität), A (Authentizität), V (Verfügbarkeit) und D (Datenschutz) sind qualitative Beiträge, keine Schutzklassen. Nicht jede Maßnahme muss unmittelbar einem Cloud Control oder einem Schutzziel zugeordnet werden. Ein Strich bezeichnet hier keine belastbare direkte Zuordnung, nicht die Erfüllung oder Nichtanwendbarkeit eines Controls.

### 2.1 Bereitstellung und Identitätszuordnung

| Kennung | Einstellung | Sollwert | Zuständigkeit | Durchsetzung (Soll) | Prüfnachweis (Soll) | Schutzzielbeitrag | Cloud Controls |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MI-01 | Bereitstellung | UAMI, Zuordnungen und verwaltete Rollen werden deklarativ im vorgesehenen Terraform-Pfad bereitgestellt. Direkte Schreibrechte werden auf die erforderlichen technischen Rollen beschränkt. | IT-CT | Terraform/GitHub und RBAC | Deployment-Nachweis, ARM-Konfiguration, effektive Schreibrechte | I | AUT.01, AUT.04 |
| MI-02 | Technische Zuordnung | Die UAMI wird im vorgesehenen Ressourcengruppen- und Regionenkontext der Plattform angelegt. Name und Pflicht-Tags bilden die Zuordnung zu Workload, Umgebung, Team, Eigentümer, Kostenstelle und Bestandskennung entsprechend dem zentralen Standard ab. Die konkrete Namenskonvention und Klassifizierung sind zentral zu bestätigen. | IT-CT / Workload-Team | Terraform und Tag-/Inventarprüfung | ARM-Inventar, CMDB-Zuordnung | A | API.02 |
| MI-03 | Isolation | Identitäten werden nach Workload, Umgebung und Berechtigungsbedarf getrennt. Eine gemeinsame Nutzung ist nur innerhalb derselben begründeten Vertrauens- und Berechtigungsgrenze vorgesehen. | IT-CT / Workload-Team | IaC und Prüfung der Zuordnungen | Identität-zu-Ressourcen-Matrix, Rollen und Scopes | T · I | API.02 |
| MI-04 | Zuweisungsrechte | Die Berechtigung zur Zuordnung einer UAMI wird auf die autorisierten Identitäten und konsumierenden Ressourcen begrenzt. | IT-CT | Azure RBAC, Prüfung effektiver Rechte | Rollen und Aktionen für Zuweisung und Änderung an Quellressourcen | T · I · A | IAM.01 |

### 2.2 Berechtigungen

| Kennung | Einstellung | Sollwert | Zuständigkeit | Durchsetzung (Soll) | Prüfnachweis (Soll) | Schutzzielbeitrag | Cloud Controls |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MI-05 | Zielberechtigungen | Die UAMI erhält ausschließlich die für den dokumentierten Zweck erforderlichen Zielrollen am kleinsten technisch geeigneten Scope. Management Plane und Data Plane werden getrennt betrachtet. | IT-CT / Workload-Team | RBAC bzw. zielseitige Autorisierung | Principal-, Rollen- und Scope-Export, Bedarfsabgleich | T · I | IAM.03, IAM.01 |
| MI-06 | Verwaltungsrechte | Erstellung und Verwaltung der UAMI, Zuweisung an Ressourcen sowie Vergabe von Zielberechtigungen sind getrennt zu autorisieren. | IT-CT | Azure RBAC | Effektive Rollen und Aktionen je Akteur | T · I | IAM.01 |
| MI-07 | Eskalationsfähige Rechte | UAMIs für die Laufzeit von Anwendungen erhalten keine Rechte zur Rechtevergabe. Bereitstellungsidentitäten erhalten keine pauschalen Owner-Rechte im Workload-Standard. Erforderliche delegierte Rechtevergabe unterliegt MI-25. Übergeordnete zentrale Bootstrap-Identitäten gehören nicht zum Workload-Standard und werden im Plattformkonzept separat geregelt. | IT-CT | RBAC und Prüfung eskalationsfähiger Aktionen | Effektive Rollenzuweisungen und genehmigter Bedarf | T · I | IAM.01 |
| MI-08 | Identitätsauswahl | Bei mehreren zugeordneten Identitäten adressiert die Anwendung explizit die vorgesehene UAMI, beispielsweise über ihre Client-ID. | Workload-Team | Anwendungskonfiguration | Konfiguration und positiver/negativer Zugriffstest | A | API.06 |
| MI-25 | Delegierte Rollenvergabe | Soweit Apply-Identitäten Rollen vergeben oder entfernen müssen, wird die Rechtevergabeberechtigung durch eine Azure-RBAC-Bedingung auf die vorgesehenen technischen Zielidentitäten und genehmigten Rollen begrenzt. Rollen mit eigenen Rechtevergaberechten sind ausgeschlossen. Die zulässigen Rollen und Principal-Typen werden explizit geprüft. | IT-CT | Azure RBAC mit geeigneter Bedingung, technische Negativtests | Rollendefinition und Bedingung, effektive Rechte, erlaubte und verbotene Testzuweisung | T · I | IAM.01 |

Die konkrete Data-Plane-Rolle für einen Zieldienst wird in dessen Steckbrief beschrieben. Der Workload liefert den fachlichen Berechtigungsbedarf.

### 2.3 Authentifizierung und Föderation

| Kennung | Einstellung | Sollwert | Zuständigkeit | Durchsetzung (Soll) | Prüfnachweis (Soll) | Schutzzielbeitrag | Cloud Controls |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MI-09 | Anmeldedaten | Der Zugriff über die UAMI verwendet herstellerverwaltete Anmeldedaten und den vorgesehenen Tokenbezug. Es werden für diese Identität keine selbst verwalteten statischen Zugangsdaten eingesetzt. | Microsoft / Workload-Team | Herstellerfunktion und Tokenintegration | Identitätstyp, Authentifizierungskonfiguration und Funktionstest | T · A · V | API.03, API.04, API.06 |
| MI-10 | Föderationsvertrauen | Federated Identity Credentials verwenden ausschließlich die zugelassenen Issuer-, Subject- und Audience-Kombinationen. Issuer, Subject und Audience müssen einschließlich Groß- und Kleinschreibung mit dem erwarteten Token übereinstimmen. Jede Bindung adressiert den vorgesehenen Workload. | IT-CT | Deklarative FIC-Konfiguration, RBAC | ARM-Auszug der FICs und Token-/Zugriffstest | T · A | API.02, API.06 |
| MI-11 | Deployment-Identitäten | Je Workload und Umgebungsstufe werden Terraform Plan und Apply durch getrennte UAMIs abgebildet. Plan erhält nur die erforderlichen Lese- und technisch notwendigen Backend-Rechte (einschließlich ggf. erforderlicher State-Lock-Operationen), jedoch keine Rechte zum Ändern der verwalteten Zielressourcen oder zur Rechtevergabe. Apply erhält nur die benötigten Deployment- und Backend-Rechte. Die konkrete Rollenmatrix bleibt zu bestätigen. | IT-CT | Terraform, GitHub und Azure RBAC | Identitäten, FICs, effektive Rollen, Plan-/Apply-Test | T · I | AUT.04, IAM.01 |
| MI-12 | GitHub-Föderation | GitHub-OIDC verwendet den Issuer `https://token.actions.githubusercontent.com`, die Audience `api://AzureADTokenExchange` und Subjects der Form `repo:dzhyp-cloud-core/<repo>:environment:<stage>-read` für Plan und `repo:dzhyp-cloud-core/<repo>:environment:<stage>` für Apply. Branch- und Tag-Subjects sind für dieses Deployment-Muster nicht zugelassen. Dieselbe Identität erhält keine gemischten Plan-/Apply-Vertrauensstellungen. | IT-CT | FIC und GitHub-Environment-Konfiguration | FICs, Environment- und Workflow-Konfiguration | T · A | AUT.04, API.06 |
| MI-13 | AKS-Föderation | AKS Workload Identity bindet den vorgesehenen Cluster-OIDC-Issuer und den Kubernetes Service Account einschließlich Namespace. Audience ist `api://AzureADTokenExchange`. | IT-CT / Workload-Team | FIC und Service-Account-Konfiguration | FIC, Service Account, Zugriffstest | T · A | API.02, API.06 |

GitHub- und AKS-spezifische Laufzeit- und Pipeline-Konfigurationen werden im führenden Bereitstellungspfad beziehungsweise AKS-Steckbrief geregelt.

### 2.4 Monitoring

| Kennung | Einstellung | Sollwert | Zuständigkeit | Durchsetzung (Soll) | Prüfnachweis (Soll) | Schutzzielbeitrag | Cloud Controls |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MI-14 | Änderungsprotokolle | Änderungen an UAMI, FICs und Azure-Rollenzuweisungen sind über Azure Activity Logs beziehungsweise die einschlägigen Audit-Quellen im vorgesehenen zentralen Logpfad nachvollziehbar. | IT-CT | Zentrale Loganbindung und Ereignisprüfung | Teständerung und zugehörige Ereignisse im zentralen Ziel | I | API.05 |
| MI-15 | Authentifizierungsprotokolle | Die für UAMI-Nutzung einschlägigen Entra-Anmeldeereignisse sind zentral auswertbar. Bei Föderation werden die für das jeweilige Szenario relevanten Ereignisquellen einbezogen. | IT-CT / SO-SEC | Entra-Logexport und zentrale Auswertung | Identitätsbezogene Anmeldeereignisse im vorgesehenen Ziel | A | API.05 |
| MI-16 | Technischer Prüfbestand | Identitäten, Zielrollen, Ressourcenzuordnungen und FICs sind über Inventar- und Konfigurationsabfragen auswertbar. Nutzungsdaten werden soweit verfügbar ergänzend korreliert. | IT-CT | ARG/ARM, Entra- und Zielprotokolle | Korrelierbares Inventar und Nutzungsdaten | T · I | API.05 |
| MI-26 | Sicherheitsrelevante Änderungssignale | Änderungen an FICs, Entfernen oder Abschwächen einer Rechtevergabebedingung und verwaiste Rollenzuweisungen werden technisch erfasst und als definierte Prüfbefunde oder Alarme an den vorgesehenen zentralen Auswertungsweg übergeben. Neue FICs und abgeschwächte Rechtevergabebedingungen sind zeitkritische Prüfsignale. | IT-CT / SO-SEC | Ereignisbasierte Auswertung bzw. wiederkehrende Inventarprüfung | Testereignis, Regelkonfiguration und Nachweis der Zustellung bzw. Befundliste | T · I · A | API.05, IAM.01 |

Aufbewahrung und Alarmierungsgrundsätze werden im Monitoring-Kapitel geregelt. Fehlende Ereignisse in einer einzelnen Quelle beweisen keine Nichtnutzung.

### 2.5 Lebenszyklus und technische Wiederbereitstellung

| Kennung | Einstellung | Sollwert | Zuständigkeit | Durchsetzung (Soll) | Prüfnachweis (Soll) | Schutzzielbeitrag | Cloud Controls |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MI-17 | Technische Entfernung | Bei der Dekommissionierung einer konsumierenden Ressource werden ihre nicht mehr benötigten Zuordnungen und ausschließlich für sie erforderlichen FICs und Rollen entfernt. Die UAMI selbst wird erst gelöscht, wenn keine berechtigte weitere Nutzung besteht. Ihre Rollenzuweisungen werden explizit bereinigt, da die Löschung der Identität diese nicht automatisch entfernt. Der verbleibende Bestand wird auf alte Principal-IDs geprüft. | IT-CT / Workload-Team | IaC und Konfigurationsprüfung | Export nach Löschung, keine verwaisten zugehörigen Rollen | T · I | API.02, IAM.01 |
| MI-18 | Wiederbereitstellung | Die deklarative Konfiguration enthält die notwendigen Metadaten, Zuordnungen, FICs und Berechtigungen zur Wiederbereitstellung. Neue Client- und Principal-IDs werden in abhängigen Konfigurationen berücksichtigt. Für eine ausgefallene Deployment-Identität muss ein unabhängiger autorisierter Wiederherstellungsweg vorgesehen sein, da sie sich nicht selbst wiederbereitstellen kann. | IT-CT / Workload-Team | Versionierter IaC-Pfad und Wiederanlauftest | Vollständige Wiederbereitstellung und Zugriffstest | V | AUT.01 |
| MI-19 | Technischer Zugriffsentzug | Bei Kompromittierung können die betroffene Vertrauensbeziehung, Ressourcenzuordnung und Zielberechtigung entzogen werden. Die Sperrwirkung wird am Ziel unter Berücksichtigung von Token-Caches geprüft. | IT-CT / Workload-Team | RBAC, FIC- und Ressourcenkonfiguration | Nachweis des Entzugs und negativer Zugriffstest | T · I · A | API.04, IAM.01 |

## 3. Verfügbarkeit und Wiederherstellung

### 3.1 Leistungsmerkmale und Grenzen

| Gegenstand | Standardleistung / Grenze |
| --- | --- |
| SLA | Keine gesonderte bankinterne Verfügbarkeits- oder Wiederanlaufzusage für UAMI in diesem Entwurf. Die Herstellerzusage für den konkreten Leistungsumfang ist vor Freigabe zu prüfen. |
| Redundanz | Regionale Azure-Identitätsressource mit zugehörigem Entra-Service-Principal. Microsoft betreibt die zugrunde liegende Identitätsplattform. Eine Ende-zu-Ende-Redundanz des Token- und Zugriffspfads ist dadurch nicht zugesichert. |
| RTO | Technisch stützbare Wiederanlaufzeit der Identität und ihrer Beziehungen bislang nicht belastbar bestimmt. Keine numerische Zusage. |
| RPO – fachliche Daten | Nicht anwendbar, da die UAMI keine fachlichen Workload-Daten speichert. |
| RPO – Konfiguration | Wiederbereitstellung aus dem letzten vollständigen, gültigen Konfigurationsstand. Ein maximaler Verlust von Konfigurationsänderungen ist nicht nachgewiesen. |
| Wiederherstellungshorizont | Rückgriff auf gültige versionierte Konfigurationsstände. Ein konkreter Zeitraum ist erst mit bestätigter Aufbewahrung und Vollständigkeit belegbar. Kein exportierbares Backup des Microsoft-verwalteten Identitätsgeheimnisses. |

### 3.2 Ausfallszenarien

| Fehlerbild | Vorgesehene Wiederherstellung | Grenze / Abhängigkeit |
| --- | --- | --- |
| Zuordnung entfernt | Identität erneut mit der konsumierenden Ressource verbinden | Identität und Zielberechtigungen müssen noch bestehen. |
| Rolle oder FIC fehlerhaft | Gültige Rolle oder Vertrauensbeziehung aus deklarativer Konfiguration wiederherstellen | Token- und Berechtigungspropagation berücksichtigen. Bei Ausfall der Deployment-Identität ist ein unabhängiger, autorisierter Wiederherstellungspfad erforderlich. |
| UAMI gelöscht | Identität neu anlegen, Rollen und FICs wiederherstellen, alle Verbraucher auf neue IDs umstellen | Neue Identität ist nicht identisch mit der gelöschten. Alte Berechtigungen und Referenzen prüfen. |
| Entra- oder Tokenbereitstellungsstörung | Herstellerentstörung, anschließend Funktionsprüfung | Nicht durch IT-CT allein wiederherstellbar. |
| Ausfall der konsumierenden Ressource, des OIDC-Ausstellers oder Zieldienstes | Wiederanlauf der jeweiligen Komponente | Nicht durch diesen Dienst abgedeckt. |

Die Wiederanlaufkette umfasst Diagnose, Wiederbereitstellung, Wiederzuordnung, Anpassung abhängiger Referenzen und Zugriffstest. IT-CT verantwortet den vorgeschlagenen Plattformanteil, das Workload-Team die Anwendungsintegration und Microsoft den Herstellerdienst. Der Workload muss die Ende-zu-Ende-Wiederanlaufziele mit seinen Abhängigkeiten abgleichen. Nicht gemessene Zeiten dürfen nicht als erfülltes RTO verwendet werden.

## 4. Betriebsmodell und Zuständigkeiten

Vorgeschlagene Aufgabenabgrenzung für den Standard. Die Freigabe der Zuordnung steht noch aus.

| Tätigkeit | IT-CT | Workload-Team | Weitere Verantwortliche |
| --- | --- | --- | --- |
| Bereitstellung und Konfiguration | Technischer Standard, zentraler Pfad und Plattformrollen | Bedarf, Parameter und eigene Integration | Microsoft: Identitätsplattform |
| Zielberechtigungen | Technische Prüfung und Bereitstellung der verantworteten Rollen | Fachlicher Bedarf, zweckgebundene Nutzung und fachliche Freigabe über zuständigen Prozess | Zuständige IAM-/Datenverantwortliche |
| Authentifizierung | Bereitstellung der zugelassenen Föderationsmuster | Tokenbezug, Identitätsauswahl und Zugriffstests | Microsoft: verwaltete Anmeldedaten und Tokenbereitstellung |
| Monitoring | Technische Logaufnahme und Plattformbetrieb | Anwendungsbezogene Betriebsüberwachung und Zieldatenzugriff | SO-SEC: Sicherheitsdetektion im zentralen SIEM gemäß Rollenmodell |
| Wiederanlauf | Wiederbereitstellung der zentral verantworteten Identitätsanteile | Anwendungsreferenzen, Wiederanlaufplanung und fachlicher Test | Microsoft: Entstörung des Herstellerdienstes |
| Dekommissionierung | Technische Entfernung der verantworteten Ressourcen und Beziehungen | Nutzungsende melden und eigene Abhängigkeiten entfernen | IAM-/ITSM-Prozessverantwortliche gemäß zentralem Verfahren |

## 5. Workload-Onboarding

### 5.1 Vorgesehene Plattformleistungen

| Leistung | Standardangebot |
| --- | --- |
| Bereitstellung | Deklarative Identitätsanlage im vorgesehenen Bereitstellungspfad. Für den Standard-Deployment-Pfad zwei getrennte Plan-/Apply-Identitäten je Workload und Stage gemäß MI-11 und MI-12. |
| Authentifizierung | Herstellerverwaltete Identität und zugelassene Föderationsmuster |
| Berechtigungen | Standardisierte technische Rollenvergabe auf Basis des vom Workload gelieferten Bedarfs. Keine pauschalen Datenzugriffsrechte. |
| Monitoring | Vorgesehene zentrale Aufnahme und Auswertung der einschlägigen Identitätsereignisse |
| Wiederbereitstellung | Versionierte Konfiguration für den Plattformanteil, keine garantierte Wiederanlaufzeit |

Die Tabelle beschreibt das Zielangebot. Der tatsächliche Automatisierungsgrad ist vor der Freigabe zu bestätigen. Eine bestehende Plattformleistung darf erst nach gesondertem Nachweis beim Onboarding als wirksam vorausgesetzt werden.

### 5.2 Mitwirkungspflichten und Eingaben des Workloads

| Thema | Workload-Beitrag | Erwarteter Nachweis | Bezug |
| --- | --- | --- | --- |
| Benamung und Zuordnung | Workload-Kürzel, Stage, Standort, Zweck, Team, Eigentümer, Kostenstelle, Bestandskennung und soweit benötigt Klassifizierung aus den führenden Stammdaten liefern. Namen nach zentraler Namenskonvention ableiten. | Workload-Datensatz und IaC-Parameter | MI-01, MI-02 |
| Einsatzszenario | Direkte Azure-Nutzung, GitHub-Deployment oder AKS-Föderation benennen. Konsumierende Ressource einschließlich Subscription, Resource Group und Ressourcen-ID angeben, soweit bereits bekannt. | Technische Architektur und Deployment-Konfiguration | MI-03, MI-04 |
| Berechtigungen | Zielressourcen, konkrete benötigte Aktionen, Management-/Data-Plane-Bedarf, Scope und fachliche Freigabe angeben. | Berechtigungsmatrix | MI-05 bis MI-07 |
| Anwendungsintegration | Vorgesehene Identität, Client-ID-Verwendung und Ziel-Tokenanforderung konfigurieren. | Anwendungskonfiguration und Test | MI-08, MI-09 |
| GitHub-Föderation | Soweit relevant Repository, Stage und zugehörige GitHub-Environments benennen. Den zusätzlichen Berechtigungsbedarf außerhalb des Standardpaars begründen. | Deployment-Konfiguration | MI-10 bis MI-12 |
| AKS-Föderation | Soweit relevant Cluster, Namespace, Service Account und konsumierende Anwendung benennen. | Cluster-/Workload-Konfiguration | MI-10, MI-13 |
| Netzwerk | Benötigte Quell- und Zielverbindungen, Token-/OIDC-Pfad und DNS-Anforderungen im Workload-Netzplan dokumentieren. Keine separate UAMI-Netzkonfiguration beantragen. | Kommunikationsmatrix und Netzplan | Plattformkonzept Networking |
| Schutzbedarf und Resilienz | Vorhandene Schutzbedarfsfeststellung und BIA referenzieren. RTO, RPO und Rückgriff auf frühere Konfigurationsstände soweit relevant angeben. | Führende Workload-Dokumentation | Abschnitt 3, MI-18 |
| Funktion und Sicherheit | Erlaubte und nicht erlaubte Zugriffe testen, einschließlich beabsichtigter Identität und Föderation. | Positiver und negativer Zugriffstest | MI-04, MI-05, MI-08 bis MI-13 |
| Wiederanlauf | Abhängigkeiten von Client-/Principal-ID, Aktualisierung der Referenzen und Anwendungsfunktion nach Wiederbereitstellung prüfen. Bei Deployment-Identitäten unabhängigen Wiederherstellungsweg mit IT-CT abstimmen. | Wiederanlaufplanung und Testnachweis | MI-18 |

Die konkreten Namenswerte, Netzwerkparameter, Rollen, Scopes, Föderationssubjekte und Testergebnisse verbleiben in der Workload-Dokumentation. Vorhandene Angaben werden dienstübergreifend wiederverwendet. Der Workload muss keine bereits zentral wirksam nachgewiesenen Kontrollen nochmals belegen. Individuelle Abweichungen werden im Workload-Vorgang nach dem zentralen Ausnahmeverfahren dokumentiert.

## 6. Cloud-Control-Abdeckung

Die folgende Übersicht wird aus den Zuordnungen in Abschnitt 2 abgeleitet. Sie beschreibt die vorgesehene technische Kontrollwirkung, nicht den Umsetzungs- oder Compliance-Status. Control-Bezeichnungen und Ziele stammen aus dem Arbeitsdokument zur technologiespezifischen Umsetzung vom 21.10.2026. Zuordnungen sind fachliche Vorschläge.

| Cloud Control | Sollwertbezug | Abdeckung im Sollmodell | Technischer Beitrag und Grenze |
| --- | --- | --- | --- |
| AUT.01 – Infrastructure-as-Code | MI-01, MI-18 | Teilweise vorgesehen | Deklarative UAMI- und Wiederanlaufkonfiguration. IaC-Nutzung und Schreibrechte des gesamten Workloads zusätzlich nachweisen. |
| AUT.04 – Infrastruktur Bereitstellung | MI-01, MI-11, MI-12 | Teilweise vorgesehen | Identitätsbasierte CI/CD-Bereitstellung. Weitere Pipeline- und Freigabeanforderungen verbleiben im zentralen Bereitstellungspfad. |
| API.02 – Zurechenbarkeit | MI-02, MI-03, MI-10, MI-13, MI-17 | Teilweise vorgesehen | Technische Zuordnung, Isolation und Inventarbezug. Inhaltliche Richtigkeit und vollständige Zuordnung zum Workload nachweisen. |
| API.03 – Technische Nutzer Anmeldung | MI-09 | Vollständig vorgesehen für die UAMI-eigene nichtinteraktive Authentifizierung | Die UAMI besitzt keine interaktiv nutzbaren Benutzeranmeldedaten. Andere technische Konten und Automationswege sind nicht abgedeckt. |
| API.04 – Anlassbezogene Rotation von Zugangsdaten | MI-09, MI-19 | Teilweise vorgesehen | Herstellerverwaltete Anmeldedaten und technischer Zugriffsentzug. Anlassbezogene Reaktion und Wirksamkeit des Entzugs separat nachweisen. |
| API.05 – Reporting | MI-14, MI-15, MI-16, MI-26 | Teilweise vorgesehen | Technisches Inventar sowie Änderungs- und Anmeldeinformationen. Vollständigkeit der Datenaufnahme und Auswertung separat nachweisen. |
| API.06 – Authentifizierungsverfahren | MI-08, MI-09, MI-10, MI-12, MI-13 | Vollständig vorgesehen für die UAMI-Authentifizierungsart | Passwordless Tokenbezug und gebundene Föderation. Sichere Anwendung und Zulässigkeit weiterer Authentifizierungswege des Workloads prüfen. |
| IAM.01 – Privilege Escalation | MI-04, MI-05, MI-06, MI-07, MI-11, MI-17, MI-19, MI-25, MI-26 | Teilweise vorgesehen | Begrenzte Zuordnungs-, Verwaltungs- und Zielrechte. PIM und privilegierte menschliche Zugriffe bleiben im Entra-/IAM-Kontext. |
| IAM.03 – Entra-Anbindung | MI-05 | Teilweise vorgesehen | Entra-Identität und zielbezogene Autorisierung. Weitere lokale Zugänge bzw. Authentifizierungswege des Zieldienstes gesondert bewerten. |

Die vollständige Abdeckung aller Anforderungen eines Controls setzt die weiteren Regelungsorte und die Wirksamkeitsprüfung voraus. Organisatorische Kontrollanteile werden nicht als zusätzliche technische Sollwerte abgebildet. Noch offene Prozessanschlüsse sind in Abschnitt 10 vermerkt. API.07 (Secret Management) ist für selbst verwaltete UAMI-Anmeldedaten nicht einschlägig. Die Nutzung der UAMI für Key-Vault-Zugriffe kann dieses Control beim konsumierenden Dienst unterstützen. Hier wird daraus keine vollständige Abdeckung abgeleitet.

## 7. Weitere Serviceinformationen

| Gegenstand | Bedeutung |
| --- | --- |
| Föderation | Maximal 20 Federated Identity Credentials pro UAMI nach Herstellerdokumentation. Anzahl der Vertrauensbeziehungen bei der Identitätsstruktur berücksichtigen. |
| Wiederverwendung | Alle berechtigt nutzenden Ressourcen können die Rechte derselben UAMI ausüben. Gemeinsame Nutzung vergrößert die Vertrauensgrenze. |
| Berechtigungsänderungen | Token- und Backend-Caches können die Wirkung von Berechtigungsänderungen verzögern. Sofortige Sperrwirkung ist nicht pauschal zugesichert. |
| Datenverarbeitung | Identitätsmetadaten, Tokenverarbeitung und Protokolle. Keine Speicherung fachlicher Workload-Daten als Leistung der UAMI. |
| Kosten | Relevante Kosten entstehen insbesondere durch Logaufnahme, Aufbewahrung, Auswertung und Betriebsaufwand. Keine bankinterne Preiszusage in diesem Entwurf. |

## 8. Verfahrensbezogene Vorgaben

Die übergreifenden Verfahren bleiben führend. Hier werden ausschließlich dienstspezifische technische Übergabepunkte beschrieben.

| Verfahren | Dienstspezifischer Bezug |
| --- | --- |
| Change Management | Änderungen an FICs, Rollenzuweisungen und Ressourcenbindungen betreffen den technischen Sollkatalog. Besondere Relevanz haben Änderungen an Deployment-Vertrauen und eskalationsfähigen Rechten (MI-04, MI-07, MI-10 bis MI-13). |
| Incident Management | Betroffene Identität, Principal-ID, Zielrollen und Vertrauensbeziehungen ermitteln. Technischer Zugriffsentzug gemäß MI-19, einschließlich Prüfung der Wirkung. |
| IAM / Rezertifizierung | Technischer Prüfbestand gemäß MI-16 als Eingabe für den führenden IAM-Prozess. |
| Dekommissionierung | Entfernung von Rollen und Vertrauensbeziehungen gemäß MI-17. |
| Ausnahmeverfahren | Workload-spezifische Abweichungen werden im Workload-Datensatz dokumentiert. Das zentrale Verfahren entscheidet über Zulässigkeit und Risikoakzeptanz. |

## 9. Technische Umsetzungsorte

| Umsetzungsort | Bezug und vorgesehene Funktion |
| --- | --- |
| Azure Resource Manager / Terraform | UAMI-Ressourcen, FICs, Zuordnungen und Metadaten (MI-01 bis MI-04, MI-10, MI-17, MI-18) |
| Azure RBAC / Zielautorisierung | Verwaltung, Zuweisungs- und Zielberechtigungen einschließlich eingeschränkter delegierter Rollenvergabe (MI-04 bis MI-07, MI-11, MI-17, MI-19, MI-25) |
| `lz-bootstrap`, `terraform-az-backend` | Deklarierte Deployment-Identitäten und Backend-Zuordnungen. Zu bestätigende technische Umsetzungsorte für MI-01, MI-11 und MI-12. |
| `lz-workflows` | Wiederverwendbare GitHub-OIDC-Workflows und Environment-Auswahl (MI-11, MI-12) |
| Kubernetes-Repositories | AKS- und Workload-Identity-Integration (MI-13). Konkrete Modulzuordnung noch zu bestätigen. |
| Azure Activity Log, Entra-Logs, zentrale Loganbindung | Änderungs- und Anmeldeereignisse sowie technische Inventarisierung und Änderungssignale (MI-14 bis MI-16, MI-26) |

Es werden keine konkreten Azure-Policy-Assignments oder wirksamen Deny-Regeln behauptet. Die Eignung von Policies für Tagging und technische Eigenschaften wird bei der Implementierung geprüft. RBAC, FIC-Konfiguration und Anwendungstests sind eigenständige technische Durchsetzungs- und Prüfmechanismen.

## 10. Offene Punkte – interne Arbeitsnotiz

Dieser Abschnitt ist kein normativer Bestandteil des freizugebenden Sollstandards. Er enthält die zur Fertigstellung erforderlichen Entscheidungen, bekannten Nachweislücken und Prozessanschlüsse. Keine dieser Notizen begründet eine Ausnahme oder eine implizite Freigabe.

| Thema | Klärungsbedarf | Vorgeschlagene Zuständigkeit |
| --- | --- | --- |
| Standardfreigabe | Service Owner, zulässige Regionen, Umfang und Automatisierungsgrad des Angebots sowie die Zulässigkeit der drei Anwendungsfälle bestätigen. CCoE-Freigabe einholen. | IT-CT / CCoE |
| Namensgebung und Zuordnung | Führende Namenskonvention, verbindliche Tags und CMDB-Zuordnung bestätigen (MI-01 bis MI-03). | IT-CT / IAM |
| Berechtigungsmodell | Rollenzuschnitt und Delegation bestätigen. Die in der Repository-Auswertung dokumentierten widersprüchlichen Read-/Apply-Rollenbeschreibungen gegen Modulquelle und effektive Rollen prüfen. Die alte Vorgabe IAM-63 zur bedingten Rollenvergabe ist im Muster als MI-25 enthalten, ihre tatsächliche Implementierung ist nicht bestätigt (MI-04 bis MI-07, MI-11, MI-25). | IT-CT |
| Föderation | Zulässige Issuer und Subjects, effektive GitHub- und AKS-Bindungen und technische Integrationsgrenzen bestätigen (MI-10 bis MI-13). | IT-CT |
| Monitoring | Ressourcenscharfen Logexport, einschlägige Entra-Anmeldekategorien und tatsächliche Auswertbarkeit bestätigen. Signale nach MI-26, Empfänger und Zustell-/Quittierungswege mit Monitoring und SO-SEC abstimmen. Der Altsteckbrief nennt eine Lücke beim quittierten Bereitschaftsweg, deren aktueller Status zu prüfen ist (MI-14 bis MI-16, MI-26). | IT-CT / SO-SEC |
| Wiederbereitstellung | Wiederanlauftest einschließlich neu vergebener IDs und abhängiger Konfiguration durchführen. Unabhängigen Wiederherstellungspfad für ausgefallene Deployment-Identitäten festlegen und testen. RTO, Konfigurations-RPO, Wiederherstellungshorizont und Herstellerzusage erst nach belastbarem Nachweis beziffern. | IT-CT / Workload-Team |
| ITSM / IAM – organisatorische Controls | API.01 (Einsatzzweck) und organisatorische Anteile von API.02, API.04, API.05, AUT.04 und IAM.01 in den führenden IAM-, Rezertifizierungs-, Incident-, Change- und Freigabeprozessen prüfen. Insbesondere One-Identity-Zuständigkeit, Prüfturnus, Zweckfreigabe und Reaktion bei Kompromittierung klären. Keine neuen technischen Sollwertkennungen für diese Prozesspflichten. | Zuständige Prozess- und Control Owner |
| Kontrollzuordnung | Zuordnungen und Abdeckungsbewertung gegen den führenden Cloud-Control-Katalog und die DOXIS-Originalrichtlinien validieren. Die Arbeitsfassung vom 21.10.2026 ist keine bestätigte aktuelle Kontrollfreigabe. | IT-CT / fachliche Anforderer |
| Querschnittsanforderungen | Konkrete Sollwert- und Kapitelbezüge erst nach Bestätigung der führenden Plattformkapitel übernehmen. Gemeinsame Vorgaben nicht duplizieren. | IT-CT |

### Interne Migration aus dem alten Identity-&-Access-Servicebrief

Die folgenden Bezüge dokumentieren die fachliche Übernahme aus Fassung 3.0 vom 09.12.2026. Sie sind kein zusätzlicher Sollkatalog und keine Freigabe. Die Zuordnung ist für die UAMI-relevanten Abschnitte eine Arbeitsgrundlage, nicht der vollständige Migrationsnachweis für alle IAM-Anforderungen.

| Alte Kennung / Abschnitt | Führender Zielregelungsort / Sollwert | Behandlung |
| --- | --- | --- |
| IAM-46, IAM-47 | Plattformkonzept IAM (Auswahl der Identitätsform), Abschnitt 1, MI-09 | Grundsatz zentral führen. UAMI-Einsatzkriterien konkretisieren. SAI im konsumierenden Dienst. |
| IAM-48 | MI-01, Abschnitt 4 und 5 | IaC-Bereitstellung übernehmen. Zentralen Deployment-Anteil und Workload-Integration abgrenzen. |
| IAM-49 | MI-07, MI-25 | Striktes Verbot für Anwendungsidentitäten erhalten. Delegation bei Deployment-Identitäten gesondert begrenzen. |
| IAM-50, IAM-51 | MI-02, Abschnitt 5.2 | Ressourcengruppe, Benamung und Pflichtmetadaten erhalten. Konkretes zentrales Schema offen. |
| IAM-52, IAM-53 | MI-17, MI-26 | Explizite Löschung und Bereinigung. Korrigiert für gemeinsam verwendete UAMIs, damit weitere berechtigte Nutzer nicht ausfallen. |
| IAM-54 | MI-16, Abschnitt 10 | Technischen Prüfbestand bereitstellen. Turnus, Rezertifizierung und Entscheidungen im IAM-Prozess führen. |
| IAM-55, IAM-56 | MI-09, MI-11, MI-12, Abschnitt 5.1 | Getrenntes Plan-/Apply-Paar je Workload und Stage und OIDC übernehmen. |
| IAM-57 bis IAM-60 | MI-10, MI-12 | Case-sensitive Bindung, Repository/Environment, Ausschluss von Branch-/Tag-Bindung und Vermischung übernehmen. |
| IAM-61, IAM-62 | MI-11, MI-25 | Rollenbegrenzung übernehmen. Effektive Backend-Rechte und State-Locking anhand der Modulquelle klären. |
| IAM-63 | MI-25 | Bedingte Rechtevergabe an technische Identitäten ausdrücklich erhalten. |
| IAM-64 | Plattformkonzept Governance / Azure Policy | Gemeinsame Beschränkung zulässiger Ressourcentypen zentral führen. |
| IAM-65, IAM-66 | Plattformkonzept Bereitstellungspfad / IAM, Abschnitt 10 | Zentralen Bootstrap und dessen privilegierte Identitäten gesondert regeln. Zweistufige Delegationskette und PR-Kontrolle nicht stillschweigend verwerfen. |
| IAM-77, IAM-78, IAM-80, IAM-81 | MI-14 bis MI-16, MI-26, Plattformkonzept Monitoring, Entra ID, Sentinel | Identitätsspezifische Quellen und Signale übernehmen. Zentrale Aufnahmearchitektur, Detektion und Reaktionswege zentral führen. |
| IAM-83, IAM-86, IAM-87, IAM-90 bis IAM-92 | Abschnitte 4, 5 und 8; MI-05, MI-17, MI-18, MI-26 | Einschlägige Mitwirkungspflichten, BIA, technische Prüf- und Betriebsbeiträge erhalten. Keine neuen Onboarding-Kennungen. |
| Altabschnitte 1.12, 2.1, 2.2 | Abschnitte 3 und 7 | Neue IDs, verwaiste Rollen, Propagation, Inventargrenzen und Wiederaufbau aus Code berücksichtigen. Numerische Zusagen und pauschale Aussagen zur Token-Sperrwirkung nicht ungeprüft übernehmen. |
| Altabschnitt 5 | Abschnitt 10 | Relevante offene Festlegungen zu Rollen, Bedingungen, Namensschema, Nachweis der Föderation und Alarmzustellung erhalten. |

Noch zu migrieren sind die übrigen Anforderungen des alten IAM-Steckbriefs, insbesondere Human IAM, Tenant-Konfiguration, App Registrations, allgemeines Rollenmodell und privilegierter Zugriff. Führend sind dafür das IAM-Kapitel bzw. der Entra-ID-Steckbrief. Die konkrete Zuordnung und Prüfung externer Altverweise stehen aus. Die alten Kennungen bleiben bis dahin referenzierbar.

### Interne Grundlagen und Kennungspflege

- DZ HYP Cloud-Servicekatalog V9.0, Methodik V9.0 und UAMI-Muster V4 (vorheriger Sollstand und Kennungen).
- 15 Identity & Access Services – Servicebrief, Fassung 3.0, 09.12.2026, insbesondere Abschnitte 1.8–1.9, 1.11–1.12, 2, 3.2–3.3 und 5 (fachliche Altanforderungen, nicht als Freigabenachweis).
- Microsoft Learn: [FIC-Matching einschließlich Groß-/Kleinschreibung](https://learn.microsoft.com/en-us/entra/identity-platform/reference-breaking-changes) und [Azure RBAC Best Practices](https://learn.microsoft.com/en-us/azure/role-based-access-control/best-practices) als ergänzende technische Prüfung der übernommenen Vorgaben. Die Ressourcenkonfiguration und Wirksamkeit wurden nicht live geprüft.
- Inventurabgleich vom 11.12.2026 (289 UAMIs zum 07.12.2026, 271 zum 19.10.2026). Kein neuer Live-Bestandsabgleich.
- `07-Repository-Landkarte-und-Code-Architektur.md`, insbesondere GitHub-OIDC und Deployment-Identitäten, Stand 21.10.2026.
- `DZ_HYP_Cloud_Controls_Technologiespezifische_Umsetzung_20261021.docx`, insbesondere AUT.01, AUT.04, API.01 bis API.07, IAM.01, IAM.03. Die Zuordnungen stammen aus V4. DOXIS-Originale und aktuelle verbindliche Freigabefassung liegen für diese Fortschreibung nicht geprüft vor.
- Microsoft Learn: [Managed Identities – Überblick](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview), [Best Practices](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/managed-identity-best-practice-recommendations), [FAQ](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/managed-identities-faq), [Federated Identity Credentials](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation-create-trust-user-assigned-managed-identity). Die Referenzen stammen aus V4. Ein erneuter Hersteller- und Baseline-Abgleich steht aus.

Die technischen Sollwertkennungen MI-01 bis MI-19 aus dem bisherigen Muster bleiben erhalten. MI-20 bis MI-24 waren Kennungen für Workload-Mitwirkung und werden im neuen Onboarding-Abschnitt nicht erneut vergeben. Historischer Bezug: MI-20 → Benamung/Zweck, MI-21 → Berechtigungen/Föderation, MI-22 → Funktion und Sicherheit, MI-23 → Schutzbedarf und Resilienz, MI-24 → Dekommissionierung (Abschnitt 4 und 8). Vor Übernahme in den führenden Bestand ist zu prüfen, ob externe Referenzen auf diese fünf bisherigen Kennungen bestehen. Bis zur Klärung bleiben sie historisch reserviert. Neu vergeben werden MI-25 (delegierte Rollenvergabe) und MI-26 (sicherheitsrelevante Änderungssignale). Die bisherigen Kennungen MI-01 bis MI-19 bleiben erhalten. Die interne Alt-Zuordnung wird vor Freigabe gegen das Verweisregister geprüft.
