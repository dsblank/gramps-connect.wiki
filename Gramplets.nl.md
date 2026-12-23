<!-- translated-from-sha: bb32295e5c27 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Gramplets) · [Deutsch](Gramplets.de) · [Español](Gramplets.es) · [Français](Gramplets.fr) · [简体中文](Gramplets.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Gramplets en de Gramplet-winkel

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

Iedereen die bij de stamboom is aangemeld, kan de Gramplets ervan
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

Alleen een eigenaar of beheerder kan **Gegevenswijzigingen toestaan** voor een Gramplet aanzetten (zie [Gegevens wijzigen](#changing-data)). Iedereen kan zo'n Gramplet openen en een **voorbeeld** zien van wat hij zou veranderen, waarbij niets wordt opgeslagen. De wijzigingen **opslaan** vereist rechten als **Redacteur** of hoger (de eigen rechten van de server om toe te voegen, te bewerken en te verwijderen), dus voor gasten, leden en bijdragers is de knop **Deze wijzigingen opslaan** uitgeschakeld.

## De Gramplet-winkel <a id="the-gramplet-store"></a>

De winkel is een catalogus in de app: open hem via **Gramplets → Gramplet-winkel…**. Installeer, werk bij of verwijder elk item met één klik.

Elk item heeft een afbeelding van de Gramplet aan het werk, zodat u ziet wat hij doet voordat u hem installeert. Klik op de afbeelding om haar op volle grootte te zien, waar u met het muiswiel of door te knijpen inzoomt; Escape gaat terug naar de winkel.

De winkel toont van elk item de beschrijving, niet de code. Een Gramplet wordt pas gedownload als u hem installeert of bijwerkt, en eerst met de vermelding in de winkel vergeleken, dus wat er geïnstalleerd is, is precies wat er is gepubliceerd. Wilt u de code van een Gramplet lezen, installeer hem dan en open hem in de Gramplet-editor.

Een Gramplet die uit de winkel is geïnstalleerd houdt de naam van wie hem schreef, te zien onder zijn naam in de Gramplet-editor.

Elk item toont ook zijn licentie, een link Hulp naar een pagina over het gebruik, en een link naar de startpagina, waar de code staat en problemen worden gemeld, als die er zijn. Een item met code uit de repository van iemand anders zegt welke repository, en precies welke versie daarvan (een commit), zodat duidelijk is dat de code van hen is en wat er is verpakt. Een item dat een nieuwere Gramps Connect nodig heeft zegt dat, en kan pas worden geïnstalleerd of bijgewerkt als u hebt geüpgraded.

Een Gramplet verwijderen of bijwerken kan ongedaan worden gemaakt vanuit de Geschiedenis, zoals elke andere wijziging.

### Een Gramplet in de winkel vinden <a id="finding-a-gramplet-in-the-store"></a>

De winkel opent op **Nieuw of bij te werken**: Gramplets die nog niet in deze stamboom zijn geïnstalleerd, en geïnstalleerde met een nieuwere versie, die eerst komen. Kies **Geïnstalleerd** of **Alles** om de andere te zien.

De tweede rij kiest waar een Gramplet voor is. Die onder **Algemeen** openen in hun eigen venster vanuit het menu Gramplets. **Personen**, **Gezinnen** en de rest tonen de Weergave-Gramplets die u onder die lijst kunt toevoegen, ook die onder elke lijst werken.

De twee rijen en het zoekvak werken samen: **Nieuw of bij te werken** met **Personen** toont alleen wat nieuw is voor de lijst Personen. Het getal naast elke keuze is hoeveel ze zou tonen. **Deze installeren**, **Deze bijwerken** en **Deze verwijderen** gelden voor de Gramplets die te zien zijn, na een vraag om bevestiging.

### Na het installeren <a id="after-installing"></a>

- Een geïnstalleerde Gramplet verschijnt meteen in het menu Gramplets,
  gegroepeerd per categorie.
- Een geïnstalleerde Weergave-Gramplet wordt aan een lijst toegevoegd met
  de **+** in het paneel Weergave-Gramplets van die lijst.

### Hulp bij een Gramplet <a id="help-for-a-gramplet"></a>

Elke Gramplet heeft een knop **?**, op zijn tabblad onder een lijst en in de titelbalk van zijn venster. Die opent een korte hulppagina over die Gramplet: wat hij doet, hoe u hem gebruikt en hoe u leest wat hij toont, zoals wat de kleuren en tekens in een grafiek betekenen. Daaronder staan wie hem schreef, de versie, en een link **Meer hulp** als hij elders een eigen pagina heeft.

De hulp is in uw taal als de maker van de Gramplet haar heeft vertaald, en anders in het Engels. Ze hoort bij de geïnstalleerde Gramplet, dus ze werkt zonder verbinding met de winkel.

Schrijft u zelf een Gramplet, typ de hulp dan in het vak **Hulp** op het tabblad Instellingen van de editor (zie hieronder). Een Gramplet zonder geschreven hulp toont nog wel zijn beschrijving.

### Nieuwe Gramplets zonder bijwerken <a id="new-gramplets-without-upgrading"></a>

De winkel wordt los van de releases van Gramps Connect gepubliceerd. De
catalogus is statische inhoud
([`gramplet-store/`](https://github.com/dsblank/gramps-connect/tree/main/gramplet-store)
in de repository) die de draaiende app ophaalt, geen onderdeel van de
app-build, dus nieuwe Gramplets kunnen verschijnen zonder dat iemand
Gramps Connect bijwerkt.

### Horen over nieuwe Gramplets <a id="hearing-about-new-gramplets"></a>

Gramps Connect controleert de winkel op de achtergrond, kort nadat het start en daarna één keer per dag zolang het open blijft. Het kijkt naar Gramplets die zijn toegevoegd sinds u de winkel het laatst opende, en naar nieuwere versies van die in deze stamboom zijn geïnstalleerd. Alleen wie Gramplets kan installeren (eigenaars en beheerders) krijgt bericht.

Is er iets nieuws, dan zegt een kleine melding dat, met een knop **De winkel openen** die meteen naar de winkel gaat. Er verschijnt ook een stip op het menu **Gramplets**, met een aantal naast **Gramplet-winkel…**. De winkel openen wist ze.

Wat u al hebt gezien wordt per computer (en per browser daarop) onthouden, voor elke stamboom. De eerste controle op een computer, of in een stamboom die u daar nog niet hebt geopend, kan dus niet weten wat u elders hebt gezien. Ze behandelt alles wat al in de winkel staat als bekend, zodat een nieuwe installatie niet over elke Gramplet tegelijk bericht krijgt, en meldt alleen updates van Gramplets die in die stamboom zijn geïnstalleerd. Gramplets die na die eerste controle in de winkel komen zijn gewoon nieuws.

Wilt u de controle uitzetten, zet dan **Controleren op nieuws over Gramps Connect** uit in **Voorkeuren → Algemeen**. Dat zet ook de controle van de blog in het menu Hulp uit, en geldt alleen voor deze browser.

### Voor welke lijsten een Weergave-Gramplet is <a id="which-lists-a-view-gramplet-is-for"></a>

Elke Weergave-Gramplet zegt onder welke lijsten hij kan worden toegevoegd: één (de meeste zijn voor Personen), een paar, of allemaal. De winkel toont dit naast zijn naam, bijvoorbeeld **Persoon** of **Persoon, Gezin**, of **Alles**.

Schrijft u er zelf een, kies ze dan onder **Weergaven** in de Gramplet-editor. Kies er zoveel als zinvol is, of laat het leeg voor elke lijst.

### Verwantschapsgrafieken in uw eigen Gramplets <a id="relationship-charts-in-your-own-gramplets"></a>

De [verwantschapsgrafiek](Charts.nl#relationship-chart) hoort bij de app, dus elke Gramplet kan er een tonen. `db.get_relationship_paths()` vindt de ketens tussen twee personen. Elke keten bevat alle personen erop, hoe ze met de persoon ervoor verbonden zijn, en een label dat zegt hoe ze aan de eerste persoon verwant zijn. `relationship_chart(paths)` tekent een keten, of meer met bladerknoppen. Opties beperken het zoeken tot bloedverwanten (`blood_only=True`), tot minder stappen (`depth`) of tot minder ketens (`max_paths`). Een pad bestaat uit gewone gegevens, dus een Gramplet kan eerst het label van een kaart wijzigen, of een eigen pad opbouwen. Zie de hulp **Een Gramplet schrijven** in de editor.

### Op een persoon in een tekening klikken <a id="clicking-a-person-in-a-drawing"></a>

In een tekening van personen door een Gramplet, zoals een stamboom, opent klikken op een persoon een klein venster ernaast. Het toont de vastgelegde geboorte, huwelijken en overlijden, met datums en plaatsen, en twee knoppen: **Persoon bewerken** opent de editor, en **Van deze persoon de wortel maken** selecteert de persoon, zodat een Gramplet die de selectie volgt er opnieuw omheen tekent.

Dubbelklikken op een persoon maakt die meteen tot wortel. Ergens anders klikken, of Escape, sluit het venstertje.

### In een tekening zoomen <a id="zooming-a-drawing"></a>

De tekening van een Gramplet heeft in de hoek knoppen om uit te zoomen (−), in te zoomen (+) en passend te maken (⤢). Met de muis zoomt u door Ctrl (of ⌘ op een Mac) ingedrukt te houden en aan het wiel te draaien, of door op een trackpad te knijpen. Sleep de tekening om haar te verschuiven.

Het wiel alleen schuift door de Gramplet, zoals overal, en de pijltoetsen omhoog en omlaag doen dat ook nadat u in de Gramplet hebt geklikt. Ze lopen weer door de lijst zodra u daarop klikt.

### Een tekening als afbeelding opslaan <a id="saving-a-drawing-as-an-image"></a>

De tekening van een Gramplet heeft naast de zoomknoppen een knop **Afbeelding exporteren** (⭳), dezelfde als de boom- en waaiergrafieken. Die slaat de tekening op als SVG, PNG, JPEG of PDF.

Kies **Hele grafiek** om de hele tekening op te slaan, hoe ze op het scherm ook is ingezoomd of verschoven, of **Huidige weergave** voor alleen wat u ziet.

### Uw eigen pop-ups en dialoogvensters <a id="your-own-popups-and-dialogs"></a>

Een Gramplet kan eigen inhoud tonen als er op een persoon in zijn tekening wordt geklikt. Geef de tekening een sleutel, `html(svg, key="chart")`; in de run die door de klik begint geeft die aanroep de handle van de aangeklikte persoon terug, en toont de app haar eigen venstertje niet.

Wilt u iets in een dialoogvenster tonen, versier dan een functie met `@st.dialog("Title")`, zoals in Streamlit. Wat de functie schrijft (`print()`, `html()`, tabellen, knoppen en andere bediening) verschijnt in een dialoogvenster als ze wordt aangeroepen:

```python
@st.dialog("Person")
def show(handle):
    person = sync_db.get_person_from_handle(handle)
    print(person.get_primary_name().get_name())

clicked = html(svg, key="chart")
if clicked:
    show(clicked)
```

### Bibliografieën in uw eigen Gramplets <a id="bibliographies-in-your-own-gramplets"></a>

Net als de verwantschapsgrafiek wordt een bibliografie door de app getekend, dus elke Gramplet kan er een tonen: `bibliography(citations, title=None)` neemt een citaat of een lijst ervan (Citation-objecten, records uit `citations()`, of hun handles) en somt ze op zoals de verslagen van Gramps eindnoten afdrukken. Elke bron staat er één keer, genummerd, met haar citaten met letters eronder:

```
1. "St Peter's Parish Register", Leeds
   a. p. 12, no. 96 - 3 May 1820
   b. p. 40, no. 311 - 9 June 1823 [High]
2. Jane Doe, "A History of Leeds", London: Smith & Co., 1890
   a. p. 45
```

Elk citaat wordt precies geschreven zoals het eigen opgemaakte citaat het toont: met zijn handmatige tekst, of met de notatie die ervoor is gekozen, voor zijn bron of voor de stamboom (zie [Citaten](Citations.nl)). Een citaat met handmatige tekst is een vermelding op zichzelf, want de tekst noemt de bron al.

De lijst is net zo gesorteerd als **Citaten** naast een record: bronnen op hun opslagplaats en dan op titel, en de citaten van elke bron op datum en dan op pagina. Een bron zonder opslagplaats komt na die er een hebben, en een citaat zonder datum na die met een datum. Een inventarisnummer kan in het uitgeschreven citaat staan, maar verandert de volgorde niet, en de volgorde waarin de Gramplet de citaten doorgeeft ook niet. Herhalingen staan er één keer, een citaat dat de kijker niet mag zien wordt weggelaten, en **Kopiëren** kopieert de hele lijst, cursief inbegrepen. Het nummer van een bron en de letter van een citaat zijn links: klik erop voor hetzelfde menu als bij een record in een tabel van een Gramplet, bijvoorbeeld **Openen in Bronnen** of **Openen in Citaten**. De Weergave-Gramplet **Bibliography** in de winkel is een volledig voorbeeld.

### Grafieken in uw eigen Gramplets <a id="charts-in-your-own-gramplets"></a>

Een Gramplet kan grafieken tonen, en de app tekent ze voor u. Bouw voor een interactieve grafiek een [Plotly](https://plotly.com/python/)-figuur en geef die aan `print()`:

```python
import plotly.graph_objects as go
fig = go.Figure(go.Bar(x=["Births", "Marriages", "Deaths"], y=[42, 18, 37]))
fig.update_layout(title="Events by type")
print(fig)
```

De grafiek verschijnt met het gewone zoomen, verschuiven en aanwijzen van Plotly, en past zich aan het venster aan. Voor een stilstaande afbeelding geeft u een [Matplotlib](https://matplotlib.org/)-figuur op dezelfde manier aan `print()`, of de eigen SVG van een [pygal](https://www.pygal.org/)-grafiek aan `html()`:

```python
import pygal
chart = pygal.Bar()
chart.title = "Events by type"
chart.add("count", [42, 18, 37])
html(chart.render(is_unicode=True))
```

Naast grafieken toont `html(markup)` uw eigen opgemaakte HTML of SVG, en afbeeldingen (ook die u in de Gramplet maakt en als data-URL doorgeeft). Links daarin werken ook: een link naar een record (`#/person/…`) opent het in de app, en een link naar een pagina buiten de app (bijvoorbeeld het webadres of de DOI van een bron) opent in een nieuw tabblad. De Gramplet **Pygal Charts** in de winkel is een volledig voorbeeld.

### Uw voorkeuren in uw eigen Gramplets <a id="your-preferences-in-your-own-gramplets"></a>

Een Gramplet die de eigen code van Gramps gebruikt toont namen en plaatsen, en bepaalt wie nog kan leven, zoals de rest van de app. Voor elke run worden de voorkeuren van de stamboom aan Gramps doorgegeven als zijn eigen instellingen:

- **Levende personen**: de leeftijdsgrens voor levenden, die Gramps-code leest als `config.get("behavior.max-age-prob-alive")`.
- **Namen**: de naamopmaak, zodat de naamweergave van Gramps (`gramps.gen.display.name.displayer`) namen hetzelfde schrijft. De eigen naamopmaken van de stamboom gaan mee, dus een naam met een bepaalde weergave houdt die.
- **Plaatsen**: of plaatsen vanuit hun hiërarchie worden geschreven, en met welke plaatsopmaak, zodat de plaatsweergave van Gramps (`gramps.gen.display.place.displayer`) gelijk is aan de plaatstitels van de app.
- **Datums**: hoe ver een datum met ‘omstreeks’ reikt (`config.get("behavior.date-about-range")`). De gekozen datumnotatie is te lezen als `config.get("preferences.date-format")`, maar de eigen datumweergave van Gramps is in Gramplets nog niet beschikbaar.

Gramps op de computer leest dezelfde instellingen uit zijn eigen voorkeuren, dus Gramplet-code die zo is geschreven gedraagt zich in beide hetzelfde.

## De Gramplet-editor <a id="the-gramplet-editor"></a>

Nieuwe Gramplet… in het menu Gramplets, **Nieuwe Weergave-Gramplet aanmaken** in het paneel van een lijst, en het potlood (✎) bij een bestaande Gramplet openen allemaal de Gramplet-editor.

### Instellingen en Code <a id="settings-and-code"></a>

De editor heeft twee tabbladen. **Instellingen** bevat de naam, het soort (een Gramplet in een eigen venster, of een Weergave-Gramplet onder een lijst), de beschrijving en de **Hulp**: hoe u hem gebruikt, te openen met de knop **?**, geschreven in Markdown (`**bold**`, lijsten, `[links](https://…)`). Een Gramplet heeft daar ook zijn categorie en **Gegevenswijzigingen toestaan**. Een Weergave-Gramplet heeft er zijn **Weergaven** en of hij opnieuw wordt uitgevoerd als de selectie of het filter verandert.

**Code** bevat de code zelf, **Uitvoeren** en het resultaat. Een nieuwe Gramplet opent op Instellingen, zodat u hem eerst een naam kunt geven, en een bestaande op Code. Is de naam al van een andere Gramplet, dan wordt het tabblad Instellingen rood en wacht Opslaan tot u hem wijzigt.

### Uitproberen op records <a id="trying-it-on-records"></a>

Boven de code staan drie keuzes in plaats van de lijst waarop een Gramplet normaal werkt, zodat u er een kunt proberen die op een geselecteerd record werkt zonder hem eerst op te slaan:

- **Op lijst uitvoeren** kiest de lijst, bijvoorbeeld Personen of Gezinnen. Een Weergave-Gramplet biedt alleen zijn eigen weergaven. Een Gramplet in een eigen venster kan ook met **Geen lijst** draaien.
- **Geselecteerd** kiest de records die in die lijst geselecteerd zijn. Typ om er meer te zoeken. Het eerste is wat `get_selected()` aan de code geeft, en allemaal samen zijn ze `get_selection()`.
- **Filter** kiest het filter van de lijst, uit de opgeslagen filters, ingebouwde filters en eigen regels. Dat is wat `get_filter()` aan de code geeft.

De editor begint met de lijst van waaruit u hem opende als daar iets geselecteerd of gefilterd is. Anders begint hij met Personen, met de persoon die in de lijst Personen is geselecteerd, uw centrale persoon, of anders de eerste. Elke andere lijst begint met zijn eigen geselecteerde record, of anders het eerste. Elke lijst onthoudt wat u erin koos zolang de editor open is. Zodra u op **Uitvoeren** hebt gedrukt, voert het wijzigen van een van de drie de code opnieuw uit.

## Tabellen met resultaten <a id="result-tables"></a>

Veel Gramplets tonen hun resultaat als tabel. Die werken hetzelfde op het tabblad van een Weergave-Gramplet als in het eigen venster van een Gramplet.

### Links naar records <a id="links-to-records"></a>

Een record in een tabel is een link, met hetzelfde opschrift als overal in de app, bijvoorbeeld in de lijst **Verwijzingen vanuit** van een record: eerst de Gramps-ID, dan de naam van een persoon, de ouders van een gezin, het type en de datum van een gebeurtenis, of de bron en pagina van een citaat. Namen en datums volgen de **Voorkeuren** van de stamboom.

Een link naar een gezin toont de namen van de ouders, ook als de Gramplet alleen het gezin zelf heeft opgezocht. De app zoekt de namen op als de Gramplet klaar is, dus tussenresultaten van een lange run kunnen tot dan alleen ‘Gezin’ tonen.

Klik op de link voor een menu dat het record in zijn lijst opent, of het op de Landkaart, Tijdlijn of Boom toont.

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

### Een Weergave-Gramplet groter bekijken <a id="a-bigger-view-of-a-view-gramplet"></a>

Klik op ⤢, rechts in de rij tabbladen van Weergave-Gramplets, om de geselecteerde in een eigen zwevend venster te openen, van dezelfde soort als een Gramplet krijgt: versleep het aan de titelbalk, wijzig de grootte aan elke rand of hoek, of maximaliseer het. Uw browser onthoudt de grootte en plek van het venster van elke Weergave-Gramplet apart.

Minimaliseer het (▾) en het wordt een knopje onder in het scherm, naast eventuele andere geminimaliseerde Gramplet-vensters. Klik op het knopje om het terug te halen.

### Meer Weergave-Gramplets tegelijk open <a id="several-view-gramplets-open-at-once"></a>

Elke Weergave-Gramplet krijgt een eigen venster, dus u kunt er meer naast elkaar hebben. Het venster blijft bij zijn Weergave-Gramplet: naar een ander tabblad gaan laat het open en toont het nieuwe tabblad in het paneel, waar u ook dat in een eigen venster kunt openen. Elk venster wordt bijgewerkt wanneer zijn Weergave-Gramplet dat in het paneel ook zou worden, bijvoorbeeld als u een andere rij in de lijst kiest.

U kunt het paneel inklappen om de lijst haar ruimte terug te geven en de vensters open te houden. Sluit een venster, of klik op zijn tabblad op **Hier tonen**, om het resultaat terug te zetten in het paneel. Een venster sluit ook als u naar een lijst gaat waaraan die Weergave-Gramplet niet is toegevoegd, of hem uit de lijst verwijdert.

## Gramplets in een eigen venster <a id="gramplets-in-their-own-window"></a>

Een Gramplet (in tegenstelling tot een Weergave-Gramplet) is aan geen
enkele lijst gebonden. Kies er een uit het menu **Gramplets**, dat in
submenu's per categorie is ingedeeld zodra er meer dan één is, en hij opent
in een zwevend venster.

### Uitvoeren <a id="running"></a>

Een Gramplet draait zodra het venster opent. Een Gramplet die eerst invoer
nodig heeft, zoals een achternaam of een aantal generaties, tekent eigen
velden en een knop **Starten**, dezelfde widgets die Weergave-Gramplets
gebruiken.

Gramplets die gegevens wijzigen (met ✎ in het menu) tonen alleen een voorbeeld totdat u eronder op **Deze wijzigingen opslaan** klikt. Zie [Gegevens wijzigen](#changing-data).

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

### De code bewerken <a id="editing-its-code"></a>

Voor de eigenaar van de stamboom of een sitebeheerder heeft de titelbalk
van het venster een potlood (✎) dat de Gramplet-editor opent. Opslaan
start het venster opnieuw met uw wijzigingen.

### Aanvullen met Tab in zoekopdrachten <a id="tab-completion-in-queries"></a>

In de Gramplet-editor worden de zoekopdrachten die u doorgeeft aan `people()`, `families()` en de andere recordfuncties, en aan `filter("Person", ...)`, `count(...)` en `db.get_number_of(...)`, met Tab aangevuld zoals in het GOQL-zoekvak (zie [Zoeken en filters](Search-and-Filters.nl#tab-completion-in-goql-search)). Het recordtype komt van de functie, of van het eerste argument van `filter()`. De lijst opent precies bij de cursor.

Overal elders in de code laat Tab zoals gewoonlijk inspringen. Binnen een tekst `"..."` komt een voorgesteld aanhalingsteken eruit als `'`, zodat het uw Python-tekst niet beëindigt. Delen van f-strings zoals `{surname}` gelden als waarden.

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

### Eerst een voorbeeld <a id="preview-first"></a>

Het venster openen toont een voorbeeld. Er wordt niets opgeslagen; onder de uitvoer somt een geel vak **Voorbeeld** elk record op dat zou worden toegevoegd of gewijzigd, met de oude en nieuwe waarde van elk gewijzigd veld, en elk record dat zou worden verwijderd, met hoeveel andere records er nog naar verwijzen. Een veld dat naar een ander record verwijst, zoals een label of plaats, toont de naam van dat record, ook als dezelfde run het maakt (bijvoorbeeld een nieuw label).

Een van de eigen velden of knoppen van de Gramplet wijzigen (een te gebruiken label, een naam om te zoeken) werkt het voorbeeld bij. Dat slaat nooit iets op, ook niet vlak na het opslaan.

### Deze wijzigingen opslaan <a id="save-these-changes"></a>

Hebt u het voorbeeld gelezen, dan slaat **Deze wijzigingen opslaan**, eronder, precies dat op: de Gramplet draait nog eens met dezelfde keuzes en dezelfde lijst erachter, deze keer echt. Zou het voorbeeld niets veranderen, dan is er geen knop.

Elke groep wijzigingen wordt als één transactie opgeslagen, zodat ze als één item in de geschiedenis van de stamboom staat. Zolang het resultaat van het opslaan te zien is, staat in de titelbalk **Wijzigingen opslaan**, en wordt het vak onder de uitvoer groen en krijgt elke groep de markering *opgeslagen*.

Weigert de server een groep, meestal omdat iemand anders een van de
records heeft gewijzigd nadat de Gramplet het las, dan wordt niets van
die groep opgeslagen, stopt de run met een fout, en blijven eerder
opgeslagen groepen opgeslagen.

### Ongedaan maken <a id="undo"></a>

Na het opslaan toont het venster hoeveel groepen er zijn opgeslagen en onder de uitvoer een knop **Maak ongedaan**, die ze terugneemt, de laatste eerst. Een groep waarvan iemand de records sindsdien heeft gewijzigd wordt geweigerd, in plaats van die bewerkingen te overschrijven. De knop geldt alleen voor het huidige resultaat van het venster: een van de velden van de Gramplet wijzigen, of het venster sluiten, maakt er een eind aan.

Hoe u een Gramplet schrijft die gegevens wijzigt, leest u in
[Gramplets schrijven](Writing-Gramplets.nl#changing-data-from-code).

## Gramplets met meer bestanden <a id="gramplets-with-several-files"></a>

De meeste Gramplets zijn één stuk code, geschreven en gewijzigd in de Gramplet-editor zelf. Een grotere kan uit meer Python-bestanden bestaan, zoals een add-on voor Gramps op de computer een map met bestanden is. De code kan dan zijn eigen bestanden op naam importeren.

### Er een toevoegen <a id="adding-one"></a>

Zo'n Gramplet is een zipbestand met `gramplet.json` (de naam, het soort, de weergaven en andere instellingen), `gramplet.py` (de code die draait) en de andere bestanden. De eigenaar van de stamboom of een sitebeheerder voegt hem toe met **Gramplets → Gramplet-zip uploaden…**. Hij wordt in de stamboom bewaard zoals elke andere Gramplet, dus iedereen die de stamboom gebruikt heeft hem, en er wordt niets van elders gedownload als hij draait. Maak het ongedaan vanuit de Geschiedenis, zoals elke andere wijziging.

Noemt zijn `gramplet.json` geen `author`, dan wordt u de maker, net als bij een Gramplet die u in de editor schrijft.

### Er een wijzigen <a id="changing-one"></a>

De Gramplet-editor wijzigt de naam, beschrijving, weergaven en andere instellingen, en de eigen code (`gramplet.py`), net als bij elke Gramplet: bewerk hem, probeer hem met **Uitvoeren** en sla op. Opslaan schrijft de wijziging terug in het zipbestand.

Een lijst **Bestand** kiest welk van de bestanden u bekijkt. De andere bestanden zijn te zien maar kunnen in de editor niet worden gewijzigd. Wilt u dat toch, wijzig dan de bestanden en upload een nieuw zipbestand.

Twee Gramplets kunnen allebei een bestand met dezelfde naam hebben, zoals `utils.py`. Elk ziet alleen zijn eigen.

## Wat Gramplets nog niet kunnen <a id="what-gramplets-cant-do-yet"></a>

Voor andere soorten Gramps-add-ons (hulpmiddelen, verslagen) is er nog geen tegenhanger. Zie [Roadmap en bekende beperkingen](Roadmap.nl) voor de huidige stand van zaken.
