<!-- translated-from-sha: 347f38c6235e -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](FAQ) · [Deutsch](FAQ.de) · [Español](FAQ.es) · [Français](FAQ.fr) · [简体中文](FAQ.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# FAQ

## Waarin verschilt gramps-connect-desktop van de serverinstallatie? <a id="how-does-gramps-connect-desktop-differ-from-the-server-based-deployment"></a>

gramps-connect-desktop is de zelfstandige versie (zie [Installeren](Installing.nl)).
Eén bestand bundelt de frontend van [`app/`](Architecture.nl) en de backend
van `gramps-web-api` samen met SQLite, draait volledig op uw eigen
computer en luistert standaard alleen op `127.0.0.1`: niets ervan is
via een netwerk bereikbaar, tenzij u het start met `--host` (zie
[Installeren](Installing.nl#choosing-the-port-or-reaching-it-from-another-computer)), en bij de eerste start maakt u zelf het
beheerdersaccount aan. Het is bedoeld om Gramps Connect op uw eigen computer
uit te proberen, niet om een stamboom met iemand anders te delen.

[`deploy/`](Deploying.nl) is de echte vorm voor meerdere gebruikers: een
gecontaineriseerde `app/` + `gramps-web-api` met een echte Postgres als
basis, met Caddy ervoor voor TLS, bedoeld om echt ergens te worden
gehost: echte geheimen, een echt domein/certificaat en meerdere
gebruikers, elk met een eigen login. Het is ook de enige manier om live
samenwerken in actie te zien: de zelfstandige versie is bewust voor één
gebruiker, dus er zijn geen bewerkingen van anderen om te zien
verschijnen.

## Hoe verhoudt gramps-connect-desktop zich tot Gramps op de computer? <a id="how-does-gramps-connect-desktop-compare-to-gramps-desktop"></a>

Dichter bij elkaar dan ‘serverinstallatie’ hierboven zou doen vermoeden: beide zijn apps voor één gebruiker, alleen lokaal, gebouwd op dezelfde
onderliggende Gramps-database. Vandaag ligt Desktop qua functionaliteit
ver voor: tientallen jaren aan eigen hulpmiddelen, gramplets en verslagen
die de REST-laag van `gramps-web-api` (nog) niet dekt, dus het is geen
directe vervanging. Maar een snellere, browsergebaseerde interface op
dezelfde gegevens is een serieuze kandidaat om Desktop op termijn te
evenaren voor dagelijks gebruik.

## Worden mijn gegevens of iets wat ik in gramps-connect-desktop doe ergens naartoe gestuurd? <a id="will-my-data-or-anything-i-do-in-gramps-connect-desktop-get-sent-anywhere"></a>

Nee. Standaard luistert het alleen op `127.0.0.1`, telemetrie is uitgeschakeld en
alles wat het opslaat staat in `~/.gramps-connect-desktop` op uw eigen
computer. De enige uitzondering waarvoor u zelf moet kiezen is uitgaande
e-mail (wachtwoord opnieuw instellen enz.), zie
[Installeren#configuratie](Installing.nl#configuration), die uit staat
tenzij u die bewust instelt.

## Kan ik mijn echte stamboom in gramps-connect-desktop importeren? <a id="can-i-import-my-real-family-tree-into-gramps-connect-desktop"></a>

Als hij in Gramps 6.0 staat, hoeft u hem niet te importeren: Gramps
Connect Desktop kan de eigen bestanden van de stamboom rechtstreeks
gebruiken, zodat Gramps en Gramps Connect hem delen. Zie
[Een stamboom uit Gramps op de computer gebruiken](Installing.nl#using-a-family-tree-from-desktop-gramps).

Anders accepteert Stambomen → Importeren... een Gramps XML-bestand
(`.gramps`) of een GEDCOM-bestand (`.ged`), net als de echte installatie.
De voorbeeldstap toont wat het bestand bevat en, als de importeur ergens
moeite mee had (meestal GEDCOM-regels die hij niet begrijpt), dat
verslag, met de regelnummers in het bestand en een knop Kopiëren, voordat u de import definitief uitvoert. Als de echte import ook
problemen meldt, toont het dialoogvenster die voordat het opnieuw laadt
in plaats van meteen opnieuw te laden. (Het verslag vereist een
gramps-web-api-server vanaf v3.23.0; oudere servers slaan het gewoon
over.) Op een server met een takenwachtrij rondt Gramps Web API 3.24 of
later de import af voordat de zoekindex wordt bijgewerkt, dus na het
herladen meldt een bericht dat de index nog wordt bijgewerkt: zoeken kan
de nieuwe records missen tot het meldt dat het klaar is. Er kan per
stamboom maar één import, herstel of Controleren en repareren tegelijk
draaien: start u er nog een terwijl er een loopt, dan hoort u wat er al
loopt en wie het heeft gestart, zodat u het opnieuw kunt proberen zodra
het klaar is. Beschouw het alleen niet als uw enige kopie: maak hoe dan ook een
back-up, zoals u dat bij elk hulpmiddel dat nog actief wordt ontwikkeld
zou moeten doen.

## Wist een upgrade van gramps-connect-desktop mijn gegevens? <a id="does-upgrading-gramps-connect-desktop-wipe-my-data"></a>

Nee: `~/.gramps-connect-desktop` staat los van het programmabestand van
de app, dus een nieuwere versie installeren hergebruikt wat er al staat.
Verwijder die map zelf als u met een schone lei wilt beginnen. Daarna teruggaan naar een *oudere* versie kan één extra stap vragen; zie [Teruggaan naar een oudere versie](Installing.nl#going-back-to-an-older-version).

## Wat moet ik back-uppen bij gramps-connect-desktop? <a id="what-should-i-back-up-with-gramps-connect-desktop"></a>

Twee dingen, ongeveer zoals gebruikers van Gramps op de computer hun database
plus `custom_filters.xml` en `.ini`-bestanden back-uppen:

1. **De map `~/.gramps-connect-desktop`**, gekopieerd terwijl de app
   gesloten is. Daarin staan uw stambomen, media, gebruikersaccounts en
   de eigen voorkeuren van elke stamboom (datum- en plaatsopmaak,
   citaatsjablonen). Uw opgeslagen filters en eigen regels
   worden bij de media bewaard, dus die zitten er ook in.
2. **Uw voorkeuren**, via Voorkeuren → Algemeen → Importeren en exporteren → **Instellingen exporteren**. Kleurenschema, taal, kolomindeling, vensterposities,
   zoeksites en dergelijke bewaart uw browser, en die hoort onder Linux
   niet bij die map, dus alleen een kopie van de map kan ze missen.
   **Instellingen importeren…** op dezelfde plek zet ze terug.

Daarnaast maakt **Stambomen → Back-up maken…** een `.gramps`-bestand van
de stamboom voor **Terugzetten uit back-up** of voor Gramps op de computer. Zie
[Back-ups](Administration-and-Settings.nl#backups) voor wat elk ervan
omvat.

## Kan gramps-web (de andere webfrontend voor Gramps) op dezelfde backend draaien? <a id="can-gramps-web-the-other-gramps-web-frontend-run-against-the-same-backend"></a>

Ja, bij de serverinstallatie. De backend in [Implementeren](Deploying.nl) is
een gewone, ongewijzigde `gramps-web-api`-instantie, dus
`gramps-project/gramps-web` kan er ook naar verwijzen: dezelfde
gegevens, dezelfde stambomen/gebruikers, alleen een andere interface op
een andere poort. Zie
[Implementeren#gramps-web-naast-gramps-connect-draaien](Deploying.nl#running-gramps-web-alongside-gramps-connect)
voor hoe u dat opzet.

## Welke genealogische bestandsformaten ondersteunt Gramps Connect? <a id="what-genealogy-file-formats-does-gramps-connect-support"></a>

Gramps XML (`.gramps`) en GEDCOM (`.ged`): dezelfde formaten die Gramps
Desktop en gramps-web gebruiken, zodat een stamboom vrij tussen alle drie
kan worden verplaatst.

## Kan ik Gramps Connect in meer dan één browsertabblad tegelijk open hebben? <a id="can-i-have-gramps-connect-open-in-more-than-one-browser-tab-at-once"></a>

Ja: elk tabblad is een onafhankelijke client van dezelfde
`gramps-web-api`-backend (zie [Architectuur](Architecture.nl)); tabbladen
praten nooit met elkaar en slaan uw stamboomgegevens ook niet zelf op.
In verschillende tabbladen aan verschillende personen, plaatsen of
gebeurtenissen werken is volkomen veilig en geeft een verwaarloosbare
belasting: de enige achtergrondactiviteit van elk tabblad is de kleine
poll van de live synchronisatie om de paar seconden (zie
[Architectuur#live-sync](Architecture.nl#live-sync)).

Twee dingen maken dit echt veilig in plaats van alleen ‘meestal goed’:

- **Opslag is zo afgebakend dat tabbladen elkaar niet kunnen hinderen.**
  Uw login staat in `sessionStorage` per tabblad, dus elk tabblad begint
  zijn eigen sessie (zie
  [Onder de motorkap](Under-the-Hood.nl#browser-storage-sessionstorage-vs-localstorage)).
  Het enige wat tabbladen *wel* delen zijn kleine UI-voorkeuren in
  `localStorage` (kolombreedtes, laatst uitgeklapt knooppunt in de boom,
  ...): nooit genealogische gegevens.
- **Het enige echte risico, hetzelfde record in twee tabbladen bewerken,   wordt opgevangen voordat het schade kan doen.** Een
  Persoon/Gebeurtenis/Plaats/enz. opslaan schrijft het volledige object;
  voordat dat gebeurt, haalt de app dat record opnieuw op en vergelijkt
  het met wat er stond toen u het opende om te bewerken (`saveAll()` in
  `app/src/store/draftStack.ts`). Als het intussen elders is gewijzigd,   in een ander tabblad, of door een andere gebruiker op een gedeelde
  server, wordt het opslaan geblokkeerd met een foutmelding die u
  vraagt het opnieuw te openen, in plaats van ongemerkt te overschrijven
  wat iemand anders als eerste heeft opgeslagen.

## Is de SQLite-database van de desktopversie veilig te gebruiken vanuit meerdere tabbladen? <a id="is-the-desktop-builds-sqlite-database-safe-to-use-from-multiple-tabs"></a>

Ja. Ook al slaat gramps-connect-desktop uw stamboom op in één
SQLite-bestand, elk browsertabblad praat met dezelfde ene lokale kopie
van `gramps-web-api`, en die server is bewust zo geconfigureerd dat hij
één verzoek tegelijk afhandelt (`threaded=False` in
`standalone/launcher.py`) in plaats van meerdere tegelijk. Dat is geen
toevallige bottleneck: het is er omdat de SQLite-backend van Gramps de
database permanent kan vergrendelen als twee verzoeken gelijktijdig
`close()` aanroepen (live bevestigd: een echte import van ~10k objecten,
direct gevolgd door het herladen van de pagina, reproduceerde het, en de
stamboom herstelde nooit zonder het proces te beëindigen). Door elk
verzoek via één thread te laten lopen, wordt die race volledig vermeden,
zodat het bestand nooit door twee verzoeken tegelijk wordt aangeraakt,
hoeveel tabbladen u ook open hebt.

## Waar stel ik vragen of meld ik een probleem? <a id="where-do-i-ask-questions-or-report-a-problem"></a>

De discussie vindt plaats op het
[Gramps Discourse-forum](https://gramps.discourse.group/c/gramps-connect/35); issues en pull
requests voor de [gramps-connect-repository](https://github.com/dsblank/gramps-connect)
zijn welkom. Zie [Ontwikkeling](Development.nl#contributing).

## Hoe kan ik Gramps Connect steunen? <a id="how-can-i-support-gramps-connect"></a>

Gramps Connect is gratis en open source, en dat blijft zo. Hebt u of uw familie er iets aan, dan kunt u op twee manieren meebetalen aan de ontwikkeling:

- **[Ko-fi](https://ko-fi.com/dsblank)**: een eenmalige of maandelijkse gift met een kaart of PayPal. Een account is niet nodig, dus dit is de makkelijkste manier voor familieleden.
- **[GitHub Sponsors](https://github.com/sponsors/dsblank)**: een maandelijks bedrag of een eenmalige gift, voor wie al een GitHub-account heeft.

Anderen erover vertellen, problemen melden en helpen vertalen helpt ook.
