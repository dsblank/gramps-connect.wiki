<!-- translated-from-sha: edb952b19de3 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Maps) · [Español](Maps.es) · [Français](Maps.fr) · [Nederlands](Maps.nl) · [简体中文](Maps.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Karten

Sieh, wo Ereignisse stattfanden, zeichne auf der Karte und lege alte Karten
über das echte Gelände.

![Die Orte von Georg VI. auf der Karte, dann kommen mit „Im Zusammenhang“ die aller anderen hinzu, herausgezoomt auf Europa, auf „Historisch“ umgeschaltet und von 1952 zurück auf 1553 gezogen, als die Grenzen das Königreich Frankreich und die Polnische Krone zeigen](images/maps.gif)

## Ereignisse auf der Karte <a id="events-on-the-map"></a>

Die Karte zeigt, wo die Ereignisse in deinem Stammbaum stattfanden.

### Gefilterte Listen blenden nichts aus <a id="filtered-lists-dont-hide-anything"></a>

Karte und Zeitleiste umfassen immer den ganzen Stammbaum. Eine Suche oder
ein Filter in der Liste der Ereignisse, Orte oder Medien verkleinert nur
diese Liste: Die Markierungen auf der Karte und die Ereignisse auf der
Zeitleiste bleiben, wie sie waren, und das Aufheben des Filters ändert
nichts daran.

Dasselbe gilt für Diagramme und das Beziehungsdiagramm. Eine Person,
Familie oder ein Vorfahre, die in einer gefilterten Personen- oder
Familienliste fehlen, erscheinen dort weiterhin mit Namen und Daten.

### Koordinaten in jedem Gramps-Format <a id="coordinates-in-any-gramps-format"></a>

Breite und Länge eines Ortes lassen sich in jeder Form schreiben, die
Gramps Desktop annimmt: Dezimalgrad (`42.6986`), Grad, Minuten und Sekunden
(`42° 41′ 55″ N`, `N42º41'55"`), Dezimalminuten (`42°41.92'N`) oder mit
Doppelpunkten (`42:41:55`). Jede wird genau dort platziert, wo Gramps sie
hinsetzt, einschließlich der Vorzeichen für Süden und Westen.

Die Richtungsbuchstaben dürfen auch die deiner Oberflächensprache sein, so
wie Gramps Desktop sie in seiner Sprache liest: `O` für Westen auf
Französisch, `O` für Osten auf Deutsch, `С`/`Ю`/`В`/`З` auf Russisch,
`北纬`/`东经` auf Chinesisch und so weiter. Weil derselbe Buchstabe in
verschiedenen Sprachen Verschiedenes bedeuten kann, werden sie in der
Sprache gelesen, auf die Gramps Connect gerade eingestellt ist. Die
englischen N, S, E und W funktionieren immer, in jeder Sprache.

### Nur die Orte aus bestimmten Jahren zeigen <a id="show-only-the-places-from-certain-years"></a>

Schalte über der Karte **Orte mit Ereignissen in** ein und zieh beide Enden
des Schiebereglers, um einen Zeitraum zu wählen. Auf der Karte bleiben nur
Orte, an denen in diesen Jahren etwas geschah. Die Karte darunter ändert
sich nicht.

## Historische Karten <a id="historical-maps"></a>

Stelle das Aussehen der Karte so um, dass die Gegend aussieht wie in einer
historischen Epoche, statt wie auf einer modernen Karte.

Wähle **Historisch** über der Karte und stelle dann das **Kartenjahr** mit
dem Schieberegler ein oder tippe ein Jahr. Grenzen und Straßen werden zu
denen dieses Jahres, ebenso alle
[Überlagerungen mit Daten](#when-an-overlay-appears). Orte werden dabei
nicht ausgeblendet.

Das ist unabhängig von **Orte mit Ereignissen in**, du kannst also beides
verwenden: etwa die Orte von 1850 bis 1900 auf einer Karte von 1840.

Das Kartenjahr umfasst die Jahre der Ereignisse auf der Karte. Wählst du
einen Ort aus, dessen Überlagerungen frühere oder spätere Daten haben,
reicht es auch bis zu diesen.

## Kartenüberlagerungen <a id="map-overlays"></a>

Eine Kartenüberlagerung ist etwas, das auf die Karte gezeichnet ist: die
Grenze eines Familienhofs, ein Weg, den jemand gegangen ist, oder eine
alte Vermessungskarte oder ein Foto, über seine wirkliche Lage gelegt.

### Überlagerungen gehören zu Orten <a id="overlays-belong-to-places"></a>

Jede Überlagerung gehört zu mindestens einem Ort und wird im eigenen
Abschnitt **Kartenüberlagerungen** dieses Ortes hinzugefügt. Eine
Schaltfläche bietet beides an: eine neue Überlagerung zeichnen oder eine
vorhandene anhängen.

Eine Überlagerung kann zu mehreren Orten gleichzeitig gehören (etwa eine
Grenze oder ein Weg, der mehr als einen umfasst). Sie kann nur nicht
zweimal an denselben Ort gehängt werden.

### Mit einer Kartendatei beginnen <a id="starting-from-a-map-file"></a>

Du kannst auch mit einer Kartendatei beginnen, etwa einem GPS-Track eines
Spaziergangs zu einem Familiengrab oder einer Pfarreigrenze, die von einer
Kartenseite heruntergeladen wurde. Im Abschnitt **Kartenüberlagerungen**
des Ortes wählt **+ → Kartendatei hochladen** eine oder mehrere Dateien
vom Typ `.kml`, `.kmz`, `.geojson` oder `.gpx`.

Jede Datei wird genau so aufbewahrt, wie du sie hochgeladen hast, in der
gewöhnlichen Medienliste des Ortes, und daneben wird eine
Kartenüberlagerung daraus erstellt. Die Überlagerung ist das, was auf der
Karte zeichnet und was du bearbeitest. Damit die Dateitypen erkannt
werden, braucht es Gramps Web API 3.24 oder neuer.

#### Kartendateien, die schon im Stammbaum sind <a id="map-files-already-in-your-tree"></a>

Eine Kartendatei, die schon in deinem Stammbaum ist (als gewöhnliches
Medium hochgeladen oder in Gramps Desktop angehängt), hat stattdessen eine
Schaltfläche **Kartenüberlagerung erstellen**. Sie fügt die neue
Überlagerung jedem Ort hinzu, an dem die Datei hängt.

#### Was aus der Datei übernommen wird <a id="whats-kept-from-the-file"></a>

Überlagerungen behalten alles, was die Datei hatte: Namen, Beschreibungen,
die Zeiten eines GPS-Tracks, mehrteilige Formen und die eigenen Farben der
Datei, wo sie welche festlegt. Höhenangaben werden nicht übernommen.

Bilder in einer `.kmz`-Datei, etwa eine gescannte Karte, die über das
Gelände gelegt ist, werden ausgelassen, und eine Meldung sagt dir das. Um
ein solches Bild auf der Karte zu zeigen, füge es deinen Medien hinzu und
platziere es als [Bildüberlagerung](#image-overlays).

Eine Form, der die Datei keine Farbe gab, bleibt beim Speichern im Editor
für Kartenüberlagerungen ohne Farbe. Sie wird also immer in der eigenen
Farbe der Karte gezeichnet (die sich mit hellem und dunklem Modus ändert),
bis du ihr eine gibst. Auch der Editor zeigt sie in dieser Farbe.

Eine Form, die der Editor nicht ändern kann, etwa eine Fläche mit Loch oder
eine, deren Umriss sich selbst kreuzt, wird gestrichelt angezeigt und genau
so gespeichert, wie sie war.

### Den Umriss eines Ortes finden <a id="finding-a-places-outline"></a>

Du kannst die wirkliche Grenze eines Countys, Bundesstaats, Landes oder
anderen Ortes auf die Karte bringen, ohne nach einer Kartendatei zu
suchen. Öffne den Ort und wähle in seinem Abschnitt Kartenüberlagerungen
**+ → Umriss suchen**.

Beim Öffnen ist der Name des Ortes schon gesucht, in zwei Quellen zugleich:

- **Atlas**: Countys, Bundesstaaten und Territorien der Vereinigten
  Staaten, mit jeder Fassung ihrer Grenzen. Siehe
  [unten](#us-county-and-state-outlines-over-time).
- **Wikidata**: Orte in aller Welt. Meist sind es die heutigen Grenzen, und
  das steht dann auch dabei. Countys, Bundesstaaten und Länder haben oft
  einen Umriss, die meisten Städte und Gemeinden aber nicht.

Jeder Treffer sagt, aus welcher der beiden Quellen er stammt und wann oder
wo er ist, und die zu deinem Ort passenden stehen zuerst. Ist der
gewünschte nicht dabei, tippe einen anderen Namen und ergänze einen
Bundesstaat oder ein Land, um die Suche einzugrenzen.

Wähle einen Treffer, um ihn gezeichnet zu sehen, mit einem Punkt dort, wo
die Koordinaten des Ortes liegen. **Umriss hinzufügen** legt ihn auf den
Ort, und die Meldung danach hat ein **Rückgängig machen**.

Bevor du einen hinzufügst, sagt dir das Fenster:

- welche Überlagerungen der Ort schon hat. Ein Umriss aus derselben Quelle
  ist mit **Bereits hinzugefügt** markiert und lässt sich nicht zweimal
  hinzufügen.
- wenn ein Umriss nach dem eines anderen Ortes aussieht. Decatur Township in
  Indiana liegt im Marion County; wählst du den Umriss des Decatur County
  in einem anderen Teil des Bundesstaats, kommt eine Warnung. Hinzufügen
  kannst du ihn trotzdem. Diese Prüfung kennt nur Countys und
  Bundesstaaten der Vereinigten Staaten und setzt voraus, dass der Ort in
  deinem Stammbaum in seinem County oder Bundesstaat liegt.
- wenn die Koordinaten des Ortes nicht innerhalb des Umrisses liegen.

Hat keine der beiden Quellen einen Umriss, kannst du
[einen zeichnen](#drawing-and-editing) oder eine Kartendatei hochladen.

### Umrisse von US-Countys und Bundesstaaten im Lauf der Zeit <a id="us-county-and-state-outlines-over-time"></a>

Countys in den Vereinigten Staaten wurden geteilt, zusammengelegt und
umbenannt, manche davon Dutzende Male, und Bundesstaaten entstanden aus
viel größeren Territorien. Die Atlas-Umrisse in **Umriss suchen** enthalten
jede Fassung einer Grenze und ändern sich mit dem Jahr der historischen
Karte.

Vorgeschlagen wird der mit dem Namen des Ortes; der Typ des Ortes, sein
Bundesstaat oder seine Koordinaten helfen, die vielen Washingtons und
Jeffersons zu unterscheiden. Ist es nicht der gewünschte, tippe einen
Namen. Auch ein früherer Name geht: „Cass, Georgia“ findet Bartow County.

Die Vorschau zeigt, wie sich die Grenze geändert hat. Verschiebe den
Regler, um ihre Fassungen durchzugehen, jede mit ihren Daten und dem, was
geschah („CASS renamed BARTOW“). **Umriss hinzufügen** legt dann alle
zusammen als eine Überlagerung auf den Ort.

Um das zu sehen, öffne den Ort auf der Karte, schalte die Karte auf
Historisch und verschiebe das Jahr. Eine Karte, die kein bestimmtes Jahr
zeigt, hat die neueste Fassung.

Der Umriss eines Bundesstaats beginnt mit dem Territorium oder der
Republik, die er vorher war. Iowa beginnt also als Iowa-Territorium, das
bis Kanada reichte. Territorien, die aufgeteilt oder umbenannt wurden,
haben eigene Umrisse: Versuche „Dakota Territory“, „Northwest Territory“,
„Orleans Territory“ oder „Louisiana Purchase“.

Gut zu wissen:

- Bundesstaaten und Territorien beginnen 1783, am Ende des
  Unabhängigkeitskriegs. Umrisse der britischen Kolonien als Ganzes gibt es
  nicht, aber viele Countys der Kolonialzeit sind dabei, manche ab den
  1630er-Jahren.
- Die Umrisse stammen aus dem
  [Atlas of Historical County Boundaries](https://publications.newberry.org/ahcb/)
  der Newberry Library. Er endet im Jahr 2000, neuere Änderungen und
  Countys fehlen also.
- Die Linien sind vereinfacht und weichen meist höchstens etwa 80 Meter von
  den genauen des Atlas ab. Das reicht, um zu sehen, in welchem County eine
  Stadt lag, aber nicht, um zu entscheiden, auf welcher Seite einer Grenze
  ein Haus stand.
- Heruntergeladen werden sie von
  [einer Website auf GitHub](https://github.com/dsblank/historical-county-outlines),
  die nur erfährt, welchen Umriss du dir ansiehst.

### US-Landvermessungsparzellen <a id="us-land-survey-parcels"></a>

Landpatente und viele Grundstücksurkunden in den Vereinigten Staaten nennen
keine Adresse. Darin steht, wo eine Farm in der staatlichen Landvermessung
liegt: „the NW¼ of the SW¼ of Section 14, Township 5 North, Range 5 East of
the 3rd Principal Meridian“. Daraus kannst du einen Umriss auf der Karte
machen.

Öffne den Ort der Farm und wähle in seinem Abschnitt Kartenüberlagerungen
**+ → US-Landvermessungsparzelle**. Füge die Beschreibung ein oder fülle
Bundesstaat, Township, Range, Section und Teil selbst aus. Der Bundesstaat
ist schon ausgefüllt, wenn der Ort der Farm in einem liegt. Die Zeichnung
zeigt die Parzelle in ihrer Section, mit einem Punkt dort, wo die
Koordinaten des Ortes liegen, und **Umriss hinzufügen** legt sie auf den
Ort.

- **Teil** ist ein Viertel oder eine Hälfte, oder mehrere, so wie die
  Urkunde sie schreibt: „SE¼“, „NW¼ SW¼“ (das nordwestliche Viertel *des*
  südwestlichen Viertels), „N½ SE¼“ oder „Lot 3“. Lass das Feld leer für die
  ganze Section, und lass auch die Section leer für die ganze Township.
- **Meridian** erscheint, wenn ein Bundesstaat mehr als eine Township mit
  denselben Nummern hat. Sagen weder die Beschreibung noch die Koordinaten
  des Ortes, welche es ist, wählst du sie aus.
- **Weitere Parzelle hinzufügen** ist für eine Farm aus mehreren Parzellen.
  Alle werden zusammen als eine Überlagerung hinzugefügt. Von einer
  Beschreibung, die mehrere nennt, wird nur die erste gelesen; füge die
  anderen also einzeln hinzu.
- Hat der Ort keine Koordinaten, werden sie auf die Mitte der ersten
  Parzelle gesetzt, außer du entfernst den Haken dafür.

Die Meldung danach hat ein **Rückgängig machen**, das den Umriss und die
gesetzten Koordinaten zurücknimmt. Auf der Karte zeigt der Bereich
Überlagerungen jede Parzelle mit der Beschreibung, die du eingefügt hast.

Gut zu wissen:

- Die Umrisse stammen vom
  [Bureau of Land Management](https://gis.blm.gov/arcgis/rest/services/Cadastral/BLM_Natl_PLSS_CadNSDI/MapServer).
  Dorthin werden die gesuchte Township und Section gesendet, sonst nichts
  aus deinem Stammbaum.
- Vielerorts gibt es dort nur ganze Sections. Ein Viertel oder eine Hälfte
  wird dann durch gleichmäßiges Teilen der Section berechnet und ist mit
  **Ungefähr** markiert.
- Ein nummeriertes Lot wird nur gefunden, wo das Bureau seinen Umriss hat.
  Wo nicht, kannst du stattdessen die ganze Section hinzufügen.
- Es ist die Vermessung nach heutigem Kartenstand, die von der
  ursprünglichen etwas abweichen kann. Verwende sie nicht, um eine
  Grundstücksgrenze zu klären.
- 30 Bundesstaaten wurden so vermessen. Die ursprünglichen dreizehn
  Kolonien, Texas, Kentucky, Tennessee und einige andere nicht, ebenso wenig
  Land, das durch seine Ecken und Nachbarn beschrieben ist („beginning at a
  white oak…“).

### Zeichnen und bearbeiten <a id="drawing-and-editing"></a>

Der Zeichen-Editor setzt Linien, Formen und Bilder. Bevor eine
Überlagerung gespeichert werden kann, braucht sie eine Beschreibung.

### Bild-Überlagerungen <a id="image-overlays"></a>

Ziehe die vier Ecken eines Bildes unabhängig voneinander (freies
Verzerren), um es am echten Gelände auszurichten. Jede Bild-Überlagerung
hat ihre eigene Deckkraft und Stapelreihenfolge, die entscheidet, welche
oben liegt, wenn sich mehrere überlappen, etwa eine alte Kreiskarte unter
einer genaueren Vermessung einer Gemeinde.

Ein neu hinzugefügtes Bild heißt zunächst wie seine eigene
Medienbeschreibung; unter diesem Namen führt es der Bereich
**Überlagerungen**. Ändere oder lösche ihn im Namensfeld der Überlagerung.

### Der Bereich „Überlagerungen“ <a id="the-overlays-panel"></a>

Nach dem Speichern listet ein Bereich auf der Karte jede Überlagerung,
jede gezeichnete Fläche und jede Linie (einen Weg oder einen GPS-Track)
des geöffneten Ortes *und* von allem, was er umschließt, und hält sich
dabei aktuell. Wer ein Bundesland öffnet, sieht dessen eigene Überlagerung
neben denen jedes seiner Kreise.

Hat die nächste Ebene darunter keine eigenen Überlagerungen (etwa ein
Land, dessen Regionen keinen Umriss haben, dessen kleinere Einheiten aber
schon), steigt der Bereich weiter hinab, bis er eine sinnvolle Zahl von
Überlagerungen findet oder keine Orte mehr übrig sind.

Im Bereich kannst du:

- jede Überlagerung ausblenden,
- für den Rest dieser Sitzung eine andere Deckkraft ausprobieren, ein
  schneller Weg, eine moderne Karte mit einer alten zu vergleichen, ohne
  die gespeicherten Einstellungen anzufassen,
- eine Überlagerung anklicken, damit die Karte zu ihrer vollen Ausdehnung
  fliegt.

Wird die Deckkraft einer gezeichneten Fläche ganz auf 0 % gesenkt, bleibt
nur ihr Umriss. Das hilft, wenn sich mehrere Umrisse überlappen (ein Land,
seine Bundesländer und deren Kreise) und die Füllungen die Karte darunter
verdecken würden.

Zuerst stehen Bilder, dann gezeichnete Flächen, dann Linien. Flächen und
Linien folgen der Reihenfolge, in der sie auf der Karte gezeichnet werden:
zuerst der geöffnete Ort, dann die Orte darin, Ebene für Ebene (ein Land,
dann seine Bundesländer, dann deren Kreise).

Jede Zeile zeigt den eigenen Namen des Elements. Hochgeladene
Kartendateien haben oft keine Namen an ihren Formen, deshalb verwendet ein
unbenanntes Element stattdessen die Medienbeschreibung seiner
Überlagerung (etwa „Indiana 1817“). Hat eine Datei mehrere unbenannte
Elemente, werden sie nummeriert: „Indiana 1817 (1)“, „(2)“ und so weiter.

Die Form oder das Bild eines untergeordneten Ortes wird über der seines
übergeordneten gezeichnet, sodass eine kleinere Überlagerung nie unter
einer größeren verschwindet, die sie umschließt.

### Wann eine Überlagerung erscheint <a id="when-an-overlay-appears"></a>

Formen und Bilder folgen dem Jahr der historischen Karte auf verschiedene
Weise:

- **Eine Form** (eine Region, Linie oder ein Punkt) kann eigene Jahre
  haben. Wähle sie im Zeicheneditor aus und fülle **Jahre, die sie zeigt**
  aus: ein Jahr oder einen Zeitraum wie „from 1850 to 1880“. Bleibt das
  Feld leer, wird die Form immer gezeigt.
- **Ein Bild** folgt dem Datum am Namen des Ortes, zu dem es gehört. Eine
  alte Karte an einem Ort, dessen Name auf 1850 bis 1880 datiert ist, wird
  nur in diesen Jahren gezeigt, eine an einem Ort ohne Datum immer.

Bilder aus verschiedenen Epochen an derselben Stelle brauchen eigene
Ortsdatensätze (einen für den Namen aus der Zeit des Kreises, einen für den
aus der Zeit der Gemeinde etwa), denn das Datum hängt am Namen des Ortes.

Der Bereich Überlagerungen nennt neben jedem Eintrag die Jahre und sagt
„gerade ausgeblendet“ bei einem, der deshalb nicht auf der Karte ist. Alle
Fassungen [einer Grenze, die sich geändert hat](#a-boundary-that-changed-over-time)
teilen sich eine Zeile, die die Jahre und einen etwaigen früheren Namen der
Fassung auf der Karte nennt.

#### Eine Grenze, die sich im Lauf der Zeit geändert hat <a id="a-boundary-that-changed-over-time"></a>

Eine Überlagerung kann jede Fassung einer Grenze enthalten. Gib jeder
Fassung denselben Namen und eigene Jahre, dann zeigt die Karte die für ihr
Jahr. In dem Jahr, in dem sich eine Grenze änderte, ist das die neue. Eine
Karte, die kein bestimmtes Jahr zeigt, hat die neueste Fassung.

Kartendateien, deren Formen schon Daten haben, etwa die aus dem
[Atlas of Historical County Boundaries](https://publications.newberry.org/ahcb/),
funktionieren gleich nach dem Hochladen so. Ein ganzer Bundesstaat ist eine
sehr große Überlagerung; US-Countys
[fügst du besser einzeln hinzu](#us-county-and-state-outlines-over-time).

### Koordinaten werden für dich ausgefüllt <a id="coordinates-filled-in-for-you"></a>

Ein Ort braucht keine Breite und Länge, bevor du ihm eine Überlagerung
gibst. Eine Zeichnung zu speichern, eine Kartendatei hochzuladen, eine
vorhandene Überlagerung anzuhängen oder einen gefundenen Umriss
hinzuzufügen trägt sie ein, wenn der Ort keine hat, und zwar die Mitte der
Überlagerung. Bei
[US-Landvermessungsparzellen](#us-land-survey-parcels) ist es die Mitte der
ersten. Ein Ort, den du nur für die Grenze einer Farm oder einen Weg
angelegt hast, kommt so auf die Karte, ohne dass du nachsehen musst, wo er
liegt.

Bei einer Grenze, die sich im Lauf der Zeit geändert hat, ist es die Mitte
der neuesten Fassung. Nimmst du einen Umriss mit **Rückgängig machen**
zurück, verschwinden auch die Koordinaten, die er eingetragen hat.

Teilen sich mehrere Orte eine Überlagerung, wird jeder ein wenig um diese
Mitte herum verteilt, damit sie weiter als getrennte Markierungen
erscheinen. Vorhandene Koordinaten werden nie überschrieben.

## Ein Kartenbild in der Seitenleiste eines Ortes <a id="a-map-picture-in-a-places-side-panel"></a>

Ein Ort mit Koordinaten zeigt in der Seitenleiste unter seinem Namen ein
kleines Kartenbild mit einer Nadel an der Stelle, sodass du siehst, wo er
liegt, ohne die Karten zu öffnen. Ein Klick auf das Bild öffnet den Ort in
den Karten.

Das Bild ist dem Typ des Ortes entsprechend vergrößert, genau wie auf der
Beweistafel: Ein Land zeigt das ganze Land, eine Stadt ihre Straßen. Ein
Ort ohne Typ oder mit eigenem Typ wird etwa im Maßstab einer Stadt
gezeigt. Ein Ort ohne Koordinaten wird in der Mitte seiner
[Kartenüberlagerungen](#map-overlays) gezeigt. Hat er weder das eine noch
das andere, gibt es kein Bild.

### Bilder eines Ortes mit Überlagerungen <a id="pictures-of-a-place-with-overlays"></a>

Hat der Ort Kartenüberlagerungen (eine alte Karte darüber oder einen
Umriss darum), zeigt das Bild sie und richtet seinen Ausschnitt nach ihnen,
so weit vergrößert oder verkleinert, dass sie hineinpassen, statt nach dem
Typ des Ortes. Die Stecknadel bleibt an der Stelle des Ortes, in der Mitte;
eine Überlagerung, die weit daneben liegt, lässt das Bild also etwas
weiter herauszoomen.

Das gilt für dieselben kleinen Karten überall, wo sie erscheinen: in der
Seitenleiste, auf den Kacheln der Orte-Hierarchie, in Orte im Lauf der
Zeit, auf der Beweistafel und bei der Karte in einem Blogbeitrag oder
Artikel. Ein Bild wird einmal pro Besuch gezeichnet; lade nach dem Ändern
einer Überlagerung also neu, um das neue Bild zu sehen.

## Eine Karte der Orte in einem Ort <a id="a-map-of-the-places-inside-a-place"></a>

Ein Ort, in dem andere Orte liegen, zeigt stattdessen eine Karte dieser
Orte: eine Nadel für jeden mit Koordinaten und die eigene Stelle des Ortes
(wenn er eine hat) als blauen Ring. Sie steht in der Seitenleiste des
Ortes und über den Kacheln, wenn du den Ort in der Hierarchie der Orte
öffnest. Die Nadeln zeigen nur, wo die Orte liegen; ein Klick auf das Bild
öffnet den Ort in den Karten.

Die Karte wird an die Nadeln angepasst, zoomt aber nicht weiter hinein,
als der größte der Orte braucht: Ein Kreis mit nur einer Stadt mit
Koordinaten zeigt trotzdem die Fläche des Kreises, nicht eine einzelne
Straße.

Eine Zeile unter der Karte sagt dir, was fehlt oder seltsam ist:

- wie viele der Orte keine Koordinaten haben, damit du weißt, was
  auszufüllen ist;
- jeden Ort weit weg von allen anderen; oft eine Koordinate mit falschem
  Vorzeichen (eine Stadt in Indiana, die in China landet);
- bei mehr als 300 Orten werden die Nadeln weggelassen, und die Karte
  zeigt nur die Fläche, die sie abdecken.

## Einen Ort in Wikidata nachschlagen <a id="looking-up-a-place-on-wikidata"></a>

Wer einen neuen Ort hinzufügt, wird zuerst gefragt, wie: von Hand oder aus
Wikidata. Wikidata öffnet sofort die Suche; von Hand führt direkt zu den
üblichen Feldern. Beim Bearbeiten eines *vorhandenen* Ortes gibt es das
Nachschlagen in Wikidata stattdessen als Schaltfläche.

### Was ein Nachschlagen ausfüllt <a id="what-a-lookup-fills-in"></a>

Suche nach dem Namen und bestätige einen Treffer. Gramps Connect füllt die
Koordinaten des Ortes aus und legt seine ganze Hierarchie übergeordneter
Orte auf einmal an oder verknüpft sie (Stadt, Kreis, Bundesland, Land),
jeden mit eigenen Koordinaten, statt dass du jede Ebene von Hand anlegst
und verbindest.

Koordinaten, die der Ort schon hat, bleiben erhalten. Weichen die von
Wikidata ab, bietet der Bestätigungsbildschirm unter dem Ort ein Kästchen
**Die Koordinaten … durch … ersetzen** an, das zunächst keinen Haken hat.

### Den richtigen Ort in den Ergebnissen finden <a id="finding-the-right-place-in-the-results"></a>

Die Suche sucht zuerst nach Orten, deren Name, oder einer ihrer
alternativen Namen in Wikidata, mit dem Eingegebenen *beginnt*. Eine
Wikidata-ID wie `Q2161311` findet genau diesen Ort.

Wenn kein Ort mit dem Eingegebenen beginnt, wie bei „Hamilton Indiana“
(die Stadt heißt einfach „Hamilton“), sucht die Suche noch einmal breiter.
Sie sucht nach Orten, deren Name *oder Beschreibung* deine Wörter erwähnt,
also zählt auch „town in Indiana“. Ein Hinweis über den Ergebnissen sagt,
wenn das geschehen ist. Diese breitere Suche liefert nur Dinge, für die
Wikidata Koordinaten hat. Das lässt Personen und Filme weg, aber auch jeden
Ort in Wikidata, der noch keine Lage hat. Sie sucht, sobald du beim Tippen
innehältst, nicht bei jedem Buchstaben.

Jede Suche bringt bis zu 50 Treffer, die passendsten zuerst: Orte, die
genau so heißen wie das Eingegebene, kommen zuerst, dann andere Orte.
Weitere eingegebene Wörter außer dem Namen, die in der Beschreibung eines
Ergebnisses vorkommen, schieben es ebenfalls nach oben. Innerhalb jeder
Gruppe behalten die Ergebnisse die Reihenfolge von Wikidata.

Treffer, die keine Orte sind (Personen, Nachnamen, Filme, Sportvereine),
werden ausgeblendet, beurteilt danach, wie Wikidata sie beschreibt („town
in Indiana“ ist ein Ort, „British racing driver“ nicht). Die Zahl unter der
Liste sagt, wie viele ausgeblendet wurden; **… Nicht-Orte zeigen** holt sie
zurück, falls ein Ort so beschrieben war, dass er nicht wie einer aussah.
Das funktioniert nur bei englischen Beschreibungen: Eine Suche in einer
anderen Sprache blendet nichts aus.

Hat Wikidata mehr Treffer, holt eine Schaltfläche **Weitere Ergebnisse**
unter der Liste die nächsten 50 und sortiert sie zwischen die schon
gezeigten ein.

### Begriffsklärungsseiten <a id="disambiguation-pages"></a>

Manche Treffer in Wikidata sind Begriffsklärungsseiten statt Orte, etwa
„Richland Township, Indiana“, die nur sagt, dass dreizehn Gemeinden in
Indiana diesen Namen tragen. Solche Seiten stehen immer mit dem Abzeichen
**Begriffsklärung** aufgeführt, auch wenn Nicht-Orte ausgeblendet sind.

Eine davon zu wählen baut daraus keinen Ort. Stattdessen wechselt die
Liste zu den Orten, auf die ihre Wikipedia-Seite verlinkt, jeder mit dem
vollen Artikelnamen („Richland Township, Benton County, Indiana“) und einer
kurzen Beschreibung, die passendsten zuerst. Wähle den richtigen, um wie
gewohnt weiterzumachen. **Seite öffnen** zeigt die Wikipedia-Seite selbst,
und **Zurück zu den Ergebnissen** kehrt zur Suche zurück.

Verwendet wird die Wikipedia-Seite in der Suchsprache, wenn es eine gibt,
sonst die englische. Links auf eine allgemeinere Begriffsklärungsseite
bleiben erhalten, damit du sie der Reihe nach öffnen kannst. Andere Links,
etwa auf das Bundesland oder „U.S. state“, rutschen nach unten oder werden
mit den übrigen Nicht-Orten ausgeblendet.

### Namen und Titel aus Wikidata <a id="names-and-titles-from-wikidata"></a>

Jeder Ort bekommt nur seinen eigenen Namen („Indianapolis“), nie die ganze
Hierarchie, damit automatische Ortstitel ihn in jedem Ortsformat unter
**Einstellungen** richtig zeigen. Sein gespeicherter Titel wird im aktiven
Ortsformat geschrieben, damit er gleich lautet, wenn automatische Titel
abgeschaltet sind.

Namen kommen in der Sprache des aktiven Ortsformats, oder in der
Oberflächensprache, wenn dieses Format keine hat. Jede andere Sprache, die
deine Ortsformate verwenden, kommt als alternativer Name hinzu, wenn
Wikidata in dieser Sprache einen anderen Namen hat, sodass ein deutsches
Format „München“ statt „Munich“ zeigt. Auch die Suche läuft in dieser
ersten Sprache. Für eine Sprache, in der Wikidata keinen Namen hat, wird
ein sprachneutraler oder englischer genommen.

### Orte erkennen, die schon im Stammbaum sind <a id="recognizing-places-already-in-your-tree"></a>

Bevor etwas angelegt wird, wird jede Ebene der Hierarchie mit deinem
Stammbaum abgeglichen. Ein Ort, der schon mit diesem Wikidata-Eintrag
verknüpft ist, wird als **Vorhanden** markiert. Sonst wird ein Ort mit
demselben Namen als **Möglicher Treffer** angeboten, den du annehmen oder
mit **Falscher Treffer, einen neuen erstellen** ablehnen kannst. Wer ihn
annimmt, verknüpft den Ort mit Wikidata, sodass ihn das nächste
Nachschlagen als **Vorhanden** findet.

Verglichen werden auch die anderen Namen, die Wikidata für einen Ort hat,
etwa „KY“ für Kentucky und „USA“ für die Vereinigten Staaten. Ein
Stammbaum mit Abkürzungen passt also trotzdem, statt ein zweites Kentucky
zu bekommen.

Liegt der nachgeschlagene Ort schon in anderen Orten, werden zuerst diese
übergeordneten Orte geprüft, auch mit ihren alternativen Namen, und
Großschreibung und Satzzeichen zählen nicht: „Washington DC“ passt zu
„Washington, D.C.“. Erst danach wird der Rest des Stammbaums durchsucht,
und dort muss der Name genau passen.

### Wiederverwendete Orte bekommen zuerst den bestätigten übergeordneten Ort <a id="reused-places-get-the-confirmed-parent-first"></a>

Eine als **Vorhanden** markierte Ebene wird so wiederverwendet, wie sie
ist, aber beim Übernehmen wird sichergestellt, dass sie in der Ebene
darüber liegt, und dieser übergeordnete Ort kommt *zuerst* in ihre Liste.
Titel folgen dem ersten undatierten übergeordneten Ort, also korrigiert
das einen vorhandenen Kreis, der auch mit dem falschen Bundesstaat
verknüpft war („Benton County, MO“ für eine Stadt in Arkansas).

Alle anderen übergeordneten Orte, die er hatte, bleiben hinter dem
bestätigten erhalten und werden nicht entfernt, da sie Absicht sein können,
etwa eine datierte Grenzänderung. Entferne einen unerwünschten aus der
Liste **Übergeordnete Orte** dieses Ortes.

### Den Namen eines Ortes aus Wikidata ersetzen <a id="replacing-a-places-name-from-wikidata"></a>

Einen Ort nachzuschlagen, der schon einen Namen hat, ändert diesen Namen
nie von selbst; er kann absichtlich von Wikidata abweichen („Omas Hof bei
Indianapolis“). Unterscheidet sich der vorhandene Name vom gewählten Ort,
bietet der Bestätigungsbildschirm unter dem Ort selbst ein
Kontrollkästchen **Den Namen „…“ durch „…“ ersetzen** an (standardmäßig
aus).

Wer es ankreuzt, gibt dem Ort den Namen aus Wikidata und einen neuen Titel
im aktiven Ortsformat. Der alte Name geht nicht verloren: Er bleibt als
alternativer Name erhalten und taucht so weiter in der Suche und in der
Namensliste des Ortes auf.

Der neue Name übernimmt die Sprache des alten (meist keine) statt der von
Wikidata, damit Titel ihn statt des alten zeigen. Der Name aus Wikidata
bleibt außerdem als alternativer Name in seiner eigenen Sprache erhalten.
Orte, die ersetzt wurden, bevor das so funktionierte, lassen sich mit
**Werkzeuge > Sprachen der Ortsnamen korrigieren …** richten (siehe
[Datenmodell und Bearbeitung](Data-Model-and-Editing.de#fixing-place-name-languages)).

### Umrisse aus Wikidata <a id="outlines-from-wikidata"></a>

Hat Wikidata einen Umriss für den Ort, steht auf dem Bestätigungsbildschirm
darunter ein Kästchen **Seinen Umriss zur Karte hinzufügen**, zunächst mit
Haken. Ein so hinzugefügter Bundesstaat oder ein Land zeigt auf der Karte
seine wirkliche Grenze statt nur einer Stecknadel, wie eine von Hand
gezeichnete Überlagerung. Werden auch übergeordnete Orte angelegt, die
Umrisse haben, fügt ein weiteres Kästchen deren Umrisse hinzu.

Bei einem Ort, der schon eine Kartenüberlagerung hat, steht, welche das
ist, und das Kästchen beginnt ohne Haken, damit du eine zweite nur
bekommst, wenn du sie willst. Hat er genau diesen Umriss schon, gibt es
kein Kästchen.

Der Umriss des Ortes wird hinzugefügt, wenn du den Ort speicherst; bis
dahin sagt eine Zeile im Editor das, mit **Nicht hinzufügen**, falls du es
dir anders überlegst. Brichst du das Bearbeiten ab, wird diesem Ort nichts
hinzugefügt. Bei neuen übergeordneten Orten ist das anders: **Anwenden**
legt sie sofort an, mit ihren Umrissen.

Nur für den Umriss brauchst du einen Ort nicht noch einmal nachzuschlagen:
Verwende [Umriss suchen](#finding-a-places-outline).

Jeder Umriss wird mit einer Farbe gefüllt: ein Farbton pro Ortstyp (Land,
Bundesland, Kreis, Stadt, …), sodass alle Kreise neben dem Umriss eines
Bundeslandes als eine Familie erkennbar sind, abgestuft nach der
Wikidata-ID des Ortes, damit benachbarte Orte desselben Typs trotzdem
unterscheidbar bleiben. Der Umriss trägt den Namen des Ortes, sowohl in
der Medienbeschreibung der Überlagerung als auch im Bereich
**Überlagerungen**.
