<!-- translated-from-sha: 56a05604b579 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Installing) · [Deutsch](Installing.de) · [Español](Installing.es) · [Français](Installing.fr) · [简体中文](Installing.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Installeren (gramps-connect-desktop)

**gramps-connect-desktop** is de zelfstandige versie van Gramps Connect:
één downloadbare app die de frontend [`app/`](Architecture.nl) en de backend
van `gramps-web-api` samen met SQLite bundelt, en volledig op uw eigen
computer draait. Het is vandaag de eenvoudigste manier om Gramps Connect
uit te proberen, en een echt alternatief voor Gramps op de computer voor het
dagelijkse werk aan uw eigen stamboom: geen beperkte voorproef van iets
anders.

Het is bewust voor één gebruiker: standaard luistert het alleen op
`127.0.0.1`, dus niets ervan is via een netwerk bereikbaar (zie
[Configuratie](#choosing-the-port-or-reaching-it-from-another-computer) om dat te veranderen). Bij de eerste start vraagt het u om uw eigen account aan te
maken (zie [Uw account](#your-account)). Als u een hele familie op
één gedeelde stamboom wilt laten aanmelden, of de functies voor live
samenwerken in actie wilt zien, zie dan in plaats daarvan
[Implementeren](Deploying.nl): in de zelfstandige versie zijn er geen
bewerkingen van anderen om te zien verschijnen.

Host iemand anders de stamboom van uw familie, dan hoeft u niets te installeren; u kunt de site wel vanuit uw browser [als app installeren](#installing-a-family-tree-site-as-an-app).

Alle actuele downloads staan bij de **[nieuwste release](https://github.com/dsblank/gramps-connect/releases/latest)**. Ze beginnen allemaal met een lege stamboom die ‘Family Tree’ heet (zie [Aan de slag](#getting-started) hieronder voor de manieren om die te vullen).

Bij de eerste keer starten wordt een kleine gegevensmap in uw thuismap
aangemaakt (`.gramps-connect-desktop`) met die stamboom; latere keren
wordt die hergebruikt. Verwijder die map om terug te gaan naar een lege
lei. Dit zijn niet-ondertekende builds, alleen voor x86_64, vandaar de
waarschuwingen van het besturingssysteem die hieronder worden beschreven; ze betekenen niet dat er iets mis is.

## Windows

1. Download `gramps-connect-desktop-windows.zip` van de
   [nieuwste release](https://github.com/dsblank/gramps-connect/releases/latest)
   en pak het uit (rechtsklik → Alles uitpakken).
2. Open de uitgepakte map en dubbelklik op `gramps-connect-desktop.exe`.
3. Windows toont waarschijnlijk een **SmartScreen**-waarschuwing (‘Windows
   heeft uw pc beschermd’) omdat dit geen ondertekend programma is. Klik
   op **Meer informatie** en daarna op **Toch uitvoeren**.
4. Er opent automatisch een venster waarin de app draait. Maak de eerste keer
   uw account aan; meld u daarna daarmee aan.

## macOS (Apple Silicon)

Voor Macs met M1/M2/M3/M4.

1. Download `gramps-connect-desktop-macos-arm64.zip` van de
   [nieuwste release](https://github.com/dsblank/gramps-connect/releases/latest)
   en pak het uit (dubbelklik, of rechtsklik → Open, afhankelijk van de
   instellingen van uw Mac) om `gramps-connect-desktop.app` te krijgen.
2. Dubbelklik op `gramps-connect-desktop.app`. Deze build is ondertekend
   met een Developer ID en door Apple genotariseerd, dus hij zou gewoon
   moeten openen zonder enige Gatekeeper-waarschuwing. Als u er toch een
   ziet, zie dan Problemen oplossen hieronder.
3. Er opent automatisch een venster waarin de app draait. Maak de eerste keer
   uw account aan; meld u daarna daarmee aan.

## macOS (Intel)

Voor oudere Macs met Intel-processor (van vóór Apple Silicon). Dezelfde
stappen als bij Apple Silicon hierboven, maar download in plaats daarvan
`gramps-connect-desktop-macos-intel.zip`.

## Linux (.deb: Debian, Ubuntu en afgeleiden) <a id="linux-deb--debian-ubuntu-and-derivatives"></a>

Vereist een Linux-versie van ongeveer 2019 of later: Ubuntu 20.04, Debian 10, Linux Mint 20 of nieuwer (preciezer: glibc 2.28 of nieuwer, te controleren met `ldd --version`). Oudere versies zoals Ubuntu 18.04 kunnen de app niet draaien. apt weigert hem daar te installeren (zie Problemen oplossen).

1. Download het `.deb`-bestand (`gramps-connect-desktop_*_amd64.deb`) van
   de [nieuwste release](https://github.com/dsblank/gramps-connect/releases/latest).
2. Installeer het: `sudo apt install ./gramps-connect-desktop_*_amd64.deb`
   (u installeert vanuit een lokaal bestand in plaats van een repository,
   dus apt waarschuwt waarschijnlijk dat het pakket niet is ondertekend:    dat is te verwachten, zie Problemen oplossen).
3. Start `gramps-connect-desktop` vanuit een terminal, of zoek ‘Gramps
   Connect Desktop’ in uw toepassingenmenu.
4. De app opent in een tabblad van uw **standaardbrowser**. Onder Linux is
   dat altijd zo: er is geen apart venster, omdat het venster dat Linux kon
   bieden achterloopt op de huidige browsers en delen van de app kapotmaakte.
   Maak de eerste keer uw account aan; meld u daarna daarmee aan.
5. Verwijderen: `sudo apt remove gramps-connect-desktop`.

## Linux (.rpm: Fedora, RHEL, AlmaLinux en afgeleiden) <a id="linux-rpm--fedora-rhel-almalinux-and-derivatives"></a>

Vereist Fedora 29, RHEL/AlmaLinux/Rocky 8 of nieuwer (glibc 2.28 of nieuwer; controleer met `ldd --version`).

1. Download het `.rpm`-bestand (`gramps-connect-desktop-*.x86_64.rpm`) van
   de [nieuwste release](https://github.com/dsblank/gramps-connect/releases/latest).
2. Installeer het: `sudo dnf install ./gramps-connect-desktop-*.x86_64.rpm`
   (op een systeem zonder `dnf` werkt
   `sudo rpm -i gramps-connect-desktop-*.x86_64.rpm` ook, alleen zonder
   automatische afhandeling van afhankelijkheden). Net als bij het `.deb`
   hierboven betekent installeren vanuit een lokaal bestand dat dnf/rpm
   waarschijnlijk waarschuwt dat het pakket niet is ondertekend: te
   verwachten.
3. Start `gramps-connect-desktop` vanuit een terminal, of zoek ‘Gramps
   Connect Desktop’ in uw toepassingenmenu.
4. De app opent in een tabblad van uw **standaardbrowser**, net als bij het
   `.deb` hierboven. Maak de eerste keer uw account aan.
5. Verwijderen: `sudo dnf remove gramps-connect-desktop`.

## De site van een stamboom als app installeren <a id="installing-a-family-tree-site-as-an-app"></a>

Voor een stamboom die iemand anders host hebt u geen download nodig: het is een website. Maar in Chrome of Edge kunt u haar als app op uw computer of telefoon installeren, met een eigen pictogram en venster, zodat ze aanvoelt als een programma in plaats van nog een browsertabblad.

### In Chrome of Edge <a id="in-chrome-or-edge"></a>

Open de site en kijk rechts in de adresbalk naar het installatiepictogram (een schermpje met een pijl omlaag). Klik erop, controleer de naam en het adres in het vak dat verschijnt, en kies **Installeren**. Is het pictogram er nog niet, klik dan eerst een halve minuut rond op de site, of gebruik het menu van de browser: in Chrome **Casten, opslaan en delen → Pagina installeren als app**, in Edge **Apps → Deze site installeren als een app**.

De app opent op de voorpagina van de site, aangemeld zoals u in de browser was. Wilt u haar verwijderen, open dan het menu van het venster en kies **Verwijderen**.

### Op iPhone, iPad en in Safari op de Mac <a id="on-iphone-ipad-and-mac-safari"></a>

Gebruik de deelknop en kies **Zet op beginscherm** (iPhone en iPad) of **Voeg toe aan Dock** (Mac).

### Als er geen installatieoptie is <a id="when-theres-no-install-option"></a>

De site moet via `https://` bereikbaar zijn (of op uw eigen computer staan, op `localhost`). Een stamboom die in een thuisnetwerk via gewoon `http://` wordt aangeboden werkt wel in een tabblad, maar browsers bieden niet aan haar te installeren. Firefox op een computer installeert geen sites als app.

## Uw account <a id="your-account"></a>

Er is geen ingebouwde aanmelding. Als de app voor het eerst start, vraagt hij u een gebruikersnaam en wachtwoord te bedenken, en eventueel uw naam. Naar een e-mailadres vraagt hij niet: niets op uw eigen computer verstuurt e-mail. Dat account is de sitebeheerder van de stamboom van de desktop-app, en u bent meteen aangemeld. Daarna toont de app het gewone aanmeldformulier.

## Aan de slag <a id="getting-started"></a>

Zolang er geen personen in een stamboom staan, begint de Startpagina met een kaart **Beginnen**, met de manieren om te starten:

- **Mijn stamboom uit Gramps gebruiken…** opent een stamboom die u al in Gramps op deze computer bijhoudt, zoals hij is (zie [Een stamboom uit Gramps op de computer gebruiken](#using-a-family-tree-from-desktop-gramps)).
- **Een bestand importeren…** haalt een GEDCOM-bestand uit een ander programma of van een website binnen, of een back-up van Gramps (`.gramps`), net als **Stambomen → Importeren… → Stamboom…**.
- **De eerste persoon toevoegen…** begint vanaf nul, en opent die persoon na het opslaan. Die wordt ook de centrale persoon, waar de kaart Centrale persoon en de huisknop van de lijst Personen heen gaan, tenzij u er al een hebt gekozen.

Tot dan is het het enige op de Startpagina, omdat de andere kaarten allemaal leeg zouden zijn. Elke keuze is er alleen voor wie haar mag gebruiken (wie er geen mag gebruiken ziet de gewone kaarten), en de kaart verdwijnt zodra de stamboom een persoon heeft. Ze verschijnt ook bij lege stambomen op een server, zonder de keuze voor Gramps, die er alleen in de desktop-app is.

De [rondleiding om te beginnen](https://dsblank.github.io/gramps-connect/tour/?tour=getting-started) speelt beide wegen af, met een stamboom uit Gramps en met een nieuwe vanaf nul, en leest de woorden voor.

Hebt u de app met `--host` gestart zodat andere computers hem kunnen
bereiken, maak dan uw account aan voordat iemand anders hem opent:
zolang er geen account bestaat, maakt wie de app als eerste opent het
aan.

Versies vóór deze maakten een vast account `admin` aan met het
wachtwoord `admin`. Installaties die het al hebben, houden het; zolang
het nog dat wachtwoord heeft, meldt de terminal dat bij het starten van
de app. Wijzig het via het gebruikersmenu → **Profiel**, vooral als
andere computers de app kunnen bereiken.

## Meer dan één stamboom <a id="more-than-one-tree"></a>

De desktop-app kan meerdere stambomen bevatten, niet alleen de stamboom
waarmee hij begint. Uw account is de sitebeheerder, dus via
**Stambomen → Stambomen beheren…** kunt u meer stambomen aanmaken, ze
een andere naam geven en ze aan- of uitzetten. Elke stamboom bewaart zijn
foto's en andere media in een eigen map (`media/<stamboom-ID>/` in
`.gramps-connect-desktop`), zodat stambomen nooit elkaars bestanden zien.

### Bijwerken vanaf een eerdere versie <a id="upgrading-from-an-earlier-version"></a>

Eerdere versies draaiden met precies één stamboom en waren anders
ingericht. De eerste keer dat een nieuwere versie start, zet die uw
gegevensmap automatisch om, zonder dat u iets hoeft te doen. De
`admin`-login van die versies wordt sitebeheerder van uw bestaande stamboom, alle andere
accounts die u had toegevoegd blijven met dezelfde rollen bij die
stamboom, en uw mediabestanden worden naar de eigen map van de stamboom
verplaatst. De terminal toont één regel met wat er is omgezet. Dit
gebeurt maar één keer. Wordt het onderbroken, dan wordt het afgemaakt
wanneer u de app de volgende keer start.

### Een stamboom uit Gramps op de computer gebruiken <a id="using-a-family-tree-from-desktop-gramps"></a>

Als u uw stamboom al in Gramps 6.0 bijhoudt, kan Gramps Connect Desktop
hem gebruiken zoals hij is: dezelfde database en dezelfde mediamap,
zonder iets te exporteren, importeren of kopiëren. Wat u in het ene
programma verandert, staat ook in het andere.

Meld u aan als sitebeheerder en klik op **Mijn stamboom uit Gramps gebruiken…** op de kaart [Beginnen](#getting-started) van de Startpagina, of open **Stambomen → Stambomen beheren…** en klik op **Uit Gramps…**. De lijst toont de stambomen die Gramps op zijn
gebruikelijke plek bewaart. Voor een stamboom die ergens anders staat,
klikt u op **Kiezen…** naast **Map van de stamboom** en kiest u de map
waarin Gramps hem bewaart (de map met `sqlite.db`), of typt u het pad.
De mediamap is eerst het eigen ‘Basispad voor relatieve mediapaden’ van
de stamboom in Gramps, en de eigen knop **Kiezen…** ernaast verandert
hem. **Kiezen…** opent het mapvenster van uw computer en verschijnt
daarom alleen op de computer waarop Gramps Connect Desktop draait. Onder
Linux is daarvoor `zenity` of `kdialog` nodig, die de meeste desktops al
hebben; zonder die programma's typt u het pad. Voordat er iets gebeurt,
vertelt het venster hoeveel mediabestanden van de stamboom getoond
kunnen worden. Is de mediamap niet te vinden, of heeft de stamboom er
geen, dan kunt u de stamboom toch gebruiken; de foto's en documenten
worden dan gewoon als ontbrekend getoond. Klik op **Deze stamboom
gebruiken** en Gramps Connect schakelt ernaar over. In **Stambomen beheren** markeert een label **Gramps** de stambomen die zo worden gebruikt, en toont de kolom Personen hoeveel personen elke stamboom heeft.

Hebt u in Gramps een centrale persoon ingesteld (**Bewerken → Centrale persoon instellen**), dan is dat ook hier uw [centrale persoon](Search-and-Filters.nl#the-home-person), totdat u een andere kiest.

**Deze stamboom gebruiken** bouwt ook de zoekindex van de stamboom op, die zoeken en **Toevoegen…** op het bewijsbord nodig hebben om iets te vinden. Bij een grote stamboom duurt dat een minuut of twee. Het werkt ook terwijl Gramps de stamboom open heeft. Een stamboom die u in een eerdere versie bent gaan gebruiken heeft nog geen index: zoeken en **Toevoegen…** zeggen dat, met een knop **Zoekindex opbouwen**.

Maar één programma tegelijk kan de stamboom wijzigen. Zolang Gramps de
stamboom open heeft, vergrendelt het hem, en toont Gramps Connect
bovenaan **Alleen-lezen: vergrendeld door Gramps**; daar kan dan niets
worden gewijzigd. Sluit de stamboom in Gramps (of sluit Gramps af) om in
Gramps Connect weer wijzigingen te kunnen maken.

Soms blijft een vergrendeling achter: wanneer Gramps, of een script,
stopte zonder de stamboom te sluiten. Gramps Connect kan dat niet
onderscheiden van een stamboom die Gramps echt open heeft, dus zo'n
stamboom blijft **Vergrendeld** in de lijst **Uit Gramps…** en
alleen-lezen bij gebruik. De stamboom in Gramps openen en weer sluiten
heft de vergrendeling op. De sitebeheerder kan ook op **Ontgrendelen…**
klikken (in de lijst, of op het alleen-lezen-label bovenaan); dat zegt
wie de stamboom wanneer heeft vergrendeld en vraagt eerst om
bevestiging, net als ‘Vergrendeling opheffen’ in Gramps zelf. Ontgrendel
alleen een stamboom die Gramps niet gebruikt: anders zouden beide
programma's hem tegelijk kunnen wijzigen.

Wanneer u de stamboom in Gramps wijzigt, merkt Gramps Connect dat zodra
Gramps hem sluit, werkt het zijn zoekfunctie bij en biedt het aan om
opnieuw te laden zodat u de wijzigingen ziet. Wijzigingen die in Gramps
zijn gemaakt verschijnen niet in de **Geschiedenis** van Gramps Connect
en kunnen daar niet ongedaan worden gemaakt; gebruik daarvoor Ongedaan
maken in Gramps zelf.

De stamboom moet in SQLite zijn opgeslagen, de standaard van Gramps 6,
en gemaakt zijn door dezelfde versie van Gramps die Gramps Connect
gebruikt (6.0). Gramps Connect werkt uw stamboom nooit bij naar een
nieuwere versie. Als Gramps hem later bijwerkt, bijvoorbeeld nadat u een
nieuwere Gramps hebt geïnstalleerd, toont Gramps Connect **Deze stamboom
kan niet worden geopend** en zegt het waarom, en in Gramps kunt u hem
gewoon blijven gebruiken.

Foto's en andere bestanden verschijnen wanneer hun pad in Gramps relatief
is ten opzichte van de mediamap, zoals `photos\grandma.jpg`. Bestanden die
met een volledig pad zijn opgeslagen (`D:\media\grandma.jpg`), en
bestanden buiten de mediamap, worden als ontbrekend getoond. Gramps
Connect verandert uw paden niet. Wilt u dat die bestanden verschijnen,
dan herschrijft **Hulpmiddelen → Gereedschap → Mediabeheer → Paden van
absoluut naar relatief omzetten** in Gramps de volledige paden binnen de
mediamap; het verandert alleen de paden die in de stamboom zijn
opgeslagen en verplaatst geen bestanden.

Gramps Connect voegt één eigen bestand toe, `undo.db` in de map van de stamboom (zijn Geschiedenis), dat Gramps negeert. **Niet meer
gebruiken…** in hetzelfde venster haalt de stamboom uit Gramps Connect
weg en laat elk bestand precies zoals het is. Staat de map van de
stamboom op een schijf die niet is aangesloten, dan start de app toch en
wordt de stamboom als niet beschikbaar getoond tot de schijf er weer is.

### Foto's toevoegen aan een stamboom uit Gramps <a id="adding-photos-to-a-tree-from-gramps"></a>

Een foto of document dat u in Gramps Connect toevoegt wordt onder zijn eigen naam naar de mediamap van de stamboom gekopieerd, en Gramps vindt het daar. Wilt u kiezen waar het komt, open dan eerst een map in de lijst Media (zie [Bestanden aan een map toevoegen](Stories-and-Photos.nl#adding-files-to-a-folder)): `cutting.jpg` toevoegen terwijl *newspapers / some paper* open is slaat het op als `newspapers/some paper/cutting.jpg`, en maakt die mappen op uw computer als ze er nog niet zijn. Bestanden die u ergens anders toevoegt, zoals op de pagina van een persoon, komen boven in de mediamap.

Gramps verwijst naar een bestand waar het al staat. Gramps Connect kan dat niet, omdat een browser nooit zegt waar op uw computer een bestand vandaan komt. Maar staat het bestand al in de mediamap, open dan dezelfde map in de lijst Media en voeg het daar toe: Gramps Connect ziet dat het hetzelfde bestand is en gebruikt het, zonder een kopie te maken. (Als het aanbiedt om een grote foto kleiner te maken, houd dan de oorspronkelijke grootte, anders is het niet meer hetzelfde bestand.) Een ander bestand met dezelfde naam wordt nooit vervangen; het nieuwe wordt opgeslagen als `cutting (2).jpg`.

Een bestand in Gramps Connect naar een andere map verplaatsen, of een map hernoemen, verandert alleen waar het in Gramps Connect staat. Het bestand op uw computer blijft waar het is, dus Gramps vindt het nog. Wilt u het bestand zelf verplaatsen, doe dat dan op uw computer en wijzig daarna het pad in Gramps.

Zo bestanden toevoegen vereist rechten als Redacteur of hoger. Bij iemand die alleen mag toevoegen komt het bestand boven in de mediamap, onder een naam van letters en cijfers; Gramps vindt het daar ook.

### De media van een stamboom ergens anders bewaren <a id="keeping-a-trees-media-somewhere-else"></a>

Net als het ‘Basispad voor relatieve mediapaden’ van Gramps op de computer kan
elke stamboom een eigen mediamap gebruiken, waar dan ook op uw computer,
bijvoorbeeld de map die Gramps op de computer al voor die stamboom gebruikt.
Vervang de map van de stamboom in `.gramps-connect-desktop/media/` door
een koppeling (link) naar de map die u wilt:

1. Sluit de app.
2. Zoek in `.gramps-connect-desktop/media/` de map van de stamboom. Elke
   map daar is genoemd naar de ID van een stamboom (in een browser staat
   de ID ook in het adres na `#/t/`). Verplaats de inhoud naar uw andere
   map en verwijder daarna de lege map.
3. Maak een koppeling met dezelfde naam. Op Linux of macOS:
   `ln -s /pad/naar/uw/media ~/.gramps-connect-desktop/media/<stamboom-ID>`.
   Op Windows, in een opdrachtprompt:
   `mklink /J "%USERPROFILE%\.gramps-connect-desktop\media\<stamboom-ID>" "D:\Uw\Media"`.
4. Start de app opnieuw.

De koppeling moet de map van de stamboom zelf zijn. Koppelingen naar
andere plekken *binnen* de map van de stamboom werken niet: om
veiligheidsredenen weigert de server bestanden te openen die buiten de
map van de stamboom blijken te liggen. Mediapaden in de stamboom moeten
relatief zijn ten opzichte van de gekoppelde map, zoals ze zijn wanneer
het basispad van Gramps op de computer daarnaar wijst. Zijn uw paden absoluut,
zet ze dan eerst om in Gramps op de computer met **Hulpmiddelen → Gereedschap →
Mediabeheer → Paden van absoluut naar relatief omzetten**.

Alles wat u in Gramps Connect toevoegt (foto's, opgeslagen filters,
gramplets, verslagen) wordt ook in de gekoppelde map opgeslagen, als
bestanden met lange checksum-namen. Staat de map op een schijf die niet
is aangesloten, dan start de app toch. Hij toont een waarschuwing, en de
media van de stamboom worden als ontbrekend getoond tot de schijf er weer
is.

## Configuratie <a id="configuration"></a>

gramps-connect-desktop werkt helemaal zonder configuratie. De enige
optionele instelling is uitgaande e-mail: standaard mislukt alles wat
e-mail zou versturen (wachtwoord opnieuw instellen, e-mailbevestiging,
melding van een nieuwe gebruiker, al valt er bij een versie voor één gebruiker niemand te melden) gewoon met ‘Connection was refused’,
omdat er op uw computer geen mailserver is om mee te praten. Om die
e-mails echt te versturen, stelt u deze omgevingsvariabelen in voordat u
de app start:

| Variabele | Doel |
| --- | --- |
| `GRAMPSWEB_EMAIL_HOST` | Hostnaam van de SMTP-server |
| `GRAMPSWEB_EMAIL_PORT` | Poort van de SMTP-server (standaard `465`) |
| `GRAMPSWEB_EMAIL_HOST_USER` | Gebruikersnaam voor de SMTP-login |
| `GRAMPSWEB_EMAIL_HOST_PASSWORD` | Wachtwoord voor de SMTP-login |
| `GRAMPSWEB_DEFAULT_FROM_EMAIL` | Afzenderadres (‘From’) van verstuurde e-mails |
| `GRAMPSWEB_EMAIL_USE_SSL` | `true`/`false`: impliciete TLS/SSL-verbinding |
| `GRAMPSWEB_EMAIL_USE_STARTTLS` | `true`/`false`: gewone verbinding, opgewaardeerd via STARTTLS |
| `GRAMPSWEB_EMAIL_USE_TLS` | `true`/`false`: oudere alias; gebruik bij voorkeur de twee hierboven (standaard `true`, d.w.z. impliciete TLS) |

Alleen de variabelen die u instelt hebben effect; alles wat niet is
ingesteld, valt terug op de eigen standaardwaarde van gramps-web-api voor
die optie. Bijvoorbeeld om via Gmail te versturen met een
[app-wachtwoord](https://support.google.com/accounts/answer/185833):

```bash
GRAMPSWEB_EMAIL_HOST=smtp.gmail.com \
GRAMPSWEB_EMAIL_PORT=587 \
GRAMPSWEB_EMAIL_HOST_USER=you@gmail.com \
GRAMPSWEB_EMAIL_HOST_PASSWORD=your-app-password \
GRAMPSWEB_EMAIL_USE_STARTTLS=true \
GRAMPSWEB_DEFAULT_FROM_EMAIL=you@gmail.com \
./gramps-connect-desktop
```

Vanuit een terminal gestart, slaat `--browser` het native venster op
macOS/Windows over en opent de app altijd in uw standaardbrowser: zoals Linux hem altijd opent, alleen bewust gekozen in plaats van automatisch. Handig als u liever de devtools/extensies van uw eigen browser gebruikt (bijvoorbeeld een wachtwoordbeheerder zoals KeePassXC), of de native webview wilt uitsluiten als er iets mis
lijkt:

```bash
./gramps-connect-desktop --browser
```

### De gegevens van de app ergens anders bewaren <a id="keeping-the-apps-data-somewhere-else"></a>

Alles wat gramps-connect-desktop opslaat, staat in
`.gramps-connect-desktop` in uw persoonlijke map. Om het ergens anders te
bewaren, bijvoorbeeld om een nieuwe versie uit te proberen zonder uw
eigen gegevens aan te raken, stelt u `GRAMPS_CONNECT_DESKTOP_DIR` in op
een andere map voordat u de app start:
`GRAMPS_CONNECT_DESKTOP_DIR=~/gc-test gramps-connect-desktop`.
Mapvensters en het zoeken naar de stambomen van Gramps op de computer gebruiken
nog steeds uw persoonlijke map.

### De poort kiezen, of de app vanaf een andere computer bereiken <a id="choosing-the-port-or-reaching-it-from-another-computer"></a>

Standaard luistert de app op `127.0.0.1:5050`, zodat alleen de computer
waarop hij draait hem kan openen. `--port` kiest een andere poort,
bijvoorbeeld als iets anders 5050 al gebruikt:

```bash
./gramps-connect-desktop --port 8080
```

`--host 0.0.0.0` accepteert ook verbindingen van andere apparaten in uw
netwerk, bijvoorbeeld om de app op uw hoofd-pc te draaien en te gebruiken
vanaf een laptop in een andere kamer. De terminal toont dan het adres om
op het andere apparaat te openen, zoals `http://192.168.1.20:5050`. Uw
firewall moet die poort misschien toestaan. Op het andere apparaat hoeft niets te worden geïnstalleerd: een webbrowser is genoeg, dus een tablet of telefoon werkt ook.

Het andere apparaat kan dat IP-adres gebruiken of de eigen naam van deze computer (zoals `http://mypc.local:5050`). Elke andere naam wordt geweigerd, zodat een webpagina een browser niet kan verleiden om Gramps Connect onder een eigen naam te bereiken. Geeft uw router deze computer een andere naam, voeg die dan toe met `--allow-host`, bijvoorbeeld `./gramps-connect-desktop --host 0.0.0.0 --allow-host genealogy.home`.

Maak uw account aan voordat u dit doet: zolang er geen account bestaat,
maakt wie de app als eerste opent het aan. Hebt u nog het `admin`-account
van eerdere versies met het wachtwoord `admin`, wijzig dan eerst dat
wachtwoord (gebruikersmenu → **Profiel**). Doe dit alleen op een
netwerk dat u vertrouwt. De verbinding is onversleuteld HTTP, en een
laptop op openbare wifi is daar geen veilige plek voor. Om een stamboom
echt te delen, zie [Implementeren](Deploying.nl).

## Problemen oplossen <a id="troubleshooting"></a>

- **Windows SmartScreen (‘Windows heeft uw pc beschermd’)**: te
  verwachten, omdat deze build geen codeondertekening heeft. Klik op
  **Meer informatie** → **Toch uitvoeren**.
- **macOS Gatekeeper (‘kan niet worden geopend omdat Apple het niet kan
  controleren op schadelijke software’)**: deze build is ondertekend met
  een Developer ID en door Apple genotariseerd, dus dit zou niet moeten
  gebeuren. Als het toch gebeurt, probeer dan eerst de
  quarantainemarkering in één keer van de hele `.app` te verwijderen:
  `xattr -cr gramps-connect-desktop.app` (uit te voeren in Terminal, in de
  map waarin u het hebt uitgepakt). Meld het ook: het betekent
  waarschijnlijk dat het notarisatieticket het downloaden/uitpakken niet
  zoals verwacht heeft overleefd, of dat de build niet correct is
  genotariseerd.
- **apt/dnf waarschuwt dat het `.deb`/`.rpm` niet is ondertekend, of slaat
  een OpenPGP-controle over**: te verwachten. Deze pakketten worden door
  de eigen CI van deze repository gebouwd, niet gepubliceerd in een
  ondertekende distributierepository, dus installeren vanuit een lokaal
  bestand ziet er altijd zo uit; het betekent niet dat er iets mis is.
- **apt/dnf zegt dat het pakket een nieuwere `libc6` of `glibc` nodig heeft, of de app stopt bij het starten met ``GLIBC_2.28' not found``**: uw Linux-versie is ouder dan de app ondersteunt (glibc 2.28, van ongeveer 2019: Ubuntu 20.04, Debian 10, Fedora 29, RHEL 8). De oplossing is upgraden naar een nieuwere versie van uw distributie. Tot dan kan Gramps Connect wel op een server of in Docker draaien (zie [Implementeren](Deploying.nl)) en vanuit een browser op deze computer worden gebruikt. Pakketten van versie 1.17.0 en eerder laten zich wel installeren en mislukken pas bij het starten.
- **`dnf: command not found` / `rpm: command not found`**: uw distributie
  is gebaseerd op Debian/Ubuntu (of levert om een andere reden geen
  `rpm` mee), dus het `.rpm`-pakket is de verkeerde download. Neem in
  plaats daarvan het `.deb`-bestand en installeer het met
  `sudo apt install ./gramps-connect-desktop_*_amd64.deb` (zie de sectie
  over `.deb` hierboven).
- **Er verschijnt op geen enkel platform een venster of browsertabblad**:   de app probeert er altijd automatisch een te openen zodra de server
  draait; als dat op de een of andere manier mislukt, open dan zelf
  `http://127.0.0.1:5050` (of de poort die u met `--port` opgaf). Als
  daar ook niets luistert, is er iets
  gecrasht voordat het zover kwam: bekijk de terminaluitvoer (Windows:
  start `gramps-connect-desktop.exe` vanuit een `cmd`-/PowerShell-venster
  in plaats van te dubbelklikken, zodat u die kunt zien) op een
  foutmelding, en overweeg een issue te openen met die uitvoer.
- **De app start niet / poort al in gebruik**: de app zegt dat en stopt (met een meldingsvenster op Windows en macOS). Er kan maar één instantie per poort draaien (`5050`, tenzij u `--port` opgaf). Sluit elke andere
  draaiende kopie, of iets anders dat die poort gebruikt, en probeer het
  opnieuw, of start deze op een andere poort met `--port`.
- **Er opent een browsertabblad in plaats van een native venster**: op Linux opent de app altijd zo. Op Windows en macOS probeert hij eerst een eigen venster en valt hij terug op de browser als dat niet lukt: WebView2 op Windows (standaard aanwezig op Windows
  10/11) of WKWebView op macOS (altijd aanwezig) kon niet worden bereikt. Op Windows zegt een meldingsvenster dan waarom (zie [hieronder](#when-windows-cant-open-the-apps-own-window)). De app werkt hoe dan ook volledig in het
  browsertabblad: dit beïnvloedt alleen hoe hij wordt gepresenteerd, niet
  wat hij kan.
- **Opnieuw beginnen met een lege stamboom**: verwijder de map
  `.gramps-connect-desktop` in uw thuismap en start opnieuw.
- **Op zoek naar een echte installatie voor meerdere gebruikers in plaats
  van deze lokale versie voor één gebruiker?** Zie
  [Implementeren](Deploying.nl).

### Teruggaan naar een oudere versie <a id="going-back-to-an-older-version"></a>

Een nieuwere versie werkt soms `users.sqlite` bij, het bestand in de map `.gramps-connect-desktop` met uw account en wachtwoord. Ze kopieert het bestand eerst naar `users.sqlite.bak-<date and time>`. Uw stambomen veranderen hier niet door.

Een oudere versie kan het bijgewerkte bestand niet lezen. Gaat u naar een oudere terug, dan stopt die bij het starten met een melding die dat zegt (een meldingsvenster op Windows en macOS) in plaats van te openen. Er verandert niets. Om het op te lossen installeert u de nieuwere versie weer, of, als u de oudere wilt houden, vervangt u `users.sqlite` door de nieuwste kopie `users.sqlite.bak-…` en start u opnieuw. De melding noemt die kopie en de map waarin ze staat. Wijzigingen van account of wachtwoord van na die kopie gaan verloren.

### Als Windows het eigen venster van de app niet kan openen <a id="when-windows-cant-open-the-apps-own-window"></a>

Op Windows heeft het venster van de app Microsoft .NET Framework 4.7.2 of nieuwer en de Microsoft Edge WebView2 Runtime nodig, die de meeste computers met Windows 10 en 11 al hebben. Ontbreekt er een, dan opent de app in uw webbrowser en zegt een meldingsvenster welke, met het aanbod om de downloadpagina van Microsoft te openen. Installeer het en start de app opnieuw voor een eigen venster. Het meldingsvenster verschijnt één keer per probleem, niet bij elke start.

Het venster kan ook niet openen als de app vanaf een netwerkstation wordt gestart. Het meldingsvenster vraagt u dan de map `gramps-connect-desktop` naar deze computer te kopiëren, bijvoorbeeld naar Documenten, en hem daarvandaan te starten.

Bestanden die met **Alles uitpakken** zijn uitgepakt krijgen de markering dat ze van internet komen, en daardoor kon het venster vroeger niet openen. De app haalt die markering nu bij het starten van zijn eigen bestanden af, dus u hoeft niets te doen.

### Het logbestand <a id="the-log-file"></a>

Alles wat de app tijdens het draaien meldt wordt ook opgeslagen in `gramps-connect-desktop.log`, in de map `.gramps-connect-desktop` in uw persoonlijke map (op Windows `C:\Users\<your name>\.gramps-connect-desktop`). Het log van de keer ervoor blijft ernaast staan als `gramps-connect-desktop.previous.log`. Gaat er iets mis, ook als het eigen venster van de app niet opent, stuur dat bestand dan mee met uw melding: er staat in wat er is gebeurd.

Zie ook de [FAQ](FAQ.nl) voor vragen over de veiligheid van uw gegevens en
hoe gramps-connect-desktop zich verhoudt tot Gramps op de computer en de
serverinstallatie.
