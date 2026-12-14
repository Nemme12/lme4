# DZ HYP – Cloud-Servicekatalog und Service Steckbriefe

*Zielstand V9.0 | 14.12.2026 | Entwurf zur Abstimmung*

Dieses Paket dient der fachlichen Abstimmung und anschließenden Integration in das bestehende GitHub-Repository. Es ersetzt keine bereits freigegebenen Standards und ist kein vollständiger lauffähiger Claude-Skill.

| Datei | Zweck |
| --- | --- |
| [docs/Cloud_Servicekatalog.md](docs/Cloud_Servicekatalog.md) | Führender Zielvorschlag mit zwei Katalogtabellen und Abgrenzungen im Anhang. |
| [docs/Methodik_Service_Steckbriefe.md](docs/Methodik_Service_Steckbriefe.md) | Vollständige Erstellungs- und Kontrollmethodik aus V8.2 mit neuem Abstimmungs- und Konsolidierungsablauf. |
| [examples/UAMI_Service_Steckbrief_Abstimmungsentwurf.md](examples/UAMI_Service_Steckbrief_Abstimmungsentwurf.md) | Kompakter Pilot für die Stakeholder-Abstimmung. |
| [examples/UAMI_Service_Steckbrief_Technisches_Muster.md](examples/UAMI_Service_Steckbrief_Technisches_Muster.md) | Ausführliches Referenzmuster der späteren Vertiefungsstufe, auf Basis UAMI V4. Nicht freigegeben. |
| [skill-update/SKILL_UPDATE_AUFTRAG.md](skill-update/SKILL_UPDATE_AUFTRAG.md) | Ausführbarer Arbeitsauftrag für die Integration der fachlichen Änderungen in den bestehenden Skill und seine Prüfskripte. |

## Integration

1. Paket entpacken und in einen Arbeitsbranch des vorhandenen internen Repositorys übernehmen. Relative Verweise beibehalten oder kontrolliert auf die bestehende Ordnerstruktur abbilden.
2. Katalog und Methodik fachlich abstimmen. Frühere Versionen nicht unkontrolliert überschreiben. Nur einen führenden Katalog und eine führende Methodik bestimmen.
3. Das kurze UAMI-Muster für die Stakeholder-Abstimmung verwenden. Das ausführliche Muster ist eine technische Referenz, kein zweiter führender Service Steckbrief. Für einen konkreten Service gibt es im führenden Bestand nur ein fortgeschriebenes Dokument.
4. Claude den Integrationsauftrag aus `skill-update/` geben, aktuellen Skill und Inventar lesen lassen, Änderungen im Branch prüfen und die realen Tests ausführen.
5. Nach Abstimmung die 19 querschnittsbezogenen Services vertiefen, die vier Kapitel konsolidieren und anschließend die 25 übrigen Services technisch finalisieren und harmonisieren.

## Prüfgrenze

Der Abgleich erfolgt gegen die vorliegenden Projektdateien V6, V8.1, V8.2 und UAMI V4. Kein direkter Zugriff auf den aktuellen GitHub-Repository-Stand, keine erneute Azure-Live-Inventur, keine vollständige Prüfung der DOXIS-Originale oder der technischen Umsetzung. Der bestehende Skill und seine Skripte wurden nicht ausgeführt oder ersetzt. Die beiden Muster enthalten keine Freigabe. Die Zielstruktur behält die 44 Katalognummern und vier Querschnittskennungen bei. Die Methodik wurde zur besseren Lesbarkeit in eine eigene Datei ausgelagert.

Die GitHub-Pfade sind ein Integrationsvorschlag, keine Aussage über die aktuelle Repository-Struktur. Bankinterne Informationen ausschließlich im dafür vorgesehenen geschützten Repository ablegen.
