<!-- translated-from-sha: 5d7a007e4a57 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Writing-Gramplets) · [Deutsch](Writing-Gramplets.de) · [Español](Writing-Gramplets.es) · [Français](Writing-Gramplets.fr) · [简体中文](Writing-Gramplets.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Gramplets schrijven

Hoe u een eigen [Gramplet](Gramplets.nl) schrijft en in de Gramplet-winkel
publiceert. Alleen de eigenaar van een stamboom of een sitebeheerder kan
Gramplets maken of bewerken (zie
[Wie Gramplets kan gebruiken](Gramplets.nl#who-can-use-gramplets)).

## Aan de slag <a id="getting-started"></a>

De code van een Gramplet draait in een sandbox waarin al een reeks functies
en objecten beschikbaar is, dus er zijn geen imports nodig om bij de
stamboom te komen.

De map
[`gramplet_examples/`](https://github.com/dsblank/gramps-connect/tree/main/gramplet_examples)
in de repository is een genummerde rondleiding door de API, van eenvoudig
naar gevorderd. Dezelfde uitleg is in de app beschikbaar via de helpknop
(i) ‘Writing a Gramplet’ in de Gramplet-editor.

## De kleinste nuttige Gramplet <a id="the-smallest-useful-gramplet"></a>

```python
matches = people(
    "gender == Person.MALE and birth.date.sortval >= Date('Jan 1, 1900')",
    limit=25,
)

set_column_titles("Person")
for person in matches:
    row(person)
```

### Records ophalen <a id="fetching-records"></a>

**`people(where=None, what=None, order=None, limit=50)`** haalt de
Personen op die bij een zoekopdracht passen, als volledige records, in één
aanroep. Met `what=["gramps_id", "primary_name"]` haalt het alleen die
velden op.

Er is een `families()` / `events()` / `places()` / `repositories()` /
`sources()` / `citations()` / `media()` / `notes()` / `tags()` voor elk
ander soort record, met dezelfde signatuur.

### De zoekopdracht schrijven <a id="writing-the-query"></a>

`where=` wordt geschreven in [GOQL](GOQL.nl), dezelfde syntaxis als het
zoekvak van elke lijst. Het kan over relaties heen reiken
(`birth.date.sortval`), ook als het veld waarop u filtert er niet een is
dat u toont.

Er is geen `await` nodig, ook al is dit onder de motorkap een echte
netwerkaanroep. Die wordt automatisch voor u ingevoegd.

### Resultaten sorteren <a id="sorting-results"></a>

`order=` is een lijst kolommen, de belangrijkste eerst. Een `-` ervoor sorteert die kolom van hoog naar laag:

```python
recent = people(order=["-change"], limit=10)
by_name = people(order=["surname", "given_name"])
oldest_first = people("birth.date.sortval > 0", order=["birth.date.sortval"])
```

Een kolom kan alles zijn wat `what=` accepteert, ook een pad over een relatie zoals `birth.date.sortval`. Sorteren op een veld binnen een record is in een grote stamboom trager dan sorteren op een naam of ID, dus beperk de resultaten eerst met `where=`.

Gramplets met de oudere vorm `{"column": ..., "direction": ...}` werken nog steeds.

### Waar opvragingen kunnen staan <a id="where-lookups-can-go"></a>

Opvragingen (`people()`, `get_object()`, `count()`, `db.…` en de rest)
werken op het hoogste niveau van uw code, in list comprehensions en in
functies die u met `def` definieert en bij naam aanroept. Een
generatorexpressie werkt ook als die direct wordt doorgegeven aan `any()`,
`all()`, `sum()`, `min()`, `max()`, `sorted()`, `list()`, `set()`,
`tuple()`, `dict()` of een `", ".join()`:

```python
if any(get_object("Person", h).gender == 0 for h in handles):
    print("At least one woman")
```

Een opvraging kan niet in een lambda staan, in een methode van een klasse,
in een functie met een decorator, in een functie die `yield` gebruikt of in
een functie die als waarde wordt doorgegeven (zoals `key=my_func`). Als u
het toch probeert, noemt de foutmelding de opvraging en de regel, zegt
welke van deze redenen het is en stelt voor wat u in plaats daarvan kunt
schrijven. Meestal betekent dat: eerst de gegevens opvragen in een list
comprehension en daarna de resultaten gebruiken:

```python
found = [get_object("Person", h) for h in handles]
found.sort(key=lambda p: p.gramps_id)
```

Een generatorexpressie die gegevens opvraagt en ergens anders wordt
gebruikt, bijvoorbeeld opgeslagen in een variabele en later doorlopen,
stopt met een opmerking dat u beter een list comprehension kunt gebruiken.

### Resultaten tonen <a id="showing-results"></a>

- **`row(*values)`** voegt een rij aan de tabel toe. Een heel
  Person-/Event-/Place-/...-object doorgeven, in plaats van een van de
  velden, toont het als klikbare link met de volledige naam of titel en de
  Gramps-ID. Klikken opent een venster om dat record te bekijken in Lijst,
  Kaart, Netwerk of Tijdlijn.
- **`set_column_titles(*names)`** benoemt de kolommen van de tabel, bijvoorbeeld `set_column_titles("Person", "Born")`. Zonder dat krijgt een kolom met records van één soort die soort als titel (‘Person’, ‘Family’), een kolom met datums ‘Date’, en elke andere kolom ‘Column 1’, ‘Column 2’ enzovoort.
- **`name_of(person)`** is de naam van een persoon als tekst, voornaam en
  dan achternamen (‘Root Ancestor’), zoals `row()` ze labelt, voor een kop
  of een zin. Het accepteert ook een van de namen van die persoon,
  bijvoorbeeld `name_of(person.alternate_names[0])`.
- `row()`, `html()` en `print()` kunt u elk zo vaak aanroepen als u wilt,
  in elke volgorde. Alles verschijnt in de volgorde waarin u het toevoegde.

Tekst die uw code schrijft, ook kolomtitels, verschijnt precies zoals u haar schreef. Alleen de titels die Gramps Connect zelf bedenkt (‘Person’, ‘Date’, ‘Column 1’) staan in de taal van de lezer.

### Een tabel sorteren <a id="sorting-a-table"></a>

Iedereen kan een tabel van `row()` sorteren door op een kolomtitel te klikken. Getallen worden als getallen gesorteerd. Datums op datum, of het nu een Gramps-datum is (`person.birth.date`) of een `datetime` van Python, zoals wanneer een record het laatst is gewijzigd: `row(person, datetime.fromtimestamp(person.change))`, na `from datetime import datetime`.

### Werken met records <a id="working-with-records"></a>

Elk record dat `people()`, `families()` en de rest teruggeven, is een
Gramps-‘DataDict’: een gewone dict met de velden van het record, met
punttoegang erbovenop. `person.primary_name.first_name` is dezelfde
waarde als `person["primary_name"]["first_name"]`. Gebruik het wanneer u
iets uit een veld wilt berekenen, of een veld wilt tonen dat `row()` niet
toont.

### Een record afdrukken <a id="printing-a-record"></a>

Een record afdrukken mislukt nooit. `print(person)` of `f"{person}"` toont
een heel record zoals `row()` het labelt (‘Root Ancestor [I0001]’), een
datum als datum, en al het andere (een resultaat van `filter()`,
`person.primary_name`) als de gewone velden.

## Tellen zonder de stamboom te downloaden <a id="counting-without-downloading-the-tree"></a>

```python
total_people = db.get_number_of_people()
women = db.get_number_of("person", where="gender == Person.FEMALE")
no_birth_date = db.get_number_of("person", where="birth.date.sortval is None")
```

`db.get_number_of_<type>()` is een goedkope telling over de hele stamboom.
Het totaal komt terug in een header van het antwoord, dus er worden geen
records gedownload. `db.get_number_of(object_type, where=...)` doet
hetzelfde met een filter.

## Over relaties heen reiken <a id="reaching-across-relationships"></a>

### In een zoekopdracht <a id="in-a-query"></a>

Een `where=`-voorwaarde kan over een relatie heen reiken om erop te
filteren: de geboortegebeurtenis van een persoon, de vader van een gezin,
de plaats van een gebeurtenis.

```python
born_and_died_same_place = people(
    "birth.place.title == death.place.title and birth.place.title is not None",
    order=["surname"],
    limit=50,
)
```

### Om te tonen <a id="for-display"></a>

`people()`, `families()` en de rest geven altijd het record zelf terug,
zonder manier om direct om een veld van een gerelateerd record te vragen.
Er een terugkrijgen om te tonen is een aparte opzoeking via de methoden
van `db`, zoals `db.get_event_from_handle(...)`, met dezelfde handles die
het eigen datamodel van Gramps gebruikt.

### Collecties <a id="collections"></a>

`any(c.given_name == 'Steve' for c in children)` past bij een gezin als een
van de kinderen aan een voorwaarde voldoet, en
`len([c for c in children if c.gender == Person.MALE]) > 1` telt alleen de
zonen. Zie [GOQL](GOQL.nl#collections-any-and-len) voor meer, inclusief de
huidige grens: één stap een collectie in, niet verder doorketenen dan wat
erin zit.

## Reageren op het geselecteerde record <a id="reacting-to-the-selected-record"></a>

```python
record = get_selected()
if record is not None:
    if isinstance(record, Person):
        ...
```

`get_selected()` geeft het record terug dat in het detailpaneel van de
weergave open staat. Het is `None` als er niets is geselecteerd, of als u
draait vanuit het voorbeeld van de editor, dat geen weergave heeft. Het
doet bij de eerste aanroep in een run één netwerkverzoek en onthoudt het
resultaat voor de rest van de run.

`isinstance(record, Person)` (enz.) vertelt u wat voor record u hebt
gekregen, wat ertoe doet voor een Gramplet die aan ‘Alle’ weergaven is
gekoppeld.

### Meer geselecteerde records <a id="several-selected-records"></a>

`get_selection()` geeft elk record dat in de lijst is geselecteerd (met Ctrl+klik, Shift+klik of Ctrl+A), in de volgorde waarin ze zijn geselecteerd:

```python
for person in get_selection(limit=30):
    row(person)
```

Het record van `get_selected()` hoort er altijd bij, dus met één geselecteerde rij krijgt u een lijst met alleen dat record. De lijst is leeg als er niets is geselecteerd, of in het voorbeeld van de editor.

Een selectie kan duizenden records groot zijn, en `get_selection()` haalt ze allemaal op. Geef `limit` op om er alleen zoveel op te halen, vanaf het begin. Wilt u weten hoeveel er geselecteerd zijn zonder ze op te halen, tel ze dan met een zoekopdracht: `count("person", where="handle in Env.SELECTION")`.

### De selectie, de centrale persoon en bladwijzers in een zoekopdracht <a id="the-selection-the-home-person-and-bookmarks-in-a-query"></a>

Een zoekopdracht kan het geselecteerde record, de aangevinkte records, de centrale persoon en uw bladwijzers noemen met `Env`:

```python
people("handle in Env.BOOKMARKED_PEOPLE")
people("handle in ancestors(handle=Env.HOME_PERSON)")
people("handle in descendants(handle=Env.SELECTED, generations=1)")
```

- `Env.SELECTED`: het record dat in het detailpaneel open is, hetzelfde als dat van `get_selected()`. Een zoekopdracht die het gebruikt stopt met een fout als er niets is geselecteerd.
- `Env.SELECTION`: de records die in de lijst zijn aangevinkt, als lijst van handles.
- `Env.HOME_PERSON`: de centrale persoon. Een zoekopdracht die haar gebruikt stopt met een fout als er geen is ingesteld.
- `Env.HOME_FAMILY`: het [centrale gezin](Search-and-Filters.nl#the-home-family). Stopt ook met een fout als er geen is.
- `Env.BOOKMARKED_PEOPLE`, `Env.BOOKMARKED_FAMILIES` enzovoort, één per soort bladwijzer: lijsten van handles.

Elk wordt ingevuld als de zoekopdracht draait. `Env.SELECTED` en `Env.SELECTION` zijn er alleen voor Gramplets; zoekopdrachten en filters in lijsten hebben ze niet, want een filter dat bij elke klik in zijn eigen lijst verandert zou blijven filteren. Tab in de code-editor stelt ze na `Env.` allemaal voor.

### Bijwerken als de selectie verandert <a id="updating-as-the-selection-changes"></a>

Om de Gramplet live te laten bijwerken terwijl u door de lijst klikt, zet
u ‘Re-run automatically when the selected record changes’ aan in de
editor. Hij draait dan ook opnieuw als u rijen aan de selectie toevoegt of eruit haalt, dus `get_selection()` blijft ook bij. Staat dat uit (de standaard), dan werken `get_selected()` en `get_selection()` nog steeds, maar tonen ze alleen wat geselecteerd was toen de Gramplet voor
het laatst draaide.

## Reageren op het actieve filter <a id="reacting-to-the-active-filter"></a>

Een Gramplet kan een eigen zoekopdracht leggen bovenop het filter dat op
de weergave is toegepast, of dat nu in het zoekvak is getypt of onder
Filters is gekozen (een opgeslagen filter of een aangepaste regel). Filtert
u de lijst tot één tak van de stamboom, dan wordt de uitvoer van de
Gramplet op dezelfde manier beperkt:

```python
rows = filter(
    "person",
    where=and_filters(get_filter(), "birth.date.sortval is not None and death.date.sortval is not None"),
)
```

Daarvoor zijn twee manifestinstellingen nodig:

- `views: [...]`, omdat `get_filter()` alleen een `where_expr` teruggeeft
  die past bij het eigen soort record van de weergave;
- `listensToFilter: true`, zodat de Gramplet opnieuw draait als het filter
  verandert.

## Grafieken <a id="charts"></a>

pygal, matplotlib en plotly zijn meegeleverd, dus een gewone `import` (of,
voor plotly, `from plotly.subplots import make_subplots`) werkt offline,
zonder `%pip install`.

`print(fig)` op een plotly-Figure, een SVG-string van pygal of een
matplotlib-figuur wordt herkend en als grafiek getekend, zonder handmatig
`to_html()` of insluiten.

Geef voor grafiekgegevens `what=[...]` mee als u maar een of twee velden
nodig hebt. `people()` alleen downloadt elk veld van elk record, wat
verspilling is voor een grafiek die bijvoorbeeld alleen de leeftijd bij
overlijden toont.

## Naast elkaar <a id="side-by-side-layout"></a>

```python
col1, col2 = st.columns([2, 1])
with col1:
    row("Wider column")
with col2:
    row("Narrower column")
```

`st.columns(spec)` zet gebieden naast elkaar: een geheel getal voor zoveel
even brede kolommen, of een lijst met gewichten (`st.columns([2, 1])`) voor
verhoudingsgewijze breedtes. Het geeft één gebied per kolom terug.

Alles wat binnen `with col:` wordt geschreven (`row()`, `html()`,
`print()` of een andere `st.*`-aanroep, inclusief een geneste
`st.columns()`) komt in die kolom. `col.write(x)` doet hetzelfde zonder
`with`-blok.

## Een Gramplet in een eigen venster <a id="a-gramplet-in-its-own-window"></a>

**Gramplets → Nieuwe Gramplet…** opent de Gramplet-editor voor dit soort.
Zet bij een bestaande Gramplet **Soort** op *Gramplet: opens in a window
from the Gramplets menu*.

In plaats van de instellingen voor Weergave-Gramplets is er een veld
**Categorie**, dat hem in het menu Gramplets bij andere groepeert
(bijvoorbeeld `chart`). Leeg gelaten komt hij onder *Other*.

### Om invoer vragen <a id="asking-for-input"></a>

De code draait zodra het venster opent. Om eerst om invoer te vragen,
tekent u die met de `st.*`-widgets en doet u het echte werk achter een
`st.button`. Ze volgen de namen en argumenten van
[Streamlit](https://docs.streamlit.io/develop/api-reference) en werken in
Weergave-Gramplets net zo:

- `st.button`, `st.text_input`, `st.number_input`, `st.checkbox`,
  `st.selectbox`, `st.radio`
- `st.columns`, `st.progress`
- de berichtvakken `st.info` / `st.success` / `st.warning` / `st.error`
- `st.session_state`

### Voortgang tonen <a id="showing-progress"></a>

Toon bij een Gramplet die lang draait een balk met
`st.progress(value, text)`, zoals in Streamlit. `value` is 0–100 (of
0.0–1.0). `.progress(...)` van de teruggegeven balk verplaatst hem ter
plekke en `.empty()` verwijdert hem, goedkoop genoeg om per rij aan te
roepen.

`people(..., limit=None)` (en de andere lijstfuncties) geven elke treffer
terug in plaats van de eerste 50:

```python
surname = st.text_input("Surname", "Smith")
if st.button("Run"):
    everyone = people(f"primary_name.surname_list[0].surname == '{surname}'", limit=None)
    bar = st.progress(0, text="Checking people...")
    for i, person in enumerate(everyone):
        bar.progress((i + 1) / len(everyone))
        ...
    bar.empty()
```

### Lange runs <a id="long-runs"></a>

Een Gramplet kan zo lang draaien als nodig, en een pagina die uren open
staat, kan ze nog steeds uitvoeren. Elk verzoek van een Gramplet gebruikt
uw huidige aanmelding, die net als in de rest van de app op de achtergrond
wordt vernieuwd. Alleen als de aanmelding zelf is verlopen, stopt een run,
met *Your session has expired. Sign in again, then rerun this Gramplet.*

## Een pakket van derden installeren <a id="installing-a-third-party-package"></a>

```python
%pip install unidecode
from unidecode import unidecode
```

`%pip install` is Jupyter-syntaxis, die vóór het uitvoeren van uw code
wordt herschreven tot een echte aanroep `await micropip.install([...])`.
Het moet op een eigen regel bovenaan staan, zoals in een notebook; binnen
een `if` bijvoorbeeld werkt het niet.

Dit werkt alleen voor **pure-Python**-pakketten zonder gecompileerde code
of C-extensies. De meeste kleine pure-Python-hulpmiddelen op PyPI
installeren zo zonder problemen.

## Gegevens wijzigen vanuit code <a id="changing-data-from-code"></a>

Een Gramplet (geen Weergave-Gramplet, die nooit gegevens wijzigt) kan
records wijzigen en verwijderen zodra **Gegevenswijzigingen toestaan** in
de Gramplet-editor aan staat. De API is dezelfde die Gram.py Script in
Gramps op de computer gebruikt: wijzig een record zoals elk ander Python-object.

```python
for person in people("len(citation_list) == 0", limit=None):
    person.private = True
```

### Voorbeelden in de winkel <a id="examples-in-the-store"></a>

- **Mark Unsourced People Private** vindt eerst goedkoop personen met
  `filter()`, en haalt dan alleen de personen op die het nodig hebben en
  wijzigt die, binnen één benoemde `begin_changes()`-groep.
- **Tag People** voegt iets aan een lijst toe
  (`person.tag_list.append(tag.handle)`; records slaan labels op als
  handles, niet als namen) en gebruikt een `st.selectbox()` waarin u moet
  kiezen voordat er iets verandert.
- **Islands** kan met `new("Tag", ...)` een nieuw label maken en er in dezelfde groep personen mee labelen.

### Wijzigen, verwijderen en groeperen <a id="changing-deleting-and-grouping"></a>

- `record.field = value` wijzigt een veld, ook geneste
  (`person.primary_name.first_name = "Chris"`). Lijstbewerkingen
  (`.append()`, `.pop()`, ...) en elke `set_*()`-methode doen dat ook,
  bijvoorbeeld `person.set_privacy(True)`.
- `delete(record)` verwijdert een record. Verwijzingen ernaar in andere
  records worden niet verwijderd.
- `new("Tag", name="Strays")` maakt een nieuw record (zie hieronder).
- `begin_changes("message")` / `end_changes()` groeperen de wijzigingen
  ertussen onder dat bericht. Ze zijn optioneel: zonder hen is de hele run
  één groep, genoemd naar de Gramplet.

### Nieuwe records maken <a id="making-new-records"></a>

`new(type, field=value, ...)` maakt een nieuw record van een willekeurig type: `"Person"`, `"Family"`, `"Event"`, `"Place"`, `"Source"`, `"Citation"`, `"Repository"`, `"Media"`, `"Note"` of `"Tag"`. Het is eerst leeg, op de velden na die u opgeeft, en u wijzigt het zoals elk ander record:

```python
tag = new("Tag", name="Strays")
for person in people("len(family_list) == 0", limit=None):
    person.tag_list.append(tag.handle)
```

Het wordt opgeslagen met de groep waarin het is gemaakt, vóór de andere wijzigingen van die groep, zodat die ernaar kunnen verwijzen. Het krijgt zijn Gramps-ID bij het opslaan, volgens de eigen ID-notaties van de stamboom, dus een proefrun toont het zonder. Ongedaan maken neemt het terug zoals elke andere wijziging.

Tot het is opgeslagen vinden zoekopdrachten (`filter()`, `count()`, `where=`) het niet en kan `get_object()` het niet lezen; gebruik het record dat `new()` teruggaf. Maakt u er een en verwijdert u het voordat het is opgeslagen, dan wordt het gewoon nooit opgeslagen.

Een record wordt net als elke wijziging aan zijn Gramps-schema getoetst, dus een dat een ander record nodig heeft zegt dat: een nieuw `"Citation"` heeft zijn `source_handle` nodig.

### Welke records kunnen worden gewijzigd <a id="which-records-can-be-changed"></a>

Records uit `people()` en de andere meervoudsfuncties, `get_raw_object()`,
`get_object()`, `get_selected()` en `db.*` kunnen worden gewijzigd.
Resultaten van `filter()` niet, omdat die maar een deel van de velden van
een record bevatten.

Twee keer om hetzelfde record vragen in een run geeft hetzelfde object
terug, met uw wijzigingen erin.

### Proefruns tijdens het ontwikkelen <a id="dry-runs-while-you-develop"></a>

In de Gramplet-editor is elke run een proefrun. Elk gewijzigd record wordt
eerst gecontroleerd tegen zijn Gramps-schema, dezelfde controle die de
server doet; een ongeldige waarde stopt de run en noemt het veld.

Een proefrun kan op één punt van de echte run verschillen: zoekopdrachten
(`filter()`, `count()`, `where=`) draaien op de server, dus die zien de
stamboom nog zoals hij was vóór de wijzigingen van de run.

### Wanneer wijzigingen worden opgeslagen <a id="when-changes-are-saved"></a>

In een echte run, begonnen met **Deze wijzigingen opslaan**, wordt elke groep opgeslagen zodra de code die
afsluit, bij `end_changes()` of aan het einde van de run. Zie
[Gegevens wijzigen](Gramplets.nl#changing-data) voor wat de gebruiker ziet,
inclusief Ongedaan maken.

Bediening in de uitvoer (`st.button("Apply")` enzovoort) voert de code altijd opnieuw uit als proefrun. **Deze wijzigingen opslaan** herhaalt de run op het scherm, met de klik op de bediening die hem veroorzaakte, dus werk achter een `st.button` wordt ook opgeslagen.

## Publiceren in de winkel <a id="publishing-to-the-store"></a>

### Mappenstructuur <a id="folder-layout"></a>

Eén map per Gramplet in
[`gramplet-store/source/`](https://github.com/dsblank/gramps-connect/tree/main/gramplet-store/source),
genoemd naar de `id`. De mapnaam en het eigen `id`-veld van het manifest
moeten overeenkomen.

```
gramplet-store/source/
  <slug>/
    manifest.json   # required
    gramplet.py     # required -- the Gramplet's Python source
    icon.png        # optional (png/jpg/jpeg/svg/webp)
    README.md       # optional -- its help, shown by its ? button
    README.de.md    # optional -- the same in another language
```

### README.md

`README.md` is de hulp van de Gramplet, in Markdown: hoe u hem gebruikt en hoe u leest wat hij toont. De knop **?** van elke geïnstalleerde Gramplet toont die onder de beschrijving (zie [Hulp bij een Gramplet](Gramplets.nl#help-for-a-gramplet)). Schrijf haar voor iemand die de Gramplet nog nooit heeft gezien: wat de kleuren en tekens betekenen, en wat te doen als hij niets toont. Weblinks openen in een nieuw tabblad; relatieve links en afbeeldingen werken niet, omdat de hulp niet naast de andere bestanden van de map wordt getoond.

Voeg voor andere talen `README.<lang>.md` ernaast toe, met een naam zoals die van de vertaalde pagina's van de wiki: `README.de.md`, `README.fr.md`, `README.zh_CN.md`. Gramps Connect toont die in zijn eigen taal, en anders `README.md`.

De README-bestanden worden onderdeel van de instellingen van de Gramplet, geen losse bestanden, dus een Gramplet die alleen uit code bestaat blijft één bestand. Er een wijzigen verandert wat er wordt gedownload, dus verhoog ook `version`.

### manifest.json

| Veld | Verplicht | Betekenis |
|---|---|---|
| `id` | ja | Moet overeenkomen met de mapnaam. |
| `name` | ja | Getoond als titel van het item in de winkel. |
| `description` | ja | Getoond onder de naam in de winkel. |
| `translations` | nee | De naam en beschrijving in andere talen, per taalcode: `{"de": {"name": "Inseln", "description": "..."}}`. Getoond in de winkel, de menu's en het tabblad, de titelbalk en de hulp van de Gramplet, in de taal van de app. Een kopie die iemand na het installeren hernoemde houdt die naam. |
| `version` | ja | Gewone semver, bijv. `"1.0.0"`: verhoog die telkens wanneer `gramplet.py`, een README of het manifest verandert, zodat geïnstalleerde kopieën kunnen zien dat er een update beschikbaar is. |
| `author` | ja | Getoond in de winkel. |
| `category` | ja | Een kort label (`"example"`, `"detail"`, `"utility"`, `"chart"`, ...) om items te groeperen/filteren. |
| `views` | nee | Aan welke weergaven per objecttype (`"person"`, `"family"`, ...) deze Gramplet kan worden toegevoegd. Weglaten voor ‘elk type’. |
| `listensToSelection` | nee | Of deze Gramplet opnieuw moet draaien als het geselecteerde record verandert. |
| `listensToFilter` | nee | Of deze Gramplet opnieuw moet draaien als het actieve filter verandert (zoekvak of keuzelijst Filters). |
| `kind` | nee | `"view"` (de standaard) voor een Weergave-Gramplet; `"window"` voor een Gramplet die vanuit het menu Gramplets draait. `views`/`listensTo*` gelden alleen voor Weergave-Gramplets. |
| `allowChanges` | nee | `true` om hem te installeren met **Gegevenswijzigingen toestaan** ingeschakeld (de winkel toont een badge *Wijzigt uw gegevens*). Alleen toegestaan met `"kind": "window"`. |

### De catalogus opnieuw bouwen <a id="rebuilding-the-catalog"></a>

Maak na het toevoegen of bewerken van een item `catalog.json` opnieuw, het
enige bestand dat de app ophaalt:

```sh
npm --prefix app run build:gramplet-catalog
```

Dit controleert elk item (verplichte velden aanwezig, `id` past bij de
map, `version` lijkt op semver, `gramplet.py` niet leeg, `kind` geldig) en
faalt duidelijk bij het eerste probleem in plaats van een kapotte
catalogus te publiceren.
