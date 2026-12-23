<!-- translated-from-sha: df59a48ee375 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Administration-and-Settings) · [Deutsch](Administration-and-Settings.de) · [Español](Administration-and-Settings.es) · [Français](Administration-and-Settings.fr) · [简体中文](Administration-and-Settings.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Beheer en instellingen

Deze pagina gaat over uw voorkeuren, de instellingen die de eigenaar van een stamboom beheert, back-ups, de sleutels waarmee andere programma's uw stamboom kunnen openen, en het menu Hulp.

## Beheer (eigenaars van de stamboom) <a id="administration-tree-owners"></a>

De eigenaar van een stamboom krijgt een venster **Administratie** in het
gebruikersmenu.

### Mijn stamboom <a id="my-tree"></a>

Het tabblad **Mijn stamboom** toont de naam van de stamboom en het
gebruik ten opzichte van ingestelde quota voor personen en media.

### Gebruikers <a id="users"></a>

Het tabblad **Gebruikers** beheert de accounts van die stamboom.

### Een gebruiker aan een persoon koppelen <a id="linking-a-user-to-a-person"></a>

**Bewerken** bij een gebruiker op het tabblad **Gebruikers** heeft **Persoon in de stamboom**: kies de persoon die deze gebruiker in de stamboom is. Die persoon wordt de [centrale persoon](Search-and-Filters.nl#the-person-linked-to-your-account) van de gebruiker op elke computer en in elke browser waar hij of zij zich aanmeldt. Een familielid dat nieuw is in de stamboom begint zo bij zichzelf, zonder het eigen record te hoeven zoeken. In de eigen browser kan nog steeds een andere centrale persoon worden gekozen.

**Verwijderen** haalt de koppeling weg. Alleen eigenaars kunnen haar instellen of wijzigen; gebruikers kunnen zichzelf niet koppelen. Wordt de gekoppelde persoon in Gramps Connect met iemand samengevoegd, dan gaat de koppeling naar de persoon die overblijft; wordt de persoon verwijderd (of samengevoegd in Gramps op de computer), dan vervalt ze.

Sitebeheerders kunnen de gebruikers koppelen van de stamboom waarbij ze zijn aangemeld. Koppelen vereist een Gramps Web API-server 3.27 of nieuwer; bij een oudere server is het veld niet te zien.

### Instellingen voor de hele server <a id="server-wide-settings"></a>

Instellingen voor de hele server (e-mail/SMTP, `BASE_URL`,
`FRONTEND_URL`) worden niet in de app bewerkt. Stel ze in via de
omgevingsvariabelen of het configuratiebestand van de server (zie
[Installeren](Installing.nl) en [Implementeren](Deploying.nl)).

gramps-web-api bouwt instellingen die in de database zijn opgeslagen af.
Als er nog zulke instellingen zijn, toont Hulp → Systeeminformatie ze met
een waarschuwing.

## Voorkeuren <a id="preferences"></a>

**Voorkeuren** is voor iedereen het eerste item in het gebruikersmenu. Er zijn twee tabbladen. **Algemeen** bevat uw eigen keuzes, alleen voor u in deze browser. Het tweede tabblad draagt de naam van de geopende stamboom en bevat de gedeelde instellingen daarvan (zie [Voorkeuren van de stamboom](#tree-preferences)).

Beide tabbladen zien er hetzelfde uit en werken hetzelfde. Links staan hun onderdelen, en u ziet er één tegelijk. Bij **Algemeen** zijn dat **Uiterlijk**, **Taal**, **Meldingen** en **Zijbalk**. Onderaan elk tabblad, onder een streep, staat het deel om alle instellingen in één keer binnen te halen of mee te nemen: **Importeren en exporteren** bij Algemeen, **Importeren** op het tabblad van de stamboom. Het venster blijft op elk tabblad even groot, en een lang onderdeel schuift.

### Lichte of donkere modus en taal <a id="lightdark-mode-and-language"></a>

Op het tabblad **Algemeen** kiest **Uiterlijk** de modus **Licht**, **Donker** of **Automatisch**, en **Taal** de taal van Gramps Connect. **Automatisch**, de keuze bij het begin, volgt de lichte of donkere instelling van uw computer. Beide gelden meteen, zonder Opslaan.

Ze zijn alleen voor u, in deze browser: iemand anders die dezelfde stamboom gebruikt houdt de eigen keuzes.

### Helpen met een vertaling <a id="helping-with-a-translation"></a>

Leest een woord in uw taal verkeerd, of is het nog Engels, dan kunt u dat in de app zelf verbeteren. Zet op het tabblad **Algemeen** onder **Taal** de optie **Helpen vertalen** aan (daarvoor moet de taal niet Engels zijn). In de statusbalk onder in het venster verschijnt dan op elk scherm een schakelaar **Vertalen**. Is er een dialoogvenster open, dan zweeft dezelfde schakelaar erboven, zodat u ook de teksten daarvan kunt vertalen.

Terwijl **Vertalen** aan staat, opent klikken op een tekst een paneel in plaats van te doen wat de tekst normaal doet; de aanwijzer wordt ter herinnering een kruis. Zet het uit om de app gewoon te gebruiken, en weer aan voor de volgende tekst. Klikken op een knop die een menu of lijst opent kan ‘deze knop vertalen’ of ‘openen’ betekenen, dus het paneel ervan heeft een knop **Het menu ervan openen**: druk erop en het menu opent zoals altijd, waarna u op de teksten erin kunt klikken. Het paneel toont het Engelse origineel, waar de huidige vertaling vandaan komt (van de app zelf, van Gramps, van Gramps Web, of nog geen) en een vak voor uw tekst. **Opslaan** gebruikt hem meteen, zodat u hem op zijn plek ziet; **Terugzetten** gaat terug naar de vorige tekst. Woorden die van Gramps zelf komen kunt u het best in de vertaling van Gramps verbeteren, daar heeft iedereen iets aan; het paneel verwijst ernaar, en u kunt voor deze app toch een andere tekst voorstellen.

Sommige teksten hebben een open plek die de app invult, zoals een naam of een getal. Het paneel toont die met accolades: ‘Written with the tree's template ({name}).’ Houd `{name}` in uw tekst, waar het in de zin hoort, en het werkt voor elke naam. **Opslaan** wacht tot het erin staat.

Uw voorstellen blijven in deze browser, en er komt niets in uw stamboom. Onder **Taal** in de instellingen toont een tabel elk voorstel met de Engelse tekst, de eerdere vertaling, uw tekst, het scherm waarop u was toen u het opsloeg, en een **Terugzetten** bij elk. De naam van het scherm komt ook in de gekopieerde tekst, als aanwijzing voor wie die leest als één Engels woord op verschillende plekken anders moet. **Mijn voorstellen kopiëren**, onder **Taal** in de instellingen, zet ze als tekst op het klembord, om te plakken in een melding op GitHub of een bericht op het Gramps-forum, waar elk voorstel wordt nagekeken voordat het erin komt. **Helpen vertalen** uitzetten verbergt de schakelaar **Vertalen** en bewaart uw voorstellen.

Uw voorstellen worden getoond in plaats van de eigen tekst van de app, totdat u ze terugzet. **Al mijn voorstellen herstellen**, naast de kopieerknop, wist ze voor de huidige taal allemaal tegelijk, bijvoorbeeld nadat een nieuwe versie een volledige vertaling brengt. Bedenkt u zich, dan zet **Maak ongedaan** naast de melding ze terug; die knop blijft tot u de instellingen sluit.

Betekent één Engels woord op verschillende plekken iets anders, dan toont het paneel elke betekenis apart, met onder het Engels een korte aanduiding welke het is, zodat elke een eigen tekst kan krijgen. **Mijn voorstellen kopiëren** zet bij elk voorstel de taal, de aanduiding en het scherm waarop u was.

De naam en beschrijving van een Gramplet kunnen op dezelfde manier worden vertaald: klik erop terwijl **Vertalen** aan staat. Ze horen niet bij de eigen tekst van de app maar bij het item in de Gramplet-winkel. Uw tekst staat dus in de winkel en bij de Gramplet, en als uw voorstellen zijn nagekeken gaat hij naar dat item, waar elke gebruiker hem krijgt. Een vertaling die het item al heeft gaat voor een voorstel, en een Gramplet die u zelf een andere naam gaf houdt die naam.

Een nieuwe versie van Gramps Connect houdt uw lijst bij. Een voorstel dat precies gelijk is aan de officiële vertaling wordt verwijderd, want het is overgenomen. Is de officiële tekst veranderd sinds u het voorstel opsloeg, dan blijft het staan, met in de tabel een opmerking met de nieuwe tekst, zodat u kunt beslissen of u het uwe houdt of op **Terugzetten** drukt. Hetzelfde geldt voor een tekst die zijn vertaling kwijt is, wat meestal betekent dat het Engels is herschreven.

### Hoe volledig elke taal is <a id="how-complete-each-language-is"></a>

Gramps Connect kan worden getoond in elke taal die Gramps heeft, maar hoeveel ervan is vertaald verschilt sterk. De grafiek hieronder toont voor elke taal hoeveel van elk onderdeel klaar is:

- **Eigen tekst van de app**: alles wat Gramps Connect zelf zegt, van knoppen tot helptekst.
- **Woorden van Gramps**: de woorden die met Gramps worden gedeeld, zoals Persoon, Geboorte en Annuleren. Ze komen uit de vertaling van Gramps, en daarom hebben de meeste talen ze al. Help Gramps op [Weblate](https://hosted.weblate.org/projects/gramps-project/) te vertalen om de gaten te vullen: de woorden worden dan in Gramps zelf beter én hier.
- **Datums**: of datums in de taal kunnen worden getypt en getoond, zoals in Gramps.
- **Verhaaleditor**: de woorden van de editor voor verhalen.
- **Gramplet-winkel**: de naam en beschrijving van elke Gramplet in de winkel, en de hulppagina ervan.
- **Wiki**: hoeveel van deze documentatie in de taal te lezen is zoals ze nu is. Een vertaalde alinea telt zolang de Engelse alinea niet is veranderd sinds de vertaling; een nieuwe of herschreven alinea telt nog niet, en een pagina zonder vertaling ook niet. Lange pagina's tellen zwaarder dan korte.

Wat nog niet vertaald is staat in het Engels. Een taal waarvan nog weinig van de eigen tekst van de app klaar is, is een goede plek om met **Helpen vertalen** te beginnen.

![Een grafiek met een rij per taal en een kolom per onderdeel, die toont hoeveel van elk onderdeel in elke taal is vertaald](images/translation-status.svg)

### Kleuren en tekst <a id="colors-and-text"></a>

Gramps Connect gebruikt één reeks kleuren, dezelfde in de app, de verhalen, de blog en het ontwerpsysteem van het project, zo gekozen dat tekst leesbaar blijft in zowel de lichte als de donkere modus.

- In de donkere modus zijn knoppen en de gemarkeerde rij helderder blauw, zodat ze afsteken tegen de donkere achtergrond.
- Bijkomende tekst zoals datums, bijschriften en tips is donker genoeg (in de donkere modus licht genoeg) om prettig te lezen, ook in verhalen.
- Rode knoppen zoals Verwijderen zijn dieper rood, zodat de witte tekst goed te lezen is. Gekleurde knoppen en markeringen krijgen zwarte of witte tekst, passend bij hun kleur.
- Elk blauw in de app is hetzelfde blauw, en koppen gebruiken hetzelfde lettertype als de rest.

### Bureaubladmeldingen <a id="desktop-notifications"></a>

Op het tabblad **Algemeen**, bij **Meldingen**, toont **Bureaubladmeldingen** waarschuwingen niet alleen in de pagina, maar ook als melding van uw computer. Het gaat om bijvoorbeeld een nieuw bericht, een uitnodiging voor een discussie, of een verslag, export of download die klaar is.

Als u het aanzet, vraagt uw browser eerst om toestemming. Het werkt alleen terwijl Gramps Connect in een tabblad open is. De schakelaar stond vroeger in het gebruikersmenu.

Kunnen meldingen niet werken, dan zegt de schakelaar waarom: de browser heeft ze voor deze site geblokkeerd (sta ze toe in de site-instellingen van de browser en zet de schakelaar opnieuw aan), of de pagina heeft geen beveiligde `https://`-verbinding, en dan bieden browsers ze helemaal niet aan.

### Nieuws over Gramps Connect <a id="gramps-connect-news"></a>

**Controleren op nieuws over Gramps Connect**, onder **Algemeen → Meldingen**, staat standaard aan. Eén keer per dag kijkt Gramps Connect op de eigen sites van het project en laat het u weten wat er nieuw is:

- Nieuwe berichten op de blog van Gramps Connect, te zien als een stip op het menu **Hulp** (zie [De blog en rondleidingen van Gramps Connect](#the-gramps-connect-blog-and-tours)).
- Voor eigenaars en beheerders, die Gramplets kunnen installeren: nieuwe Gramplets in de winkel en updates van geïnstalleerde (zie [Horen over nieuwe Gramplets](Gramplets.nl#hearing-about-new-gramplets)).

Het uitzetten stopt beide controles en verbergt hun stippen en aantallen. Had u de oudere optie om de Gramplet-winkel op nieuws te controleren uitgezet, dan begint deze schakelaar ook uit.

### De zijbalk indelen <a id="arranging-the-sidebar"></a>

De lijst onder **Algemeen → Zijbalk** bepaalt de volgorde van de pictogrammen links in het venster. Versleep een pictogram aan zijn greep om het te verplaatsen, bijvoorbeeld om Verhalen, Artikelen en Dossiers bovenaan te zetten als u die het meest opent.

Vink een pictogram dat u niet gebruikt uit om het uit de zijbalk te verbergen. Een verborgen deel van de app werkt gewoon: links, menu's en de Startpagina brengen u er nog heen. Elke weergave in de zijbalk staat ook in het menu **Beeld**, dus een die u hebt verborgen is nog steeds één klik weg: de gewone Gramps-lijsten (Personen, Gezinnen, Gebeurtenissen en de rest) staan onder **Beeld → Lijsten**, en Uitvoer, Verhalen, Artikelen en de andere lijsten van de app daaronder. **Zijbalk herstellen** zet elk pictogram terug, in de gewone volgorde.

De keuze is van u, in deze browser, en is gelijk voor elke stamboom die u opent. Startpagina blijft altijd boven in de zijbalk staan, en schuift niet meer weg als het venster te laag is voor alle pictogrammen.

### Uw instellingen exporteren, importeren en terugzetten <a id="exporting-importing-and-resetting-your-settings"></a>

**Algemeen → Importeren en exporteren** heeft drie knoppen. **Instellingen exporteren** slaat uw instellingen in deze browser op in een `.json`-bestand. **Instellingen importeren…** leest zo'n bestand weer in, bijvoorbeeld om een tweede computer hetzelfde in te stellen. **Instellingen terugzetten…** zet alles terug zoals het was toen u Gramps Connect voor het eerst opende.

Het bestand bevat de lichte of donkere modus, de taal, meldingen, kolombreedtes en paneelgroottes, waar de kaart en zwevende vensters stonden, uw sites voor extern zoeken, keuzes voor het exporteren van grafieken, de volgorde van de zijbalk, welke weergaven elke Gramplet tonen, uw centrale persoon, centraal gezin en een nog niet geplaatst concept van een blogbericht. Uw aanmelding, uw geschiedenis bij Bezocht en de eigen voorkeuren van de stamboom op de andere tabbladen, die op de server staan, zitten er niet in.

Importeren vult aan wat u hebt: een instelling die niet in het bestand staat blijft zoals ze is. Zowel importeren als terugzetten vraagt eerst om bevestiging en laadt daarna de pagina opnieuw, zodat elke instelling geldt; u blijft aangemeld.

## Voorkeuren van de stamboom <a id="tree-preferences"></a>

Het tabblad in Voorkeuren dat de naam van uw stamboom draagt bepaalt hoe de datums, namen, plaatsen en citaten van deze stamboom worden geschreven, voor iedereen die haar in Gramps Connect gebruikt, en welke ID's nieuwe records krijgen. Iedereen kan deze instellingen zien, maar alleen de eigenaar van de stamboom (of een sitebeheerder) kan ze wijzigen; voor anderen zijn ze alleen te lezen, en elk tabblad zegt dat.

### Eén tabblad per onderdeel <a id="one-tab-per-part"></a>

Links op het tabblad van de stamboom staat een tabblad voor elk onderdeel: **Datums**, **Namen**, **Plaatsen**, **Citaten**, **Levende personen** en **Nieuwe records**, en daarna **Importeren** voor wie de instellingen kan wijzigen. Doordat het tabblad naar de stamboom heet is duidelijk welke stamboom u wijzigt, en blijven deze instellingen gescheiden van uw eigen instellingen onder **Algemeen**, dat geen knop Opslaan heeft omdat de keuzes daar meteen gelden.

Bewerkingen blijven staan als u van tabblad wisselt, ook naar **Algemeen** en terug. Een tabblad met niet-opgeslagen wijzigingen toont een stip (‘Citaten •’), en het tabblad van de stamboom ook. De balk Opslaan onder aan elk tabblad noemt ze (‘Niet-opgeslagen wijzigingen: Datums, Citaten’), en één keer **Opslaan** bewaart ze allemaal samen. Het venster blijft op elk tabblad even groot: een lang tabblad schuift, en de balk Opslaan blijft eronder in beeld.

Als u Voorkeuren met niet-opgeslagen wijzigingen sluit, wordt eerst gevraagd wat u wilt, met de namen van de tabbladen waar ze staan, zodat u terug kunt om ze op te slaan. Deze tabbladen stonden vroeger in één rij naast **Algemeen**, en toen had ook **Algemeen** een knop Opslaan.

### Datums <a id="dates"></a>

Kies een datumnotatie. Datums volgen die in de hele app: tabellen,
details, de Tijdlijn, verhalen, zoekresultaten en de Boom-, Waaier- en
Gezinsgrafieken. Datumvelden in bewerkvensters tonen en accepteren
dezelfde notatie.

#### Datums met ‘omstreeks’ <a id="about-dates"></a>

**Marge voor datums met ‘omstreeks’** is hoeveel jaar een datum die als ‘omstreeks 1850’ (of ‘geschat 1850’) is geschreven naar beide kanten telt: standaard 50, zoals in dezelfde voorkeur van Gramps op de computer, dus 1800 tot 1900. De bediening **Jaren** van de plaatsenhiërarchie gebruikt dit om te bepalen welke plaatsnamen en bovenliggende plaatsen golden (zie [Plaatsen zoals ze in een jaar waren](Data-Model-and-Editing.nl#places-as-they-were-in-a-year)). Importeren uit Gramps op de computer neemt het mee.

#### Datums in uw eigen taal <a id="dates-in-your-own-language"></a>

Datums worden geschreven in de taal van uw interface, zoals Gramps
Desktop ze in die taal schrijft: met de maandnamen, de woorden voor
‘omstreeks’, ‘tussen … en’ en dergelijke, en de eigen opmaak van die taal
(Duits ‘12. März 1854’, Frans ‘12 mars 1854’, Brits Engels 12/3/1854).
Datumvelden accepteren ook datums die in die taal worden getypt.

De lijst met datumnotaties is de eigen Gramps-lijst van uw taal, met een
voorbeeld van elke notatie, zoals in de Voorkeuren van Gramps op de computer. De
meeste notaties bestaan in elke taal (‘Dag Maand Jaar’ en dergelijke), en
door er een te kiezen stelt u die voor iedereen in, ieder in de eigen
taal.

Een notatie die alleen uw taal heeft (Duits ‘Numerisch mit führenden
Nullen’, Frans ‘JJ/MM/AAAA’) geldt alleen voor wie die taal gebruikt.
Iedereen anders houdt de gedeelde notatie, die de instelling eronder toont.

#### Elke taal waarin Gramps datums schrijft <a id="every-language-gramps-writes-dates-in"></a>

Dit omvat alle 43 talen waarin Gramps datums schrijft, ook talen waarin
maandnamen van vorm veranderen door de woorden eromheen. Russisch schrijft
‘март 1789’ maar ‘до 4 марта 1789’, en Tsjechisch, Fins, Kroatisch,
Slowaaks, Sloveens en Oekraïens werken net zo.

Waar Gramps op de computer zelf een datum schrijft die het niet terug kan lezen,
of erop vastloopt, schrijft Gramps Connect hem correct. Alleen uw eigen
taal wordt gedownload, de eerste keer dat die nodig is.

#### Maankalenders <a id="lunar-calendars"></a>

Datums in de Chinese, Koreaanse en Vietnamese maankalender (nieuw in
Gramps 6.2) worden ook getoond en gelezen, op de traditionele manier
geschreven in het Chinees, Koreaans en Vietnamees (‘2024年正月1日’,
‘2024년 정월 1일’, ‘Năm 2024 Tháng Giêng Ngày 1’, met 闰/윤 voor een
schrikkelmaand).

Draait de server Gramps 6.2 of later, dan biedt de volledige datumeditor
die kalenders aan, met een schakelaar ‘Schrikkelmaand’ naast de maand. Een
oudere server kan ze niet opmaken of sorteren, dus daar worden ze alleen
aangeboden voor een datum die er al een gebruikt.

### Namen <a id="names"></a>

Kies een naamopmaak: de standaardnotaties van Gramps plus eventuele
eigen notaties die in de stamboom zijn opgeslagen. De standaard is
‘Achternaam, Voornaam Achtervoegsel’, zoals in Gramps op de computer.

Namen volgen de notatie overal waar ze worden getoond: de kolom Naam van de
lijst Personen, vader en moeder van een gezin, details, keuzevensters,
Start, zoekresultaten en het onderwerp van Kaart/Tijdlijn. Ze volgen
precies de regels van Gramps op de computer, inclusief het weglaten van een komma
of haakjes naast een ontbrekend deel.

Een paar dingen houden hun eigen opmaak:

- De Boom-, Waaier- en Generaties-grafieken en de tekst van verhalen houden hun indeling met de voornaam eerst.
- De ouders van een gezin, partners en deelnemers aan gebeurtenissen in zoekresultaten en op de kaart Wijzigingslog van de Startpagina (en Beeld > Wijzigingslog) gebruiken de eigen naamopmaak van de server, omdat het zoeken op de server niet om een andere kan worden gevraagd. Bladwijzers en Bezocht volgen de uwe. De personen zelf volgen nog steeds uw notatie.

### Personen sorteren volgens de naamopmaak <a id="sorting-people-by-the-name-format"></a>

De lijst Personen sorteert ook volgens de naamopmaak, zoals Gramps op de computer doet. Met ‘Achternaam, Voornaam Achtervoegsel’ wordt op achternaam gesorteerd en dan op voornaam. Met ‘Voornaam’ of ‘Voornaam Achternaam Achtervoegsel’ op voornaam en dan op achternaam. Klikken op de kop van de kolom Naam keert dezelfde volgorde om. Personenkiezers in bewerkvensters tonen personen in dezelfde volgorde.

Het sorteren volgt de delen van de naam in de volgorde waarin de notatie ze schrijft. Achternaam en voornaam beslissen. Andere delen (achtervoegsel, titel, bijnaam) tellen alleen als een eigen notatie ermee begint: een notatie met de bijnaam vooraan sorteert bijvoorbeeld op bijnaam. Sorteren op die andere delen is trager in een grote stamboom.

Als u de notatie in Voorkeuren wijzigt, wordt de lijst meteen opnieuw gesorteerd, tenzij u op een andere kolom hebt geklikt om op te sorteren.

### De eigen weergave van een naam <a id="a-names-own-display-format"></a>

Eén naam kan van de naamopmaak van de stamboom afwijken. Open in de naameditor van een persoon **Weergave en achternaamgroep** en kies **Weergeven als**. Kies bijvoorbeeld ‘Voornaam Achternaam Achtervoegsel’ voor iemand wiens naam vreemd leest met de achternaam eerst. ‘Standaard’ betekent de notatie van de stamboom, en de lijst bevat ook de eigen notaties van de stamboom. Het onderdeel opent vanzelf als de naam al een eigen notatie of een achternaamgroep heeft.

Net als in Gramps op de computer staat die naam dan in zijn eigen notatie overal waar die van de stamboom zou gelden: lijsten, kiezers, details, de Startpagina en het onderwerp van de Landkaart en Tijdlijn. Een notatie die niet meer bestaat, of een eigen notatie die in Gramps op de computer is uitgezet, valt terug op die van de stamboom.

Namen die de server opmaakt negeren de eigen notatie van een naam: de ouders en partners van een persoon in de detailpanelen, plus de zoekresultaten en vermeldingen in het Wijzigingslog die hierboven zijn genoemd.

De naameditor heeft geen **Sorteren als**: hier sorteert iedereen volgens de naamopmaak van de stamboom. Een ‘Sorteren als’ die in Gramps op de computer is ingesteld blijft bij het opslaan ongewijzigd.

### Achternaamgroepen <a id="surname-groups"></a>

Spellingsvarianten van één familienaam kunnen worden gegroepeerd, zoals in Gramps op de computer: Smyth en Smythe bijvoorbeeld onder Smith. Zoeken naar ‘Smith’ in de lijst Personen vindt dan ook de Smyths en Smythes. Zoeken naar ‘Smyth’ vindt nog steeds alleen de Smyths.

Om één naam te groeperen opent u de naameditor, vouwt u **Weergave en achternaamgroep** uit en typt u de groep in **Groeperen als**. Redacteuren (en hoger) krijgen ook **Iedereen met de naam Smyth groeperen als Smith**, dat elke Smyth in de stamboom tegelijk groepeert. Bij een achternaam die al is gegroepeerd staat dat onder het veld, met een knop om het groeperen te stoppen.

Iedereen groeperen, of daarmee stoppen, gebeurt als u de persoon opslaat. Tot dan toont de naameditor wat er zal veranderen, met een knop **Maak ongedaan**, en de bewerking annuleren laat het vervallen. (Gramps op de computer past het toe zodra de naameditor sluit.) Na het opslaan staat het niet in de wijzigingsgeschiedenis, dus daar kan het niet ongedaan worden gemaakt.

De gegevens van een persoon tonen **Gegroepeerd als** als de naam een andere groep heeft dan de eigen achternaam.

Groepen die iemand anders maakt terwijl u de app open hebt bereiken u als u terugkomt op het tabblad of een naameditor opent. Groepen die op één naam zijn ingesteld blijven vanzelf bij.

Personenkiezers in bewerkvensters (bijvoorbeeld om een partner te kiezen) volgen groepen zoals de lijst Personen dat doet. Een zoekopdracht die is getypt voordat de app klaar was met het ophalen van de groepen, werkt zichzelf bij zodra ze er zijn.

### Naamdelen in de gegevens van een persoon <a id="name-parts-in-a-persons-details"></a>

De gegevens van een persoon tonen de delen van de naam die de naamopmaak weglaat: **Titel**, **Achtervoegsel**, **Roepnaam**, **Bijnaam** en **Bijnaam van de familie**. Met de standaardnotatie (‘Achternaam, Voornaam Achtervoegsel’) staat een bijnaam of roepnaam dus hier in plaats van te verdwijnen.

Een deel dat de notatie al toont wordt niet herhaald. Een achtervoegsel staat hier bijvoorbeeld alleen als de naam in een notatie zonder achtervoegsel wordt getoond, zoals ‘Voornaam’.

Ook het type van de naam verschijnt als het geen geboortenaam is (bijvoorbeeld de naam na een huwelijk), en de datum van de naam als die er is.

### Plaatsen <a id="places"></a>

Ook de plaatsopmaken van Gramps staan hier:

- automatische plaatstitels aan of uit,
- welke notatie wordt gebruikt,
- een lijst met notaties die u kunt aanvullen. Elke notatie kiest welke
  niveaus van de plaatshiërarchie worden getoond, een taal, hoe een
  huisnummer aan de straat wordt gekoppeld en of de volgorde wordt
  omgedraaid, met een voorbeeld van elke notatie op een plaats uit uw
  stamboom.

Plaatstitels volgen de notatie in de tabel Gebeurtenissen, details, de
Kaart, de Tijdlijn, verhalen en zoekresultaten. De tabel Plaatsen is de
uitzondering: die toont de opgeslagen titel van elke plaats, de tekst
waarin het zoekvak zoekt (zie
[Doorzoekbare plaatstitels](Data-Model-and-Editing.nl#place-titles-you-can-search)).
De plaats van een gebeurtenis wordt genoemd zoals die heette op de datum
van de gebeurtenis, met de gedateerde plaatsnamen en bovenliggende plaatsen
van Gramps.

De tabel Plaatsen sorteert op de eigen naam van elke plaats en dan op de
opgeslagen titel, zodat die aansluit bij automatische titels die met de
naam van de plaats beginnen, zoals de standaardnotatie ‘Volledig’.

De eerste keer dat plaatsen met automatische titels worden getoond,
downloadt Gramps Connect de plaatsenlijst nog een keer om de extra
gegevens op te halen die het nodig heeft.

### Verslagen en exports <a id="reports-and-exports"></a>

Nieuwe verslagen beginnen met dezelfde datum- en naamopmaken. Exports, en
de plaatsopmaak van een verslag, houden de eigen Gramps-instellingen van
de server.

### Gramps-ID's voor nieuwe records <a id="gramps-ids-for-new-records"></a>

Stel onder **Nieuwe records** de Gramps-ID-notatie voor elk soort record
in, zoals Gramps' eigen `I%04d` (I0001, I0002, ...). **De standaard-ID's van Gramps gebruiken** vult ze alle negen in.

Gramps Connect geeft een nieuw record het volgende nummer na het hoogste
dat al in gebruik is. Anders dan Gramps op de computer vult het geen gaten op.
Neemt iemand anders op hetzelfde moment dezelfde ID, dan probeert het het
gewoon opnieuw. Een soort die leeg blijft, krijgt standaard-ID's van
Gramps (I0001, F0001, ...) van de server.

Deze notaties gelden voor records die in Gramps Connect worden gemaakt,
niet voor geïmporteerde bestanden. Imports houden de ID's uit het bestand
(@I12@ uit een GEDCOM wordt I0012), en alleen een ID die al bezet is,
wordt hernummerd.

### Leeftijdsgrens voor levenden <a id="living-age-limit"></a>

Onder **Levende personen** bepaalt de **Leeftijdsgrens voor levenden** (standaard 110, zoals in Gramps) hoe lang na de geboorte iemand zonder vastgelegd overlijden nog als levend telt. De jubilea op de Startpagina gebruiken die voor **Alleen levenden**. Het is dezelfde instelling als de maximale leeftijd waarop iemand waarschijnlijk nog leeft in Gramps op de computer, en wordt daaruit geïmporteerd (zie hieronder).

### Citaatsjablonen <a id="citation-templates"></a>

Het tabblad **Citaten** heeft, in deze volgorde:

- **Standaard weergavesjabloon**: hoe citaten boven aan elk citaat en elke bron worden uitgeschreven, tenzij er een om een ander vraagt: **Verouderd** (dat van Gramps zelf, de standaard), **Verbeterd**, een van de stamboom zelf, of een dat bij Gramps Connect hoort (Find a Grave, FamilySearch, en algemene voor online records, archieven, boeken, kranten en grafstenen). Onder de keuze staan een beschrijving van het gekozen sjabloon en een paar citaten uit de stamboom die ermee zijn uitgeschreven.
- **Citaatelementen**: de namen waarmee sjablonen worden geschreven en waarin geplakte citaten worden opgedeeld.
- **Sjablonen**: elk sjabloon met zijn twee regels, het standaardsjabloon met de markering **Standaard**, en **Nieuw sjabloon**.
- **Geplakte citaten herkennen**: hoe zeker een treffer moet zijn voordat een geplakt citaat zonder vragen wordt opgedeeld.

Hoe sjablonen, elementen en plakken werken staat op de pagina [Citaten](Citations.nl).

### Instellingen importeren uit Gramps op de computer <a id="importing-settings-from-gramps-desktop"></a>

Het tabblad **Importeren** van de stamboominstellingen kopieert via **Importeren uit Gramps Desktop…** dezelfde instellingen uit Gramps op uw computer, waaronder ID-notaties, de leeftijdsgrens voor levenden, de marge voor datums met ‘omstreeks’ en de opmaak van citaten:

1. Kies de `gramps.ini` ervan (Linux en macOS:
   `~/.config/gramps/gramps60/`; Windows: `%APPDATA%\gramps\gramps60\`).
2. Als u eigen plaatsopmaken hebt gemaakt, voeg dan `place_formats.xml`
   uit de map erboven toe.
3. Kies de taal waarin Gramps op uw computer draait, omdat Gramps de
   datumnotaties in elke taal anders nummert.

Een voorbeeld toont elke gevonden instelling, wat die zou worden en wat die nu is. Instellingen die u in Gramps nooit hebt gewijzigd hebben de markering ‘Standaard van Gramps’ en zijn niet aangevinkt. Er wordt niets opgeslagen tot u op Opslaan drukt: na het importeren krijgen de gewijzigde tabbladen een stip en opent het eerste ervan, zodat u ze voor het opslaan kunt nakijken.

## Uw profiel <a id="your-profile"></a>

**Gebruikersmenu → Profiel** toont uw naam en e-mailadres, en laat u uw
wachtwoord wijzigen.

### Uw wachtwoord wijzigen <a id="changing-your-password"></a>

Voer uw huidige wachtwoord één keer in en het nieuwe twee keer. Op Gramps
Web API 3.25.0 of later meldt het wijzigen van uw wachtwoord u af op
alle andere plekken waar u bent aangemeld (andere browsers, andere
apparaten, andere vensters van de app), maar dit venster blijft
aangemeld. Op oudere servers lopen uw andere sessies gewoon door.

## API-sleutels <a id="api-keys"></a>

**Gebruikersmenu → API-sleutels…** toont de sleutels waarmee Gramps op uw
computer, of een ander programma, uw stamboom kan openen, met wanneer elke
sleutel is gemaakt en voor het laatst is gebruikt.

### Een sleutel maken <a id="creating-a-key"></a>

Maak er een met een naam als ‘Gramps op mijn laptop’, kopieer hem één keer
en plak hem waar het programma om een Gramps Web API-sleutel vraagt
(`GRAMPS_WEB_API_KEY`). Een sleutel kan de stamboom lezen en bewerken,
maar uw account niet wijzigen.

### Een sleutel verwijderen <a id="removing-a-key"></a>

Een sleutel verwijderen sluit alleen dat programma of die computer af,
bijvoorbeeld een kwijtgeraakte laptop. Sleutels die Gramps Web Sync voor
zichzelf maakt, verschijnen hier ook.

### Oudere servers <a id="older-servers"></a>

Op een server ouder dan gramps-web-api 3.23.0 biedt het venster in plaats
daarvan aan de sleutel van uw huidige sessie te kopiëren. Die sleutel
heeft volledige toegang, verloopt nooit en kan later niet worden
verwijderd; op die servers maakt zelfs het wijzigen van uw wachtwoord er
geen einde aan.

## Back-ups <a id="backups"></a>

### Een back-up maken <a id="make-backup"></a>

**Stambomen → Back-up maken…** slaat de hele stamboom op als een Gramps XML-bestand (`.gramps`), met privérecords en levende personen, wat er het laatst ook in het exportvenster was ingesteld. Het is het bestand dat **Terugzetten uit back-up…** leest, en Gramps op de computer kan het ook importeren. Net als bij elke export staat het bestand als het klaar is in Uitvoer, waar u het kunt downloaden.

### Wat er niet in een back-upbestand zit <a id="what-a-backup-file-leaves-out"></a>

Een `.gramps`-bestand bevat de records van de stamboom, maar niet alles eromheen. Het venster Back-up maken somt op wat er ontbreekt, met een downloadknop bij elk deel dat te downloaden is:

- **Mediabestanden**: foto's en documenten, en ook de inhoud van opgeslagen filters, eigen regels, Gramplets en kaartoverlays, die als mediabestanden worden bewaard. **Media downloaden** slaat ze allemaal op als één `.zip`.
- **Instellingen in deze browser**: indeling, kolombreedtes, vensterposities, zoeksites en concepten. **Instellingen exporteren** slaat hetzelfde bestand op als Voorkeuren → Algemeen → Importeren en exporteren (zie [Uw instellingen exporteren, importeren en terugzetten](#exporting-importing-and-resetting-your-settings)).
- **De voorkeuren van de stamboom** (datum- en plaatsopmaken, citaatsjablonen) en **gebruikersaccounts** staan op de server en zitten in geen enkele download.

### Een back-up terugzetten <a id="restore-from-backup"></a>

**Stambomen → Terugzetten uit back-up…** maakt de hele stamboom gelijk aan een `.gramps`-back-upbestand: records die niet in het bestand staan worden verwijderd en de rest wordt overschreven. Voordat er iets verandert ziet u wat er zou worden toegevoegd, overschreven en verwijderd, en het kan niet ongedaan worden gemaakt. Mediabestanden zet u apart terug, met **Stambomen → Importeren → Media…** en de `.zip` van Media downloaden.

### Een back-up van Gramps Connect Desktop maken <a id="backing-up-gramps-connect-desktop"></a>

Bij Gramps Connect Desktop staat alles wat de app op uw computer bewaart in de map `~/.gramps-connect-desktop`: de stambomen, media, gebruikersaccounts en de voorkeuren van elke stamboom. Die map kopiëren terwijl de app gesloten is, is de meest volledige back-up, en haar terugkopiëren herstelt alles.

De instellingen in uw browser zitten misschien niet in die map (onder Linux opent de app in uw gewone browser, die ze in zijn eigen profiel bewaart), dus gebruik ook **Instellingen exporteren**. Samen dekken de map en het instellingenbestand wat gebruikers van Gramps op de computer bewaren als hun database, `custom_filters.xml` en `.ini`-bestanden.

## De lokale cache bijwerken <a id="updating-the-local-cache"></a>

Gramps Connect bewaart een kopie van uw stamboom in de browser zodat
lijsten snel openen, en controleert die bij de server telkens wanneer u
een lijst opent. Als een lijst er toch verouderd uitziet, bijvoorbeeld
nadat de stamboom op de server is vervangen of verplaatst, gooit
**Extra → Lokale cache bijwerken…** de kopie in deze browser weg en
downloadt de stamboom opnieuw.

Op de server verandert niets, dus iedereen kan het gebruiken, welke rol
hij ook heeft. Bij een grote stamboom duurt de download even, en de lijsten
vullen zich naarmate hij binnenkomt.

## Het Help-menu <a id="the-help-menu"></a>

### Gegevens van de onderzoeker <a id="researcher-information"></a>

**Hulp → Onderzoeker** toont de contactgegevens van de onderzoeker van de
stamboom (naam, adres, telefoon, e-mail), de gegevens die in de kop van
een GEDCOM-export horen. Iedereen in de stamboom kan ze bekijken; de knop
Bewerken verschijnt alleen voor de eigenaar van de stamboom.

### Systeeminformatie voor foutmeldingen <a id="system-information-for-bug-reports"></a>

**Hulp → Systeeminformatie** toont de versies van alles wat meedoet
(Gramps, Gramps Web API, Gramps Connect, Gramps Object Query Language) en
de serverfuncties die bepalen wat u ziet, zoals of e-mail is ingesteld en
welke bestanden miniaturen krijgen. Een knop Kopiëren kopieert alles om in
een foutmelding te plakken.

Een sitebeheerder, of de eigenaar van een server met één stamboom, ziet
ook een sectie Waarschuwingen met verouderde serverinstellingen en wat u in
plaats daarvan gebruikt.

### Discussieforum <a id="discussion-forum"></a>

**Hulp → Discussieforum** opent de categorie gramps-connect op het
[Discourse-forum van Gramps](https://gramps.discourse.group/c/gramps-connect/35)
in een nieuw browsertabblad. Daar kunt u vragen stellen, tips delen of
een probleem bespreken voordat u een bugmelding indient.

### De blog en rondleidingen van Gramps Connect <a id="the-gramps-connect-blog-and-tours"></a>

**Hulp → Blog en rondleidingen van Gramps Connect** opent de [blog van Gramps Connect](https://dsblank.github.io/gramps-connect/blog/) in een nieuw browsertabblad. Daar staan nieuws over nieuwe versies en stukken over nieuwe functies. Dit is de eigen blog van het project, niet het blog van uw stamboom in het menu Beeld.

De link **Tours** op de blog gaat naar de [rondleidingen](https://dsblank.github.io/gramps-connect/tour/): presentaties met een verteller die vanzelf afspelen, zoals een overzicht van wat Gramps Connect kan en een rondleiding door uw eerste tien minuten met de desktop-app. Elke rondleiding heeft een link **All tours** terug naar de lijst.

Komt er een nieuw bericht uit, dan verschijnt een kleine stip op het menu **Hulp**, en **Blog en rondleidingen van Gramps Connect** toont hoeveel berichten u nog niet hebt gezien. De blog van daaruit openen wist dat. Gramps Connect kijkt één keer per dag of er nieuwe berichten zijn. De eerste keer noteert het alleen welke er al staan, zodat u geen melding over oude krijgt. Wat u hebt gezien wordt in deze browser onthouden.

Wilt u dit niet, zet dan **Controleren op nieuws over Gramps Connect** uit in **Voorkeuren → Algemeen → Meldingen** (zie [Nieuws over Gramps Connect](#gramps-connect-news)).

### Deze wiki, in de app <a id="this-wiki-inside-the-app"></a>

**Hulp → Documentatie** opent de pagina's van deze wiki in de app zelf,
met navigatie in de zijbalk, links tussen pagina's en afbeeldingen, in
plaats van naar een browsertabblad te gaan. Een link ‘Openen op GitHub’
leidt nog steeds naar de echte wikipagina voor wie die wil bewerken of
becommentariëren. De link ‘Het overzicht lezen’ onder Hulp → Over Gramps Connect opent
deze wiki direct in een nieuw tabblad.

### Gramps Connect steunen <a id="supporting-gramps-connect"></a>

**Hulp → Over Gramps Connect** eindigt met een link naar de manieren om de ontwikkeling van Gramps Connect te steunen. Die opent [Hoe kan ik Gramps Connect steunen?](FAQ.nl#how-can-i-support-gramps-connect) in een nieuw tabblad, met de huidige mogelijkheden, zodat die kunnen veranderen zonder een nieuwe versie van de app.

### De wiki doorzoeken <a id="searching-the-wiki"></a>

Het zoekvak bovenaan de zijbalk van Documentatie doorzoekt elke pagina van
deze wiki, in de taal waarin u hem leest. De resultaten tonen de pagina en
de sectie met de gevonden woorden gemarkeerd; klik op een resultaat om
direct naar die sectie te gaan, waar de treffers gemarkeerd blijven tot u
een link volgt of teruggaat. Hoofdletters en accenten maken niet uit,
dus ‘eintrage’ vindt ook ‘Einträge’, en Chinese, Japanse en Koreaanse
zinnen worden gezocht zoals ze geschreven zijn. Druk op Esc om het vak te
legen.

### Vertaalde pagina's <a id="translated-pages"></a>

Als een pagina een vertaling heeft in de huidige taal van de app, toont
Documentatie die, en valt terug op Engels voor elke pagina die nog niet is
vertaald. Vertalingen zijn gewone wikipagina's ernaast, bijvoorbeeld
`Home.de.md`. De zijbalk wordt op dezelfde manier vertaald.

De wiki heeft vertalingen in het Duits, Frans, Spaans, Nederlands en
vereenvoudigd Chinees; meer talen zijn gepland.
