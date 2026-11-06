<!-- translated-from-sha: e2a95e9ac4ed -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Stories-and-Photos) · [Español](Stories-and-Photos.es) · [Français](Stories-and-Photos.fr) · [Nederlands](Stories-and-Photos.nl) · [简体中文](Stories-and-Photos.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Geschichten und Fotos

Wege, die Geschichte Ihrer Familie zu erzählen: erzeugte
Lebensgeschichten, ein Familienblog und Fotos, die Sie vergleichen und
verschlagworten können.

## Lebensgeschichten <a id="life-stories"></a>

Für jede Person oder Familie stellt die App eine erzählende Diaschau ihres
Lebens zusammen: ihre Ereignisse, die Orte, an denen sie stattfanden, und
dazugehörige Fotos, mit einer kurzen schriftlichen Beschreibung zu jedem
Moment. Diese sind bearbeitbar, nicht fest vorgegeben.

![Die Geschichte von George VI bearbeiten: die Folie zu seiner Geburt wählen, ihrem Text einen Satz hinzufügen und sie dann mit „Present“ im Vollbild abspielen, wo der neue Satz unter dem Foto von York Cottage steht](images/stories.gif)

### Optionen beim Erzeugen einer Geschichte <a id="options-when-generating-a-story"></a>

Beim Erzeugen einer Geschichte wird vorher nach ein paar Optionen gefragt:

- **Bei einer Person:** ob auch ihre Familien einbezogen werden sollen
  (Ehepartner, Kinder, Eltern, Geschwister), nicht nur ihre eigenen
  Ereignisse.
- **Bei einer Familie:** wessen eigene Geburten und Todesfälle einbezogen
  werden sollen.

### Was eine erzeugte Geschichte sagt <a id="what-a-generated-story-says"></a>

Jede Folie beginnt mit einem Satz, den Sie danach umschreiben können.
Personen werden so genannt, wie man sie aussprechen würde, Vornamen
zuerst („George V Windsor“), ohne ID. Ein Namenszusatz wie „Jr“ oder
„III“ bleibt erhalten, aber ein Titel, den ein GEDCOM-Import als Zusatz
gespeichert hat („King of England“), wird weggelassen.

Gehört ein Moment zu einem Verwandten, sagt der Satz, wer das ist: „Sein
Vater, George V Windsor, wurde geboren…“, „Ihre Eltern, … heirateten…“,
„Ihre Tochter, … starb…“. Die Eröffnungsfolie zählt die Momente und nennt
die Lebensjahre der Person, zum Beispiel „13 Momente aus dem Leben von
George VI Windsor (1895–1952).“

Orte in den Sätzen lassen leere Teile des Ortsnamens weg, Codes wie
Postleitzahlen und einen Teil, der nur den vorigen wiederholt, sodass aus
„, Florence, , Florence, Italy“ „Florence, Italy“ wird. Die eigene
Beschreibung eines Ereignisses wird nach dem Satz angefügt, ohne die
Fußnotenmarken („[124]“), die von Wikipedia kopierter Text mitbringt, und
auf ihren ersten Satz gekürzt, wenn sie lang ist.

Verwaltungsangaben, die ein GEDCOM-Import als Ereignisse hinterlässt,
etwa „_UPD“ (wann der Datensatz zuletzt geändert wurde), eine
Ahnennummer oder eine „Reference Number“ ohne Datum oder Ort, bekommen
keine Folie.

### Fotos in einer erzeugten Geschichte <a id="photos-on-a-generated-story"></a>

Eine Folie zeigt das eigene Foto des Ereignisses, falls es eines hat.
Sonst zeigt sie das Porträt der Person, um die es in dem Moment geht, und
bei einem Ereignis eines Paares, etwa einer Hochzeit, die Porträts beider
Ehepartner. Fehlt auch das, zeigt sie ein Foto des Orts. Die eigenen
Ereignisse der Person wiederholen ihr Porträt nicht auf jeder Folie: Wie
jede Folie ohne Foto zeigen sie das Foto der Eröffnungsfolie.

### Eine Geschichte bearbeiten <a id="editing-a-story"></a>

Das Bearbeiten einer Geschichte ist aufgebaut wie der Editor für
heruntergeladene Geschichten (siehe
[Eine heruntergeladene Geschichte ändern](#changing-a-downloaded-story)):
die Folien als Liste links, die Felder der gewählten Folie in der Mitte
und rechts die Geschichte selbst, die abgespielt wird. Auf einem schmalen
Bildschirm stehen die drei stattdessen untereinander.

Jede Zeile der Liste zeigt das erste Foto der Folie und ihren Titel bzw.
ihr Ereignis, wenn sie keinen eigenen Titel hat. Klicken Sie auf eine
Folie, um sie zu bearbeiten, und ziehen Sie eine Folie in der Liste nach
oben oder unten, um sie zu verschieben. **Geschichte** oben in der Liste
enthält die Einstellungen der Geschichte selbst (siehe unten).

Eine Folie hat einen Titel, ein Ereignis, ihren Text und ihre Fotos. Das
Ereignis bestimmt Datum und Ort der Folie, und die kommen bei jedem
Anzeigen der Geschichte aus dem Stammbaum. Neben der Überschrift der Folie
verschieben ↑ und ↓ sie, **Duplizieren** legt direkt dahinter eine Kopie
an, und **Löschen** entfernt sie. **Folie hinzufügen** unter der Liste
setzt eine neue, leere Folie direkt hinter die, die Sie gerade bearbeiten.

### Der Geschichten-Editor in Ihrer Sprache <a id="the-story-editor-in-your-language"></a>

Der Geschichten-Editor, die Bedienelemente von Präsentieren sowie die
Zeichenwerkzeuge und die Hilfe des Editors für Kartenüberlagerungen sind
in der eigenen Sprache von Gramps Connect, wenn diese Deutsch, Spanisch,
Französisch oder Niederländisch ist, die Sprachen, die der
Geschichten-Viewer hat. Die übrigen Schaltflächen des Editors für
Kartenüberlagerungen folgen dem Rest der App. In jeder anderen Sprache
verwenden all diese die Übersetzungen, die der Rest der App hat, und das
sind vorerst wenige.

Das betrifft nur die Sprache der Schaltflächen und Beschriftungen. Der
eigene Text einer Geschichte bleibt, wie er geschrieben wurde, und ihre
Einstellung **Sprache** (unten) ist davon getrennt: Sie gibt an, in
welcher Sprache die Geschichte geschrieben ist, nicht in welcher Sprache
Sie sie bearbeiten.

### Einstellungen der Geschichte <a id="story-settings"></a>

**Geschichte** oben in der Folienliste enthält den Titel der Geschichte
und zwei Einstellungen:

- **Sprache**: die Sprache, in der die Geschichte geschrieben ist, als
  kurzer Code wie `en`, `de` oder `fr-CA`. Eine heruntergeladene
  Geschichte hält sie fest, sodass die Schaltflächen des Viewers in dieser
  Sprache sind, soweit er sie hat. Bleibt sie leer, verwendet ein Download
  die Sprache, auf die Gramps Connect eingestellt ist.
- **Karte**: wie die Karte beginnt, wenn die Geschichte abgespielt wird.
  **Wahl des Betrachters** (Standard) und **Heutige Karte** beginnen mit
  der heutigen Karte, **Historische Karten für das Jahr jeder Folie**
  beginnt mit der Karte der Zeit jeder Folie, und **Keine Karte** spielt
  die Geschichte ohne Karte ab. Die Zuschauer können beim Ansehen trotzdem
  zwischen heutiger und historischer Karte wechseln.

Beide gelten für Präsentieren, für die Vorschau neben dem Editor und für
Downloads.

### Mehrere Fotos auf einer Folie <a id="several-photos-on-a-slide"></a>

Eine Folie kann mehrere Fotos zeigen. **Vorhandenes auswählen…** wählt
eines aus den Medien Ihres Stammbaums, und **Foto hochladen** fügt neue
von Ihrem Rechner hinzu (sie werden sofort zu Medien in Ihrem Stammbaum,
auch wenn Sie die Geschichte danach abbrechen). ↑ und ↓ bringen sie in
Reihenfolge, und **Entfernen** nimmt eines von der Folie, lässt es aber in
Ihrem Stammbaum.

Beim Abspielen zeigt die Folie ihr erstes Foto, mit einem kleinen
Vorschaubild jedes Fotos darunter: Klicken Sie auf eines, um es
stattdessen zu zeigen. Heruntergeladene Geschichten behalten jedes Foto,
außer denen, die die Datenschutzoptionen weglassen, die Foto für Foto
geprüft werden. Nur Bilder erscheinen auf einer Folie: Ein PDF oder eine
andere Datei kann hinzugefügt werden, wird aber nicht gezeigt. Eine Folie
ohne eigene Fotos zeigt wie bisher das erste Foto der Eröffnungsfolie.

### Eine Geschichte beim Bearbeiten sehen <a id="seeing-a-story-as-you-edit-it"></a>

Die rechte Seite des Editors spielt die Geschichte an der Folie ab, die
Sie gerade bearbeiten, und holt einen Moment nach jeder Änderung auf:
neuer Text, ein anderes Ereignis oder andere Fotos, hinzugefügte oder
verschobene Folien. Ihre Pfeile blättern durch die Folien, und der Editor
folgt mit. **Präsentieren** oben spielt die Geschichte im Vollbild ab der
Folie ab, die Sie gerade bearbeiten.

### Rückgängig und Wiederholen beim Bearbeiten einer Geschichte <a id="undo-and-redo-while-editing-a-story"></a>

**Rückgängig** (↶) und **Wiederholen** (↷) oben im Editor gehen zurück
und vorwärts durch die Änderungen, seit Sie die Geschichte zum Bearbeiten
geöffnet haben, einschließlich hinzugefügter, entfernter und verschobener
Folien. Strg+Z und Strg+Umschalt+Z (oder Strg+Y) tun dasselbe, außer
während Sie in einem Feld tippen, wo sie wie gewohnt Ihr Tippen
rückgängig machen. Tippen in einem Feld zählt als ein einziger Schritt.
**Abbrechen** verwirft weiterhin alles, was Sie geändert haben.

### Eine Geschichte präsentieren <a id="presenting-a-story"></a>

**Präsentieren** spielt eine Geschichte im Vollbild ab, eine Folie nach
der anderen. Mit den Pfeiltasten oder durch Wischen wechseln Sie zwischen
den Folien. Hat die Geschichte Orte, füllt eine Karte den Hintergrund und
bewegt sich zum Ort jeder Folie. Ein Ort, der nur ein Punkt ist, wird mit
seiner Umgebung gezeigt (Le Havre mit Paris und London im Blick), damit
man erkennt, wo er liegt. Ein Ort mit einer Form oder einer historischen
Kartenüberlagerung wird um diese herum eingerahmt, aber nie näher als die
Stadt, in der er liegt. Formen behalten die Farbe und Füll-Deckkraft, die
sie im Editor für Kartenüberlagerungen bekommen haben, wie in der
Kartenansicht.

Die Eröffnungsfolie zeigt, wo die ganze Geschichte spielt: Die Karte
erfasst alle ihre Orte auf einmal, mit einem Punkt auf jedem. Ab dem
ersten Moment markiert eine Stecknadel den Ort der aktuellen Folie, und
eine Folie ohne Ort lässt die Karte, wo sie war, mit abgeblendeter
Stecknadel.

### Der Kartenschalter auf einem kleinen Bildschirm <a id="the-map-switch-on-a-small-screen"></a>

Während eine Geschichte abgespielt wird, sitzt der Kartenschalter
**Auto**, **Standard** und **Historisch** in der Mitte der Leiste oben.
Ist das Fenster zu schmal, als dass er zwischen den Titel der Geschichte
und die Schaltflächen rechts passt, wie auf einem Telefon, wandert er in
eine eigene Zeile direkt unter der Leiste, und die Folie rückt nach unten,
um Platz zu machen, sodass sich nichts überlappt.

### Den Text einer Folie formatieren <a id="formatting-a-slides-text"></a>

Der Text einer Folie kann **fett** und *kursiv* sein (die Schaltflächen
über dem Textfeld, oder direkt getipptes `**fett**` und `*kursiv*`).
Getippte Zeilenumbrüche bleiben beim Präsentieren erhalten, und eine
Leerzeile beginnt einen neuen Absatz. Nichts anderes wird als Formatierung
behandelt, sodass der Text in einer heruntergeladenen Geschichte genauso
aussieht wie hier.

### Eine Geschichte herunterladen <a id="downloading-a-story"></a>

**Herunterladen** neben **Präsentieren** speichert eine Geschichte als
eine einzige Datei `.story.zip`: Text, Daten und Orte jeder Folie, ihre
Fotos und alle Kartenformen und historischen Kartenüberlagerungen. Die
Datei braucht zum Öffnen nichts weiter: kein Gramps Connect, keinen
Server, kein Konto. Sie ist eine Momentaufnahme, also ändern spätere
Bearbeitungen Ihres Stammbaums eine bereits heruntergeladene Geschichte
nicht.

Fotos werden für die Bildschirmansicht verkleinert und in einem kompakten
Format gespeichert. Ihre versteckten Metadaten, etwa Kameradaten und
GPS-Position, werden entfernt. Ihre Originale im Stammbaum bleiben
unberührt.

Das Format ist offen und dokumentiert, sodass auch andere Programme
Geschichten erstellen und zeigen können. Spezifikation und Beispiele sind
im Projekt
[gramps-connect-stories](https://github.com/dsblank/gramps-connect-stories).

### Datenschutzoptionen beim Herunterladen <a id="privacy-options-when-downloading"></a>

Eine heruntergeladene Datei lässt die Zugriffskontrollen Ihres Stammbaums
hinter sich, daher fragt der Download-Dialog, was enthalten sein soll:

- **Als privat markierte Daten einschließen** (standardmäßig aus). Aus
  lässt Folien über private Ereignisse oder Personen weg, private Fotos
  und Kartenüberlagerungen sowie den Ort jeder Folie, deren Ort privat
  ist. Wird nur angezeigt, wenn Sie private Datensätze sehen dürfen; wenn
  nicht, wurden sie Ihnen nie geschickt.
- **Lebende Personen einschließen** (standardmäßig aus). Aus lässt Folien
  über alle weg, die noch leben könnten, und jedes Foto, auf dem sie zu
  sehen sind, nach derselben Regel wie die Exporte von Gramps selbst.
- **Datensatz-IDs einschließen** (standardmäßig aus). Fügt die Gramps-IDs
  der Ereignisse und Fotos der Geschichte hinzu, sodass jemand mit Zugriff
  auf Ihren Stammbaum die Datensätze wiederfinden kann.

Während Sie die Schalter ändern, zeigt der Dialog, wie viele Folien und
Fotos enthalten sein werden und was weggelassen wird. In eine Folie
geschriebener Text wird nie geändert, prüfen Sie also, dass er niemanden
erwähnt, den Sie weglassen. Eine Geschichte, die selbst von einer lebenden
oder privaten Person handelt, lässt sich erst herunterladen, wenn Sie den
passenden Schalter einschalten.

### Eine heruntergeladene Geschichte teilen <a id="sharing-a-downloaded-story"></a>

Eine heruntergeladene `.story.zip` ist eine einzige Datei, die Sie per
E-Mail schicken, auf einen USB-Stick legen oder über jeden
Dateifreigabedienst teilen können. Wer sie bekommt, kann sie im
[Gramps Connect Story Viewer](https://dsblank.github.io/gramps-connect-stories/)
öffnen, einer kostenlosen Webseite, die sie genau so abspielt wie
**Präsentieren**: Datei auswählen oder hineinziehen, dann mit den
Pfeiltasten oder durch Wischen zwischen den Folien wechseln. Die
Geschichte wird nie hochgeladen; sie bleibt auf dem eigenen Rechner.

Um eine Geschichte in einem Blog oder auf einer Familienwebsite zu
zeigen, bietet die Seite des Story Viewers ein kurzes Code-Stück zum
Einfügen.

### Eine Geschichte per Link teilen <a id="sharing-a-story-by-link"></a>

Liegt die Datei auf einer Website, kann der Story Viewer sie von dort
öffnen. Fügen Sie die Adresse der Datei unter **Eine Geschichte öffnen…**
in das Feld für einen Link zu einer .story.zip ein und wählen Sie **Link
öffnen**. Die Geschichte öffnet sich, und die Adresse der Seite selbst
wird zu einem direkten Link darauf: die Adresse des Viewers mit `?src=`
und der Adresse der Datei angehängt.

Während eine so geöffnete Geschichte läuft, kopiert **Link kopieren** in
der Leiste oben diesen Link, einschließlich der Folie, auf der Sie gerade
sind, sodass jeder, der ihn öffnet, dort beginnt. Eine Geschichte, die
aus einer Datei auf Ihrem Rechner geöffnet wurde, hat keinen Link zum
Teilen, daher wird die Schaltfläche nicht angezeigt.

Die Website, die die Datei bereithält, muss anderen Websites erlauben,
sie abzurufen. GitHub und GitHub Pages tun das; Freigabelinks von
Dropbox, Google Drive und OneDrive meist nicht, weil sie zu einer
Vorschauseite statt zur Datei führen. Lässt sie sich nicht abrufen, sagt
der Viewer das.

### Eine heruntergeladene Geschichte ändern <a id="changing-a-downloaded-story"></a>

Eine heruntergeladene Geschichte lässt sich ohne Gramps Connect ändern,
im [Story Editor](https://dsblank.github.io/gramps-connect-stories/edit.html)
oder mit **Bearbeiten**, während eine Geschichte im Story Viewer offen
ist. Sie können Titel, Daten und Text ändern, Fotos hinzufügen oder
austauschen, den Ort jeder Folie auf einer Karte setzen oder verschieben,
Formen zeichnen und Scans alter Karten darüberlegen sowie Folien
hinzufügen, entfernen oder umordnen. Die Vorschau neben dem Formular zeigt
jede Folie so, wie die Leser sie sehen werden.

Der Story Editor ist in der Sprache Ihres Browsers, wenn diese Deutsch,
Spanisch, Französisch oder Niederländisch ist, sonst auf Englisch.

**Speichern** schreibt die Änderungen in Chrome und Edge zurück in die
geöffnete Datei; andere Browser laden eine neue Kopie herunter. Nicht
gespeicherte Arbeit wird im Browser aufbewahrt, sodass das Schließen des
Tabs sie nicht verliert. Wie der Viewer arbeitet der Editor vollständig in
Ihrem Browser: Die Geschichte wird nie hochgeladen. Die einzige Ausnahme
ist **Bei Wikidata suchen**, das beim Anklicken den Namen eines Orts an
Wikidata schickt.

Dort gemachte Änderungen bleiben in dieser Datei und gelangen nie zurück
in Ihren Stammbaum. Ein erneuter Download der Geschichte erzeugt eine neue
Datei aus Ihrem Stammbaum, wie er dann ist, ohne diese Änderungen.

### Bildunterschriften und Bildnachweise <a id="photo-captions-and-credits"></a>

Beim Abspielen einer Geschichte erscheinen Bildunterschrift und
Bildnachweis jedes Fotos darunter, durch einen Punkt verbunden, und der
Nachweis wird genau so gezeigt, wie er geschrieben ist. Frühere Versionen
setzten vor jeden Nachweis ein „©“, was für gemeinfreie und frei
lizenzierte Fotos falsch war.

In Gramps Connect kommen beide aus dem Medien-Datensatz des Fotos, bei
jedem Anzeigen oder Herunterladen der Geschichte:

- **Bildunterschrift:** die Beschreibung des Mediums. Eine, die eigentlich
  ein Dateiname ist, wie `York_Cottage.jpg`, wird zu „York Cottage“
  aufgeräumt; ein Kamera-Dateiname wie `IMG_2041` ergibt keine
  Bildunterschrift.
- **Bildnachweis:** Gramps hat dafür kein Feld, daher wird er nach Namen
  aus den Attributen des Mediums gelesen. Ein Attribut **Credit** wird so
  verwendet, wie es geschrieben ist. Sonst wird der Nachweis aus
  **Author**, **Photographer**, **Creator**, **Artist** oder
  **Copyright**, dann **License**, dann **Source** zusammengesetzt, zum
  Beispiel „John Fielding · CC BY 2.0 · Wikimedia Commons“.

Im Story Editor können Sie Bildunterschrift und Bildnachweis jedes Fotos
selbst eintippen. Schreiben Sie den Nachweis so, wie es die Lizenz des
Fotos verlangt: zum Beispiel „Jane Smith · CC BY-SA 4.0 · Wikimedia
Commons“ für ein frei lizenziertes Foto oder „© Jane Smith“ für eines,
dessen Nutzung Ihnen erlaubt wurde.

## Ein Familienblog <a id="a-family-blog"></a>

Schreiben Sie eigene Beiträge mit Titel, Autor, freiem Text und Fotos.

Die Ansicht **Blog** in der Seitenleiste listet jeden Beitrag als
durchblätterbaren Feed im Magazinstil. Ein Klick auf Ansehen zeigt einen
im Vollbild. Der neueste Beitrag erscheint auch auf der Startseite.

Im Hintergrund ist ein Beitrag eine gewöhnliche Quelle mit dem Etikett
„Blog“ und seinem Text als angehängter Notiz, sodass er durchsuchbar und
bearbeitbar ist wie jeder andere Datensatz.

## Fotovergleiche <a id="photo-comparisons"></a>

Legen Sie zwei Fotos übereinander. Das ist nützlich für „Damals und
heute“-Paare oder zum Vergleich von Fotos derselben Person in
unterschiedlichem Alter.

## Fotos verschlagworten <a id="tagging-photos"></a>

Zeichnen Sie einen Bereich auf einem Foto ein, um zu markieren, wer oder
was dort abgebildet ist. Öffnen Sie das Foto im Vollbild und klicken Sie
auf ein verschlagwortetes Gesicht oder Objekt, um direkt zur Seite dieser
Person oder dieses Datensatzes zu springen.
