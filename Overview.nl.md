<!-- translated-from-sha: 54717b9cebd7 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Overview) · [Deutsch](Overview.de) · [Español](Overview.es) · [Français](Overview.fr) · [简体中文](Overview.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Overzicht

Gramps Connect is een op HTML gebaseerde manier om te werken aan een
stamboom die is gemaakt met [Gramps](https://gramps-project.org/), de
vrije genealogiesoftware. Het volgt dezelfde indeling en terminologie als
Gramps zelf, dus als u Gramps al eerder hebt gebruikt, zou het vertrouwd
moeten aanvoelen in plaats van als een ander programma dat u opnieuw
moet leren. Twee dingen onderscheiden het: het blijft snel, zelfs bij
zeer grote stambomen, en het is gemaakt om met meer dan één persoon
tegelijk aan dezelfde stamboom te werken.

Het bestaat in twee vormen. Een zelfstandige versie draait volledig op
uw eigen computer: een echt alternatief voor Gramps op de computer voor het
dagelijkse werk aan uw eigen stamboom, geen beperkte voorproef van iets
anders, en niets wat u erin doet wordt ergens naartoe gestuurd (zie
[Installeren](Installing.nl)). Een gedeelde, gehoste versie laat een hele
familie zich aanmelden en samen aan één stamboom werken, en daar komen de
hieronder beschreven functies voor live samenwerken pas echt tot hun
recht (zie [Implementeren](Deploying.nl)). Hoe dan ook is de interface
dezelfde: het enige verschil is of er nog iemand anders met u in de
stamboom werkt.

## Samenwerken <a id="working-together"></a>

Meerdere mensen kunnen tegelijk aan één stamboom werken. U ziet elkaars
wijzigingen terwijl ze gebeuren, elk record houdt een geschiedenis bij van
wie wat heeft gewijzigd, en discussies kunnen worden gekoppeld aan de
records waar ze over gaan.

Zie [Samenwerken](Working-Together.nl) en [Berichten](Messaging.nl).

## Het verhaal vertellen <a id="telling-the-story"></a>

Maak voor elke persoon of elk gezin een bewerkbaar levensverhaal, houd een
familieblog bij, vergelijk twee foto's en tag de mensen op een foto zodat
één klik u naar hen brengt.

Zie [Verhalen en foto's](Stories-and-Photos.nl).

## Aan een onderzoeksvraag werken <a id="working-on-a-research-question"></a>

Het bewijsbord is het prikbord van een detective voor één vraag, zoals ‘Wie waren de ouders van Ruth Carter?’. Prik de personen en records vast waar het om gaat, verbind ze met draad, maak van een foto of document records die ernaar verwijzen, en sla op wanneer de zaak rond is. Tot dan komt er niets in de stamboom.

Zie [Bewijsbord](Evidence-Board.nl).

## Uw stamboom verkennen <a id="exploring-your-tree"></a>

- **Bladeren en zoeken.** Zoom vanuit een lijst in op alles wat bij een
  record hoort zonder uw plek kwijt te raken, doorzoek de hele stamboom in
  één keer en maak filters door regels uit een lijst te kiezen in plaats
  van zoekopdrachten te schrijven. Zie [Zoeken en filters](Search-and-Filters.nl),
  en [GOQL](GOQL.nl) voor de zoektaal erachter.
- **Grafieken.** Voorouder- en afstammelingengrafieken, een waaiergrafiek die
  u naar levensduur kunt kleuren en kunt draaien, en een
  Generaties-grafiek die hele rijen broers en zussen toont. Exporteer elke
  grafiek als PNG, JPEG, SVG of PDF. Zie [Grafieken](Charts.nl).
- **Kaarten.** Zie waar gebeurtenissen plaatsvonden, schakel over naar een
  historische kaart, teken grenzen en routes, leg oude kaarten over het
  terrein en zoek plaatsen op in Wikidata. Zie [Kaarten](Maps.nl).

## Instellingen en beheer <a id="settings-and-administration"></a>

De eigenaar van een stamboom bepaalt hoe datums, namen en plaatsen voor
iedereen worden geschreven, beheert gebruikers en kiest Gramps-ID-notaties;
instellingen kunnen uit Gramps op de computer worden geïmporteerd. U kunt ook
API-sleutels voor andere programma's maken, en het Help-menu bevat
systeeminformatie voor foutmeldingen en deze wiki.

Zie [Beheer en instellingen](Administration-and-Settings.nl).

## Bewerken <a id="editing"></a>

### Volledige bewerkformulieren <a id="full-editing-forms"></a>

Klikken op de bewerkknop van een record opent het volledige
bewerkformulier: een persoon, gezin, gebeurtenis, enzovoort. Gebruik het om
de eigen gegevens van het record te wijzigen (een naam, een datum, een
beschrijving) of de verbindingen met andere records, zoals hoe een kind
precies aan de ouders verwant is.

### Nieuwe records maken <a id="creating-new-records"></a>

De knop om een nieuw record te maken van het soort dat u bekijkt (een
nieuwe persoon, een nieuwe plaats, enzovoort) staat direct naast de knoppen
Bewerken/Verwijderen van het record, zodat toevoegen en werken met het
record dat u bekijkt op dezelfde plek zitten.

### Media toevoegen <a id="adding-media"></a>

Een nieuw mediaobject begint altijd met een bestand. De knop **Media
toevoegen** van de medialijst, of **Toevoegen → Media toevoegen…** vanaf
elke plek, opent de bestandskiezer van uw computer, en elk gekozen bestand
(u kunt er meerdere kiezen) wordt een eigen mediaobject.

U kunt ook bestanden ergens op de app neerzetten. Ze worden gekoppeld aan
het record dat u open of geselecteerd hebt, of komen in de medialijst als
er geen is.

### Snelle koppelingen met ‘+’ en ‘−’ <a id="quick-links-with--and-"></a>

Voor kleinere, alledaagse wijzigingen koppelen de knoppen ‘+’ en ‘−’ een citaat, foto of persoon zonder een volledig formulier te openen, of maken ze los wat al gekoppeld is. ‘+’ kan een bestaand record koppelen of een nieuw maken. In beide gevallen veranderen de eigen gegevens van het record niet, alleen waarmee het verbonden is.

De ‘+’ van elke sectie staat naast de kop (beweeg erover om te zien wat
die toevoegt, bijvoorbeeld ‘Een kind toevoegen’), zodat een record met
vooral lege secties compact blijft. Labels staan ook op de regel van hun
kop, naast hun eigen ‘+’.

### Dubbele records samenvoegen <a id="merging-duplicates"></a>

Selecteer twee records van hetzelfde soort en kies Samenvoegen. Zie
[Datamodel en bewerken](Data-Model-and-Editing.nl#merging-duplicate-records)
voor hoe conflicten worden afgehandeld.

Nog niet elk veld van elk soort record is te bewerken. Zie
[Datamodel en bewerken](Data-Model-and-Editing.nl) voor precies wat er nu
wordt ondersteund.

## Add-ons uit de community, geschreven en bewerkbaar in Python <a id="community-add-ons-written-and-editable-in-python"></a>

Naast de ingebouwde functies is er een catalogus met kleine hulpmiddelen
die anderen hebben geschreven en gedeeld: verwantschapscalculators,
statistieken, eigen zoekfuncties en meer. Blader er in de app doorheen en
installeer, werk bij of verwijder elk ervan met één klik.

Elke add-on is een echt Python-programma dat direct in uw browser draait,
zonder installatie en zonder server. U kunt de code van elke add-on in de
app openen en wijzigen, of vanaf nul een nieuwe schrijven.

Sommige staan in een paneel onder een lijst en volgen wat u daar
selecteert; andere draaien vanuit het menu **Gramplets** in een eigen
venster en kunnen geminimaliseerd doorlopen terwijl u werkt. Zie
[Gramplets](Gramplets.nl), en [Gramplets schrijven](Writing-Gramplets.nl) om
uw eigen te maken.

## Snelheid <a id="speed"></a>

Zodra u een deel van uw stamboom hebt bekeken, onthoudt de app het, zodat
bladeren, sorteren en zoeken daarna direct gaan, zelfs bij stambomen met
tienduizenden personen. Zie [Architectuur](Architecture.nl#local-first-cache)
voor hoe de lokale cache dit mogelijk maakt.

## Nog in ontwikkeling <a id="still-growing"></a>

Gramps Connect wordt actief ontwikkeld, en sommige dingen zijn er nog
niet. Zie [Roadmap en bekende beperkingen](Roadmap.nl) voor het volledigere
beeld.

## Onderdeel van de Gramps-familie <a id="part-of-the-gramps-family"></a>

Gramps Connect leest en schrijft dezelfde bestandsformaten als Gramps
Desktop en gramps-web (GEDCOM en Gramps XML), zodat een stamboom vrij
tussen al deze programma's kan worden verplaatst.

![Het Gramps-ecosysteem](images/gramps-repo-map.svg)
