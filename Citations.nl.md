<!-- translated-from-sha: 4c5154d9ffa5 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Citations) · [Deutsch](Citations.de) · [Español](Citations.es) · [Français](Citations.fr)*
<!-- wiki-i18n:available-in:end -->

# Citaten

Hoe Gramps Connect een citaat als tekst uitschrijft, hoe een citaat dat van een website is gekopieerd een Bron en een Citaat wordt, en hoe u eigen sjablonen maakt. De (i) in een cirkel naast **Opgemaakt citaat** van een Citaat of Bron opent deze pagina.

Een **citaatsjabloon** doet twee dingen. Het *schrijft* een citaat uit de velden van de Bron en het Citaat, en het *leest* een citaat dat van een website is geplakt terug in die velden. Eén sjabloon per website doet beide, dus er een toevoegen leert Gramps Connect de citaten van die site te tonen en te herkennen.

## Wat u ziet <a id="what-you-see"></a>

### Opgemaakt citaat <a id="formatted-citation"></a>

Een geselecteerd Citaat begint met **Opgemaakt citaat**: de bron uitgeschreven als verwijzing, met op de regel eronder de pagina, datum en betrouwbaarheid, zoals Gramps de eindnoten van een verslag afdrukt:

```
Smith, John, "Parish Registers", London, 1890, (PR)
    p. 12 - 1 May 1890 [High]
```

Een Bron toont dezelfde eerste regel als **Opgemaakte bron**. **Kopiëren** zet de tekst op het klembord, klaar om in een verhaal, een notitie of een e-mail te plakken. Opgemaakte en gewone tekst worden samen gekopieerd: een tekstverwerker of e-mail houdt cursief en vet, en elders krijgt u de gewone woorden. Datums volgen de datumnotatie van de stamboom (Voorkeuren > **Datums**).

### Geschreven met een sjabloon, of zoals geplakt <a id="written-with-a-template-or-as-pasted"></a>

De tekst van een citaat ontstaat op een van twee manieren:

- **Met een sjabloon**: geschreven uit de velden van de bron en het citaat. De tekst volgt elke latere bewerking van die velden.
- **Zoals geplakt**: de tekst waaruit het citaat is geplakt, precies zoals die was (zie [Zoals geplakt](#as-pasted)).

Het eerste hiervan dat van toepassing is bepaalt welke:

1. Een keuze voor **alleen dit citaat** (een sjabloon, of Zoals geplakt).
2. Een sjabloon dat voor **deze bron** is gekozen, en dus voor al haar citaten.
3. Een citaat met geplakte tekst waarvoor niets is gekozen wordt **zoals geplakt** getoond.
4. Het sjabloon dat in Voorkeuren is ingesteld voor de **soort** van de bron, het mediatype van haar opslagplaats (zie [Een sjabloon voor elke soort bron](#a-template-for-each-kind-of-source)).
5. Het **Standaard weergavesjabloon** van de stamboom, in Voorkeuren.

Een korte grijze regel onder de tekst zegt altijd welke het is:

| De regel zegt | Betekenis |
|---|---|
| Zoals geplakt: precies getoond zoals ingevoerd, alleen voor dit citaat. | het citaat wordt met zijn geplakte tekst getoond |
| Geschreven met het sjabloon van de stamboom (Verouderd). | er is niets gekozen voor het citaat of zijn bron |
| Geschreven met het sjabloon Find a Grave, voor deze bron ingesteld. | de bron koos een sjabloon |
| Geschreven met het sjabloon Krant, ingesteld voor bronnen van het type Krant. | er is niets gekozen, en de stamboom stelt een sjabloon in voor deze soort bron |
| Geschreven met het sjabloon Find a Grave, alleen voor dit citaat ingesteld. | dit citaat koos zijn eigen |
| Voor deze bron ingesteld op ‘…’, dat deze stamboom niet heeft, … | het sjabloon dat daar staat is hernoemd of verwijderd, dus dat voor haar soort, of anders dat van de stamboom, wordt gebruikt |

### Citaatdatums in lijsten <a id="citation-dates-in-lists"></a>

De lijst Citaten heeft een kolom **Datum**, de datum die bij elk citaat is vastgelegd (bijvoorbeeld die van de inschrijving in een register), in de datumnotatie van de stamboom. Klik op de kop om erop te sorteren.

**Verwijzingen vanuit** bij een Bron toont haar citaten met hun pagina en datum, zodat verschillende citaten van dezelfde bron makkelijk uit elkaar te houden zijn. De titel van de bron zelf staat er niet bij, want dat is het record dat u bekijkt. Citaten die ergens anders onder **Verwijzingen vanuit** staan (bij een Notitie of een Media-item) tonen hun datum na de titel en pagina van de bron.

### Betrouwbaarheid <a id="confidence"></a>

Bij het bewerken van een citaat is **Betrouwbaarheid** een lijst met de vijf niveaus van Gramps: Heel laag, Laag, Normaal, Hoog en Heel hoog. Een nieuw citaat begint op Normaal, zoals in Gramps op de computer. Normaal wordt in de opgemaakte tekst weggelaten, en elk ander niveau staat tussen haken na de pagina en datum.

### Wie het kan wijzigen <a id="who-can-change-it"></a>

Iedereen die een citaat kan zien, ziet de opgemaakte tekst, **Kopiëren** en deze (i). **Sjabloon**, **De tekst ervan plakken** en een nieuw citaat plakken wijzigen records, dus die verschijnen alleen voor wie ze mag bewerken (Redacteuren, Eigenaren en Beheerders). Het standaard weergavesjabloon, de eigen sjablonen van de stamboom, de citaatelementen en hoe geplakte citaten worden herkend, en de sjablonen per soort bron, zijn instellingen van de stamboom, op het tabblad **Citaten** van Voorkeuren: iedereen kan ze zien, en een Eigenaar of Beheerder van de stamboom kan ze wijzigen.

## Een citaat van een website plakken <a id="pasting-a-citation-from-a-website"></a>

### Een citaat plakken <a id="paste-a-citation"></a>

Websites zoals FamilySearch en Find a Grave geven u een kant-en-klaar citaat (‘Copy Citation’). Zo maakt u er een Bron en een Citaat van:

- Klik in de editor van een nieuw citaat bovenaan op **Een citaat plakken…** (‘Een citaat van een website gekopieerd? Plak het om dit in te vullen.’). De editor opent via **Een citaat toevoegen** in de lijst Citaten, via het menu Toevoegen, of via Citaten **+** > **Citaat aanmaken** bij een record.
- Of kies bij Citaten **+** van een record **Een citaat plakken…** naast **Citaat aanmaken**.

Plak het citaat in het vak. Er is nog niets gemarkeerd; de regel onder het vak zegt waar het op lijkt (zie hieronder).

### De elementen markeren <a id="marking-its-elements"></a>

De geplakte tekst werkt als met een markeerstift: u markeert elk stuk met het [citaatelement](#citation-elements) dat het is, zoals **Titel**, **Webadres** of **Wat het record is**. Markeringen voor de Bron zijn blauw en die voor het Citaat oranje, elk met de naam van het element erboven.

- **Een stuk markeren**: selecteer het en klik in de werkbalk op zijn element. Spaties en komma's aan het begin en eind van de selectie vallen erbuiten.
- **Een markering wijzigen**: klik erin en kies een ander element of **Markering verwijderen**. Elk element bevat één stuk, dus het opnieuw markeren verplaatst het.
- **De tekst bewerken** kan gewoon in het vak. Markeringen gaan mee: typen in een markering maakt haar langer, typen ervoor schuift haar op, en een bewerking over de rand van een markering heen haalt die weg.
- **Markeringen wissen** begint opnieuw.

### Lijkt op, en In elementen splitsen <a id="looks-like-and-split-into-elements"></a>

Terwijl u plakt of typt, zegt de regel onder het vak op welk sjabloon de tekst lijkt, bijvoorbeeld Find a Grave met 23%. Het percentage is hoeveel van de tekst uit de eigen woorden van dat sjabloon bestaat. Er wordt niets gemarkeerd tot u op **In elementen splitsen** klikt; dan wordt de tekst gemarkeerd zoals dat sjabloon haar leest. Er na een bewerking weer op klikken markeert opnieuw.

De lijst heeft hoogstens drie groepen:

- **Uit uw eerdere citaten**: een eerder citaat van u waar het op lijkt, als er een past (zie hieronder). Dat wordt als eerste gekozen, voor elk sjabloon.
- **Herkend**: het sjabloon waarmee het is herkend (hoogstens één), en **Platte tekst**. Platte tekst wordt gekozen als er geen sjabloon is herkend: u markeert de stukken met de hand. Dit kiezen en op In elementen splitsen klikken haalt de markeringen van een sjabloon weg.
- **Past ook**: elk ander sjabloon waar de tekst in past, om met de hand te kiezen als de gok verkeerd is of ontbreekt. Het standaard weergavesjabloon van de stamboom staat hier vooraan; voor tekst uit een Gramps-verslag is dat meestal Verouderd.

Heeft de tekst een regeleinde, zoals tekst uit een verslag vaak heeft, dan geldt dat als de plek waar de bron eindigt en het citaat begint.

### Gemarkeerd zoals een eerder citaat <a id="marked-like-an-earlier-citation"></a>

Tekst van de website van één archief is elke keer hetzelfde opgebouwd, maar de stukken hebben vaak zelf komma's (‘Drents Archief, Assen, access number 1100.18, inventory number 1862, ...’), dus geen sjabloon kan zien waar het ene eindigt en het volgende begint. Hebt u één zo'n citaat met de hand gemarkeerd en opgeslagen, dan hoeft dat bij het volgende niet meer.

Begint de geplakte tekst hetzelfde als een eerder geplakt citaat (tot de eerste komma), en vallen beide bij hun komma's en puntkomma's in evenveel stukken uiteen, dan biedt **Lijkt op** de keuze **Zoals Drents Archief, Assen** (genoemd naar het archief van het eerdere citaat, of naar zijn bron). **In elementen splitsen** markeert dan elk element over evenveel stukken als de vorige keer. Het nieuwste van zulke citaten wordt gebruikt; begonnen of eindigden de markeringen ervan midden in een stuk, dan is het niet te volgen en krijgt u de gewone sjablonen.

### Hoe een sjabloon wordt herkend <a id="how-a-template-is-recognised"></a>

Bijna elke tekst past losjes in een of ander sjabloon, omdat komma's, aanhalingstekens en haakjes als eigen woorden van een sjabloon tellen. Een sjabloon wordt pas herkend, en zonder vragen gekozen, als alle drie gelden:

1. zijn eigen woorden zijn minstens **5%** van de tekst (**Vereiste vaste woorden**);
2. dat is minstens **3 keer** het aandeel van het volgende sjabloon dat de tekst anders splitst (**Voorsprong op het volgende sjabloon**): een sjabloon dat voor een citaat is geschreven steekt ver boven de rest uit, terwijl een dat maar losjes past naaste rivalen heeft;
3. het splitst de tekst op maar één manier.

Beide getallen staan op het tabblad Citaten van Voorkeuren. Sjablonen die passen maar niet zijn herkend staan nog wel onder **Past ook**.

### Het opslaan <a id="saving-it"></a>

Onder de tekst tonen twee vakken waar alles heen gaat: de **Bron** en het **Citaat**. Heeft de stamboom al een bron met de gemarkeerde titel (ongeacht hoofdletters), dan staat er **Al in uw stamboom** met de ID, en wordt het nieuwe citaat daaraan toegevoegd; aan die bron verandert niets. **Toch een nieuwe bron maken** houdt ze uit elkaar. Plak tien citaten van Find a Grave en u krijgt één bron ‘Find a Grave’ met tien citaten.

Hetzelfde geldt voor de gemarkeerde **Website of archief**: heeft de stamboom een opslagplaats met die naam, dan zegt het vak van de bron **Al in uw stamboom** met de ID, en wordt een nieuwe bron daaraan gekoppeld in plaats van aan een tweede opslagplaats met dezelfde naam.

**Doorgaan** vult de citaateditor in: de bron (een bestaande, of een nieuwe), de pagina, datum en kenmerken. De geplakte tekst blijft bij het citaat als **Citation text**. De editor opslaan maakt het citaat, en een eventuele nieuwe bron en opslagplaats, in één wijziging die vanuit de Geschiedenis ongedaan te maken is. Een citaat dat met de **+** van een record is begonnen wordt ook aan dat record gekoppeld.

### Een geplakt citaat later verbeteren <a id="fixing-a-pasted-citation-later"></a>

Bij een citaat met geplakte tekst opent **Geplakte tekst bewerken** hetzelfde venster, met de opgeslagen elementen weer gemarkeerd (alleen de tekst wordt bewaard; de markeringen worden vanuit de opgeslagen velden teruggevonden). Een veld dat sindsdien is bewerkt, en dus niet meer in de tekst staat, is gewoon niet gemarkeerd. **De tekst ervan plakken** doet hetzelfde bij een citaat zonder tekst.

**Opslaan** schrijft de wijzigingen in één stap, met een melding om het ongedaan te maken:

- Een element waarvan u de markering weghaalt wordt leeggemaakt; een veld dat nooit in de tekst stond (sindsdien bewerkt, of met de hand toegevoegd) blijft zoals het is.
- Een andere brontitel markeren verplaatst het citaat naar die bron, of naar een nieuwe. De oude bron verandert nooit, omdat andere citaten haar kunnen gebruiken.
- De tekst leegmaken verwijdert haar, en het citaat gaat terug naar het sjabloon van zijn bron.

### Als een sjabloon het precies zo schrijft <a id="when-a-template-writes-it-exactly"></a>

Schrijft een sjabloon uit de velden van een geplakt citaat precies dezelfde tekst, dan zegt een regel eronder dat: ‘**Find a Grave** schrijft dit citaat precies zoals het is geplakt.’ De eerste keuze daarbij stelt dat sjabloon in voor alle citaten van de bron en laat dit citaat het volgen, als één wijziging die ongedaan te maken is; **alleen dit citaat** stelt het voor dit ene in. De geplakte tekst blijft in beide gevallen bij het citaat.

## Een sjabloon kiezen <a id="choosing-a-template"></a>

### Het standaard weergavesjabloon <a id="the-default-display-template"></a>

Voorkeuren > **Citaten** > **Standaard weergavesjabloon** bepaalt het sjabloon dat elk citaat gebruikt, tenzij het citaat of zijn bron een ander koos. Het bepaalt alleen hoe citaten worden getoond: bij het lezen van een geplakt citaat wordt elk sjabloon geprobeerd. Het komt overeen met de eigen voorkeur voor citaatopmaak van Gramps op de computer, die Gramps voor de eindnoten van verslagen gebruikt, en **Importeren uit Gramps Desktop…** leest die uit uw `gramps.ini`.

De keuzes zijn gegroepeerd: **Van Gramps zelf** (Verouderd, Verbeterd), de sjablonen **Van deze stamboom**, **Websites** en **Algemeen**. De beschrijving onder de keuze zegt wat het gekozen sjabloon is, en enkele citaten van de stamboom zelf worden ermee uitgeschreven, zodat u het verschil ziet voordat u op **Opslaan** drukt.

### Verouderd en Verbeterd <a id="legacy-and-enhanced"></a>

**Verouderd** (Legacy), de standaard, is het sjabloon dat bij Gramps hoort:

```
Author, "Title", Publication info, (Abbreviation)
    Page - Date [Confidence]
```

Lege velden vervallen met hun komma's, en de betrouwbaarheid verschijnt alleen als die niet Normaal is.

**Verbeterd** (Enhanced), uit de add-on CiteEnhanced van Gramps, is hetzelfde, maar begint met de eerste opslagplaats van de bron en haar inventarisnummer daar:

```
Repository [Call number], Author, "Title", Publication info, (Abbreviation)
```

Beide worden geschreven vanuit het record dat al op het scherm staat, dus ze verschijnen meteen, en ze gebruiken de eigen vertalingen van Gramps voor hun leestekens (in het Frans bijvoorbeeld Franse aanhalingstekens).

### Sjablonen die bij Gramps Connect horen <a id="templates-that-come-with-gramps-connect"></a>

Naast Verouderd en Verbeterd heeft Gramps Connect sjablonen voor websites en voor veelvoorkomende soorten documenten. Ze zijn er altijd, bij het Standaard weergavesjabloon, in het venster **Sjabloon** en bij het lezen van geplakte citaten, zonder dat u eerst iets aan de stamboom hoeft toe te voegen:

- **Websites**: **Find a Grave** en **FamilySearch**, elk geschreven op basis van echte citaten die van die site zijn gekopieerd, zodat ze citaten schrijven zoals de site doet en ze bij het plakken herkennen.
- **Algemeen**: de [startsjablonen](#starter-templates), voor documenten die online, in een archief, in een boek, in een krant of op een grafsteen zijn gezien.

Ze kunnen met nieuwe versies van Gramps Connect beter worden, en citaten die ze gebruiken veranderen dan mee. Wilt u er een voor deze stamboom wijzigen, maak dan een **Nieuw sjabloon** dat ermee begint, met dezelfde naam: het eigen sjabloon van de stamboom neemt de plaats in, en dat verwijderen haalt het ingebouwde terug.

### Een sjabloon voor de citaten van één bron <a id="a-template-for-one-sources-citations"></a>

Een volkstelling, een kerkregister en een boek worden meestal verschillend geciteerd. **Sjabloon** bij het Opgemaakte citaat van een Citaat of Bron opent een lijst met elk sjabloon: de standaard van de stamboom, **Zoals geplakt**, de eigen van de stamboom, Verouderd, Verbeterd, en die voor websites en algemeen gebruik. Bij elk is het record waar u bent er al in uitgeschreven. Klik er een aan om het te selecteren, dan op **Toepassen**; **Annuleren** verandert niets.

Bij een Citaat kiest u boven in de lijst tussen **Alle citaten van deze bron** en **Alleen dit citaat**, voor het zeldzame citaat dat een eigen sjabloon nodig heeft; **Zoals de bron** draait dat terug. **Zoals geplakt** is er alleen voor één citaat, omdat de tekst daarbij hoort.

Nieuwe sjablonen maakt u niet hier: ze horen bij de stamboom, dus een Eigenaar of Beheerder ervan maakt ze in Voorkeuren (zie [Een sjabloon maken](#making-a-template)). Voor hen staat onder in de lijst **Maak er een in Voorkeuren**, dat Voorkeuren bij Citaten opent; ieder ander ziet de opmerking dat een eigenaar van de stamboom er meer kan toevoegen.

De keuze wordt bewaard als kenmerk **Citation template** bij de Bron (of het Citaat), met de naam van het sjabloon, dus Gramps op de computer behoudt haar en u ziet haar bij de kenmerken van het record. Hoofdletters maken bij namen niet uit. Heeft de stamboom geen sjabloon meer met die naam, dan wordt de standaard van de stamboom gebruikt en zegt de grijze regel welke naam niet is gevonden.

Wilt u voor veel bronnen tegelijk een sjabloon kiezen, selecteer ze dan in de lijst Bronnen en gebruik **Sjabloon** in het paneel ernaast (zie [Een sjabloon kiezen voor veel bronnen](Data-Model-and-Editing.nl#choosing-a-template-for-many-sources)).

### Een sjabloon voor elke soort bron <a id="a-template-for-each-kind-of-source"></a>

De meeste kranten in een stamboom worden hetzelfde geciteerd, en de boeken en grafstenen ook. In plaats van voor elke bron een sjabloon te kiezen, stelt u met Voorkeuren > **Citaten** > **Sjablonen per soort bron** er een in voor elke soort, en elke bron van die soort gebruikt het, tenzij zij, of een van haar citaten, een ander koos.

De soort van een bron is haar **mediatype**: Boek, Krant, Grafsteen, Elektronisch, Film, Manuscript enzovoort, de lijst die Gramps op de computer biedt, of een eigen naam, zoals ‘Probate file’. Het staat bij de opslagplaats van de bron: open in de lijst **Opslagplaatsen** van de bron de verwijzing naar de opslagplaats en kies of typ een **Mediatype**. Gramps op de computer toont hetzelfde veld, dus een stamboom die het al vastlegt heeft verder niets nodig. Heeft een bron meer dan één opslagplaats, dan telt de eerste, dezelfde die een opgemaakt citaat noemt. Een bron zonder opslagplaats heeft geen mediatype, en gebruikt de standaard van de stamboom.

Kies bij **Een mediatype toevoegen** een soort of typ haar naam, druk op **Toevoegen**, en kies dan het sjabloon. De lijst biedt de eigen mediatypen van Gramps en die uw stamboom al gebruikt, en een naam met andere hoofdletters neemt de bestaande spelling over. Een soort die bij een van de [startsjablonen](#starter-templates) past begint daarmee (Krant met Krant, Grafsteen met Grafsteen, Boek met Boek, Elektronisch met Onlinerecord, Film en Manuscript met Archiefstuk), en u kunt het meteen wijzigen. **✕** haalt een soort uit de lijst, en een sjabloon verwijderen haalt de soorten weg die het gebruikten, dus hun bronnen gaan terug naar de standaard van de stamboom.

In de lijst **Sjabloon** van een bron noemt de eerste keuze dan het sjabloon voor haar soort, bijvoorbeeld dat voor bronnen van het type Krant, in plaats van dat van de stamboom.

### Zoals geplakt <a id="as-pasted"></a>

De geplakte tekst van een citaat wordt bewaard als kenmerk **Citation text**, dus Gramps op de computer behoudt haar ook. **Zoals geplakt** kiezen toont haar precies zoals ingevoerd, in plaats van haar uit de velden te schrijven: ze verandert niet als de bron of het citaat wordt bewerkt. Een citaat met geplakte tekst waarvoor niets is gekozen wordt zoals geplakt getoond, zoals citaten met handmatige tekst vroeger ook.

**Zoals de bron** of een ander sjabloon kiezen laat de tekst bij het citaat staan, zodat ze later weer te splitsen of zoals geplakt te tonen is.

### Een wijziging ongedaan maken <a id="undoing-a-change"></a>

Een citaat plakken, de geplakte tekst bewerken en een sjabloon kiezen wijzigen elk records in één stap, dus elk staat in de **Geschiedenis** en is daar ongedaan te maken zoals elke andere bewerking, en een sjabloon kiezen voor veel bronnen tegelijk ook. Sjablonen, citaatelementen, de sjablonen per soort bron en het standaard weergavesjabloon zijn Voorkeuren: ze veranderen als u op **Opslaan** drukt, en **Terugdraaien** daarvoor laat uw wijzigingen vallen, maar opgeslagen Voorkeuren hebben geen eigen geschiedenis.

## Uw eigen sjablonen <a id="your-own-templates"></a>

### Een sjabloon maken <a id="making-a-template"></a>

Voorkeuren > **Citaten** > **Nieuw sjabloon** opent de sjablooneditor. Een sjabloon heeft een **naam** en twee regels, in een omrand vak:

- de **bronregel**, geschreven voor de Bron, en
- de **citaatregel**, geschreven voor het Citaat.

**Beginnen met** vult beide regels met Verouderd, Verbeterd, een startsjabloon of een voor een website; de laatste twee geven ook hun naam als het sjabloon er nog geen heeft. Boven in het vak heeft ‘<Tab> om binnen de backticks aan te vullen.’ een (i) die een korte lijst opent van hoe een sjabloon wordt geschreven. Terwijl u typt worden enkele citaten van de stamboom zelf met het sjabloon geschreven, en wordt elk deel genoemd dat de server niet kan lezen. **OK** wacht tot beide regels foutloos worden gelezen. Een nieuw sjabloon wordt het standaard weergavesjabloon van de stamboom; **Bewerken** en **Verwijderen** staan naast elk eigen sjabloon van de stamboom. De standaard verwijderen gaat terug naar Verouderd. Sjablonen worden bewaard als u op **Opslaan** drukt.

### Uitproberen op een geplakt citaat <a id="trying-it-on-a-pasted-citation"></a>

Onder de voorbeelden neemt **Uitproberen op een geplakt citaat** een citaat dat van een website is gekopieerd en toont het hoe het sjabloon dat leest: de tekst met de elementen gemarkeerd, en of het sjabloon de tekst precies terugschrijft. Past het niet, dan staat er waarom: de eigen woorden staan niet allemaal in de tekst, of het past alleen door bijna alle tekst in één element te zetten. Een sjabloon met een invulplek die iets berekent (bijvoorbeeld een functie) schrijft nog wel citaten, maar kan geen geplakte lezen, en er staat welke plek dat is. Een sjabloon voor een website schrijft u het makkelijkst met drie of vier echte citaten van die site, en dan bijstellen tot elk wordt gesplitst zoals u wilt.

### Hoe een sjabloon wordt geschreven <a id="how-a-template-is-written"></a>

Een sjabloon is gewone tekst, met tussen backticks een citaatelement om in te vullen. De citaatregel van het startsjabloon Onlinerecord is bijvoorbeeld:

```
[`What the record is`][ (`Web address`[ : accessed `Date looked at`])][; citing `Where the original is`][, `Page or number`]
```

- **`` `Element name` ``** wordt vervangen door de waarde van dat element: elke naam onder [Citaatelementen](#citation-elements). Tab vult de namen aan, elk met waar het wordt bewaard.
- **Al het andere** tussen backticks is een [GOQL](GOQL.nl)-expressie, net als in een [lijstkolom](Search-and-Filters.nl#adding-a-column-of-your-own), die dus koppelingen naar andere records kan volgen: een kenmerk zonder elementnaam, zoals `` `attribute_list['Film'].value` ``, of een functie zoals `` `len(notes)` `` (zie [Velden die u kunt gebruiken](#fields-you-can-use)).
- **Sjablonen worden met veldpaden opgeslagen**, niet met elementnamen, dus oudere versies van Gramps Connect en de server lezen ze ongewijzigd, en een element hernoemen maakt nooit een sjabloon kapot.
- **`[ ... ]`** is een optioneel deel: het vervalt als een veld erin leeg is, dus een ontbrekende auteur of pagina laat nooit een losse komma of streep achter. Optionele delen kunnen in elkaar zitten; een leeg binnenste deel haalt het buitenste niet weg.
- **Scheidingstekens aan het begin van een deel** (spaties, `,` `;` `:` `.` en strepen) vervallen ook als er op de regel niets voor het deel staat. Dus `` `author`[, "`title`"] `` geeft zonder auteur `"Title"`, niet `, "Title"`. Een `(` of een aanhalingsteken blijft.
- **Overgebleven leestekens worden opgeruimd** zodra de regel is geschreven, dus ook een leeg veld buiten `[ ]` laat geen losse tekens achter: een komma, puntkomma of dubbele punt direct na een andere, helemaal aan het eind van de regel (ook net binnen een sluitend aanhalingsteken) of naast een haakje vervalt; lege `()`, `[]` en `""` verdwijnen; en dubbele spaties worden één. Dus `"Title,"` met niets erna wordt `"Title"`, en `"Local News," , p. 3` wordt `"Local News," p. 3`. Alleen leestekens die het sjabloon schreef worden opgeruimd, nooit iets in de waarde van een veld.
- **`*italic*` en `**bold**`** werken als in Markdown: `` *`title`* `` schrijft de titel cursief. Alleen de eigen tekst van het sjabloon wordt op deze tekens gelezen, nooit de waarde van een veld, en een teken dat in een `[ ]`-deel wordt geopend moet in datzelfde deel worden gesloten.
- **Een backslash** maakt van het volgende teken gewone tekst: `\[` en `\]` voor vierkante haken, `` \` `` voor een backtick, `\*` voor een sterretje, `\\` voor een backslash.

### Citaatelementen <a id="citation-elements"></a>

De stukken waaruit een citaat bestaat, zoals Evidence Explained ze noemt: sjablonen worden met hun namen geschreven, en geplakte citaten erin gesplitst. Voorkeuren > **Citaten** > **Citaatelementen** toont elk met waar het wordt bewaard. Blauwe elementen horen bij de Bron en gelden voor al haar citaten; oranje horen bij het Citaat.

| Element | Bewaard in |
|---|---|
| Titel | de titel van de Bron |
| Auteur | de auteur van de Bron |
| Uitgever, jaar | de publicatie-informatie van de Bron |
| Korte titel | de afkorting van de Bron |
| Soort record | het kenmerk **Medium** van de Bron |
| Website of archief | de naam van de eerste Opslagplaats van de Bron |
| Inventarisnummer | haar inventarisnummer daar |
| Waar het origineel is | het kenmerk **Original** van de Bron |
| Wat het record is | het kenmerk **Item** van het Citaat |
| Bladzijde of nummer | Deel/Pagina van het Citaat |
| Webadres | het kenmerk **URL** van het Citaat |
| Datum van raadpleging | het kenmerk **Accessed** van het Citaat |
| Datum van het record | de datum van het Citaat |
| Origineel record | het kenmerk **Original** van het Citaat |
| Bijdragen van | het kenmerk **Contributor** van het Citaat |
| Betrouwbaarheid | de betrouwbaarheid van het Citaat |

Hernoem ze, wijzig hun volgorde (de werkbalk om te markeren volgt die), verwijder ze, of kies **Een element toevoegen** voor een ander kenmerk, zoals ‘Cemetery’. **De standaardwaarden herstellen** zet de lijst terug. Een kenmerk zonder naam hier staat er onder zijn eigen naam.

### Velden die u kunt gebruiken <a id="fields-you-can-use"></a>

Naast elementnamen kan een sjabloon elk veld met zijn pad gebruiken. Op de **bronregel** horen velden bij de Bron:

| Veld | Wat het is |
|---|---|
| `` `title` ``, `` `author` `` | de titel en auteur van de bron |
| `` `pubinfo` `` | haar publicatie-informatie |
| `` `abbrev` `` | haar afkorting |
| `` `gramps_id` `` | haar Gramps-ID, bijv. S0012 |
| `` `repositories[0].name` `` | de naam van de eerste opslagplaats die haar bewaart |
| `` `reporef_list[0].call_number` `` | haar inventarisnummer daar |
| `` `reporef_list[0].media_type` `` | haar mediatype daar (Book, Film, Electronic, ...) |
| `` `attribute_list['Film'].value` `` | de waarde van haar kenmerk ‘Film’ |

Op de **citaatregel** horen velden bij het Citaat:

| Veld | Wat het is |
|---|---|
| `` `page` `` | Deel/Pagina van het citaat |
| `` `date` `` | zijn datum, in de datumnotatie van de stamboom |
| `` `confidence` `` | zijn betrouwbaarheid, bij naam (Very Low ... Very High); Normal toont niets |
| `` `gramps_id` `` | zijn Gramps-ID |
| `` `attribute_list['URL'].value` `` | de waarde van een van zijn kenmerken |
| `` `source.title` `` | een veld van zijn bron: `source.` en dan elk veld van een bron |

`[1]` in plaats van `[0]` komt bij de tweede opslagplaats, enzovoort. Het type van een kenmerk wordt geschreven zoals Gramps het toont, een eigen type (‘Film’) of een ingebouwd type van Gramps; zie [Een kenmerk op type](Search-and-Filters.nl#an-attribute-by-its-type).

### Startsjablonen <a id="starter-templates"></a>

Gramps Connect heeft vijf sjablonen voor veelvoorkomende soorten documenten, in de gelaagde stijl die genealogen voor bronvermeldingen gebruiken (de stijl uit de boeken van Elizabeth Shown Mills). Kies er een met **Sjabloon** voor de bronnen waar het bij past, of begin er een eigen sjabloon mee via **Beginnen met**.

| Startsjabloon | Voor | Voorbeeld |
|---|---|---|
| **Onlinerecord** | een document dat op een website is gezien: FamilySearch, Ancestry, FindMyPast, FreeBMD, Find a Grave, een online-index | "England and Wales Census, 1881," database with images, *FamilySearch*<br>John Smith household, Leeds, Yorkshire (https://… : accessed 22 November 2026); citing The National Archives, Kew, RG11/4321, folio 56, page 7 |
| **Archiefstuk** | een volkstelling, kerkregister of register van de burgerlijke stand dat in een archief of op microfilm is gezien | St Peter's Parish, Baptisms 1810-1840, Leeds, Yorkshire; West Yorkshire Archive Service, RDP68/3/1<br>John Smith baptism, p. 12, no. 96 (3 May 1820); microfilm 1,234,567 |
| **Boek** | een gedrukt boek | Jane Doe, *A History of Leeds* (London: Smith & Co., 1890)<br>p. 45 |
| **Krant** | een artikel, gedrukt of in een onlinearchief | *Leeds Mercury* (Leeds, Yorkshire)<br>"Local News," 4 May 1890, p. 3, col. 2 |
| **Grafsteen** | een grafsteen of gedenkteken | Beckett Street Cemetery, Leeds, Yorkshire<br>John Smith gravestone, section B, grave 412, photographed 12 June 2019 |

Elk deel waarvoor niets is vastgelegd vervalt, dus een bron zonder opslagplaats of een citaat zonder URL leest nog steeds goed.

### Waar elk deel hoort <a id="where-each-part-goes"></a>

De startsjablonen gebruiken overal waar het kan de eigen velden van Gramps:

| Deel van het citaat | Waar het wordt bewaard |
|---|---|
| Titel van database, register, boek of krant | de **Titel** van de Bron |
| Auteur | de **Auteur** van de Bron |
| Uitgever, plaats en jaar (‘London: Smith & Co., 1890’) | de **publicatie-informatie** van de Bron |
| Website of archief | een **Opslagplaats** (haar naam) |
| Archiefnummer of film voor de hele bron | het **Inventarisnummer** van de verwijzing naar de opslagplaats |
| Deel, pagina, folio, inschrijving, teldistrict | **Deel/Pagina** van het Citaat |
| Datum van het document (bij een grafsteen, wanneer die is gefotografeerd) | de **Datum** van het Citaat |
| Een transcriptie | een **Notitie** bij het Citaat |

Voor waar Gramps geen veld voor heeft lezen ze deze kenmerken, die u bij de eigen Kenmerken van de Bron of het Citaat toevoegt:

| Kenmerk | Bij | Wat het bevat | Voorbeeld |
|---|---|---|---|
| **Place** | Bron | de plaats die de collectie dekt, of waar een krant of begraafplaats is | Leeds, Yorkshire |
| **Medium** | Bron | de vorm die ze heeft | database with images |
| **Original** | Bron | de originele documenten waaruit een onlinedatabase is gemaakt | The National Archives, Kew |
| **Item** | Citaat | welk document het is | John Smith household |
| **URL** | Citaat | het eigen webadres van het document | https://www.familysearch.org/ark:/… |
| **Accessed** | Citaat | wanneer u het online hebt bekeken, zoals u het zou schrijven | 22 November 2026 |
| **Film** | Citaat | een filmnummer, als dat per document verschilt | 1,234,567 |

Kenmerken blijven zoals ze zijn geschreven, en Gramps op de computer behoudt ze ook. Uw eigen sjablonen kunnen elke kenmerknaam gebruiken die u wilt; dit zijn gewoon de namen die de startsjablonen lezen.

### Privégegevens <a id="private-data"></a>

Een sjabloon kan niemand meer tonen dan die mag zien. Voor wie geen privérecords kan zien (een Gast) is een privékenmerk, een privé-opslagplaats of een privébron gewoon leeg, dus dat deel van het sjabloon vervalt.

### Snelheid <a id="speed"></a>

De server vult sjablonen in, dus de opgemaakte tekst van een citaat verschijnt een ogenblik na de rest van de pagina; Verouderd en Verbeterd verschijnen meteen.

Op enkele plekken worden sjablonen in de browser zelf ingevuld, dus daar verschijnen ze meteen:

- Het venster **Sjabloon** schrijft dit record in elk sjabloon uit zodra het opent.
- De **Voorbeelden uit deze stamboom** in de sjablooneditor veranderen terwijl u typt. De server controleert het sjabloon nog wel als u stopt met typen, en noemt elk deel dat hij niet kan lezen.
- Het bewijsbord en **Een spoor gevonden?** vullen sjablonen in vanuit de records op het bord, dus ook citaten die nog niet zijn opgeslagen staan in het eigen sjabloon van de stamboom.

Deze lezen dezelfde velden, posities met `[0]`, kenmerken met `['Name']`, `source.` en `repositories[0].` als de server. Een sjabloon dat meer gebruikt (een GOQL-functie zoals `len()`) wordt nog steeds door de server ingevuld. Voor een Gast bij een heel grote stamboom kan dat ongeveer een seconde duren. Teruggaan naar een citaat dat u net zag toont de tekst meteen, terwijl ze opnieuw wordt gecontroleerd.

## Een bibliografie van de bronnen van een record <a id="a-bibliography-of-a-records-sources"></a>

De Weergave-Gramplet **Bibliografie** (uit de Gramplet-winkel, voor Personen, Gezinnen, Gebeurtenissen, Plaatsen, Media, Bronnen en Citaten) toont elke bron achter het geselecteerde record als genummerde bibliografie: elke bron één keer, met haar citaten eronder met letters, elk in de eigen opmaak, en **Kopiëren** voor de hele lijst. Klik op een nummer om die bron te openen, of op een letter voor dat citaat. Bij een persoon worden de eigen citaten verzameld en die bij de namen, gebeurtenissen en gezinnen. Wie Gramplets schrijft kan dezelfde lijst met `bibliography()` tekenen; zie [Gramplets](Gramplets.nl#bibliographies-in-your-own-gramplets).

## Gramps op de computer <a id="gramps-desktop"></a>

Alles hier wordt opgeslagen op manieren die Gramps op de computer behoudt:

- Geplakte tekst is het kenmerk **Citation text** van het citaat.
- Een gekozen sjabloon, of Zoals geplakt, is een kenmerk **Citation template** bij de Bron of het Citaat.
- Het standaard weergavesjabloon, de sjablonen en de citaatelementen van de stamboom horen bij de Voorkeuren van de stamboom.

Gramps op de computer schrijft er zijn verslagen niet mee: die volgen de eigen voorkeur voor citaatopmaak van Gramps. De kenmerken blijven gewoon bij de records, zichtbaar in de editors daar, en komen ongewijzigd terug in Gramps Connect.
