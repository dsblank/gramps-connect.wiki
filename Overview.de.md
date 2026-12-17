<!-- translated-from-sha: 54717b9cebd7 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Overview) · [Español](Overview.es) · [Français](Overview.fr) · [Nederlands](Overview.nl) · [简体中文](Overview.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Übersicht

Gramps Connect ist eine HTML-basierte Möglichkeit, an einem Stammbaum zu
arbeiten, der mit [Gramps](https://gramps-project.org/), der freien
Genealogie-Software, erstellt wurde. Es folgt demselben Aufbau und
denselben Begriffen wie Gramps selbst. Wer Gramps schon benutzt hat, sollte
sich also gleich zurechtfinden, statt ein anderes Programm neu lernen zu
müssen. Zwei Dinge zeichnen es aus: Es bleibt auch bei sehr großen
Stammbäumen schnell, und es ist dafür gebaut, dass mehrere Personen
gleichzeitig am selben Stammbaum arbeiten.

Es gibt zwei Formen. Eine eigenständige Version läuft vollständig auf
deinem eigenen Rechner. Sie ist eine echte Alternative zu Gramps Desktop
für die tägliche Arbeit am eigenen Stammbaum, keine eingeschränkte
Vorschau, und nichts, was du darin tust, wird irgendwohin geschickt (siehe
[Installation](Installing.de)). Eine geteilte, gehostete Version lässt eine
ganze Familie sich anmelden und gemeinsam an einem Stammbaum arbeiten; dort
kommen die unten beschriebenen Funktionen für die Zusammenarbeit voll zur
Geltung (siehe [Bereitstellung](Deploying.de)). Die Oberfläche ist in beiden
Fällen dieselbe. Der einzige Unterschied ist, ob noch jemand mit dir im
Stammbaum ist.

## Gemeinsam arbeiten <a id="working-together"></a>

Mehrere Personen können gleichzeitig an einem Stammbaum arbeiten. Ihr seht
die Änderungen der anderen, während sie passieren, jeder Datensatz führt
einen Verlauf darüber, wer was geändert hat, und Diskussionen lassen sich
an die Datensätze hängen, um die es geht.

Siehe [Gemeinsam arbeiten](Working-Together.de) und [Nachrichten](Messaging.de).

## Die Geschichte erzählen <a id="telling-the-story"></a>

Erstelle eine bearbeitbare Lebensgeschichte für jede Person oder Familie,
führe einen Familienblog, vergleiche zwei Fotos und markiere die Personen
auf einem Foto, sodass ein Klick dich zu ihnen bringt.

Siehe [Geschichten und Fotos](Stories-and-Photos.de).

## An einer Forschungsfrage arbeiten <a id="working-on-a-research-question"></a>

Die Beweistafel ist eine Pinnwand wie bei Detektiven, für eine einzige
Frage, etwa „Wer waren die Eltern von Ruth Carter?“. Hefte die beteiligten
Personen und Datensätze an, verbinde sie mit Fäden, mache aus einem Foto
oder Dokument Datensätze, die es als Beleg anführen, und speichere, wenn
der Fall hält. Bis dahin kommt nichts in den Stammbaum.

Siehe [Beweistafel](Evidence-Board.de).

## Den Stammbaum erkunden <a id="exploring-your-tree"></a>

- **Blättern und suchen.** Gehe von einer Liste aus zu allem, was mit
  einem Datensatz zusammenhängt, ohne deine Stelle zu verlieren, durchsuche
  den ganzen Stammbaum auf einmal und baue Filter, indem du Regeln aus einer
  Liste wählst, statt Abfragen zu schreiben. Siehe
  [Suche und Filter](Search-and-Filters.de) und [GOQL](GOQL.de) für die
  Abfragesprache dahinter.
- **Diagramme.** Vorfahren- und Nachkommendiagramme, ein Fächerdiagramm,
  das du nach Lebensdauer einfärben und drehen kannst, und ein
  Generationendiagramm, das ganze Reihen von Geschwistern zeigt. Jedes
  lässt sich als PNG, JPEG, SVG oder PDF exportieren. Siehe
  [Diagramme](Charts.de).
- **Karten.** Sieh, wo Ereignisse stattfanden, wechsle zu einer
  historischen Karte, zeichne Grenzen und Wege, lege alte Karten über das
  Gelände und schlage Orte in Wikidata nach. Siehe [Karten](Maps.de).

## Einstellungen und Verwaltung <a id="settings-and-administration"></a>

Wer einen Stammbaum besitzt, legt für alle fest, wie Daten, Namen und Orte
geschrieben werden, verwaltet die Benutzer und wählt die Formate der
Gramps-IDs; Einstellungen lassen sich aus Gramps Desktop übernehmen. Du
kannst auch API-Schlüssel für andere Programme anlegen, und das Menü
**Hilfe** enthält Systeminformationen für Fehlerberichte und dieses Wiki.

Siehe [Verwaltung und Einstellungen](Administration-and-Settings.de).

## Bearbeiten <a id="editing"></a>

### Vollständige Bearbeitungsdialoge <a id="full-editing-forms"></a>

Ein Klick auf die Schaltfläche zum Bearbeiten öffnet bei jedem Datensatz
seinen vollständigen Bearbeitungsdialog: für eine Person, eine Familie, ein
Ereignis und so weiter. Damit änderst du die eigenen Angaben des
Datensatzes (einen Namen, ein Datum, eine Beschreibung) oder seine
Verbindungen zu anderen Datensätzen, etwa wie genau ein Kind zu seinen
Eltern steht.

### Neue Datensätze anlegen <a id="creating-new-records"></a>

Die Schaltfläche zum Anlegen eines neuen Datensatzes des Typs, den du
gerade durchsiehst (eine neue Person, ein neuer Ort usw.), sitzt direkt
neben den Schaltflächen **Bearbeiten**/**Löschen** des Datensatzes. Einen
hinzuzufügen und mit dem angezeigten zu arbeiten, geschieht also an
derselben Stelle.

### Medien hinzufügen <a id="adding-media"></a>

Ein neues Medium beginnt immer mit einer Datei. Die Schaltfläche **Medien
hinzufügen** in der Medienliste, oder **Hinzufügen → Medien hinzufügen …**
von überall, öffnet die Dateiauswahl deines Rechners, und jede gewählte
Datei (du kannst mehrere wählen) wird zu einem eigenen Medium.

Du kannst Dateien auch an beliebiger Stelle auf die App ziehen. Die Dateien
werden an den geöffneten oder ausgewählten Datensatz gehängt oder landen in der
Medienliste, wenn keiner da ist.

### Schnelle Verknüpfungen mit „+“ und „−“ <a id="quick-links-with--and-"></a>

Für kleinere, alltägliche Änderungen hängen die Schaltflächen „+“ und „−“
eine Fundstelle, ein Foto oder eine Person an, ohne einen ganzen Dialog zu
öffnen, oder entfernen eine schon verknüpfte. „+“ kann einen vorhandenen
Datensatz anhängen oder einen neuen anlegen. In beiden Fällen ändert es
nicht die eigenen Angaben des Datensatzes, nur, womit er verbunden ist.

Das „+“ jedes Abschnitts sitzt neben seiner Überschrift (fahre mit der Maus
darüber, um zu sehen, was es hinzufügt, z. B. „Ein Kind hinzufügen“). So
bleibt ein Datensatz mit überwiegend leeren Abschnitten kompakt. Auch
Etiketten stehen auf der Zeile ihrer Überschrift, neben ihrem eigenen „+“.

### Doppelte zusammenführen <a id="merging-duplicates"></a>

Wähle zwei Datensätze desselben Typs und dann **Zusammenführen**. Wie
Widersprüche behandelt werden, steht unter
[Datenmodell und Bearbeitung](Data-Model-and-Editing.de#merging-duplicate-records).

Noch ist nicht jedes Feld jedes Datensatztyps bearbeitbar. Was heute genau
abgedeckt ist, steht unter
[Datenmodell und Bearbeitung](Data-Model-and-Editing.de).

## Add-ons aus der Gemeinschaft, in Python geschrieben und änderbar <a id="community-add-ons-written-and-editable-in-python"></a>

Neben den eingebauten Funktionen gibt es einen Katalog kleiner Werkzeuge,
die andere geschrieben und geteilt haben: Verwandtschaftsrechner,
Statistiken, eigene Nachschlagewerkzeuge und mehr. Du durchsuchst ihn in
der App und installierst, aktualisierst oder entfernst jedes davon mit
einem Klick.

Jedes Add-on ist ein echtes Python-Programm, das direkt in deinem Browser
läuft, ohne Installation und ohne Server. Du kannst den Code jedes Add-ons
in der App öffnen und ändern oder ein neues von Grund auf schreiben.

Manche sitzen in einem Bereich unter einer Liste und folgen dem, was du
dort auswählst; andere starten über das Menü **Gramplets** in einem eigenen
Fenster und können minimiert weiterlaufen, während du arbeitest. Siehe
[Gramplets](Gramplets.de) und [Gramplets schreiben](Writing-Gramplets.de), um
eigene zu erstellen.

## Geschwindigkeit <a id="speed"></a>

Sobald du einen Teil deines Stammbaums angesehen hast, merkt sich die App
ihn. Blättern, Sortieren und Suchen fühlen sich danach sofort an, auch bei
Stammbäumen mit Zehntausenden Personen. Wie der lokale Zwischenspeicher
das möglich macht, steht unter
[Architektur](Architecture.de#local-first-cache).

## Wächst noch <a id="still-growing"></a>

Gramps Connect wird aktiv weiterentwickelt, und manches fehlt noch. Das
vollständigere Bild steht unter
[Roadmap und bekannte Einschränkungen](Roadmap.de).

## Teil der Gramps-Familie <a id="part-of-the-gramps-family"></a>

Gramps Connect liest und schreibt dieselben Dateiformate wie Gramps Desktop
und gramps-web (GEDCOM und Gramps XML), sodass ein Stammbaum frei zwischen
ihnen allen wandern kann.

![Das Gramps-Ökosystem](images/gramps-repo-map.svg)
