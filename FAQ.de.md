<!-- translated-from-sha: 347f38c6235e -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](FAQ) · [Español](FAQ.es) · [Français](FAQ.fr) · [Nederlands](FAQ.nl) · [简体中文](FAQ.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# FAQ

## Wie unterscheidet sich gramps-connect-desktop von der Serverinstallation? <a id="how-does-gramps-connect-desktop-differ-from-the-server-based-deployment"></a>

gramps-connect-desktop ist die eigenständige Version (siehe
[Installation](Installing.de)). Eine einzige Datei bündelt das Frontend von
[`app/`](Architecture.de) und das Backend `gramps-web-api` mit SQLite, läuft
vollständig auf deinem eigenen Rechner und lauscht standardmäßig nur auf
`127.0.0.1`. Nichts davon ist über ein Netzwerk erreichbar, es sei denn,
du startest es mit `--host` (siehe
[Installation](Installing.de#choosing-the-port-or-reaching-it-from-another-computer)),
und beim ersten Start legst du selbst das Administratorkonto an. Sie ist
dafür gedacht, Gramps Connect auf dem eigenen Rechner zu nutzen, nicht um
einen Stammbaum mit anderen zu teilen.

[`deploy/`](Deploying.de) ist die echte Mehrbenutzer-Form: `app/` und
`gramps-web-api` in Containern, mit echtem Postgres dahinter und Caddy für
TLS davor, gedacht, um wirklich irgendwo betrieben zu werden, mit echten
Geheimnissen, einer echten Domain samt Zertifikat und mehreren Benutzern
mit eigener Anmeldung. Nur so lässt sich auch die Live-Zusammenarbeit
erleben: Die eigenständige Version ist bewusst für eine Person gebaut, es
gibt also keine Änderungen anderer, die erscheinen könnten.

## Wie verhält sich gramps-connect-desktop zu Gramps Desktop? <a id="how-does-gramps-connect-desktop-compare-to-gramps-desktop"></a>

Näher, als „Serverinstallation“ oben vermuten lässt: Beide sind Apps für
eine Person, nur lokal, auf derselben Gramps-Datenbank. Heute ist Desktop
im Funktionsumfang weit voraus, mit Jahrzehnten an eigenen Werkzeugen,
Gramplets und Berichten, die die REST-Schicht von `gramps-web-api` (noch)
nicht abdeckt. Es ist also kein vollständiger Ersatz. Aber eine schnellere,
browserbasierte Oberfläche über denselben Daten kann Desktop für die
tägliche Arbeit durchaus einmal Konkurrenz machen.

## Werden meine Daten oder irgendetwas, das ich in gramps-connect-desktop tue, irgendwohin geschickt? <a id="will-my-data-or-anything-i-do-in-gramps-connect-desktop-get-sent-anywhere"></a>

Nein. Standardmäßig lauscht es nur auf `127.0.0.1`, Telemetrie ist
abgeschaltet, und alles, was es speichert, liegt in
`~/.gramps-connect-desktop` auf deinem eigenen Rechner. Die eine Ausnahme,
die du selbst einschalten musst, ist ausgehende E-Mail (Passwort
zurücksetzen usw.), siehe
[Installation#configuration](Installing.de#configuration). Sie ist aus, es
sei denn, du richtest sie bewusst ein.

## Kann ich meinen echten Stammbaum in gramps-connect-desktop importieren? <a id="can-i-import-my-real-family-tree-into-gramps-connect-desktop"></a>

Wenn er in Gramps 6.0 vorliegt, musst du ihn nicht importieren: Gramps
Connect Desktop kann die Dateien des Stammbaums direkt verwenden, sodass
Gramps und Gramps Connect ihn sich teilen. Siehe
[Einen Stammbaum aus Gramps Desktop verwenden](Installing.de#using-a-family-tree-from-desktop-gramps).

Sonst nimmt **Stammbäume → Importieren …** eine Gramps-XML-Datei
(`.gramps`) oder GEDCOM-Datei (`.ged`) an, genau wie die echte
Installation. Der Vorschauschritt zeigt, was die Datei enthält, und, falls
der Import mit etwas davon Probleme hatte (meistens GEDCOM-Zeilen, die er
nicht versteht), diesen Bericht, mit den Zeilennummern in der Datei und
einer Schaltfläche **Kopieren**, bevor du den Import bestätigst. Meldet
auch der eigentliche Import Probleme, zeigt der Dialog sie vor dem
Neuladen, statt sofort neu zu laden. (Der Bericht braucht einen
gramps-web-api-Server ab v3.23.0; ältere lassen ihn einfach weg.) Auf
einem Server mit Aufgabenwarteschlange beendet Gramps Web API 3.24 oder
neuer den Import, bevor es den Suchindex aktualisiert. Nach dem Neuladen
sagt daher eine Meldung, dass der Index noch aktualisiert wird; die Suche
kann die neuen Datensätze verpassen, bis die Meldung sagt, dass sie fertig
ist. Pro Stammbaum kann immer nur ein Import, eine Wiederherstellung oder
ein **Prüfen und Reparieren** laufen: Wer einen weiteren startet, erfährt,
was schon läuft und wer es gestartet hat, und kann es erneut versuchen,
wenn es fertig ist. Betrachte es nur nicht als deine einzige Kopie: Behalte
in jedem Fall eine Sicherung, wie bei jedem Werkzeug, das noch aktiv
entwickelt wird.

## Löscht ein Update von gramps-connect-desktop meine Daten? <a id="does-upgrading-gramps-connect-desktop-wipe-my-data"></a>

Nein. `~/.gramps-connect-desktop` ist vom Programm getrennt, eine neuere
Version verwendet also, was schon da ist. Lösche den Ordner selbst, wenn
du von vorn beginnen willst. Zu einer *älteren* Version zurückzukehren kann
danach einen zusätzlichen Schritt brauchen; siehe
[Zu einer älteren Version zurückkehren](Installing.de#going-back-to-an-older-version).

## Was sollte ich bei gramps-connect-desktop sichern? <a id="what-should-i-back-up-with-gramps-connect-desktop"></a>

Zwei Dinge, ähnlich wie Nutzer von Gramps Desktop ihre Datenbank plus
`custom_filters.xml` und `.ini`-Dateien sichern:

1. **Den Ordner `~/.gramps-connect-desktop`**, kopiert, während die App
   geschlossen ist. Er enthält deine Stammbäume, Medien, Benutzerkonten
   und die eigenen Einstellungen jedes Stammbaums (Datums- und
   Ortsformate, Fundstellenvorlagen). Deine gespeicherten Filter und
   eigenen Regeln liegen bei den Medien, sind also auch darin.
2. **Deine persönlichen Einstellungen**, über Einstellungen → Allgemein →
   Import & Export → **Einstellungen exportieren**. Farbschema, Sprache,
   Spaltenaufteilung, Fensterpositionen, Suchseiten und Ähnliches hält dein
   Browser, und der gehört unter Linux nicht zu diesem Ordner, die Kopie des
   Ordners allein kann sie also verpassen. **Einstellungen importieren …**
   an derselben Stelle stellt sie wieder her.

Unabhängig davon erstellt **Stammbäume → Sicherung erstellen …** eine
`.gramps`-Datei des Stammbaums für **Aus Sicherung wiederherstellen** oder
Gramps Desktop. Was jede davon abdeckt, steht unter
[Sicherungen](Administration-and-Settings.de#backups).

## Kann gramps-web (das andere Web-Frontend von Gramps) mit demselben Backend laufen? <a id="can-gramps-web-the-other-gramps-web-frontend-run-against-the-same-backend"></a>

Ja, bei der Serverinstallation. Das Backend aus
[Bereitstellung](Deploying.de) ist eine einfache, unveränderte
`gramps-web-api`-Instanz, also kann auch `gramps-project/gramps-web`
darauf zeigen: dieselben Daten, dieselben Stammbäume und Benutzer, nur eine
andere Oberfläche auf einem anderen Port. Wie das eingerichtet wird, steht
unter
[Bereitstellung#running-gramps-web-alongside-gramps-connect](Deploying.de#running-gramps-web-alongside-gramps-connect).

## Welche Genealogie-Dateiformate unterstützt Gramps Connect? <a id="what-genealogy-file-formats-does-gramps-connect-support"></a>

Gramps XML (`.gramps`) und GEDCOM (`.ged`), dieselben Formate wie Gramps
Desktop und gramps-web, sodass ein Stammbaum frei zwischen allen dreien
wandern kann.

## Kann ich Gramps Connect in mehreren Browser-Tabs gleichzeitig offen haben? <a id="can-i-have-gramps-connect-open-in-more-than-one-browser-tab-at-once"></a>

Ja. Jeder Tab ist ein eigenständiger Client desselben
`gramps-web-api`-Backends (siehe [Architektur](Architecture.de)); Tabs
sprechen nie miteinander und speichern deine Stammbaumdaten nicht selbst.
In verschiedenen Tabs an verschiedenen Personen, Orten oder Ereignissen zu
arbeiten, ist völlig sicher und erzeugt kaum Last: Die einzige
Hintergrundaktivität jedes Tabs ist die kleine Abfrage des
Live-Abgleichs alle paar Sekunden (siehe
[Architektur#live-sync](Architecture.de#live-sync)).

Zwei Dinge machen das sicher statt nur „meistens in Ordnung“:

- **Der Speicher ist so getrennt, dass Tabs sich nicht stören.** Deine
  Anmeldung liegt im `sessionStorage` des jeweiligen Tabs, jeder Tab hat
  also seine eigene Sitzung (siehe
  [Unter der Haube](Under-the-Hood.de#browser-storage-sessionstorage-vs-localstorage)).
  Gemeinsam haben Tabs nur kleine Einstellungen der Oberfläche im
  `localStorage` (Spaltenbreiten, zuletzt aufgeklappter Knoten im Baum, …),
  niemals genealogische Daten.
- **Das eine echte Risiko, denselben Datensatz in zwei Tabs zu
  bearbeiten, wird abgefangen, bevor es Schaden anrichtet.** Eine Person,
  ein Ereignis, einen Ort usw. zu speichern, schreibt das ganze Objekt.
  Bevor das hinausgeht, lädt die App den Datensatz neu und vergleicht ihn
  mit dem Stand beim Öffnen zum Bearbeiten (`saveAll()` in
  `app/src/store/draftStack.ts`). Hat er sich zwischendurch anderswo
  geändert (in einem anderen Tab oder durch jemand anderen auf einem
  geteilten Server), wird das Speichern mit einer Fehlermeldung blockiert,
  die dich bittet, ihn neu zu öffnen, statt stillschweigend zu
  überschreiben, was zuerst gespeichert wurde.

## Ist die SQLite-Datenbank der Desktop-Version sicher, wenn mehrere Tabs sie verwenden? <a id="is-the-desktop-builds-sqlite-database-safe-to-use-from-multiple-tabs"></a>

Ja. Obwohl gramps-connect-desktop deinen Stammbaum in einer einzigen
SQLite-Datei speichert, spricht jeder Browser-Tab mit derselben einen
lokalen Kopie von `gramps-web-api`, und dieser Server ist absichtlich so
eingestellt, dass er eine Anfrage nach der anderen bearbeitet
(`threaded=False` in `standalone/launcher.py`) statt mehrere gleichzeitig.
Das ist kein versehentlicher Engpass: Das SQLite-Backend von Gramps kann
die Datenbank dauerhaft sperren, wenn zwei Anfragen gleichzeitig `close()`
erreichen (live bestätigt: Ein echter Import von etwa 10.000 Objekten mit
sofortigem Neuladen der Seite danach hat es ausgelöst, und der Stammbaum
erholte sich erst, nachdem der Prozess beendet wurde). Alle Anfragen
nacheinander durch einen Thread zu schicken, umgeht dieses Wettrennen ganz,
sodass die Datei nie von zwei Anfragen gleichzeitig angefasst wird, egal
wie viele Tabs offen sind.

## Wo stelle ich Fragen oder melde ein Problem? <a id="where-do-i-ask-questions-or-report-a-problem"></a>

Diskutiert wird im
[Gramps-Discourse-Forum](https://gramps.discourse.group/c/gramps-connect/35);
Issues und Pull Requests im
[gramps-connect-Repository](https://github.com/dsblank/gramps-connect) sind
willkommen. Siehe [Entwicklung](Development.de#contributing).

## Wie kann ich Gramps Connect unterstützen? <a id="how-can-i-support-gramps-connect"></a>

Gramps Connect ist frei und quelloffen und bleibt es. Wenn es dir oder
deiner Familie nützt, kannst du auf zwei Wegen helfen, seine Entwicklung zu
bezahlen:

- **[Ko-fi](https://ko-fi.com/dsblank)**: eine einmalige oder monatliche
  Spende per Karte oder PayPal. Kein Konto nötig, das ist also der
  einfache Weg für Familienmitglieder.
- **[GitHub Sponsors](https://github.com/sponsors/dsblank)**: ein
  monatlicher Betrag oder eine einmalige Spende, für alle, die schon ein
  GitHub-Konto haben.

Davon zu erzählen, Probleme zu melden und beim Übersetzen zu helfen, hilft
auch.
