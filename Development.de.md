<!-- translated-from-sha: c2dc0eea3c15 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Development) · [Español](Development.es) · [Français](Development.fr) · [Nederlands](Development.nl) · [简体中文](Development.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Entwicklung

Diese Seite beschreibt das Einrichten einer lokalen Entwicklungsumgebung
für `app/` selbst, im Unterschied zu [Installation](Installing.de) (die
fertige Desktop-Version ausführen) und [Bereitstellung](Deploying.de) (die
Container-Form für den Betrieb). Wie die Teile zusammenpassen, steht zuerst
unter [Architektur](Architecture.de).

## Erste Schritte <a id="getting-started"></a>

```sh
git clone --recurse-submodules https://github.com/dsblank/gramps-connect.git
# (in einem vorhandenen Klon: git submodule update --init)
npm install                 # installiert den Workspace (app/ + packages/*)
cp app/.env.example app/.env.local   # zeigt auf eine laufende gramps-web-api-Instanz
npm run dev -w app          # startet den Vite-Entwicklungsserver
```

`packages/story` ist ein Git-Submodul von
[gramps-connect-stories](https://github.com/dsblank/gramps-connect-stories),
daher braucht der Klon `--recurse-submodules` (siehe
[Architektur](Architecture.de#repo-layout)).

`app/` braucht ein echtes `gramps-web-api`-Backend. Es ist ein reiner
Client, es gibt keinen Modus mit Testdaten. Die leichteste Möglichkeit ist
`dev-fixtures/layer2-local-cache/api-fixture-example/setup.sh` (siehe
[Entwicklungs-Fixtures](#dev-fixtures) unten).

Jedes Fixture startet `gramps-web-api` aus einem Quellcode-Checkout in
*derselben* Python-Umgebung wie das Fixture-Skript. Diese Umgebung braucht:

```sh
pip install -e ~/gramps/gramps --no-deps          # gramps selbst
pip install -e ~/gramps/gramps-web-api --no-deps  # + seine Abhängigkeiten, siehe unten
python3 deploy/webapi-requirements.py ~/gramps/gramps-web-api/pyproject.toml \
  | pip install -r /dev/stdin
```

`const.py` von `gramps-web-api` ruft beim Import
`gi.require_version("Gtk", "3.0")` auf. Echtes PyGObject *und* die
GTK3-Typelibs müssen also vorhanden sein
(`apt install python3-gi gir1.2-gtk-3.0` oder
`conda install -c conda-forge pygobject gtk3`). `PyICU` ist optional,
unterdrückt aber eine Warnung zur Lokalisierung und korrigiert die
Sortierung von Namen.

`app/` braucht `gramps-web-api` v3.22.0 oder neuer: Die Endpunkte
`/api/<type>/query/`, auf denen es aufbaut, kamen mit v3.21.0 (ein älteres
Release, ein Fork oder ein Branch antwortet auf jeden davon mit 404), der
Änderungsverlauf pro Objekt mit v3.22.0.

## Entwicklungs-Fixtures <a id="dev-fixtures"></a>

`dev-fixtures/` enthält echte `gramps-web-api`-Backends, gegen die `app/`
lokal läuft. Diese sind nicht Teil des ausgelieferten Produkts, sondern das,
was lokale Entwicklung ohne einen selbst eingerichteten Server möglich
macht. **Lies ein Skript, bevor du es ausführst**: Keines verträgt es, auf
einen schon gefüllten Stammbaum erneut angewandt zu werden. Jedes Fixture
meldet sich als `gramps`/`gramps` an.

- **`layer2-local-cache/api-fixture-example/`**: die leichteste
  Möglichkeit. Eine reine SQLite-Instanz auf `:5002`, geladen mit der
  offiziellen Beispieldatenbank `example.gramps` von Gramps, nützlich für
  echte Vielfalt bei Daten (Zusätze, Qualität, Bereiche/Zeiträume). Setze
  `VITE_API_BASE=http://localhost:5002` in `app/.env.local`, um darauf zu
  zeigen. Auch der Live-Abgleich funktioniert damit, da er nur
  `/api/transactions/history/` abfragt und nicht an Postgres gebunden ist.
- **`layer2-local-cache/api-fixture/`**: eine weitere reine
  SQLite-Instanz, stattdessen mit von `gramps-bench` erzeugten
  künstlichen Daten, für Tests mit einem großen Stammbaum.
- **`layer3-sync/api-fixture/`**: eine Instanz auf echtem Postgres
  (`SharedPostgreSQL`), nützlich, um wirklich gleichzeitige Änderungen
  mehrerer Schreibender am selben Stammbaum zu üben. Darauf zeigt das
  voreingestellte `VITE_API_BASE` in `app/.env.example`, und es braucht
  zusätzlich zu allem, was die SQLite-Fixtures brauchen, ein laufendes
  Postgres und das Add-on `SharedPostgreSQL`.

### Geheimnisse der Fixtures <a id="fixture-secrets"></a>

Der `SECRET_KEY` jedes Fixtures (und bei denen mit Postgres das
Datenbankpasswort) steht nicht in seiner `config.cfg`. Beide kommen aus den
Umgebungsvariablen `GRAMPSWEB_SECRET_KEY` und
`GRAMPSWEB_POSTGRES_PASSWORD`, die `config.cfg` aus einer nicht
versionierten `.env` daneben füllt. Kopiere vor dem ersten Start die
`.env.example` dieses Fixtures nach `.env` und fülle sie aus: eine beliebige
lange Zufallszeichenkette für den Schlüssel und das Passwort deiner lokalen
Postgres-Rolle.

### Medien der Fixtures <a id="fixture-media"></a>

Die hochgeladenen Medien von `layer3-sync` liegen in einem eigenen Ordner
`api-fixture/media/`, ein Unterordner pro Stammbaum. Ohne
`MEDIA_BASE_DIR` würde gramps-web-api auf den Medienpfad des Stammbaums in
Gramps zurückgreifen, und der ist der Bilder-Ordner des Desktops, wenn
keiner gesetzt ist.

## Eine Datenbank mit Gramps Web teilen <a id="sharing-a-database-with-gramps-web"></a>

Statt eines Backends aus `dev-fixtures/` kann `app/` mit der
`gramps-web-api` in einem Docker-Container von
[Gramps Web](https://www.grampsweb.org/) sprechen. Beide Frontends lesen
und schreiben dann dieselbe Datenbank. Der Befehl aus dem
[Gramps-Web-Schnellstart](https://www.grampsweb.org/install_setup/quickstart/)
behält über einen Neustart des Containers hinweg nichts, also füge Volumes
für seinen Zustand hinzu und lass den Ursprung von `app/` per CORS zu:

```sh
docker run -p 5055:5000 \
  -e GRAMPSWEB_TREE=new \
  -e GRAMPSWEB_CORS_ORIGINS=http://localhost:5173 \
  -v gramps_db:/root/.gramps/grampsdb \
  -v gramps_users:/app/users \
  -v gramps_media:/app/media \
  -v gramps_index:/app/indexdir \
  -v gramps_thumb_cache:/app/thumbnail_cache \
  -v gramps_cache:/app/cache \
  -v gramps_secret:/app/secret \
  ghcr.io/gramps-project/grampsweb:latest
```

Öffne einmal `http://localhost:5055`, um in Gramps Web das Besitzerkonto
anzulegen, setze dann `VITE_API_BASE=http://localhost:5055` in
`app/.env.local`, starte `npm run dev -w app` neu und melde dich mit
demselben Konto an. `GRAMPSWEB_CORS_ORIGINS` muss zur URL passen, unter der
du `app/` öffnest. Das `-e TREE=new` des Schnellstarts funktioniert noch,
ist aber zugunsten von `GRAMPSWEB_TREE` veraltet. Die eigene
Bereitstellungsdokumentation von Gramps Web enthält eine
`docker-compose.yml` mit denselben Volumes und dazu Celery/Redis für
Hintergrundaufgaben; ergänze dort `GRAMPSWEB_CORS_ORIGINS` in der Umgebung.

Änderungen in Gramps Web erscheinen über den Live-Abgleich in `app/`.
Gramps Web zeigt die Änderungen aus `app/` nach dem Neuladen. Das braucht
dasselbe gramps-web-api v3.22.0 oder neuer wie oben. Das aktuelle Image
`grampsweb:latest` funktioniert; Gramps Web zeigt seine API-Version unter
Einstellungen → Systeminformationen.

## Gramplet-Wheels bauen <a id="building-gramplet-wheels"></a>

[Gramplets](Gramplets.de) führen Python im Browser unter Pyodide aus, mit
lokal gebauten Wheels, die der Postinstall-Schritt von `npm install`
*überspringt* (mit einer Logzeile), solange es sie noch nicht gibt. Dann
scheitern Gramplets beim Ausführen mit
`No known package with name 'gramps-gen-lib'`. Baue sie einmal:

```sh
python3 scripts/build-stub-wheels.py    # Ersatz für gi + orjson unter Pyodide
python3 scripts/build-gramps-wheel.py   # gramps.gen.lib als Pyodide-Wheel
node app/scripts/copy-wasm.mjs          # trägt sie in public/pyodide/ ein
```

## Tests <a id="testing"></a>

```sh
npm run test -w app         # Vitest: reine Store-/Abgleichslogik, kein Rendern der ganzen App
npm run typecheck -w app    # tsc --noEmit
npm run test -w packages/gramps-date
pytest tests/               # eingebaute GOQL-Filter gegen echte gramps-core-Regeln
```

Die `pytest`-Suite (`tests/gql_presets/`, siehe ihre eigene README) prüft
jede eingebaute Vorlage der Filter (`app/src/data/gqlFilterPresets.ts`)
gegen die echte gramps-core-Klasse `Rule`, die sie nachbilden soll,
angewandt auf den mitgelieferten Beispielstammbaum von gramps-core. Sie
prüft also nicht nur „lässt sich das übersetzen“, sondern „wählt es
dieselben Zeilen wie die Desktop-Regel“. Dafür müssen
`gramps`/`gramps-object-query-language` importierbar sein (überall dort
ohnehin der Fall, wo gramps-web-api selbst läuft). Ihr eigener
JSON-Schnappschuss der Vorlagen wird automatisch aktuell gehalten, ohne
eigenen Schritt.

## Übersetzungen <a id="translations"></a>

Die Texte der Oberfläche von `app/` laufen über `t()`
(`app/src/i18n/i18n.ts`), das dem Ansatz von
[gramps-web](https://github.com/gramps-project/gramps-web) folgt: eine
einfache Nachschlagetabelle `{englisch: übersetzt}`, keine
i18n-Bibliothek. Sie wird pro Sprache aus drei Quellen zusammengeführt,
beim Aufruf von `setLanguage()` gewählt und bis zum nächsten
Sprachwechsel im Arbeitsspeicher gehalten. Spätere Quellen haben Vorrang:

- **Die eigenen Texte von gramps-web und die Texte von Gramps-Add-ons**:
  als statische Dateien `app/public/lang/{locale}.json` angelegt (in Git
  versioniert, damit die App ohne Netzwerkverbindung funktioniert) von
  `scripts/bootstrap-translations.py`. Es lädt die Komponente Gramps Web von
  [Weblate](https://hosted.weblate.org/projects/gramps-project/) herunter
  (die schreibgeschützte API ist öffentlich; ein Zip pro Komponente, ein
  Lauf kostet also zwei der 100 Anfragen pro Tag, die ein anonymer Client
  hat) und ergänzt die Texte jedes Add-ons aus
  `../addons-source/*/po/*-local.po`, wenn dieser Checkout vorhanden ist.
  Führe es aus (`python3 scripts/bootstrap-translations.py --force`, braucht
  `pip install polib`), wann immer du den statischen Bestand auffrischen
  willst; es hängt an keinem Build-Schritt. Mit `--cache DIR` bleiben die
  Downloads erhalten, ein zweiter Lauf fragt Weblate also nicht erneut. Es
  überschreibt nur Dateien unter `app/public/lang/`, und jedes schlechte
  Ergebnis ist mit einem `git checkout` rückgängig gemacht.
- **Die eigenen Texte von Gramps Connect**:
  `app/public/lang/app/{locale}.json`, für diese App geschrieben. Alles,
  was sie sagt und kein Gramps-Vokabular ist (Sätze, Schaltflächen,
  Hilfetexte, die Begriffe der Beweistafel). Die vollständigen
  Sprachen stehen in `COMPLETE_LANGUAGES`.
- **Das Vokabular von Gramps Desktop**: die Wörter, die die App mit Gramps
  gemeinsam hat (`desktopStrings` in `i18n.ts`: eine von Hand gepflegte
  Liste plus alle Namen von Gramps-Typen). Trage dort einen Text ein, wenn
  er echtes Gramps-Vokabular ist und nichts Eigenes von gramps-connect,
  geschrieben genau wie Gramps ihn schreibt
  (`node scripts/i18n-extract.mjs --where de "Home Person"` zeigt die
  Übereinstimmung). Zwei Quellen, die neuere gewinnt:
  - `app/public/lang/gramps/{locale}.json`, vom selben Bootstrap-Skript aus
    dem neuesten Gramps-Katalog auf Weblate geschrieben (nur die Wörter der
    Liste, jede Datei ist also klein); und
  - *live*, indem die Liste per POST an den Endpunkt
    `GET/POST /api/translations/<lang>` von `gramps-web-api` geschickt wird,
    der sie durch den Katalog des installierten `gramps`-Pakets laufen
    lässt. So kommt auch ein Wort, das der neueste Katalog noch nicht hat,
    von dem `gramps`, das der Server hat.

  Gramps führt einige Wörter (die Kalendernamen, „Bookmarks“) nur unter
  einem gettext-Kontext, den ein einfaches Nachschlagen verfehlt. Trage sie
  in `desktopContexts` ein, dann fragt die App nach `Kontext␄Text` (das
  Trennzeichen ist `\x04`), was der Endpunkt unverändert findet.

### Übersetzbaren Text schreiben <a id="writing-translatable-text"></a>

Schreibe ganze Sätze mit Platzhaltern `{name}` für die veränderlichen
Teile: `t("Delete {count} objects?").replace("{count}", ...)`, niemals
`"Delete " + count + " " + t("objects")`. Die Wortstellung unterscheidet
sich zwischen Sprachen, deshalb lässt sich ein aus Stücken gebauter Satz
nicht übersetzen. Für einen Satz mit Link oder Fettdruck darin verwende
`tNodes()` (`app/src/i18n/tNodes.tsx`), das `{name}` mit React-Elementen
füllt. Für „diese Person“ / „diese Familie“ und ähnliche Wendungen pro Typ
gibt es die Tabellen ganzer Wendungen in `app/src/i18n/typePhrases.ts`.

Text, der in einer Liste oder Einstellung steht und später mit
`t(variable)` übersetzt wird, wird dort, wo er steht, mit `N_("...")`
markiert. Das gibt sein Argument unverändert zurück, wie `N_()` bei
gettext. Beschreibungen, die im Änderungsverlauf des Stammbaums gespeichert
werden, bleiben Englisch, da alle, die den Verlauf lesen, denselben Text
sehen.

### Wenn ein Wort zwei Bedeutungen hat <a id="when-one-word-means-two-things"></a>

Die Kataloge sind nach dem englischen Text geordnet, derselbe englische Text
kann also nicht zwei Übersetzungen haben. Hat ein Wort anderswo eine andere
Bedeutung, gib der anderen Bedeutung einen Kontext, wie Gramps es mit
`msgctxt` von gettext tut: `tx("source code", "Code")` statt `t("Code")`.
Sein Katalogeintrag ist `Kontext<EOT>Text` (das Zeichen `\u0004` dazwischen,
so speichert ein kompilierter gettext-Katalog es, weshalb es in den
JSON-Dateien als `\u0004` erscheint). Ohne Übersetzung für diese Bedeutung
nimmt `tx()` die des einfachen Textes, aber nie die eines Gramps-Wortes,
denn Gramps' Übersetzung gilt für Gramps' Bedeutung.

Zwei Regeln halten das einfach:

- **Das einfache Wort behält Gramps' Bedeutung.** Steht das Wort in
  `desktopStrings`, bekommt die andere Bedeutung der App den Kontext, nicht
  umgekehrt. `Code` ist Gramps' Ortscode im Orts-Editor, und
  `tx("source code", "Code")` ist der Code eines Gramplets.
- **Hat Gramps für die Bedeutung einen Kontext, nimm seinen.** Das
  Papierformat „Letter“ ist `tx("paper size", "Letter")`, in
  `desktopStrings` als `"paper size\u0004Letter"` aufgeführt, damit Gramps'
  eigene Übersetzung mitkommt. Ein einfaches Wort, das Gramps nur unter
  einem Kontext führt (`Bookmarks`, die Kalendernamen, `To Do`), steht
  stattdessen in `desktopContexts`.

`scripts/i18n-extract.mjs` findet `tx()`-Aufrufe mit Literalen als
Argumenten, der Katalogtest deckt sie also ebenfalls ab. **Übersetzen
helfen** listet jede Bedeutung einzeln auf, mit ihrem Kontext unter dem
Englischen, und die kopierte Datei hat einen Eintrag pro Text mit einem
optionalen `context`.

### Prüfen, ob eine Sprache vollständig ist <a id="checking-a-language-is-complete"></a>

`node scripts/i18n-extract.mjs` listet jeden Text, den die App zeigt,
gefunden durch Parsen von `app/src` (`t("...")`, `N_("...")`,
`tNodes("...")`) und der Wortlisten des Geschichten-Editors in
`packages/story`. Das Story-Paket bringt sein eigenes Deutsch, Spanisch,
Französisch und Niederländisch mit, sodass ein Katalog die Wörter des
Geschichten-Editors nicht haben muss; in jeder anderen Sprache kommen sie
aber aus dem Katalog. `--missing de` listet die ohne Deutsch (die eigenen
Wörter von Gramps fehlen dort, da der Server sie übersetzt), und
`--calls` die Aufrufe `t(variable)`, deren Text mit `N_()` markiert sein
muss. `--where de "Clear" "Code"` sagt, aus welcher Quelle das Deutsch
jedes Wortes kommt und wie es lautet; das solltest du prüfen, bevor du
eine Beschriftung auf einer übersetzten Wiki-Seite zitierst. Für
jede Sprache in `COMPLETE_LANGUAGES` schlägt
`app/src/i18n/__tests__/appCatalogs.test.ts` fehl, wenn ein Text keine
Übersetzung hat, wenn der Katalog eine enthält, die die App nicht mehr
verwendet, oder wenn die `{Platzhalter}` einer Übersetzung nicht zum
Englischen passen. Ein neuer Text braucht also sein Deutsch, bevor er
gemergt werden kann.

`app/public/lang/app/en.json` ist die englische Vorlage: jeder Schlüssel, den
der Katalog einer Sprache enthalten kann (der eigene Text der App und die
Gramps-Wörter in `desktopOverrides`), jeweils mit dem Englisch, das er
zeigt. Übersetzungswerkzeuge wie Weblate übersetzen daraus (als
„monolingual base language file“, mit den Katalogen als
`app/public/lang/app/*.json`). Die App lädt sie nur, während **Beim
Übersetzen helfen** verwendet wird, um Text ohne Übersetzung zu erkennen.
`node scripts/i18n-extract.mjs --template` schreibt sie neu, und der
Katalogtest schlägt fehl, wenn sie nicht mehr zur App passt; zu einer
Änderung, die Text hinzufügt oder entfernt, gehört also die neu geschriebene
Vorlage.

Vorschläge aus dem Bereich **Beim Übersetzen helfen** der App (siehe „Bei
einer Übersetzung helfen“ in Verwaltung und Einstellungen) kommen als eingefügter Text (speichere ihn als
`.json`-Datei) mit englischem Text und besserer Formulierung. `node scripts/i18n-extract.mjs
--merge DATEI... de` (eine oder mehrere Dateien) zeigt jede Änderung neben der Formulierung, die sie
ersetzt (und dem Bildschirm, auf dem sie entstand, wenn die Datei ihn
nennt), und überspringt, was nicht übernommen werden kann. Formulieren zwei Dateien denselben Text verschieden, wird keine übernommen: Er wird als Konflikt aufgelistet, den du entscheiden musst. Ebenfalls übersprungen: Text, den die
App nicht mehr hat, Gramps' eigene Wörter, Formulierungen mit abweichenden
`{Platzhaltern}` und was schon aktuell ist. Geschrieben wird erst mit
`--write`.

Übersetzter Text darf für die Anzeige nicht kleingeschrieben werden
(`t(label).toLowerCase()` mitten in einem Satz): Im Deutschen werden
Substantive großgeschrieben. Verwende `lowerFirst()` aus `i18n.ts`, das
Deutsch in Ruhe lässt. `--lowercased` listet die Stellen, die es tun, und
`app/src/i18n/__tests__/lowercased.test.ts` schlägt bei jeder fehl; nur
zum Vergleichen oder als Schlüssel einer Map oder eines Sets
kleinzuschreiben ist in Ordnung.

### Diagramm zum Stand der Übersetzungen <a id="translation-status-chart"></a>

`python3 scripts/translation-status.py` zählt, wie viel von jedem Teil jede
Sprache abdeckt (den eigenen Text der App, die Wörter von Gramps, Daten, den
Geschichten-Editor, den Gramplet-Store und das Wiki), und schreibt das
Diagramm auf der Seite Verwaltung und Einstellungen,
`images/translation-status.svg` im Wiki; dieselben Zahlen gibt es als Tabelle
aus. Die Zahlen der App kommen aus `node scripts/i18n-extract.mjs --status`;
die Wörter von Gramps werden aus seinem neuesten Katalog und den po-Dateien
eines danebenliegenden Checkouts `../gramps` gezählt, da der Katalog Wörter
auslässt, die eine Sprache wie das Englische schreibt. Die Zahl für das Wiki
zählt Wörter, nicht Seiten: `translated-from-sha` jeder Übersetzung nennt die
englische Fassung, aus der sie entstand; das Skript findet sie in der
Git-Geschichte des Wikis, und die Absätze der heutigen englischen Seite, die
seitdem unverändert sind, zählen als übersetzt. Führe es nach einer neuen
Übersetzung noch einmal aus, mit `--wiki DIR` für einen anderen
Wiki-Checkout als `../gramps-connect.wiki`.

### Deutscher Stil und Glossar <a id="german-style-and-glossary"></a>

[`docs/Translating-German.md`](https://github.com/dsblank/gramps-connect/blob/main/docs/Translating-German.md)
enthält die Regeln, denen das Deutsch folgt (es sagt „du“ und verwendet
die eigenen Begriffe von Gramps, wo Gramps welche hat), und ein Glossar.
Lies es, bevor du Deutsch schreibst oder prüfst, und ergänze es, wenn eine
Durchsicht einen neuen Begriff festlegt.

### Übersetzte Wiki-Seiten <a id="translated-wiki-pages"></a>

`python3 scripts/sync-wiki-translations.py report` listet jede übersetzte
Wiki-Seite, die gegenüber ihrer englischen Seite veraltet ist, nie
gestempelt wurde oder eine andere Gliederung der Überschriften hat, und
endet mit Status 1, wenn es eine gibt. Nach dem Aktualisieren einer
Übersetzung hält `stamp PAGE LANG` das fest. `--wiki DIR` richtet beide
Befehle auf einen anderen Wiki-Checkout als `../gramps-connect.wiki`, etwa
einen Worktree auf einem Feature-Branch.

## Mitwirken <a id="contributing"></a>

Diskutiert wird im
[Gramps-Discourse-Forum](https://gramps.discourse.group/); Issues und Pull
Requests im [gramps-connect-Repository](https://github.com/dsblank/gramps-connect)
sind willkommen.

## Lizenz <a id="license"></a>

AGPL-3.0-or-later, wie `gramps-web-api` und `gramps-web`.
`packages/gramps-date` übersetzt GPL-2.0-or-later-Code aus dem Gramps-Kern
in die AGPL-3.0-or-later-Codebasis dieses Projekts. Wie die beiden
Lizenzen zusammenpassen, steht in seiner eigenen README (und unter
[Architektur](Architecture.de#repo-layout)).
