<!-- translated-from-sha: 3ea153486a40 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Maps) · [Español](Maps.es) · [Français](Maps.fr) · [Nederlands](Maps.nl) · [简体中文](Maps.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Karten

Sehen Sie, wo Ereignisse stattfanden, zeichnen Sie auf der Karte und legen
Sie alte Karten über das echte Gelände.

![Die Orte von George VI auf der Karte, dann „In context“ mit den Orten aller anderen, herausgezoomt auf Europa, auf „Historical“ umgeschaltet und von 1952 auf 1553 zurückgezogen, als die Grenzen das Königreich Frankreich und die polnische Krone zeigen](images/maps.gif)

## Ereignisse auf der Karte <a id="events-on-the-map"></a>

Die Karte zeigt, wo die Ereignisse in Ihrem Stammbaum stattfanden.

### Koordinaten in jedem Gramps-Format <a id="coordinates-in-any-gramps-format"></a>

Breite und Länge eines Orts können in jeder Form geschrieben werden, die
Gramps Desktop akzeptiert: Dezimalgrad (`42.6986`), Grad, Minuten und
Sekunden (`42° 41′ 55″ N`, `N42º41'55"`), Dezimalminuten (`42°41.92'N`)
oder Doppelpunkt-Schreibweise (`42:41:55`). Jede wird genau dort
platziert, wo Gramps sie hinsetzt, einschließlich der Vorzeichen für Süd
und West.

Die Richtungsbuchstaben können auch die Ihrer Oberflächensprache sein, so
wie Gramps Desktop sie in seiner Sprache liest: `O` für West im
Französischen, `O` für Ost im Deutschen, `С`/`Ю`/`В`/`З` im Russischen,
`北纬`/`东经` im Chinesischen und so weiter. Da derselbe Buchstabe in
verschiedenen Sprachen Verschiedenes bedeuten kann, werden sie in der
Sprache gelesen, auf die Gramps Connect gerade eingestellt ist. Die
englischen N, S, E und W funktionieren immer, in jeder Sprache.

Der Ortseditor zeigt jeden Wert beim Tippen als Dezimalzahl in der
Vorschau, sodass Sie ihn vor dem Speichern prüfen können (siehe
[Datenmodell und Bearbeiten](Data-Model-and-Editing.de#checking-coordinates-as-you-type)).

## Historische Karten <a id="historical-maps"></a>

Schalten Sie das Aussehen der Karte so um, wie die Gegend in einer
historischen Epoche aussah, statt einer modernen Karte.

## Kartenüberlagerungen <a id="map-overlays"></a>

Eine Kartenüberlagerung ist etwas, das auf die Karte gezeichnet wird: die
Grenze eines Familienhofs, ein Weg, den jemand zurückgelegt hat, oder eine
alte Vermessungskarte oder ein Foto, über seine echte Lage gelegt.

### Überlagerungen gehören zu Orten <a id="overlays-belong-to-places"></a>

Jede Überlagerung gehört zu mindestens einem Ort und wird im eigenen
Abschnitt **Kartenüberlagerungen** dieses Orts hinzugefügt. Eine
Schaltfläche bietet sowohl das Zeichnen einer neuen Überlagerung als auch
das Anhängen einer bestehenden an.

Eine Überlagerung kann zu mehreren Orten gleichzeitig gehören (etwa eine
Grenze oder ein Weg, der mehr als einen umfasst). Sie kann nur nicht
zweimal an denselben Ort angehängt werden.

### Mit einer Kartendatei beginnen <a id="starting-from-a-map-file"></a>

Sie können auch mit einer Kartendatei beginnen, etwa einem GPS-Track eines
Spaziergangs zu einem Familiengrab oder einer von einer Kartenseite
heruntergeladenen Pfarreigrenze. Im Abschnitt Kartenüberlagerungen des
Orts wählt **+ → Kartendatei hochladen** eine oder mehrere `.kml`-,
`.geojson`- oder `.gpx`-Dateien.

Jede Datei wird genau so aufbewahrt, wie Sie sie hochgeladen haben, in der
gewöhnlichen Medienliste des Orts, und daneben wird daraus eine
Kartenüberlagerung erstellt. Die Überlagerung ist das, was auf der Karte
gezeichnet wird und was Sie bearbeiten. Das braucht Gramps Web API 3.24
oder neuer, um die Dateitypen zu erkennen.

#### Kartendateien, die schon im Stammbaum sind <a id="map-files-already-in-your-tree"></a>

Eine Kartendatei, die schon in Ihrem Stammbaum ist (als gewöhnliches
Medium hochgeladen oder in Gramps Desktop angehängt), hat stattdessen eine
Schaltfläche **Kartenüberlagerung erstellen**. Sie fügt die neue
Überlagerung jedem Ort hinzu, an den die Datei angehängt ist.

#### Was aus der Datei erhalten bleibt <a id="whats-kept-from-the-file"></a>

Überlagerungen behalten alles, was die Datei hatte: Namen,
Beschreibungen, die Zeiten eines GPS-Tracks, mehrteilige Formen und die
eigenen Farben der Datei, wo sie welche setzt. Höhenangaben werden nicht
übernommen.

Eine Form, der die Datei keine Farbe gab, bleibt beim Speichern im
Editor für Kartenüberlagerungen ohne Farbe, sodass sie immer in der
eigenen Farbe der Karte gezeichnet wird (die sich mit hellem und dunklem
Modus ändert), bis Sie ihr eine Farbe geben. Der Editor zeigt sie auch in
dieser Farbe.

Eine Form, die der Editor nicht ändern kann, etwa ein Gebiet mit einem Loch
oder eines, dessen Umriss sich selbst kreuzt, wird gestrichelt angezeigt
und genau so gespeichert, wie sie war.

### Zeichnen und Bearbeiten <a id="drawing-and-editing"></a>

Der Zeichen-Editor setzt Linien, Formen und Bilder. Eine Beschreibung ist
erforderlich, bevor eine Überlagerung gespeichert werden kann.

### Bildüberlagerungen <a id="image-overlays"></a>

Ziehen Sie die vier Ecken eines Bildes unabhängig voneinander (freie
Verzerrung), um es am echten Gelände auszurichten. Jede Bildüberlagerung
hat ihre eigene Deckkraft und Stapelreihenfolge, die entscheidet, welche
oben liegt, wenn sich mehrere überlappen, etwa eine alte Kreiskarte unter
einer genaueren Gemeindevermessung.

### Das Überlagerungen-Fenster <a id="the-overlays-panel"></a>

Nach dem Speichern listet ein Live-Fenster auf der Karte jede
Überlagerung, jedes gezeichnete Gebiet und jede Linie (einen Weg oder
GPS-Track) des geöffneten Orts *und* von allem, was er umschließt. Ein
geöffnetes Bundesland zeigt seine eigene Überlagerung neben denen jedes
seiner Landkreise.

Hat die nächste Ebene darunter keine eigenen Überlagerungen (etwa ein Land,
dessen Regionen keinen Umriss haben, dessen kleinere Gliederungen aber
schon), steigt das Fenster weiter ab, bis es eine vernünftige Anzahl von
Überlagerungen findet oder keine Orte mehr übrig sind.

Im Fenster können Sie:

- jede Überlagerung ausblenden,
- für den Rest dieser Sitzung eine andere Deckkraft ausprobieren, ein
  schneller Weg, eine moderne Karte mit einer alten zu vergleichen, ohne
  die gespeicherten Einstellungen anzutasten,
- auf eine Überlagerung klicken, um die Karte auf ihre volle Ausdehnung zu
  bringen.

Die Form oder das Bild eines untergeordneten Orts wird über der des
übergeordneten gezeichnet, sodass eine kleinere Überlagerung nie unter
einer größeren verschwindet, die sie umschließt.

### Wann eine Überlagerung erscheint <a id="when-an-overlay-appears"></a>

Der sichtbare Zeitraum einer Überlagerung kommt aus dem Datum des Orts,
von dem aus Sie sie betrachten. Ein Hofumriss ohne Datum ist immer zu
sehen, während eine alte Karte nur erscheint, wenn das Jahr des
historischen Modus in die Zeit fällt, in der der Name ihres Orts galt.

Überlagerungen aus verschiedenen Epochen an derselben Stelle brauchen
eigene Ortsdatensätze (einen für den Namen aus der Kreiszeit, einen für den
aus der Gemeindezeit, etwa), da das Datum eines Orts an seinem Namen hängt,
nicht an der Überlagerung.

### Koordinaten werden für Sie eingetragen <a id="coordinates-filled-in-for-you"></a>

Das Speichern einer Überlagerung trägt Koordinaten für jeden ihrer Orte
ein, der noch keine hat, anhand der Mitte dessen, was gezeichnet wurde. Ein
Ort, der nur angelegt wurde, um eine Hofgrenze oder einen Weg zu halten,
landet so auf der Karte, ohne dass Sie Breiten- und Längengrad
nachschlagen müssen.

Teilen sich mehrere Orte eine Überlagerung, wird jeder leicht um diese
Mitte verteilt, sodass sie weiterhin als eigene Markierungen erscheinen.
Vorhandene Koordinaten werden nie überschrieben.

## Markierungen an derselben Stelle <a id="markers-on-the-same-spot"></a>

Landen Markierungen doch einmal übereinander (nichts hindert zwei Orte,
von Hand dieselben Koordinaten zu bekommen), listet ein Klick auf ihre
gemeinsame Zahl die Orte darunter auf, sodass Sie einen auswählen können.

## Von einem Ort aus ankommen <a id="arriving-from-a-place"></a>

Kommen Sie von einem bestimmten Ort auf die Karte (über seinen eigenen
Link „Karte“ oder eine aus Wikidata importierte Überlagerung), öffnet sich
seine Detailkarte mit sichtbarer Überlagerung, benannt auf einem Chip in
der Kopfzeile. Ein Klick auf eine leere Kartenstelle zum Umsehen schließt
die Karte; ein Klick auf die Beschriftung des Chips bringt sie zurück,
ohne die Markierung erneut suchen zu müssen.

## Einen Ort bei Wikidata nachschlagen <a id="looking-up-a-place-on-wikidata"></a>

Beim Hinzufügen eines neuen Orts wird zuerst gefragt, wie Sie ihn
hinzufügen möchten: manuell oder aus Wikidata. Wikidata öffnet sofort die
Suche; manuell führt direkt zu den üblichen Feldern. Beim Bearbeiten eines
*bestehenden* Orts gibt es die Wikidata-Suche stattdessen als
Schaltfläche.

### Was eine Suche ausfüllt <a id="what-a-lookup-fills-in"></a>

Suchen Sie nach Namen und bestätigen Sie einen Treffer. Gramps Connect
trägt die Koordinaten des Orts ein und legt seine gesamte übergeordnete
Hierarchie auf einmal an oder verknüpft sie (Stadt, Kreis, Bundesland,
Land), jeweils mit eigenen Koordinaten, statt dass Sie jede Ebene von Hand
anlegen und verbinden.

### Namen und Titel aus Wikidata <a id="names-and-titles-from-wikidata"></a>

Jeder Ort bekommt nur seinen eigenen Namen („Indianapolis“), nie die ganze
Hierarchie, sodass automatische Ortstitel ihn in jedem Ortsformat unter
**Einstellungen** richtig zeigen. Sein gespeicherter Titel wird im aktiven
Ortsformat geschrieben, sodass er auch bei ausgeschalteten automatischen
Titeln gleich aussieht.

Namen kommen in der Sprache des aktiven Ortsformats, oder in der
Oberflächensprache, wenn das Format keine hat. Jede weitere Sprache, die
Ihre Ortsformate verwenden, wird als alternativer Name hinzugefügt, wenn
Wikidata in dieser Sprache einen anderen Namen hat, sodass ein deutsches
Format „München“ statt „Munich“ zeigt. Auch die Suche läuft in dieser
ersten Sprache. Für eine Sprache, in der Wikidata keinen Namen hat, wird
ein sprachneutraler oder englischer Name verwendet.

### Den Namen eines Orts aus Wikidata ersetzen <a id="replacing-a-places-name-from-wikidata"></a>

Das Nachschlagen eines Orts, der schon einen Namen hat, ändert diesen
Namen nie von selbst – er kann bewusst von dem bei Wikidata abweichen
(„Omas Hof bei Indianapolis“). Unterscheidet sich der vorhandene Name vom
ausgewählten Ort, bietet die Bestätigungsseite unter dem Ort selbst ein
Kästchen **Den Namen „…“ durch „…“ ersetzen** an (standardmäßig aus).

Ist es angehakt, bekommt der Ort den Namen von Wikidata und einen neuen
Titel im aktiven Ortsformat. Der alte Name geht nicht verloren: Er bleibt
als alternativer Name erhalten, sodass er weiterhin in der Suche und in
der Namensliste des Orts erscheint.

### Umrisse aus Wikidata <a id="outlines-from-wikidata"></a>

Ein Kontrollkästchen auf dem Bestätigungsbildschirm (standardmäßig an)
holt außerdem einen Umriss aus Wikidata, falls vorhanden, für jede neu
angelegte Ebene *und* für den hinzugefügten Ort. Ein so hinzugefügtes
Bundesland oder Land zeigt seine tatsächliche Grenze auf der Karte statt
nur einer Stecknadel, wie eine von Hand gezeichnete Überlagerung.

Jeder Umriss wird mit einer Farbe gefüllt: einem Farbton je Ortstyp (Land,
Bundesland, Kreis, Stadt, ...), sodass jeder Kreis neben dem Umriss eines
Bundeslands als dieselbe Familie erkennbar ist, abgestuft nach der
Wikidata-ID des Orts, sodass benachbarte Orte desselben Typs dennoch
unterscheidbar bleiben. Der Umriss trägt den Namen des Orts, sowohl in der
Medienbeschreibung der Überlagerung als auch im Überlagerungen-Fenster.

Das Nachschlagen eines Orts, der schon seinen Wikidata-Umriss hat, hängt
keinen zweiten an; die vorhandene Überlagerung und alle Änderungen daran
bleiben, wie sie sind.
