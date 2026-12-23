<!-- translated-from-sha: 00b3c5b1aa9b -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Working-Together) · [Español](Working-Together.es) · [Français](Working-Together.fr) · [Nederlands](Working-Together.nl) · [简体中文](Working-Together.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Gemeinsam arbeiten

Gramps Connect ist dafür gebaut, dass mehrere Personen gleichzeitig am
selben Stammbaum arbeiten. Das meiste auf dieser Seite betrifft eine
geteilte, gehostete Instanz (siehe [Bereitstellung](Deploying.de)), bei der
sich eine ganze Familie in einen Stammbaum einloggt. Bearbeitungsverlauf
und geteilte Ergebnisse sind auch in der eigenständigen Version nützlich.

## Die Änderungen der anderen sehen <a id="seeing-each-others-changes"></a>

### Änderungen erscheinen, während sie passieren <a id="changes-appear-as-they-happen"></a>

Wenn jemand anderes ein Datum korrigiert oder eine Person hinzufügt,
aktualisiert sich dein Bildschirm von selbst. Du musst nichts neu laden und
arbeitest nie mit einer Kopie des Stammbaums, die längst veraltet ist. Wie
das technisch funktioniert, steht unter [Architektur](Architecture.de#live-sync).

### Wer gerade arbeitet <a id="whos-working-right-now"></a>

Wer in den letzten Minuten etwas geändert hat, erscheint als Avatar neben
dem Benutzermenü. So siehst du, wer sonst gerade mit dir am Stammbaum
arbeitet.

![Jemand anderes versieht Georg VI. mit einem Etikett, während du ihn ansiehst: Das Etikett erscheint ohne Neuladen auf deinem Bildschirm, und der Avatar der Person taucht neben dem Benutzermenü auf](images/working-together.gif)

## Der Blick zurück: Bearbeitungsverlauf <a id="looking-back-edit-history"></a>

Jeder Datensatz hat eine Schaltfläche **Verlauf**. Sie öffnet ein Protokoll
der Änderungen an genau diesem Datensatz (wer, wann, hinzugefügt,
geändert oder gelöscht), die neuesten zuerst. Ein Klick auf einen Eintrag
zeigt Feld für Feld den Zustand vorher und nachher.

Live-Änderungen zeigen dir Bearbeitungen, während sie passieren; der
Verlauf lässt dich später zurückblicken. Mehr dazu unter
[Datenmodell und Bearbeitung](Data-Model-and-Editing.de#viewing-edit-history).

## Diskussionen und Nachrichten <a id="discussions-and-messages"></a>

Besprich einen bestimmten Datensatz mit einem Klick und chatte in einem
schwebenden Fenster weiter, während du dich umsiehst. Es verdrängt nie die
Seite, auf der du gerade warst.

Du kannst auch die Ansicht **Diskussionen** öffnen und eine Diskussion von
Grund auf beginnen, verknüpft mit allen Personen, Quellen, Fundstellen und
Aufbewahrungsorten, um die sich eine Forschungsfrage dreht. Eine Diskussion
kann so zu einem echten Sammelpunkt für einen Forschungsstrang werden und
ist mehr als nur ein Kommentarfaden.

Nachrichten unter vier Augen funktionieren genauso, nur ohne Verknüpfung.
Einzelheiten unter [Nachrichten](Messaging.de).

## Geteilte Berichte und Exporte <a id="shared-reports-and-exports"></a>

Wenn jemand einen Bericht erstellt oder den Stammbaum exportiert, erscheint
die fertige Datei dort, wo alle sie finden und herunterladen können, und
nicht nur im eigenen Ordner dieser Person.

### Eine Datei herunterladen <a id="downloading-a-file"></a>

Nach einem Klick auf **Herunterladen** bestätigt eine kurze Meldung in der
App, dass das Speichern an den Browser oder das Betriebssystem übergeben
wurde. Das hilft vor allem in der Desktop-Version, wo man den
Speichern-Dialog des Systems leicht übersieht.

### Die Datei im Stammbaum behalten <a id="keeping-the-file-in-the-tree"></a>

Nach dem Herunterladen fragt Gramps Connect, ob die erzeugte Datei als
Medienobjekt im Stammbaum bleiben soll (grünes **Speichern**) oder nicht
(einfaches **Nicht speichern**). Speichern, oder den Dialog einfach zu
schließen, ist die sichere Voreinstellung. So oder so ist die Datei schnell
neu erzeugt, die Entscheidung ist also keine große Sache.

### Ein Ausgabe-Element später löschen <a id="deleting-an-output-item-later"></a>

Jedes Element der **Ausgabe** lässt sich jederzeit mit der Schaltfläche
**Löschen** oben in seinem Bereich löschen, derselben wie in jeder anderen
Ansicht. Vorher wird nachgefragt, und die Notiz eines Exports darüber, was
weggelassen wurde (siehe unten), wird mit gelöscht. Wie „Nicht speichern“
lässt sich das nicht rückgängig machen, aber die Datei kann jederzeit
erneut aus dem Stammbaum erzeugt werden.

### Ansehen statt herunterladen <a id="viewing-instead-of-downloading"></a>

Die meisten erzeugten Dateien lassen sich, wie jedes andere Medium, mit der
Schaltfläche **Anzeigen** im Browser ansehen. Welche Formate das sind, steht
unter
[Datenmodell und Bearbeitung](Data-Model-and-Editing.de#whats-partially-editable-by-type).

### Gäste und Mitglieder bekommen die Datei direkt <a id="guests-and-members-get-the-file-directly"></a>

Eine fertige Datei im Stammbaum zu speichern heißt, einen Datensatz
hinzuzufügen, und das dürfen Gäste und Mitglieder nicht. Wenn jemand von
ihnen einen Bericht oder Export erstellt, landet die Datei stattdessen
direkt bei den eigenen Downloads, und der Dialog sagt das schon vor dem
Start. Der Bericht eines Gastes lässt vertrauliche Datensätze weg, so wie
der Server es für alle tut, die sie nicht sehen dürfen.

Wie eine gespeicherte Datei übersteht auch der Download den Wechsel auf
eine andere Seite oder das Schließen des Tabs. Schließt sich der Tab, bevor
die Datei fertig ist, wird sie heruntergeladen, wenn diese Person Gramps
Connect das nächste Mal öffnet, innerhalb eines Tages.

### Exporte, die etwas weglassen mussten <a id="exports-that-had-to-leave-something-out"></a>

Manche Exporte können nicht alles aus dem Stammbaum aufnehmen. Der Export
nach GEDCOM 7 zum Beispiel meldet Daten, für die GEDCOM 7 keinen Platz hat.
In diesem Fall sagt eine gelbe Meldung „Export bereit“ das, und die
vollständige Liste hängt als Notiz an der exportierten Datei, sodass alle,
die sie in der Ansicht **Ausgabe** öffnen, sehen, was fehlt. Wer „Nicht
speichern“ wählt oder das Element später löscht, entfernt die Notiz
zusammen mit der Datei. Das braucht gramps-web-api v3.23.0 oder neuer. Bei
einer Datei, die direkt in den Downloads landet (siehe oben), führt
stattdessen die Meldung auf, was weggelassen wurde.

### Einen Teil des Stammbaums exportieren <a id="exporting-part-of-the-tree"></a>

**Stammbäume → Exportieren …** exportiert alle Personen im Stammbaum, außer
du wählst unter **Personen** etwas anderes:

- **Nachkommen**: eine Person und alle, die von ihr abstammen.
- **Nachkommen und ihre Ehepartner**: dasselbe, dazu die Ehepartner jedes
  Nachkommen.
- **Vorfahren**: eine Person und alle ihre Vorfahren.
- **Personen mit gemeinsamem Vorfahren**: alle, die mit einer Person über
  einen gemeinsamen Vorfahren verwandt sind.

Jede Auswahl geht von einer Person aus, die unter **Ausgehend von** steht,
und schließt sie mit ein. Zunächst ist das deine Hauptperson; **Ändern …**
wählt jemand anderen. Es sind dieselben Möglichkeiten, die der Export von
Gramps Desktop für die aktive Person bietet.

Eine davon zu wählen schaltet unter **Optionen** auch **Datensätze
ausschließen, auf die nichts verweist** ein, sodass die Datei die gewählten
Personen mit ihren Familien enthält und nur die Ereignisse, Orte, Quellen,
Notizen und Medien, auf die diese verweisen. Sonst würden trotzdem alle im
Stammbaum exportiert. Schalte es unter Optionen aus, wenn du alle willst.

## Wissen, wo du bist <a id="knowing-where-you-are"></a>

### Links aus Gramps Web <a id="links-made-for-gramps-web"></a>

Links, die für Gramps Web geschrieben wurden, etwa
`https://deine-seite/media/O0123` oder `/person/I0044`, funktionieren auch
hier. Gramps Connect öffnet den Datensatz mit dieser Gramps-ID, wenn nötig
nach der Anmeldung. Das gilt für Links, die du aus Gramps Web gespeichert
hast, und für Links, die andere Werkzeuge schreiben, etwa die „Gramps URL“,
die Bifrost an Paperless-Dokumente hängt.

Personen, Familien, Ereignisse, Orte, Quellen, Fundstellen,
Aufbewahrungsorte, Notizen und Medien funktionieren alle so. Hat der
Stammbaum keinen Datensatz mit dieser ID, sagt eine kurze Meldung das, und
du bleibst auf der Startseite.
