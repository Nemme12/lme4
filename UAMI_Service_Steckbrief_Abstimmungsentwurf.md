# Azure User-assigned Managed Identities – Service Steckbrief

*DZ HYP | Fassung 0.1 | Abstimmungsentwurf (Muster) | 14.12.2026*

| Merkmal | Beschreibung |
| --- | --- |
| Katalogposition / Servicefamilie | 17 / Identity & Access Management (IAM) |
| Service Owner | IT-CT (Vorschlag) |
| Bereitstellung | Terraform und GitHub (Zielstandard) |
| Dokumentstatus | Abstimmungsentwurf |
| Freigabestatus | Nicht freigegeben |

Ziel ist die Abstimmung des Leistungsumfangs, der technischen Leitplanken und der Verantwortlichkeiten. Die nachfolgenden Festlegungen sind Vorschläge. Der vollständige technische Sollkatalog folgt nach der Abstimmung. Dieses Beispiel zeigt die frühe Bearbeitungsstufe desselben Service Steckbriefs, nicht ein zusätzliches führendes Dokument.

## 1. Leistungsbeschreibung und Geltungsbereich

IT-CT stellt eigenständig verwaltbare technische Identitäten bereit, mit denen Azure-Ressourcen und föderierte Workloads ohne selbst verwaltete statische Zugangsdaten auf zugelassene Zielressourcen zugreifen können. Die UAMI besitzt einen eigenen Lebenszyklus unabhängig von den nutzenden Ressourcen.

| Enthaltene Leistung | Abgrenzung |
| --- | --- |
| Bereitstellung und Zuordnung der UAMI | Keine pauschalen Zugriffsrechte auf Zielressourcen. |
| Direkte Azure-Nutzung, GitHub-OIDC und AKS Workload Identity | Zulässigkeit der drei Einsatzszenarien bestätigen. Weitere Föderationsmuster zunächst nicht enthalten. |
| Rollenvergabe, Überwachungsanbindung und Wiederbereitstellung im vereinbarten Umfang | Fachliche Datenzugriffsentscheidung, Anwendungseinbindung und Anwendungstests verbleiben beim Workload. |

System-assigned Managed Identities werden beim nutzenden Service geregelt. Tenant-Konfiguration und App Registrations gehören zu Microsoft Entra ID. Gemeinsame Identitätsgrundsätze gehören zu Q03 im Plattformkonzept.

## 2. Technischer Sollkatalog

Für die Abstimmung stehen zunächst folgende Architektur- und Sicherheitsentscheidungen im Vordergrund. Die verbindlichen Einzelwerte, Prüfkriterien und Kennungen werden erst in der technischen Ausarbeitung bestätigt. Die vorhandenen Anforderungen aus dem ausführlichen UAMI-Muster und dem bisherigen IAM-Servicebrief sind dabei zu erhalten.

| Thema | Vorgeschlagener Standard |
| --- | --- |
| Authentifizierung | Passwordless über herstellerverwaltete Anmeldedaten. Föderation nur für zugelassene Vertrauensbeziehungen. |
| Isolation und Berechtigungen | Trennung nach Workload, Stage und Berechtigungsbedarf. Least Privilege am Ziel, keine Rechtevergabe durch Anwendungsidentitäten. |
| Deployment | Getrennte Plan- und Apply-Identitäten je Workload und Stage. GitHub-Environment-basierte OIDC-Bindung. Delegierte Rollenvergabe nur eingeschränkt. |
| Monitoring | Änderungen, relevante Anmeldeereignisse und verwaiste Rollen müssen auswertbar sein. Kritische Änderungssignale an zentrale Überwachung anbinden. |
| Lebenszyklus | Deklarative Bereitstellung, kontrollierter Zugriffsentzug und Bereinigung nicht mehr erforderlicher Zuordnungen, FICs und Rollen. |

## 3. Verfügbarkeit und Wiederherstellung

Die UAMI hält keine fachlichen Workload-Daten. Ein klassisches Daten-RPO ist daher nicht anwendbar. Die Wiederbereitstellung der Identität, ihrer Rollen, Föderationsbindungen und Zuordnungen soll aus versionierter Konfiguration möglich sein. Bei Neuanlage sind neue Client- und Principal-IDs zu berücksichtigen. Ausfälle von Entra ID, OIDC-Aussteller oder Zielservice werden hierdurch nicht behoben. RTO, Konfigurations-RPO, Wiederherstellungshorizont und unabhängiger Recovery-Pfad für Deployment-Identitäten sind noch zu bestimmen und zu testen. Keine numerische Zusage.

## 4. Betriebsmodell und Zuständigkeiten

| Beteiligte | Vorgeschlagener Beitrag |
| --- | --- |
| IT-CT | Standard, technischer Bereitstellungspfad, technische Rollen und Vertrauensbeziehungen, zentrale Überwachungsanbindung und Wiederbereitstellung im vereinbarten Umfang. |
| Workload-Team / Owner | Zweck, fachlicher Berechtigungsbedarf, Identitätsnutzung, Anwendungstests und Meldung nicht mehr benötigter Rechte. |
| SO-SEC / zuständige IAM-Funktion | Sicherheitsanforderungen, zentrale Detektion und fachliche IAM- bzw. Kontrollverfahren nach gültigem Rollenmodell. |
| Microsoft | Betrieb der zugrunde liegenden Identitätsplattform und Verwaltung der UAMI-Anmeldedaten. |

## 5. Workload-Onboarding

| Plattform stellt bereit (Vorschlag) | Workload liefert bzw. prüft |
| --- | --- |
| Identitätsressource nach zentraler Namenskonvention | Zweck, Workload-Kürzel, Stage, Stammdaten und konsumierende Ressourcen. |
| Technische Rollen und zugelassene FIC-Konfiguration | Zielressourcen, erforderliche Aktionen und Scopes, bei Föderation Repository/Environment oder Cluster/Namespace/Service Account. |
| Zentrale Monitoring- und Recovery-Grundlage | Anwendungsintegration, Kommunikationsbedarf, Schutzbedarf und BIA-Bezug sowie positiver und negativer Zugriffstest und Wiederanlaufabhängigkeiten. |

Konkrete Werte und Nachweise bleiben im Workload-Datensatz. Bereits vorhandene Angaben werden wiederverwendet.

## 6. Cloud-Control-Abdeckung

In der technischen Ausarbeitung aus den bestehenden technischen Sollwerten und Cloud-Control-IDs abzuleiten. Keine Erfüllungsbehauptung im Abstimmungsentwurf.

## 7. Weitere Serviceinformationen

Kapazitätsgrenzen, Datenverarbeitung und Kostentreiber im Zuge der Vertiefung prüfen.

## 8. Verfahrensbezogene Vorgaben

Anschluss an IAM, Rezertifizierung, Change, Incident, Dekommissionierung und das zentrale Ausnahmeverfahren. Keine eigenen parallelen Prozessdefinitionen.

## 9. Technische Umsetzungsorte

Terraform/GitHub, Azure RBAC, Entra ID und zentrale Logauswertung. Konkrete Modulstellen, Policies, Rollen, Nachweiswege und technische Machbarkeit werden im nächsten Bearbeitungsstand geprüft.

## 10. Offene Punkte – interne Arbeitsnotiz

| Entscheidung / Klärung | Vorgeschlagene Beteiligte |
| --- | --- |
| Leistungsumfang, Service Owner und zulässige Einsatzszenarien bestätigen. | IT-CT, Workload Owner |
| Rollenmodell, bedingte Rechtevergabe, Namensschema und zulässige Föderation konkretisieren. | IT-CT, zuständige IAM-Funktion, SO-SEC |
| Überwachungsumfang, Alarmierung und Zuständigkeiten abstimmen. | IT-CT, SO-SEC |
| Wiederbereitstellung einschließlich neuer IDs und unabhängigem Deployment-Recovery-Pfad festlegen und verproben. | IT-CT, Workload-Team |
| Alte IAM-Vorgaben, DOXIS, Cloud Controls und Herstellerempfehlungen vor technischer Finalisierung prüfen. Querschnittsanforderungen und Prozessanschlüsse konsolidieren. | IT-CT, fachliche Anforderer |

Nächster Bearbeitungsstand: Entscheidungen in diesem Dokument übernehmen, Sollkatalog vollständig ausarbeiten, offene Fragen und Nachweise nachhalten und erst danach die formale Servicefreigabe nach dem geltenden Verfahren einholen.
