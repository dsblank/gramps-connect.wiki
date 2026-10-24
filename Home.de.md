<!-- translated-from-sha: bfac47527170 -->
<!-- Diese Seite ist eine deutsche Übersetzung von Home.md. Wenn sie
     veraltet aussieht, vergleiche mit der englischen Originalseite. -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Home) · [Español](Home.es) · [Français](Home.fr) · [Nederlands](Home.nl) · [简体中文](Home.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Gramps Connect

Gramps Connect ist ein schnelleres, in Echtzeit kollaboratives
Web-Frontend für [Gramps](https://gramps-project.org/), die freie
Ahnenforschungs-Software, aufgebaut auf dem
[gramps-web-api](https://github.com/gramps-project/gramps-web-api)-Server.
Es folgt demselben Layout und Vokabular wie Gramps selbst, bleibt auch bei
sehr großen Stammbäumen schnell und ist darauf ausgelegt, dass mehrere
Personen gleichzeitig am selben Stammbaum arbeiten können.

Es gibt zwei Varianten: einen eigenständigen Desktop-Build, den man noch
heute auf dem eigenen Rechner ausführen kann (**gramps-connect-desktop**),
und ein containerisiertes Mehrbenutzer-Deployment zum Hosten eines
Stammbaums, in den sich eine ganze Familie einloggt und ihn gemeinsam
nutzt. Die Oberfläche ist in beiden Fällen identisch — der einzige
Unterschied ist, ob noch jemand anderes gleichzeitig im Stammbaum ist.

![Eine kurze Tour durch Gramps Connect: von der Startseite zu den Angaben einer Person, ihrem Stammbaum und Fächerdiagramm, einer Karte ihrer Lebensorte und dem Abspielen ihrer Lebensgeschichte](images/home-tour.gif)

Dieses Wiki beschreibt, was die App tut, wie sie aufgebaut ist, und wie
man sie betreibt oder weiterentwickelt.

## Die App nutzen <a id="using-the-app"></a>

- **[Übersicht](Overview.de)** — ein kurzer Rundgang durch das, was Gramps
  Connect bietet, mit Links zu den Seiten unten.
- **[Gemeinsam arbeiten](Working-Together.de)** — Live-Änderungen,
  Bearbeitungsverlauf, Diskussionen sowie geteilte Berichte und Exporte.
- **[Suche und Filter](Search-and-Filters.de)** — Datensätze finden, den
  ganzen Stammbaum durchsuchen und Filter ohne Abfragesprache erstellen.
- **[Diagramme](Charts.de)** — Vorfahren-, Nachkommen-, Fächer- und
  Generationen-Diagramme und ihr Export.
- **[Karten](Maps.de)** — Ereignisse auf der Karte, historische Karten,
  Überlagerungen und die Ortssuche bei Wikidata.
- **[Geschichten und Fotos](Stories-and-Photos.de)** — Lebensgeschichten, das
  Familienblog, Fotovergleiche und Foto-Verschlagwortung.
- **[Verwaltung und Einstellungen](Administration-and-Settings.de)** —
  Stammbaumeinstellungen für Daten, Namen, Orte und IDs, API-Schlüssel und
  das Hilfe-Menü.
- **[Installation (gramps-connect-desktop)](Installing.de)** — den
  Einzelbenutzer-Desktop-Build unter Windows, macOS oder Linux
  herunterladen und ausführen.
- **[Bereitstellung](Deploying.de)** — die echte, server-gehostete
  Mehrbenutzer-Version für eine gemeinsam genutzte Familie betreiben.
- **[Nachrichten](Messaging.de)** — Diskussionen: Themenstränge mit einem
  Titel, optional mit beliebig vielen Datensätzen verknüpft, für alles
  vom kurzen Kommentar zu einem Datensatz bis zum vollständigen
  Forschungsziel mit gesammelten Quellen und Zitaten.
- **[GOQL: die Such-Abfragesprache](GOQL.de)** — der optionale,
  leistungsfähigere Modus (ein Kontrollkästchen entfernt) für die
  Suchleiste jeder Listenansicht, um den Stammbaum mit Verknüpfungen und
  Rückverweisen zu filtern, die eine reine Textsuche nicht ausdrücken
  kann.
- **[Gramplets und der Add-on-Store](Gramplets.de)** — kleine, editierbare
  Python-Programme, die im Browser laufen und die App erweitern.
- **[Datenmodell und Bearbeitung](Data-Model-and-Editing.de)** — die zehn
  Datensatztypen, mit denen Gramps Connect arbeitet, und eine ehrliche
  Übersicht, was heute vollständig editierbar ist und was noch nicht.
- **[FAQ](FAQ.de)** — häufige Fragen zum Desktop-Build, zur Datensicherheit
  und zum Vergleich mit Gramps Desktop.

## Mitwirken und Entwicklung <a id="building-and-contributing"></a>

- **[Architektur](Architecture.de)** — wie der lokale Cache und die
  Live-Synchronisierung tatsächlich funktionieren und wie das Repository
  aufgebaut ist.
- **[Unter der Haube](Under-the-Hood.de)** — kleinere Implementierungsdetails
  und Fallstricke, etwa was im Browser gespeichert wird und wie es
  abgegrenzt ist.
- **[Entwicklung](Development.de)** — eine Entwicklungsumgebung einrichten,
  testen und Übersetzungen.
- **[Gramplets schreiben](Writing-Gramplets.de)** — die Gramplet-API und
  das Veröffentlichen im Store.
- **[Roadmap und bekannte Einschränkungen](Roadmap.de)** — was noch fehlt und
  woran aktiv gearbeitet wird.

## Teil der Gramps-Familie <a id="part-of-the-gramps-family"></a>

Gramps Connect liest und schreibt dieselben Dateiformate wie Gramps
Desktop und gramps-web (GEDCOM und Gramps XML), sodass ein Stammbaum
frei zwischen allen dreien wechseln kann.

![Das Gramps-Ökosystem](images/gramps-repo-map.svg)
