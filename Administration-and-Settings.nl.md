<!-- translated-from-sha: 86d108962c99 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Administration-and-Settings) · [Deutsch](Administration-and-Settings.de) · [Español](Administration-and-Settings.es) · [Français](Administration-and-Settings.fr) · [简体中文](Administration-and-Settings.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Beheer en instellingen

Deze pagina gaat over de instellingen die de eigenaar van een stamboom
beheert, de sleutels waarmee andere programma's uw stamboom kunnen openen,
en het Help-menu.

## Beheer (eigenaars van de stamboom) <a id="administration-tree-owners"></a>

De eigenaar van een stamboom krijgt een venster **Administratie** in het
gebruikersmenu.

### Mijn stamboom <a id="my-tree"></a>

Het tabblad **Mijn stamboom** toont de naam van de stamboom en het
gebruik ten opzichte van ingestelde quota voor personen en media.

### Gebruikers <a id="users"></a>

Het tabblad **Gebruikers** beheert de accounts van die stamboom.

### Instellingen voor de hele server <a id="server-wide-settings"></a>

Instellingen voor de hele server (e-mail/SMTP, `BASE_URL`,
`FRONTEND_URL`) worden niet in de app bewerkt. Stel ze in via de
omgevingsvariabelen of het configuratiebestand van de server (zie
[Installeren](Installing.nl) en [Implementeren](Deploying.nl)).

gramps-web-api bouwt instellingen die in de database zijn opgeslagen af.
Als er nog zulke instellingen zijn, toont Help → Systeeminformatie ze met
een waarschuwing.

## Voorkeuren van de stamboom <a id="tree-preferences"></a>

**Administratie → Voorkeuren** bepaalt hoe datums, namen en plaatsen van
deze stamboom worden geschreven, voor iedereen die hem in Gramps Connect
gebruikt. Alleen de eigenaar van de stamboom (of een sitebeheerder) kan ze
wijzigen.

![‘Administration’ openen via het gebruikersmenu en onder ‘Preferences’ uitgeschreven datums en namen met de voornaam eerst kiezen, dan opslaan: de pagina van George VI toont nu ‘George VI Windsor’, geboren ‘December 14, 1895’](images/preferences.gif)

### Datums <a id="dates"></a>

Kies een datumnotatie. Datums volgen die in de hele app: tabellen,
details, de Tijdlijn, verhalen, zoekresultaten en de Boom-, Waaier- en
Gezinsgrafieken. Datumvelden in bewerkvensters tonen en accepteren
dezelfde notatie.

#### Datums in uw eigen taal <a id="dates-in-your-own-language"></a>

Datums worden geschreven in de taal van uw interface, zoals Gramps
Desktop ze in die taal schrijft: met de maandnamen, de woorden voor
"omstreeks", "tussen … en" en dergelijke, en de eigen opmaak van die taal
(Duits "12. März 1854", Frans "12 mars 1854", Brits Engels 12/3/1854).
Datumvelden accepteren ook datums die in die taal worden getypt.

De lijst met datumnotaties is de eigen Gramps-lijst van uw taal, met een
voorbeeld van elke notatie, zoals in de Voorkeuren van Gramps Desktop. De
meeste notaties bestaan in elke taal ("Dag Maand Jaar" en dergelijke), en
door er een te kiezen stelt u die voor iedereen in, ieder in de eigen
taal.

Een notatie die alleen uw taal heeft (Duits "Numerisch mit führenden
Nullen", Frans "JJ/MM/AAAA") geldt alleen voor wie die taal gebruikt.
Iedereen anders houdt de gedeelde notatie, die de instelling eronder toont.

#### Elke taal waarin Gramps datums schrijft <a id="every-language-gramps-writes-dates-in"></a>

Dit omvat alle 43 talen waarin Gramps datums schrijft, ook talen waarin
maandnamen van vorm veranderen door de woorden eromheen. Russisch schrijft
"март 1789" maar "до 4 марта 1789", en Tsjechisch, Fins, Kroatisch,
Slowaaks, Sloveens en Oekraïens werken net zo.

Waar Gramps Desktop zelf een datum schrijft die het niet terug kan lezen,
of erop vastloopt, schrijft Gramps Connect hem correct. Alleen uw eigen
taal wordt gedownload, de eerste keer dat die nodig is.

#### Maankalenders <a id="lunar-calendars"></a>

Datums in de Chinese, Koreaanse en Vietnamese maankalender (nieuw in
Gramps 6.2) worden ook getoond en gelezen, op de traditionele manier
geschreven in het Chinees, Koreaans en Vietnamees ("2024年正月1日",
"2024년 정월 1일", "Năm 2024 Tháng Giêng Ngày 1", met 闰/윤 voor een
schrikkelmaand).

Draait de server Gramps 6.2 of later, dan biedt de volledige datumeditor
die kalenders aan, met een schakelaar "Schrikkelmaand" naast de maand. Een
oudere server kan ze niet opmaken of sorteren, dus daar worden ze alleen
aangeboden voor een datum die er al een gebruikt.

### Namen <a id="names"></a>

Kies een naamnotatie: de standaardnotaties van Gramps plus eventuele
eigen notaties die in de stamboom zijn opgeslagen. De standaard is
"Achternaam, Voornaam Achtervoegsel", zoals in Gramps Desktop.

Namen volgen de notatie overal waar ze worden getoond: de kolom Naam van de
lijst Personen, vader en moeder van een gezin, details, keuzevensters,
Start, zoekresultaten en het onderwerp van Kaart/Tijdlijn. Ze volgen
precies de regels van Gramps Desktop, inclusief het weglaten van een komma
of haakjes naast een ontbrekend deel.

Een paar dingen houden hun eigen opmaak:

- De lijst Personen sorteert op achternaam en dan voornaam, welke notatie
  ook, zoals Gramps Desktop.
- De Boom-, Waaier- en Gezinsgrafieken en de tekst van verhalen houden hun
  opmaak met de voornaam eerst.
- De ouders, partners en gebeurtenisdeelnemers van een gezin gebruiken in
  zoekresultaten en in de kaart Wijzigingslog op de startpagina (en in
  Beeld → Wijzigingslog) de naamnotatie van de server zelf, omdat de
  zoekfunctie van de server niet om een andere kan worden gevraagd.
  Bladwijzers en Bezocht volgen de uwe. De personen zelf volgen nog steeds
  uw notatie.

### Plaatsen <a id="places"></a>

Ook de plaatsnotaties van Gramps staan hier:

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
van de gebeurtenis, met de gedateerde plaatsnamen en omvattende plaatsen
van Gramps.

De tabel Plaatsen sorteert op de eigen naam van elke plaats en dan op de
opgeslagen titel, zodat die aansluit bij automatische titels die met de
naam van de plaats beginnen, zoals de standaardnotatie "Volledig".

De eerste keer dat plaatsen met automatische titels worden getoond,
downloadt Gramps Connect de plaatsenlijst nog een keer om de extra
gegevens op te halen die het nodig heeft.

### Rapporten en exports <a id="reports-and-exports"></a>

Nieuwe rapporten beginnen met dezelfde datum- en naamnotaties. Exports, en
de plaatsnotatie van een rapport, houden de eigen Gramps-instellingen van
de server.

### Gramps-ID's voor nieuwe records <a id="gramps-ids-for-new-records"></a>

Stel onder **Nieuwe records** de Gramps-ID-notatie voor elk soort record
in, zoals Gramps' eigen `I%04d` (I0001, I0002, ...). **Standaard-ID's van
Gramps gebruiken** vult ze alle negen in.

Gramps Connect geeft een nieuw record het volgende nummer na het hoogste
dat al in gebruik is. Anders dan Gramps Desktop vult het geen gaten op.
Neemt iemand anders op hetzelfde moment dezelfde ID, dan probeert het het
gewoon opnieuw. Een soort die leeg blijft, krijgt standaard-ID's van
Gramps (I0001, F0001, ...) van de server.

Deze notaties gelden voor records die in Gramps Connect worden gemaakt,
niet voor geïmporteerde bestanden. Imports houden de ID's uit het bestand
(@I12@ uit een GEDCOM wordt I0012), en alleen een ID die al bezet is,
wordt hernummerd.

### Leeftijdsgrens voor levenden <a id="living-age-limit"></a>

Onder **Levende personen** bepaalt de **Leeftijdsgrens voor levenden**
(standaard 110, zoals in Gramps) hoe lang na de geboorte iemand zonder
vastgelegd overlijden nog als levend telt. De jubilea op de startpagina
gebruiken die voor **Alleen levenden**. Het is dezelfde instelling als
"Maximale leeftijd waarop iemand waarschijnlijk nog leeft" in Gramps
Desktop, en wordt daaruit geïmporteerd (zie hieronder).

### Instellingen importeren uit Gramps Desktop <a id="importing-settings-from-gramps-desktop"></a>

**Importeren uit Gramps Desktop…** kopieert dezelfde instellingen,
inclusief ID-notaties en leeftijdsgrens voor levenden, uit Gramps op uw
computer:

1. Kies de `gramps.ini` ervan (Linux en macOS:
   `~/.config/gramps/gramps60/`; Windows: `%APPDATA%\gramps\gramps60\`).
2. Als u eigen plaatsnotaties hebt gemaakt, voeg dan `place_formats.xml`
   uit de map erboven toe.
3. Kies de taal waarin uw Gramps Desktop draait, omdat Gramps de
   datumnotaties in elke taal anders nummert.

Een voorbeeld toont elke gevonden instelling, wat die zou worden en wat die
nu is. Instellingen die u op de desktop nooit hebt gewijzigd, zijn
gemarkeerd als "Standaard van Gramps" en niet aangevinkt. Er wordt niets
opgeslagen tot u op Opslaan drukt.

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

Maak er een met een naam als "Gramps op mijn laptop", kopieer hem één keer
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

**Help → Onderzoeker** toont de contactgegevens van de onderzoeker van de
stamboom (naam, adres, telefoon, e-mail), de gegevens die in de kop van
een GEDCOM-export horen. Iedereen in de stamboom kan ze bekijken; de knop
Bewerken verschijnt alleen voor de eigenaar van de stamboom.

### Systeeminformatie voor foutmeldingen <a id="system-information-for-bug-reports"></a>

**Help → Systeeminformatie** toont de versies van alles wat meedoet
(Gramps, Gramps Web API, Gramps Connect, Gramps Object Query Language) en
de serverfuncties die bepalen wat u ziet, zoals of e-mail is ingesteld en
welke bestanden miniaturen krijgen. Een knop Kopiëren kopieert alles om in
een foutmelding te plakken.

Een sitebeheerder, of de eigenaar van een server met één stamboom, ziet
ook een sectie Waarschuwingen met verouderde serverinstellingen en wat u in
plaats daarvan gebruikt.

### Discussieforum <a id="discussion-forum"></a>

**Help → Discussieforum** opent de categorie gramps-connect op het
[Discourse-forum van Gramps](https://gramps.discourse.group/c/gramps-connect/35)
in een nieuw browsertabblad. Daar kunt u vragen stellen, tips delen of
een probleem bespreken voordat u een bugrapport indient.

### Deze wiki, in de app <a id="this-wiki-inside-the-app"></a>

**Help → Documentatie** opent de pagina's van deze wiki in de app zelf,
met navigatie in de zijbalk, links tussen pagina's en afbeeldingen, in
plaats van naar een browsertabblad te gaan. Een link "Openen op GitHub"
leidt nog steeds naar de echte wikipagina voor wie die wil bewerken of
becommentariëren. De link "Het overzicht lezen" onder Help → Over opent
deze wiki direct in een nieuw tabblad.

### De wiki doorzoeken <a id="searching-the-wiki"></a>

Het zoekvak bovenaan de zijbalk van Documentatie doorzoekt elke pagina van
deze wiki, in de taal waarin u hem leest. De resultaten tonen de pagina en
de sectie met de gevonden woorden gemarkeerd; klik op een resultaat om
direct naar die sectie te gaan, waar de treffers gemarkeerd blijven tot u
een link volgt of teruggaat. Hoofdletters en accenten maken niet uit,
dus "eintrage" vindt ook "Einträge", en Chinese, Japanse en Koreaanse
zinnen worden gezocht zoals ze geschreven zijn. Druk op Esc om het vak te
legen.

### Hulp vóór het aanmelden <a id="help-before-signing-in"></a>

De aanmeldpagina heeft drie links onder het formulier: **Documentatie**,
**Discussieforum** en **Over**. Ze openen hetzelfde als de bijbehorende
items in het Help-menu, zodat iemand die nog niet is aangemeld, of dat
niet lukt, toch deze wiki kan lezen, op het forum een vraag kan stellen
of kan zien wat deze site is en met welke server hij praat.

Ze staan op elke server, ook zelf gehoste, en zijn bewust klein gehouden:
de aanmeldpagina is de voordeur van uw server, geen homepage voor het
project.

### Vertaalde pagina's <a id="translated-pages"></a>

Als een pagina een vertaling heeft in de huidige taal van de app, toont
Documentatie die, en valt terug op Engels voor elke pagina die nog niet is
vertaald. Vertalingen zijn gewone wikipagina's ernaast, bijvoorbeeld
`Home.de.md`. De zijbalk wordt op dezelfde manier vertaald.

De wiki heeft vertalingen in het Duits, Frans, Spaans, Nederlands en
vereenvoudigd Chinees; meer talen zijn gepland.
