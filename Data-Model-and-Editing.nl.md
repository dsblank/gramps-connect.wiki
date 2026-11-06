<!-- translated-from-sha: 41de42d8be69 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Data-Model-and-Editing) · [Deutsch](Data-Model-and-Editing.de) · [Español](Data-Model-and-Editing.es) · [Français](Data-Model-and-Editing.fr) · [简体中文](Data-Model-and-Editing.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Datamodel en bewerken

Gramps Connect werkt met hetzelfde objectmodel als Gramps zelf. Er zijn
tien recordtypen, elk met een eigen lijstweergave, een eigen doorzoekbaar
zoekvak (standaard gewone tekst, of [GOQL](GOQL.nl) via een vinkje) en een
eigen REST-endpoint op `gramps-web-api`:

| Type | Lijstweergave | Query-endpoint |
|---|---|---|
| Persoon | Personen | `/api/people/query/` |
| Gezin | Gezinnen | `/api/families/query/` |
| Gebeurtenis | Gebeurtenissen | `/api/events/query/` |
| Plaats | Plaatsen | `/api/places/query/` |
| Bibliotheek | Bibliotheken | `/api/repositories/query/` |
| Bron | Bronnen | `/api/sources/query/` |
| Citaat | Citaten | `/api/citations/query/` |
| Media | Media | `/api/media/query/` |
| Notitie | Notities | `/api/notes/query/` |
| Label | Labels | `/api/tags/query/` |

Omdat een stamboom vrij kan worden verplaatst tussen Gramps Desktop,
gramps-web en Gramps Connect (zie
[Overzicht](Overview.nl#part-of-the-gramps-family)), zijn dit precies de
recordtypen en velden die Gramps XML en GEDCOM al bevatten — Gramps
Connect voegt er geen toe en laat er geen weg.

## Bladeren <a id="browsing"></a>

Kies een record uit een lijst, en alles wat ermee verband houdt —
gebeurtenissen, gezin, foto's, notities, bronnen — verschijnt ernaast.
Klik op een daarvan en de eigen details ervan openen zich eronder,
terwijl de lijst en uw oorspronkelijke selectie blijven waar ze waren,
hoe diep u ook gaat (zie [Zoeken en filters](Search-and-Filters.nl#drilling-down-without-losing-your-place)).

### Een bladwijzer voor een record <a id="bookmarking-a-record"></a>

De ster naast de naam van een record zet er een bladwijzer voor, in de
gedeelde Gramps-bladwijzers van de stamboom, die **Beeld → Bladwijzers**
toont. Hem wijzigen vereist toestemming om de stamboom te bewerken (zie
[Zoeken en filters](Search-and-Filters.nl#bookmarks)).

### Andere genealogiewebsites doorzoeken <a id="searching-other-genealogy-websites"></a>

De pagina van een persoon heeft naast Kaart, Tijdlijn en Grafieken een
knop **Externe zoekopdracht**. Die opent een lijst met websites, elk een
link die de zoekresultaten van die site voor deze persoon in een nieuw
tabblad opent:

- archiefcollecties: FamilySearch, Ancestry, MyHeritage en Findmypast
- gedeelde stambomen: WikiTree, Geni en Geneanet
- graven: Find A Grave en BillionGraves
- boeken en de rest van het web: zoeken in de volledige tekst van de
  gescande boeken van Internet Archive en HathiTrust (adresboeken, lokale
  en familiegeschiedenissen), en Google

Bij elke site staat of de gegevens voor iedereen toegankelijk zijn, een
gratis account vereisen of een abonnement.

Bovenaan het dialoogvenster staat waarnaar wordt gezocht: de voornaam en
achternaam van de persoon, geboorte- en overlijdensjaar, en geboorteplaats
(of overlijdensplaats als er geen geboorteplaats is). Klik op
**Bewerken** om een van deze alleen voor deze zoekopdracht te wijzigen,
bijvoorbeeld om een andere spelling te proberen of een verkeerde plaats
weg te laten. Het record van de persoon verandert niet. Zoeken stuurt
deze gegevens als deel van de link naar de site waarop u klikt.

Met **Aanpassen…** kunt u sites die u niet gebruikt uitzetten en eigen
sites toevoegen. Een eigen zoekmachine is een naam plus een zoek-URL met
plaatshouders zoals `{{name_surname}}` of `{{birth_year}}`. Klik op een
plaatshouder om hem in te voegen, en gebruik **Proberen met deze
persoon** om de link te controleren voordat u hem toevoegt. De
plaatshouders zijn dezelfde als die van Gramps Web, dus een eigen URL van
daar werkt hier ongewijzigd. Deze keuzes worden alleen in uw browser
bewaard, niet gedeeld met andere gebruikers of andere apparaten.

### Voorgestelde regionale sites <a id="suggested-regional-sites"></a>

De hoofdlijst bevat alleen sites die de hele wereld bestrijken.
**Aanpassen…** biedt onder **Voorgestelde sites** ook een paar regionale
aan: CompGen (Duitsland), Open Archives (Nederland en België) en de
familieberichten van Trove (Australië). **Toevoegen** zet er een in de
lijst naast uw eigen zoekmachines, en als u hem daar verwijdert, kan hij
weer worden toegevoegd.

## Bewerken <a id="editing"></a>

![George VI bewerken in zijn volledige formulier: ‘Details’ openen, een weblink naar Wikipedia toevoegen en opslaan, en dan ‘History’ openen, waar de nieuwste regel de toegevoegde link toont](images/editing.gif)

### Volledige bewerkformulieren <a id="full-editing-forms"></a>

Klikken op de bewerkknop van een record opent het volledige
bewerkformulier, voor de eigen gegevens van het record (een naam, een
datum, een beschrijving) of de verbindingen met andere records:
bijvoorbeeld hoe een kind precies aan de ouders verwant is.

### Snelle koppelingen met "+" en "−" <a id="quick-links-with--and-"></a>

Voor kleinere, alledaagse wijzigingen zijn de knoppen "+" en "−" een
snelkoppeling: koppel een bestaand citaat, een foto of persoon zonder een
volledig formulier te openen, of verwijder er een die al gekoppeld is. Ze
wijzigen alleen waarmee een record verbonden is, niet de eigen gegevens.

De "+" van elke sectie staat direct naast de kop (beweeg erover om te zien
wat die toevoegt, bijvoorbeeld "Een kind toevoegen"), zodat een record met
vooral lege secties compact blijft. Labels staan ook op de regel van hun
kop, naast hun eigen "+".

### Typen weblinks <a id="web-link-types"></a>

Het vak Type van een weblink stelt de ingebouwde linktypen van Gramps voor:
"E-mail", "Web Home", "Web Search" en "FTP". Klik in het lege vak om ze
allemaal te zien, of begin te typen om ze te beperken.

U kunt nog steeds een eigen label typen, dat als aangepast type wordt
opgeslagen. Blijft het vak leeg, dan wordt de link opgeslagen als
"Unknown", de standaard van Gramps zelf.

## Wat vandaag volledig bewerkbaar is <a id="whats-fully-editable-today"></a>

**Persoon**- en **Gezin**-records zijn het volledigst, met één opvallende
uitzondering: LDS-verordeningen zijn volledig alleen-lezen, zonder
bewerken, toevoegen of loskoppelen.

## Wat gedeeltelijk bewerkbaar is, per type <a id="whats-partially-editable-by-type"></a>

### Plaats <a id="place"></a>

#### Omvattende plaatsen uit Wikidata <a id="enclosing-places-from-wikidata"></a>

De hiërarchie van omvattende plaatsen van een plaats kan worden ingevuld
met een zoekopdracht in Wikidata: zoek op naam, bevestig een treffer, en
de keten stad/county/staat/land wordt gemaakt of gekoppeld, elk niveau met
eigen coördinaten. Er is nog geen manier om een omvattende plaats los van
Wikidata met de hand toe te voegen, te verwijderen of te herschikken.

#### Plaatstypen <a id="place-types"></a>

Het veld Type van elk niveau wordt ook uit Wikidata afgeleid, op basis van
een tabel met zo'n 2700 klassen van bestuurlijke indelingen en
nederzettingen uit de meeste landen (niet alleen de Amerikaanse indeling
stad/county/staat/land). Een onbekende klasse laat Type leeg op het
bevestigingsscherm, zodat u het met de hand invult.

#### Titels van opgezochte plaatsen <a id="titles-for-looked-up-places"></a>

Elk niveau dat de zoekopdracht maakt, krijgt een eigen naam en een titel
in de actieve plaatsnotatie van de stamboom. Zie
[Kaarten](Maps.nl#names-and-titles-from-wikidata) voor hoe namen, titels en
hun talen worden gekozen.

#### Doorzoekbare plaatstitels <a id="place-titles-you-can-search"></a>

Een plaats heeft zowel een **Naam** ("Indianapolis") als een opgeslagen
**Titel** ("Indianapolis, Marion County, Indiana, United States"). De
plaatseditor toont beide. De tabel Plaatsen toont de opgeslagen titel, en
het zoekvak zoekt daarin, zodat zoeken op "Marion" elke plaats vindt
waarvan de titel Marion County noemt, en de lijst toont waarom elke
plaats overeenkwam.

De knop **Opnieuw opbouwen** bij het veld Titel schrijft de titel opnieuw
in de actieve plaatsnotatie (zie **Voorkeuren**) op basis van de naam en
de omvattende plaatsen. Gebruik hem nadat u een plaats onder een andere
omvattende plaats hebt gezet, of voor een titel die ouder is dan de
hiërarchie van de plaats. Hij is grijs zolang de plaatsenlijst nog laadt,
en als de titel al bijgewerkt is.

Een nieuwe naam typen bouwt de titel voor u opnieuw op, zolang de titel
de naam nog volgde: leeg, alleen de naam, of een opnieuw opgebouwde titel.
Een titel die u zelf hebt getypt, blijft ongemoeid. De naam zelf blijft
alleen de eigen naam van de plaats, zodat automatische titels elders de
omvattende plaatsen niet herhalen.

#### Een nieuwe plaats toevoegen <a id="adding-a-new-place"></a>

De editor van een gloednieuwe plaats vraagt eerst of u die handmatig of
uit Wikidata wilt toevoegen, in plaats van de zoekfunctie als zomaar een
veld tussen de handmatige velden te tonen. Een opgeslagen plaats die
opnieuw wordt bewerkt, houdt de zoekfunctie als gewone knop om gegevens
aan te vullen.

#### Omtrekken uit Wikidata <a id="outlines-from-wikidata"></a>

Dezelfde zoekopdracht kan ook een omtrek uit Wikidata ophalen (een
selectievakje op het bevestigingsscherm, standaard aan), voor elk nieuw
gemaakt niveau *en* voor de plaats die wordt toegevoegd. De kaart toont
dan de echte grens van de plaats in plaats van alleen een speld op de
coördinaten.

De omtrek wordt op dezelfde manier gekoppeld als een met de hand
getekende kaartvorm, dus u kunt hem daarna in de weergave Media bewerken
of verwijderen zoals elke andere bijlage. Hij krijgt een kleur op basis
van het plaatstype en de Wikidata-ID, zodat niet alle plaatsen dezelfde
vulling krijgen. Niveaus van de hiërarchie die al bestonden, of opnieuw
zijn gebruikt, krijgen er achteraf geen.

Dezelfde plaats opnieuw opzoeken voegt geen tweede kopie van de omtrek
toe: als de plaats de omtrek voor dat Wikidata-item al heeft, blijft die
zoals hij is (inclusief uw bewerkingen) en wordt er geen nieuwe
opgehaald.

#### Gedateerde plaatsnamen <a id="dated-place-names"></a>

De eigen (primaire) naam van een plaats kan een datum en een taal hebben,
met dezelfde datumeditor als gebeurtenissen en citaten. Dat is wat de
zichtbaarheid op datum van kaartoverlays leest (zie
[Kaarten](Maps.nl#when-an-overlay-appears)).

#### Coördinaten controleren tijdens het typen <a id="checking-coordinates-as-you-type"></a>

De vakken Breedtegraad en Lengtegraad worden tijdens het typen
gecontroleerd, op dezelfde manier als de kaart ze leest (zie
[Kaarten](Maps.nl#coordinates-in-any-gramps-format)). Onder een leesbare
waarde toont een kleine regel die als decimaal getal, zoals
`= 42.698611° N`. De letter daar is altijd de Engelse, dus een
richtingsletter die in de verkeerde taal is getypt valt meteen op: een
Duitse `O` (oost) verschijnt in de voorvertoning als `E`.

Een onleesbare waarde wordt rood gemarkeerd met een paar voorbeeldnotaties,
en als maar één van de twee vakken is ingevuld, wordt gemeld dat de plaats
beide nodig heeft om op de kaart te verschijnen. Net als in Gramps Desktop
kan een rode waarde toch worden opgeslagen, zodat het corrigeren van een
ander veld van een plaats met kapotte geïmporteerde coördinaten niet wordt
geblokkeerd.

#### Coördinaten plakken vanaf een kaartsite <a id="pasting-coordinates-from-a-map-site"></a>

Een paar "breedtegraad, lengtegraad" plakken zoals Google Maps of
OpenStreetMap het kopiëren (`42.69861, 2.89556`), in een van beide vakken,
vult ze allebei in. Alles wat geen paar is, wordt gewoon geplakt. Eén
waarde met een decimale komma, zoals `42,5`, blijft ongemoeid in plaats
van te worden gesplitst in breedtegraad 42 en lengtegraad 5.

#### Wat nog ontbreekt <a id="still-missing"></a>

- Alternatieve namen: de lijst `alt_names` van een plaats wordt alleen-
  lezen getoond, zonder manier om items toe te voegen, te bewerken of te
  verwijderen. Elk item is een naam met een eigen datum en taal,
  bijvoorbeeld om een oudere naam en de periode waarin die gold vast te
  leggen.
- Historische locaties.
- Code.

### Notitie <a id="note"></a>

Ontbreekt: tekstopmaak en links (notities zijn alleen platte tekst), en de
opmaakvlag (Doorlopend/Opgemaakt).

### Media

#### Wat u kunt bewerken <a id="what-you-can-edit"></a>

Beschrijving, datum en privacy zijn te bewerken met een knop Bewerken. Het
bestand zelf, het type en de controlesom blijven zoals de server ze bij
het uploaden heeft bepaald. Attributen, citaten, notities en labels zijn te
bewerken via dezelfde secties voor gerelateerde records als bij elk ander
soort record.

#### Bestanden in de browser bekijken <a id="viewing-files-in-the-browser"></a>

Foto's openen op volle grootte als u erop klikt. Een Media- (of Uitvoer-)
item waarvan het bestand een PDF, video, audio, SVG of tekstachtig formaat
is (HTML, JSON, platte tekst, CSV, GEDCOM, KML/XML, ...) krijgt in plaats
daarvan een knop Bekijken, die het bestand in de browser opent in plaats
van een download te vereisen.

HTML-voorbeelden worden afgeschermd weergegeven (zonder scripts), zodat de
opmaak van een gemaakt rapport zichtbaar is zonder dat er ooit iets in
wordt uitgevoerd. Bronnen die via een relatief pad zijn gekoppeld, laden
echter niet, omdat alleen dat ene bestand beschikbaar is, geen map met
bestanden ernaast.

#### Een bestand downloaden <a id="downloading-a-file"></a>

Elk mediaobject heeft een knop Downloaden naast Bekijken, ook bestanden
die de browser helemaal niet kan tonen, zoals een zip, waarvoor het de
enige manier is om het bestand te krijgen. Items in Uitvoer houden hun
eigen knop Downloaden bovenaan het paneel, die dan vraagt of het
gegenereerde bestand moet worden bewaard.

De schermvullende fotoviewer en de bestandsviewer hebben ook een knop
Downloaden in de rechterbovenhoek, naast de sluitknop. Die slaat het
bestand op dat al op het scherm staat, zodat niets twee keer wordt
opgehaald.

Het bestand wordt opgeslagen onder de oorspronkelijke naam: de naam die
een gegenereerd rapport of export kreeg, anders de eigen bestandsnaam uit
het opgeslagen pad (zonder mappen), anders de handle van het record.

## Werken met veel records <a id="working-with-many-records"></a>

### Meerdere records selecteren <a id="selecting-several-records"></a>

Klik op een rij om hem te selecteren. Ctrl/Cmd+klik voegt nog een rij
toe of haalt hem weg, en Shift+klik selecteert elke rij tussen de laatste
waarop u klikte en deze, hoe ver ze ook uit elkaar liggen. Als u even
boven de lijst blijft hangen, verschijnt hier een geheugensteuntje voor.

Met twee geselecteerde rijen toont het rechterpaneel ze naast elkaar, met
Samenvoegen, Verwijderen en Label erboven. Met drie of meer toont het wat
er is geselecteerd (de eerste 100, dan hoeveel er nog meer zijn) met
Verwijderen en Label. Elk heet zoals in zijn eigen kop: een persoon bij
naam, een gebeurtenis bij type en datum (bijv. "Geboorte: 1990").

### Alles selecteren wat een lijst toont <a id="selecting-everything-a-list-shows"></a>

Ctrl/Cmd+A (als u niet in een vak aan het typen bent) selecteert elke rij
van de lijst: alles wat uw huidige zoekopdracht of filter toont, of de
hele lijst als er geen is. Bij een grote lijst die nog laadt, toont het
paneel "Selecteren… 12.000 van 48.000" en wordt de selectie voltooid zodra
elke rij binnen is.

Zo verwijdert of labelt u alles wat een filter vindt: filter, druk op
Ctrl/Cmd+A, en dan Verwijderen of Label.

### Veel records verwijderen <a id="deleting-many-records"></a>

Het dialoogvenster zegt hoeveel records het gaat verwijderen. Bij meer dan
500 vraagt het eerst om uw wachtwoord (tenzij u zich in ongeveer de
laatste 15 minuten hebt aangemeld), als beveiliging tegen het per ongeluk
verwijderen van de verkeerde set, bijv. een Ctrl/Cmd+A met het verkeerde
filter.

Een grote verwijdering toont de voortgang en kan pas worden gesloten als
ze klaar is. Op Gramps Web API 3.25.0 of later draait ze op de server als
één wijziging. Op oudere servers gaat ze in porties van 500, dus als er
halverwege iets misgaat, zegt het dialoogvenster hoeveel er al zijn
verwijderd en toont de lijst wat er over is.

Bij het verwijderen van plaatsen wordt elke plaats die ze omvatten
opnieuw gekoppeld aan de dichtstbijzijnde plaats die er nog is, hoeveel
er ook tegelijk worden verwijderd.

Zoals elke verwijdering kan ze
[niet ongedaan worden gemaakt vanuit Gramps Connect](#no-undo-yet).

### Veel records labelen <a id="tagging-many-records"></a>

Labelen voegt het label aan elk geselecteerd record één voor één toe. Bij
meer dan 50 toont het dialoogvenster hoeveel er klaar zijn en heeft het
een knop Annuleren; wat al gelabeld is, blijft gelabeld.

## Dubbele records samenvoegen <a id="merging-duplicate-records"></a>

Elk soort record behalve Label kan worden samengevoegd: selecteer twee
records van hetzelfde soort (ctrl/cmd+klik in een lijst) en kies daarna
Samenvoegen.

### Welk record blijft <a id="which-record-survives"></a>

Kies welk record blijft. De eigen bepalende velden ervan (naam, titel,
datum enz., afhankelijk van het soort) worden behouden en die van het
andere vervallen, terwijl lijstachtige dingen zoals notities, citaten,
media en attributen uit beide worden samengevoegd.

### Verwijzingen naar het samengevoegde record <a id="references-to-the-merged-record"></a>

Elke andere verwijzing naar het record dat niet blijft, wordt omgezet naar
het record dat wel blijft, voordat het wordt verwijderd.

### Gezinnen met verschillende ouders <a id="families-with-different-parents"></a>

Gezin is het enige soort waarvan de twee records het over een ouder
oneens kunnen zijn. Gebeurt dat, dan wordt u per rol (vader/moeder)
gevraagd welke kant u wilt behouden.

### Labels samenvoegen <a id="merging-tags"></a>

Gramps zelf kan geen labels samenvoegen, dus de app doet het zelf: alles
met het vervallen label krijgt het label dat blijft, en het vervallen
label wordt daarna verwijderd.

## Bewerkingsgeschiedenis bekijken <a id="viewing-edit-history"></a>

Elk record heeft een knop Geschiedenis naast de links Kaart/Tijdlijn/
Graaf. Die opent een logboek van de wijzigingen van dat record (wie elke
wijziging deed, wanneer, en of het een toevoeging, wijziging of
verwijdering was), nieuwste eerst, per pagina.

Klik op een item om precies te zien wat er veranderde: een vergelijking
vóór/na per veld, niet alleen het feit dat er iets veranderde.

Dit is de aanvulling achteraf op live synchronisatie (zie
[Architectuur](Architecture.nl#live-sync)), die bewerkingen alleen toont
wanneer ze binnenkomen. Beide lezen uit hetzelfde transactielogboek van
`gramps-web-api`.

### Toegevoegde en verwijderde items <a id="added-and-removed-items"></a>

Als een bewerking een heel item aan een lijst toevoegt of er een verwijdert
(een weblink, een attribuut, een adres, een gebeurtenisverwijzing), toont de
vergelijking dat item op één regel met de ingevulde velden, bijvoorbeeld
`path: https://en.wikipedia.org/wiki/George_VI, desc: Wikipedia`.

Lege velden worden weggelaten, typen en datums worden met hun naam getoond,
en een privé-item is als privé gemarkeerd.

### Nog geen ongedaan maken <a id="no-undo-yet"></a>

Een wijziging terugdraaien betekent het record met de hand terug bewerken.
Een verwijderd record kan ook niet vanuit Gramps Connect worden
teruggehaald. De server bewaart elke wijziging, verwijderingen inbegrepen,
nog steeds in de geschiedenis van de stamboom; daarom zeggen
verwijderdialogen "Dit kan hier niet ongedaan worden gemaakt." Zie
[Roadmap en bekende beperkingen](Roadmap.nl) voor hoe het daarmee staat.

## Algemene tekortkomingen <a id="cross-cutting-gaps"></a>

### GrampsType-velden zijn meestal vrije tekst <a id="grampstype-fields-are-mostly-free-text"></a>

Het relatietype van een gezin en het type en de herkomst van een naam
hebben een keuzelijst met de ingebouwde waarden van Gramps, en het type
van een weblink stelt de ingebouwde typen voor maar neemt ook een eigen
label aan (zie [Typen weblinks](#web-link-types)). Andere
GrampsType-velden, waaronder het type van een attribuut, zijn platte
tekst, nog zonder suggesties of controle.

### Gelijktijdige bewerkingen worden opgemerkt, niet samengevoegd <a id="concurrent-edits-are-caught-not-merged"></a>

Als een record op de server is gewijzigd nadat u het bewerkformulier
opende (door iemand anders, of in een ander tabblad van uzelf), wordt
opslaan met een fout geweigerd in plaats van de andere wijziging
ongemerkt te overschrijven. Er is nog geen manier om te zien wat er
veranderde of de twee bewerkingen samen te voegen; u moet het formulier
opnieuw openen en uw wijziging opnieuw doen.

Zie [Roadmap en bekende beperkingen](Roadmap.nl) voor hoe ver het werk
hieraan is.
