<!-- translated-from-sha: f13b9a633713 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Overview) · [Español](Overview.es) · [Français](Overview.fr) · [Nederlands](Overview.nl) · [简体中文](Overview.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Übersicht

Gramps Connect ist eine HTML-basierte Möglichkeit, an einem mit
[Gramps](https://gramps-project.org/), der freien Ahnenforschungs-Software,
angelegten Stammbaum zu arbeiten. Es folgt demselben Layout und Vokabular
wie Gramps selbst — wer Gramps schon kennt, sollte sich sofort
zurechtfinden, statt ein völlig neues Programm lernen zu müssen. Zwei
Dinge zeichnen es aus: es bleibt auch bei sehr großen Stammbäumen schnell,
und es ist darauf ausgelegt, dass mehrere Personen gleichzeitig am
selben Stammbaum arbeiten.

Es gibt zwei Varianten. Eine eigenständige Version läuft komplett auf dem
eigenen Rechner — eine echte Alternative zu Gramps Desktop für die
tägliche Arbeit am eigenen Stammbaum, keine eingeschränkte Vorschau von
irgendetwas anderem, und nichts, was man darin tut, wird irgendwohin
gesendet (siehe [Installation](Installing.de)). Eine geteilte, gehostete
Version lässt eine ganze Familie sich einloggen und gemeinsam an einem
Stammbaum arbeiten — hier kommen die unten beschriebenen
Live-Zusammenarbeits-Funktionen erst richtig zur Geltung (siehe
[Bereitstellung](Deploying.de)). So oder so ist die Oberfläche dieselbe —
der einzige Unterschied ist, ob noch jemand anderes gleichzeitig im
Stammbaum ist.

## Gemeinsam arbeiten <a id="working-together"></a>

Mehrere Personen können gleichzeitig an einem Stammbaum arbeiten. Sie sehen
die Änderungen der anderen, während sie passieren, jeder Datensatz führt
einen Verlauf darüber, wer was geändert hat, und Diskussionen lassen sich
an die Datensätze hängen, um die es geht.

Siehe [Gemeinsam arbeiten](Working-Together.de) und [Nachrichten](Messaging.de).

## Die Geschichte erzählen <a id="telling-the-story"></a>

Erzeugen Sie für jede Person oder Familie eine bearbeitbare
Lebensgeschichte, führen Sie ein Familienblog, vergleichen Sie zwei Fotos
und markieren Sie die Personen auf einem Foto, sodass ein Klick zu ihnen
führt.

Siehe [Geschichten und Fotos](Stories-and-Photos.de).

## Den Stammbaum erkunden <a id="exploring-your-tree"></a>

- **Durchstöbern und suchen.** Von einer Liste in alles hineingehen, was zu
  einem Datensatz gehört, ohne den Überblick zu verlieren, den ganzen
  Stammbaum auf einmal durchsuchen und Filter durch Auswählen von Regeln
  aus einer Liste statt durch Schreiben von Abfragen erstellen. Siehe
  [Suche und Filter](Search-and-Filters.de) und [GOQL](GOQL.de) für die
  Abfragesprache dahinter.
- **Diagramme.** Vorfahren- und Nachkommendiagramme, ein Fächerdiagramm,
  das sich nach Lebensdauer einfärben und drehen lässt, und ein
  Generationen-Diagramm, das ganze Geschwisterreihen zeigt. Jedes lässt
  sich als PNG, JPEG, SVG oder PDF exportieren. Siehe [Diagramme](Charts.de).
- **Karten.** Sehen, wo Ereignisse stattfanden, auf eine historische Karte
  umschalten, Grenzen und Wege zeichnen, alte Karten über das Gelände legen
  und Orte bei Wikidata nachschlagen. Siehe [Karten](Maps.de).

## Einstellungen und Verwaltung <a id="settings-and-administration"></a>

Der Eigentümer eines Stammbaums legt fest, wie Daten, Namen und Orte für
alle geschrieben werden, verwaltet Benutzer und wählt Gramps-ID-Formate;
Einstellungen lassen sich aus Gramps Desktop importieren. Sie können auch
API-Schlüssel für andere Programme anlegen, und das Hilfe-Menü enthält
Systeminformationen für Fehlerberichte und dieses Wiki.

Siehe [Verwaltung und Einstellungen](Administration-and-Settings.de).

## Bearbeitung <a id="editing"></a>

### Vollständige Bearbeitungsformulare <a id="full-editing-forms"></a>

Ein Klick auf die Bearbeiten-Schaltfläche eines Datensatzes öffnet sein
vollständiges Bearbeitungsformular: für eine Person, Familie, ein Ereignis
und so weiter. Damit ändern Sie die eigenen Angaben des Datensatzes (einen
Namen, ein Datum, eine Beschreibung) oder seine Verbindungen zu anderen
Datensätzen, etwa wie genau ein Kind mit seinen Eltern verwandt ist.

### Neue Datensätze anlegen <a id="creating-new-records"></a>

Die Schaltfläche zum Anlegen eines neuen Datensatzes des gerade
angezeigten Typs (eine neue Person, ein neuer Ort und so weiter) sitzt
direkt neben den Bearbeiten-/Löschen-Schaltflächen des Datensatzes, sodass
Hinzufügen und Bearbeiten des angezeigten Datensatzes am selben Ort sind.

### Medien hinzufügen <a id="adding-media"></a>

Ein neues Medienobjekt beginnt immer mit einer Datei. Die Schaltfläche
**Medien hinzufügen** der Medienliste oder **Hinzufügen → Medien
hinzufügen…** von überall öffnet die Dateiauswahl Ihres Rechners, und jede
gewählte Datei (Sie können mehrere wählen) wird ein eigenes Medienobjekt.

Sie können Dateien auch irgendwo auf die App ziehen. Sie werden an den
geöffneten oder ausgewählten Datensatz angehängt oder landen in der
Medienliste, wenn es keinen gibt.

### Schnelle Verknüpfungen mit „+“ und „−“ <a id="quick-links-with--and-"></a>

Für kleinere, alltägliche Änderungen hängen die Schaltflächen „+“ und „−“
eine vorhandene Fundstelle, ein Foto oder eine Person an, ohne ein ganzes
Formular zu öffnen, oder entfernen eine bereits verknüpfte. Sie ändern nur,
womit ein Datensatz verbunden ist, nicht seine eigenen Angaben.

Das „+“ jedes Abschnitts sitzt neben dessen Überschrift (mit der Maus
darüber sehen Sie, was es hinzufügt, z. B. „Kind hinzufügen“), sodass ein
Datensatz mit überwiegend leeren Abschnitten kompakt bleibt. Etiketten
werden ebenfalls in der Zeile ihrer Überschrift gezeigt, neben ihrem
eigenen „+“.

### Duplikate zusammenführen <a id="merging-duplicates"></a>

Wählen Sie zwei Datensätze desselben Typs aus und wählen Sie
Zusammenführen. Siehe
[Datenmodell und Bearbeitung](Data-Model-and-Editing.de#merging-duplicate-records)
dafür, wie Konflikte behandelt werden.

Noch ist nicht jedes Feld jedes Datensatztyps bearbeitbar. Siehe
[Datenmodell und Bearbeitung](Data-Model-and-Editing.de) für den genauen
heutigen Stand.

## Community-Add-ons, geschrieben und bearbeitbar in Python <a id="community-add-ons-written-and-editable-in-python"></a>

Neben den eingebauten Funktionen gibt es einen Katalog kleiner Werkzeuge,
die andere geschrieben und geteilt haben: Verwandtschaftsrechner,
Statistiken, eigene Nachschlagefunktionen und mehr. Durchstöbern Sie ihn in
der App und installieren, aktualisieren oder entfernen Sie jedes davon mit
einem Klick.

Jedes Add-on ist ein echtes Python-Programm, das direkt in Ihrem Browser
läuft, ohne Installation und ohne Server. Sie können den Code jedes Add-ons
in der App öffnen und ändern oder ein neues von Grund auf schreiben.

Manche sitzen in einem Bereich unter einer Liste und folgen dem, was Sie
dort auswählen; andere laufen über das Menü **Gramplets** in einem eigenen
Fenster und können minimiert weiterlaufen, während Sie arbeiten. Siehe
[Gramplets](Gramplets.de) und [Gramplets schreiben](Writing-Gramplets.de), um
eigene zu erstellen.

## Geschwindigkeit <a id="speed"></a>

Sobald Sie einen Teil Ihres Stammbaums angesehen haben, merkt sich die App
ihn, sodass Durchstöbern, Sortieren und Suchen danach sofort gehen, selbst
bei Stammbäumen mit Zehntausenden Personen. Siehe
[Architektur](Architecture.de#local-first-cache) dafür, wie der lokale Cache
das möglich macht.

## Noch im Wachsen <a id="still-growing"></a>

Gramps Connect wird aktiv weiterentwickelt, und manches gibt es noch
nicht. Siehe [Roadmap und bekannte Einschränkungen](Roadmap.de) für das
vollständigere Bild.

## Teil der Gramps-Familie <a id="part-of-the-gramps-family"></a>

Gramps Connect liest und schreibt dieselben Dateiformate wie Gramps
Desktop und gramps-web (GEDCOM und Gramps XML), sodass ein Stammbaum
frei zwischen allen dreien wechseln kann.

![Das Gramps-Ökosystem](images/gramps-repo-map.svg)
