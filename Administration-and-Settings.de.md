<!-- translated-from-sha: df59a48ee375 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Administration-and-Settings) · [Español](Administration-and-Settings.es) · [Français](Administration-and-Settings.fr) · [Nederlands](Administration-and-Settings.nl) · [简体中文](Administration-and-Settings.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Verwaltung und Einstellungen

Diese Seite beschreibt deine Einstellungen, die Einstellungen, die der
Eigentümer eines Stammbaums verwaltet, Sicherungen, die Schlüssel, mit
denen andere Programme deinen Stammbaum öffnen, und was im Menü **Hilfe**
steht.

## Verwaltung (Eigentümer eines Stammbaums) <a id="administration-tree-owners"></a>

Der Eigentümer eines Stammbaums bekommt im Benutzermenü den Dialog
**Verwaltung**.

### Mein Stammbaum <a id="my-tree"></a>

Der Reiter **Mein Stammbaum** zeigt den Namen des Stammbaums und seine
Belegung im Vergleich zu eingerichteten Obergrenzen für Personen und
Medien.

### Benutzer <a id="users"></a>

Der Reiter **Benutzer** verwaltet die Konten dieses Stammbaums.

### Einen Benutzer mit einer Person verknüpfen <a id="linking-a-user-to-a-person"></a>

**Bearbeiten** bei einem Benutzer auf dem Reiter **Benutzer** hat das
Feld **Person im Stammbaum**: Wähle die Person, die dieser Benutzer im
Stammbaum ist. Diese Person wird seine
[Hauptperson](Search-and-Filters.de#the-person-linked-to-your-account) auf
jedem Rechner und in jedem Browser, in dem er sich anmeldet. So beginnt
ein Verwandter, der neu im Stammbaum ist, bei sich selbst, ohne seinen
eigenen Eintrag suchen zu müssen. In seinem eigenen Browser kann er
trotzdem eine andere Hauptperson wählen.

**Entfernen** hebt die Verknüpfung auf. Nur Eigentümer können sie setzen
oder ändern; Benutzer können sich nicht selbst verknüpfen. Wird die
verknüpfte Person in Gramps Connect mit jemandem zusammengeführt, geht
die Verknüpfung auf die verbleibende Person über; wird sie gelöscht (oder
in Gramps Desktop zusammengeführt), entfällt die Verknüpfung.

Administratoren der Seite können die Benutzer des Stammbaums verknüpfen,
bei dem sie angemeldet sind. Das Verknüpfen braucht den Gramps Web API
Server 3.27 oder neuer; bei einem älteren Server fehlt das Feld.

### Einstellungen für den ganzen Server <a id="server-wide-settings"></a>

Einstellungen für den ganzen Server (E-Mail/SMTP, `BASE_URL`,
`FRONTEND_URL`) werden nicht in der App bearbeitet. Setze sie in den
Umgebungsvariablen oder der Konfigurationsdatei des Servers (siehe
[Installation](Installing.de) und [Bereitstellung](Deploying.de)).

gramps-web-api stellt in seiner Datenbank gespeicherte Einstellungen nach
und nach ein. Sind dort noch welche, listet **Hilfe →
Systeminformationen** sie mit einer Warnung auf.

## Einstellungen <a id="preferences"></a>

**Einstellungen** ist der erste Eintrag im Benutzermenü, für alle. Der
Dialog hat zwei Reiter. **Allgemein** enthält deine eigenen
Entscheidungen, nur für dich in diesem Browser. Der zweite Reiter ist
nach dem geöffneten Stammbaum benannt und enthält dessen gemeinsame
Einstellungen (siehe [Einstellungen des Stammbaums](#tree-preferences)).

Beide Reiter sehen gleich aus und funktionieren gleich. Ihre Teile stehen
links untereinander, und du siehst immer einen Teil. Auf **Allgemein**
sind das **Erscheinungsbild**, **Sprache**, **Benachrichtigungen** und
**Seitenleiste**. Als Letztes auf jedem Reiter steht unter einer Linie der
Teil, mit dem man Einstellungen auf einmal hinein- oder herausbringt:
**Import & Export** auf Allgemein, **Importieren** auf dem Reiter des
Stammbaums. Das Fenster bleibt gleich groß, egal auf welchem Reiter du
bist, und ein langer Teil lässt sich scrollen.

### Hell/Dunkel und Sprache <a id="lightdark-mode-and-language"></a>

Auf dem Reiter **Allgemein** wählt **Erscheinungsbild** zwischen
**Hell**, **Dunkel** und **Auto**, und **Sprache** wählt die Sprache, in
der Gramps Connect erscheint. **Auto**, die Voreinstellung, folgt der
Hell- oder Dunkel-Einstellung deines Rechners. Beides wirkt sofort, ohne
Speichern.

Das gilt nur für dich, in diesem Browser: Wer denselben Stammbaum
benutzt, behält seine eigenen Einstellungen.

### Bei einer Übersetzung helfen <a id="helping-with-a-translation"></a>

Wenn ein Wort in deiner Sprache falsch klingt oder noch auf Englisch
dasteht, kannst du es direkt in der App verbessern. Schalte auf dem Tab
**Allgemein** unter **Sprache** die Option **Beim Übersetzen helfen** ein
(dafür ist eine andere Sprache als Englisch nötig). Danach erscheint auf
jeder Seite in der Statusleiste unten im Fenster ein Schalter
**Übersetzen**. Ist ein Dialog geöffnet, schwebt derselbe Schalter
darüber, sodass du auch die Texte des Dialogs übersetzen kannst.

Solange **Übersetzen** eingeschaltet ist, öffnet ein Klick auf einen
beliebigen Text ein Fenster, statt das zu tun, was der Text sonst tut; der
Zeiger wird zur Erinnerung ein Fadenkreuz. Schalte es aus, um die App wie
gewohnt zu benutzen, und für den nächsten Text wieder ein. Ein Klick auf
eine Schaltfläche, die ein Menü oder eine Liste öffnet, könnte „diese
Schaltfläche übersetzen“ oder „öffnen“ bedeuten; deshalb hat ihr Fenster
eine Schaltfläche **Menü öffnen**: Drückst du sie, öffnet sich das Menü wie
gewohnt, und du kannst die Texte darin anklicken. Das Fenster zeigt das englische Original, woher die
aktuelle Übersetzung stammt (aus der App, aus Gramps, aus Gramps Web oder
noch keine) und ein Feld für deine Formulierung. **Speichern** verwendet
sie sofort, sodass du sie an Ort und Stelle siehst; **Zurücksetzen**
stellt die frühere Formulierung wieder her. Wörter, die aus Gramps selbst
stammen, verbesserst du am besten in den Übersetzungen von Gramps, was
allen hilft; das Fenster verlinkt dorthin, und du kannst trotzdem eine
andere Formulierung für diese App vorschlagen.

Manche Texte haben eine Lücke, die die App füllt, etwa mit einem Namen
oder einer Zahl. Das Feld zeigt sie mit der Lücke in geschweiften
Klammern: „Mit der Vorlage des Stammbaums geschrieben ({name}).“ Behalte
`{name}` in deiner Formulierung, wo immer es im Satz hingehört, dann passt
sie für jeden Namen. **Speichern** wartet, bis es da ist.

Deine Vorschläge bleiben in diesem Browser, und in deinem Stammbaum wird
nichts geändert. Unter **Sprache** in den Einstellungen listet eine Tabelle
jeden Vorschlag mit dem englischen Text, der bisherigen Übersetzung, deiner
Formulierung und dem Bildschirm auf, auf dem du ihn gespeichert hast,
jeweils mit **Zurücksetzen**. Der Name des Bildschirms steht auch in der
kopierten Text, als Hinweis für alle, die sie lesen, wenn ein
englisches Wort an verschiedenen Stellen unterschiedlich übersetzt werden
muss. **Meine Vorschläge kopieren** unter **Sprache** in
den Einstellungen legt sie als Text in die Zwischenablage, den du in ein
GitHub-Issue oder einen Beitrag im Gramps-Forum einfügst; dort wird jeder
Vorschlag geprüft, bevor er übernommen wird. Wenn du **Beim Übersetzen
helfen** ausschaltest, verschwindet der Schalter **Übersetzen**, deine
Vorschläge bleiben erhalten.

Deine Vorschläge werden anstelle des Wortlauts der App gezeigt, bis du sie
zurücksetzt. **Alle meine Vorschläge zurücksetzen** neben der Schaltfläche
zum Kopieren entfernt alle in der aktuellen Sprache auf einmal, etwa
nachdem eine neue Version eine vollständige Übersetzung gebracht hat. Wenn
du es dir anders überlegst, holt **Rückgängig machen** neben der Meldung
sie zurück; es ist da, bis du die Einstellungen schließt.

Bedeutet ein englisches Wort an verschiedenen Stellen Verschiedenes, zeigt
das Feld jede Bedeutung einzeln, mit einem kurzen Hinweis unter dem
Englischen, welche gemeint ist, sodass jede ihren eigenen Wortlaut haben
kann. **Meine Vorschläge kopieren** nimmt zu jedem die Sprache, diesen
Hinweis und die Seite mit, auf der du warst.

Name und Beschreibung eines Gramplets lassen sich genauso übersetzen:
Klicke darauf, während **Übersetzen** eingeschaltet ist. Diese Texte sind
nicht Teil der App (sie gehören zum Eintrag im Gramplet-Store). Dein
Wortlaut erscheint daher im Store und am Gramplet und kommt nach der
Prüfung deiner Vorschläge in diesen Eintrag, wo ihn alle bekommen. Eine
Übersetzung, die der Eintrag schon hat, geht einem Vorschlag vor, und ein
Gramplet, das du selbst umbenannt hast, behält deinen Namen.

Eine neue Version von Gramps Connect kümmert sich um deine Liste. Ein
Vorschlag, den die offizielle Übersetzung jetzt genau so sagt, wird
entfernt, da er übernommen wurde. Einer, dessen offizielle Formulierung
sich seit dem Speichern geändert hat, bleibt mit einem Hinweis in der
Tabelle stehen, der die neue Formulierung nennt, sodass du entscheiden
kannst, ob du deine behältst oder **Zurücksetzen** drückst. Dasselbe gilt
für einen Text, der seine Übersetzung verloren hat, was meist bedeutet,
dass der englische Text umformuliert wurde.

### Wie vollständig jede Sprache ist <a id="how-complete-each-language-is"></a>

Gramps Connect lässt sich in jeder Sprache anzeigen, die Gramps hat, aber
wie viel davon übersetzt ist, unterscheidet sich stark. Das Diagramm unten
zeigt für jede Sprache, wie viel von jedem Teil fertig ist:

- **App's own text** (eigener Text der App): alles, was Gramps Connect
  selbst sagt, von Schaltflächen bis zu Hilfetexten.
- **Gramps words** (Wörter von Gramps): die mit Gramps gemeinsamen Wörter,
  etwa Person, Geburt und Abbrechen. Diese kommen aus der Übersetzung von
  Gramps selbst, daher haben die meisten Sprachen sie schon. Um die Lücken
  zu füllen, hilf mit, Gramps auf
  [Weblate](https://hosted.weblate.org/projects/gramps-project/) zu
  übersetzen: Dann werden die Wörter in Gramps selbst ebenso besser wie
  hier.
- **Dates** (Daten): ob sich Daten in der Sprache eintippen und anzeigen
  lassen, wie in Gramps.
- **Story editor** (Geschichten-Editor): die Wörter des Editors für
  Geschichten.
- **Gramplet Store**: Name und Beschreibung jedes Gramplets im Store und
  seine Hilfeseite.
- **Wiki**: wie viel dieser Dokumentation sich in der Sprache auf dem
  heutigen Stand lesen lässt. Ein übersetzter Absatz zählt, solange sich
  der englische seit der Übersetzung nicht geändert hat; ein neuer oder
  umformulierter zählt noch nicht, eine Seite ohne Übersetzung ebenso
  wenig. Lange Seiten zählen mehr als kurze.

Was noch nicht übersetzt ist, erscheint auf Englisch. Eine Sprache, in der
erst wenig vom eigenen Text der App fertig ist, ist ein guter Anfang für
**Beim Übersetzen helfen**.

![Ein Diagramm mit einer Zeile für jede Sprache und einer Spalte für jeden Teil: Deutsch ist fast überall vollständig; Französisch und Spanisch haben alles außer etwa zwei Dritteln des Wikis; Niederländisch hat den Geschichten-Editor und etwa ein Drittel des Wikis; fast jede Sprache hat die meisten Wörter von Gramps und die Daten; der eigene Text der App ist auf Deutsch, Französisch, Spanisch, Polnisch, Italienisch, Niederländisch und brasilianischem Portugiesisch vollständig und in jeder anderen Sprache unter 5 %](images/translation-status.svg)

### Farben und Text <a id="colors-and-text"></a>

Gramps Connect verwendet einen einzigen Satz Farben, gleich in der App,
ihren Geschichten, dem Blog und dem Designsystem des Projekts, so
gewählt, dass Text im hellen wie im dunklen Modus lesbar bleibt.

- Im dunklen Modus verwenden Schaltflächen und die hervorgehobene Zeile
  ein helleres Blau, damit sie sich vom dunklen Hintergrund abheben.
- Nebentext wie Daten, Bildunterschriften und Hinweise ist dunkel genug
  (im dunklen Modus hell genug), um sich bequem lesen zu lassen, auch in
  Geschichten.
- Rote Schaltflächen wie Löschen verwenden ein tieferes Rot, damit ihr
  weißer Text gut lesbar ist. Farbige Schaltflächen und Abzeichen wählen
  schwarzen oder weißen Text passend zu ihrer Farbe.
- Jedes Blau in der App ist dasselbe Blau, und Überschriften verwenden
  dieselbe Schrift wie alles andere.

### Desktop-Benachrichtigungen <a id="desktop-notifications"></a>

Im Teil **Benachrichtigungen** des Reiters **Allgemein** zeigt
**Desktop-Benachrichtigungen** Hinweise zusätzlich zur Seite auch als
Benachrichtigungen deines Rechners. Dazu gehören eine neue Nachricht, eine
Einladung zu einer Diskussion oder ein fertiger Bericht, Export oder
Download.

Beim Einschalten fragt dein Browser zuerst um Erlaubnis. Es funktioniert
nur, solange Gramps Connect in einem Tab offen ist. Der Schalter war
früher im Benutzermenü.

Wenn Benachrichtigungen nicht funktionieren können, sagt der Schalter,
warum: Der Browser hat sie für diese Seite blockiert (erlaube sie in den
Website-Einstellungen des Browsers und schalte den Schalter dann wieder
ein), oder die Seite läuft nicht über eine sichere `https://`-Verbindung,
wo Browser sie gar nicht anbieten.

### Neuigkeiten zu Gramps Connect <a id="gramps-connect-news"></a>

**Nach Neuigkeiten zu Gramps Connect suchen** unter **Allgemein →
Benachrichtigungen** ist anfangs eingeschaltet. Einmal am Tag sieht
Gramps Connect auf den eigenen Seiten des Projekts nach und sagt dir, was
neu ist:

- Neue Beiträge im Blog von Gramps Connect, als Punkt am Menü **Hilfe**
  (siehe [Der Blog von Gramps Connect und die Touren](#the-gramps-connect-blog-and-tours)).
- Für Eigentümer und Administratoren, die Gramplets installieren können:
  neue Gramplets im Store und Updates für installierte (siehe
  [Von neuen Gramplets erfahren](Gramplets.de#hearing-about-new-gramplets)).

Ausschalten stoppt beide Prüfungen und blendet ihre Punkte und Zahlen
aus. Hattest du das ältere **Im Gramplet-Store nach Neuigkeiten suchen**
ausgeschaltet, ist auch dieser Schalter anfangs aus.

### Die Seitenleiste anordnen <a id="arranging-the-sidebar"></a>

Die Liste unter **Allgemein → Seitenleiste** legt die Reihenfolge der
Symbole am linken Fensterrand fest. Zieh ein Symbol an seinem Griff, um
es zu verschieben, etwa um Geschichten, Artikel und Fallakten nach oben zu
holen, wenn du sie am häufigsten öffnest.

Entferne den Haken bei einem Symbol, das du nicht brauchst, um es aus der
Seitenleiste auszublenden. Ein ausgeblendeter Teil der App funktioniert
weiter: Links, Menüs und die Startseite führen weiterhin dorthin.
Jede Ansicht der Seitenleiste steht auch im Menü **Ansicht**, eine
ausgeblendete ist also nur einen Klick entfernt: Die gewohnten Listen von
Gramps (Personen, Familien, Ereignisse und die übrigen) stehen unter
**Ansicht → Listen**, und darunter folgen Ausgabe, Geschichten, Artikel
und die anderen Listen der App.
**Seitenleiste zurücksetzen** holt jedes Symbol zurück, in der üblichen
Reihenfolge.

Die Wahl gilt für dich, in diesem Browser, und ist für jeden geöffneten
Stammbaum gleich. Die Startseite bleibt immer oben in der Seitenleiste
und scrollt nicht mehr weg, wenn das Fenster für alle Symbole zu niedrig
ist.

### Deine Einstellungen exportieren, importieren und zurücksetzen <a id="exporting-importing-and-resetting-your-settings"></a>

**Allgemein → Import & Export** hat drei Schaltflächen.
**Einstellungen exportieren** speichert deine Einstellungen in diesem
Browser in eine `.json`-Datei. **Einstellungen importieren …** liest eine
solche Datei wieder ein, etwa um einen zweiten Rechner genauso
einzurichten. **Einstellungen zurücksetzen …** stellt alles so wieder
her, wie es beim ersten Öffnen von Gramps Connect war.

Die Datei umfasst Hell/Dunkel, Sprache, Benachrichtigungen,
Spaltenbreiten und Bereichsgrößen, wo die Karte und schwebende Fenster
waren, deine Seiten für die Externe Suche, Einstellungen für den Export
von Diagrammen, die Reihenfolge der Seitenleiste, welche Ansichten welches
Gramplet zeigen, deine Hauptperson, deine Hauptfamilie und einen nicht
abgeschickten Entwurf für einen Blogbeitrag. Nicht enthalten sind deine
Anmeldung, dein Verlauf unter Besucht und die Einstellungen des Stammbaums
auf den anderen Reitern, die auf dem Server liegen.

Importieren ergänzt, was du hast: Eine Einstellung, die nicht in der
Datei steht, bleibt, wie sie ist. Importieren und Zurücksetzen fragen
beide, bevor sie etwas ändern, und laden dann die Seite neu, damit jede
Einstellung wirkt; du bleibst angemeldet.

## Einstellungen des Stammbaums <a id="tree-preferences"></a>

Der nach deinem Stammbaum benannte Reiter der Einstellungen legt fest, wie
Daten, Namen, Orte und Fundstellen dieses Stammbaums geschrieben werden,
für alle, die ihn in Gramps Connect benutzen, und welche IDs neue
Datensätze bekommen. Alle können diese Einstellungen sehen, aber nur der
Eigentümer des Stammbaums (oder ein Administrator der Seite) kann sie
ändern; für alle anderen sind sie schreibgeschützt, und jeder Reiter sagt
das.

### Ein Reiter pro Teil <a id="one-tab-per-part"></a>

Links auf dem Reiter des Stammbaums steht ein Reiter für jeden Teil:
**Daten**, **Namen**, **Orte**, **Fundstellen**, **Lebende Personen** und
**Neue Datensätze**, dann **Importieren** für alle, die die Einstellungen
ändern dürfen. Dass der Reiter nach dem Stammbaum benannt ist, macht klar,
welchen Stammbaum du änderst, und hält diese Einstellungen von deinen
eigenen auf **Allgemein** getrennt, das keine Schaltfläche zum Speichern
hat, weil seine Entscheidungen sofort wirken.

Änderungen bleiben erhalten, wenn du den Reiter wechselst, auch zu
**Allgemein** und zurück. Ein Reiter mit ungespeicherten Änderungen zeigt
einen Punkt („Fundstellen •“), ebenso der Reiter des Stammbaums. Die
Speicherleiste unten auf jedem Reiter listet sie auf („Ungespeicherte
Änderungen: Daten, Fundstellen“), und ein einziges **Speichern** sichert
sie alle zusammen. Das Fenster bleibt gleich groß, egal auf welchem Reiter
du bist: Ein langer Reiter lässt sich scrollen, und die Speicherleiste
bleibt darunter sichtbar.

Wer die Einstellungen mit ungespeicherten Änderungen schließt, wird
vorher gefragt, mit den Namen der betroffenen Reiter, sodass man
zurückgehen und speichern kann. Diese Reiter standen früher in einer Reihe
neben **Allgemein**, und Speichern erschien auch auf **Allgemein**.

### Daten <a id="dates"></a>

Wähle ein Datumsformat. Daten folgen ihm überall in der App: in Tabellen,
Details, der Zeitleiste, Geschichten, Suchergebnissen und im Stammbaum-,
Fächer- und Familiendiagramm. Datumsfelder in Bearbeitungsdialogen zeigen
und akzeptieren dasselbe Format.

#### „Um“-Daten <a id="about-dates"></a>

**Reichweite von „um“-Daten** gibt an, wie viele Jahre zu beiden Seiten
ein Datum wie „um 1850“ (oder „geschätzt 1850“) gilt: standardmäßig 50,
wie in der entsprechenden Einstellung von Gramps Desktop („Date about
range“), also
1800 bis 1900. Der Regler **Jahre** der Ortshierarchie entscheidet damit,
welche Ortsnamen und übergeordneten Orte galten (siehe
[Orte, wie sie in einem Jahr waren](Data-Model-and-Editing.de#places-as-they-were-in-a-year)).
Ein Import aus Gramps Desktop übernimmt sie.

#### Daten in deiner eigenen Sprache <a id="dates-in-your-own-language"></a>

Daten werden in deiner Oberflächensprache geschrieben, so wie Gramps
Desktop sie in dieser Sprache schreibt: mit seinen Monatsnamen, seinen
Wörtern für „um“, „zwischen … und“ und ähnliches und seinen eigenen
Anordnungen (deutsch „12. März 1854“, französisch „12 mars 1854“, britisches
Englisch 12/3/1854). Datumsfelder akzeptieren auch Daten, die in dieser
Sprache eingetippt werden.

Die Liste der Datumsformate ist die eigene Gramps-Liste deiner Sprache,
mit einem Beispiel zu jedem, wie in den Einstellungen von Gramps
Desktop. Die meisten Formate gibt es in jeder Sprache („Tag Monat Jahr“
und ähnliche), und wer eines wählt, stellt es für alle ein, jeweils in
ihrer eigenen Sprache.

Ein Format, das nur deine Sprache hat (deutsch „Numerisch mit führenden
Nullen“, französisch „JJ/MM/AAAA“), gilt nur für Personen, die diese
Sprache verwenden. Alle anderen behalten das gemeinsame Format, das die
Einstellung darunter anzeigt.

#### Jede Sprache, in der Gramps Daten schreibt <a id="every-language-gramps-writes-dates-in"></a>

Das umfasst alle 43 Sprachen, in denen Gramps Daten schreibt, auch
solche, deren Monatsnamen ihre Form mit den umgebenden Wörtern ändern.
Russisch schreibt „март 1789“, aber „до 4 марта 1789“, und Tschechisch,
Finnisch, Kroatisch, Slowakisch, Slowenisch und Ukrainisch funktionieren
genauso.

Wo Gramps Desktop selbst ein Datum schreibt, das es nicht wieder lesen
kann, oder an einem scheitert, schreibt Gramps Connect es stattdessen
richtig. Nur deine eigene Sprache wird heruntergeladen, wenn du sie zum
ersten Mal brauchst.

#### Mondkalender <a id="lunar-calendars"></a>

Daten im chinesischen, koreanischen und vietnamesischen Mondkalender (neu
in Gramps 6.2) werden ebenfalls gezeigt und gelesen, auf traditionelle
Weise auf Chinesisch, Koreanisch und Vietnamesisch geschrieben
(„2024年正月1日“, „2024년 정월 1일“, „Năm 2024 Tháng Giêng Ngày 1“, mit
闰/윤 für einen Schaltmonat).

Läuft auf dem Server Gramps 6.2 oder neuer, bietet der vollständige
Editor eines Datums diese Kalender an, mit einem Schalter **Schaltmonat**
neben dem Monat. Ein älterer Server kann sie weder formatieren noch
sortieren, also werden sie dort nur für ein Datum angeboten, das schon
einen davon verwendet.

### Namen <a id="names"></a>

Wähle ein Namensformat: die üblichen von Gramps und alle im Stammbaum
gespeicherten eigenen Formate. Voreingestellt ist „Nachname, Vorname
Suffix“, wie in Gramps Desktop.

Namen folgen dem Format überall, wo sie aufgelistet werden: in der Spalte
Name der Personenliste, bei Vater und Mutter einer Familie, in Details,
Auswahllisten, auf der Startseite, in Suchergebnissen und beim Thema von
Karte und Zeitleiste. Die Namen folgen genau den Regeln von Gramps Desktop,
einschließlich des Weglassens eines Kommas oder von Klammern neben einem
fehlenden Teil.

Einiges behält seine eigene Anordnung:

- Stammbaum-, Fächer- und Familiendiagramm und der Text von Geschichten
  behalten die Anordnung mit dem Vornamen zuerst.
- Die Eltern, Ehepartner und Ereignisteilnehmer einer Familie in
  Suchergebnissen und in der Karte Änderungsprotokoll der Startseite (und
  unter Ansicht > Änderungsprotokoll) verwenden das eigene Namensformat
  des Servers, da die Suche des Servers nicht nach einem anderen gefragt
  werden kann. Lesezeichen und Besucht folgen deinem. Die Personen selbst
  folgen weiterhin deinem Format.

### Personen nach dem Namensformat sortieren <a id="sorting-people-by-the-name-format"></a>

Auch die Personenliste sortiert nach dem Namensformat, wie Gramps
Desktop. Mit „Nachname, Vorname Suffix“ sortiert sie nach Nachname, dann
Vorname. Mit „Vorname“ oder „Vorname Nachname Suffix“ sortiert sie nach
Vorname, dann Nachname. Ein Klick auf den Kopf der Spalte Name kehrt
dieselbe Reihenfolge um. Personenauswahlen in Bearbeitungsdialogen
listen Personen in derselben Reihenfolge.

Die Sortierung folgt den Namensteilen in der Reihenfolge, in der das
Format sie schreibt. Nachname und Vorname entscheiden. Andere Teile
(Suffix, Titel, Spitzname) zählen nur, wenn ein eigenes Format mit einem
davon beginnt; ein Format mit dem Spitznamen zuerst sortiert etwa nach
Spitzname. Das Sortieren nach diesen anderen Teilen ist in einem großen
Stammbaum langsamer.

Eine Änderung des Formats in den Einstellungen sortiert die Liste sofort
neu, außer du hast zum Sortieren auf eine andere Spalte geklickt.

### Das eigene Anzeigeformat eines Namens <a id="a-names-own-display-format"></a>

Ein einzelner Name kann das Namensformat des Stammbaums übersteuern.
Öffne im Namenseditor einer Person **Anzeige & Nachnamensgruppe** und
wähle **Anzeigen als**. Wähle etwa „Vorname Nachname Suffix“ für eine
Person, deren Name mit dem Nachnamen zuerst seltsam klingt. „Standard“
bedeutet das Format des Stammbaums, und die Liste bietet auch die eigenen
Formate des Stammbaums an. Der Abschnitt öffnet sich von selbst, wenn der
Name schon ein eigenes Format oder eine Nachnamensgruppe hat.

Wie in Gramps Desktop erscheint dieser Name dann überall in seinem
eigenen Format, wo sonst das Format des Stammbaums gälte: in Listen,
Auswahlen, Details, auf der Startseite und beim Thema von Karte und
Zeitleiste. Ein Format, das es nicht mehr gibt, oder ein eigenes Format,
das in Gramps Desktop abgeschaltet wurde, fällt auf das Format des
Stammbaums zurück.

Namen, die der Server formatiert, beachten das eigene Format eines Namens
nicht: die Eltern und Ehepartner einer Person in den Detailbereichen sowie
die oben genannten Suchergebnisse und Einträge im Änderungsprotokoll.

Der Namenseditor hat kein **Sortieren als**: Hier sortieren alle nach dem
Namensformat des Stammbaums. Ein in Gramps Desktop gesetztes Sortieren
als bleibt beim Speichern unverändert.

### Nachnamensgruppen <a id="surname-groups"></a>

Schreibvarianten eines Familiennamens lassen sich zusammenfassen, wie in
Gramps Desktop: etwa Maier und Meyer gruppiert als Meier. Eine Suche nach
„Meier“ in der Personenliste findet dann auch die Maiers und Meyers. Eine
Suche nach „Maier“ findet weiterhin nur die Maiers.

Um einen Namen zu gruppieren, öffne seinen Namenseditor, klappe
**Anzeige & Nachnamensgruppe** auf und tippe die Gruppe in **Gruppieren
als**. Bearbeiter (und höher) bekommen außerdem **Alle mit dem Namen
Maier als Meier gruppieren**, das jeden Maier im Stammbaum auf einmal
gruppiert. Ein Nachname, der schon gruppiert ist, sagt das unter dem Feld,
mit einer Schaltfläche, um die Gruppierung aufzuheben.

Alle zu gruppieren oder die Gruppierung aufzuheben geschieht, wenn du die
Person speicherst. Bis dahin zeigt der Namenseditor, was sich ändern wird,
mit einer Schaltfläche **Rückgängig machen**, und Abbrechen der Bearbeitung
verwirft es. (Gramps Desktop wendet es an, sobald sich der Namenseditor
schließt.) Einmal gespeichert, steht es nicht im Änderungsverlauf und
lässt sich dort also nicht rückgängig machen.

Die Details einer Person zeigen **Gruppiert als**, wenn ihr Name eine
andere Gruppe als den eigenen Nachnamen hat.

Gruppen, die jemand anderes anlegt, während du die App offen hast,
erreichen dich, wenn du zum Tab zurückkehrst oder einen Namenseditor
öffnest. Gruppen, die an einem einzelnen Namen gesetzt sind, bleiben von
selbst aktuell.

Personenauswahlen in Bearbeitungsdialogen (etwa bei der Wahl eines
Ehepartners) folgen Gruppen genauso wie die Personenliste. Eine Suche,
die eingetippt wurde, bevor die App die Gruppen fertig nachgeschlagen
hat, aktualisiert sich, sobald sie da sind.

### Namensteile in den Details einer Person <a id="name-parts-in-a-persons-details"></a>

Die Details einer Person listen die Teile ihres Namens auf, die das
Namensformat weglässt: **Titel**, **Suffix**, **Rufname**, **Spitzname**
und **Familien-Spitzname**. Mit dem Standardformat („Nachname, Vorname
Suffix“) erscheint ein Spitzname oder Rufname hier, statt zu
verschwinden.

Ein Teil, den das Format schon zeigt, wird nicht wiederholt. Ein Suffix
erscheint hier zum Beispiel nur, wenn der Name in einem Format ohne
Suffix gezeigt wird, etwa „Vorname“.

Auch der Typ des Namens erscheint, wenn er kein Geburtsname ist (z. B.
„Ehename“), und ebenso das Datum des Namens, wenn er eines hat.

### Orte <a id="places"></a>

Auch die Ortsformate von Gramps gibt es hier:

- automatische Ortstitel an oder aus,
- welches Format verwendet wird,
- eine erweiterbare Liste von Formaten. Jedes wählt, welche Ebenen der
  Ortshierarchie gezeigt werden, eine Sprache, wie sich eine Hausnummer
  mit ihrer Straße verbindet und ob die Reihenfolge umgekehrt wird, mit
  einem Beispiel zu jedem an einem Ort aus deinem Stammbaum.

Ortstitel folgen dem Format in der Ereignistabelle, in Details, auf der
Karte, der Zeitleiste, in Geschichten und Suchergebnissen. Die Ausnahme
ist die Ortstabelle: Sie zeigt den gespeicherten Titel jedes Ortes, den
Text, den ihr Suchfeld durchsucht (siehe
[Ortstitel, die man durchsuchen kann](Data-Model-and-Editing.de#place-titles-you-can-search)).
Der Ort eines Ereignisses wird so benannt, wie er zum Datum des Ereignisses
hieß, mit den datierten Ortsnamen und übergeordneten Orten von Gramps.

Die Ortstabelle sortiert nach dem eigenen Namen jedes Ortes, dann nach
seinem gespeicherten Titel, sodass sie zu automatischen Titeln passt, die
mit dem Namen des Ortes beginnen, wie beim üblichen Format „Vollständig“.

Wenn Orte zum ersten Mal mit automatischen Titeln gezeigt werden, lädt
Gramps Connect die Ortsliste noch einmal herunter, um die zusätzlichen
Angaben zu holen, die es braucht.

### Berichte und Exporte <a id="reports-and-exports"></a>

Neue Berichte beginnen mit denselben Datums- und Namensformaten. Exporte
und das Ortsformat eines Berichts behalten die eigenen Gramps-Einstellungen
des Servers.

### Gramps-IDs für neue Datensätze <a id="gramps-ids-for-new-records"></a>

Lege unter **Neue Datensätze** das Format der Gramps-ID für jede Art von
Datensatz fest, wie das eigene `I%04d` von Gramps (I0001, I0002, …).
**Standard-IDs von Gramps verwenden** füllt alle neun aus.

Gramps Connect gibt einem neuen Datensatz die nächste Nummer nach der
höchsten schon verwendeten. Anders als Gramps Desktop füllt es keine
Lücken. Nimmt jemand anderes im selben Moment dieselbe ID, versucht es
einfach noch einmal. Ein leer gelassener Typ bekommt vom Server die
üblichen Gramps-IDs (I0001, F0001, …).

Diese Formate gelten für in Gramps Connect angelegte Datensätze, nicht für
importierte Dateien. Importe behalten die IDs der Datei (aus @I12@ in
einer GEDCOM-Datei wird I0012), und nur eine schon vergebene ID wird neu
nummeriert.

### Altersgrenze für Lebende <a id="living-age-limit"></a>

Unter **Lebende Personen** gibt die **Altersgrenze für Lebende**
(standardmäßig 110, wie in Gramps) an, wie lange nach ihrer Geburt jemand
ohne verzeichneten Tod noch als lebend gilt. Die Jahrestage auf der
Startseite verwenden sie für **Nur Lebende**. Es ist dieselbe
Einstellung wie „Höchstalter wahrscheinlich lebend“ in Gramps Desktop und
wird von dort mit importiert (siehe unten).

### Fundstellenvorlagen <a id="citation-templates"></a>

Der Reiter **Fundstellen** enthält der Reihe nach:

- **Standard-Anzeigevorlage**: wie Fundstellen oben in jeder Fundstelle
  und Quelle ausgeschrieben werden, wenn eine nicht nach einer anderen
  verlangt: **Alt** (die eigene von Gramps, voreingestellt),
  **Erweitert**, eine eigene des Stammbaums oder eine, die mit Gramps
  Connect kommt (Find a Grave, FamilySearch und allgemeine für
  Online-Einträge, Archive, Bücher, Zeitungen und Grabsteine). Unter der
  Auswahl stehen eine Beschreibung der gewählten und einige Fundstellen
  des Stammbaums, damit ausgeschrieben.
- **Fundstellen-Elemente**: die Namen, mit denen Vorlagen geschrieben
  werden und in die eingefügte Fundstellen zerlegt werden.
- **Vorlagen**: jede Vorlage mit ihren zwei Zeilen, die voreingestellte
  mit **Standard** markiert, und **Neue Vorlage**.
- **Eingefügte Fundstellen erkennen**: wie sicher eine Übereinstimmung
  sein muss, bevor eine eingefügte Fundstelle ohne Nachfrage zerlegt
  wird.

Wie Vorlagen, Elemente und das Einfügen funktionieren, steht auf der
Seite [Fundstellen](Citations.de).

### Einstellungen aus Gramps Desktop importieren <a id="importing-settings-from-gramps-desktop"></a>

Der Reiter **Importieren** der Einstellungen des Stammbaums kopiert über
**Aus Gramps (Desktop) importieren …** dieselben Einstellungen,
einschließlich ID-Formaten, Altersgrenze für Lebende, Reichweite von
„um“-Daten und Fundstellenformat, aus Gramps auf deinem Rechner:

1. Wähle seine `gramps.ini` (Linux und macOS: `~/.config/gramps/gramps60/`;
   Windows: `%APPDATA%\gramps\gramps60\`).
2. Hast du eigene Ortsformate angelegt, füge `place_formats.xml` aus dem
   Ordner darüber hinzu.
3. Wähle die Sprache, in der dein Gramps Desktop läuft, da Gramps seine
   Datumsformate in jeder Sprache anders nummeriert.

Eine Vorschau listet jede gefundene Einstellung auf, was sie würde und
was sie jetzt ist. Einstellungen, die du in Gramps Desktop nie geändert
hast, sind als „Gramps-Standard“ markiert und nicht angehakt. Nichts wird
gespeichert, bevor du Speichern drückst: Nach dem Import sind die
geänderten Reiter mit einem Punkt markiert, und der erste davon öffnet
sich, damit du sie vor dem Speichern prüfen kannst.

## Dein Profil <a id="your-profile"></a>

**Benutzermenü → Profil** zeigt deinen Namen und deine E-Mail-Adresse und
lässt dich dein Passwort ändern.

### Dein Passwort ändern <a id="changing-your-password"></a>

Gib dein aktuelles Passwort einmal und das neue zweimal ein. Ab Gramps Web
API 3.25.0 meldet eine Passwortänderung dich überall sonst ab, wo du
angemeldet bist (andere Browser, andere Geräte, andere Fenster der App),
aber dieses Fenster bleibt angemeldet. Auf älteren Servern laufen deine
anderen Sitzungen weiter.

## API-Schlüssel <a id="api-keys"></a>

**Benutzermenü → API-Schlüssel …** listet die Schlüssel auf, mit denen
Gramps auf deinem Rechner oder ein anderes Programm deinen Stammbaum
öffnen kann, mit dem Zeitpunkt, wann jeder angelegt und zuletzt benutzt
wurde.

### Einen Schlüssel anlegen <a id="creating-a-key"></a>

Lege einen mit einem Namen wie „Gramps auf meinem Laptop“ an, kopiere ihn
einmal und füge ihn dort ein, wo das Programm nach einem Gramps Web API
Schlüssel fragt (`GRAMPS_WEB_API_KEY`). Ein Schlüssel kann den Stammbaum
lesen und bearbeiten, aber nicht dein Konto ändern.

### Einen Schlüssel entfernen <a id="removing-a-key"></a>

Einen Schlüssel zu entfernen sperrt nur dieses Programm oder diesen
Rechner aus, etwa einen verlorenen Laptop. Schlüssel, die Gramps Web Sync
für sich selbst anlegt, erscheinen hier ebenfalls.

### Ältere Server <a id="older-servers"></a>

Auf einem Server älter als gramps-web-api 3.23.0 bietet der Dialog
stattdessen an, den Schlüssel deiner aktuellen Sitzung zu kopieren. Dieser
Schlüssel hat vollen Zugriff, läuft nie ab und lässt sich später nicht
entfernen; auf diesen Servern beendet ihn nicht einmal eine
Passwortänderung.

## Sicherungen <a id="backups"></a>

### Sicherung erstellen <a id="make-backup"></a>

**Stammbäume → Sicherung erstellen …** speichert den ganzen Stammbaum als
Gramps-XML-Datei (`.gramps`), einschließlich vertraulicher Datensätze und
lebender Personen, egal, wie der Exportdialog zuletzt eingestellt war. Es
ist die Datei, die **Aus Sicherung wiederherstellen** liest, und Gramps
Desktop kann sie ebenfalls importieren. Wie jeder Export erscheint die
fertige Datei unter Ausgabe, wo du sie herunterladen kannst.

### Was eine Sicherungsdatei weglässt <a id="what-a-backup-file-leaves-out"></a>

Eine `.gramps`-Datei enthält die Datensätze des Stammbaums, aber nicht
alles drumherum. Der Dialog Sicherung erstellen listet auf, was fehlt,
mit einer Schaltfläche zum Herunterladen für jeden Teil, der sich
herunterladen lässt:

- **Mediendateien**: Fotos und Dokumente und außerdem der Inhalt von
  gespeicherten Filtern, eigenen Regeln, Gramplets und
  Kartenüberlagerungen, die als Mediendateien gespeichert sind.
  **Medien herunterladen** speichert sie alle als eine `.zip`-Datei.
- **Einstellungen in diesem Browser**: Anordnung, Spaltenbreiten,
  Fensterpositionen, Suchseiten und Entwürfe. **Einstellungen
  exportieren** speichert dieselbe Datei wie Einstellungen → Allgemein →
  Import & Export (siehe
  [Deine Einstellungen exportieren, importieren und zurücksetzen](#exporting-importing-and-resetting-your-settings)).
- **Die Einstellungen des Stammbaums** (Datums- und Ortsformate,
  Fundstellenvorlagen) und **Benutzerkonten** liegen auf dem Server und
  sind in keinem Download enthalten.

### Aus Sicherung wiederherstellen <a id="restore-from-backup"></a>

**Stammbäume → Aus Sicherung wiederherstellen …** setzt den ganzen
Stammbaum auf den Stand einer `.gramps`-Sicherungsdatei zurück:
Datensätze, die nicht in der Datei stehen, werden gelöscht, und der Rest
wird überschrieben. Bevor sich etwas ändert, zeigt es eine Vorschau
dessen, was hinzugefügt, überschrieben und gelöscht würde, und es lässt
sich nicht rückgängig machen. Mediendateien kommen getrennt zurück, mit
**Stammbäume → Importieren → Medien …** und der `.zip`-Datei aus Medien
herunterladen.

### Gramps Connect Desktop sichern <a id="backing-up-gramps-connect-desktop"></a>

Bei Gramps Connect Desktop liegt alles, was die App auf deinem Rechner
speichert, im Ordner `~/.gramps-connect-desktop`: die Stammbäume, Medien,
Benutzerkonten und die Einstellungen jedes Stammbaums. Diesen Ordner bei
geschlossener App zu kopieren ist die vollständigste Sicherung, und ihn
zurückzukopieren stellt alles wieder her.

Die Einstellungen in deinem Browser liegen vielleicht nicht in diesem
Ordner (unter Linux öffnet sich die App in deinem normalen Browser, der
sie in seinem eigenen Profil speichert), also verwende auch
**Einstellungen exportieren**. Zusammen decken der Ordner und die
Einstellungsdatei ab, was Nutzer von Gramps Desktop als ihre Datenbank,
`custom_filters.xml` und `.ini`-Dateien sichern.

## Den lokalen Zwischenspeicher aktualisieren <a id="updating-the-local-cache"></a>

Gramps Connect hält eine Kopie deines Stammbaums im Browser, damit Listen
schnell öffnen, und gleicht sie bei jedem Öffnen einer Liste mit dem
Server ab. Sieht eine Liste trotzdem veraltet aus, etwa nachdem der
Stammbaum auf dem Server ersetzt oder verschoben wurde, wirft **Werkzeuge >
Lokalen Zwischenspeicher aktualisieren …** die Kopie dieses Browsers weg
und lädt den Stammbaum neu herunter.

Auf dem Server ändert sich nichts, also kann es jeder verwenden, egal mit
welcher Rolle. Bei einem großen Stammbaum dauert der Download eine Weile,
und die Listen füllen sich, während er ankommt.

## Das Menü Hilfe <a id="the-help-menu"></a>

### Angaben zum Forscher <a id="researcher-information"></a>

**Hilfe → Forscher** zeigt die Kontaktangaben des Forschers des
Stammbaums (Name, Adresse, Telefon, E-Mail), die Angaben, die die Köpfe
von GEDCOM-Exporten üblicherweise tragen. Alle im Stammbaum können sie
ansehen; die Schaltfläche Bearbeiten erscheint nur für den Eigentümer des
Stammbaums.

### Systeminformationen für Fehlerberichte <a id="system-information-for-bug-reports"></a>

**Hilfe → Systeminformationen** zeigt die Versionen von allem Beteiligten
(Gramps, Gramps Web API, Gramps Connect, Gramps Object Query Language)
und die Serverfunktionen, die beeinflussen, was du siehst, etwa ob E-Mail
eingerichtet ist und welche Dateien Vorschaubilder bekommen. Eine
Schaltfläche Kopieren kopiert alles zum Einfügen in einen Fehlerbericht.

Ein Administrator der Seite oder der Eigentümer eines Servers mit nur
einem Stammbaum sieht außerdem einen Abschnitt Warnungen mit veralteten
Servereinstellungen und was stattdessen zu verwenden ist.

### Diskussionsforum <a id="discussion-forum"></a>

**Hilfe → Diskussionsforum** öffnet die Kategorie gramps-connect im
[Gramps-Forum auf Discourse](https://gramps.discourse.group/c/gramps-connect/35)
in einem neuen Browser-Tab. Dort kannst du Fragen stellen, Tipps teilen
oder ein Problem besprechen, bevor du einen Fehlerbericht schreibst.

### Der Blog von Gramps Connect und die Touren <a id="the-gramps-connect-blog-and-tours"></a>

**Hilfe → Gramps Connect-Blog & Touren** öffnet den
[Blog von Gramps Connect](https://dsblank.github.io/gramps-connect/blog/)
in einem neuen Browser-Tab. Dort erscheinen Neuigkeiten zu Releases und
Beschreibungen neuer Funktionen. Das ist der eigene Blog des Projekts,
nicht der Blog deines Stammbaums im Menü Ansicht.

Der Link **Tours** im Blog führt zu den
[Touren](https://dsblank.github.io/gramps-connect/tour/): gesprochene
Rundgänge (auf Englisch), die von selbst ablaufen, etwa ein Überblick
darüber, was Gramps Connect kann, und eine Tour durch deine ersten zehn
Minuten mit der Desktop-App. Jede Tour hat einen Link **All tours** zurück
zur Liste.

Erscheint ein neuer Beitrag, zeigt sich ein kleiner Punkt am Menü
**Hilfe**, und **Gramps Connect-Blog & Touren** zeigt, wie viele Beiträge
du noch nicht gesehen hast. Den Blog von dort zu öffnen lässt das
verschwinden. Gramps Connect sucht einmal am Tag nach neuen Beiträgen.
Beim ersten Mal merkt es sich nur die schon vorhandenen Beiträge, damit du
nicht von alten erfährst. Was du gesehen hast, merkt sich dieser Browser.

Um es abzuschalten, schalte **Nach Neuigkeiten zu Gramps Connect suchen**
unter **Einstellungen → Allgemein → Benachrichtigungen** aus (siehe
[Neuigkeiten zu Gramps Connect](#gramps-connect-news)).

### Dieses Wiki, in der App <a id="this-wiki-inside-the-app"></a>

**Hilfe → Dokumentation** öffnet die Seiten dieses Wikis in der App, mit
Navigation in der Seitenleiste, Links zwischen den Seiten und Bildern,
statt zu einem Browser-Tab zu wechseln. Ein Link **Auf GitHub öffnen**
führt weiterhin zur echten Wiki-Seite, für alle, die sie bearbeiten oder
kommentieren möchten. Der Link **Lies die Übersicht** unter Hilfe → Über
öffnet dieses Wiki direkt in einem neuen Tab.

### Gramps Connect unterstützen <a id="supporting-gramps-connect"></a>

**Hilfe → Über** endet mit einem Link zu den Möglichkeiten, die
Entwicklung von Gramps Connect zu unterstützen. Er öffnet
[Wie kann ich Gramps Connect unterstützen?](FAQ.de#how-can-i-support-gramps-connect)
in einem neuen Tab, der die aktuellen Möglichkeiten auflistet, sodass sie
sich ohne neue Version der App ändern können.

### Das Wiki durchsuchen <a id="searching-the-wiki"></a>

Das Suchfeld oben in der Seitenleiste der Dokumentation durchsucht jede
Seite dieses Wikis, in der Sprache, in der du es liest. Die Ergebnisse
zeigen Seite und Abschnitt mit hervorgehobenen Treffern; ein Klick auf
eines springt direkt zu diesem Abschnitt, wo die Treffer hervorgehoben
bleiben, bis du einem Link folgst oder zurückgehst. Die Suche ignoriert
Groß- und Kleinschreibung und Akzente, sodass „eintrage“ „Einträge“
findet, und chinesische, japanische und koreanische Wendungen werden so
gefunden, wie sie geschrieben sind. Esc leert das Feld.

### Übersetzte Seiten <a id="translated-pages"></a>

Hat eine Seite eine Übersetzung in der aktuellen Sprache der App, zeigt
die Dokumentation diese, und für noch nicht übersetzte Seiten Englisch.
Übersetzungen sind gewöhnliche Wiki-Seiten daneben, z. B. `Home.de.md`.
Die Seitenleiste wird genauso übersetzt.

Das Wiki hat Übersetzungen auf Deutsch, Französisch, Spanisch,
Niederländisch und vereinfachtem Chinesisch; weitere Sprachen sind
geplant.
