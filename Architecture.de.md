<!-- translated-from-sha: 8cfa3bc0b810 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Architecture) · [Español](Architecture.es) · [Français](Architecture.fr) · [Nederlands](Architecture.nl) · [简体中文](Architecture.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Architektur

Gramps Connect ist ein React-Frontend (`app/`), das über dessen REST-API
mit einem `gramps-web-api`-Backend spricht — es forkt `gramps-web-api`
nicht und ersetzt es nicht, es ist ein anderer Client für denselben
Server. Zwei Mechanismen machen es möglich, dass sich dieses Frontend
gleichzeitig schnell und kollaborativ anfühlt: ein lokaler Cache und ein
leichtgewichtiges Live-Sync-Polling, aufgesetzt auf einen Endpunkt, den
`gramps-web-api` bereits mitbringt.

## Lokaler Cache <a id="local-first-cache"></a>

Ein WASM-Build von SQLite läuft im Browser, spiegelt Serverdaten in
lokale Tabellen und speichert sie dauerhaft in
[OPFS](https://developer.mozilla.org/en-US/docs/Web/API/File_System_API/Origin_private_file_system)
(dem eigenen privaten Dateisystem des Browsers), sodass ein
wiederholter Besuch das Netzwerk komplett überspringen kann. Daten
werden über die schnellen, SQL-heruntergedrückten
`/api/<type>/query/`-Endpunkte von `gramps-web-api` abgerufen —
dieselben Endpunkte, zu denen [GOQL](GOQL.de)-Bedingungen und
[Gramplet](Gramplets.de)-`where=`-Klauseln kompilieren — statt sich durch
vollständige, seitenweise REST-Antworten pro Objekt zu blättern.

Der Lohn ist das, was die [Übersicht](Overview.de#speed) beschreibt: sobald
ein Teil des Stammbaums einmal angesehen wurde, fühlen sich Durchsuchen,
Sortieren und Suchen in diesem Teil danach sofort an, selbst bei
Stammbäumen mit Zehntausenden von Personen, wo diese Art der Suche
gegen ein schlichtes, unindiziertes REST-Backend sonst gut und gerne
über eine Minute dauern kann.

Das ist auch, warum die feste `admin`/`admin`-Desktop-Version und eine
echte Server-Bereitstellung genau denselben Frontend-Code ohne
Sonderbehandlung teilen können: dem Cache ist nur wichtig, dass er mit
einem `gramps-web-api`-förmigen `/api/` spricht, nicht, wer es hostet.

**Woran der Cache erkennt, dass er veraltet ist**: Bevor der Client die
zwischengespeicherten Zeilen einer Ansicht verwendet, prüft er sie gegen
den Server (`cacheMeta.ts`): die Backend-URL, den Stammbaum, den Benutzer
und das Spaltenlayout, mit denen sie erstellt wurden; Name und ID der
Datenbank; die Anzahl der Zeilen, verglichen mit den Zählungen von
`/api/metadata/`; und den neuesten Eintrag im Änderungsverlauf des
Stammbaums, sodass eine Änderung an dieser Tabelle seit dem Schreiben des
Caches ein erneutes Laden erzwingt. Jede Abweichung verwirft die
zwischengespeicherte Kopie und lädt sie neu.

Was er nicht sehen kann, ist eine Änderung, die all das gleich lässt: zum
Beispiel die Daten des Stammbaums, die auf dem Server an der API vorbei
durch dieselbe Anzahl Zeilen ersetzt wurden. Dafür verwirft
**Werkzeuge → Lokalen Cache aktualisieren…** die Kopie dieses Browsers
von jeder Liste und lädt sie neu (siehe
[Verwaltung und Einstellungen](Administration-and-Settings.de#updating-the-local-cache)).

## Live-Synchronisierung <a id="live-sync"></a>

Der Client fragt den bereits bestehenden Endpunkt
`GET /api/transactions/history/` von `gramps-web-api` ab (das
Prüf-/Rückgängig-Protokoll für Objektänderungen, das er ohnehin schon
mitbringt, nichts eigens dafür Hinzugefügtes) in kurzen Abständen. Für
jedes Objekt, das dieser Endpunkt als geändert meldet, ruft Gramps
Connect nur diese eine Zeile im lokalen Cache erneut ab und
aktualisiert sie.

Das ist absichtlich einfach gehalten: keine dauerhafte, WebSocket-
artige Verbindung und keine Postgres-spezifische Änderungserfassung
nötig, nur ein schlichtes, authentifiziertes `GET` auf einem Timer —
funktioniert also gegen *jedes* `gramps-web-api`-Backend, nicht nur
eines mit Postgres dahinter. So funktioniert tatsächlich „jemand
anderes korrigiert ein Datum und der eigene Bildschirm aktualisiert
sich von selbst“ (siehe
[Gemeinsam arbeiten](Working-Together.de#changes-appear-as-they-happen)), und so können auch die
[Dev-Fixtures](Development.de#dev-fixtures) Synchronisierung ausüben, ohne
eine echte Postgres-Instanz zu brauchen — sogar die reinen
SQLite-Varianten unterstützen es, da es nur eine Abfrage ist.

Was Live-Synchronisierung noch *nicht* tut: es gibt keine
Präsenzschicht (wer gerade was ansieht oder bearbeitet) und keinen
benutzerseitigen Verlaufs-Browser — siehe
[Roadmap und bekannte Einschränkungen](Roadmap.de).

## Repository-Aufbau <a id="repo-layout"></a>

- **`app/`** — der produktive React-Client: alle zehn
  Objekttyp-Ansichten (Person, Familie, Ereignis, Ort, Aufbewahrungsort,
  Quelle, Fundstelle, Medien, Notiz, Etikett — siehe
  [Datenmodell und Bearbeitung](Data-Model-and-Editing.de)),
  `where_expr`/GOQL-Filterung, ein in OPFS gespeicherter WASM-SQLite-
  Cache und Live-Synchronisierung, hinter einer auf
  `useSyncExternalStore` basierenden Store-Schicht
  (`app/src/store/`) mit `@tanstack/react-virtual` fürs Scrollen.
- **`dev-fixtures/`** — echte `gramps-web-api`-Backends, um `app/`
  lokal dagegen laufen zu lassen; nicht Teil des ausgelieferten
  Produkts, sondern das, was lokale Entwicklung ohne von Hand
  konfigurierten Server erst möglich macht. Siehe
  [Entwicklung](Development.de#dev-fixtures) für die drei Varianten
  (`layer2-local-cache/api-fixture`, `api-fixture-example` und
  `layer3-sync/api-fixture`) und wofür jede da ist.
- **`packages/gramps-date/`** — ein TypeScript-Port von Gramps' eigenem
  `Date`-Modell, Kalenderumrechnung und lokalisierter Datumsanzeige, von
  `app/` verwendet, um eine Gramps-`Date`-Struktur zu rendern, zu parsen
  oder zu bauen, ohne einen langsamen Netzwerk-Umweg pro Objekt über
  Gramps' eigenen Python-Datumsanzeiger für jede Zeile einer Tabelle. Es
  deckt alle zehn Gramps-Kalender ab (einschließlich der chinesischen,
  koreanischen und vietnamesischen Mondkalender von Gramps 6.2),
  strukturierte Datumseingabe und -validierung sowie Gramps'
  Datumsanzeige und -erkennung in allen 43 Datumssprachen von Gramps
  (Englisch eingebaut, die übrigen bei Bedarf nachgeladen), deren
  Zeichenketten sein `scripts/generate_gramps_locales.py` aus einem
  laufenden Gramps erzeugt. Es ist eine Übersetzung von Gramps' eigenem
  `gramps/gen/lib/date.py`/`gcalendar.py`/`_datedisplay.py`/
  `_dateparser.py` aus Python nach TypeScript, in seiner Testsuite gegen
  Gramps' eigene Ausgabe und die Datumssätze aus Gramps' Unit-Tests
  gegengeprüft; Gramps-Fehler, die es behebt statt sie zu übernehmen,
  sind in seiner `GRAMPS_BUGS.md` aufgeführt. Siehe seine eigene README
  für die vollständige Herkunfts- und Lizenzgeschichte (es ist
  GPL-2.0-or-later-Code, eingefaltet in dieses AGPL-3.0-or-later-Projekt,
  genau wie es der eigene `gcalendar.js`-Port von gramps-web bereits tut).
- **`standalone/`** — der PyInstaller-basierte Build von
  gramps-connect-desktop: ein Python-Launcher (`launcher.py`), der das
  gebaute Frontend von `app/` mit `gramps-web-api` und SQLite zu einer
  einzigen App mit nativem Fenster (oder Browser-Rückfall) bündelt.
  Siehe [Installation](Installing.de).
- **`deploy/`** — die containerisierte Mehrbenutzer-Bereitstellung
  (`app/` + `gramps-web-api` + Postgres + Caddy + Redis/Celery). Siehe
  [Bereitstellung](Deploying.de).
- **`gramplet_examples/`** und **`gramplet-store/`** — Beispiel-
  Gramplets und der Quellinhalt für den Katalog des In-App-
  Gramplet-Stores. Siehe [Gramplets](Gramplets.de).

Ein npm-Workspace auf oberster Ebene (`packages/*`, `app`) verbindet
`app/` und `packages/gramps-date` als echte Workspace-Abhängigkeiten.
Die schnellen `/query/`-Endpunkte, von denen `app/` lebt, liegen
tatsächlich in `gramps-web-api` selbst (ein separates Repository, direkt
darin erweitert, abwärtskompatibel), über
[gramps-object-query-language](https://github.com/dsblank/gramps-object-query-language),
GOQLs eigener Implementierung — nicht in diesem Repository.

## Add-ons führen Python im Browser aus <a id="add-ons-run-python-in-the-browser"></a>

[Gramplets](Gramplets.de) — die Add-ons der App — laufen unter
[Pyodide](https://pyodide.org/) (nach WebAssembly kompiliertes CPython)
direkt im Browser-Tab, gegen lokal gebaute Wheels von `gramps.gen.lib`
(Gramps' eigenem Datenmodell, sodass der Python-Code eines Gramplets
echte `Person`/`Family`/…-Objekte sieht, keine Neuimplementierung).
Keine serverseitige Ausführung und nichts auf dem eigenen Rechner
installiert — siehe
[Entwicklung](Development.de#building-gramplet-wheels) dafür, wie diese
Wheels gebaut werden, und [Gramplets](Gramplets.de) dafür, wie die
sandboxed API (`people()`, `filter()`, `db`, `row()`, `html()`, …)
zusammengesetzt ist.
