<!-- translated-from-sha: 6f0128cb8368 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Data-Model-and-Editing) · [Español](Data-Model-and-Editing.es) · [Français](Data-Model-and-Editing.fr) · [Nederlands](Data-Model-and-Editing.nl) · [简体中文](Data-Model-and-Editing.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Datenmodell und Bearbeitung

Gramps Connect arbeitet mit demselben Objektmodell wie Gramps selbst. Es
gibt zehn Datensatztypen, jeder mit eigener Listenansicht, eigenem
Suchfeld (standardmäßig einfacher Text, oder [GOQL](GOQL.de) über ein
Kästchen) und eigenem REST-Endpunkt bei `gramps-web-api`:

| Typ | Listenansicht | Abfrage-Endpunkt |
|---|---|---|
| Person | Personen | `/api/people/query/` |
| Familie | Familien | `/api/families/query/` |
| Ereignis | Ereignisse | `/api/events/query/` |
| Ort | Orte | `/api/places/query/` |
| Aufbewahrungsort | Aufbewahrungsorte | `/api/repositories/query/` |
| Quelle | Quellen | `/api/sources/query/` |
| Fundstelle | Fundstellen | `/api/citations/query/` |
| Medien | Medien | `/api/media/query/` |
| Notiz | Notizen | `/api/notes/query/` |
| Etikett | Etiketten | `/api/tags/query/` |

Weil ein Stammbaum frei zwischen Gramps Desktop, gramps-web und Gramps
Connect wechseln kann (siehe [Überblick](Overview.de#part-of-the-gramps-family)),
sind das genau die Datensatztypen und Felder, die Gramps XML und GEDCOM
schon tragen — Gramps Connect fügt keine hinzu und entfernt keine.

## Durchblättern <a id="browsing"></a>

Wähle einen Datensatz aus einer Liste, und alles, was damit
zusammenhängt — Ereignisse, Familie, Fotos, Notizen, Quellen —, erscheint
daneben. Klicke auf eines davon, und seine eigenen Details öffnen sich
darunter, während die Liste und deine ursprüngliche Auswahl bleiben, wo
sie waren, egal wie tief du gehst (siehe
[Suche und Filter](Search-and-Filters.de#drilling-down-without-losing-your-place)).

### Ein Lesezeichen für einen Datensatz setzen <a id="bookmarking-a-record"></a>

Der Stern neben dem Namen eines Datensatzes setzt ein Lesezeichen, in den
gemeinsamen Gramps-Lesezeichen des Stammbaums, die **Ansicht >
Lesezeichen** listet. Es zu ändern braucht die Erlaubnis, den Stammbaum
zu bearbeiten (siehe [Suche und Filter](Search-and-Filters.de#bookmarks)).

### Formatierte Fundstellen <a id="formatted-citations"></a>

Eine ausgewählte Fundstelle beginnt mit **Formatierte Fundstelle**: ihre
Quelle als Literaturangabe ausgeschrieben, mit Seite, Datum und Vertrauen
in der Zeile darunter, so wie Gramps die Endnoten eines Berichts druckt.
Eine Quelle zeigt die erste Zeile als **Formatierte Quelle**, und
**Kopieren** legt den Text in die Zwischenablage.

Bearbeiter können mit **Vorlage** eine andere Vorlage für die Fundstellen
einer Quelle wählen. Eine von einer Website kopierte Fundstelle lässt sich
mit **Fundstelle einfügen …** einfügen und in ihre Quellen- und
Fundstellenfelder aufteilen. Alles darüber, wie Fundstellen geschrieben
werden, auch die eigenen Vorlagen des Stammbaums, steht auf der Seite
[Fundstellen](Citations.de), die das (i) neben Formatierte Fundstelle öffnet.

### Fundstellen an einem Datensatz <a id="citations-on-a-record"></a>

**Fundstellen** im Bereich neben einem Datensatz listet die eigenen
Fundstellen des Datensatzes und die Fundstellen an allem, was zu ihm
gehört. Bei einer Person sind das ihre Namen, Ereignisse, Adressen,
Attribute, Verbindungen, HLT-Verordnungen und Fotos. Bei einer Familie
sind es ihre Ereignisse und ihre Kinder. Das ist dieselbe Menge, die das
Gramplet Fundstellen von Gramps Desktop zeigt.

Fundstellen sind unter ihrer Quelle gruppiert, sodass du siehst, welche
Datensätze stützen, was du weißt. Quellen sind nach ihrem
Aufbewahrungsort sortiert, dann nach Titel, mit Quellen ohne
Aufbewahrungsort nach den übrigen. Unter jeder Quelle sind Fundstellen
nach Datum sortiert, dann nach Seite, undatierte zuletzt. Das
Literaturverzeichnis eines Gramplets verwendet dieselbe Reihenfolge.

Jede Fundstelle zeigt ihre Seite, ihr Datum und ihr Vertrauen, außer es
ist Normal. Eine Fundstelle, die nicht am Datensatz selbst hängt, sagt,
wo sie ist, etwa „an Geburt: 1850“, und dieser Link öffnet das Ereignis.
Das **−**, das eine Fundstelle entfernt, steht nur an den eigenen
Fundstellen des Datensatzes. Um eine von einem Ereignis zu entfernen,
öffne dieses Ereignis.

Der Abschnitt beginnt geschlossen und zeigt nur, wie viele Fundstellen
es gibt. Ihn zu öffnen lädt sie. Er bleibt für jeden danach angesehenen
Datensatz offen oder geschlossen, in diesem Browser, bis du es änderst.

### Fundstellen nach Aufbewahrungsort gruppiert <a id="citations-grouped-by-repository"></a>

Hat eine der Quellen eines Datensatzes einen Aufbewahrungsort, zeigt
**Fundstellen** jeden Aufbewahrungsort als Überschrift, mit seinen Quellen
und deren Fundstellen darunter. So siehst du leichter, wo jeder Beleg
liegt und warum die Quellen in ihrer Reihenfolge kommen. Klicke auf den
Namen eines Aufbewahrungsortes, um ihn zu öffnen.

Eine Quelle steht nur unter ihrem ersten Aufbewahrungsort, dem, nach dem
sortiert wird. Quellen ohne Aufbewahrungsort kommen zuletzt, unter **(kein
Aufbewahrungsort)**. Hat keine der Quellen des Datensatzes einen
Aufbewahrungsort, zeigt die Liste nur Quellen und Fundstellen, ohne
Überschriften für Aufbewahrungsorte.

### Weitere Aufbewahrungsorte einer Quelle <a id="other-repositories-for-a-source"></a>

Liegt eine Quelle in mehr als einem Aufbewahrungsort, nennt eine kurze
Zeile **Auch in:** unter ihrem Namen die anderen. Ein Buch etwa, das du
einmal in einer Bibliothek gelesen hast und jetzt selbst besitzt, kann
unter deinem eigenen Aufbewahrungsort stehen, mit **Auch in:** und der
Bibliothek. Klicke auf einen Namen, um diesen Aufbewahrungsort zu öffnen.

Um zu wählen, unter welchem Aufbewahrungsort eine Quelle geführt wird,
öffne die Quelle und zieh diesen Aufbewahrungsort in ihrer Liste
**Aufbewahrungsorte** ganz nach oben. Der erste ist auch der, den eine
formatierte Fundstelle nennt. Es empfiehlt sich also, das Archiv mit dem
Original an die erste Stelle zu setzen und einen Herausgeber (etwa einen
Online-Dienst, der es kopiert hat) danach.

Jedes Ereignis unter **Ereignisse** zeigt eine Anzahl wie „2 Fundstellen,
1 Notiz“ für das, was am Ereignis selbst hängt. Fundstellen und Notizen
an der Verknüpfung der Person oder Familie damit werden getrennt gezählt,
nach einem 🔗: „🔗 1 Fundstelle · 2 Fundstellen, 1 Notiz“. Andere Zeilen,
etwa Kinder und Verbindungen, zeigen 🔗-Zahlen für ihre Verknüpfungen
genauso.

### Um wen es bei einem Ereignis geht, unter Verwiesen von <a id="who-an-event-is-about-in-referenced-by"></a>

**Verwiesen von** unten im Bereich neben einem Datensatz listet die
Datensätze, die auf ihn zeigen. Ereignisse in dieser Liste nennen die
Personen, um die es geht, nach Typ und Datum, etwa „Geburt: 1850 · Smith,
John“. Ein Familienereignis nennt das Paar, jeden mit seinem eigenen
Namen. Zeugen und andere mit einer Nebenrolle werden nicht aufgeführt;
öffne das Ereignis, um alle darin zu sehen.

Die Namen erscheinen nach einem Moment: Gramps Connect schlägt sie für alle
Ereignisse
der Liste auf einmal nach, sobald der Rest des Bereichs geladen ist.

### Verbindungen unter Verwiesen von <a id="associations-in-referenced-by"></a>

Hat jemand eine Verbindung zu der Person, die du ansiehst, erscheint er
unter **Verwiesen von**, mit der Art der Verbindung in Klammern, etwa
„Doe, Jane (Patin)“. Eine Verbindung ohne Beschreibung zeigt nur den
Namen.

### Geschichten und Fallakten unter Verwiesen von <a id="stories-and-case-files-in-referenced-by"></a>

Eine [Geschichte](Stories-and-Photos.de#life-stories) gilt als Verwendung der
Ereignisse und Fotos auf ihren Folien, und eine Fallakte der
[Beweistafel](Evidence-Board.de) als Verwendung jedes darauf angehefteten
Datensatzes. Diese Datensätze listen die Geschichte oder Fallakte unter
**Verwiesen von**, mit ihrem Titel. Klicke darauf, um die Geschichte oder
die Fallakte zu öffnen.

Das verhindert auch, dass sie als
[unbenutzt](Search-and-Filters.de#finding-unused-records) gelten, und es
übersteht ein Zusammenführen. Wird ein Datensatz auf einer Tafel oder in
einer Geschichte mit einem anderen zusammengeführt, zeigt die Tafel oder
Geschichte den behaltenen Datensatz.

Eine Geschichte oder Fallakte, die vor dieser Neuerung angelegt wurde,
zählt ab dem nächsten Bearbeiten und Speichern.

### Andere Genealogie-Websites durchsuchen <a id="searching-other-genealogy-websites"></a>

Die Seite einer Person hat eine Schaltfläche **Externe Suche** neben
Landkarte, Zeitleiste und Diagramme, ebenso die Seitenleiste einer Person
auf der [Beweistafel](Evidence-Board.de#searching-other-websites). Sie öffnet
eine Liste von Websites, jede ein Link, der die Suchergebnisse dieser
Seite für diese Person in einem neuen Tab öffnet:

- Datensammlungen: FamilySearch, Ancestry, MyHeritage und Findmypast
- geteilte Stammbäume: WikiTree, Geni und Geneanet
- Gräber: Find A Grave und BillionGraves
- Bücher und das weitere Web: Volltextsuchen in den gescannten Büchern
  des Internet Archive und von HathiTrust (Adressbücher, Orts- und
  Familiengeschichten) sowie Google

Jede Seite sagt, ob ihre Datensätze für alle offen sind, ein kostenloses
Konto oder ein Abonnement brauchen.

Oben im Fenster steht, wonach gesucht wird: Vorname und Nachname der
Person, Geburts- und Sterbejahr und Geburtsort (oder Sterbeort, wenn es
keinen Geburtsort gibt). Klicke auf **Bearbeiten**, um etwas davon nur für
diese Suche zu ändern, etwa um eine andere Schreibweise zu versuchen oder
einen falschen Ort wegzulassen. Der Datensatz der Person ändert sich
nicht. Die Suche schickt diese Angaben als Teil des Links an die Seite,
die du anklickst.

**Anpassen …** lässt dich Seiten abschalten, die du nicht verwendest, und
eigene hinzufügen. Eine eigene Suchmaschine ist ein Name plus eine
Such-URL mit Platzhaltern wie `{{name_surname}}` oder `{{birth_year}}`.
Klicke auf einen Platzhalter, um ihn einzufügen, und prüfe den Link mit
**Mit dieser Person ausprobieren**, bevor du ihn hinzufügst. Die
Platzhalter sind dieselben wie bei Gramps Web, sodass eine eigene URL von
dort hier unverändert funktioniert. Diese Einstellungen werden nur in
deinem Browser gespeichert, nicht mit anderen Benutzern oder Geräten
geteilt.

### Unter einem Ehenamen oder anderen Namen suchen <a id="searching-by-a-married-name-or-other-name"></a>

Dokumente führen Personen unter dem Namen, den sie damals trugen; die
Unterlagen einer Frau aus der Zeit nach ihrer Heirat stehen daher meist
unter ihrem Ehenamen. Hat eine Person mehrere eingetragene Namen (etwa einen
Geburtsnamen und einen Ehenamen oder einen Alias), zeigt das Fenster Externe
Suche jeden als kleines Feld über dem, wonach gesucht wird, beschriftet mit
der Art des Namens. Klicke auf eines, um unter diesem Namen zu suchen; jeder
Link verwendet dann ihn, und Jahre und Ort bleiben gleich.

Angeboten werden nur Namen, die bei der Person eingetragen sind. Um unter
einem Ehenamen zu suchen, füge ihn der Person als weiteren Namen der Art
Ehename hinzu. Ohne das kannst du mit **Bearbeiten** trotzdem für eine
einzelne Suche einen beliebigen Nachnamen tippen.

### Das Fenster Externe Suche <a id="the-external-search-window"></a>

Die Externe Suche öffnet sich in einem schwebenden Fenster, wie
Unterhaltungen und Gramplets, statt in einem Dialog, der die Seite
blockiert. Es bleibt offen, während du dich in der App bewegst, sodass du
die Ereignisse und Quellen der Person im Blick behalten oder eine andere
Person nachschlagen kannst, während du die Seiten durchgehst. Zieh es an
seiner Titelleiste, ändere seine Größe an jeder Kante oder Ecke, und ein
Doppelklick auf den Titel maximiert es. Position und Größe werden
gespeichert.

Es gibt ein Fenster Externe Suche. Ein Klick auf **Externe Suche** auf der
Seite einer anderen Person wechselt es zu dieser Person und beginnt
wieder mit ihren eigenen Angaben. Die Schaltfläche **▾** verkleinert es
zu einem Chip am unteren Bildschirmrand, neben verkleinerten Gramplets
und Unterhaltungen. Klicke auf den Chip, um das Fenster zurückzuholen.

### Vorgeschlagene regionale Seiten <a id="suggested-regional-sites"></a>

Die Hauptliste enthält nur Seiten, die die ganze Welt abdecken.
**Anpassen …** bietet außerdem unter **Vorgeschlagene Seiten** ein paar
regionale an: CompGen (Deutschland), Open Archives (Niederlande und
Belgien) und die Familienanzeigen von Trove (Australien). **Hinzufügen**
setzt eine in die Liste neben deine eigenen Suchmaschinen, und sie dort
zu entfernen macht sie wieder zum Hinzufügen verfügbar.

## Bearbeiten <a id="editing"></a>

![George VI in seinem vollständigen Formular bearbeiten: Angaben öffnen, einen Wikipedia-Weblink hinzufügen und speichern, dann den Verlauf öffnen, dessen neuester Eintrag den hinzugefügten Link zeigt](images/editing.gif)

### Vollständige Bearbeitungsformulare <a id="full-editing-forms"></a>

Die Bearbeiten-Schaltfläche an einem Datensatz öffnet sein vollständiges
Formular, für die eigenen Angaben des Datensatzes (einen Namen, ein Datum,
eine Beschreibung) oder seine Verknüpfungen mit anderen Datensätzen: etwa
genau, wie ein Kind zu seinen Eltern steht.

### Schnelle Verknüpfungen mit „+“ und „−“ <a id="quick-links-with--and-"></a>

Für kleinere, alltägliche Änderungen sind die Schaltflächen „+“ und „−“
eine Abkürzung: eine Fundstelle, ein Foto oder eine Person anhängen, ohne
ein vollständiges Formular zu öffnen, oder eine schon verknüpfte
entfernen. Diese Schaltflächen ändern nur, womit ein Datensatz verknüpft ist, nicht seine
eigenen Angaben.

Das „+“ jedes Abschnitts sitzt direkt neben seiner Überschrift (fahr mit
der Maus darüber, um zu sehen, was es hinzufügt, z. B. „Ein Kind
hinzufügen“), sodass ein Datensatz mit überwiegend leeren Abschnitten
kompakt bleibt. Etiketten erscheinen ebenfalls in der Zeile ihrer
Überschrift, neben ihrem eigenen „+“.

### Einen neuen Datensatz über „+“ anlegen <a id="creating-a-new-record-from-"></a>

Ist das, was du hinzufügen willst, noch nicht im Stammbaum, legt die
Schaltfläche **Erstellen** im „+“-Dialog es an. Bei den Notizen einer
Person klickst du auf „+“ und dann auf **Notiz erstellen**: Ein Dialog
Neue Notiz öffnet sich, und beim Speichern kommt die Notiz zu den Notizen
dieser Person, alles in einem Schritt. Dasselbe funktioniert für
Fundstellen, Ereignisse, Personen (Verbindungen, Kinder, Eltern und
Beteiligte an Ereignissen), Familien, Orte (auch übergeordnete Orte), Quellen,
Aufbewahrungsorte und Etiketten. Bei Etiketten wird, was du ins Suchfeld
getippt hast, zum Namen des neuen Etiketts.

Unter Medien heißt die Schaltfläche **Dateien hochladen**. Die gewählten
Dateien werden hochgeladen und zusammen zum Datensatz hinzugefügt.

Anlegen braucht die Erlaubnis, Datensätze hinzuzufügen, und den aktuellen
zu bearbeiten. Ohne sie bietet „+“ nur schon vorhandene Datensätze an.

Der neue Datensatz wird zuerst gespeichert, dann verknüpft, als zwei
getrennte Änderungen, sodass jede einzeln im Verlauf erscheint und
einzeln rückgängig gemacht werden kann. Schlägt das Verknüpfen fehl, ist
der neue Datensatz trotzdem gespeichert, und eine Meldung sagt das; finde
ihn in seiner Liste und füge ihn mit „+“ hinzu.

### Eine Quelle oder Fundstelle duplizieren <a id="duplicating-a-source-or-citation"></a>

Unterscheiden sich mehrere Quellen nur in ein, zwei Details, etwa
Kirchenbücher desselben Archivs für verschiedene Jahre, öffne eine und
klicke auf **Duplizieren** neben **Bearbeiten**. Ein Formular Neue Quelle
öffnet sich mit allem schon ausgefüllt: Titel, Autor, Aufbewahrungsorte
mit ihren Signaturen, Notizen, Medien und Etiketten. Ändere, was anders
ist (etwa die Jahre im Titel und die Signatur), und speichere. Du kommst
dann direkt zur neuen Quelle.

Fundstellen funktionieren genauso: Eine duplizierte Fundstelle behält
Quelle, Seite, Datum, Vertrauen, Attribute und Etiketten. Ihre Notizen und
Medien beginnen leer, weil die Notiz einer Fundstelle meist die Abschrift
dieser Seite ist und ihr Medium das Bild davon, was zur neuen Seite nicht
passt. Füge Abschrift und Bild der neuen Seite hinzu, oder wähle eine
vorhandene Notiz unter **Zuletzt**, wenn du wirklich eine teilen willst.

Die Kopie bekommt beim Speichern ihre eigene Gramps-ID. Die Notizen und
Medien einer Quelle werden mit der Kopie verknüpft, nicht selbst kopiert,
sodass beide Datensätze dieselbe Notiz teilen. Nichts wird gespeichert,
bevor du auf **Speichern** klickst, und der neue Datensatz lässt sich wie
jede andere Änderung über den Verlauf rückgängig machen. Duplizieren
braucht die Erlaubnis, Datensätze hinzuzufügen.

### Eine Art wählen <a id="choosing-a-type"></a>

Das Feld **Art** eines Ortes, Ereignisses, einer Notiz, eines
Aufbewahrungsortes oder Attributs ist ein Feld zum Wählen oder Eintippen,
mit demselben Auf-und-ab-Pfeil wie andere Auswahllisten. Ein Klick listet
die eingebauten Arten von Gramps (Land, Bundesland, Kreis, Stadt, … bei
einem Ort), dann unter **In diesem Stammbaum verwendet** die eigenen
Arten, die in diesem Stammbaum schon vorkommen. Tippen grenzt die Liste
ein, und alles, was nicht darin steht, wird als neue eigene Art
gespeichert.

Verlässt du das Feld, rastet eine Schreibweise, die sich nur in Groß- und
Kleinschreibung oder Leerzeichen unterscheidet, auf die vorhandene ein,
sodass „kreis“ zu „Kreis“ wird statt zu einer zweiten, fast gleichen
eigenen Art. Die Felder Art auf dem Bestätigungsbildschirm der
Wikidata-Suche funktionieren genauso.

Die Art eines Attributs funktioniert ebenso. Personen, Familien,
Ereignisse und Medien teilen die eingebauten Attributarten von Gramps
(Alter, Ursache, Spitzname, Beruf, …), und **In diesem Stammbaum
verwendet** listet nur die eigenen Arten, die an dieser Art von Datensatz
schon vorkommen. Quellen und Fundstellen haben ihre eigenen Attributarten.

### Ereignisse zu einer Person oder Familie hinzufügen <a id="adding-events-to-a-person-or-family"></a>

Öffne im Dialog **Bearbeiten** einer Person oder Familie die **Angaben**
und scroll zu **Ereignisse**. Klicke auf **+ Neues Ereignis**, um ein
neues anzulegen, etwa einen Abschluss oder einen Beruf, oder durchsuche
das Feld, um ein schon vorhandenes Ereignis zu verknüpfen, etwa eine
Volkszählung, die du mit anderen teilst.

Jedes Ereignis in der Liste hat eine Auswahl **Rolle**, die zeigt, wie
diese Person oder Familie beteiligt war. Ein neues Ereignis beginnt bei
einer Person als **Primär** (es ist ihr eigenes Ereignis) und bei einer
Familie als **Familie**, was du fast immer willst. Ändere es in dieser
Zeile, etwa auf **Zeuge** oder **Informant**, wenn du jemanden mit dem
Ereignis einer anderen Person verknüpfst. Die Rolle lässt sich bei früher
hinzugefügten Ereignissen genauso ändern.

### Ein Datum eintippen <a id="typing-a-date"></a>

Jedes Datumsfeld hat ein Textfeld, in das du das Datum so tippen kannst, wie
du es schreiben würdest. Klicke auf das **(i)** daneben für eine kurze
Erinnerung, was es versteht.

- **Ein Tag, Monat oder Jahr:** `1850`, `Jan 1850`, `12 Jan 1850`,
  `12. Januar 1850`. Die Form `1850-01-12` geht immer.
- **Nur Zahlen,** wie `12/1/1850`, werden im Datumsformat deines Stammbaums
  gelesen (festgelegt in den Einstellungen); prüfe also, ob Tag und Monat so
  herauskamen, wie du es gemeint hast.
- **Unsicher:** `um 1850`, `geschätzt 1850`, `berechnet 1850`.
- **Nur eine Seite:** `vor 1850`, `nach 1850`.
- **Ein Zeitraum:** `zwischen 1840 und 1850` heißt irgendwann in dieser
  Zeit; `von 1840 bis 1850` heißt die ganze Zeit, etwa bei einem Wohnsitz.
- **Ein doppeltes Datum:** `1745/6` ist für ein Datum, das damals als 1745
  gezählt wurde und heute als 1746.
- **Ein anderer Kalender:** füge ihn in Klammern an, wie in
  `12 Jan 1850 (julianisch)`. Hebräische, französische republikanische,
  islamische und persische Daten funktionieren genauso.
- **Vor dem Jahr 1:** `44 v. Chr.`

Die Wörter sind die der Sprache, in der du die App verwendest; auf Deutsch
tippst du also `um 1850`, auf Englisch `about 1850`. Text, der sich nicht als
Datum lesen lässt, etwa `Spring 1850` oder `1850 or 1851`, wird nicht
abgelehnt: Er bleibt genau so, wie du ihn getippt hast, als reines
Textdatum.
Die Schaltfläche **»** neben dem Feld öffnet alle Einzelheiten des Datums,
darunter Kalender, Qualität und einen eigenen Text.

### Ereignisse nach Datum aufgelistet <a id="events-listed-by-date"></a>

Unter **Ereignisse** im Bereich neben einer Person oder Familie stehen
die Ereignisse nach Datum, das früheste zuerst, egal in welcher
Reihenfolge sie hinzugefügt wurden. Eine nach einem Tod hinzugefügte
Taufe erscheint trotzdem davor.

Ein Ereignis ohne Datum bleibt, wo es in der Liste ist, zwischen den
datierten Ereignissen um es herum. Gleiche Daten behalten die Reihenfolge
des Hinzufügens. Das ändert nur die Anzeige der Liste: Die im Stammbaum
gespeicherte Reihenfolge, die Gramps in seinem eigenen Reiter Ereignisse
zeigt, ändert sich nicht.

Unter jedem Ereignis stehen seine Beschreibung und sein Ort, wenn es sie
hat, sodass du mehrere Volkszählungen oder Berufe unterscheiden kannst, ohne
jedes Ereignis zu öffnen. Der Ort ist im
[Ortsformat](Administration-and-Settings.de) des Stammbaums geschrieben, mit dem
Namen, den er zur Zeit des Ereignisses hatte.

Klicke auf die Überschrift **Ereignisse**, um die Liste zu schließen, und
noch einmal, um sie zu öffnen. Die Zahl neben der Überschrift sagt, wie viele
Ereignisse es sind. Die App merkt sich für alle Personen und Familien, ob du
die Liste offen oder geschlossen gelassen hast.

### Verbindungen hinzufügen <a id="adding-associations"></a>

**Verbindungen** verknüpfen eine Person mit jemandem, der nicht zur
Familie gehört, ihr aber wichtig war, etwa einem Paten, einem Lehrer oder
einem Geschäftspartner. Verbindungen stehen im selben Abschnitt **Angaben** des
Dialogs **Bearbeiten** einer Person, unter den Weblinks. Suche die andere
Person oder klicke auf **+ Neue Person**, wenn sie noch nicht im
Stammbaum ist.

Jede Verbindung hat dann ihr eigenes Feld **Beziehung** in ihrer Zeile.
Tipp ein, wie die beiden verbunden sind, etwa „Taufpate“. Es ist freier
Text, und du kannst ihn später genauso ändern.

### Eltern, Partner und Kinder von einer Person aus hinzufügen <a id="adding-parents-partners-and-children-from-a-person"></a>

Auf der Seite einer Person kannst du ihre Familie direkt hinzufügen, ohne
zuerst einen Familiendatensatz anzulegen.

Unter **Eltern** steht bei jemandem, der noch keine Eltern hat, **Einen
Vater hinzufügen** und **Eine Mutter hinzufügen**. Beides lässt dich jemanden
wählen, der schon im Stammbaum ist, oder eine neue Person anlegen (ein neuer
Vater beginnt als männlich, eine neue Mutter als weiblich). Die Familie, die
sie verbindet, wird für dich angelegt, mit dieser Person als Kind. Ist ein
Elternteil schon da, steht der Platz für den anderen daneben und ergänzt
dieselbe Familie. Das **−** neben einem Elternteil nimmt diese Person aus den
Kindern dieser Familie heraus; die Familie und die Eltern bleiben im
Stammbaum. Eine Person, die in mehreren Familien Kind ist (adoptiert, Stief-
oder Pflegekind), zeigt die Eltern jeder Familie, jeweils mit denselben
Möglichkeiten.

Das **+** neben **Familien** bietet:

- **Einen Partner hinzufügen…**: jemand aus dem Stammbaum oder eine neue
  Person. Beide werden zusammen eine neue Familie, als Vater und Mutter nach
  ihrem Geschlecht; der Dialog **Bearbeiten** der Familie kann sie
  vertauschen.
- **Ein Kind hinzufügen…**: jemand aus dem Stammbaum oder eine neue Person.
  **Mit** wählt, zu welchem Partner und damit zu welcher Familie das Kind
  kommt, oder **Noch niemand sonst** für eine neue Familie mit dieser Person
  als bisher einzigem Elternteil.
- **Zu einer vorhandenen Familie hinzufügen…**: wählt einen
  Familiendatensatz, der schon im Stammbaum ist, oder legt einen im
  vollständigen Familieneditor an, so wie Gramps es tut.

Die Kinder jeder Familie stehen darunter.

Jedes davon ist eine einzige Änderung, die du über den **Verlauf** des
Datensatzes rückgängig machen kannst. Legst du zuerst eine neue Person an,
wird diese erst gespeichert und dann hinzugefügt, das sind also zwei
Änderungen.

### Kinder zu einer Familie hinzufügen <a id="adding-children-to-a-family"></a>

Im Dialog **Bearbeiten** einer Familie steht die Liste **Kinder** unter
Vater und Mutter. Suche ein Kind, das schon im Stammbaum ist, oder klicke
auf **+ Neue Person**, um ein neues hinzuzufügen.

Ein Kind wird als leibliches Kind (**Geburt**) beider Eltern hinzugefügt.
Unter dem Namen jedes Kindes stehen die Auswahlen **Vater** und
**Mutter**. Ändere eine davon für ein adoptiertes, Stief-, Pflege- oder
Patenkind, etwa **Geburt** zur Mutter und **Stiefkind** zum Vater.

### Eine Eltern-Kind-Beziehung belegen <a id="citing-a-parent-and-child-relationship"></a>

Eine Fundstelle kann sagen, woher du weißt, dass eine Person Kind einer
Familie ist, und ob leiblich, adoptiert oder anders. In Gramps gehört
dieser Beleg zur Beziehung, nicht zum Kind oder zur Familie.

Klicke auf ein Kind unter **Kinder** auf der Seite einer Familie oder auf
eine Familie unter **Eltern** auf der Seite einer Person. Der untere
Bereich beginnt dann mit der Beziehung selbst, etwa „**Mary Smith** als
Kind von **John Smith & Anne Jones**“, ihrer Art (Geburt, Adoptiert, …) und
**Beziehung bearbeiten**. Fundstellen und Notizen, die die Beziehung schon
hat, stehen darunter; eine Beziehung ohne solche braucht nur eine Zeile.

**Beziehung bearbeiten** oder die 🔗-Schaltfläche in der Zeile öffnet den
Dialog, der unter [Eine Beziehung bearbeiten](#editing-a-relationship)
beschrieben ist. Dort legst du die Art fest und fügst Fundstellen und
Notizen hinzu oder entfernst sie. Das Speichern ändert die Familie, lässt
sich also über deren Verlauf rückgängig machen.

### Eine Beziehung bearbeiten <a id="editing-a-relationship"></a>

Eine Beziehung (ein Kind in einer Familie, die Rolle einer Person bei einem
Ereignis, eine Verbindung, eine Person auf einem Foto) wird in einem
einzigen Dialog bearbeitet: Öffne ihn mit **Beziehung bearbeiten** im unteren
Bereich oder mit der 🔗-Schaltfläche in der Zeile.

Oben stehen die eigenen Felder der Beziehung: Geburt oder Adoptiert für jeden
Elternteil, die Rolle bei einem Ereignis, die Beschreibung einer Verbindung
oder der Bereich eines Fotos. Darunter folgen **Fundstellen für diese
Beziehung** und **Notizen zu dieser Beziehung** und bei Ereignissen und Fotos
die **Attribute** der Beziehung. Mit **+** fügst du eine vorhandene
Fundstelle oder Notiz hinzu, legst eine neue an oder fügst eine Fundstelle
ein, und mit **−** nimmst du eine weg.

Nichts wird gespeichert, bis du auf **Speichern** klickst; dann wird alles
Geänderte zusammen gespeichert, als eine einzige Änderung, die sich über den
Verlauf des Datensatzes rückgängig machen lässt. Eine Fundstelle oder Notiz,
die du aus dem Dialog heraus anlegst, ist ein eigener Datensatz und wird
gespeichert, sobald du sie speicherst; nur das Hinzufügen zur Beziehung
wartet auf **Speichern**. **Abbrechen** fragt nach, bevor Änderungen
verworfen werden.

### Eine Verbindung belegen <a id="citing-an-association"></a>

Verbindungen funktionieren genauso. Klicke auf eine Person unter
**Verbindungen** oder, auf der Seite der anderen Person, auf die Person
unter **Verwiesen von**. Der untere Bereich beginnt mit „Verbindung von
**Jane Doe** mit **John Doe**“, der Beschreibung der Verbindung und den
Fundstellen und Notizen, die sie hat. **Beziehung bearbeiten** ändert die
Beschreibung und ihre Fundstellen und Notizen (siehe
[Eine Beziehung bearbeiten](#editing-a-relationship)). Änderungen werden bei
der Person gespeichert, die die Verbindung hat, und lassen sich über ihren
Verlauf rückgängig machen.

### Die Rolle einer Person bei einem Ereignis <a id="a-persons-part-in-an-event"></a>

Jede Person oder Familie in einem Ereignis hat eine Rolle, etwa **Zeuge**
oder **Taufpate**, und kann eigene Fundstellen, Notizen und Attribute
haben. Ein Taufeintrag kann etwa als Beleg dafür zitiert werden, dass
jemand dort Pate war. Ein häufiges Attribut ist das **Alter** der Person
beim Ereignis, das GEDCOM-Importe oft mitbringen. Diese gehören zur Rolle
dieser Person beim Ereignis, nicht zur Person oder zum Ereignis.

Klicke auf ein Ereignis unter **Ereignisse** auf der Seite einer Person
oder Familie oder auf eine Person oder Familie unter **Beteiligte** auf
der Seite eines Ereignisses. Der untere Bereich beginnt mit „Rolle von
**Mary Smith** bei **Taufe: 1890**“ und der Rolle selbst. Fundstellen,
Notizen und Attribute dieser Rolle stehen darunter; die meisten haben keine,
dann folgt gleich das Ereignis selbst.

**Beziehung bearbeiten** oder die 🔗-Schaltfläche in der Zeile öffnet die
Rolle zusammen mit ihren Fundstellen, Notizen und Attributen (siehe
[Eine Beziehung bearbeiten](#editing-a-relationship)).

Änderungen werden bei der Person oder Familie gespeichert und lassen sich
über ihren Verlauf rückgängig machen.

### Kinder ordnen <a id="putting-children-in-order"></a>

Die Kinder einer Familie werden in der aufgeführten Reihenfolge
gespeichert, meist das älteste zuerst. Neue Kinder kommen ans Ende, also
muss ein später hinzugefügtes Kind vielleicht verschoben werden. Zieh auf
der Seite einer Familie unter **Kinder** im Bereich daneben ein Kind am
Griff (⋮⋮) links in seiner Zeile und lass es an seinem Platz los. Jede
Verschiebung wird sofort gespeichert und lässt sich über den Verlauf der
Familie rückgängig machen.

Der Dialog **Bearbeiten** der Familie hat dieselben Griffe in seiner
Liste **Kinder**; dort wird die neue Reihenfolge beim **Speichern**
behalten. Ein Kind behält beim Verschieben seine Beziehungen zu **Vater**
und **Mutter**.

### Durch Ziehen umordnen <a id="dragging-to-reorder"></a>

Listen, deren Reihenfolge zählt (Fotos und Notizen eines Datensatzes, die
Kinder einer Familie, die übergeordneten Orte eines Ortes, die
Aufbewahrungsorte einer Quelle, dieselben Listen in
den Bearbeitungsdialogen, Notizen und Fundstellen eines Datensatzes in
seinem Bearbeitungsdialog sowie die Folien einer Geschichte und die Fotos
jeder Folie), zeigen links in jeder Zeile einen Griff (⋮⋮), wenn du
bearbeiten darfst und es mehr als eine Zeile gibt. Zieh den Griff nach
oben oder unten und lass die Zeile dort los, wo sie hingehört; der Rest
der Zeile funktioniert wie vorher, ein Klick auf einen Namen öffnet ihn
also weiterhin.

Das funktioniert auch mit dem Finger auf Telefon oder Tablet. Mit der
Tastatur gehst du mit Tab zu einem Griff, nimmst die Zeile mit der
Leertaste auf, bewegst sie mit den Pfeiltasten und legst sie mit der
Leertaste wieder ab (Escape setzt sie zurück).

Im Bereich neben einem Datensatz wird die neue Reihenfolge gespeichert,
sobald du loslässt, als eine Änderung, die du über den Verlauf des
Datensatzes rückgängig machen kannst. Hat jemand anderes die Liste
inzwischen geändert, springt die Zeile zurück, und du wirst gebeten, neu
zu laden.

### Notizen und Fundstellen ordnen <a id="ordering-notes-and-citations"></a>

Die **Notizen** und **Fundstellen** eines Datensatzes werden in der
aufgeführten Reihenfolge gespeichert, in der die Berichte und Exporte von
Gramps sie drucken. Zieh in jedem Bearbeitungsdialog (einer Person,
Familie, eines Ereignisses, Ortes und so weiter) eine Notiz oder
Fundstelle an ihrem Griff (⋮⋮), um sie zu verschieben. Die neue
Reihenfolge wird beim **Speichern** behalten.

Notizen lassen sich auch im Bereich neben einem Datensatz umordnen, unter
**Notizen**, **Diskussionen** und **Geschichten**. Jede Liste wird für
sich umgeordnet, und jede Verschiebung wird gespeichert, sobald du
loslässt, wie dort bei Kindern und Medien. Fundstellen lassen sich im
Bereich nicht umordnen, weil er sie nach Quelle gruppiert und auch
Fundstellen von den Ereignissen und Namen des Datensatzes zeigt, sodass
die Liste dort nicht in der gespeicherten Reihenfolge ist.

Ein Feld **Etiketten** hat keine Griffe: Die Etiketten eines Datensatzes
stehen immer in der Etikettenreihenfolge (siehe unten).

### Etiketten ordnen <a id="ordering-tags"></a>

Hat ein Datensatz mehrere Etiketten, gewinnt das, das in der
Etikettenliste weiter oben steht, etwa für die Farbe des Datensatzes in
Diagrammen. Im Dialog **Bearbeiten** eines Etiketts listet **Rangfolge**
unter **Angaben** jedes Etikett in dieser Reihenfolge, mit dem bearbeiteten
Etikett hervorgehoben. Zieh es an seinem Griff (⋮⋮) nach oben oder unten
an seinen Platz und dann **Speichern**.

Jede Zeile zeigt die Nummer des Etiketts (die „Priorität“ von Gramps; 0
ist oben). Mehrere Etiketten können dieselbe Nummer haben; dann stehen sie
nach Name geordnet. Sobald du ein Etikett verschiebst, wird jedes
Etikett in der neuen Reihenfolge mit 0, 1, 2, … neu nummeriert, und eine
Zeile, deren Nummer sich ändert, zeigt alte und neue Nummer, etwa
„5 → 1“. So nummeriert auch der Dialog Etiketten organisieren von Gramps
sie neu.

Das Etikett und jedes neu nummerierte Etikett werden zusammen als eine
Änderung gespeichert, „Reorder tags“, die sich in einem Schritt über den
Verlauf rückgängig machen lässt. Hat jemand anderes inzwischen eines
dieser Etiketten geändert, wird nichts gespeichert, und du wirst gebeten,
es erneut zu versuchen. Nur Name oder Farbe eines Etiketts zu ändern,
ohne es zu verschieben, lässt die anderen Etiketten in Ruhe. Ein neues
Etikett kommt ans Ende der Liste, außer du verschiebst es. Nur Bearbeiter
können die Reihenfolge ändern.

## Was heute vollständig bearbeitbar ist <a id="whats-fully-editable-today"></a>

Datensätze für **Personen** und **Familien** sind am vollständigsten, mit
einer nennenswerten Ausnahme: HLT-Verordnungen sind ganz schreibgeschützt,
ohne Bearbeiten, Hinzufügen oder Lösen.

### Ort <a id="place"></a>

Jedes Feld eines Ortes lässt sich bearbeiten, im vollständigen
Orts-Editor wie im kleineren, der sich aus dem Feld Ort eines Ereignisses
öffnet.

#### Übergeordnete Orte aus Wikidata <a id="enclosing-places-from-wikidata"></a>

Die übergeordnete Hierarchie eines Ortes lässt sich mit einer
Wikidata-Suche ausfüllen: nach Namen suchen, einen Treffer bestätigen, und
die Kette Stadt/Kreis/Land/Staat wird angelegt oder verknüpft, jede Ebene
mit eigenen Koordinaten. Für eine datierte Geschichte (ein Ort, der von
einem Bezirk in einen anderen wechselte) siehe den nächsten Abschnitt. Du
kannst die Hierarchie auch von Hand bearbeiten.

#### Datierte Geschichte aus GOV <a id="dated-history-from-gov"></a>

Für Orte in Mitteleuropa holt **In GOV nachschlagen …** (neben **Auf
Wikidata nachschlagen …** im Editor eines gespeicherten Ortes) die
Geschichte des Ortes aus dem GOV, dem Geschichtlichen Orts-Verzeichnis
des Vereins für Computergenealogie: wie er wann hieß und in welchen
Kreisen, Provinzen und Ländern er lag, mit den Daten. Ohlau etwa lag bis
zum 30. September 1932 im Kreis Ohlau, ein Jahr lang im Kreis Brieg und
dann wieder im Kreis Ohlau.

Suche nach Namen oder füge einen GOV-Link oder eine GOV-Kennung ein. Ist
der Ort schon mit GOV oder Wikidata verknüpft, steht sein GOV-Eintrag an
erster Stelle. Städte und Kreise stehen vor Kirchen- und
Gerichtseinträgen, und Orte nahe dem bearbeiteten kommen zuerst, jeweils
mit der Entfernung. Wählst du einen, wird seine Geschichte aus dem GOV
gelesen (bei einem typischen Ort ein paar Sekunden).

Dann siehst du jeden Ort, den das GOV über diesem hat, den höchsten
zuerst, jeweils mit seinen anderen Namen und den Jahren, in denen er zu
den anderen gehörte. Orte, die schon in deinem Stammbaum sind, sind
markiert; ein Ort, der nur über seinen Namen zugeordnet wurde, ist ein
**Möglicher Treffer**, den du ablehnen kannst. **Weglassen** lässt einen
Ort weg, den du nicht behalten willst, und verbindet die Orte um ihn
herum direkt, für die Jahre, in denen beide Verbindungen galten. Städte,
Dörfer und die Kreise, Provinzen und Länder, in denen sie lagen, sind
immer dabei; Kirchspiele, Gerichtsbezirke und Standesämter lassen sich
mit den Kästchen hinzufügen. Übersetzungen der Namen großer Orte
(Deutschland auf Dänisch oder Russisch) bleiben weg, aber Namen in den
Sprachen deiner Ortsformate, in den eigenen Sprachen der Gegend und jeder
Name mit Daten bleiben.

**Zum Stammbaum hinzufügen** fügt die neuen Orte mit ihren datierten
Verbindungen, anderen Namen, Koordinaten und einem Link zu ihrer GOV-Seite
als eine Änderung hinzu. Orte, die schon in deinem Stammbaum sind,
bekommen nur, was ihnen fehlt: Nichts Vorhandenes wird geändert oder
entfernt, und eine undatierte Verbindung zum selben Ort bekommt die Daten
aus dem GOV. Der bearbeitete Ort bekommt seine Ergänzungen im Editor, zum
Speichern oder Abbrechen wie üblich. Eine Meldung mit **Rückgängig
machen** nimmt die ganze Änderung zurück, ebenso ihr Eintrag im
**Verlauf**.

Das GOV stellt seine Daten unter der
[Lizenz CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
bereit. Jeder Ort, zu dem es etwas hinzufügt, bekommt eine Fundstelle
einer Quelle „GOV – Geschichtliches Orts-Verzeichnis“, deren Notiz die
Lizenz nennt. Gibst du diese Daten weiter, nenne das GOV und behalte
diese Lizenz bei.

#### Übergeordnete Orte von Hand bearbeiten <a id="editing-enclosing-places-by-hand"></a>

Die Liste **Übergeordnete Orte** eines Ortes in der Seitenleiste lässt
sich direkt bearbeiten. Klicke auf **+** und wähle einen Ort. Hat der Ort
schon einen übergeordneten Ort, wählst du, wohin der neue kommt:
**Zwischen diesem Ort und …**, was eine Ebene hinzufügt (eine Stadt in
einem Land wird zu einer Stadt in einem Kreis in diesem Land, wobei der
Kreis für dich in das Land gesetzt wird), oder **Als weiteren
übergeordneten Ort** neben den vorhandenen.

Jede Zeile hat ihr eigenes **−** zum Entfernen, das den übergeordneten
Ort selbst nicht löscht. Ein Ort ohne übergeordnete Orte wird ein Ort der
obersten Ebene. Die Schaltfläche **📅** legt fest, wann dieser Ort in
jenem lag („von 1820 bis 1850“), für Orte, deren Grenzen sich mit der
Zeit änderten. Gibt es mehrere, zieh sie an ihren Griffen (⋮⋮), um sie
umzuordnen. Titel verwenden den ersten, dessen Datum passt, und ein
undatierter passt immer.

Ein Ort kann nicht in sich selbst oder in einen Ort gesetzt werden, der
schon in ihm liegt. Folgte der Titel eines Ortes noch seinem Namen und
seiner Hierarchie, wird er für die neue Hierarchie neu gebildet. Ein
selbst eingetippter Titel bleibt. Weiter unten liegende Orte, deren Titel
aus der Hierarchie gebildet wurden, werden ebenfalls aktualisiert (siehe
[Titel in einem umbenannten Ort](#titles-inside-a-renamed-place)).

#### Ortshierarchie <a id="place-hierarchy"></a>

Liegt ein Ort mehr als eine Ebene tief, zeigt die Seitenleiste über der
Liste **Übergeordnete Orte** einen Baum **Ortshierarchie**. Er geht vom
Ort der obersten Ebene hinunter zu diesem, pro Ebene eine Stufe
eingerückt, mit der Art jeder Ebene neben ihrem Namen, sodass du eine
ganze Kette wie Staat, Land, Kreis, Stadt auf einen Blick prüfen kannst.

Klicke auf eine Ebene, um diesen Ort zu öffnen, sodass du dich Klick für
Klick die Hierarchie hinaufbewegen kannst. Der Baum folgt auf jeder Ebene
dem ersten übergeordneten Ort. Ein Ort mit mehr als einem übergeordneten
Ort zeigt hier nur diesen ersten Zweig, und die vollständige Liste bleibt
unten unter **Übergeordnete Orte**.

#### Orte als Hierarchie <a id="places-as-a-hierarchy"></a>

Die Ortsliste lässt sich auch als Hierarchie zeigen, wie Ordner in einem
Dateimanager. Wechsle mit den Schaltflächen oben rechts in der Liste:
**Als Hierarchie zeigen** oder **Als Liste zeigen**. Die Liste ist
weiterhin der Standard, und deine Wahl merkt sich dieser Browser.

Ein Ort, in dem andere Orte liegen, erscheint als Ordner. Der Baum links
beginnt bei den Orten der obersten Ebene (etwa Staaten, dann Länder und
Kreise) und listet jeden Ort: zuerst die einzelnen Orte, jeder mit einer
Nadel, dann die Ordner. Die Kacheln stehen in derselben Reihenfolge.
Klicke auf einen Ordner, um ihn zu öffnen, oder auf einen einzelnen Ort,
um ihn zwischen den Orten neben ihm zu sehen. Eine Ebene mit sehr vielen
einzelnen Orten listet die ersten 200 und eine Zeile „weitere Orte“, die
den Ordner öffnet. Zieh die Linie zwischen Baum und Kacheln, um den Baum
breiter oder schmaler zu machen, und ein Doppelklick stellt sie zurück.
Im Ordner kommt zuerst der Ort selbst, markiert mit „Dieser Ort“, dann die
Orte darin. Orte mit eigenen Orten sind wieder Ordner, die übrigen sind
Kacheln mit einer kleinen Karte, wo jeder liegt (wenn er Koordinaten
hat). Die Brotkrümel darüber führen wieder hinauf.

Ein Klick auf die Kachel eines Ortes zeigt ihn in der Seitenleiste, wie
ein Klick auf eine Zeile in der Liste. Einen Ordner zu öffnen zeigt
diesen Ort dort ebenfalls.

Um mehrere Orte zu wählen, etwa zwei zum Zusammenführen, halte Strg (Cmd
auf dem Mac) und klicke auf jeden. Das funktioniert auch bei Ordnern, in
den Kacheln wie im Baum: Mit gehaltener Strg-Taste kommt ein Ordner zur
Auswahl hinzu, statt sich zu öffnen. Umschalt-Klick wählt eine Folge von
Kacheln, wie in der Liste.

Ein Ort in mehr als einem Ort (eine Stadt bis 1850 in einem Kreis und
danach in einem anderen) steht unter jedem davon, mit den Daten dieser
Verbindung unter seinem Namen.

Eine Suche behält die Hierarchie: Die passenden Orte erscheinen in den
Orten, in denen sie liegen, und der Baum öffnet sich bis zu ihnen.
Übergeordnete Orte, die nicht passen, sind abgeblendet, da sie nur zeigen,
wo die Treffer liegen. Leere die Suche, um wieder jeden Ort zu sehen.

Ist ein Ort in einem Ort gespeichert, der in ihm liegt (eine Schleife),
steht er auf der obersten Ebene, markiert mit „In einer Schleife“, damit
du ihn finden und seine übergeordneten Orte korrigieren kannst. Liegen
die meisten deiner Orte noch in keinem anderen Ort, sagt der Baum das.
Übergeordnete Orte von Hand oder mit der Wikidata-Suche hinzuzufügen baut
den Baum auf.

Hat der geöffnete Ort Orte mit Koordinaten in sich, zeigt eine Karte über
den Kacheln eine Nadel für jeden (siehe
[Karten](Maps.de#a-map-of-the-places-inside-a-place)).

#### Orte, wie sie in einem Jahr waren <a id="places-as-they-were-in-a-year"></a>

Orte bekommen neue Namen und wechseln in andere Kreise und Länder. Der
Schieberegler über den Kacheln zeigt die Hierarchie, wie sie war: Zieh
ihn, oder schalte daneben **Zeitraum wählen** ein. Liegen beide Enden
zusammen, zeigt er ein Jahr („1900“); zieh sie auseinander für eine
Spanne von Jahren („1900–1950“). Die Hierarchie ändert sich, wenn du den
Regler loslässt oder ihn mit den Pfeiltasten bewegst. Schalte **Zeitraum
wählen** aus, um wieder jeden Ort zu jedem Datum zu sehen.

Jeder Ort steht dann nur in den Orten, in denen er in diesen Jahren lag,
und heißt so, wie er damals hieß. Die Stadt Ohlau, bis 1945 in Preußen,
und Oława, ab 1945 in Polen, steht 1900 unter Preußen, 1960 unter Polen
und für 1900–1950 unter beiden. Über eine Spanne zeigt ein Ort den Namen,
den er an ihrem Ende hatte, mit seinen anderen Namen aus diesen Jahren
grau dahinter: „Oława (Ohlau)“. Hatte ein Ort Namen in mehreren Sprachen,
verwendet er die Sprache des in den Einstellungen gewählten Ortsformats,
wie Ortstitel. Leg dafür die Sprache jedes Namens im Orts-Editor fest.

Namen und übergeordnete Orte ohne Datum zählen immer. „Vor 1945“ und „ab
1945“ reichen ohne Grenze zurück oder voraus; ein Jahr allein („1945“)
umfasst das ganze Jahr. Ein Name mit „um 1850“ (oder geschätzt) zählt für
die Jahre zu beiden Seiten, die unter **Reichweite von „um“-Daten** in
den Einstellungen stehen: standardmäßig 50, wie in Gramps, also 1800 bis
1900. Verkleinere sie dort, wenn deine „um“-Daten genauer sind.

Orte mit einer Lücke in diesen Jahren werden außerdem oben in einem
Ordner gesammelt, **Name oder übergeordneter Ort fehlt in 1900**: ein
Ort ohne Namen für diese Jahre (Gramps würde „?“ in seinen Titel
schreiben) oder einer, der in anderen Orten liegt, damals aber in keinem
davon. Jede Kachel sagt, was zutrifft. So findest du schnell ein
fehlendes oder vertipptes Datum.

Manche datieren einen übergeordneten Ort absichtlich auf „1. Januar 1“,
sodass er nie zu einem echten Datum passt und aus dem Titel des Ortes
herausbleibt, wie in Gramps: Harvard unter Cambridge, aber nur „Harvard“
betitelt, oder die Ozeane unter einem Ort „Ozeane“ gesammelt. Jedes
solche Datum im Jahr 1 oder früher gilt hier als immer wirksam: Der Ort
bleibt für jedes Jahr in diesem Ort, zählt nicht als Lücke und dehnt den
Regler nicht bis zum Jahr 1 aus. Sein Titel lässt diesen Ort trotzdem
weg. Zum Gruppieren von Orten (statt einen Ort aus einem Titel
herauszuhalten) erledigt ein [Etikett-Ordner](#tag-folders) dasselbe ohne
erfundenen Ort oder erfundenes Datum.

Solange **Zeitraum wählen** eingeschaltet ist, verzeichnet das
Verschieben eines Ortes eine Grenzänderung ab einem Datum (siehe
[Eine Grenzänderung verzeichnen](#recording-a-boundary-change)). **Neuer
Ort hier** ist dann aus. Die Jahre des Reglers werden gespeichert, wie der
geöffnete Ordner.

#### Orte in der Hierarchie verschieben <a id="moving-places-in-the-hierarchy"></a>

Zieh Orte, um sie zu verschieben: Wähle eine oder mehrere Kacheln
(Strg/Cmd-Klick) und zieh sie auf die Kachel eines anderen Ortes (einen
Ordner oder einen einzelnen Ort, der dann zum Ordner wird), auf einen Ort
im Baum links oder auf einen Ort in den Brotkrümeln über den Kacheln.
Lass sie auf **Orte** los, um sie zu Orten der obersten Ebene zu machen.
Halte den Zeiger einen Moment über einen geschlossenen Ort im Baum, und er
öffnet sich, sodass du tiefer ablegen kannst.

Verschieben ändert den übergeordneten Ort jedes Ortes: Der, in dem er
angezeigt wurde, wird durch den ersetzt, auf den du ihn gezogen hast,
wobei die Daten dieser Verbindung bleiben. Orte, in denen er außerdem
liegt, bleiben, wie sie sind. Halte beim Loslassen Strg (Cmd auf dem Mac),
um ihn zu lassen, wo er ist, und den neuen Ort stattdessen als weiteren
übergeordneten Ort hinzuzufügen.

**In Ort verschieben …** über den Kacheln tut dasselbe ohne Ziehen: Wähle
den Ort über eine Suche, oder wähle die oberste Ebene. **Neuer Ort hier**
öffnet den Editor für einen neuen Ort, der schon im geöffneten Ort liegt.

Eine Verschiebung ist eine Änderung, egal wie viele Orte du verschiebst,
mit **Rückgängig machen** gleich danach. Ein Ort kann nicht in sich selbst
oder in einen Ort verschoben werden, der in ihm liegt.

Titel folgen der Verschiebung. Ein verschobener Ort, dessen Titel aus der
Hierarchie gebildet, leer oder nur sein Name war, bekommt einen aus seinem
neuen Ort gebildeten Titel, außer sein Name nennt seine Orte schon, wie
oft bei importierten Namen („17 Bruton St., London, England“); der
bleibt, statt doppelt zu erscheinen. Unterhalb der verschobenen Orte
werden aus der Hierarchie gebildete Titel ebenfalls neu gebildet
(verschiebst du einen Kreis, nennen die Titel seiner Städte das neue
Land); ein selbst eingetippter, leerer oder nur aus dem Namen bestehender
Titel bleibt dort unverändert. Die Meldung sagt, wie viele Titel darunter
aktualisiert wurden, und Rückgängig machen stellt auch sie zurück.
Verschieben braucht die Rechte eines Bearbeiters oder höher. Du kannst
auch in der Liste **Übergeordnete Orte** in der Seitenleiste ändern, wo
ein Ort hingehört.

#### Etikett-Ordner <a id="tag-folders"></a>

Manche Gruppen von Orten sind keine Geografie: die Ozeane, Orte, die es
nicht mehr gibt, die Orte einer Namensstudie, noch zu prüfende Orte. Um
sie ohne erfundenen Ort „Ozeane“ beisammenzuhalten, verwende ein Etikett,
dessen Name mit **Places:** beginnt („Places: Ozeane“; das Wort
„Places:“ bleibt in jeder Sprache englisch). Jedes solche Etikett ist ein
Ordner oben in der Hierarchie, benannt nach dem Rest des Etiketts
(„Ozeane“), mit jedem Ort, der dieses Etikett trägt. Leg das Etikett in
der Seitenleiste eines Ortes an (**Etiketten**, dann **+**) oder in der
Etikettenliste.

Zieh Orte auf einen Etikett-Ordner, um ihnen sein Etikett zu geben. Das
nimmt sie nicht aus den Orten, in denen sie liegen: Ein Ort in einem Kreis
und im Ordner „Zu prüfen“ steht in beiden. Zieh einen Ort aus einem
Etikett-Ordner (auf einen Ort oder auf **Orte**), um das Etikett
abzunehmen, und **Neuer Ort hier** in einem Etikett-Ordner legt einen Ort
mit diesem Etikett an. Jedes davon ist eine Änderung mit **Rückgängig
machen**.

Ein Etikett-Ordner gilt zu jedem Datum, bleibt also, wenn **Zeitraum
wählen** eingeschaltet ist, aber darin zu sein zählt nicht als Liegen in
einem Ort: Ein Ort in einem Etikett-Ordner, der in diesen Jahren in keinem
Ort liegt, wird trotzdem als einer ohne aufgeführt. Etiketten ändern nie
den Titel eines Ortes. In Gramps Desktop sind dieselben Etiketten da, um
die Ortsansicht danach zu filtern.

#### Eine Grenzänderung verzeichnen <a id="recording-a-boundary-change"></a>

Grenzen verschieben sich: Holland teilte sich 1840 in Nord- und
Südholland, ein Kreis zerfällt in mehrere, Greater London nahm 1965 Teile
von Middlesex, Kent, Surrey und Essex auf. Der übergeordnete Ort jeder
Stadt ändert sich an einem Datum, und bisher war jede Stadt einzeln zu
bearbeiten der einzige Weg, das zu verzeichnen.

Eine Verschiebung mit Datum erledigt das für viele Orte auf einmal.
Schalte **Zeitraum wählen** ein, öffne den alten Ort, wähle die Städte,
die wechselten (Strg/Cmd-Klick oder Strg/Cmd+A für alle), und zieh sie
auf ihren neuen Ort. **Ab wann?** fragt nach dem Datum, beginnend beim
ersten Jahr des Reglers; tipp einen Monat oder Tag, wenn du ihn kennst
(„1. April 1840“). Ab diesem Datum liegen die Städte im neuen Ort, und
ihre Verbindung zum alten endet am Tag davor. **In Ort verschieben …** hat
dasselbe Feld **Ab**, und bei ausgeschaltetem Zeitraum ist es freiwillig.

Wie die alte Verbindung endet, hängt von ihrem Datum ab. Eine undatierte
Verbindung wird zu „bis 31. März 1840“, und „ab 1600“ wird zu „von 1600
bis 31. März 1840“. Eine Verbindung mit einem „um“-, „vor“-, Einzel- oder
Bereichsdatum lässt sich nicht sauber kürzen, also wird dieser Ort gar
nicht geändert: Die Meldung sagt, wie viele so blieben, und sie bleiben
ausgewählt, damit du jeden öffnen kannst. Eine Verbindung mit „1. Januar
1“ endet nie.

Kommen die Orte aus einem [Etikett-Ordner](#tag-folders) oder dem Ordner
**fehlt** statt aus ihrem alten Ort, endet die Verbindung zu einem Ort
derselben Art wie der neue: Kreis für Kreis, Provinz für Provinz.
Kirchliche, gerichtliche und andere Hierarchien einer anderen Art bleiben
unberührt. Eine Stadt, die damals in keinem Ort dieser Art lag, wird
einfach hinzugefügt, und die Meldung zählt auch diese.

So werden Etikett-Ordner zum Weg, die Orte einer grenzüberschreitenden
Änderung zu sammeln. Gib den Städten das Etikett „Places: Nach Greater
London“, wenn du sie findest; bist du bereit, öffne diesen Ordner, wähle
alle und zieh sie mit dem Datum auf Greater London. Die Städte verlassen den
Ordner, da das Herausziehen aus einem Etikett-Ordner sein Etikett
abnimmt.

Strg (Cmd auf dem Mac) beim Loslassen fügt den neuen Ort ab diesem Datum
hinzu und beendet nichts. Loslassen auf **Orte** beendet die Verbindung
zum alten Ort, ohne eine hinzuzufügen. Jede Grenzänderung ist eine
Änderung mit **Rückgängig machen**, und Titel, die der Hierarchie folgen,
werden wie bei jeder Verschiebung aktualisiert.

#### Ortsarten <a id="place-types"></a>

Die Art jeder Ebene wird ebenfalls aus Wikidata erraten, anhand einer
Tabelle mit etwa 2700 Klassen von Verwaltungseinheiten und Siedlungen in
den meisten Ländern (nicht nur dem US-typischen Stadt/Kreis/Bundesstaat/
Land). Eine unbekannte Klasse lässt die Art auf dem Bestätigungsbildschirm
leer, damit du sie selbst wählst oder eintippst.

#### Titel nachgeschlagener Orte <a id="titles-for-looked-up-places"></a>

Jede Ebene, die die Suche anlegt, bekommt einen eigenen Namen und einen
Titel im aktiven Ortsformat des Stammbaums. Wie Namen, Titel und ihre
Sprachen gewählt werden, steht unter
[Karten](Maps.de#names-and-titles-from-wikidata).

#### Durchsuchbare Ortstitel <a id="place-titles-you-can-search"></a>

Ein Ort hat sowohl einen **Namen** („Indianapolis“) als auch einen
gespeicherten **Titel** („Indianapolis, Marion County, Indiana, United
States“). Der Orts-Editor zeigt beide. Die Ortstabelle zeigt den
gespeicherten Titel, und ihr Suchfeld durchsucht ihn, sodass eine Suche
nach „Marion“ jeden Ort findet, dessen Titel Marion County nennt, und die
Liste zeigt, warum jeder passte.

Weicht der Titel von dem ab, den das aktive Ortsformat (siehe
**Einstellungen**) aus dem Namen und den übergeordneten Orten bilden
würde, erscheinen unter dem Feld Titel zwei Möglichkeiten: **Dein
Titel:** und **Aus dem Namen und den übergeordneten Orten:**, jede mit
ihrem vollen Text. Wähle eine davon, und wechsle zurück, wenn du es dir
vor dem Speichern anders überlegst. Das kommt vor, nachdem eine
Wikidata-Suche einem Ort mit Titel übergeordnete Orte hinzugefügt hat,
nachdem ein Ort in einen anderen übergeordneten Ort verschoben wurde, bei
einem Titel, der älter ist als die Hierarchie des Ortes, oder bei einem
ganz ohne Titel gespeicherten Ort (**Dein Titel:** sagt das dann, und die
Ortsliste zeigt nur seinen Namen). Die Auswahl erscheint, sobald die
übergeordneten Orte geladen sind, und gar nicht, wenn beide Titel schon
übereinstimmen.

Einen neuen Namen zu tippen bildet den Titel für dich neu, solange der
Titel noch dem Namen folgte: leer, der bloße Name oder ein gebildeter
Titel. Ein selbst eingetippter Titel bleibt. Der Name selbst bleibt nur
der eigene Name des Ortes, sodass automatische Titel anderswo die
übergeordneten Orte nicht wiederholen.

Um vielen Orten auf einmal ihre gebildeten Titel zu geben, wähle sie in
der Ortsliste aus und verwende **Titel** (siehe
[Viele Ortstitel neu bilden](#rebuilding-many-place-titles)).

#### Titel in einem umbenannten Ort <a id="titles-inside-a-renamed-place"></a>

Einen Ort umzubenennen ändert die Titel der Orte darin: Benenne „Illinois
Territory“ in „Illinois“ um, und „Springfield, Sangamon County, Illinois
Territory“ ist veraltet. Beim Speichern der Umbenennung bekommen Orte
darin, deren gespeicherter Titel aus Name und Hierarchie gebildet war, den
neuen gebildeten Titel. Art, alternative Namen oder übergeordnete Orte
eines Ortes zu ändern, tut dasselbe.

Selbst eingetippte Titel, leere Titel und Titel, die nur der Name des
Ortes sind, bleiben. Eine Meldung sagt, wie viele Titel aktualisiert
wurden, mit **Rückgängig machen**, das nur diese Titel zurückstellt; die
Umbenennung selbst bleibt und lässt sich über den **Verlauf** des Ortes
rückgängig machen. Das braucht die Rechte eines Bearbeiters oder höher.
Laden beim Speichern noch Orte, bleiben die Titel darin, wie sie waren.

#### Alternative Namen <a id="alternate-names"></a>

Die **Angaben** eines Ortes listen seine **Alternativen Namen**, die du
hinzufügen, bearbeiten und entfernen kannst. Jeder hat einen Namen, eine
Sprache (etwa `de`, `fr` oder `la`, oder leer) und ein freiwilliges Datum,
wann der Name galt, z. B. ein älterer Name und seine Zeit. Jeder Name
steht in einem eigenen Kasten mit seiner Sprache und seinem Datum, sodass
klar ist, welches Datum zu welchem Namen gehört. Der Detailbereich listet
sie unter **Auch bekannt als**, und sie werden für die Suche behalten.

Orte zusammenzuführen und **Den Namen … durch … ersetzen** bei Wikidata
fügen alternative Namen für dich hinzu: Ein Zusammenführen behält die
Namen des wegfallenden Ortes, und ein ersetzter Name bleibt als
alternativer erhalten. Das kann fast doppelte Namen hinterlassen, etwa
„Indianapolis“ in zwei Sprachen oder alte volle Titel als Namen wie
„Indianapolis, Marion Co., IN“, die du hier entfernen kannst.

Ein Titel verwendet zuerst den Hauptnamen, dann diese der Reihe nach: den
ersten, der zum Datum gilt, in der Sprache des Ortsformats. Wann ein
alternativer Name statt des Hauptnamens in Titeln landet, steht unten.

#### Sprachen der Ortsnamen korrigieren <a id="fixing-place-name-languages"></a>

Ein Titel verwendet für jeden Ort dessen ersten Namen in der Sprache des
Ortsformats, wie Gramps Desktop, beginnend mit dem Hauptnamen. Ein Ort,
dessen Hauptname eine andere Sprache hat als einer seiner alternativen
Namen, zeigt in Titeln stattdessen den alternativen. Frühere Versionen von
**Den Namen … ersetzen** bei Wikidata haben solche Orte hinterlassen: Der
neue Name bekam die Sprache von Wikidata („en“), und der alte, ohne
Sprache behalten, gewann weiterhin.

**Werkzeuge > Sprachen der Ortsnamen korrigieren …** findet diese Orte und
listet, was es ändern würde, bevor es etwas ändert. Es gibt jedem
Hauptnamen die Sprache des Ortsformats. Es bildet außerdem gespeicherte
Titel neu, die den alten Namen folgten, auch Titel tiefer liegender Orte,
die den Namen eines korrigierten Ortes enthalten. Ein selbst
geschriebener Titel bleibt.

Jeder Ort wird einzeln gespeichert, sodass sich jeder über seinen
**Verlauf** rückgängig machen lässt. Orte, die jemand anderes geändert
hat, nachdem die Liste gezeigt wurde, behalten diese Änderungen.

#### Einen neuen Ort hinzufügen <a id="adding-a-new-place"></a>

Der Editor eines ganz neuen Ortes fragt gleich zu Beginn, ob er von Hand
oder aus Wikidata hinzugefügt werden soll, statt die Suche als ein Feld
unter den manuellen zu zeigen. Ein gespeicherter Ort, der erneut
bearbeitet wird, behält die Suche als einfache Schaltfläche zum Ergänzen.

#### Umrisse aus Wikidata <a id="outlines-from-wikidata"></a>

Dieselbe Suche kann auch einen Umriss aus Wikidata holen (ein Kästchen
auf dem Bestätigungsbildschirm, standardmäßig an), für jede neu angelegte
Ebene *und* für den hinzugefügten Ort. Die Karte zeigt dann die
tatsächliche Grenze des Ortes statt nur einer Nadel an seinen
Koordinaten.

Der Umriss wird so angehängt wie eine von Hand gezeichnete Kartenform,
lässt sich also danach wie jeder andere Anhang in der Medienansicht
bearbeiten oder entfernen. Er ist nach Art und Wikidata-ID des Ortes
eingefärbt, sodass verschiedene Orte nicht alle dieselbe Füllung
bekommen. Ebenen der Hierarchie, die schon existierten oder
wiederverwendet wurden, bekommen keinen.

Denselben Ort erneut nachzuschlagen fügt keine zweite Kopie seines
Umrisses hinzu: Hat der Ort den Umriss für dieses Wikidata-Objekt schon,
bleibt er, wie er ist (samt deiner Änderungen daran), und kein neuer wird
geholt.

#### Datierte Ortsnamen <a id="dated-place-names"></a>

Der eigene (Haupt-)Name eines Ortes kann ein Datum und eine Sprache
tragen, mit demselben Datumseditor wie bei Ereignissen und Fundstellen.
Das liest die datumsabhängige Sichtbarkeit der Kartenüberlagerungen
(siehe [Karten](Maps.de#when-an-overlay-appears)).

#### Koordinaten von einer Kartenseite einfügen <a id="pasting-coordinates-from-a-map-site"></a>

Ein Paar „Breite, Länge“ einzufügen, wie Google Maps oder OpenStreetMap
es kopieren (`42.69861, 2.89556`), füllt in jedes der beiden Felder
beide aus. Alles, was kein Paar ist, wird normal eingefügt. Ein einzelner
Wert mit Dezimalkomma wie `42,5` bleibt, wie er ist, statt in Breite 42
und Länge 5 aufgeteilt zu werden.

#### Ortscode <a id="place-code"></a>

Das Feld Code enthält einen kurzen Code für den Ort, etwa einen
Ländercode (`GB`) oder eine Postleitzahl, dasselbe Feld, das im
Orts-Editor von Gramps Desktop Kennung heißt.

#### Alternative Standorte <a id="alternate-locations"></a>

Alternative Standorte listet Adressen alter Art für einen Ort: Straße,
Ortsteil, Stadt, Pfarrei, Kreis, Bundesland, Postleitzahl, Land und
Telefon. Gramps verwendete sie, bevor Orte eine Hierarchie wurden, und
behält sie, um festzuhalten, wozu ein Ort zu anderen Zeiten gehörte,
etwa eine frühere Pfarrei oder ein früherer Kreis. Aus GEDCOM oder älteren
Gramps-Versionen importierte Stammbäume haben sie oft.

Füge einen mit „Alternativen Standort hinzufügen“ hinzu, füll beliebige
Felder aus und entferne ihn mit „−“. Es ist dieselbe Liste wie der Reiter
Alternative Standorte von Gramps Desktop, sodass Änderungen auch dort
erscheinen.

### Notiz <a id="note"></a>

Jedes Feld einer Notiz lässt sich bearbeiten: Text und Formatierung, Art,
Vertraulichkeit, Etiketten und ob sie vorformatiert ist.

### Vorformatierte Notizen <a id="preformatted-notes"></a>

Der Schalter Vorformatiert im Notiz-Editor ist dieselbe Einstellung wie
das Kästchen Vorformatiert von Gramps Desktop. Schalte ihn für eine Notiz
ein, die mit Leerzeichen und Tabulatoren gesetzt ist, etwa eine als
Tabelle angelegte Abschrift einer Volkszählung. Gramps behält diese
Abstände dann in Berichten, statt den Text neu umzubrechen.

Solange er an ist, verwendet der Editor eine Schrift mit fester Breite
und bricht lange Zeilen nicht um, sodass Spalten beim Tippen
untereinanderstehen, so wie die Notiz an ihrem Datensatz angezeigt wird.
Die Tab-Taste tippt einen Tabulator, statt zum nächsten Feld zu springen;
Umschalt+Tab führt weiterhin aus dem Editor heraus.

### Eine Notiz formatieren <a id="formatting-a-note"></a>

Der Text einer Notiz wird mit einem Editor für formatierten Text
bearbeitet. Die Werkzeugleiste hat Fett, Kursiv, Unterstrichen,
Durchgestrichen, Hochgestellt, Tiefgestellt, Hervorhebung und
Textfarbe, dazu eine Schaltfläche, die Formatierung entfernt, sowie
Rückgängig/Wiederholen. Strg/Cmd+B, I und U funktionieren wie üblich,
Strg/Cmd+Umschalt+H hebt hervor, und ein paar Kürzel wirken beim Tippen:
`**fett**`, `_kursiv_`, `~~durchgestrichen~~` und `==hervorgehoben==`.
Ein einzelnes `*` bleibt, sodass Geburtszeichen wie `*1850` bleiben, wie
getippt.

Die Formatierung wird so gespeichert, wie Gramps sie speichert (der eigene
formatierte Text der Notiz), nicht als HTML oder Markdown. Eine hier
formatierte Notiz sieht in Gramps Desktop und in Gramps Web gleich aus,
und umgekehrt. Formatierung, die diese Programme können, diese
Werkzeugleiste aber nicht anbietet, etwa Schriftart und Schriftgröße,
wird angezeigt und behalten, wenn du den Text darum herum bearbeitest.

Notizen sind Zeile für Zeile angelegt, wie in Gramps: Enter beginnt eine
neue Zeile, und eine Leerzeile ist einfach eine leere Zeile. Es gibt keine
Überschriften oder Listen, weil eine Gramps-Notiz sie nicht speichern
kann.

### Links in einer Notiz <a id="links-in-a-note"></a>

Die Link-Schaltfläche macht den markierten Text zu einem Link auf eine
Webseite. Die Schaltfläche mit Person und Pfeil daneben verlinkt
stattdessen auf einen Datensatz im Stammbaum: Wähle den Datensatztyp
(Person, Familie, Ereignis, Ort, Quelle, Fundstelle, Aufbewahrungsort,
Medien oder Notiz) und suche ihn. Ist Text markiert, wird er zum Link;
ist nichts markiert, wird der Name des Datensatzes als Link eingefügt. Das
sind dieselben Datensatz-Links, die der Notiz-Editor von Gramps Desktop
anlegt.

Ein Klick auf einen Datensatz-Link in einer Notiz öffnet diesen
Datensatz. Weblinks öffnen sich in einem neuen Tab.

### Bilder in einer Notiz <a id="pictures-in-a-note"></a>

Die Bild-Schaltfläche setzt ein Bild in den Text: Wähle ein vorhandenes
Medienobjekt oder lade ein neues Bild hoch. Das Bild sitzt in der Zeile,
in der der Cursor war, lässt sich woandershin ziehen und wird wie jedes
Zeichen entfernt.

Das Bild wird so gespeichert, wie Gramps Web es speichert: als Link zum
Medienobjekt, sodass Gramps Desktop es als Link zeigt. Ein Klick auf ein
Bild in einer Notiz öffnet seinen Mediendatensatz.

## Was teilweise bearbeitbar ist, nach Typ <a id="whats-partially-editable-by-type"></a>

### Medien <a id="media"></a>

#### Was du bearbeiten kannst <a id="what-you-can-edit"></a>

Die Schaltfläche **Bearbeiten** öffnet den Dialog Medium bearbeiten, mit
Pfad, Beschreibung, Datum, Vertraulichkeit und Attributen des Eintrags.
Dateityp und Prüfsumme bleiben, wie der Server sie beim Hochladen
ermittelt hat. Fundstellen, Notizen und Etiketten lassen sich über
dieselben Abschnitte für verwandte Datensätze bearbeiten wie bei jedem
anderen Datensatztyp.

#### Medienpfad <a id="media-path"></a>

Der Pfad sagt, wo die Datei liegt, relativ zum Medienordner des
Stammbaums, wie in Gramps Desktop. Ihn zu ändern lässt den Medieneintrag
auf eine andere Datei zeigen; die Datei selbst wird weder verschoben noch
umbenannt. Verwende das, um einen Eintrag zu reparieren, dessen Datei auf
dem Server verschoben oder umbenannt wurde. Liegt unter dem neuen Pfad
nichts, zeigt der Eintrag kein Bild.

#### Medienattribute <a id="media-attributes"></a>

Attribute sind zusätzliche Angaben zur Datei als Paare aus Art und Wert,
etwa ein Fotograf, ein Urheberrecht oder eine Archivsignatur. Füge sie im
Dialog Medium bearbeiten mit **+ Attribut hinzufügen** hinzu, ändere oder
entferne sie dort. Gespeicherte Attribute erscheinen im Abschnitt
Attribute der Seitenleiste des Medieneintrags.

#### Große Bilder verkleinern <a id="shrinking-large-images"></a>

Fügst du ein großes Bild hinzu, über 5 MB oder an der längsten Seite mehr
als 5000 Pixel, fragt Gramps Connect vor dem Hochladen. Du kannst das
Original behalten oder eine kleinere Kopie hochladen, an der längsten
Seite 4000, 2500 oder 1600 Pixel. Der Dialog zeigt die Größe, die jede
Wahl ergibt. Das gilt, egal wie du das Bild hinzufügst: auf die App
ziehen, über die Dateiauswahl, die Medienliste eines Datensatzes, **Bild
einfügen** in einer Notiz oder die Fotos einer Geschichte.

Eine kleinere Kopie genügt für alles, was am Bildschirm angesehen wird,
etwa eine Kartenüberlagerung, ein Foto auf einer Folie oder ein Bild in
einer Notiz, und sie lädt überall, wo sie erscheint, viel schneller.
Behalte das Original, wenn feine Details zählen, etwa kleine Schrift auf
einem gescannten Dokument.

Das Verkleinern geschieht in deinem Browser, bevor etwas gesendet wird.
Die Kopie behält das Format des Bildes (ein PNG behält seine Transparenz),
und ein JPEG behält seine Fotoangaben wie Aufnahmedatum, Kamera und Ort.
Fügst du mehrere große Bilder auf einmal hinzu, gilt eine Frage für alle.
Der Dialog merkt sich deine letzte Wahl, und **Abbrechen** lädt nichts
hoch. Gewöhnliche Handyfotos sind klein genug, dass du nicht gefragt
wirst.

#### Das Mediendatum <a id="the-media-date"></a>

Das Datum eines Medieneintrags ist, wann das Foto aufgenommen (oder das
Dokument geschrieben) wurde, wie in Gramps Desktop. Der Dialog Medium
bearbeiten sagt das unter dem Feld Datum.

Verwende bei einem Scan das Datum des Originals, nicht den Tag des
Scannens. Zeigt ein Foto etwas, das zu einer anderen Zeit geschah, etwa
ein späteres Bild einer früheren Hochzeit, behalte hier das eigene Datum
des Fotos und verknüpfe das Foto stattdessen mit diesem Ereignis. Das
Ereignis hat sein eigenes Datum.

#### Dateien im Browser ansehen <a id="viewing-files-in-the-browser"></a>

Fotos öffnen sich per Klick in voller Größe. Ein Medien- (oder Ausgabe-)
Eintrag, dessen Datei ein PDF, Video, Audio, SVG oder ein textartiges
Format ist (HTML, JSON, einfacher Text, CSV, GEDCOM, KML/XML, …), bekommt
stattdessen eine Schaltfläche Anzeigen, die die Datei im Browser öffnet,
statt einen Download zu verlangen.

HTML-Vorschauen werden abgeschottet dargestellt (ohne Skripte), sodass
die Formatierung eines erzeugten Berichts erscheint, ohne dass darin je
etwas ausgeführt wird. Dateien, die sie über einen relativen Pfad
verlinkt, laden allerdings nicht, da nur diese eine Datei verfügbar ist,
kein Ordner mit Geschwisterdateien.

#### Ein Foto zoomen <a id="zooming-a-photo"></a>

Der Vollbild-Fotobetrachter hat oben rechts neben Herunterladen
Schaltflächen zum Verkleinern (−) und Vergrößern (+). Jeder Klick zoomt
um die Hälfte weiter, zur Bildschirmmitte hin, bis zur 8-fachen
eingepassten Größe.

Du kannst auch mit dem Mausrad oder durch Auseinanderziehen zweier Finger
zoomen, was zu der Stelle hin zoomt, auf die du zeigst, oder mit einem
Doppelklick hinein- und mit einem weiteren zurückzoomen. Auch die Tasten +
und − zoomen, und 0 passt das Foto wieder in den Bildschirm ein.

Ist hineingezoomt, zieh das Foto (oder verwende die Pfeiltasten), um dich
darin zu bewegen. Es hält an den Rändern des Fotos an, sodass du es nicht
aus dem Bildschirm verlieren kannst.

Klicke auf die dunkle Fläche um das Foto oder auf die
Schließen-Schaltfläche oder drück Escape, um den Betrachter zu schließen.
Ein Klick auf das Foto selbst schließt ihn nicht.

#### Durch die Fotos eines Datensatzes blättern <a id="going-through-a-records-photos"></a>

Öffnest du ein Foto von einer Person, einer Fundstelle oder einem anderen
Datensatz mit mehreren Fotos, hat die Vollbildansicht links und rechts
Pfeile für das vorige und nächste Foto. Die Pfeiltasten nach links und
rechts tun dasselbe. Nach dem letzten Foto kommt wieder das erste, und oben
links steht, wo du bist, etwa „2 / 5“.

Dabei sind nur Fotos. PDFs, Videos und andere Dateien öffnest du weiterhin
mit ihrer eigenen Schaltfläche Anzeigen. Bei den Bildern eines Blogbeitrags
geht es genauso.

Während du hineingezoomt bist, bewegen die Pfeiltasten stattdessen den
Ausschnitt des Fotos; drücke 0, um es wieder in den Bildschirm einzupassen,
oder verwende die Schaltflächen. Während du jemanden auf einem Foto
kennzeichnest, sind die Schaltflächen ausgeblendet.

#### Eine Datei herunterladen <a id="downloading-a-file"></a>

Jeder Medieneintrag hat eine Schaltfläche Herunterladen, in derselben
Zeile wie Anzeigen (und Landkarte bei einer Kartenüberlagerung). Dateien,
die der Browser gar nicht zeigen kann, etwa ein Zip, bekommen sie
ebenfalls, als einzigen Weg zur Datei. Ausgabe-Einträge haben
Herunterladen an derselben Stelle, neben Anzeigen; nach dem Herunterladen
fragen sie, ob die erzeugte Datei behalten werden soll. Geschichten und
Blogbeiträge haben ihr Herunterladen ebenfalls in dieser Zeile, sodass es
immer unter dem Titel des Datensatzes steht, neben der Schaltfläche, die
den Datensatz zeigt.

Der Vollbild-Fotobetrachter und der Dateibetrachter haben oben rechts
neben der Schließen-Schaltfläche ebenfalls eine Schaltfläche
Herunterladen. Sie speichert die Datei, die schon auf dem Bildschirm ist,
sodass nichts zweimal geholt wird.

Die Datei wird unter ihrem ursprünglichen Namen gespeichert: dem Namen,
den ein erzeugter Bericht oder Export bekommen hat, sonst dem eigenen
Dateinamen aus ihrem gespeicherten Pfad (ohne Ordner), sonst dem Handle
des Datensatzes.

## Mit vielen Datensätzen arbeiten <a id="working-with-many-records"></a>

### Mehrere Datensätze auswählen <a id="selecting-several-records"></a>

Klicke auf eine Zeile, um sie auszuwählen. Strg/Cmd+Klick fügt eine
weitere Zeile hinzu oder nimmt sie heraus, und Umschalt+Klick wählt jede
Zeile zwischen der zuletzt angeklickten und dieser, egal wie weit sie
auseinanderliegen. Hältst du den Zeiger einen Moment über die Liste,
erscheint eine Erinnerung daran.

Bei zwei ausgewählten Zeilen zeigt der rechte Bereich beide
nebeneinander, mit Zusammenführen, Löschen, Etikett und Vertraulichkeit
darüber. Bei drei oder mehr listet er die Auswahl (die ersten 100, dann
wie viele weitere) mit Löschen, Etikett und Vertraulichkeit. Jeder Eintrag
ist so benannt wie in seiner eigenen Kopfzeile: eine Person nach Namen,
ein Ereignis nach Art und Datum (z. B. „Geburt: 1990“).

### Wie zwei ausgewählte Personen verwandt sind <a id="how-two-selected-people-are-related"></a>

Bei Personen sagt ein einzeiliger Satz direkt unter den Schaltflächen oben
im rechten Bereich, wie Personen verwandt sind, mit denselben Worten wie
Gramps. Bei einer ausgewählten Person setzt er sie mit deiner
[Hauptperson](Search-and-Filters.de#relationship-to-your-home-person) in
Beziehung. Wähle eine zweite (Strg/Cmd+Klick), und dieselbe Zeile, unter
Zusammenführen, Löschen und Etikett, sagt, wie die zweite gewählte Person
mit der ersten verwandt ist. **Diagramm** öffnet das Fenster Beziehung für
die beiden (siehe unten).

Die Zeile ist immer gleich hoch, sodass die Schaltflächen darüber und die
Details darunter beim Durchgehen der Liste an ihrem Platz bleiben. Ein
Satz, der zu lang für den Bereich ist, wird gekürzt; fahr mit der Maus
darüber, um ihn ganz zu lesen.

Die Suche läuft bei gramps-web-api und folgt Eltern, Kindern,
Geschwistern und Ehen bis zu 15 Verbindungen, sodass auch angeheiratete
Verwandte und Verbindungen über Ehen zählen. Gibt es innerhalb davon
nichts, sagt die Zeile, dass sie nicht verwandt sind.

### Das Fenster Beziehung <a id="the-relationship-window"></a>

Das Diagramm, wie zwei Personen verwandt sind, öffnet sich in einem
schwebenden Fenster, wie die Externe Suche: der Satz und darunter die
Personen dazwischen, dasselbe Diagramm wie das
[Beziehungsdiagramm](Charts.de#relationship-chart), mit
Seiten-Schaltflächen, wenn sie auf mehr als einem Weg verbunden sind.
Klicke auf jemanden im Diagramm, um ihn zu öffnen oder ihn auf der Karte,
der Zeitleiste oder im Stammbaum zu sehen.

Das Fenster bleibt bei den beiden Personen, für die es geöffnet wurde,
während du dich in der App bewegst, sodass du die Verbindung im Blick
behältst, während du den Personen darauf nachgehst. Es gibt ein Fenster
Beziehung: Es für ein anderes Paar zu öffnen wechselt es zu diesem. Zieh
es an seiner Titelleiste, ändere seine Größe an jeder Kante oder Ecke,
maximiere es mit einem Doppelklick auf den Titel oder verkleinere es zu
einem Chip am unteren Bildschirmrand. Position und Größe werden
gespeichert.

### Alles auswählen, was eine Liste zeigt <a id="selecting-everything-a-list-shows"></a>

Strg/Cmd+A (wenn du nicht gerade in einem Feld tippst) wählt jede Zeile
der Liste: alles, was deine aktuelle Suche oder dein Filter zeigt, oder
die ganze Liste, wenn es keine gibt. Bei einer großen Liste, die noch
lädt, zeigt der Bereich „Auswählen … 12.000 von 48.000“, und die Auswahl
ist vollständig, sobald jede Zeile da ist.

So löschst du alles, was ein Filter findet, versiehst es mit einem
Etikett oder machst es vertraulich: filtern, Strg/Cmd+A drücken, dann
Löschen, Etikett oder Vertraulichkeit.

### Ein Löschen rückgängig machen <a id="undoing-a-delete"></a>

Nachdem du einen Datensatz mit seiner Schaltfläche **Löschen** gelöscht
hast, sagt eine Meldung unten am Bildschirm, was gelöscht wurde, mit einem
Link **Rückgängig machen**. Sie bleibt etwa 12 Sekunden. Rückgängig
machen bringt den Datensatz zurück, samt jeder Verknüpfung zu ihm, die
das Löschen aufgeräumt hat, und jedem mitgelöschten Datensatz (etwa den
Fundstellen einer gelöschten Quelle), alles in einem Schritt.

Einen gelöschten Ort zurückzuholen stellt auch die Orte zurück, die er
umfasste und die das Löschen zu seinem übergeordneten Ort hochgerückt
hatte. Hat jemand inzwischen einen dieser Datensätze geändert, geht das
Rückgängigmachen nicht durch, und die Meldung sagt das.

Diskussionen und Ausgaben bieten kein Rückgängig machen an: Ihre
Nachrichten und Berichtsnotizen werden getrennt gelöscht. Ihr Dialog zum
Löschen sagt das.

### Viele Datensätze löschen <a id="deleting-many-records"></a>

Der Dialog sagt, wie viele Datensätze er löschen wird. Bei mehr als 500
fragt er zuerst nach deinem Passwort (außer du hast dich in den letzten
etwa 15 Minuten angemeldet), als Schutz davor, versehentlich die falsche
Menge zu löschen, z. B. ein Strg/Cmd+A mit dem falschen Filter.

Ein großes Löschen zeigt seinen Fortschritt und lässt sich nicht
schließen, bevor es fertig ist. Ab Gramps Web API 3.25.0 läuft es auf dem
Server als eine Änderung. Auf älteren Servern läuft es in Stapeln von
500, sodass der Dialog bei einem Fehler mittendrin sagt, wie viele schon
gelöscht waren, und die Liste zeigt, was übrig ist.

Orte zu löschen hängt jeden Ort, den sie umfassten, an den nächsten noch
vorhandenen Ort an, egal wie viele auf einmal gelöscht werden.

Anders als das Löschen eines einzelnen Datensatzes lässt sich ein
Massenlöschen [in Gramps Connect noch nicht rückgängig
machen](#what-cant-be-undone-yet).

### Viele Datensätze mit einem Etikett versehen <a id="tagging-many-records"></a>

**Etikett** fügt jedem ausgewählten Datensatz ein Etikett hinzu oder
nimmt mit **Etikett entfernen** eines ab. Hinzufügen nimmt auch einen
neuen Namen, der das Etikett anlegt. Die ganze Auswahl wird als eine
Änderung auf dem Server geändert: Entweder geschieht alles oder nichts,
und es erscheint als ein einziger Eintrag im Verlauf des Stammbaums. Ist
es fertig, sagt eine Meldung, wie viele Datensätze sich geändert haben und
wie viele das Etikett schon hatten (oder nicht hatten).

Bei mehr als 500 Datensätzen läuft es auf dem Server im Hintergrund, und
der Dialog zeigt, wie weit es ist. Es lässt sich mittendrin nicht
abbrechen, da es eine Änderung ist.

### Viele Datensätze vertraulich oder öffentlich machen <a id="making-many-records-private-or-public"></a>

**Vertraulichkeit** neben Etikett macht jeden ausgewählten Datensatz
vertraulich oder öffentlich, in derselben einzelnen Änderung. Vertrauliche
Datensätze sind für Benutzer mit der Rolle Gast verborgen. Nur jeder
Datensatz selbst ändert sich, nicht die Verweise und anderen Angaben
darin, wie beim Schalter Vertraulich im Editor eines Datensatzes.

Etikett und Vertraulichkeit brauchen Gramps Web API 3.26 oder neuer und
werden in der Etikettenliste nicht angeboten, da ein Etikett weder ein
Etikett tragen noch vertraulich sein kann.

### Viele Ortstitel neu bilden <a id="rebuilding-many-place-titles"></a>

**Titel** neben Vertraulichkeit in der Ortsliste gibt jedem ausgewählten
Ort den Titel, der aus seinem Namen und den Orten, in denen er liegt,
gebildet wird, im unter **Einstellungen** gewählten Ortsformat. Es ist
die Wahl **Aus dem Namen und den übergeordneten Orten:** des Editors, für
Hunderte von Orten auf einmal: nützlich, wenn Titel über die Jahre von
Hand getippt, in gemischten Stilen importiert oder geschrieben wurden,
bevor die Orte eine Hierarchie hatten.

Um eine Gruppe zu korrigieren, filtere die Ortsliste (etwa auf ein Land
oder eine Suche), drück Strg/Cmd+A, um alle auszuwählen, dann **Titel**.
Eine Liste zeigt für jeden Ort den jetzigen und den neuen Titel, bevor
etwas gespeichert wird. Orte, die den gebildeten Titel schon haben, und
Orte ohne Namen bleiben weg. Selbst eingetippte Titel werden ebenfalls
ersetzt, also sieh dir die Liste vorher an.

Alle Titel werden als eine Änderung gespeichert, mit **Rückgängig
machen** gleich danach, und Rückgängig machen im **Verlauf** eines dieser
Orte stellt sie alle zurück. Ändert jemand anderes einen der Orte,
während du die Liste ansiehst, wird nichts gespeichert, und du kannst es
erneut versuchen. Titel braucht die Rechte eines Bearbeiters oder höher.

### Eine Vorlage für viele Quellen wählen <a id="choosing-a-template-for-many-sources"></a>

**Vorlage** neben Vertraulichkeit in der Quellenliste wählt die
Fundstellenvorlage für jede ausgewählte Quelle, sodass alle ihre Fundstellen
gleich geschrieben werden. Es ist die **Vorlage** aus der formatierten
Fundstelle einer Quelle, für viele Quellen auf einmal: Filtere oder
durchsuche die Quellenliste (etwa nach „Gazette“), drücke Strg/Cmd+A, um
alle auszuwählen, und dann **Vorlage**.

Wähle eine Vorlage und drücke **Anwenden**. Sie ersetzt jede Vorlage, die für
diese Quellen vorher gewählt war; eine Fundstelle mit eigener Vorlage behält
sie. **Keine eigene Vorlage** nimmt ihnen ihre Wahl, sodass sie die Vorlage
für ihre Art von Quelle verwenden oder sonst den Standard des Stammbaums
(siehe [Eine Vorlage für jede Art von Quelle](Citations.de#a-template-for-each-kind-of-source)).

Alle Quellen werden in einer einzigen Änderung geändert, mit **Rückgängig
machen** gleich danach, und Rückgängig machen im **Verlauf** einer dieser
Quellen holt jede Vorlage zurück. Quellen, die die Vorlage schon haben,
bleiben unberührt. Ändert inzwischen jemand anderes eine der Quellen, wird
nichts gespeichert, und du kannst es noch einmal versuchen. Vorlage braucht
mindestens die Rechte eines Bearbeiters.

## Doppelte Datensätze zusammenführen <a id="merging-duplicate-records"></a>

Jeder Datensatztyp außer Etikett lässt sich zusammenführen: Wähle zwei
Datensätze desselben Typs (Strg/Cmd+Klick in einer Liste), dann
Zusammenführen.

### Welcher Datensatz bleibt <a id="which-record-survives"></a>

Wähle, welcher bleibt. Seine eigenen bestimmenden Felder (Name, Titel,
Datum usw., je nach Typ) werden behalten und die des anderen verworfen,
während listenartige Dinge wie Notizen, Fundstellen, Medien und Attribute
aus beiden zusammengelegt werden.

Nach dem Zusammenführen ist der verbleibende Datensatz ausgewählt, sodass
seine Seitenleiste das zusammengeführte Ergebnis zeigt.

### Ein Zusammenführen rückgängig machen <a id="undoing-a-merge"></a>

Eine Meldung nach dem Zusammenführen sagt, was in was zusammengeführt
wurde, mit einem Link **Rückgängig machen**. Rückgängig machen stellt
beide Datensätze wieder her, wie sie waren, wobei alles, was auf den
entfernten zeigte, wieder auf ihn zeigt, in einem Schritt. Hat das
Zusammenführen auch den Namen des anderen Ortes aus den alternativen Namen
genommen, wird das mit rückgängig gemacht.

Wurde einer der Datensätze nach dem Zusammenführen geändert (von dir oder
jemand anderem), hält Rückgängig machen an und sagt das, statt diese
Änderung zu überschreiben.

### Zwei Orte auseinanderhalten <a id="telling-two-places-apart"></a>

Beim Zusammenführen von Orten zeigt jede Wahl den gespeicherten Titel des
Ortes genau so, wie er ist, nicht den aus den übergeordneten Orten
gebildeten. Zwei Doppelte bilden aus ihrer Hierarchie meist denselben
Titel, also unterscheidet sie der gespeicherte Titel (mit der ID).

### Der Name des anderen Ortes <a id="the-other-places-name"></a>

Gramps behält den Namen des wegfallenden Ortes als alternativen Namen des
bleibenden. Das ist richtig, wenn es ein echter anderer Name des Ortes
ist, aber nicht bei einem Tippfehler („Kentuky“) oder demselben Namen,
anders geschrieben („indiana“, „, , Indiana“), der dann für immer bliebe.

Unterscheiden sich die Namen, fragt der Dialog daher: **„…“ als
alternativen Namen behalten**. Das Kästchen beginnt ohne Haken, wenn sich
die beiden Namen nur in Großschreibung, Leerzeichen und Satzzeichen
unterscheiden, sonst mit Haken. Entfernst du den Haken, wird der Name
gleich nach dem Zusammenführen wieder aus den alternativen Namen
genommen. Das ist eine zweite Änderung, also listet der Verlauf sie
getrennt vom Zusammenführen.

### Verweise auf den zusammengeführten Datensatz <a id="references-to-the-merged-record"></a>

Jeder andere Verweis auf den Datensatz, der nicht bleibt, wird auf den
bleibenden umgelenkt, bevor er gelöscht wird.

### Familien mit unterschiedlichen Eltern <a id="families-with-different-parents"></a>

Familie ist der einzige Typ, bei dem sich zwei Datensätze bei einem
Elternteil widersprechen können. Dann wirst du für jede Rolle
(Vater/Mutter) gefragt, welche Seite bleiben soll.

### Etiketten zusammenführen <a id="merging-tags"></a>

Etiketten haben in Gramps selbst keinen Weg zum Zusammenführen, also
erledigt die App das: Alles mit dem verworfenen Etikett bekommt das
bleibende, und das verworfene wird dann gelöscht. Es ist trotzdem eine
Änderung, ganz oder gar nicht, mit demselben **Rückgängig machen** wie
andere Zusammenführungen.

## Den Bearbeitungsverlauf ansehen <a id="viewing-edit-history"></a>

Jeder Datensatz hat eine Schaltfläche Verlauf neben seinen Links Karte/
Zeitleiste/Diagramm. Sie öffnet ein Protokoll der eigenen Änderungen des
Datensatzes (wer jede gemacht hat, wann und ob es ein Hinzufügen,
Aktualisieren oder Löschen war), die neueste zuerst, seitenweise.

Klicke auf einen Eintrag, um genau zu sehen, was sich geändert hat: einen
Vorher-nachher-Vergleich Feld für Feld, nicht nur die Tatsache, dass sich
etwas geändert hat.

Das ist die nachträgliche Ergänzung zur Live-Synchronisierung (siehe
[Architektur](Architecture.de#live-sync)), die Änderungen nur zeigt, wenn sie
eintreffen. Beide lesen aus demselben Transaktionsprotokoll von
`gramps-web-api`.

### Eine Änderung über den Verlauf rückgängig machen <a id="undoing-a-change-from-history"></a>

Bearbeiter und höher sehen an jedem Eintrag im Verlauf eines Datensatzes
eine Schaltfläche **Rückgängig machen**. Sie nimmt die ganze Änderung
zurück, zu der der Eintrag gehörte, nicht nur den Teil dieses Datensatzes:
„15 Orte nach London verschieben“ von einem dieser Orte aus rückgängig zu
machen stellt alle 15 zurück. Bevor etwas geschieht, sagt ein kurzer
Dialog, was die Änderung war, wer sie wann gemacht hat und wie viele
Datensätze sie umfasste.

Eine Änderung lässt sich nur rückgängig machen, solange ihre Datensätze
noch das enthalten, was sie hinterließ. Im Verlauf eines Datensatzes ist
das meist der neueste Eintrag: Jeder Eintrag darunter hat denselben
Datensatz geändert, und eine neuere Änderung kam danach. Mach zuerst die
neueren rückgängig, die neueste zuerst, und jeder darunter wird der Reihe
nach rückgängig machbar. Lässt sich eine Änderung noch nicht rückgängig
machen, nennt der Dialog die Datensätze, die sich seitdem geändert haben,
und die Schaltfläche bleibt aus.

Eine Änderung rückgängig zu machen, die einen Datensatz hinzugefügt hat,
löscht diesen Datensatz wieder, wird also abgelehnt, wenn inzwischen
andere Datensätze auf ihn zeigen, etwa eine Familie, die die neue Person
als Kind aufgenommen hat. Der Dialog nennt sie.

Das Rückgängigmachen ist selbst eine Änderung im Verlauf, und die Meldung
danach hat ihr eigenes Rückgängig machen, das die Änderung wieder
herstellt.

### Änderungen aus der Zeit vor Gramps Connect <a id="changes-from-before-gramps-connect"></a>

Datensätze, die über einen Import kamen, etwa eine Gramps-Sicherung oder
eine GEDCOM-Datei, haben für den Import selbst keine Einträge im Verlauf.
Stattdessen zeigt die letzte Zeile des Verlaufs, wann der Datensatz
zuletzt geändert wurde, bevor Gramps Connect Buch zu führen begann:
„Zuletzt geändert, bevor der Verlauf von Gramps Connect begann“, mit dem
Datum.

Bei einer Gramps-Sicherung ist das das eigene Änderungsdatum des
Datensatzes aus der Datei. Hatte die Datei kein solches Datum, ist es der
Zeitpunkt des Imports. Die Zeile bleibt nach späteren Änderungen gleich,
sodass du weiterhin das Datum siehst, das der Datensatz beim Hereinkommen
hatte, und die Spalte Letzte Änderung dafür nicht einblenden musst.

Die Zeile erscheint nicht bei Datensätzen, die in Gramps Connect
hinzugefügt wurden, da ihr Verlauf schon mit „Hinzugefügt“ beginnt.

### Hinzugefügte und entfernte Einträge <a id="added-and-removed-items"></a>

Fügt eine Änderung einer Liste einen ganzen Eintrag hinzu oder entfernt
einen (einen Weblink, ein Attribut, eine Adresse, einen
Ereignisverweis), zeigt der Vergleich diesen Eintrag in einer Zeile mit
seinen ausgefüllten Feldern, etwa
`path: https://en.wikipedia.org/wiki/George_VI, desc: Wikipedia`.

Leere Felder fehlen, Arten und Daten erscheinen mit Namen, und ein
vertraulicher Eintrag ist als Vertraulich markiert.

### Was sich noch nicht rückgängig machen lässt <a id="what-cant-be-undone-yet"></a>

Die meisten Änderungen lassen sich gleich danach über die folgende
Meldung rückgängig machen oder später über den Verlauf eines Datensatzes
(siehe
[Eine Änderung über den Verlauf rückgängig machen](#undoing-a-change-from-history)).
Ein gelöschter Datensatz hat keine Schaltfläche Verlauf, von der man
ausgehen könnte, also lässt sich ein Massenlöschen in Gramps Connect noch
nicht zurückholen, und ein einzelnes Löschen auch nicht mehr, sobald seine
Meldung weg ist. Der Server behält trotzdem jede Änderung, auch
Löschungen, im Verlauf des Stammbaums. Wie es darum steht, siehe
[Fahrplan und bekannte Einschränkungen](Roadmap.de).

## Übergreifende Lücken <a id="cross-cutting-gaps"></a>

### Manche Art-Auswahlen nehmen keine eigenen Werte <a id="some-type-dropdowns-dont-take-custom-values"></a>

Orts-, Ereignis-, Notiz-, Aufbewahrungsort- und Attributarten schlagen
eingebaute und verwendete Arten vor und nehmen eigene (siehe
[Eine Art wählen](#choosing-a-type)), ebenso die Art eines Weblinks. Die
Beziehungsart einer Familie, Art und Herkunft eines Namens, die Beziehung
eines Kindes zu jedem Elternteil, die Rolle in einem Ereignisverweis und
die Medienart eines Aufbewahrungsort-Verweises sind Auswahllisten nur mit
den eingebauten Werten von Gramps, sodass sich dort noch kein eigener Wert
eingeben lässt.

### Gleichzeitige Änderungen werden erkannt, nicht zusammengeführt <a id="concurrent-edits-are-caught-not-merged"></a>

Hat sich ein Datensatz auf dem Server geändert, nachdem du sein
Bearbeitungsformular geöffnet hast (durch jemand anderen oder einen
anderen eigenen Tab), wird das Speichern mit einem Fehler abgelehnt, statt
die andere Änderung still zu überschreiben. Es gibt noch keinen Weg, zu
sehen, was sich geändert hat, oder die beiden Änderungen
zusammenzuführen; du musst das Formular neu öffnen und deine Änderung
wiederholen.

Wie es um diese Punkte in der laufenden Arbeit steht, siehe
[Fahrplan und bekannte Einschränkungen](Roadmap.de).
