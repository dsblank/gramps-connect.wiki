<!-- translated-from-sha: bad6ad0bceb2 -->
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

## De hele stamboom doorzoeken <a id="searching-the-whole-tree"></a>

Eén zoekvak doorzoekt elk soort record (personen, gezinnen,
gebeurtenissen, plaatsen, bronnen) tegelijk. De resultaten staan zoals bij
een zoekmachine, gerangschikt op hoe goed elk resultaat past, met een
fragment als context.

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

## De startpersoon <a id="the-home-person"></a>

Stel een bepaalde persoon in als uw eigen ijkpunt in de stamboom. De
startpagina en sommige add-ons uit de community bouwen erop voort.

Als u de lijst Personen voor het eerst in een sessie opent, is de
startpersoon geselecteerd in plaats van de eerste rij, tenzij u al met een
bepaalde gekozen persoon aankwam.
