<!-- translated-from-sha: cfc4aa624cab -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Working-Together) · [Deutsch](Working-Together.de) · [Español](Working-Together.es) · [Français](Working-Together.fr) · [简体中文](Working-Together.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Samenwerken

Gramps Connect is gemaakt om met meerdere mensen tegelijk aan dezelfde
stamboom te werken. Het meeste op deze pagina geldt voor een gedeelde,
gehoste installatie (zie [Implementeren](Deploying.nl)), waarop een hele
familie bij één stamboom inlogt. Bewerkingsgeschiedenis en gedeelde
resultaten zijn ook in de losse versie nuttig.

## Elkaars wijzigingen zien <a id="seeing-each-others-changes"></a>

### Wijzigingen verschijnen terwijl ze gebeuren <a id="changes-appear-as-they-happen"></a>

Als iemand anders een datum verbetert of een persoon toevoegt, werkt uw
scherm zichzelf bij. Niet herladen, en geen risico dat u werkt met een kopie
van de stamboom die al verouderd is. Zie
[Architectuur](Architecture.nl#live-sync) voor hoe dit onder de motorkap
werkt.

### Wie er nu aan het werk is <a id="whos-working-right-now"></a>

Wie de afgelopen minuten iets heeft gewijzigd, verschijnt als avatar naast
het gebruikersmenu, zodat u ziet wie er nog meer actief in de stamboom
werkt.

![Iemand anders geeft George VI een label terwijl u naar hem kijkt: het label verschijnt zonder herladen op uw scherm, en de avatar van die persoon verschijnt naast het gebruikersmenu](images/working-together.gif)

## Terugkijken: bewerkingsgeschiedenis <a id="looking-back-edit-history"></a>

Elk record heeft een knop Geschiedenis. Open die voor een logboek van de
bewerkingen van dat record (wie, wanneer, toegevoegd/bijgewerkt/
verwijderd), nieuwste eerst. Klik op een item voor een vergelijking
vóór/na per veld.

Live wijzigingen tonen bewerkingen terwijl ze gebeuren; Geschiedenis laat
u later terugkijken. Zie
[Datamodel en bewerken](Data-Model-and-Editing.nl#viewing-edit-history)
voor meer.

## Discussies en berichten <a id="discussions-and-messages"></a>

Bespreek een bepaald record met één klik en blijf chatten in een zwevend
venster terwijl u verder bladert. Het neemt nooit de pagina over waarop u
was.

U kunt ook de weergave Discussies openen en een discussie vanaf nul
beginnen, gekoppeld aan de Personen, Bronnen, Citaten en Bewaarplaatsen
waar een onderzoeksvraag om draait. Zo kan een discussie uitgroeien tot
een echt verzamelpunt voor één onderzoekslijn, niet alleen een
reactiedraad.

Persoonlijke berichten werken net zo, alleen niet gekoppeld aan iets. Zie
[Berichten](Messaging.nl) voor details.

## Gedeelde rapporten en exports <a id="shared-reports-and-exports"></a>

Als iemand een rapport maakt of de stamboom exporteert, verschijnt het
resultaat waar iedereen het kan vinden en downloaden, niet alleen in de
map van die persoon.

### Een bestand downloaden <a id="downloading-a-file"></a>

Klikken op Downloaden wordt bevestigd met een melding in de app zodra het
opslaan is overgedragen aan de browser of het besturingssysteem. Dat helpt
op de desktop, waar het systeemvenster voor opslaan dat opent makkelijk
over het hoofd wordt gezien.

### Het bestand in de stamboom bewaren <a id="keeping-the-file-in-the-tree"></a>

Na een download vraagt Gramps Connect of het gemaakte bestand als
mediaobject in de stamboom bewaard moet worden (groen **Opslaan**) of niet
(gewoon **Niet opslaan**). Opslaan, of het venster gewoon sluiten, is de
veilige standaardkeuze. Het bestand is hoe dan ook zo opnieuw gemaakt, dus
de keuze maakt niet veel uit.

### Bekijken in plaats van downloaden <a id="viewing-instead-of-downloading"></a>

De meeste gemaakte bestanden kunnen, net als elk ander mediaobject, met
een knop Bekijken in de browser worden bekeken. Zie
[Datamodel en bewerken](Data-Model-and-Editing.nl#whats-partially-editable-by-type)
voor welke formaten.

### Gasten en leden krijgen het bestand direct <a id="guests-and-members-get-the-file-directly"></a>

Een voltooid bestand in de stamboom opslaan betekent een record
toevoegen, en dat kunnen gasten en leden niet. Wanneer een van hen een
rapport of export uitvoert, gaat het bestand in plaats daarvan direct naar
hun downloads, en het dialoogvenster zegt dat voordat ze beginnen. Het
rapport van een gast laat privérecords weg, zoals de server doet voor
iedereen die ze niet mag zien.

Net als een opgeslagen bestand overleeft de download het wisselen naar een
andere pagina of het sluiten van het tabblad. Als het tabblad sluit voordat
het bestand klaar is, wordt het gedownload de volgende keer dat die persoon
Gramps Connect opent, binnen een dag.

### Exports die iets moesten weglaten <a id="exports-that-had-to-leave-something-out"></a>

Sommige exports kunnen niet alles uit de stamboom bevatten. De
GEDCOM 7-export meldt bijvoorbeeld gegevens waar GEDCOM 7 geen plaats voor
heeft. Dan zegt een gele melding "Export gereed" dat, en de volledige
lijst wordt als notitie aan het geëxporteerde bestand gekoppeld, zodat
iedereen die het in de weergave Uitvoer opent ziet wat er ontbreekt. Niet
opslaan verwijdert die notitie samen met het bestand. Dit vereist
gramps-web-api v3.23.0 of later. Bij een bestand dat direct naar de
downloads gaat (zie hierboven), somt de melding in plaats daarvan op wat
er is weggelaten.

## Weten waar u bent <a id="knowing-where-you-are"></a>

### In welke stamboom u zit <a id="which-tree-youre-in"></a>

De kopregel noemt de actieve stamboom naast het Gramps Connect-logo. Als u
bij meer dan één stamboom bent ingelogd, of een gehoste installatie deelt
met andere familiestambomen, is altijd duidelijk welke u bekijkt.

### Wanneer de app is bijgewerkt <a id="when-the-app-has-been-updated"></a>

Op een gehoste installatie kan een tabblad dat al een tijd open staat een
oudere versie draaien dan de server nu aanbiedt. Gramps Connect merkt dat
en toont een wegklikbare melding "Update beschikbaar" met een knop
Herladen. Het herlaadt de pagina nooit zelf, omdat u misschien nog
niet-opgeslagen bewerkingen open hebt.
