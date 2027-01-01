# Joomlaplates Changelogs

Hier finden Sie die Versionshinweise zu den Joomla-Templates, Komponenten, UIKit-Modulen und dem UIKit-Plugin von **Joomlaplates**. Die XML-Dateien dokumentieren neue Funktionen, Verbesserungen und Fehlerbehebungen der jeweiligen Versionen.

## Changelogs ansehen

Die Dateien sind nach Produktgruppe sortiert:

| Produktgruppe | Changelogs öffnen |
|---|---|
| Joomla-Templates | [Templates](Templates/) |
| Komponenten | [Components](Components/) |
| UIKit-Module | [UIKit Module](UIKit%20Module/) |
| UIKit-Framework-Plugin | [UIKit Plugin](UIKit%20Plugin/) |

Öffnen Sie den passenden Ordner und klicken Sie auf die XML-Datei Ihres Produkts. GitHub zeigt den Inhalt direkt an. Unter `<version>` steht die Versionsnummer; die Einträge darunter beschreiben die Änderungen. Die Änderungstexte sind überwiegend auf Englisch.

Beispiele:

- [Surfing-Template](Templates/tp_surfing.xml)
- [Perfect-Template](Templates/tp_perfect.xml)
- [UIKit Slider](UIKit%20Module/mod_uk_slider.xml)
- [UIKit-Framework-Plugin](UIKit%20Plugin/plg_system_uikit4.xml)

Über **Raw** in der GitHub-Dateiansicht können Sie die XML-Datei direkt öffnen oder speichern. Eine Changelog-Datei enthält Versionshinweise; sie ist kein installierbares Template oder Modul.

## Templates ansehen und herunterladen

- **[Templates und Live-Demos ansehen](https://www.joomlaplates.de/)** — Produktübersicht mit Details und Demo-Links.
- **[Kundenbereich / Downloads öffnen](https://www.joomlaplates.de/login.html)** — mit Ihrem Joomlaplates-Kundenkonto anmelden und die verfügbaren Templates, Module und Plugins herunterladen.
- **[Dokumentation](https://www.joomlaplates.de/dokumentation.html)** — Hilfe zur Installation, Einrichtung und Aktualisierung.
- **[Support-Forum](https://www.joomlaplates.de/forum/support-forum.html)** — Fragen zu Joomlaplates-Produkten stellen.

Die installierbaren Produkt-ZIPs erhalten Sie über den Joomlaplates-Kundenbereich entsprechend Ihrer Downloadberechtigung. Dieses Repository stellt die Changelogs öffentlich bereit.

## Hinweise zu den XML-Dateien

- Jede Produktdatei enthält die Historie der jeweiligen Erweiterung. Bei den Templates ist ein großer Teil der Historie gemeinsam; dokumentierte Ausnahmen bleiben beim jeweiligen Produkt erhalten.
- Die `changelog.xml` in einem heruntergeladenen Produktpaket ist der Stand der Historie bei der Paketveröffentlichung. Die Dateien in diesem Repository werden bei weiteren Veröffentlichungen fortgeführt.
- Die [index.xml](index.xml) ordnet die Produkte für die Changelog-Anzeige zu. Sie muss von Kunden weder installiert noch bearbeitet werden.
- Neue Funktionen, Änderungen, Fehlerbehebungen und Hinweise stehen in getrennten XML-Kategorien. Ein Eintrag unter `security` bezeichnet eine dokumentierte Sicherheitskorrektur.

**Joomlaplates:** [www.joomlaplates.de](https://www.joomlaplates.de/)

## Joomla-Update-Feeds

Unter [Update/](Update/) liegen die Joomla-Update-Feeds, getrennt von den
Changelog-Dateien:

- [Templates](Update/Templates/)
- [Komponenten](Update/Components/)
- [UIKit Module](Update/UIKit%20Module/)
- [UIKit Plugin](Update/UIKit%20Plugin/)

Die Produktmanifeste verwenden die direkten Raw-Adressen dieser XML-Dateien.
Die Feeds enthalten Versionsinformationen und Links zur jeweiligen Historie.
Für unterstützte Templates, UIkit-Module und das UIkit-Plugin können Kunden
mit einem passenden Abo auf joomlaplates.de die Updates in Joomla 5 und 6
über [JoomlaPlates Updates](https://github.com/joomlaplates-de/jp-updates) installieren.
Das Portal prüft die Berechtigung vor dem Download. Die Produkt-ZIPs bleiben privat.

Der manuelle Download über das jeweilige Kundenkonto bleibt möglich.
[Anleitung auf JoomlaPlates.de](https://www.joomlaplates.de/joomla-updates) ·
[Instructions on JoomlaPlates.com](https://www.joomlaplates.com/joomla-updates)

Der [JP PageBuilder](Components/jp-pagebuilder.xml) prüft seine [Versionsinformation](Update/Components/jp-pagebuilder.xml) selbst. Ältere Installationen erhalten weiterhin Hinweise über die bisherige Adresse. Das Installationspaket bleibt im Kundenbereich.

Sicherheitsprobleme bitte vertraulich nach unserer [Security Policy](SECURITY.md) melden.
