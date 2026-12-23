<!-- translated-from-sha: fb0f4861f9b0 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Architecture) · [Deutsch](Architecture.de) · [Español](Architecture.es) · [Français](Architecture.fr) · [简体中文](Architecture.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Architectuur

Gramps Connect is een React-frontend (`app/`) die via de REST-API met een
`gramps-web-api`-backend praat: het is geen fork of vervanging van
`gramps-web-api`, maar een andere client voor dezelfde server. Twee
mechanismen maken het mogelijk dat die frontend tegelijk snel en
samenwerkend aanvoelt: een local-first cache, en een lichte laag voor
live synchronisatie via polling bovenop een endpoint dat
`gramps-web-api` al meelevert.

## Local-first cache

Een WASM-build van SQLite draait in de browser, spiegelt servergegevens
naar lokale tabellen en bewaart die in
[OPFS](https://developer.mozilla.org/en-US/docs/Web/API/File_System_API/Origin_private_file_system)
(het eigen privébestandssysteem van de browser), zodat een volgend bezoek
het netwerk helemaal kan overslaan. Gegevens worden opgehaald via de
snelle `/api/<type>/query/`-endpoints van `gramps-web-api`, waarbij het
werk naar SQL wordt doorgeschoven, dezelfde endpoints waarnaar
[GOQL](GOQL.nl)-voorwaarden en `where=`-clausules van
[Gramplets](Gramplets.nl) worden gecompileerd, in plaats van door volledige
REST-antwoorden per object te bladeren.

De winst is wat het [Overzicht](Overview.nl#speed) beschrijft: zodra u een
deel van uw stamboom hebt bekeken, voelen bladeren, sorteren en zoeken in
dat deel daarna direct aan, zelfs bij stambomen met tienduizenden
personen, waar dit soort zoekopdrachten tegen een gewone, niet-geïndexeerde
REST-backend anders ruim een minuut kan duren.

Daarom kunnen de desktopversie en een echte
serverinstallatie ook precies dezelfde frontendcode delen zonder
speciale gevallen: de cache wil alleen weten dat hij met een `/api/` in
de vorm van `gramps-web-api` praat, niet wie die host.

**Hoe de cache bepaalt dat hij verouderd is**: voordat de client de
gecachte rijen van een weergave gebruikt, controleert hij ze bij de server
(`cacheMeta.ts`): de backend-URL, de stamboom, de gebruiker en de
kolomindeling waarmee ze zijn opgebouwd; de naam en het id van de
database; het aantal rijen, vergeleken met de tellingen van
`/api/metadata/`; en de nieuwste vermelding in de wijzigingsgeschiedenis
van de stamboom, zodat een bewerking van die tabel sinds het schrijven van
de cache een nieuwe download afdwingt. Elk verschil gooit de gecachte kopie
weg en haalt hem opnieuw op.

Wat hij niet kan zien, is een wijziging die dat allemaal gelijk laat: de
gegevens van de stamboom die op de server buiten de API om zijn vervangen
door hetzelfde aantal rijen, bijvoorbeeld. Daarvoor gooit
**Extra → Lokale cache bijwerken…** de kopie van elke lijst in deze
browser weg en haalt hem opnieuw op (zie
[Beheer en instellingen](Administration-and-Settings.nl#updating-the-local-cache)).

## Live synchronisatie <a id="live-sync"></a>

De client pollt met een korte tussenpoos het bestaande endpoint
`GET /api/transactions/history/` van `gramps-web-api` (het audit-/undo-log
van objectbewerkingen dat het al meelevert, niet iets wat hiervoor is
toegevoegd). Voor elk object dat dat endpoint als gewijzigd meldt, haalt
Gramps Connect alleen die ene rij opnieuw op en werkt die bij in de
lokale cache.

Dit is bewust eenvoudig: er is geen blijvende verbinding in
WebSocket-stijl en geen Postgres-specifieke change-data-capture nodig,
alleen een gewone geauthenticeerde `GET` op een timer, dus het werkt met
*elke* `gramps-web-api`-backend, niet alleen een met Postgres. Zo werkt
‘iemand anders corrigeert een datum en uw scherm werkt zichzelf bij’
(zie [Samenwerken](Working-Together.nl#changes-appear-as-they-happen)) echt, en zo kunnen de
[dev-fixtures](Development.nl#dev-fixtures) synchronisatie oefenen zonder
een echte Postgres-instantie: zelfs de gewone SQLite-fixtures
ondersteunen het, omdat het gewoon een poll is.

Wat live synchronisatie nog *niet* doet: er is geen aanwezigheidslaag
(wie op dit moment wat bekijkt of bewerkt) en geen
geschiedenisbrowser voor gebruikers: zie
[Roadmap en bekende beperkingen](Roadmap.nl).

## Indeling van de repository <a id="repo-layout"></a>

- **`app/`**, de React-client voor productie: alle tien weergaven per
  objecttype (persoon, gezin, gebeurtenis, plaats, opslagplaats, bron,
  citaat, media, notitie, label, zie
  [Datamodel en bewerken](Data-Model-and-Editing.nl)), filteren met
  `where_expr`/GOQL, een WASM-SQLite-cache die in OPFS wordt bewaard, en
  live synchronisatie, achter een storelaag op basis van
  `useSyncExternalStore` (`app/src/store/`) met
  `@tanstack/react-virtual` voor het scrollen.
- **`dev-fixtures/`**: echte `gramps-web-api`-backends om `app/` lokaal
  tegen te draaien; geen onderdeel van het uitgeleverde product, alleen
  wat lokale ontwikkeling mogelijk maakt zonder handmatig een server te
  configureren. Zie [Ontwikkeling](Development.nl#dev-fixtures) voor de drie
  varianten (`layer2-local-cache/api-fixture`, `api-fixture-example` en
  `layer3-sync/api-fixture`) en waarvoor elk dient.
- **`packages/gramps-date/`**: een TypeScript-port van het eigen
  `Date`-model van Gramps, de kalenderconversie en de taalafhankelijke
  datumweergave, gebruikt door `app/` zodat het een Gramps-`Date`-structuur
  kan weergeven, ontleden of opbouwen zonder voor elke rij in een tabel
  een trage rondreis per object via de eigen Python-datumweergave van
  Gramps. Het dekt alle tien kalenders van Gramps (inclusief de Chinese,
  Koreaanse en Vietnamese maankalenders van Gramps 6.2), gestructureerde
  datuminvoer en -validatie, en de datumweergave en -herkenning van Gramps
  in alle 43 datumtalen van Gramps (Engels ingebouwd, de rest op verzoek
  geladen), waarvan de teksten door zijn `scripts/generate_gramps_locales.py`
  uit een draaiende Gramps worden gegenereerd. Het is een vertaling van
  de eigen `gramps/gen/lib/date.py`/`gcalendar.py`/`_datedisplay.py`/
  `_dateparser.py` uit de kern van Gramps, van Python naar TypeScript, in
  zijn testsuite gecontroleerd tegen de eigen uitvoer van Gramps en de
  datumsets uit de unittests van Gramps; Gramps-bugs die het repareert in
  plaats van overneemt, staan in zijn `GRAMPS_BUGS.md`. Zie zijn eigen
  README voor het volledige verhaal over herkomst en licentie (het is
  GPL-2.0-or-later-code die in dit AGPL-3.0-or-later-project is opgenomen,
  op dezelfde manier als de eigen `gcalendar.js`-port van gramps-web al
  doet).
- **`packages/story/`**: een git-submodule van
  [gramps-connect-stories](https://github.com/dsblank/gramps-connect-stories):
  de overdraagbare `.story.zip`-indeling voor verhalen (specificatie, JSON
  Schema, voorbeelden) en het pakket `@gramps-connect/story` dat ze leest,
  schrijft en valideert. Wijzigingen eraan worden in die repository
  gecommit en daarna hier overgenomen door de bijgewerkte
  submodule-verwijzing te committen. Zie
  [Verhalen en foto's](Stories-and-Photos.nl).
- **`standalone/`**: de op PyInstaller gebaseerde build van
  gramps-connect-desktop: een Python-launcher (`launcher.py`) die de
  gebouwde frontend van `app/` samen met `gramps-web-api` en SQLite
  bundelt tot één app met een eigen venster (of met de browser als
  terugvaloptie). Zie [Installeren](Installing.nl).
- **`deploy/`**: de installaties met containers: de stack voor
  meerdere gebruikers (`app/` + `gramps-web-api` + Postgres + Caddy +
  Redis/Celery) en tiny-host, alles in één container met SQLite. Zie [Implementeren](Deploying.nl).
- **`gramplet_examples/`** en **`gramplet-store/`**: voorbeeld-Gramplets
  en de broninhoud voor de catalogus van de Gramplet-winkel in de app.
  Zie [Gramplets](Gramplets.nl).

Een npm-workspace op het hoogste niveau (`packages/*`, `app`) verbindt
`app/`, `packages/gramps-date` en `packages/story` met elkaar als echte workspace-afhankelijkheden. De
snelle `/query/`-endpoints waarvan `app/` afhankelijk is, staan in
`gramps-web-api` zelf (een aparte repository, ter plaatse uitgebreid,
achterwaarts compatibel) via
[gramps-object-query-language](https://github.com/dsblank/gramps-object-query-language),
de eigen implementatie van GOQL: niet in deze repository.

## Add-ons draaien Python in de browser <a id="add-ons-run-python-in-the-browser"></a>

[Gramplets](Gramplets.nl), de add-ons van de app, draaien onder
[Pyodide](https://pyodide.org/) (naar WebAssembly gecompileerde CPython)
rechtstreeks in het browsertabblad, met lokaal gebouwde wheels van
`gramps.gen.lib` (het eigen datamodel van Gramps, zodat de Python-code van
een Gramplet echte `Person`/`Family`/...-objecten ziet, geen
herimplementatie). Er wordt niets op een server uitgevoerd en niets op uw
computer geïnstalleerd: zie
[Ontwikkeling](Development.nl#building-gramplet-wheels) voor hoe die wheels
worden gebouwd, en [Gramplets](Gramplets.nl) voor hoe de afgeschermde API
(`people()`, `filter()`, `db`, `row()`, `html()`, ...) in elkaar zit.
