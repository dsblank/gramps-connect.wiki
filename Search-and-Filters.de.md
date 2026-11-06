<!-- translated-from-sha: cd5b671ae5cc -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Search-and-Filters) · [Español](Search-and-Filters.es) · [Français](Search-and-Filters.fr) · [Nederlands](Search-and-Filters.nl) · [简体中文](Search-and-Filters.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Suche und Filter

Wie Sie Dinge in Ihrem Stammbaum finden: zugehörige Datensätze
durchstöbern, suchen und Filter erstellen, ohne eine Abfragesprache zu
lernen.

## In die Tiefe gehen, ohne den Überblick zu verlieren <a id="drilling-down-without-losing-your-place"></a>

Eine Person (oder Familie, Ort, Ereignis, …) aus einer Liste auswählen, und
alles Zugehörige erscheint daneben: ihre Ereignisse, Familie, Fotos,
Notizen und Quellen. Ein Klick auf eines davon öffnet dessen eigene Details
darunter, während die Liste und Ihre ursprüngliche Auswahl genau dort
bleiben, wo sie waren, egal wie tief Sie gehen.

### Zurück und Vorwärts <a id="back-and-forward"></a>

Die beiden Pfeile neben dem Namen Gramps Connect oben auf jeder Seite
gehen zurück und vorwärts durch die Stellen, an denen Sie waren: jeden
ausgewählten Datensatz, jede Liste, zu der Sie gewechselt haben, und jede
Karte, Zeitleiste, jedes Diagramm und jede Suchseite, die Sie geöffnet
haben. Sie sind ausgegraut, wenn es nirgends hinzugehen gibt.

Sie folgen demselben Verlauf wie die Zurück- und Vorwärts-Schaltflächen
des Browsers, sodass beides funktioniert. Der Unterschied: Der
Zurück-Pfeil der App hält bei der ersten Seite an, die Sie in Gramps
Connect geöffnet haben, statt Sie von der Website wegzuführen. In der
Desktop-App, die keine Browser-Werkzeugleiste hat, sind diese Pfeile der
Weg zurück.

## Den ganzen Stammbaum durchsuchen <a id="searching-the-whole-tree"></a>

Ein Suchfeld durchsucht jede Art von Datensatz (Personen, Familien,
Ereignisse, Orte, Quellen) zusammen. Die Ergebnisse sind wie bei einer
Suchmaschine aufgebaut, sortiert danach, wie gut jedes passt, mit einem
Kontext-Ausschnitt.

### Das Menü Ansicht <a id="the-view-menu"></a>

**Ansicht → Alles durchsuchen** ist der erste Eintrag im Menü Ansicht.
Darunter folgen die Wege zurück zu Datensätzen, die Sie schon kennen:
**Lesezeichen**, **Besucht** und **Änderungsprotokoll**.

Nach einer Trennlinie kommen die Bilder des ganzen Stammbaums. **Karte,
alles** und **Zeitleiste, alles** zeigen jeden Datensatz, anders als die
Schaltflächen Karte und Zeitleiste eines einzelnen Datensatzes, die nur
diesen zeigen. **Diagramme, Ausgangsperson** öffnet die Stammbaumdiagramme
mit Ihrer [Ausgangsperson](#the-home-person) oder bittet Sie, jemanden
auszuwählen, wenn Sie keine festgelegt haben.

Eine letzte Gruppe nach einer weiteren Trennlinie öffnet die eigenen
Listen der App: **Ausgabe**, **Diskussionen**, **Geschichten** und
**Blog**, dieselben Listen wie in der Seitenleiste.

### Beste Treffer zuerst <a id="best-matches-first"></a>

Der beste Treffer steht immer oben. Gramps Web API 3.25.0 hat geändert,
wie Suchergebnisse bewertet werden, und die App liest beide Arten von
Bewertung, sodass die Reihenfolge gleich ist, egal welche Version Ihr
Server verwendet.

### In Ihrer Sprache suchen <a id="searching-in-your-language"></a>

Die Suche verwendet die Sprache, die Sie für die App gewählt haben. Die
Angaben unter jedem Ergebnis (Daten, Ereignistypen) stehen in dieser
Sprache. Ab Gramps Web API 3.25.0 können Sie Standardtypen auch über
ihren Namen in Ihrer Sprache suchen: Mit der App auf Deutsch findet
„Taufe“ Taufen.

### Wenn der Suchindex noch nicht aufgebaut ist <a id="when-the-search-index-isnt-built-yet"></a>

Die Suche im ganzen Stammbaum braucht den Suchindex des Servers, der
getrennt vom Stammbaum selbst aufgebaut wird. Ein Server mit einer
Warteschlange für Hintergrundaufgaben baut ihn von selbst auf. Ohne eine
solche bleibt er leer, bis jemand ihn aufbaut, zum Beispiel nach dem
Upgrade auf Gramps Web API 3.25.0, das den alten Index durch einen neuen
ersetzt hat.

Ist der Index leer, sagt die Suchseite das, statt einfach nichts zu
finden. Stammbaum-Eigentümer und Admins bekommen dort direkt eine
Schaltfläche **Suchindex aufbauen**; sobald er fertig ist, läuft die
eingegebene Suche erneut. Alle anderen werden gebeten, den Eigentümer des
Stammbaums zu fragen, der ihn auch über **Werkzeuge → Suchindex neu
aufbauen** aufbauen kann. Während der Server den Index von selbst
aufbaut, sagt die Seite auch das und bittet Sie, es in ein paar Minuten
erneut zu versuchen.

### Kürzlich geänderte Datensätze <a id="recently-changed-records"></a>

**Ansicht → Änderungsprotokoll** listet jeden Datensatz im Stammbaum auf,
den zuletzt geänderten zuerst, egal wer ihn geändert hat, gruppiert unter
Heute, Gestern, Letzte 7 Tage, Letzte 30 Tage und Älter. Jeder sieht aus
wie ein Suchergebnis, mit Vorschaubild und einer Detailzeile, und ein
Klick öffnet den Datensatz. Die Reiter oben schränken die Liste auf eine
Art von Datensatz ein, etwa nur Personen oder nur Orte.

Drei Spalten rechts neben jedem Datensatz sagen mehr über seine letzte
Änderung:

- **Wann:** Datum und Uhrzeit, und wie lange das her ist.
- **Wer:** die Person, die sie vorgenommen hat.
- **Was:** ob der Datensatz hinzugefügt oder aktualisiert wurde, welche
  Felder sich geändert haben und wie viele Änderungen er insgesamt hatte.

Die Spalten Wer und Was stammen aus dem Änderungsverlauf des Datensatzes,
demselben, den seine Schaltfläche **Verlauf** zeigt. Ein Datensatz, der
zuletzt geändert wurde, bevor der Server einen Verlauf führte, oder nur in
Gramps Desktop, zeigt dort „Nicht erfasst“. In einem schmalen Fenster
rutschen die Spalten unter jeden Datensatz.

Die Seite zeigt zwanzig auf einmal; **Mehr laden** unten bringt die
nächsten zwanzig. Diskussionen, Geschichten und Chat-Nachrichten sind
ausgelassen, da sie eigene Seiten haben. Es ist die volle Fassung der
Karte **Änderungsprotokoll** auf der Startseite, deren Link **Alle
Änderungen ansehen** sie öffnet.

Sie liest denselben Suchindex wie die Suche im ganzen Stammbaum, zeigt
also denselben Hinweis und dieselbe Schaltfläche **Suchindex aufbauen**,
wenn der Index noch nicht aufgebaut ist.

### Besuchte Datensätze <a id="records-youve-visited"></a>

**Ansicht → Besucht** listet die Datensätze auf, die Sie geöffnet haben,
die neuesten zuerst, gruppiert unter Heute, Gestern, Letzte 7 Tage,
Letzte 30 Tage und Älter. Jeder sieht aus wie ein Suchergebnis und zeigt,
wann Sie ihn zuletzt geöffnet haben und wann er sich zuletzt geändert
hat. Öffnen Sie einen Datensatz erneut, rückt er wieder nach oben, statt
doppelt aufzutauchen. Die Reiter oben schränken die Liste auf eine Art
von Datensatz ein.

Ein Datensatz gilt als besucht, wenn Sie ihn in einer Liste auswählen und
eine Sekunde dabei bleiben, damit schnelles Durchgehen einer Liste mit
den Pfeiltasten die Seite nicht füllt. Einem Link zu einem Datensatz,
einem Suchergebnis oder Zurück und Vorwärts zu folgen zählt auch. Der
erste Datensatz, den eine Liste beim Öffnen von selbst auswählt, zählt
nicht.

Die Liste wird in Ihrem Browser gespeichert, nicht auf dem Server, also
gehört sie Ihnen allein und nur auf diesem Rechner: Die Desktop-App und
ein Webbrowser führen jeweils ihre eigene. Sie hält Ihre letzten 200
Datensätze, mit einer eigenen Liste für jeden Stammbaum und jede
angemeldete Person. Datensätze, die seit Ihrem Besuch gelöscht wurden,
fallen aus der Liste. **Verlauf löschen** oben leert sie.

Die Karte **Zuletzt besucht** auf der Startseite zeigt Ihre letzten acht,
mit **Alle besuchten ansehen**, um diese Seite zu öffnen.

### Lesezeichen <a id="bookmarks"></a>

Der Stern neben dem Namen eines Datensatzes in seinen Details markiert
ihn als Lesezeichen; ein erneuter Klick entfernt das Lesezeichen.
**Ansicht → Lesezeichen** listet sie alle auf, mit einem Abschnitt für
jede Art von Datensatz (Personen, Familien, Orte usw.) in der Reihenfolge,
in der sie hinzugefügt wurden, und wann sich jeder Datensatz zuletzt
geändert hat. Die Reiter oben zeigen nur eine Art.

Das sind die eigenen Lesezeichen von Gramps, im Stammbaum selbst
gespeichert, sodass alle, die am Stammbaum arbeiten, dieselbe Liste
sehen, ebenso Gramps Desktop, wenn es dieselbe Datenbank öffnet. Eines
hinzuzufügen oder zu entfernen erfordert die Berechtigung, den Stammbaum
zu bearbeiten. Alle anderen sehen den Stern nur bei Datensätzen, die
bereits ein Lesezeichen haben, und können ihn nicht ändern. Etiketten
können kein Lesezeichen bekommen, da Gramps für sie keine Lesezeichen
hat.

Die Seite lädt die Liste bei jedem Öffnen neu, damit sie Lesezeichen
erfasst, die andere inzwischen hinzugefügt haben. Ein Lesezeichen, dessen
Datensatz gelöscht wurde, wird nicht angezeigt, bleibt aber in der
gemeinsamen Liste; die Zeile unten auf der Seite zählt solche.

Die Karte **Lesezeichen** auf der Startseite zeigt die ersten acht, mit
**Alle Lesezeichen ansehen**, um diese Seite zu öffnen.

### Jahrestage <a id="anniversaries"></a>

Die Karte **Jahrestage** auf der Startseite zeigt die Geburten, Hochzeiten
und Todesfälle, deren Tag und Monat in die nächsten 7 Tage fallen, die
nächsten zuerst, mit dem abgedeckten Zeitraum („4.–10. Nov.“) in der Ecke
der Karte. Jede Zeile zeigt das Ereignis und wem es gehört, das
ursprüngliche Datum, wie viele Jahre es markiert und wie bald: „heute“,
„morgen“, „in 5 Tagen“. Ein Klick auf eine Zeile öffnet diese Person
bzw. bei einer Hochzeit das Paar.

### Neuere Ereignisse gewinnen eine volle Woche <a id="recent-events-win-a-busy-week"></a>

Die Karte zeigt acht. Enthält die Woche mehr, bekommen die neuesten
Ereignisse die Plätze, sodass der 14. Hochzeitstag einer Schwester den
Tod eines Ururgroßvaters im Jahr 1890 schlägt und ein Datum ohne Jahr
zuletzt kommt. Diese acht sind trotzdem nach Nähe sortiert (am selben Tag
die neuesten zuerst), und eine Zeile darunter sagt, wie viele weitere die
Woche hat.

### Frühere und spätere Jahrestage <a id="earlier-and-later-anniversaries"></a>

Die Pfeile **‹** und **›** gehen mit der Karte jeweils eine Woche zurück
oder vorwärts. **‹** vom Anfang aus zeigt die Woche, die Sie gerade
verpasst haben, mit „gestern“ oder „vor 5 Tagen“ und den Jahren, die
jedes Ereignis damals markierte. Die Pfeile reichen ein Jahr in jede
Richtung.

Bereits gesehene Zeiträume kommen sofort zurück. Ein neuer zeigt die
aktuelle Liste blass, mit einem kleinen Ladekreis neben den Pfeilen, bis
er eintrifft.

### Nur Lebende <a id="only-living"></a>

Haken Sie **Nur Lebende** unter dem Titel der Karte an, um alle
auszulassen, die gestorben sind. Todesfälle verschwinden, eine Geburt
erscheint nur, wenn diese Person lebt, und eine Hochzeit nur, wenn beide
Ehepartner leben. Ein Ereignis, das an niemanden angehängt ist, wird auch
ausgelassen.

Jemand gilt als gestorben, wenn ein Tod für ihn erfasst ist (eine
Beerdigung oder Einäscherung zählt auch) oder wenn er länger als die
**Lebensalter-Grenze** des Stammbaums zurück geboren wurde, 110 Jahre,
sofern nicht in den
[Einstellungen](Administration-and-Settings.de#living-age-limit) geändert.
Eine Taufe steht für eine fehlende Geburt. Jemand ohne erfassten Tod und
ohne Geburtsjahr gilt als lebend.

Dieselbe Grenze gilt für das Ereignis selbst: Eine Hochzeit, die länger
als die Lebensalter-Grenze zurückliegt, wird ausgelassen, auch wenn weder
Geburt noch Tod der Ehepartner erfasst sind, da sie nicht beide noch
leben können.

Das Kästchen wird in diesem Browser gespeichert. Ist es angehakt, sagt
die Karte vielleicht „…und eventuell mehr“ statt einer genauen Zahl, da
sie aufhört zu prüfen, sobald sie acht hat.

### Welche Daten zählen <a id="which-dates-count"></a>

Nur genaue Daten zählen. Ein Datum, das als etwa, vor, nach oder
geschätzt markiert ist, ein Bereich oder Zeitraum, eines ohne Tag oder
Monat oder eines in einem anderen als dem gregorianischen Kalender wird
ausgelassen. Ein Datum mit Tag und Monat, aber ohne Jahr, ist dabei, nur
ohne die Zahl der Jahre.

Die Karte umfasst alle im Stammbaum, lebend oder nicht. Private
Ereignisse sehen nur Personen, die private Datensätze sehen dürfen.

Die Karte lädt getrennt vom Rest der Startseite und zeigt „Suche nach
Jahrestagen…“, bis ihre Liste eintrifft, damit die anderen Karten nicht
auf sie warten. Bei einem sehr großen Stammbaum kann das für jemanden,
der als Gast angemeldet ist, mehrere Sekunden dauern.

## Eine Liste durchsuchen <a id="searching-one-list"></a>

Jede Liste hat außerdem ihr eigenes Suchfeld.

### Reine Textsuche <a id="plain-text-search"></a>

Standardmäßig führt das Feld einen schnellen reinen Textabgleich gegen die
üblichen Felder dieses Datensatztyps durch.

### GOQL-Suche <a id="goql-search"></a>

Ein Kontrollkästchen neben dem Feld schaltet es auf [GOQL](GOQL.de) um, eine
kleine Abfragesprache für viel gezieltere Fragen: etwa alle mit einem
bestimmten Nachnamen, die vor einem bestimmten Jahr an einem bestimmten Ort
geboren wurden, oder jede Familie, in der die Mutter vor dem Vater starb.

### Ihre Auswahl bleibt erhalten <a id="your-selection-stays-put"></a>

Eine neue Suche eingeben, sie löschen, einen Filter anwenden oder auf eine
Spaltenüberschrift zum Sortieren klicken: All das behält den ausgewählten
Datensatz bei, solange er noch im Ergebnis vorkommt. Falls nicht, springt
die Auswahl auf die erste Zeile der jetzt angezeigten Ergebnisse.

## Filter <a id="filters"></a>

Eine Schaltfläche **Filter** neben dem Titel jeder Hauptliste (Personen,
Familien, Ereignisse, Orte, Aufbewahrungsorte, Quellen, Fundstellen,
Medien, Notizen; jede Liste außer Etiketten) öffnet einen Dialog zum
Auswählen eines gespeicherten Filters oder zum Erstellen eines eigenen.

![Einen Filter für die Personenliste aus zwei Regeln bauen, „Females“ und „People with media“: angewendet verkleinert er die Liste auf 34 Personen und die Kopfzeile nennt den Filter; nach dem Entfernen ist die ganze Liste wieder da](images/filters.gif)

### Einen gespeicherten Filter auswählen <a id="picking-a-saved-filter"></a>

**Gespeicherten Filter laden…** lädt einen vorher gespeicherten, benannten
Filter erneut. Der leere erste Eintrag beginnt neu.

Der Rest des Dialogs bleibt hinter einem eingeklappten Schalter
**▸ Optionen bearbeiten** verborgen, sodass das Auswählen eines
gespeicherten Filters und Anwenden zwei Klicks braucht, mit dem
vollständigen Editor einen Klick entfernt.

### Einen Filter erstellen <a id="building-a-filter"></a>

Öffnet man **Optionen bearbeiten**, erscheinen die Schaltfläche **Eigene
Regeln** und, unter einer kleinen Überschrift „Filter-Baukasten“, ein
Regeleditor.

#### Eingebaute Regeln <a id="built-in-rules"></a>

**+ Regel hinzufügen** öffnet eine durchsuchbare, nach Kategorie
gruppierte Liste alltäglicher Regeln; ein Klick auf eine Regel fügt sie
hinzu. Ist der Filter leer, ist die Liste
bereits aufgeklappt, sodass das Anwenden einer einzelnen Regel keinen
zusätzlichen Klick braucht. Beispiele:

- Weiblich / Männlich
- kein erfasstes Geburtsdatum
- fehlende Eltern
- hat Medien
- mit einem selbst eingegebenen Etikett versehen (jedes Etikett im
  Stammbaum)
- geboren oder gestorben zwischen zwei selbst eingegebenen Daten (jedes von
  Gramps verstandene Datum, nicht nur ein bloßes Jahr)

Es gibt Dutzende weitere, passend zu den Eigene-Filter-Regeln der
Desktop-App. Die eingebaute Liste deckt derzeit Personen und Familien ab,
wie der eigene Regelsatz der Desktop-App. Jede andere Liste bekommt
trotzdem den vollständigen Dialog, also eigene Regeln erstellen und Filter
speichern und laden, nur mit einer leeren eingebauten Liste als
Ausgangspunkt.

#### Regeln kombinieren: UND, ODER und NICHT <a id="combining-rules-and-or-and-not"></a>

Kombinieren Sie mehrere Regeln mit UND oder ODER, und schachteln Sie eine
Regelgruppe in eine andere, um beides zu mischen. Verneinen Sie jede
einzelne Regel oder ganze Gruppe mit ihrem eigenen Kontrollkästchen. Anders
als in der Desktop-App ist kein separater „nicht“-Filter nötig.

Im Hintergrund baut der Dialog dasselbe GOQL, das der GOQL-Modus des
Suchfelds verwendet, darunter schreibgeschützt angezeigt, innerhalb von
Optionen bearbeiten.

### Einen gespeicherten Filter ändern <a id="changing-a-saved-filter"></a>

Um einen gespeicherten Filter zu ändern, laden Sie ihn und bearbeiten Sie
seine Regeln in Optionen bearbeiten. Dabei erscheint ein Hinweis
„Ungespeicherte Änderungen“ neben dem Auswahlmenü.

Das Wechseln zu einem anderen gespeicherten Filter (oder zurück auf leer),
während dieser Hinweis angezeigt wird, fragt erst um Bestätigung, sodass
eine laufende Bearbeitung nie durch die Auswahl eines anderen Eintrags im
Menü verworfen wird.

### Einen Filter speichern <a id="saving-a-filter"></a>

- **Speichern** (aktiviert, sobald Sie etwas geändert haben) speichert Ihre
  Änderungen in den geladenen Filter zurück.
- **Kopieren…** lässt das Original unangetastet und legt einen eigenen
  Filter an, zunächst „Name dieses Filters (Kopie)“ genannt.
- **Speichern…** (wenn nichts geladen ist) gibt einem neuen Filter
  erstmals einen Namen.

Kopieren und Speichern lehnen einen Namen ab, den ein anderer gespeicherter
Filter derselben Liste bereits verwendet, direkt im Benennungsdialog,
sodass ein zweiter Filter den ersten nicht überdecken kann.

### Einen Filter löschen <a id="deleting-a-filter"></a>

**Löschen** entfernt den geladenen gespeicherten Filter und leert den
Filter-Baukasten. Es sitzt in der Schaltflächenzeile unten neben Leeren,
Speichern und Anwenden und ist deaktiviert, solange nichts geladen ist
(„Neuer Filter“).

### Schließen ohne Speichern <a id="closing-without-saving"></a>

Es gibt keine Abbrechen-Schaltfläche. Der Dialog schreibt nichts, bis Sie
auf Anwenden, Speichern oder Kopieren klicken, sodass ihn auf andere Weise
zu schließen (das × oder ein Klick daneben) bereits abbricht.

### Eigene Regeln <a id="custom-rules"></a>

Wird eine Regel gebraucht, die nicht in der eingebauten Liste steht?
**Eigene Regeln**, innerhalb von Optionen bearbeiten, öffnet eine kleine
Verwaltung, in der Sie einen rohen GOQL-Ausschnitt benennen und speichern.
Das ist die einzige Stelle in den Filtern, die rohen Abfragetext
akzeptiert. Ein eingekreistes „i“ daneben öffnet denselben
GOQL-Syntaxverweis, den das Suchfeld verwendet.

Der Ausschnitt wird beim Tippen im Hintergrund gegen Ihren Stammbaum
ausgeführt, sodass **Erstellen** und **Speichern** erst aktiviert werden,
wenn er gültig ist. Ein Tippfehler fällt sofort auf, nicht erst bei der
nächsten Verwendung der Regel.

Jede selbst erstellte Regel lässt sich bearbeiten oder löschen. Jede
erscheint ab dann in **+ Regel hinzufügen** als gewöhnliche,
wiederverwendbare Regel.

#### Regeln mit Parametern <a id="rules-with-parameters"></a>

Eine eigene Regel kann eigene benannte, typisierte Parameter annehmen, wie
die eingebauten Etikett- und Datumsregeln. Fügen Sie einen oder mehrere
Parameter hinzu (Text oder Ganzzahl) und referenzieren Sie jeden als
`{name}` im GOQL. Nach dem Speichern zeigt die Regel ein Eingabefeld in
**+ Regel hinzufügen**.

### Den aktiven Filter sehen <a id="seeing-the-active-filter"></a>

Ist ein Filter aktiv, zeigt die Listenüberschrift eine
Klartext-Zusammenfassung neben der Filter-Schaltfläche und ihrer
Löschen-Schaltfläche (×), z. B. „Weiblich UND NICHT (Verwitwet ODER
Geschieden)“, sodass Sie erkennen, was angewendet ist, ohne den Dialog zu
öffnen.

### Mit allem arbeiten, was ein Filter findet <a id="acting-on-everything-a-filter-finds"></a>

Um jeden Datensatz zu löschen oder zu etikettieren, den ein Filter oder
eine Suche findet, drücken Sie Strg/Cmd+A in der Liste, um alle
auszuwählen, und verwenden dann Löschen oder Etikett. Siehe
[Alles auswählen, was eine Liste zeigt](Data-Model-and-Editing.de#selecting-everything-a-list-shows).

## Die Ausgangsperson <a id="the-home-person"></a>

Legen Sie eine bestimmte Person als eigenen Bezugspunkt im Stammbaum fest.
Die Startseite und einige Community-Add-ons bauen darauf auf.

Wird die Personenliste in einer Sitzung zum ersten Mal geöffnet, ist die
Ausgangsperson statt der ersten Zeile ausgewählt, es sei denn, Sie kamen
bereits mit einer bestimmten ausgewählten Person dorthin.
