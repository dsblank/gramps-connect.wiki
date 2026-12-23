<!-- translated-from-sha: fd02af7e76d9 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Charts) · [Deutsch](Charts.de) · [Español](Charts.es) · [Français](Charts.fr) · [简体中文](Charts.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Grafieken

Gramps Connect tekent drie soorten stamboomgrafieken: grafieken van voorouders en afstammelingen, een ronde waaiergrafiek, en een Generaties-grafiek die hele rijen broers en zussen toont. Een vierde, de verwantschapsgrafiek, toont hoe iemand verwant is aan uw centrale persoon. Voor plaatsen toont de grafiek Plaatsen door de tijd waar een plaats in de loop der jaren bij hoorde en wat ze omvatte.

![George VI in alle drie de grafieken: de boom versleept naar zijn voorouders, de waaier gekleurd naar leeftijd bij overlijden en een generatie verder, en de Generaties-grafiek die met de knop + zijn ouders laat zien](images/charts.gif)

### Een grafiek openen <a id="opening-a-chart"></a>

**Beeld > Grafieken, centrale persoon** opent de grafieken op uw centrale persoon (zie [De centrale persoon](Search-and-Filters.nl#the-home-person)). Hebt u er geen ingesteld, dan wordt u eerst gevraagd een persoon te kiezen. De knop Grafieken van een persoon of gezin opent de grafieken op die persoon, of op de vader van het gezin (de moeder als er geen vader is). De knop Grafieken van een plaats opent de grafiek [Plaatsen door de tijd](#places-in-time) op die plaats.

## Voorouder- en afstammelingengrafieken <a id="ancestor-and-descendant-charts"></a>

De klassieke boomopmaak, omhoog door de voorouders van een persoon of
omlaag door de afstammelingen. Klik en sleep ergens op de grafiek om hem te
verschuiven. Hij kan net als de waaiergrafiek worden geëxporteerd (zie
[Een grafiek exporteren](#exporting-a-chart)).

### Takken uit- en inklappen <a id="expanding-and-collapsing-branches"></a>

Een vak aan de rand van wat er te zien is, met daarachter nog meer voorouders of afstammelingen, heeft een gevulde ‘+’ aan de buitenkant. Klik erop om de volgende generatie van die tak te tonen.

Een vak dat zijn ouders of kinderen toont, heeft op dezelfde plek een ‘−’ met alleen een omtrek. Klik erop om die tak weer in te klappen tot een ‘+’. Er gaat niets verloren: nog eens op de ‘+’ klikken brengt de tak meteen terug, even diep als eerst.

Inklappen vouwt alleen het vak dat u aanklikte. Komt dezelfde persoon twee keer in de boom voor (bijvoorbeeld door een huwelijk tussen neef en nicht), dan blijft de andere kopie zoals ze is.

### Adoptie-, stief- en pleegkinderen <a id="adopted-step-and-foster-children"></a>

Adoptiekinderen, stiefkinderen en pleegkinderen staan in de boom zoals elk ander kind. De lijn naar die ouder is gestreept in plaats van doorgetrokken, zodat u ze in één oogopslag van eigen kinderen onderscheidt. Hetzelfde geldt voor een voorouder: is uw band met een ouder niet door geboorte, dan is de lijn omhoog gestreept.

Soms staat hetzelfde kind in twee gezinnen van een ouder. Zo kan de zoon van een moeder vermeld staan bij zijn biologische vader en nog eens bij de man met wie ze later trouwde en die hem adopteerde. Hij staat toch maar één keer onder haar, in het gezin waar beide ouders zijn biologische ouders zijn, met zijn eigen kinderen en kleinkinderen onder zich. Begint u bij de adoptievader, dan staat dezelfde zoon onder hem, aan een gestreepte lijn.

### De vakken kleuren <a id="coloring-the-boxes"></a>

De gekleurde balk aan de linkerrand van elk vak toont standaard het geslacht. Het menu **Kleur** in de statusbalk kan dat veranderen in **Label**, **Kenmerk** of **Filter**, die werken zoals in de waaiergrafiek (zie [Kleuren op label of kenmerk](#coloring-by-tag-or-attribute) en [Kleuren met een filter](#coloring-by-a-filter)): de balk krijgt de kleur van het label, de waarde van het kenmerk of het filterresultaat van de persoon, en boven de bediening verschijnt een legenda. De rest van het vak blijft zoals het is, dus foto's en namen zijn even goed te zien als eerst.

Hebt u in één grafiek een kenmerk of filter gekozen, dan blijft dat staan als u tussen Boom, Waaier en Generaties wisselt. De keuze bij Kleur van elke grafiek wordt ook in deze browser onthouden, dus die staat er nog als u Grafieken weer opent.

## Waaiergrafiek <a id="fan-chart"></a>

Een ronde ‘waaier’ van de voorouders van een persoon.

### Kleuren naar levensduur <a id="shading-by-lifespan"></a>

Een optie kleurt het segment van elke persoon naar hoe lang die werkelijk
heeft geleefd, zodat lange en korte levens in één oogopslag zichtbaar
zijn.

### Kleuren op label of kenmerk <a id="coloring-by-tag-or-attribute"></a>

Het menu **Kleur** in de statusbalk kan elke persoon ook kleuren met iets wat over hem of haar is vastgelegd. **Label** gebruikt de kleur van iemands label, zodat personen met het label ‘ToDo’ of ‘Brick wall’ opvallen. Heeft iemand meer labels, dan wint het label dat het hoogst in de volgorde staat (zie [Labels ordenen](Data-Model-and-Editing.nl#ordering-tags)), zoals in Gramps, en als u een segment aanwijst ziet u ze allemaal. Een label zonder eigen kleur (zoals ToDo van Gramps) is donkergrijs, zodat de personen ervan toch afsteken bij wie geen label heeft.

**Kenmerk** kleurt personen met een van hun kenmerken; een tweede menu kiest welk type, uit de typen die personen in de waaier echt hebben. Typen die alleen een ID bevatten, een andere tekst voor elke persoon (zoals een geïmporteerde _UID of RIN), worden niet aangeboden, want daar valt niets te vergelijken. Getallen lopen van licht naar donker, wat past bij een onderzoeksniveau, zoals 1 tot 6 voor hoe grondig elke voorouder is onderzocht. Andere waarden, zoals een beroep, krijgen elk een eigen kleur: de acht meest voorkomende, met de rest als ‘Overige’.

Een legenda boven de bediening toont elke kleur en hoeveel personen in de waaier die hebben, plus een grijs ‘Geen label’ of ‘Niet vastgelegd’ voor de anderen. De namen in de segmenten wisselen tussen donkere en lichte tekst, zodat ze leesbaar blijven op elke labelkleur.

### Kleuren met een filter <a id="coloring-by-a-filter"></a>

**Filter** in het menu **Kleur** laat de personen opvallen die aan een filter voldoen: zij worden blauw en alle anderen grijs, met een legenda die ‘Treffers’ en ‘Overige’ telt. Een tweede menu toont de opgeslagen personenfilters van de stamboom en de ingebouwde, zoals ‘Onderzoekslacunes’ (zie [Zoeken en filters](Search-and-Filters.nl)). Elk filter dat u voor de lijst Personen hebt gemaakt, zoals ‘geen geboortedatum’ of ‘geboren in Ohio’, kan dus ook op de grafiek worden getoond. Een filter dat nu niet bruikbaar is (bijvoorbeeld omdat het een regel gebruikt die inmiddels is verwijderd) is grijs in het menu.

De laatste keuze in dat menu, **GOQL…**, opent een vak om zelf een zoekopdracht te typen, zoals `birth.date.sortval < Date('1850')` voor iedereen die voor 1850 geboren is. <Tab> vult veldnamen aan, zoals in het zoekvak van de lijst. De grafiek wordt bijgewerkt als u op Enter drukt of het vak verlaat. Zit er een fout in de zoekopdracht, dan zegt het vak wat er mis is en houdt de grafiek de laatste goede kleuring.

De grafiek vraagt de server alleen naar de personen die ze toont, en vraagt opnieuw als u meer generaties toont.

### Meer of minder generaties <a id="more-or-fewer-generations"></a>

De statusbalk heeft knoppen ‘+’ en ‘−’ om het aantal getoonde generaties
te vergroten of te verkleinen. Verkleinen haalt nooit iets opnieuw op,
dus weer vergroten gaat direct.

### Namen en datums in elk segment <a id="names-and-dates-in-each-wedge"></a>

Elk segment toont de naam van de persoon met geboorte- en sterfdatum
eronder, voor zover het past, elke regel gebogen langs zijn ring.

- Een naam die te lang is voor één regel wordt over twee verdeeld:
  voornamen, dan achternaam.
- Waar maar één regel past, blijft de voornaam staan, want die maakt het
  verschil tussen generaties.
- In de smalle segmenten van verre generaties draait de tekst om, zodat
  die van het midden naar buiten loopt en er veel meer van elke naam past.

Met **Bijschriften omdraaien** aan (de standaard) wordt tekst die anders op zijn
kop zou staan, in de onderste helft van de waaier of waar u hem ook naartoe
hebt gedraaid, omgedraaid zodat hij goed leesbaar is.

### De waaier draaien <a id="rotating-the-fan"></a>

Ctrl+slepen (of Cmd+slepen) ergens op de waaier, in beide kleurmodi, draait
hem rond zijn eigen middelpunt, om een bepaalde tak bovenaan te zetten.

- Houd ook Shift ingedrukt om hem in stappen van 15° te draaien.
- Een sleepbeweging die binnen een paar graden van rechtop wordt
  losgelaten, komt precies rechtop terecht.
- Zolang de waaier gedraaid is, toont een kleine kompasknop rechtsboven
  welke kant hij op wijst. Klik erop om de waaier soepel terug te draaien
  naar de oorspronkelijke stand.

## Generaties-grafiek <a id="generations-chart"></a>

De Generaties-grafiek toont de ouders van een persoon en de volledige rij
broers en zussen, inclusief halfbroers en -zussen, stiefbroers en -zussen
en geadopteerde broers en zussen, waar de gewone vooroudergrafiek geen
ruimte voor heeft. Een horizontale lijn markeert de grens tussen
generaties.

Naast de schuifbalken kunt u ergens op het diagram klikken en slepen om
het te verschuiven, net als bij de andere grafieken.

### Uitklappen en inklappen <a id="expanding-and-folding"></a>

Een ‘+’ klapt verder naar buiten uit. Bij elke generatie waartoe u
uitklapt, verschijnt een volledige rij broers en zussen, niet alleen bij
de persoon waarmee u begon.

Een gedempte grijze ‘−’ verschijnt naast elke ‘+’ waarvan de tak al is
uitgeklapt, om die weer in te klappen. De gegevens blijven geladen, dus
opnieuw uitklappen gaat direct.

### Halfbroers en -zussen, stiefbroers en -zussen <a id="half-and-step-siblings"></a>

Volle broers en zussen worden gegroepeerd met één gedeelde ‘+’, want ze
klappen altijd uit naar dezelfde ouders. Een tak van halfbroers of
stiefbroers krijgt een eigen groep en label, elk met een eigen lijn naar
de eigen vader en moeder, in plaats van één dubbelzinnige lijn in het
midden.

Een groep krijgt alleen het label ‘half’ als die één biologische ouder
deelt. Een groep die geen biologische ouder deelt (bijvoorbeeld de eigen
kinderen van een latere partner uit een eerder huwelijk) krijgt het label
‘stief’, ook al ziet het gezinsrecord van dat latere huwelijk er verder
precies zo uit als dat van halfbroers en -zussen.

### Partners <a id="spouses"></a>

Selecteer een persoon en kies **Partners tonen** op de detailkaart om de partner(s) naast de eigen kaart te tonen, waar die ook in de grafiek staat. Elke partner wordt getoond als eigen volledige groep broers en zussen, met een eigen ‘+’ om verder uit te klappen.

Zodra de partners van een persoon te zien zijn, heet dezelfde knop **Partners verbergen**. Kies die om de kaarten van de partners weer weg te halen en terug te keren naar de grafiek van daarvoor.

Zodra de partner is uitgeklapt, verbindt de lijn van hun kinderen met
beide ouders, in plaats van alleen met de persoon die eerst werd getoond.

Een partner die al een kaart in de grafiek heeft, bijvoorbeeld een eerste vrouw die al als een van de ouders hierboven staat, wordt geen tweede keer getoond. Alleen partners die nog niet in de grafiek staan worden toegevoegd.

### Kinderen uit meerdere huwelijken <a id="children-from-several-marriages"></a>

Een persoon met kinderen uit meer dan één huwelijk krijgt per huwelijk een
apart kindervak, elk met een eigen verbindingslijn naar de twee ouders van
dat huwelijk.

### Kinderen die in meer dan één gezin staan <a id="children-listed-in-more-than-one-family"></a>

Soms staat hetzelfde kind in twee gezinnen van een ouder. Een veelvoorkomend geval is een weduwnaar die hertrouwt en zijn kinderen aan het nieuwe gezin toevoegt als stiefkinderen van zijn tweede vrouw. Elk kind wordt toch maar één keer getoond, onder het gezin waar het geboren is (beide ouders door geboorte), met de eigen kinderen en kleinkinderen eronder.

Het vak van het andere gezin noemt ze in een korte notitie, bijvoorbeeld ‘Ook hier vermeld (stiefkind): John Smith’. Klik op de notitie om ze te selecteren.

### Wie de andere ouder is <a id="who-the-other-parent-is"></a>

Staat maar één van een paar in de grafiek, dan loopt de lijn van die persoon omlaag naar het vak van de kinderen. Bovenaan zegt het vak dan wie de andere ouder is, bijvoorbeeld ‘met Jane Brown \*1850 †1910’, zodat u verschillende huwelijken uit elkaar kunt houden zonder iemands partners te tonen.

Zodra u **Partners tonen** gebruikt en de andere ouder een eigen kaart krijgt, verdwijnt het bijschrift, want dan lopen beide lijnen naar het vak.

### De detailkaart <a id="the-details-card"></a>

Als u op een kaart klikt, verschijnen de gegevens van die persoon linksonder. Verdwijnt die persoon uit de grafiek doordat u zich erin verplaatst, bijvoorbeeld door iemand anders tot wortel te maken of de tak met ‘−’ in te klappen, dan sluit de detailkaart ook. Zo toont ze nooit iemand die niet meer in de grafiek staat.

### Relatiebadges <a id="relationship-badges"></a>

Elke kaart waarvan de band met de ouder geen gewone geboorterelatie is,
broer, zus of kind, krijgt een kleine badge die die band noemt:
Geadopteerd, Stiefkind, Pleegkind, Gesponsord of Onbekend. Dat zijn
dezelfde Gramps-relatietermen als overal elders in de app.

### Compacte opmaak <a id="compact-layout"></a>

Een selectievakje **Compact**, naast de instructies van de grafiek, staat standaard aan:

- laat de foto op elke kaart weg,
- zet geboorte- en sterfdatum naast de naam in plaats van eronder,
- toont een groep broers en zussen of kinderen als verticale stapel in
  plaats van naast elkaar.

Zo blijft een brede rij broers en zussen hanteerbaar. Zet het uit voor de grotere kaarten met foto's.

### De kaarten kleuren <a id="coloring-the-cards"></a>

Kaarten in Generaties hebben standaard geen kleur. Het menu **Kleur** naast **Compact** kan aan de linkerrand van elke kaart een dunne gekleurde balk zetten, op **Label**, **Kenmerk** of **Filter**, dezelfde keuzes als in de waaiergrafiek (zie [Kleuren op label of kenmerk](#coloring-by-tag-or-attribute) en [Kleuren met een filter](#coloring-by-a-filter)), met een legenda boven de bediening. Als u een kaart aanwijst, ziet u waarom ze die kleur heeft. Zet het terug op **Geen** voor kaarten zonder kleur.

## Verwantschapsgrafiek <a id="relationship-chart"></a>

**Verwantschap**, de vierde keuze naast Boom, Waaier en Generaties, toont hoe twee personen aan elkaar verwant zijn: een zin zoals ‘Mary Flora is Douglas Blank's first cousin-in-law five times removed’, met daaronder de personen ertussen, getekend als stamboom.

### De twee personen kiezen <a id="picking-the-two-people"></a>

Twee vakken bovenaan bevatten de personen die worden vergeleken. Het eerste begint met uw [centrale persoon](Search-and-Filters.nl#the-home-person), het tweede met de persoon van de grafiek. Klik op een van de vakken om iemand anders te zoeken.

De zin beschrijft de tweede persoon vanuit de eerste. De wisselknop tussen de vakken draait dat om, zodat u de verwantschap van beide kanten kunt lezen.

Hier iemand kiezen verandert alleen deze grafiek; Boom, Waaier en Generaties blijven bij hun persoon. Het eerste vak houdt zijn keuze terwijl u de grafiek op iemand anders zet, zodat u één persoon met meer anderen kunt vergelijken. Het tweede vak gaat terug naar de nieuwe persoon van de grafiek.

### Vergelijken vanaf iemand in de grafiek <a id="comparing-from-someone-in-the-chart"></a>

Klik op een persoon in de grafiek voor **Als eerste persoon gebruiken** of **Als tweede persoon gebruiken**. Dat zet die persoon in dat vak en tekent de grafiek opnieuw, zodat u een verband persoon voor persoon kunt volgen zonder ze elk te zoeken.

### Namen voor verre aangetrouwde familie <a id="names-for-distant-in-laws"></a>

Heeft Gramps geen enkel woord voor iemand, bijvoorbeeld iemand die via twee huwelijken verwant is, dan noemen de zin en de kaarten die persoon vanaf de laatste die Gramps wel kon benoemen: ‘granduncle-in-law's third cousin twice removed’. Elk volgend huwelijk voegt één stap toe, dus de naam blijft kort, hoeveel generaties de lijn ook doorloopt.

### Meer dan één verband <a id="more-than-one-connection"></a>

Zijn de twee op meer dan één manier verbonden (tot vijf), dan bladeren knoppen boven de grafiek erdoorheen, elk met wat de persoon van de grafiek daardoor is. Het zoeken gebeurt in gramps-web-api en volgt ouders, kinderen, broers en zussen en huwelijken tot 15 stappen.

## Plaatsen door de tijd <a id="places-in-time"></a>

Grenzen verschuiven, plaatsen krijgen een andere naam, en een dorp kan een eeuw lang bij de ene provincie horen en daarna bij een andere. De grafiek Plaatsen door de tijd toont dat allemaal voor één plaats. Open een plaats en kies **Grafieken**.

De plaats waarvan u uitgaat staat in het midden. Daarboven staan de plaatsen waarin ze lag, helemaal tot boven, en eronder de plaatsen die erin liggen. Bij elke lijn staan de datums van dat verband, zoals ‘voor 1945’ of ‘van 1945’. Een kaart toont de naam van de plaats, de andere namen tussen haakjes, een klein kaartbeeld als de plaats coördinaten heeft, het type en de Gramps-ID.

### Eén jaar bekijken, of een paar <a id="seeing-one-year-or-a-few"></a>

De schuifregelaar boven de grafiek kiest een tijdspanne. Versleep hem, of zet **Tijdspanne selecteren** aan, en de grafiek toont de plaats zoals ze in die jaren was: de naam die ze toen had en de plaatsen waarin ze toen lag. Sleep de twee grepen uit elkaar voor een reeks jaren. Zet **Tijdspanne selecteren** uit om weer elk verband te zien, uit elke tijd. De streepjes op de schuifregelaar zijn de jaren waarin iets in de grafiek verandert, en ◀ en ▶ springen naar het vorige of volgende. Voor datums gelden dezelfde regels als voor de tijdspanne in de plaatsenhiërarchie (zie [Plaatsen zoals ze in een jaar waren](Data-Model-and-Editing.nl#places-as-they-were-in-a-year)).

### Meer of minder tonen <a id="showing-more-or-less"></a>

De ronde **+** en **−** aan de boven- en onderrand van een kaart tonen of verbergen de plaatsen erboven en eronder; de grafiek verschuift en zoomt zo nodig wat uit, zodat de plaatsen die erbij komen in beeld zijn. Een plaats met heel veel plaatsen erin toont de eerste paar tientallen; klik op de kaart ‘nog … plaatsen’ voor de rest.

Bevat een plaats veel plaatsen, dan staan die in rijen eronder, als de planken van een boekenkast, allemaal aan één lijn, zodat de grafiek niet ver buiten het scherm loopt. Een plaats in die rijen die u verder opent, of die ook in een andere plaats in de grafiek ligt, gaat uit de rijen en komt ernaast te staan.

Klik op een kaart voor een detailkaart, in dezelfde hoek als bij de andere grafieken. Die toont alle namen van de plaats, de plaatsen waarin ze lag en de plaatsen die ze bevatte, elk met datums; een link daar brengt u naar die plaats in de grafiek. Dubbelklik op een kaart, of kies **Van deze plaats de wortel maken**, om die plaats in het midden te zetten. **Openen in Plaatsen** gaat ernaartoe in Plaatsen.

Sleep om u te verplaatsen, en scrol of knijp om te zoomen. Ver uitgezoomd krimpen de kaarten tot alleen hun naam. **Afbeelding exporteren** slaat de grafiek op, zoals bij de andere grafieken (zie [Een grafiek exporteren](#exporting-a-chart)).

## Een grafiek exporteren <a id="exporting-a-chart"></a>

Elke grafiek in de weergave Grafieken (Boom, Waaier, Generaties en Verwantschap) heeft een exportpictogram (⭳) dat de grafiek opslaat als PNG, JPEG, SVG of PDF, zoals de grafiekexport van Gramps op de computer. Het venster onthoudt uw laatste keuzes.

### Generaties- en verwantschapsgrafieken <a id="generations-and-relationship-charts"></a>

Deze twee grafieken zijn vaak groter dan het scherm, dus exporteren is de makkelijkste manier om er een in zijn geheel te zien of af te drukken. Net als bij de andere grafieken staat het pictogram rechts in de rij onder de grafiek.

De afbeelding lijkt op de grafiek op het scherm: dezelfde kaarten, namen, datums, foto's en lijnen, zonder de knoppen ‘+’ en ‘−’. Zijn twee personen op meer dan één manier verbonden, dan toont de export het verband dat op het scherm staat.

### Wat er wordt geëxporteerd <a id="what-gets-exported"></a>

Standaard wordt de hele grafiek geëxporteerd, hoe ver u ook hebt
ingezoomd of verschoven op het scherm. U kunt in plaats daarvan alleen de
huidige weergave kiezen. Exports gebruiken lichte, printvriendelijke
kleuren, ook in de donkere modus.

Is een grafiek gekleurd op label of kenmerk, dan gaat de legenda mee: een rij kleuren met hun omschrijving onder de grafiek, zodat ook op papier te zien is wat de kleuren betekenen.

### Formaat en papier <a id="size-and-paper"></a>

- PNG en JPEG worden opgeslagen in een pixelformaat naar keuze.
- SVG en PDF blijven scherp op elk formaat.
- Bij PDF kiest u het papierformaat (A0–A5, B3–B5, Letter, Legal,
  Tabloid, ANSI C/D), de stand en de marge.

### Namen in andere schriften <a id="names-in-other-scripts"></a>

Namen in Latijns, Grieks of Cyrillisch schrift blijven echte, selecteerbare
tekst in de PDF. Een grafiek met namen in andere schriften (Chinees,
Arabisch, Hebreeuws, …) wordt in plaats daarvan als afbeelding met hoge
resolutie in de PDF opgeslagen.
