<!-- translated-from-sha: cc9ab0f05462 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Gramplets) · [Español](Gramplets.es) · [Français](Gramplets.fr) · [Nederlands](Gramplets.nl) · [简体中文](Gramplets.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Gramplets und der Add-on-Store

Gramplets sind die Add-ons von Gramps Connect: kleine Python-Programme, die
den Stammbaum abfragen und ein Ergebnis zeigen, etwa eine Tabelle, ein
Diagramm, reinen Text oder HTML. Wie Sie eigene schreiben, steht unter
[Gramplets schreiben](Writing-Gramplets.de).

![Das Gramplet „Age at Death by Decade“ aus dem Gramplet Store installieren und dann über das Menü „Gramplets“ ausführen: es öffnet sich in einem eigenen Fenster und zeichnet sein Diagramm](images/gramplets.gif)

## Zwei Arten von Gramplets <a id="two-kinds-of-gramplet"></a>

- **Gramplets** laufen über das Menü **Gramplets** in einem eigenen
  Fenster.
- **Ansichts-Gramplets** sitzen in einem Bereich unter einer Liste
  (Personen, Familien oder jeder andere Datensatztyp) und folgen dem, was
  Sie dort auswählen.

## Echtes Python, in Ihrem Browser <a id="real-python-in-your-browser"></a>

Jedes Gramplet ist echtes Python und läuft direkt in Ihrem Browser-Tab
unter [Pyodide](https://pyodide.org/) (zu WebAssembly kompiliertes
CPython), gegen lokal gebaute Wheels von Gramps' eigenem Datenmodell
`gramps.gen.lib`. Nichts wird auf Ihrem Rechner installiert, und nichts
läuft auf einem Server. Siehe
[Architektur](Architecture.de#add-ons-run-python-in-the-browser).

Das bedeutet auch, dass jedes Gramplet bearbeitbar ist. Öffnen Sie eines im
Gramplet-Editor der App, und Sie sehen seinen tatsächlichen Quellcode, den
Sie ändern können: wie ein Diagramm aussieht, wonach eine Suche sucht, oder
ein neues Gramplet von Grund auf, alles ohne die App zu verlassen.

## Wer Gramplets nutzen kann <a id="who-can-use-gramplets"></a>

Jeder, der im Stammbaum angemeldet ist, kann seine Gramplets
**ausführen**. Nur der **Eigentümer** des Stammbaums oder ein Site-**Admin**
kann sie **schreiben**: eines anlegen, seinen Code bearbeiten oder eines
über den Store installieren, aktualisieren oder entfernen. Für alle anderen
erscheinen der Store, **Neues Gramplet…** und die Bearbeiten-Stifte nicht.

| Rolle | Gramplets ausführen | Gramplets schreiben / installieren |
|---|---|---|
| Gast | ✓ (außer private) | — |
| Mitglied | ✓ | — |
| Mitwirkender | ✓ | — |
| Bearbeiter | ✓ | — |
| Eigentümer | ✓ | ✓ |
| Admin | ✓ | ✓ |

### Warum Schreiben Eigentümerrechte braucht <a id="why-writing-needs-owner-rights"></a>

Der Code eines Gramplets läuft im Browser aller, die es nutzen, sodass eine
Änderung daran den Stammbaum für alle betrifft, nicht nur Ihre eigenen
Bearbeitungen. Das braucht mehr als die üblichen Rechte eines Bearbeiters.

### Private Gramplets

Ein Gramplet wird als gewöhnliches Medienobjekt mit dem Etikett *Gramplet*
gespeichert, daher gelten die üblichen Datenschutzregeln: Ist es als privat
markiert, sehen Gäste es nicht.

### Gramplets, die Daten ändern <a id="gramplets-that-change-data"></a>

Nur ein Eigentümer oder Admin kann **Datenänderungen erlauben** für ein
Gramplet einschalten (siehe [Daten ändern](#changing-data)). Jeder kann
einen **Probelauf** eines solchen Gramplets machen, der nichts speichert.
Das **Speichern** seiner Änderungen braucht **Bearbeiter**-Rechte oder
höher (die eigenen Hinzufügen-, Bearbeiten- und Löschen-Rechte des
Servers), daher ist für Gäste, Mitglieder und Mitwirkende die Schaltfläche
**Ausführen** deaktiviert.

## Der Gramplet-Store <a id="the-gramplet-store"></a>

Der Store ist ein Katalog in der App: Öffnen Sie ihn über
**Gramplets → Gramplet-Store…**. Er hat zwei Reiter, **Gramplets** und
**Ansichts-Gramplets**. Installieren, aktualisieren oder entfernen Sie
jeden Eintrag mit einem Klick.

### Nach dem Installieren <a id="after-installing"></a>

- Ein installiertes Gramplet erscheint sofort im Gramplets-Menü, nach
  seiner Kategorie gruppiert.
- Ein installiertes Ansichts-Gramplet wird mit dem **+** im
  Ansichts-Gramplets-Bereich einer Liste hinzugefügt.

### Neue Gramplets ohne Upgrade <a id="new-gramplets-without-upgrading"></a>

Der Store wird unabhängig von den eigenen Releases von Gramps Connect
veröffentlicht. Der Katalog ist statischer Inhalt
([`gramplet-store/`](https://github.com/dsblank/gramps-connect/tree/main/gramplet-store)
im Repository), den die laufende App abruft, nicht Teil des App-Builds,
sodass neue Gramplets erscheinen können, ohne dass jemand Gramps Connect
aktualisiert.

### Gramplets im Store <a id="gramplets-in-the-store"></a>

Diese laufen über das Gramplets-Menü:

| Gramplet | Was es tut |
|---|---|
| Age at Death by Decade | Diagramm des mittleren Sterbealters (Median) für jedes Jahrzehnt der Geburt oder des Todes |
| Mark Unsourced People Private | Markiert alle Personen ganz ohne Quelle als privat — ändert Daten, daher ist das Öffnen ein Probelauf, der auflistet, wer sich ändern würde, und **Ausführen** speichert es (siehe [Daten ändern](#changing-data)) |
| People Without Sources | Alle ohne Zitat an sich selbst oder an einem ihrer Ereignisse (ein Durchlauf über den ganzen Stammbaum mit Fortschrittsbalken) |
| Possible Duplicate People | Gleichnamige Personen, die innerhalb weniger Jahre voneinander geboren sind, zum Prüfen und Zusammenführen |
| Tag People | Fügt allen im aktuellen Personenfilter ein Tag hinzu, das Sie aus einer Liste wählen — ändert Daten, daher ist es ein Probelauf, bis Sie auf **Ausführen** klicken |

### Ansichts-Gramplets im Store <a id="view-gramplets-in-the-store"></a>

Diese sitzen unter einer Liste:

| Ansichts-Gramplet | Was es tut |
|---|---|
| Age-at-Death Histogram | Interaktives Plotly-Histogramm des Sterbealters über den Stammbaum (oder die aktuell gefilterte Liste) |
| All Relationships to Home Person | Jeder Weg, auf dem die ausgewählte Person mit Ihrer Ausgangsperson verwandt ist, mit den gemeinsamen Vorfahren, über die jeder führt |
| Attributes / Backlinks / Children / Citations / Coordinates / Events / Gallery / Notes | Detailbereiche im Stil der Desktop-Gramplets für den ausgewählten Datensatz |
| Born In | Nachschlagen nach Geburtsort |
| Crossing Relationships | Abfragen über mehrere Datensätze hinweg: Personen, die am selben Ort geboren und gestorben sind, gut belegte Personen ohne Notizen, Familien mit mehr als 4 Kindern |
| GOQL Query | Eine rohe GOQL-where-Bedingung eintippen und Feldausdrücke als Spalten wählen |
| Hello Table | Das minimale Einstiegsbeispiel |
| People Search | Eine Live-Suche nach Personen während der Eingabe, nach Name, Geschlecht und Sterbedatum |
| Phonebook Surname Sort | Akzent-unabhängige Nachnamensortierung (z. B. sortiert „Müller“ neben „Muller“) |
| Relationship to Home Person | Wie die ausgewählte Person mit Ihrer Ausgangsperson verwandt ist, mit einem Diagramm der Personen dazwischen (siehe unten) |
| Selected Record | Reagiert auf den gerade geöffneten Datensatz |
| To-Do / Todo Tracker | Verfolgt Forschungs-To-dos über den ganzen Stammbaum |
| Tree Statistics | Ein Dashboard mit Datensatzzahlen und abgeleiteten Prozentwerten |

### Das Verwandtschaftsdiagramm <a id="the-relationship-chart"></a>

**Relationship to Home Person** sagt, wie die ausgewählte Person mit Ihrer
Ausgangsperson verwandt ist, mit denselben Worten, die die Statusleiste von
Gramps Desktop verwendet („Cousin 2. Grades“). Darunter zeichnet
es die Personen, über die die Verwandtschaft läuft.

Das Diagramm ist das in der Genealogie übliche „umgekehrte V“. Oben steht
der gemeinsame Vorfahr oder das Vorfahrenpaar nebeneinander. Die Linie Ihrer
Ausgangsperson läuft links hinunter, die der ausgewählten Person rechts,
eine Zeile pro Generation. Bei einer Verwandtschaft mit Generationsabstand
ist eine Seite einfach eine Zeile länger. Jede Karte zeigt den Namen der
Person (im Namensformat Ihres Stammbaums), ihre Jahre und wie sie mit
Ihrer Ausgangsperson verwandt ist; fahren Sie mit der Maus über eine Karte
für die vollständigen Daten. Ein Klick auf eine Karte bietet dieselben
Möglichkeiten wie eine Person in einer Gramplet-Tabelle: sie unter Personen
öffnen oder auf der Karte, der Zeitleiste oder im Baum zeigen.

Ein Ehepartner erscheint als zwei nebeneinander verbundene Karten, und ein
direkter Vorfahr oder Nachkomme ist eine einzelne Spalte.

### Angeheiratete <a id="in-laws"></a>

Der Verwandtschaftsrechner von Gramps, den gramps-connect nach der
Formulierung fragt, liefert nur Blutsverwandte (einschließlich Stief- und
Halbverwandtschaften) und Ehepartner, daher zeigt die Statusleiste von
Gramps Desktop für den Vater Ihrer Frau nichts. Gramps Desktop findet
Angeheiratete nur in seiner Schnellansicht **Alle Beziehungen**.

Das Diagramm findet sie auf dieselbe Weise: Gibt es keine
Blutsverwandtschaft, sucht es über eine Ehe an einem oder beiden Enden.
Das deckt die Verwandten Ihres Ehepartners ab („Vater der Ehefrau“), die
Ehepartner Ihrer Verwandten („Ehefrau des Bruders“) und die Ehepartner der
Verwandten Ihres Ehepartners („Ehefrau des Bruders der Ehefrau“). Jede
eingeheiratete Person steht neben ihrem Ehepartner, durch Ringe verbunden,
und die Karten jenseits einer Ehe sagen, wie sie darüber verwandt sind.

### Verwandtschaftsdiagramme in eigenen Gramplets <a id="relationship-charts-in-your-own-gramplets"></a>

Das Diagramm gehört zur App und wird nicht vom Gramplet gezeichnet, daher
kann jedes Gramplet eines zeigen. `db.get_relationship_paths()` findet die
Personen zwischen zwei Personen, jede beschriftet mit ihrer Verwandtschaft
zur ersten, und `relationship_chart(path)` zeichnet einen dieser Pfade. Ein
Pfad sind einfache Daten, also kann ein Gramplet vorher die Beschriftung
jeder Karte ändern oder einen eigenen Pfad bauen. Siehe die Hilfe
**Writing a Gramplet** im Editor.

## Der Ansichts-Gramplets-Bereich <a id="the-view-gramplets-panel"></a>

Auf jeder Liste (Personen, Familien, Ereignisse, …) erscheinen die
hinzugefügten Ansichts-Gramplets als Reiter in einem einklappbaren Bereich
**Ansichts-Gramplets** unter der Tabelle.

Der Bereich ist anfangs eingeklappt, und ein Ansichts-Gramplet läuft nur,
solange der Bereich offen ist: Aufklappen führt den ausgewählten Reiter
aus. Eingeklappt kostet der Bereich nichts, da kein Python geladen wird,
bevor Sie ihn öffnen.

Der erste Lauf einer Sitzung lädt außerdem die Python-Laufzeit im Browser
und kann daher einige Sekunden dauern. Spätere Läufe sind schnell.

## Gramplets in einem eigenen Fenster <a id="gramplets-in-their-own-window"></a>

Ein Gramplet (im Unterschied zu einem Ansichts-Gramplet) ist an keine Liste
gebunden. Wählen Sie eines aus dem Menü **Gramplets**, das in Untermenüs
nach Kategorie gruppiert ist, sobald es mehr als eine gibt, und es öffnet
sich in einem schwebenden Fenster.

### Ausführen <a id="running"></a>

Ein Gramplet läuft, sobald sein Fenster sich öffnet. Eines, das zuerst eine
Eingabe braucht, etwa einen Nachnamen oder eine Anzahl von Generationen,
zeichnet eigene Felder und eine Schaltfläche **Ausführen**, dieselben
Widgets, die Ansichts-Gramplets verwenden.

Gramplets, die Daten ändern (im Menü mit ✎ markiert), machen beim Öffnen
einen Probelauf und haben die Schaltflächen **Probelauf** / **Ausführen**
und **Rückgängig**. Siehe [Daten ändern](#changing-data).

### Die Liste dahinter <a id="the-list-behind-it"></a>

Ist in der Hauptansicht eine Liste geöffnet, sieht das Gramplet ihren
ausgewählten Datensatz und ihren aktuellen Filter, so wie sie beim Start
des Laufs waren. Anschließendes Navigieren ändert einen laufenden Lauf
nicht.

### Fortschritt und Abbrechen <a id="progress-and-cancel"></a>

Ein längeres Gramplet zeigt während der Arbeit einen Fortschrittsbalken.
**Abbrechen** stoppt es sofort und behält, was es bis dahin erzeugt hat.

### Weiterarbeiten, während es läuft <a id="working-while-it-runs"></a>

Minimieren Sie ein Fenster (▾), und es wird zu einem kleinen Chip am
unteren Bildschirmrand, der zeigt, wie weit es ist; der Lauf geht weiter.
Wenn ein minimiertes Gramplet fertig ist, erhalten Sie eine Benachrichtigung
mit einer Schaltfläche **Anzeigen**.

Mehrere Gramplets können gleichzeitig laufen (bis zu fünf Fenster), jedes
unabhängig, und sie bleiben offen, während Sie zwischen Ansichten
wechseln.

### Verschieben und Größe ändern <a id="moving-and-resizing"></a>

Ziehen Sie ein Fenster an seiner Titelleiste, ändern Sie seine Größe an der
Ecke oder maximieren Sie es (⤢ oder Doppelklick auf den Titel). Jedes
Gramplet merkt sich Größe und Position seines Fensters in Ihrem Browser.

### Seinen Code bearbeiten <a id="editing-its-code"></a>

Für den Eigentümer des Stammbaums oder einen Site-Admin hat die Titelleiste
des Fensters einen Stift (✎), der den Gramplet-Editor öffnet. Speichern
startet das Fenster mit Ihren Änderungen neu.

### Schließen <a id="closing"></a>

Um ein Gramplet noch einmal von vorn auszuführen, schließen Sie sein
Fenster und wählen Sie es erneut aus dem Menü. Das Schließen eines noch
laufenden Fensters fragt vorher nach, ebenso das Verlassen oder Neuladen
der Seite. Das Schließen des Browser-Tabs stoppt jeden Lauf.

Ergebnisse werden nur im Fenster angezeigt; sie werden noch nirgends
gespeichert.

## Daten ändern <a id="changing-data"></a>

Ein Gramplet (nie ein Ansichts-Gramplet) kann Datensätze ändern und
löschen, sobald **Datenänderungen erlauben** dafür eingeschaltet ist.
Solche Gramplets sind im Menü mit ✎ markiert, und nichts, was sie tun,
wird gespeichert, bevor Sie es verlangen.

### Zuerst ein Probelauf <a id="dry-run-first"></a>

Das Öffnen des Fensters macht einen Probelauf. Nichts wird gespeichert;
unter der Ausgabe listet ein gelber Kasten **Probelauf** jeden Datensatz,
der sich ändern würde, mit altem und neuem Wert jedes geänderten Felds,
und jeden Datensatz, der gelöscht würde, mit der Anzahl anderer
Datensätze, die noch auf ihn verweisen.

### Dann Ausführen <a id="then-run"></a>

**Ausführen** speichert die Änderungen, jede Gruppe als eine Transaktion,
sodass sie als ein Eintrag im Verlauf des Stammbaums erscheint. Solange das
Ergebnis eines echten Laufs angezeigt wird, steht in der Titelleiste
**Änderungen werden gespeichert**, und der Kasten unter der Ausgabe wird
grün und markiert jede Gruppe als *gespeichert*.

Lehnt der Server eine Gruppe ab, meist weil jemand anderes einen ihrer
Datensätze geändert hat, nachdem das Gramplet ihn gelesen hatte, wird
nichts aus dieser Gruppe gespeichert, der Lauf stoppt mit einem Fehler, und
vorher gespeicherte Gruppen bleiben gespeichert.

### Rückgängig <a id="undo"></a>

Nach einem echten Lauf zeigt das Fenster, wie viele Gruppen gespeichert
wurden, und eine Schaltfläche **Rückgängig**, die sie zurücknimmt, die
letzte zuerst. Rückgängig verweigert eine Gruppe, deren Datensätze seitdem
jemand geändert hat, statt diese Bearbeitungen zu überschreiben. Es wird
nur für das aktuelle Ergebnis des Fensters angeboten: Ein erneuter Lauf des
Gramplets oder das Schließen seines Fensters beendet es.

Wie man ein Gramplet schreibt, das Daten ändert, steht unter
[Gramplets schreiben](Writing-Gramplets.de#changing-data-from-code).

## Was Gramplets noch nicht können <a id="what-gramplets-cant-do-yet"></a>

Gramplets können Datensätze ändern und löschen, aber noch keine neuen
anlegen. Für andere Gramps-Add-on-Typen (Werkzeuge, Berichte) gibt es auch
noch keine Entsprechung. Siehe
[Roadmap und bekannte Einschränkungen](Roadmap.de) für den aktuellen Stand.
