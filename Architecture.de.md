<!-- translated-from-sha: fb0f4861f9b0 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Architecture) · [Español](Architecture.es) · [Français](Architecture.fr) · [Nederlands](Architecture.nl) · [简体中文](Architecture.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Architektur

Gramps Connect ist ein React-Frontend (`app/`), das über dessen REST-API
mit einem `gramps-web-api`-Backend spricht. Es ist kein Fork und kein
Ersatz für `gramps-web-api`, sondern ein anderer Client für denselben
Server. Zwei Mechanismen sorgen dafür, dass sich dieses Frontend zugleich
schnell und gemeinschaftlich anfühlt: ein lokaler Zwischenspeicher und
eine leichte Live-Abfrage, die auf einem Endpunkt aufsetzt, den
`gramps-web-api` ohnehin mitbringt.

## Lokaler Zwischenspeicher <a id="local-first-cache"></a>

Eine WASM-Version von SQLite läuft im Browser, spiegelt Serverdaten in
lokale Tabellen und speichert sie dauerhaft in
[OPFS](https://developer.mozilla.org/en-US/docs/Web/API/File_System_API/Origin_private_file_system)
(dem eigenen privaten Dateisystem des Browsers), sodass ein erneuter Besuch
ganz ohne Netzwerk auskommen kann. Die Daten kommen über die schnellen
Endpunkte `/api/<type>/query/` von `gramps-web-api`, die direkt in SQL
filtern (dieselben Endpunkte, in die [GOQL](GOQL.de)-Bedingungen und die
`where=`-Klauseln von [Gramplets](Gramplets.de) übersetzt werden), statt
seitenweise vollständige REST-Antworten pro Objekt abzurufen.

Der Gewinn ist das, was die [Übersicht](Overview.de#speed) beschreibt: Sobald
du einen Teil deines Stammbaums angesehen hast, fühlen sich Blättern,
Sortieren und Suchen in diesem Teil sofort an, selbst bei Stammbäumen mit
Zehntausenden Personen, wo eine solche Suche gegen ein einfaches REST-Backend
ohne Index sonst weit über eine Minute dauern kann.

Deshalb können die Desktop-Version und eine echte Serverinstallation auch
genau denselben Frontend-Code ohne Sonderfälle verwenden: Dem
Zwischenspeicher ist nur wichtig, dass er mit einer `/api/` in der Form von
`gramps-web-api` spricht, nicht, wer sie betreibt.

**Wie der Zwischenspeicher erkennt, dass er veraltet ist**: Bevor der
Client die zwischengespeicherten Zeilen einer Ansicht verwendet, prüft er
sie gegen den Server (`cacheMeta.ts`): die Backend-URL, den Stammbaum, den
Benutzer und die Spaltenaufteilung, mit denen sie erstellt wurden; Name
und ID der Datenbank; die Anzahl der Zeilen im Vergleich zu den Zählungen
von `/api/metadata/`; und den neuesten Eintrag im Änderungsverlauf des
Stammbaums, sodass eine Änderung an dieser Tabelle seit dem Schreiben des
Zwischenspeichers ein Neuladen erzwingt. Jede Abweichung verwirft die
zwischengespeicherte Kopie und lädt sie neu.

Was er nicht sieht, ist eine Änderung, die all das gleich lässt: etwa
Stammbaumdaten, die auf dem Server an der API vorbei durch dieselbe Anzahl
Zeilen ersetzt wurden. Dafür verwirft **Werkzeuge > Lokalen
Zwischenspeicher aktualisieren …** die Kopie jeder Liste in diesem Browser
und lädt sie neu (siehe
[Verwaltung und Einstellungen](Administration-and-Settings.de#updating-the-local-cache)).

## Live-Abgleich <a id="live-sync"></a>

Der Client fragt in kurzen Abständen den vorhandenen Endpunkt
`GET /api/transactions/history/` von `gramps-web-api` ab (das Änderungs-
und Rückgängig-Protokoll, das es ohnehin mitbringt, nichts dafür
Hinzugefügtes). Für jedes Objekt, das dieser Endpunkt als geändert meldet,
lädt Gramps Connect genau diese eine Zeile neu und ersetzt sie im lokalen
Zwischenspeicher.

Das ist absichtlich einfach gehalten: keine dauerhafte Verbindung im Stil
von WebSockets und keine Postgres-spezifische Änderungserfassung, nur ein
gewöhnliches, angemeldetes `GET` nach Zeitplan. Deshalb funktioniert es mit
*jedem* `gramps-web-api`-Backend, nicht nur mit einem auf Postgres. So
funktioniert tatsächlich „jemand anderes korrigiert ein Datum und dein
Bildschirm aktualisiert sich von selbst“ (siehe
[Gemeinsam arbeiten](Working-Together.de#changes-appear-as-they-happen)), und
deshalb können die [Entwicklungs-Fixtures](Development.de#dev-fixtures) den
Abgleich ohne echte Postgres-Instanz üben. Sogar die mit reinem SQLite
unterstützen ihn, da es nur eine Abfrage ist.

Was der Live-Abgleich *noch nicht* kann: Es gibt keine Anwesenheitsschicht
(wer gerade was ansieht oder bearbeitet) und keinen Verlaufsbrowser für
Benutzer, siehe [Roadmap und bekannte Einschränkungen](Roadmap.de).

## Aufbau des Repositorys <a id="repo-layout"></a>

- **`app/`**: der React-Client für den Einsatz. Alle zehn Ansichten der
  Objekttypen (Person, Familie, Ereignis, Ort, Aufbewahrungsort, Quelle,
  Fundstelle, Medium, Notiz, Etikett, siehe
  [Datenmodell und Bearbeitung](Data-Model-and-Editing.de)), Filtern mit
  `where_expr`/GOQL, ein in OPFS gespeicherter WASM-SQLite-Zwischenspeicher
  und der Live-Abgleich, hinter einer Store-Schicht auf Basis von
  `useSyncExternalStore` (`app/src/store/`) mit `@tanstack/react-virtual`
  zum Scrollen.
- **`dev-fixtures/`**: echte `gramps-web-api`-Backends, gegen die `app/`
  lokal läuft. Nicht Teil des ausgelieferten Produkts, sondern das, was
  lokale Entwicklung ohne handkonfigurierten Server möglich macht. Die drei
  Varianten (`layer2-local-cache/api-fixture`, `api-fixture-example` und
  `layer3-sync/api-fixture`) und ihr Zweck stehen unter
  [Entwicklung](Development.de#dev-fixtures).
- **`packages/gramps-date/`**: eine TypeScript-Portierung des
  `Date`-Modells von Gramps, der Kalenderumrechnung und der
  sprachabhängigen Datumsanzeige. `app/` verwendet sie, um ein
  Gramps-`Date` anzuzeigen, zu lesen oder zu bauen, ohne für jede
  Tabellenzeile einen langsamen Umweg über die Python-Datumsanzeige von
  Gramps zu nehmen. Sie deckt alle zehn Gramps-Kalender ab (mit den
  chinesischen, koreanischen und vietnamesischen Mondkalendern aus Gramps
  6.2), die strukturierte Datumseingabe und -prüfung sowie Anzeige und
  Erkennung von Daten in allen 43 Datumssprachen von Gramps (Englisch
  eingebaut, die übrigen bei Bedarf nachgeladen). Ihre Texte werden von
  `scripts/generate_gramps_locales.py` aus einem laufenden Gramps erzeugt.
  Sie ist eine Übersetzung von `gramps/gen/lib/date.py`/`gcalendar.py`/
  `_datedisplay.py`/`_dateparser.py` aus dem Gramps-Kern von Python nach
  TypeScript, in ihrer Testsuite gegen die Ausgabe und die Datumstests von
  Gramps selbst geprüft. Fehler von Gramps, die sie behebt statt sie zu
  übernehmen, stehen in ihrer `GRAMPS_BUGS.md`. Herkunft und Lizenz stehen
  in ihrer eigenen README (es ist GPL-2.0-or-later-Code in diesem
  AGPL-3.0-or-later-Projekt, so wie es auch die `gcalendar.js`-Portierung
  von gramps-web hält).
- **`packages/story/`**: ein Git-Submodul von
  [gramps-connect-stories](https://github.com/dsblank/gramps-connect-stories),
  das portable Format `.story.zip` für Geschichten (Spezifikation,
  JSON-Schema, Beispiele) und das Paket `@gramps-connect/story`, das es
  liest, schreibt und prüft. Änderungen daran werden in jenem Repository
  committet und hier durch Committen des neuen Submodul-Zeigers
  übernommen. Siehe [Geschichten und Fotos](Stories-and-Photos.de).
- **`standalone/`**: der auf PyInstaller beruhende Build von
  gramps-connect-desktop. Ein Python-Starter (`launcher.py`) bündelt das
  gebaute Frontend aus `app/` mit `gramps-web-api` und SQLite zu einer
  einzigen App in einem eigenen Fenster (oder ersatzweise im Browser).
  Siehe [Installation](Installing.de).
- **`deploy/`**: die Container-Installationen. Der Mehrbenutzer-Stack
  (`app/` + `gramps-web-api` + Postgres + Caddy + Redis/Celery) und
  tiny-host, alles in einem Container mit SQLite. Siehe
  [Bereitstellung](Deploying.de).
- **`gramplet_examples/`** und **`gramplet-store/`**: Beispiel-Gramplets
  und die Quelle für den Katalog des Gramplet-Stores in der App. Siehe
  [Gramplets](Gramplets.de).

Ein npm-Workspace auf oberster Ebene (`packages/*`, `app`) verbindet
`app/`, `packages/gramps-date` und `packages/story` als echte
Workspace-Abhängigkeiten. Die schnellen `/query/`-Endpunkte, auf die `app/`
angewiesen ist, liegen in `gramps-web-api` selbst (einem eigenen
Repository, direkt dort erweitert und abwärtskompatibel), über
[gramps-object-query-language](https://github.com/dsblank/gramps-object-query-language),
die eigentliche Umsetzung von GOQL, und nicht in diesem Repository.

## Add-ons führen Python im Browser aus <a id="add-ons-run-python-in-the-browser"></a>

[Gramplets](Gramplets.de), die Add-ons der App, laufen unter
[Pyodide](https://pyodide.org/) (zu WebAssembly kompiliertes CPython)
direkt im Browser-Tab, mit lokal gebauten Wheels von `gramps.gen.lib`
(dem Datenmodell von Gramps selbst, sodass der Python-Code eines Gramplets
echte `Person`-/`Family`-/…-Objekte sieht, keinen Nachbau). Nichts läuft
auf dem Server und nichts wird auf deinem Rechner installiert. Wie diese
Wheels gebaut werden, steht unter
[Entwicklung](Development.de#building-gramplet-wheels), und wie die
abgeschottete Schnittstelle (`people()`, `filter()`, `db`, `row()`,
`html()`, …) aufgebaut ist, unter [Gramplets](Gramplets.de).
