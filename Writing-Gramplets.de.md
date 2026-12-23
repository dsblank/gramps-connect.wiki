<!-- translated-from-sha: 5d7a007e4a57 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Writing-Gramplets) · [Español](Writing-Gramplets.es) · [Français](Writing-Gramplets.fr) · [Nederlands](Writing-Gramplets.nl) · [简体中文](Writing-Gramplets.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Gramplets schreiben

Wie du dein eigenes [Gramplet](Gramplets.de) schreibst und im Gramplet-Store
veröffentlichst. Nur Besitzer eines Stammbaums oder Administratoren der
Seite können Gramplets anlegen oder bearbeiten (siehe
[Wer Gramplets verwenden kann](Gramplets.de#who-can-use-gramplets)).

## Erste Schritte <a id="getting-started"></a>

Der Code eines Gramplets läuft in einer abgeschotteten Umgebung, in der
schon eine Reihe von Funktionen und Objekten bereitsteht. Um an den
Stammbaum zu kommen, sind also keine Importe nötig.

Das Verzeichnis
[`gramplet_examples/`](https://github.com/dsblank/gramps-connect/tree/main/gramplet_examples)
im Repository ist ein nummerierter Rundgang durch die Schnittstelle, vom
Einfachsten zum Fortgeschrittensten. Dieselbe Referenz gibt es in der App,
über die Hilfeschaltfläche (i) „Ein Gramplet schreiben“ im Gramplet-Editor.

## Das kleinste nützliche Gramplet <a id="the-smallest-useful-gramplet"></a>

```python
matches = people(
    "gender == Person.MALE and birth.date.sortval >= Date('Jan 1, 1900')",
    limit=25,
)

set_column_titles("Person")
for person in matches:
    row(person)
```

### Datensätze holen <a id="fetching-records"></a>

**`people(where=None, what=None, order=None, limit=50)`** holt Personen,
die zu einer Abfrage passen, als vollständige Datensätze, in einem Aufruf.
Mit `what=["gramps_id", "primary_name"]` holt es nur diese Felder.

Für jeden anderen Datensatztyp gibt es `families()` / `events()` /
`places()` / `repositories()` / `sources()` / `citations()` / `media()` /
`notes()` / `tags()` mit derselben Signatur.

### Die Abfrage schreiben <a id="writing-the-query"></a>

`where=` wird in [GOQL](GOQL.de) geschrieben, derselben Syntax wie im
Suchfeld jeder Liste. Es kann über Beziehungen hinweggreifen
(`birth.date.sortval`), auch wenn das Feld, nach dem du filterst, nicht
angezeigt wird.

Ein `await` ist nicht nötig, obwohl darunter ein echter Netzwerkaufruf
steckt. Es wird automatisch für dich eingefügt.

### Ergebnisse sortieren <a id="sorting-results"></a>

`order=` ist eine Liste von Spalten, die wichtigste zuerst. Ein
vorangestelltes `-` sortiert diese Spalte vom größten zum kleinsten Wert:

```python
recent = people(order=["-change"], limit=10)
by_name = people(order=["surname", "given_name"])
oldest_first = people("birth.date.sortval > 0", order=["birth.date.sortval"])
```

Eine Spalte kann alles sein, was `what=` annimmt, auch ein Pfad über eine
Beziehung wie `birth.date.sortval`. Nach einem Feld innerhalb eines
Datensatzes zu sortieren ist bei einem großen Stammbaum langsamer als nach
Name oder ID, grenze die Ergebnisse also zuerst mit `where=` ein.

Gramplets, die noch die ältere Form `{"column": ..., "direction": ...}`
verwenden, funktionieren weiterhin.

### Wo Abfragen stehen dürfen <a id="where-lookups-can-go"></a>

Abfragen (`people()`, `get_object()`, `count()`, `db.…` und die übrigen)
funktionieren auf oberster Ebene deines Codes, in
Listen-Abstraktionen und in Funktionen, die du mit `def` definierst und
beim Namen aufrufst. Auch ein Generatorausdruck funktioniert, wenn er
direkt an `any()`, `all()`, `sum()`, `min()`, `max()`, `sorted()`,
`list()`, `set()`, `tuple()`, `dict()` oder ein `", ".join()` übergeben
wird:

```python
if any(get_object("Person", h).gender == 0 for h in handles):
    print("Mindestens eine Frau")
```

Eine Abfrage darf nicht in einem Lambda stehen, in einer Methode einer
Klasse, in einer Funktion mit Dekorator, in einer Funktion mit `yield` oder
in einer Funktion, die als Wert weitergegeben wird (etwa
`key=my_func`). Versuchst du es, nennt die Fehlermeldung die Abfrage und
die Zeile, sagt, welcher dieser Gründe vorliegt, und schlägt vor, was du
stattdessen schreiben kannst. Meist heißt das, die Daten zuerst in einer
Listen-Abstraktion abzufragen und dann die Ergebnisse zu verwenden:

```python
found = [get_object("Person", h) for h in handles]
found.sort(key=lambda p: p.gramps_id)
```

Ein Generatorausdruck, der Daten abfragt und anderswo verwendet wird, etwa
in einer Variablen gespeichert und später durchlaufen, bricht mit dem
Hinweis ab, stattdessen eine Listen-Abstraktion zu verwenden.

### Ergebnisse zeigen <a id="showing-results"></a>

- **`row(*values)`** fügt der Tabelle eine Zeile hinzu. Wird ein ganzes
  Person-/Event-/Place-/…-Objekt übergeben statt eines seiner Felder,
  erscheint es als anklickbarer Link mit vollem Namen oder Titel und
  Gramps-ID. Ein Klick darauf öffnet ein Fenster, das diesen Datensatz als
  Liste, Karte, Diagramm oder Zeitleiste zeigt.
- **`set_column_titles(*names)`** benennt die Spalten der Tabelle, etwa
  `set_column_titles("Person", "Geboren")`. Ohne sie heißt eine Spalte mit
  Datensätzen einer Art nach dieser Art („Person“, „Familie“), eine Spalte
  mit Daten „Datum“ und jede andere „Spalte 1“, „Spalte 2“ und so weiter.
- **`name_of(person)`** ist der Name einer Person als Text, Vorname vor
  Nachnamen („Root Ancestor“), so wie `row()` sie beschriftet, für eine
  Überschrift oder einen Satz. Es nimmt auch einen ihrer Namen, z. B.
  `name_of(person.alternate_names[0])`.
- `row()`, `html()` und `print()` lassen sich beliebig oft und in
  beliebiger Reihenfolge aufrufen. Alles erscheint in der Reihenfolge, in
  der du es hinzugefügt hast.

Text, den dein Code schreibt, Spaltentitel eingeschlossen, erscheint genau
so, wie du ihn geschrieben hast. Nur die Titel, die Gramps Connect für
dich vergibt („Person“, „Datum“, „Spalte 1“), erscheinen in der Sprache
der lesenden Person.

### Eine Tabelle sortieren <a id="sorting-a-table"></a>

Eine Tabelle aus `row()` lässt sich mit einem Klick auf einen Spaltentitel
sortieren. Zahlen werden als Zahlen sortiert. Daten werden nach Datum
sortiert, ob als Gramps-Datum (`person.birth.date`) oder als
Python-`datetime`, etwa der Zeitpunkt der letzten Änderung eines
Datensatzes: `row(person, datetime.fromtimestamp(person.change))`, nach
`from datetime import datetime`.

### Mit Datensätzen arbeiten <a id="working-with-records"></a>

Jeder Datensatz, den `people()`, `families()` und die übrigen liefern, ist
ein Gramps-„DataDict“: ein einfaches Dict der Felder des Datensatzes, mit
Punktzugriff obendrauf. `person.primary_name.first_name` ist derselbe Wert
wie `person["primary_name"]["first_name"]`. Verwende ihn, wann immer du
etwas aus einem Feld berechnen oder eines zeigen willst, das `row()` nicht
zeigt.

### Einen Datensatz ausgeben <a id="printing-a-record"></a>

Einen Datensatz auszugeben schlägt nie fehl. `print(person)` oder
`f"{person}"` zeigt einen ganzen Datensatz so, wie `row()` ihn beschriftet
(„Root Ancestor [I0001]“), ein Datum als Datum und alles andere (ein
Ergebnis von `filter()`, `person.primary_name`) als seine einfachen Felder.

## Zählen, ohne den Stammbaum herunterzuladen <a id="counting-without-downloading-the-tree"></a>

```python
total_people = db.get_number_of_people()
women = db.get_number_of("person", where="gender == Person.FEMALE")
no_birth_date = db.get_number_of("person", where="birth.date.sortval is None")
```

`db.get_number_of_<type>()` ist eine günstige Zählung über den ganzen
Stammbaum. Die Gesamtzahl kommt in einem Antwort-Header zurück, es werden
also keine Datensätze heruntergeladen.
`db.get_number_of(object_type, where=...)` ist dasselbe mit Filter.

## Über Beziehungen hinweggreifen <a id="reaching-across-relationships"></a>

### In einer Abfrage <a id="in-a-query"></a>

Eine `where=`-Bedingung kann über eine Beziehung hinweggreifen, um danach
zu filtern: das Geburtsereignis einer Person, der Vater einer Familie, der
Ort eines Ereignisses.

```python
born_and_died_same_place = people(
    "birth.place.title == death.place.title and birth.place.title is not None",
    order=["surname"],
    limit=50,
)
```

### Zur Anzeige <a id="for-display"></a>

`people()`, `families()` und die übrigen liefern immer den Datensatz
selbst; nach einem Feld eines verwandten Datensatzes lässt sich nicht
direkt fragen. Einen davon zur Anzeige zu holen, ist eine eigene Abfrage
über die Methoden von `db`, etwa `db.get_event_from_handle(...)`, entlang
derselben Handles, die das Datenmodell von Gramps verwendet.

### Sammlungen <a id="collections"></a>

`any(c.given_name == 'Steve' for c in children)` passt zu einer Familie,
wenn irgendein Kind eine Bedingung erfüllt, und
`len([c for c in children if c.gender == Person.MALE]) > 1` zählt nur die
Söhne. Mehr dazu unter [GOQL](GOQL.de#collections-any-and-len), einschließlich
der derzeitigen Grenze: ein Sprung in eine Sammlung, kein weiteres
Verketten über das hinaus, was darin steht.

## Auf den ausgewählten Datensatz reagieren <a id="reacting-to-the-selected-record"></a>

```python
record = get_selected()
if record is not None:
    if isinstance(record, Person):
        ...
```

`get_selected()` liefert den Datensatz, der im Detailbereich der Ansicht
geöffnet ist. Es ist `None`, wenn nichts ausgewählt ist oder wenn es in der
Vorschau des Editors läuft, die keine Ansicht hat. Beim ersten Aufruf in
einem Lauf holt es den Datensatz einmal über das Netzwerk und merkt sich das
Ergebnis für den Rest des Laufs.

`isinstance(record, Person)` (usw.) sagt dir, welche Art Datensatz du
bekommen hast; das ist wichtig für ein Gramplet, das an „Alle“ Ansichten
gehängt ist.

### Mehrere ausgewählte Datensätze <a id="several-selected-records"></a>

`get_selection()` liefert jeden in der Liste ausgewählten Datensatz (mit
Strg+Klick, Umschalt+Klick oder Strg+A), in der Reihenfolge der Auswahl:

```python
for person in get_selection(limit=30):
    row(person)
```

Es enthält immer den Datensatz, den `get_selected()` liefert, bei einer
ausgewählten Zeile bekommst du also eine Liste mit nur diesem Datensatz.
Es ist eine leere Liste, wenn nichts ausgewählt ist, oder in der Vorschau
des Editors.

Eine Auswahl kann Tausende Datensätze umfassen, und `get_selection()` holt
jeden davon. Gib `limit` an, um nur die ersten so vielen zu holen. Um zu
erfahren, wie viele ausgewählt sind, ohne sie zu holen, zähle sie mit einer
Abfrage: `count("person", where="handle in Env.SELECTION")`.

### Auswahl, Hauptperson und Lesezeichen in einer Abfrage <a id="the-selection-the-home-person-and-bookmarks-in-a-query"></a>

Eine Abfrage kann mit `Env` den ausgewählten Datensatz, die angehakten
Datensätze, die Hauptperson und deine Lesezeichen nennen:

```python
people("handle in Env.BOOKMARKED_PEOPLE")
people("handle in ancestors(handle=Env.HOME_PERSON)")
people("handle in descendants(handle=Env.SELECTED, generations=1)")
```

- `Env.SELECTED`: der im Detailbereich geöffnete Datensatz, derselbe, den
  `get_selected()` liefert. Eine Abfrage damit bricht mit einem Fehler ab,
  wenn nichts ausgewählt ist.
- `Env.SELECTION`: die in der Liste angehakten Datensätze, als Liste von
  Handles.
- `Env.HOME_PERSON`: die Hauptperson. Eine Abfrage damit bricht mit einem
  Fehler ab, wenn keine festgelegt ist.
- `Env.HOME_FAMILY`: die
  [Hauptfamilie](Search-and-Filters.de#the-home-family). Auch hier bricht die
  Abfrage mit einem Fehler ab, wenn es keine gibt.
- `Env.BOOKMARKED_PEOPLE`, `Env.BOOKMARKED_FAMILIES` und so weiter, eines
  pro Art von Lesezeichen: Listen von Handles.

Jedes wird beim Ausführen der Abfrage gefüllt. `Env.SELECTED` und
`Env.SELECTION` gibt es nur für Gramplets; Suchen und Filter in Listen
haben sie nicht, da ein Filter, der sich mit jedem Klick in seiner eigenen
Liste ändert, sie ständig neu filtern würde. Die Tab-Vervollständigung des
Code-Editors bietet sie alle nach `Env.` an.

### Mit der Auswahl aktualisieren <a id="updating-as-the-selection-changes"></a>

Damit sich das Gramplet live aktualisiert, während du dich durch die Liste
klickst, schalte in seinem Editor „Automatisch neu ausführen, wenn sich der
ausgewählte Datensatz ändert“ ein. Es läuft dann auch neu, wenn du Zeilen
zur Auswahl hinzufügst oder herausnimmst, sodass auch `get_selection()`
aktuell bleibt. Ist das aus (die Voreinstellung), funktionieren
`get_selected()` und `get_selection()` trotzdem, zeigen aber nur, was beim
letzten Lauf des Gramplets ausgewählt war.

## Auf den aktiven Filter reagieren <a id="reacting-to-the-active-filter"></a>

Ein Gramplet kann seine eigene Abfrage auf den Filter der Ansicht setzen,
ob ins Suchfeld getippt oder unter **Filter** gewählt (ein gespeicherter
Filter oder eine eigene Regel). Wird die Liste auf einen Zweig des
Stammbaums gefiltert, grenzt das die Ausgabe des Gramplets genauso ein:

```python
rows = filter(
    "person",
    where=and_filters(get_filter(), "birth.date.sortval is not None and death.date.sortval is not None"),
)
```

Dafür braucht es zwei Einstellungen im Manifest:

- `views: [...]`, da `get_filter()` nur einen `where_expr` liefert, der zum
  Datensatztyp der Ansicht passt;
- `listensToFilter: true`, damit das Gramplet neu läuft, wenn sich der
  Filter ändert.

## Diagramme <a id="charts"></a>

pygal, matplotlib und plotly sind mitgeliefert, ein einfaches `import`
(oder bei plotly `from plotly.subplots import make_subplots`) funktioniert
also offline, ohne `%pip install`.

`print(fig)` auf einer plotly-Figure, einem SVG-Text aus pygal oder einer
matplotlib-Figur wird erkannt und als Diagramm gezeichnet, ohne
`to_html()` oder Einbetten von Hand.

Für Diagrammdaten übergib `what=[...]`, wenn du nur ein oder zwei Felder
brauchst. `people()` allein lädt jedes Feld jedes Datensatzes herunter,
was für ein Diagramm, das etwa nur das Sterbealter zeigt, verschwenderisch
ist.

## Nebeneinander anordnen <a id="side-by-side-layout"></a>

```python
col1, col2 = st.columns([2, 1])
with col1:
    row("Breitere Spalte")
with col2:
    row("Schmalere Spalte")
```

`st.columns(spec)` ordnet Bereiche nebeneinander an: eine Ganzzahl für so
viele gleich breite Spalten oder eine Liste von Gewichten
(`st.columns([2, 1])`) für anteilige Breiten. Es liefert einen Bereich pro
Spalte.

Alles, was innerhalb von `with col:` geschrieben wird (`row()`, `html()`,
`print()` oder ein weiterer `st.*`-Aufruf, auch ein verschachteltes
`st.columns()`), landet in dieser Spalte. `col.write(x)` tut dasselbe ohne
`with`-Block.

## Ein Gramplet in einem eigenen Fenster <a id="a-gramplet-in-its-own-window"></a>

**Gramplets → Neues Gramplet …** öffnet den Gramplet-Editor gleich für
diese Art. Bei einem vorhandenen Gramplet stelle **Typ** auf *Gramplet –
öffnet sich in einem Fenster aus dem Menü „Gramplets“*.

Anstelle der Einstellungen eines Ansichts-Gramplets gibt es ein Feld
**Kategorie**, das es im Menü **Gramplets** mit anderen gruppiert (z. B.
`chart`). Bleibt es leer, steht es unter *Andere*.

### Nach Eingaben fragen <a id="asking-for-input"></a>

Der Code läuft, sobald sich das Fenster öffnet. Um zuerst nach Eingaben zu
fragen, zeichne sie mit den `st.*`-Elementen und erledige die eigentliche
Arbeit hinter einem `st.button`. Die Elemente folgen den Namen und Argumenten von
[Streamlit](https://docs.streamlit.io/develop/api-reference) und
funktionieren in Ansichts-Gramplets genauso:

- `st.button`, `st.text_input`, `st.number_input`, `st.checkbox`,
  `st.selectbox`, `st.radio`
- `st.columns`, `st.progress`
- die Meldungsboxen `st.info` / `st.success` / `st.warning` / `st.error`
- `st.session_state`

### Fortschritt zeigen <a id="showing-progress"></a>

Bei einem lange laufenden Gramplet zeige einen Balken mit
`st.progress(value, text)`, wie in Streamlit. `value` ist 0–100 (oder
0.0–1.0). `.progress(...)` des zurückgegebenen Balkens bewegt ihn an Ort
und Stelle, und `.empty()` entfernt ihn; günstig genug, um es einmal pro
Zeile aufzurufen.

`people(..., limit=None)` (und die anderen Listenfunktionen) liefern jeden
Treffer statt der ersten 50:

```python
surname = st.text_input("Nachname", "Smith")
if st.button("Ausführen"):
    everyone = people(f"primary_name.surname_list[0].surname == '{surname}'", limit=None)
    bar = st.progress(0, text="Personen werden geprüft …")
    for i, person in enumerate(everyone):
        bar.progress((i + 1) / len(everyone))
        ...
    bar.empty()
```

### Lange Läufe <a id="long-runs"></a>

Ein Gramplet kann so lange laufen, wie es braucht, und auch eine Seite,
die stundenlang offen war, kann es noch ausführen. Jede Anfrage eines
Gramplets verwendet deine aktuelle Anmeldung, die wie der Rest der App im
Hintergrund erneuert wird. Nur wenn die Anmeldung selbst beendet ist,
bricht ein Lauf ab, mit *Deine Sitzung ist abgelaufen. Melde dich erneut
an und führe dieses Gramplet dann noch einmal aus.*

## Ein Paket von Dritten installieren <a id="installing-a-third-party-package"></a>

```python
%pip install unidecode
from unidecode import unidecode
```

`%pip install` ist Syntax im Stil von Jupyter, die vor dem Ausführen
deines Codes in einen echten Aufruf `await micropip.install([...])`
umgeschrieben wird. Es muss in einer eigenen Zeile ganz oben stehen, wie
in einem Notebook; innerhalb eines `if` etwa funktioniert es nicht.

Das klappt nur bei Paketen **in reinem Python** ohne kompilierten oder
C-Erweiterungscode. Die meisten kleinen Hilfspakete in reinem Python auf
PyPI lassen sich so problemlos installieren.

## Daten aus Code ändern <a id="changing-data-from-code"></a>

Ein Gramplet (kein Ansichts-Gramplet, das nie Daten ändert) kann
Datensätze ändern und löschen, sobald im Gramplet-Editor
**Datenänderungen erlauben** eingeschaltet ist. Die Schnittstelle ist die,
die Gram.py Script in Gramps Desktop verwendet: Ändere einen Datensatz so,
wie du jedes Python-Objekt änderst.

```python
for person in people("len(citation_list) == 0", limit=None):
    person.private = True
```

### Beispiele im Store <a id="examples-in-the-store"></a>

- **Personen ohne Quellen vertraulich machen** findet Personen zuerst
  günstig mit `filter()` und holt und ändert dann nur die, bei denen es
  nötig ist, in einer benannten Gruppe `begin_changes()`.
- **Personen mit Etikett versehen** fügt etwas zu einer Liste hinzu
  (`person.tag_list.append(tag.handle)`; Datensätze speichern Etiketten als
  Handles, nicht als Namen) und verwendet ein `st.selectbox()`, in dem du
  wählen musst, bevor sich etwas ändert.
- **Inseln** kann mit `new("Tag", ...)` ein neues Etikett anlegen und
  Personen in derselben Gruppe damit versehen.

### Ändern, löschen und gruppieren <a id="changing-deleting-and-grouping"></a>

- `record.field = value` ändert ein Feld, auch verschachtelte
  (`person.primary_name.first_name = "Chris"`). Ebenso Änderungen an Listen
  (`.append()`, `.pop()`, …) und jede `set_*()`-Methode, z. B.
  `person.set_privacy(True)`.
- `delete(record)` löscht einen Datensatz. Verweise anderer Datensätze
  darauf entfernt es nicht.
- `new("Tag", name="Strays")` legt einen neuen Datensatz an (siehe unten).
- `begin_changes("message")` / `end_changes()` gruppieren die Änderungen
  dazwischen unter dieser Beschreibung. Beide sind optional: Ohne sie ist der
  ganze Lauf eine Gruppe, benannt nach dem Gramplet.

### Neue Datensätze anlegen <a id="making-new-records"></a>

`new(type, field=value, ...)` legt einen neuen Datensatz jedes Typs an:
`"Person"`, `"Family"`, `"Event"`, `"Place"`, `"Source"`, `"Citation"`,
`"Repository"`, `"Media"`, `"Note"` oder `"Tag"`. Er ist bis auf die
angegebenen Felder leer, und du änderst ihn wie jeden anderen Datensatz:

```python
tag = new("Tag", name="Strays")
for person in people("len(family_list) == 0", limit=None):
    person.tag_list.append(tag.handle)
```

Er wird mit der Gruppe gespeichert, in der er angelegt wurde, vor deren
übrigen Änderungen, damit diese auf ihn verweisen können. Seine Gramps-ID
bekommt er beim Speichern, aus den ID-Formaten des Stammbaums, ein
Probelauf zeigt ihn also ohne. Rückgängig machen nimmt ihn zurück wie jede
andere Änderung.

Bis er gespeichert ist, finden Suchen (`filter()`, `count()`, `where=`) ihn
nicht, und `get_object()` kann ihn nicht lesen; verwende den Datensatz, den
`new()` geliefert hat. Wer einen anlegt und vor dem Speichern wieder
löscht, speichert ihn einfach nie.

Ein Datensatz wird wie jede Änderung gegen sein Gramps-Schema geprüft, also
sagt einer, der einen anderen Datensatz braucht, das auch: Eine neue
`"Citation"` braucht ihr `source_handle`.

### Welche Datensätze sich ändern lassen <a id="which-records-can-be-changed"></a>

Datensätze aus `people()` und den anderen Pluralfunktionen,
`get_raw_object()`, `get_object()`, `get_selected()` und `db.*` lassen
sich ändern. Ergebnisse von `filter()` nicht, da sie nur einige Felder
eines Datensatzes enthalten.

Wer in einem Lauf zweimal nach demselben Datensatz fragt, bekommt dasselbe
Objekt zurück, mit den eigenen Änderungen darin.

### Probeläufe beim Entwickeln <a id="dry-runs-while-you-develop"></a>

Im Gramplet-Editor ist jeder Lauf ein Probelauf. Jeder geänderte
Datensatz wird zuerst gegen sein Gramps-Schema geprüft, dieselbe Prüfung,
die der Server macht; ein ungültiger Wert bricht den Lauf ab und nennt das
Feld.

Ein Probelauf kann sich in einem Punkt vom echten unterscheiden: Suchen
(`filter()`, `count()`, `where=`) laufen auf dem Server, sehen den
Stammbaum also noch so, wie er vor den Änderungen des Laufs war.

### Wann Änderungen gespeichert werden <a id="when-changes-are-saved"></a>

In einem echten Lauf, gestartet mit **Diese Änderungen speichern**, wird
jede Gruppe gespeichert, sobald der Code sie schließt, bei
`end_changes()` oder am Ende des Laufs. Was die Person dabei sieht,
einschließlich Rückgängig, steht unter
[Daten ändern](Gramplets.de#changing-data).

Elemente in der Ausgabe (`st.button("Anwenden")` und so weiter) führen den
Code immer als Probelauf erneut aus. **Diese Änderungen speichern**
wiederholt den Lauf auf dem Bildschirm, einschließlich des Klicks auf das
Element, der ihn erzeugt hat, sodass auch Arbeit hinter einem `st.button`
gespeichert wird.

## Im Store veröffentlichen <a id="publishing-to-the-store"></a>

### Aufbau der Ordner <a id="folder-layout"></a>

Ein Ordner pro Gramplet in
[`gramplet-store/source/`](https://github.com/dsblank/gramps-connect/tree/main/gramplet-store/source),
benannt nach seiner `id`. Der Ordnername und das eigene Feld `id` des
Manifests müssen übereinstimmen.

```
gramplet-store/source/
  <slug>/
    manifest.json   # nötig
    gramplet.py     # nötig -- der Python-Quelltext des Gramplets
    icon.png        # optional (png/jpg/jpeg/svg/webp)
    README.md       # optional -- seine Hilfe, gezeigt über seine Schaltfläche ?
    README.de.md    # optional -- dasselbe in einer anderen Sprache
```

### README.md

`README.md` ist die Hilfe des Gramplets, in Markdown: wie man es benutzt
und wie man liest, was es zeigt. Die Schaltfläche **?** jedes installierten
Gramplets zeigt sie unter der Beschreibung (siehe
[Hilfe zu einem Gramplet](Gramplets.de#help-for-a-gramplet)). Schreibe sie für
jemanden, der das Gramplet noch nie gesehen hat: was die Farben und
Markierungen bedeuten und was zu tun ist, wenn es nichts zeigt. Weblinks
öffnen sich in einem neuen Tab; relative Links und Bilder funktionieren
nicht, weil die Hilfe nicht neben den anderen Dateien des Ordners gezeigt
wird.

Für andere Sprachen lege daneben `README.<lang>.md` an, benannt wie die
übersetzten Seiten des Wikis: `README.de.md`, `README.fr.md`,
`README.zh_CN.md`. Gramps Connect zeigt die in seiner eigenen Sprache und
greift sonst auf `README.md` zurück.

Die README-Dateien werden Teil der Einstellungen des Gramplets, keine
eigenen Dateien, ein Gramplet, das nur aus Code besteht, bleibt also eine
einzige Datei. Eine Änderung daran ändert, was heruntergeladen wird, erhöhe
also auch `version`.

### manifest.json

| Feld | Nötig | Bedeutung |
|---|---|---|
| `id` | ja | Muss zum Ordnernamen passen. |
| `name` | ja | Erscheint im Store als Titel des Eintrags. |
| `description` | ja | Erscheint im Store unter dem Namen. |
| `translations` | nein | Name und Beschreibung in anderen Sprachen, nach Sprachcode: `{"de": {"name": "Inseln", "description": "..."}}`. Erscheinen im Store, in den Menüs und auf Reiter, Titelleiste und Hilfe des Gramplets, in der Sprache der App. Eine Kopie, die nach dem Installieren umbenannt wurde, behält ihren Namen. |
| `version` | ja | Einfaches Semver, z. B. `"1.0.0"`. Erhöhe es, wann immer sich `gramplet.py`, eine README oder das Manifest ändert, damit installierte Kopien merken, dass ein Update bereitsteht. |
| `author` | ja | Erscheint im Store. |
| `category` | ja | Ein kurzes Kennwort (`"example"`, `"detail"`, `"utility"`, `"chart"`, …), nach dem Einträge gruppiert und gefiltert werden. |
| `views` | nein | Zu welchen Ansichten von Objekttypen (`"person"`, `"family"`, …) dieses Gramplet hinzugefügt werden kann. Weglassen für „jeden Typ“. |
| `listensToSelection` | nein | Ob dieses Gramplet neu laufen soll, wenn sich der ausgewählte Datensatz ändert. |
| `listensToFilter` | nein | Ob dieses Gramplet neu laufen soll, wenn sich der aktive Filter ändert (Suchfeld oder Auswahl **Filter**). |
| `kind` | nein | `"view"` (die Voreinstellung) für ein Ansichts-Gramplet; `"window"` für ein Gramplet, das aus dem Menü **Gramplets** läuft. `views`/`listensTo*` gelten nur für Ansichts-Gramplets. |
| `allowChanges` | nein | `true`, um es mit eingeschaltetem **Datenänderungen erlauben** zu installieren (der Store zeigt das Abzeichen *Ändert deine Daten*). Nur mit `"kind": "window"` erlaubt. |

### Den Katalog neu bauen <a id="rebuilding-the-catalog"></a>

Nach dem Hinzufügen oder Bearbeiten eines Eintrags erzeuge `catalog.json`
neu, die einzige Datei, die die App abruft:

```sh
npm --prefix app run build:gramplet-catalog
```

Das prüft jeden Eintrag (nötige Felder vorhanden, `id` passt zum Ordner,
`version` sieht aus wie Semver, `gramplet.py` nicht leer, `kind` gültig)
und bricht beim ersten Problem laut ab, statt einen kaputten Katalog zu
veröffentlichen.
