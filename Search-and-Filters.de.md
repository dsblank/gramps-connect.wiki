<!-- translated-from-sha: 023687ce4570 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Search-and-Filters) · [Español](Search-and-Filters.es) · [Français](Search-and-Filters.fr) · [Nederlands](Search-and-Filters.nl) · [简体中文](Search-and-Filters.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Suche und Filter

Wie du Dinge in deinem Stammbaum findest: verwandte Datensätze
durchblättern, suchen und Filter bauen, ohne eine Abfragesprache zu
lernen.

## Tiefer gehen, ohne den Platz zu verlieren <a id="drilling-down-without-losing-your-place"></a>

Wähle eine Person (oder Familie, einen Ort, ein Ereignis …) aus einer
Liste, und alles, was mit ihr zusammenhängt, erscheint daneben: ihre
Ereignisse, Familie, Fotos, Notizen und Quellen. Klicke auf eines davon,
und seine eigenen Details öffnen sich darunter, während die Liste und
deine ursprüngliche Auswahl genau bleiben, wo sie waren, egal wie tief du
gehst.

### Was der untere Bereich bietet <a id="what-the-lower-pane-offers"></a>

Der untere Bereich zeigt einen Datensatz, zu dem du über einen Link
gekommen bist, und hat daher keine Schaltfläche **Hinzufügen**. Um eine
neue Person, Familie, ein Ereignis oder einen anderen Datensatz
hinzuzufügen, verwende die Schaltfläche **… hinzufügen** im oberen Bereich
oder das Menü **Hinzufügen**. **Bearbeiten**, **Löschen** und die anderen
Schaltflächen des Datensatzes sind weiterhin da.

### Zurück und Vorwärts <a id="back-and-forward"></a>

Die beiden Pfeile neben dem Namen Gramps Connect oben auf jeder Seite
gehen zurück und vorwärts durch die Stellen, an denen du warst: jeden
gewählten Datensatz, jede Liste, zu der du gewechselt bist, und jede
geöffnete Karte, Zeitleiste, jedes Diagramm und jede Suchseite. Die Pfeile sind
ausgegraut, wenn es nirgendwohin geht.

Die Pfeile folgen demselben Verlauf wie die Schaltflächen Zurück und Vorwärts
des Browsers, sodass beides funktioniert. Der Unterschied: Der Pfeil
Zurück der App hält bei der ersten Seite an, die du in Gramps Connect
geöffnet hast, statt dich von der Seite wegzuführen. In der Desktop-App,
die keine Browserleiste hat, sind diese Pfeile der Weg zurück.

### Links nennen ihren Stammbaum <a id="links-name-their-tree"></a>

Die Adresse jeder Seite enthält den Stammbaum, zu dem sie gehört, als
`#/t/<Stammbaum-ID>/` vor dem Rest der Adresse. Ein Link, den du kopierst
und jemandem schickst, zeigt auf diesen Stammbaum, nicht auf den, bei dem
die lesende Person gerade angemeldet ist. Ältere Links ohne Stammbaum
funktionieren weiterhin: Solche Links öffnen sich in deinem aktuellen Stammbaum,
und die Adresse bekommt den Stammbaum hinzugefügt.

Öffnest du einen Link aus einem anderen Stammbaum, folgt Gramps Connect
ihm nicht, weil seine Datensätze in dem Stammbaum, bei dem du angemeldet
bist, nicht existieren. Stattdessen sagt eine Meldung, dass der Link für
einen anderen Stammbaum ist. Ein Administrator der Seite sieht auch den
Namen dieses Stammbaums. **Hierbleiben** schließt die Meldung. **Bei
diesem Stammbaum anmelden** meldet dich ab und behält den Link, sodass er
sich öffnet, sobald du dich mit einem Konto für diesen Stammbaum
anmeldest.

## Den ganzen Stammbaum durchsuchen <a id="searching-the-whole-tree"></a>

Ein einziges Suchfeld durchsucht alle Arten von Datensätzen (Personen,
Familien, Ereignisse, Orte, Quellen) zusammen. Die Ergebnisse sind wie bei
einer Suchmaschine angeordnet, nach Güte der Übereinstimmung sortiert, mit
einem Textausschnitt als Zusammenhang.

### Das Suchfeld oben <a id="the-search-box-at-the-top"></a>

Oben rechts auf jeder Seite steht ein Feld **Alle durchsuchen**. Tippe,
wonach du suchst, und drücke die Eingabetaste, um zu sehen, was im ganzen
Stammbaum passt. Es ist dieselbe Suche wie **Ansicht > Alle durchsuchen** und
auf dieser Seite ausgeblendet, da sie ein eigenes Feld hat.

In einem schmalen Fenster erscheint das Feld nicht; verwende dort
**Ansicht > Alle durchsuchen**.

### Das Menü Ansicht <a id="the-view-menu"></a>

**Ansicht > Alle durchsuchen** ist der erste Eintrag im Menü Ansicht.
Darunter stehen die Wege zurück zu Datensätzen, die du schon kennst:
**Lesezeichen**, **Besucht** und **Änderungsprotokoll**.

Nach einem Trennstrich kommen die Bilder des ganzen Stammbaums. **Alle auf
der Karte** und **Alle auf der Zeitleiste** zeigen jeden Datensatz, anders
als die Schaltflächen Karte und Zeitleiste an einem einzelnen Datensatz,
die nur diesen zeigen. **Diagramme, Hauptperson** öffnet die
Stammbaumdiagramme bei deiner [Hauptperson](#the-home-person) oder bittet
dich, jemanden zu wählen, wenn du keine festgelegt hast.

Eine letzte Gruppe nach einem weiteren Trennstrich öffnet die eigenen
Listen der App: **Ausgabe**, **Diskussionen**, **Geschichten** und
**Blog**, dieselben Listen wie in der Seitenleiste.

### In deiner Sprache suchen <a id="searching-in-your-language"></a>

Die Suche verwendet die Sprache, die du für die App gewählt hast. Die
Angaben unter jedem Ergebnis (Daten, Ereignistypen) sind in dieser
Sprache geschrieben. Ab Gramps Web API 3.25.0 kannst du übliche Typen
auch über ihren Namen in deiner Sprache suchen: Bei deutscher App findet
„Taufe“ Taufen.

### Wenn der Suchindex noch nicht aufgebaut ist <a id="when-the-search-index-isnt-built-yet"></a>

Die Suche im ganzen Stammbaum braucht den Suchindex des Servers, der
getrennt vom Stammbaum selbst aufgebaut wird. Ein Server mit einer
Warteschlange für Hintergrundaufgaben baut ihn selbst auf. Ohne eine
bleibt er leer, bis jemand ihn aufbaut, etwa nach dem Update auf Gramps
Web API 3.25.0, das den alten Index durch einen neuen ersetzt hat.

Ist der Index leer, sagt die Suchseite das, statt einfach nichts zu
finden. Eigentümer und Administratoren des Stammbaums bekommen gleich dort
eine Schaltfläche **Suchindex aufbauen**; ist er fertig, läuft die
eingetippte Suche erneut. Alle anderen werden gebeten, den Eigentümer des
Stammbaums zu fragen, der ihn auch über **Werkzeuge > Suchindex neu
aufbauen** aufbauen kann. Baut der Server den Index gerade selbst auf,
sagt die Seite auch das und bittet, es in ein paar Minuten erneut zu
versuchen.

### Wenn dem Suchindex die meisten Datensätze fehlen <a id="when-the-search-index-is-missing-most-records"></a>

Ein Index kann auch nur teilweise gefüllt sein. Jeder Datensatz, den du
in Gramps Connect speicherst, kommt in den Index, auch wenn der Index nie
aufgebaut wurde. So kann ein Stammbaum mit nicht aufgebautem Index
trotzdem ein paar Datensätze darin haben, etwa einen auf der Beweistafel
gespeicherten Fall. Suchen finden dann diese wenigen Datensätze und
verfehlen alles andere.

Enthält der Index weniger als die Hälfte der Datensätze des Stammbaums,
zeigt die Suchseite einen Hinweis darauf. Eigentümer und Administratoren
des Stammbaums bekommen gleich dort eine Schaltfläche **Suchindex neu
aufbauen**; alle anderen werden gebeten, den Eigentümer des Stammbaums
zu fragen. Das Feld **Zur Tafel hinzufügen** der Tafel und **Ansicht >
Änderungsprotokoll** zeigen denselben Hinweis.

### Kürzlich geänderte Datensätze <a id="recently-changed-records"></a>

**Ansicht > Änderungsprotokoll** listet jeden Datensatz des Stammbaums,
den zuletzt geänderten zuerst, egal wer ihn geändert hat, gruppiert unter
Heute, Gestern, Letzte 7 Tage, Letzte 30 Tage und Älter. Jeder sieht aus
wie ein Suchergebnis, mit Vorschaubild und einer Zeile Angaben, und ein
Klick öffnet den Datensatz. Die Reiter oben beschränken die Liste auf eine
Art von Datensatz, etwa nur Personen oder nur Orte.

Drei Spalten rechts neben jedem Datensatz sagen mehr über seine letzte
Änderung:

- **Wann:** Datum und Uhrzeit und wie lange das her ist.
- **Wer:** die Person, die sie gemacht hat.
- **Was:** ob der Datensatz hinzugefügt oder aktualisiert wurde, welche
  Felder sich geändert haben und wie viele Änderungen er insgesamt hatte.

Die Spalten Wer und Was kommen aus dem Änderungsverlauf des Datensatzes,
demselben, den seine Schaltfläche **Verlauf** zeigt. Ein Datensatz, der
zuletzt geändert wurde, bevor der Server einen Verlauf führte, oder nur
in Gramps Desktop, zeigt dort „Nicht erfasst“. In einem schmalen Fenster
rücken die Spalten unter jeden Datensatz.

Die Seite zeigt zwanzig auf einmal; **Mehr laden** unten bringt die
nächsten zwanzig. Diskussionen, Geschichten und Chatnachrichten fehlen, da
sie eigene Seiten haben. Es ist die vollständige Fassung der Karte
**Änderungsprotokoll** auf der Startseite, deren Link **Alle Änderungen
ansehen** sie öffnet.

Sie liest denselben Suchindex wie die Suche im ganzen Stammbaum und zeigt
daher denselben Hinweis und dieselbe Schaltfläche **Suchindex aufbauen**,
wenn der Index nicht aufgebaut ist.

### Datensätze, die du besucht hast <a id="records-youve-visited"></a>

**Ansicht > Besucht** listet die Datensätze, die du geöffnet hast, den
neuesten zuerst, gruppiert unter Heute, Gestern, Letzte 7 Tage, Letzte 30
Tage und Älter. Jeder sieht aus wie ein Suchergebnis und zeigt, wann du
ihn zuletzt geöffnet hast und wann er sich zuletzt geändert hat. Einen
Datensatz erneut zu öffnen holt ihn wieder nach oben, statt ihn zweimal
aufzuführen. Die Reiter oben beschränken die Liste auf eine Art von
Datensatz.

Ein Datensatz gilt als besucht, wenn du ihn in einer Liste wählst und eine
Sekunde dabei bleibst, sodass schnelles Durchgehen einer Liste mit den
Pfeiltasten die Seite nicht füllt. Einem Link zu einem Datensatz zu
folgen, ein Suchergebnis oder Zurück und Vorwärts zählen auch. Der erste
Datensatz, den eine Liste beim Öffnen von selbst auswählt, zählt nicht.

Die Liste liegt in deinem Browser, nicht auf dem Server, gehört also nur
dir und nur auf diesem Rechner: Die Desktop-App und ein Webbrowser führen
jeweils ihre eigene. Sie enthält deine letzten 200 Datensätze, mit einer
eigenen Liste für jeden Stammbaum und jede angemeldete Person. Seitdem
gelöschte Datensätze fallen aus der Liste. **Verlauf löschen** oben leert
sie.

Die Karte **Zuletzt besucht** auf der Startseite zeigt deine letzten acht,
mit **Alle besuchten ansehen**, um diese Seite zu öffnen.

Die Liste oben ist der Reiter **Datensätze**. Der Reiter **Aktivität**
daneben oben auf der Seite zeigt stattdessen deine Forschung Schritt für
Schritt.

### Deine Forschungsaktivität <a id="your-research-activity"></a>

**Ansicht > Besucht > Aktivität** listet jeden Schritt deiner Forschung in
der Reihenfolge, in der du ihn gemacht hast, den neuesten zuerst. Dazu
gehören die Datensätze, die du öffnest, die Listen, Karten, Zeitleisten
und Diagramme, die du ansiehst, Suchen in einer Liste oder in Alle
durchsuchen, Filter, die du anwendest, die Seiten, die du aus der Externen
Suche öffnest, das Fenster Beziehung, Berichte, Gramplets und deine
eigenen Änderungen. Anders als im Reiter Datensätze erscheint ein dreimal
geöffneter Datensatz dreimal.

Schritte werden in Sitzungen gruppiert. Eine Pause von einer halben Stunde
oder mehr beginnt eine neue. Die Überschrift jeder Sitzung zeigt ihren
Tag, Anfangs- und Endzeit, wie lange sie dauerte und wie viele Schritte sie
hatte. Jeder Schritt zeigt die Uhrzeit, zu der du ihn gemacht hast, und
rechts ungefähr, wie lange du damit verbracht hast: die Zeit bis zu
deinem nächsten Schritt. Zeit, in der der Tab der App im Hintergrund war,
zählt nicht.

Klicke auf einen Schritt, um zu ihm zurückzukehren. Ein Datensatz oder
Diagramm öffnet sich erneut, eine Suche läuft erneut mit denselben
Wörtern, ein Filter wird erneut angewandt, und eine fremde Seite öffnet
sich erneut mit derselben Suche. Berichte und Gramplets werden
aufgeführt, lassen sich von hier aber nicht wiederholen. Ein seitdem
gelöschter Datensatz erscheint als „(gelöscht)“.

Mehrere nacheinander geöffnete Datensätze derselben Art werden zu einer
Zeile zusammengefasst, etwa „5 Personen geöffnet“, und mehrere Änderungen
an einem Datensatz zu „… bearbeitet, 3 Änderungen“. Klicke auf die Zeile,
um jeden Schritt zu sehen.

Deine Schritte liegen nur in diesem Browser, wie beim Reiter Datensätze,
mit einer eigenen Liste pro Stammbaum und angemeldeter Person. Sie
enthält deine letzten 3.000 Schritte. Deine Änderungen sind anders: Sie
kommen aus dem eigenen Änderungsverlauf des Stammbaums, sodass hier auch
Änderungen erscheinen, die du an einem anderen Rechner gemacht hast. Wer
die Rolle Gast hat, sieht keine Änderungen. **Aktivität löschen** leert
die Liste der Schritte, lässt deine Änderungen aber im Verlauf des
Stammbaums.

Die Karte **Neueste Aktivität** auf der Startseite zeigt deine letzten
acht Schritte, jeweils mit der Angabe, wie lange das her ist. Geöffnete
Datensätze fehlen dort, da die Karte **Zuletzt besucht** sie schon zeigt.
Klicke auf einen, um zu ihm zurückzukehren, wie auf dieser Seite. **Alle
Aktivitäten ansehen** öffnet den Reiter Aktivität.

### Lesezeichen <a id="bookmarks"></a>

Der Stern neben dem Namen eines Datensatzes in seinen Details setzt ein
Lesezeichen; ein erneuter Klick entfernt es. **Ansicht > Lesezeichen**
listet sie alle, mit einem Abschnitt für jede Art von Datensatz (Personen,
Familien, Orte und so weiter) in der Reihenfolge, in der sie hinzugefügt
wurden, und mit dem Zeitpunkt der letzten Änderung jedes Datensatzes. Die
Reiter oben zeigen nur eine Art.

Das sind die eigenen Lesezeichen von Gramps, im Stammbaum selbst
gespeichert, sodass alle, die am Stammbaum arbeiten, dieselbe Liste sehen,
und auch Gramps Desktop, wenn es dieselbe Datenbank öffnet. Eines
hinzuzufügen oder zu entfernen braucht die Erlaubnis, den Stammbaum zu
bearbeiten. Alle anderen sehen den Stern nur an Datensätzen, die schon ein
Lesezeichen haben, und können ihn nicht ändern. Etiketten können kein
Lesezeichen bekommen, da Gramps für sie keine Lesezeichen hat.

Die Seite lädt die Liste bei jedem Öffnen neu und bekommt so Lesezeichen
mit, die andere inzwischen hinzugefügt haben. Ein Lesezeichen, dessen
Datensatz gelöscht wurde, wird nicht gezeigt, bleibt aber in der
gemeinsamen Liste; die Zeile unten auf der Seite zählt solche.

Die Karte **Lesezeichen** auf der Startseite zeigt die ersten acht, mit
**Alle Lesezeichen ansehen**, um diese Seite zu öffnen.

### Jahrestage <a id="anniversaries"></a>

Die Karte **Jahrestage** auf der Startseite zeigt die Geburten,
Hochzeiten und Todesfälle, deren Tag und Monat in die nächsten 7 Tage
fallen, die nächsten zuerst, mit den abgedeckten Tagen („4.–10. Nov.“) in
der Ecke der Karte. Jede Zeile zeigt das Ereignis und zu wem es gehört,
das ursprüngliche Datum, wie viele Jahre es zurückliegt und wie bald es
ist: „heute“, „morgen“, „in 5 Tagen“. Ein Klick auf eine Zeile öffnet
diese Person oder bei einer Hochzeit das Paar.

### Frühere und spätere Jahrestage <a id="earlier-and-later-anniversaries"></a>

Die Pfeile **‹** und **›** gehen mit der Karte eine Woche zurück oder vor.
**‹** vom Anfang zeigt die Woche, die du gerade verpasst hast, mit
„gestern“ oder „vor 5 Tagen“ und den Jahren, die jeder damals markierte.
Die Pfeile reichen ein Jahr in jede Richtung.

Schon gesehene Zeiträume kommen sofort zurück. Ein neuer zeigt die
aktuelle Liste blass, mit einem kleinen Ladekreis bei den Pfeilen, bis er
da ist.

### Nur Lebende <a id="only-living"></a>

Hake **Nur Lebende** unter dem Titel der Karte an, um alle Verstorbenen
wegzulassen. Todesfälle verschwinden, eine Geburt erscheint nur, wenn
diese Person lebt, und eine Hochzeit nur, wenn beide Ehepartner leben. Ein
Ereignis, das mit niemandem verknüpft ist, fällt ebenfalls weg.

Jemand gilt als verstorben, wenn ein Tod für ihn verzeichnet ist (auch
eine Beerdigung oder Einäscherung zählt) oder wenn er länger vor heute
geboren wurde als die **Altersgrenze für Lebende** des Stammbaums, 110
Jahre, wenn sie nicht in den
[Einstellungen](Administration-and-Settings.de#living-age-limit) geändert
wurde. Eine Taufe tritt an die Stelle einer fehlenden Geburt. Wer weder
einen Tod noch ein Geburtsjahr verzeichnet hat, gilt als lebend.

Dieselbe Grenze gilt für das Ereignis selbst: Eine Hochzeit, die länger
zurückliegt als die Altersgrenze für Lebende, fällt weg, auch wenn weder
Geburt noch Tod eines Ehepartners verzeichnet sind, da nicht beide noch
leben können.

Das Kästchen merkt sich dieser Browser. Ist es angehakt, sagt die Karte
vielleicht „… und vielleicht weitere in diesen 7 Tagen“ statt einer
genauen Zahl, da sie aufhört zu prüfen, sobald sie acht hat.

### Welche Daten zählen <a id="which-dates-count"></a>

Nur genaue Daten zählen. Ein Datum mit um, vor, nach oder geschätzt, ein
Bereich oder eine Spanne, eines ohne Tag oder Monat oder eines in einem
anderen als dem gregorianischen Kalender fällt weg. Ein Datum mit Tag und
Monat, aber ohne Jahr, zählt mit, nur ohne die Zahl der Jahre.

Die Karte umfasst alle im Stammbaum, lebend oder nicht. Vertrauliche
Ereignisse erscheinen nur für Personen, die vertrauliche Datensätze sehen
dürfen.

Die Karte lädt getrennt vom Rest der Startseite und zeigt „Jahrestage
werden gesucht …“, bis ihre Liste da ist, sodass die anderen Karten nicht
auf sie warten. In einem sehr großen Stammbaum kann das für jemanden, der
als Gast angemeldet ist, mehrere Sekunden dauern.

## Eine Liste durchsuchen <a id="searching-one-list"></a>

Jede Liste hat außerdem ihr eigenes Suchfeld.

### Suche nach einfachem Text <a id="plain-text-search"></a>

Standardmäßig sucht das Feld schnell nach einfachem Text in den üblichen
Feldern dieses Datensatztyps.

In der Personenliste passt ein Wort auch zur Gruppe eines Nachnamens,
sodass eine Suche nach „Meier“ einen als Meier gruppierten Maier findet.
Siehe [Nachnamensgruppen](Administration-and-Settings.de#surname-groups).

In der Ereignisliste passt ein Wort zum Ort des Ereignisses, über dessen
Titel oder dessen eigenen Namen. Stammbäume, die das „Ortsformat
automatisieren“ von Gramps verwenden, lassen Ortstitel leer, also findet
der Name sie, genau wie die Suche der Ortsliste. Nur der eigene Name des
Ortes zählt: Eine Suche nach einem Bundesland findet keine Ereignisse in
den Städten dieses Landes.

### Nach Typ suchen <a id="searching-by-type"></a>

In Listen, deren Datensätze einen Typ haben, passt das Feld auch zum
Namen des Typs: Ereignisse (Volkszählung, Geburt), Orte (Stadt, Kreis),
Familien (Verheiratet, Eingetragene Partnerschaft), Aufbewahrungsorte
(Bibliothek, Archiv), Notizen (Forschung, Abschrift) und Medien (Bild,
Dokument, Gramplet, Kartendatei). „Volkszählung“ in der Ereignisliste
findet jedes Volkszählungsereignis, dazu jedes Ereignis, dessen
Beschreibung oder Ort es erwähnt.

Der Typ muss in ganzen Wörtern genannt werden, auf Englisch oder in der
Sprache, in der die App erscheint: „marriage“ findet Marriage, Marriage
Banns und die anderen Heiratstypen, und „service“ findet Military
Service, aber „mar“ passt zu keinem Typ. So bringt eine Suche nach einem
Namen wie Margaret nicht auch jede verheiratete Familie mit.

Ein eigener Typ (einer, den du in Gramps eingetippt statt aus seiner
Liste gewählt hast, etwa „Steuerliste“) wird gefunden, wenn du seinen
ganzen Namen tippst, in beliebiger Groß- und Kleinschreibung.

In der Medienliste sind die Typen die, die ihre Spalte Typ zeigt, sodass
„Bild“ Bilder und „gramplet“ Gramplets findet.

### GOQL-Suche <a id="goql-search"></a>

Ein Kästchen neben dem Feld schaltet es auf [GOQL](GOQL.de) um, eine kleine
Abfragesprache für viel genauere Fragen: etwa alle mit einem bestimmten
Nachnamen, die vor einem bestimmten Jahr an einem bestimmten Ort geboren
wurden, oder jede Familie, in der die Mutter vor dem Vater starb.

### Den Namen einer Spalte in GOQL verwenden <a id="using-a-columns-name-in-goql"></a>

Statt das GOQL hinter einer Spalte auszuschreiben, kannst du die Spalte
in Backticks nennen. Bei Familien findet `` "Fred" in `Father` `` jede
Familie, deren Vatername „Fred“ enthält. Bei Personen mit einer Spalte
namens „Enkel“ findet `` `Enkel` > 5 `` Personen mit mehr als fünf.
Namen ignorieren Groß- und Kleinschreibung.

Jede Spalte der Liste funktioniert: die eingebauten (`Father`, `Birth`,
`Gramps ID`, mit ihren englischen Namen), die gemeinsamen Spalten des
Stammbaums, auch wenn deine Liste sie nicht zeigt, und in diesem Browser
gespeicherte Spalten. Kurz bevor die Suche läuft, wird jeder Name durch
das GOQL dieser Spalte ersetzt, sodass eine Suche immer die Spalte
verwendet, wie sie jetzt ist. Ist die Spalte ein einfacher Pfad, kannst
du daran weiterlesen: `` `Birth`.sortval `` ist `birth.date.sortval`.

Ein Name, der zu keiner Spalte passt, stoppt die Suche und sagt, welcher.
Die Tab-Vervollständigung bietet die Spaltennamen der Liste überall an,
wo ein Feld stehen könnte, und nach einem Backtick nur Spaltennamen.

### Hauptperson, Hauptfamilie und Lesezeichen in GOQL <a id="the-home-person-home-family-and-bookmarks-in-goql"></a>

Eine Suche kann die Hauptperson, die [Hauptfamilie](#the-home-family) und
deine Lesezeichen nennen, statt Handles aufzuzählen:
`handle == Env.HOME_PERSON` findet die Hauptperson, bei Familien findet
`handle == Env.HOME_FAMILY` die Hauptfamilie,
und `handle in Env.BOOKMARKED_PEOPLE` findet die Personen mit
Lesezeichen. Es gibt einen Namen für jede Art von Lesezeichen:
`Env.BOOKMARKED_FAMILIES`, `Env.BOOKMARKED_EVENTS`,
`Env.BOOKMARKED_PLACES`, `Env.BOOKMARKED_SOURCES`,
`Env.BOOKMARKED_CITATIONS`, `Env.BOOKMARKED_REPOSITORIES`,
`Env.BOOKMARKED_MEDIA` und `Env.BOOKMARKED_NOTES`.

Diese Namen werden bei jedem Lauf der Suche ausgefüllt, sodass ein gespeicherter
Filter oder eine Listenspalte, die sie verwendet, deinen Lesezeichen
folgt, wenn sie sich ändern. Die Namen funktionieren auch in den
Familienfunktionen: `handle in ancestors(handle=Env.BOOKMARKED_PEOPLE)`
findet die Vorfahren aller mit Lesezeichen. Ist keine Hauptperson
festgelegt, stoppt eine Suche mit `Env.HOME_PERSON` und sagt das; dasselbe
gilt für `Env.HOME_FAMILY` ohne Hauptfamilie.

Die Tab-Vervollständigung bietet diese Namen nach `Env.` an und bietet
`Env` nach `handle in` und überall, wo ein Wert ein Datensatz sein soll.

### Tab-Vervollständigung in der GOQL-Suche <a id="tab-completion-in-goql-search"></a>

Im GOQL-Modus endet der Hinweis im leeren Feld mit „<Tab> vervollständigt“
als Erinnerung. Drück Tab, um das Wort zu beenden, das du tippst. Passt
nur ein Wort, wird es ausgefüllt. Passen mehrere, füllt das Feld den
gemeinsamen Teil aus und listet sie. Tipp weiter, um die Liste
einzugrenzen, geh mit den Pfeiltasten durch sie und drück Tab oder Enter,
um eines zu wählen. Escape schließt die Liste.

Die Vorschläge passen zur Stelle im Ausdruck. Am Anfang oder nach `and`,
`or`, `not` oder `(` bekommst du Felder und Funktionen. Nach einem Feld
bekommst du, was darauf folgen kann: `==`, `<`, `in`, `and` und so
weiter. Nach `==` oder einem anderen Vergleich bekommst du Werte: Felder,
`None`, `True`, `Date(...)` und benannte Werte wie `Person.MALE`. Ein
halb getipptes `<` bietet `<` und `<=` an.

Innerhalb einer Funktion bekommst du nur, was dieses Argument sein kann.
`Date(` bietet nur `"` an, da ein Datum immer in Anführungszeichen steht.
`like(` und `regex(` bieten Felder an, dann `"` für das Muster nach dem
Komma. `len(` bietet `[` an, um eine Listenabstraktion zu beginnen, sowie
die Listen, die ein Datensatz hat. Nach `for e in` bekommst du Dinge, die
sich eins nach dem anderen durchgehen lassen, wie `events`, `children`
oder `alternate_names`. Nach `gender in` bekommst du `[`, um eine Liste
von Werten zu beginnen. Nach einem Listenfeld mit `[`, etwa
`address_list[`, bekommst du `0` für den ersten Eintrag; alles, was keine
Liste ist, bietet dort nichts an.

Ist das getippte Wort schon vollständig, folgt aber immer etwas darauf,
fügt Tab das für dich hinzu und listet, was als Nächstes kommen kann:

- ein `.` nach einem Datensatz, einem Objekt oder einer Gruppe benannter
  Werte: `primary_name.date` + Tab wird zu `primary_name.date.`, mit den
  Feldern des Datums aufgelistet.
- ein `[` nach einer Liste: `address_list` + Tab wird zu `address_list[`.
- ein `(` nach einer Funktion: `any` + Tab wird zu `any(`.
- ein Leerzeichen nach `and`, `or`, `not`, `in`, `is` oder einem
  Vergleich wie `==`.

`Date` nach `==` kann sowohl `Date(` (ein ausgeschriebenes Datum) als
auch `Date.` (ein benannter Wert wie `Date.MOD_ABOUT`) sein, also werden
beide aufgelistet.

### Werte, die zum Feld passen <a id="values-that-fit-the-field"></a>

Manche Felder speichern einen Code statt Text: das Geschlecht einer
Person, das Vertrauen einer Fundstelle, den Modifikator oder die
Qualität eines Datums. Nach `==` (oder innerhalb von `in [...]`) bei einem
davon bietet Tab nur die passende Gruppe benannter Werte an.
`gender == ` + Tab wird zu `gender == Person.` und listet die
Geschlechter (`MALE`, `FEMALE`, …). `birth.date.modifier == ` + Tab wird
zu `Date.` mit nur den Modifikatoren (`MOD_ABOUT`, `MOD_BEFORE`, …),
nicht den anderen benannten Werten des Datums.

Text- und Ja/Nein-Felder funktionieren genauso. Nach `surname == ` (oder
einem anderen Textfeld) fügt Tab das öffnende `"` hinzu, da Text fast
immer mit etwas in Anführungszeichen verglichen wird. Tipp zuerst einen
Buchstaben, wenn du stattdessen mit einem anderen Feld vergleichen willst
(`father.surname == mother.su`). Nach `private == ` bietet Tab `True` und
`False` an.

Ein Typ lässt sich auch mit seinem Namen vergleichen (siehe
[Einen Typ mit seinem Namen vergleichen](GOQL.de#comparing-a-type-with-its-name)).
Nach `type == ` oder `type in [` bietet Tab das öffnende `"` an, und
innerhalb der Anführungszeichen listet es die Namen dieses Typs, passend
zum Getippten, egal in welcher Schreibweise: `type == "cen` + Tab wird zu
`type == "Census"`. Das schließende Anführungszeichen wird hinzugefügt,
außer es ist schon da. Das funktioniert für jedes Feld, das einen Typ
enthält: `birth.type`, `primary_name.type` oder `c.frel` innerhalb von
`any(... for c in child_ref_list)`.

Innerhalb von `any(...)` ist der Typ der Variablen erst bekannt, wenn der
Teil `for e in events` getippt ist.

Die Vervollständigung weiß, was nach einem Punkt kommt. Nach `birth.`
bietet sie die Felder des Ereignisses an, nach
`primary_name.surname_list[0].` die Felder eines Nachnamens und nach
`Person.` oder `EventType.` die benannten Werte (`MALE`, `BIRTH`, …).
Innerhalb von `any(e.date.sortval > 0 for e in events)` bietet `e.` die
Felder eines Ereignisses an, sobald der Teil `for e in events` getippt
ist. Jeder Vorschlag sagt, was er ist: den Typ eines Feldes, wohin eine
Beziehung führt (`→ Event`) oder was eine Liste enthält (`[Event]`).

Außer den Namen eines Typs wird innerhalb von Text in Anführungszeichen
nichts vorgeschlagen. Im GOQL-Modus bleibt Tab immer im Feld, auch wenn
nichts zu vervollständigen ist; verwende Umschalt+Tab, um es zu
verlassen. Die Suche nach einfachem Text verwendet keine
Vervollständigung, dort funktioniert Tab also normal.

### ancestors() und descendants() vervollständigen <a id="completing-ancestors-and-descendants"></a>

`ancestors(...)` und `descendants(...)` finden die ganze Linie einer
Person in einer Suche: `handle in ancestors(gramps_id='I0001')` in der
Personenliste zeigt alle über dieser Person, und in der Familienliste
zeigt `father in descendants(gramps_id='I0001')` die Familien, in denen
ein Nachkomme Vater war. Die Tab-Vervollständigung kennt sie. Nach `in`
bietet Tab sie neben `[` überall an, wo das Wort vor `in` für eine Person
steht: `handle` in der Personenliste oder `father`, `mother` oder
`parent_families[0].father`.

Innerhalb der Klammern bietet Tab zuerst die zwei Arten an, die
Ausgangsperson zu nennen, `gramps_id=` und `handle=`, dann die noch nicht
angegebenen Einstellungen: `generations=` (wie weit es geht; ohne Angabe
jede Generation), `min_generations=` (die nächste Generation, die
behalten wird, sodass `min_generations=2` bei den Großeltern beginnt) und
`blood_only=` (nur leiblichen Verknüpfungen folgen, nicht Adoptionen,
Stief- oder Pflegeverknüpfungen). `descendants(...)` nimmt außerdem
`with_spouses=`, das die Ehepartner und Partner aller Gefundenen
hinzufügt. Nach `blood_only=` oder `with_spouses=` bietet Tab `True` und
`False` an.

Zwei weitere Funktionen gehen einen Schritt: `spouses_of(...)`, alle, die
mit der Person in einer Familie sind, und `siblings_of(...)`, die anderen
Kinder der Familien der Person. `siblings_of(..., half=True)` fügt die
Kinder hinzu, die nur einen Elternteil teilen; nach `half=` bietet Tab
ebenfalls `True` und `False` an. Ihre Namen enden auf `_of`, weil
`siblings` allein schon die Liste der Geschwister jeder Person ist, wie in
`len(siblings) > 3`.

Alle vier können von mehreren Personen auf einmal ausgehen. Setz ihre IDs
in eckige Klammern: `handle in descendants(gramps_id=['I0001', 'I0002'])`
zeigt alle Nachkommen einer der beiden. Nach `gramps_id=` bietet Tab `[`
und `'` an. Eine Suche kann von bis zu 1.000 Personen ausgehen. Das ist
schneller, als eine Suche pro Person mit `or` zu verbinden, weil die
gemeinsame Familie nur einmal nachgeschlagen wird.

Eine Verknüpfung wie `father` oder `birth` lässt sich auch allein
verwenden, als Handle dieses Datensatzes, sodass `father` + Tab sowohl
`father` als auch `father.` auflistet.

### enclosed_by() und encloses() vervollständigen <a id="completing-enclosed_by-and-encloses"></a>

`enclosed_by(...)` und `encloses(...)` tun dasselbe für Orte.
`enclosed_by(gramps_id='P0042')` ist jeder Ort innerhalb von P0042, egal
wie tief (die Städte eines Kreises und die Dörfer in diesen Städten), und
`encloses(...)` ist jeder Ort um einen herum (sein Kreis, sein Land, sein
Staat). In der Ereignisliste findet
`place in enclosed_by(gramps_id='P0042')` jedes Ereignis, das irgendwo in
diesem Kreis stattfand, und in der Personenliste findet
`birth.place in enclosed_by(gramps_id='P0042')` alle, die dort geboren
wurden.

Nach `in` bietet Tab sie neben `[` überall an, wo das Wort vor `in` für
einen Ort steht: `handle` in der Ortsliste, `place` in der Ereignisliste
oder `birth.place` in der Personenliste. Innerhalb der Klammern bietet Tab
`gramps_id=` und `handle=` an; andere Einstellungen gibt es nicht.

Ein Ort hat außerdem ein Feld `enclosed_by`: den einen Ort direkt über
ihm, wie in `enclosed_by.title == 'Cook County'`. Allein getippt
vervollständigt Tab weiterhin dieses Feld. Mit den Klammern ist es die
Suche nach jedem Ort darin. Lässt du die Klammern nach `in` weg
(`handle in enclosed_by`), sagt die Suche, dass sie hinzugefügt werden
müssen.

### Vervollständigung für Schleifen in Schleifen <a id="completion-for-loops-inside-loops"></a>

Nach `for x in` folgt Tab auch einem Pfad hinunter zu einer Liste, nicht
nur zu den Listen, die ein Datensatz selbst hat. In der Familienliste
bietet `for s in father.` an, was vom Vater zu einer Liste führt, und
`father.primary_name.` bietet dann `surname_list` an. Auch `[` wird
angeboten, da eine Schleife über eine Listenabstraktion gehen kann:
`any(s.given_name == "Ann" for s in [c for c in children if ...])`.

Folgt eine Schleife auf eine andere, geht die zweite über etwas, das zur
ersten gehört. In `any(... for f in parent_families for c in f.` bietet
Tab nur die Listen von `f` an, etwa `children`, und danach bietet `c.` die
Felder einer Person an.

Tab schlägt nur die Schleifenvariable vor, die du an dieser Stelle
verwenden kannst. Im Teil vor `for` ist das die Variable der letzten
Schleife. Innerhalb eines `if` ist es die Variable des `for` direkt davor.
Außerhalb jeder Schleife wird keine Schleifenvariable vorgeschlagen.

`backlinks[` bietet `"` an, und innerhalb der Anführungszeichen listet es
die Arten von Datensätzen: `backlinks["Pe` + Tab wird zu
`backlinks["Person"]`.

### Vervollständigung für die Personen eines Ereignisses und die Familie eines Kindes <a id="completion-for-an-events-people-and-a-childs-family"></a>

In der Ereignisliste sind `event_refs` die Personen und Familien, zu
denen ein Ereignis gehört, jede mit einer Rolle. Nach `for r in
event_refs` bietet `r.` die Rolle und die anderen Felder der Verknüpfung
an, dazu `referrer`, die Person oder Familie selbst. Nach `r.referrer.`
listet Tab, was eine Person oder Familie hat (`primary_name`, `birth`,
`father`, `children[`, …), und der nächste Punkt folgt dem, zu dem der
Name gehört: `r.referrer.primary_name.` bietet die Felder eines Namens an.

Auch hier passen die Werte. `r.role == "` listet die Rollen (`Primary`,
`Witness`, `Family`, …), und `r.referrer.gender == ` bietet `Person.` an.
In der Personenliste funktioniert `child_refs` genauso, und sein
`c.referrer.` ist die Familie, in der die Person Kind ist.

Auch eine Schleife über einen Typ von Einträgen wird vervollständigt:
Nach `for a in attribute_list['Occupation']` bietet `a.` die Felder eines
Attributs an, und `for r in event_refs['Primary']` bietet an, was
`event_refs` anbietet.

`backlinks['Person']` sind die Personen, die auf einen Datensatz zeigen
(eine Notiz, eine Quelle, ein Ereignis, …), und jede andere Art von
Datensatz funktioniert in den Klammern genauso. Nach `for p in
backlinks['Person']` bietet `p.` die Felder einer Person an, ebenso
`backlinks['Person'].`, das eine davon liest.

## Die Spalten einer Liste <a id="a-lists-columns"></a>

Das Zahnrad ganz rechts in der Titelzeile einer Liste öffnet ihren Dialog
Spalten. Welche Spalten eine Liste zeigt, ihre Reihenfolge und welche
ausgeblendet sind, wird in diesem Browser gespeichert, getrennt für jeden
Stammbaum und jede Liste, sodass die Listen anderer bleiben, wie sie
waren. Die Spalten, die du hinzufügst, werden mit dem Stammbaum geteilt
(siehe [Mit dem Stammbaum geteilte Spalten](#columns-shared-with-the-tree)).

### Spalten umordnen und ausblenden <a id="reordering-and-hiding-columns"></a>

Der Dialog listet jede Spalte der Liste, eingebaute und eigene, in der
Reihenfolge, in der die Liste sie zeigt. Jede Zeile zeigt den Namen der
Spalte und wie ein Klick auf ihre Kopfzeile die Liste sortiert
(„Sortiert nach Geburt, dann Name“).

Zieh den Griff einer Spalte, um sie zu verschieben, und entferne den
Haken, um sie auszublenden. Mindestens eine Spalte muss sichtbar bleiben.
Blendest du die Spalte aus, nach der die Liste sortiert ist, bleibt diese
Reihenfolge erhalten; du kannst nur nicht auf ihre Kopfzeile klicken, bis
du sie wieder einblendest.

Umordnen und Ausblenden wirken, sobald du speicherst, ohne dass etwas neu
geladen wird.

### Die Details einer Spalte <a id="a-columns-details"></a>

Klicke auf die Zeile einer Spalte, um ihre Details darunter zu öffnen;
ein erneuter Klick schließt sie. Mehrere können gleichzeitig offen sein.

Die Details zeigen den **Titel** der Spalte, ihren **Wert** (das
[GOQL](GOQL.de), das sie liest) und ihr **Danach sortieren nach** (siehe
[Nach zwei Dingen auf einmal sortieren](#sorting-by-two-things-at-once)).
Darunter stehen **Als neue Spalte duplizieren** und, bei eigenen Spalten,
eine Schaltfläche, um die Spalte aus der Liste zu nehmen.

Titel und Wert einer eingebauten Spalte lassen sich nicht ändern. Für
eine, die etwas anders liest, verwende **Als neue Spalte duplizieren**:
Die Kopie erscheint direkt darunter mit demselben Wert, bereit zum
Bearbeiten, und das Original wird ausgeblendet. Ihr „Danach sortieren
nach“ lässt sich direkt ändern.

Findet das Speichern ein Problem mit einer Spalte, etwa einen Tippfehler
in ihrem Wert, sagt ihre Zeile „Muss korrigiert werden“, und ihre Details
öffnen sich beim Fehler.

### Anfangs ausgeblendete Spalten <a id="columns-that-start-hidden"></a>

**Gramps-ID** und **Letzte Änderung** sind anfangs ausgeblendet in den
Listen der Personen, Familien, Ereignisse, Orte, Quellen, Fundstellen,
Aufbewahrungsorte, Medien, Notizen und Etiketten. Das lässt mehr Platz für
Namen, Daten und Orte. Die Gramps-ID eines Datensatzes wird weiterhin im
Bereich rechts gezeigt, wenn du ihn auswählst.

Um eine der beiden Spalten zu zeigen, hake sie im Dialog Spalten an.
**Auf Standardwerte zurücksetzen** blendet sie wieder aus. Listen, bei
denen es um das Datum geht, etwa Blog, Diskussionen, Geschichten,
Fallakten und Ausgabe, zeigen weiterhin **Letzte Änderung**.

### Eine eigene Spalte hinzufügen <a id="adding-a-column-of-your-own"></a>

**Spalte hinzufügen** fügt am Ende eine Zeile mit geöffneten Details
hinzu: einen **Titel**, einen **Wert** (einen [GOQL](GOQL.de)-Ausdruck) und
ein **Danach sortieren nach** (siehe
[Nach zwei Dingen auf einmal sortieren](#sorting-by-two-things-at-once)).
Der Wert kann alles sein, was diese Liste für einen Datensatz zeigen kann,
etwa `birth.place.title`, `primary_name.nick` oder `len(citations)` (wie
viele Fundstellen an der Person selbst hängen). Tab vervollständigt
Feldnamen wie im Suchfeld. Ohne Titel ist die Kopfzeile der Spalte der
Ausdruck selbst. Eine Zeile ohne Wert fällt beim Speichern weg.

Weil der Name einer Spalte in GOQL verwendet werden kann (siehe
[Den Namen einer Spalte in GOQL verwenden](#using-a-columns-name-in-goql)),
dürfen zwei Spalten einer Liste nicht denselben Namen haben, und ein
Titel oder Ausdruck darf keinen Backtick (`` ` ``) enthalten. Das
Speichern sagt, welcher Name vergeben ist.

Das Speichern prüft zuerst jeden neuen oder geänderten Ausdruck beim
Server, sodass ein Tippfehler seinen Fehler in den Details dieser Spalte
zeigt, statt die Liste kaputtzumachen. Dann lädt die Liste neu vom
Server, um die neue Spalte zu holen; in einem großen Stammbaum dauert das
so lange wie das erste Laden der Liste.

Eine Spalte zeigt einen Wert pro Zeile: Text, eine Zahl oder Ja/Nein.
Daten (`birth.date`) und Namen (`primary_name`) erscheinen im
Anzeigeformat des Stammbaums, und Typen wie der Typ eines Ereignisses
erscheinen mit ihrem Namen. Ein Pfad, der auf `.change` endet
(`birth.place.change`), erscheint wie die Spalte Letzte Änderung: wie
lange her, mit der genauen Zeit, wenn du mit der Maus darüberfährst.

Ein Ausdruck, der einen ganzen Datensatz (`birth`), eine Liste
(`tag_list`) oder eine andere Gruppe von Werten (`address_list[0]`)
erreicht, wird nicht angenommen, da er nur als Rohdaten erscheinen
könnte. Der Dialog sagt, warum, und schlägt stattdessen einen einzelnen
Wert vor: eines seiner Felder, einen Eintrag einer Liste (`tag_list[0]`)
oder eine Anzahl (`len(tag_list)`).

### Mit dem Stammbaum geteilte Spalten <a id="columns-shared-with-the-tree"></a>

Eine Spalte, die du hinzufügst, wird im Stammbaum gespeichert, für alle
darin, wenn du den Stammbaum bearbeiten darfst. Andere sehen sie nicht
sofort in ihren Listen: Sie erscheint unter „Spalte hinzufügen“ in ihrem
Dialog Spalten, unter „Neue Spalte …“, und sie wählen sie, wenn sie sie
wollen. Deine eigene Liste behält genau die Spalten, die du gewählt hast.

Wert, Titel oder „Danach sortieren nach“ einer geteilten Spalte zu ändern
ändert sie für alle, die sie zeigen; ihre Details sagen das, sobald du sie
änderst. Ihre Listen übernehmen die Änderung von selbst, ein paar
Sekunden später. Um sie nur für dich zu ändern, dupliziere sie stattdessen
und ändere die Kopie. **Aus dieser Liste entfernen (bleibt im Stammbaum)**
nimmt sie nur aus deiner Liste; für andere bleibt sie im Stammbaum.

Jede geteilte Spalte ist ein Medienobjekt mit dem Etikett „List Column“,
erscheint also in der Medienliste, mit „List Column“ als Typ. Sie dort zu
löschen entfernt sie aus dem Stammbaum und aus den Listen aller, und wie
jede andere Änderung lässt sich das über den Verlauf rückgängig machen.

Darfst du den Stammbaum nicht bearbeiten, werden die Spalten, die du
hinzufügst, nur in diesem Browser gespeichert, wie oben im Dialog steht,
und die Spalten des Stammbaums werden gezeigt, lassen sich aber nicht
ändern (dupliziere eine, um eine eigene Kopie zu bekommen). Spalten, die
in einem Browser angelegt wurden, bevor Spalten geteilt wurden, kommen in
den Stammbaum, wenn jemand, der ihn bearbeiten darf, das nächste Mal den
Dialog Spalten dieser Liste in diesem Browser speichert.

### Spalten aus verknüpften Datensätzen <a id="columns-from-linked-records"></a>

Eine Spalte kann einen Wert aus einem anderen Datensatz zeigen, indem sie
einer Verknüpfung folgt: `birth.place.title` aus dem Geburtsereignis einer
Person, `father.primary_name` aus dem Vater einer Familie. Ein Eintrag
einer Liste von Verknüpfungen funktioniert genauso, wenn du seine
Position angibst: `parent_families[0]` sind die Haupteltern einer Person
(die erste Elternfamilie in Gramps), sodass
`parent_families[0].father.primary_name` und
`parent_families[0].mother.primary_name` Vater und Mutter zur
Personenliste hinzufügen. `families[0].children[0].primary_name` ist das
erste Kind in der ersten Familie, und `citations[0].source.title` ist die
Quelle der ersten Fundstelle eines Datensatzes. Tab bietet diese Listen
nach einem `.` an und `0` nach ihrem `[`.

Um einen Eintrag nach seinem Inhalt statt nach seiner Position zu wählen,
schreib eine Listenabstraktion und nimm einen Eintrag davon:
`[a.value for a in attribute_list if a.type == "Occupation"][0]`
zeigt das erste Attribut Beruf einer Person, und
`[f for f in parent_families if f.father.surname == "Smith"][0].mother.primary_name`
die Mutter in der ersten Elternfamilie, deren Vater ein Smith ist. Passt
nichts, bleibt die Zelle leer. Tab bietet die Felder des Eintrags nach
`][0].` an.

Eine Spalte kann auch rechnen:
`death.date.dateval[2] - birth.date.dateval[2]` zeigt das Sterbealter
jeder Person nach Jahren, und `(death.date.sortval -
birth.date.sortval) // 365` die ganzen Jahre zwischen den genauen Daten.
Sie ist leer für alle ohne datierte Geburt und datierten Tod und lässt
sich wie jede Zahlenspalte sortieren. Siehe [Rechnen](GOQL.de#arithmetic).

Eine Anzahl kann eine Bedingung haben, als Abstraktion geschrieben. In der
Familienliste zählt `len([c for c in child_ref_list if c.frel ==
"Birth" and c.mrel == "Birth"])` die Kinder, die leibliche Kinder beider
Eltern sind, ohne adoptierte und Stiefkinder.

### Verschiedene Werte zählen <a id="counting-different-values"></a>

`distinct(...)` zählt jeden verschiedenen Wert einmal. In der
Personenliste ist `len(distinct([f.father for f in parent_families]))`
die Zahl der verschiedenen Väter einer Person über ihre Elternfamilien
hinweg. Ein Mann, der in zwei davon als Vater verzeichnet ist, zählt
einmal, und eine Familie ohne verzeichneten Vater zählt gar nicht. Zieh
eins ab, `len(distinct([f.father for f in parent_families])) - 1`, für
„weitere Väter“ neben einem; bei jemandem ohne verzeichneten Vater zeigt
es -1.

Dasselbe funktioniert für jedes Feld: `len(distinct([e.place for e in
events]))` ist die Zahl der verschiedenen Orte, an denen die Ereignisse
einer Person stattfanden. Ohne `distinct` zählt
`len([f.father for f in parent_families])` die Familien, die einen Vater
haben, sodass die Differenz der beiden,
`len([f.father for f in parent_families]) - len(distinct([f.father for f in parent_families]))`,
einen Vater findet, der in mehr als einer Elternfamilie einer Person
verzeichnet ist, was oft eine doppelte Familie ist. Beides funktioniert
auch in einer Suche, z. B.
`len(distinct([f.father for f in parent_families])) > 1`.

`distinct` braucht ein Feld zum Vergleichen (`f.father`, nicht nur `f`)
und lässt sich bisher nur zählen, innerhalb von `len(...)`. Tab bietet
`distinct` nach `len(` an. Es braucht einen Server mit GOQL 0.5.19 oder
neuer; ein älterer zeigt einen Fehler für die Spalte.

### Die Personen eines Ereignisses <a id="an-events-people"></a>

Ein Ereignis speichert nicht, zu wem es gehört: Jede Person oder Familie
listet das Ereignis, mit einer Rolle (Hauptperson, Zeuge, Familie, …). In
der Ereignisliste dreht `event_refs` das um, und `referrer` ist die
Person oder Familie an jeder Verknüpfung.
`event_refs['Primary'].referrer.primary_name` ist die Hauptperson des
Ereignisses, dieselbe Person, die Gramps als Hauptbeteiligte zeigt.

Das ergibt eine Spalte für das Alter der Person beim Ereignis:
`(date.sortval - event_refs['Primary'].referrer.birth.date.sortval) // 365`.
Suche nach `type == 'Death'`, um es als Sterbealter zu sehen, oder füge
`and (date.sortval - event_refs['Primary'].referrer.birth.date.sortval) // 365 > 90`
hinzu, um alle zu finden, die mit über 90 starben. Das Alter zählt Jahre
zu 365 Tagen, kann also nahe einem Geburtstag ein Jahr zu hoch sein;
durch `365.25` zu teilen ist genauer. Die Zelle ist leer, wenn die Person
keine datierte Geburt hat oder das Ereignis zu einer Familie gehört.

Bei mehreren Hauptpersonen wählt die Spalte eine davon, immer dieselbe.
Verwende dafür `event_refs`, nicht `backlinks['Person']`: `backlinks`
enthält Zeugen und alle anderen mit dem Ereignis Verknüpften, ohne sie zu
unterscheiden. Es braucht einen Server mit GOQL 0.5.21 oder neuer; ein
älterer zeigt einen Fehler für die Spalte.

### Ein Attribut nach seinem Typ <a id="an-attribute-by-its-type"></a>

Für Attribute gibt es eine Kurzform: Schreib den Namen des Typs in die
Klammern. `attribute_list['Occupation'].value` zeigt den ersten Beruf
einer Person, und in der Fundstellenliste zeigt
`source.attribute_list['Film'].value` das Attribut „Film“ der zitierten
Quelle. Die eigenen Typen von Gramps (Occupation, Age, Nickname, …) und
selbst erfundene funktionieren beide, so geschrieben, wie Gramps sie
zeigt. Dasselbe funktioniert in einer Suche, z. B.
`attribute_list['Occupation'].value == 'Farmer'`. Tab bietet die Felder
des Attributs nach `['Occupation'].` an.

### Eine Liste sortieren <a id="sorting-a-list"></a>

Klicke auf die Kopfzeile einer Spalte, um die Liste danach zu sortieren,
und erneut, um die Reihenfolge umzukehren. Das funktioniert auch für
eigene Spalten.

Daten sortieren nach Datum. Ereignisse ohne Datum und Personen ohne
Geburts- oder Todesereignis kommen bei aufsteigender Reihenfolge zuerst.
Namen sortieren wie die Spalte Name der Personenliste: nach Nachname,
dann Vorname, oder umgekehrt, je nach Namensformat des Stammbaums. Das
gilt für die Spalten Vater und Mutter der Familienliste und jede eigene
Namensspalte. Der Ort eines Ereignisses sortiert wie die Ortsliste, nach
dem eigenen Namen des Ortes und dann nach seinem Titel.

Ein paar Spalten lassen sich nicht sortieren, und ein Klick auf ihre
Kopfzeile tut nichts. Typen, etwa der Typ eines Ereignisses, gehören
dazu. Gramps speichert einen Typ als Zahl, und diese Zahlen sind nicht
alphabetisch geordnet (Hochzeit kommt vor Geburt), sodass eine Sortierung
danach falsch aussähe. Dasselbe gilt für die Spalte Typ der Medienliste
und die Titel von Diskussionen und Geschichten. Im Dialog Spalten sagt
eine Spalte, die einen Typ zeigt, „Nicht sortierbar“.

### Nach zwei Dingen auf einmal sortieren <a id="sorting-by-two-things-at-once"></a>

Jede sortierbare Spalte hat in ihren Details im Dialog Spalten ein
**Danach sortieren nach**. Ein Klick auf die Kopfzeile der Spalte
sortiert zuerst nach der Spalte und Zeilen mit gleichem Wert nach dem,
was du dort wählst. So gruppierst du Datensätze nach einer Sache und
ordnest jede Gruppe nach einer anderen. In der Personenliste listet eine
Spalte `birth.place.title` mit **Geburt** als „Danach sortieren nach“
alle an jedem Ort Geborenen zusammen, die Ältesten zuerst. Eine Spalte
„Sterbealter“ mit **Name** listet Personen nach Alter, alphabetisch
innerhalb jedes Alters.

Wähle eine andere Spalte der Liste oder **Eigener Ausdruck …**, um einen
eigenen GOQL-Ausdruck zu tippen, etwa `len(citations)`; Tab
vervollständigt Feldnamen wie im Feld Wert. **Nichts weiter** lässt nur
die übliche Reihenfolge der Liste. Darunter schreibt **Vollständige
Reihenfolge** die ganze Sortierung aus, endend mit der üblichen
Reihenfolge der Liste („Geburtsort, dann Geburt, dann Name“), die
entscheidet, was dann noch gleich ist.

Daten sortieren nach Datum, und Namen folgen dem Namensformat des
Stammbaums, wie in einer Spalte. Die zweite Sortierung läuft in dieselbe
Richtung wie die Spalte: Die Spalte umzukehren kehrt auch sie um.

Bei eigenen Spalten ist „Danach sortieren nach“ Teil der Spalte, also ist
es bei einer geteilten Spalte ebenfalls geteilt. Bei einer eingebauten
Spalte wird es in diesem Browser gespeichert, wie die Reihenfolge der
Liste, und **Auf Standardwerte zurücksetzen** stellt es zurück. Manche
eingebauten Spalten bringen eines mit: Die Spalte Datum der Ereignisliste
sortiert Ereignisse am selben Datum nach ihrer Beschreibung, und die
Spalte Quelle der Fundstellenliste nach Seite.

Typen lassen sich nicht verwenden, aus demselben Grund, aus dem sie sich
nicht sortieren lassen, und auch kein ganzer Datensatz oder keine Liste;
das Feld sagt beim Speichern, warum. Liest der Ausdruck etwas, das noch
keine Spalte zeigt, etwa `birth.place.title`, lädt das Speichern die
Liste neu, um es zu holen.

### Große Listen sortieren <a id="sorting-big-lists"></a>

Nach einem Wert in jedem Datensatz zu sortieren bedeutet, dass der Server
für jede gesendete Seite jeden Datensatz der Liste liest, was in einem
großen Stammbaum Minuten dauert und den Server für alle anderen bremst.
Spalten wie Daten, Eltern, der Ort eines Ereignisses, die Quelle einer
Fundstelle, der Text einer Notiz und die meisten eigenen Spalten
sortieren daher nur, solange die Liste höchstens 5.000 Zeilen hat. Bei
einer größeren Liste reagiert die Kopfzeile nicht, und wenn du mit der
Maus darüberfährst, steht da, warum; durchsuche oder filtere die Liste
erst. Wächst eine sortierte Liste darüber hinaus, etwa wenn du die Suche
leerst, kehrt sie zu ihrer üblichen Reihenfolge zurück und sagt das.

Spalten, die als eigenes Feld in jedem Datensatz gespeichert sind, etwa
Gramps-ID, Beschreibung, Seite oder Letzte Änderung, sortieren bei jeder
Größe, ebenso die Spalte, nach der eine Liste normalerweise geordnet ist
(Name bei Personen, Titel bei Orten).

### Deine Spalten aktuell halten <a id="keeping-your-columns-up-to-date"></a>

Eine Spalte, die einen anderen Datensatz liest, etwa
`birth.place.title`, aktualisiert sich, wenn dieser Datensatz bearbeitet
wird, so wie die eingebaute Spalte Geburt einem bearbeiteten
Geburtsereignis folgt, und `parent_families[0].father.primary_name` folgt
einer Änderung am Vater. Ebenso eine Anzahl über die eigenen Ereignisse,
Fundstellen, Kinder und so weiter eines Datensatzes:
`len([e for e in events if e.type == "Burial"])` ändert sich, wenn eines
der Ereignisse der Person bearbeitet wird.

Ist die Liste nach einem solchen Wert sortiert (Geburt, Vater oder eine
eigene Spalte), verschiebt eine Änderung am verknüpften Datensatz die
Zeile auch an ihren neuen Platz in der Liste.

Ein paar Ausdrücke lesen Datensätze, die die Liste nicht beobachten kann:
Verweise aus anderen Datensätzen (`backlinks`) und eine Verknüpfung in der
Bedingung einer Anzahl, etwa
`len([e for e in events if e.place.title == "Chicago"])` (die Ereignisse
werden beobachtet, ihre Orte nicht). `f.father` über Elternfamilien zu
zählen wird beobachtet (es ist an den Familien gespeichert), aber
`len(distinct([f.father.primary_name.first_name for f in parent_families]))`
liest die eigenen Datensätze der Väter, die nicht beobachtet werden. Der
Dialog markiert diese. Nachdem solche Datensätze bearbeitet wurden, kann
die Spalte veraltet bleiben, auch nach dem Neuladen der Seite, bis die
Liste das nächste Mal vom Server geholt wird: wenn du suchst, sortierst
oder den Dialog Spalten speicherst oder wenn sich der eigene Datensatz
dieser Zeile ändert.

## Filter <a id="filters"></a>

Eine Schaltfläche **Filter** neben dem Titel jeder Hauptliste (Personen,
Familien, Ereignisse, Orte, Aufbewahrungsorte, Quellen, Fundstellen,
Medien, Notizen; jede Liste außer Etiketten) öffnet einen Dialog, um die
Liste einzugrenzen.

Ein Filter besteht aus **Regeln**, etwa „Weibliche Personen“, „Personen
mit Medien“ oder „Geburtsdatum zwischen“. Jede Regel wirkt für sich als
Filter: Wähle sie und drück Anwenden. Reicht eine Regel nicht, kann ein
Filter mehrere mit UND, ODER und NICHT verbinden, und du kannst diese
Kombination unter einem Namen speichern, um sie wieder zu verwenden.

![Ein Filter in der Personenliste aus zwei Regeln, Weibliche Personen und Personen mit Medien: Anwenden grenzt die Liste auf 34 Personen ein, die Kopfzeile nennt den Filter, und Leeren bringt die ganze Liste zurück](images/filters.gif)

### Einen Filter wählen <a id="picking-a-filter"></a>

**Filter wählen …** oben im Dialog listet alles, was du auf die aktuelle
Liste anwenden kannst:

- **Gespeicherte Filter**: die in diesem Stammbaum gespeicherten
  Kombinationen
- **Eingebaute Filter**: fertige Kombinationen, die mit Gramps Connect
  kommen
- jede **Regel** für diese Liste, nach Kategorie gruppiert (Beziehungen
  bei Personen, dann Daten, Eigenschaften, Verbindungen, Etiketten,
  Vertraulichkeit)
- **Eigene Regeln**: für diesen Stammbaum geschriebene Regeln

Tipp ein paar Buchstaben ins Feld, um eine zu finden, wähle sie und drück
Anwenden. In der Liste ändert sich nichts, bis du Anwenden drückst. Der
erste Eintrag, „Neuer Filter“, beginnt von vorn ohne Auswahl.

Eine Regel, die etwas von dir braucht, etwa „Geburtsdatum zwischen“ oder
„Mit Etikett“, zeigt ihre Felder direkt unter der Liste, bereit zum
Tippen. Füll sie aus und drück dann Anwenden.

Der Rest des Dialogs bleibt hinter einem eingeklappten Schalter **▸
Optionen bearbeiten**, sodass für die meisten Wählen und Anwenden genügt.
Der vollständige Editor zum Verbinden von Regeln ist einen Klick entfernt.

### Nach Verwandten filtern <a id="filtering-by-relatives"></a>

Um die Familie von jemandem in der Personenliste zu sehen, wähle die
Person aus und verwende **Nach Verwandten filtern ▾** im unteren Bereich.
Es gibt das für eine Person und für eine Auswahl mehrerer, bis zu 1.000
Personen. Das Menü bietet **Vorfahren**, **Nachkommen**, **Eltern**,
**Kinder**, **Ehe- und Lebenspartner** und **Geschwister**.

Wählst du eines, öffnet sich der Dialog Filter mit dieser Regel für die
ausgewählten Personen ausgefüllt, kurz hervorgehoben, damit du siehst,
was hinzugekommen ist. Drück Anwenden, um sie zu sehen. In der Liste
ändert sich nichts, bis du das tust.

Die neue Regel wird dem vorhandenen Filter hinzugefügt, mit UND
verbunden. Zeigt die Liste nur Frauen und du wählst Nachkommen, bekommst
du die Frauen unter diesen Nachkommen. Um stattdessen alle zu bekommen,
die die beiden Regeln zusammen finden, stell die Gruppe im
Filter-Baukasten auf ODER. Um nur mit den Verwandten neu zu beginnen,
entferne die anderen Regeln.

Die Regel nennt die ausgewählten Personen, nicht die gefundenen
Verwandten, sodass der Filter aktuell bleibt: Wende ihn erneut an,
nachdem ein Kind zum Stammbaum hinzugekommen ist, und das Kind ist dabei.
Er lässt sich wie jeder andere Filter speichern. Die Regeln und ihre
Optionen sind unter [Beziehungsregeln](#relationship-rules) beschrieben.

Die Überschrift des Menüs nennt die Personen, von denen es ausgeht:
„Verwandte von Thomas Hale:“ oder bei einer Auswahl „Verwandte von Thomas
Hale und 2 weitere:“. Ein langer Name wird gekürzt; halte den Zeiger
darüber, um ihn ganz zu lesen.

### Verwandte der Personen, die eine Liste zeigt <a id="relatives-of-the-people-a-list-shows"></a>

Ist die Personenliste mit einer einzigen Regel gefiltert, die sagt, wen
sie zeigt, hat **Nach Verwandten filtern ▾** einen zweiten Abschnitt, der
von diesen Personen ausgeht statt von den ausgewählten. Diese Regel kann
**Mit Lesezeichen**, **Hauptperson** oder eine der Beziehungsregeln sein.
Ist die Liste nach Mit Lesezeichen gefiltert, heißt der Abschnitt
„Verwandte von Personen mit Lesezeichen:“; nach Vorfahren der
Hauptperson „Verwandte von Vorfahren von der Hauptperson:“.

Aus diesem Abschnitt zu wählen ersetzt die Regel der Liste, statt sie zu
ergänzen, und die neue Regel behält die alte in sich. Ihr Chip lautet
„Personen mit Lesezeichen“ oder „Vorfahren von der Hauptperson“, und sie wird
bei jedem Lauf des Filters neu ermittelt: Setz ein Lesezeichen für
jemand anderen, und dessen Verwandte werden beim nächsten Mal gefunden.

Schritt für Schritt geht das so weit durch den Stammbaum, wie du willst.
Filtere nach deinen Lesezeichen, wähle Vorfahren mit Ab Generation 2, um
die Großeltern zu bekommen, dann Kinder aus dem zweiten Abschnitt, um
deren Kinder zu bekommen: die Tanten und Onkel und deine Eltern. Eine
Kette kann bis zu vier Regeln tief sein.

Eine Regel, die in einer anderen steckt, kann **Diese Personen
einschließen** nicht angehakt haben und muss von einer Sache ausgehen:
einzeln gewählten Personen, einer Gruppe oder einer anderen Regel. Passt
die Regel der Liste nicht oder hat der Filter mehr als eine Regel,
erscheint der zweite Abschnitt nicht. Um die Optionen der inneren Regel
zu ändern, entferne ihren Chip und bau die Kette neu auf.

### Eingebaute Filter <a id="built-in-filters"></a>

Jeder Stammbaum beginnt mit ein paar fertigen Filtern, unter
„Eingebaute Filter“ in **Filter wählen …**:

- **Forschungslücken**: Personen ohne Geburtsdatum, mit fehlendem
  Elternteil oder ohne Quellen
- **Personen ohne Quellen**
- **Unvollständige Personen**: Personen mit unvollständigem Namen, ohne
  Geburtsdatum oder mit einem Ereignis ohne Datum oder Ort
- **Familien ohne Quellen** und **Ereignisse ohne Quellen**, in diesen
  Listen

Diese Filter kommen mit der App, statt in deinem Stammbaum gespeichert zu sein,
sodass alle sie sehen, auch Gäste, und sie können in späteren Versionen
besser werden.

### Einen eingebauten Filter ändern <a id="changing-a-built-in-filter"></a>

Wähle einen eingebauten Filter, ändere seine Regeln unter **Optionen
bearbeiten** und drück **Speichern**. Das speichert deine Fassung im
Stammbaum, wo sie für alle an die Stelle des eingebauten tritt. Sie
erscheint mit „(bearbeitet)“ nach ihrem Namen. Alles, was ihn verwendet,
etwa eine Regel „Passt zum gespeicherten Filter“, verwendet ab dann deine
Fassung.

**Original wiederherstellen** unten im Dialog löscht deine Fassung und
bringt die zurück, die mit der App kam. Eine Meldung bietet gleich danach
**Rückgängig machen** an, falls du es dir anders überlegst.

Ändert eine spätere Version von Gramps Connect einen eingebauten Filter,
den du bearbeitet hast, zeigt seine Auswahl einen Hinweis darauf. **Meine
behalten** behält deine Fassung, und der Hinweis verschwindet; **Neue
Fassung verwenden** stellt das Original wieder her.

Um stattdessen einen eigenen Filter aus einem eingebauten zu beginnen,
verwende **Kopieren …**.

### Einen eingebauten Filter verbergen <a id="hiding-a-built-in-filter"></a>

Ein eingebauter Filter lässt sich nicht löschen, aber **Verbergen** (wo
sonst Löschen steht) nimmt ihn aus der Liste. Verbergen gilt nur für
dich, in diesem Browser, und ändert den Stammbaum nicht. **Ausgeblendete
eingebaute Filter zeigen** neben der Liste bringt sie alle zurück. Ein
Filter, der einen verborgenen verwendet, funktioniert weiter.

### Die eingebauten Regeln <a id="the-built-in-rules"></a>

Es gibt Dutzende eingebaute Regeln, passend zu den Regeln der
benutzerdefinierten Filter der Desktop-App. Beispiele für Personen:

- Weibliche Personen / Männliche Personen
- kein verzeichnetes Geburtsdatum
- fehlende Eltern
- hat Medien
- mit einem Etikett, dessen Namen du eintippst (jedes Etikett im
  Stammbaum)
- geboren oder gestorben zwischen zwei Daten, die du eintippst (jedes
  Datum, das Gramps versteht, nicht nur eine bloße Jahreszahl)

#### Beziehungsregeln <a id="relationship-rules"></a>

In der Personenliste finden die Regeln unter **Beziehungen** Personen
danach, wie sie mit von dir gewählten Personen verwandt sind:
**Vorfahren von**, **Nachkommen von**, **Eltern von**, **Kinder von**,
**Ehe- und Lebenspartner von** und **Geschwister von**. **Eine Person
hinzufügen …** sucht jemanden zum Hinzufügen. Jede Person erscheint als
Namens-Chip mit ihrer Gramps-ID, und eine Regel kann von bis zu 1.000
Personen ausgehen. Eine seitdem gelöschte Person erscheint als „Nicht
gefunden“.

Über der Suche fügen **Die Hauptperson** und **Personen mit Lesezeichen**
eine Gruppe statt einer Person hinzu. Eine Gruppe wird bei jedem Lauf des
Filters neu ermittelt, sodass die Regel einem Wechsel der Hauptperson oder
der Lesezeichen folgt. Gruppen zählen nicht zu den 1.000.

Jede Regel hat ein paar Optionen:

- **Generationen** (Vorfahren und Nachkommen): wie weit es geht. Auf
  „Alles“ gelassen, jede Generation.
- **Ab Generation** (Vorfahren und Nachkommen): die nächste Generation,
  die behalten wird. 1, die Eltern oder Kinder, wenn du nichts änderst;
  2 beginnt bei den Großeltern oder Enkeln. Wer auf zwei Wegen verwandt
  ist, zählt nach dem näheren.
- **Nur leibliche Eltern** (Vorfahren und Eltern): lässt Adoptiv-, Stief-
  und Pflegeeltern weg.
- **Mit ihren Ehepartnern** (Nachkommen und Kinder): fügt die Ehe- und
  Lebenspartner aller Gefundenen hinzu.
- **Halbgeschwister einschließen** (Geschwister): aus findet es Kinder
  derselben Eltern, wie in Gramps; an fügt es Kinder hinzu, die nur einen
  Elternteil teilen.
- **Diese Personen einschließen**: fügt die gewählten Personen dem
  Ergebnis hinzu. Ohne es bleiben sie weg, außer eine von ihnen ist mit
  einer anderen in derselben Regel verwandt, etwa zwei zusammen gewählte
  Geschwister bei Geschwister.

Ein Filter kann über diese Regeln höchstens 10.000 Personen finden.
Darüber sagt der Dialog das und schlägt weniger Generationen oder weniger
Personen vor.

Ein Gast sieht nur Personen, die nicht vertraulich sind, also halten diese
Regeln für einen Gast an einer vertraulichen Person an: Über einen
vertraulichen Elternteil werden keine Vorfahren gefunden.

#### Eingebaute Regeln in jeder Liste <a id="built-in-rules-on-every-list"></a>

Jede Liste mit einer Schaltfläche Filter (alle außer Etiketten) hat eine
Grundausstattung eingebauter Regeln. Jede Liste bekommt die, die für
ihren Typ sinnvoll sind:

- **Mit Etikett** (mit einem eingetippten Etikettnamen), **Vertraulich**
  und **Nicht vertraulich**, in jeder Liste
- **mit Notizen**, in allen außer Notizen
- **mit Medien**, bei Familien, Ereignissen, Orten, Quellen und
  Fundstellen
- **mit Quellen**, bei Familien, Ereignissen, Orten und Medien
- **mit Attributen**, bei Personen, Familien, Ereignissen, Quellen,
  Fundstellen und Medien
- **Unbenutzte Personen**, **Unbenutzte Familien**, **Unbenutzte
  Ereignisse** und so weiter, eine in jeder Liste (siehe
  [Unbenutzte Datensätze finden](#finding-unused-records))

#### Regeln für jeden Typ <a id="rules-for-each-type"></a>

Jede Liste außer Personen hat außerdem die meisten eigenen Regeln der
Desktop-App für ihren Typ, mit einem auszufüllenden Wert:

- **Familien:** Vorname enthält, Nachname enthält und Gramps-ID passt zu
  einem regulären Ausdruck, jeweils für den Vater, die Mutter oder ein
  Kind; Beziehungstyp ist; Anzahl der Kinder; Hat ein Familienereignis
  des Typs (wahlweise zwischen zwei Daten); Hat ein Familienereignis,
  dessen Ortsname oder Beschreibung enthält; Hat Attribut; Zitiert die
  Quelle mit Gramps-ID; Hat eine Fundstelle, deren Band/Seite enthält;
  Anzahl der HLT-Verordnungen
- **Ereignisse:** Ereignistyp ist, Ereignisdatum zwischen, Beschreibung
  enthält, Hat Attribut (ein Attributtyp und ein Teil seines Wertes)
- **Orte:** Ortstyp ist, Name enthält (der eigene Name des Ortes oder ein
  alternativer Name), Code enthält, Orte ohne Koordinaten
- **Quellen:** Titel, Autor, Abkürzung oder Veröffentlichungsangaben
  enthalten, Anzahl der Aufbewahrungsorte, Signatur im Aufbewahrungsort
  enthält, Hat Attribut
- **Fundstellen:** Band/Seite enthält, Vertrauen mindestens, Datum
  zwischen, Gramps-ID der Quelle ist oder passt zu einem regulären
  Ausdruck, Titel oder Autor der Quelle enthält, Hat Attribut
- **Medien:** Titel, Medientyp oder Pfad enthält, Datum zwischen, Hat
  Attribut, Zitiert die Quelle mit Gramps-ID, Hat eine Fundstelle, deren
  Band/Seite enthält
- **Aufbewahrungsorte:** Name enthält, Aufbewahrungsorttyp ist, Adresse
  enthält, Webadresse enthält
- **Notizen:** Text enthält, Text passt zu einem regulären Ausdruck,
  Notiztyp ist

#### Gemeinsame Regeln dieser Listen <a id="rules-shared-by-those-lists"></a>

Diese acht Listen teilen außerdem diese Regeln:

- **Gramps-ID ist**, **Gramps-ID passt zu einem regulären Ausdruck**,
  **Geändert seit** und **Anzahl der Verweise** (mehr als, weniger als
  oder genau eine Zahl), in allen acht
- **Notizen enthalten Text**, **Notizen passen zu einem regulären
  Ausdruck** und **Hat eine Notiz der Art**, in allen außer Notizen
- **Hat eine Fundstelle mit Vertrauen mindestens**, bei Familien,
  Ereignissen, Orten und Medien

#### Werte ausfüllen <a id="filling-in-values"></a>

Ein Typwert (Ereignis-, Orts-, Notiz-, Aufbewahrungsort-, Beziehungs-
oder Attributtyp) bietet beim Tippen die üblichen Typen von Gramps an und
nimmt auch den Namen eines eigenen Typs. Attribute von Quellen und
Fundstellen sind in Gramps immer eigene, also tipp einfach den Namen.
Text und reguläre Ausdrücke ignorieren Groß- und Kleinschreibung, wie in
der Desktop-App. **Geändert seit** nimmt ein Datum wie 2024-05-01,
wahlweise mit Uhrzeit wie 2024-05-01 14:30, in deiner eigenen Zeitzone.

#### Unterschiede zur Desktop-App <a id="differences-from-the-desktop-app"></a>

Ein paar Desktop-Regeln funktionieren hier anders:

- Die Regeln **zwischen zwei Daten** verwenden einen einfachen
  Datumsbereich. Die Datumsregel der Desktop-App zählt auch „um“- und
  „vor“-Daten als überlappend.
- **Name enthält** bei Orten und **Ortsname enthält** bei
  Familienereignissen durchsuchen nicht den vollen Ortstitel, der aus den
  umgebenden Orten gebildet wird.
- Die Regeln für Namen von Familienmitgliedern betrachten den ersten
  Nachnamen jedes Namens. Das ist der Hauptnachname, außer jemand mit
  mehreren Nachnamen hat einen späteren als Hauptnachnamen markiert.
- **Adresse enthält** bei Aufbewahrungsorten sucht in jedem Teil einer
  Adresse (Straße, Stadt, Land, …) einzeln, sodass Text über zwei Teile
  hinweg, etwa „Hauptstraße, Musterstadt“, nicht passt.
- **Gramps-ID der Quelle ist** bei Fundstellen findet, was sie sagt. Die
  gleiche Regel in der Desktop-App (Gramps 6.0) passt nie zu etwas.
- Die Regeln unter **Beziehungen** gehen von Personen aus, die du wählst,
  bis zu 1.000 in einer Regel. Die Vorfahren- und Nachkommenregeln der
  Desktop-App gehen von einer Person aus. Ihre Regeln für Eltern, Kinder,
  Partner und Geschwister gehen nur von den Personen aus, die ein anderer
  Filter findet, sodass man dort für die Geschwister einer Person erst
  einen Filter für diese Person anlegen muss.
- **Geschwister von** betrachtet jede Familie, in der eine Person Kind
  ist, und kann Halbgeschwister einschließen. Die Geschwisterregel der
  Desktop-App betrachtet nur die erste Elternfamilie einer Person.
- **Ab Generation** zählt jede Person nach ihrer nächsten Verwandtschaft.
  Die Regeln „mindestens <N> Generationen entfernt“ der Desktop-App zählen
  jeden Weg, auf dem jemand verwandt ist, sodass bei Cousins, die
  geheiratet haben, jemand, der zugleich Großelternteil und
  Urgroßelternteil ist, dort zu „ab Generation 3“ passt, hier aber nicht.

Personen haben ihre eigenen Regeln, oben beschrieben. Ihre übrigen
Desktop-Regeln gibt es hier noch nicht; bis dahin kannst du eigene als
Eigene Regeln schreiben.

#### Lesezeichen, Hauptperson und gespeicherte Filter <a id="bookmarks-home-person-and-saved-filters"></a>

Drei Regeln verwenden, was in der App schon eingerichtet ist, statt eines
eingetippten Wertes:

- **Mit Lesezeichen**, in jeder Liste, findet die Datensätze, die als
  [Lesezeichen](#bookmarks) markiert sind. Die Lesezeichen sind die
  gemeinsamen des Stammbaums, sodass sie für alle dieselben Datensätze
  findet.
- **Hauptperson**, bei Personen, findet deine
  [Hauptperson](#the-home-person). Sie ist ausgegraut, bis du eine
  festgelegt hast. Die Fassung dieser Regel in der Desktop-App verwendet
  stattdessen die Standardperson der Datenbank, die jemand anderes sein
  kann.
- **Passt zum gespeicherten Filter „…“** erscheint in **+ Regel
  hinzufügen** unter **Gespeicherte Filter**, einmal für jeden
  gespeicherten Filter derselben Art. Sie findet, was dieser Filter
  findet, sodass du auf einem schon gespeicherten Filter aufbauen oder mit
  NICHT alle finden kannst, die er auslässt. Ein gespeicherter Filter
  kann einen anderen verwenden. Der Filter, den du gerade bearbeitest, ist
  in der Liste ausgegraut, da ein Filter sich nicht selbst verwenden kann.

Diese Regeln verwenden Lesezeichen, Hauptperson und gespeicherte Filter so,
wie sie beim Klick auf **Anwenden** sind. Ändert sich ein Lesezeichen oder
ein gespeicherter Filter später, wende den Filter erneut an, um das zu
übernehmen.

### Regeln zu einem Filter verbinden <a id="combining-rules-into-a-filter"></a>

Öffne **Optionen bearbeiten**, um den **Filter-Baukasten** zu sehen. Was
du in **Filter wählen …** gewählt hast, ist schon da, sodass du mit einer
Regel beginnen und weitere hinzufügen kannst.

**+ Regel hinzufügen** öffnet eine durchsuchbare Liste derselben Regeln,
genauso gruppiert; ein Klick fügt eine hinzu. Ist der Filter leer, ist die
Liste schon offen.

Verbinde mehrere Regeln mit UND oder ODER, und setz eine Regelgruppe in
eine andere, um beides zu mischen. Verneine eine einzelne Regel oder eine
ganze Gruppe mit ihrem eigenen Kästchen **NICHT**. Anders als in der
Desktop-App muss kein eigener „Nicht“-Filter angelegt werden.

Unter der Haube baut der Dialog dasselbe GOQL, das der GOQL-Modus des
Suchfelds verwendet, schreibgeschützt unter dem Filter-Baukasten gezeigt.

#### Wenn es keine Regeln zum Hinzufügen gibt <a id="when-there-are-no-rules-to-add"></a>

Hat eine Liste einmal nichts zur Auswahl, ohne eingebaute und ohne eigene
Regeln dafür, zeigt **+ Regel hinzufügen** kein leeres Suchfeld. Es sagt,
dass es für diese Liste noch keine Regeln gibt, und verweist auf die
Schaltfläche **Eigene Regeln** direkt über dem Filter-Baukasten. Sobald du
dort eine eigene Regel speicherst, erscheint sie in **+ Regel
hinzufügen** mit dem üblichen Suchfeld.

### Einen gespeicherten Filter ändern <a id="changing-a-saved-filter"></a>

Um einen gespeicherten Filter zu ändern, wähle ihn und bearbeite seine
Regeln unter Optionen bearbeiten. Solange du das tust, erscheint neben der
Auswahlliste ein Hinweis „Ungespeicherte Änderungen“.

Wählst du etwas anderes in **Filter wählen …**, während dieser Hinweis zu
sehen ist, wirst du zuerst um Bestätigung gebeten, sodass eine laufende
Änderung nie verloren geht. Von einer einzelnen Regel zu einer anderen zu
wechseln fragt nicht, da die Regel erneut zu wählen ein Klick ist.

### Einen Filter speichern <a id="saving-a-filter"></a>

- **Speichern** (aktiv, sobald du etwas geändert hast) speichert deine
  Änderungen in den geladenen Filter zurück.
- **Kopieren …** lässt das Original unberührt und legt einen eigenen
  Filter an, anfangs „Name dieses Filters (Kopie)“ genannt.
- **Speichern …** (wenn kein gespeicherter Filter gewählt ist) benennt
  einen neuen Filter zum ersten Mal, sodass auch eine einzelne Regel mit
  ausgefüllten Werten gespeichert werden kann.

Kopieren und Speichern lehnen einen Namen, den schon ein anderer
gespeicherter Filter derselben Liste hat, gleich im Dialog zum Benennen
ab, sodass ein zweiter Filter den ersten nicht verdecken kann.

### Einen Filter löschen <a id="deleting-a-filter"></a>

**Löschen** entfernt den gewählten gespeicherten Filter und leert den
Filter-Baukasten. Es steht in der Schaltflächenzeile unten, neben Leeren,
Speichern und Anwenden, und ist nur aktiv, wenn ein gespeicherter Filter
gewählt ist. Eingebaute und eigene Regeln lassen sich hier nicht löschen.
Bei einem eingebauten Filter heißt die Schaltfläche stattdessen
**Verbergen**, oder **Original wiederherstellen**, wenn er bearbeitet
wurde (siehe [Eingebaute Filter](#built-in-filters)).

### Eigene Regeln <a id="custom-rules"></a>

Fehlt eine Regel in der eingebauten Liste? **Eigene Regeln** unter
Optionen bearbeiten öffnet eine kleine Verwaltung, in der du ein
GOQL-Stück benennst und speicherst. Das ist die einzige Stelle in Filter,
die eine rohe Abfrage annimmt. Ein eingekreistes „i“ daneben öffnet
dieselbe GOQL-Übersicht, die auch das Suchfeld verwendet.

Das Stück läuft beim Tippen im Hintergrund gegen deinen Stammbaum, sodass
**Erstellen** und **Speichern** erst aktiv werden, wenn es gültig ist. Ein
Tippfehler fällt gleich dort auf, nicht erst beim nächsten Gebrauch der
Regel.

Das Feld hat dieselbe Tab-Vervollständigung wie das GOQL-Suchfeld (siehe
[Tab-Vervollständigung in der GOQL-Suche](#tab-completion-in-goql-search)).
Ein Parameter wie `{minAge}` zählt als Wert, sodass
`birth.date.sortval < {minAge} ` + Tab weiterhin `and` und `or` anbietet.

Bearbeite oder lösche jede Regel, die du angelegt hast. Ab dann steht sie
in **Filter wählen …** unter Eigene Regeln, für sich allein zu verwenden,
und in **+ Regel hinzufügen**, um sie mit anderen zu verbinden.

#### Spaltennamen in Regeln <a id="column-names-in-rules"></a>

Eine Regel kann eine Spalte in Backticks nennen, wie im Suchfeld (siehe
[Den Namen einer Spalte in GOQL verwenden](#using-a-columns-name-in-goql)).
Die Regel bleibt mit der Spalte verbunden: Ändere den Ausdruck der
Spalte, und jede Regel, die sie nennt, und jeder gespeicherte Filter mit
diesen Regeln folgt beim nächsten Lauf. Die Spalte umzubenennen macht die
Regel nicht kaputt; beim Bearbeiten der Regel erscheint der neue Name.

Regeln werden mit allen im Stammbaum geteilt, also kann eine Regel nur
eingebaute und mit dem Stammbaum geteilte Spalten nennen, nicht solche,
die nur in deinem Browser liegen. Wird eine Spalte, die eine Regel nennt,
aus dem Stammbaum gelöscht, sagt der Gebrauch der Regel, welche Regel und
welche Spalte.

#### Regeln mit Parametern <a id="rules-with-parameters"></a>

Eine eigene Regel kann eigene benannte Parameter mit Typ haben, wie die
eingebauten Etikett- und Datumsregeln. Füge einen oder mehrere Parameter
hinzu (Text oder Ganzzahl) und verweise im GOQL auf jeden als `{name}`.
Einmal gespeichert, zeigt die Auswahl der Regel ein Feld für jeden Wert,
wie bei einer eingebauten Regel, die einen braucht.

### Wo Filter und Regeln liegen <a id="where-filters-and-rules-are-kept"></a>

Gespeicherte Filter und eigene Regeln liegen im Stammbaum, sodass alle
darin sie verwenden können. Jede ist ein Medienobjekt mit dem Etikett
„Saved Filter“ oder „Custom Rule“, und so erscheint sie in der
Medienliste. Ihre Spalte Typ sagt „Saved Filter“ oder „Custom Rule“ statt
„Dokument“, sodass sie leicht von echten Dokumenten zu unterscheiden sind.

Ändere sie wie oben beschrieben unter Filter, nicht in der Medienliste.
Eine in der Medienliste zu löschen entfernt sie für alle, und wie jede
andere Änderung lässt sich das über den Verlauf rückgängig machen.

### Unbenutzte Datensätze finden <a id="finding-unused-records"></a>

Jede Liste hat eine eingebaute Regel, die die Datensätze findet, die
sonst nichts im Stammbaum verwendet: **Unbenutzte Personen**,
**Unbenutzte Familien**, **Unbenutzte Ereignisse**, **Unbenutzte Orte**,
**Unbenutzte Aufbewahrungsorte**, **Unbenutzte Quellen**, **Unbenutzte
Fundstellen**, **Unbenutzte Medien** und **Unbenutzte Notizen**. Sie
stehen unter **Verbindungen** in **+ Regel hinzufügen**. Zusammen
erledigen sie die Arbeit des Werkzeugs „Nicht verwendete Objekte
entfernen“ der Desktop-App, das sie alle in einem Fenster zeigt.

Ein Datensatz gilt als unbenutzt, wenn nichts auf ihn zeigt. Ein Ereignis
gehört niemandem, eine Notiz hängt an nichts, eine Quelle hat keine
Fundstellen, ein Ort hat keine Ereignisse und keine Orte darin. Eine
unbenutzte Familie hat niemanden darin. Eine unbenutzte Person gehört zu
keiner Familie und hat keine Beziehungen, weder zu noch von jemandem.
Eine Notiz, die auf einen Datensatz verlinkt, etwa ein Bild im Text einer
Notiz, zählt als Verwendung.

Manche Datensätze sollen allein stehen, also lassen diese Regeln sie weg:
Notizen der Arten Zu erledigen und Verknüpfung (wie das Desktop-Werkzeug),
Diskussionen, Nachrichten, Geschichten, Fallakten und Niederschriften der
Beweistafel, Blogbeiträge und die eigenen Medien der App: Gramplets,
gespeicherte Filter, eigene Regeln, Listenspalten, Kartenüberlagerungen
sowie erzeugte Berichte und Exporte.

Ein Foto oder Ereignis, das in einer Geschichte verwendet wird, und ein
auf einer Beweistafel angehefteter Datensatz zählen als verwendet (siehe
[Geschichten und Fallakten unter Referenziert von](Data-Model-and-Editing.de#stories-and-case-files-in-referenced-by)).
Eine Geschichte oder Fallakte, die vorher gespeichert wurde, zählt erst,
wenn sie bearbeitet und erneut gespeichert wird. Bis dahin kann, was sie
zeigt, als unbenutzt aufgeführt werden.

Unbenutzte Datensätze zu löschen kann andere unbenutzt machen. Hast du
unbenutzte Fundstellen gelöscht, haben ihre Quellen vielleicht keine
mehr, also lass danach **Unbenutzte Quellen** erneut laufen. Das
Desktop-Werkzeug funktioniert genauso.

Um zu löschen, was eine Regel findet, siehe
[Mit allem arbeiten, was ein Filter findet](#acting-on-everything-a-filter-finds).
Ein Löschen lässt sich rückgängig machen: siehe
[Ein Löschen rückgängig machen](Data-Model-and-Editing.de#undoing-a-delete).

### Mit allem arbeiten, was ein Filter findet <a id="acting-on-everything-a-filter-finds"></a>

Um jeden Datensatz, den ein Filter oder eine Suche findet, zu löschen
oder mit einem Etikett zu versehen, drück in der Liste Strg/Cmd+A, um
alle auszuwählen, und verwende dann Löschen oder Etikett. Siehe
[Alles auswählen, was eine Liste zeigt](Data-Model-and-Editing.de#selecting-everything-a-list-shows).

## Die Hauptperson <a id="the-home-person"></a>

Leg eine bestimmte Person als deinen eigenen Bezugspunkt im Stammbaum
fest. Die Startseite und einige Erweiterungen aus der Gemeinschaft bauen
darauf auf.

Öffnest du die Personenliste zum ersten Mal in einer Sitzung, beginnt sie
mit der Hauptperson ausgewählt statt der ersten Zeile, außer du bist mit
einer schon gewählten Person gekommen.

### Die Hauptperson ändern oder entfernen <a id="changing-or-clearing-the-home-person"></a>

Auf der Startseite wählt in der Karte **Hauptperson & Hauptfamilie** der
Stift neben dem Namen deiner Hauptperson jemand anderen. Derselbe Dialog hat
**Keine Hauptperson**, das sie entfernt; Startseite, Diagramme und
Personenliste sind dann wie bei jemandem, der nie eine festgelegt hat.

Deine Wahl wird in diesem Browser gespeichert, sodass ein anderer Rechner
oder Browser ohne sie beginnt, außer der Eigentümer des Stammbaums hat
dein Konto mit einer Person verknüpft (siehe unten).

### Die mit deinem Konto verknüpfte Person <a id="the-person-linked-to-your-account"></a>

Der Eigentümer des Stammbaums kann dein Konto mit der Person verknüpfen,
die im Stammbaum du bist (siehe
[Einen Benutzer mit einer Person verknüpfen](Administration-and-Settings.de#linking-a-user-to-a-person)).
Diese Person ist dann deine Hauptperson auf jedem Rechner und in jedem
Browser, in dem du dich anmeldest, ohne dass du etwas einstellst.

Du kannst trotzdem jemand anderen wählen oder **Keine Hauptperson**; diese
Wahl gilt nur in diesem Browser. Weicht sie von der mit deinem Konto
verknüpften Person ab, hat derselbe Dialog **Zurück zu mir**, das zu
dieser Person zurückführt.

Nur der Eigentümer kann die Verknüpfung setzen oder ändern; ist sie
falsch, frag ihn. Sie braucht Gramps Web API Server 3.27 oder neuer.

### Die eigene Hauptperson des Stammbaums <a id="the-trees-own-home-person"></a>

Auch ein Stammbaum kann eine eigene Hauptperson haben: die, die in Gramps mit
**Bearbeiten → Hauptperson festlegen** gesetzt ist und mitkommt, wenn du
einen Stammbaum aus Gramps öffnest oder eine Gramps-Sicherung importierst.
Hast du in diesem Browser niemanden gewählt und ist dein Konto nicht mit
einer Person verknüpft, ist sie deine Hauptperson. Jemand anderen zu wählen
ändert die eigene Hauptperson des Stammbaums nicht, die Gramps weiterhin
zeigt.

### Zur Hauptperson gehen <a id="going-to-the-home-person"></a>

Die Haus-Schaltfläche ganz rechts in der Kopfzeile der Personenliste,
gegenüber von **Filter**, springt direkt zu deiner Hauptperson: Sie wählt
sie in der Liste aus und zeigt ihre Details, egal wo du in der Liste bist.

Hast du noch keine Hauptperson festgelegt, macht die Schaltfläche stattdessen
die ausgewählte Person zu deiner Hauptperson, wie **Bearbeiten →
Hauptperson festlegen** in Gramps. Ist niemand ausgewählt, ist sie
ausgegraut.

### Die Hauptfamilie <a id="the-home-family"></a>

Eine Hauptfamilie ist ein Lesezeichen mit einem Namen: eine Familie, zu der
du oft zurückkehrst, etwa das Paar, von dem alle Cousins und Cousinen eines
Projekts abstammen. Zu finden ist sie auf der Startseite, in der Karte
**Hauptperson & Hauptfamilie**.

Zunächst ist es die eigene Familie deiner Hauptperson (die erste, wenn sie
mehrere hat) oder die Familie ihrer Eltern, wenn sie keine eigene hat. Danach
bleibt sie, wie sie ist, auch wenn du deine Hauptperson änderst.

Der Stift daneben wählt eine andere Familie, oder du wählst im selben Dialog
**Familie der Hauptperson verwenden**, um sie nach deiner jetzigen
Hauptperson festzulegen. Wie die Hauptperson wird sie in diesem Browser
gespeichert, für jeden Stammbaum getrennt, und für andere ändert sich
nichts.

Die Haus-Schaltfläche ganz rechts in der Kopfzeile der Familienliste springt
zu ihr, wie die bei Personen zur Hauptperson. Gibt es keine Hauptfamilie,
macht die Schaltfläche stattdessen die ausgewählte Familie dazu.

Suchen, Filter und Gramplets können sie beim Namen nennen (siehe
[Hauptperson, Hauptfamilie und Lesezeichen in GOQL](#the-home-person-home-family-and-bookmarks-in-goql)).

### Beziehung zu deiner Hauptperson <a id="relationship-to-your-home-person"></a>

Wählst du bei Personen eine Person aus, sagt eine Zeile direkt unter den
Schaltflächen oben im rechten Bereich, wie sie mit deiner Hauptperson
verwandt ist, z. B. „Xena Cousin ist Cousine 2. Grades von Hal Home“ oder
„… Schwiegervater“. **Diagramm** zeigt die Personen dazwischen im
[Fenster Beziehung](Data-Model-and-Editing.de#the-relationship-window). Bei
zwei ausgewählten Personen setzt derselbe Satz sie stattdessen
miteinander in Beziehung (siehe
[Wie zwei ausgewählte Personen verwandt sind](Data-Model-and-Editing.de#how-two-selected-people-are-related)).

Die Suche folgt Eltern, Kindern, Geschwistern und Ehen bis zu 15
Verbindungen; darüber hinaus sagt die Zeile, dass sie nicht verwandt
sind. Für die Hauptperson selbst sagt sie das. Sie wartet einen Moment,
nachdem du jemanden ausgewählt hast, sodass schnelles Durchgehen der
Liste nicht für jede Zeile unterwegs sucht.
