<!-- translated-from-sha: 4c5154d9ffa5 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Citations) · [Español](Citations.es) · [Français](Citations.fr) · [Nederlands](Citations.nl)*
<!-- wiki-i18n:available-in:end -->

# Fundstellen

Wie Gramps Connect eine Fundstelle als Text ausschreibt, wie aus einer von
einer Website kopierten Fundstelle eine Quelle und eine Fundstelle werden
und wie du eigene Vorlagen anlegst. Das eingekreiste (i) neben der
**Formatierten Fundstelle** einer Fundstelle oder Quelle öffnet diese
Seite.

Eine **Fundstellenvorlage** erledigt zwei Aufgaben. Sie *schreibt* eine
Fundstelle aus den Feldern der Quelle und der Fundstelle, und sie *liest*
eine von einer Website eingefügte Fundstelle zurück in diese Felder. Eine
Vorlage pro Website tut beides, wer also eine hinzufügt, bringt Gramps
Connect bei, die Fundstellen dieser Seite zu zeigen und zu erkennen.

## Was du siehst <a id="what-you-see"></a>

### Formatierte Fundstelle <a id="formatted-citation"></a>

Eine ausgewählte Fundstelle beginnt mit **Formatierte Fundstelle**: ihre
Quelle als Literaturangabe ausgeschrieben, mit Seite, Datum und
Vertrauen in der Zeile darunter, so wie Gramps die Endnoten eines
Berichts druckt:

```
Smith, John, "Parish Registers", London, 1890, (PR)
    p. 12 - 1 May 1890 [High]
```

Eine Quelle zeigt dieselbe erste Zeile als **Formatierte Quelle**.
**Kopieren** legt den Text in die Zwischenablage, bereit zum Einfügen in
eine Geschichte, eine Notiz oder eine E-Mail. Es kopiert formatierten und
einfachen Text zusammen: Eine Textverarbeitung oder ein E-Mail-Programm
behält Kursiv- und Fettschrift, überall sonst kommen die einfachen Wörter
an. Daten folgen dem Datumsformat des Stammbaums (Einstellungen >
**Daten**).

### Mit einer Vorlage geschrieben oder wie eingefügt <a id="written-with-a-template-or-as-pasted"></a>

Der Text einer Fundstelle entsteht auf eine von zwei Arten:

- **Mit einer Vorlage**: aus den Feldern der Quelle und der Fundstelle
  geschrieben. Er folgt jeder späteren Änderung dieser Felder.
- **Wie eingefügt**: der Text, aus dem die Fundstelle eingefügt wurde,
  genau so gezeigt, wie er war (siehe [Wie eingefügt](#as-pasted)).

Die erste der folgenden Regeln, die zutrifft, entscheidet:

1. Eine Wahl **nur für diese Fundstelle** (eine Vorlage oder Wie
   eingefügt).
2. Eine Vorlage, die für **diese Quelle** gewählt ist, und damit für alle
   ihre Fundstellen.
3. Eine Fundstelle mit eingefügtem Text, für die nichts gewählt ist, wird
   **wie eingefügt** gezeigt.
4. Die Vorlage, die in den Einstellungen für die **Art** der Quelle, die
   Medienart ihres Aufbewahrungsorts, festgelegt ist (siehe
   [Eine Vorlage für jede Art von Quelle](#a-template-for-each-kind-of-source)).
5. Die **Standard-Anzeigevorlage** des Stammbaums in den Einstellungen.

Eine kurze graue Zeile unter dem Text sagt immer, was gilt:

| Die Zeile sagt | Bedeutung |
|---|---|
| Wie eingefügt: genau so angezeigt, wie eingegeben, nur für diese Fundstelle. | die Fundstelle wird als ihr eingefügter Text gezeigt |
| Mit der Vorlage des Stammbaums geschrieben (Alt). | für sie und ihre Quelle wurde nichts gewählt |
| Mit der Vorlage Find a Grave geschrieben, festgelegt für diese Quelle. | ihre Quelle hat eine Vorlage gewählt |
| Mit der Vorlage Zeitung geschrieben, festgelegt für Quellen der Medienart Zeitung. | nichts wurde gewählt, und der Stammbaum legt für die Art ihrer Quelle eine Vorlage fest |
| Mit der Vorlage Find a Grave geschrieben, festgelegt nur für diese Fundstelle. | diese Fundstelle hat eine eigene gewählt |
| Für diese Quelle auf „…“ gesetzt, die es in diesem Stammbaum nicht gibt, … | die dort genannte Vorlage wurde umbenannt oder gelöscht, also gilt die für die Art der Quelle oder sonst die des Stammbaums |

### Daten von Fundstellen in Listen <a id="citation-dates-in-lists"></a>

Die Liste Fundstellen hat eine Spalte **Datum**, das bei jeder Fundstelle
verzeichnete Datum (etwa das Datum des Eintrags in einem Register), im
Datumsformat des Stammbaums. Ein Klick auf ihren Kopf sortiert danach.

**Verwiesen von** bei einer Quelle listet ihre Fundstellen mit Seite und
Datum, sodass sich mehrere Fundstellen derselben Quelle leicht
unterscheiden lassen. Der Titel der Quelle selbst fehlt in diesen Zeilen,
da es der Datensatz ist, den du gerade ansiehst. Fundstellen, die anderswo
unter **Verwiesen von** stehen (bei einer Notiz oder einem Medium), zeigen
ihr Datum nach Quellentitel und Seite.

### Vertrauen <a id="confidence"></a>

Beim Bearbeiten einer Fundstelle ist **Vertrauen** eine Liste der fünf
Stufen von Gramps: Sehr niedrig, Niedrig, Normal, Hoch und Sehr hoch. Eine
neue Fundstelle beginnt bei Normal, wie in Gramps Desktop. Normal fehlt im
formatierten Text, jede andere Stufe erscheint in eckigen Klammern nach
Seite und Datum.

### Wer es ändern kann <a id="who-can-change-it"></a>

Alle, die eine Fundstelle sehen können, sehen ihren formatierten Text,
**Kopieren** und dieses (i). **Vorlage**, **Text der Fundstelle
einfügen** und das Einfügen einer neuen Fundstelle ändern Datensätze,
erscheinen also nur für Personen, die sie bearbeiten dürfen (Bearbeiter,
Eigentümer und Administratoren). Die Standard-Anzeigevorlage, die eigenen
Vorlagen des Stammbaums, die Fundstellen-Elemente, wie eingefügte
Fundstellen erkannt werden, und die Vorlagen nach Art der Quelle sind
Einstellungen des Stammbaums auf dem Reiter **Fundstellen** der
Einstellungen: Alle können sie sehen, und ein Eigentümer oder Administrator
des Stammbaums kann sie ändern.

## Eine Fundstelle von einer Website einfügen <a id="pasting-a-citation-from-a-website"></a>

### Eine Fundstelle einfügen <a id="paste-a-citation"></a>

Websites wie FamilySearch und Find a Grave geben dir eine fertige
Fundstelle („Copy Citation“). So wird daraus eine Quelle und eine
Fundstelle:

- Klicke im Editor einer neuen Fundstelle oben auf **Fundstelle
  einfügen …** („Von einer Website kopiert? Füge sie hier ein, um dies
  auszufüllen.“). Der Editor öffnet sich über **Eine Fundstelle
  hinzufügen** in der Liste Fundstellen, über das Menü Hinzufügen oder
  über **+** > **Fundstelle erstellen** bei den Fundstellen eines
  Datensatzes.
- Oder wähle im **+** bei den Fundstellen eines Datensatzes **Fundstelle
  einfügen …** neben **Fundstelle erstellen**.

Füge die Fundstelle in das Feld ein. Noch ist nichts markiert; die Zeile
unter dem Feld sagt, wonach sie aussieht (siehe unten).

### Ihre Elemente markieren <a id="marking-its-elements"></a>

Der eingefügte Text funktioniert wie ein Textmarker: Du markierst jedes
Stück mit dem [Fundstellen-Element](#citation-elements), das es ist, etwa
**Titel**, **Webadresse** oder **Was der Datensatz ist**. Markierungen
für die Quelle sind blau, für die Fundstelle orange, jeweils mit dem
Namen ihres Elements darüber.

- **Ein Stück markieren**: Wähle es aus und klicke dann in der
  Werkzeugleiste auf sein Element. Leerzeichen und Kommas an den Enden
  der Auswahl bleiben draußen.
- **Eine Markierung ändern**: Klicke hinein und wähle dann ein anderes
  Element oder **Markierung entfernen**. Jedes Element hält ein Stück,
  erneutes Markieren verschiebt es also.
- **Den Text bearbeiten** direkt im Feld. Markierungen folgen: Tippen in
  einer Markierung vergrößert sie, Tippen davor verschiebt sie, und eine
  Änderung über den Rand einer Markierung hinweg entfernt sie.
- **Markierungen löschen** fängt von vorn an.

### Sieht aus wie, und In Elemente aufteilen <a id="looks-like-and-split-into-elements"></a>

Während du einfügst oder tippst, sagt die Zeile unter dem Feld, nach
welcher Vorlage der Text aussieht, etwa **Sieht aus wie Find a Grave
23 %**. Der Prozentsatz gibt an, wie viel des Textes die eigenen Wörter
dieser Vorlage abdecken. Markiert wird erst, wenn du auf **In Elemente
aufteilen** klickst; das markiert den Text so, wie diese Vorlage ihn
liest. Ein erneuter Klick nach einer Änderung markiert ihn neu.

Die Liste hat bis zu drei Gruppen:

- **Aus deinen früheren Fundstellen**: **Wie** eine deiner früheren
  Fundstellen, wenn eine passt (siehe unten). Sie wird zuerst gewählt,
  vor jeder Vorlage.
- **Erkannt**: die Vorlage, als die er erkannt wurde (höchstens eine),
  und **Einfacher Text**. Einfacher Text wird gewählt, wenn keine Vorlage
  erkannt wird: Du markierst die Stücke von Hand. Wer ihn wählt und auf
  In Elemente aufteilen klickt, entfernt die Markierungen einer Vorlage.
- **Passt auch**: jede andere Vorlage, zu der der Text passt, zum Wählen
  von Hand, wenn die Vermutung falsch ist oder fehlt. Die eigene
  Standard-Anzeigevorlage des Stammbaums steht hier zuerst; bei Text aus
  einem Gramps-Bericht ist das meist Alt.

Hat der Text einen Zeilenumbruch, wie ihn aus einem Bericht kopierter
Text oft hat, gilt er als Stelle, an der die Quelle endet und die
Fundstelle beginnt.

### Markiert wie eine frühere Fundstelle <a id="marked-like-an-earlier-citation"></a>

Von der Website eines Archivs kopierter Text ist jedes Mal gleich
aufgebaut, aber seine Stücke haben oft eigene Kommas („Drents Archief,
Assen, toegangsnummer 1100.18, inventarisnummer 1862, …“), sodass keine
Vorlage erkennen kann, wo eines endet und das nächste beginnt. Hast du
eine solche Fundstelle einmal von Hand markiert und gespeichert, braucht
die nächste das nicht mehr.

Beginnt der eingefügte Text genauso wie eine frühere eingefügte
Fundstelle (bis zu ihrem ersten Komma) und zerfallen beide an ihren
Kommas und Semikolons in gleich viele Stücke, bietet **Sieht aus wie**
**Wie Drents Archief, Assen** an (benannt nach dem Archiv der früheren
Fundstelle oder ihrer Quelle). **In Elemente aufteilen** markiert dann
jedes Element über so viele Stücke wie beim letzten Mal. Verwendet wird
die neueste solche Fundstelle; begannen oder endeten ihre Markierungen
mitten in einem Stück, lässt sie sich nicht nachvollziehen, und
stattdessen werden die üblichen Vorlagen angeboten.

### Wie eine Vorlage erkannt wird <a id="how-a-template-is-recognised"></a>

Fast jeder Text passt locker zu irgendeiner Vorlage, weil Kommas,
Anführungszeichen und Klammern als eigene Wörter einer Vorlage zählen.
Eine Vorlage wird nur dann erkannt und ohne Nachfrage gewählt, wenn alle
drei Bedingungen gelten:

1. Ihre eigenen Wörter machen mindestens **5 %** des Textes aus
   (**Benötigte feste Wörter**);
2. das ist mindestens das **3-Fache** des Anteils der nächsten Vorlage,
   die den Text anders aufteilt (**Vorsprung vor der nächsten Vorlage**):
   Eine für eine Fundstelle geschriebene Vorlage ragt weit über den Rest
   hinaus, eine, die nur locker passt, hat nahe Konkurrenten;
3. sie teilt den Text nur auf eine Art auf.

Beide Zahlen stehen auf dem Reiter Fundstellen der Einstellungen.
Vorlagen, die passen, aber nicht erkannt werden, werden weiterhin unter
**Passt auch** angeboten.

### Speichern <a id="saving-it"></a>

Unter dem Text zeigen zwei Kästen, wohin alles kommt: die **Quelle** und
die **Fundstelle**. Hat der Stammbaum schon eine Quelle mit dem markierten
Titel (ohne Rücksicht auf Groß- und Kleinschreibung), steht dort **Schon
in deinem Stammbaum** mit ihrer ID, und die neue Fundstelle wird ihr
hinzugefügt; an dieser Quelle ändert sich nichts. **Stattdessen eine neue
Quelle anlegen** hält sie getrennt. Füge zehn Fundstellen von Find a Grave
ein, und du bekommst eine Quelle „Find a Grave“ mit zehn Fundstellen.

Dasselbe gilt für die markierte **Website oder Archiv**: Hat der Stammbaum
einen Aufbewahrungsort dieses Namens, sagt der Quellenkasten **Schon in
deinem Stammbaum** mit seiner ID, und eine neue Quelle wird mit ihm
verknüpft statt mit einem zweiten Aufbewahrungsort gleichen Namens.

**Weiter** füllt den Fundstellen-Editor aus: die Quelle (eine vorhandene
oder eine neue, als neue Quelle gezeigt), Seite, Datum und Attribute. Der
eingefügte Text bleibt als **Citation text** (Fundstellentext) bei der
Fundstelle. Speichern im Editor legt die Fundstelle und jede neue Quelle
und jeden neuen Aufbewahrungsort in einer Änderung an, die der Verlauf
rückgängig machen kann. Eine über das **+** eines Datensatzes begonnene
Fundstelle wird auch mit diesem Datensatz verknüpft.

### Eine eingefügte Fundstelle später korrigieren <a id="fixing-a-pasted-citation-later"></a>

Bei einer Fundstelle mit eingefügtem Text öffnet **Eingefügten Text
bearbeiten** denselben Dialog, mit ihren gespeicherten Elementen wieder
markiert (nur der Text wird gespeichert; die Markierungen werden aus den
gespeicherten Feldern neu gefunden). Ein seitdem geändertes Feld, das
deshalb nicht mehr im Text steht, wird einfach nicht markiert. **Text der
Fundstelle einfügen** tut dasselbe bei einer Fundstelle ohne Text.

**Speichern** schreibt die Änderungen in einem Schritt, mit einer Meldung
mit Rückgängig machen:

- Ein Element, dessen Markierung du entfernst, wird geleert; ein Feld,
  das der Text nie hatte (seitdem geändert oder von Hand hinzugefügt),
  bleibt unberührt.
- Wird ein anderer Quellentitel markiert, wandert die Fundstelle zu
  dieser Quelle oder zu einer neuen. Die alte Quelle ändert sich nie, da
  andere Fundstellen sie verwenden können.
- Wird der Text geleert, wird er entfernt, und die Fundstelle folgt
  wieder der Vorlage ihrer Quelle.

### Wenn eine Vorlage sie genau so schreibt <a id="when-a-template-writes-it-exactly"></a>

Schreibt eine Vorlage unter einer wie eingefügt gezeigten Fundstelle aus
deren Feldern genau denselben Text, sagt eine Zeile das: „**Find a Grave**
schreibt diese Fundstelle genau so, wie sie eingefügt wurde.“ **Für alle Fundstellen von
… verwenden** legt diese Vorlage für die Quelle fest und lässt diese
Fundstelle ihr folgen, als eine Änderung mit Rückgängig machen; **nur
diese Fundstelle** legt sie nur für diese fest. Der eingefügte Text bleibt
so oder so bei der Fundstelle.

## Eine Vorlage wählen <a id="choosing-a-template"></a>

### Die Standard-Anzeigevorlage <a id="the-default-display-template"></a>

Einstellungen > **Fundstellen** > **Standard-Anzeigevorlage** legt die
Vorlage fest, die jede Fundstelle verwendet, wenn weder sie noch ihre
Quelle eine andere gewählt hat. Sie entscheidet nur, wie Fundstellen
gezeigt werden: Beim Lesen einer eingefügten Fundstelle wird jede Vorlage
probiert. Sie entspricht der Einstellung Fundstellenformatierer von Gramps Desktop,
die Gramps für die Endnoten von Berichten verwendet, und **Aus Gramps
(Desktop) importieren …** liest sie aus deiner `gramps.ini`.

Die Auswahl ist gruppiert: **Gramps-eigene** (Alt, Erweitert),
**Dieses Stammbaums** Vorlagen, **Websites** und **Allgemein**. Die
Beschreibung unter der Auswahl sagt, was die gewählte ist, und einige
Fundstellen des Stammbaums werden damit ausgeschrieben, sodass du den
Unterschied siehst, bevor du **Speichern** drückst.

### Alt und Erweitert <a id="legacy-and-enhanced"></a>

**Alt** (Legacy), die Voreinstellung, ist die Vorlage, die mit Gramps
kommt:

```
Autor, "Titel", Veröffentlichungsangaben, (Abkürzung)
    Seite - Datum [Vertrauen]
```

Leere Felder fallen samt ihren Kommas weg, und das Vertrauen erscheint
nur, wenn es nicht Normal ist.

**Erweitert** (Enhanced), aus dem Add-on CiteEnhanced von Gramps, ist
dasselbe, beginnt aber mit dem ersten Aufbewahrungsort der Quelle und
ihrer Signatur:

```
Aufbewahrungsort [Signatur], Autor, "Titel", Veröffentlichungsangaben, (Abkürzung)
```

Beide werden aus dem Datensatz geschrieben, der schon auf dem Bildschirm
ist, erscheinen also sofort, und sie verwenden die eigenen Übersetzungen
ihrer Satzzeichen von Gramps (im Französischen etwa französische
Anführungszeichen).

### Vorlagen, die mit Gramps Connect kommen <a id="templates-that-come-with-gramps-connect"></a>

Neben Alt und Erweitert kommt Gramps Connect mit Vorlagen für Websites
und für häufige Arten von Datensätzen. Diese stehen immer zur Verfügung, in
der Standard-Anzeigevorlage, im Dialog **Vorlage** und beim Lesen
eingefügter Fundstellen, ohne dass dem Stammbaum vorher etwas hinzugefügt
werden muss:

- **Websites**: **Find a Grave** und **FamilySearch**, jede aus echten,
  von dieser Seite kopierten Fundstellen geschrieben, sodass sie
  Fundstellen so schreiben wie die Seite und sie beim Einfügen erkennen.
- **Allgemein**: die [Startvorlagen](#starter-templates) für Datensätze,
  die online, in einem Archiv, in einem Buch, in einer Zeitung oder auf
  einem Grabstein gesehen wurden.

Diese Vorlagen können mit neuen Versionen von Gramps Connect besser
werden, und Fundstellen, die sie verwenden, ändern sich mit. Um eine für diesen
Stammbaum zu ändern, leg eine **Neue Vorlage** an, die von ihr ausgeht,
mit demselben Namen: Die eigene Vorlage des Stammbaums tritt an ihre
Stelle, und wird sie gelöscht, kommt die eingebaute zurück.

### Eine Vorlage für die Fundstellen einer Quelle <a id="a-template-for-one-sources-citations"></a>

Eine Volkszählung, ein Kirchenbuch und ein Buch werden meist
unterschiedlich zitiert. **Vorlage** bei der Formatierten Fundstelle
einer Fundstelle oder Quelle öffnet eine Liste aller Vorlagen: die des
Stammbaums, **Wie eingefügt**, die eigenen des Stammbaums, Alt, Erweitert
und die für Websites und die allgemeinen. Jede wird gezeigt, mit dem
Datensatz, auf dem du bist, schon damit ausgeschrieben. Klicke auf eine,
um sie auszuwählen, dann auf **Anwenden**; **Abbrechen** ändert nichts.

Bei einer Fundstelle wählt der obere Teil der Liste zwischen **Alle
Fundstellen dieser Quelle** und **Nur diese Fundstelle**, für die seltene
Fundstelle, die eine eigene braucht; **Wie ihre Quelle** nimmt das
zurück. **Wie eingefügt** wird nur für eine einzelne Fundstelle
angeboten, da der Text zu ihr gehört.

Neue Vorlagen werden hier nicht angelegt: Vorlagen gehören dem Stammbaum,
werden also in den Einstellungen von einem Eigentümer oder Administrator
des Stammbaums angelegt (siehe [Eine Vorlage anlegen](#making-a-template)).
Für diese hat das Ende der Liste **In den Einstellungen eine anlegen**,
das die Einstellungen bei Fundstellen öffnet; alle anderen sehen einen
Hinweis, dass ein Eigentümer des Stammbaums weitere hinzufügen kann.

Die Wahl wird als Attribut **Citation template** an der Quelle (oder der
Fundstelle) gespeichert, mit dem Namen der Vorlage, sodass Gramps Desktop
sie behält und du sie unter den Attributen des Datensatzes siehst. Namen
passen unabhängig von Groß- und Kleinschreibung. Hat der Stammbaum keine
Vorlage dieses Namens mehr, gilt die Vorlage des Stammbaums, und die
graue Zeile sagt, welchen Namen sie nicht gefunden hat.

Um für viele Quellen auf einmal eine Vorlage zu wählen, wähle sie in der
Quellenliste aus und verwende **Vorlage** im Bereich daneben (siehe
[Eine Vorlage für viele Quellen wählen](Data-Model-and-Editing.de#choosing-a-template-for-many-sources)).

### Eine Vorlage für jede Art von Quelle <a id="a-template-for-each-kind-of-source"></a>

Die meisten Zeitungen eines Stammbaums werden gleich zitiert, ebenso seine
Bücher und seine Grabsteine. Statt für jede Quelle eine Vorlage zu wählen,
legst du unter Einstellungen > **Fundstellen** > **Vorlagen nach Art der
Quelle** eine für jede Art fest, und jede Quelle dieser Art verwendet sie,
außer für sie oder eine ihrer Fundstellen ist eine andere gewählt.

Die Art einer Quelle ist ihre **Medienart**: Buch, Zeitung, Grabstein,
Elektronisch, Film, Manuskript und so weiter, also die Liste von Gramps
Desktop, oder ein eigener Name wie „Nachlassakte“. Festgelegt wird sie beim
Aufbewahrungsort der Quelle: Öffne in der Liste **Aufbewahrungsorte** der
Quelle die Verknüpfung zum Aufbewahrungsort und wähle oder tippe eine
**Medienart**. Gramps Desktop zeigt dasselbe Feld; ein Stammbaum, der es
schon ausgefüllt hat, braucht also keine weitere Änderung. Hat eine Quelle
mehrere Aufbewahrungsorte, zählt der erste, derselbe, den eine formatierte
Fundstelle nennt. Eine Quelle ohne Aufbewahrungsort hat keine Medienart und
verwendet den Standard des Stammbaums.

Wähle unter **Medienart hinzufügen** eine Art oder tippe ihren Namen,
drücke **Hinzufügen** und wähle dann ihre Vorlage. Die Liste bietet die
Medienarten von Gramps und die, die dein Stammbaum schon verwendet; ein
Name, der sich nur in der Groß- und Kleinschreibung unterscheidet, übernimmt
die vorhandene Schreibweise. Eine Art, zu der eine der
[Startvorlagen](#starter-templates) passt, beginnt mit dieser (eine Zeitung
mit der für Zeitungen, ein Grabstein mit der für Grabsteine, ein Buch mit
der für Bücher, Elektronisch mit der für Online-Datensätze, Film und
Manuskript mit der für Archivalien), und du kannst sie sofort ändern. **✕**
nimmt eine Art aus der Liste, und eine Vorlage zu löschen nimmt die Arten
heraus, die sie verwendet haben, sodass deren Quellen wieder den Standard
des Stammbaums verwenden.

In der Liste **Vorlage** einer Quelle nennt der erste Eintrag dann die
Vorlage für ihre Art, zum Beispiel **Die Vorlage für Quellen der Medienart
Zeitung (Zeitung)**, statt der Vorlage des Stammbaums.

### Wie eingefügt <a id="as-pasted"></a>

Der eingefügte Text einer Fundstelle wird als ihr Attribut **Citation
text** gespeichert, sodass auch Gramps Desktop ihn behält. **Wie
eingefügt** zeigt ihn genau wie eingegeben, statt ihn aus den Feldern zu
schreiben: Er ändert sich nicht, wenn Quelle oder Fundstelle bearbeitet
werden. Eine Fundstelle mit eingefügtem Text, für die nichts gewählt ist,
wird wie eingefügt gezeigt, so wie früher Fundstellen mit Text von Hand.

**Wie ihre Quelle** oder eine andere Vorlage zu wählen behält den Text
bei der Fundstelle, sodass er später erneut aufgeteilt oder wie eingefügt
gezeigt werden kann.

### Eine Änderung rückgängig machen <a id="undoing-a-change"></a>

Eine Fundstelle einzufügen, ihren eingefügten Text zu bearbeiten und eine
Vorlage zu wählen ändert Datensätze jeweils in einem einzigen Schritt,
sodass jeder im **Verlauf** erscheint und sich dort wie jede andere
Änderung rückgängig machen lässt; das gilt auch, wenn du für viele Quellen
auf einmal eine Vorlage wählst. Vorlagen, Fundstellen-Elemente, die Vorlagen
nach Art der Quelle und die Standard-Anzeigevorlage sind Einstellungen:
Diese ändern sich, wenn du **Speichern** drückst, und **Zurücksetzen**
verwirft davor deine Änderungen, aber gespeicherte Einstellungen haben
keinen eigenen Verlauf.

## Eigene Vorlagen <a id="your-own-templates"></a>

### Eine Vorlage anlegen <a id="making-a-template"></a>

Einstellungen > **Fundstellen** > **Neue Vorlage** öffnet den
Vorlageneditor. Eine Vorlage hat einen **Namen** und zwei Zeilen, in einem
umrandeten Kasten:

- die **Quellenzeile**, für die Quelle geschrieben, und
- die **Fundstellenzeile**, für die Fundstelle geschrieben.

**Ausgehen von** füllt beide Zeilen mit Alt, Erweitert, einer Start- oder
einer Website-Vorlage; eine Start- oder Website-Vorlage gibt außerdem
ihren Namen, wenn die Vorlage noch keinen hat. Oben im Kasten öffnet ein
(i) bei „<Tab> vervollständigt innerhalb von Backticks.“ eine kurze Übersicht, wie
eine Vorlage geschrieben wird. Während du tippst, schreibt er einige
Fundstellen des Stammbaums mit der Vorlage aus und nennt jeden Teil, den
der Server nicht lesen kann. **OK** wartet, bis beide Zeilen sauber
gelesen werden. Eine neue Vorlage wird zur Standard-Anzeigevorlage des
Stammbaums; **Bearbeiten** und **Löschen** stehen neben jeder eigenen
Vorlage des Stammbaums. Wird die voreingestellte gelöscht, gilt wieder
Alt. Vorlagen werden gespeichert, wenn du **Speichern** drückst.

### An einer eingefügten Fundstelle ausprobieren <a id="trying-it-on-a-pasted-citation"></a>

Unter den Beispielen nimmt **An einer eingefügten Fundstelle
ausprobieren** eine von einer Website kopierte Fundstelle und zeigt, wie
die Vorlage sie liest: den Text mit markierten Elementen und ob die
Vorlage den Text genau so zurückschreibt. Passt er nicht, sagt sie warum:
Ihre eigenen Wörter stehen nicht alle im Text, oder sie passt nur, wenn
fast der ganze Text in einem Element landet. Eine Vorlage, deren Lücke
etwas berechnet (etwa eine Funktion), schreibt weiterhin Fundstellen, kann
aber keine eingefügten lesen, und sie sagt, welche Lücke es ist. Eine
Vorlage für eine Website schreibt man am einfachsten anhand von drei oder
vier echten Fundstellen dieser Seite und passt sie an, bis jede sich so
aufteilt, wie du willst.

### Wie eine Vorlage geschrieben wird <a id="how-a-template-is-written"></a>

Eine Vorlage ist gewöhnlicher Text, mit einem auszufüllenden
Fundstellen-Element zwischen Backticks. Die Fundstellenzeile der
Startvorlage Online-Datensatz lautet etwa (mit den englischen Namen der
Elemente):

```
[`What the record is`][ (`Web address`[ : accessed `Date looked at`])][; citing `Where the original is`][, `Page or number`]
```

- **`` `Name des Elements` ``** wird durch den Wert dieses Elements
  ersetzt: jeder unter [Fundstellen-Elemente](#citation-elements)
  aufgeführte Name. Tab ergänzt die Namen, jeweils mit dem Ort, an dem es
  gespeichert ist.
- **Alles andere** zwischen Backticks ist ein [GOQL](GOQL.de)-Ausdruck,
  genau wie in einer [Listenspalte](Search-and-Filters.de#adding-a-column-of-your-own),
  kann also Verknüpfungen zu anderen Datensätzen folgen: ein Attribut
  ohne Elementnamen, etwa `` `attribute_list['Film'].value` ``, oder eine
  Funktion wie `` `len(notes)` `` (siehe
  [Felder, die du verwenden kannst](#fields-you-can-use)).
- **Vorlagen werden mit Feldpfaden gespeichert**, nicht mit Elementnamen,
  sodass ältere Versionen von Gramps Connect und der Server sie
  unverändert lesen und das Umbenennen eines Elements nie eine Vorlage
  kaputt macht.
- **`[ ... ]`** ist ein optionaler Teil: Er fällt weg, wenn ein Feld darin
  leer ist, sodass ein fehlender Autor oder eine fehlende Seite nie ein
  verwaistes Komma oder einen Strich hinterlässt. Optionale Teile können
  ineinander stecken; ist ein innerer Teil leer, entfällt der äußere
  deshalb nicht.
- **Trennzeichen am Anfang eines Teils** (Leerzeichen, `,` `;` `:` `.`
  und Striche) fallen ebenfalls weg, wenn in seiner Zeile nichts vor dem
  Teil steht. So ergibt `` `author`[, "`title`"] `` ohne Autor `"Title"`,
  nicht `, "Title"`. Eine `(` oder ein Anführungszeichen bleibt.
- **Übrige Satzzeichen werden aufgeräumt**, sobald die Zeile geschrieben
  ist, sodass auch ein leeres Feld außerhalb von `[ ]` keine verwaisten
  Zeichen hinterlässt: Ein Komma, Semikolon oder Doppelpunkt direkt nach
  einem anderen, ganz am Ende der Zeile (auch direkt vor einem
  schließenden Anführungszeichen) oder neben einer Klammer fällt weg;
  leere `()`, `[]` und `""` verschwinden; doppelte Leerzeichen werden zu
  einem. So wird `"Title,"` ohne etwas danach zu `"Title"`, und
  `"Local News," , p. 3` wird zu `"Local News," p. 3`. Aufgeräumt werden
  nur Satzzeichen, die die Vorlage geschrieben hat, nie etwas im eigenen
  Wert eines Feldes.
- **`*kursiv*` und `**fett**`** funktionieren wie in Markdown:
  `` *`title`* `` schreibt den Titel kursiv. Nur der eigene Text der
  Vorlage wird auf diese Zeichen hin gelesen, nie der Wert eines Feldes,
  und ein in einem `[ ]`-Teil geöffnetes Zeichen muss im selben Teil
  geschlossen werden.
- **Ein Backslash** macht das nächste Zeichen zu einfachem Text: `\[` und
  `\]` für eckige Klammern, `` \` `` für einen Backtick, `\*` für ein
  Sternchen, `\\` für einen Backslash.

### Fundstellen-Elemente <a id="citation-elements"></a>

Die Stücke, aus denen eine Fundstelle besteht, wie Evidence Explained sie
nennt: Vorlagen werden mit ihren Namen geschrieben, und eingefügte
Fundstellen werden in sie aufgeteilt. Einstellungen > **Fundstellen** >
**Fundstellen-Elemente** listet jedes mit seinem Speicherort auf. Blaue
Elemente stehen bei der Quelle, gemeinsam für alle ihre Fundstellen,
orange bei der Fundstelle.

| Element | Gespeichert in |
|---|---|
| Titel | dem Titel der Quelle |
| Autor | dem Autor der Quelle |
| Verlag, Jahr | den Veröffentlichungsangaben der Quelle |
| Kurztitel | der Abkürzung der Quelle |
| Art des Datensatzes | dem Attribut **Medium** der Quelle |
| Website oder Archiv | dem Namen des ersten Aufbewahrungsorts der Quelle |
| Signatur | ihrer Signatur dort |
| Wo das Original ist | dem Attribut **Original** der Quelle |
| Was der Datensatz ist | dem Attribut **Item** der Fundstelle |
| Seite oder Nummer | Band/Seite der Fundstelle |
| Webadresse | dem Attribut **URL** der Fundstelle |
| Abrufdatum | dem Attribut **Accessed** der Fundstelle |
| Datum des Datensatzes | dem Datum der Fundstelle |
| Originaldatensatz | dem Attribut **Original** der Fundstelle |
| Beitragender | dem Attribut **Contributor** der Fundstelle |
| Vertrauen | dem Vertrauen der Fundstelle |

Benenne sie um, ändere ihre Reihenfolge (die Werkzeugleiste zum Markieren
folgt ihr), entferne sie oder füge mit **Element hinzufügen** eines für
ein anderes Attribut hinzu, etwa „Friedhof“. **Auf Standardwerte
zurücksetzen** stellt die Liste wieder her. Ein Attribut ohne Namen hier
wird unter seinem eigenen Namen gezeigt.

### Felder, die du verwenden kannst <a id="fields-you-can-use"></a>

Neben Elementnamen kann eine Vorlage jedes Feld über seinen Pfad
verwenden. In der **Quellenzeile** gehören die Felder zur Quelle:

| Feld | Was es ist |
|---|---|
| `` `title` ``, `` `author` `` | Titel und Autor der Quelle |
| `` `pubinfo` `` | ihre Veröffentlichungsangaben |
| `` `abbrev` `` | ihre Abkürzung |
| `` `gramps_id` `` | ihre Gramps-ID, z. B. S0012 |
| `` `repositories[0].name` `` | der Name des ersten Aufbewahrungsorts, der sie hat |
| `` `reporef_list[0].call_number` `` | ihre Signatur dort |
| `` `reporef_list[0].media_type` `` | ihr Medientyp dort (Buch, Film, Elektronisch, …) |
| `` `attribute_list['Film'].value` `` | der Wert ihres Attributs „Film“ |

In der **Fundstellenzeile** gehören die Felder zur Fundstelle:

| Feld | Was es ist |
|---|---|
| `` `page` `` | Band/Seite der Fundstelle |
| `` `date` `` | ihr Datum, im Datumsformat des Stammbaums |
| `` `confidence` `` | ihr Vertrauen, beim Namen (Sehr niedrig … Sehr hoch); Normal zeigt nichts |
| `` `gramps_id` `` | ihre Gramps-ID |
| `` `attribute_list['URL'].value` `` | der Wert eines ihrer Attribute |
| `` `source.title` `` | ein Feld ihrer Quelle: `source.` und dann ein beliebiges Feld der Quelle |

`[1]` statt `[0]` erreicht den zweiten Aufbewahrungsort und so weiter.
Der Typ eines Attributs wird so geschrieben, wie Gramps ihn zeigt,
entweder ein eigener Typ („Film“) oder einer der eingebauten Typen von
Gramps; siehe
[Ein Attribut nach seinem Typ](Search-and-Filters.de#an-attribute-by-its-type).

### Startvorlagen <a id="starter-templates"></a>

Gramps Connect kommt mit fünf Vorlagen für häufige Arten von
Datensätzen, im geschichteten Stil, den Genealogen für Quellenangaben
verwenden (dem in den Büchern von Elizabeth Shown Mills beschriebenen
Stil). Wähle eine mit **Vorlage** für die Quellen, zu denen sie passt,
oder beginne mit **Ausgehen von** eine eigene Vorlage auf ihrer Grundlage.
Die Beispiele sind auf Englisch, wie die Vorlagen.

| Startvorlage | Für | Beispiel |
|---|---|---|
| **Online-Datensatz** | einen auf einer Website gesehenen Datensatz: FamilySearch, Ancestry, FindMyPast, FreeBMD, Find a Grave, ein Online-Index | "England and Wales Census, 1881," database with images, *FamilySearch*<br>John Smith household, Leeds, Yorkshire (https://… : accessed 22 November 2026); citing The National Archives, Kew, RG11/4321, folio 56, page 7 |
| **Archivdatensatz** | eine Volkszählung, ein Kirchenbuch oder ein Standesamtsregister, in einem Archiv oder auf Mikrofilm gesehen | St Peter's Parish, Baptisms 1810-1840, Leeds, Yorkshire; West Yorkshire Archive Service, RDP68/3/1<br>John Smith baptism, p. 12, no. 96 (3 May 1820); microfilm 1,234,567 |
| **Buch** | ein gedrucktes Buch | Jane Doe, *A History of Leeds* (London: Smith & Co., 1890)<br>p. 45 |
| **Zeitung** | ein Artikel, gedruckt oder in einem Online-Archiv | *Leeds Mercury* (Leeds, Yorkshire)<br>"Local News," 4 May 1890, p. 3, col. 2 |
| **Grabstein** | ein Grabstein oder Denkmal | Beckett Street Cemetery, Leeds, Yorkshire<br>John Smith gravestone, section B, grave 412, photographed 12 June 2019 |

Jeder Teil, zu dem nichts verzeichnet ist, fällt weg, sodass eine Quelle
ohne Aufbewahrungsort oder eine Fundstelle ohne URL trotzdem richtig
lautet.

### Wohin jeder Teil kommt <a id="where-each-part-goes"></a>

Die Startvorlagen verwenden die eigenen Felder von Gramps, wo es eines
gibt:

| Teil der Fundstelle | Gespeichert in |
|---|---|
| Titel der Datenbank, des Registers, Buches oder der Zeitung | dem **Titel** der Quelle |
| Autor | dem **Autor** der Quelle |
| Verlag, Ort und Jahr („London: Smith & Co., 1890“) | den **Veröffentlichungsangaben** der Quelle |
| Website oder Archiv | einem **Aufbewahrungsort** (seinem Namen) |
| Archivsignatur oder Film für die ganze Quelle | der **Signatur** des Verweises auf den Aufbewahrungsort |
| Band, Seite, Blatt, Eintrag, Zählbezirk | **Band/Seite** der Fundstelle |
| Datum des Datensatzes (bei einem Grabstein: wann er fotografiert wurde) | dem **Datum** der Fundstelle |
| Eine Abschrift | einer **Notiz** an der Fundstelle |

Für das, wofür Gramps kein Feld hat, lesen sie diese Attribute, die du in
den eigenen Attributen der Quelle oder Fundstelle hinzufügst (mit den
englischen Namen, wie hier geschrieben):

| Attribut | Bei | Was es enthält | Beispiel |
|---|---|---|---|
| **Place** | Quelle | den Ort, den die Sammlung abdeckt, oder wo eine Zeitung oder ein Friedhof ist | Leeds, Yorkshire |
| **Medium** | Quelle | die Form, die sie hat | database with images |
| **Original** | Quelle | die Originalunterlagen, aus denen eine Online-Datenbank erstellt wurde | The National Archives, Kew |
| **Item** | Fundstelle | welcher Datensatz es ist | John Smith household |
| **URL** | Fundstelle | die eigene Webadresse des Datensatzes | https://www.familysearch.org/ark:/… |
| **Accessed** | Fundstelle | wann du ihn online angesehen hast, so, wie du es schreiben würdest | 22 November 2026 |
| **Film** | Fundstelle | eine Filmnummer, wenn sie von Datensatz zu Datensatz verschieden ist | 1,234,567 |

Attribute bleiben so, wie sie geschrieben sind, und auch Gramps Desktop
behält sie. Deine eigenen Vorlagen können beliebige Attributnamen
verwenden; dies sind einfach die, die die Startvorlagen lesen.

### Vertrauliche Daten <a id="private-data"></a>

Eine Vorlage kann niemandem mehr zeigen, als er sehen darf. Für jemanden,
der keine vertraulichen Datensätze sehen darf (einen Gast), ist ein
vertrauliches Attribut, ein vertraulicher Aufbewahrungsort oder eine
vertrauliche Quelle einfach leer, also fällt sein Teil der Vorlage weg.

### Geschwindigkeit <a id="speed"></a>

Vorlagen werden vom Server ausgefüllt, daher erscheint der formatierte
Text einer Fundstelle einen Moment nach dem Rest ihrer Seite; Alt und
Erweitert erscheinen sofort.

Manche Stellen füllen Vorlagen selbst im Browser aus und zeigen sie
daher sofort:

- Der Dialog **Vorlage** schreibt diesen Datensatz gleich beim Öffnen in
  jeder Vorlage aus.
- Die **Beispiele aus diesem Stammbaum** im Vorlageneditor ändern sich
  beim Tippen. Der Server prüft die Vorlage trotzdem, wenn du aufhörst zu
  tippen, und nennt jeden Teil, den er nicht lesen kann.
- Die Beweistafel und **Eine Spur?** füllen Vorlagen aus den Datensätzen
  auf der Tafel aus, sodass auch noch nicht gespeicherte Fundstellen in
  der Vorlage des Stammbaums erscheinen.

Diese lesen dieselben Felder, `[0]`-Positionen, `['Name']`-Attribute,
`source.` und `repositories[0].` wie der Server. Eine Vorlage, die mehr
verwendet (eine GOQL-Funktion wie `len()`), wird weiterhin vom Server
ausgefüllt. Für einen Gast in einem sehr großen Stammbaum kann das etwa
eine Sekunde dauern. Kehrst du zu einer gerade gesehenen Fundstelle
zurück, erscheint ihr Text sofort, während er erneut geprüft wird.

## Eine Bibliografie der Quellen eines Datensatzes <a id="a-bibliography-of-a-records-sources"></a>

Das Ansichts-Gramplet **Bibliografie** (aus dem Gramplet-Store, für
Personen, Familien, Ereignisse, Orte, Medien, Quellen und Fundstellen)
listet jede Quelle hinter dem ausgewählten Datensatz als nummerierte
Bibliografie: jede Quelle einmal, ihre Fundstellen darunter mit
Buchstaben, jede in ihrem eigenen Format geschrieben, und **Kopieren** für
die ganze Liste. Klicke auf eine Nummer, um ihre Quelle zu öffnen, oder
auf einen Buchstaben, um diese Fundstelle zu öffnen. Für eine Person
sammelt es ihre eigenen Fundstellen und die an ihren Namen, Ereignissen
und Familien. Wer Gramplets schreibt, kann dieselbe Liste mit
`bibliography()` zeichnen; siehe
[Gramplets](Gramplets.de#bibliographies-in-your-own-gramplets).

## Gramps Desktop

Alles hier wird so gespeichert, dass Gramps Desktop es behält:

- Eingefügter Text ist das Attribut **Citation text** der Fundstelle.
- Eine gewählte Vorlage, oder Wie eingefügt, ist ein Attribut **Citation
  template** an der Quelle oder Fundstelle.
- Die Standard-Anzeigevorlage des Stammbaums, seine Vorlagen und die
  Fundstellen-Elemente gehören zu den Einstellungen des Stammbaums.

Gramps Desktop schreibt seine Berichte allerdings nicht damit: Seine
Berichte folgen seiner eigenen Einstellung Fundstellenformatierer. Die Attribute
bleiben einfach an den Datensätzen, sichtbar in den Editoren von Gramps
Desktop, und kommen unverändert zurück zu Gramps Connect.
