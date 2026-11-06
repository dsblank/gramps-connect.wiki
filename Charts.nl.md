<!-- translated-from-sha: b1931f2eb328 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Charts) · [Deutsch](Charts.de) · [Español](Charts.es) · [Français](Charts.fr) · [简体中文](Charts.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Grafieken

Gramps Connect tekent drie soorten stamboomgrafieken: voorouder- en
nakomelingengrafieken, een ronde waaiergrafiek en een Generaties-grafiek
die hele rijen broers en zussen toont.

![George VI in alle drie de grafieken: de boom versleept naar zijn voorouders, de waaier gekleurd naar leeftijd bij overlijden en een generatie verder, en de Generaties-grafiek die met de knop + zijn ouders laat zien](images/charts.gif)

### Een grafiek openen <a id="opening-a-chart"></a>

**Beeld → Grafieken, startpersoon** opent de grafieken op uw startpersoon
(zie [De startpersoon](Search-and-Filters.nl#the-home-person)). Als u er geen
hebt ingesteld, wordt u eerst gevraagd een persoon te kiezen. De knop
Grafieken van een persoon of gezin opent de grafieken op die persoon, of
op de vader van het gezin (de moeder als er geen vader is).

## Voorouder- en nakomelingengrafieken <a id="ancestor-and-descendant-charts"></a>

De klassieke boomopmaak, omhoog door de voorouders van een persoon of
omlaag door de nakomelingen. Klik en sleep ergens op de grafiek om hem te
verschuiven. Hij kan net als de waaiergrafiek worden geëxporteerd (zie
[Een grafiek exporteren](#exporting-a-chart)).

## Waaiergrafiek <a id="fan-chart"></a>

Een ronde "waaier" van de voorouders van een persoon.

### Kleuren naar levensduur <a id="shading-by-lifespan"></a>

Een optie kleurt het segment van elke persoon naar hoe lang die werkelijk
heeft geleefd, zodat lange en korte levens in één oogopslag zichtbaar
zijn.

### Meer of minder generaties <a id="more-or-fewer-generations"></a>

De statusbalk heeft knoppen "+" en "−" om het aantal getoonde generaties
te vergroten of te verkleinen. Verkleinen haalt nooit iets opnieuw op,
dus weer vergroten gaat direct.

### Namen en datums in elk segment <a id="names-and-dates-in-each-wedge"></a>

Elk segment toont de naam van de persoon met geboorte- en sterfdatum
eronder, voor zover het past, elke regel gebogen langs zijn ring.

- Een naam die te lang is voor één regel wordt over twee verdeeld:
  voornamen, dan achternaam.
- Waar maar één regel past, blijft de voornaam staan, want die maakt het
  verschil tussen generaties.
- In de smalle segmenten van verre generaties draait de tekst om, zodat
  die van het midden naar buiten loopt en er veel meer van elke naam past.

Met **Labels omdraaien** aan (de standaard) wordt tekst die anders op zijn
kop zou staan, in de onderste helft van de waaier of waar u hem ook naartoe
hebt gedraaid, omgedraaid zodat hij goed leesbaar is.

### De waaier draaien <a id="rotating-the-fan"></a>

Ctrl+slepen (of Cmd+slepen) ergens op de waaier, in beide kleurmodi, draait
hem rond zijn eigen middelpunt, om een bepaalde tak bovenaan te zetten.

- Houd ook Shift ingedrukt om hem in stappen van 15° te draaien.
- Een sleepbeweging die binnen een paar graden van rechtop wordt
  losgelaten, komt precies rechtop terecht.
- Zolang de waaier gedraaid is, toont een kleine kompasknop rechtsboven
  welke kant hij op wijst. Klik erop om de waaier soepel terug te draaien
  naar de oorspronkelijke stand.

## Generaties-grafiek <a id="generations-chart"></a>

De Generaties-grafiek toont de ouders van een persoon en de volledige rij
broers en zussen, inclusief halfbroers en -zussen, stiefbroers en -zussen
en geadopteerde broers en zussen, waar de gewone vooroudergrafiek geen
ruimte voor heeft. Een horizontale lijn markeert de grens tussen
generaties.

Naast de schuifbalken kunt u ergens op het diagram klikken en slepen om
het te verschuiven, net als bij de andere grafieken.

### Uitklappen en inklappen <a id="expanding-and-folding"></a>

Een "+" klapt verder naar buiten uit. Bij elke generatie waartoe u
uitklapt, verschijnt een volledige rij broers en zussen, niet alleen bij
de persoon waarmee u begon.

Een gedempte grijze "−" verschijnt naast elke "+" waarvan de tak al is
uitgeklapt, om die weer in te klappen. De gegevens blijven geladen, dus
opnieuw uitklappen gaat direct.

### Halfbroers en -zussen, stiefbroers en -zussen <a id="half-and-step-siblings"></a>

Volle broers en zussen worden gegroepeerd met één gedeelde "+", want ze
klappen altijd uit naar dezelfde ouders. Een tak van halfbroers of
stiefbroers krijgt een eigen groep en label, elk met een eigen lijn naar
de eigen vader en moeder, in plaats van één dubbelzinnige lijn in het
midden.

Een groep krijgt alleen het label "half" als die één biologische ouder
deelt. Een groep die geen biologische ouder deelt (bijvoorbeeld de eigen
kinderen van een latere partner uit een eerder huwelijk) krijgt het label
"stief", ook al ziet het gezinsrecord van dat latere huwelijk er verder
precies zo uit als dat van halfbroers en -zussen.

### Partners <a id="spouses"></a>

Selecteer een persoon en kies **Partners uitklappen** op de detailkaart om
de partner(s) naast de eigen kaart te tonen, waar die ook in de grafiek
staat. Elke partner wordt getoond als eigen volledige groep broers en
zussen, met een eigen "+" om verder uit te klappen.

Zodra de partner is uitgeklapt, verbindt de lijn van hun kinderen met
beide ouders, in plaats van alleen met de persoon die eerst werd getoond.

### Kinderen uit meerdere huwelijken <a id="children-from-several-marriages"></a>

Een persoon met kinderen uit meer dan één huwelijk krijgt per huwelijk een
apart kindervak, elk met een eigen verbindingslijn naar de twee ouders van
dat huwelijk.

### Relatiebadges <a id="relationship-badges"></a>

Elke kaart waarvan de band met de ouder geen gewone geboorterelatie is,
broer, zus of kind, krijgt een kleine badge die die band noemt:
Geadopteerd, Stiefkind, Pleegkind, Gesponsord of Onbekend. Dat zijn
dezelfde Gramps-relatietermen als overal elders in de app.

### Compacte opmaak <a id="compact-layout"></a>

Een selectievakje **Compact**, naast de instructies van de grafiek:

- laat de foto op elke kaart weg,
- zet geboorte- en sterfdatum naast de naam in plaats van eronder,
- toont een groep broers en zussen of kinderen als verticale stapel in
  plaats van naast elkaar.

Dat helpt zodra een rij broers en zussen breed wordt.

## Een grafiek exporteren <a id="exporting-a-chart"></a>

De waaiergrafiek en de voorouder-/nakomelingengrafiek hebben een
exportpictogram dat de grafiek opslaat als PNG, JPEG, SVG of PDF, zoals de
grafiekexport van Gramps Desktop. Het venster onthoudt uw laatste keuzes.

### Wat er wordt geëxporteerd <a id="what-gets-exported"></a>

Standaard wordt de hele grafiek geëxporteerd, hoe ver u ook hebt
ingezoomd of verschoven op het scherm. U kunt in plaats daarvan alleen de
huidige weergave kiezen. Exports gebruiken lichte, printvriendelijke
kleuren, ook in de donkere modus.

### Formaat en papier <a id="size-and-paper"></a>

- PNG en JPEG worden opgeslagen in een pixelformaat naar keuze.
- SVG en PDF blijven scherp op elk formaat.
- Bij PDF kiest u het papierformaat (A0–A5, B3–B5, Letter, Legal,
  Tabloid, ANSI C/D), de stand en de marge.

### Gedraaide waaiers <a id="rotated-fans"></a>

Een gedraaide waaier kan worden geëxporteerd zoals getoond of rechtop. Een
export rechtop draait de labels om zodat ze in die weergave goed leesbaar
zijn.

### Namen in andere schriften <a id="names-in-other-scripts"></a>

Namen in Latijns, Grieks of Cyrillisch schrift blijven echte, selecteerbare
tekst in de PDF. Een grafiek met namen in andere schriften (Chinees,
Arabisch, Hebreeuws, …) wordt in plaats daarvan als afbeelding met hoge
resolutie in de PDF opgeslagen.
