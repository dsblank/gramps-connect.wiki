<!-- translated-from-sha: fd02af7e76d9 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Charts) · [Español](Charts.es) · [Français](Charts.fr) · [Nederlands](Charts.nl) · [简体中文](Charts.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Diagramme

Gramps Connect zeichnet drei Arten von Stammbaumdiagrammen: Vorfahren- und
Nachkommendiagramme, ein kreisförmiges Fächerdiagramm und ein
Generationendiagramm, das ganze Reihen von Geschwistern zeigt. Ein viertes,
das Beziehungsdiagramm, zeigt, wie eine Person mit deiner Hauptperson
verwandt ist. Für Orte zeigt das Diagramm „Orte im Wandel der Zeit“, wozu
ein Ort im Lauf der Jahre gehörte und was er enthielt.

![Georg VI. in allen drei Diagrammen: der Stammbaum zu seinen Vorfahren verschoben, der Fächer nach Sterbealter eingefärbt und um eine Generation erweitert, und das Generationendiagramm, das mit seiner Schaltfläche + seine Eltern zeigt](images/charts.gif)

### Ein Diagramm öffnen <a id="opening-a-chart"></a>

**Anzeigen > Diagramme, Hauptperson** öffnet die Diagramme für deine
Hauptperson (siehe [Die Hauptperson](Search-and-Filters.de#the-home-person)).
Hast du keine festgelegt, wirst du zuerst gebeten, eine Person zu wählen.
Die eigene Schaltfläche **Diagramme** einer Person oder Familie öffnet die
Diagramme für diese Person, bzw. für den Vater der Familie (die Mutter,
wenn sie keinen Vater hat). Die Schaltfläche **Diagramme** eines Ortes
öffnet das Diagramm [Orte im Wandel der Zeit](#places-in-time) für diesen
Ort.

## Vorfahren- und Nachkommendiagramme <a id="ancestor-and-descendant-charts"></a>

Die klassische Baumdarstellung, die von einer Person aufwärts zu ihren
Vorfahren oder abwärts zu ihren Nachkommen führt. Klicke irgendwo auf das
Diagramm und ziehe, um es zu verschieben. Es lässt sich wie das
Fächerdiagramm exportieren (siehe
[Ein Diagramm exportieren](#exporting-a-chart)).

### Zweige auf- und zuklappen <a id="expanding-and-collapsing-branches"></a>

Ein Kästchen am Rand des Gezeigten, hinter dem es weitere Vorfahren oder
Nachkommen gibt, hat an seiner Außenseite ein gefülltes „+“. Ein Klick
darauf zeigt die nächste Generation dieses Zweigs.

Ein Kästchen, das seine Eltern oder Kinder zeigt, hat an derselben Stelle
ein umrandetes „−“. Ein Klick darauf klappt den Zweig wieder zu einem „+“
zusammen. Dabei geht nichts verloren: Ein erneuter Klick auf das „+“
bringt den Zweig sofort zurück, so tief wie vorher.

Zuklappen betrifft nur das angeklickte Kästchen. Erscheint dieselbe Person
zweimal im Baum (etwa durch eine Heirat unter Cousins), bleibt die andere
Kopie, wie sie ist.

### Adoptierte, Stief- und Pflegekinder <a id="adopted-step-and-foster-children"></a>

Adoptierte Kinder, Stiefkinder und Pflegekinder erscheinen im Baum wie
jedes andere Kind. Die Linie zu diesem Elternteil ist gestrichelt statt
durchgezogen, sodass du sie auf einen Blick von leiblichen Kindern
unterscheiden kannst. Dasselbe gilt für Vorfahren: Ist deine Verbindung zu
einem Elternteil nicht leiblich, ist die Linie zu ihm gestrichelt.

Manchmal steht dasselbe Kind in zwei Familien eines Elternteils. Zum
Beispiel kann der Sohn einer Mutter bei seinem leiblichen Vater stehen und
noch einmal bei dem Mann, den sie später heiratete und der ihn adoptierte.
Er erscheint unter ihr trotzdem nur einmal, in der Familie, in der beide
Eltern seine leiblichen sind, mit seinen eigenen Kindern und Enkeln
darunter. Beginnt man stattdessen beim Adoptivvater, erscheint derselbe
Sohn unter ihm, an einer gestrichelten Linie.

### Die Kästchen einfärben <a id="coloring-the-boxes"></a>

Der farbige Balken am linken Rand jedes Kästchens zeigt standardmäßig das
Geschlecht. Das Menü **Farbe** in der Statusleiste kann ihn auf
**Etikett**, **Attribut** oder **Filter** umstellen, die wie im
Fächerdiagramm funktionieren (siehe
[Nach Etikett oder Attribut einfärben](#coloring-by-tag-or-attribute) und
[Nach einem Filter einfärben](#coloring-by-a-filter)): Der Balken nimmt
die Etikettfarbe, den Attributwert oder den Filtertreffer der Person an,
und über den Bedienelementen erscheint eine Legende. Der Rest des
Kästchens bleibt, wie er ist, sodass Fotos und Namen so gut lesbar sind wie
vorher.

Hast du in einem Diagramm ein Attribut oder einen Filter gewählt, bleibt
die Wahl beim Wechsel zwischen **Stammbaum**, **Fächer** und
**Generationen** erhalten. Die Wahl unter **Farbe** jedes Diagramms merkt
sich außerdem dieser Browser, sodass sie beim nächsten Öffnen der Diagramme
noch da ist.

## Fächerdiagramm <a id="fan-chart"></a>

Ein kreisförmiger „Fächer“ der Vorfahren einer Person.

### Nach Lebensdauer einfärben <a id="shading-by-lifespan"></a>

Eine Option färbt das Segment jeder Person danach ein, wie lange sie
tatsächlich gelebt hat, sodass lange und kurze Leben auf einen Blick zu
sehen sind.

### Nach Etikett oder Attribut einfärben <a id="coloring-by-tag-or-attribute"></a>

Das Menü **Farbe** in der Statusleiste kann jede Person auch nach etwas
einfärben, das über sie verzeichnet ist. **Etikett** verwendet die
Etikettfarbe jeder Person, sodass Personen, die du mit „ToDo“ oder „Tote
Spur“ versehen hast, herausstechen. Hat jemand mehrere Etiketten, gewinnt
das in der Reihenfolge der Etiketten oberste (siehe
[Etiketten ordnen](Data-Model-and-Editing.de#ordering-tags)), wie in Gramps,
und wer mit der Maus über ein Segment fährt, sieht alle. Ein Etikett ohne
eigene Farbe (wie ToDo in Gramps) erscheint dunkelgrau, damit seine
Personen sich trotzdem von denen ohne Etikett abheben.

**Attribut** färbt Personen nach einem ihrer Attribute ein; ein zweites
Menü wählt den Typ, aus denen, die Personen im Fächer tatsächlich haben.
Typen, die nur eine Kennung enthalten, also für jede Person einen anderen
Text (etwa eine importierte _UID oder RIN), werden nicht angeboten, da es
nichts zu vergleichen gibt. Zahlen werden von hell nach dunkel abgestuft,
was zu einem Forschungsstand wie 1 bis 6 passt, der angibt, wie gründlich
jeder Vorfahre erforscht ist. Andere Werte, etwa ein Beruf, bekommen je
eine eigene Farbe: die acht häufigsten, der Rest erscheint als „Andere“.

Eine Legende über den Bedienelementen zeigt jede Farbe und wie viele
Personen im Fächer sie haben, dazu ein graues „Kein Etikett“ oder „Nicht
erfasst“ für alle anderen. Die Namen in jedem Segment wechseln zwischen
dunkler und heller Schrift, damit sie auf jeder Etikettfarbe lesbar
bleiben.

### Nach einem Filter einfärben <a id="coloring-by-a-filter"></a>

**Filter** im Menü **Farbe** hebt die Personen hervor, auf die ein Filter
passt: Diese werden blau und alle anderen grau, mit einer Legende, die
„Treffer“ und „Andere“ zählt. Ein zweites Menü listet die gespeicherten
Personenfilter des Stammbaums und die eingebauten, etwa
„Forschungslücken“ (siehe [Suche und Filter](Search-and-Filters.de)). Jeder
Filter, den du für die Personenliste gebaut hast, etwa „kein
Geburtsdatum“ oder „in Ohio geboren“, lässt sich so auch im Diagramm
zeigen. Ein Filter, der gerade nicht verwendet werden kann (etwa einer mit
einer inzwischen gelöschten Regel), ist im Menü ausgegraut.

Die letzte Wahl in diesem Menü, **GOQL …**, öffnet stattdessen ein Feld
für eine Abfrage, etwa `birth.date.sortval < Date('1850')` für alle vor
1850 Geborenen. <Tab> vervollständigt Feldnamen wie im Suchfeld der
Liste. Das Diagramm aktualisiert sich, wenn du Enter drückst oder das Feld
verlässt. Enthält die Abfrage einen Fehler, sagt das Feld, was falsch ist,
und das Diagramm behält seine letzte gültige Einfärbung.

Das Diagramm fragt den Server nur nach den Personen, die es zeigt, und
fragt erneut, wenn du mehr Generationen zeigst.

### Mehr oder weniger Generationen <a id="more-or-fewer-generations"></a>

Die Statusleiste hat Schaltflächen „+“ und „−“, um die Zahl der gezeigten
Generationen zu vergrößern oder zu verkleinern. Verkleinern lädt nie etwas
neu, also geht das Vergrößern danach sofort.

### Namen und Daten in jedem Segment <a id="names-and-dates-in-each-wedge"></a>

Jedes Segment zeigt den Namen der Person mit Geburts- und Sterbedatum
darunter, so viel hineinpasst, jede Zeile entlang ihres Rings gebogen.

- Ein Name, der für eine Zeile zu lang ist, wird auf zwei aufgeteilt:
  Vornamen, dann Nachname.
- Passt nur eine Zeile, bleibt der Vorname, denn er unterscheidet die
  Generationen.
- In den schmalen Segmenten ferner Generationen läuft der Text vom
  Mittelpunkt nach außen, sodass weit mehr von jedem Namen hineinpasst.

Mit **Beschriftungen spiegeln** (standardmäßig an) wird Text, der sonst
auf dem Kopf stünde, in der unteren Hälfte des Fächers oder wohin du ihn
gedreht hast, richtig herum gedreht.

### Den Fächer drehen <a id="rotating-the-fan"></a>

Strg+Ziehen (oder Cmd+Ziehen) irgendwo auf dem Fächer, in beiden
Einfärbungsarten, dreht ihn um seinen Mittelpunkt, um einen bestimmten
Zweig nach oben zu bringen.

- Halte zusätzlich Umschalt, um in Schritten von 15° zu drehen.
- Wer wenige Grad neben der Senkrechten loslässt, landet genau senkrecht.
- Solange der Fächer gedreht ist, zeigt ein kleiner Kompass oben rechts,
  wohin er zeigt. Ein Klick darauf dreht den Fächer sanft in seine
  ursprüngliche Lage zurück.

## Generationendiagramm <a id="generations-chart"></a>

Das Generationendiagramm zeigt die Eltern einer Person und ihre ganze
Reihe von Geschwistern, einschließlich Halb-, Stief- und adoptierter
Geschwister, für die im gewöhnlichen Vorfahrendiagramm kein Platz ist.
Eine waagerechte Trennlinie markiert die Grenze zwischen Generationen.

Neben den Bildlaufleisten kannst du, wie bei den anderen Diagrammen,
irgendwo auf das Diagramm klicken und ziehen, um es zu verschieben.

### Aufklappen und zuklappen <a id="expanding-and-folding"></a>

Ein „+“ klappt immer weiter nach außen auf. Eine ganze Reihe von
Geschwistern erscheint in jeder Generation, bis zu der du aufklappst,
nicht nur bei der Ausgangsperson.

Neben jedem „+“, dessen Zweig aufgeklappt ist, erscheint ein gedämpftes
graues „−“, um ihn wieder zuzuklappen. Die Daten bleiben geladen, also
geht erneutes Aufklappen sofort.

### Halb- und Stiefgeschwister <a id="half-and-step-siblings"></a>

Vollgeschwister sind mit einem gemeinsamen „+“ zusammengefasst, da sie
sich immer zu denselben Eltern aufklappen. Ein Zweig mit Halb- oder
Stiefgeschwistern bekommt eine eigene Gruppe mit eigener Beschriftung,
jede mit eigener Linie zu ihrem eigenen Vater und ihrer eigenen Mutter,
statt einer mehrdeutigen Linie in der Mitte.

Eine Gruppe heißt nur dann „Halbgeschwister“, wenn sie leiblich einen
Elternteil teilt. Eine Gruppe ohne gemeinsamen leiblichen Elternteil (etwa
die eigenen Kinder einer späteren Ehepartnerin aus einer früheren Ehe)
heißt „Stiefgeschwister“, obwohl der Familiendatensatz dieser späteren Ehe
sonst genauso aussieht wie einer mit Halbgeschwistern.

### Ehepartner <a id="spouses"></a>

Wähle eine Person und dann **Ehepartner zeigen** auf ihrer Detailkarte, um
ihre Ehepartner neben ihrer eigenen Karte zu zeigen, wo immer sie im
Diagramm erscheint. Jeder Ehepartner erscheint als eigene vollständige
Geschwistergruppe, mit eigenem „+“ zum weiteren Aufklappen.

Sind die Ehepartner einer Person gezeigt, heißt dieselbe Schaltfläche
**Ehepartner ausblenden**. Damit verschwinden diese Karten wieder, und du
hast das Diagramm von vorher zurück.

Ist der Ehepartner aufgeklappt, verbindet sich die Linie ihrer Kinder mit
beiden Eltern statt nur mit der ursprünglich gezeigten Person.

Ein Ehepartner, der schon eine Karte im Diagramm hat, etwa eine erste
Ehefrau, die oben bereits als ein Elternteil gezeigt wird, erscheint nicht
ein zweites Mal. Nur die Ehepartner, die noch nicht im Diagramm sind,
kommen hinzu.

### Kinder aus mehreren Ehen <a id="children-from-several-marriages"></a>

Eine Person mit Kindern aus mehr als einer Ehe bekommt pro Ehe ein eigenes
Kästchen für die Kinder, jedes mit eigener Verbindungslinie zu den beiden
Eltern dieser Ehe.

### Kinder, die in mehr als einer Familie stehen <a id="children-listed-in-more-than-one-family"></a>

Manchmal steht dasselbe Kind in zwei Familien eines Elternteils. Ein
häufiger Fall ist ein Witwer, der wieder heiratet und seine Kinder als
Stiefkinder der zweiten Frau in die neue Familie einträgt. Jedes Kind
erscheint trotzdem nur einmal, unter der Familie, in die es geboren wurde
(beide Eltern leiblich), mit seinen eigenen Kindern und Enkeln darunter.

Das Kästchen der anderen Familie nennt sie stattdessen in einem kurzen
Hinweis, etwa „Auch hier aufgeführt (Stiefkind): John Smith“. Ein Klick auf
den Hinweis wählt sie aus.

### Wer der andere Elternteil ist <a id="who-the-other-parent-is"></a>

Ist nur eine Karte eines Paares im Diagramm, führt die Linie von dieser
Person hinunter zum Kästchen der Kinder. Das Kästchen nennt dann oben den
anderen Elternteil, etwa „mit Jane Brown \*1850 †1910“, sodass du mehrere
Ehen unterscheiden kannst, ohne die Ehepartner von jemandem aufzuklappen.

Sobald du **Ehepartner zeigen** verwendest und der andere Elternteil eine
eigene Karte bekommt, verschwindet die Beschriftung, da nun beide Linien
zum Kästchen führen.

### Die Detailkarte <a id="the-details-card"></a>

Ein Klick auf eine Karte öffnet die Details dieser Person unten links.
Verschwindet die Person beim Bewegen im Diagramm aus ihm, etwa weil jemand
anderes zur Wurzel wird oder ihr Zweig mit „−“ zugeklappt wird, schließt
sich auch die Detailkarte, damit sie nie jemanden zeigt, der nicht mehr im
Diagramm ist.

### Beziehungsabzeichen <a id="relationship-badges"></a>

Jede Karte, deren Verbindung zu ihrem Elternteil keine einfache leibliche
ist, ob Geschwister oder Kind, trägt ein kleines Abzeichen, das sie
benennt: Adoptiert, Stiefkind, Pflegekind, Gefördert oder Unbekannt. Das
sind dieselben Beziehungsbegriffe von Gramps, die überall sonst in der App
verwendet werden.

### Kompakte Darstellung <a id="compact-layout"></a>

Ein Kontrollkästchen **Kompakt** neben den Hinweisen des Diagramms ist
standardmäßig an:

- lässt das Foto jeder Karte weg,
- setzt Geburts- und Sterbedatum neben den Namen statt darunter,
- listet eine Gruppe von Geschwistern oder Kindern untereinander statt
  nebeneinander.

So bleibt eine breite Reihe von Geschwistern überschaubar. Nimm das Häkchen
weg für die größeren Karten mit Fotos.

### Die Karten einfärben <a id="coloring-the-cards"></a>

Karten im Generationendiagramm sind standardmäßig schlicht. Das Menü
**Farbe** neben **Kompakt** kann jeder Karte am linken Rand einen dünnen
farbigen Balken geben, nach **Etikett**, **Attribut** oder **Filter**, mit
denselben Möglichkeiten wie im Fächerdiagramm (siehe
[Nach Etikett oder Attribut einfärben](#coloring-by-tag-or-attribute) und
[Nach einem Filter einfärben](#coloring-by-a-filter)) und einer Legende
über den Bedienelementen. Fährt man mit der Maus über eine Karte, steht
dort, warum sie ihre Farbe hat. Stelle es wieder auf **Keine** für
schlichte Karten.

## Beziehungsdiagramm <a id="relationship-chart"></a>

**Beziehung**, die vierte Wahl neben **Stammbaum**, **Fächer** und
**Generationen**, zeigt, wie zwei Personen verwandt sind: ein Satz wie
„Mary Flora ist die angeheiratete Cousine ersten Grades fünfmal entfernt
von Douglas Blank“ und darunter die Personen dazwischen, als Stammbaum
gezeichnet.

### Die beiden Personen wählen <a id="picking-the-two-people"></a>

Zwei Felder oben enthalten die verglichenen Personen. Das erste beginnt mit
deiner [Hauptperson](Search-and-Filters.de#the-home-person), das zweite mit
der Person, für die das Diagramm geöffnet ist. Ein Klick auf eines der
Felder sucht jemand anderen.

Der Satz beschreibt die zweite Person aus Sicht der ersten. Die
Tauschschaltfläche zwischen den Feldern dreht ihn um, sodass du die
Beziehung von beiden Seiten lesen kannst.

Hier jemanden zu wählen ändert nur dieses Diagramm; **Stammbaum**,
**Fächer** und **Generationen** bleiben bei ihrer Person. Das erste Feld
behält seine Wahl, während du das Diagramm auf jemand Neues stellst, damit
du eine Person mit mehreren vergleichen kannst. Das zweite Feld springt
zur neuen Person des Diagramms zurück.

### Von jemandem im Diagramm aus vergleichen <a id="comparing-from-someone-in-the-chart"></a>

Klicke im Diagramm auf eine Person für **Als erste Person verwenden** oder
**Als zweite Person verwenden**. Das setzt sie in dieses Feld und zeichnet
das Diagramm neu, sodass du einer Verbindung Person für Person folgen
kannst, ohne jede einzeln zu suchen.

### Bezeichnungen für entfernte angeheiratete Verwandte <a id="names-for-distant-in-laws"></a>

Wenn Gramps für jemanden kein einzelnes Wort hat, etwa für jemanden, der
über zwei Ehen verwandt ist, benennen der Satz und die Karten ihn von der
letzten Person aus, die Gramps benennen konnte: „Cousin dritten Grades
zweimal entfernt des angeheirateten Großonkels“. Jede weitere Ehe fügt
einen Schritt hinzu, sodass die Bezeichnung kurz bleibt, egal durch wie
viele Generationen die Linie geht. (Die genauen Wörter kommen aus der
Verwandtschaftsberechnung von Gramps in deiner Sprache.)

### Mehr als eine Verbindung <a id="more-than-one-connection"></a>

Sind die beiden auf mehr als eine Weise verbunden (bis zu fünf), blättern
Schaltflächen über dem Diagramm durch sie, jede mit dem, was sie aus der
Person des Diagramms macht. Die Suche läuft auf gramps-web-api und folgt
Eltern, Kindern, Geschwistern und Ehen über bis zu 15 Glieder.

## Orte im Wandel der Zeit <a id="places-in-time"></a>

Grenzen verschieben sich, Orte werden umbenannt, und eine Stadt kann ein
Jahrhundert lang zu einem Kreis gehören und danach zu einem anderen. Das
Diagramm „Orte im Wandel der Zeit“ zeigt all das für einen Ort. Öffne einen
Ort und wähle **Diagramme**.

Der Ausgangsort steht in der Mitte. Die Orte, in denen er lag, stehen
darüber, ganz nach oben, und die Orte in ihm darunter. Jede Linie ist mit
den Daten dieser Verbindung beschriftet, etwa „vor 1945“ oder „ab 1945“.
Eine Karte zeigt den Namen des Ortes, seine anderen Namen in Klammern,
eine kleine Karte, wenn der Ort Koordinaten hat, seinen Typ und seine
Gramps-ID.

### Ein Jahr sehen, oder ein paar <a id="seeing-one-year-or-a-few"></a>

Der Schieberegler über dem Diagramm wählt einen Zeitraum. Ziehe ihn oder
schalte **Zeitraum wählen** ein, und das Diagramm zeigt den Ort, wie er in
diesen Jahren war: den Namen, den er damals hatte, und die Orte, in denen
er damals lag. Ziehe die beiden Griffe auseinander für eine Spanne von
Jahren. Schalte **Zeitraum wählen** aus, um wieder jede Verbindung zu
sehen, zu jedem Datum. Die Markierungen auf dem Regler sind die Jahre, in
denen sich im Diagramm etwas ändert, und ◀ und ▶ springen zur vorigen oder
nächsten. Daten folgen denselben Regeln wie der Zeitraum in der
Hierarchie der Orte (siehe
[Orte, wie sie in einem Jahr waren](Data-Model-and-Editing.de#places-as-they-were-in-a-year)).

### Mehr oder weniger zeigen <a id="showing-more-or-less"></a>

Das runde **+** und **−** am oberen und unteren Rand einer Karte zeigt
oder verbirgt die Orte darüber und darunter; das Diagramm bewegt sich und
zoomt, wenn nötig, ein wenig heraus, damit die hinzukommenden Orte auf dem
Bildschirm sind. Ein Ort mit sehr vielen Orten darin zeigt die ersten
paar Dutzend; klicke auf die Karte „… weitere Orte“ für den Rest.

Enthält ein Ort viele Orte, stehen sie in Reihen unter ihm, wie die
Fächer eines Bücherregals, alle an einer Linie hängend, damit das
Diagramm nicht weit über die Seiten des Bildschirms hinausreicht. Ein Ort
in diesen Reihen, den du weiter öffnest oder der auch in einem anderen Ort
im Diagramm liegt, rückt aus den Reihen heraus und steht daneben.

Ein Klick auf eine Karte öffnet eine Detailkarte, in derselben Ecke wie bei
den anderen Diagrammen. Sie listet alle Namen des Ortes, die Orte, in
denen er lag, und die Orte, die er enthielt, jeweils mit Daten; ein Link
dort bringt dich zu diesem Ort im Diagramm. Ein Doppelklick auf eine Karte
oder **Diesen Ort zur Wurzel machen** setzt stattdessen diesen Ort in die
Mitte. **In Orten öffnen** geht in der Ortsliste zu ihm.

Ziehe, um dich zu bewegen, und scrolle oder spreize die Finger, um zu
zoomen. Weit herausgezoomt schrumpfen die Karten auf ihre Namen. **Bild
exportieren** speichert das Diagramm, wie bei den anderen Diagrammen (siehe
[Ein Diagramm exportieren](#exporting-a-chart)).

## Ein Diagramm exportieren <a id="exporting-a-chart"></a>

Jedes Diagramm in der Ansicht **Diagramme** (**Stammbaum**, **Fächer**,
**Generationen** und **Beziehung**) hat ein Exportsymbol (⭳), das das
Diagramm als PNG, JPEG, SVG oder PDF speichert, wie der eigene
Diagrammexport von Gramps Desktop. Der Dialog merkt sich deine letzte
Wahl.

### Generationen- und Beziehungsdiagramme <a id="generations-and-relationship-charts"></a>

Diese beiden Diagramme sind oft größer als der Bildschirm, daher ist der
Export der einfachste Weg, eines ganz zu sehen oder auszudrucken. Wie bei
den anderen Diagrammen steht das Symbol am rechten Ende der Zeile unter
dem Diagramm.

Das Bild sieht aus wie das Diagramm auf dem Bildschirm: dieselben Karten,
Namen, Daten, Fotos und Linien, ohne die Schaltflächen „+“ und „−“. Sind
zwei Personen auf mehr als eine Weise verbunden, zeigt der Export die
Verbindung, die gerade auf dem Bildschirm ist.

### Was exportiert wird <a id="what-gets-exported"></a>

Standardmäßig wird das ganze Diagramm exportiert, egal wie weit du auf dem
Bildschirm gezoomt oder verschoben hast. Du kannst stattdessen nur die
aktuelle Ansicht wählen. Exporte verwenden helle, druckfreundliche Farben,
auch im dunklen Modus.

Ist ein Diagramm nach Etikett oder Attribut eingefärbt, kommt seine Legende
mit: eine Reihe von Farben und Beschriftungen unter dem Diagramm, damit
auch ein Ausdruck sagt, was die Farben bedeuten.

### Größe und Papier <a id="size-and-paper"></a>

- PNG und JPEG werden in einer Pixelgröße gespeichert, die du wählst.
- SVG und PDF bleiben bei jeder Größe scharf.
- Bei PDF wählst du Papiergröße (A0–A5, B3–B5, Letter, Legal, Tabloid,
  ANSI C/D), Ausrichtung und Rand.

### Namen in anderen Schriften <a id="names-in-other-scripts"></a>

Namen in lateinischer, griechischer oder kyrillischer Schrift bleiben im
PDF echter, markierbarer Text. Ein Diagramm mit Namen in anderen Schriften
(Chinesisch, Arabisch, Hebräisch, …) wird stattdessen als hochaufgelöstes
Bild im PDF gespeichert.
