<!-- translated-from-sha: cc9ab0f05462 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Gramplets) · [Deutsch](Gramplets.de) · [Español](Gramplets.es) · [Français](Gramplets.fr) · [简体中文](Gramplets.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Gramplets en de add-onwinkel

Gramplets zijn de add-ons van Gramps Connect: kleine Python-programma's die
de stamboom bevragen en een resultaat tonen, zoals een tabel, een grafiek,
platte tekst of HTML. Om uw eigen te schrijven, zie
[Gramplets schrijven](Writing-Gramplets.nl).

![Het Gramplet ‘Age at Death by Decade’ installeren uit de ‘Gramplet Store’ en het dan uitvoeren vanuit het menu ‘Gramplets’: het opent in een eigen venster en tekent zijn grafiek](images/gramplets.gif)

## Twee soorten Gramplets <a id="two-kinds-of-gramplet"></a>

- **Gramplets** draaien vanuit het menu **Gramplets**, in een eigen
  venster.
- **Weergave-Gramplets** staan in een paneel onder een lijst (Personen,
  Gezinnen of elk ander soort record) en volgen wat u daar selecteert.

## Echt Python, in uw browser <a id="real-python-in-your-browser"></a>

Elke Gramplet is echt Python en draait direct in uw browsertabblad onder
[Pyodide](https://pyodide.org/) (CPython gecompileerd naar WebAssembly),
op lokaal gebouwde wheels van Gramps' eigen datamodel `gramps.gen.lib`. Er
wordt niets op uw computer geïnstalleerd en niets draait op een server.
Zie [Architectuur](Architecture.nl#add-ons-run-python-in-the-browser).

Dat betekent ook dat elke Gramplet te bewerken is. Open er een in de
Gramplet-editor van de app en u kijkt naar de echte broncode, die u kunt
wijzigen: hoe een grafiek eruitziet, waar een zoekfunctie naar zoekt, of
een nieuwe Gramplet vanaf nul, allemaal zonder de app te verlaten.

## Wie Gramplets kan gebruiken <a id="who-can-use-gramplets"></a>

Iedereen die bij de stamboom is ingelogd, kan de Gramplets ervan
**uitvoeren**. Alleen de **Eigenaar** van de stamboom of een site-
**Beheerder** kan ze **schrijven**: er een maken, de code bewerken, of er
een installeren, bijwerken of verwijderen via de winkel. Voor alle anderen
verschijnen de winkel, **Nieuwe Gramplet…** en de bewerkpotloden niet.

| Rol | Gramplets uitvoeren | Gramplets schrijven / installeren |
|---|---|---|
| Gast | ✓ (behalve privé-Gramplets) | — |
| Lid | ✓ | — |
| Bijdrager | ✓ | — |
| Redacteur | ✓ | — |
| Eigenaar | ✓ | ✓ |
| Beheerder | ✓ | ✓ |

### Waarom schrijven eigenaarsrechten vereist <a id="why-writing-needs-owner-rights"></a>

De code van een Gramplet draait in de browser van iedereen die hem
gebruikt, dus een wijziging raakt de stamboom voor iedereen, niet alleen
uw eigen bewerkingen. Daarvoor zijn meer rechten nodig dan een redacteur
normaal heeft.

### Privé-Gramplets <a id="private-gramplets"></a>

Een Gramplet wordt opgeslagen als gewoon mediaobject met het label
*Gramplet*, dus de gewone privacyregels gelden: is hij als privé
gemarkeerd, dan zien gasten hem niet.

### Gramplets die gegevens wijzigen <a id="gramplets-that-change-data"></a>

Alleen een eigenaar of beheerder kan **Gegevenswijzigingen toestaan** voor
een Gramplet aanzetten (zie [Gegevens wijzigen](#changing-data)). Iedereen
kan een **proefrun** van zo'n Gramplet doen, die niets opslaat. Het
**opslaan** van de wijzigingen vereist **Redacteur**-rechten of hoger (de
eigen rechten van de server om toe te voegen, te bewerken en te
verwijderen), dus voor gasten, leden en bijdragers is de knop
**Uitvoeren** uitgeschakeld.

## De Gramplet-winkel <a id="the-gramplet-store"></a>

De winkel is een catalogus in de app: open hem via
**Gramplets → Gramplet-winkel…**. Er zijn twee tabbladen, **Gramplets** en
**Weergave-Gramplets**. Installeer, werk bij of verwijder elk item met één
klik.

### Na het installeren <a id="after-installing"></a>

- Een geïnstalleerde Gramplet verschijnt meteen in het menu Gramplets,
  gegroepeerd per categorie.
- Een geïnstalleerde Weergave-Gramplet wordt aan een lijst toegevoegd met
  de **+** in het paneel Weergave-Gramplets van die lijst.

### Nieuwe Gramplets zonder bijwerken <a id="new-gramplets-without-upgrading"></a>

De winkel wordt los van de releases van Gramps Connect gepubliceerd. De
catalogus is statische inhoud
([`gramplet-store/`](https://github.com/dsblank/gramps-connect/tree/main/gramplet-store)
in de repository) die de draaiende app ophaalt, geen onderdeel van de
app-build, dus nieuwe Gramplets kunnen verschijnen zonder dat iemand
Gramps Connect bijwerkt.

### Gramplets in de winkel <a id="gramplets-in-the-store"></a>

Deze draaien vanuit het menu Gramplets:

| Gramplet | Wat hij doet |
|---|---|
| Age at Death by Decade | Grafiek van de mediane leeftijd bij overlijden per decennium van geboorte of overlijden |
| Mark Unsourced People Private | Markeert iedereen zonder enige bron als privé — wijzigt gegevens, dus openen is een proefrun die laat zien wie zou veranderen, en **Uitvoeren** slaat het op (zie [Gegevens wijzigen](#changing-data)) |
| People Without Sources | Iedereen zonder citaat op zichzelf of op een van zijn gebeurtenissen (een scan van de hele stamboom met voortgangsbalk) |
| Possible Duplicate People | Personen met dezelfde naam die binnen een paar jaar van elkaar zijn geboren, om te controleren en samen te voegen |
| Tag People | Voegt een label dat u uit een lijst kiest toe aan iedereen in het huidige Personen-filter — wijzigt gegevens, dus het is een proefrun tot u op **Uitvoeren** klikt |

### Weergave-Gramplets in de winkel <a id="view-gramplets-in-the-store"></a>

Deze staan onder een lijst:

| Weergave-Gramplet | Wat hij doet |
|---|---|
| Age-at-Death Histogram | Interactief plotly-histogram van de leeftijd bij overlijden in de hele stamboom (of de huidige gefilterde lijst) |
| All Relationships to Home Person | Elke manier waarop de geselecteerde persoon verwant is aan uw startpersoon, met de gemeenschappelijke voorouders waar elke relatie via loopt |
| Attributes / Backlinks / Children / Citations / Coordinates / Events / Gallery / Notes | Detailpanelen in de stijl van de desktop-Gramplets voor het geselecteerde record |
| Born In | Opzoeken op geboorteplaats |
| Crossing Relationships | Zoekopdrachten over records heen: personen geboren en overleden op dezelfde plaats, goed onderbouwde personen zonder notities, gezinnen met meer dan 4 kinderen |
| GOQL Query | Typ een ruwe GOQL-where-clausule en kies veldexpressies als kolommen |
| Hello Table | Het minimale startvoorbeeld |
| People Search | Live zoeken naar Personen terwijl u typt, op naam, geslacht en overlijdensdatum |
| Phonebook Surname Sort | Sorteren op achternaam zonder onderscheid in accenten (bijv. "Müller" komt naast "Muller") |
| Relationship to Home Person | Hoe de geselecteerde persoon verwant is aan uw startpersoon, met een grafiek van de personen daartussen (zie hieronder) |
| Selected Record | Reageert op het record dat op dat moment open is |
| To-Do / Todo Tracker | Houdt onderzoekstaken in de hele stamboom bij |
| Tree Statistics | Een dashboard met aantallen records en afgeleide percentages |

### De verwantschapsgrafiek <a id="the-relationship-chart"></a>

**Relationship to Home Person** zegt hoe de geselecteerde persoon verwant
is aan uw startpersoon, met dezelfde woorden die de statusbalk van Gramps
Desktop gebruikt ("achterneef"). Daaronder tekent het de personen via wie
de verwantschap loopt.

De grafiek is de in de genealogie gebruikelijke "omgekeerde V". De
gemeenschappelijke voorouder staat bovenaan, of het voorouderpaar naast
elkaar. De lijn van uw startpersoon loopt links naar beneden en die van de
geselecteerde persoon rechts, één rij per generatie. Bij een verwantschap
met generatieverschil is één kant gewoon een rij langer. Elke kaart toont
de naam van de persoon (in de naamnotatie van uw stamboom), de jaren en
hoe die verwant is aan uw startpersoon; beweeg de muis over een kaart voor
de volledige datums. Klik op een kaart voor dezelfde keuzes als bij een
persoon in een Gramplet-tabel: openen in Personen, of tonen op de Kaart,
de Tijdlijn of in de Boom.

Een partner verschijnt als twee kaarten naast elkaar verbonden, en een
directe voorouder of nakomeling is één kolom.

### Aangetrouwde familie <a id="in-laws"></a>

De verwantschapsrekenaar van Gramps, die gramps-connect om de bewoording
vraagt, geeft alleen bloedverwanten (inclusief stief- en
halfverwantschappen) en partners, dus de statusbalk van Gramps Desktop
toont niets voor de vader van uw vrouw. Gramps Desktop vindt aangetrouwde
familie alleen in zijn snelweergave **Alle relaties**.

De grafiek vindt ze op dezelfde manier: als er geen bloedverwantschap is,
zoekt hij via een huwelijk aan één of beide kanten. Dat dekt de familie
van uw partner ("vader van de echtgenote"), de partners van uw familie
("echtgenote van de broer") en de partners van de familie van uw partner
("echtgenote van de broer van de echtgenote"). Elke aangetrouwde persoon
staat naast zijn of haar partner, verbonden door ringen, en de kaarten
voorbij een huwelijk zeggen hoe ze daardoor verwant zijn.

### Verwantschapsgrafieken in uw eigen Gramplets <a id="relationship-charts-in-your-own-gramplets"></a>

De grafiek hoort bij de app en wordt niet door het Gramplet getekend, dus
elk Gramplet kan er een tonen. `db.get_relationship_paths()` vindt de
personen tussen twee personen, elk gelabeld met de verwantschap tot de
eerste, en `relationship_chart(path)` tekent een van die paden. Een pad is
gewone data, dus een Gramplet kan eerst het label van elke kaart wijzigen,
of een eigen pad bouwen. Zie de help **Writing a Gramplet** in de editor.

## Het paneel Weergave-Gramplets <a id="the-view-gramplets-panel"></a>

Op elke lijst (Personen, Gezinnen, Gebeurtenissen, …) verschijnen de
Weergave-Gramplets die u hebt toegevoegd als tabbladen in een inklapbaar
paneel **Weergave-Gramplets** onder de tabel.

Het paneel is eerst ingeklapt, en een Weergave-Gramplet draait alleen
zolang het paneel open is: uitklappen voert het geselecteerde tabblad uit.
Het paneel ingeklapt laten kost niets, want er wordt geen Python geladen
tot u het opent.

De eerste run in een sessie laadt ook de Python-omgeving in de browser,
dus die kan een paar seconden duren. Latere runs zijn snel.

## Gramplets in een eigen venster <a id="gramplets-in-their-own-window"></a>

Een Gramplet (in tegenstelling tot een Weergave-Gramplet) is aan geen
enkele lijst gebonden. Kies er een uit het menu **Gramplets**, dat in
submenu's per categorie is ingedeeld zodra er meer dan één is, en hij opent
in een zwevend venster.

### Uitvoeren <a id="running"></a>

Een Gramplet draait zodra het venster opent. Een Gramplet die eerst invoer
nodig heeft, zoals een achternaam of een aantal generaties, tekent eigen
velden en een knop **Uitvoeren**, dezelfde widgets die Weergave-Gramplets
gebruiken.

Gramplets die gegevens wijzigen (gemarkeerd met ✎ in het menu) doen bij
het openen een proefrun en hebben de knoppen **Proefrun** / **Uitvoeren**
en **Ongedaan maken**. Zie [Gegevens wijzigen](#changing-data).

### De lijst erachter <a id="the-list-behind-it"></a>

Als er in de hoofdweergave een lijst open is, ziet de Gramplet het
geselecteerde record en het huidige filter daarvan, zoals ze waren toen de
run begon. Daarna ergens anders heen gaan verandert een lopende run niet.

### Voortgang en Annuleren <a id="progress-and-cancel"></a>

Een langere Gramplet toont een voortgangsbalk terwijl hij werkt.
**Annuleren** stopt hem meteen en houdt wat hij tot dan toe had gemaakt.

### Doorwerken terwijl hij draait <a id="working-while-it-runs"></a>

Minimaliseer een venster (▾) en het wordt een kleine chip onder in het
scherm die toont hoe ver hij is; de run gaat door. Als een
geminimaliseerde Gramplet klaar is, krijgt u een melding met een knop
**Tonen**.

Meerdere Gramplets kunnen tegelijk draaien (tot vijf vensters), elk
onafhankelijk, en ze blijven open terwijl u tussen weergaven wisselt.

### Verplaatsen en formaat wijzigen <a id="moving-and-resizing"></a>

Sleep een venster aan de titelbalk, wijzig het formaat vanuit de hoek, of
maximaliseer het (⤢, of dubbelklik op de titel). Elke Gramplet onthoudt
de grootte en positie van zijn venster in uw browser.

### De code bewerken <a id="editing-its-code"></a>

Voor de eigenaar van de stamboom of een sitebeheerder heeft de titelbalk
van het venster een potlood (✎) dat de Gramplet-editor opent. Opslaan
start het venster opnieuw met uw wijzigingen.

### Sluiten <a id="closing"></a>

Om een Gramplet opnieuw vanaf het begin uit te voeren, sluit u het venster
en kiest u hem opnieuw uit het menu. Een venster sluiten dat nog draait,
vraagt eerst om bevestiging, net als de pagina verlaten of herladen. Het
browsertabblad sluiten stopt elke run.

Resultaten worden alleen in het venster getoond; ze worden nog nergens
opgeslagen.

## Gegevens wijzigen <a id="changing-data"></a>

Een Gramplet (nooit een Weergave-Gramplet) kan records wijzigen en
verwijderen zodra **Gegevenswijzigingen toestaan** ervoor aan staat. Zulke
Gramplets zijn gemarkeerd met ✎ in het menu, en niets wat ze doen wordt
opgeslagen tot u daarom vraagt.

### Eerst een proefrun <a id="dry-run-first"></a>

Het venster openen doet een proefrun. Er wordt niets opgeslagen; onder de
uitvoer toont een geel vak **Proefrun** elk record dat zou veranderen, met
de oude en nieuwe waarde van elk gewijzigd veld, en elk record dat zou
worden verwijderd, met hoeveel andere records er nog naar verwijzen.

### Daarna Uitvoeren <a id="then-run"></a>

**Uitvoeren** slaat de wijzigingen op, elke groep als één transactie,
zodat die als één item in de geschiedenis van de stamboom verschijnt.
Zolang het resultaat van een echte run wordt getoond, staat in de
titelbalk **Wijzigingen opslaan**, en het vak onder de uitvoer wordt groen
en markeert elke groep als *opgeslagen*.

Weigert de server een groep, meestal omdat iemand anders een van de
records heeft gewijzigd nadat de Gramplet het las, dan wordt niets van
die groep opgeslagen, stopt de run met een fout, en blijven eerder
opgeslagen groepen opgeslagen.

### Ongedaan maken <a id="undo"></a>

Na een echte run toont het venster hoeveel groepen er zijn opgeslagen en
een knop **Ongedaan maken**, die ze terugdraait, de laatste eerst.
Ongedaan maken weigert een groep waarvan iemand de records sindsdien heeft
gewijzigd, in plaats van die bewerkingen te overschrijven. Het wordt alleen
aangeboden voor het huidige resultaat van het venster: de Gramplet opnieuw
uitvoeren, of het venster sluiten, beëindigt het.

Hoe u een Gramplet schrijft die gegevens wijzigt, leest u in
[Gramplets schrijven](Writing-Gramplets.nl#changing-data-from-code).

## Wat Gramplets nog niet kunnen <a id="what-gramplets-cant-do-yet"></a>

Gramplets kunnen records wijzigen en verwijderen, maar nog geen nieuwe
maken. Er is ook nog geen tegenhanger voor andere soorten Gramps-add-ons
(hulpmiddelen, rapporten). Zie [Roadmap en bekende beperkingen](Roadmap.nl)
voor de huidige stand van zaken.
