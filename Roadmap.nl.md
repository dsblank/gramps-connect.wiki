<!-- translated-from-sha: f156c4becd2d -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Roadmap) · [Deutsch](Roadmap.de) · [Español](Roadmap.es) · [Français](Roadmap.fr) · [简体中文](Roadmap.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Roadmap en bekende beperkingen

Gramps Connect wordt actief ontwikkeld. Deze pagina is een eerlijk
overzicht van wat er nog niet is, gebaseerd op de eigen lijst met open
punten van het project: handig om te beslissen of het al dekt wat u
nodig hebt, of om een plek te kiezen om bij te dragen.

## Grootste hiaten vandaag <a id="biggest-gaps-today"></a>

- **Bewerken is nog niet volledig.** LDS-wijdingen bij personen
  en gezinnen zijn nog alleen-lezen. Zie
  [Datamodel en bewerken](Data-Model-and-Editing.nl) voor het volledige
  overzicht per type.

Het samenvoegen van dubbele records wordt ondersteund voor elk type
behalve Label (dat in plaats daarvan aan de clientzijde samenvoegt): zie
[Datamodel en bewerken](Data-Model-and-Editing.nl#merging-duplicate-records).

## Architectuur en productrichting <a id="architecture-and-product-direction"></a>

- **Een aanwezigheidslaag** (wie op dit moment wat bekijkt of bewerkt) is
  gepland als een bewust vluchtig mechanisme in het geheugen/in Redis,
  gescheiden gehouden van het duurzame synchronisatiepad via de
  transactiegeschiedenis dat in [Architectuur](Architecture.nl#live-sync)
  wordt beschreven.
- **UX voor samenvoegen/conflicten** bij echt gelijktijdige bewerkingen
  van hetzelfde object is een open ontwerpvraag die nog niet is opgelost: de fixture `dev-fixtures/layer3-sync/` (zie
  [Ontwikkeling](Development.nl#dev-fixtures)) bestaat speciaal om dit
  scenario te oefenen. Bij het opslaan wordt nu gedetecteerd wanneer een
  record op de server is gewijzigd sinds het bewerkformulier werd
  geopend, en wordt overschrijven geweigerd (zie
  [Datamodel en bewerken](Data-Model-and-Editing.nl#cross-cutting-gaps)),
  maar dat is conflict*detectie*, geen oplossing: er is nog steeds geen
  manier om de twee versies naast elkaar te zien of samen te voegen.
- **Een hiaat in filter-pushdown in `gramps-web-api`**: het oudere
  endpoint `GrampsObjectsResource.get()` laadt nog steeds onvoorwaardelijk
  elk object voordat `filter`/`rules`/`gql`/`oql` wordt toegepast: een
  bekend prestatieprobleem bij zeer grote stambomen. Een nieuwer endpoint
  `ObjectQueryResource` (waarvan de eigen `/query/`-endpoints van Gramps
  Connect en [GOQL](GOQL.nl) afhankelijk zijn) doet via een ander codepad al
  echte SQL-pushdown; of dat het repareren van het oudere endpoint
  overbodig maakt, is nog een open vraag.

## Ideeën voor functies en backlog <a id="feature-ideas-and-backlog"></a>

- Meer typen Gramps-add-ons ondersteunen naast Gramplets: hulpmiddelen,
  verslagen.
- PDF-formulieren genereren (zou een PDF-importeur vereisen).
- Het project onderbrengen bij de GitHub-organisatie `gramps-project`:   dat zou onder meer de deur kunnen openen naar vertalingen via de
  bestaande Weblate-infrastructuur van Gramps.
- Onlangs bezochte items.
- **Verwijderingen later ongedaan maken.** De meeste wijzigingen kunnen ongedaan worden gemaakt vanuit de melding direct erna of vanuit de Geschiedenis van een record (zie [Datamodel en bewerken](Data-Model-and-Editing.nl#undoing-a-change-from-history)), maar een verwijderd record heeft geen Geschiedenis meer om vanuit te beginnen. Een bulkverwijdering, of een verwijdering waarvan de melding weg is, kan dus nog niet ongedaan worden gemaakt. Daarvoor is een lijst van wijzigingen voor de hele stamboom nodig.
- Echte `<a href>`-links voor navigatie binnen de app (de titel van een
  record, ‘Openen in de lijstpagina’, ...) in plaats van de huidige
  klikken in knopstijl, zodat de eigen rechtermuisklik ‘Openen in nieuw
  tabblad’ / middelklik van de browser erop werkt: handig om twee
  records naast elkaar te vergelijken.
- Een echte koppeling op Gramps-niveau tussen een kaartoverlay met een
  afbeelding en de plaats waaraan die is gekoppeld. Vandaag bevat de KML
  van de overlay de handle van de bronafbeelding op een app-interne manier
  die Gramps zelf niet kan zien, zodat die niet verschijnt in een zoekactie
  naar ‘waarnaar verwezen door’ en het hulpmiddel van Gramps op de computer voor
  het verwijderen van ongebruikte objecten niet weet dat de twee bij
  elkaar horen: als de afbeelding later wordt losgekoppeld van alles wat
  er verder naar verwijst, zou de overlay ongemerkt kapotgaan.
- Het bewerken van alternatieve namen voor Plaats (zie
  [Datamodel en bewerken](Data-Model-and-Editing.nl#whats-partially-editable-by-type))
  zou het ook mogelijk maken dat de datumzichtbaarheid van een
  kaartoverlay van een specifieke alternatieve naam wordt gelezen, in
  plaats van een aparte plaatsrecord per tijdperk te vereisen: vandaag
  hebben twee overlays met verschillende datumbereiken op dezelfde fysieke
  plek elk hun eigen plaats nodig, omdat de datum van een plaats bij haar
  (primaire) naam hoort.

- Op het [bewijsbord](Evidence-Board.nl): een blad met aanwijzingen dat een foto dateert op basis van wat erop staat (het soort foto, kleding, auto's); een gedownload dossier importeren; één kaartje bespreken; een scan rechtstreeks op het bord laten vallen; ‘Hoe weet u dit?’ vanaf een onbewezen kaartje; en een zijbalk die op een telefoon werkt.

## CI en build-controles <a id="ci-and-build-gating"></a>

Een `CI`-workflow draait nu bij elke push en pull request: tests,
typecontrole en een build, zodat een kapotte commit automatisch wordt
opgemerkt in plaats van erop te vertrouwen dat iemand deze met de hand
uitvoert. `build-docker.yml` en `build-standalone.yml` blijven alleen
handmatig te starten (ze hebben een push naar een registry of
platformspecifieke runners nodig, wat het niet waard is bij elke commit).
Er is nog nergens in de repository een linter (ESLint/Prettier)
geconfigureerd: of er een wordt toegevoegd, staat als open werk op de
lijst. Zie [Ontwikkeling](Development.nl#testing) voor de test- en
typecontrolecommando's die CI uitvoert.

## Waar deze lijst wordt bijgehouden <a id="where-this-list-lives"></a>

Deze pagina is een momentopname. De gezaghebbende, voortdurend
bijgewerkte versie is `TODO.md` in de
[gramps-connect-repository](https://github.com/dsblank/gramps-connect): kijk daar (en in de issuetracker van de repository) voor de actuele stand
voordat u aanneemt dat iets wat hier staat nog openstaat.
