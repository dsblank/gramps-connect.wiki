<!-- translated-from-sha: f156c4becd2d -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Roadmap) · [Español](Roadmap.es) · [Français](Roadmap.fr) · [Nederlands](Roadmap.nl) · [简体中文](Roadmap.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Roadmap und bekannte Einschränkungen

Gramps Connect wird aktiv weiterentwickelt. Diese Seite sagt ehrlich, was
noch fehlt, und stützt sich auf die Liste offener Punkte des Projekts.
Sie hilft bei der Entscheidung, ob die App schon abdeckt, was du brauchst,
oder bei der Suche nach einer Stelle, an der du mithelfen kannst.

## Die größten Lücken heute <a id="biggest-gaps-today"></a>

- **Die Bearbeitung ist noch nicht vollständig.** HLT-Verordnungen an
  Personen und Familien sind weiterhin nur lesbar. Die vollständige
  Aufstellung Typ für Typ steht unter
  [Datenmodell und Bearbeitung](Data-Model-and-Editing.de).

Doppelte Datensätze zusammenführen geht für jeden Typ außer Etiketten
(die stattdessen im Browser zusammengeführt werden), siehe
[Datenmodell und Bearbeitung](Data-Model-and-Editing.de#merging-duplicate-records).

## Architektur und Produktrichtung <a id="architecture-and-product-direction"></a>

- **Eine Anwesenheitsschicht** (wer gerade was ansieht oder bearbeitet)
  ist als bewusst flüchtiger Mechanismus im Arbeitsspeicher bzw. in Redis
  geplant, getrennt vom dauerhaften Abgleich über den Änderungsverlauf, der
  unter [Architektur](Architecture.de#live-sync) beschrieben ist.
- **Zusammenführen bei Konflikten**, also die Bedienung bei wirklich
  gleichzeitigen Änderungen am selben Objekt, ist eine offene
  Designfrage. Das Testszenario `dev-fixtures/layer3-sync/` (siehe
  [Entwicklung](Development.de#dev-fixtures)) gibt es genau dafür. Beim
  Speichern wird inzwischen erkannt, wenn sich ein Datensatz auf dem
  Server geändert hat, seit sein Bearbeitungsdialog geöffnet wurde, und
  das Überschreiben wird verweigert (siehe
  [Datenmodell und Bearbeitung](Data-Model-and-Editing.de#cross-cutting-gaps)).
  Das ist aber nur das *Erkennen* eines Konflikts, nicht seine Lösung: Es
  gibt noch keine Möglichkeit, beide Fassungen nebeneinander zu sehen oder
  zusammenzuführen.
- **Eine Filter-Lücke in `gramps-web-api`**: Der ältere Endpunkt
  `GrampsObjectsResource.get()` lädt weiterhin ausnahmslos jedes Objekt,
  bevor er `filter`/`rules`/`gql`/`oql` anwendet. Das ist ein bekanntes
  Leistungsproblem bei sehr großen Stammbäumen. Ein neuerer Endpunkt,
  `ObjectQueryResource` (auf dem die `/query/`-Endpunkte von Gramps
  Connect und [GOQL](GOQL.de) beruhen), filtert schon über einen anderen
  Codepfad direkt in SQL. Ob er die Korrektur des älteren Endpunkts
  überflüssig macht, ist noch offen.

## Ideen und Rückstand <a id="feature-ideas-and-backlog"></a>

- Weitere Arten von Gramps-Add-ons über Gramplets hinaus unterstützen,
  etwa Werkzeuge und Berichte.
- PDF-Formulare erzeugen (bräuchte einen PDF-Import).
- Das Projekt in die GitHub-Organisation `gramps-project` umziehen. Unter
  anderem könnte das Übersetzungen über die vorhandene Weblate-Infrastruktur
  von Gramps ermöglichen.
- Zuletzt besuchte Elemente.
- **Löschen auch später rückgängig machen.** Die meisten Änderungen lassen
  sich über die Meldung direkt danach oder über den Verlauf eines
  Datensatzes rückgängig machen (siehe
  [Datenmodell und Bearbeitung](Data-Model-and-Editing.de#undoing-a-change-from-history)).
  Ein gelöschter Datensatz hat aber keinen Verlauf mehr, von dem man
  ausgehen könnte. Eine Massenlöschung, oder eine Löschung, deren Meldung
  schon verschwunden ist, lässt sich daher noch nicht rückgängig machen.
  Dafür braucht es eine Liste aller Änderungen im ganzen Stammbaum.
- Echte `<a href>`-Links für die Navigation in der App (der Titel eines
  Datensatzes, „In seiner Liste öffnen“ …) statt der heutigen
  Klicks im Stil von Schaltflächen. Dann funktionieren das „In neuem Tab
  öffnen“ des Browsers per Rechtsklick und der Mittelklick, praktisch zum
  Vergleichen zweier Datensätze nebeneinander.
- Eine echte Verknüpfung auf Gramps-Ebene zwischen einer
  Kartenüberlagerung und dem Ort, an dem sie hängt. Heute bettet die KML
  der Überlagerung den Verweis auf das Ausgangsbild auf eine App-interne
  Weise ein, die Gramps selbst nicht sieht. Sie taucht daher bei keiner
  Suche nach Verweisen auf, und das Werkzeug zum Entfernen unbenutzter
  Objekte in Gramps weiß nicht, dass beide zusammengehören. Wird das Bild
  später von allem anderen gelöst, was darauf verweist, ginge die
  Überlagerung unbemerkt kaputt.
- Alternative Namen für Orte bearbeiten (siehe
  [Datenmodell und Bearbeitung](Data-Model-and-Editing.de#whats-partially-editable-by-type))
  würde es einer Kartenüberlagerung auch erlauben, ihren Zeitraum aus
  einem bestimmten alternativen Namen zu lesen, statt für jede Epoche einen
  eigenen Ort zu verlangen. Heute brauchen zwei Überlagerungen mit
  verschiedenen Zeiträumen an derselben Stelle je einen eigenen Ort, weil
  das Datum eines Ortes an seinem (Haupt-)Namen hängt.

- Auf der [Beweistafel](Evidence-Board.de): ein Hinweisblatt, das ein Foto
  nach seinem Inhalt datiert (Art des Fotos, Kleidung, Autos); eine
  heruntergeladene Fallakte importieren; eine einzelne Karte besprechen;
  einen Scan direkt auf die Tafel ziehen; „Woher weißt du das?“ von einer
  unbelegten Karte aus; und eine Seitenleiste, die auf dem Handy
  funktioniert.

## CI und Build-Prüfungen <a id="ci-and-build-gating"></a>

Ein `CI`-Workflow läuft jetzt bei jedem Push und Pull Request: Tests,
Typprüfung und ein Build. So fällt ein kaputter Commit automatisch auf,
statt dass jemand das von Hand ausführen muss. `build-docker.yml` und
`build-standalone.yml` werden weiterhin nur von Hand gestartet (sie
brauchen einen Push in eine Registry oder plattformspezifische Runner,
was sich nicht für jeden Commit lohnt). Es gibt im Repository noch keinen
Linter (ESLint/Prettier); ob einer dazukommt, ist als offene Arbeit
vermerkt. Die Test- und Typprüfungsbefehle, die CI ausführt, stehen unter
[Entwicklung](Development.de#testing).

## Wo diese Liste lebt <a id="where-this-list-lives"></a>

Diese Seite ist eine Momentaufnahme. Die maßgebliche, laufend
aktualisierte Fassung ist `TODO.md` im
[gramps-connect-Repository](https://github.com/dsblank/gramps-connect).
Sieh dort (und in den Issues des Repositorys) nach dem aktuellen Stand,
bevor du annimmst, dass etwas von hier noch offen ist.
