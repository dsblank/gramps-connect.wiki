<!-- translated-from-sha: 3ea153486a40 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Maps) · [Deutsch](Maps.de) · [Español](Maps.es) · [Français](Maps.fr) · [简体中文](Maps.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Kaarten

Zie waar gebeurtenissen plaatsvonden, teken op de kaart en leg oude kaarten
over het echte terrein.

![De plaatsen van George VI op de kaart, daarna ‘In context’ met die van alle anderen, uitgezoomd naar Europa, overgeschakeld naar ‘Historical’ en teruggesleept van 1952 naar 1553, waarin de grenzen het Koninkrijk Frankrijk en de Poolse Kroon tonen](images/maps.gif)

## Gebeurtenissen op de kaart <a id="events-on-the-map"></a>

De kaart toont waar de gebeurtenissen in uw stamboom plaatsvonden.

### Coördinaten in elke Gramps-notatie <a id="coordinates-in-any-gramps-format"></a>

De breedte- en lengtegraad van een plaats kunnen worden geschreven in elke
vorm die Gramps Desktop accepteert: decimale graden (`42.6986`), graden,
minuten en seconden (`42° 41′ 55″ N`, `N42º41'55"`), decimale minuten
(`42°41.92'N`) of dubbelepuntnotatie (`42:41:55`). Elke vorm wordt precies
daar geplaatst waar Gramps hem zet, inclusief de tekens voor zuid en west.

De richtingsletters kunnen ook die van uw interfacetaal zijn, zoals Gramps
Desktop ze in zijn taal leest: `O` voor west in het Frans, `O` voor oost
in het Duits, `С`/`Ю`/`В`/`З` in het Russisch, `北纬`/`东经` in het Chinees,
enzovoort. Omdat dezelfde letter in verschillende talen iets anders kan
betekenen, worden ze gelezen in de taal waarop Gramps Connect op dat
moment is ingesteld. De Engelse N, S, E en W werken altijd, in elke taal.

De plaatseditor toont elke waarde tijdens het typen als decimaal getal,
zodat u die kunt controleren voordat u opslaat (zie
[Gegevensmodel en bewerken](Data-Model-and-Editing.nl#checking-coordinates-as-you-type)).

## Historische kaarten <a id="historical-maps"></a>

Schakel het uiterlijk van de kaart om naar hoe het gebied er in een
historische periode uitzag, in plaats van een moderne kaart.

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

U kunt ook beginnen met een kaartbestand, zoals een GPS-track van een
wandeling naar een familiegraf, of een parochiegrens die u van een
kaartensite hebt gedownload. In de sectie Kaartoverlays van de plaats kiest
**+ → Kaartbestand uploaden** een of meer `.kml`-, `.geojson`- of
`.gpx`-bestanden.

Elk bestand wordt precies zo bewaard als u het uploadde, in de gewone
medialijst van de plaats, en er wordt een kaartoverlay van gemaakt. De
overlay is wat op de kaart wordt getekend en wat u bewerkt. Dit vereist
Gramps Web API 3.24 of later om de bestandstypen te herkennen.

#### Kaartbestanden die al in uw stamboom staan <a id="map-files-already-in-your-tree"></a>

Een kaartbestand dat al in uw stamboom staat (als gewone media geüpload,
of gekoppeld in Gramps Desktop) heeft in plaats daarvan een knop
**Kaartoverlay maken**. Die voegt de nieuwe overlay toe aan elke plaats
waaraan het bestand is gekoppeld.

#### Wat uit het bestand behouden blijft <a id="whats-kept-from-the-file"></a>

Overlays houden alles wat het bestand had: namen, beschrijvingen, de tijden
van een GPS-track, vormen uit meerdere delen, en de eigen kleuren van het
bestand als het die instelt. Hoogtes worden niet behouden.

Een vorm die van het bestand geen kleur kreeg, blijft zonder kleur als u
opslaat in de overlay-editor, zodat hij altijd in de eigen kleur van de
kaart wordt getekend (die meeverandert met de lichte en donkere modus) tot
u er een kiest. De editor toont hem ook in die kleur.

Een vorm die de editor niet kan wijzigen, zoals een gebied met een gat of
een gebied waarvan de omtrek zichzelf kruist, wordt gestippeld getoond en
precies zo opgeslagen als hij was.

### Tekenen en bewerken <a id="drawing-and-editing"></a>

De tekeneditor plaatst lijnen, vormen en afbeeldingen. Een beschrijving is
verplicht voordat een overlay kan worden opgeslagen.

### Afbeeldingsoverlays <a id="image-overlays"></a>

Sleep de vier hoeken van een afbeelding los van elkaar (vrij vervormen) om
die op het echte terrein af te stemmen. Elke afbeeldingsoverlay heeft een
eigen dekking en stapelvolgorde, die bepaalt welke bovenop ligt als er
meerdere overlappen, zoals een oude provinciekaart onder een
gedetailleerdere gemeentekaart.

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

De vorm of afbeelding van een onderliggende plaats wordt boven die van de
bovenliggende plaats getekend, zodat een kleinere overlay nooit verdwijnt
onder een grotere die hem omvat.

### Wanneer een overlay verschijnt <a id="when-an-overlay-appears"></a>

De periode waarin een overlay zichtbaar is, komt van de datum van de
plaats van waaruit u hem bekijkt. Een boerderijgrens zonder datum is
altijd zichtbaar, terwijl een oude kaart alleen verschijnt als het jaar
van de historische modus binnen de periode valt waarin de naam van de
plaats gold.

Overlays uit verschillende perioden op dezelfde fysieke plek hebben eigen
plaatsrecords nodig (een voor de naam uit de provincietijd, een voor die
uit de gemeentetijd, bijvoorbeeld), omdat de datum van een plaats aan de
naam hangt, niet aan de overlay.

### Coördinaten voor u ingevuld <a id="coordinates-filled-in-for-you"></a>

Een overlay opslaan vult coördinaten in voor elke gekoppelde plaats die er
nog geen heeft, op basis van het midden van wat er is getekend. Een plaats
die alleen is gemaakt om een boerderijgrens of route te bevatten, komt zo
op de kaart terecht zonder dat u breedte- en lengtegraad hoeft op te
zoeken.

Delen meerdere plaatsen één overlay, dan wordt elke plaats iets rond dat
midden verspreid, zodat ze als aparte markeringen blijven verschijnen.
Bestaande coördinaten worden nooit overschreven.

## Markeringen op dezelfde plek <a id="markers-on-the-same-spot"></a>

Komen markeringen toch op dezelfde plek terecht (niets houdt twee plaatsen
tegen om met de hand dezelfde coördinaten te krijgen), dan toont een klik
op hun gezamenlijke getal de plaatsen eronder, zodat u er een kunt kiezen.

## Aankomen vanaf een plaats <a id="arriving-from-a-place"></a>

Komt u vanaf een bepaalde plaats op de kaart (via de eigen link "Kaart" of
een uit Wikidata geïmporteerde overlay), dan opent de detailkaart met de
overlay zichtbaar, genoemd op een chip in de kopregel. Klikken op een lege
plek om rond te kijken sluit de kaart; klikken op het label van de chip
brengt die terug zonder de markering opnieuw te hoeven zoeken.

## Een plaats opzoeken in Wikidata <a id="looking-up-a-place-on-wikidata"></a>

Bij het toevoegen van een nieuwe plaats wordt eerst gevraagd hoe u die wilt
toevoegen: handmatig of uit Wikidata. Wikidata opent meteen de zoekfunctie;
handmatig gaat direct naar de gewone velden. Bij het bewerken van een
*bestaande* plaats is de Wikidata-zoekfunctie in plaats daarvan een knop.

### Wat een zoekopdracht invult <a id="what-a-lookup-fills-in"></a>

Zoek op naam en bevestig een treffer. Gramps Connect vult de coördinaten
van de plaats in en maakt of koppelt in één keer de hele omvattende
hiërarchie (stad, county, staat, land), elk met eigen coördinaten, in
plaats van dat u elk niveau met de hand maakt en verbindt.

### Namen en titels uit Wikidata <a id="names-and-titles-from-wikidata"></a>

Elke plaats krijgt alleen de eigen naam ("Indianapolis"), nooit de hele
hiërarchie, zodat automatische plaatstitels hem in elke plaatsnotatie
onder **Voorkeuren** goed tonen. De opgeslagen titel wordt in de actieve
plaatsnotatie geschreven, zodat die er hetzelfde uitziet als automatische
titels uit staan.

Namen komen in de taal van de actieve plaatsnotatie, of in de taal van de
interface als die notatie er geen heeft. Elke andere taal die uw
plaatsnotaties gebruiken, wordt als alternatieve naam toegevoegd als
Wikidata in die taal een andere naam heeft, zodat overschakelen naar een
Duitse notatie "München" toont in plaats van "Munich". Ook het zoeken
gebeurt in die eerste taal. Voor een taal waarin Wikidata geen naam heeft,
wordt een taalneutrale of Engelse naam gebruikt.

### De naam van een plaats vervangen door die van Wikidata <a id="replacing-a-places-name-from-wikidata"></a>

Een plaats opzoeken die al een naam heeft, verandert die naam nooit
vanzelf – hij kan bewust afwijken van die van Wikidata ("Oma's boerderij
bij Indianapolis"). Als de bestaande naam verschilt van de plaats die u
koos, biedt het bevestigingsscherm onder de plaats zelf een vakje
**De naam "…" vervangen door "…"** aan (standaard uit).

Aanvinken geeft de plaats de naam van Wikidata en een nieuwe titel in de
actieve plaatsnotatie. De oude naam gaat niet verloren: hij blijft
bewaard als alternatieve naam, zodat hij nog steeds in de zoekresultaten
en in de namenlijst van de plaats verschijnt.

### Omtrekken uit Wikidata <a id="outlines-from-wikidata"></a>

Een selectievakje op het bevestigingsscherm (standaard aan) haalt ook een
omtrek uit Wikidata op, als die bestaat, voor elk nieuw gemaakt niveau
*en* voor de plaats die wordt toegevoegd. Een staat of land dat zo is
toegevoegd, toont de echte grens op de kaart in plaats van alleen een
speld, net als een met de hand getekende overlay.

Elke omtrek wordt gevuld met een kleur: een tint per plaatstype (land,
staat, county, stad, ...), zodat elke county naast de omtrek van een staat
als dezelfde familie leest, met een schakering op basis van de
Wikidata-ID van de plaats zodat naburige plaatsen van hetzelfde type toch
van elkaar te onderscheiden zijn. De omtrek draagt de naam van de plaats,
zowel in de mediabeschrijving van de overlay als in het paneel Overlays.

Een plaats opzoeken die zijn Wikidata-omtrek al heeft, koppelt er geen
tweede aan; de bestaande overlay, en alle bewerkingen daaraan, blijven
zoals ze zijn.
