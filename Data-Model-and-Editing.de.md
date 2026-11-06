<!-- translated-from-sha: 41de42d8be69 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Data-Model-and-Editing) · [Español](Data-Model-and-Editing.es) · [Français](Data-Model-and-Editing.fr) · [Nederlands](Data-Model-and-Editing.nl) · [简体中文](Data-Model-and-Editing.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Datenmodell und Bearbeitung

Gramps Connect arbeitet mit demselben Objektmodell wie Gramps selbst. Es
gibt zehn Datensatztypen, jeder mit eigener Listenansicht, eigenem
durchsuchbarem Suchfeld (standardmäßig reiner Text, oder [GOQL](GOQL.de)
über ein Kontrollkästchen) und eigenem REST-Endpunkt auf
`gramps-web-api`:

| Typ | Listenansicht | Abfrage-Endpunkt |
|---|---|---|
| Person | Personen | `/api/people/query/` |
| Family | Familien | `/api/families/query/` |
| Event | Ereignisse | `/api/events/query/` |
| Place | Orte | `/api/places/query/` |
| Repository | Aufbewahrungsorte | `/api/repositories/query/` |
| Source | Quellen | `/api/sources/query/` |
| Citation | Fundstellen | `/api/citations/query/` |
| Media | Medien | `/api/media/query/` |
| Note | Notizen | `/api/notes/query/` |
| Tag | Etiketten | `/api/tags/query/` |

Da ein Stammbaum frei zwischen Gramps Desktop, gramps-web und Gramps
Connect wechseln kann (siehe
[Übersicht](Overview.de#part-of-the-gramps-family)), sind das genau die
Datensatztypen und Felder, die Gramps XML und GEDCOM ohnehin schon
tragen — Gramps Connect fügt keine hinzu und entfernt keine.

## Durchsuchen <a id="browsing"></a>

Einen Datensatz aus einer Liste auswählen, und alles Zugehörige —
Ereignisse, Familie, Fotos, Notizen, Quellen — erscheint daneben. In
eines davon klicken, öffnet dessen eigene Details darunter, während die
Liste und die ursprüngliche Auswahl dort bleiben, wo sie waren, egal wie
tief man geht (siehe [Suche und Filter](Search-and-Filters.de#drilling-down-without-losing-your-place)).

### Einen Datensatz als Lesezeichen setzen <a id="bookmarking-a-record"></a>

Der Stern neben dem Namen eines Datensatzes setzt ein Lesezeichen in den
gemeinsamen Gramps-Lesezeichen des Stammbaums, die **Ansicht →
Lesezeichen** auflistet. Es zu ändern erfordert die Berechtigung, den
Stammbaum zu bearbeiten (siehe
[Suche und Filter](Search-and-Filters.de#bookmarks)).

### Andere Genealogie-Websites durchsuchen <a id="searching-other-genealogy-websites"></a>

Die Seite einer Person hat neben Karte, Zeitleiste und Diagramme eine
Schaltfläche **Externe Suche**. Sie öffnet eine Liste von Websites, jede
ein Link, der die Suchergebnisse dieser Website für diese Person in einem
neuen Tab öffnet:

- Datensammlungen: FamilySearch, Ancestry, MyHeritage und Findmypast
- gemeinsame Stammbäume: WikiTree, Geni und Geneanet
- Gräber: Find A Grave und BillionGraves
- Bücher und das weitere Web: Volltextsuchen in den gescannten Büchern
  von Internet Archive und HathiTrust (Adressbücher, Orts- und
  Familiengeschichten) sowie Google

Bei jeder Website steht, ob ihre Daten für alle offen sind, ein
kostenloses Konto brauchen oder ein Abonnement.

Oben im Dialog steht, wonach gesucht wird: Vorname und Nachname der
Person, Geburts- und Sterbejahr und Geburtsort (oder Sterbeort, wenn es
keinen Geburtsort gibt). Klicken Sie auf **Bearbeiten**, um davon etwas
nur für diese Suche zu ändern, etwa um eine andere Schreibweise zu
versuchen oder einen falschen Ort wegzulassen. Der Datensatz der Person
wird nicht geändert. Die Suche sendet diese Angaben als Teil des Links an
die angeklickte Website.

**Anpassen…** lässt Sie Websites, die Sie nicht nutzen, ausschalten und
eigene hinzufügen. Eine eigene Suchmaschine besteht aus einem Namen und
einer Such-URL mit Platzhaltern wie `{{name_surname}}` oder
`{{birth_year}}`. Klicken Sie auf einen Platzhalter, um ihn einzufügen,
und prüfen Sie den Link mit **Mit dieser Person ausprobieren**, bevor Sie
ihn hinzufügen. Die Platzhalter sind dieselben wie bei Gramps Web, eine
eigene URL von dort funktioniert hier also unverändert. Diese
Einstellungen werden nur in Ihrem Browser gespeichert, nicht mit anderen
Benutzern oder anderen Geräten geteilt.

### Vorgeschlagene regionale Websites <a id="suggested-regional-sites"></a>

Die Hauptliste enthält nur Websites, die die ganze Welt abdecken.
**Anpassen…** bietet unter **Vorgeschlagene Websites** auch einige
regionale an: CompGen (Deutschland), Open Archives (Niederlande und
Belgien) und die Familienanzeigen von Trove (Australien). **Hinzufügen**
stellt eine davon neben Ihre eigenen Suchmaschinen in die Liste, und wenn
Sie sie dort entfernen, kann sie wieder hinzugefügt werden.

## Bearbeiten <a id="editing"></a>

![George VI in seinem vollständigen Formular bearbeiten: „Details“ öffnen, einen Wikipedia-Weblink hinzufügen und speichern, dann „History“ öffnen, wo der neueste Eintrag den hinzugefügten Link zeigt](images/editing.gif)

### Vollständige Bearbeitungsformulare <a id="full-editing-forms"></a>

Ein Klick auf die Bearbeiten-Schaltfläche eines Datensatzes öffnet sein
vollständiges Bearbeitungsformular, für die eigenen Angaben des
Datensatzes (einen Namen, ein Datum, eine Beschreibung) oder seine
Verbindungen zu anderen Datensätzen: etwa wie genau ein Kind mit seinen
Eltern verwandt ist.

### Schnelle Verknüpfungen mit „+“ und „−“ <a id="quick-links-with--and-"></a>

Für kleinere, alltägliche Änderungen sind die Schaltflächen „+“ und „−“
eine Abkürzung: eine vorhandene Fundstelle, ein Foto oder eine Person
anhängen, ohne ein ganzes Formular zu öffnen, oder eine bereits
verknüpfte entfernen. Sie ändern nur, womit ein Datensatz verbunden ist,
nicht seine eigenen Angaben.

Das „+“ jedes Abschnitts sitzt direkt neben dessen Überschrift (mit der
Maus darüber sehen Sie, was es hinzufügt, z. B. „Kind hinzufügen“), sodass
ein Datensatz mit überwiegend leeren Abschnitten kompakt bleibt. Etiketten
werden ebenfalls in der Zeile ihrer Überschrift gezeigt, neben ihrem
eigenen „+“.

### Weblink-Typen <a id="web-link-types"></a>

Das Feld „Typ“ eines Weblinks schlägt die eingebauten Linktypen von Gramps
vor: „E-mail“, „Web Home“, „Web Search“ und „FTP“. Ein Klick in das leere
Feld zeigt alle, Tippen grenzt sie ein.

Sie können stattdessen weiterhin eine eigene Bezeichnung eingeben, die als
benutzerdefinierter Typ gespeichert wird. Bleibt das Feld leer, wird der
Link als „Unknown“ gespeichert, dem Standard von Gramps selbst.

## Was heute vollständig bearbeitbar ist <a id="whats-fully-editable-today"></a>

**Personen** und **Familien** sind am vollständigsten, mit einer
wichtigen Ausnahme: HLT-Verordnungen sind komplett schreibgeschützt, ohne
Bearbeiten, Hinzufügen oder Lösen.

## Was teilweise bearbeitbar ist, nach Typ <a id="whats-partially-editable-by-type"></a>

### Ort <a id="place"></a>

#### Übergeordnete Orte aus Wikidata <a id="enclosing-places-from-wikidata"></a>

Die übergeordnete Hierarchie eines Orts lässt sich mit einer
Wikidata-Suche ausfüllen: nach Namen suchen, einen Treffer bestätigen, und
die Kette Stadt/Kreis/Bundesland/Land wird angelegt oder verknüpft, jede
Ebene mit eigenen Koordinaten. Es gibt noch keine Möglichkeit, einen
übergeordneten Ort unabhängig von Wikidata von Hand hinzuzufügen, zu
entfernen oder umzuordnen.

#### Ortstypen <a id="place-types"></a>

Das Feld „Typ“ jeder Ebene wird ebenfalls aus Wikidata erraten, anhand
einer Tabelle mit rund 2700 Verwaltungs- und Siedlungsklassen aus den
meisten Ländern (nicht nur dem US-typischen Stadt/County/Bundesstaat/Land).
Eine unbekannte Klasse lässt „Typ“ auf dem Bestätigungsbildschirm leer,
damit Sie ihn von Hand ausfüllen.

#### Titel nachgeschlagener Orte <a id="titles-for-looked-up-places"></a>

Jede Ebene, die die Suche anlegt, bekommt ihren eigenen Namen und einen
Titel im aktiven Ortsformat des Stammbaums. Wie Namen, Titel und ihre
Sprachen gewählt werden, steht unter
[Karten](Maps.de#names-and-titles-from-wikidata).

#### Durchsuchbare Ortstitel <a id="place-titles-you-can-search"></a>

Ein Ort hat sowohl einen **Namen** („Indianapolis“) als auch einen
gespeicherten **Titel** („Indianapolis, Marion County, Indiana, United
States“). Der Ortseditor zeigt beide. Die Ortstabelle zeigt den
gespeicherten Titel, und ihr Suchfeld durchsucht ihn, sodass eine Suche
nach „Marion“ jeden Ort findet, in dessen Titel Marion County steht, und
die Liste zeigt, warum jeder davon passte.

Die Schaltfläche **Neu aufbauen** am Feld Titel schreibt den Titel im
aktiven Ortsformat (siehe **Einstellungen**) aus dem Namen und seinen
übergeordneten Orten neu. Verwenden Sie sie, nachdem Sie einen Ort unter
einen anderen übergeordneten Ort verschoben haben, oder für einen Titel,
der älter ist als die Hierarchie des Orts. Sie ist ausgegraut, solange die
Ortsliste noch lädt und wenn der Titel schon aktuell ist.

Das Eintippen eines neuen Namens baut den Titel für Sie neu auf, solange
der Titel noch dem Namen folgte: leer, der bloße Name oder ein neu
aufgebauter Titel. Ein Titel, den Sie selbst eingetippt haben, bleibt
unberührt. Der Name selbst bleibt nur der eigene Name des Orts, damit
automatische Titel anderswo die übergeordneten Orte nicht wiederholen.

#### Einen neuen Ort hinzufügen <a id="adding-a-new-place"></a>

Der Editor eines ganz neuen Orts fragt zuerst, ob er manuell oder aus
Wikidata hinzugefügt werden soll, statt die Suche nur als weiteres Feld
neben den manuellen zu zeigen. Ein gespeicherter Ort, der erneut
bearbeitet wird, behält die Suche stattdessen als einfache
Ergänzungs-Schaltfläche.

#### Umrisse aus Wikidata <a id="outlines-from-wikidata"></a>

Dieselbe Suche kann auch einen Umriss aus Wikidata holen (ein
Kontrollkästchen auf dem Bestätigungsbildschirm, standardmäßig an), für
jede neu angelegte Ebene *und* für den hinzugefügten Ort. Die Karte zeigt
dann die tatsächliche Grenze des Orts statt nur einer Stecknadel an seinen
Koordinaten.

Der Umriss wird genauso angehängt wie eine von Hand gezeichnete
Kartenform, lässt sich also danach in der Medien-Ansicht wie jeder andere
Anhang bearbeiten oder entfernen. Er wird nach Ortstyp und Wikidata-ID
eingefärbt, damit nicht alle Orte dieselbe Füllung bekommen. Ebenen der
Hierarchie, die schon existierten oder wiederverwendet wurden, bekommen
keinen nachträglich.

Den gleichen Ort erneut nachzuschlagen fügt keine zweite Kopie seines
Umrisses hinzu: Hat der Ort schon den Umriss für dieses Wikidata-Objekt,
bleibt er, wie er ist (einschließlich Ihrer Änderungen daran), und es
wird kein neuer abgerufen.

#### Datierte Ortsnamen <a id="dated-place-names"></a>

Der eigene (primäre) Name eines Orts kann ein Datum und eine Sprache
tragen, mit demselben Datumseditor wie bei Ereignissen und Fundstellen.
Diesen liest die datumsabhängige Sichtbarkeit der Kartenüberlagerungen
(siehe [Karten](Maps.de#when-an-overlay-appears)).

#### Koordinaten beim Tippen prüfen <a id="checking-coordinates-as-you-type"></a>

Die Felder Breite und Länge werden beim Tippen geprüft, genauso wie die
Karte sie liest (siehe
[Karten](Maps.de#coordinates-in-any-gramps-format)). Unter einem lesbaren
Wert zeigt eine kleine Zeile ihn als Dezimalzahl, etwa `= 42.698611° N`.
Der Buchstabe dort ist immer der englische, sodass ein in der falschen
Sprache getippter Richtungsbuchstabe sofort auffällt: ein deutsches `O`
(Ost) erscheint in der Vorschau als `E`.

Ein nicht lesbarer Wert wird rot markiert, mit einigen Beispielformaten,
und wenn nur eines der beiden Felder ausgefüllt ist, wird vermerkt, dass
der Ort beide braucht, um auf der Karte zu erscheinen. Wie in Gramps
Desktop lässt sich ein roter Wert trotzdem speichern, damit das Korrigieren
eines anderen Feldes an einem Ort mit kaputten importierten Koordinaten
nicht blockiert wird.

#### Koordinaten von einer Kartenseite einfügen <a id="pasting-coordinates-from-a-map-site"></a>

Ein Paar „Breite, Länge“, wie Google Maps oder OpenStreetMap es kopieren
(`42.69861, 2.89556`), füllt beim Einfügen in eines der beiden Felder
beide aus. Alles, was kein Paar ist, wird normal eingefügt. Ein einzelner
Wert mit Dezimalkomma wie `42,5` bleibt unverändert, statt in Breite 42
und Länge 5 aufgeteilt zu werden.

#### Noch fehlend <a id="still-missing"></a>

- Alternative Namen: Die Liste `alt_names` eines Orts wird nur lesend
  angezeigt, ohne Möglichkeit, Einträge hinzuzufügen, zu bearbeiten oder
  zu entfernen. Jeder Eintrag ist ein Name mit eigenem Datum und eigener
  Sprache, z. B. um einen älteren Namen und seine Zeit festzuhalten.
- Historische Lagen.
- Code.

### Notiz <a id="note"></a>

Fehlend: Textformatierung und Links (Notizen sind nur reiner Text) sowie
die Formatkennung (Fließtext/Formatiert).

### Medien <a id="media"></a>

#### Was sich bearbeiten lässt <a id="what-you-can-edit"></a>

Beschreibung, Datum und Datenschutz lassen sich über eine
Bearbeiten-Schaltfläche ändern. Die Datei selbst, ihr Typ und ihre
Prüfsumme bleiben so, wie der Server sie beim Hochladen ermittelt hat.
Attribute, Fundstellen, Notizen und Etiketten lassen sich über dieselben
Abschnitte für verknüpfte Datensätze bearbeiten wie bei jedem anderen
Datensatztyp.

#### Dateien im Browser ansehen <a id="viewing-files-in-the-browser"></a>

Fotos öffnen sich per Klick in voller Größe. Ein Medien- (oder Ausgabe-)
Eintrag, dessen Datei ein PDF, Video, Audio, SVG oder ein textartiges
Format ist (HTML, JSON, reiner Text, CSV, GEDCOM, KML/XML, ...), hat
stattdessen eine Ansehen-Schaltfläche, die die Datei im Browser öffnet,
statt einen Download zu verlangen.

HTML-Vorschauen werden abgeschottet dargestellt (ohne Skripte), sodass die
Formatierung eines erzeugten Berichts sichtbar ist, ohne dass darin je
etwas ausgeführt wird. Über einen relativen Pfad verlinkte Inhalte laden
allerdings nicht, da nur diese eine Datei verfügbar ist, kein Ordner mit
Geschwisterdateien.

#### Eine Datei herunterladen <a id="downloading-a-file"></a>

Jedes Medienobjekt hat neben Ansehen eine Schaltfläche Herunterladen, auch
Dateien, die der Browser gar nicht anzeigen kann, etwa eine ZIP-Datei, wo
sie der einzige Weg ist, an die Datei zu kommen. Ausgabe-Einträge behalten
ihre eigene Schaltfläche Herunterladen oben im Bereich, die dann fragt, ob
die erzeugte Datei behalten werden soll.

Der Vollbild-Fotobetrachter und der Dateibetrachter haben ebenfalls eine
Schaltfläche Herunterladen in der oberen rechten Ecke, neben der
Schließen-Schaltfläche. Sie speichert die Datei, die schon angezeigt wird,
sodass nichts zweimal abgerufen wird.

Die Datei wird unter ihrem ursprünglichen Namen gespeichert: dem Namen,
den ein erzeugter Bericht oder Export bekommen hat, sonst dem eigenen
Dateinamen aus ihrem gespeicherten Pfad (ohne Ordner), sonst dem Handle
des Datensatzes.

## Mit vielen Datensätzen arbeiten <a id="working-with-many-records"></a>

### Mehrere Datensätze auswählen <a id="selecting-several-records"></a>

Klicken Sie auf eine Zeile, um sie auszuwählen. Strg/Cmd+Klick fügt eine
weitere Zeile hinzu oder entfernt sie, und Umschalt+Klick wählt jede Zeile
zwischen der zuletzt angeklickten und dieser aus, egal wie weit sie
auseinanderliegen. Wenn Sie kurz über der Liste verweilen, erscheint eine
Erinnerung daran.

Mit zwei ausgewählten Zeilen zeigt der rechte Bereich beide
nebeneinander, mit Zusammenführen, Löschen und Etikett darüber. Mit drei
oder mehr listet er die Auswahl auf (die ersten 100, dann wie viele noch
folgen) mit Löschen und Etikett. Jeder Eintrag heißt wie in seiner eigenen
Kopfzeile: eine Person mit Namen, ein Ereignis mit Typ und Datum (z. B.
„Geburt: 1990“).

### Alles auswählen, was eine Liste zeigt <a id="selecting-everything-a-list-shows"></a>

Strg/Cmd+A (solange Sie nicht in ein Feld tippen) wählt jede Zeile der
Liste aus: alles, was Ihre aktuelle Suche oder Ihr Filter zeigt, oder die
ganze Liste, wenn es keinen gibt. Bei einer großen Liste, die noch lädt,
zeigt der Bereich „Auswählen… 12.000 von 48.000“, und die Auswahl wird
vollständig, sobald jede Zeile da ist.

So löschen oder etikettieren Sie alles, was ein Filter findet: filtern,
Strg/Cmd+A drücken, dann Löschen oder Etikett.

### Viele Datensätze löschen <a id="deleting-many-records"></a>

Der Dialog sagt, wie viele Datensätze er löschen wird. Bei mehr als 500
fragt er zuerst nach Ihrem Passwort (außer Sie haben sich in etwa den
letzten 15 Minuten angemeldet), als Schutz davor, versehentlich die
falsche Menge zu löschen, z. B. nach Strg/Cmd+A mit dem falschen Filter.

Ein großes Löschen zeigt seinen Fortschritt und lässt sich nicht
schließen, bis es fertig ist. Ab Gramps Web API 3.25.0 läuft es auf dem
Server als eine einzige Änderung. Auf älteren Servern geht es in Portionen
von 500; schlägt also unterwegs etwas fehl, sagt der Dialog, wie viele
schon gelöscht wurden, und die Liste zeigt, was übrig ist.

Beim Löschen von Orten wird jeder Ort, den sie umschlossen, an den
nächsten noch vorhandenen Ort gehängt, egal wie viele auf einmal gelöscht
werden.

Wie jedes Löschen lässt es sich
[in Gramps Connect nicht rückgängig machen](#no-undo-yet).

### Viele Datensätze etikettieren <a id="tagging-many-records"></a>

Das Etikettieren fügt das Etikett jedem ausgewählten Datensatz einzeln
hinzu. Bei mehr als 50 zeigt der Dialog, wie viele fertig sind, und hat
eine Abbrechen-Schaltfläche; was schon etikettiert ist, bleibt
etikettiert.

## Doppelte Datensätze zusammenführen <a id="merging-duplicate-records"></a>

Jeder Datensatztyp außer Etikett lässt sich zusammenführen: zwei
Datensätze desselben Typs auswählen (Strg/Cmd+Klick in einer Liste), dann
Zusammenführen.

### Welcher Datensatz bleibt <a id="which-record-survives"></a>

Wählen Sie, welcher bleibt. Seine eigenen bestimmenden Felder (Name,
Titel, Datum usw., je nach Typ) werden behalten und die des anderen
verworfen, während listenartige Dinge wie Notizen, Fundstellen, Medien und
Attribute aus beiden zusammengeführt werden.

### Verweise auf den zusammengeführten Datensatz <a id="references-to-the-merged-record"></a>

Jeder andere Verweis auf den Datensatz, der nicht bleibt, wird auf den
bleibenden umgelenkt, bevor er gelöscht wird.

### Familien mit unterschiedlichen Eltern <a id="families-with-different-parents"></a>

Familie ist der einzige Typ, bei dem sich die zwei Datensätze bei einem
Elternteil unterscheiden können. Dann werden Sie je Rolle (Vater/Mutter)
gefragt, welche Seite behalten werden soll.

### Etiketten zusammenführen <a id="merging-tags"></a>

Gramps selbst kann Etiketten nicht zusammenführen, daher erledigt das die
App: Alles mit dem verworfenen Etikett bekommt das bleibende, und das
verworfene wird danach gelöscht.

## Bearbeitungsverlauf ansehen <a id="viewing-edit-history"></a>

Jeder Datensatz hat neben seinen Links zu Karte/Zeitleiste/Graph eine
Verlauf-Schaltfläche. Sie öffnet ein Protokoll der eigenen Änderungen
dieses Datensatzes (wer jede vorgenommen hat, wann und ob es ein
Hinzufügen, Ändern oder Löschen war), neueste zuerst, seitenweise.

Ein Klick auf einen Eintrag zeigt genau, was sich geändert hat: einen
feldweisen Vorher/Nachher-Vergleich, nicht nur die Tatsache, dass sich
etwas geändert hat.

Das ist die nachträgliche Ergänzung zur Live-Synchronisierung (siehe
[Architektur](Architecture.de#live-sync)), die Bearbeitungen nur zeigt,
während sie eintreffen. Beide lesen aus demselben Transaktionsprotokoll
von `gramps-web-api`.

### Hinzugefügte und entfernte Einträge <a id="added-and-removed-items"></a>

Fügt eine Bearbeitung einer Liste einen ganzen Eintrag hinzu oder entfernt
einen (einen Weblink, ein Attribut, eine Adresse, einen Ereignisverweis),
zeigt der Vergleich diesen Eintrag in einer Zeile mit seinen ausgefüllten
Feldern, zum Beispiel `path: https://en.wikipedia.org/wiki/George_VI, desc: Wikipedia`.

Leere Felder werden weggelassen, Typen und Daten erscheinen mit ihrem Namen,
und ein privater Eintrag ist als privat markiert.

### Noch kein Rückgängig <a id="no-undo-yet"></a>

Eine Änderung zurückzunehmen heißt, den Datensatz von Hand zurück zu
bearbeiten. Auch ein gelöschter Datensatz lässt sich in Gramps Connect
nicht zurückholen. Der Server bewahrt jede Änderung, Löschungen
eingeschlossen, weiterhin im Verlauf des Stammbaums auf; deshalb sagen
Lösch-Dialoge „Das kann hier nicht rückgängig gemacht werden.“ Siehe
[Roadmap und bekannte Einschränkungen](Roadmap.de) für den Stand dazu.

## Übergreifende Lücken <a id="cross-cutting-gaps"></a>

### GrampsType-Felder sind meist freier Text <a id="grampstype-fields-are-mostly-free-text"></a>

Der Beziehungstyp einer Familie sowie Typ und Herkunft eines Namens
haben eine Auswahlliste der eingebauten Werte von Gramps, und der Typ
eines Weblinks schlägt seine eingebauten Typen vor, nimmt aber weiterhin
eine eigene Bezeichnung an (siehe [Weblink-Typen](#web-link-types)).
Andere GrampsType-Felder, darunter der Typ eines Attributs, sind reiner
Text, noch ohne Vorschläge oder Prüfung.

### Gleichzeitige Bearbeitungen werden erkannt, nicht zusammengeführt <a id="concurrent-edits-are-caught-not-merged"></a>

Hat sich ein Datensatz auf dem Server geändert, nachdem Sie sein
Bearbeitungsformular geöffnet haben (durch jemand anderen oder einen
anderen eigenen Tab), wird das Speichern mit einem Fehler abgelehnt, statt
die andere Änderung stillschweigend zu überschreiben. Es gibt noch keine
Möglichkeit zu sehen, was sich geändert hat, oder die zwei Bearbeitungen
zusammenzuführen; Sie müssen das Formular neu öffnen und Ihre Änderung
wiederholen.

Siehe [Roadmap und bekannte Einschränkungen](Roadmap.de) dafür, wie weit die
Arbeit daran ist.
