<!-- translated-from-sha: bfac47527170 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Home) · [Deutsch](Home.de) · [Español](Home.es) · [Français](Home.fr) · [简体中文](Home.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Gramps Connect

Gramps Connect is een snellere webfrontend met realtime samenwerking voor
[Gramps](https://gramps-project.org/), de vrije genealogiesoftware, gebouwd
op de server [gramps-web-api](https://github.com/gramps-project/gramps-web-api).
Het volgt dezelfde indeling en terminologie als Gramps zelf, blijft snel,
zelfs bij zeer grote stambomen, en is gemaakt om met meer dan één persoon
tegelijk aan dezelfde stamboom te werken.

Het bestaat in twee vormen: een zelfstandige desktopversie die u vandaag al
op uw eigen computer kunt draaien (**gramps-connect-desktop**), en een
gecontaineriseerde installatie voor meerdere gebruikers, om een stamboom te
hosten waarop een hele familie inlogt en die zij samen delen. De
interface is in beide gevallen identiek — het enige verschil is of er nog
iemand anders met u in de stamboom werkt.

![Een korte rondleiding door Gramps Connect: van de startpagina naar de gegevens van een persoon, de stamboom en waaiergrafiek, een kaart van de plaatsen uit het leven en het afspelen van het levensverhaal](images/home-tour.gif)

Deze wiki beschrijft wat de app doet, hoe hij in elkaar zit en hoe u hem
draait of eraan ontwikkelt.

## De app gebruiken <a id="using-the-app"></a>

- **[Overzicht](Overview.nl)** — een korte rondleiding langs wat Gramps
  Connect doet, met links naar de pagina's hieronder.
- **[Samenwerken](Working-Together.nl)** — live wijzigingen,
  bewerkingsgeschiedenis, discussies en gedeelde rapporten en exports.
- **[Zoeken en filters](Search-and-Filters.nl)** — records vinden, de hele
  stamboom doorzoeken en filters maken zonder zoektaal.
- **[Grafieken](Charts.nl)** — voorouder-, nakomelingen-, waaier- en
  Generaties-grafieken, en ze exporteren.
- **[Kaarten](Maps.nl)** — gebeurtenissen op de kaart, historische kaarten,
  overlays en plaatsen opzoeken in Wikidata.
- **[Verhalen en foto's](Stories-and-Photos.nl)** — levensverhalen, het
  familieblog, foto's vergelijken en taggen.
- **[Beheer en instellingen](Administration-and-Settings.nl)** — voorkeuren
  van de stamboom voor datums, namen, plaatsen en ID's, API-sleutels en
  het Help-menu.
- **[Installeren (gramps-connect-desktop)](Installing.nl)** — de
  desktopversie voor één gebruiker downloaden en draaien op Windows, macOS
  of Linux.
- **[Implementeren](Deploying.nl)** — de echte, op een server gehoste versie
  voor meerdere gebruikers draaien, zodat een familie hem kan delen.
- **[Berichten](Messaging.nl)** — Discussies: threads met een titel,
  optioneel gekoppeld aan een willekeurig aantal records, voor alles van
  een snelle opmerking over één record tot een volledig onderzoeksdoel
  dat zijn bronnen en citaten bijeenbrengt.
- **[GOQL: de zoektaal](GOQL.nl)** — de optionele, krachtigere modus (één
  vinkje verwijderd) voor het zoekvak van elke lijstweergave, om de
  stamboom te filteren met joins en backlinks die een gewone tekstzoekopdracht
  niet kan uitdrukken.
- **[Gramplets en de add-onwinkel](Gramplets.nl)** — kleine, bewerkbare
  Python-programma's die in uw browser draaien en de app uitbreiden.
- **[Datamodel en bewerken](Data-Model-and-Editing.nl)** — de tien
  recordtypen waarmee Gramps Connect werkt, en een eerlijk verslag van wat
  vandaag volledig bewerkbaar is en wat nog niet.
- **[FAQ](FAQ.nl)** — veelgestelde vragen over de desktopversie, de
  veiligheid van uw gegevens en hoe het zich verhoudt tot Gramps Desktop.

## Bouwen en bijdragen <a id="building-and-contributing"></a>

- **[Architectuur](Architecture.nl)** — hoe de local-first cache en de live
  synchronisatie echt werken, en hoe de repository is ingedeeld.
- **[Onder de motorkap](Under-the-Hood.nl)** — kleinere
  implementatienotities en valkuilen, zoals wat er in de browser wordt
  opgeslagen en hoe dat wordt afgebakend.
- **[Ontwikkeling](Development.nl)** — een ontwikkelomgeving aan de praat
  krijgen, testen en vertalingen.
- **[Gramplets schrijven](Writing-Gramplets.nl)** — de Gramplet-API en
  publiceren in de winkel.
- **[Roadmap en bekende beperkingen](Roadmap.nl)** — wat er nog ontbreekt en
  waar actief aan wordt gewerkt.

## Onderdeel van de Gramps-familie <a id="part-of-the-gramps-family"></a>

Gramps Connect leest en schrijft dezelfde bestandsformaten als Gramps
Desktop en gramps-web (GEDCOM en Gramps XML), zodat een stamboom vrij
tussen al deze programma's kan worden verplaatst.

![Het Gramps-ecosysteem](images/gramps-repo-map.svg)
