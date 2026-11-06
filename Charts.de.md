<!-- translated-from-sha: b1931f2eb328 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Charts) · [Español](Charts.es) · [Français](Charts.fr) · [Nederlands](Charts.nl) · [简体中文](Charts.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Diagramme

Gramps Connect zeichnet drei Arten von Stammbaumdiagrammen:
Vorfahren- und Nachkommendiagramme, ein kreisförmiges Fächerdiagramm und
ein Generationen-Diagramm, das ganze Geschwisterreihen zeigt.

![George VI in allen drei Diagrammen: der Baum zu seinen Vorfahren gezogen, der Fächer nach Sterbealter eingefärbt und um eine Generation erweitert, und das Generationen-Diagramm, das mit seiner +-Schaltfläche seine Eltern aufdeckt](images/charts.gif)

### Ein Diagramm öffnen <a id="opening-a-chart"></a>

**Ansicht → Diagramme, Ausgangsperson** öffnet die Diagramme mit Ihrer
Ausgangsperson (siehe
[Die Ausgangsperson](Search-and-Filters.de#the-home-person)). Haben Sie keine
festgelegt, werden Sie zuerst gebeten, eine Person auszuwählen. Die
Schaltfläche Diagramme einer Person oder Familie öffnet die Diagramme mit
dieser Person bzw. mit dem Vater der Familie (oder der Mutter, wenn es
keinen Vater gibt).

## Vorfahren- und Nachkommendiagramme <a id="ancestor-and-descendant-charts"></a>

Das klassische Baumlayout, aufwärts durch die Vorfahren einer Person oder
abwärts durch ihre Nachkommen. Klicken und ziehen Sie irgendwo auf dem
Diagramm, um es zu verschieben. Es lässt sich wie das Fächerdiagramm
exportieren (siehe [Ein Diagramm exportieren](#exporting-a-chart)).

## Fächerdiagramm <a id="fan-chart"></a>

Ein kreisförmiger „Fächer“ der Vorfahren einer Person.

### Einfärben nach Lebensdauer <a id="shading-by-lifespan"></a>

Eine Option färbt jedes Personensegment danach ein, wie lange die Person
tatsächlich gelebt hat, sodass lange und kurze Leben auf einen Blick
sichtbar sind.

### Mehr oder weniger Generationen <a id="more-or-fewer-generations"></a>

Die Statuszeile hat „+“- und „−“-Schaltflächen, um die Anzahl der
angezeigten Generationen wachsen oder schrumpfen zu lassen. Schrumpfen lädt
nie Daten nach, sodass ein erneutes Vergrößern sofort geht.

### Namen und Daten in jedem Segment <a id="names-and-dates-in-each-wedge"></a>

Jedes Segment zeigt den Namen der Person mit Geburts- und Sterbedatum
darunter, so viel hineinpasst, jede Zeile entlang ihres Rings gebogen.

- Ein für eine Zeile zu langer Name wird auf zwei aufgeteilt: Vornamen,
  dann Nachname.
- Wo nur eine Zeile passt, bleibt der Vorname erhalten, da er die
  Generationen voneinander unterscheidet.
- In den schmalen Segmenten entfernter Generationen läuft der Text vom
  Mittelpunkt nach außen, sodass viel mehr von jedem Namen hineinpasst.

Mit **Beschriftungen drehen** (standardmäßig an) wird Text, der sonst auf
dem Kopf stünde, in der unteren Hälfte des Fächers oder wohin Sie ihn
gedreht haben, so gewendet, dass er richtig herum zu lesen ist.

### Den Fächer drehen <a id="rotating-the-fan"></a>

Strg+Ziehen (oder Cmd+Ziehen) irgendwo auf dem Fächer, in beiden
Einfärbungsmodi, dreht ihn um seinen eigenen Mittelpunkt, um einen
bestimmten Zweig nach oben zu bringen.

- Mit zusätzlich gedrückter Umschalttaste dreht er sich in 15°-Schritten.
- Ein Ziehen, das wenige Grad vor der Senkrechten losgelassen wird, rastet
  genau aufrecht ein.
- Solange der Fächer gedreht ist, zeigt eine kleine Kompass-Schaltfläche
  oben rechts, wohin er zeigt. Ein Klick darauf dreht ihn sanft in seine
  ursprüngliche Ausrichtung zurück.

## Generationen-Diagramm <a id="generations-chart"></a>

Das Generationen-Diagramm zeigt die Eltern einer Person und ihre
vollständige Geschwisterreihe, einschließlich Halb-, Stief- und
Adoptivgeschwistern, für die das gewöhnliche Vorfahrendiagramm keinen
Platz hat. Eine waagerechte Trennlinie markiert die Grenze zwischen den
Generationen.

Neben den Bildlaufleisten können Sie irgendwo auf dem Diagramm klicken und
ziehen, um es zu verschieben, wie bei den anderen Diagrammen.

### Aufklappen und Einklappen <a id="expanding-and-folding"></a>

Ein „+“ klappt weiter nach außen auf. In jeder Generation, bis zu der Sie
aufklappen, erscheint eine vollständige Geschwisterreihe, nicht nur bei
der Ausgangsperson.

Ein gedämpftes graues „−“ erscheint neben jedem „+“, dessen Zweig bereits
aufgeklappt ist, um ihn wieder einzuklappen. Die Daten bleiben geladen,
sodass ein erneutes Aufklappen sofort geht.

### Halb- und Stiefgeschwister <a id="half-and-step-siblings"></a>

Vollgeschwister werden mit einem gemeinsamen „+“ gruppiert, da sie immer
zu denselben Eltern aufklappen. Ein Halb- oder Stiefgeschwisterzweig
bekommt eine eigene Gruppe und Beschriftung, jeweils mit einer eigenen
Linie zu ihrem eigenen Vater und ihrer eigenen Mutter, statt einer
mehrdeutigen Linie in der Mitte.

Eine Gruppe wird nur dann als „halb“ beschriftet, wenn sie einen leiblichen
Elternteil teilt. Eine Gruppe ohne gemeinsamen leiblichen Elternteil (z. B.
die eigenen Kinder eines späteren Ehepartners aus einer früheren Ehe) wird
als „Stief“ beschriftet, obwohl der Familiendatensatz dieser späteren Ehe
sonst genau wie ein Halbgeschwister-Datensatz aussieht.

### Ehepartner <a id="spouses"></a>

Wählen Sie eine Person aus und wählen Sie **Ehepartner ausklappen** auf
ihrer Detailkarte, um ihre Ehepartner neben ihrer eigenen Karte zu zeigen,
wo auch immer sie im Diagramm erscheint. Jeder Ehepartner wird als eigene
vollständige Geschwistergruppe gezeigt, mit eigenem „+“ zum Weiterklappen.

Sobald der Ehepartner aufgeklappt ist, verbindet sich die Linie ihrer
Kinder mit beiden Eltern statt nur mit der ursprünglich gezeigten Person.

### Kinder aus mehreren Ehen <a id="children-from-several-marriages"></a>

Eine Person mit Kindern aus mehr als einer Ehe bekommt je Ehe einen eigenen
Kinderkasten, jeweils mit einer eigenen Verbindungslinie zu den beiden
Eltern dieser Ehe.

### Beziehungsabzeichen <a id="relationship-badges"></a>

Jede Karte, deren Bindung an ihren Elternteil keine schlichte leibliche
Beziehung ist, ob Geschwister oder Kind, trägt ein kleines Abzeichen, das
sie benennt: Adoptiert, Stiefkind, Pflegekind, Gefördert oder Unbekannt.
Das sind dieselben Gramps-Beziehungsbegriffe wie überall sonst in der App.

### Kompaktes Layout <a id="compact-layout"></a>

Ein Kontrollkästchen **Kompakt** neben den Anweisungen des Diagramms:

- blendet das Foto jeder Karte aus,
- setzt Geburts- und Sterbedatum neben den Namen statt darunter,
- listet eine Geschwister- oder Kindergruppe als senkrechten Stapel statt
  nebeneinander.

Das hilft, sobald eine Geschwisterreihe breit wird.

## Ein Diagramm exportieren <a id="exporting-a-chart"></a>

Das Fächerdiagramm und das Vorfahren-/Nachkommendiagramm haben ein
Export-Symbol, das das Diagramm als PNG, JPEG, SVG oder PDF speichert, wie
der eigene Diagrammexport von Gramps Desktop. Der Dialog merkt sich Ihre
letzte Auswahl.

### Was exportiert wird <a id="what-gets-exported"></a>

Standardmäßig wird das ganze Diagramm exportiert, egal wie weit Sie es auf
dem Bildschirm gezoomt oder verschoben haben. Sie können stattdessen nur
die aktuelle Ansicht wählen. Exporte verwenden helle, druckfreundliche
Farben, auch im Dunkelmodus.

### Größe und Papier <a id="size-and-paper"></a>

- PNG und JPEG werden in einer Pixelgröße Ihrer Wahl gespeichert.
- SVG und PDF bleiben in jeder Größe scharf.
- Beim PDF wählen Sie Papierformat (A0–A5, B3–B5, Letter, Legal, Tabloid,
  ANSI C/D), Ausrichtung und Rand.

### Gedrehte Fächer <a id="rotated-fans"></a>

Ein gedrehter Fächer kann wie angezeigt oder aufrecht exportiert werden.
Ein aufrechter Export wendet seine Beschriftungen so, dass sie in der
aufrechten Ansicht richtig herum zu lesen sind.

### Namen in anderen Schriften <a id="names-in-other-scripts"></a>

Namen in lateinischer, griechischer oder kyrillischer Schrift bleiben im
PDF echter, markierbarer Text. Ein Diagramm mit Namen in anderen Schriften
(Chinesisch, Arabisch, Hebräisch, …) wird stattdessen als hochauflösendes
Bild im PDF gespeichert.
