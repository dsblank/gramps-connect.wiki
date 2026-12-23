<!-- translated-from-sha: bb32295e5c27 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Gramplets) · [Español](Gramplets.es) · [Français](Gramplets.fr) · [Nederlands](Gramplets.nl) · [简体中文](Gramplets.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Gramplets und der Add-on-Store

Gramplets sind die Add-ons von Gramps Connect: kleine Python-Programme, die
den Stammbaum abfragen und ein Ergebnis zeigen, etwa eine Tabelle, ein
Diagramm, einfachen Text oder HTML. Wie du eigene schreibst, steht unter
[Gramplets schreiben](Writing-Gramplets.de).

![Das Gramplet „Sterbealter nach Jahrzehnt“ aus dem Gramplet-Store installieren und dann aus dem Menü „Gramplets“ starten: Es öffnet sich in einem eigenen Fenster und zeichnet sein Diagramm](images/gramplets.gif)

## Zwei Arten von Gramplets <a id="two-kinds-of-gramplet"></a>

- **Gramplets** laufen aus dem Menü **Gramplets**, in einem eigenen
  Fenster.
- **Ansichts-Gramplets** sitzen in einem Bereich unter einer Liste
  (Personen, Familien oder jeder andere Datensatztyp) und folgen dem, was
  du dort auswählst.

## Echtes Python, in deinem Browser <a id="real-python-in-your-browser"></a>

Jedes Gramplet ist echtes Python und läuft direkt in deinem Browser-Tab
unter [Pyodide](https://pyodide.org/) (zu WebAssembly kompiliertes
CPython), mit lokal gebauten Wheels des Datenmodells `gramps.gen.lib` von
Gramps selbst. Auf deinem Rechner wird nichts installiert, und auf keinem
Server läuft etwas. Siehe
[Architektur](Architecture.de#add-ons-run-python-in-the-browser).

Das heißt auch, dass jedes Gramplet bearbeitbar ist. Öffne eines im
Gramplet-Editor der App, und du siehst seinen echten Quelltext, den du
ändern kannst: wie ein Diagramm aussieht, wonach eine Abfrage sucht, oder
ein neues Gramplet von Grund auf, alles ohne die App zu verlassen.

## Wer Gramplets verwenden kann <a id="who-can-use-gramplets"></a>

Alle, die im Stammbaum angemeldet sind, können seine Gramplets
**ausführen**. Nur der **Eigentümer** des Stammbaums oder ein
**Administrator** der Seite kann sie **schreiben**: eines anlegen, seinen
Code bearbeiten oder eines über den Store installieren, aktualisieren oder
entfernen. Für alle anderen erscheinen der Store, **Neues Gramplet …** und
die Stifte zum Bearbeiten nicht.

| Rolle | Gramplets ausführen | Gramplets schreiben / installieren |
|---|---|---|
| Gast | ✓ (außer vertraulichen) | — |
| Mitglied | ✓ | — |
| Beitragender | ✓ | — |
| Bearbeiter | ✓ | — |
| Eigentümer | ✓ | ✓ |
| Administrator | ✓ | ✓ |

### Warum Schreiben Eigentümerrechte braucht <a id="why-writing-needs-owner-rights"></a>

Der Code eines Gramplets läuft im Browser aller, die es verwenden. Ihn zu
ändern betrifft also den Stammbaum für alle, nicht nur die eigenen
Änderungen. Dafür braucht es mehr als die üblichen Rechte eines
Bearbeiters.

### Vertrauliche Gramplets <a id="private-gramplets"></a>

Ein Gramplet wird als gewöhnliches Medienobjekt mit dem Etikett
*Gramplet* gespeichert, also gelten die üblichen Regeln für
Vertraulichkeit: Ist es als vertraulich markiert, sehen Gäste es nicht.

### Gramplets, die Daten ändern <a id="gramplets-that-change-data"></a>

Nur Eigentümer oder Administratoren können **Datenänderungen erlauben**
für ein Gramplet einschalten (siehe [Daten ändern](#changing-data)). Alle
können ein solches Gramplet öffnen und eine **Vorschau** dessen sehen, was
es ändern würde; dabei wird nichts gespeichert. Seine Änderungen zu
**speichern** braucht die Rechte eines **Bearbeiters** oder mehr (die
eigenen Rechte des Servers zum Hinzufügen, Bearbeiten und Löschen), für
Gäste, Mitglieder und Beitragende ist die Schaltfläche **Diese Änderungen
speichern** also deaktiviert.

## Der Gramplet-Store <a id="the-gramplet-store"></a>

Der Store ist ein Katalog in der App: Öffne ihn über
**Gramplets → Gramplet-Store …**. Jeden Eintrag installierst, aktualisierst
oder entfernst du mit einem Klick.

Jeder Eintrag hat ein Bild des Gramplets bei der Arbeit, sodass du vor dem
Installieren siehst, was es tut. Klicke auf das Bild, um es in voller Größe
zu sehen; dort vergrößern das Mausrad oder zwei Finger, und Escape führt
zurück zum Store.

Der Store zeigt die Beschreibung jedes Eintrags, nicht seinen Code. Ein
Gramplet wird erst heruntergeladen, wenn du es installierst oder
aktualisierst, und vorher mit dem Eintrag im Store abgeglichen, sodass
genau das installiert wird, was veröffentlicht wurde. Um den Code eines
Gramplets zu lesen, installiere es und öffne es im Gramplet-Editor.

Ein aus dem Store installiertes Gramplet behält den Namen der Person, die
es geschrieben hat; er steht im Gramplet-Editor unter seinem Namen.

Jeder Eintrag zeigt außerdem seine Lizenz, einen Hilfelink zu einer Seite
über seine Verwendung und, wenn vorhanden, einen Link zu seiner
Startseite, wo sein Code liegt und Probleme gemeldet werden. Ein Eintrag,
der Code aus dem Repository von jemand anderem enthält, nennt dieses
Repository und die genaue Version daraus (einen Commit), damit klar ist,
dass der Code von dort stammt und was verpackt wurde. Ein Eintrag, der ein
neueres Gramps Connect braucht, sagt das und lässt sich erst nach einem
Update installieren oder aktualisieren.

Ein Gramplet zu entfernen oder zu aktualisieren lässt sich wie jede andere
Änderung über den Verlauf rückgängig machen.

### Ein Gramplet im Store finden <a id="finding-a-gramplet-in-the-store"></a>

Der Store beginnt mit **Neu oder zu aktualisieren**: Gramplets, die in
diesem Stammbaum noch nicht installiert sind, und installierte mit einer
neueren Version, die zuerst kommen. Wähle **Installiert** oder **Alles**, um
die anderen zu sehen.

Die zweite Zeile wählt, wofür ein Gramplet ist. Die unter **Allgemein**
öffnen sich über das Menü Gramplets in einem eigenen Fenster. **Personen**,
**Familien** und die übrigen zeigen die Ansichts-Gramplets, die du unter
dieser Liste hinzufügen kannst, auch die, die unter jeder Liste
funktionieren.

Die beiden Zeilen und das Suchfeld wirken zusammen: **Neu oder zu
aktualisieren** mit **Personen** zeigt nur, was für die Personenliste neu
ist. Die Zahl neben jeder Auswahl sagt, wie viele sie zeigen würde. **Diese
installieren**, **Diese aktualisieren** und **Diese entfernen** gelten nach
einer Rückfrage für die gerade gezeigten Gramplets.

### Nach dem Installieren <a id="after-installing"></a>

- Ein installiertes Gramplet erscheint sofort im Menü **Gramplets**,
  nach seiner Kategorie gruppiert.
- Ein installiertes Ansichts-Gramplet wird mit dem **+** im Bereich
  **Ansichts-Gramplets** einer Liste zu dieser Liste hinzugefügt.

### Hilfe zu einem Gramplet <a id="help-for-a-gramplet"></a>

Jedes Gramplet hat eine Schaltfläche **?**, auf seinem Reiter unter einer
Liste und in der Titelleiste seines Fensters. Sie öffnet eine kurze
Hilfeseite zu diesem Gramplet: was es tut, wie man es benutzt und wie man
liest, was es zeigt, etwa was die Farben und Markierungen in einem
Diagramm bedeuten. Darunter stehen, wer es geschrieben hat, seine Version
und ein Link **Weitere Hilfe**, wenn es anderswo eine eigene Seite hat.

Die Hilfe ist in deiner Sprache, wenn der Verfasser des Gramplets sie
übersetzt hat, sonst auf Englisch. Sie ist Teil des installierten
Gramplets und funktioniert daher auch ohne Verbindung zum Store.

Wenn du ein eigenes Gramplet schreibst, tippe seine Hilfe in das Feld
**Hilfe** auf dem Reiter **Einstellungen** des Editors (siehe unten). Ein
Gramplet ohne geschriebene Hilfe zeigt trotzdem seine Beschreibung.

### Neue Gramplets ohne Update <a id="new-gramplets-without-upgrading"></a>

Der Store wird getrennt von den Releases von Gramps Connect
veröffentlicht. Der Katalog ist statischer Inhalt
([`gramplet-store/`](https://github.com/dsblank/gramps-connect/tree/main/gramplet-store)
im Repository), den die laufende App abruft, nicht Teil des App-Builds.
Neue Gramplets können also erscheinen, ohne dass jemand Gramps Connect
aktualisiert.

### Von neuen Gramplets erfahren <a id="hearing-about-new-gramplets"></a>

Gramps Connect prüft den Store kurz nach dem Start im Hintergrund und
danach einmal täglich, solange es offen ist. Es sucht nach Gramplets, die
seit deinem letzten Besuch im Store hinzugekommen sind, und nach neueren
Versionen der in diesem Stammbaum installierten. Benachrichtigt werden nur
die, die Gramplets installieren dürfen (Eigentümer und Administratoren).

Gibt es etwas Neues, sagt eine kleine Meldung das, mit einer Schaltfläche
**Store öffnen**, die direkt in den Store führt. Außerdem erscheint ein
Punkt am Menü **Gramplets** und eine Zahl neben **Gramplet-Store …**. Den
Store zu öffnen lässt beides verschwinden.

Was du schon gesehen hast, merkt sich jeder Rechner (und jeder Browser
darauf) für jeden Stammbaum. Die erste Prüfung auf einem Rechner oder in
einem Stammbaum, den du dort noch nie geöffnet hast, kann daher nicht
wissen, was du anderswo gesehen hast. Sie behandelt alles, was schon im
Store ist, als bekannt, damit eine neue Installation nicht über alle
Gramplets auf einmal benachrichtigt wird, und meldet nur Updates für in
diesem Stammbaum installierte Gramplets. Gramplets, die nach dieser ersten
Prüfung in den Store kommen, sind wie gewohnt Neuigkeiten.

Um die Prüfung abzuschalten, schalte **Nach Neuigkeiten zu Gramps Connect
suchen** unter **Einstellungen → Allgemein** aus. Das schaltet auch die
Prüfung auf neue Blogbeiträge im Menü **Hilfe** ab und gilt nur für
diesen Browser.

### Für welche Listen ein Ansichts-Gramplet gedacht ist <a id="which-lists-a-view-gramplet-is-for"></a>

Jedes Ansichts-Gramplet sagt, unter welchen Listen es hinzugefügt werden
kann: einer (die meisten sind für Personen), einigen oder allen. Der Store
zeigt das neben seinem Namen, etwa **Person** oder **Person, Familie**,
oder **Alles**.

Wenn du eigene schreibst, wähle sie im Gramplet-Editor unter
**Ansichten**. Wähle so viele, wie sinnvoll sind, oder lass das Feld leer
für jede Liste.

### Beziehungsdiagramme in eigenen Gramplets <a id="relationship-charts-in-your-own-gramplets"></a>

Das [Beziehungsdiagramm](Charts.de#relationship-chart) ist Teil der App, also
kann jedes Gramplet eines zeigen. `db.get_relationship_paths()` findet die
Ketten zwischen zwei Personen. Jede Kette listet jede Person darauf, wie
sie mit der Person davor verbunden ist, und eine Bezeichnung, wie sie mit
der ersten Person verwandt ist. `relationship_chart(paths)` zeichnet eine
Kette, oder mehrere mit Schaltflächen zum Blättern. Optionen beschränken
die Suche auf Blutsverwandte (`blood_only=True`), auf weniger Glieder
(`depth`) oder auf weniger Ketten (`max_paths`). Ein Pfad sind einfache
Daten, ein Gramplet kann also vorher die Bezeichnung jeder Karte ändern
oder einen eigenen Pfad bauen. Siehe die Hilfe **Ein Gramplet schreiben**
im Editor.

### Eine Person in einer Zeichnung anklicken <a id="clicking-a-person-in-a-drawing"></a>

In der Zeichnung eines Gramplets mit Personen, etwa einem Stammbaum,
öffnet ein Klick auf eine Person ein kleines Fenster neben ihr. Es zeigt
ihre verzeichnete Geburt, Ehen und ihren Tod mit Daten und Orten und zwei
Schaltflächen: **Person bearbeiten** öffnet ihren Bearbeitungsdialog, und
**Diese Person zur Wurzel machen** wählt sie aus, sodass ein Gramplet, das
der Auswahl folgt, sich um sie herum neu zeichnet.

Ein Doppelklick auf eine Person macht sie sofort zur Wurzel. Ein Klick
irgendwo anders oder Escape schließt das Fenster.

### Eine Zeichnung vergrößern <a id="zooming-a-drawing"></a>

Die Zeichnung eines Gramplets hat in ihrer Ecke Schaltflächen zum
Verkleinern (−), Vergrößern (+) und Einpassen (⤢). Um mit der Maus zu
zoomen, halte Strg (oder ⌘ auf einem Mac) und dreh das Mausrad, oder
verwende zwei Finger auf einem Trackpad. Zieh die Zeichnung, um sie zu
verschieben.

Das Mausrad allein scrollt das Gramplet, wie überall sonst, und auch die
Pfeiltasten nach oben und unten scrollen es, nachdem du in das Gramplet
geklickt hast. Wieder durch die Liste bewegst du dich mit ihnen, sobald du
erneut auf die Liste klickst.

### Eine Zeichnung als Bild speichern <a id="saving-a-drawing-as-an-image"></a>

Die Zeichnung eines Gramplets hat neben ihren Zoomschaltflächen eine
Schaltfläche **Bild exportieren** (⭳), dieselbe wie bei Stammbaum- und
Fächerdiagramm. Sie speichert die Zeichnung als SVG, PNG, JPEG oder PDF.

Wähle **Ganzes Diagramm**, um die ganze Zeichnung zu speichern, egal wie
sie auf dem Bildschirm gezoomt oder verschoben ist, oder **Aktuelle
Ansicht**, um nur das Sichtbare zu speichern.

### Eigene Fenster und Dialoge <a id="your-own-popups-and-dialogs"></a>

Ein Gramplet kann eigene Inhalte zeigen, wenn in seiner Zeichnung eine
Person angeklickt wird. Gib der Zeichnung einen Schlüssel,
`html(svg, key="chart")`; im Lauf, den der Klick startet, liefert dieser
Aufruf das Handle der angeklickten Person, statt dass die App ihr Fenster
zeigt.

Um etwas in einem Dialog zu zeigen, versieh eine Funktion mit
`@st.dialog("Titel")`, wie in Streamlit. Was die Funktion schreibt
(`print()`, `html()`, Tabellen, Schaltflächen und andere Bedienelemente),
erscheint beim Aufruf in einem Dialog:

```python
@st.dialog("Person")
def show(handle):
    person = sync_db.get_person_from_handle(handle)
    print(person.get_primary_name().get_name())

clicked = html(svg, key="chart")
if clicked:
    show(clicked)
```

### Bibliografien in eigenen Gramplets <a id="bibliographies-in-your-own-gramplets"></a>

Wie das Beziehungsdiagramm zeichnet die App auch eine Bibliografie, also
kann jedes Gramplet eine zeigen: `bibliography(citations, title=None)`
nimmt eine Fundstelle oder eine Liste davon (Citation-Objekte, Datensätze
aus `citations()` oder ihre Handles) und listet sie so auf, wie die
Berichte von Gramps Endnoten drucken. Jede Quelle erscheint einmal,
nummeriert, mit ihren Fundstellen darunter mit Buchstaben:

```
1. "St Peter's Parish Register", Leeds
   a. p. 12, no. 96 - 3 May 1820
   b. p. 40, no. 311 - 9 June 1823 [High]
2. Jane Doe, "A History of Leeds", London: Smith & Co., 1890
   a. p. 45
```

Jede Fundstelle wird genau so geschrieben, wie ihre eigene **Formatierte
Fundstelle** sie zeigt: ihr Text von Hand oder das für sie, ihre Quelle
oder den Stammbaum gewählte Format (siehe [Fundstellen](Citations.de)). Eine
Fundstelle mit Text von Hand ist ein eigener Eintrag, da ihr Text die
Quelle schon nennt.

Die Liste ist genauso sortiert wie **Fundstellen** neben einem Datensatz:
Quellen nach ihrem Aufbewahrungsort, dann nach Titel, und die Fundstellen
jeder Quelle nach Datum, dann nach Seite. Eine Quelle ohne
Aufbewahrungsort kommt nach denen mit einem, eine undatierte Fundstelle
nach den datierten. Eine Signatur kann in der ausgeschriebenen Fundstelle
vorkommen, ändert aber die Reihenfolge nicht, und die Reihenfolge, in der
das Gramplet die Fundstellen übergibt, auch nicht. Wiederholungen
erscheinen einmal, eine Fundstelle, die die lesende Person nicht sehen
darf, wird weggelassen, und **Kopieren** kopiert die ganze Liste,
einschließlich Kursivschrift. Die Nummer einer Quelle und der Buchstabe
einer Fundstelle sind Links: Ein Klick öffnet dasselbe Menü, das ein
Datensatz in der Tabelle eines Gramplets bietet, z. B. **In Quellen
öffnen** oder **In Fundstellen öffnen**. Das Ansichts-Gramplet
**Bibliografie** im Store ist ein vollständiges Beispiel.

### Diagramme in eigenen Gramplets <a id="charts-in-your-own-gramplets"></a>

Ein Gramplet kann Diagramme zeigen, und die App zeichnet sie für dich.
Für ein interaktives Diagramm baue eine
[Plotly](https://plotly.com/python/)-Figur und gib sie mit `print()` aus:

```python
import plotly.graph_objects as go
fig = go.Figure(go.Bar(x=["Geburten", "Hochzeiten", "Todesfälle"], y=[42, 18, 37]))
fig.update_layout(title="Ereignisse nach Typ")
print(fig)
```

Das Diagramm erscheint mit dem üblichen Zoomen, Verschieben und
Darüberfahren von Plotly und passt sich seinem Fenster an. Für ein
stehendes Bild gib eine [Matplotlib](https://matplotlib.org/)-Figur
genauso mit `print()` aus, oder übergib das eigene SVG eines
[pygal](https://www.pygal.org/)-Diagramms an `html()`:

```python
import pygal
chart = pygal.Bar()
chart.title = "Ereignisse nach Typ"
chart.add("Anzahl", [42, 18, 37])
html(chart.render(is_unicode=True))
```

Neben Diagrammen zeigt `html(markup)` dein eigenes formatiertes HTML oder
SVG und Bilder (auch solche, die du im Gramplet baust und als Data-URL
übergibst). Links in diesem Markup funktionieren auch: Ein Link auf einen
Datensatz (`#/person/…`) öffnet ihn in der App, und ein Link auf eine
fremde Seite (etwa die Webadresse oder DOI einer Quelle) öffnet sich in
einem neuen Tab. Das Gramplet **Pygal-Diagramme** im Store ist ein
vollständiges Beispiel.

### Deine Einstellungen in eigenen Gramplets <a id="your-preferences-in-your-own-gramplets"></a>

Ein Gramplet, das den eigenen Code von Gramps verwendet, zeigt Namen und
Orte und entscheidet, wer vermutlich noch lebt, genauso wie der Rest der
App. Vor jedem Lauf werden die Einstellungen des Stammbaums als dessen
eigene Einstellungen an Gramps übergeben:

- **Lebende Personen**: die Altersgrenze für Lebende, die Gramps-Code als
  `config.get("behavior.max-age-prob-alive")` liest.
- **Namen**: das Namensformat, sodass die Namensanzeige von Gramps
  (`gramps.gen.display.name.displayer`) Namen genauso schreibt. Die eigenen
  Namensformate des Stammbaums kommen mit, ein Name, der auf eine bestimmte
  Weise angezeigt werden soll, wird es also weiterhin.
- **Orte**: ob Orte aus ihrer Hierarchie geschrieben werden und welches
  Ortsformat, sodass die Ortsanzeige von Gramps
  (`gramps.gen.display.place.displayer`) zu den Ortstiteln der App passt.
- **Daten**: wie weit ein „um“-Datum reicht
  (`config.get("behavior.date-about-range")`). Das gewählte Datumsformat
  lässt sich als `config.get("preferences.date-format")` lesen, aber die
  eigene Datumsanzeige von Gramps gibt es in Gramplets noch nicht.

Gramps Desktop liest dieselben Einstellungen aus seinen eigenen
Einstellungen, so geschriebener Gramplet-Code verhält sich also in beiden
gleich.

## Der Gramplet-Editor <a id="the-gramplet-editor"></a>

**Neues Gramplet …** im Menü **Gramplets**, **Neues Ansichts-Gramplet
erstellen** im Bereich einer Liste und der Stift (✎) an einem vorhandenen
Gramplet öffnen alle den Gramplet-Editor.

### Einstellungen und Code <a id="settings-and-code"></a>

Der Editor hat zwei Reiter. **Einstellungen** enthält den Namen, die Art
(ein Gramplet in einem eigenen Fenster oder ein Ansichts-Gramplet unter
einer Liste), die Beschreibung und seine **Hilfe**: wie man es benutzt,
gezeigt über seine Schaltfläche **?**, in Markdown geschrieben
(`**fett**`, Listen, `[Links](https://…)`). Ein Gramplet hat dort außerdem
seine Kategorie und **Datenänderungen erlauben**. Ein Ansichts-Gramplet
hat seine **Ansichten** und ob es neu läuft, wenn sich Auswahl oder Filter
ändern.

**Code** enthält den Code selbst, **Ausführen** und das Ergebnis. Ein
neues Gramplet öffnet sich auf **Einstellungen**, damit du es zuerst
benennen kannst, ein vorhandenes auf **Code**. Ist der Name schon von
einem anderen Gramplet vergeben, wird der Reiter **Einstellungen** rot,
und Speichern wartet, bis du ihn änderst.

### Mit Datensätzen ausprobieren <a id="trying-it-on-records"></a>

Über dem Code stehen drei Auswahlfelder für die Liste, auf der ein
Gramplet normalerweise laufen würde, damit du eines, das mit einem
ausgewählten Datensatz arbeitet, ausprobieren kannst, ohne es vorher zu
speichern:

- **Auf Liste ausführen** wählt die Liste, etwa Personen oder Familien.
  Ein Ansichts-Gramplet bietet nur seine eigenen Ansichten an. Ein
  Gramplet in einem eigenen Fenster kann auch mit **Keine Liste** laufen.
- **Ausgewählt** wählt die auf dieser Liste ausgewählten Datensätze.
  Tippe, um nach weiteren zu suchen. Der erste ist das, was
  `get_selected()` dem Code liefert, und alle zusammen sind
  `get_selection()`.
- **Filter** wählt den auf die Liste angewandten Filter, aus ihren
  gespeicherten Filtern, eingebauten Filtern und eigenen Regeln. Er ist
  das, was `get_filter()` dem Code liefert.

Der Editor beginnt mit der Liste, aus der du ihn geöffnet hast, wenn dort
etwas ausgewählt oder gefiltert ist. Sonst beginnt er mit Personen, mit der
in der Personenliste ausgewählten Person, deiner Hauptperson oder sonst
der ersten Person. Jede andere Liste beginnt mit ihrem eigenen
ausgewählten Datensatz oder sonst mit ihrem ersten. Jede Liste behält,
was du auf ihr gewählt hast, solange der Editor offen ist. Sobald du
**Ausführen** gedrückt hast, führt jede Änderung an einem der drei Felder
den Code erneut aus.

## Ergebnistabellen <a id="result-tables"></a>

Viele Gramplets zeigen ihr Ergebnis als Tabelle. Diese funktionieren im
Reiter eines Ansichts-Gramplets und im eigenen Fenster eines Gramplets
gleich.

### Links auf Datensätze <a id="links-to-records"></a>

Ein Datensatz in einer Tabelle ist ein Link, beschriftet wie überall sonst
in der App, etwa in der Liste **Verwiesen von** eines Datensatzes: zuerst
seine Gramps-ID, dann der Name einer Person, die Eltern einer Familie,
Typ und Datum eines Ereignisses oder Quelle und Seite einer Fundstelle.
Namen und Daten folgen den **Einstellungen** des Stammbaums.

Ein Link auf eine Familie zeigt die Namen ihrer Eltern, auch wenn das
Gramplet nur die Familie selbst abgefragt hat. Die App sucht die Namen,
wenn das Gramplet fertig ist, die Teilergebnisse eines langen Laufs zeigen
also eventuell bis dahin nur „Familie“.

Ein Klick auf den Link öffnet ein Menü, das den Datensatz in seiner Liste
öffnet oder ihn auf der Karte, der Zeitleiste oder im Stammbaum zeigt.

## Der Bereich „Ansichts-Gramplets“ <a id="the-view-gramplets-panel"></a>

Auf jeder Liste (Personen, Familien, Ereignisse, …) erscheinen die
hinzugefügten Ansichts-Gramplets als Reiter in einem einklappbaren Bereich
**Ansichts-Gramplets** unter der Tabelle.

Der Bereich ist zunächst eingeklappt, und ein Ansichts-Gramplet läuft nur,
solange der Bereich offen ist: Ihn aufzuklappen führt den gewählten Reiter
aus. Den Bereich eingeklappt zu lassen kostet nichts, da kein Python
geladen wird, bis du ihn öffnest.

Der erste Lauf einer Sitzung lädt außerdem die Python-Laufzeit im
Browser und kann daher ein paar Sekunden dauern. Spätere Läufe sind
schnell.

### Ein Ansichts-Gramplet größer ansehen <a id="a-bigger-view-of-a-view-gramplet"></a>

Klicke auf ⤢ am rechten Ende der Reihe der Reiter, um das gewählte in einem
eigenen schwebenden Fenster zu öffnen, derselben Art, die ein Gramplet
bekommt: Ziehe es an seiner Titelleiste, ändere seine Größe an jeder Kante
oder Ecke oder maximiere es. Dein Browser merkt sich Fenstergröße und
-position jedes Ansichts-Gramplets einzeln.

Minimiere es (▾), und es wird zu einem Chip unten am Bildschirm, neben
minimierten Gramplet-Fenstern. Ein Klick auf den Chip holt es zurück.

### Mehrere Ansichts-Gramplets gleichzeitig offen <a id="several-view-gramplets-open-at-once"></a>

Jedes Ansichts-Gramplet bekommt sein eigenes Fenster, du kannst also
mehrere nebeneinander offen haben. Das Fenster bleibt bei seinem
Ansichts-Gramplet: Ein Wechsel zu einem anderen Reiter lässt es offen und
zeigt den neuen Reiter im Bereich, wo du auch ihn in einem eigenen Fenster
öffnen kannst. Jedes Fenster aktualisiert sich immer dann, wenn sein
Ansichts-Gramplet es im Bereich täte, etwa wenn du eine andere Zeile in
der Liste wählst.

Du kannst den Bereich einklappen, um der Liste ihren Platz zurückzugeben,
und die Fenster offen lassen. Schließe ein Fenster oder klicke auf seinem
Reiter auf **Hier zeigen**, um sein Ergebnis wieder in den Bereich zu
holen. Ein Fenster schließt sich auch, wenn du zu einer Liste gehst, der
dieses Ansichts-Gramplet nicht hinzugefügt ist, oder es aus der Liste
entfernst.

## Gramplets in einem eigenen Fenster <a id="gramplets-in-their-own-window"></a>

Ein Gramplet (im Unterschied zu einem Ansichts-Gramplet) ist an keine
Liste gebunden. Wähle eines aus dem Menü **Gramplets**, das sie nach
Kategorie in Untermenüs gruppiert, sobald es mehr als eine gibt, und es
öffnet sich in einem schwebenden Fenster.

### Ausführen <a id="running"></a>

Ein Gramplet läuft, sobald sich sein Fenster öffnet. Eines, das zuerst
Eingaben braucht, etwa einen Nachnamen oder eine Zahl von Generationen,
zeichnet eigene Felder und eine Schaltfläche **Ausführen**, mit denselben
Elementen wie Ansichts-Gramplets.

Gramplets, die Daten ändern (im Menü mit ✎ markiert), zeigen nur eine
Vorschau, bis du darunter auf **Diese Änderungen speichern** klickst.
Siehe [Daten ändern](#changing-data).

### Die Liste dahinter <a id="the-list-behind-it"></a>

Ist in der Hauptansicht eine Liste offen, sieht das Gramplet deren
ausgewählten Datensatz und deren aktuellen Filter, so wie sie beim Start
des Laufs waren. Danach woandershin zu gehen ändert einen laufenden Lauf
nicht.

### Fortschritt und Abbrechen <a id="progress-and-cancel"></a>

Ein längeres Gramplet zeigt einen Fortschrittsbalken, während es
arbeitet. **Abbrechen** stoppt es sofort und behält, was es bis dahin
erzeugt hat.

### Weiterarbeiten, während es läuft <a id="working-while-it-runs"></a>

Minimiere ein Fenster (▾), und es wird zu einem kleinen Chip unten am
Bildschirm, der zeigt, wie weit es ist; der Lauf geht weiter. Wenn ein
minimiertes Gramplet fertig ist, bekommst du eine Benachrichtigung mit
einer Schaltfläche **Zeigen**.

Mehrere Gramplets können gleichzeitig laufen (bis zu fünf Fenster), jedes
unabhängig, und sie bleiben offen, während du zwischen Ansichten wechselst.

### Seinen Code bearbeiten <a id="editing-its-code"></a>

Für den Eigentümer des Stammbaums oder einen Administrator der Seite hat
die Titelleiste des Fensters einen Stift (✎), der den Gramplet-Editor
öffnet. Speichern startet das Fenster mit deinen Änderungen neu.

### Tab-Vervollständigung in Abfragen <a id="tab-completion-in-queries"></a>

Im Gramplet-Editor bekommen die Abfragetexte, die du an `people()`,
`families()` und die anderen Datensatzfunktionen sowie an
`filter("Person", ...)`, `count(...)` und `db.get_number_of(...)`
übergibst, dieselbe Tab-Vervollständigung wie das GOQL-Suchfeld (siehe
[Suche und Filter](Search-and-Filters.de#tab-completion-in-goql-search)). Der
Datensatztyp ergibt sich aus der Funktion oder aus dem ersten Argument
von `filter()`. Die Liste öffnet sich direkt am Cursor.

Überall sonst im Code rückt Tab wie gewohnt ein. Innerhalb eines
`"..."`-Textes wird ein vorgeschlagenes Anführungszeichen zu `'`, damit es
deinen Python-Text nicht beendet. Teile von f-Strings wie `{surname}`
werden als Werte behandelt.

### Schließen <a id="closing"></a>

Um ein Gramplet von vorn auszuführen, schließe sein Fenster und wähle es
erneut aus dem Menü. Ein Fenster zu schließen, das noch läuft, fragt
vorher nach, ebenso das Verlassen oder Neuladen der Seite. Den Browser-Tab
zu schließen stoppt jeden Lauf.

Ergebnisse werden nur im Fenster gezeigt; sie werden noch nirgends
gespeichert.

## Daten ändern <a id="changing-data"></a>

Ein Gramplet (nie ein Ansichts-Gramplet) kann Datensätze ändern und
löschen, sobald **Datenänderungen erlauben** dafür eingeschaltet ist.
Solche Gramplets sind im Menü mit ✎ markiert, und nichts, was sie tun,
wird gespeichert, bevor du darum bittest.

### Zuerst eine Vorschau <a id="preview-first"></a>

Das Öffnen des Fensters zeigt eine Vorschau. Nichts wird gespeichert;
unter der Ausgabe listet ein gelber Kasten **Vorschau** jeden Datensatz,
der hinzugefügt oder geändert würde, mit altem und neuem Wert jedes
geänderten Feldes, und jeden Datensatz, der gelöscht würde, mit der Zahl
anderer Datensätze, die noch auf ihn verweisen. Ein Feld, das auf einen
anderen Datensatz zeigt, etwa ein Etikett oder einen Ort, zeigt dessen
Namen, auch wenn derselbe Lauf diesen Datensatz erst anlegt (etwa ein
neues Etikett).

Eine Änderung an einem der eigenen Felder oder Schaltflächen des
Gramplets (ein zu verwendendes Etikett, ein zu suchender Name)
aktualisiert die Vorschau. Das speichert nie etwas, auch nicht direkt nach
einem Speichern.

### Diese Änderungen speichern <a id="save-these-changes"></a>

Hast du die Vorschau gelesen, speichert **Diese Änderungen speichern**
darunter genau das: Das Gramplet läuft noch einmal, mit denselben
Entscheidungen und derselben Liste dahinter, diesmal echt. Würde die
Vorschau nichts ändern, gibt es keine Schaltfläche.

Jede Gruppe von Änderungen wird als eine Transaktion gespeichert,
erscheint also als ein Eintrag im Verlauf des Stammbaums. Solange das
Ergebnis eines speichernden Laufs gezeigt wird, sagt die Titelleiste
**Änderungen werden gespeichert**, und der Kasten unter der Ausgabe wird
grün und markiert jede Gruppe als *gespeichert*.

Lehnt der Server eine Gruppe ab, meist weil jemand anderes einen ihrer
Datensätze geändert hat, nachdem das Gramplet ihn gelesen hatte, wird
nichts von dieser Gruppe gespeichert, der Lauf bricht mit einem Fehler ab,
und Gruppen, die vorher gespeichert wurden, bleiben gespeichert.

### Rückgängig <a id="undo"></a>

Nach dem Speichern zeigt das Fenster, wie viele Gruppen gespeichert
wurden, und unter der Ausgabe eine Schaltfläche **Rückgängig machen**, die
sie zurücknimmt, die letzte zuerst. Rückgängig machen verweigert eine
Gruppe, deren Datensätze inzwischen jemand geändert hat, statt diese
Änderungen zu überschreiben. Es wird nur für das aktuelle Ergebnis des
Fensters angeboten: Eine Änderung an einem Feld des Gramplets oder das
Schließen seines Fensters beendet es.

Wie man ein Gramplet schreibt, das Daten ändert, steht unter
[Gramplets schreiben](Writing-Gramplets.de#changing-data-from-code).

## Gramplets mit mehreren Dateien <a id="gramplets-with-several-files"></a>

Die meisten Gramplets sind ein einziges Stück Code, direkt im
Gramplet-Editor geschrieben und geändert. Ein größeres kann aus mehreren
Python-Dateien bestehen, so wie ein Add-on für Gramps Desktop ein Ordner
voller Dateien ist. Sein Code kann dann seine eigenen Dateien beim Namen
importieren.

### Eines hinzufügen <a id="adding-one"></a>

Ein solches Gramplet ist eine ZIP-Datei mit `gramplet.json` (Name, Art,
Ansichten und andere Einstellungen), `gramplet.py` (dem Code, der läuft)
und seinen weiteren Dateien. Der Eigentümer des Stammbaums oder ein
Administrator der Seite fügt es mit **Gramplets → Gramplet-ZIP
hochladen …** hinzu. Es wird wie jedes andere Gramplet im Stammbaum
gespeichert, alle, die den Stammbaum nutzen, haben es also, und beim
Ausführen wird nichts von anderswo heruntergeladen. Rückgängig machen geht
wie bei jeder anderen Änderung über den Verlauf.

Nennt seine `gramplet.json` keinen `author`, wirst du sein Verfasser, wie
bei einem Gramplet, das du im Editor schreibst.

### Eines ändern <a id="changing-one"></a>

Der Gramplet-Editor ändert Name, Beschreibung, Ansichten und andere
Einstellungen sowie den eigenen Code (`gramplet.py`) genau wie bei jedem
Gramplet: Bearbeite ihn, probiere ihn mit **Ausführen** aus und speichere.
Speichern schreibt die Änderung zurück in die ZIP-Datei.

Eine Liste **Datei** wählt, welche seiner Dateien du ansiehst. Die anderen
Dateien werden gezeigt, lassen sich im Editor aber nicht ändern. Um eine
davon zu ändern, ändere die Dateien und lade eine neue ZIP-Datei hoch.

Zwei Gramplets können beide eine Datei gleichen Namens haben, etwa
`utils.py`. Jedes sieht nur seine eigene.

## Was Gramplets noch nicht können <a id="what-gramplets-cant-do-yet"></a>

Für andere Arten von Gramps-Add-ons (Werkzeuge, Berichte) gibt es noch
keine Entsprechung. Den aktuellen Stand dazu findest du unter
[Roadmap und bekannte Einschränkungen](Roadmap.de).
