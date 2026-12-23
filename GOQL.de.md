<!-- translated-from-sha: 99d3ca9d5df7 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](GOQL) · [Español](GOQL.es) · [Français](GOQL.fr) · [Nederlands](GOQL.nl) · [简体中文](GOQL.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# GOQL

Jede Listenansicht in Gramps Connect (Personen, Familien, Ereignisse und so
weiter) hat ein Suchfeld. Standardmäßig vergleicht eine Eingabe dort
schnell als reiner Text mit einer Handvoll üblicher Felder dieser Ansicht
(bei Personen: Gramps-ID und Name; bei Orten: ID, Titel und Ortsname; und
so weiter). Das reicht für die meisten alltäglichen Suchen und ist die
Voreinstellung, weil es einfacher ist als eine Abfragesprache.

Neben dem Feld steht ein Kontrollkästchen: **„Gramps Object Query Language
verwenden“**. Schaltest du es ein, nimmt dasselbe Feld stattdessen eine
vollständige GOQL-Bedingung an (gramps-object-query-language). Das ist eine
kleine Sprache, eigens für die Abfrage von Gramps-Datensätzen gebaut, die
Dinge kann, an die reiner Textvergleich gar nicht herankommt: über
Beziehungen hinweggreifen (in Datenbanksprache ein Join: „jede Familie,
deren Mutter und Vater denselben Nachnamen haben“) und sogar rückwärts
darüber greifen („jede Notiz, auf die nichts mehr verweist“). Diese Seite
ist für alle, die eine solche Bedingung schreiben wollen; Erfahrung im
Programmieren ist nicht nötig.

![GOQL im Suchfeld der Personenliste einschalten und „London“ in birth.place.title eingeben, das von jeder Person zum Ort ihres Geburtsereignisses greift: Die Liste schrumpft auf die 18 in London geborenen Personen](images/goql.gif)

GOQL steckt auch hinter den Aufrufen `filter()`/`db.get_number_of()` von
[Gramplets](Gramplets.de) und dem Argument `where=` von `people()`/
`families()`/usw. Dieselbe Syntax, die du mit eingeschaltetem
Kontrollkästchen ins Suchfeld tippst, funktioniert also auch im
Python-Code eines Add-ons. (`db.get_number_of()` und das ältere bloße
`count()` sind Funktionen der Gramplet-Schnittstelle zum Zählen passender
Datensätze, nicht das unten beschriebene `any`/`len` von GOQL; etwas
anderes mit demselben Namen.)

Du willst gar nicht von Hand schreiben? Die **Schaltfläche „Filter“** neben
dem Titel jeder Liste bietet Dutzende üblicher Regeln als einfache
Kontrollkästchen an, kombinierbar mit UND/ODER, verschachtelbar und
umkehrbar, und baut darunter genau dasselbe GOQL, schreibgeschützt
angezeigt, damit du siehst, was daraus wurde. Siehe die Funktionsliste auf
der Seite Übersicht. Ihr „+ Neue eigene Regel …“ ist die eine Stelle in
diesem Dialog, die noch eine rohe GOQL-Bedingung von Hand annimmt, in
derselben Syntax wie auf dieser ganzen Seite. Einmal gespeichert und
benannt, wird sie danach als gewöhnliches Kontrollkästchen
wiederverwendet und nie neu getippt.

## Die Grundidee <a id="the-basic-idea"></a>

Eine Abfrage wird immer im Zusammenhang einer Ansicht geschrieben (Person,
Familie, Ereignis usw.) und ist nur eine Bedingung:

```python
surname == 'Smith'
```

Das liest sich so: *Finde in der Personenansicht die Datensätze, deren
Nachname gleich „Smith“ ist.* Die Ansicht, in der du suchst, legt fest, für
welche Art von Datensatz die Bedingung gilt.

Ein paar Zeichen kommen immer wieder vor:

| Zeichen | Bedeutet |
|--------|-------|
| `==`, `!=` | ist gleich / ist nicht gleich |
| `<`, `<=`, `>`, `>=` | ist kleiner als, höchstens, größer als, mindestens (früher/später, kleiner/größer) |
| `and`, `or`, `not` | Bedingungen verbinden oder eine umkehren |
| `in [ ... ]` | passt zu einem beliebigen Wert aus einer Liste |
| `'text' in field` | passt, wenn `field` irgendwo `'text'` enthält |
| `like(field, 'pattern')` | passt zu einem Textmuster, in dem `%` für „irgendetwas“ steht |
| `regex(field, 'pattern')` | passt zu einem regulären Ausdruck, für alle, die sie schon kennen |

Textwerte stehen in einfachen Anführungszeichen (`'Smith'`), Zahlen nicht
(`1968`).

## Bedingungen verbinden <a id="combining-conditions"></a>

`and` verlangt, dass beide Seiten zutreffen; `or` braucht nur eine. Beide
lesen sich natürlich: `gender == Person.MALE and surname == 'Smith'` findet
jeden Mann namens Smith, während `given_name == 'John' or surname ==
'Doyle'` alle mit Vornamen John findet *oder* überhaupt alle namens Doyle.
Beides zu mischen funktioniert wie beim gewöhnlichen Rechnen, wo
Multiplikation vor Addition kommt: `and` wird vor `or` geprüft. Klammern
machen die Absicht aber in jedem Fall klar: `(gender == Person.MALE and
surname == 'Smith') or given_name == 'Mary'` findet jeden männlichen Smith
und dazu alle namens Mary, egal welchen Geschlechts.

`not` kehrt eine Bedingung um und passt immer dann, wenn das darin *nicht*
zutrifft: `not (surname == 'Smith')` sind alle, deren Nachname nicht Smith
ist. Vergleiche lassen sich auch verketten, wie es echtes Python erlaubt:
`Date('Jan 1, 1900') < birth.date.sortval < Date('Jan 1, 1950')` findet
alle, die echt zwischen diesen beiden Daten geboren sind, in einer Zeile
statt zweier mit `and` verbundener.

## Text vergleichen <a id="matching-text"></a>

Neben einfachem `==` decken ein paar lockerere Vergleiche die meisten
alltäglichen Suchen ab. `given_name in ['John', 'Jane']` passt zu jedem
Namen in der Liste; füge so viele hinzu, wie du magst. `'an' in
given_name` passt irgendwo im Namen (Jane, Alexander, Susan, …), ganz ohne
Platzhalter. `like(field, 'J%')` passt zu einem Muster, in dem `%` für
„irgendetwas“ steht, also passt `like(given_name, 'J%')` zu John, Jane,
James und so weiter. Wer mit regulären Ausdrücken schon vertraut ist,
findet in `regex(field, 'pattern')` noch mehr Möglichkeiten:
`regex(surname, '^[SD]')` findet jeden Smith und Doyle auf einmal, was
`like(...)` nur mit einer eigenen Bedingung für jeden Anfangsbuchstaben
ausdrücken kann.

## Verwandte Datensätze erreichen <a id="reaching-related-records"></a>

Ein Feld muss nicht direkt am durchsuchten Datensatz liegen. `birth` und
`death` greifen von einer Person zu ihrem Geburts- oder Sterbeereignis,
also ist `birth.date.sortval` das Datum dieses Ereignisses, und
`birth.place.title` geht noch einen Schritt weiter, zum Ort dieses
Ereignisses. Dieselbe Idee funktioniert bei anderen Datensatztypen:
`father` und `mother` greifen von einer Familie zum Personendatensatz jedes
Elternteils (`father.surname == 'Smith'`), `source` greift von einer
Fundstelle zu dem, was sie belegt, und `enclosed_by` von einem Ort zum Ort,
der ihn umschließt (etwa zum Landkreis einer Stadt; es lässt sich mit sich
selbst verketten, also greift `enclosed_by.enclosed_by.title` zwei Ebenen
nach oben).

Beide Seiten eines Vergleichs können ein solcher Pfad sein, nicht nur ein
fester Wert. Das macht eine Abfrage wie „Familien, in denen Mutter und
Vater denselben Nachnamen haben“ möglich: `father.surname ==
mother.surname`. Verketten und Vergleichen lassen sich frei kombinieren:
`father.birth.date.sortval < Date('Jan 1, 1850')` greift von einer Familie
zwei Schritte weit (zum Vater, dann zu *seinem* Geburtsereignis), um ältere
Generationen zu finden, ohne vorher zu wissen, wer sie sind.

Wie viele solcher Sprünge ein Pfad macht, ist nicht begrenzt, und jeder
Sprung kann bei einer ganz anderen Art von Datensatz landen. In der
Familienansicht greift `father.birth.place.title == 'Chicago, Cook,
Illinois, USA'` von der Familie zum Personendatensatz des Vaters, von dort
zu seinem Geburtsereignis und von dort zum Ort dieses Ereignisses: drei
Sprünge durch drei verschiedene Arten von Datensätzen, die beim Namen des
Ortes enden, alles in einer Zeile. Dasselbe Verketten funktioniert aus
jeder Ansicht, in jeder Kombination, die die Beziehungen oben erlauben.

## Sammlungen: `any` und `len` <a id="collections-any-and-len"></a>

Eine Person hat genau ein Geburtsereignis, aber beliebig viele Kinder,
Notizen, Fundstellen oder angehängte Medien; dafür braucht es eine andere
Art von Prüfung. `any(c.given_name == 'Steve' for c in children)` passt zu
einer Familie, wenn *irgendein* Kind die Bedingung erfüllt. Lässt man die
Bedingung weg (`any(n for n in notes)`), fragt es nur, ob überhaupt etwas
angehängt ist; so findet `not any(n for n in notes)` Personen ohne
Notizen. `len(...)` fragt „wie viele“ statt „mindestens eines“:
`len([c for c in children]) > 2` findet Familien mit mehr als zwei Kindern,
und `len([c for c in children if c.gender == Person.MALE]) > 1` zählt dabei
nur die Söhne. Zwei Zählungen lassen sich miteinander vergleichen:
`len([c for c in child_ref_list if c.frel == "Birth" and c.mrel ==
"Birth"]) == len(children)` findet Familien, in denen jedes Kind ein
leibliches Kind beider Eltern ist.

Die Liste kann stattdessen ein Feld jedes Eintrags sammeln, und
`distinct(...)` darum zählt jeden verschiedenen Wert einmal:
`len(distinct([f.father for f in parent_families])) > 1` findet Personen
mit mehr als einem Vater über ihre Elternfamilien hinweg (ein Mann, der in
zweien Vater ist, zählt einmal), und
`len(distinct([e.place for e in events])) > 1` Personen, deren Ereignisse
an mehr als einem Ort stattfanden. Einträge mit leerem Feld werden
ausgelassen, also zählt `len([f.father for f in parent_families])` die
Familien, die einen Vater haben. `distinct` lässt sich bisher nur zählen
und braucht GOQL 0.5.19 oder neuer auf dem Server.

Um einem einzelnen Eintrag einer Sammlung zu folgen, gib seine Position
an: `parent_families[0]` ist die erste Elternfamilie einer Person, die
Gramps als ihre Haupteltern behandelt, und der Pfad geht von dort weiter
wie nach `father` oder `birth`. `parent_families[0].father.primary_name`
ist der Vater einer Person, und in der Familienansicht findet
`father.parent_families[0].father.birth.place.title ==
father.birth.place.title` Familien, deren Vater dort geboren wurde, wo
auch sein eigener Vater geboren wurde. Dasselbe geht mit `families[0]`,
`children[0]`, `citations[0]` und den anderen Sammlungen des Datensatzes.
Eine Person ohne Elternfamilie hat dort einfach keinen Wert.

Nachdem man so einer Verknüpfung gefolgt ist, kann eine Sammlung auf der
anderen Seite ebenfalls nur über ihre Position angesprochen werden:
`parent_families[0].children[0].gender` funktioniert,
`len(parent_families[0].children)` aber nicht, deshalb bietet die
Tab-Vervollständigung es als `children[` an. Zum Zählen nimm stattdessen
die eigene Kinderliste der Familie: `len(parent_families[0].child_ref_list)
- 1` ist die Zahl der Geschwister einer Person in ihrer Haupt-Elternfamilie.
Rechnen mit einer solchen Zählung nach einer Verknüpfung braucht GOQL
0.5.21 oder neuer auf dem Server.

Um nach einer Bedingung statt nach einer Position auszuwählen, nimm einen
Eintrag einer Listen-Abstraktion: `[a.value for a in attribute_list if
a.type == 'Occupation'][0] == 'Farmer'` findet Personen, deren erstes
Attribut Beruf „Farmer“ ist, und `[f for f in parent_families if
f.father.surname == 'Smith'][0].mother.primary_name` geht auf dieselbe
Weise in die gewählte Familie weiter.

Für Attribute gibt es eine Kurzform: `attribute_list['Occupation'].value
== 'Farmer'` bedeutet dasselbe wie die Abstraktion oben. Sie funktioniert
für die eigenen Attributtypen von Gramps und für selbst ausgedachte
(„Film“, „Haarfarbe“), am Datensatz selbst oder eine Verknüpfung weiter
(`source.attribute_list['Film'].value` von einer Fundstelle aus).

## Rückverweise: `backlinks` <a id="reverse-references-backlinks"></a>

Jede Sammlung oben greift *nach außen*: die eigenen Kinder einer Familie,
die eigenen Notizen einer Person. `backlinks` ist die eine Sammlung, die in
die andere Richtung greift: Verweist irgendetwas anderes im Stammbaum *auf*
diesen Datensatz? Sie steht bei jedem der zehn Datensatztypen zur
Verfügung, auch bei denen ohne eigene Sammlungen nach außen (ein Etikett
hat keine eigenen Kinder oder Notizen, aber viele Datensätze können
Etiketten tragen, also findet die `backlinks`-Bedingung bei `Tag`
Etiketten, die nichts verwendet):

```python
not any(bl for bl in backlinks)                                    # nichts verweist überhaupt auf diesen Datensatz
any(bl._class == 'Person' for bl in backlinks)                     # mindestens eine Person verweist darauf
any(bl for bl in backlinks) and len([bl for bl in backlinks]) > 1  # mehr als eine Sache verweist darauf
```

Das macht Abfragen wie „jede Quelle, die niemand mehr anführt“ oder „jeder
Ort, an dem keine Ereignisse verzeichnet sind“ möglich: `not any(bl for bl
in backlinks)`, ausgeführt in der Quellen- oder Ortsansicht.

`_class` ist das eine Feld, das eine `backlinks`-Bedingung prüfen kann: der
Datensatztyp des Verweisenden (`'Person'`, `'Family'`, …). Da ein
Rückverweis von jedem der zehn Datensatztypen kommen kann, lässt sich
`_class` nicht tiefer verfolgen wie eine normale Beziehung (es gibt kein
`_class.primary_name`), aber es nimmt `in`/`not in` mit einer Liste an:

```python
any(bl._class in ['Person', 'Family'] for bl in backlinks)
any(bl._class != 'Media' for bl in backlinks)
```

`len([bl for bl in backlinks])` funktioniert genau wie `len(...)` oben.

## Rechnen <a id="arithmetic"></a>

Zahlen lassen sich addieren, subtrahieren, multiplizieren und teilen: `+`,
`-`, `*`, `/` und `//` zum Abrunden. `death.date.dateval[2] -
birth.date.dateval[2] > 90` findet Personen, die mehr als 90 Jahre nach
ihrem Geburtsjahr starben; `(death.date.sortval - birth.date.sortval) //
365` zählt stattdessen die ganzen Jahre zwischen den genauen Daten
(`sortval` zählt Tage). In der Familienansicht findet
`mother.birth.date.dateval[2] > father.birth.date.dateval[2] + 10` Mütter,
die mehr als zehn Jahre jünger sind als der Vater.

Ein Datum selbst ist keine Zahl, verwende also sein `.sortval` oder
`.dateval[2]` (das Jahr). Fehlt ein Wert, etwa ein nicht verzeichneter Tod
oder ein Geburtsereignis ohne Datum, ist das Ergebnis leer statt falsch.

### Text verbinden <a id="joining-text"></a>

`+` verbindet auch Text: `primary_name.first_name + ' ' +
primary_name.surname_list[0].surname` ergibt „John Smith“, was eine
nützliche Spalte ist (siehe unten). Text und eine Zahl lassen sich nicht
verbinden, und fehlt ein Teil, ist das Ergebnis leer.

### Den ersten Wert wählen, der nicht leer ist <a id="picking-the-first-value-that-isnt-empty"></a>

`or` zwischen zwei Werten ergibt den ersten, der nicht leer ist:
`primary_name.call or primary_name.first_name` ist also der Rufname einer
Person oder ihr Vorname, wenn sie keinen Rufnamen hat. Das geht auch mit
Zahlen: `birth.date.dateval[2] or death.date.dateval[2]` ist das
Geburtsjahr oder das Todesjahr, wenn die Geburt kein Datum hat. Setze es in
Klammern, um es mit etwas anderem zu verbinden: `(primary_name.call or
primary_name.first_name) + ' ' + primary_name.surname_list[0].surname`.
In einem Filter vergleichst du es mit etwas, etwa `(primary_name.call or
primary_name.first_name) == 'Will'`; `or` zwischen Bedingungen
funktioniert wie bisher.

Text zu verbinden und einen Wert mit `or` zu wählen braucht GOQL 0.5.28
oder neuer auf dem Server.

## Daten <a id="dates"></a>

`Date('...')` versteht gewöhnlichen Datumstext, also findet
`birth.date.sortval >= Date('Jan 1, 1968')` alle, die an diesem Tag oder
später geboren sind. Gut zu wissen: `sortval` ist immer ein einzelner
Zeitpunkt, ohne Zusatz wie „um“, „vor“ oder „geschätzt“. Ein als „vor
1968“ eingegebenes Geburtsdatum hat *dasselbe* `sortval` wie einfach „1.
Januar 1968“, ein Vergleich mit `>=` würde diese Person also als am
Stichtag oder später geboren zählen, obwohl „vor“ das Gegenteil bedeutet.
Wenn dieser Unterschied wichtig ist, vergleiche stattdessen
`birth.date.modifier` mit einer benannten Konstante, etwa
`Date.MOD_ABOUT`.

## Benannte Konstanten <a id="named-constants"></a>

Manche Felder, etwa das Geschlecht einer Person oder die Vertrauensstufe
einer Fundstelle, werden mit einer benannten Konstante statt einer rohen
Zahl verglichen (`gender == Person.MALE` oder `confidence >=
Citation.CONF_HIGH`). Diese kommen direkt aus Gramps selbst und können
daher nie von dem abweichen, was Gramps tatsächlich speichert.

### Einen Typ mit seinem Namen vergleichen <a id="comparing-a-type-with-its-name"></a>

Ein Typ, etwa der Typ eines Ereignisses, der Beziehungstyp einer Familie
oder die Beziehung eines Kindes zu einem Elternteil, lässt sich mit seinem
Namen vergleichen: `type == 'Census'` bei Ereignissen, `type in ['Birth',
'Baptism']`, `birth.type == 'Baptism'` bei Personen oder `any(c.frel ==
'Adopted' for c in child_ref_list)` bei Familien. Groß- und
Kleinschreibung spielen keine Rolle. Der Name kann der englische von
Gramps sein oder der in der Sprache, in der Gramps auf dem Server läuft
(auf einem deutschen Server also auch `type == 'Volkszählung'`).

Ein Name, den Gramps nicht eingebaut hat, gilt als selbst ausgedachter
Typ, also findet `type == 'Steuerliste'` Ereignisse, deren Typ als
„Steuerliste“ eingetippt wurde. Nur so lässt sich nach einem bestimmten
eigenen Typ fragen; die benannten Konstanten oben decken nur die von
Gramps ab.

Einen Typ mit seinem Namen zu vergleichen braucht GOQL 0.5.20 oder neuer
auf dem Server.

## Einen Wert als Spalte zeigen <a id="showing-a-value-as-a-column"></a>

Dieselben Pfade, die filtern, lassen sich auch anzeigen: Der Dialog
**Spalten** einer Liste (das Zahnrad neben ihrem Titel) fügt eine Spalte
für jeden Ausdruck hinzu, etwa `birth.place.title` oder `len(citations)`.
Siehe [Die Spalten einer Liste](Search-and-Filters.de#a-lists-columns).

## Was GOQL nicht kann <a id="things-goql-cant-do"></a>

GOQL ist ein kleiner, fester Satz von Bausteinen, keine vollständige
Programmiersprache. Alles außerhalb der Muster oben wird mit einer
Fehlermeldung abgelehnt, statt geraten.

## Mehr erfahren <a id="learning-more"></a>

Diese Seite deckt die alltäglichen Muster ab. Die eigene Schaltfläche „i“
des Suchfelds, neben dem Suchfeld jeder Ansicht, listet die genauen Felder
und Beziehungen auf, die es in *dieser* Ansicht gibt. Die vollständige
Syntaxreferenz (jeder Operator, jede Beziehung, jede Sammlung und jeder
Sonderfall, mit der Begründung dahinter) steht in
[`where_expr.md`](https://github.com/dsblank/gramps-object-query-language/blob/main/docs/where_expr.md)
im Repository
[gramps-object-query-language](https://github.com/dsblank/gramps-object-query-language),
dem Projekt, auf dem GOQL aufbaut.
