<!-- translated-from-sha: 6861c1849d85 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Under-the-Hood) · [Deutsch](Under-the-Hood.de) · [Español](Under-the-Hood.es) · [Français](Under-the-Hood.fr) · [简体中文](Under-the-Hood.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Onder de motorkap

Implementatienotities die niet in het verhaal van
[Architectuur](Architecture.nl) passen: details die het weten waard zijn als
u iets aan het debuggen bent, wilt nagaan wat de app waar opslaat, of
zich afvraagt waarom hij zich op een bepaalde manier gedraagt.

## Browseropslag: `sessionStorage` vs `localStorage` <a id="browser-storage-sessionstorage-vs-localstorage"></a>

Beide zijn afgebakend tot het **browserprofiel + de origin**, niet tot
degene die is aangemeld. Als gebruiker A zich afmeldt en gebruiker B zich aanmeldt in
dezelfde browser (dezelfde computer, hetzelfde browserprofiel), begint
het tabblad van gebruiker B met wat de opslag van die origin al bevatte, tenzij de app die expliciet wist of van een naamruimte voorziet. Gramps
Connect verdeelt zijn opslag aan de clientzijde precies langs die lijn
over de twee API's:

**`sessionStorage`** (`app/src/auth/auth.ts`) bevat het toegangstoken,
het refresh-token, de gebruikersnaam en hoeveel de klok van de server
afwijkt van die van de browser. `logout()` wist alle vier expliciet, en
`sessionStorage` zelf overleeft een gesloten tabblad niet, dus een nieuwe
login begint altijd schoon, en hier lekt niets tussen gebruikers.

Toegangstokens zijn 15 minuten geldig. De app vernieuwt er een kort
voordat het verloopt, en beoordeelt het verlopen aan de hand van de klok
van de server (gemeten bij elk nieuw token), zodat een browser met een
verkeerd lopende klok geen verlopen tokens verstuurt. Een verzoek dat toch
met een verlopen token vertrekt, meestal een dat net voor de slaapstand
van de computer begon, wordt één keer opnieuw verstuurd met een vernieuwd
token (`apiFetch()`), en een afbeelding die niet laadt, probeert het
opnieuw met het huidige token, zodat na het ontwaken van de computer geen
delen van de pagina mislukt blijven.

**`localStorage`** bevat UI-voorkeuren. Anders dan bij de authenticatietokens **wordt niets daarvan gewist bij afmelden**.

Elke sleutel, in beide opslagplekken, is gedefinieerd in één bestand, `app/src/store/storageKeys.ts`, en volgt één patroon: `gramps-connect:<camelCaseName>`, met door `:` gescheiden delen voor sleutels die tijdens het draaien worden gemaakt (`gramps-connect:blogDraft:<treeId>:<username>`). Een test mislukt als een ander bestand een sleutel voluit schrijft, dus een nieuwe moet daar worden toegevoegd en gemarkeerd als instelling (die onder het exporteren, importeren en herstellen van instellingen in de Voorkeuren valt) of als uitgesloten (aanmelding, toestand per tabblad, de geschiedenis van Bezocht en Activiteit). De keuze voor licht of donker van Mantine wordt daar ook naartoe verplaatst, als `gramps-connect:colorScheme`.

Enkele voorbeelden:

| Sleutel | Bereik | Bestand |
|---|---|---|
| `gramps-connect:homePerson` | per stamboom (met `getTreeId()` als sleutel) | `app/src/store/homePersonPreference.ts` |
| `gramps-connect:columnWidths` | globaal | `app/src/store/columnWidths.ts` |
| `gramps-connect:treeManualExpand` | globaal | `app/src/store/treeExpandPreference.ts` |
| `gramps-connect:asideWidths` | globaal | `app/src/App.tsx` |
| `gramps-connect:mapViewport` | globaal | `app/src/components/visuals/MapCanvas.tsx` |
| `gramps-connect:browserNotifications` | globaal | `app/src/store/browserNotifications.ts` |

Oudere versies gebruikten uiteenlopende namen (`gramps-connect_column_widths`, `gramps-connect.lang`, `mantine-color-scheme-value`, ...). `app/src/store/storageMigration.ts` verplaatst ze één keer naar de nieuwe namen, bij het starten, voordat iets ze leest. Dat geldt ook voor de sleutels van de aanmelding, dus niemand wordt door de upgrade afgemeld.

Geen van deze heeft een naamruimte per gebruiker, en alleen
`homePerson` heeft er een per stamboom. Praktisch gevolg: op een
gedeelde computer erft de volgende persoon die zich aanmeldt (zelfs in een
andere stamboom, voor de globale sleutels) de kolombreedtes,
paneelgroottes, het kaartbeeld en de meldingsschakelaar van de vorige gebruiker, en als het dezelfde stamboom is, ook diens keuze van de
centrale persoon. Er wordt niets gevoeligs blootgegeven (hier staan geen
stamboomgegevens of aanmeldgegevens, alleen weergavevoorkeuren), maar het
is echt gedrag dat een gebruiker kan opmerken en waarover hij vragen kan
stellen.

Als isolatie per gebruiker ooit gewenst is, is de oplossing hetzelfde
patroon dat `homePersonPreference.ts` al gebruikt voor afbakening per
stamboom: het opgeslagen object een sleutel geven op gebruikers-id (of
gebruikersnaam) in plaats van, of naast, het stamboom-id.

## Gerelateerd-/detailpaneel: direct opnieuw tekenen bij terugkeer <a id="relateddetail-pane-instant-repaint-on-revisit"></a>

Het ophalen per record van het paneel rechtsboven (en het paneel
‘Referentiedetail’ onderaan) (`fetchObjectExtended`,
`app/src/store/objectDetail.ts`) wordt ondersteund door een kleine
stale-while-revalidate-cache in het geheugen, met weergave + handle als
sleutel en een maximum van 50 items (LRU-verwijdering). Van een record
weg navigeren en ernaar terugkeren tekent direct het laatst bekende
detail in plaats van een laadindicator te tonen: de onderliggende
lijstweergaven (`DataTable`) deden dit al via hun blijvende
`ViewStore`/SQLite-cache (zie [Architectuur](Architecture.nl)); dit dicht
hetzelfde gat voor het detailpaneel, dat voorheen bij elke mount
helemaal opnieuw ophaalde.

Het is geen echte cache in de zin van ‘de fetch overslaan’: elke mount
roept `fetchObjectExtended` nog steeds precies zoals voorheen aan en
overschrijft het cache-item met het verse resultaat. Net als de
`localStorage`-sleutels hierboven is het een cache op moduleniveau die niet wordt gewist bij afmelden of wisselen van stamboom.

Het paneel haalt ook opnieuw op telkens wanneer
[live synchronisatie](Architecture.nl#live-sync) *enige* wijziging in de
stamboom meldt, niet alleen een wijziging aan zijn eigen (weergave,
handle). Het normale pad van live synchronisatie verhoogt alleen de
revisie van een `ViewStore` bij een wijziging die overeenkomt met de
eigen tabel/handle van die store, wat precies is voor lijstweergaven
maar hier niet genoeg: een bewerking van een *ander* record dat in de
opgeloste referenties van dit record is ingebed (de tekst van een
Notitie, de datum van een Gebeurtenis die via `extend=all`/backlinks
wordt binnengehaald) zou anders geen nieuwe fetch veroorzaken, en dus
verouderd blijven tot het paneel opnieuw werd gemount. Opnieuw ophalen
bij elke wijziging in de stamboom ruilt wat extra pollingverkeer in voor
correctheid, in plaats van opnieuw af te leiden welke handles zijn
ingebed: die vorm verschilt per objecttype (zie
[Datamodel en bewerken](Data-Model-and-Editing.nl)).
