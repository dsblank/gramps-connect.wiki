<!-- translated-from-sha: edb952b19de3 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Maps) · [Deutsch](Maps.de) · [Español](Maps.es) · [Français](Maps.fr) · [简体中文](Maps.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Kaarten

Zie waar gebeurtenissen plaatsvonden, teken op de kaart en leg oude kaarten
over het echte terrein.

![De plaatsen van George VI op de kaart, daarna ‘In context’ met die van alle anderen, uitgezoomd naar Europa, overgeschakeld naar ‘Historical’ en teruggesleept van 1952 naar 1553, waarin de grenzen het Koninkrijk Frankrijk en de Poolse Kroon tonen](images/maps.gif)

## Gebeurtenissen op de kaart <a id="events-on-the-map"></a>

De kaart toont waar de gebeurtenissen in uw stamboom plaatsvonden.

### Gefilterde lijsten verbergen niets <a id="filtered-lists-dont-hide-anything"></a>

De kaart en de tijdlijn gaan altijd over de hele stamboom. Zoeken of filteren in de lijst Gebeurtenissen, Plaatsen of Media beperkt alleen die lijst: de markeringen op de kaart en de gebeurtenissen op de tijdlijn blijven zoals ze waren, en het filter wissen verandert daar niets aan.

Hetzelfde geldt voor grafieken en de verwantschapsgrafiek. Een persoon, gezin of voorouder die niet in een gefilterde lijst Personen of Gezinnen staat, wordt daar toch met naam en datums getoond.

### Coördinaten in elke Gramps-notatie <a id="coordinates-in-any-gramps-format"></a>

De breedte- en lengtegraad van een plaats kunnen worden geschreven in elke
vorm die Gramps op de computer accepteert: decimale graden (`42.6986`), graden,
minuten en seconden (`42° 41′ 55″ N`, `N42º41'55"`), decimale minuten
(`42°41.92'N`) of dubbelepuntnotatie (`42:41:55`). Elke vorm wordt precies
daar geplaatst waar Gramps hem zet, inclusief de tekens voor zuid en west.

De richtingsletters kunnen ook die van uw interfacetaal zijn, zoals Gramps
Desktop ze in zijn taal leest: `O` voor west in het Frans, `O` voor oost
in het Duits, `С`/`Ю`/`В`/`З` in het Russisch, `北纬`/`东经` in het Chinees,
enzovoort. Omdat dezelfde letter in verschillende talen iets anders kan
betekenen, worden ze gelezen in de taal waarop Gramps Connect op dat
moment is ingesteld. De Engelse N, S, E en W werken altijd, in elke taal.

### Alleen de plaatsen uit bepaalde jaren tonen <a id="show-only-the-places-from-certain-years"></a>

Zet boven de kaart **Plaatsen met gebeurtenissen in** aan en sleep beide uiteinden van de schuifregelaar om een reeks jaren te kiezen. Alleen plaatsen waar in die jaren iets gebeurde blijven op de kaart. De kaart eronder verandert niet.

## Historische kaarten <a id="historical-maps"></a>

Schakel het uiterlijk van de kaart om naar hoe het gebied er in een
historische periode uitzag, in plaats van een moderne kaart.

Kies boven de kaart **Historisch** en stel daarna het **Kaartjaar** in met de schuifregelaar of door een jaar te typen. De grenzen en wegen worden die van dat jaar, en dat geldt ook voor [overlays met datums](#when-an-overlay-appears). Er worden geen plaatsen verborgen.

Dit staat los van **Plaatsen met gebeurtenissen in**, dus u kunt beide gebruiken: bijvoorbeeld de plaatsen van 1850 tot 1900 op een kaart van 1840.

Het kaartjaar loopt over de jaren van de gebeurtenissen op de kaart. Selecteert u een plaats met overlays die eerdere of latere datums hebben, dan reikt het ook tot daar.

## Kaartoverlays <a id="map-overlays"></a>

Een kaartoverlay is iets dat op de kaart wordt getekend: de grens van een
familieboerderij, een route die iemand aflegde, of een oude kadasterkaart
of foto over de echte locatie gelegd.

### Overlays horen bij plaatsen <a id="overlays-belong-to-places"></a>

Elke overlay hoort bij minstens één plaats en wordt toegevoegd vanuit de
eigen sectie **Kaartoverlays** van die plaats. Eén knop biedt zowel een
nieuwe overlay tekenen als een bestaande koppelen.

Een overlay kan bij meerdere plaatsen tegelijk horen (een grens of route
die er meer dan één beslaat, bijvoorbeeld). Hij kan alleen niet twee keer
aan dezelfde plaats worden gekoppeld.

### Beginnen met een kaartbestand <a id="starting-from-a-map-file"></a>

U kunt ook beginnen met een kaartbestand, zoals een GPS-track van een wandeling naar een familiegraf, of een parochiegrens die u van een kaartensite hebt gedownload. In de sectie Kaartoverlays van de plaats kiest **+ → Kaartbestand uploaden** een of meer `.kml`-, `.kmz`-, `.geojson`- of `.gpx`-bestanden.

Elk bestand wordt precies zo bewaard als u het uploadde, in de gewone
medialijst van de plaats, en er wordt een kaartoverlay van gemaakt. De
overlay is wat op de kaart wordt getekend en wat u bewerkt. Dit vereist
Gramps Web API 3.24 of later om de bestandstypen te herkennen.

#### Kaartbestanden die al in uw stamboom staan <a id="map-files-already-in-your-tree"></a>

Een kaartbestand dat al in uw stamboom staat (als gewone media geüpload,
of gekoppeld in Gramps op de computer) heeft in plaats daarvan een knop
**Kaartoverlay maken**. Die voegt de nieuwe overlay toe aan elke plaats
waaraan het bestand is gekoppeld.

#### Wat uit het bestand behouden blijft <a id="whats-kept-from-the-file"></a>

Overlays houden alles wat het bestand had: namen, beschrijvingen, de tijden
van een GPS-track, vormen uit meerdere delen, en de eigen kleuren van het
bestand als het die instelt. Hoogtes worden niet behouden.

Afbeeldingen in een `.kmz`-bestand, zoals een gescande kaart die over het terrein ligt, worden weggelaten, en een melding zegt dat. Wilt u er een op de kaart zien, voeg de afbeelding dan toe aan uw media en plaats haar als [afbeeldingsoverlay](#image-overlays).

Een vorm die van het bestand geen kleur kreeg, blijft zonder kleur als u
opslaat in de overlay-editor, zodat hij altijd in de eigen kleur van de
kaart wordt getekend (die meeverandert met de lichte en donkere modus) tot
u er een kiest. De editor toont hem ook in die kleur.

Een vorm die de editor niet kan wijzigen, zoals een gebied met een gat of
een gebied waarvan de omtrek zichzelf kruist, wordt gestippeld getoond en
precies zo opgeslagen als hij was.

### De omtrek van een plaats zoeken <a id="finding-a-places-outline"></a>

U kunt de echte grens van een county, staat, land of andere plaats op de kaart zetten zonder een kaartbestand te zoeken. Open de plaats en kies in haar sectie Kaartoverlays **+ → Een omtrek zoeken**.

Het venster opent terwijl er al op de naam van de plaats is gezocht, in twee bronnen tegelijk:

- **Atlas**: county's, staten en territoria van de Verenigde Staten, met elke versie van hun grenzen. Zie [hieronder](#us-county-and-state-outlines-over-time).
- **Wikidata**: plaatsen over de hele wereld. Dit zijn meestal de grenzen van nu, en dat staat erbij. County's, staten en landen hebben er vaak een, maar de meeste dorpen, steden en townships niet.

Bij elk resultaat staat uit welke van de twee het komt en waar of uit welke tijd het is, en wat past bij waar uw plaats ligt komt eerst. Staat wat u zoekt er niet bij, typ dan een andere naam, en voeg een staat of land toe om te verfijnen.

Kies een resultaat om het getekend te zien, met een punt waar de coördinaten van de plaats zijn. **Omtrek toevoegen** zet het bij de plaats, en de melding daarna heeft een **Maak ongedaan**.

Voordat u er een toevoegt, zegt het venster:

- welke overlays de plaats al heeft. Een omtrek uit dezelfde bron heeft de markering **Al toegevoegd** en kan niet twee keer worden toegevoegd.
- of een omtrek op die van een andere plaats lijkt. Decatur Township in Indiana ligt in Marion County, dus de omtrek kiezen van Decatur County, in een ander deel van de staat, geeft een waarschuwing. U kunt hem toch toevoegen. Deze controle kent alleen county's en staten in de Verenigde Staten, en de plaats moet in uw stamboom in haar county of staat liggen.
- of de coördinaten van de plaats buiten de omtrek vallen.

Heeft geen van beide bronnen een omtrek, dan kunt u er [een tekenen](#drawing-and-editing) of een kaartbestand uploaden.

### Omtrekken van Amerikaanse county's en staten door de tijd <a id="us-county-and-state-outlines-over-time"></a>

County's in de Verenigde Staten zijn gesplitst, samengevoegd en hernoemd, sommige tientallen keren, en staten ontstonden uit veel grotere territoria. De omtrekken uit de Atlas in **Een omtrek zoeken** hebben elke versie van een grens en veranderen mee met het jaar van de historische kaart.

De omtrek met de naam van de plaats wordt voorgesteld, waarbij het type van de plaats, de staat waarin ze ligt of haar coördinaten helpen om de vele Washingtons en Jeffersons uit elkaar te houden. Is het niet de juiste, typ dan een naam; een vroegere naam werkt ook, dus ‘Cass, Georgia’ vindt Bartow County.

Het voorbeeld toont hoe de grens veranderde. Verschuif de schuifregelaar om door de versies te lopen, elk met haar datums en wat er gebeurde (‘CASS renamed BARTOW’). **Omtrek toevoegen** voegt ze daarna allemaal als één overlay aan de plaats toe.

Om dit te zien opent u de plaats op de kaart, zet u de kaart op Historisch en verschuift u het jaar. Een kaart die geen bepaald jaar toont, heeft de laatste versie.

De omtrek van een staat begint met het territorium of de republiek van daarvoor, dus Iowa begint als Iowa Territory, dat tot Canada reikte. Territoria die zijn opgesplitst of hernoemd hebben eigen omtrekken: probeer ‘Dakota Territory’, ‘Northwest Territory’, ‘Orleans Territory’ of ‘Louisiana Purchase’.

Goed om te weten:

- Staten en territoria beginnen in 1783, aan het eind van de Onafhankelijkheidsoorlog. Van de Britse koloniën als geheel zijn er geen omtrekken, maar veel county's uit de koloniale tijd wel, sommige vanaf de jaren 1630.
- De omtrekken komen uit de [Atlas of Historical County Boundaries](https://publications.newberry.org/ahcb/) van de Newberry Library. Die eindigt in 2000, dus nieuwere wijzigingen en county's staan er niet in.
- Ze zijn vereenvoudigd, en liggen meestal binnen ongeveer 80 meter van de gedetailleerde omtrekken van de Atlas zelf. Dat is prima om te zien in welke county een dorp lag, maar niet om te bepalen aan welke kant van een grens een huis stond.
- Ze worden gedownload van [een website op GitHub](https://github.com/dsblank/historical-county-outlines), die alleen te weten krijgt welke omtrek u bekijkt.

### Percelen uit de Amerikaanse landmeting <a id="us-land-survey-parcels"></a>

Landaktes en veel koopakten in de Verenigde Staten geven geen adres. Ze beschrijven een boerderij met haar plek in de landmeting van de overheid: ‘the NW¼ of the SW¼ of Section 14, Township 5 North, Range 5 East of the 3rd Principal Meridian’. Daarvan kunt u een omtrek op de kaart maken.

Open de plaats van de boerderij en kies in haar sectie Kaartoverlays **+ → Perceel uit de Amerikaanse landmeting**. Plak de beschrijving, of vul zelf de staat, township, range, sectie en het deel in. De staat is al ingevuld als de plaats van de boerderij in een staat ligt. De tekening toont het perceel in zijn sectie, met een punt waar de coördinaten van de plaats zijn, en **Omtrek toevoegen** zet het bij de plaats.

- **Deel** is een kwart of helft, of meer daarvan, zoals de akte ze schrijft: ‘SE¼’, ‘NW¼ SW¼’ (het noordwestelijke kwart *van* het zuidwestelijke kwart), ‘N½ SE¼’ of ‘Lot 3’. Laat het leeg voor de hele sectie, en laat ook de sectie leeg voor de hele township.
- **Meridiaan** verschijnt als een staat meer dan één township met dezelfde nummers heeft. Zeggen de beschrijving en de coördinaten van de plaats niet welke het is, dan kiest u zelf.
- **Nog een perceel toevoegen** is voor een boerderij die uit meer percelen bestaat. Ze worden samen als één overlay toegevoegd. Een beschrijving die er meer noemt wordt alleen tot en met het eerste gelezen, dus voeg de andere één voor één toe.
- Heeft de plaats geen coördinaten, dan worden die op het midden van het eerste perceel gezet, tenzij u dat uitvinkt.

De melding daarna heeft een **Maak ongedaan**, die de omtrek en de ingevulde coördinaten terugneemt. Op de kaart toont het paneel Overlays elk perceel met de beschrijving die u plakte.

Goed om te weten:

- De omtrekken komen van het [Bureau of Land Management](https://gis.blm.gov/arcgis/rest/services/Cadastral/BLM_Natl_PLSS_CadNSDI/MapServer), dat de township en sectie ontvangt die u opzoekt, maar verder niets uit uw stamboom.
- Op veel plekken heeft het alleen hele secties. Een kwart of helft wordt dan berekend door de sectie gelijk te verdelen, en krijgt de markering **Bij benadering**.
- Een genummerd ‘lot’ wordt alleen gevonden waar het Bureau de omtrek ervan heeft. Zo niet, dan kunt u de hele sectie toevoegen.
- Het is de landmeting zoals die nu in kaart is gebracht, en die kan iets afwijken van de oorspronkelijke. Gebruik haar niet om een grensgeschil te beslechten.
- 30 staten zijn zo opgemeten. De dertien oorspronkelijke koloniën, Texas, Kentucky, Tennessee en een paar andere niet, en ook geen land dat met zijn hoeken en buren is beschreven (‘beginning at a white oak…’).

### Tekenen en bewerken <a id="drawing-and-editing"></a>

De tekeneditor plaatst lijnen, vormen en afbeeldingen. Een beschrijving is
verplicht voordat een overlay kan worden opgeslagen.

### Afbeeldingsoverlays <a id="image-overlays"></a>

Sleep de vier hoeken van een afbeelding los van elkaar (vrij vervormen) om
die op het echte terrein af te stemmen. Elke afbeeldingsoverlay heeft een
eigen dekking en stapelvolgorde, die bepaalt welke bovenop ligt als er
meerdere overlappen, zoals een oude provinciekaart onder een
gedetailleerdere gemeentekaart.

Een nieuw toegevoegde afbeelding heet eerst zoals haar eigen mediabeschrijving, en onder die naam staat ze in het paneel Overlays. Wijzig of wis hem in het naamvak van de overlay.

### Het paneel Overlays <a id="the-overlays-panel"></a>

Na het opslaan toont een live paneel op de kaart elke overlay, getekend
gebied en lijn (een route of GPS-track) van de geopende plaats *en* van
alles wat die omvat. Als u een staat opent, ziet u de eigen overlay naast
die van elk van de county's.

Heeft het niveau eronder geen eigen overlays (bijvoorbeeld een land
waarvan de regio's geen omtrek hebben maar de kleinere indelingen wel),
dan daalt het paneel verder af tot het een redelijk aantal overlays vindt
of er geen plaatsen meer zijn.

In het paneel kunt u:

- elke overlay verbergen,
- voor de rest van deze sessie een andere dekking uitproberen, een snelle
  manier om een moderne kaart met een oude te vergelijken zonder de
  opgeslagen instellingen te wijzigen,
- op een overlay klikken om de kaart naar de volledige omvang ervan te
  brengen.

Als u de dekking van een getekend gebied helemaal op 0% zet, blijft alleen de omtrek over. Dat helpt als verschillende omtrekken over elkaar liggen (een land, zijn staten en hun county's) en de vulling de kaart eronder zou verbergen.

Eerst staan de afbeeldingen, dan de getekende gebieden, dan de lijnen. Gebieden en lijnen volgen de volgorde waarin ze op de kaart zijn getekend: eerst de geopende plaats, dan de plaatsen erin, niveau voor niveau (een land, dan zijn staten, dan hun county's).

Elke rij toont de eigen naam van het onderdeel. Geüploade kaartbestanden hebben vaak geen namen bij hun vormen, dus een onderdeel zonder naam gebruikt de mediabeschrijving van zijn overlay (bijvoorbeeld ‘Indiana 1817’). Heeft één bestand meer onderdelen zonder naam, dan worden ze genummerd: ‘Indiana 1817 (1)’, ‘(2)’ enzovoort.

De vorm of afbeelding van een onderliggende plaats wordt boven die van de
bovenliggende plaats getekend, zodat een kleinere overlay nooit verdwijnt
onder een grotere die hem omvat.

### Wanneer een overlay verschijnt <a id="when-an-overlay-appears"></a>

Vormen en afbeeldingen volgen het jaar van de historische kaart op verschillende manieren:

- **Een vorm** (een gebied, lijn of punt) kan eigen jaren hebben. Selecteer haar in de tekeneditor en vul **Jaren waarin het te zien is** in: een jaar, of een reeks zoals ‘van 1850 tot 1880’. Leeg gelaten is de vorm altijd te zien.
- **Een afbeelding** volgt de datum van de naam van de plaats waar ze bij hoort. Een oude kaart bij een plaats waarvan de naam van 1850 tot 1880 is gedateerd is alleen in die jaren te zien, en een bij een plaats zonder datum altijd.

Afbeeldingen uit verschillende perioden op dezelfde plek hebben eigen plaatsrecords nodig (bijvoorbeeld een voor de naam uit de tijd als county en een voor die als township), omdat de datum aan de naam van de plaats hangt.

Het paneel Overlays geeft de jaren naast elk onderdeel, en zegt ‘nu verborgen’ bij een onderdeel dat daardoor niet op de kaart staat. Alle versies van [een grens die is veranderd](#a-boundary-that-changed-over-time) delen één rij, die de jaren en een eventuele vroegere naam geeft van de versie op de kaart.

#### Een grens die in de loop der tijd veranderde <a id="a-boundary-that-changed-over-time"></a>

Eén overlay kan elke versie van een grens bevatten. Geef elke versie dezelfde naam en haar eigen jaren, en de kaart toont de versie van haar jaar. In het jaar waarin een grens veranderde is dat de nieuwe. Een kaart die geen bepaald jaar toont, heeft de laatste versie.

Kaartbestanden die al datums bij hun vormen hebben, zoals die uit de [Atlas of Historical County Boundaries](https://publications.newberry.org/ahcb/), werken zo zodra u ze uploadt. Een hele staat is een heel grote overlay, dus voor Amerikaanse county's is het makkelijker om ze [één voor één toe te voegen](#us-county-and-state-outlines-over-time).

### Coördinaten voor u ingevuld <a id="coordinates-filled-in-for-you"></a>

Een plaats heeft geen breedte- en lengtegraad nodig voordat u haar een overlay geeft. Een tekening opslaan, een kaartbestand uploaden, een bestaande overlay koppelen of een gevonden omtrek toevoegen vult ze in als de plaats er geen heeft, met het midden van de overlay. [Percelen uit de Amerikaanse landmeting](#us-land-survey-parcels) toevoegen gebruikt het midden van het eerste. Een plaats die alleen is gemaakt voor de grens van een boerderij of een route komt zo op de kaart zonder dat u opzoekt waar ze ligt.

Bij een grens die in de loop der tijd veranderde is het het midden van de laatste versie. Een omtrek terugnemen met **Maak ongedaan** wist ook de coördinaten die erdoor waren ingevuld.

Delen meerdere plaatsen één overlay, dan wordt elke plaats iets rond dat
midden verspreid, zodat ze als aparte markeringen blijven verschijnen.
Bestaande coördinaten worden nooit overschreven.

## Een kaartbeeld in het zijpaneel van een plaats <a id="a-map-picture-in-a-places-side-panel"></a>

Een plaats met coördinaten toont onder haar naam in het zijpaneel een klein kaartbeeld, met een speld op de plek, zodat u ziet waar ze ligt zonder Kaarten te openen. Klik op het beeld om de plaats in Kaarten te openen.

Het beeld is ingezoomd passend bij het type van de plaats, net als op het bewijsbord: bij een land ziet u het hele land, bij een stad haar straten. Een plaats zonder type, of met een eigen type, wordt ongeveer op de schaal van een stad getoond. Een plaats zonder coördinaten wordt getoond in het midden van haar [kaartoverlays](#map-overlays). Is er geen van beide, dan is er geen beeld.

### Beelden van een plaats met overlays <a id="pictures-of-a-place-with-overlays"></a>

Heeft de plaats kaartoverlays (een oude kaart eroverheen, of een omtrek eromheen), dan toont het beeld die en is het eromheen uitgesneden, zo ver in- of uitgezoomd als nodig is om ze te laten passen, in plaats van naar het type van de plaats te kijken. De speld blijft op de eigen plek van de plaats, in het midden, dus een overlay die er ver naast ligt laat het beeld wat verder uitzoomen.

Dit geldt overal voor deze kleine kaarten: het zijpaneel, de tegels van de plaatsenhiërarchie, Plaatsen door de tijd, het bewijsbord, en de kaart in een blogbericht of artikel. Een beeld wordt per bezoek één keer getekend, dus laad na het wijzigen van een overlay opnieuw om het nieuwe beeld te zien.

## Een kaart van de plaatsen in een plaats <a id="a-map-of-the-places-inside-a-place"></a>

Een plaats waarin andere plaatsen liggen toont een kaart van die plaatsen: een speld voor elke plaats met coördinaten, met de eigen plek van de plaats (als die er is) als blauwe ring. Hij staat in het zijpaneel van de plaats, en boven de tegels als u de plaats in de plaatsenhiërarchie opent. De spelden tonen alleen waar de plaatsen liggen; klik op het beeld om de plaats in Kaarten te openen.

De kaart past om de spelden heen, maar zoomt niet verder in dan nodig is voor de grootste van de plaatsen: een county met maar één dorp dat coördinaten heeft toont toch het gebied van de county, niet één straat.

Een regel onder de kaart zegt wat er ontbreekt of vreemd is:

- hoeveel van de plaatsen geen coördinaten hebben, zodat u weet wat u nog moet invullen;
- elke plaats die ver van alle andere ligt, vaak een coördinaat met het verkeerde teken (een dorp in Indiana dat in China terechtkomt);
- bij meer dan 300 plaatsen worden de spelden weggelaten en toont de kaart alleen het gebied dat ze beslaan.

## Een plaats opzoeken in Wikidata <a id="looking-up-a-place-on-wikidata"></a>

Bij het toevoegen van een nieuwe plaats wordt eerst gevraagd hoe u die wilt
toevoegen: handmatig of uit Wikidata. Wikidata opent meteen de zoekfunctie;
handmatig gaat direct naar de gewone velden. Bij het bewerken van een
*bestaande* plaats is de Wikidata-zoekfunctie in plaats daarvan een knop.

### Wat een zoekopdracht invult <a id="what-a-lookup-fills-in"></a>

Zoek op naam en bevestig een treffer. Gramps Connect vult de coördinaten
van de plaats in en maakt of koppelt in één keer de hele bovenliggende
hiërarchie (stad, county, staat, land), elk met eigen coördinaten, in
plaats van dat u elk niveau met de hand maakt en verbindt.

Coördinaten die de plaats al heeft blijven staan. Zijn die van Wikidata anders, dan heeft het bevestigingsscherm onder de plaats een selectievakje **De coördinaten … vervangen**, dat standaard uit staat.

### De juiste plaats in de resultaten vinden <a id="finding-the-right-place-in-the-results"></a>

Het zoeken kijkt eerst naar plaatsen waarvan de naam, of een van hun andere namen op Wikidata, *begint met* wat u typte. Een Wikidata-ID typen, zoals `Q2161311`, vindt precies die plaats.

Begint er geen enkele plaats met wat u typte, zoals bij ‘Hamilton Indiana’ (het dorp heet gewoon ‘Hamilton’), dan wordt er breder gezocht: naar plaatsen waarvan de naam *of beschrijving* uw woorden noemt, dus ‘town in Indiana’ telt ook. Een opmerking boven de resultaten zegt wanneer dat is gebeurd. Dit bredere zoeken geeft alleen dingen waarvoor Wikidata coördinaten heeft. Dat laat personen en films weg, maar ook elke plaats op Wikidata die nog geen locatie heeft. Er wordt gezocht zodra u even stopt met typen, niet bij elke letter.

Elke zoekopdracht geeft tot 50 treffers, de meest relevante eerst: plaatsen die precies zo heten als wat u typte komen eerst, dan andere plaatsen. Woorden die u naast de naam typte en die in de beschrijving van een resultaat staan, schuiven het ook omhoog. Binnen elke groep houden de resultaten de volgorde van Wikidata.

Treffers die geen plaats zijn (personen, achternamen, films, sportploegen) worden verborgen, beoordeeld op hoe Wikidata ze beschrijft (‘town in Indiana’ is een plaats, ‘British racing driver’ niet). Onder de lijst staat hoeveel er verborgen zijn; de knop daar om ze te tonen brengt ze terug, voor het geval een plaats zo beschreven is dat ze er niet op leek. Dit werkt alleen met Engelse beschrijvingen: zoeken in een andere taal verbergt niets.

Heeft Wikidata meer treffers, dan haalt de knop **Meer resultaten** onder de lijst de volgende 50 op en voegt die in tussen de resultaten die er al staan.

### Doorverwijspagina's <a id="disambiguation-pages"></a>

Sommige treffers van Wikidata zijn doorverwijspagina's in plaats van plaatsen, zoals ‘Richland Township, Indiana’, dat alleen zegt dat dertien townships in Indiana die naam delen. Deze staan altijd in de lijst, met een markering **Doorverwijspagina**, ook terwijl is verborgen wat geen plaats is.

Er een kiezen maakt er geen plaats van. In plaats daarvan toont de lijst de plaatsen waarnaar haar Wikipedia-pagina verwijst, elk met de volledige naam van het artikel (‘Richland Township, Benton County, Indiana’) en een korte beschrijving, de meest relevante eerst. Kies de juiste om gewoon verder te gaan. **Pagina openen** toont de Wikipedia-pagina zelf, en **Terug naar resultaten** gaat terug naar de zoekopdracht.

De Wikipedia-pagina is die in de zoektaal als die er is, en anders de Engelse. Links naar een bredere doorverwijspagina blijven staan, zodat u die ook kunt openen. Andere links, zoals de staat of ‘U.S. state’, zakken naar onderen of worden verborgen met de andere dingen die geen plaats zijn.

### Namen en titels uit Wikidata <a id="names-and-titles-from-wikidata"></a>

Elke plaats krijgt alleen de eigen naam (‘Indianapolis’), nooit de hele
hiërarchie, zodat automatische plaatstitels hem in elke plaatsopmaak
onder **Voorkeuren** goed tonen. De opgeslagen titel wordt in de actieve
plaatsopmaak geschreven, zodat die er hetzelfde uitziet als automatische
titels uit staan.

Namen komen in de taal van de actieve plaatsopmaak, of in de taal van de
interface als die notatie er geen heeft. Elke andere taal die uw
plaatsopmaken gebruiken, wordt als alternatieve naam toegevoegd als
Wikidata in die taal een andere naam heeft, zodat overschakelen naar een
Duitse notatie ‘München’ toont in plaats van ‘Munich’. Ook het zoeken
gebeurt in die eerste taal. Voor een taal waarin Wikidata geen naam heeft,
wordt een taalneutrale of Engelse naam gebruikt.

### Plaatsen herkennen die al in uw stamboom staan <a id="recognizing-places-already-in-your-tree"></a>

Voordat er iets wordt aangemaakt, wordt elk niveau van de hiërarchie met uw stamboom vergeleken. Een plaats die al aan dat Wikidata-item is gekoppeld krijgt de markering **Bestaand**. Anders wordt een plaats met dezelfde naam aangeboden als **Mogelijke treffer**, die u kunt aannemen of afwijzen met **Verkeerde treffer, maak een nieuwe**. Aannemen koppelt de plaats aan Wikidata, zodat de volgende keer zoeken haar als Bestaand vindt.

Bij het vergelijken tellen ook de andere namen mee die Wikidata voor een plaats heeft, zoals ‘KY’ voor Kentucky en ‘USA’ voor de Verenigde Staten. Een stamboom die afkortingen gebruikt komt dus ook overeen en krijgt geen tweede Kentucky.

Ligt de plaats die u opzoekt al in andere plaatsen, dan worden die bovenliggende plaatsen eerst vergeleken, ook met hun alternatieve namen, en hoofdletters en leestekens tellen niet: ‘Washington DC’ komt overeen met ‘Washington, D.C.’. Pas daarna wordt de rest van de stamboom doorzocht, en daar moet de naam precies overeenkomen.

### Hergebruikte plaatsen krijgen eerst de bevestigde bovenliggende plaats <a id="reused-places-get-the-confirmed-parent-first"></a>

Een niveau met de markering **Bestaand** wordt gebruikt zoals het is, maar het toepassen zorgt ervoor dat het in het niveau erboven ligt, en zet die bovenliggende plaats *vooraan* in de lijst. Titels volgen de eerste bovenliggende plaats zonder datum, dus dit herstelt een bestaande county die ook aan de verkeerde staat was gekoppeld (‘Benton County, MO’ voor een dorp in Arkansas).

Andere bovenliggende plaatsen die ze had blijven staan na de bevestigde en worden niet verwijderd, want ze kunnen bewust zijn, zoals een gedateerde grenswijziging. Verwijder een ongewenste uit de lijst **Bovenliggende plaatsen** van die plaats.

### De naam van een plaats vervangen door die van Wikidata <a id="replacing-a-places-name-from-wikidata"></a>

Een plaats opzoeken die al een naam heeft, verandert die naam nooit
vanzelf – hij kan bewust afwijken van die van Wikidata (‘Oma's boerderij
bij Indianapolis’). Als de bestaande naam verschilt van de plaats die u
koos, biedt het bevestigingsscherm onder de plaats zelf een vakje
**De naam ‘…’ vervangen door ‘…’** aan (standaard uit).

Aanvinken geeft de plaats de naam van Wikidata en een nieuwe titel in de
actieve plaatsopmaak. De oude naam gaat niet verloren: hij blijft
bewaard als alternatieve naam, zodat hij nog steeds in de zoekresultaten
en in de namenlijst van de plaats verschijnt.

De nieuwe naam krijgt de taal van de oude naam (meestal geen) in plaats van die van Wikidata, zodat titels haar tonen in plaats van de oude. De naam van Wikidata blijft ook bewaard als alternatieve naam in haar eigen taal. Plaatsen die zijn vervangen voordat dit zo werkte, zijn te herstellen met **Hulpmiddelen > Talen van plaatsnamen corrigeren…** (zie [Datamodel en bewerken](Data-Model-and-Editing.nl#fixing-place-name-languages)).

### Omtrekken uit Wikidata <a id="outlines-from-wikidata"></a>

Heeft Wikidata een omtrek voor de plaats, dan heeft het bevestigingsscherm eronder een selectievakje **De omtrek aan de kaart toevoegen**, dat standaard aan staat. Een staat of land dat zo is toegevoegd toont op de kaart zijn echte grens in plaats van alleen een speld, zoals een met de hand getekende overlay. Worden er ook bovenliggende plaatsen aangemaakt die omtrekken hebben, dan voegt een ander selectievakje die toe.

Bij een plaats die al een kaartoverlay heeft staat welke, en is het vakje eerst uit, dus u krijgt alleen een tweede als u dat wilt. Heeft ze deze omtrek al, dan is er geen vakje.

De omtrek van de plaats wordt toegevoegd als u de plaats opslaat. Tot dan zegt een regel in de editor dat, met **Niet toevoegen** voor als u van gedachten verandert. De bewerking annuleren voegt niets aan die plaats toe. Nieuwe bovenliggende plaatsen zijn anders: **Toepassen** maakt die meteen aan, met hun omtrekken.

U hoeft een plaats niet opnieuw op te zoeken alleen voor de omtrek: gebruik [Een omtrek zoeken](#finding-a-places-outline).

Elke omtrek wordt gevuld met een kleur: een tint per plaatstype (land,
staat, county, stad, ...), zodat elke county naast de omtrek van een staat
als dezelfde familie leest, met een schakering op basis van de
Wikidata-ID van de plaats zodat naburige plaatsen van hetzelfde type toch
van elkaar te onderscheiden zijn. De omtrek draagt de naam van de plaats,
zowel in de mediabeschrijving van de overlay als in het paneel Overlays.
