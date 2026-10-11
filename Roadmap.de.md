<!-- translated-from-sha: 85deb9c1dc16 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Roadmap) · [Español](Roadmap.es) · [Français](Roadmap.fr) · [Nederlands](Roadmap.nl) · [简体中文](Roadmap.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Roadmap und bekannte Einschränkungen

Gramps Connect wird aktiv weiterentwickelt. Diese Seite ist eine
ehrliche Bestandsaufnahme dessen, was noch fehlt, aus der eigenen
Liste offener Punkte des Projekts — nützlich, um zu entscheiden, ob es
bereits das abdeckt, was gebraucht wird, oder um eine Stelle zum
Mitwirken auszusuchen.

## Größte Lücken heute <a id="biggest-gaps-today"></a>

- **Die Bearbeitungsabdeckung ist nicht vollständig.** Place und Note
  fehlen jeweils bestimmte Felder. Siehe
  [Datenmodell und Bearbeitung](Data-Model-and-Editing.de) für die
  vollständige Aufschlüsselung nach Typ.

Das Zusammenführen doppelter Datensätze wird für jeden Typ außer Tag
unterstützt (das stattdessen clientseitig zusammenführt) — siehe
[Datenmodell und Bearbeitung](Data-Model-and-Editing.de#merging-duplicate-records).

## Architektur und Produktrichtung <a id="architecture-and-product-direction"></a>

- **Eine Präsenzschicht** (wer gerade was ansieht oder bearbeitet) ist
  als bewusst kurzlebiger, speicherinterner/Redis-Mechanismus geplant,
  getrennt vom dauerhaften Transaktionsverlauf-Synchronisierungsweg,
  der in [Architektur](Architecture.de#live-sync) beschrieben ist.
- **Auth/Berechtigungen.** `app/` hat ein minimales Login-Formular mit
  echten Zugangsdaten (nichts fest codiert außerhalb der
  [Desktop-Version](Installing.de)), aber noch keine Refresh-Token-Rotation
  oder Ablaufbehandlung. Die eigene `Auth`-Klasse von gramps-web ist die
  Referenz, gegen die entwickelt wird.
- **Merge-/Konflikt-UX** für wirklich gleichzeitige Bearbeitungen
  desselben Objekts ist eine offene Designfrage, noch nicht gelöst — die
  Fixture `dev-fixtures/layer3-sync/` (siehe
  [Entwicklung](Development.de#dev-fixtures)) existiert eigens, um genau
  dieses Szenario auszuüben. Ein Speichervorgang erkennt inzwischen,
  wenn sich ein Datensatz auf dem Server geändert hat, seit sein
  Bearbeitungsformular geöffnet wurde, und verweigert das Überschreiben
  (siehe
  [Datenmodell und Bearbeitung](Data-Model-and-Editing.de#cross-cutting-gaps)),
  aber das ist Konflikt-*Erkennung*, keine -Auflösung — es gibt
  weiterhin keine Möglichkeit, die beiden Versionen nebeneinander zu
  sehen oder sie zusammenzuführen.
- **Eine Filter-Pushdown-Lücke in `gramps-web-api`**: der ältere
  Endpunkt `GrampsObjectsResource.get()` lädt weiterhin
  bedingungslos jedes Objekt, bevor `filter`/`rules`/`gql`/`oql`
  angewendet wird — ein bekanntes Performance-Problem bei sehr großen
  Stammbäumen. Ein neuerer Endpunkt `ObjectQueryResource` (der, von dem
  die eigenen `/query/`-Endpunkte von Gramps Connect und [GOQL](GOQL.de)
  abhängen) macht bereits echtes SQL-Pushdown über einen anderen
  Codepfad; ob das die Reparatur des älteren Endpunkts überflüssig
  macht, ist noch eine offene Frage.
- Eine vollständige Neugestaltung der Objektmodell-Oberfläche, ein
  richtiges Designsystem und Suche-als-Navigation sind allesamt in
  Erwägung gezogene Richtungen, noch nicht eingeplant.

## Funktionsideen und Rückstand <a id="feature-ideas-and-backlog"></a>

- Gramplets erlauben, Objekte anzulegen. Datensätze ändern und löschen
  funktioniert bereits (siehe [Gramplets](Gramplets.de#changing-data)).
- Mehr Gramps-Add-on-Typen über Gramplets hinaus unterstützen —
  Werkzeuge, Berichte.
- PDF-Formulare erzeugen (würde einen PDF-Importer brauchen).
- Das Projekt unter die GitHub-Organisation `gramps-project`
  verschieben — das könnte unter anderem die Tür zu Übersetzungen über
  Gramps' bestehende Weblate-Infrastruktur öffnen.
- Kürzlich besuchte Objekte.
- **Rückgängig**, jetzt, wo der Änderungsverlauf pro Objekt (siehe
  [Datenmodell und Bearbeitung](Data-Model-and-Editing.de#viewing-edit-history))
  einer Oberfläche eine Stelle gibt, es anzubieten — eine echte
  Umsetzung bräuchte noch eine eigene Prüfung von Korrektheit und
  Konfliktbehandlung (was „rückgängig“ bedeutet, sobald jemand anderes
  den Datensatz seitdem bearbeitet hat), nicht nur einen an die
  bestehenden Diff-Daten angeschlossenen Knopf.
- Echte `<a href>`-Links für die App-interne Navigation (der Titel
  eines Datensatzes, „In seiner Listenseite öffnen“, …) statt der
  heutigen, wie Schaltflächen gestalteten Klicks, damit das native
  Rechtsklick-„In neuem Tab öffnen“/Mittelklick eines Browsers darauf
  funktioniert — praktisch, um zwei Datensätze nebeneinander zu
  vergleichen.
- Eine echte Verbindung auf Gramps-Ebene zwischen einer
  Kartenbild-Überlagerung und dem Ort, an dem sie hängt. Heute bettet
  das KML der Überlagerung das Handle des Quellbilds auf eine
  app-interne Weise ein, die Gramps selbst nicht sehen kann, es taucht
  also in einer „referenziert von“-Suche nicht auf, und das
  Werkzeug zum Entfernen ungenutzter Objekte von Gramps Desktop weiß
  nicht, dass die beiden zusammengehören — wird das Bild später von
  allem, was sonst noch darauf verweist, gelöst, würde die Überlagerung
  stillschweigend kaputtgehen.
- Bearbeitung alternativer Namen für Place (siehe
  [Datenmodell und Bearbeitung](Data-Model-and-Editing.de#whats-partially-editable-by-type))
  würde auch erlauben, dass die datumsbasierte Sichtbarkeit einer
  Kartenüberlagerung von einem bestimmten alternativen Namen ausliest,
  statt einen separaten Ortsdatensatz pro Epoche zu verlangen — heute
  brauchen zwei Überlagerungen mit unterschiedlichen Datumsbereichen am
  selben physischen Ort jeweils einen eigenen Ort, da das Datum eines
  Orts an seinem (primären) Namen hängt.

## CI und Build-Absicherung <a id="ci-and-build-gating"></a>

Ein `CI`-Workflow läuft jetzt bei jedem Push und Pull Request: Tests,
Typprüfung und ein Build, sodass ein defekter Commit automatisch
erkannt wird, statt sich darauf zu verlassen, dass jemand das von Hand
ausführt. `build-docker.yml` und `build-standalone.yml` bleiben nur
manuell auslösbar (sie brauchen einen Registry-Push oder
plattformspezifische Runner, nicht wert, bei jedem Commit ausgegeben zu
werden). Es gibt weiterhin keinen Linter (ESLint/Prettier) irgendwo im
Repository konfiguriert — ob einer hinzugefügt werden soll, wird als
offene Arbeit verfolgt. Siehe [Entwicklung](Development.de#testing) für
die Test- und Typprüfungsbefehle, die CI ausführt.

## Wo diese Liste lebt <a id="where-this-list-lives"></a>

Diese Seite ist eine Momentaufnahme. Die maßgebliche, laufend
aktualisierte Version ist `TODO.md` im
[gramps-connect-Repository](https://github.com/dsblank/gramps-connect)
— dort (und im Issue-Tracker des Repositorys) nach dem aktuellen Stand
schauen, bevor angenommen wird, dass etwas hier Aufgeführtes noch
aussteht.
