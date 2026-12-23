<!-- translated-from-sha: 71cc16003fec -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Development) · [Deutsch](Development.de) · [Español](Development.es) · [Français](Development.fr) · [简体中文](Development.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Ontwikkeling

Deze pagina beschrijft hoe u een lokale ontwikkelomgeving opzet voor
`app/` zelf: in tegenstelling tot [Installeren](Installing.nl) (de
verpakte desktopversie draaien) of [Implementeren](Deploying.nl) (de
gecontaineriseerde productievorm draaien). Lees eerst
[Architectuur](Architecture.nl) voor hoe de onderdelen in elkaar passen.

## Aan de slag <a id="getting-started"></a>

```sh
git clone --recurse-submodules https://github.com/dsblank/gramps-connect.git
# (in een bestaande kloon: git submodule update --init)
npm install                 # installeert de workspace (app/ + packages/*)
cp app/.env.example app/.env.local   # wijst naar een draaiende gramps-web-api-instantie
npm run dev -w app          # start de Vite-ontwikkelserver
```

`packages/story` is een git-submodule van [gramps-connect-stories](https://github.com/dsblank/gramps-connect-stories), dus de kloon heeft `--recurse-submodules` nodig (zie [Architectuur](Architecture.nl#repo-layout)).

`app/` heeft een echte `gramps-web-api`-backend nodig om mee te praten: het is een pure client, er is geen modus met nepgegevens. De lichtste
optie is `dev-fixtures/layer2-local-cache/api-fixture-example/setup.sh`
(zie [Dev-fixtures](#dev-fixtures) hieronder).

Elke fixture draait `gramps-web-api` vanuit een broncode-checkout in
*dezelfde* Python-omgeving als het fixturescript, dus die omgeving heeft
het volgende nodig:

```sh
pip install -e ~/gramps/gramps --no-deps          # gramps zelf
pip install -e ~/gramps/gramps-web-api --no-deps  # + de afhankelijkheden, zie hieronder
python3 deploy/webapi-requirements.py ~/gramps/gramps-web-api/pyproject.toml \
  | pip install -r /dev/stdin
```

`const.py` van `gramps-web-api` voert bij het importeren
`gi.require_version("Gtk", "3.0")` uit, dus echte PyGObject *en* de
GTK3-typelibs moeten aanwezig zijn (`apt install python3-gi gir1.2-gtk-3.0`,
of `conda install -c conda-forge pygobject gtk3`); `PyICU` is optioneel
maar onderdrukt een lokalisatiewaarschuwing en repareert het sorteren van
namen.

`app/` heeft `gramps-web-api` v3.22.0 of nieuwer nodig: de endpoints `/api/<type>/query/` waarop de app is gebouwd kwamen in v3.21.0 (een oudere versie, fork of branch geeft op allemaal een 404), en de wijzigingsgeschiedenis per object in v3.22.0.

## Dev-fixtures

`dev-fixtures/` bevat echte `gramps-web-api`-backends om `app/` lokaal
tegen te draaien. Ze maken geen deel uit van het uitgeleverde product: ze maken alleen lokale ontwikkeling mogelijk zonder zelf met de hand een
server te configureren. **Lees een script voordat u het uitvoert**: geen ervan is idempotent ten opzichte van een al gevulde stamboom. Elke
fixture logt in als `gramps`/`gramps`.

- **`layer2-local-cache/api-fixture-example/`**: de lichtste optie: een
  instantie met gewone SQLite op `:5002`, geladen met de officiële
  voorbeelddatabase `example.gramps` van Gramps zelf, handig voor echte
  variatie in datums (modificatoren, kwaliteit, bereiken/perioden). Zet
  `VITE_API_BASE=http://localhost:5002` in `app/.env.local` om ernaar te
  verwijzen. Live synchronisatie werkt er ook mee, omdat het gewoon een
  poll op `/api/transactions/history/` is, niet gebonden aan Postgres.
- **`layer2-local-cache/api-fixture/`**: nog een instantie met gewone
  SQLite, in plaats daarvan geladen met synthetische gegevens die door
  `gramps-bench` zijn gegenereerd, om op schaal te testen tegen een grote
  stamboom.
- **`layer3-sync/api-fixture/`**: een instantie met een echte Postgres
  (`SharedPostgreSQL`) als basis, handig om echt gelijktijdige
  bewerkingen door meerdere schrijvers op dezelfde stamboom te oefenen.
  Hiernaar wijst de standaard-`VITE_API_BASE` van `app/.env.example`, en
  het vereist een draaiende Postgres plus de add-on `SharedPostgreSQL`,
  naast alles wat de SQLite-fixtures nodig hebben.

### Fixture-geheimen <a id="fixture-secrets"></a>

De `SECRET_KEY` van elke fixture (en, bij de Postgres-fixtures, het
databasewachtwoord) staat niet in de `config.cfg`. Ze komen uit de
omgevingsvariabelen `GRAMPSWEB_SECRET_KEY` en
`GRAMPSWEB_POSTGRES_PASSWORD`, die `config.cfg` invult vanuit een
ongevolgde `.env` ernaast. Kopieer vóór de eerste run de `.env.example`
van die fixture naar `.env` en vul hem in: een willekeurige lange
lange tekenreeks voor de sleutel, en het wachtwoord van uw lokale
Postgres-rol.

### Fixture-media

De geüploade media van `layer3-sync` staan in een eigen map
`api-fixture/media/`, met één submap per stamboom. Zonder
`MEDIA_BASE_DIR` zou gramps-web-api terugvallen op het Gramps-mediapad van
de stamboom, en dat is de map Afbeeldingen van de desktop als er geen is
ingesteld.

## Een database delen met Gramps Web <a id="sharing-a-database-with-gramps-web"></a>

In plaats van met een backend uit `dev-fixtures/` kan `app/` ook praten met de `gramps-web-api` in een Docker-container van [Gramps Web](https://www.grampsweb.org/). Beide frontends lezen en schrijven dan dezelfde database. Het commando uit de [snelstart van Gramps Web](https://www.grampsweb.org/install_setup/quickstart/) bewaart niets als de container opnieuw start, dus voeg volumes toe voor de gegevens, en laat de oorsprong van `app/` toe via CORS:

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

Ga één keer naar `http://localhost:5055` om in Gramps Web het eigenaarsaccount aan te maken. Stel daarna `VITE_API_BASE=http://localhost:5055` in `app/.env.local` in, start `npm run dev -w app` opnieuw en meld u aan met datzelfde account. `GRAMPSWEB_CORS_ORIGINS` moet overeenkomen met de URL waarop u `app/` opent. Het `-e TREE=new` uit de snelstart werkt nog, maar is verouderd ten gunste van `GRAMPSWEB_TREE`. De eigen documentatie van Gramps Web over implementeren heeft een `docker-compose.yml` met dezelfde volumes plus Celery/Redis voor achtergrondtaken; voeg daar `GRAMPSWEB_CORS_ORIGINS` toe aan de omgeving.

Bewerkingen in Gramps Web verschijnen in `app/` via live synchronisatie. Gramps Web toont de bewerkingen van `app/` na opnieuw laden. Hiervoor is dezelfde gramps-web-api v3.22.0 of nieuwer nodig als hierboven. Het huidige image `grampsweb:latest` werkt; Gramps Web toont zijn API-versie onder Settings → System Information.

## Gramplet-wheels bouwen <a id="building-gramplet-wheels"></a>

[Gramplets](Gramplets.nl) draaien Python in de browser onder Pyodide, met
lokaal gebouwde wheels die de postinstall-stap van `npm install`
*overslaat* (met een logregel) als ze er nog niet zijn, waardoor
Gramplets tijdens het draaien mislukken met
`No known package with name 'gramps-gen-lib'`. Bouw ze één keer:

```sh
python3 scripts/build-stub-wheels.py    # vervangers voor gi + orjson voor Pyodide
python3 scripts/build-gramps-wheel.py   # gramps.gen.lib als Pyodide-wheel
node app/scripts/copy-wasm.mjs          # registreert ze in public/pyodide/
```

## Testen <a id="testing"></a>

```sh
npm run test -w app         # Vitest: pure store-/synclogica, geen weergave van de hele app
npm run typecheck -w app    # tsc --noEmit
npm run test -w packages/gramps-date
pytest tests/               # ingebouwde GOQL-filtervoorinstellingen vs. echte regels van gramps-core
```

De `pytest`-suite (`tests/gql_presets/`, zie de eigen README) controleert
elke ingebouwde Filters-voorinstelling (`app/src/data/gqlFilterPresets.ts`)
tegen de echte klasse `Rule` van gramps-core die ze moet nabootsen,
uitgevoerd op de eigen meegeleverde voorbeeldstamboom van gramps-core, zodat niet alleen ‘compileert dit’ wordt gecontroleerd, maar ook
‘selecteert het dezelfde rijen als de desktopregel zou doen’. Vereist dat
`gramps`/`gramps-object-query-language` importeerbaar zijn (wat overal
waar gramps-web-api zelf draait al zo is); er is geen aparte stap nodig
om de eigen JSON-momentopname van de voorinstellingen synchroon te
houden, dat gebeurt automatisch.

## Vertalingen <a id="translations"></a>

De UI-teksten van `app/` gaan via `t()` (`app/src/i18n/i18n.ts`), dat de eigen aanpak van [gramps-web](https://github.com/gramps-project/gramps-web) volgt: een eenvoudige opzoeking `{english: translated}`, zonder i18n-bibliotheek, samengevoegd uit drie bronnen per taal. Die worden gekozen op het moment van `setLanguage()` en in het geheugen bewaard tot de volgende taalwissel. Latere bronnen winnen:

- **De eigen UI-teksten van gramps-web, en die van Gramps-add-ons**: door `scripts/bootstrap-translations.py` klaargezet als statische bestanden `app/public/lang/{locale}.json` (in git, zodat de app zonder netwerkverbinding werkt). Het downloadt het onderdeel Gramps Web van [Weblate](https://hosted.weblate.org/projects/gramps-project/) (de alleen-lezen-API is openbaar; één zip per onderdeel, dus een keer draaien kost twee van de 100 verzoeken die een anonieme client per dag krijgt) en voegt de teksten van elke add-on toe uit `../addons-source/*/po/*-local.po` als die checkout er is. Draai het (`python3 scripts/bootstrap-translations.py --force`, vereist `pip install polib`) wanneer u het statische corpus wilt vernieuwen; het hangt aan geen enkele buildstap. `--cache DIR` bewaart de downloads, zodat een tweede keer Weblate niet opnieuw bevraagt. Het overschrijft alleen bestanden onder `app/public/lang/`, en een slecht resultaat is met `git checkout` ongedaan te maken.
- **De eigen teksten van Gramps Connect**: `app/public/lang/app/{locale}.json`, geschreven voor deze app: alles wat hij zegt en geen woordenschat van Gramps is (zinnen, knoppen, helptekst, woorden van het bewijsbord). Alleen de talen in `COMPLETE_LANGUAGES` zijn volledig.
- **De woordenschat van Gramps op de computer**: de woorden die de app met Gramps deelt (`desktopStrings` in `i18n.ts`: een met de hand bijgehouden lijst plus elke typenaam van Gramps). Voeg daar een tekst toe als het echte Gramps-woordenschat is en niet iets van gramps-connect, precies zo gespeld als Gramps het doet (`node scripts/i18n-extract.mjs --where de "Home Person"` toont de treffer). Twee bronnen, waarvan de nieuwste wint:
  - `app/public/lang/gramps/{locale}.json`, geschreven door hetzelfde bootstrap-script uit de nieuwste catalogus van Gramps op Weblate (alleen de woorden uit de lijst, dus elk bestand is klein); en
  - *live*, door de lijst met POST naar het endpoint `GET/POST /api/translations/<lang>` van `gramps-web-api` te sturen, dat hem door de catalogus van het geïnstalleerde pakket `gramps` haalt. Zo komt een woord dat de nieuwste catalogus nog niet heeft toch van de `gramps` die de server heeft.

  Gramps bewaart een paar woorden (de namen van kalenders, ‘Bookmarks’) alleen onder een gettext-context, die een gewone opzoeking mist. Zet ze in `desktopContexts`, dan vraagt de app om `context␄text` (het scheidingsteken is `\x04`), en dat vindt het endpoint zoals het is.

### Vertaalbare tekst schrijven <a id="writing-translatable-text"></a>

Schrijf hele zinnen, met plaatshouders `{name}` voor de delen die veranderen: `t("Delete {count} objects?").replace("{count}", ...)`, nooit `"Delete " + count + " " + t("objects")`. De woordvolgorde verschilt per taal, dus een zin die uit stukken is opgebouwd kan niet worden vertaald. Gebruik voor een zin met een link of vette tekst erin `tNodes()` (`app/src/i18n/tNodes.tsx`), dat `{name}` met React-elementen vult. Gebruik voor ‘this person’ / ‘this family’ en dergelijke zinsdelen per type de tabellen met hele zinsdelen in `app/src/i18n/typePhrases.ts`.

Tekst die in een lijst of instelling staat en later met `t(variable)` wordt vertaald, wordt gemarkeerd op de plek waar hij geschreven is met `N_("...")`, dat zijn argument ongewijzigd teruggeeft, zoals `N_()` van gettext. Beschrijvingen die in de wijzigingsgeschiedenis van de stamboom worden opgeslagen blijven Engels, omdat iedereen die de geschiedenis leest dezelfde tekst ziet.

### Als één woord twee dingen betekent <a id="when-one-word-means-two-things"></a>

De catalogi hebben de Engelse tekst als sleutel, dus hetzelfde Engels kan geen twee vertalingen hebben. Betekent een woord ergens anders iets anders, geef die andere betekenis dan een context, zoals Gramps doet met `msgctxt` van gettext: `tx("source code", "Code")` in plaats van `t("Code")`. De vermelding in de catalogus is `context<EOT>text` (met het teken `\u0004` ertussen, zoals een gecompileerde gettext-catalogus het opslaat, dus in de JSON-bestanden ziet u `\u0004`). Is er geen tekst voor die betekenis, dan gebruikt `tx()` die van de gewone tekst, maar nooit die van een Gramps-woord, want de tekst van Gramps hoort bij de betekenis van Gramps.

Twee regels houden dit eenvoudig:

- **Het gewone woord houdt de betekenis van Gramps.** Staat het woord in `desktopStrings`, dan krijgt de andere betekenis van de app de context, niet andersom. `Code` is de plaatscode van Gramps in de plaatseditor, en `tx("source code", "Code")` is de code van een Gramplet.
- **Heeft Gramps een context voor de betekenis, gebruik dan die.** Het papierformaat ‘Letter’ is `tx("paper size", "Letter")`, in `desktopStrings` vermeld als `"paper size\u0004Letter"`, zodat de eigen tekst van Gramps meekomt. Een gewoon woord dat Gramps alleen onder een context bewaart (`Bookmarks`, de namen van kalenders, `To Do`) hoort in `desktopContexts`.

`scripts/i18n-extract.mjs` vindt aanroepen van `tx()` met letterlijke argumenten, dus de catalogustest dekt die ook. **Helpen vertalen** toont elke betekenis apart, met de context onder het Engels, en het gekopieerde bestand heeft één vermelding per tekst met een optionele `context`.

### Controleren of een taal volledig is <a id="checking-a-language-is-complete"></a>

`node scripts/i18n-extract.mjs` somt elke tekst op die de app toont, gevonden door `app/src` te ontleden (`t("...")`, `N_("...")`, `tNodes("...")`) en de woordenlijsten van de verhaaleditor in `packages/story`. Het verhaalpakket brengt zijn eigen Duits, Spaans, Frans en Nederlands mee, dus een catalogus hoeft de woorden van de verhaaleditor niet te bevatten, maar in elke andere taal worden ze daaruit gebruikt. `--missing de` toont de teksten zonder Duits (de eigen woorden van Gramps worden weggelaten, omdat de server die vertaalt), en `--calls` de aanroepen `t(variable)` waarvan de tekst met `N_()` moet worden gemarkeerd. `--where de "Clear" "Code"` zegt uit welke bron het Duits van elk woord komt en wat het is: controleer dat voordat u een label in een vertaalde wikipagina aanhaalt. Voor elke taal in `COMPLETE_LANGUAGES` mislukt `app/src/i18n/__tests__/appCatalogs.test.ts` als een tekst geen vertaling heeft, als de catalogus er een bevat die de app niet meer gebruikt, of als de `{placeholders}` van een vertaling niet met het Engels overeenkomen. Een nieuwe tekst heeft dus eerst zijn vertalingen nodig voordat hij kan worden samengevoegd.

`app/public/lang/app/en.json` is het Engelse sjabloon: elke sleutel die de catalogus van een taal mag bevatten (de eigen tekst van de app, plus de Gramps-woorden in `desktopOverrides`), elk met het Engels dat hij toont. Vertaalprogramma's zoals Weblate vertalen daarvandaan (als ‘monolingual base language file’, met `app/public/lang/app/*.json` als catalogi). De app laadt het alleen terwijl **Helpen vertalen** in gebruik is, om tekst te herkennen die nog geen vertaling heeft. `node scripts/i18n-extract.mjs --template` herschrijft het, en de catalogustest mislukt als het niet meer bij de app past, dus een wijziging die tekst toevoegt of weghaalt bevat ook het herschreven sjabloon.

Voorstellen uit het paneel **Helpen vertalen** van de app (zie ‘Helpen met een vertaling’ in Beheer en instellingen) komen binnen als geplakte tekst (sla die op als `.json`-bestand) met Engelse tekst en betere bewoordingen. `node scripts/i18n-extract.mjs --merge FILE... de` (één of meer bestanden) toont elke wijziging naast de tekst die ze vervangt (en het scherm waarop ze is gemaakt, als het bestand dat zegt) en slaat over wat er niet in kan. Geven twee bestanden dezelfde tekst anders weer, dan wordt geen van beide genomen: het wordt als conflict vermeld, dat u oplost. Ook overgeslagen worden tekst die de app niet meer heeft, de eigen woorden van Gramps, teksten met andere `{placeholders}`, en wat al zo is. Er wordt niets geschreven totdat u `--write` toevoegt.

Vertaalde tekst mag niet in kleine letters worden gezet om te tonen (`t(label).toLowerCase()` in een zin): het Duits schrijft zelfstandige naamwoorden met een hoofdletter. Gebruik `lowerFirst()` uit `i18n.ts`, dat het Duits met rust laat. `--lowercased` toont de plekken waar het gebeurt, en `app/src/i18n/__tests__/lowercased.test.ts` mislukt bij elk daarvan; kleine letters alleen om tekst te vergelijken, of als sleutel van een Map of Set, zijn in orde.

### Overzicht van de vertaalstatus <a id="translation-status-chart"></a>

`python3 scripts/translation-status.py` telt hoeveel elke taal van elk onderdeel dekt (de eigen tekst van de app, de woorden van Gramps, datums, de verhaaleditor, de Gramplet-winkel en de wiki) en schrijft de grafiek in Beheer en instellingen, `images/translation-status.svg` in de wiki. Dezelfde cijfers worden ook als tabel getoond. De cijfers van de app komen van `node scripts/i18n-extract.mjs --status`; de woorden van Gramps worden geteld uit de nieuwste catalogus plus de po-bestanden van een checkout `../gramps` ernaast, omdat de catalogus woorden weglaat die een taal net als het Engels spelt. Het cijfer van de wiki gaat over woorden, niet over pagina's: de `translated-from-sha` van elke vertaling noemt de Engelse versie waarvan ze is gemaakt, het script zoekt die op in de git-geschiedenis van de wiki, en de alinea's van de huidige Engelse pagina die sindsdien niet zijn veranderd tellen als vertaald. Draai het opnieuw nadat een vertaling is binnengekomen, met `--wiki DIR` voor een andere checkout van de wiki dan `../gramps-connect.wiki`.

### Duitse stijl en woordenlijst <a id="german-style-and-glossary"></a>

[`docs/Translating-German.md`](https://github.com/dsblank/gramps-connect/blob/main/docs/Translating-German.md) bevat de regels die het Duits volgt (het zegt ‘du’ en gebruikt de eigen termen van Gramps waar die er zijn) en een woordenlijst. Lees het voordat u Duits schrijft of beoordeelt, en vul het aan als een beoordeling een nieuwe term vastlegt.

### Vertaalde wikipagina's <a id="translated-wiki-pages"></a>

`python3 scripts/sync-wiki-translations.py report` toont elke vertaalde wikipagina die achterloopt op haar Engelse pagina, die nooit is gestempeld, of waarvan de koppen anders zijn ingedeeld, en eindigt met 1 als er zo een is. Na het bijwerken van een vertaling legt `stamp PAGE LANG` dat vast. `--wiki DIR` laat beide opdrachten een andere checkout van de wiki gebruiken dan `../gramps-connect.wiki`, zoals een worktree op een feature-branch.

## Bijdragen <a id="contributing"></a>

De discussie vindt plaats op het
[Gramps Discourse-forum](https://gramps.discourse.group/); issues en pull
requests voor de [gramps-connect-repository](https://github.com/dsblank/gramps-connect)
zijn welkom.

## Licentie <a id="license"></a>

AGPL-3.0-or-later, in lijn met `gramps-web-api` en `gramps-web`.
`packages/gramps-date` vertaalt GPL-2.0-or-later-code uit de kern van
Gramps naar de AGPL-3.0-or-later-codebase van dit project: zie de eigen
README ervan (en [Architectuur](Architecture.nl#repo-layout)) voor hoe die
twee licenties samengaan.
