<!-- translated-from-sha: 3a0e7ec83033 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Installing) · [Español](Installing.es) · [Français](Installing.fr) · [Nederlands](Installing.nl) · [简体中文](Installing.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Installation (gramps-connect-desktop)

**gramps-connect-desktop** ist die eigenständige Version von Gramps
Connect: eine herunterladbare App, die das [`app/`](Architecture.de)-Frontend
und das Backend von `gramps-web-api` zusammen mit SQLite bündelt und
komplett auf dem eigenen Rechner läuft. Es ist der einfachste Weg, Gramps
Connect heute auszuprobieren, und eine echte Alternative zu Gramps
Desktop für die tägliche Arbeit am eigenen Stammbaum — keine
eingeschränkte Vorschau von irgendetwas anderem.

Es ist absichtlich für einen einzelnen Benutzer ausgelegt: standardmäßig
lauscht es nur auf `127.0.0.1`, sodass nichts davon über ein Netzwerk
erreichbar ist (wie man das ändert, steht unter
[Konfiguration](#choosing-the-port-or-reaching-it-from-another-computer)). Beim ersten Start fordert es Sie auf, Ihr eigenes Konto
anzulegen (siehe [Ihr Konto](#your-account)).
Wer eine ganze Familie in einen gemeinsamen Stammbaum einloggen oder die
Live-Zusammenarbeits-Funktionen in Aktion sehen möchte, findet das
stattdessen unter [Bereitstellung](Deploying.de) — die eigenständige Version
hat niemand sonst, dessen Änderungen man beim Erscheinen zusehen könnte.

Jeder aktuelle Download liegt beim
**[neuesten Release](https://github.com/dsblank/gramps-connect/releases/latest)**.
Alle beginnen mit einem leeren Stammbaum — die eigene Gramps-XML-Datei
(`.gramps`) oder GEDCOM-Datei (`.ged`) über den Bildschirm Stammbäume →
Importieren … der App importieren, sobald sie läuft.

Beim ersten Start wird ein kleines Datenverzeichnis im eigenen
Home-Ordner angelegt (`.gramps-connect-desktop`), das diesen Stammbaum
enthält; spätere Starts verwenden es weiter. Dieses Verzeichnis löschen,
um wieder bei einem leeren Stand anzufangen. Dies sind unsignierte,
reine x86_64-Builds, daher die unten beschriebenen Betriebssystem-
Warnungen — kein Zeichen, dass etwas nicht stimmt.

## Windows

1. `gramps-connect-desktop-windows.zip` vom
   [neuesten Release](https://github.com/dsblank/gramps-connect/releases/latest)
   herunterladen und entpacken (Rechtsklick → Alle extrahieren).
2. Den entpackten Ordner öffnen und `gramps-connect-desktop.exe`
   doppelklicken.
3. Windows zeigt vermutlich eine **SmartScreen**-Warnung („Windows hat
   den Computer geschützt“), weil dies keine signierte ausführbare Datei
   ist. Auf **Weitere Informationen** klicken, dann **Trotzdem
   ausführen**.
4. Ein Fenster öffnet sich automatisch und die App läuft. Beim ersten Mal legen
   Sie Ihr Konto an, danach melden Sie sich damit an.

## macOS (Apple Silicon)

Für M1/M2/M3/M4-Macs.

1. `gramps-connect-desktop-macos-arm64.zip` vom
   [neuesten Release](https://github.com/dsblank/gramps-connect/releases/latest)
   herunterladen und entpacken (Doppelklick, oder Rechtsklick → Öffnen,
   je nach den eigenen Mac-Einstellungen), um
   `gramps-connect-desktop.app` zu erhalten.
2. `gramps-connect-desktop.app` doppelklicken. Dieser Build ist mit einer
   Developer-ID signiert und von Apple notariell beglaubigt, sollte sich
   also normal öffnen, ganz ohne Gatekeeper-Warnung. Erscheint trotzdem
   eine, siehe Fehlerbehebung unten.
3. Ein Fenster öffnet sich automatisch und die App läuft. Beim ersten Mal legen
   Sie Ihr Konto an, danach melden Sie sich damit an.

## macOS (Intel)

Für ältere Intel-basierte Macs (vor Apple Silicon). Dieselben Schritte
wie oben bei Apple Silicon, aber stattdessen
`gramps-connect-desktop-macos-intel.zip` herunterladen.

## Linux (.deb — Debian, Ubuntu und Derivate) <a id="linux-deb--debian-ubuntu-and-derivatives"></a>

1. Die `.deb`-Datei (`gramps-connect-desktop_*_amd64.deb`) vom
   [neuesten Release](https://github.com/dsblank/gramps-connect/releases/latest)
   herunterladen.
2. Installieren: `sudo apt install ./gramps-connect-desktop_*_amd64.deb`
   (Installation aus einer lokalen Datei statt aus einem Repository, apt
   wird also vermutlich warnen, dass das Paket nicht signiert ist —
   erwartet, siehe Fehlerbehebung).
3. `gramps-connect-desktop` aus einem Terminal starten, oder „Gramps
   Connect Desktop“ im Anwendungsmenü suchen.
4. Dies öffnet sich in einem eigenen **nativen Fenster**, mit dem bereits
   auf dem System vorhandenen GTK3 + WebKit2 (auf Linux-Desktops üblich —
   viele Apps hängen bereits davon ab; keines der beiden wird von diesem
   Paket mitgeliefert). Fehlen sie auf dem System, öffnet sich
   stattdessen ein **Browser-Tab** (siehe Fehlerbehebung). Beim ersten Mal legen
   Sie Ihr Konto an, danach melden Sie sich damit an.
5. Zum Deinstallieren: `sudo apt remove gramps-connect-desktop`.

## Linux (.rpm — Fedora, RHEL, AlmaLinux und Derivate) <a id="linux-rpm--fedora-rhel-almalinux-and-derivatives"></a>

1. Die `.rpm`-Datei (`gramps-connect-desktop-*.x86_64.rpm`) vom
   [neuesten Release](https://github.com/dsblank/gramps-connect/releases/latest)
   herunterladen.
2. Installieren: `sudo dnf install ./gramps-connect-desktop-*.x86_64.rpm`
   (auf einem System ohne `dnf` funktioniert auch
   `sudo rpm -i gramps-connect-desktop-*.x86_64.rpm`, nur ohne
   automatische Abhängigkeitsauflösung). Wie oben beim `.deb` bedeutet
   die Installation aus einer lokalen Datei, dass dnf/rpm vermutlich
   warnt, dass das Paket nicht signiert ist — erwartet.
3. `gramps-connect-desktop` aus einem Terminal starten, oder „Gramps
   Connect Desktop“ im Anwendungsmenü suchen.
4. Dies öffnet sich in einem eigenen **nativen Fenster** (oder weicht auf
   einen Browser-Tab aus) — genau wie oben beim `.deb`. Beim ersten Mal legen
   Sie Ihr Konto an, danach melden Sie sich damit an.
5. Zum Deinstallieren: `sudo dnf remove gramps-connect-desktop`.

## Ihr Konto <a id="your-account"></a>

Es gibt keine eingebaute Anmeldung. Beim ersten Start zeigt die App die
Aufforderung, **das Administratorkonto anzulegen**: Wählen Sie einen
Benutzernamen und ein Passwort und geben Sie Ihren Namen und Ihre
E-Mail-Adresse an (die E-Mail dient zum Zurücksetzen eines vergessenen
Passworts). Dieses Konto ist der Site-Administrator des Stammbaums der
Desktop-App, und Sie sind sofort angemeldet. Danach zeigt die App das
normale Anmeldeformular.

Wenn Sie die App mit `--host` gestartet haben, damit andere Computer sie
erreichen, legen Sie Ihr Konto an, bevor jemand anderes sie öffnet:
Solange kein Konto existiert, legt es an, wer die App zuerst öffnet.

Versionen vor dieser legten ein festes Konto `admin` mit dem Passwort
`admin` an. Installationen, die es schon haben, behalten es; solange es
noch dieses Passwort hat, weist das Terminal beim Start der App darauf
hin. Ändern Sie es im Benutzermenü → **Profil**, besonders wenn andere
Computer die App erreichen können.

## Mehr als ein Stammbaum <a id="more-than-one-tree"></a>

Die Desktop-App kann mehrere Stammbäume enthalten, nicht nur den, mit dem
sie startet. Ihr Konto ist der Site-Administrator,
sodass Sie unter **Stammbäume → Stammbäume verwalten…** weitere
Stammbäume anlegen, umbenennen und ein- oder ausschalten können. Jeder
Stammbaum hat für seine Fotos und anderen Medien einen eigenen Ordner
(`media/<Stammbaum-ID>/` in `.gramps-connect-desktop`), sodass
Stammbäume nie die Dateien der anderen sehen.

### Aktualisieren von einer früheren Version <a id="upgrading-from-an-earlier-version"></a>

Frühere Versionen liefen mit genau einem Stammbaum und waren anders
eingerichtet. Beim ersten Start einer neueren Version wird Ihr
Datenordner automatisch umgestellt, ohne dass Sie etwas tun müssen. Der
`admin`-Login dieser Versionen wird Site-Administrator Ihres bestehenden Stammbaums, alle
anderen Konten, die Sie angelegt haben, bleiben mit denselben Rollen bei
diesem Stammbaum, und Ihre Mediendateien werden in den eigenen Ordner des
Stammbaums verschoben. Das Terminal gibt eine Zeile aus, die sagt, was
umgestellt wurde. Das geschieht nur einmal. Wird es unterbrochen, wird es
beim nächsten Start der App abgeschlossen.

### Einen Stammbaum aus Gramps Desktop verwenden <a id="using-a-family-tree-from-desktop-gramps"></a>

Wenn Sie Ihren Stammbaum bereits in Gramps 6.0 führen, kann Gramps
Connect Desktop ihn so verwenden, wie er ist: dieselbe Datenbank und
derselbe Medienordner, ohne Export, Import oder Kopie. Was Sie in einem
der beiden Programme ändern, steht auch im anderen.

Melden Sie sich als Site-Administrator an, öffnen Sie **Stammbäume → Stammbäume
verwalten…** und klicken Sie auf **Aus Gramps…**. Die Liste zeigt die
Stammbäume, die Gramps an seinem üblichen Ort aufbewahrt. Für einen
Stammbaum, der woanders liegt, klicken Sie neben **Stammbaumordner** auf
**Auswählen…** und wählen den Ordner, in dem Gramps ihn aufbewahrt (den
Ordner mit `sqlite.db`), oder tippen seinen Pfad ein. Als Medienordner
wird zunächst der eigene „Basispfad für relative Medienpfade“ des
Stammbaums aus Gramps eingetragen; die eigene **Auswählen…**-Schaltfläche
ändert ihn. **Auswählen…** öffnet den Ordnerdialog Ihres Rechners und
erscheint deshalb nur auf dem Rechner, auf dem Gramps Connect Desktop
läuft. Unter Linux braucht es dafür `zenity` oder `kdialog`, die die
meisten Desktops schon mitbringen; ohne sie tippen Sie den Pfad ein.
Bevor irgendetwas geschieht, sagt der Dialog, wie viele Mediendateien des
Stammbaums angezeigt werden können. Ist der Medienordner nicht zu finden
oder hat der Stammbaum keinen, können Sie den Stammbaum trotzdem
verwenden; seine Fotos und Dokumente erscheinen dann nur als fehlend.
Klicken Sie auf **Diesen Stammbaum verwenden** und wählen Sie ihn dann wie
jeden anderen Stammbaum aus. In der Liste kennzeichnet ein Etikett
**Gramps** die so verwendeten Stammbäume.

Nur ein Programm kann den Stammbaum gleichzeitig ändern. Solange Gramps
den Stammbaum geöffnet hat, sperrt es ihn, und Gramps Connect zeigt oben
**Nur lesen: von Gramps gesperrt**; dort lässt sich dann nichts ändern.
Schließen Sie den Stammbaum in Gramps (oder beenden Sie Gramps), um in
Gramps Connect wieder Änderungen vorzunehmen.

Manchmal bleibt eine Sperre zurück: wenn Gramps oder ein Skript beendet
wurde, ohne den Stammbaum zu schließen. Gramps Connect kann das nicht davon
unterscheiden, dass Gramps ihn wirklich geöffnet hat; ein solcher
Stammbaum bleibt daher in der Liste **Aus Gramps…** **Gesperrt** und im
Gebrauch schreibgeschützt. Den Stammbaum in Gramps einmal zu öffnen und
wieder zu schließen hebt die Sperre auf. Der Site-Administrator kann auch
auf **Entsperren…** klicken (in der Liste oder auf dem Nur-lesen-Etikett
oben); das sagt, wer den Stammbaum wann gesperrt hat, und fragt vorher
nach, wie das eigene „Sperre aufheben“ von Gramps. Entsperren Sie nur einen
Stammbaum, den Gramps nicht benutzt: sonst könnten beide Programme ihn
gleichzeitig ändern.

Wenn Sie den Stammbaum in Gramps ändern, bemerkt Gramps Connect das,
sobald Gramps ihn schließt, bringt seine Suche auf den neuesten Stand und
bietet an, neu zu laden, damit Sie die Änderungen sehen. In Gramps
vorgenommene Änderungen erscheinen nicht im **Verlauf** von Gramps
Connect und lassen sich dort nicht rückgängig machen; dafür gibt es das
eigene Rückgängig von Gramps.

Der Stammbaum muss in SQLite gespeichert sein, dem Standard von Gramps 6,
und von derselben Gramps-Version angelegt worden sein, die Gramps Connect
verwendet (6.0). Gramps Connect aktualisiert Ihren Stammbaum nie. Wenn
Gramps ihn später aktualisiert, zum Beispiel nachdem Sie ein neueres
Gramps installiert haben, zeigt Gramps Connect **Dieser Stammbaum kann
nicht geöffnet werden** und sagt warum, und in Gramps können Sie ihn
weiter verwenden.

Fotos und andere Dateien erscheinen, wenn ihr Pfad in Gramps relativ zum
Medienordner ist, etwa `photos\grandma.jpg`. Dateien, die mit einem
vollständigen Pfad gespeichert sind (`D:\media\grandma.jpg`), und Dateien
außerhalb des Medienordners erscheinen als fehlend. Gramps Connect ändert
Ihre Pfade nicht. Wenn diese Dateien erscheinen sollen, schreibt
**Werkzeuge → Dienstprogramme → Medienverwaltung → Pfade von absolut in
relativ umwandeln** in Gramps vollständige Pfade innerhalb des
Medienordners um; es ändert nur die im Stammbaum gespeicherten Pfade und
verschiebt keine Dateien.

Gramps Connect legt ein paar eigene Dateien an: `undo.db` im Ordner des
Stammbaums (sein Verlauf) und alle Fotos, die Sie in Gramps Connect
hinzufügen, im Medienordner. Gramps ignoriert beides. **Nicht mehr
verwenden…** im selben Dialog entfernt den Stammbaum aus Gramps Connect
und lässt jede Datei genau so, wie sie ist. Liegt der Ordner des
Stammbaums auf einem Laufwerk, das nicht angeschlossen ist, startet die
App trotzdem, und der Stammbaum wird als nicht verfügbar angezeigt, bis
das Laufwerk wieder da ist.

### Die Medien eines Stammbaums woanders aufbewahren <a id="keeping-a-trees-media-somewhere-else"></a>

Wie beim „Basispfad für relative Medienpfade“ von Gramps Desktop kann
jeder Stammbaum einen eigenen Medienordner irgendwo auf Ihrem Rechner
verwenden, zum Beispiel den Ordner, den Gramps Desktop für diesen
Stammbaum bereits nutzt. Ersetzen Sie den Ordner des Stammbaums in
`.gramps-connect-desktop/media/` durch eine Verknüpfung (Link) auf den
gewünschten Ordner:

1. Schließen Sie die App.
2. Suchen Sie in `.gramps-connect-desktop/media/` den Ordner des
   Stammbaums. Jeder Ordner dort ist nach der ID eines Stammbaums benannt
   (im Browser steht die ID auch in der Adresse nach `#/t/`). Verschieben
   Sie seinen Inhalt in Ihren anderen Ordner und löschen Sie dann den
   leeren Ordner.
3. Legen Sie einen Link mit demselben Namen an. Unter Linux oder macOS:
   `ln -s /pfad/zu/ihren/medien ~/.gramps-connect-desktop/media/<Stammbaum-ID>`.
   Unter Windows, in einer Eingabeaufforderung:
   `mklink /J "%USERPROFILE%\.gramps-connect-desktop\media\<Stammbaum-ID>" "D:\Ihre\Medien"`.
4. Starten Sie die App wieder.

Der Link muss der Ordner des Stammbaums selbst sein. Links an andere Orte
*innerhalb* des Stammbaum-Ordners funktionieren nicht: Aus
Sicherheitsgründen öffnet der Server keine Dateien, die sich als
außerhalb des Stammbaum-Ordners liegend herausstellen. Die Medienpfade
im Stammbaum müssen relativ zum verknüpften Ordner sein, wie sie es sind,
wenn der Basispfad von Gramps Desktop dorthin zeigt. Sind Ihre Pfade
absolut, ändern Sie sie zuerst in Gramps Desktop mit **Werkzeuge →
Dienstprogramme → Medienverwaltung → Pfade von absolut in relativ
umwandeln**.

Alles, was Sie in Gramps Connect hinzufügen (Fotos, gespeicherte Filter,
Gramplets, Berichte), wird ebenfalls im verknüpften Ordner gespeichert,
als Dateien mit langen Prüfsummen-Namen. Liegt der Ordner auf einem
Laufwerk, das nicht angeschlossen ist, startet die App trotzdem. Sie gibt
eine Warnung aus, und die Medien des Stammbaums werden als fehlend
angezeigt, bis das Laufwerk wieder da ist.

## Konfiguration <a id="configuration"></a>

gramps-connect-desktop funktioniert ganz ohne Konfiguration. Der einzige
optionale Regler ist ausgehende E-Mail: standardmäßig schlägt alles, was
Mail versenden würde (Passwort zurücksetzen, E-Mail-Bestätigung,
Benachrichtigung über neue Benutzer — obwohl es bei einer
Einzelbenutzer-Version niemanden zu benachrichtigen gibt), einfach mit
„Connection was refused“ fehl, da auf dem eigenen Rechner kein
Mailserver dafür bereitsteht. Um diese E-Mails tatsächlich zu versenden,
vor dem Start der App diese Umgebungsvariablen setzen:

| Variable | Zweck |
| --- | --- |
| `GRAMPSWEB_EMAIL_HOST` | Hostname des SMTP-Servers |
| `GRAMPSWEB_EMAIL_PORT` | Port des SMTP-Servers (Standard `465`) |
| `GRAMPSWEB_EMAIL_HOST_USER` | SMTP-Anmeldename |
| `GRAMPSWEB_EMAIL_HOST_PASSWORD` | SMTP-Anmeldepasswort |
| `GRAMPSWEB_DEFAULT_FROM_EMAIL` | „Von“-Adresse gesendeter E-Mails |
| `GRAMPSWEB_EMAIL_USE_SSL` | `true`/`false` — implizite TLS/SSL-Verbindung |
| `GRAMPSWEB_EMAIL_USE_STARTTLS` | `true`/`false` — einfache Verbindung, per STARTTLS aufgewertet |
| `GRAMPSWEB_EMAIL_USE_TLS` | `true`/`false` — älterer Alias; die beiden obigen bevorzugen (Standard `true`, d. h. implizites TLS) |

Nur gesetzte Variablen wirken sich aus; alles Ungesetzte fällt auf den
eigenen Standardwert von gramps-web-api für diese Option zurück. Zum
Beispiel, um über Gmail mit einem
[App-Passwort](https://support.google.com/accounts/answer/185833) zu
versenden:

```bash
GRAMPSWEB_EMAIL_HOST=smtp.gmail.com \
GRAMPSWEB_EMAIL_PORT=587 \
GRAMPSWEB_EMAIL_HOST_USER=you@gmail.com \
GRAMPSWEB_EMAIL_HOST_PASSWORD=your-app-password \
GRAMPSWEB_EMAIL_USE_STARTTLS=true \
GRAMPSWEB_DEFAULT_FROM_EMAIL=you@gmail.com \
./gramps-connect-desktop
```

Aus einem Terminal gestartet, überspringt `--browser` das native Fenster
unter macOS/Windows und öffnet immer stattdessen den eigenen
Standardbrowser — derselbe Rückfall, den Linux immer verwendet (siehe
[Architektur](Architecture.de#repo-layout)), nur bewusst gewählt statt
automatisch. Praktisch, wenn man lieber die eigenen Entwicklertools/
Erweiterungen des eigenen Browsers nutzen oder das native Webview
ausschließen möchte, wenn etwas seltsam aussieht:

```bash
./gramps-connect-desktop --browser
```

### Die Daten der App woanders aufbewahren <a id="keeping-the-apps-data-somewhere-else"></a>

Alles, was gramps-connect-desktop speichert, liegt in
`.gramps-connect-desktop` in Ihrem persönlichen Ordner. Um es woanders
aufzubewahren, zum Beispiel um eine neue Version auszuprobieren, ohne Ihre
eigenen Daten anzurühren, setzen Sie vor dem Start der App
`GRAMPS_CONNECT_DESKTOP_DIR` auf einen anderen Ordner:
`GRAMPS_CONNECT_DESKTOP_DIR=~/gc-test gramps-connect-desktop`.
Ordnerdialoge und die Suche nach den Stammbäumen von Gramps Desktop
verwenden weiterhin Ihren persönlichen Ordner.

### Den Port wählen oder von einem anderen Rechner zugreifen <a id="choosing-the-port-or-reaching-it-from-another-computer"></a>

Standardmäßig lauscht die App auf `127.0.0.1:5050`, sodass nur der
Rechner, auf dem sie läuft, sie öffnen kann. `--port` wählt einen anderen
Port, zum Beispiel wenn 5050 schon von etwas anderem belegt ist:

```bash
./gramps-connect-desktop --port 8080
```

`--host 0.0.0.0` nimmt auch Verbindungen von anderen Geräten in Ihrem
Netzwerk an, zum Beispiel um die App auf Ihrem Haupt-PC laufen zu lassen
und sie von einem Laptop in einem anderen Zimmer aus zu benutzen. Das
Terminal gibt dann die Adresse aus, die auf dem anderen Gerät zu öffnen
ist, etwa `http://192.168.1.20:5050`. Möglicherweise muss Ihre Firewall
diesen Port zulassen.

Legen Sie Ihr Konto an, bevor Sie das tun: Solange kein Konto existiert,
legt es an, wer die App zuerst öffnet. Haben Sie noch das `admin`-Konto
früherer Versionen mit dem Passwort `admin`, ändern Sie zuerst dieses
Passwort (Benutzermenü → **Profil**). Tun Sie das nur
in einem Netzwerk, dem Sie vertrauen. Die Verbindung ist unverschlüsseltes
HTTP, und ein Laptop in einem öffentlichen WLAN ist dafür kein sicherer
Ort. Um einen Stammbaum richtig zu teilen, siehe
[Bereitstellung](Deploying.de).

## Fehlerbehebung <a id="troubleshooting"></a>

- **Windows SmartScreen („Windows hat den Computer geschützt“)** —
  erwartet, da dieser Build nicht code-signiert ist. Auf **Weitere
  Informationen** → **Trotzdem ausführen** klicken.
- **macOS Gatekeeper („kann nicht geöffnet werden, weil Apple die App
  nicht auf schädliche Software überprüfen kann“)** — dieser Build ist
  mit einer Developer-ID signiert und von Apple notariell beglaubigt,
  das sollte also nicht passieren. Passiert es doch, zuerst versuchen,
  das Quarantäne-Flag von der gesamten `.app` auf einmal zu entfernen:
  `xattr -cr gramps-connect-desktop.app` (im Terminal ausführen, im
  Ordner, in den entpackt wurde). Bitte zusätzlich melden — es bedeutet
  wahrscheinlich, dass das Notarisierungs-Ticket den Download/das
  Entpacken nicht wie erwartet überstanden hat, oder dass der Build
  nicht korrekt notariell beglaubigt wurde.
- **apt/dnf warnt, dass die `.deb`/`.rpm`-Datei nicht signiert ist, oder
  überspringt eine OpenPGP-Prüfung** — erwartet. Diese Pakete werden von
  der eigenen CI dieses Repositorys gebaut, nicht in einem signierten
  Distributions-Repository veröffentlicht, die Installation aus einer
  lokalen Datei sieht also immer so aus; es bedeutet nicht, dass etwas
  nicht stimmt.
- **`dnf: command not found` / `rpm: command not found`** — die eigene
  Distribution basiert auf Debian/Ubuntu (oder liefert `rpm` sonst
  nicht mit), das `.rpm`-Paket ist also der falsche Download.
  Stattdessen die `.deb`-Datei herunterladen und mit
  `sudo apt install ./gramps-connect-desktop_*_amd64.deb` installieren
  (siehe den `.deb`-Abschnitt oben).
- **Auf keiner Plattform erscheint ein Fenster oder Browser-Tab** — die
  App versucht immer, automatisch eines zu öffnen, sobald ihr Server
  läuft; scheitert das irgendwie, `http://127.0.0.1:5050` selbst öffnen
(oder den mit `--port` angegebenen Port).
  Läuft dort auch nichts, ist etwas vorher abgestürzt — die
  Terminal-Ausgabe prüfen (Windows: `gramps-connect-desktop.exe` aus
  einem `cmd`-/PowerShell-Fenster statt per Doppelklick starten, um sie
  zu sehen) auf eine Fehlermeldung, und in Betracht ziehen, mit dieser
  Ausgabe ein Issue zu eröffnen.
- **Die App startet nicht / Port bereits belegt** — pro Port kann nur
  eine Instanz laufen (`5050`, sofern nicht `--port` angegeben wurde).
  Jede andere laufende Kopie schließen, oder was auch immer sonst diesen
  Port belegt, und erneut versuchen, oder diese Instanz mit `--port` auf
  einem anderen Port starten.
- **Ein Browser-Tab öffnet sich statt eines nativen Fensters** — die App
  versucht immer zuerst ein natives Fenster und weicht automatisch aus,
  wenn das nicht geht: WebView2 unter Windows (auf Windows 10/11
  standardmäßig vorhanden) oder WKWebView unter macOS (immer vorhanden)
  konnte nicht erreicht werden, oder unter Linux sind GTK3 + WebKit2
  nicht systemweit installiert (`python3-gi`, `gir1.2-gtk-3.0` und
  `gir1.2-webkit2-4.1`, oder die Entsprechungen der eigenen Distribution
  installieren und neu starten, um stattdessen ein natives Fenster zu
  bekommen). Die App funktioniert so oder so vollständig im
  Browser-Tab — das betrifft nur die Darstellung, nicht die
  Funktionalität.
- **Von einem leeren Stammbaum neu anfangen** — den Ordner
  `.gramps-connect-desktop` im eigenen Home-Verzeichnis löschen, dann
  neu starten.
- **Auf der Suche nach einer echten Mehrbenutzer-Bereitstellung statt
  dieser lokalen Einzelbenutzer-Version?** Siehe
  [Bereitstellung](Deploying.de).

Siehe auch [FAQ](FAQ.de) für Fragen zur Datensicherheit und dazu, wie sich
gramps-connect-desktop mit Gramps Desktop und der
Server-Bereitstellung vergleicht.
