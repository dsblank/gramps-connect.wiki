<!-- translated-from-sha: 6861c1849d85 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Under-the-Hood) · [Español](Under-the-Hood.es) · [Français](Under-the-Hood.fr) · [Nederlands](Under-the-Hood.nl) · [简体中文](Under-the-Hood.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Unter der Haube

Notizen zur Umsetzung, die nicht in den Erzählbogen der
[Architektur](Architecture.de) passen: Einzelheiten, die nützlich sind, wenn
du einen Fehler suchst, prüfst, was die App wo speichert, oder dich
fragst, warum sie sich auf eine bestimmte Weise verhält.

## Browser-Speicher: `sessionStorage` und `localStorage` <a id="browser-storage-sessionstorage-vs-localstorage"></a>

Beide gelten für das **Browserprofil und die Herkunft (Origin)**, nicht für
die gerade angemeldete Person. Meldet sich Benutzer A ab und Benutzer B im
selben Browser an (gleicher Rechner, gleiches Browserprofil), beginnt der
Tab von B mit allem, was dieser Speicher bereits enthielt, es sei denn,
die App leert ihn ausdrücklich oder trennt ihn nach Namensräumen. Gramps
Connect teilt seinen Speicher im Browser genau entlang dieser Linie auf die
beiden Schnittstellen auf:

**`sessionStorage`** (`app/src/auth/auth.ts`) enthält das Zugriffstoken,
das Aktualisierungstoken, den Benutzernamen und die Abweichung der
Serveruhr von der Browseruhr. `logout()` löscht alle vier ausdrücklich, und
`sessionStorage` selbst überlebt das Schließen eines Tabs nicht. Eine neue
Anmeldung beginnt also immer sauber, und hier gelangt nichts von einer
Person zur nächsten.

Zugriffstoken gelten 15 Minuten. Die App erneuert eines kurz bevor es
abläuft und beurteilt den Ablauf nach der Serveruhr (gemessen an jedem
neuen Token), damit ein Browser mit falsch gehender Uhr keine abgelaufenen
Token schickt. Eine Anfrage, die trotzdem mit einem abgelaufenen Token
hinausgeht (typischerweise eine, die kurz vor dem Ruhezustand des Rechners
gestartet wurde), wird einmal mit einem erneuerten Token wiederholt
(`apiFetch()`), und ein Bild, das nicht lädt, versucht es mit dem aktuellen
Token erneut. So bleiben nach dem Aufwecken des Rechners keine Teile der
Seite fehlerhaft.

**`localStorage`** enthält Einstellungen der Oberfläche, und anders als die
Anmeldetoken wird **davon beim Abmelden nichts gelöscht**.

Jeder Schlüssel in beiden Speichern ist in einer einzigen Datei definiert,
`app/src/store/storageKeys.ts`, und folgt einem Muster:
`gramps-connect:<camelCaseName>`, mit durch `:` getrennten Teilen für
Schlüssel, die zur Laufzeit gebildet werden
(`gramps-connect:blogDraft:<treeId>:<username>`). Ein Test schlägt fehl,
wenn eine andere Datei einen Schlüssel ausschreibt. Ein neuer Schlüssel
muss also dort eingetragen und entweder als Einstellung markiert werden
(dann gilt für ihn **Einstellungen exportieren**, **Einstellungen
importieren** und **Einstellungen zurücksetzen** in den Einstellungen) oder
als ausgenommen (Anmeldung, Zustand pro Tab, Verlauf von **Besucht** und
**Aktivität**).
Auch Mantines Wahl zwischen hell und dunkel liegt dort, als
`gramps-connect:colorScheme`.

Einige Beispiele:

| Schlüssel | Geltung | Datei |
|---|---|---|
| `gramps-connect:homePerson` | pro Stammbaum (nach `getTreeId()`) | `app/src/store/homePersonPreference.ts` |
| `gramps-connect:columnWidths` | global | `app/src/store/columnWidths.ts` |
| `gramps-connect:treeManualExpand` | global | `app/src/store/treeExpandPreference.ts` |
| `gramps-connect:asideWidths` | global | `app/src/App.tsx` |
| `gramps-connect:mapViewport` | global | `app/src/components/visuals/MapCanvas.tsx` |
| `gramps-connect:browserNotifications` | global | `app/src/store/browserNotifications.ts` |

Ältere Versionen verwendeten gemischte Namen
(`gramps-connect_column_widths`, `gramps-connect.lang`,
`mantine-color-scheme-value`, …). `app/src/store/storageMigration.ts`
benennt sie einmalig beim Start um, bevor irgendetwas sie liest, auch die
Anmeldeschlüssel, damit niemand durch das Update abgemeldet wird.

Keiner dieser Schlüssel ist nach Benutzer getrennt, und nur `homePerson`
nach Stammbaum. Praktische Folge: Auf einem gemeinsam genutzten Rechner
übernimmt die nächste angemeldete Person (bei den globalen Schlüsseln
sogar in einem anderen Stammbaum) die Spaltenbreiten, Bereichsgrößen, den
Kartenausschnitt und die Benachrichtigungseinstellung der vorherigen, und
im selben Stammbaum auch deren Wahl der Hauptperson. Dabei wird nichts
Vertrauliches preisgegeben (hier liegen keine Stammbaumdaten oder
Zugangsdaten, nur Anzeigeeinstellungen), aber es ist ein echtes Verhalten,
das jemandem auffallen und zu Fragen führen kann.

Falls je eine Trennung pro Benutzer gewünscht ist, folgt die Lösung dem
Muster, das `homePersonPreference.ts` schon für die Trennung pro Stammbaum
verwendet: das gespeicherte Objekt nach Benutzer-ID (oder Benutzername)
schlüsseln, statt oder zusätzlich zur Stammbaum-ID.

## Detailbereich: sofort wieder da beim erneuten Besuch <a id="relateddetail-pane-instant-repaint-on-revisit"></a>

Das Laden pro Datensatz für den Bereich oben rechts (und den unteren
Bereich **Details zum Verweis**) (`fetchObjectExtended`,
`app/src/store/objectDetail.ts`) wird von einem kleinen
Zwischenspeicher im Arbeitsspeicher gestützt, der veraltete Daten zeigt,
während er neu lädt. Er ist nach Ansicht und Handle geschlüsselt und auf
50 Einträge begrenzt (der am längsten unbenutzte fliegt zuerst). Wer einen
Datensatz verlässt und zu ihm zurückkehrt, sieht sofort die zuletzt
bekannten Details statt eines Ladekreisels. Die Listenansichten darunter
(`DataTable`) taten das schon über ihren dauerhaften
`ViewStore`/SQLite-Zwischenspeicher (siehe [Architektur](Architecture.de));
dies schließt dieselbe Lücke für den Detailbereich, der vorher bei jedem
Einblenden alles neu geladen hat.

Es ist kein echter Zwischenspeicher im Sinne von „das Laden auslassen“:
Jedes Einblenden ruft `fetchObjectExtended` genau wie vorher auf und
überschreibt den Eintrag mit dem frischen Ergebnis. Wie die
`localStorage`-Schlüssel oben ist er auf Modulebene angelegt und wird beim
Abmelden oder beim Wechsel des Stammbaums nicht geleert.

Der Bereich lädt außerdem neu, sobald der
[Live-Abgleich](Architecture.de#live-sync) *irgendeine* Änderung im
Stammbaum meldet, nicht nur eine an seiner eigenen Ansicht und seinem
Handle. Der normale Weg des Live-Abgleichs erhöht die Revision eines
`ViewStore` nur bei einer Änderung, die zu dessen eigener Tabelle bzw.
Handle passt. Für Listenansichten ist das genau, hier aber nicht genug:
Eine Änderung an einem *anderen* Datensatz, der in die aufgelösten
Verweise dieses Datensatzes eingebettet ist (der Text einer Notiz, das
Datum eines Ereignisses, das über `extend=all`/Rückverweise hereinkommt),
würde sonst kein Neuladen auslösen und bliebe veraltet, bis der Bereich
neu eingeblendet wird. Das Neuladen bei jeder Änderung tauscht etwas mehr
Abfrageverkehr gegen Korrektheit, statt herzuleiten, welche Handles
eingebettet sind; diese Form ist je nach Objekttyp verschieden (siehe
[Datenmodell und Bearbeitung](Data-Model-and-Editing.de)).
