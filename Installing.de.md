<!-- translated-from-sha: 56a05604b579 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Installing) · [Español](Installing.es) · [Français](Installing.fr) · [Nederlands](Installing.nl) · [简体中文](Installing.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Installation (gramps-connect-desktop)

**gramps-connect-desktop** ist die eigenständige Version von Gramps
Connect: eine herunterladbare App, die das Frontend [`app/`](Architecture.de)
und das Backend `gramps-web-api` mit SQLite bündelt und vollständig auf
deinem eigenen Rechner läuft. Sie ist heute der einfachste Weg, Gramps
Connect auszuprobieren, und eine echte Alternative zu Gramps Desktop für
die tägliche Arbeit am eigenen Stammbaum, keine eingeschränkte Vorschau.

Sie ist bewusst für eine Person gebaut: Standardmäßig lauscht sie nur auf
`127.0.0.1`, nichts davon ist also über ein Netzwerk erreichbar (wie man
das ändert, steht unter
[Konfiguration](#choosing-the-port-or-reaching-it-from-another-computer)).
Beim ersten Start bittet sie dich, ein eigenes Konto anzulegen (siehe
[Dein Konto](#your-account)). Wenn eine ganze Familie in einen geteilten
Stammbaum eingeloggt sein soll, oder du die Funktionen für die
Live-Zusammenarbeit erleben willst, siehe stattdessen
[Bereitstellung](Deploying.de); in der eigenständigen Version gibt es keine
Änderungen anderer, die erscheinen könnten.

Wenn jemand anderes den Stammbaum deiner Familie betreibt, musst du nichts
installieren; du kannst die Seite trotzdem
[als App installieren](#installing-a-family-tree-site-as-an-app), direkt
aus deinem Browser.

Alle aktuellen Downloads liegen beim
**[neuesten Release](https://github.com/dsblank/gramps-connect/releases/latest)**.
Alle beginnen mit einem leeren Stammbaum namens „Family Tree“ (wie du ihn
füllst, steht unten unter [Erste Schritte](#getting-started)).

Der erste Start legt in deinem Benutzerordner einen kleinen Datenordner an
(`.gramps-connect-desktop`), der diesen Stammbaum enthält; spätere Starts
verwenden ihn wieder. Lösche diesen Ordner, um wieder ganz von vorn zu
beginnen. Es sind unsignierte Builds nur für x86_64, daher die unten
beschriebenen Warnungen des Betriebssystems; das ist kein Zeichen, dass
etwas nicht stimmt.

## Windows

1. Lade `gramps-connect-desktop-windows.zip` vom
   [neuesten Release](https://github.com/dsblank/gramps-connect/releases/latest)
   herunter und entpacke es (Rechtsklick → Alle extrahieren).
2. Öffne den entpackten Ordner und doppelklicke auf
   `gramps-connect-desktop.exe`.
3. Windows zeigt wahrscheinlich eine Warnung von **SmartScreen** („Der
   Computer wurde durch Windows geschützt“), weil das Programm nicht
   signiert ist. Klicke auf **Weitere Informationen** und dann auf
   **Trotzdem ausführen**.
4. Automatisch öffnet sich ein Fenster mit der App. Beim ersten Mal legst
   du dein Konto an; danach meldest du dich damit an.

## macOS (Apple Silicon)

Für Macs mit M1/M2/M3/M4.

1. Lade `gramps-connect-desktop-macos-arm64.zip` vom
   [neuesten Release](https://github.com/dsblank/gramps-connect/releases/latest)
   herunter und entpacke es (Doppelklick, oder Rechtsklick → Öffnen, je
   nach Einstellungen deines Macs), um `gramps-connect-desktop.app` zu
   erhalten.
2. Doppelklicke auf `gramps-connect-desktop.app`. Dieser Build ist mit
   einer Developer ID signiert und von Apple beglaubigt (notarisiert), er
   sollte sich also ganz ohne Gatekeeper-Warnung öffnen. Siehst du doch
   eine, siehe Fehlerbehebung unten.
3. Automatisch öffnet sich ein Fenster mit der App. Beim ersten Mal legst
   du dein Konto an; danach meldest du dich damit an.

## macOS (Intel)

Für ältere Macs mit Intel-Prozessor (vor Apple Silicon). Dieselben
Schritte wie bei Apple Silicon oben, aber lade stattdessen
`gramps-connect-desktop-macos-intel.zip` herunter.

## Linux (.deb – Debian, Ubuntu und Ableger) <a id="linux-deb--debian-ubuntu-and-derivatives"></a>

Braucht ein Linux-Release von etwa 2019 oder später: Ubuntu 20.04, Debian
10, Linux Mint 20 oder neuer (genauer: glibc 2.28 oder neuer, was du mit
`ldd --version` prüfen kannst). Ältere Releases wie Ubuntu 18.04 können es
nicht ausführen; apt verweigert dort die Installation (siehe
Fehlerbehebung).

1. Lade die `.deb`-Datei (`gramps-connect-desktop_*_amd64.deb`) vom
   [neuesten Release](https://github.com/dsblank/gramps-connect/releases/latest)
   herunter.
2. Installiere sie: `sudo apt install ./gramps-connect-desktop_*_amd64.deb`
   (da aus einer lokalen Datei statt aus einem Repository installiert wird,
   warnt apt wahrscheinlich, dass das Paket nicht signiert ist; das ist
   zu erwarten, siehe Fehlerbehebung).
3. Starte `gramps-connect-desktop` in einem Terminal, oder suche „Gramps
   Connect Desktop“ im Anwendungsmenü.
4. Es öffnet sich in einem Tab deines **Standardbrowsers**. Unter Linux ist
   das immer so: Es gibt kein eigenes App-Fenster, weil das Fenster, das
   Linux bieten könnte, hinter aktuellen Browsern zurückgeblieben ist und
   Teile der App nicht funktionierten. Beim ersten Mal legst du dein Konto
   an; danach meldest du dich damit an.
5. Deinstallieren: `sudo apt remove gramps-connect-desktop`.

## Linux (.rpm – Fedora, RHEL, AlmaLinux und Ableger) <a id="linux-rpm--fedora-rhel-almalinux-and-derivatives"></a>

Braucht Fedora 29, RHEL/AlmaLinux/Rocky 8 oder neuer (glibc 2.28 oder
neuer; prüfen mit `ldd --version`).

1. Lade die `.rpm`-Datei (`gramps-connect-desktop-*.x86_64.rpm`) vom
   [neuesten Release](https://github.com/dsblank/gramps-connect/releases/latest)
   herunter.
2. Installiere sie: `sudo dnf install ./gramps-connect-desktop-*.x86_64.rpm`
   (auf einem System ohne `dnf` geht auch
   `sudo rpm -i gramps-connect-desktop-*.x86_64.rpm`, nur ohne automatisches
   Auflösen der Abhängigkeiten). Wie beim `.deb` oben warnen dnf/rpm
   wahrscheinlich, dass das Paket nicht signiert ist, weil aus einer
   lokalen Datei installiert wird; das ist zu erwarten.
3. Starte `gramps-connect-desktop` in einem Terminal, oder suche „Gramps
   Connect Desktop“ im Anwendungsmenü.
4. Es öffnet sich in einem Tab deines **Standardbrowsers**, wie beim
   `.deb` oben. Beim ersten Mal legst du dein Konto an.
5. Deinstallieren: `sudo dnf remove gramps-connect-desktop`.

## Die Seite eines Stammbaums als App installieren <a id="installing-a-family-tree-site-as-an-app"></a>

Um einen Stammbaum zu nutzen, den jemand anderes betreibt, brauchst du
keinen Download: Es ist eine Website. In Chrome oder Edge kannst du sie
aber als App auf deinem Rechner oder Handy installieren, mit eigenem
Symbol und eigenem Fenster, sodass sie sich wie ein Programm anfühlt statt
wie ein weiterer Browser-Tab.

### In Chrome oder Edge <a id="in-chrome-or-edge"></a>

Öffne die Seite und suche am rechten Ende der Adressleiste das
Installationssymbol (ein kleiner Bildschirm mit einem Pfeil nach unten).
Klicke darauf, prüfe Name und Adresse im erscheinenden Fenster und wähle
**Installieren**. Ist das Symbol noch nicht da, klicke vorher eine halbe
Minute auf der Seite herum oder nutze das Menü des Browsers: **Streamen,
speichern und teilen → Seite als App installieren** in Chrome, **Apps →
Diese Website als App installieren** in Edge (die genauen Bezeichnungen
können je nach Browserversion abweichen).

Die App öffnet sich auf der Startseite der Website, angemeldet wie im
Browser. Zum Entfernen öffne das Menü ihres Fensters und wähle
**Deinstallieren**.

### Auf iPhone, iPad und in Safari auf dem Mac <a id="on-iphone-ipad-and-mac-safari"></a>

Verwende die Schaltfläche Teilen und wähle **Zum Home-Bildschirm** (iPhone
und iPad) oder **Zum Dock hinzufügen** (Mac).

### Wenn es keine Möglichkeit zum Installieren gibt <a id="when-theres-no-install-option"></a>

Die Seite muss über `https://` erreichbar sein (oder auf deinem eigenen
Rechner unter `localhost` laufen). Ein Stammbaum, der im Heimnetz über
einfaches `http://` bereitgestellt wird, lässt sich weiter in einem Tab
nutzen, aber Browser bieten nicht an, ihn zu installieren. Firefox auf dem
Computer installiert keine Websites als Apps.

## Dein Konto <a id="your-account"></a>

Eine eingebaute Anmeldung gibt es nicht. Beim ersten Start bittet dich die
App, dir einen Benutzernamen und ein Passwort auszudenken und, wenn du
magst, deinen Namen anzugeben. Nach einer E-Mail-Adresse fragt sie nicht:
Auf deinem eigenen Rechner verschickt nichts E-Mails. Dieses Konto ist der
Administrator der Seite für den Stammbaum der Desktop-App, und du bist
sofort angemeldet. Danach zeigt die App das normale Anmeldeformular.

## Erste Schritte <a id="getting-started"></a>

Solange ein Stammbaum keine Personen enthält, beginnt die Startseite mit
einer Karte **Los geht’s**, die die Möglichkeiten für den Anfang bietet:

- **Meinen Stammbaum aus Gramps verwenden …** öffnet einen Stammbaum, den du
  schon in Gramps auf diesem Rechner führst, so wie er ist (siehe
  [Einen Stammbaum aus Gramps Desktop verwenden](#using-a-family-tree-from-desktop-gramps)).
- **Eine Datei importieren …** holt eine GEDCOM-Datei aus einem anderen
  Programm oder von einer Website herein oder eine Gramps-Sicherung
  (`.gramps`), genau wie **Stammbäume → Importieren … → Stammbaum …**.
- **Die erste Person hinzufügen …** fängt ganz von vorn an und öffnet diese
  Person, sobald sie gespeichert ist. Außerdem wird sie zur Hauptperson, zu
  der die Karte Hauptperson und die Haus-Schaltfläche der Personenliste
  führen, außer du hast schon eine gewählt.

Bis dahin ist die Karte das Einzige auf der Startseite, da die anderen alle
leer wären. Jede Möglichkeit erscheint nur für Personen, die sie nutzen
dürfen (wer keine davon nutzen darf, sieht die üblichen Karten), und die
Karte verschwindet, sobald der Stammbaum eine Person hat. Auch in den
leeren Stammbäumen eines gehosteten Servers erscheint sie, dort ohne die
Möglichkeit mit Gramps, die es nur in der Desktop-App gibt.

Die [Tour „Getting started“](https://dsblank.github.io/gramps-connect/tour/?tour=getting-started)
(auf Englisch) spielt beide Wege durch, einen Stammbaum aus Gramps und einen
neuen von Grund auf, mit vorgelesenem Text.

Hast du die App mit `--host` gestartet, damit andere Rechner sie erreichen,
lege dein Konto an, bevor jemand anderes sie öffnet: Solange es kein Konto
gibt, legt es an, wer die App zuerst öffnet.

Versionen vor dieser legten ein festes Konto `admin` mit dem Passwort
`admin` an. Installationen, die es schon haben, behalten es; solange es noch
dieses Passwort hat, sagt das Terminal das beim Start der App. Ändere es
über dein Benutzermenü → **Profil**, besonders wenn andere Rechner die App
erreichen können.

## Mehr als ein Stammbaum <a id="more-than-one-tree"></a>

Die Desktop-App kann mehrere Stammbäume enthalten, nicht nur den, mit dem
sie beginnt. Dein Konto ist der Administrator der Seite, also kann
**Stammbäume → Stammbäume verwalten …** weitere Stammbäume anlegen, sie
umbenennen und ein- oder ausschalten. Jeder Stammbaum hält seine Fotos und
anderen Medien in einem eigenen Ordner (`media/<Stammbaum-ID>/` in
`.gramps-connect-desktop`), sodass Stammbäume nie die Dateien der anderen
sehen.

### Update von einer früheren Version <a id="upgrading-from-an-earlier-version"></a>

Frühere Versionen liefen mit genau einem Stammbaum, anders eingerichtet.
Beim ersten Start einer neueren Version wird dein Datenordner automatisch
umgewandelt, ohne dass du etwas tun musst. Die Anmeldung `admin` dieser
Versionen wird Administrator der Seite für deinen vorhandenen Stammbaum,
alle anderen Konten, die du angelegt hast, bleiben mit denselben Rollen bei
diesem Stammbaum, und deine Mediendateien wandern in den eigenen Ordner
des Stammbaums. Das Terminal schreibt eine Zeile darüber, was umgewandelt
wurde. Das geschieht nur einmal. Wird es unterbrochen, wird es beim
nächsten Start der App zu Ende gebracht.

### Einen Stammbaum aus Gramps Desktop verwenden <a id="using-a-family-tree-from-desktop-gramps"></a>

Wenn du deinen Stammbaum schon in Gramps 6.0 führst, kann Gramps Connect
Desktop ihn so verwenden, wie er ist: dieselbe Datenbank und derselbe
Medienordner, ohne Export, Import oder Kopie. Änderungen, die du in einem
der beiden Programme machst, sind auch im anderen.

Melde dich als Administrator der Seite an und klicke auf der Startseite in
der Karte [Los geht’s](#getting-started) auf **Meinen Stammbaum aus Gramps
verwenden …**, oder öffne **Stammbäume → Stammbäume verwalten …** und klicke
auf **Aus Gramps …**. Die Liste zeigt
die Stammbäume, die Gramps an seinem üblichen Ort hält. Für einen
Stammbaum an einem anderen Ort klicke auf **Wählen …** neben
**Stammbaumordner** und wähle den Ordner, in dem Gramps ihn hält (den mit
`sqlite.db`), oder tippe seinen Pfad ein. Der Medienordner ist zunächst
der eigene „Basispfad für relative Medienpfade“ des Stammbaums aus Gramps,
und dessen eigene Schaltfläche **Wählen …** ändert ihn. **Wählen …** öffnet
den Ordnerdialog deines Rechners, erscheint also nur auf dem Rechner, auf
dem Gramps Connect Desktop läuft. Unter Linux braucht es `zenity` oder
`kdialog`, die die meisten Desktops schon haben; ohne sie tippe den Pfad
ein. Bevor etwas geschieht, sagt der Dialog, wie viele Mediendateien des
Stammbaums sich zeigen lassen. Wird der Medienordner nicht gefunden oder
hat der Stammbaum keinen, kannst du den Stammbaum trotzdem verwenden;
seine Fotos und Dokumente erscheinen dann nur als fehlend. Klicke auf
**Diesen Stammbaum verwenden**, und Gramps Connect wechselt zu ihm. In
**Stammbäume verwalten** markiert ein Kennzeichen **Gramps** die so
verwendeten Stammbäume, und die Spalte Personen zeigt, wie viele Personen
jeder hat.

Hast du in Gramps eine Hauptperson festgelegt (**Bearbeiten → Hauptperson
festlegen**), ist sie auch hier deine
[Hauptperson](Search-and-Filters.de#the-home-person), bis du eine andere
wählst.

**Diesen Stammbaum verwenden** baut außerdem den Suchindex des
Stammbaums auf, den die Suche und **Hinzufügen …** auf der Beweistafel
brauchen, um etwas zu finden. Bei einem großen Stammbaum dauert das ein
oder zwei Minuten. Es funktioniert auch, während Gramps den Stammbaum
geöffnet hat. Ein Stammbaum, den du schon in einer früheren Version
verwendet hast, hat noch keinen Index: Suche und **Hinzufügen …** sagen
das, mit einer Schaltfläche **Suchindex aufbauen**.

Nur ein Programm kann den Stammbaum gleichzeitig ändern. Solange Gramps
den Stammbaum geöffnet hat, sperrt es ihn, und Gramps Connect zeigt oben
**Nur lesen: von Gramps gesperrt**; dort lässt sich nichts ändern.
Schließe den Stammbaum in Gramps (oder beende Gramps), um in Gramps
Connect wieder Änderungen zu machen.

Manchmal bleibt eine Sperre zurück: wenn Gramps oder ein Skript beendet
wurde, ohne den Stammbaum zu schließen. Gramps Connect kann das nicht davon
unterscheiden, dass Gramps ihn wirklich geöffnet hat, also bleibt ein
solcher Stammbaum in der Liste **Aus Gramps …** als **Gesperrt** markiert
und beim Verwenden schreibgeschützt. Den Stammbaum in Gramps zu öffnen und
wieder zu schließen hebt die Sperre auf. Der Administrator der Seite kann
auch auf **Entsperren …** klicken (in der Liste oder auf dem Hinweis „Nur
lesen“ oben), was sagt, wer den Stammbaum wann gesperrt hat, und vorher
nachfragt, wie das „Sperre aufheben“ von Gramps selbst. Entsperre nur
einen Stammbaum, den Gramps nicht verwendet: Sonst könnten beide Programme
ihn gleichzeitig ändern.

Wenn du den Stammbaum in Gramps änderst, bemerkt Gramps Connect das,
sobald Gramps ihn schließt, bringt seine Suche auf den neuesten Stand und
bietet an, neu zu laden, damit du die Änderungen siehst. In Gramps
gemachte Änderungen erscheinen nicht im **Verlauf** von Gramps Connect
und lassen sich dort nicht rückgängig machen; nimm dafür das Rückgängig
von Gramps.

Der Stammbaum muss in SQLite gespeichert sein, der Voreinstellung von
Gramps 6, und mit derselben Gramps-Version erstellt worden sein, die Gramps
Connect verwendet (6.0). Gramps Connect aktualisiert deinen Stammbaum nie.
Aktualisiert Gramps ihn später, etwa nachdem du ein neueres Gramps
installiert hast, zeigt Gramps Connect **Dieser Stammbaum kann nicht
geöffnet werden** mit dem Grund, und du kannst ihn in Gramps weiter
verwenden.

Fotos und andere Dateien erscheinen, wenn ihr Pfad in Gramps relativ zum
Medienordner ist, etwa `photos\grandma.jpg`. Dateien mit vollem Pfad
(`D:\media\grandma.jpg`) und Dateien außerhalb des Medienordners erscheinen
als fehlend. Gramps Connect ändert deine Pfade nicht. Sollen diese Dateien
erscheinen, schreibt **Werkzeuge → Hilfsprogramme → Medienverwaltung →
Pfade von absolut nach relativ konvertieren** in Gramps volle Pfade im
Medienordner um; es ändert nur die im Stammbaum gespeicherten Pfade und
verschiebt keine Dateien.

Gramps Connect fügt eine eigene Datei hinzu, `undo.db` im Ordner des
Stammbaums (sein Verlauf), die Gramps ignoriert. **Nicht mehr
verwenden …** im selben Dialog entfernt den Stammbaum aus Gramps Connect
und lässt jede Datei genau so, wie sie ist. Liegt der Ordner des
Stammbaums auf einem Laufwerk, das nicht angeschlossen ist, startet die
App trotzdem, und der Stammbaum erscheint als nicht verfügbar, bis das
Laufwerk wieder da ist.

### Fotos zu einem Stammbaum aus Gramps hinzufügen <a id="adding-photos-to-a-tree-from-gramps"></a>

Ein Foto oder Dokument, das du in Gramps Connect hinzufügst, wird unter
seinem eigenen Namen in den Medienordner des Stammbaums kopiert, und Gramps
findet es dort. Um zu wählen, wohin es kommt, öffne zuerst einen Ordner in
der Medienliste (siehe
[Dateien zu einem Ordner hinzufügen](Stories-and-Photos.de#adding-files-to-a-folder)):
Fügst du `cutting.jpg` hinzu, während *newspapers / some paper* geöffnet
ist, wird die Datei als `newspapers/some paper/cutting.jpg` gespeichert, und
diese Ordner werden auf deinem Rechner angelegt, wenn es sie noch nicht
gibt. Anderswo hinzugefügte Dateien, etwa auf der Seite einer Person,
kommen auf die oberste Ebene des Medienordners.

Gramps verweist auf eine Datei dort, wo sie schon liegt. Gramps Connect kann
das nicht, weil ein Browser nie verrät, woher auf deinem Rechner eine Datei
kommt. Liegt die Datei aber schon im Medienordner, öffne denselben Ordner in
der Medienliste und füge sie von dort hinzu: Gramps Connect erkennt, dass
es dieselbe Datei ist, und verwendet sie, ohne eine Kopie zu machen. (Bietet
es an, ein großes Foto zu verkleinern, behalte die Originalgröße, sonst ist
es nicht mehr dieselbe Datei.) Eine andere Datei mit demselben Namen wird
nie ersetzt; die neue wird als `cutting (2).jpg` gespeichert.

Eine Datei in Gramps Connect in einen anderen Ordner zu verschieben oder
einen Ordner umzubenennen ändert nur, wo sie in Gramps Connect erscheint.
Die Datei auf deinem Rechner bleibt, wo sie ist, sodass Gramps sie
weiterhin findet. Um die Datei selbst zu verschieben, verschiebe sie auf
deinem Rechner und ändere dann ihren Pfad in Gramps.

Dateien so hinzuzufügen braucht mindestens die Rechte eines Bearbeiters.
Bei jemandem, der nur hinzufügen darf, kommt die Datei auf die oberste
Ebene des Medienordners, unter einem Namen aus Buchstaben und Zahlen; auch
dort findet Gramps sie.

### Die Medien eines Stammbaums anderswo halten <a id="keeping-a-trees-media-somewhere-else"></a>

Wie der „Basispfad für relative Medienpfade“ in Gramps Desktop kann jeder
Stammbaum einen eigenen Medienordner irgendwo auf deinem Rechner
verwenden, etwa den Ordner, den Gramps Desktop schon für diesen Stammbaum
verwendet. Ersetze den Ordner des Stammbaums in
`.gramps-connect-desktop/media/` durch eine Verknüpfung auf den
gewünschten Ordner:

1. Schließe die App.
2. Suche in `.gramps-connect-desktop/media/` den Ordner des Stammbaums.
   Jeder Ordner dort ist nach der ID eines Stammbaums benannt (im Browser
   steht die ID auch in der Adresse nach `#/t/`). Verschiebe alles darin in
   deinen anderen Ordner und lösche dann den leeren Ordner.
3. Lege eine Verknüpfung mit demselben Namen an. Unter Linux oder macOS:
   `ln -s /pfad/zu/deinen/medien ~/.gramps-connect-desktop/media/<Stammbaum-ID>`.
   Unter Windows, in einer Eingabeaufforderung:
   `mklink /J "%USERPROFILE%\.gramps-connect-desktop\media\<Stammbaum-ID>" "D:\Deine\Medien"`.
4. Starte die App wieder.

Die Verknüpfung muss der Ordner des Stammbaums selbst sein. Verknüpfungen
zu anderen Orten *innerhalb* des Ordners funktionieren nicht: Aus
Sicherheitsgründen weigert sich der Server, Dateien zu öffnen, die sich
als außerhalb des Ordners des Stammbaums herausstellen. Medienpfade im
Stammbaum müssen relativ zum verknüpften Ordner sein, wie sie es sind, wenn
der Basispfad in Gramps Desktop dorthin zeigt. Sind deine Pfade absolut,
ändere sie zuerst in Gramps Desktop mit **Werkzeuge → Hilfsprogramme →
Medienverwaltung → Pfade von absolut nach relativ konvertieren**.

Alles, was du in Gramps Connect hinzufügst (Fotos, gespeicherte Filter,
Gramplets, Berichte), wird ebenfalls im verknüpften Ordner gespeichert,
als Dateien mit langen Prüfsummennamen. Liegt der Ordner auf einem
Laufwerk, das nicht angeschlossen ist, startet die App trotzdem. Sie gibt
eine Warnung aus, und die Medien des Stammbaums erscheinen als fehlend,
bis das Laufwerk wieder da ist.

## Konfiguration <a id="configuration"></a>

gramps-connect-desktop funktioniert ganz ohne Konfiguration. Die eine
optionale Einstellung ist ausgehende E-Mail: Standardmäßig scheitert alles,
was E-Mails verschicken würde (Passwort zurücksetzen, E-Mail-Bestätigung,
Benachrichtigung über neue Benutzer, wobei es in einer Version für eine
Person niemanden zu benachrichtigen gibt), mit „Connection was refused“,
da es auf deinem Rechner keinen Mailserver gibt, mit dem es sprechen
könnte. Um diese E-Mails wirklich zu verschicken, setze vor dem Start der
App diese Umgebungsvariablen:

| Variable | Zweck |
| --- | --- |
| `GRAMPSWEB_EMAIL_HOST` | Hostname des SMTP-Servers |
| `GRAMPSWEB_EMAIL_PORT` | Port des SMTP-Servers (Voreinstellung `465`) |
| `GRAMPSWEB_EMAIL_HOST_USER` | Benutzername für die SMTP-Anmeldung |
| `GRAMPSWEB_EMAIL_HOST_PASSWORD` | Passwort für die SMTP-Anmeldung |
| `GRAMPSWEB_DEFAULT_FROM_EMAIL` | Absenderadresse verschickter E-Mails |
| `GRAMPSWEB_EMAIL_USE_SSL` | `true`/`false` – Verbindung mit implizitem TLS/SSL |
| `GRAMPSWEB_EMAIL_USE_STARTTLS` | `true`/`false` – einfache Verbindung, per STARTTLS verschlüsselt |
| `GRAMPSWEB_EMAIL_USE_TLS` | `true`/`false` – älterer Alias; nimm lieber die beiden oben (Voreinstellung `true`, also implizites TLS) |

Nur die gesetzten Variablen wirken; alles Ungesetzte fällt auf die
Voreinstellung von gramps-web-api für diese Option zurück. Zum Beispiel,
um über Gmail mit einem
[App-Passwort](https://support.google.com/accounts/answer/185833) zu
senden:

```bash
GRAMPSWEB_EMAIL_HOST=smtp.gmail.com \
GRAMPSWEB_EMAIL_PORT=587 \
GRAMPSWEB_EMAIL_HOST_USER=du@gmail.com \
GRAMPSWEB_EMAIL_HOST_PASSWORD=dein-app-passwort \
GRAMPSWEB_EMAIL_USE_STARTTLS=true \
GRAMPSWEB_DEFAULT_FROM_EMAIL=du@gmail.com \
./gramps-connect-desktop
```

Aus einem Terminal gestartet, überspringt `--browser` unter macOS/Windows
das eigene Fenster und öffnet die App immer in deinem Standardbrowser, so
wie Linux sie immer öffnet, nur gewählt statt automatisch. Praktisch, wenn
du lieber die Entwicklerwerkzeuge oder Erweiterungen deines eigenen
Browsers nutzt (etwa einen Passwortmanager wie KeePassXC), oder wenn du
das eingebaute Fenster als Ursache ausschließen willst, wenn etwas falsch
aussieht:

```bash
./gramps-connect-desktop --browser
```

### Die Daten der App anderswo halten <a id="keeping-the-apps-data-somewhere-else"></a>

Alles, was gramps-connect-desktop speichert, liegt in
`.gramps-connect-desktop` in deinem Benutzerordner. Um es anderswo zu
halten, etwa um eine neue Version auszuprobieren, ohne deine eigenen Daten
anzufassen, setze vor dem Start der App `GRAMPS_CONNECT_DESKTOP_DIR` auf
einen anderen Ordner:
`GRAMPS_CONNECT_DESKTOP_DIR=~/gc-test gramps-connect-desktop`.
Ordnerdialoge und die Suche nach den Stammbäumen von Gramps Desktop
verwenden weiterhin deinen Benutzerordner.

### Den Port wählen, oder von einem anderen Rechner zugreifen <a id="choosing-the-port-or-reaching-it-from-another-computer"></a>

Standardmäßig lauscht die App auf `127.0.0.1:5050`, nur der Rechner, auf
dem sie läuft, kann sie also öffnen. `--port` wählt einen anderen Port,
etwa wenn schon etwas anderes 5050 belegt:

```bash
./gramps-connect-desktop --port 8080
```

`--host 0.0.0.0` nimmt auch Verbindungen von anderen Rechnern in deinem
Netzwerk an, etwa um die App auf deinem Haupt-PC laufen zu lassen und sie
von einem Laptop in einem anderen Zimmer aus zu nutzen. Das Terminal gibt
dann die Adresse aus, die auf dem anderen Rechner zu öffnen ist, etwa
`http://192.168.1.20:5050`. Deine Firewall muss diesen Port eventuell
freigeben. Auf dem anderen Gerät muss nichts installiert werden: Ein
Webbrowser genügt, also geht es auch mit einem Tablet oder Telefon.

Der andere Rechner kann diese IP-Adresse oder den eigenen Namen dieses
Rechners verwenden (etwa `http://mypc.local:5050`). Jeder andere Name wird
abgelehnt, damit eine Webseite einen Browser nicht dazu bringen kann,
Gramps Connect unter einem eigenen Namen anzusprechen. Gibt dein Router
diesem Rechner einen anderen Namen, füge ihn mit `--allow-host` hinzu, etwa
`./gramps-connect-desktop --host 0.0.0.0 --allow-host genealogy.home`.

Lege dein Konto an, bevor du das tust: Solange es kein Konto gibt, legt es
an, wer die App zuerst öffnet. Hast du noch das Konto `admin` früherer
Versionen mit dem Passwort `admin`, ändere dieses Passwort zuerst
(Benutzermenü → **Profil**). Tu das nur in einem Netzwerk, dem du
vertraust. Die Verbindung ist einfaches HTTP, und ein Laptop in einem
öffentlichen WLAN ist dafür kein sicherer Ort. Um einen Stammbaum richtig
zu teilen, siehe [Bereitstellung](Deploying.de).

## Fehlerbehebung <a id="troubleshooting"></a>

- **Windows SmartScreen („Der Computer wurde durch Windows geschützt“)**:
  zu erwarten, da dieser Build nicht code-signiert ist. Klicke auf
  **Weitere Informationen** → **Trotzdem ausführen**.
- **macOS Gatekeeper („kann nicht geöffnet werden, da Apple darin nicht
  nach Schadsoftware suchen kann“)**: Dieser Build ist mit einer
  Developer ID signiert und von Apple beglaubigt, das sollte also nicht
  passieren. Passiert es doch, versuche zuerst, das Quarantäne-Kennzeichen
  für die ganze `.app` auf einmal zu entfernen:
  `xattr -cr gramps-connect-desktop.app` (im Terminal, in dem Ordner, in
  den du sie entpackt hast). Melde es bitte auch: Wahrscheinlich hat die
  Beglaubigung das Herunterladen oder Entpacken nicht wie erwartet
  überstanden, oder der Build wurde nicht richtig beglaubigt.
- **apt/dnf warnt, dass das `.deb`/`.rpm` nicht signiert ist, oder
  überspringt eine OpenPGP-Prüfung**: zu erwarten. Diese Pakete baut die
  CI dieses Repositorys, sie werden nicht in einem signierten
  Distributions-Repository veröffentlicht, beim Installieren aus einer
  lokalen Datei sieht es also immer so aus; es bedeutet nicht, dass etwas
  nicht stimmt.
- **apt/dnf sagt, das Paket braucht ein neueres `libc6` oder `glibc`, oder
  die App bricht beim Start mit ``GLIBC_2.28' not found`` ab**: Dein
  Linux-Release ist älter, als die App unterstützt (glibc 2.28, von etwa
  2019: Ubuntu 20.04, Debian 10, Fedora 29, RHEL 8). Abhilfe ist ein Update
  auf ein neueres Release deiner Distribution. Bis dahin kann Gramps
  Connect auf einem Server oder in Docker laufen (siehe
  [Bereitstellung](Deploying.de)) und von einem Browser auf diesem Rechner
  genutzt werden. Pakete bis Version 1.17.0 lassen sich trotzdem
  installieren und scheitern erst beim Start.
- **`dnf: command not found` / `rpm: command not found`**: Deine
  Distribution beruht auf Debian/Ubuntu (oder liefert sonst kein `rpm`
  mit), das `.rpm`-Paket ist also der falsche Download. Nimm stattdessen die
  `.deb`-Datei und installiere sie mit
  `sudo apt install ./gramps-connect-desktop_*_amd64.deb` (siehe den
  Abschnitt zu `.deb` oben).
- **Auf keiner Plattform erscheint ein Fenster oder Browser-Tab**: Die App
  versucht immer, automatisch eines zu öffnen, sobald ihr Server läuft;
  scheitert das irgendwie, öffne selbst `http://127.0.0.1:5050` (oder den
  Port, den du mit `--port` angegeben hast). Lauscht auch dort nichts, ist
  vorher etwas abgestürzt: Sieh in der Ausgabe im Terminal nach einem Fehler
  (unter Windows starte `gramps-connect-desktop.exe` in einem Fenster von
  `cmd`/PowerShell, statt doppelzuklicken, damit du sie siehst) und erwäge,
  mit dieser Ausgabe ein Issue zu eröffnen.
- **Die App startet nicht / Port schon belegt**: Die App sagt das und
  beendet sich (unter Windows und macOS mit einem Meldungsfenster). Pro
  Port kann nur eine Instanz laufen (`5050`, wenn du nicht `--port`
  angegeben hast). Schließe jede andere laufende Kopie oder was sonst
  diesen Port belegt und versuche es erneut, oder starte diese auf einem
  anderen Port mit `--port`.
- **Statt eines eigenen Fensters öffnet sich ein Browser-Tab**: Unter Linux
  öffnet sich die App immer so. Unter Windows und macOS versucht sie zuerst
  ihr eigenes Fenster und weicht auf den Browser aus, wenn sie keines
  öffnen kann: WebView2 unter Windows (unter Windows 10/11 standardmäßig
  vorhanden) oder WKWebView unter macOS (immer vorhanden) war nicht
  erreichbar. Unter Windows sagt dann ein Meldungsfenster, warum (siehe
  [unten](#when-windows-cant-open-the-apps-own-window)). Die App
  funktioniert im Browser-Tab so oder so vollständig; das betrifft nur,
  wie sie dargestellt wird, nicht, was sie kann.
- **Mit einem leeren Stammbaum neu beginnen**: Lösche den Ordner
  `.gramps-connect-desktop` in deinem Benutzerverzeichnis und starte die
  App neu.
- **Suchst du statt dieser lokalen Version für eine Person eine echte
  Installation für mehrere Benutzer?** Siehe [Bereitstellung](Deploying.de).

### Zu einer älteren Version zurückkehren <a id="going-back-to-an-older-version"></a>

Eine neuere Version aktualisiert manchmal `users.sqlite`, die Datei im
Ordner `.gramps-connect-desktop`, die dein Konto und Passwort enthält. Sie
kopiert die Datei vorher nach `users.sqlite.bak-<Datum und Uhrzeit>`.
Deine Stammbäume werden dadurch nicht verändert.

Eine ältere Version kann die aktualisierte Datei nicht lesen. Kehrst du zu
einer zurück, bricht sie beim Start mit einer entsprechenden Meldung ab
(unter Windows und macOS ein Meldungsfenster), statt sich zu öffnen. Sie
ändert nichts. Zur Abhilfe installiere entweder die neuere Version wieder
oder ersetze, um die ältere zu behalten, `users.sqlite` durch die neueste
Kopie `users.sqlite.bak-…` und starte erneut. Die Meldung nennt diese Kopie
und ihren Ordner. Änderungen an Konto oder Passwort seit dem Anlegen der
Kopie gehen verloren.

### Wenn Windows das eigene Fenster der App nicht öffnen kann <a id="when-windows-cant-open-the-apps-own-window"></a>

Unter Windows braucht das Fenster der App Microsoft .NET Framework 4.7.2
oder neuer und die Microsoft Edge WebView2 Runtime, die die meisten
Rechner mit Windows 10 und 11 schon haben. Fehlt eines davon, öffnet sich
die App stattdessen in deinem Webbrowser, und ein Meldungsfenster sagt,
welches, und bietet an, die Downloadseite von Microsoft zu öffnen.
Installiere es und starte die App erneut, um ihr eigenes Fenster zu
bekommen. Das Meldungsfenster erscheint einmal pro Problem, nicht bei
jedem Start.

Das Fenster kann sich auch nicht öffnen, wenn die App von einem
Netzlaufwerk gestartet wird. Das Meldungsfenster bittet dann darum, den
Ordner `gramps-connect-desktop` auf diesen Rechner zu kopieren, etwa nach
Dokumente, und sie von dort zu starten.

Mit **Alle extrahieren** entpackte Dateien sind als aus dem Internet
heruntergeladen markiert, was früher das Öffnen des Fensters verhinderte.
Die App entfernt diese Markierung jetzt beim Start von ihren eigenen
Dateien, du musst also nichts tun.

### Die Logdatei <a id="the-log-file"></a>

Alles, was die App während des Laufs ausgibt, wird auch in
`gramps-connect-desktop.log` gespeichert, im Ordner
`.gramps-connect-desktop` in deinem Benutzerordner (unter Windows
`C:\Users\<dein Name>\.gramps-connect-desktop`). Das Log vom vorigen Mal
liegt daneben als `gramps-connect-desktop.previous.log`. Wenn etwas
schiefgeht, auch wenn sich das eigene Fenster der App nicht öffnet, hänge
diese Datei an deine Meldung an: Sie enthält die Einzelheiten dessen, was
passiert ist.

Siehe auch die [FAQ](FAQ.de) zu Fragen der Datensicherheit und wie sich
gramps-connect-desktop zu Gramps Desktop und zur Serverinstallation
verhält.
