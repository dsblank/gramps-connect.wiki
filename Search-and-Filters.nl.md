<!-- translated-from-sha: cd5b671ae5cc -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Search-and-Filters) · [Deutsch](Search-and-Filters.de) · [Español](Search-and-Filters.es) · [Français](Search-and-Filters.fr) · [简体中文](Search-and-Filters.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Zoeken en filters

Hoe u dingen vindt in uw stamboom: gerelateerde records doorlopen, zoeken
en filters maken zonder een zoektaal te leren.

## Inzoomen zonder uw plek kwijt te raken <a id="drilling-down-without-losing-your-place"></a>

Kies een persoon (of gezin, plaats, gebeurtenis...) uit een lijst, en alles
wat erbij hoort verschijnt ernaast: gebeurtenissen, gezin, foto's,
notities en bronnen. Klik op een van die onderdelen en de eigen details
openen eronder, terwijl de lijst en uw oorspronkelijke selectie precies
blijven waar ze waren, hoe diep u ook gaat.

### Terug en Vooruit <a id="back-and-forward"></a>

De twee pijlen naast de naam Gramps Connect bovenaan elke pagina gaan
terug en vooruit door waar u bent geweest: elk record dat u koos, elke
lijst waarnaar u overschakelde, en elke kaart, tijdlijn, grafiek of
zoekpagina die u opende. Ze zijn grijs als er nergens heen te gaan is.

Ze volgen dezelfde geschiedenis als de knoppen Terug en Vooruit van de
browser zelf, dus beide werken. Het verschil is dat de Terug-pijl van de
app stopt bij de eerste pagina die u in Gramps Connect opende, in plaats
van u van de site af te sturen. In de desktop-app, die geen
browserwerkbalk heeft, zijn deze pijlen de manier om terug te gaan.

## De hele stamboom doorzoeken <a id="searching-the-whole-tree"></a>

Eén zoekvak doorzoekt elk soort record (personen, gezinnen,
gebeurtenissen, plaatsen, bronnen) tegelijk. De resultaten staan zoals bij
een zoekmachine, gerangschikt op hoe goed elk resultaat past, met een
fragment als context.

### Het menu Beeld <a id="the-view-menu"></a>

**Beeld → Alles doorzoeken** is het eerste item in het menu Beeld.
Daaronder staan de wegen terug naar records die u al kent:
**Bladwijzers**, **Bezocht** en **Wijzigingslog**.

Na een scheidingslijn komen de beelden van de hele stamboom. **Alles op
kaart** en **Alles op tijdlijn** tonen elk record, anders dan de knoppen
Kaart en Tijdlijn van één record, die alleen dat record tonen.
**Grafieken, startpersoon** opent de stamboomgrafieken op uw
[startpersoon](#the-home-person), of vraagt u iemand te kiezen als u er
geen hebt ingesteld.

Een laatste groep, na nog een scheidingslijn, opent de eigen lijsten van
de app: **Uitvoer**, **Discussies**, **Verhalen** en **Blog**, dezelfde
lijsten als in de zijbalk.

### Beste resultaten eerst <a id="best-matches-first"></a>

Het beste resultaat staat altijd bovenaan. Gramps Web API 3.25.0 heeft
veranderd hoe zoekresultaten worden gescoord, en de app leest beide
soorten score, dus de volgorde is hetzelfde welke versie uw server ook
draait.

### Zoeken in uw taal <a id="searching-in-your-language"></a>

De zoekfunctie gebruikt de taal die u voor de app hebt gekozen. De
gegevens onder elk resultaat (datums, gebeurtenistypen) staan in die
taal. Op Gramps Web API 3.25.0 of later kunt u standaardtypen ook zoeken
op hun naam in uw taal: met de app in het Nederlands vindt "Doop"
dopen.

### Als de zoekindex nog niet is opgebouwd <a id="when-the-search-index-isnt-built-yet"></a>

Zoeken in de hele stamboom heeft de zoekindex van de server nodig, die los
van de stamboom zelf wordt opgebouwd. Een server met een wachtrij voor
achtergrondtaken bouwt hem zelf op. Zonder die wachtrij blijft hij leeg
tot iemand hem opbouwt, bijvoorbeeld na de upgrade naar Gramps Web API
3.25.0, die de oude index door een nieuwe heeft vervangen.

Als de index leeg is, zegt de zoekpagina dat in plaats van gewoon niets te
vinden. Eigenaren van de stamboom en beheerders krijgen daar meteen een
knop **Zoekindex opbouwen**; zodra die klaar is, wordt de zoekopdracht
die u typte opnieuw uitgevoerd. Alle anderen krijgen te horen dat ze het
de eigenaar van de stamboom moeten vragen, die hem ook kan opbouwen via
**Extra → Zoekindex opnieuw opbouwen**. Terwijl de server de index zelf
opbouwt, zegt de pagina dat ook en vraagt u het over een paar minuten
opnieuw te proberen.

### Onlangs gewijzigde records <a id="recently-changed-records"></a>

**Beeld → Wijzigingslog** toont elk record in de stamboom met het meest
recent gewijzigde eerst, wie het ook heeft gewijzigd, gegroepeerd onder
Vandaag, Gisteren, Afgelopen 7 dagen, Afgelopen 30 dagen en Ouder. Elk
ziet eruit als een zoekresultaat, met een miniatuur en een regel detail,
en klikken opent dat record. De tabbladen bovenaan beperken de lijst tot
één soort record, zoals alleen personen of alleen plaatsen.

Drie kolommen rechts van elk record vertellen meer over de laatste
wijziging:

- **Wanneer:** de datum en tijd, en hoe lang geleden dat was.
- **Wie:** de persoon die de wijziging maakte.
- **Wat:** of het record is toegevoegd of bijgewerkt, welke velden zijn
  gewijzigd, en hoeveel wijzigingen het in totaal heeft gehad.

De kolommen Wie en Wat komen uit de wijzigingsgeschiedenis van het
record, dezelfde die de knop **Geschiedenis** toont. Een record dat voor
het laatst is gewijzigd voordat de server een geschiedenis bijhield, of
alleen vanuit Gramps Desktop, toont daar "Niet vastgelegd". In een smal
venster schuiven de kolommen onder elk record.

De pagina toont er twintig tegelijk; **Meer laden** onderaan haalt de
volgende twintig op. Discussies, verhalen en chatberichten worden
weggelaten, omdat ze hun eigen pagina's hebben. Het is de volledige
versie van de kaart **Wijzigingslog** op de startpagina, waarvan de link
**Alle wijzigingen bekijken** hem opent.

Hij leest dezelfde zoekindex als het zoeken in de hele stamboom, en toont
dus dezelfde melding en dezelfde knop **Zoekindex opbouwen** als de index
niet is opgebouwd.

### Records die u hebt bezocht <a id="records-youve-visited"></a>

**Beeld → Bezocht** toont de records die u hebt geopend, het meest
recente eerst, gegroepeerd onder Vandaag, Gisteren, Afgelopen 7 dagen,
Afgelopen 30 dagen en Ouder. Elk ziet eruit als een zoekresultaat en
toont wanneer u het voor het laatst opende en wanneer het voor het laatst
is gewijzigd. Een record opnieuw openen zet het weer bovenaan in plaats
van het twee keer te tonen. De tabbladen bovenaan beperken de lijst tot
één soort record.

Een record telt als bezocht als u het in een lijst kiest en er een seconde
op blijft staan, zodat snel door een lijst gaan met de pijltjestoetsen de
pagina niet volstopt. Een link naar een record volgen, een zoekresultaat,
of Terug en Vooruit telt ook. Het eerste record dat een lijst bij het
openen zelf selecteert, telt niet.

De lijst wordt in uw browser bewaard, niet op de server, dus hij is
alleen van u en alleen op die computer: de desktop-app en een webbrowser
houden elk hun eigen lijst bij. Hij bevat uw laatste 200 records, met een
aparte lijst voor elke stamboom en elke aangemelde persoon. Records die
zijn verwijderd sinds u ze opende, vallen uit de lijst. **Geschiedenis
wissen** bovenaan maakt hem leeg.

De kaart **Onlangs bezocht** op de startpagina toont uw laatste acht, met
**Alle bezochte bekijken** om deze pagina te openen.

### Bladwijzers <a id="bookmarks"></a>

De ster naast de naam van een record in de details markeert het als
bladwijzer; klik nogmaals om de bladwijzer weg te halen. **Beeld →
Bladwijzers** toont ze allemaal, met een sectie voor elke soort record
(personen, gezinnen, plaatsen enzovoort) in de volgorde waarin ze zijn
toegevoegd, en wanneer elk record voor het laatst is gewijzigd. De
tabbladen bovenaan tonen er één soort.

Dit zijn de eigen bladwijzers van Gramps, bewaard in de stamboom zelf,
dus iedereen die aan de stamboom werkt ziet dezelfde lijst, en Gramps
Desktop ook als het dezelfde database opent. Er een toevoegen of
verwijderen vereist toestemming om de stamboom te bewerken. Anderen zien
de ster alleen bij records die al een bladwijzer hebben, en kunnen hem
niet wijzigen. Labels kunnen geen bladwijzer krijgen, omdat Gramps daar
geen bladwijzers voor heeft.

De pagina laadt de lijst elke keer dat u hem opent opnieuw, zodat hij
bladwijzers oppikt die anderen intussen hebben toegevoegd. Een bladwijzer
waarvan het record is verwijderd, wordt niet getoond, maar blijft in de
gedeelde lijst; de regel onderaan de pagina telt hoeveel daarvan er zijn.

De kaart **Bladwijzers** op de startpagina toont de eerste acht, met
**Alle bladwijzers bekijken** om deze pagina te openen.

### Jubilea <a id="anniversaries"></a>

De kaart **Jubilea** op de startpagina toont de geboorten, huwelijken en
overlijdens waarvan dag en maand in de komende 7 dagen vallen, de
eerstvolgende eerst, met de periode die hij beslaat ("4 – 10 nov.") in de
hoek van de kaart. Elke rij toont de gebeurtenis en van wie die is, de
oorspronkelijke datum, hoeveel jaar het geleden is en hoe snel: "vandaag",
"morgen", "over 5 dagen". Klik op een rij om die persoon te openen, of
het paar bij een huwelijk.

### Recente gebeurtenissen winnen in een drukke week <a id="recent-events-win-a-busy-week"></a>

De kaart toont er acht. Als de week er meer bevat, krijgen de meest
recente gebeurtenissen de plaatsen, zodat de 14e trouwdag van een zus
wint van het overlijden van een betovergrootvader in 1890, en een datum
zonder jaar als laatste komt. Die acht staan nog steeds op volgorde van
nabijheid (op dezelfde dag de meest recente eerst), en een regel eronder
zegt hoeveel meer de week bevat.

### Eerdere en latere jubilea <a id="earlier-and-later-anniversaries"></a>

De pijlen **‹** en **›** zetten de kaart telkens een week terug of
vooruit. **‹** vanaf het begin toont de week die u net hebt gemist, met
"gisteren" of "5 dagen geleden" en de jaren die elk toen markeerde. De
pijlen gaan tot een jaar in beide richtingen.

Periodes die u al hebt gezien, komen meteen terug. Een nieuwe toont de
huidige lijst vervaagd, met een kleine laadindicator bij de pijlen, tot
hij binnen is.

### Alleen levenden <a id="only-living"></a>

Vink **Alleen levenden** onder de titel van de kaart aan om iedereen die
is overleden weg te laten. Overlijdens verdwijnen, een geboorte verschijnt
alleen als die persoon leeft, en een huwelijk alleen als beide partners
leven. Een gebeurtenis die aan niemand is gekoppeld, wordt ook
weggelaten.

Iemand telt als overleden als er een overlijden voor is vastgelegd (een
begrafenis of crematie telt ook), of als die langer geleden is geboren dan
de **Leeftijdsgrens voor levenden** van de stamboom, 110 jaar tenzij
gewijzigd in [Voorkeuren](Administration-and-Settings.nl#living-age-limit).
Een doop vervangt een ontbrekende geboorte. Iemand zonder vastgelegd
overlijden en zonder geboortejaar telt als levend.

Dezelfde grens geldt voor de gebeurtenis zelf: een huwelijk van langer
geleden dan de leeftijdsgrens voor levenden wordt weggelaten, ook als van
geen van beide partners geboorte of overlijden is vastgelegd, omdat ze
niet allebei nog kunnen leven.

Het vakje wordt in deze browser onthouden. Als het is aangevinkt, kan de
kaart "…en misschien meer" zeggen in plaats van een exact aantal, omdat
hij stopt met controleren zodra hij er acht heeft.

### Welke datums tellen <a id="which-dates-count"></a>

Alleen exacte datums tellen. Een datum gemarkeerd als omstreeks, voor, na
of geschat, een bereik of periode, een datum zonder dag of maand, of een
in een andere kalender dan de gregoriaanse wordt weggelaten. Een datum
met dag en maand maar zonder jaar telt mee, alleen zonder het aantal
jaren.

De kaart omvat iedereen in de stamboom, levend of niet. Privégebeurtenissen
zijn alleen zichtbaar voor wie privérecords mag zien.

De kaart laadt los van de rest van de startpagina en toont "Jubilea
zoeken…" tot de lijst er is, zodat de andere kaarten er niet op wachten.
Bij een zeer grote stamboom kan dat enkele seconden duren voor iemand die
als gast is aangemeld.

## Eén lijst doorzoeken <a id="searching-one-list"></a>

Elke lijst heeft ook een eigen zoekvak.

### Gewoon zoeken op tekst <a id="plain-text-search"></a>

Standaard doet het vak een snelle zoekopdracht op gewone tekst in de
gebruikelijke velden van dat soort record.

### Zoeken met GOQL <a id="goql-search"></a>

Een selectievakje naast het vak zet het om naar [GOQL](GOQL.nl), een kleine
zoektaal voor veel preciezere vragen: iedereen met een bepaalde achternaam
die vóór een bepaald jaar op een bepaalde plaats is geboren, bijvoorbeeld,
of elk gezin waarin de moeder vóór de vader overleed.

### Uw selectie blijft staan <a id="your-selection-stays-put"></a>

Een nieuwe zoekopdracht typen, die wissen, een filter toepassen of op een
kolomkop klikken om te sorteren: het record dat u had geselecteerd blijft
geselecteerd, zolang het nog in de resultaten staat. Zo niet, dan gaat de
selectie naar de eerste rij van wat nu wordt getoond.

## Filters

Een knop **Filters** naast de titel van elke hoofdlijst (Personen,
Gezinnen, Gebeurtenissen, Plaatsen, Bewaarplaatsen, Bronnen, Citaten,
Media, Notities; elke lijst behalve Labels) opent een venster om een
opgeslagen filter te kiezen of een eigen filter te maken.

![Een filter op de lijst Personen maken uit twee regels, ‘Females’ en ‘People with media’: toegepast brengt het de lijst terug tot 34 personen en de kop noemt het filter; na wissen is de hele lijst terug](images/filters.gif)

### Een opgeslagen filter kiezen <a id="picking-a-saved-filter"></a>

**Een opgeslagen filter laden…** laadt een benoemd filter dat u eerder
hebt opgeslagen. De lege eerste optie begint opnieuw.

De rest van het venster zit achter een ingeklapte schakelaar **▸ Opties
bewerken**, zodat een opgeslagen filter kiezen en op Toepassen drukken
twee klikken kost, met de volledige editor één klik verder.

### Een filter maken <a id="building-a-filter"></a>

Als u **Opties bewerken** opent, verschijnen de knop **Aangepaste
regels** en, onder een klein kopje "Filterbouwer", een regeleditor.

#### Ingebouwde regels <a id="built-in-rules"></a>

**+ Regel toevoegen** opent een doorzoekbare lijst met alledaagse
regels, gegroepeerd per categorie; klik op een regel om hem toe te
voegen. Als het filter leeg is, staat
de lijst al open, zodat één regel toepassen geen extra klik kost.
Voorbeelden:

- Vrouwen / Mannen
- geen geboortedatum vastgelegd
- ontbrekende ouders
- heeft media
- getagd met een naam die u typt (elk label in de stamboom)
- geboren of overleden tussen twee datums die u typt (elke datum die
  Gramps begrijpt, niet alleen een jaartal)

Er zijn er nog tientallen meer, overeenkomend met de regels voor
aangepaste filters van de desktop-app. De ingebouwde lijst dekt nu
Personen en Gezinnen, net als de eigen regelset van de desktop-app. Elke
andere lijst krijgt toch het volledige venster, met eigen regels en
filters opslaan en laden, alleen met een lege ingebouwde lijst om mee te
beginnen.

#### Regels combineren: EN, OF en NIET <a id="combining-rules-and-or-and-not"></a>

Combineer meerdere regels met EN of OF, en nest een regelgroep in een
andere om beide te mengen. Keer elke afzonderlijke regel of hele groep om
met een eigen selectievakje. Anders dan in de desktop-app hoeft u geen
apart "niet"-filter te maken.

Onder de motorkap bouwt het venster dezelfde GOQL die de GOQL-modus van
het zoekvak gebruikt, eronder alleen-lezen getoond, binnen Opties
bewerken.

### Een opgeslagen filter wijzigen <a id="changing-a-saved-filter"></a>

Om een opgeslagen filter te wijzigen, laadt u het en bewerkt u de regels
in Opties bewerken. Terwijl u dat doet, verschijnt een melding
"Niet-opgeslagen wijzigingen" naast de keuzelijst.

Overschakelen naar een ander opgeslagen filter (of terug naar leeg)
terwijl die melding wordt getoond, vraagt eerst om bevestiging, zodat een
bewerking in uitvoering nooit verloren gaat doordat u iets anders kiest in
de keuzelijst.

### Een filter opslaan <a id="saving-a-filter"></a>

- **Opslaan** (actief zodra u iets hebt gewijzigd) slaat uw wijzigingen op
  in het geladen filter.
- **Kopiëren…** laat het origineel ongemoeid en maakt een apart filter,
  voorlopig "naam van dat filter (kopie)" genoemd.
- **Opslaan…** (als er niets is geladen) geeft een nieuw filter voor het
  eerst een naam.

Kopiëren en Opslaan weigeren een naam die al door een ander opgeslagen
filter in dezelfde lijst wordt gebruikt, direct in het naamvenster, zodat
een tweede filter het eerste niet kan verbergen.

### Een filter verwijderen <a id="deleting-a-filter"></a>

**Verwijderen** verwijdert het geladen opgeslagen filter en maakt de
Filterbouwer leeg. De knop staat in de knoppenrij onderaan, naast Wissen,
Opslaan en Toepassen, en is uitgeschakeld als er niets is geladen ("Nieuw
filter").

### Sluiten zonder opslaan <a id="closing-without-saving"></a>

Er is geen knop Annuleren. Het venster schrijft niets tot u op Toepassen,
Opslaan of Kopiëren klikt, dus het op een andere manier sluiten (de × of
ernaast klikken) annuleert al.

### Aangepaste regels <a id="custom-rules"></a>

Hebt u een regel nodig die niet in de ingebouwde lijst staat? **Aangepaste
regels**, binnen Opties bewerken, opent een kleine beheerder waarin u een
ruw GOQL-fragment een naam geeft en opslaat. Dat is de enige plek in
Filters die ruwe zoektekst accepteert. Een omcirkelde "i" ernaast opent
dezelfde GOQL-syntaxisuitleg die het zoekvak gebruikt.

Het fragment wordt tijdens het typen op de achtergrond op uw stamboom
uitgevoerd, zodat **Aanmaken** en **Opslaan** pas actief worden als het
geldig is. Een typfout wordt meteen gevonden, niet pas de volgende keer
dat de regel wordt gebruikt.

Bewerk of verwijder elke regel die u hebt gemaakt. Elke regel verschijnt
daarna als gewone, herbruikbare regel in **+ Regel toevoegen**.

#### Regels met parameters <a id="rules-with-parameters"></a>

Een aangepaste regel kan eigen benoemde, getypeerde parameters hebben,
zoals de ingebouwde label- en datumregels. Voeg een of meer parameters
toe (Tekst of Geheel getal) en verwijs naar elk als `{name}` in de GOQL.
Na het opslaan toont de regel een invulveld in **+ Regel toevoegen**.

### Het actieve filter zien <a id="seeing-the-active-filter"></a>

Zodra een filter actief is, toont de kop van de lijst een samenvatting in
gewone taal naast de knop Filters en de wisknop (×), bijvoorbeeld "Vrouwen
EN NIET (Weduwe OF Gescheiden)", zodat u ziet wat er is toegepast zonder
het venster te openen.

### Alles bewerken wat een filter vindt <a id="acting-on-everything-a-filter-finds"></a>

Om elk record dat een filter of zoekopdracht vindt te verwijderen of te
labelen, drukt u op Ctrl/Cmd+A in de lijst om ze allemaal te selecteren,
en gebruikt u daarna Verwijderen of Label. Zie
[Alles selecteren wat een lijst toont](Data-Model-and-Editing.nl#selecting-everything-a-list-shows).

## De startpersoon <a id="the-home-person"></a>

Stel een bepaalde persoon in als uw eigen ijkpunt in de stamboom. De
startpagina en sommige add-ons uit de community bouwen erop voort.

Als u de lijst Personen voor het eerst in een sessie opent, is de
startpersoon geselecteerd in plaats van de eerste rij, tenzij u al met een
bepaalde gekozen persoon aankwam.
