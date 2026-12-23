<!-- translated-from-sha: 6f0128cb8368 -->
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
| Opslagplaats | Opslagplaatsen | `/api/repositories/query/` |
| Bron | Bronnen | `/api/sources/query/` |
| Citaat | Citaten | `/api/citations/query/` |
| Media | Media | `/api/media/query/` |
| Notitie | Notities | `/api/notes/query/` |
| Label | Labels | `/api/tags/query/` |

Omdat een stamboom vrij kan worden verplaatst tussen Gramps op de computer,
gramps-web en Gramps Connect (zie
[Overzicht](Overview.nl#part-of-the-gramps-family)), zijn dit precies de
recordtypen en velden die Gramps XML en GEDCOM al bevatten: Gramps
Connect voegt er geen toe en laat er geen weg.

## Bladeren <a id="browsing"></a>

Kies een record uit een lijst, en alles wat ermee verband houdt (gebeurtenissen, gezin, foto's, notities, bronnen) verschijnt ernaast.
Klik op een daarvan en de eigen details ervan openen zich eronder,
terwijl de lijst en uw oorspronkelijke selectie blijven waar ze waren,
hoe diep u ook gaat (zie [Zoeken en filters](Search-and-Filters.nl#drilling-down-without-losing-your-place)).

### Een bladwijzer voor een record <a id="bookmarking-a-record"></a>

De ster naast de naam van een record zet er een bladwijzer voor, in de
gedeelde Gramps-bladwijzers van de stamboom, die **Beeld → Bladwijzers**
toont. Hem wijzigen vereist toestemming om de stamboom te bewerken (zie
[Zoeken en filters](Search-and-Filters.nl#bookmarks)).

### Opgemaakte citaten <a id="formatted-citations"></a>

Een geselecteerd citaat begint met **Opgemaakt citaat**: de bron uitgeschreven als verwijzing, met op de regel eronder de pagina, datum en betrouwbaarheid, zoals Gramps de eindnoten van een verslag afdrukt. Een bron toont de eerste regel als **Opgemaakte bron**, en **Kopiëren** zet de tekst op het klembord.

Redacteuren kunnen met **Sjabloon** een ander sjabloon kiezen voor de citaten van een bron. Een citaat dat van een website is gekopieerd kan met **Een citaat plakken…** worden geplakt en opgedeeld in de velden van bron en citaat. Alles over hoe citaten worden geschreven, ook de eigen sjablonen van de stamboom, staat op de pagina [Citaten](Citations.nl), die de (i) naast Opgemaakt citaat opent.

### Citaten bij een record <a id="citations-on-a-record"></a>

**Citaten**, in het paneel naast een record, toont de eigen citaten van het record en de citaten bij wat eraan hangt. Bij een persoon zijn dat de namen, gebeurtenissen, adressen, kenmerken, associaties, LDS-verordeningen en foto's. Bij een gezin de gebeurtenissen en de kinderen. Het is dezelfde verzameling als in de gramplet Citaten van Gramps op de computer.

Citaten zijn gegroepeerd onder hun bron, zodat u ziet welke documenten staven wat u weet. Bronnen zijn gesorteerd op hun opslagplaats en dan op titel, met bronnen zonder opslagplaats na de rest. Onder elke bron staan de citaten op datum en dan op pagina, met die zonder datum achteraan. De bibliografie van een Gramplet gebruikt dezelfde volgorde.

Elk citaat toont zijn pagina, zijn datum, en zijn betrouwbaarheid als die niet normaal is. Een citaat dat niet bij het record zelf hoort zegt waar het bij hoort, bijvoorbeeld bij de geboorte van 1850, en die link opent de gebeurtenis. De **−** om een citaat te verwijderen staat alleen bij de eigen citaten van het record. Wilt u er een van een gebeurtenis verwijderen, open dan die gebeurtenis.

Het onderdeel is eerst gesloten en toont alleen hoeveel citaten er zijn. Openen laadt ze. Het blijft in deze browser open of dicht voor elk record dat u daarna bekijkt, tot u het wijzigt.

### Citaten gegroepeerd per opslagplaats <a id="citations-grouped-by-repository"></a>

Heeft een van de bronnen van een record een opslagplaats, dan toont **Citaten** elke opslagplaats als kop, met haar bronnen en hun citaten eronder. Zo ziet u beter waar elk bewijsstuk wordt bewaard, en waarom de bronnen in deze volgorde staan. Klik op de naam van een opslagplaats om haar te openen.

Een bron staat alleen onder haar eerste opslagplaats, die ook de volgorde bepaalt. Bronnen zonder opslagplaats komen achteraan, onder **(geen opslagplaats)**. Heeft geen van de bronnen van het record een opslagplaats, dan toont de lijst alleen bronnen en citaten, zonder koppen voor opslagplaatsen.

### Andere opslagplaatsen van een bron <a id="other-repositories-for-a-source"></a>

Wordt een bron in meer dan één opslagplaats bewaard, dan noemt een korte regel **Ook bij:** onder haar naam de andere. Een boek dat u ooit in een bibliotheek las en waarvan u nu zelf een exemplaar hebt, kan bijvoorbeeld onder uw eigen opslagplaats staan, met **Ook bij:** en de bibliotheek. Klik op een naam om die opslagplaats te openen.

Wilt u kiezen onder welke opslagplaats een bron staat, open dan de bron en sleep die opslagplaats naar boven in de lijst **Opslagplaatsen**. De eerste is ook de opslagplaats die een opgemaakt citaat noemt, dus het is een goede gewoonte om het archief met het origineel vooraan te zetten en een uitgever (een onlinedienst die het kopieerde) daarna.

Elke gebeurtenis onder **Gebeurtenissen** toont een aantal, zoals 2 citaten en 1 notitie, voor wat bij de gebeurtenis zelf hoort. Citaten en notities bij de koppeling van de persoon of het gezin eraan worden apart geteld, achter een 🔗. Andere rijen, zoals kinderen en associaties, tonen de aantallen van hun koppelingen op dezelfde manier met 🔗.

### Over wie een gebeurtenis gaat, in Verwijzingen vanuit <a id="who-an-event-is-about-in-referenced-by"></a>

**Verwijzingen vanuit**, onder in het paneel naast een record, toont de records die ernaar verwijzen. Gebeurtenissen in die lijst noemen na hun type en datum de personen over wie ze gaan, bijvoorbeeld ‘Geboorte: 1850 · Smith, John’. Een gebeurtenis van een gezin noemt het paar, elk met de eigen naam. Getuigen en anderen met een kleinere rol staan er niet bij; open de gebeurtenis om iedereen te zien.

De namen verschijnen na een ogenblik: ze worden voor alle gebeurtenissen in de lijst tegelijk opgezocht, nadat de rest van het paneel is geladen.

### Associaties in Verwijzingen vanuit <a id="associations-in-referenced-by"></a>

Heeft iemand een associatie met de persoon die u bekijkt, dan staat die onder **Verwijzingen vanuit**, met tussen haakjes wat de associatie is, bijvoorbeeld ‘Doe, Jane (Godmother)’. Een associatie zonder beschrijving toont alleen de naam.

### Verhalen en dossiers in Verwijzingen vanuit <a id="stories-and-case-files-in-referenced-by"></a>

Een [verhaal](Stories-and-Photos.nl#life-stories) geldt als gebruiker van de gebeurtenissen en foto's op zijn dia's, en een dossier van het [bewijsbord](Evidence-Board.nl) van elk record dat erop is geprikt. Die records tonen het verhaal of dossier onder **Verwijzingen vanuit**, met zijn titel. Klik erop om het verhaal of het dossier te openen.

Daardoor gelden ze ook niet als [ongebruikt](Search-and-Filters.nl#finding-unused-records), en het blijft na een samenvoeging bestaan. Wordt een record op een bord of in een verhaal met een ander samengevoegd, dan toont het bord of verhaal het record dat is gebleven.

Een verhaal of dossier van voordat dit bestond telt mee vanaf de volgende keer dat het wordt bewerkt en opgeslagen.

### Andere genealogiewebsites doorzoeken <a id="searching-other-genealogy-websites"></a>

De pagina van een persoon heeft naast Landkaart, Tijdlijn en Grafieken een knop **Externe zoekopdracht**, en de zijbalk van een persoon op het [bewijsbord](Evidence-Board.nl#searching-other-websites) ook. Die opent een lijst met websites, elk een link die de zoekresultaten van die site voor deze persoon in een nieuw tabblad opent:

- archiefcollecties: FamilySearch, Ancestry, MyHeritage en Findmypast
- gedeelde stambomen: WikiTree, Geni en Geneanet
- graven: Find A Grave en BillionGraves
- boeken en de rest van het web: zoeken in de volledige tekst van de
  gescande boeken van Internet Archive en HathiTrust (adresboeken, lokale
  en familiegeschiedenissen), en Google

Bij elke site staat of de gegevens voor iedereen toegankelijk zijn, een
gratis account vereisen of een abonnement.

Boven in het venster staat waarnaar wordt gezocht: de voornaam en achternaam van de persoon, geboorte- en overlijdensjaar, en geboorteplaats (of overlijdensplaats als er geen geboorteplaats is). Klik op **Bewerken** om een van deze alleen voor deze zoekopdracht te wijzigen, bijvoorbeeld om een andere spelling te proberen of een verkeerde plaats weg te laten. Het record van de persoon verandert niet. Zoeken stuurt deze gegevens als deel van de link naar de site waarop u klikt.

Met **Aanpassen…** kunt u sites die u niet gebruikt uitzetten en eigen
sites toevoegen. Een eigen zoekmachine is een naam plus een zoek-URL met
plaatshouders zoals `{{name_surname}}` of `{{birth_year}}`. Klik op een
plaatshouder om hem in te voegen, en gebruik **Uitproberen met deze persoon** om de link te controleren voordat u hem toevoegt. De
plaatshouders zijn dezelfde als die van Gramps Web, dus een eigen URL van
daar werkt hier ongewijzigd. Deze keuzes worden alleen in uw browser
bewaard, niet gedeeld met andere gebruikers of andere apparaten.

### Zoeken op een naam na het huwelijk of een andere naam <a id="searching-by-a-married-name-or-other-name"></a>

Documenten noemen personen met de naam die ze toen hadden, dus na haar huwelijk staat een vrouw meestal onder haar getrouwde naam. Heeft een persoon meer dan één naam (bijvoorbeeld een geboortenaam en een getrouwde naam, of een alias), dan toont het venster Externe zoekopdracht elke naam als een knopje boven waarnaar wordt gezocht, met het type van de naam. Klik op een knopje om op die naam te zoeken; elke link gaat haar gebruiken, en de jaren en plaats blijven gelijk.

Alleen namen die bij de persoon zijn vastgelegd worden aangeboden. Wilt u op een getrouwde naam zoeken, voeg die dan bij de persoon toe als andere naam met het type voor een getrouwde naam. Zonder dat kunt u met **Bewerken** nog wel voor één zoekopdracht een willekeurige achternaam typen.

### Het venster Externe zoekopdracht <a id="the-external-search-window"></a>

Externe zoekopdracht opent in een zwevend venster, zoals discussies en Gramplets, en niet in een venster dat de pagina blokkeert. Het blijft open terwijl u door de app gaat, zodat u de gebeurtenissen en bronnen van de persoon in beeld kunt houden, of een andere persoon kunt opzoeken, terwijl u de sites afwerkt. Versleep het aan de titelbalk, wijzig de grootte aan elke rand of hoek, en dubbelklik op de titel om het te maximaliseren. Plek en grootte worden onthouden.

Er is één venster Externe zoekopdracht. Op de pagina van iemand anders op **Externe zoekopdracht** klikken schakelt het over naar die persoon, opnieuw met diens eigen gegevens. De knop **▾** minimaliseert het tot een knopje onder in het scherm, naast geminimaliseerde Gramplets en discussies. Klik op het knopje om het venster terug te halen.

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

### Snelle koppelingen met ‘+’ en ‘−’ <a id="quick-links-with--and-"></a>

Voor kleinere, alledaagse wijzigingen zijn de knoppen ‘+’ en ‘−’ een kortere weg: een citaat, foto of persoon koppelen zonder een volledig formulier te openen, of er een losmaken die al gekoppeld is. Ze veranderen alleen waarmee een record verbonden is, niet de eigen gegevens ervan.

De ‘+’ van elke sectie staat direct naast de kop (beweeg erover om te zien
wat die toevoegt, bijvoorbeeld ‘Een kind toevoegen’), zodat een record met
vooral lege secties compact blijft. Labels staan ook op de regel van hun
kop, naast hun eigen ‘+’.

### Met ‘+’ een nieuw record maken <a id="creating-a-new-record-from-"></a>

Staat wat u wilt toevoegen nog niet in de stamboom, dan maakt de knop **Aanmaken** in het venster van ‘+’ het. Klik bij Notities van een persoon op ‘+’ en dan op **Notitie aanmaken**: er opent een venster voor een nieuwe notitie, en bij het opslaan wordt die in één stap aan de notities van die persoon toegevoegd. Hetzelfde werkt voor citaten, gebeurtenissen, personen (associaties, kinderen, ouders en deelnemers aan gebeurtenissen), gezinnen, plaatsen (ook bovenliggende plaatsen), bronnen, opslagplaatsen en labels. Bij Labels wordt wat u in het zoekvak typte de naam van het nieuwe label.

Bij Media heet de knop **Bestanden uploaden**. De gekozen bestanden worden samen geüpload en aan het record toegevoegd.

Aanmaken vereist het recht om records toe te voegen, en om het record waar u bent te bewerken. Zonder dat biedt ‘+’ alleen records aan die al bestaan.

Het nieuwe record wordt eerst opgeslagen en dan gekoppeld, als twee aparte wijzigingen, dus elk staat apart in de Geschiedenis en kan apart ongedaan worden gemaakt. Mislukt het koppelen, dan is het nieuwe record toch opgeslagen en zegt een melding dat; zoek het op in zijn lijst en voeg het met ‘+’ toe.

### Een bron of citaat dupliceren <a id="duplicating-a-source-or-citation"></a>

Verschillen meerdere bronnen maar op een of twee punten, zoals registers uit hetzelfde archief over andere jaren, open er dan een en klik op **Dupliceren** naast **Bewerken**. Er opent een formulier voor een nieuwe bron waarin alles al is ingevuld: titel, auteur, opslagplaatsen met hun inventarisnummers, notities, media en labels. Wijzig wat anders is (bijvoorbeeld de jaren in de titel en het inventarisnummer) en sla op. U gaat dan meteen naar de nieuwe bron.

Bij citaten werkt het net zo: een gedupliceerd citaat houdt zijn bron, pagina, datum, betrouwbaarheid, kenmerken en labels. De notities en media beginnen leeg, omdat de notitie bij een citaat meestal de transcriptie van die pagina is en de media de afbeelding ervan, en die passen niet bij de nieuwe pagina. Voeg de transcriptie en afbeelding van de nieuwe pagina toe, of kies een bestaande notitie uit **Recent** als u er toch een wilt delen.

De kopie krijgt bij het opslaan een eigen Gramps-ID. De notities en media van een bron worden aan de kopie gekoppeld en niet zelf gekopieerd, dus beide records delen dezelfde notitie. Er wordt niets opgeslagen tot u op **Opslaan** klikt, en het nieuwe record kan zoals elke andere wijziging vanuit de Geschiedenis ongedaan worden gemaakt. Dupliceren vereist het recht om records toe te voegen.

### Een type kiezen <a id="choosing-a-type"></a>

Het veld **Type** van een plaats, gebeurtenis, notitie, opslagplaats of kenmerk is een vak om te kiezen of te typen, met dezelfde pijltjes omhoog en omlaag als andere keuzelijsten. Klikken toont de ingebouwde typen van Gramps (land, staat, county, stad… bij een plaats), en daarna onder **Gebruikt in deze stamboom** de eigen typen die in deze stamboom al voorkomen. Typen beperkt de lijst, en wat er niet in staat wordt opgeslagen als een nieuw eigen type.

Als u het veld verlaat, wordt een spelling die alleen in hoofdletters of spaties verschilt gelijkgemaakt aan de bestaande, dus ‘county’ wordt ‘County’ in plaats van een tweede, bijna gelijk eigen type. De typevakken op het bevestigingsscherm van het zoeken in Wikidata werken net zo.

Het type van een kenmerk werkt ook zo. Personen, gezinnen, gebeurtenissen en media delen de ingebouwde kenmerktypen van Gramps (leeftijd, oorzaak, bijnaam, beroep…), en **Gebruikt in deze stamboom** toont alleen de eigen typen die al bij dat soort record voorkomen. Bronnen en citaten hebben hun eigen kenmerktypen.

### Gebeurtenissen toevoegen aan een persoon of gezin <a id="adding-events-to-a-person-or-family"></a>

Open in het venster **Bewerken** van een persoon of gezin **Details** en schuif naar **Gebeurtenissen**. Klik op **+ Nieuwe gebeurtenis** om een nieuwe te maken, zoals een diploma-uitreiking of een beroep, of zoek in het vak om een gebeurtenis te koppelen die al in de stamboom staat, zoals een volkstelling die met anderen wordt gedeeld.

Elke gebeurtenis in de lijst heeft een keuzelijst **Rol**, die zegt hoe deze persoon of dit gezin eraan deelnam. Een nieuwe gebeurtenis begint bij een persoon als **Primair** (het is de eigen gebeurtenis) en bij een gezin als **Gezin**, wat bijna altijd is wat u wilt. Wijzig het op die rij, bijvoorbeeld in **Getuige** of de rol voor een informant als u iemand aan de gebeurtenis van een ander koppelt. De rol is op dezelfde manier te wijzigen bij gebeurtenissen die eerder zijn toegevoegd.

### Een datum typen <a id="typing-a-date"></a>

Elk datumvak heeft een tekstveld waarin u de datum kunt typen zoals u haar zou schrijven. Klik op de **(i)** ernaast voor een korte uitleg van wat het begrijpt.

- **Een dag, maand of jaar:** `1850`, `jan 1850`, `12 jan 1850`, `12 januari 1850`. De vorm `1850-01-12` werkt altijd.
- **Alleen getallen,** zoals `12/1/1850`, worden gelezen volgens de datumnotatie van uw stamboom (in te stellen in Voorkeuren), dus kijk na of dag en maand kloppen.
- **Onzeker:** `omstreeks 1850`, `geschat 1850`, `berekend 1850`.
- **Eén kant:** `voor 1850`, `na 1850`.
- **Een bereik:** `tussen 1840 en 1850` betekent ergens in die tijd; `van 1840 tot 1850` de hele tijd, zoals bij een woonplaats.
- **Een dubbele datum:** `1745/6` is voor een datum die toen als 1745 telde en nu als 1746.
- **Een andere kalender:** zet die tussen haakjes, zoals `12 jan 1850 (Juliaans)`. Hebreeuwse, Frans republikeinse, Islamitische en Perzische datums werken net zo.
- **Vóór het jaar 1:** `44 v. Chr.`.

De woorden zijn die van de taal waarin u de app gebruikt, dus met de app in het Duits zou u `um 1850` typen voor ‘omstreeks 1850’. Tekst die niet als datum te lezen is, zoals `voorjaar 1850` of `1850 of 1851`, wordt niet geweigerd: ze blijft precies zoals u haar typte, als datum met alleen tekst. De knop **»** naast het vak opent elk detail van de datum, met de kalender, de kwaliteit en een aparte tekst.

### Gebeurtenissen op datum <a id="events-listed-by-date"></a>

Onder **Gebeurtenissen** in het paneel naast een persoon of gezin staan gebeurtenissen op datum, de vroegste eerst, in welke volgorde ze ook zijn toegevoegd. Een doop die na een overlijden is toegevoegd staat er toch voor.

Een gebeurtenis zonder datum blijft waar ze in de lijst staat, tussen de gedateerde eromheen. Gelijke datums houden de volgorde waarin ze zijn toegevoegd. Dit verandert alleen hoe de lijst wordt getoond: de volgorde die in de stamboom is opgeslagen, en die Gramps op zijn eigen tabblad Gebeurtenissen toont, blijft gelijk.

Onder elke gebeurtenis staan haar beschrijving en haar plaats, als die er zijn, zodat u verschillende volkstellingen of banen uit elkaar kunt houden zonder ze te openen. De plaats is geschreven in de [plaatsopmaak](Administration-and-Settings.nl) van de stamboom, met de naam die ze ten tijde van de gebeurtenis had.

Klik op de kop **Gebeurtenissen** om de lijst te sluiten, en nog eens om haar te openen. Het getal ernaast is het aantal gebeurtenissen. De app onthoudt voor elke persoon en elk gezin of u haar open of dicht liet.

### Associaties toevoegen <a id="adding-associations"></a>

**Associaties** verbinden een persoon met iemand die geen familie is maar wel belangrijk was, zoals een peetouder, een leraar of een zakenpartner. Ze staan in hetzelfde onderdeel **Details** van het venster **Bewerken** van een persoon, onder de weblinks. Zoek de andere persoon, of klik op **+ Nieuwe persoon** als die nog niet in de stamboom staat.

Elke associatie heeft daarna op haar rij een eigen vak **Verwantschap**. Typ hoe de twee verbonden zijn, bijvoorbeeld ‘peetvader’. Het is vrije tekst, die u later op dezelfde manier kunt wijzigen.

### Ouders, partners en kinderen toevoegen vanaf een persoon <a id="adding-parents-partners-and-children-from-a-person"></a>

Op de pagina van een persoon kunt u diens gezin rechtstreeks toevoegen, zonder eerst een gezinsrecord te maken.

Bij **Ouders** toont iemand die nog geen ouders heeft **Een vader toevoegen** en **Een moeder toevoegen**. Met elk kiest u iemand die al in de stamboom staat of maakt u een nieuwe persoon (een nieuwe vader begint als man, een nieuwe moeder als vrouw). Het gezin dat hen verbindt wordt voor u gemaakt, met deze persoon als kind. Is er al één ouder, dan staat de plek voor de andere ernaast, en vult die hetzelfde gezin aan. De **−** naast een ouder haalt deze persoon uit de kinderen van dat gezin; het gezin en de ouders blijven in de stamboom. Iemand die in meer dan één gezin kind is (adoptie-, stief- of pleegkind) toont de ouders van elk gezin, elk met dezelfde keuzes.

De **+** naast **Gezinnen** biedt:

- **Een partner toevoegen…**: iemand uit de stamboom of een nieuwe persoon. Ze vormen samen een nieuw gezin, als vader en moeder volgens hun geslacht; in het venster **Bewerken** van het gezin kunt u ze omwisselen.
- **Een kind toevoegen…**: iemand uit de stamboom of een nieuwe persoon. **Met** kiest bij het gezin van welke partner het kind komt, of **Nog niemand anders** voor een nieuw gezin met voorlopig alleen deze persoon als ouder.
- **Aan een bestaand gezin toevoegen…**: kiest een gezinsrecord dat al in de stamboom staat, of maakt er een in de volledige gezinseditor, zoals Gramps doet.

De kinderen van elk gezin staan eronder.

Elk hiervan is één wijziging die u vanuit de **Geschiedenis** van het record ongedaan kunt maken. Bij een nieuwe persoon wordt die eerst opgeslagen en dan toegevoegd, dus dat zijn twee wijzigingen.

### Kinderen aan een gezin toevoegen <a id="adding-children-to-a-family"></a>

In het venster **Bewerken** van een gezin staat de lijst **Kinderen** onder de vader en moeder. Zoek een kind dat al in de stamboom staat, of klik op **+ Nieuwe persoon** voor een nieuw kind.

Een kind wordt toegevoegd als eigen kind (**Geboorte**) van beide ouders. Onder de naam van elk kind staan keuzelijsten **Vader** en **Moeder**. Wijzig er een voor een geadopteerd, stief-, pleeg- of gesponsord kind, bijvoorbeeld **Geboorte** bij de moeder en **Stiefkind** bij de vader.

### Een relatie tussen ouder en kind citeren <a id="citing-a-parent-and-child-relationship"></a>

Een citaat kan zeggen hoe u weet dat iemand een kind van een gezin is, en of dat door geboorte, adoptie of anders is. In Gramps hoort dit bewijs bij de relatie, niet bij het kind of het gezin.

Klik op een kind onder **Kinderen** op de pagina van een gezin, of op een gezin onder **Ouders** op de pagina van een persoon. Het onderste paneel begint dan met de relatie zelf, bijvoorbeeld ‘**Mary Smith** als kind van **John Smith & Anne Jones**’, het type ervan (geboorte, geadopteerd…) en **Verwantschap aanpassen**. Citaten en notities die de relatie al heeft staan daaronder; een relatie zonder iets neemt één regel in.

**Verwantschap aanpassen**, of de knop 🔗 op de rij, opent het venster uit [Een relatie bewerken](#editing-a-relationship), waarin u het type instelt en citaten en notities toevoegt of verwijdert. Opslaan wijzigt het gezin, dus het kan vanuit de Geschiedenis van het gezin ongedaan worden gemaakt.

### Een relatie bewerken <a id="editing-a-relationship"></a>

Een relatie (een kind in een gezin, de rol van een persoon in een gebeurtenis, een associatie, een persoon op een foto) bewerkt u in één venster: open het met **Verwantschap aanpassen** in het onderste paneel of met de knop 🔗 op de rij.

Bovenaan staan de eigen velden van de relatie: geboorte of adoptie voor elke ouder, de rol in een gebeurtenis, de beschrijving van een associatie, of het gebied van een foto. Daaronder staan **Citaten bij deze relatie** en **Notities bij deze relatie**, en bij gebeurtenissen en foto's de **Kenmerken** van de relatie. Met **+** voegt u een bestaand citaat of een bestaande notitie toe, maakt u er een, of plakt u een citaat, en met **−** haalt u er een weg.

Er wordt niets opgeslagen tot u op **Opslaan** klikt, en dan wordt alles wat u wijzigde samen opgeslagen, als één wijziging die vanuit de Geschiedenis van het record ongedaan kan worden gemaakt. Een citaat of notitie die u vanuit het venster maakt wordt een eigen record zodra u het opslaat; alleen het toevoegen aan de relatie wacht op **Opslaan**. **Annuleren** vraagt om bevestiging voordat wijzigingen worden weggegooid.

### Een associatie citeren <a id="citing-an-association"></a>

Associaties werken net zo. Klik op een persoon onder **Associaties**, of op de pagina van de ander op de persoon onder **Verwijzingen vanuit**. Het onderste paneel begint met ‘Associatie van **Jane Doe** met **John Doe**’, de beschrijving van de associatie, en haar citaten en notities. **Verwantschap aanpassen** wijzigt de beschrijving en de citaten en notities (zie [Een relatie bewerken](#editing-a-relationship)). Wijzigingen worden opgeslagen bij de persoon die de associatie heeft, en kunnen vanuit diens Geschiedenis ongedaan worden gemaakt.

### De rol van een persoon in een gebeurtenis <a id="a-persons-part-in-an-event"></a>

Elke persoon of elk gezin in een gebeurtenis heeft een rol, zoals **Getuige** of **Peetouder**, en kan eigen citaten, notities en kenmerken hebben. Een doopakte kan bijvoorbeeld worden geciteerd als bewijs dat iemand daar peetouder was. Een veelvoorkomend kenmerk is de **Leeftijd** van de persoon bij de gebeurtenis, die GEDCOM-imports vaak meebrengen. Deze horen bij de rol van die persoon in de gebeurtenis, niet bij de persoon of de gebeurtenis.

Klik op een gebeurtenis onder **Gebeurtenissen** op de pagina van een persoon of gezin, of op een persoon of gezin onder **Deelnemers** op de pagina van een gebeurtenis. Het onderste paneel begint met ‘Rol van **Mary Smith** in **Doop: 1890**’ en de rol. Citaten, notities en kenmerken daarbij staan eronder; meestal zijn die er niet, en dan volgt de gebeurtenis zelf meteen.

**Verwantschap aanpassen**, of de knop 🔗 op de rij, opent de rol samen met haar citaten, notities en kenmerken (zie [Een relatie bewerken](#editing-a-relationship)).

Wijzigingen worden bij de persoon of het gezin opgeslagen, en kunnen vanuit de Geschiedenis daarvan ongedaan worden gemaakt.

### Kinderen op volgorde zetten <a id="putting-children-in-order"></a>

De kinderen van een gezin blijven in de volgorde waarin ze staan, meestal de oudste eerst. Nieuwe kinderen komen achteraan, dus een kind dat later is toegevoegd moet misschien worden verplaatst. Sleep op de pagina van een gezin, onder **Kinderen** in het paneel ernaast, een kind aan de greep (⋮⋮) links op de rij naar zijn plek. Elke verplaatsing wordt meteen opgeslagen en kan vanuit de Geschiedenis van het gezin ongedaan worden gemaakt.

Het venster **Bewerken** van het gezin heeft dezelfde grepen in de lijst **Kinderen**; daar blijft de nieuwe volgorde als u **Opslaan** kiest. Een kind houdt bij het verplaatsen zijn relaties bij **Vader** en **Moeder**.

### Slepen om te ordenen <a id="dragging-to-reorder"></a>

Lijsten waarvan de volgorde telt (de foto's en notities van een record, de kinderen van een gezin, de bovenliggende plaatsen van een plaats, de opslagplaatsen van een bron, dezelfde lijsten in de bewerkvensters, de notities en citaten van een record in zijn bewerkvenster, en de dia's van een verhaal en de foto's van elke dia) tonen links op elke rij een greep (⋮⋮) als u kunt bewerken en er meer dan één rij is. Sleep de greep omhoog of omlaag en laat de rij op haar plek los; de rest van de rij werkt zoals eerst, dus op een naam klikken opent die nog steeds.

Het werkt ook met een vinger op een telefoon of tablet. Met het toetsenbord gaat u met Tab naar een greep, pakt u de rij op met de spatiebalk, verplaatst u haar met de pijltoetsen, en zet u haar met de spatiebalk weer neer (Escape zet haar terug).

In het paneel naast een record wordt de nieuwe volgorde opgeslagen zodra u loslaat, als één wijziging die u vanuit de Geschiedenis van het record ongedaan kunt maken. Heeft iemand anders de lijst intussen gewijzigd, dan gaat de rij terug en wordt u gevraagd opnieuw te laden.

### Notities en citaten ordenen <a id="ordering-notes-and-citations"></a>

De **Notities** en **Citaten** van een record blijven in de volgorde waarin ze staan, en zo drukken de verslagen en exports van Gramps ze ook af. Sleep in een bewerkvenster (van een persoon, gezin, gebeurtenis, plaats enzovoort) een notitie of citaat aan de greep (⋮⋮) om die te verplaatsen. De nieuwe volgorde blijft als u **Opslaan** kiest.

Notities kunt u ook ordenen in het paneel naast een record, onder **Notities**, **Discussies** en **Verhalen**. Elke lijst wordt apart geordend, en elke verplaatsing wordt opgeslagen zodra u loslaat, zoals bij Kinderen en Media daar. Citaten zijn in het paneel niet te ordenen, omdat het ze per bron groepeert en ook citaten bij de gebeurtenissen en namen van het record toont; de lijst daar staat dus niet in de opgeslagen volgorde.

Een veld **Labels** heeft geen grepen: de labels van een record staan altijd in de volgorde van de labels (zie hieronder).

### Labels ordenen <a id="ordering-tags"></a>

Heeft een record meer labels, dan wint het label dat hoger in de lijst Labels staat, bijvoorbeeld voor de kleur van het record in grafieken. In het venster **Bewerken** van een label toont **Volgorde**, onder **Details**, elk label in die volgorde, met het label dat u bewerkt gemarkeerd. Sleep het aan de greep (⋮⋮) omhoog of omlaag naar zijn plek, en kies **Opslaan**.

Elke rij toont het nummer van het label (de ‘prioriteit’ van Gramps; 0 is bovenaan). Labels kunnen hetzelfde nummer hebben; dan staan ze op naam. Zodra u een label verplaatst, krijgen alle labels een nieuw nummer 0, 1, 2, … in de nieuwe volgorde, en een rij waarvan het nummer verandert toont het oude en nieuwe, bijvoorbeeld ‘5 → 1’. Zo nummert het venster om labels te ordenen in Gramps zelf ze ook.

Het label en elk hernummerd label worden samen opgeslagen als één wijziging, ‘Reorder tags’, die in één stap vanuit de Geschiedenis ongedaan kan worden gemaakt. Heeft iemand anders intussen een van die labels gewijzigd, dan wordt er niets opgeslagen en wordt u gevraagd het opnieuw te proberen. Alleen de naam of kleur van een label bewerken, zonder het te verplaatsen, laat de andere labels met rust. Een nieuw label komt onder aan de lijst, tenzij u het verplaatst. Alleen redacteuren kunnen de volgorde wijzigen.

## Wat vandaag volledig bewerkbaar is <a id="whats-fully-editable-today"></a>

**Persoon**- en **Gezin**-records zijn het volledigst, met één opvallende
uitzondering: LDS-verordeningen zijn volledig alleen-lezen, zonder
bewerken, toevoegen of loskoppelen.

### Plaats <a id="place"></a>

Elk veld van een Plaats is te bewerken, zowel in de volledige plaatseditor als in de kleinere die vanuit het veld Plaats van een gebeurtenis opent.

#### Bovenliggende plaatsen uit Wikidata <a id="enclosing-places-from-wikidata"></a>

De hiërarchie van bovenliggende plaatsen kan worden ingevuld met een zoekopdracht in Wikidata: zoek op naam, bevestig een treffer, en de keten stad/county/staat/land wordt gemaakt of gekoppeld, elk niveau met eigen coördinaten. Voor een geschiedenis met datums (een plaats die van het ene district naar het andere ging), zie het volgende onderdeel. U kunt de hiërarchie ook met de hand bewerken.

#### Geschiedenis met datums uit GOV <a id="dated-history-from-gov"></a>

Voor plaatsen in Midden-Europa haalt **Opzoeken in GOV…** (naast **Zoeken op Wikidata…** in de editor van een opgeslagen plaats) de geschiedenis van de plaats uit GOV, het Geschichtliches Orts-Verzeichnis van de Verein für Computergenealogie: hoe ze wanneer heette, en in welke districten, provincies en landen ze lag, met de datums. Ohlau bijvoorbeeld lag tot 30 september 1932 in Kreis Ohlau, een jaar in Kreis Brieg, en daarna weer in Kreis Ohlau.

Zoek op naam, of plak een GOV-link of -id. Is de plaats al aan GOV of Wikidata gekoppeld, dan staat haar GOV-record vooraan. Steden en districten komen voor records van kerken en rechtbanken, en plaatsen dicht bij de plaats die u bewerkt komen eerst, met hoe ver ze ervandaan liggen. Er een kiezen leest haar geschiedenis uit GOV (enkele seconden voor een gewone plaats).

Dan ziet u elke plaats die GOV boven deze heeft, de hoogste eerst, met van elk de andere namen en de jaren waarin ze bij elk van de andere hoorde. Plaatsen die al in uw stamboom staan zijn gemarkeerd; een plaats die alleen op naam overeenkomt is een **Mogelijke treffer**, die u kunt afwijzen. **Weglaten** laat een plaats weg die u niet wilt, en koppelt de plaatsen eromheen rechtstreeks voor de jaren waarin beide koppelingen golden. Steden, dorpen, en de districten, provincies en landen waarin ze lagen gaan altijd mee; kerkelijke plaatsen, rechtsgebieden en kantoren van de burgerlijke stand voegt u met de selectievakjes toe. Vertalingen van de namen van grote plaatsen (Duitsland in het Deens of Russisch) worden weggelaten, maar namen in de talen van uw plaatsopmaken, in de talen van de streek zelf, en elke naam met datums blijven.

**Aan de stamboom toevoegen** voegt de nieuwe plaatsen toe, met hun gedateerde koppelingen, andere namen, coördinaten en een link naar hun GOV-pagina, als één wijziging. Plaatsen die al in uw stamboom staan krijgen er alleen bij wat ze missen: niets wat ze hebben wordt gewijzigd of verwijderd, en een koppeling zonder datum naar dezelfde plaats krijgt de datums van GOV. De plaats die u bewerkt krijgt haar aanvullingen in de editor, om zoals altijd op te slaan of te annuleren. Een melding met **Maak ongedaan** neemt de hele wijziging terug, en het item in de **Geschiedenis** ook.

GOV deelt zijn gegevens onder de [licentie CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Elke plaats waaraan iets wordt toegevoegd krijgt een citaat van een bron ‘GOV – Geschichtliches Orts-Verzeichnis’, waarvan de notitie de licentie noemt. Geeft u deze gegevens door, vermeld GOV dan en houd die licentie erop.

#### Bovenliggende plaatsen met de hand bewerken <a id="editing-enclosing-places-by-hand"></a>

De lijst **Bovenliggende plaatsen** van een plaats in het zijpaneel is rechtstreeks te bewerken. Klik op **+** en kies een plaats. Heeft de plaats al een bovenliggende plaats, dan kiest u waar de nieuwe komt: **tussen** deze plaats en een bestaande, wat een niveau toevoegt (een stad in een staat wordt een stad in een county in die staat, en de county wordt voor u in de staat gezet), of **als nog een bovenliggende plaats** naast de huidige.

Elke rij heeft een eigen **−** om haar te verwijderen, wat de bovenliggende plaats zelf niet verwijdert. Een plaats zonder bovenliggende plaatsen komt op het hoogste niveau. De knop **📅** stelt in wanneer deze plaats in die andere lag (‘van 1820 tot 1850’), voor plaatsen waarvan de grenzen zijn veranderd. Zijn er meer, sleep ze dan aan hun grepen (⋮⋮) om ze te ordenen. Titels gebruiken de eerste waarvan de datum past, en een zonder datum past altijd.

Een plaats kan niet in zichzelf worden gezet, of in een plaats die er al in ligt. Volgde de titel van een plaats nog haar naam en hiërarchie, dan wordt hij voor de nieuwe hiërarchie opnieuw opgebouwd. Een titel die u zelf typte blijft. Plaatsen verder omlaag waarvan de titel uit de hiërarchie was opgebouwd worden ook bijgewerkt (zie [Titels in een plaats met een nieuwe naam](#titles-inside-a-renamed-place)).

#### Plaatsenhiërarchie <a id="place-hierarchy"></a>

Ligt een plaats meer dan één niveau diep, dan toont het zijpaneel boven de lijst **Bovenliggende plaatsen** een boom **Plaatsenhiërarchie**. Die loopt van de hoogste plaats naar deze, bij elk niveau een stap verder ingesprongen, met het type van elk niveau naast de naam, zodat u een hele keten zoals land, staat, county, stad in één oogopslag kunt nakijken.

Klik op een niveau om die plaats te openen, zodat u klik voor klik omhoog kunt. De boom volgt op elk niveau de eerste bovenliggende plaats. Een plaats met meer bovenliggende plaatsen toont hier alleen die eerste tak, en de volledige lijst blijft eronder in **Bovenliggende plaatsen**.

#### Plaatsen als hiërarchie <a id="places-as-a-hierarchy"></a>

De lijst Plaatsen kan ook als hiërarchie worden getoond, zoals mappen in een bestandsbeheerder. Wissel met de knoppen rechtsboven in de lijst: **Als hiërarchie tonen** of **Als lijst tonen**. De lijst blijft de standaard, en uw keuze wordt in deze browser onthouden.

Een plaats waarin andere plaatsen liggen wordt als map getoond. De boom links begint bij de hoogste plaatsen (bijvoorbeeld landen, dan staten en county's) en toont elke plaats: eerst de losse plaatsen, elk met een speld, dan de mappen. De tegels staan in dezelfde volgorde. Klik op een map om haar te openen, of op een losse plaats om haar tussen haar buren te zien. Een niveau met heel veel losse plaatsen toont de eerste 200 en een rij voor de overige plaatsen die de map opent. Sleep de lijn tussen de boom en de tegels om de boom breder of smaller te maken, en dubbelklik erop om haar terug te zetten. Binnenin komt eerst de plaats zelf, met ‘Deze plaats’, gevolgd door de plaatsen erin. Plaatsen met eigen plaatsen zijn weer mappen, en de rest tegels met een kleine kaart van waar elke plaats ligt (als ze coördinaten heeft). Het pad erboven leidt terug omhoog.

Op de tegel van een plaats klikken toont die in het zijpaneel, zoals op een rij klikken in de lijst. Een map openen toont die plaats daar ook.

Wilt u meer plaatsen kiezen, bijvoorbeeld twee om samen te voegen, houd dan Ctrl (Cmd op een Mac) ingedrukt en klik op elk. Dit werkt ook bij mappen, in de tegels en in de boom: met Ctrl ingedrukt wordt een map aan de selectie toegevoegd in plaats van geopend. Shift+klik kiest een reeks tegels, zoals in de lijst.

Een plaats die in meer dan één plaats ligt (een dorp dat tot 1850 bij de ene county hoorde en daarna bij een andere) staat onder elk daarvan, met de datums van die koppeling onder haar naam.

Zoeken houdt de hiërarchie: de treffers staan in de plaatsen waarin ze liggen, en de boom opent tot daar. Bovenliggende plaatsen die zelf geen treffer zijn staan grijs, want ze zijn er alleen om te tonen waar de treffers liggen. Wis de zoekopdracht om weer elke plaats te zien.

Is een plaats opgeslagen in een plaats die in haar ligt (een kring), dan staat ze op het hoogste niveau, met een markering, zodat u haar kunt vinden en de bovenliggende plaatsen kunt herstellen. Liggen de meeste van uw plaatsen nog niet in een andere plaats, dan zegt de boom dat. Bovenliggende plaatsen toevoegen, met de hand of met het zoeken in Wikidata, bouwt de boom op.

Heeft de open plaats plaatsen met coördinaten in zich, dan toont een kaart boven de tegels een speld voor elk (zie [Kaarten](Maps.nl#a-map-of-the-places-inside-a-place)).

#### Plaatsen zoals ze in een jaar waren <a id="places-as-they-were-in-a-year"></a>

Plaatsen krijgen nieuwe namen en gaan naar andere county's en landen. De schuifregelaar boven de tegels toont de hiërarchie zoals ze was: versleep hem, of zet **Tijdspanne selecteren** ernaast aan. Staan beide uiteinden bij elkaar, dan toont hij één jaar (‘1900’); sleep ze uit elkaar voor een reeks jaren (‘1900–1950’). De hiërarchie verandert als u de schuifregelaar loslaat, of terwijl u hem met de pijltoetsen verschuift. Zet **Tijdspanne selecteren** uit om weer elke plaats uit elke tijd te zien.

Elke plaats staat dan alleen in de plaatsen waarin ze in die jaren lag, met de naam die ze toen had. De stad Ohlau, die tot 1945 in Pruisen lag, en als Oława vanaf 1945 in Polen, staat in 1900 onder Pruisen, in 1960 onder Polen, en voor 1900–1950 onder beide. Bij een reeks jaren toont een plaats de naam die ze aan het eind ervan had, met haar andere namen uit die jaren er in het grijs achter: ‘Oława (Ohlau)’. Had een plaats namen in verschillende talen, dan wordt de taal gebruikt van de plaatsopmaak die in de instellingen is gekozen, zoals bij plaatstitels. Stel daarvoor in de plaatseditor bij elke naam de taal in.

Namen en bovenliggende plaatsen zonder datum tellen altijd. ‘Voor 1945’ en ‘van 1945’ reiken zonder grens terug of vooruit; een jaar alleen (‘1945’) dekt dat hele jaar. Een naam met de datum ‘omstreeks 1850’ (of geschat) telt voor de jaren aan beide kanten die onder **Marge voor datums met ‘omstreeks’** in de instellingen staan: standaard 50, zoals in Gramps, dus 1800 tot 1900. Maak dat kleiner als uw ‘omstreeks’-datums nauwkeuriger zijn.

Plaatsen met een gat in die jaren worden ook verzameld in één map bovenaan, **Een naam of bovenliggende plaats ontbreekt in 1900**: een plaats zonder naam voor die jaren (Gramps zou ‘?’ in de titel schrijven), of een die in andere plaatsen ligt maar toen in geen daarvan. Elke tegel zegt welk van de twee. Zo vindt u snel een datum die ontbreekt of verkeerd is getypt.

Sommigen geven een bovenliggende plaats met opzet de datum ‘1 januari 1’, zodat ze nooit bij een echte datum past en buiten de titel van de plaats blijft, zoals in Gramps: Harvard onder Cambridge, maar met alleen ‘Harvard’ als titel, of de oceanen verzameld onder een plaats ‘Oceans’. Zo'n datum in het jaar 1 of eerder geldt hier als altijd van kracht: de plaats blijft elk jaar in die plaats, telt niet als gat, en rekt de schuifregelaar niet op tot het jaar 1. De titel laat die plaats nog steeds weg. Om plaatsen te groeperen (in plaats van een plaats uit een titel te houden) doet een [labelmap](#tag-folders) hetzelfde, zonder verzonnen plaats of datum.

Terwijl **Tijdspanne selecteren** aan staat, legt het verplaatsen van een plaats een grenswijziging vanaf een datum vast (zie [Een grenswijziging vastleggen](#recording-a-boundary-change)). **Nieuwe plaats hier** is dan uit. De jaren van de schuifregelaar worden onthouden, net als de open map.

#### Plaatsen in de hiërarchie verplaatsen <a id="moving-places-in-the-hierarchy"></a>

Sleep plaatsen om ze te verplaatsen: selecteer een of meer tegels (Ctrl/Cmd+klik) en sleep ze naar de tegel van een andere plaats (een map, of een losse plaats, die dan een map wordt), een plaats in de boom links, of een plaats in het pad boven de tegels. Laat ze los op **Plaatsen** om ze op het hoogste niveau te zetten. Houd ze even boven een gesloten plaats in de boom en die opent, zodat u dieper kunt loslaten.

Verplaatsen wijzigt de bovenliggende plaats van elke plaats: die waarin ze te zien was wordt vervangen door die waarop u haar losliet, met behoud van de datums van die koppeling. Andere plaatsen waarin ze ook ligt blijven zoals ze zijn. Houd bij het loslaten Ctrl (Cmd op een Mac) ingedrukt om haar te laten waar ze is en de nieuwe plaats als nog een bovenliggende plaats toe te voegen.

**Naar plaats verplaatsen…** boven de tegels doet hetzelfde zonder slepen: zoek de plaats, of kies het hoogste niveau. **Nieuwe plaats hier** opent de editor van een nieuwe plaats die al in de open plaats ligt.

Een verplaatsing is één wijziging, hoeveel plaatsen het ook zijn, met direct erna een **Maak ongedaan**. Een plaats kan niet in zichzelf worden gezet, of in een plaats die in haar ligt.

Titels volgen de verplaatsing. Een verplaatste plaats waarvan de titel uit de hiërarchie was opgebouwd, leeg was, of alleen haar naam was, krijgt een titel vanuit haar nieuwe plek, tenzij haar naam de plaatsen al noemt, zoals bij geïmporteerde namen vaak zo is (‘17 Bruton St., London, England’); die blijft met rust, zodat er niets dubbel in staat. Onder de verplaatste plaatsen worden titels die uit de hiërarchie waren opgebouwd ook opnieuw gemaakt (verplaats een county, en de titels van haar steden noemen de nieuwe staat); een titel die u zelf typte, een lege, of een die alleen de naam is blijft daar met rust. De melding zegt hoeveel titels eronder zijn bijgewerkt, en Maak ongedaan zet ook die terug. Verplaatsen vereist rechten als Redacteur of hoger. U kunt ook in het zijpaneel van een plaats, in de lijst **Bovenliggende plaatsen**, wijzigen waar ze bij hoort.

#### Labelmappen <a id="tag-folders"></a>

Sommige groepen plaatsen hebben niets met geografie te maken: de oceanen, plaatsen die niet meer bestaan, de plaatsen van een onderzoek naar één achternaam, plaatsen die u nog moet nakijken. Om ze bij elkaar te houden zonder een verzonnen plaats ‘Oceans’ om ze in te zetten, gebruikt u een label waarvan de naam met **Places:** begint (‘Places: Oceans’). Elk zo'n label is een map bovenaan in de hiërarchie, met de rest van het label als naam (‘Oceans’) en elke plaats met dat label erin. Maak het label in het zijpaneel van een plaats (**Labels**, dan **+**) of in de lijst Labels.

Sleep plaatsen naar een labelmap om ze het label te geven. Dat haalt ze niet uit de plaatsen waarin ze liggen: een plaats in een county en in de map ‘To check’ staat in beide. Sleep een plaats uit een labelmap (naar een plaats, of naar **Plaatsen**) om het label weg te halen, en **Nieuwe plaats hier** in een labelmap maakt een plaats met dat label. Elk is één wijziging met een **Maak ongedaan**.

Een labelmap geldt voor elke datum, dus ze blijft als **Tijdspanne selecteren** aan staat, maar erin zitten telt niet als in een plaats liggen: een plaats in een labelmap die in die jaren in geen plaats ligt, staat nog steeds bij de ontbrekende. Labels veranderen nooit de titel van een plaats. In Gramps op de computer zijn dezelfde labels er om de weergave Plaatsen op te filteren.

#### Een grenswijziging vastleggen <a id="recording-a-boundary-change"></a>

Grenzen verschuiven: Holland werd in 1840 gesplitst in Noord- en Zuid-Holland, een county valt in meer uiteen, Groot-Londen nam in 1965 delen van Middlesex, Kent, Surrey en Essex op. De bovenliggende plaats van elk dorp verandert op een datum, en vroeger kon u dat alleen vastleggen door elk dorp apart te bewerken.

Een verplaatsing met een datum doet het voor veel plaatsen tegelijk. Zet **Tijdspanne selecteren** aan, open de oude plaats, selecteer de dorpen die overgingen (Ctrl/Cmd+klik, of Ctrl/Cmd+A voor allemaal) en sleep ze naar hun nieuwe plaats. **Vanaf wanneer?** vraagt om de datum, met als begin het eerste jaar van de schuifregelaar; typ een maand of dag als u die weet (‘1 april 1840’). Vanaf die datum liggen de dorpen in de nieuwe plaats, en hun koppeling met de oude eindigt de dag ervoor. **Naar plaats verplaatsen…** heeft hetzelfde datumveld, en met de tijdspanne uit is het optioneel.

Hoe de oude koppeling eindigt hangt van haar datum af. Een koppeling zonder datum wordt ‘tot 31 maart 1840’, en ‘van 1600’ wordt ‘van 1600 tot 31 maart 1840’. Een koppeling met ‘omstreeks’, ‘voor’, één datum of een bereik kan niet netjes worden afgekapt, dus die plaats verandert helemaal niet: de melding zegt hoeveel er zo zijn gebleven, en ze blijven geselecteerd zodat u ze elk kunt openen. Een koppeling met de datum ‘1 januari 1’ wordt nooit beëindigd.

Komen de plaatsen uit een [labelmap](#tag-folders) of de map met ontbrekende namen, en niet uit hun oude plaats, dan eindigt de koppeling met een plaats van hetzelfde type als de nieuwe: county bij county, provincie bij provincie. Hiërarchieën van kerken, rechtbanken en andere typen blijven zoals ze zijn. Een dorp dat toen niet in een plaats van dat type lag wordt alleen toegevoegd, en de melding telt die ook.

Daarom zijn labelmappen de manier om de plaatsen te verzamelen van een wijziging die over grenzen heen gaat. Geef de dorpen het label ‘Places: To Greater London’ als u ze vindt; bent u klaar, open dan die map, selecteer ze allemaal, en sleep ze met de datum naar Groot-Londen. Ze verlaten de map, want uit een labelmap verplaatsen haalt het label weg.

Bij het loslaten Ctrl (Cmd op een Mac) ingedrukt houden voegt de nieuwe plaats vanaf die datum toe en beëindigt niets. Loslaten op **Plaatsen** beëindigt de koppeling met de oude plaats zonder er een toe te voegen. Elke grenswijziging is één wijziging, met een **Maak ongedaan**, en titels die de hiërarchie volgen worden bijgewerkt zoals bij elke verplaatsing.

#### Plaatstypen <a id="place-types"></a>

Het veld Type van elk niveau wordt ook uit Wikidata afgeleid, op basis van een tabel met zo'n 2700 klassen van bestuurlijke indelingen en nederzettingen uit de meeste landen (niet alleen de Amerikaanse indeling stad/county/staat/land). Een onbekende klasse laat Type leeg op het bevestigingsscherm, zodat u er zelf een kiest of typt.

#### Titels van opgezochte plaatsen <a id="titles-for-looked-up-places"></a>

Elk niveau dat de zoekopdracht maakt, krijgt een eigen naam en een titel
in de actieve plaatsopmaak van de stamboom. Zie
[Kaarten](Maps.nl#names-and-titles-from-wikidata) voor hoe namen, titels en
hun talen worden gekozen.

#### Doorzoekbare plaatstitels <a id="place-titles-you-can-search"></a>

Een plaats heeft zowel een **Naam** (‘Indianapolis’) als een opgeslagen
**Titel** (‘Indianapolis, Marion County, Indiana, United States’). De
plaatseditor toont beide. De tabel Plaatsen toont de opgeslagen titel, en
het zoekvak zoekt daarin, zodat zoeken op ‘Marion’ elke plaats vindt
waarvan de titel Marion County noemt, en de lijst toont waarom elke
plaats overeenkwam.

Verschilt de titel van die welke de actieve plaatsopmaak (zie **Voorkeuren**) uit de naam en de bovenliggende plaatsen zou opbouwen, dan verschijnen er onder het veld Titel twee keuzes: **Uw titel** en **Uit de naam en de bovenliggende plaatsen**, elk met de volledige tekst. Kies een van beide, en wissel terug als u zich voor het opslaan bedenkt. Dit gebeurt nadat een zoekopdracht in Wikidata bovenliggende plaatsen toevoegt aan een plaats die al een titel had, nadat een plaats naar een andere bovenliggende plaats is verplaatst, bij een titel van voor de hiërarchie van de plaats, of bij een plaats die zonder titel is opgeslagen (**Uw titel** zegt dat dan, en de lijst Plaatsen toont alleen de naam). De keuze verschijnt zodra de bovenliggende plaatsen zijn geladen, en niet als de twee titels al gelijk zijn.

Een nieuwe naam typen bouwt de titel voor u opnieuw op, zolang de titel
de naam nog volgde: leeg, alleen de naam, of een opnieuw opgebouwde titel.
Een titel die u zelf hebt getypt, blijft ongemoeid. De naam zelf blijft
alleen de eigen naam van de plaats, zodat automatische titels elders de
bovenliggende plaatsen niet herhalen.

Wilt u veel plaatsen tegelijk hun opgebouwde titel geven, selecteer ze dan in de lijst Plaatsen en gebruik **Titels** (zie [Veel plaatstitels opnieuw opbouwen](#rebuilding-many-place-titles)).

#### Titels in een plaats met een nieuwe naam <a id="titles-inside-a-renamed-place"></a>

Een plaats hernoemen verandert de titels van de plaatsen erin: wordt ‘Illinois Territory’ hernoemd tot ‘Illinois’, dan is ‘Springfield, Sangamon County, Illinois Territory’ verouderd. Slaat u de nieuwe naam op, dan krijgen de plaatsen erin waarvan de titel uit de naam en hiërarchie was opgebouwd de nieuwe titel. Het type van een plaats, haar alternatieve namen of haar bovenliggende plaatsen wijzigen doet hetzelfde.

Titels die u zelf typte, lege titels en titels die alleen de naam van de plaats zijn blijven met rust. Een melding zegt hoeveel titels zijn bijgewerkt, met een **Maak ongedaan** die alleen die titels terugzet; de nieuwe naam zelf blijft, en is vanuit de **Geschiedenis** van de plaats ongedaan te maken. Hiervoor zijn rechten als Redacteur of hoger nodig. Worden er bij het opslaan nog plaatsen geladen, dan blijven de titels erin zoals ze waren.

#### Alternatieve namen <a id="alternate-names"></a>

Onder **Details** van een plaats staan haar **Alternatieve namen**, die u kunt toevoegen, bewerken en verwijderen. Elk heeft een naam, een taal (zoals `en`, `fr` of `la`, of leeg) en een optionele datum voor wanneer de naam gold, bijvoorbeeld een oudere naam en de tijd waarin die werd gebruikt. Elke naam staat in een eigen vak met taal en datum, zodat duidelijk is welke datum bij welke naam hoort. Het detailpaneel toont ze onder **Alias**, en ze tellen mee bij het zoeken.

Plaatsen samenvoegen en bij Wikidata de naam vervangen voegen alternatieve namen voor u toe: een samenvoeging bewaart de namen van de plaats die verdwijnt, en een vervangen naam blijft als alternatief. Dat kan bijna-dubbele namen achterlaten, zoals ‘Indianapolis’ in twee talen of oude namen met de hele titel zoals ‘Indianapolis, Marion Co., IN’, die u hier nu kunt verwijderen.

Een titel gebruikt eerst de primaire naam en dan deze op volgorde: de eerste die op de datum geldt, in de taal van de plaatsopmaak. Hieronder staat wanneer een alternatieve naam in titels komt in plaats van de primaire.

#### Talen van plaatsnamen herstellen <a id="fixing-place-name-languages"></a>

Een titel gebruikt van elke plaats de eerste naam in de taal van de plaatsopmaak, zoals Gramps op de computer doet, te beginnen met de primaire naam. Heeft de primaire naam van een plaats een andere taal dan een van haar alternatieve namen, dan staat in titels de alternatieve. Eerdere versies van het vervangen van de naam met Wikidata lieten zulke plaatsen achter: de nieuwe naam kreeg de taal van Wikidata (‘en’), en de oude naam, zonder taal bewaard, bleef winnen.

**Hulpmiddelen > Talen van plaatsnamen corrigeren…** zoekt die plaatsen en toont wat er zou veranderen voordat er iets verandert. Het geeft elke primaire naam de taal van de plaatsopmaak. Het bouwt ook opgeslagen titels opnieuw op die de oude namen volgden, ook die van plaatsen verder omlaag waarin de naam van een herstelde plaats staat. Een titel die u zelf schreef blijft met rust.

Elke plaats wordt apart opgeslagen, dus elk is vanuit de **Geschiedenis** ervan ongedaan te maken. Plaatsen die iemand anders wijzigde nadat de lijst was getoond houden die wijzigingen.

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

#### Coördinaten plakken vanaf een kaartsite <a id="pasting-coordinates-from-a-map-site"></a>

Een paar ‘breedtegraad, lengtegraad’ plakken zoals Google Maps of
OpenStreetMap het kopiëren (`42.69861, 2.89556`), in een van beide vakken,
vult ze allebei in. Alles wat geen paar is, wordt gewoon geplakt. Eén
waarde met een decimale komma, zoals `42,5`, blijft ongemoeid in plaats
van te worden gesplitst in breedtegraad 42 en lengtegraad 5.

#### Plaatscode <a id="place-code"></a>

Het vak Code bevat een korte code voor de plaats, zoals een landcode (`GB`) of een postcode, hetzelfde veld als Code in de plaatseditor van Gramps op de computer.

#### Alternatieve locaties <a id="alternate-locations"></a>

Alternatieve locaties zijn adressen in oudere stijl voor een plaats: straat, buurt, stad, parochie, county, staat, postcode, land en telefoon. Gramps gebruikte ze voordat plaatsen een hiërarchie werden, en houdt ze om vast te leggen waar een plaats in andere tijden bij hoorde, zoals een vroegere parochie of county. Stambomen die uit GEDCOM of een oudere Gramps zijn geïmporteerd hebben ze vaak.

Voeg er een toe met ‘+ Een alternatieve locatie toevoegen’, vul de velden in die u wilt, en verwijder er een met ‘−’. Het is dezelfde lijst als op het overeenkomstige tabblad in Gramps op de computer, dus wijzigingen staan daar ook.

### Notitie <a id="note"></a>

Elk veld van een Notitie is te bewerken: de tekst en opmaak, het type, de privacy, de labels, en of ze vooraf is opgemaakt.

### Vooraf opgemaakte notities <a id="preformatted-notes"></a>

De schakelaar daarvoor in de notitie-editor is dezelfde instelling als het selectievakje in Gramps op de computer. Zet hem aan voor een notitie die met spaties en tabs is ingedeeld, zoals een transcriptie van een volkstelling in tabelvorm. Gramps houdt die indeling dan in verslagen, in plaats van de tekst opnieuw te laten doorlopen.

Zolang hij aan staat gebruikt de editor een lettertype met vaste breedte en breekt hij lange regels niet af, zodat kolommen tijdens het typen recht onder elkaar staan, net zoals de notitie bij haar record wordt getoond. De toets Tab typt een tab in plaats van naar het volgende veld te gaan; Shift+Tab gaat nog wel terug uit de editor.

### Een notitie opmaken <a id="formatting-a-note"></a>

De tekst van een notitie bewerkt u met een editor voor opgemaakte tekst. De werkbalk heeft vet, cursief, onderstrepen, doorhalen, superscript, subscript, markeren en tekstkleur, plus een knop die opmaak wist, en ongedaan maken/opnieuw. Ctrl/Cmd+B, I en U werken zoals gewoonlijk, Ctrl/Cmd+Shift+H markeert, en enkele verkorte vormen werken tijdens het typen: `**bold**`, `_italic_`, `~~struck~~` en `==highlighted==`. Een enkele `*` blijft met rust, zodat geboortetekens als `*1850` blijven zoals getypt.

Opmaak wordt opgeslagen zoals Gramps het doet (de eigen opgemaakte tekst van de notitie), niet als HTML of Markdown. Een notitie die hier is opgemaakt ziet er in Gramps op de computer en in Gramps Web hetzelfde uit, en andersom. Opmaak die die programma's kennen maar deze werkbalk niet biedt, zoals lettertype en tekengrootte, wordt getoond en blijft als u de tekst eromheen bewerkt.

Notities zijn per regel ingedeeld, zoals in Gramps: Enter begint een nieuwe regel, en een witregel is gewoon een lege. Er zijn geen koppen of lijsten, omdat een Gramps-notitie die niet kan opslaan.

### Links in een notitie <a id="links-in-a-note"></a>

De linkknop maakt van de geselecteerde tekst een link naar een webpagina. De knop met een persoon en een pijl ernaast verwijst naar een record in de stamboom: kies het recordtype (Persoon, Gezin, Gebeurtenis, Plaats, Bron, Citaat, Opslagplaats, Media of Notitie) en zoek het. Is er tekst geselecteerd, dan wordt die de link; zo niet, dan wordt de naam van het record als link ingevoegd. Het zijn dezelfde recordlinks als de notitie-editor van Gramps op de computer maakt.

Op een recordlink in een notitie klikken opent dat record. Weblinks openen in een nieuw tabblad.

### Afbeeldingen in een notitie <a id="pictures-in-a-note"></a>

De afbeeldingsknop zet een afbeelding tussen de tekst: kies een bestaand mediaobject of upload een nieuwe. De afbeelding komt op de regel waar de cursor stond, kan ergens anders heen worden gesleept en wordt verwijderd als elk teken.

De afbeelding wordt opgeslagen zoals Gramps Web het doet: als link naar het mediaobject, dus Gramps op de computer toont haar als link. Op een afbeelding in een notitie klikken opent haar mediarecord.

## Wat gedeeltelijk bewerkbaar is, per type <a id="whats-partially-editable-by-type"></a>

### Media

#### Wat u kunt bewerken <a id="what-you-can-edit"></a>

De knop **Bewerken** opent het venster om media te bewerken, met het pad, de beschrijving, datum, privacy en kenmerken van het item. Het bestandstype en de controlesom blijven zoals de server ze bij het uploaden bepaalde. Citaten, notities en labels bewerkt u in dezelfde onderdelen met gerelateerde records als bij elk ander recordtype.

#### Mediapad <a id="media-path"></a>

Het pad zegt waar het bestand staat, ten opzichte van de mediamap van de stamboom, zoals in Gramps op de computer. Het wijzigen laat het media-item naar een ander bestand verwijzen; het bestand zelf wordt niet verplaatst of hernoemd. Gebruik het voor een item waarvan het bestand op de server is verplaatst of hernoemd. Staat er niets op het nieuwe pad, dan toont het item geen afbeelding.

#### Kenmerken van media <a id="media-attributes"></a>

Kenmerken zijn extra feiten over het bestand, als paren van type en waarde, zoals een fotograaf, een auteursrecht of een archiefverwijzing. Voeg ze toe, wijzig of verwijder ze in het bewerkvenster met **+ Kenmerk toevoegen**. Opgeslagen kenmerken staan in het onderdeel Kenmerken van het zijpaneel van het media-item.

#### Grote afbeeldingen verkleinen <a id="shrinking-large-images"></a>

Voegt u een grote afbeelding toe, van meer dan 5 MB of meer dan 5000 pixels aan de langste kant, dan vraagt gramps-connect het eerst. U kunt het origineel houden, of een kleinere kopie uploaden van 4000, 2500 of 1600 pixels aan de langste kant. Het venster toont hoe groot elke keuze wordt. Dit geldt hoe u de afbeelding ook toevoegt: op de app slepen, de bestandskiezer, de medialijst van een record, **Afbeelding invoegen** in een notitie of de foto's van een verhaal.

Een kleinere kopie is ruim genoeg voor alles wat op het scherm wordt bekeken, zoals een kaartoverlay, een foto op een dia van een verhaal of een afbeelding in een notitie, en ze laadt overal veel sneller. Houd het origineel als kleine details tellen, zoals kleine lettertjes op een gescand document.

Het verkleinen gebeurt in uw browser, voordat er iets wordt verstuurd. De kopie houdt de indeling van de afbeelding (een PNG houdt zijn doorzichtigheid), en een JPEG houdt zijn fotogegevens, zoals opnamedatum, camera en locatie. Voegt u meer grote afbeeldingen tegelijk toe, dan geldt één vraag voor allemaal. Het venster onthoudt uw laatste keuze, en **Annuleren** uploadt niets. Gewone telefoonfoto's zijn klein genoeg, daarbij wordt niets gevraagd.

#### De datum van media <a id="the-media-date"></a>

De datum van een media-item is wanneer de foto is genomen (of het document geschreven), zoals in Gramps op de computer. Het bewerkvenster zegt dat onder het veld Datum.

Gebruik voor een scan de datum van het origineel, niet de dag waarop hij is gescand. Toont een foto iets wat op een ander moment gebeurde, zoals een latere foto van een eerdere bruiloft, houd dan hier de eigen datum van de foto en koppel de foto aan die gebeurtenis. De gebeurtenis heeft haar eigen datum.

#### Bestanden in de browser bekijken <a id="viewing-files-in-the-browser"></a>

Foto's openen op volle grootte als u erop klikt. Een Media- (of Uitvoer-)
item waarvan het bestand een PDF, video, audio, SVG of tekstachtig formaat
is (HTML, JSON, platte tekst, CSV, GEDCOM, KML/XML, ...) krijgt in plaats
daarvan een knop Bekijken, die het bestand in de browser opent in plaats
van een download te vereisen.

HTML-voorbeelden worden afgeschermd weergegeven (zonder scripts), zodat de
opmaak van een gemaakt verslag zichtbaar is zonder dat er ooit iets in
wordt uitgevoerd. Bronnen die via een relatief pad zijn gekoppeld, laden
echter niet, omdat alleen dat ene bestand beschikbaar is, geen map met
bestanden ernaast.

#### Inzoomen op een foto <a id="zooming-a-photo"></a>

De schermvullende fotoweergave heeft rechtsboven knoppen om uit te zoomen (−) en in te zoomen (+), naast Downloaden. Elke klik zoomt anderhalf keer, naar het midden van het scherm, tot 8 keer de passende grootte.

U kunt ook zoomen met het muiswiel of door te knijpen, naar de plek die u aanwijst, of dubbelklikken om in te zoomen en nog eens om terug te gaan. De toetsen + en − zoomen ook, en 0 past de foto weer op het scherm.

Bent u ingezoomd, sleep dan de foto (of gebruik de pijltoetsen) om eroverheen te gaan. Ze stopt bij haar randen, dus u kunt haar niet van het scherm verliezen.

Klik op het donkere deel om de foto, op de sluitknop, of druk op Escape om de weergave te sluiten. Op de foto zelf klikken sluit haar niet.

#### Door de foto's van een record bladeren <a id="going-through-a-records-photos"></a>

Opent u een foto van een persoon, een citaat of een ander record met meer foto's, dan heeft de schermvullende weergave links en rechts pijlknoppen voor de vorige en volgende foto. De pijltoetsen links en rechts doen hetzelfde. Na de laatste foto komt de eerste weer, en linksboven staat waar u bent, zoals ‘2 / 5’.

Alleen foto's tellen mee. Pdf's, video's en andere bestanden opent u nog met hun eigen knop Beeld. De afbeeldingen van een blogbericht werken net zo.

Zolang u bent ingezoomd gaan de pijltoetsen over de foto; druk op 0 om haar weer op het scherm te passen, of gebruik de knoppen. De knoppen zijn verborgen terwijl u iemand op een foto aanwijst.

#### Een bestand downloaden <a id="downloading-a-file"></a>

Elk media-item heeft een knop Downloaden, in dezelfde rij als Beeld (en Landkaart, bij een kaartoverlay). Bestanden die de browser helemaal niet kan tonen, zoals een zip, hebben hem ook, als enige manier om bij het bestand te komen. Items in Uitvoer hebben Downloaden op dezelfde plek, naast Beeld; na het downloaden wordt gevraagd of het gemaakte bestand moet blijven. Verhalen en blogberichten hebben hun knop Downloaden ook in die rij, dus hij staat altijd onder de titel van het record, naast de knop die het record toont.

De schermvullende fotoviewer en de bestandsviewer hebben ook een knop
Downloaden in de rechterbovenhoek, naast de sluitknop. Die slaat het
bestand op dat al op het scherm staat, zodat niets twee keer wordt
opgehaald.

Het bestand wordt opgeslagen onder de oorspronkelijke naam: de naam die
een gegenereerd verslag of export kreeg, anders de eigen bestandsnaam uit
het opgeslagen pad (zonder mappen), anders de handle van het record.

## Werken met veel records <a id="working-with-many-records"></a>

### Meerdere records selecteren <a id="selecting-several-records"></a>

Klik op een rij om hem te selecteren. Ctrl/Cmd+klik voegt nog een rij
toe of haalt hem weg, en Shift+klik selecteert elke rij tussen de laatste
waarop u klikte en deze, hoe ver ze ook uit elkaar liggen. Als u even
boven de lijst blijft hangen, verschijnt hier een geheugensteuntje voor.

Met twee geselecteerde rijen toont het rechterpaneel ze naast elkaar, met Samenvoegen, Verwijderen, Label en Privacy erboven. Met drie of meer toont het wat er is geselecteerd (de eerste 100, dan hoeveel er nog meer zijn) met Verwijderen, Label en Privacy. Elk heet zoals in zijn eigen kop: een persoon bij naam, een gebeurtenis bij type en datum (bijv. ‘Geboorte: 1990’).

### Hoe twee geselecteerde personen verwant zijn <a id="how-two-selected-people-are-related"></a>

Bij Personen zegt één regel, net onder de knoppen boven in het rechterpaneel, hoe personen verwant zijn, in dezelfde woorden als Gramps. Is er één persoon geselecteerd, dan gaat het om de verwantschap met uw [centrale persoon](Search-and-Filters.nl#relationship-to-your-home-person). Kies een tweede (Ctrl/Cmd+klik) en dezelfde regel, onder Samenvoegen, Verwijderen en Label, zegt hoe de tweede die u koos verwant is aan de eerste: ‘Xena Cousin is Hal Home's first cousin once removed’. **Netwerk** opent het venster Verwantschap voor die twee (zie hieronder).

De regel is altijd even hoog, dus de knoppen erboven en de gegevens eronder blijven op hun plek terwijl u door de lijst gaat. Een zin die te lang is voor het paneel wordt afgekapt; wijs hem aan om hem helemaal te lezen.

Het zoeken gebeurt in gramps-web-api en volgt ouders, kinderen, broers en zussen en huwelijken tot 15 stappen, dus aangetrouwde familie en verbanden via huwelijken tellen ook. Is er daarbinnen niets, dan zegt de regel dat ze niet verwant zijn.

### Het venster Verwantschap <a id="the-relationship-window"></a>

De grafiek van hoe twee personen verwant zijn opent in een zwevend venster, zoals Externe zoekopdracht: de zin, en daaronder de personen ertussen, dezelfde grafiek als de [verwantschapsgrafiek](Charts.nl#relationship-chart), met bladerknoppen als er meer dan één verband is. Klik op iemand in de grafiek om die te openen, of op de Landkaart, Tijdlijn of Boom te zien.

Het venster blijft bij de twee personen waarvoor het is geopend terwijl u door de app gaat, zodat u het verband in beeld kunt houden terwijl u de personen erop onderzoekt. Er is één venster Verwantschap: het voor een ander paar openen schakelt het daarnaar over. Versleep het aan de titelbalk, wijzig de grootte aan elke rand of hoek, dubbelklik op de titel om het te maximaliseren, of minimaliseer het tot een knopje onder in het scherm. Plek en grootte worden onthouden.

### Alles selecteren wat een lijst toont <a id="selecting-everything-a-list-shows"></a>

Ctrl/Cmd+A (als u niet in een vak aan het typen bent) selecteert elke rij
van de lijst: alles wat uw huidige zoekopdracht of filter toont, of de
hele lijst als er geen is. Bij een grote lijst die nog laadt, toont het
paneel ‘Selecteren… 12.000 van 48.000’ en wordt de selectie voltooid zodra
elke rij binnen is.

Zo verwijdert u alles wat een filter vindt, geeft u het een label of maakt u het privé: filter, druk op Ctrl/Cmd+A, en dan op Verwijderen, Label of Privacy.

### Een verwijdering ongedaan maken <a id="undoing-a-delete"></a>

Nadat u een record met de knop **Verwijderen** hebt verwijderd, zegt een melding onder in het scherm wat er is verwijderd, met een link **Maak ongedaan**. Ze blijft ongeveer 12 seconden. Ongedaan maken brengt het record terug met elke verwijzing ernaar die bij het verwijderen was opgeruimd, en elk record dat mee was verwijderd (zoals de citaten van een verwijderde bron), allemaal in één stap.

Een verwijderde plaats terughalen zet ook de plaatsen terug die erin lagen, en die het verwijderen naar de plaats erboven had verplaatst. Heeft iemand intussen een van die records gewijzigd, dan gaat het niet door en zegt de melding dat.

Discussies en Uitvoer hebben dit niet: hun berichten en verslagnotities worden apart verwijderd. Hun bevestigingsvenster zegt dat.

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

Anders dan bij het verwijderen van één record kan een bulkverwijdering nog [niet ongedaan worden gemaakt vanuit Gramps Connect](#what-cant-be-undone-yet).

### Veel records labelen <a id="tagging-many-records"></a>

**Label** voegt aan elk geselecteerd record een label toe, of haalt er met **Label verwijderen** een weg. Bij toevoegen kunt u ook een nieuwe naam geven, en dan wordt het label gemaakt. De hele selectie verandert als één wijziging op de server: het gebeurt helemaal of helemaal niet, en staat als één item in de geschiedenis van de stamboom. Na afloop zegt een melding hoeveel records zijn gewijzigd en hoeveel het label al hadden (of niet hadden).

Bij meer dan 500 records draait het op de achtergrond op de server, en toont het venster hoe ver het is. Halverwege annuleren kan niet, omdat het één wijziging is.

### Veel records privé of openbaar maken <a id="making-many-records-private-or-public"></a>

**Privacy**, naast Label, maakt elk geselecteerd record privé of openbaar, als één zelfde wijziging. Privérecords zijn verborgen voor gebruikers met de rol Gast. Alleen elk record zelf verandert, niet de verwijzingen en andere details erin, net als bij de schakelaar Privé in de editor van een record.

Label en Privacy vereisen Gramps Web API 3.26 of later, en zijn er niet in de lijst Labels, omdat een label geen label kan krijgen of privé kan zijn.

### Veel plaatstitels opnieuw opbouwen <a id="rebuilding-many-place-titles"></a>

**Titels**, naast Privacy in de lijst Plaatsen, geeft elke geselecteerde plaats de titel die is opgebouwd uit haar naam en de plaatsen waarin ze ligt, in de plaatsopmaak die in **Voorkeuren** is gekozen. Het is de keuze **Uit de naam en de bovenliggende plaatsen** van de editor, voor honderden plaatsen tegelijk: handig als titels in de loop der jaren met de hand zijn getypt, in uiteenlopende stijlen zijn geïmporteerd, of zijn geschreven voordat de plaatsen een hiërarchie hadden.

Om een groep te herstellen filtert u de lijst Plaatsen (bijvoorbeeld op één land, of een zoekopdracht), drukt u op Ctrl/Cmd+A om ze allemaal te selecteren, en dan op **Titels**. Een lijst toont van elke plaats de titel nu en de nieuwe titel voordat er iets wordt opgeslagen. Plaatsen die de opgebouwde titel al hebben, en plaatsen zonder naam, worden weggelaten. Titels die u zelf typte worden ook vervangen, dus kijk de lijst eerst na.

Alle titels worden als één wijziging opgeslagen, met direct erna een **Maak ongedaan**, en ongedaan maken vanuit de **Geschiedenis** van een van die plaatsen zet ze allemaal terug. Wijzigt iemand anders een van de plaatsen terwijl u de lijst bekijkt, dan wordt er niets opgeslagen en kunt u het opnieuw proberen. Titels vereist rechten als Redacteur of hoger.

### Een sjabloon kiezen voor veel bronnen <a id="choosing-a-template-for-many-sources"></a>

**Sjabloon**, naast Privacy in de lijst Bronnen, kiest het citaatsjabloon voor elke geselecteerde bron, zodat al hun citaten op dezelfde manier worden geschreven. Het is het **Sjabloon** bij het Opgemaakte citaat van een bron, voor veel bronnen tegelijk: filter of doorzoek de lijst Bronnen (bijvoorbeeld op ‘Gazette’), druk op Ctrl/Cmd+A om ze allemaal te selecteren, en dan op **Sjabloon**.

Kies een sjabloon en druk op **Toepassen**. Het vervangt elk sjabloon dat die bronnen eerder kozen; een citaat dat zijn eigen koos houdt dat. **Zonder eigen sjabloon** haalt hun keuze weg, zodat ze het sjabloon voor hun soort bron gebruiken, of anders de standaard van de stamboom (zie [Een sjabloon voor elke soort bron](Citations.nl#a-template-for-each-kind-of-source)).

Alle bronnen veranderen als één wijziging, met direct erna een **Maak ongedaan**, en ongedaan maken vanuit de **Geschiedenis** van een van die bronnen zet elk sjabloon terug. Bronnen die het sjabloon al hebben blijven met rust. Wijzigt iemand anders intussen een van de bronnen, dan wordt er niets opgeslagen en kunt u het opnieuw proberen. Sjabloon vereist rechten als Redacteur of hoger.

## Dubbele records samenvoegen <a id="merging-duplicate-records"></a>

Elk soort record behalve Label kan worden samengevoegd: selecteer twee
records van hetzelfde soort (ctrl/cmd+klik in een lijst) en kies daarna
Samenvoegen.

### Welk record blijft <a id="which-record-survives"></a>

Kies welk record blijft. De eigen bepalende velden ervan (naam, titel,
datum enz., afhankelijk van het soort) worden behouden en die van het
andere vervallen, terwijl lijstachtige dingen zoals notities, citaten,
media en attributen uit beide worden samengevoegd.

Na het samenvoegen is het record dat bleef geselecteerd, dus het zijpaneel toont het samengevoegde resultaat.

### Een samenvoeging ongedaan maken <a id="undoing-a-merge"></a>

Een melding na het samenvoegen zegt wat waarmee is samengevoegd, met een link **Maak ongedaan**. Die zet in één stap beide records terug zoals ze waren, met alles wat naar het verwijderde verwees weer daarnaartoe. Had het samenvoegen ook de naam van de andere plaats uit de alternatieve namen gehaald, dan wordt dat mee teruggedraaid.

Is een van de records na het samenvoegen gewijzigd (door u of iemand anders), dan stopt het ongedaan maken en zegt het dat, in plaats van die wijziging te overschrijven.

### Twee plaatsen uit elkaar houden <a id="telling-two-places-apart"></a>

Bij het samenvoegen van plaatsen toont elke keuze de opgeslagen Titel van de plaats precies zoals hij is, niet de titel die uit de bovenliggende plaatsen is opgebouwd. Twee dubbele plaatsen geven uit hun hiërarchie meestal dezelfde titel, dus aan de opgeslagen Titel (met de ID) houdt u ze uit elkaar.

### De naam van de andere plaats <a id="the-other-places-name"></a>

Gramps bewaart de naam van de plaats die verdwijnt als alternatieve naam van de plaats die blijft. Dat klopt als het echt een andere naam voor de plaats is, maar niet als het een spelfout is (‘Kentuky’) of dezelfde naam anders geschreven (‘indiana’, ‘, , Indiana’), die dan voorgoed zou blijven.

Als de namen verschillen, vraagt het samenvoegvenster daarom of de naam **als alternatieve naam behouden** moet blijven. Het vakje is eerst uit als de twee namen op hoofdletters, spaties en leestekens na gelijk zijn, en anders aan. Vink het uit en de naam wordt direct na het samenvoegen weer uit de alternatieve namen gehaald. Dat is een tweede wijziging, dus de Geschiedenis noemt haar apart van het samenvoegen.

### Verwijzingen naar het samengevoegde record <a id="references-to-the-merged-record"></a>

Elke andere verwijzing naar het record dat niet blijft, wordt omgezet naar
het record dat wel blijft, voordat het wordt verwijderd.

### Gezinnen met verschillende ouders <a id="families-with-different-parents"></a>

Gezin is het enige soort waarvan de twee records het over een ouder
oneens kunnen zijn. Gebeurt dat, dan wordt u per rol (vader/moeder)
gevraagd welke kant u wilt behouden.

### Labels samenvoegen <a id="merging-tags"></a>

Gramps zelf kan geen labels samenvoegen, dus de app doet het zelf: alles met het vervallen label krijgt het label dat blijft, en het vervallen label wordt daarna verwijderd. Het is toch één wijziging, die helemaal of helemaal niet gebeurt, met dezelfde **Maak ongedaan** als andere samenvoegingen.

## Bewerkingsgeschiedenis bekijken <a id="viewing-edit-history"></a>

Elk record heeft een knop Geschiedenis naast de links Kaart/Tijdlijn/
Netwerk. Die opent een logboek van de wijzigingen van dat record (wie elke
wijziging deed, wanneer, en of het een toevoeging, wijziging of
verwijdering was), nieuwste eerst, per pagina.

Klik op een item om precies te zien wat er veranderde: een vergelijking
vóór/na per veld, niet alleen het feit dat er iets veranderde.

Dit is de aanvulling achteraf op live synchronisatie (zie
[Architectuur](Architecture.nl#live-sync)), die bewerkingen alleen toont
wanneer ze binnenkomen. Beide lezen uit hetzelfde transactielogboek van
`gramps-web-api`.

### Een wijziging ongedaan maken vanuit de Geschiedenis <a id="undoing-a-change-from-history"></a>

Redacteuren en hoger zien bij elk item in de Geschiedenis van een record een knop **Maak ongedaan**. Die neemt de hele wijziging terug waar dat item bij hoorde, niet alleen het deel van dit record: ‘Move 15 places into London’ ongedaan maken vanuit een van die plaatsen zet ze alle 15 terug. Voordat er iets gebeurt, zegt een kort venster wat de wijziging was, wie haar wanneer maakte, en hoeveel records het betrof.

Een wijziging kan alleen ongedaan worden gemaakt zolang haar records nog bevatten wat ze achterliet. In de Geschiedenis van één record is dat meestal het nieuwste item: elk item eronder wijzigde hetzelfde record, en er kwam een nieuwere wijziging na. Maak eerst de nieuwere ongedaan, de nieuwste eerst, en elk eronder komt dan aan de beurt. Kan een wijziging nog niet ongedaan worden gemaakt, dan noemt het venster de records die sindsdien zijn gewijzigd en blijft de knop uit.

Een wijziging die een record toevoegde ongedaan maken verwijdert dat record weer, dus dat wordt geweigerd als er inmiddels andere records naar verwijzen, bijvoorbeeld een gezin waaraan de nieuwe persoon als kind is toegevoegd. Het venster noemt ze.

Het ongedaan maken is zelf een wijziging in de Geschiedenis, en de melding erna heeft een eigen Maak ongedaan, die de wijziging weer terugzet.

### Wijzigingen van voor Gramps Connect <a id="changes-from-before-gramps-connect"></a>

Records die met een import binnenkwamen, zoals een back-up van Gramps of een GEDCOM-bestand, hebben in de Geschiedenis geen item voor de import zelf. De laatste rij van de Geschiedenis toont dan wanneer het record het laatst is gewijzigd voordat Gramps Connect het bijhield: ‘Laatst gewijzigd voordat de geschiedenis van Gramps Connect begon’, met de datum.

Bij een back-up van Gramps is dat de eigen datum van de laatste wijziging van het record uit het bestand. Had het bestand die niet, dan is het de tijd van de import. De rij blijft na latere bewerkingen gelijk, dus u ziet nog steeds de datum die het record had toen het binnenkwam, en hoeft daarvoor de kolom Laatst gewijzigd niet te tonen.

De rij verschijnt niet bij records die in Gramps Connect zijn toegevoegd, want hun geschiedenis begint al met ‘Toegevoegd’.

### Toegevoegde en verwijderde items <a id="added-and-removed-items"></a>

Als een bewerking een heel item aan een lijst toevoegt of er een verwijdert
(een weblink, een attribuut, een adres, een gebeurtenisverwijzing), toont de
vergelijking dat item op één regel met de ingevulde velden, bijvoorbeeld
`path: https://en.wikipedia.org/wiki/George_VI, desc: Wikipedia`.

Lege velden worden weggelaten, typen en datums worden met hun naam getoond,
en een privé-item is als privé gemarkeerd.

### Wat nog niet ongedaan kan worden gemaakt <a id="what-cant-be-undone-yet"></a>

De meeste wijzigingen kunnen direct nadat ze zijn gemaakt ongedaan worden gemaakt, vanuit de melding erna, of later vanuit de Geschiedenis van een record (zie [Een wijziging ongedaan maken vanuit de Geschiedenis](#undoing-a-change-from-history)). Een record dat is verwijderd heeft geen knop Geschiedenis meer om vanuit te beginnen, dus een bulkverwijdering kan nog niet vanuit Gramps Connect worden teruggehaald, en één verwijdering ook niet zodra haar melding weg is. De server bewaart wel elke wijziging, ook verwijderingen, in de geschiedenis van de stamboom. Zie [Roadmap en bekende beperkingen](Roadmap.nl) voor hoe het daarmee staat.

## Algemene tekortkomingen <a id="cross-cutting-gaps"></a>

### Sommige keuzelijsten voor een type nemen geen eigen waarden aan <a id="some-type-dropdowns-dont-take-custom-values"></a>

De typen van plaatsen, gebeurtenissen, notities, opslagplaatsen en kenmerken stellen ingebouwde en gebruikte typen voor en nemen uw eigen aan (zie [Een type kiezen](#choosing-a-type)), en het type van een weblink ook. Het relatietype van een gezin, het type en de herkomst van een naam, de relatie van een kind met elke ouder, de rol bij een gebeurtenis en het mediatype bij een opslagplaats zijn keuzelijsten met alleen de ingebouwde waarden van Gramps, dus daar kan nog geen eigen waarde worden ingevoerd.

### Gelijktijdige bewerkingen worden opgemerkt, niet samengevoegd <a id="concurrent-edits-are-caught-not-merged"></a>

Als een record op de server is gewijzigd nadat u het bewerkformulier
opende (door iemand anders, of in een ander tabblad van uzelf), wordt
opslaan met een fout geweigerd in plaats van de andere wijziging
ongemerkt te overschrijven. Er is nog geen manier om te zien wat er
veranderde of de twee bewerkingen samen te voegen; u moet het formulier
opnieuw openen en uw wijziging opnieuw doen.

Zie [Roadmap en bekende beperkingen](Roadmap.nl) voor hoe ver het werk
hieraan is.
