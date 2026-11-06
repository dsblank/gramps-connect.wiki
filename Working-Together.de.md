<!-- translated-from-sha: cfc4aa624cab -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Working-Together) · [Español](Working-Together.es) · [Français](Working-Together.fr) · [Nederlands](Working-Together.nl) · [简体中文](Working-Together.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Gemeinsam arbeiten

Gramps Connect ist darauf ausgelegt, dass mehrere Personen gleichzeitig am
selben Stammbaum arbeiten. Das meiste auf dieser Seite betrifft eine
geteilte, gehostete Instanz (siehe [Bereitstellung](Deploying.de)), bei der
sich eine ganze Familie in einen Stammbaum einloggt. Bearbeitungsverlauf
und geteilte Ergebnisse sind auch in der eigenständigen Version nützlich.

## Die Änderungen der anderen sehen <a id="seeing-each-others-changes"></a>

### Änderungen erscheinen, während sie passieren <a id="changes-appear-as-they-happen"></a>

Wenn jemand anderes ein Datum korrigiert oder eine Person hinzufügt,
aktualisiert sich der eigene Bildschirm von selbst. Kein Neuladen nötig,
und keine Gefahr, mit einer bereits veralteten Kopie des Stammbaums zu
arbeiten. Siehe [Architektur](Architecture.de#live-sync) dafür, wie das
technisch funktioniert.

### Wer gerade arbeitet <a id="whos-working-right-now"></a>

Wer in den letzten Minuten etwas geändert hat, erscheint als Avatar neben
dem Benutzermenü, sodass Sie sehen, wer sonst noch gerade aktiv am
Stammbaum arbeitet.

![Jemand anderes versieht George VI mit einem Etikett, während Sie ihn ansehen: das Etikett erscheint ohne Neuladen auf Ihrem Bildschirm, und der Avatar dieser Person erscheint neben dem Benutzermenü](images/working-together.gif)

## Der Blick zurück: Bearbeitungsverlauf <a id="looking-back-edit-history"></a>

Jeder Datensatz hat eine Verlauf-Schaltfläche. Sie öffnet ein Protokoll der
eigenen Änderungen dieses Datensatzes (wer, wann,
hinzugefügt/geändert/gelöscht), neueste zuerst. Ein Klick auf einen Eintrag
zeigt einen feldweisen Vorher/Nachher-Vergleich.

Live-Änderungen zeigen Bearbeitungen, während sie passieren; der Verlauf
erlaubt den Blick zurück. Siehe
[Datenmodell und Bearbeitung](Data-Model-and-Editing.de#viewing-edit-history)
für mehr.

## Diskussionen und Nachrichten <a id="discussions-and-messages"></a>

Einen bestimmten Datensatz mit einem Klick diskutieren und beim
Durchstöbern in einem schwebenden Fenster weiterchatten. Es übernimmt nie
die gerade angezeigte Seite.

Sie können auch die Diskussionen-Ansicht öffnen und von Grund auf eine neue
Diskussion beginnen, verknüpft mit allen Personen, Quellen, Fundstellen und
Aufbewahrungsorten, die eine Forschungsfrage betrifft. So kann eine
Diskussion zu einem echten Sammelpunkt für eine Forschungslinie werden,
nicht nur zu einem Kommentarthread.

Direktnachrichten funktionieren genauso, nur ohne Verknüpfung zu etwas.
Siehe [Nachrichten](Messaging.de) für Details.

## Geteilte Berichte und Exporte <a id="shared-reports-and-exports"></a>

Wenn jemand einen Bericht erstellt oder den Stammbaum exportiert, erscheint
die fertige Datei dort, wo alle sie finden und herunterladen können, nicht
nur im eigenen Ordner.

### Eine Datei herunterladen <a id="downloading-a-file"></a>

Ein Klick auf Herunterladen bestätigt per In-App-Hinweis, sobald das
Speichern an Browser bzw. Betriebssystem übergeben wurde. Das hilft am
Desktop, wo der dadurch geöffnete native Speichern-Dialog leicht übersehen
wird.

### Die Datei im Stammbaum behalten <a id="keeping-the-file-in-the-tree"></a>

Nach dem Herunterladen fragt Gramps Connect, ob die erzeugte Datei als
Medienobjekt im Stammbaum behalten werden soll (grünes **Speichern**) oder
nicht (schlichtes **Nicht speichern**). Speichern, oder den Dialog einfach
zu schließen, ist die sichere Standardwahl. So oder so ist die Datei nur
eine schnelle Neuerzeugung entfernt, die Entscheidung ist also nicht
wichtig.

### Ansehen statt herunterladen <a id="viewing-instead-of-downloading"></a>

Die meisten erzeugten Dateien lassen sich, wie jedes andere Medienobjekt,
per Ansehen-Schaltfläche im Browser ansehen. Siehe
[Datenmodell und Bearbeitung](Data-Model-and-Editing.de#whats-partially-editable-by-type)
für die unterstützten Formate.

### Gäste und Mitglieder bekommen die Datei direkt <a id="guests-and-members-get-the-file-directly"></a>

Eine fertige Datei im Stammbaum zu speichern heißt, einen Datensatz
hinzuzufügen, was Gäste und Mitglieder nicht dürfen. Wenn einer von ihnen
einen Bericht oder Export ausführt, landet die Datei stattdessen direkt in
seinen Downloads, und der Dialog sagt das vor dem Start. Der Bericht eines
Gastes lässt private Datensätze weg, wie es der Server für jeden tut, der
sie nicht sehen darf.

Wie eine gespeicherte Datei übersteht der Download den Wechsel auf eine
andere Seite oder das Schließen des Tabs. Schließt sich der Tab, bevor die
Datei fertig ist, wird sie heruntergeladen, wenn diese Person Gramps
Connect das nächste Mal öffnet, innerhalb eines Tages.

### Exporte, die etwas weglassen mussten <a id="exports-that-had-to-leave-something-out"></a>

Manche Exporte können nicht alles aus dem Stammbaum aufnehmen. Der
GEDCOM-7-Export meldet zum Beispiel Daten, für die GEDCOM 7 keinen Platz
hat. Dann sagt das ein gelber Hinweis „Export bereit“, und die vollständige
Liste wird der exportierten Datei als Notiz angehängt, sodass jeder, der
sie in der Ausgabe-Ansicht öffnet, sieht, was fehlt. Nicht speichern
entfernt diese Notiz zusammen mit der Datei. Das braucht gramps-web-api ab
v3.23.0. Bei einer Datei, die direkt in den Downloads landet (siehe
oben), listet stattdessen der Hinweis auf, was weggelassen wurde.

## Wissen, wo man ist <a id="knowing-where-you-are"></a>

### In welchem Stammbaum Sie sind <a id="which-tree-youre-in"></a>

Die Kopfzeile nennt den aktiven Stammbaum neben dem Gramps-Connect-Logo.
Wenn Sie bei mehr als einem Stammbaum angemeldet sind oder eine gehostete
Instanz mit anderen Familienstammbäumen teilen, ist immer klar, welcher
gerade angezeigt wird.

### Wenn die App aktualisiert wurde <a id="when-the-app-has-been-updated"></a>

Bei einer gehosteten Instanz kann ein länger geöffneter Tab einen älteren
Stand ausführen als den, den der Server inzwischen ausliefert. Gramps
Connect bemerkt das und zeigt eine schließbare Benachrichtigung „Update
verfügbar“ mit einer Neu-laden-Schaltfläche. Die Seite wird nie von selbst
neu geladen, da eventuell ungespeicherte Bearbeitungen offen sind.
