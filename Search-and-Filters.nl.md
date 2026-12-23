<!-- translated-from-sha: 023687ce4570 -->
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

### Wat het onderste paneel biedt <a id="what-the-lower-pane-offers"></a>

Het onderste paneel toont een record waar u via een link bent gekomen, dus het heeft geen knop **Toevoegen**. Gebruik om een nieuwe persoon, gezin, gebeurtenis of ander record toe te voegen de toevoegknop in het bovenste paneel of het menu **Toevoegen**. **Bewerken**, **Verwijderen** en de andere knoppen van het record zijn er wel.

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

### Links noemen hun stamboom <a id="links-name-their-tree"></a>

Het adres van elke pagina bevat de stamboom waar ze bij hoort, als `#/t/<tree ID>/` voor de rest van het adres. Een link die u kopieert en iemand stuurt verwijst naar die stamboom, niet naar de stamboom waarbij de lezer toevallig is aangemeld. Oudere links zonder stamboom werken nog: ze openen in uw huidige stamboom, die dan aan het adres wordt toegevoegd.

Opent u een link uit een andere stamboom, dan volgt Gramps Connect die niet, want de records ervan bestaan niet in de stamboom waarbij u bent aangemeld. Een melding zegt dan dat de link voor een andere stamboom is. Een sitebeheerder ziet ook de naam van die stamboom. **Hier blijven** sluit de melding. **Bij die stamboom aanmelden** meldt u af en bewaart de link, zodat die opent zodra u zich aanmeldt met een account voor die stamboom.

## De hele stamboom doorzoeken <a id="searching-the-whole-tree"></a>

Eén zoekvak doorzoekt elk soort record (personen, gezinnen,
gebeurtenissen, plaatsen, bronnen) tegelijk. De resultaten staan zoals bij
een zoekmachine, gerangschikt op hoe goed elk resultaat past, met een
fragment als context.

### Het zoekvak bovenaan <a id="the-search-box-at-the-top"></a>

Rechtsboven op elke pagina staat een vak **Overal zoeken**. Typ wat u zoekt en druk op Enter om te zien wat in de hele stamboom overeenkomt. Het is dezelfde zoekopdracht als **Beeld > Overal zoeken**, en het is verborgen op die pagina, die haar eigen vak heeft.

In een smal venster staat het vak er niet; gebruik daar **Beeld > Overal zoeken**.

### Het menu Beeld <a id="the-view-menu"></a>

**Beeld → Overal zoeken** is het eerste item in het menu Beeld.
Daaronder staan de wegen terug naar records die u al kent:
**Bladwijzers**, **Bezocht** en **Wijzigingslog**.

Na een scheidingslijn komen de beelden van de hele stamboom. **Alles op de kaart** en **Alles op de tijdlijn** tonen elk record, anders dan de knoppen Landkaart en Tijdlijn van één record, die alleen dat record tonen.
**Grafieken, centrale persoon** opent de stamboomgrafieken op uw
[centrale persoon](#the-home-person), of vraagt u iemand te kiezen als u er
geen hebt ingesteld.

Een laatste groep, na nog een scheidingslijn, opent de eigen lijsten van
de app: **Uitvoer**, **Discussies**, **Verhalen** en **Blog**, dezelfde
lijsten als in de zijbalk.

### Zoeken in uw taal <a id="searching-in-your-language"></a>

De zoekfunctie gebruikt de taal die u voor de app hebt gekozen. De
gegevens onder elk resultaat (datums, gebeurtenistypen) staan in die
taal. Op Gramps Web API 3.25.0 of later kunt u standaardtypen ook zoeken
op hun naam in uw taal: met de app in het Nederlands vindt ‘Doop’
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

### Als de meeste records in de zoekindex ontbreken <a id="when-the-search-index-is-missing-most-records"></a>

Een index kan ook maar voor een deel gevuld zijn. Elk record dat u in Gramps Connect opslaat komt in de index, ook als die nooit is opgebouwd. Een stamboom met een niet-opgebouwde index kan dus toch een paar records bevatten, zoals een dossier dat u op het bewijsbord opsloeg. Zoeken vindt dan die paar records en mist al het andere.

Bevat de index minder dan de helft van de records van de stamboom, dan zegt een melding op de zoekpagina dat. Eigenaren en beheerders van de stamboom krijgen daar meteen een knop **Zoekindex opnieuw opbouwen**; ieder ander wordt naar de eigenaar verwezen. Het vak **Aan het bord toevoegen** van het bord en **Beeld > Wijzigingslog** tonen dezelfde melding.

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
alleen vanuit Gramps op de computer, toont daar ‘Niet vastgelegd’. In een smal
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
**Alles wat is bezocht bekijken** om deze pagina te openen.

De lijst hierboven is het tabblad **Records**. Het tabblad **Activiteit** ernaast, boven aan de pagina, toont in plaats daarvan uw onderzoek stap voor stap.

### Uw onderzoeksactiviteit <a id="your-research-activity"></a>

**Beeld > Bezocht > Activiteit** toont elke stap van uw onderzoek in de volgorde waarin u die zette, de nieuwste eerst: de records die u opent, de lijsten, kaarten, tijdlijnen en grafieken die u bekijkt, zoekopdrachten in een lijst of in Overal zoeken, filters die u toepast, de sites die u vanuit Externe zoekopdracht opent, het venster Verwantschap, verslagen, Gramplets, en uw eigen bewerkingen. Anders dan op het tabblad Records staat een record dat u drie keer opent er drie keer in.

Stappen zijn gegroepeerd in sessies. Een pauze van een half uur of meer begint een nieuwe. De kop van elke sessie toont de dag, de begin- en eindtijd, hoe lang ze duurde en hoeveel stappen ze had. Elke stap toont hoe laat u die zette, en rechts ongeveer hoe lang u eraan besteedde: de tijd tot uw volgende stap. Tijd waarin het tabblad van de app op de achtergrond stond telt niet mee.

Klik op een stap om ernaar terug te gaan. Een record of grafiek opent weer, een zoekopdracht wordt met dezelfde woorden herhaald, een filter opnieuw toegepast, en een externe site opent weer met dezelfde zoekopdracht. Verslagen en Gramplets staan erbij, maar kunnen niet van hieruit worden herhaald. Een record dat inmiddels is verwijderd toont ‘(verwijderd)’.

Meer records van dezelfde soort die u na elkaar opende worden samengevouwen tot één regel, bijvoorbeeld voor 5 personen, en meer bewerkingen van één record tot één regel met het aantal wijzigingen. Klik op de regel om elke stap te zien.

Uw stappen worden alleen in deze browser bewaard, net als het tabblad Records, met een aparte lijst per stamboom en per aangemelde persoon. De laatste 3000 stappen blijven staan. Uw bewerkingen zijn anders: die komen uit de eigen wijzigingsgeschiedenis van de stamboom, dus bewerkingen die u op een andere computer deed staan hier ook. Iemand met de rol Gast ziet geen bewerkingen. **Activiteit wissen** leegt de lijst met stappen, maar laat uw bewerkingen in de geschiedenis van de stamboom.

De kaart **Recente activiteit** op de Startpagina toont uw laatste acht stappen, elk met hoe lang geleden. Geopende records staan er niet bij, want die toont de kaart **Onlangs bezocht** al. Klik op een stap om ernaar terug te gaan, net als op deze pagina. **Alle activiteit bekijken** opent het tabblad Activiteit.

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
eerstvolgende eerst, met de periode die hij beslaat (‘4 – 10 nov.’) in de
hoek van de kaart. Elke rij toont de gebeurtenis en van wie die is, de
oorspronkelijke datum, hoeveel jaar het geleden is en hoe snel: ‘vandaag’,
‘morgen’, ‘over 5 dagen’. Klik op een rij om die persoon te openen, of
het paar bij een huwelijk.

### Eerdere en latere jubilea <a id="earlier-and-later-anniversaries"></a>

De pijlen **‹** en **›** zetten de kaart telkens een week terug of
vooruit. **‹** vanaf het begin toont de week die u net hebt gemist, met
‘gisteren’ of ‘5 dagen geleden’ en de jaren die elk toen markeerde. De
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
kaart ‘…en misschien meer’ zeggen in plaats van een exact aantal, omdat
hij stopt met controleren zodra hij er acht heeft.

### Welke datums tellen <a id="which-dates-count"></a>

Alleen exacte datums tellen. Een datum gemarkeerd als omstreeks, voor, na
of geschat, een bereik of periode, een datum zonder dag of maand, of een
in een andere kalender dan de gregoriaanse wordt weggelaten. Een datum
met dag en maand maar zonder jaar telt mee, alleen zonder het aantal
jaren.

De kaart omvat iedereen in de stamboom, levend of niet. Privégebeurtenissen
zijn alleen zichtbaar voor wie privérecords mag zien.

De kaart laadt los van de rest van de startpagina en toont ‘Jubilea
zoeken…’ tot de lijst er is, zodat de andere kaarten er niet op wachten.
Bij een zeer grote stamboom kan dat enkele seconden duren voor iemand die
als gast is aangemeld.

## Eén lijst doorzoeken <a id="searching-one-list"></a>

Elke lijst heeft ook een eigen zoekvak.

### Gewoon zoeken op tekst <a id="plain-text-search"></a>

Standaard doet het vak een snelle zoekopdracht op gewone tekst in de
gebruikelijke velden van dat soort record.

In de lijst Personen vindt een woord ook de groep van een achternaam, dus zoeken naar ‘Smith’ vindt een Smyth die bij Smith is gegroepeerd. Zie [Achternaamgroepen](Administration-and-Settings.nl#surname-groups).

In de lijst Gebeurtenissen vindt een woord de plaats van de gebeurtenis op haar titel of op haar eigen naam. Stambomen die in Gramps de automatische plaatsopmaak gebruiken laten plaatstitels leeg, dus daar wordt ze op naam gevonden, net als in de lijst Plaatsen. Alleen de eigen naam van de plaats telt: zoeken naar een staat vindt geen gebeurtenissen in de steden van die staat.

### Zoeken op type <a id="searching-by-type"></a>

In lijsten waarvan de records een type hebben, zoekt het vak ook op de naam van het type: Gebeurtenissen (volkstelling, geboorte), Plaatsen (stad, county), Gezinnen (gehuwd, geregistreerd partnerschap), Opslagplaatsen (bibliotheek, archief), Notities (onderzoek, transcriptie) en Media (afbeelding, document, Gramplet, kaartbestand). ‘Volkstelling’ typen in de lijst Gebeurtenissen vindt elke volkstelling, en ook elke gebeurtenis waarvan de beschrijving of plaats het woord noemt.

Het type moet in hele woorden worden genoemd, in het Engels of in de taal die de app toont: ‘marriage’ vindt huwelijken, huwelijksafkondigingen en de andere huwelijkstypen, en ‘service’ vindt Military Service, maar ‘mar’ vindt geen type. Zo brengt zoeken naar een naam, zoals Margaret, niet ook elk gehuwd gezin mee.

Een eigen type (een dat u in Gramps typte in plaats van uit de lijst te kiezen, zoals ‘Tax list’) wordt gevonden als u de hele naam typt, met welke hoofdletters ook.

In de lijst Media zijn de typen die van de kolom Type, dus ‘afbeelding’ vindt afbeeldingen en ‘gramplet’ vindt Gramplets.

### Zoeken met GOQL <a id="goql-search"></a>

Een selectievakje naast het vak zet het om naar [GOQL](GOQL.nl), een kleine
zoektaal voor veel preciezere vragen: iedereen met een bepaalde achternaam
die vóór een bepaald jaar op een bepaalde plaats is geboren, bijvoorbeeld,
of elk gezin waarin de moeder vóór de vader overleed.

### De naam van een kolom gebruiken in GOQL <a id="using-a-columns-name-in-goql"></a>

In plaats van de GOQL achter een kolom uit te schrijven kunt u de kolom tussen backticks noemen. Bij Gezinnen vindt `` "Fred" in `Father` `` elk gezin waarvan de naam van de vader ‘Fred’ bevat. Bij Personen, met een kolom met de titel ‘Grandchildren’, vindt `` `Grandchildren` > 5 `` personen met meer dan vijf. Hoofdletters maken bij namen niet uit.

Elke kolom van de lijst werkt: de ingebouwde (`Father`, `Birth`, `Gramps ID`), de gedeelde kolommen van de stamboom, ook als uw lijst ze niet toont, en kolommen die in deze browser worden bewaard. Vlak voor het zoeken wordt elke naam vervangen door de GOQL van die kolom, dus een zoekopdracht gebruikt altijd de kolom zoals die nu is. Is de kolom een gewoon pad, dan kunt u vandaar verder: `` `Birth`.sortval `` is `birth.date.sortval`.

Een naam die bij geen kolom hoort stopt het zoeken, met welke het is. Aanvullen met Tab biedt de kolomnamen van de lijst overal waar een veld kan staan, en na een backtick alleen kolomnamen.

### De centrale persoon, het centrale gezin en bladwijzers in GOQL <a id="the-home-person-home-family-and-bookmarks-in-goql"></a>

Een zoekopdracht kan de centrale persoon, het [centrale gezin](#the-home-family) en uw bladwijzers noemen in plaats van handles op te sommen: `handle == Env.HOME_PERSON` vindt de centrale persoon, bij Gezinnen vindt `handle == Env.HOME_FAMILY` het centrale gezin, en `handle in Env.BOOKMARKED_PEOPLE` vindt de personen met een bladwijzer. Er is één naam voor elke soort bladwijzer: `Env.BOOKMARKED_FAMILIES`, `Env.BOOKMARKED_EVENTS`, `Env.BOOKMARKED_PLACES`, `Env.BOOKMARKED_SOURCES`, `Env.BOOKMARKED_CITATIONS`, `Env.BOOKMARKED_REPOSITORIES`, `Env.BOOKMARKED_MEDIA` en `Env.BOOKMARKED_NOTES`.

Ze worden bij elke zoekopdracht opnieuw ingevuld, dus een opgeslagen filter of lijstkolom die ze gebruikt volgt uw bladwijzers als die veranderen. Ze werken ook in de familiefuncties: `handle in ancestors(handle=Env.BOOKMARKED_PEOPLE)` vindt de voorouders van iedereen met een bladwijzer. Is er geen centrale persoon ingesteld, dan stopt een zoekopdracht met `Env.HOME_PERSON` en zegt ze dat, en hetzelfde geldt voor `Env.HOME_FAMILY` zonder centraal gezin.

Aanvullen met Tab biedt deze namen na `Env.`, en biedt `Env` na `handle in` en overal waar een waarde een record moet zijn.

### Aanvullen met Tab in GOQL <a id="tab-completion-in-goql-search"></a>

In de GOQL-modus eindigt de hint in het lege vak met ‘<Tab> om aan te vullen’, als geheugensteun. Druk op Tab om het woord dat u typt af te maken. Past er maar één woord, dan wordt het ingevuld. Passen er meer, dan vult het vak het deel in dat ze delen en toont het ze in een lijst. Typ verder om die te beperken, ga er met de pijltoetsen doorheen, en druk op Tab of Enter om er een te kiezen. Escape sluit de lijst.

De suggesties passen bij waar u in de expressie bent. Aan het begin, of na `and`, `or`, `not` of `(`, krijgt u velden en functies. Na een veld krijgt u wat erop kan volgen: `==`, `<`, `in`, `and`, enzovoort. Na `==` of een andere vergelijking krijgt u waarden: velden, `None`, `True`, `Date(...)` en benoemde waarden zoals `Person.MALE`. Een half getypte `<` biedt `<` en `<=`.

Binnen een functie krijgt u alleen wat dat argument kan zijn. `Date(` biedt alleen `"`, omdat een datum altijd tussen aanhalingstekens staat. `like(` en `regex(` bieden velden, en na de komma `"` voor het patroon. `len(` biedt `[` om een lijstcomprehensie te beginnen, en de lijsten die een record heeft. Na `for e in` krijgt u wat een voor een kan worden doorlopen, zoals `events`, `children` of `alternate_names`. Na `gender in` krijgt u `[` om een lijst met waarden te beginnen. Na een lijstveld gevolgd door `[`, zoals `address_list[`, krijgt u `0` voor het eerste item; wat geen lijst is biedt daar niets.

Is het woord dat u typte al compleet maar volgt er altijd iets op, dan voegt Tab dat voor u toe en toont het wat daarna kan komen:

- een `.` na een record, een object of een groep benoemde waarden: `primary_name.date` + Tab wordt `primary_name.date.` met de velden van de datum in een lijst.
- een `[` na een lijst: `address_list` + Tab wordt `address_list[`.
- een `(` na een functie: `any` + Tab wordt `any(`.
- een spatie na `and`, `or`, `not`, `in`, `is` of een vergelijking zoals `==`.

`Date` na `==` kan `Date(` zijn (een datum die u uitschrijft) of `Date.` (een benoemde waarde zoals `Date.MOD_ABOUT`), dus beide staan in de lijst.

### Waarden die bij het veld passen <a id="values-that-fit-the-field"></a>

Sommige velden bewaren een code in plaats van tekst: het geslacht van een persoon, de betrouwbaarheid van een citaat, de bepaling of kwaliteit van een datum. Na `==` (of binnen `in [...]`) bij zo'n veld biedt Tab alleen de bijbehorende groep benoemde waarden. `gender == ` + Tab wordt `gender == Person.` en toont de geslachten (`MALE`, `FEMALE`, ...). `birth.date.modifier == ` + Tab wordt `Date.` met alleen de bepalingen (`MOD_ABOUT`, `MOD_BEFORE`, ...), niet de andere benoemde waarden van de datum.

Tekstvelden en ja/nee-velden werken net zo. Na `surname == ` (of een ander tekstveld) voegt Tab het openende `"` toe, omdat tekst bijna altijd met iets tussen aanhalingstekens wordt vergeleken. Typ eerst een letter als u met een ander veld wilt vergelijken (`father.surname == mother.su`). Na `private == ` biedt Tab `True` en `False`.

Een type kan ook met zijn naam worden vergeleken (zie [Een type met zijn naam vergelijken](GOQL.nl#comparing-a-type-with-its-name)). Na `type == ` of `type in [` biedt Tab het openende `"`, en binnen de aanhalingstekens toont het de namen van dat type die passen bij wat u typte, met welke hoofdletters ook: `type == "cen` + Tab wordt `type == "Census"`. Het sluitende aanhalingsteken wordt toegevoegd als het er nog niet staat. Dit werkt voor elk veld met een type: `birth.type`, `primary_name.type`, of `c.frel` binnen `any(... for c in child_ref_list)`.

Binnen `any(...)` is het type van de variabele pas bekend als het deel `for e in events` is getypt.

Het aanvullen weet wat er na een punt komt. Na `birth.` biedt het de velden van de gebeurtenis, na `primary_name.surname_list[0].` de velden van een achternaam, en na `Person.` of `EventType.` de benoemde waarden (`MALE`, `BIRTH`, ...). Binnen `any(e.date.sortval > 0 for e in events)` biedt `e.` de velden van een gebeurtenis zodra het deel `for e in events` is getypt. Elke suggestie zegt wat het is: het type van een veld, waar een relatie heen leidt (`→ Event`), of wat een lijst bevat (`[Event]`).

Afgezien van de namen van een type wordt binnen tekst tussen aanhalingstekens niets voorgesteld. In de GOQL-modus blijft Tab altijd in het vak, ook als er niets aan te vullen is; gebruik Shift+Tab om eruit te gaan. Gewoon zoeken op tekst gebruikt geen aanvulling, dus daar werkt Tab normaal.

### ancestors() en descendants() aanvullen <a id="completing-ancestors-and-descendants"></a>

`ancestors(...)` en `descendants(...)` vinden in een zoekopdracht de hele lijn van een persoon: `handle in ancestors(gramps_id='I0001')` in de lijst Personen toont iedereen boven die persoon, en in de lijst Gezinnen toont `father in descendants(gramps_id='I0001')` de gezinnen waarvan een afstammeling de vader is. Het aanvullen met Tab kent ze. Na `in` biedt Tab ze naast `[` overal waar het woord voor `in` voor een persoon staat: `handle` in de lijst Personen, of `father`, `mother` of `parent_families[0].father`.

Binnen de haakjes biedt Tab eerst de twee manieren om de beginpersoon te noemen, `gramps_id=` en `handle=`, en dan de instellingen die u nog niet hebt gegeven: `generations=` (hoe ver; weggelaten zijn het alle generaties), `min_generations=` (de dichtstbijzijnde generatie die blijft, dus `min_generations=2` begint bij de grootouders) en `blood_only=` (volg alleen verbanden door geboorte, niet door adoptie of stief- en pleegouders). `descendants(...)` heeft ook `with_spouses=`, dat de echtgenoten en partners toevoegt van iedereen die wordt gevonden. Na `blood_only=` of `with_spouses=` biedt Tab `True` en `False`.

Nog twee functies gaan één stap: `spouses_of(...)`, iedereen die met de persoon een gezin vormt, en `siblings_of(...)`, de andere kinderen van de gezinnen van de persoon. `siblings_of(..., half=True)` voegt de kinderen toe die maar één ouder delen; ook na `half=` biedt Tab `True` en `False`. Hun namen eindigen op `_of` omdat `siblings` alleen al de lijst met broers en zussen van elke persoon is, zoals in `len(siblings) > 3`.

Alle vier kunnen van meer personen tegelijk uitgaan. Zet hun ID's tussen vierkante haken: `handle in descendants(gramps_id=['I0001', 'I0002'])` toont iedereen die van een van beiden afstamt. Na `gramps_id=` biedt Tab zowel `[` als `'`. Eén zoekopdracht kan van maximaal 1000 personen uitgaan. Dit is sneller dan per persoon een zoekopdracht met `or` ertussen, omdat de familie die ze delen maar één keer wordt opgezocht.

Een koppeling als `father` of `birth` kan ook op zichzelf worden gebruikt, als de handle van dat record, dus `father` + Tab toont zowel `father` als `father.`.

### enclosed_by() en encloses() aanvullen <a id="completing-enclosed_by-and-encloses"></a>

`enclosed_by(...)` en `encloses(...)` doen hetzelfde voor plaatsen. `enclosed_by(gramps_id='P0042')` is elke plaats binnen P0042, hoe diep ook (de steden van een county, en de dorpen in die steden), en `encloses(...)` is elke plaats eromheen (de county, de staat en het land). In de lijst Gebeurtenissen vindt `place in enclosed_by(gramps_id='P0042')` elke gebeurtenis ergens in die county, en in de lijst Personen vindt `birth.place in enclosed_by(gramps_id='P0042')` iedereen die er is geboren.

Na `in` biedt Tab ze naast `[` overal waar het woord voor `in` voor een plaats staat: `handle` in de lijst Plaatsen, `place` in de lijst Gebeurtenissen, of `birth.place` in de lijst Personen. Binnen de haakjes biedt Tab `gramps_id=` en `handle=`; andere instellingen zijn er niet.

Een plaats heeft ook een veld `enclosed_by`: de ene plaats direct erboven, zoals in `enclosed_by.title == 'Cook County'`. Alleen getypt vult Tab nog steeds dat veld aan. Met de haakjes is het de zoekopdracht naar elke plaats erbinnen. Laat u de haakjes na `in` weg (`handle in enclosed_by`), dan zegt de zoekopdracht dat u ze moet toevoegen.

### Aanvullen bij lussen binnen lussen <a id="completion-for-loops-inside-loops"></a>

Na `for x in` volgt Tab ook een pad naar een lijst, niet alleen de lijsten die een record zelf heeft. In de lijst Gezinnen biedt `for s in father.` wat vanaf de vader naar een lijst leidt, en `father.primary_name.` biedt dan `surname_list`. `[` wordt ook geboden, omdat een lus over een lijstcomprehensie kan gaan: `any(s.given_name == "Ann" for s in [c for c in children if ...])`.

Volgt de ene lus op de andere, dan gaat de tweede over iets van de eerste. In `any(... for f in parent_families for c in f.` biedt Tab alleen de lijsten van `f`, zoals `children`, en daarna biedt `c.` de velden van een persoon.

Tab stelt alleen de lusvariabele voor die u op die plek kunt gebruiken. In het deel voor `for` is dat de variabele van de laatste lus. Binnen een `if` is het de variabele van de `for` er direct voor. Buiten elke lus wordt geen lusvariabele voorgesteld.

`backlinks[` biedt `"`, en binnen de aanhalingstekens toont het de soorten records: `backlinks["Pe` + Tab wordt `backlinks["Person"]`.

### Aanvullen voor de personen van een gebeurtenis en het gezin van een kind <a id="completion-for-an-events-people-and-a-childs-family"></a>

In de lijst Gebeurtenissen is `event_refs` de personen en gezinnen waar een gebeurtenis bij hoort, elk met een rol. Na `for r in event_refs` biedt `r.` de rol en de andere velden van de koppeling, plus `referrer`, de persoon of het gezin zelf. Na `r.referrer.` toont Tab wat een persoon of een gezin heeft (`primary_name`, `birth`, `father`, `children[`, ...), en de volgende punt volgt het van de twee waar de naam bij hoort: `r.referrer.primary_name.` biedt de velden van een naam.

Ook hier passen de waarden. `r.role == "` toont de rollen (`Primary`, `Witness`, `Family`, ...), en `r.referrer.gender == ` biedt `Person.`. In de lijst Personen werkt `child_refs` net zo, en daar is `c.referrer.` het gezin waarin de persoon kind is.

Een lus over één type item wordt ook aangevuld: na `for a in attribute_list['Occupation']` biedt `a.` de velden van een kenmerk, en `for r in event_refs['Primary']` biedt wat `event_refs` biedt.

`backlinks['Person']` is de personen die naar een record verwijzen (een notitie, een bron, een gebeurtenis, ...), en elke andere soort record werkt tussen de haken net zo. Na `for p in backlinks['Person']` biedt `p.` de velden van een persoon, en `backlinks['Person'].`, dat er een van leest, ook.

## De kolommen van een lijst <a id="a-lists-columns"></a>

Het tandwiel helemaal rechts in de titelrij van een lijst opent haar venster Kolommen. Welke kolommen een lijst toont, hun volgorde en welke verborgen zijn wordt in deze browser bewaard, apart voor elke stamboom en elke lijst, dus de lijsten van anderen blijven zoals ze waren. De kolommen die u toevoegt worden met de stamboom gedeeld (zie [Kolommen die met de stamboom worden gedeeld](#columns-shared-with-the-tree)).

### Kolommen ordenen en verbergen <a id="reordering-and-hiding-columns"></a>

Het venster toont elke kolom van de lijst, ingebouwd en eigen, in de volgorde waarin de lijst ze toont. Elke rij toont de naam van de kolom en hoe een klik op haar kop de lijst sorteert (‘Sorteert op Geboorte, dan Naam’).

Sleep de greep van een kolom om haar te verplaatsen, en vink haar uit om haar te verbergen. Er moet minstens één kolom zichtbaar blijven. De kolom verbergen waarop de lijst is gesorteerd houdt die volgorde; u kunt alleen niet op haar kop klikken tot u haar weer toont.

Ordenen en verbergen gelden zodra u opslaat, zonder dat er iets opnieuw wordt geladen.

### De details van een kolom <a id="a-columns-details"></a>

Klik op de rij van een kolom om eronder de details te openen; klik nog eens om ze te sluiten. Er kunnen er meer tegelijk open zijn.

De details tonen de **Titel** van de kolom, haar **Waarde** (de [GOQL](GOQL.nl) die ze leest) en haar **Daarna sorteren op** (zie [Op twee dingen tegelijk sorteren](#sorting-by-two-things-at-once)). Daaronder staan **Als nieuwe kolom dupliceren** en, bij uw eigen kolommen, een knop om de kolom uit de lijst te halen.

De titel en waarde van een ingebouwde kolom kunt u niet wijzigen. Wilt u er een die iets anders toont, gebruik dan **Als nieuwe kolom dupliceren**: de kopie verschijnt er direct onder met dezelfde waarde, klaar om te bewerken, en het origineel wordt verborgen. Het ‘Daarna sorteren op’ ervan kunt u wel direct wijzigen.

Vindt het opslaan een probleem met een kolom, zoals een tikfout in de waarde, dan zegt haar rij ‘Moet worden gecorrigeerd’ en openen haar details bij de fout.

### Kolommen die eerst verborgen zijn <a id="columns-that-start-hidden"></a>

**Gramps-ID** en **Laatst gewijzigd** zijn eerst verborgen in de lijsten met personen, gezinnen, gebeurtenissen, plaatsen, bronnen, citaten, opslagplaatsen, media, notities en labels. Dat laat meer ruimte voor namen, datums en plaatsen. De Gramps-ID van een record staat nog wel in het paneel rechts als u het selecteert.

Vink een van beide aan in het venster Kolommen om haar te tonen. **Standaardwaarden herstellen** verbergt ze weer. Lijsten waarbij het om de datum gaat, zoals Blog, Onderwerpen, Verhalen, Dossiers en Uitvoer, tonen **Laatst gewijzigd** nog wel.

### Een eigen kolom toevoegen <a id="adding-a-column-of-your-own"></a>

**Kolom toevoegen** voegt onderaan een rij toe met de details open: een **Titel**, een **Waarde** (een [GOQL](GOQL.nl)-expressie) en een **Daarna sorteren op** (zie [Op twee dingen tegelijk sorteren](#sorting-by-two-things-at-once)). De waarde kan alles zijn wat deze lijst van een record kan tonen, zoals `birth.place.title`, `primary_name.nick` of `len(citations)` (hoeveel citaten er bij de persoon zelf zijn). Tab vult veldnamen aan, zoals in het zoekvak. Zonder titel is de kop van de kolom de expressie zelf. Een rij zonder waarde vervalt bij het opslaan.

Omdat de naam van een kolom in GOQL te gebruiken is (zie [De naam van een kolom gebruiken in GOQL](#using-a-columns-name-in-goql)), kunnen twee kolommen van een lijst niet dezelfde naam hebben, en kan een titel of expressie geen backtick (`` ` ``) bevatten. Bij het opslaan hoort u welke naam al bestaat.

Het opslaan controleert elke nieuwe of gewijzigde expressie eerst bij de server, dus een tikfout toont haar fout in de details van die kolom in plaats van de lijst kapot te maken. Daarna laadt de lijst opnieuw van de server om de nieuwe kolom op te halen; bij een grote stamboom duurt dat zo lang als de eerste keer laden.

Een kolom toont één waarde per rij: tekst, een getal of ja/nee. Datums (`birth.date`) en namen (`primary_name`) staan in de weergave van de stamboom, en typen zoals dat van een gebeurtenis tonen hun naam. Een pad dat op `.change` eindigt (`birth.place.change`) toont zich als de kolom Laatst gewijzigd: hoe lang geleden, met de precieze tijd als u het aanwijst.

Een expressie die op een heel record uitkomt (`birth`), een lijst (`tag_list`) of een andere groep waarden (`address_list[0]`) wordt niet aanvaard, omdat ze alleen als ruwe gegevens te tonen zou zijn. Het venster zegt waarom en stelt één waarde voor: een van de velden, één item van een lijst (`tag_list[0]`), of een aantal (`len(tag_list)`).

### Kolommen die met de stamboom worden gedeeld <a id="columns-shared-with-the-tree"></a>

Een kolom die u toevoegt wordt in de stamboom bewaard, voor iedereen die erbij hoort, als u de stamboom kunt bewerken. Anderen zien haar niet meteen in hun lijsten: ze verschijnt onder ‘Kolom toevoegen’ in hun venster Kolommen, onder ‘Nieuwe kolom…’, en ze kiezen haar als ze haar willen. Uw eigen lijst houdt precies de kolommen die u koos.

De waarde, de titel of het ‘Daarna sorteren op’ van een gedeelde kolom wijzigen verandert die voor iedereen die haar toont; de details zeggen dat zodra u iets wijzigt. Hun lijsten nemen de wijziging na enkele seconden vanzelf over. Wilt u alleen voor uzelf iets wijzigen, dupliceer haar dan en wijzig de kopie. **Uit deze lijst halen (blijft in de stamboom)** haalt haar alleen uit uw lijst; voor anderen blijft ze in de stamboom.

Elke gedeelde kolom is een Media-object met het label ‘List Column’, dus ze staat in de lijst Media, met een lijstkolom als Type. Haar daar verwijderen haalt haar uit de stamboom en uit ieders lijsten, en is zoals elke andere wijziging vanuit de Geschiedenis ongedaan te maken.

Kunt u de stamboom niet bewerken, dan worden kolommen die u toevoegt alleen in deze browser bewaard, zoals boven in het venster staat, en ziet u de kolommen van de stamboom wel maar kunt u ze niet wijzigen (dupliceer er een voor een eigen kopie). Kolommen die in een browser zijn gemaakt voordat kolommen werden gedeeld, komen in de stamboom de volgende keer dat iemand die haar kan bewerken in die browser het venster Kolommen van die lijst opslaat.

### Kolommen uit gekoppelde records <a id="columns-from-linked-records"></a>

Een kolom kan een waarde uit een ander record tonen door een koppeling te volgen: `birth.place.title` uit de geboorte van een persoon, `father.primary_name` uit de vader van een gezin. Eén item uit een lijst met koppelingen werkt net zo als u de positie geeft: `parent_families[0]` is de hoofdouders van een persoon (het eerste oudergezin van Gramps), dus `parent_families[0].father.primary_name` en `parent_families[0].mother.primary_name` voegen de vader en moeder toe aan de lijst Personen. `families[0].children[0].primary_name` is het eerste kind in het eerste gezin, en `citations[0].source.title` is de bron van het eerste citaat van een record. Tab biedt deze lijsten na een `.` en `0` na hun `[`.

Wilt u een item kiezen op wat het bevat in plaats van op zijn positie, schrijf dan een lijstcomprehensie en neem er een item uit: `[a.value for a in attribute_list if a.type == "Occupation"][0]` toont het eerste beroepskenmerk van een persoon, en `[f for f in parent_families if f.father.surname == "Smith"][0].mother.primary_name` de moeder in het eerste oudergezin waarvan de vader Smith heet. Past er niets, dan is de cel leeg. Tab biedt de velden van het item na `][0].`.

Een kolom kan ook rekenen: `death.date.dateval[2] - birth.date.dateval[2]` toont van elke persoon de leeftijd bij overlijden op basis van het jaar, en `(death.date.sortval - birth.date.sortval) // 365` de hele jaren tussen de precieze datums. Ze is leeg voor wie geen geboorte en overlijden met datum heeft, en is zoals elke kolom met getallen te sorteren. Zie [Rekenen](GOQL.nl#arithmetic).

Een aantal kan een voorwaarde hebben, geschreven als comprehensie. In de lijst Gezinnen telt `len([c for c in child_ref_list if c.frel == "Birth" and c.mrel == "Birth"])` de kinderen die van beide ouders een eigen kind zijn, zonder geadopteerde en stiefkinderen.

### Verschillende waarden tellen <a id="counting-different-values"></a>

`distinct(...)` telt elke verschillende waarde één keer. In de lijst Personen is `len(distinct([f.father for f in parent_families]))` hoeveel verschillende vaders een persoon in zijn oudergezinnen heeft. Een man die in twee ervan als vader staat telt één keer, en een gezin zonder vader telt helemaal niet. Trek er een af, `len(distinct([f.father for f in parent_families])) - 1`, voor ‘andere vaders’ naast één; dat toont -1 voor iemand zonder vastgelegde vader.

Hetzelfde werkt voor elk veld: `len(distinct([e.place for e in events]))` is op hoeveel verschillende plaatsen de gebeurtenissen van een persoon waren. Zonder `distinct` telt `len([f.father for f in parent_families])` de gezinnen die een vader hebben, dus de twee van elkaar aftrekken, `len([f.father for f in parent_families]) - len(distinct([f.father for f in parent_families]))`, vindt een vader die in meer dan één oudergezin van iemand staat, wat vaak een dubbel gezin is. Beide werken ook in een zoekopdracht, bijv. `len(distinct([f.father for f in parent_families])) > 1`.

`distinct` heeft een veld nodig om te vergelijken (`f.father`, niet alleen `f`), en kan voorlopig alleen worden geteld, binnen `len(...)`. Tab biedt `distinct` na `len(`. Het vereist een server met GOQL 0.5.19 of nieuwer; een oudere toont een fout bij de kolom.

### De personen van een gebeurtenis <a id="an-events-people"></a>

Een gebeurtenis bewaart niet bij wie ze hoort: elke persoon of elk gezin noemt de gebeurtenis, met een rol (Primary, Witness, Family, ...). In de lijst Gebeurtenissen draait `event_refs` dat om, en `referrer` is de persoon of het gezin van elke koppeling. `event_refs['Primary'].referrer.primary_name` is de hoofdpersoon van de gebeurtenis, dezelfde die Gramps als hoofddeelnemer toont.

Dat geeft een kolom voor de leeftijd van de persoon bij de gebeurtenis: `(date.sortval - event_refs['Primary'].referrer.birth.date.sortval) // 365`. Zoek op `type == 'Death'` om haar als leeftijd bij overlijden te zien, of voeg `and (date.sortval - event_refs['Primary'].referrer.birth.date.sortval) // 365 > 90` toe om iedereen te vinden die na zijn negentigste overleed. De leeftijd rekent met jaren van 365 dagen, dus rond een verjaardag kan ze een jaar te hoog zijn; delen door `365.25` komt dichterbij. De cel is leeg als de persoon geen geboorte met datum heeft, of als de gebeurtenis bij een gezin hoort.

Zijn er meer personen met de rol Primary, dan kiest de kolom er een van, altijd dezelfde. Gebruik hiervoor `event_refs`, niet `backlinks['Person']`: `backlinks` neemt ook getuigen en ieder ander mee die aan de gebeurtenis is gekoppeld, zonder onderscheid. Het vereist een server met GOQL 0.5.21 of nieuwer; een oudere toont een fout bij de kolom.

### Een kenmerk op type <a id="an-attribute-by-its-type"></a>

Kenmerken hebben een verkorte vorm: zet de naam van het type tussen de haken. `attribute_list['Occupation'].value` toont het eerste beroep van een persoon, en in de lijst Citaten toont `source.attribute_list['Film'].value` het kenmerk ‘Film’ van de geciteerde bron. De eigen typen van Gramps (Occupation, Age, Nickname, ...) en typen die u zelf bedacht werken allebei, met hun Engelse naam in het eerste geval. Hetzelfde werkt in een zoekopdracht, bijv. `attribute_list['Occupation'].value == 'Farmer'`. Tab biedt de velden van het kenmerk na `['Occupation'].`.

### Een lijst sorteren <a id="sorting-a-list"></a>

Klik op de kop van een kolom om de lijst daarop te sorteren, en nog eens om de volgorde om te keren. Dat werkt ook voor uw eigen kolommen.

Datums sorteren op datum. Gebeurtenissen zonder datum, en personen zonder geboorte of overlijden, komen in oplopende volgorde eerst. Namen sorteren zoals de kolom Naam van de lijst Personen: op achternaam en dan voornaam, of andersom, naar de naamopmaak van de stamboom. Dat geldt voor de kolommen Vader en Moeder van de lijst Gezinnen en voor elke eigen kolom met een naam. De Plaats van een gebeurtenis sorteert zoals de lijst Plaatsen: op de eigen naam van de plaats en dan op haar titel.

Enkele kolommen zijn niet te sorteren, en op hun kop klikken doet niets. Daar horen typen bij, zoals dat van een gebeurtenis. Gramps bewaart een type als getal, en die getallen staan niet op alfabet (huwelijk komt voor geboorte), dus erop sorteren zou er verkeerd uitzien. Hetzelfde geldt voor de kolom Type van de lijst Media en de titels van discussies en verhalen. In het venster Kolommen zegt een kolom met een type ‘Kan niet worden gesorteerd’.

### Op twee dingen tegelijk sorteren <a id="sorting-by-two-things-at-once"></a>

Elke kolom die te sorteren is heeft in haar details in het venster Kolommen een **Daarna sorteren op**. Op de kop van de kolom klikken sorteert eerst op de kolom, en rijen met dezelfde waarde op wat u daar kiest. Zo groepeert u records op het ene en ordent u elke groep op het andere. In de lijst Personen zet een kolom `birth.place.title` met **Geboorte** als ‘Daarna sorteren op’ iedereen die op dezelfde plaats is geboren bij elkaar, de oudste eerst. Een kolom ‘Leeftijd bij overlijden’ met **Naam** zet personen op leeftijd, en binnen elke leeftijd op alfabet.

Kies een andere kolom van de lijst, of **Aangepaste expressie…** om zelf een GOQL-expressie te typen, zoals `len(citations)`; Tab vult veldnamen aan, zoals in het vak voor de waarde. **Niets meer** laat alleen de gewone volgorde van de lijst over. Daaronder schrijft **Volledige volgorde** de hele sortering uit, eindigend met de gewone volgorde van de lijst (‘Geboorteplaats, dan Geboorte, dan Naam’), die beslist wat dan nog gelijk is.

Datums sorteren op datum en namen volgen de naamopmaak van de stamboom, net als in een kolom. De tweede sortering loopt dezelfde kant op als de kolom: de kolom omkeren keert ook die om.

Bij uw eigen kolommen hoort ‘Daarna sorteren op’ bij de kolom, dus bij een gedeelde kolom wordt het ook gedeeld. Bij een ingebouwde kolom wordt het in deze browser bewaard, zoals de volgorde van de lijst, en **Standaardwaarden herstellen** zet het terug. Sommige ingebouwde kolommen hebben er al een: de kolom Datum van de lijst Gebeurtenissen sorteert gebeurtenissen op dezelfde datum op hun beschrijving, en de kolom Bron van de lijst Citaten op pagina.

Typen kunt u niet gebruiken, om dezelfde reden waarom ze niet te sorteren zijn, en een heel record of een lijst ook niet; het vak zegt bij het opslaan waarom. Leest de expressie iets wat nog geen kolom toont, zoals `birth.place.title`, dan laadt het opslaan de lijst opnieuw om het op te halen.

### Grote lijsten sorteren <a id="sorting-big-lists"></a>

Sorteren op een waarde binnen elk record betekent dat de server voor elke pagina die hij stuurt elk record van de lijst leest, wat bij een grote stamboom minuten duurt en de server voor alle anderen vertraagt. Daarom sorteren kolommen zoals datums, ouders, de plaats van een gebeurtenis, de bron van een citaat, de tekst van een notitie en de meeste van uw eigen kolommen alleen zolang de lijst hoogstens 5000 rijen heeft. Bij een grotere lijst reageert de kop niet, en zegt hij waarom als u hem aanwijst; zoek of filter de lijst dan eerst kleiner. Groeit een gesorteerde lijst daarboven, bijvoorbeeld als u de zoekopdracht wist, dan gaat ze terug naar haar gewone volgorde en zegt ze dat.

Kolommen die als eigen veld bij elk record worden bewaard, zoals Gramps-ID, Beschrijving, Pagina of Laatst gewijzigd, sorteren bij elke grootte, en de kolom waarop een lijst normaal staat (Naam bij Personen, Titel bij Plaatsen) ook.

### Uw kolommen actueel houden <a id="keeping-your-columns-up-to-date"></a>

Een kolom die een ander record leest, zoals `birth.place.title`, wordt bijgewerkt als dat record wordt bewerkt, zoals de ingebouwde kolom Geboorte een bewerkte geboorte volgt, en `parent_families[0].father.primary_name` volgt een bewerking van de vader. Een aantal over de eigen gebeurtenissen, citaten, kinderen enzovoort van een record ook: `len([e for e in events if e.type == "Burial"])` verandert als een van de gebeurtenissen van de persoon wordt bewerkt.

Is de lijst op zo'n waarde gesorteerd (Geboorte, Vader, of een eigen kolom), dan gaat de rij bij een bewerking van het gekoppelde record ook naar haar nieuwe plek in de lijst.

Enkele expressies lezen records die de lijst niet kan volgen: verwijzingen vanuit andere records (`backlinks`), en een koppeling binnen de voorwaarde van een aantal, zoals `len([e for e in events if e.place.title == "Chicago"])` (de gebeurtenissen worden gevolgd, hun plaatsen niet). `f.father` over de oudergezinnen tellen wordt gevolgd (het staat bij de gezinnen), maar `len(distinct([f.father.primary_name.first_name for f in parent_families]))` leest de eigen records van de vaders, en die niet. Het venster markeert deze. Nadat die records zijn bewerkt kan de kolom verouderd blijven, ook na het opnieuw laden van de pagina, tot de lijst weer van de server wordt gehaald: als u zoekt, sorteert of het venster Kolommen opslaat, of als het eigen record van die rij verandert.

## Filters

Een knop **Filters** naast de titel van elke hoofdlijst (Personen, Gezinnen, Gebeurtenissen, Plaatsen, Opslagplaatsen, Bronnen, Citaten, Media, Notities; elke lijst behalve Labels) opent een venster om de lijst te beperken.

Een filter bestaat uit **regels**, zoals ‘Vrouwelijk’, ‘Personen met media’ of ‘Geboortedatum tussen’. Elke regel werkt zelf als filter: kies haar en druk op Toepassen. Is één regel niet genoeg, dan kan een filter er meer combineren met EN, OF en NIET, en kunt u die combinatie onder een naam opslaan om opnieuw te gebruiken.

![Een filter op de lijst Personen maken uit twee regels, ‘Females’ en ‘People with media’: toegepast brengt het de lijst terug tot 34 personen en de kop noemt het filter; na wissen is de hele lijst terug](images/filters.gif)

### Een filter kiezen <a id="picking-a-filter"></a>

**Een filter kiezen…** boven in het venster toont alles wat u op de huidige lijst kunt toepassen:

- **Opgeslagen filters**: de combinaties die bij deze stamboom zijn opgeslagen
- **Ingebouwde filters**: kant-en-klare combinaties die bij Gramps Connect horen
- elke **regel** voor deze lijst, per categorie (Verwantschappen bij Personen, dan Datums, Eigenschappen, Associaties, Labels, Privacy)
- **Aangepaste regels**: regels die voor deze stamboom zijn geschreven

Typ een paar letters in het vak om er een te vinden, kies die, en druk op Toepassen. In de lijst verandert niets tot u op Toepassen drukt. Het eerste item, ‘Nieuw filter’, begint opnieuw zonder keuze.

Een regel die iets van u nodig heeft, zoals ‘Geboortedatum tussen’ of ‘Met label’, toont haar vakken direct onder de lijst, klaar om te typen. Vul ze in en druk op Toepassen.

De rest van het venster zit achter een ingeklapte schakelaar **▸ Opties bewerken**, dus iets kiezen en op Toepassen drukken is alles wat de meesten nodig hebben. De volledige editor om regels te combineren is één klik verder.

### Filteren op familieleden <a id="filtering-by-relatives"></a>

Wilt u in de lijst Personen iemands familie zien, selecteer die persoon dan en gebruik **Filteren op familieleden ▾** in het onderste paneel. Het is er voor één persoon en voor een selectie van meer, tot 1000 personen. Het menu biedt **Voorouders**, **Afstammelingen**, **Ouders**, **Kinderen**, **Echtgenoten en partners** en **Broers en zussen**.

Een keuze opent het venster Filters met die regel ingevuld voor de personen die u selecteerde, even gemarkeerd zodat u ziet wat er bij is gekomen. Druk op Toepassen om hen te zien. Tot dan verandert er niets in de lijst.

De nieuwe regel komt met EN bij het filter dat u al hebt. Toont de lijst alleen vrouwen en kiest u Afstammelingen, dan krijgt u de vrouwen onder die afstammelingen. Wilt u iedereen die de twee regels samen vinden, zet de groep dan in de Filterbouwer op OF. Wilt u opnieuw beginnen met alleen de familieleden, verwijder dan de andere regels.

De regel noemt de personen die u selecteerde, niet de gevonden familieleden, dus het filter blijft actueel: pas het opnieuw toe nadat u een kind aan de stamboom hebt toegevoegd en het kind hoort erbij. Het is op te slaan zoals elk ander filter. De regels en hun opties staan onder [Verwantschapsregels](#relationship-rules).

De kop van het menu noemt de personen van wie het uitgaat: ‘Familieleden van Thomas Hale:’, of bij een selectie ook hoeveel anderen. Een lange naam wordt afgekapt; wijs hem aan om hem helemaal te lezen.

### Familieleden van de personen die een lijst toont <a id="relatives-of-the-people-a-list-shows"></a>

Is de lijst Personen gefilterd met één regel die zegt wie ze toont, dan heeft **Filteren op familieleden ▾** een tweede deel dat van die personen uitgaat in plaats van de geselecteerde. Die regel kan **Met bladwijzer**, **Centrale persoon** of een van de verwantschapsregels zijn. Is de lijst op bladwijzers gefilterd, dan gaat dat deel over familieleden van de personen met een bladwijzer; is ze gefilterd op voorouders van de centrale persoon, dan over familieleden van die voorouders.

Uit dit deel kiezen vervangt de regel van de lijst in plaats van er een bij te zetten, en de nieuwe regel houdt de oude in zich. Haar knopje noemt die groep, bijvoorbeeld ‘Personen met bladwijzers’, en die wordt elke keer dat het filter draait opnieuw bepaald: geef nog iemand een bladwijzer en diens familieleden worden de volgende keer gevonden.

Stap voor stap loopt u zo door de stamboom, zo ver u wilt. Filter op uw bladwijzers, kies Voorouders met Vanaf generatie 2 voor de grootouders, en dan Kinderen uit het tweede deel voor hun kinderen: de ooms en tantes, en uw ouders. Een keten kan vier regels diep zijn.

Bij een regel binnen een andere kan **Deze personen opnemen** niet aan staan, en ze moet van één ding uitgaan: een voor een gekozen personen, een groep, of een andere regel. Past de regel van de lijst niet, of heeft het filter meer dan één regel, dan verschijnt het tweede deel niet. Wilt u de opties van de regel erin wijzigen, verwijder dan haar knopje en bouw de keten opnieuw.

### Ingebouwde filters <a id="built-in-filters"></a>

Elke stamboom begint met enkele kant-en-klare filters, onder ‘Ingebouwde filters’ in **Een filter kiezen…**:

- **Onderzoekslacunes**: personen zonder geboortedatum, met een ontbrekende ouder, of zonder bronnen
- **Personen zonder bronnen**
- **Onvolledige personen**: personen met een onvolledige naam, zonder geboortedatum, of met een gebeurtenis waarvan datum of plaats ontbreekt
- **Gezinnen zonder bronnen** en **Gebeurtenissen zonder bronnen**, in die lijsten

Ze horen bij de app en worden niet in uw stamboom bewaard, dus iedereen ziet ze, ook gasten, en ze kunnen in latere versies beter worden.

### Een ingebouwd filter wijzigen <a id="changing-a-built-in-filter"></a>

Kies een ingebouwd filter, wijzig de regels onder **Opties bewerken**, en druk op **Opslaan**. Dat bewaart uw versie in de stamboom, waar ze voor iedereen de plaats van het ingebouwde filter inneemt. In de lijst staat achter de naam dat het bewerkt is. Alles wat het gebruikt, zoals een regel die naar een opgeslagen filter verwijst, gebruikt voortaan uw versie.

**Origineel herstellen**, onder in het venster, verwijdert uw versie en haalt die van de app terug. Een melding biedt direct daarna **Maak ongedaan**, voor als u zich bedenkt.

Verandert een latere versie van Gramps Connect een ingebouwd filter dat u hebt bewerkt, dan zegt een melding dat als u het kiest. **Die van mij houden** houdt uw versie en de melding verdwijnt; **De nieuwe versie gebruiken** herstelt het origineel.

Wilt u van een ingebouwd filter een apart filter maken, gebruik dan **Kopiëren…**.

### Een ingebouwd filter verbergen <a id="hiding-a-built-in-filter"></a>

Een ingebouwd filter kunt u niet verwijderen, maar **Verbergen** (waar anders Verwijderen staat) haalt het uit de lijst. Verbergen geldt alleen voor u, in deze browser, en verandert de stamboom niet. **Verborgen ingebouwde filters tonen**, naast de lijst, haalt ze allemaal terug. Een filter dat een verborgen filter gebruikt blijft werken.

### De ingebouwde regels <a id="the-built-in-rules"></a>

Er zijn tientallen ingebouwde regels, gelijk aan de regels voor eigen filters in de desktop-app. Voorbeelden voor Personen:

- Vrouwen / Mannen
- geen geboortedatum vastgelegd
- ontbrekende ouders
- heeft media
- getagd met een naam die u typt (elk label in de stamboom)
- geboren of overleden tussen twee datums die u typt (elke datum die
  Gramps begrijpt, niet alleen een jaartal)

#### Verwantschapsregels <a id="relationship-rules"></a>

In de lijst Personen vinden de regels onder **Verwantschappen** personen op hoe ze verwant zijn aan personen die u kiest: **Voorouders van**, **Afstammelingen van**, **Ouders van**, **Kinderen van**, **Echtgenoten en partners van** en **Broers en zussen van**. **Een persoon toevoegen…** zoekt iemand om toe te voegen. Elke persoon staat er als knopje met naam en Gramps-ID, en één regel kan van maximaal 1000 personen uitgaan. Iemand die inmiddels is verwijderd toont ‘Niet gevonden’.

Boven het zoeken voegen **De centrale persoon** en **Personen met bladwijzers** een groep toe in plaats van één persoon. Een groep wordt elke keer dat het filter draait bepaald, dus de regel volgt een andere centrale persoon of andere bladwijzers. Groepen tellen niet mee voor de 1000.

Elke regel heeft enkele opties:

- **Generaties** (Voorouders en Afstammelingen): hoe ver. Blijft het op ‘Alles’, dan alle generaties.
- **Vanaf generatie** (Voorouders en Afstammelingen): de dichtstbijzijnde generatie die blijft. 1, de ouders of kinderen, tenzij u het wijzigt; 2 begint bij de grootouders of kleinkinderen. Wie op twee manieren verwant is, telt volgens de dichtstbijzijnde.
- **Alleen biologische ouders** (Voorouders en Ouders): laat adoptie-, stief- en pleegouders weg.
- **Met hun partners** (Afstammelingen en Kinderen): voegt de echtgenoten en partners toe van iedereen die wordt gevonden.
- **Halfbroers en -zussen opnemen** (Broers en zussen): uit vindt het kinderen van dezelfde ouders, zoals in Gramps; aan voegt het kinderen toe die maar één ouder delen.
- **Deze personen opnemen**: voegt de personen die u koos aan het resultaat toe. Zonder dat vallen ze erbuiten, tenzij een van hen verwant is aan een ander in dezelfde regel, zoals een broer en zus die samen bij Broers en zussen zijn gekozen.

Een filter kan met deze regels hoogstens 10.000 personen vinden. Daarboven zegt het venster dat, en stelt het minder generaties of minder personen voor.

Een gast ziet alleen personen die niet privé zijn, dus voor een gast stoppen deze regels bij een privépersoon: via een privé-ouder worden geen voorouders gevonden.

#### Ingebouwde regels in elke lijst <a id="built-in-rules-on-every-list"></a>

Elke lijst met een knop Filters (alle behalve Labels) heeft een basisset ingebouwde regels. Elke lijst krijgt de regels die bij dat type passen:

- **Met label** (met een labelnaam die u typt), **Privé** en **Niet privé**, in elke lijst
- **met notities**, in alle behalve Notities
- **met media**, bij Gezinnen, Gebeurtenissen, Plaatsen, Bronnen en Citaten
- **met bronnen**, bij Gezinnen, Gebeurtenissen, Plaatsen en Media
- **met kenmerken**, bij Personen, Gezinnen, Gebeurtenissen, Bronnen, Citaten en Media
- **Ongebruikte personen**, **Ongebruikte gezinnen**, **Ongebruikte gebeurtenissen** enzovoort, één in elke lijst (zie [Ongebruikte records vinden](#finding-unused-records))

#### Regels voor elk type <a id="rules-for-each-type"></a>

Elke lijst behalve Personen heeft ook de meeste eigen regels van de desktop-app voor dat type, met een waarde om in te vullen:

- **Gezinnen:** voornaam bevat, achternaam bevat, en Gramps-ID voldoet aan een reguliere expressie, elk voor de vader, de moeder of een kind; relatietype; aantal kinderen; een gezinsgebeurtenis van een type (eventueel tussen twee datums); een gezinsgebeurtenis met een plaatsnaam of beschrijving die iets bevat; een kenmerk; een verwijzing naar de bron met een Gramps-ID; een citaat met een Deel/Pagina die iets bevat; aantal LDS-verordeningen
- **Gebeurtenissen:** type gebeurtenis, datum tussen, beschrijving bevat, een kenmerk (een kenmerktype en een deel van de waarde)
- **Plaatsen:** plaatstype, naam bevat (de eigen naam van de plaats of een alternatieve), code bevat, plaatsen zonder coördinaten
- **Bronnen:** titel, auteur, afkorting of publicatie-informatie bevat, aantal opslagplaatsen, inventarisnummer bevat, een kenmerk
- **Citaten:** Deel/Pagina bevat, betrouwbaarheid minstens, datum tussen, de Gramps-ID van de bron is of voldoet aan een reguliere expressie, titel of auteur van de bron bevat, een kenmerk
- **Media:** titel, mediatype of pad bevat, datum tussen, een kenmerk, een verwijzing naar de bron met een Gramps-ID, een citaat met een Deel/Pagina die iets bevat
- **Opslagplaatsen:** naam bevat, type opslagplaats, adres bevat, webadres bevat
- **Notities:** tekst bevat, tekst voldoet aan een reguliere expressie, type notitie

#### Regels die deze lijsten delen <a id="rules-shared-by-those-lists"></a>

Die acht lijsten delen ook deze regels:

- **Gramps-ID is**, **Gramps-ID voldoet aan een reguliere expressie**, **Gewijzigd sinds** en **Aantal verwijzingen** (meer dan, minder dan of precies een aantal), in alle acht
- **Notities bevatten tekst**, **Notities voldoen aan een reguliere expressie** en **Heeft een notitie van het type**, in alle behalve Notities
- **Heeft een citaat met een betrouwbaarheid van minstens**, bij Gezinnen, Gebeurtenissen, Plaatsen en Media

#### Waarden invullen <a id="filling-in-values"></a>

Een waarde voor een type (gebeurtenis, plaats, notitie, opslagplaats, relatie of kenmerk) biedt tijdens het typen de standaardtypen van Gramps, en neemt ook de naam van een eigen type aan. Kenmerken van bronnen en citaten zijn in Gramps altijd eigen, dus typ gewoon de naam. Zoeken op tekst en reguliere expressies let niet op hoofdletters, zoals in de desktop-app. **Gewijzigd sinds** neemt een datum als 2024-05-01 aan, eventueel met een tijd zoals 2024-05-01 14:30, in uw eigen tijdzone.

#### Verschillen met de desktop-app <a id="differences-from-the-desktop-app"></a>

Enkele desktopregels werken hier anders:

- De regels met **datum tussen** gebruiken een gewoon datumbereik. De datumregel op de desktop telt ook datums met ‘omstreeks’ en ‘voor’ als overlappend.
- **Naam bevat** bij Plaatsen, en de plaatsnaam bij gezinsgebeurtenissen, doorzoeken niet de volledige plaatstitel uit de bovenliggende plaatsen.
- De regels voor de namen van gezinsleden kijken naar de eerste achternaam van elke naam. Dat is de primaire, tenzij iemand met meer achternamen een latere als primair heeft gemarkeerd.
- **Adres bevat** bij Opslagplaatsen kijkt in elk deel van een adres (straat, stad, land, ...) apart, dus tekst die over twee delen loopt, zoals ‘Main St, Springfield’, wordt niet gevonden.
- **Gramps-ID van de bron is** bij Citaten vindt wat het zegt. Dezelfde regel in de desktop-app (Gramps 6.0) vindt nooit iets.
- De regels onder **Verwantschappen** gaan uit van personen die u kiest, tot 1000 in één regel. De regels voor voorouders en afstammelingen op de desktop gaan van één persoon uit. Die voor ouders, kinderen, echtgenoten en broers en zussen gaan daar alleen uit van de personen die een ander filter vindt, dus om de broers en zussen van één persoon te vinden maakt u daar eerst een filter voor die persoon.
- **Broers en zussen van** kijkt naar elk gezin waarin iemand kind is, en kan halfbroers en -zussen meenemen. De regel op de desktop kijkt alleen naar het eerste oudergezin van een persoon.
- **Vanaf generatie** telt elke persoon volgens de naaste verwantschap. De desktopregels voor minstens een aantal generaties terug of verder tellen elke manier waarop iemand verwant is, dus bij neven en nichten die trouwden past iemand die zowel grootouder als overgrootouder is daar bij ‘vanaf generatie 3’, maar hier niet.

Personen hebben hun eigen regels, hierboven beschreven. De overige desktopregels ervoor zijn er nog niet; tot dan kunt u ze zelf als Aangepaste regels schrijven.

#### Bladwijzers, centrale persoon en opgeslagen filters <a id="bookmarks-home-person-and-saved-filters"></a>

Drie regels gebruiken wat al in de app is ingesteld, in plaats van een waarde die u typt:

- **Met bladwijzer**, in elke lijst, vindt de records met een ster als [bladwijzer](#bookmarks). Het zijn de gedeelde bladwijzers van de stamboom, dus het vindt voor iedereen dezelfde records.
- **Centrale persoon**, bij Personen, vindt uw [centrale persoon](#the-home-person). De regel is grijs tot u er een hebt ingesteld. De versie van de desktop-app gebruikt de standaardpersoon van de database, wat iemand anders kan zijn.
- **Komt overeen met opgeslagen filter ‘…’** staat in **+ Regel toevoegen** onder **Opgeslagen filters**, één keer voor elk opgeslagen filter van dezelfde soort. De regel vindt wat dat filter vindt, dus u kunt voortbouwen op een filter dat u al hebt opgeslagen, of met NIET iedereen vinden die het overslaat. Een opgeslagen filter kan een ander gebruiken. Het filter dat u bewerkt is grijs in de lijst, omdat een filter zichzelf niet kan gebruiken.

Deze regels gebruiken de bladwijzers, centrale persoon en opgeslagen filters zoals ze zijn als u op **Toepassen** klikt. Verandert een bladwijzer of opgeslagen filter later, pas het filter dan opnieuw toe.

### Regels combineren tot een filter <a id="combining-rules-into-a-filter"></a>

Open **Opties bewerken** om de **Filterbouwer** te zien. Wat u in **Een filter kiezen…** koos staat er al, dus u kunt met één regel beginnen en er meer toevoegen.

**+ Regel toevoegen** opent een doorzoekbare lijst met dezelfde regels, op dezelfde manier gegroepeerd; klik op een regel om haar toe te voegen. Is het filter leeg, dan is de lijst al open.

Combineer meer regels met EN of OF, en nest een regelgroep in een andere om beide te mengen. Keer elke afzonderlijke regel of hele groep om met een eigen selectievakje **NIET**. Anders dan in de desktop-app hoeft u geen apart ‘niet’-filter te maken.

Achter de schermen bouwt het venster dezelfde GOQL die de GOQL-modus van het zoekvak gebruikt, alleen-lezen getoond onder de Filterbouwer.

#### Als er geen regels zijn om toe te voegen <a id="when-there-are-no-rules-to-add"></a>

Heeft een lijst ooit niets te kiezen, geen ingebouwde regels en geen Aangepaste regels, dan toont **+ Regel toevoegen** geen leeg zoekvak. Het zegt dat er voor deze lijst nog geen regels zijn en wijst op de knop **Aangepaste regels** direct boven de Filterbouwer. Slaat u daar een Aangepaste regel op, dan staat ze in **+ Regel toevoegen**, met het gewone zoekvak.

### Een opgeslagen filter wijzigen <a id="changing-a-saved-filter"></a>

Om een opgeslagen filter te wijzigen, kiest u het en bewerkt u de regels in Opties bewerken. Terwijl u dat doet, staat er ‘Niet-opgeslagen wijzigingen’ naast de keuzelijst.

Iets anders kiezen in **Een filter kiezen…** terwijl die melding er staat vraagt eerst om bevestiging, zodat een bewerking nooit zomaar verloren gaat. Van de ene losse regel naar een andere wisselen vraagt niets, omdat de regel opnieuw kiezen één klik is.

### Een filter opslaan <a id="saving-a-filter"></a>

- **Opslaan** (actief zodra u iets hebt gewijzigd) slaat uw wijzigingen op in het geladen filter.
- **Kopiëren…** laat het origineel ongemoeid en maakt een apart filter, dat eerst de naam van dat filter met ‘(kopie)’ erachter krijgt.
- **Opslaan…** (als er geen opgeslagen filter is gekozen) geeft een nieuw filter voor het eerst een naam, dus ook één regel met ingevulde waarden is op te slaan.

Kopiëren en Opslaan weigeren een naam die al door een ander opgeslagen
filter in dezelfde lijst wordt gebruikt, direct in het naamvenster, zodat
een tweede filter het eerste niet kan verbergen.

### Een filter verwijderen <a id="deleting-a-filter"></a>

**Verwijderen** verwijdert het gekozen opgeslagen filter en maakt de Filterbouwer leeg. De knop staat in de knoppenrij onderaan, naast Wissen, Opslaan en Toepassen, en is uitgeschakeld tenzij er een opgeslagen filter is gekozen. Ingebouwde regels en Aangepaste regels kunt u hier niet verwijderen. Bij een ingebouwd filter staat er **Verbergen**, of **Origineel herstellen** als het is bewerkt (zie [Ingebouwde filters](#built-in-filters)).

### Aangepaste regels <a id="custom-rules"></a>

Hebt u een regel nodig die niet in de ingebouwde lijst staat? **Aangepaste
regels**, binnen Opties bewerken, opent een kleine beheerder waarin u een
ruw GOQL-fragment een naam geeft en opslaat. Dat is de enige plek in
Filters die ruwe zoektekst accepteert. Een omcirkelde ‘i’ ernaast opent
dezelfde GOQL-syntaxisuitleg die het zoekvak gebruikt.

Het fragment wordt tijdens het typen op de achtergrond op uw stamboom
uitgevoerd, zodat **Aanmaken** en **Opslaan** pas actief worden als het
geldig is. Een typfout wordt meteen gevonden, niet pas de volgende keer
dat de regel wordt gebruikt.

Het vak voor de regel vult met Tab aan zoals het GOQL-zoekvak (zie [Aanvullen met Tab in GOQL](#tab-completion-in-goql-search)). Een parameter zoals `{minAge}` telt als waarde, dus `birth.date.sortval < {minAge} ` + Tab biedt nog steeds `and` en `or`.

Bewerk of verwijder elke regel die u hebt gemaakt. Voortaan staat ze in **Een filter kiezen…**, onder Aangepaste regels, om zo te gebruiken, en in **+ Regel toevoegen** om met andere te combineren.

#### Kolomnamen in regels <a id="column-names-in-rules"></a>

Een regel kan een kolom tussen backticks noemen, zoals in het zoekvak (zie [De naam van een kolom gebruiken in GOQL](#using-a-columns-name-in-goql)). De regel blijft aan de kolom gekoppeld: wijzig de expressie van de kolom, en elke regel die haar noemt, en elk opgeslagen filter met zulke regels, volgt de volgende keer dat het draait. De kolom hernoemen maakt de regel niet kapot; de regel bewerken toont de nieuwe naam.

Regels worden met iedereen van de stamboom gedeeld, dus een regel kan alleen ingebouwde kolommen noemen en kolommen die met de stamboom worden gedeeld, niet die alleen in uw browser staan. Wordt een kolom die een regel noemt uit de stamboom verwijderd, dan zegt het gebruik van de regel welke regel en welke kolom het zijn.

#### Regels met parameters <a id="rules-with-parameters"></a>

Een aangepaste regel kan eigen benoemde, getypeerde parameters hebben, zoals de ingebouwde label- en datumregels. Voeg een of meer parameters toe (Tekst of Geheel getal) en verwijs naar elk als `{name}` in de GOQL. Na het opslaan toont de regel bij het kiezen voor elke waarde een vak, net als een ingebouwde regel die er een nodig heeft.

### Waar filters en regels worden bewaard <a id="where-filters-and-rules-are-kept"></a>

Opgeslagen filters en Aangepaste regels worden in de stamboom bewaard, dus iedereen die erbij hoort kan ze gebruiken. Elk is een Media-item met het label ‘Saved Filter’ of ‘Custom Rule’, en zo staat het in de lijst Media. De kolom Type zegt ‘Opgeslagen filter’ of ‘Aangepaste regel’ in plaats van ‘Document’, zodat ze makkelijk van echte documenten te onderscheiden zijn.

Wijzig ze in Filters, zoals hierboven beschreven, niet vanuit de lijst Media. Er een in de lijst Media verwijderen haalt het voor iedereen weg, en is zoals elke andere wijziging vanuit de Geschiedenis ongedaan te maken.

### Ongebruikte records vinden <a id="finding-unused-records"></a>

Elke lijst heeft een ingebouwde regel die de records vindt die niets anders in de stamboom gebruikt: **Ongebruikte personen**, **Ongebruikte gezinnen**, **Ongebruikte gebeurtenissen**, **Ongebruikte plaatsen**, **Ongebruikte opslagplaatsen**, **Ongebruikte bronnen**, **Ongebruikte citaten**, **Ongebruikte media** en **Ongebruikte notities**. Ze staan onder **Associaties** in **+ Regel toevoegen**. Samen doen ze het werk van het gereedschap van de desktop-app om ongebruikte objecten te verwijderen, dat ze allemaal in één venster toont.

Een record geldt als ongebruikt als niets ernaar verwijst. Een gebeurtenis hoort bij niemand, een notitie hangt nergens aan, een bron heeft geen citaten, een plaats heeft geen gebeurtenissen en geen plaatsen in zich. In een ongebruikt gezin zit niemand. Een ongebruikte persoon hoort bij geen gezin en heeft geen associaties, naar of van iemand. Een notitie die naar een record linkt, bijvoorbeeld met een afbeelding in de tekst, geldt als gebruik.

Sommige records zijn bedoeld om alleen te staan, dus deze regels laten ze weg: notities van de typen voor taken en links (zoals het gereedschap op de desktop), discussies, berichten, verhalen, dossiers en uitwerkingen van het bewijsbord, blogberichten, en de eigen media van de app: Gramplets, opgeslagen filters, aangepaste regels, lijstkolommen, kaartoverlays en gemaakte verslagen en exports.

Een foto of gebeurtenis in een verhaal, en een record dat op een bewijsbord is geprikt, gelden als gebruikt (zie [Verhalen en dossiers in Verwijzingen vanuit](Data-Model-and-Editing.nl#stories-and-case-files-in-referenced-by)). Een verhaal of dossier van voor die tijd telt pas mee als het opnieuw is bewerkt en opgeslagen. Tot dan kan wat het toont als ongebruikt in de lijst staan.

Ongebruikte records verwijderen kan andere ongebruikt maken. Hebt u ongebruikte citaten verwijderd, dan hebben hun bronnen er misschien geen meer, dus gebruik daarna **Ongebruikte bronnen** nog eens. Het gereedschap op de desktop werkt net zo.

Hoe u verwijdert wat een regel vindt, staat in [Iets doen met alles wat een filter vindt](#acting-on-everything-a-filter-finds). Een verwijdering is ongedaan te maken: zie [Een verwijdering ongedaan maken](Data-Model-and-Editing.nl#undoing-a-delete).

### Alles bewerken wat een filter vindt <a id="acting-on-everything-a-filter-finds"></a>

Om elk record dat een filter of zoekopdracht vindt te verwijderen of te
labelen, drukt u op Ctrl/Cmd+A in de lijst om ze allemaal te selecteren,
en gebruikt u daarna Verwijderen of Label. Zie
[Alles selecteren wat een lijst toont](Data-Model-and-Editing.nl#selecting-everything-a-list-shows).

## De centrale persoon <a id="the-home-person"></a>

Stel een bepaalde persoon in als uw eigen ijkpunt in de stamboom. De
startpagina en sommige add-ons uit de community bouwen erop voort.

Als u de lijst Personen voor het eerst in een sessie opent, is de
centrale persoon geselecteerd in plaats van de eerste rij, tenzij u al met een
bepaalde gekozen persoon aankwam.

### De centrale persoon wijzigen of wissen <a id="changing-or-clearing-the-home-person"></a>

Op de kaart **Centrale persoon en gezin** van de Startpagina kiest het potlood naast de naam van uw centrale persoon iemand anders. Hetzelfde venster heeft **Geen centrale persoon**, dat de keuze wist en de Startpagina, de grafieken en de lijst Personen laat zoals bij iemand die er nooit een instelde.

Uw keuze wordt in deze browser bewaard, dus een andere computer of browser begint zonder, tenzij de eigenaar van de stamboom uw account aan een persoon heeft gekoppeld (zie hieronder).

### De persoon die aan uw account is gekoppeld <a id="the-person-linked-to-your-account"></a>

De eigenaar van de stamboom kan uw account koppelen aan de persoon die u in de stamboom bent (zie [Een gebruiker aan een persoon koppelen](Administration-and-Settings.nl#linking-a-user-to-a-person)). Die persoon is dan uw centrale persoon op elke computer en in elke browser waarin u zich aanmeldt, zonder dat u iets instelt.

U kunt nog steeds iemand anders kiezen, of **Geen centrale persoon**; die keuze geldt alleen in die browser. Wijkt ze af van de persoon die aan uw account is gekoppeld, dan heeft hetzelfde venster **Terug naar mij**, dat naar die persoon teruggaat.

Alleen de eigenaar kan de koppeling instellen of wijzigen, dus vraag het hun als ze niet klopt. Het vereist Gramps Web API-server 3.27 of later.

### De eigen centrale persoon van de stamboom <a id="the-trees-own-home-person"></a>

Een stamboom kan ook zelf een centrale persoon hebben: die in Gramps met **Bewerken → Centrale persoon instellen** is ingesteld, en die meekomt als u een stamboom uit Gramps opent of een back-up van Gramps importeert. Hebt u in deze browser niemand gekozen en is uw account niet aan een persoon gekoppeld, dan is die persoon uw centrale persoon. Iemand anders kiezen verandert de eigen centrale persoon van de stamboom niet; Gramps toont die nog steeds.

### Naar de centrale persoon gaan <a id="going-to-the-home-person"></a>

De huisknop helemaal rechts in de kop van de lijst Personen, tegenover **Filters**, springt meteen naar uw centrale persoon: die wordt in de lijst geselecteerd en de details worden getoond, waar u ook in de lijst bent.

Hebt u nog geen centrale persoon ingesteld, dan maakt de knop de geselecteerde persoon uw centrale persoon, zoals **Bewerken → Centrale persoon instellen** in Gramps. Is er niemand geselecteerd, dan is hij grijs.

### Het centrale gezin <a id="the-home-family"></a>

Een centraal gezin is een bladwijzer met een naam: één gezin waar u vaak naar terugkeert, zoals het paar waarvan alle neven en nichten in een project afstammen. Het staat op de Startpagina, op de kaart **Centrale persoon en gezin**.

Het begint als het eigen gezin van uw centrale persoon (het eerste, als er meer zijn), of het gezin van diens ouders als er geen eigen gezin is. Daarna blijft het zoals het is, ook als u een andere centrale persoon kiest.

Het potlood ernaast kiest een ander gezin, of kies in hetzelfde venster **Het gezin van de centrale persoon gebruiken** om het in te stellen vanuit de huidige centrale persoon. Zoals de centrale persoon wordt het in deze browser bewaard, apart voor elke stamboom, en niemand anders merkt er iets van.

De huisknop helemaal rechts in de kop van de lijst Gezinnen springt ernaartoe, zoals die bij Personen voor de centrale persoon doet. Is er geen centraal gezin, dan maakt de knop het geselecteerde gezin het centrale gezin.

Zoekopdrachten, filters en Gramplets kunnen het bij naam gebruiken (zie [De centrale persoon, het centrale gezin en bladwijzers in GOQL](#the-home-person-home-family-and-bookmarks-in-goql)).

### Verwantschap met uw centrale persoon <a id="relationship-to-your-home-person"></a>

Selecteert u bij Personen één persoon, dan zegt een regel net onder de knoppen boven in het rechterpaneel hoe die verwant is aan uw centrale persoon, bijv. ‘Xena Cousin is Hal Home's second cousin’ of ‘... father-in-law’. **Netwerk** toont de personen ertussen in het [venster Verwantschap](Data-Model-and-Editing.nl#the-relationship-window). Zijn er twee personen geselecteerd, dan gaat dezelfde zin over hun onderlinge verwantschap (zie [Hoe twee geselecteerde personen verwant zijn](Data-Model-and-Editing.nl#how-two-selected-people-are-related)).

Het zoeken volgt ouders, kinderen, broers en zussen en huwelijken tot 15 stappen; daarna zegt de regel dat ze niet verwant zijn. Bij de centrale persoon zelf zegt hij dat ook. Het wacht even nadat u iemand hebt geselecteerd, zodat snel door de lijst gaan niet voor elke rij onderweg zoekt.
