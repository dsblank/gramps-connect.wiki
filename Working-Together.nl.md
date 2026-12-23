<!-- translated-from-sha: 00b3c5b1aa9b -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Working-Together) · [Deutsch](Working-Together.de) · [Español](Working-Together.es) · [Français](Working-Together.fr) · [简体中文](Working-Together.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Samenwerken

Gramps Connect is gemaakt om met meerdere mensen tegelijk aan dezelfde
stamboom te werken. Het meeste op deze pagina geldt voor een gedeelde,
gehoste installatie (zie [Implementeren](Deploying.nl)), waarop een hele
familie zich bij één stamboom aanmeldt. Bewerkingsgeschiedenis en gedeelde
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
beginnen, gekoppeld aan de Personen, Bronnen, Citaten en Opslagplaatsen
waar een onderzoeksvraag om draait. Zo kan een discussie uitgroeien tot
een echt verzamelpunt voor één onderzoekslijn, niet alleen een
reactiedraad.

Persoonlijke berichten werken net zo, alleen niet gekoppeld aan iets. Zie
[Berichten](Messaging.nl) voor details.

## Gedeelde verslagen en exports <a id="shared-reports-and-exports"></a>

Als iemand een verslag maakt of de stamboom exporteert, verschijnt het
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

### Een item in Uitvoer later verwijderen <a id="deleting-an-output-item-later"></a>

Elk item in Uitvoer kan op elk moment worden verwijderd met de knop **Verwijderen** boven in het paneel, dezelfde als in elke andere weergave. Eerst wordt om bevestiging gevraagd, en de notitie over wat een export heeft weggelaten (zie hieronder) gaat mee weg. Net als bij Niet opslaan kan dit niet ongedaan worden gemaakt, maar het bestand kan altijd opnieuw uit de stamboom worden gemaakt.

### Bekijken in plaats van downloaden <a id="viewing-instead-of-downloading"></a>

De meeste gemaakte bestanden kunnen, net als elk ander mediaobject, met
een knop Bekijken in de browser worden bekeken. Zie
[Datamodel en bewerken](Data-Model-and-Editing.nl#whats-partially-editable-by-type)
voor welke formaten.

### Gasten en leden krijgen het bestand direct <a id="guests-and-members-get-the-file-directly"></a>

Een voltooid bestand in de stamboom opslaan betekent een record
toevoegen, en dat kunnen gasten en leden niet. Wanneer een van hen een
verslag of export uitvoert, gaat het bestand in plaats daarvan direct naar
hun downloads, en het dialoogvenster zegt dat voordat ze beginnen. Het
verslag van een gast laat privérecords weg, zoals de server doet voor
iedereen die ze niet mag zien.

Net als een opgeslagen bestand overleeft de download het wisselen naar een
andere pagina of het sluiten van het tabblad. Als het tabblad sluit voordat
het bestand klaar is, wordt het gedownload de volgende keer dat die persoon
Gramps Connect opent, binnen een dag.

### Exports die iets moesten weglaten <a id="exports-that-had-to-leave-something-out"></a>

Sommige exports kunnen niet alles uit de stamboom bevatten. De
GEDCOM 7-export meldt bijvoorbeeld gegevens waar GEDCOM 7 geen plaats voor
heeft. Dan zegt een gele melding ‘Export klaar’ dat, en de volledige
lijst wordt als notitie aan het geëxporteerde bestand gekoppeld, zodat
iedereen die het in de weergave Uitvoer opent ziet wat er ontbreekt. **Niet opslaan**, of het item later verwijderen, verwijdert die notitie samen met het bestand. Dit vereist
gramps-web-api v3.23.0 of later. Bij een bestand dat direct naar de
downloads gaat (zie hierboven), somt de melding in plaats daarvan op wat
er is weggelaten.

### Een deel van de stamboom exporteren <a id="exporting-part-of-the-tree"></a>

**Stambomen → Exporteren…** exporteert iedereen in de stamboom, tenzij u onder **Personen** iets anders kiest:

- **Afstammelingen**: een persoon en iedereen die van hem of haar afstamt.
- **Afstammelingen en hun partners**: hetzelfde, plus de partners van elke afstammeling.
- **Voorouders**: een persoon en al diens voorouders.
- **Personen met een gemeenschappelijke voorouder**: iedereen die via een gemeenschappelijke voorouder verwant is aan een persoon.

Elke keuze gaat uit van één persoon, getoond bij **Vanaf**, en die hoort er zelf ook bij. In het begin is dat uw centrale persoon; met **Wijzigen…** kiest u iemand anders. Het zijn dezelfde keuzes die de export van Gramps op de computer biedt voor de actieve persoon.

Als u een van deze kiest, gaat ook **Records waar niets naar verwijst uitsluiten** onder **Opties** aan. Zo bevat het bestand de gekozen personen met hun gezinnen, en alleen de gebeurtenissen, plaatsen, bronnen, notities en media waarnaar zij verwijzen. Zonder die optie zou alles daarvan in de stamboom toch worden geëxporteerd. Zet haar uit onder Opties als u alles wilt.

## Weten waar u bent <a id="knowing-where-you-are"></a>

### Links die voor Gramps Web zijn gemaakt <a id="links-made-for-gramps-web"></a>

Links die voor Gramps Web zijn geschreven, zoals `https://your-site/media/O0123` of `/person/I0044`, werken hier ook. Gramps Connect opent het record met die Gramps-ID, zo nodig nadat u zich hebt aangemeld. Dat geldt voor links die u uit Gramps Web hebt bewaard en voor links die andere programma's schrijven, zoals de ‘Gramps URL’ die Bifrost op documenten in Paperless zet.

Personen, gezinnen, gebeurtenissen, plaatsen, bronnen, citaten, opslagplaatsen, notities en media werken allemaal zo. Heeft de stamboom geen record met die ID, dan zegt een korte melding dat en blijft u op de Startpagina.
